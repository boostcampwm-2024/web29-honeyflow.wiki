## Canvas 라이브러리 도입 이유

1. svg, 혹은 HTML 요소를 통해서 도형과 애니메이션을 표시했을 시 성능상 저하가 예상되고, 안정성있는 서비스를 만드는 것이 어려울 것이라는 팀원들의 공통된 의견이 있었습니다.
2. Canvas API를 학습하여 직접 구현하는 것은 난이도가 높고, 짧은 프로젝트 기간 내 현실적인 어려움이 있습니다. 따라서 Canvas 라이브러리를 사용하기로 결정하였습니다.

## 고려 사항

1. 사용자가 적지 않고, 유지보수가 지속적으로 이루어지는 라이브러리
2. 인터랙션과 애니메이션 적용에 있어서 자유도가 높음
3. 쉽게 배울 수 있을 것 (문서화가 잘되어있어야함)
4. React 환경에 적용이 가능할 것

## 조건에 맞는 라이브러리 후보 선정

- `Konva` : 빈번한 업데이트와 복잡한 애니메이션 처리에 적합.
- `Fabric.js` : 객체 지향 모델로 직관적으로 관리 가능.

## 라이브러리 비교

### 코드 스타일 비교 (사각형 생성 시나리오)

React 환경에서 인터랙션이 가능한 사각형을 구현하는 예제코드 비교

`Konva`

```tsx
import React from 'react';
import { Stage, Layer, Rect } from 'react-konva';

const KonvaCanvas = () => {
  const [rectProps, setRectProps] = React.useState({
    x: 50,
    y: 50,
    width: 100,
    height: 100,
    fill: 'green',
    draggable: true,
    rotation: 0
  });

  const handleTransform = (e) => {
    const node = e.target;
    setRectProps({
      ...rectProps,
      x: node.x(),
      y: node.y(),
      rotation: node.rotation(),
      width: node.width() * node.scaleX(),
      height: node.height() * node.scaleY(),
    });
    node.scaleX(1);
    node.scaleY(1);
  };

  return (
    <Stage width={window.innerWidth} height={window.innerHeight}>
      <Layer>
        <Rect
          {...rectProps}
          onTransformEnd={handleTransform}
          onDragEnd={handleTransform}
        />
      </Layer>
    </Stage>
  );
};

export default KonvaCanvas;

```

`Fabric.js`

```tsx
import React, { useEffect, useRef } from 'react';
import { fabric } from 'fabric';

const FabricCanvas = () => {
  const canvasRef = useRef(null);

  useEffect(() => {
    const canvas = new fabric.Canvas(canvasRef.current, {
      width: window.innerWidth,
      height: window.innerHeight,
    });

    const rect = new fabric.Rect({
      left: 50,
      top: 50,
      fill: 'green',
      width: 100,
      height: 100,
      angle: 0,
    });
    rect.set({ selectable: true });
    canvas.add(rect);

    rect.on('modified', () => {
      console.log('Updated rectangle position:', rect.left, rect.top);
    });

    return () => {
      canvas.dispose();
    };
  }, []);

  return <canvas ref={canvasRef} />;
};

export default FabricCanvas;

```

- `Konva` : Rect 컴포넌트를 통해 구현 (react-konva 사용)
- `Fabric.js` : `useRef` 사용하여 DOM에 접근. 캔버스에 rect 객체를 추가하여 구현
    - `useState` 훅을 통해서 상태로써 관리하는 방법도 있음.
    - `const [canvas, setCanvas] = useState<fabric.Canvas | null>(null);`

React를 사용하는 프로젝트에서 Konva가 더욱 컴포넌트 주도적인 개발을 가능하게 한다. 따라서 확장성있는 개발이 가능하지만, 컴포넌트 렌더링과 같은 최적화 부분에서 신경을 써야할 것으로 보인다.

### npm trends 비교

![스크린샷 2024-11-05 오후 11 56 50](https://github.com/user-attachments/assets/b1884d47-fdda-4ec0-b446-023353a4981e)

- Konva의 다운로드 수가 fabric보다 2배가량 높다.

### 문서화

- fabric과 konva 모두 문서화가 잘 이루어져있다.
- Konva의 경우가 비교적 직관적으로 보인다. 각 프레임워크에 맞춘 튜토리얼을 제공하고 있다.

### 번들 사이즈

- konva 1.39MB
- **react-konva 63.6KB**
- fabric 2.6MB

### 코드 스타일 비교 2 (free drawing 시나리오)

```jsx
// konva

import { useEffect, useRef, useState } from "react";
import styled from "styled-components";
import Konva from "konva";

export default function KonvaCanvas() {
  const stageRef = useRef<Konva.Stage | null>(null);
  const layerRef = useRef<Konva.Layer | null>(null);
  const lastLineRef = useRef<Konva.Line | null>(null);

  const [isPainting, setIsPainting] = useState(false);
  const [lineColor, setLineColor] = useState<string>("#f80000");
  const [lineWidth, setLineWidth] = useState<number>(10);

  //  function
  const startPaint = () => {
    if (!stageRef.current || !layerRef.current) return;

    setIsPainting(true);
    const pos = stageRef.current.getPointerPosition();
    if (pos) {
      const newLine = new Konva.Line({
        stroke: lineColor,
        strokeWidth: lineWidth,
        globalCompositeOperation: "source-over",
        lineCap: "round",
        lineJoin: "round",
        points: [pos.x, pos.y, pos.x, pos.y],
      });
      layerRef.current.add(newLine);
      lastLineRef.current = newLine;
    }
  };

  const paint = (e: React.MouseEvent<HTMLDivElement, MouseEvent>) => {
    if (!isPainting || !stageRef.current || !lastLineRef.current) return;

    e.preventDefault();
    e.stopPropagation();
    const pos = stageRef.current.getPointerPosition();
    if (pos) {
      const newPoints = lastLineRef.current.points().concat([pos.x, pos.y]);
      lastLineRef.current.points(newPoints);
      layerRef.current?.batchDraw();
    }
  };

  const stopPaint = () => {
    setIsPainting(false);
  };

  useEffect(() => {
    const stage = new Konva.Stage({
      container: "mainCanvas",
      width: window.innerWidth,
      height: window.innerHeight,
    });
    const layer = new Konva.Layer();
    stage.add(layer);
    stageRef.current = stage;
    layerRef.current = layer;
  }, []);

  return (
    <Container>
      <div
        id="mainCanvas"
        onMouseDown={() => startPaint()}
        onMouseMove={(e) => paint(e)}
        onMouseUp={() => stopPaint()}
      />
    </Container>
  );
}
```

```jsx
// fabric

import { useEffect, useRef, useState } from "react";
import styled from "styled-components";
import { fabric } from "fabric";

export default function FabricCanvas() {
  const fabricRef = useRef<any>(null);

  const [lineColor, setLineColor] = useState<string>("#f80000");
  const [lineWidth, setLineWidth] = useState<number>(10);

  useEffect(() => {
    const canvas = new fabric.Canvas("c", {
      isDrawingMode: true,
    });
    fabricRef.current = canvas;

    // canvas setting
    canvas.setWidth(window.innerWidth);
    canvas.setHeight(window.innerHeight);
    fabric.Object.prototype.cornerStyle = "circle";
    canvas.freeDrawingBrush = new fabric["PencilBrush"](canvas);

    if (canvas.freeDrawingBrush) {
      const brush = canvas.freeDrawingBrush;
      brush.color = lineColor;
      brush.width = lineWidth;
    }

    return () => {
      canvas.dispose();
    };
  }, []);

  return (
    <Container>
      <div>
        <canvas id="c" ref={fabricRef} />
      </div>
    </Container>
  );
}
```

freedrawing 시나리오에서는 fabricjs가 직관적이고 간단한 코드로 구현가능하다.

### 커뮤니티 의견

- konva
    - react 생태계 친화적, 검증된 안정성(타입 지원)
    - `반응형` `이벤트 버블링`과 같은 편의 기능 지원
- fabricjs
    - 빠른 적용이 필요할 때 적합. (비교적 쉬운 학습 난이도)
    - 내장 기능, 필터, 애니메이션을 많이 제공함.

React 환경에 초점을 맞추느냐가 주요 고려 대상이 된다. Konva는 컴포넌트 형식으로 캔버스를 관리할 수 있어서 확장과 안정성에서 유리하다. 다만 단순한 캔버스 기능을 구현하고자 하는 경우에는 fabric이 유리할 수 있다.

## 🏷️ References

https://dev.to/lico/react-comparison-of-js-canvas-libraries-konvajs-vs-fabricjs-1dan
https://devysi0827.tistory.com/101
https://konvajs.org/docs/react/index.html
http://fabricjs.com/docs/
https://konvajs.org/docs/react/Simple_Animations.html
https://konvajs.org/docs/react/Complex_Animations.html
http://fabricjs.com/animation-easing