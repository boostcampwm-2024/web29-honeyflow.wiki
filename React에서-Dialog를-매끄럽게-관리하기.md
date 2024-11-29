# 배경

노드를 새로 생성할 때, 노드를 대표하는 이름을 사용자로부터 입력받아야 했는데, 이를 위해 임시로 `window.prompt`만을 사용해 구현해놓았다.

시간이 흘러, 이제는 자체적인 Dialog UI로 교체할 필요를 느끼게 되었다. 그런데, `window.prompt`는 너무 간단히 적용할 수 있는데, 이런 사용성을 그대로 유지하면서 Dialog UI를 구현할 수 있을까?

```ts
// so simple
const name = window.prompt("이름을 입력해주세요");
```

# 일반적으로 React에서 다이얼로그를 표시하기 위한 접근

## #1. 선언적으로 무엇이 표시될지를 표시

트리거가 되거나, 트리거 동작을 포함하는 컴포넌트에서 JSX에 다이얼로그 관련 내용을 함께 포함

```jsx
<Dialog>
  <DialogTrigger>Open</DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Are you absolutely sure?</DialogTitle>
      <DialogDescription>
        This action cannot be undone. This will permanently delete your account
        and remove your data from our servers.
      </DialogDescription>
    </DialogHeader>
  </DialogContent>
</Dialog>
```

**장점**

- 명시적이고, 가독성이 좋음: 트리가 복잡해지는 것과 별개로, 관련된 부분에 관련 로직이 모두 드러나므로 익숙지 않은 사람이 읽기 더 수월할 수 있음
- 다이얼로그가 오픈되는 상태를 조금 더 디테일하게 다루기 유리할 것 같음
- 해당 컴포넌트가 완전히 독립적으로 동작할 수 있음 → 외부 컨텍스트에 의존하지 않기 때문

**단점**

- 비슷한 구조와 기능의 다이얼로그를 쓸 때마다 코드의 중복이 많아지고 흩어져 있어 관리하기 어려울 수 있음
- JSX 트리에 사용되지 않는 다이얼로그 자체가 항상 존재 → 대부분의 경우 문제 없지만, 성능에 민감한 경우 불필요한 리소스 낭비가 될 수 있을 듯

→ 다이얼로그가 많이 사용되지 않거나, 해당 컴포넌트에서만 사용되는 특별한 로직이 있는 경우에 적합할 듯

## #2. 메인 렌더링 트리와 별개로, 훅을 통해 인라인 컴포넌트 전달

```tsx
const { openDialog } = useDialog();

return (
  <div>
    <button onClick={() => openDialog(<p>This is a dynamic dialog</p>)}>
      Open Dialog
    </button>
  </div>
);
```

**장점**

- 중앙에서 통합적으로 관리할 수 있음 → 여러 트리거 컴포넌트에서 접근하거나 재사용하기 수월
- 동적 JSX 삽입 → 필요할 때만 JSX 트리에 포함
- 유연성 → 트리 구조와 분리되어 동작하므로 어디서든 간단히 다이얼로그를 트리거할 수 있음

**단점**

- 훅과 컨텍스트를 사용하므로 최초에 구현할 때 복잡해질 수도
- 트리거하는 곳과, 실제 렌더링되는 곳이 달라 추적이 어려울 듯
- 최초에 설계를 면밀히 하지 않으면 확장하기 어려울 듯

→ 다이얼로그가 공통적으로 많이 사용되거나, 대규모 앱에서 중앙 관리가 필요한 경우가 적합할 듯

# 흠.. window.prompt처럼 더 단순하게 쓸 순 없을까?

Context와 훅을 사용해서 명령적으로 사용하면서도, React 구조에서 조금 벗어나게 사용하면 어떨까?

**전역 상태로서 렌더링해야 할 데이터들을 보관**하고, 이에 반응하여 특정 렌더 트리에 데이터가 삽입되고, (폼이 있다면) 그 결과만 `window.prompt`에서처럼 반환하는 흐름을 가질 수 있음 좋을 것 같다.

### 와! useSyncExternalStore

외부 스토어를 직접 구현하기 정말 좋은, 내가 좋아하는 리액트의 훅이다.

[[동시 편집 그래프 구현하기 (feat. Y.js, React)](https://www.notion.so/feat-Y-js-React-3de397fc9b3c44a696a5d1169a0b25c4?pvs=21)](https://www.notion.so/feat-Y-js-React-3de397fc9b3c44a696a5d1169a0b25c4?pvs=21) 

위 글에서도, yjs의 반응성과 React의 렌더링 로직을 동기화하는 데 이 훅을 사용했다.

우선, 다음과 같이 전역적으로 subscriber 목록과, prompt 띄워야 할 contents 변수를 선언해주고 이를 업데이트하고 subscriber에 알려주는 함수들도 선언해주었다.

```tsx
const subscribers = new Set<() => void>();
let promptContents: {
  open: boolean;
  title?: ReactNode;
  description?: ReactNode;
  fields?: PromptField<string>[];
  onSubmit?: (data: Record<string, string>) => void;
  onCancel?: () => void;
} = {
  open: false,
};

function setPrompt(update: Omit<typeof promptContents, "open">) {
  promptContents = { ...update, open: true };
  subscribers.forEach((fn) => fn());
}
```

그리고, 실제 렌더될 위치에 대해서는 `PromptDialogRenderer`라는 컴포넌트를 선언해주었다.

이 안에서, `useSyncExternalStore` 훅을 사용해서 앞서 선언해놓았던 전역 변수의 subscribers에 포함될 수 있도록 해주었다. 이제, 전역 변수 중 컨텐츠가 업데이트되면 이 컴포넌트 자체가 재렌더링되며 다이얼로그가 보이게 되는 것이다!

```tsx
export function PromptDialogRenderer() {
  const getSnapshot = () => promptContents;

  const data = useSyncExternalStore((onStoreChange) => {
    subscribers.add(onStoreChange);
    return () => {
      subscribers.delete(onStoreChange);
    };
  }, getSnapshot);

  const handleSubmit: FormEventHandler<HTMLFormElement> = (e) => {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);
    const data: Record<string, string> = {};
    formData.forEach((value, key) => {
      data[key] = value.toString();
    });

    promptContents.onSubmit?.(data);
    closePrompt();
  };
  
  // ...
}
```

그리고, 마지막으로 실제 이용할 수 있는 함수를 제공해주면,

```tsx
export async function prompt<NS extends string>(
  title: ReactNode | undefined,
  description: ReactNode | undefined,
  ...fields: PromptField<NS>[]
) {
  return new Promise<Record<NS, string>>((resolve, reject) => {
    setPrompt({
      title,
      description,
      fields,
      onSubmit: resolve,
      onCancel: reject,
    });
  });
}
```

이런 식으로, `window.prompt` 수준으로 간단히 활용할 수 있도록 해주었다.

```tsx
const { name, hello } = await prompt(
  "제목",
  "콘텐츠",
  {
    name: "name",
    label: "이름",
  },
  {
    name: "hello",
    label: "헬로",
  },
);
```

<image src="https://github.com/user-attachments/assets/6224af1c-67ee-48bd-b1fe-0e4b015d15f6" width="512" />

끝.