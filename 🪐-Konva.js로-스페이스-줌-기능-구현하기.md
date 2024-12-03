## 🖱️ 마우스 이벤트 종류

이벤트 | 트리거
-- | --
mousedown / mouseup | 마우스 왼쪽 버튼을 누를 때 / 눌렀다가 뗄 때 발생
mouseover / mouseout | 마우스 커서가 요소 밖 → 안으로 들어올 때 / 안 → 밖으로 나갈 때 발생
mousemove | 마우스를 움직일 때 발생
click | 마우스 왼쪽 버튼으로 (동일한 요소 위에서) mousedown 과 mouseup 을 연달아 발생시켰을 때 발생
dblclick | 마우스 왼쪽 버튼을 두번 빠르게 눌렀을 때 발생
contextmenu | 마우스 오른쪽 버튼을 눌렀을 때 발생

> _참고로 마우스 이벤트는 데스크탑의 마우스 뿐만 아니라 태블릿, 모바일 등의 전자기기에서도 발생한다._

<br />

## 🖼️ Konva의 Stage 이벤트 처리

스페이스는 Stage 단위로 구현되어 있다. 스페이스의 스크롤 기능을 구현하려면 기존에 `draggable` prop을 활성화했던 `Stage` 컴포넌트에 이벤트 핸들러를 추가해야 한다.

**확대/축소 기능을 위해 `Stage`에서 사용 가능한 `eventListener`의 종류**는 다음과 같다.

- `onWheel`
- `onTouchMove`
- `onTouchEnd`

`onWheel` 은 유저의 스크롤 동작을 인식하고, `onTouchMove`와 `onTouchEnd`는 두 손가락을 이용한 터치 동작에 사용된다.

<br />

## 🪄 본격적으로 구현해보자

일단 패닝을 통한 기본 스크롤 기능부터 구현해 보자.

먼저 `onWheel` 이벤트 리스너에서 사용할 `zoomSpace` 라는 이름의 함수를 생성했다.

스페이스의 확대/축소 동작이 일어날 때 브라우저의 기본 스크롤까지 함께 동작하지 않도록 하려면 `event.evt.preventDefault()`를 호출해야 한다. 스페이스를 줌할 때 페이지까지 함께 스크롤된다면 줌 기능을 정확하게 사용하기 어려울 수 있고, **Scaling을 위한 Stage의 위치 계산값이 부정확**해질 수 있기 때문이다.

```tsx
const zoomSpace = (event: KonvaEventObject<WheelEvent, Konva.Node>) => {
  event.evt.preventDefault();
};
```

그 다음 Stage의 메서드와 상태에 접근하기 위해 `useRef` 훅을 활용해 Stage에 `ref`를 추가해준 후, `zoomSpace` 함수 안에서 `stageRef` 의 현재 참조값이 존재할 때만 나머지 로직이 실행할 수 있도록 분기 처리를 해주었다.

```tsx
export default function SpaceView() {
  const stageRef = React.useRef<Konva.Stage>(null);

  const zoomSpace = (event: KonvaEventObject<WheelEvent, Konva.Node>) => {
    event.evt.preventDefault();

    if (!stageRef.current) {
      return;
    }
    
    const stage = stageRef.current;
  };

  return (
    <Stage
      width={0}
      height={0}
      ref={stageRef}
      onWheel={zoomSpace}
      draggable
    >
    </Stage>
  );
}

```

이제 본격적으로 Stage의 확대/축소 기능을 구현하기 위해 스케일을 조정해보자.

Stage는 `scaleX`와 `scaleY`로 구성되어 있다. Stage의 기본 스케일 값은 1이다. 1보다 큰 값을 사용하면 확대, 0-1 사이의 값을 사용하면 축소가 되는 원리이다.
scaleX와 scaleY가 동일한 비율로 적용되기 때문에, 현재 스케일 값으로 `scaleX` 를 가져왔다.

```tsx
const stage = stageRef.current;
const oldScale = stage.scaleX();
```

이제 현재 마우스 포인터의 위치에서 줌 기능이 동작하도록 `Stage.getPointerPosition()` 을 호출하여 현재 마우스 포인터의 좌표값을 가져왔다. `getPointerPosition()` 는 현재 `Stage` 위에서 발생한 이벤트의 마우스 위치를 `{ x, y }` 의 객체 형태로 리턴해주는 메서드다.

```tsx
const pointer = stage.getPointerPosition();

if (!pointer) {
  return;
}
```

```tsx
const newScale = event.evt.deltaY > 0 ? oldScale * scaleBy : oldScale / scaleBy;
```

`event.evt.deltaY` 는 마우스 휠을 얼마나 돌렸는지를 알 수 있는 값이다. 양수이면 휠을 아래로 돌린 것이고, 음수이면 휠을 위로 돌린 것이다.

<br />

### 최대, 최소 스케일 제한

최대/최소 스케일에 이미 도달한 뒤에는 더 이상 새로운 스케일이 적용되지 않도록 예외 처리를 추가했다.

```tsx
const MIN_SCALE = 0.5;
const MAX_SCALE = 2.5;
    
newScale = Math.max(MIN_SCALE, Math.min(MAX_SCALE, newScale));

if (newScale === oldScale) {
  return;
}
```

<br />

### 새로운 Stage 위치 찾기

```tsx
const newPosition = {
  x: pointerX - mousePointTo.x * newScale,
  y: pointerY - mousePointTo.y * newScale,
}

stage.position(newPosition);
```

사용자 입장에서 마우스 포인터를 중심으로 확대됐다가 축소되는 것처럼 보이려면, 마우스 포인터가 가리키고 있는 지점이 스케일 변경 후에도 동일한 지점에 있도록 Stage의 위치를 변경해주어야 했다.

그래서 현재 마우스 포인터가 가진 Stage 상의 상대 좌표값에 새로운 스케일을 곱한 뒤, 마우스 포인터의 절대 좌표값에서 이 값을 빼주었다.

그리고 최종적으로 `stage.position()` 을 통해 Stage를 이동시켜서 마우스 포인터가 가리키고 있던 부분이 확대/축소 후에도 같은 자리에 남아 있게 했다.

<br />

### 브라우저의 기본 스크롤 동작을 살리면서 줌 기능 구현하기

멘토링 피드백을 통해 기본 휠 동작으로 줌을 구현하면 브라우저의 기본 스크롤 동작을 살릴 수 없다는 사실을 깨달았다.

<figure class="half">
  <a href="link"><img width="300" src="https://github.com/user-attachments/assets/80c16068-63a7-4ffc-a440-4e4450b5f6f8"></a>
  <a href="link"><img width="300" src="https://github.com/user-attachments/assets/8bc288ce-bb58-4f67-bd98-6fa96c8111fc"></a>
</figure>


피그마나 엑스칼리드로우 같은 서비스를 참고해 보니 **마우스 휠 동작 + 키 조합으로 화면 줌 기능을 구현**했음을 알 수 있었다.
이에 착안해서 `ctrl` 또는 `cmd` + 스크롤을 했을 때 줌 기능이 동작하도록 수정했다.

```tsx
if (!event.evt.ctrlKey && !event.evt.metaKey) {
  return;
}
```

`metaKey`는 매킨토시에서는 Command 키, 윈도우에서는 Windows 키를 말한다. (자세한 참고는 [**[여기](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/metaKey)**](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/metaKey)에서)

휠 동작을 수행했을 때 zoomSpace 핸들러가 실행되는 부분은 기존과 동일하다.

다만 핸들러가 실행되었을 때 `ctrl` 키 또는 `meta` 키가 눌려져 있는지 확인한 후 누르지 않았다면 그대로 리턴하는 로직을 추가하여 휠과 `ctrl`, 또는 휠과 `cmd` 키가 모두 활성화되었을 때만 동작하도록 수정하였다.
