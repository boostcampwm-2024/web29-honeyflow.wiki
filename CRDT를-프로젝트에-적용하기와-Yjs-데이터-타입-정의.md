# 동시편집: CRDT와 Yjs를 활용한 기술적 도전

저작 도구라는 주제를 고른 가장 큰 이유는 동시편집이라는 기술적 도전을 하고 싶어서였습니다.

분산 시스템에서 여러 사용자가 동시에 데이터를 수정할 때 데이터의 일관성을 어떻게 유지할 수 있을까요?

이 흥미로운 질문에서 시작하여, 저희는 두 가지 주요 접근 방식인 OT와 CRDT에 대해 알게 되었습니다.

## 동시 편집을 구현할 수 있는 다양한 방법

### OT 방식

OT는 중앙 서버를 통해 동시성을 제어합니다.

서버가 모든 클라이언트의 작업을 관리하며 입력 순서에 따라 적절히 변형하여 처리합니다.

구글 문서나 MS 오피스 365와 같은 서비스들이 이 방식을 채택했습니다.

하지만 OT는 몇 가지 중요한 한계점이 있습니다:
**중앙 서버 병목 현상**

- 모든 작업이 중앙 서버를 거쳐야 하므로, 사용자가 증가할수록 서버 부하가 급증
- 서버의 처리 지연이 전체 시스템의 응답성에 직접적인 영향을 미침

**변환 함수의 복잡성**

- 모든 가능한 작업 조합에 대해 변환 함수를 정의해야 함
- 작업 유형이 늘어날수록 변환 규칙이 기하급수적으로 증가

**네트워크 지연에 취약**

- 서버와의 통신이 지연되면 사용자 작업이 즉시 반영되지 않음
- 일시적인 네트워크 단절 시 편집 기능이 제한될 수 있음

### CRDT의 장점과 접근 방식

CRDT는 여러 사용자가 각자 변경한 데이터를 중앙 서버 없이도 충돌 없이 동기화할 수 있습니다. 

특히 분산 시스템에서 유용하며, 네트워크 지연이나 일시적인 장애가 있는 환경에서도 일관된 데이터 상태를 유지할 수 있습니다.

#### 1. State-based CRDT (CvRDT)

전체 데이터 상태를 주기적으로 동기화하는 방식입니다.

- 각 노드가 전체 상태를 저장하고 교환
- 병합 함수를 통해 최종 상태를 결정
- 구현이 단순하지만 네트워크 대역폭 사용량이 많음

#### 2. Operation-based CRDT (CmRDT)

변경 작업만을 전파하며, 작업들이 교환 법칙을 만족하도록 설계됩니다.

- 네트워크 사용량이 적음
- 구현이 더 복잡함
- 작업의 인과성 보장이 필요

#### 3. Delta-based CRDT

State-based와 Operation-based의 장점을 결합한 하이브리드 방식입니다.

- 변경된 부분(델타)만 전송하여 네트워크 효율성 개선
- 상태 기반의 안정성과 작업 기반의 효율성을 모두 확보
- 델타의 크기를 최적화하여 동기화 오버헤드 감소

### Yjs와 YATA 알고리즘

Yjs는 독자적인 YATA(Yet Another Transformation Approach) 알고리즘을 기반으로 합니다.
YATA는 다음과 같은 특징을 가집니다:

1. 삽입 위치 식별:
   각 문자에 고유한 식별자 부여
   삽입 위치를 상대적 참조로 표현하여 충돌 해결

2. 효율적인 가비지 컬렉션:
   삭제된 요소들을 효율적으로 관리
   메모리 사용량 최적화

3. 인과성 보장:
   작업 간의 순서 관계를 자동으로 유지
   일관된 상태 수렴 보장

## Yjs의 주요 기능과 특징

### 데이터 타입

Yjs는 다양한 공유 데이터 타입을 제공합니다:

- **Y.Text: 공동 텍스트 편집용**
- **Y.Array: 순서가 있는 데이터 구조**
- **Y.Map: 키-값 쌍의 공유 데이터**
- **Y.XmlFragment: XML/HTML 문서 편집**

### Awareness 기능

- 실시간 협업에 필요한 부가 정보를 공유합니다:
- **커서 위치**
- **사용자 선택 영역**
- **현재 활성 사용자 목록**

### 그래프 초기화 구현

```ts
private async setYSpace(ydoc: Y.Doc, parsedSpace) {
 this.logger.debug('Yjs 스페이스 설정 시작');
 const yContext = ydoc.getMap('context');
 const yEdges = new Y.Map();
 const yNodes = new Y.Map();
 const edges = parsedSpace.edges;
 const nodes = parsedSpace.nodes;

 Object.entries(edges).forEach(([edgeId, edge]) => {
   yEdges.set(edgeId, edge);
 });
 Object.entries(nodes).forEach(([nodeId, node]) => {
   yNodes.set(nodeId, node);
 });

 yContext.set('edges', yEdges);
 yContext.set('nodes', yNodes);
 this.logger.debug('Yjs 스페이스 설정 완료');
}
```

위 코드는 저희가 동시 편집 대상인 그래프를 초기화하는 코드입니다.

저희 프로젝트에서는 Yjs의 Map 자료구조를 중첩하여 그래프를 표현했으며, 각 노드와 엣지를 Map으로 구성했습니다.

Y.Array와 Y.Text 등 Yjs에서 제공하는 다양한 데이터타입이 존재하였지만 각기 다른 간선의 수정 삭제와 노드의 위치 표현 각각 노드의 관리를 위해 Map 이라는 자료형을 중첩으로 사용하는 방식을 채택하게 되었습니다.

### 데이터 동기화 구현

```ts
try {
  if (type === 'note') {
    this.logger.debug(`노트 데이터 가져오기 시작 - id: ${id}`);
    const note = await this.collaborativeService.findByNote(id);
    const noteObject = note?.toObject();
    if (noteObject?.content) {
      this.logger.debug(
        `노트 데이터 업데이트 적용 중 - id: ${id} content :${noteObject.content}`,
      );
      const updates = new Uint8Array(
        Buffer.from(noteObject.content, 'base64'),
      );
      Y.applyUpdate(ydoc, updates);
```

텍스트 편집을 위해서는 ProseMirror 기반의 Milkdown 에디터를 선택하여 Yjs와 통합했으며, Milkdown의 마크다운 편집 기능을 Yjs의 데이터 구조로 변환하여 실시간 협업 편집이 가능하도록 구현했습니다.
