# 동시편집: CRDT와 Yjs를 활용한 기술적 도전

저작 도구라는 주제를 고른 가장 큰 이유는 동시편집이라는 기술적 도전을 하고 싶어서였습니다. 분산 시스템에서 여러 사용자가 동시에 데이터를 수정할 때 데이터의 일관성을 어떻게 유지할 수 있을까요? 이 흥미로운 질문에서 시작하여, 저희는 두 가지 주요 접근 방식인 OT와 CRDT에 대해 알게 되었습니다.

## OT와 CRDT 비교

OT(Operational Transformation)는 중앙 서버를 통해 동시성을 제어합니다. 서버가 모든 클라이언트의 작업을 관리하며 입력 순서에 따라 적절히 변형하여 처리합니다. 구글 문서나 MS 오피스 365와 같은 서비스들이 이 방식을 채택했지만, 시스템이 커질수록 서버에 부담이 집중되는 확장성 문제가 있습니다.

반면 CRDT(Conflict-free Replicated Data Types)는 여러 사용자가 각자 변경한 데이터를 중앙 서버 없이도 충돌 없이 동기화할 수 있습니다. 특히 분산 시스템에서 유용하며, 네트워크 지연이나 일시적인 장애가 있는 환경에서도 일관된 데이터 상태를 유지할 수 있다는 장점이 있습니다.

## CRDT의 두 가지 방식

이러한 CRDT는 다시 두 가지 방식으로 나뉩니다.

State-based CRDT(CvRDT)는 전체 데이터 상태를 주기적으로 동기화합니다. 각 노드가 전체 상태를 저장하고 교환하며, 병합 함수를 통해 최종 상태를 결정합니다. 구현이 단순하지만 네트워크 대역폭 사용량이 많습니다.

Operation-based CRDT(CmRDT)는 변경 작업만을 전파하며, 작업들이 교환 법칙을 만족하도록 설계됩니다. 네트워크 사용량은 적지만 구현이 더 복잡합니다.

## Yjs 구현 경험

저희는 이러한 CRDT의 장점을 활용하기 위해 성숙한 구현체인 Yjs를 선택했습니다. Yjs는 operation-based CRDT를 기반으로 안정적인 동시 편집 기능을 제공합니다. 향후에는 이러한 경험을 바탕으로 자체 CRDT 구현에도 도전할 계획입니다.

다시 Yjs를 프로젝트에 녹인 경험에 대해서 말씀드리자면 텍스트 편집을 위해서는 ProseMirror 기반의 Milkdown 에디터를 선택하여 Yjs와 통합했습니다.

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
```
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