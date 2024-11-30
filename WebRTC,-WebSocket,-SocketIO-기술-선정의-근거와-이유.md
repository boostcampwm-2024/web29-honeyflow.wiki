초기에는 WebRTC로 honeyflow를 기획하였습니다.

WebRTC는 간략하게 설명하면 브라우저간 빠른 통신을 위한 프로토콜입니다.

이러한 WebRTC를 구현할 수 있는 방법은 Mesh, SFU, MFU 방식으로 나뉘고 공통적으로 시그널링 서버와, STUN 서버가 필요하게 됩니다. 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/8bcf7b23-9b9a-4d20-b167-e6442c77286e/image.png)

저희 honeyflow같은 경우에는 동시편집으로 클라이언트간 CRDT(conflict-free replicated data type)을 다량 주고 받을 것 같다는 생각에 서버 부하를 줄이기 위해 WebRTC를 처음 고려하게 되었습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/b39b94a3-5bc1-4bfc-8ec3-b85bfbc96b29/image.png)

그러나 데이터를 저장한다는 측면에서 생각을 해보았을 때 WebRTC같은 경우 하나의 Host를 선정하여 Data를 Server로 Stream하는 방식으로 하거나 혹은 PeerServer를 생성하여 PeerServer가 Client로 참여하여 Data를 Server로 Stream해야하는 방식으로 나뉩니다.

방법 1 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/336d5386-8ef2-4ff4-990d-3ae01ff55fb3/image.png)

방법 2 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/33187f00-2a3a-48ab-9ebf-3136d1ad8bbd/image.png)

방법 1의 경우 임의의 Host를 생성하여서 Data를 Stream하는 방식은 Socket으로 하는 방식과 클라이언트 부하 측면에서 크게 차이가 없다고 생각이 되었고 그리고 앞서 설명한 것처럼 Stun 서버의 필요성으로 인하여 WebRTC를 선택해야하는 근거가 다소 부족하다고 판단되었습니다. 

그리고 방법2 의 PeerServer를 Client로 참여하여 업데이트된 데이터를 갖고오는 방식의 경우 구현하는 비용이 크다고 판단하였습니다.

그렇게 저희는 Socket 방식으로 진행하였고 이러한 Socket은 다시 

WebSocket과 SocketIO 방식으로 나뉩니다.

여기서 Yjs를 보다 쉽게 사용할 수 있도록  YSocketIO와 y-WebSocket 방식 두 가지를 제공합니다. 

참고로 YSocketIO 같은 경우 WebSocket이 아닌 SocketIO 방식으로 사용할 수 있게 yjs 커뮤니티 공식은 아닌 개인이 확장한 방식입니다.

Y-websocket

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/048b86e2-7b56-4ba9-9197-be3c6ca57aee/image.png)

YSocketIO

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/64589075-0464-459c-8397-cd738b02868a/image.png)

이 두 가지를 모두 경험해본 측면에서 저희는 WebSocket을 선정하게 되었습니다.

이유는 다음과 같습니다.

SocketIO 방식은 WebSocket을 확장한 서비스이며 다양한 기능을 제공하는 것으로 알려져 있습니다. 

Y-SocketIO은 동시편집에서 매번 업데이트 시점마다 이벤트를 등록한다는 단점이 있어서 이러한 부분은 서버에 치명적인 영향이 있다고 판단되었고, 

Y-WebSocket 같은 경우에는 bindState, writeState 두 가지 방식으로 데이터를 저장할 수 있는 메서드를 제공합니다. 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/4f2f55ee-f529-4bc7-8c69-87faf0b0d956/image.png)

writeState는 연결이 종료된 시점에서 불려져서 서버의 부하가 감소한다는 장점이 있고 결정적으로 client 끼리는 yjs 에서 구현한 CRDT 알고리즘에 의해서 알아서 업데이트가 되므로 bindState 시점에 Database에서 불러와 초기화를 하고 writeState 시점에 Database에 저장하는 방식으로 하면 CAP에서 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/32bc3e30-e891-4d52-b974-a38f909e3905/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/a288d54a-0dcc-409d-9dc1-7e6e6d3b1fea/8a7aa396-76be-4931-821b-67e4b4bf9ee9/image.png)

저희는 AP를 선택하게 되었습니다. 

즉 서버는 초기 상태 로딩과 연결 종료 시점에만 데이터를 읽고 저장하므로 (`bindState`, `writeState`)하므로, **가용성을 우선**하고 **일관성은 Yjs의 CRDT를 통해 보완**합니다.

그 외에도 저희는 ydoc을 note와 space에 대해서 데이터타입을 다르게 정의하였으므로 각기 다른 데이터 타입을 구현해야할 필요가 있는데 이러한 부분에서 분기를 나누기 위해 직관적인 url 방식으로 나누었고 동적 URL을 보다 쉽게 구현할 수 있는 WebSocket 방식도 기술 선정의 이유가 되었습니다.