# 🌱 스크롤 후 드래그 시 좌표가 맞지 않는 문제

## 📌 상황


우리 프로젝트에서는 24시간 내의 작업 일정을 드래그앤드랍으로 등록할 수 있고, 가로 스크롤을 통해 내가 등록한 일정들을 확인할 수 있다.
이 때, 작업 일정 컨테이너를 가로 스크롤로 이동 후 컴포넌트를 드래그 하면 컴포넌트가 마우스 위치에 렌더링 되지 않는 문제가 발생했다.

https://github.com/user-attachments/assets/53d91781-a487-41cc-8179-b657de59a9c6

---

## 📌 분석

우리 프로젝트는 작업 일정 추천 어시스턴트이므로, **시간의 정확성**이 중요하다.
따라서 드래그 시 x좌표 변경 -> x좌표를 기반으로 100px당 60분으로 시간 계산 -> 시간 업데이트 -> 드래그가 끝났을 시 해당 좌표와 시간으로 서버 데이터 업데이트의 로직으로 이루어진다.

또한 작업 일정 컨테이너에 스크롤이 필요하고, 스크롤으로 보이는 시간이 바뀌며, 컨테이너 밖의 일정은 overflow hidden으로 가려져야한다.

1. 드래그 시 컴포넌트의 위치는 client와 container의 위치를 기반으로 한다.
2. 드래그 시 생성되는 DraggingItem component은 컨테이너 밖에서 렌더링되므로, 컨테이너 밖을 기준으로 position이 세팅되어 스크롤 시 변경되는 좌표값이 반영되지 않는다.
3. 따라서, 컨테이너 내부 스크롤 값(scrollLeft) 을 고려하지 않은 절대 좌표를 사용해 드래그 위치를 계산한다.
4. **컨테이너가 스크롤되면 실제로 눈에 보이는 블록의 위치는 변하지만, 드래그 시 사용하는 계산식은 여전히 스크롤 전 좌표를 기준으로 하기 때문에 마우스와 블록 사이에 오차가 발생한다.**



어떻게 해결할 수 있을까? 두가지 방법을 생각해보았다.

1. 스크롤 시 scrollOffset을 저장하여 좌표 보정
2. startDrag 시 현재 위치로 업데이트

두가지 방법을 생각해보았는데, 
1. 스크롤 시 scrollOffset을 세팅하여 좌표를 보정하는 방법은 스크롤 이벤트가 너무 많이 발생하여 성능이 좋지 않아질 것 같고,
2. startDrag 시 마우스 위치로 업데이트하고, endDrag 시 컨테이너 기반 좌표로 position을 다시 업데이트하는 방법은 번거로우며 정확성이 떨어질 것이라는 생각이 들었다.

따라서 컨테이너 내부에서 스크롤 시 onScroll event를 이용해 scrollOffset을 저장하고, 이를 기반으로 드래그 중인 아이템의 좌표를 보정하는 방법을 선택했다.

---

## 📌 해결 과정

1. 컨테이너에서 스크롤 발생 → scrollOffset 상태 갱신
2. 드래그 시작 시 → dragOffset에 scrollOffset을 반영해 마우스-블록 상대 위치 계산
3. 드래그 중 → newPosition = containerCoords + scrollOffset - dragOffset 으로 좌표 보정
4. DraggingItem과 시간 계산 모두 scrollOffset을 반영해 정상 동작
5. 드래그 종료 시 → 최종 좌표를 서버에 업데이트

### 1. 스크롤 이벤트로 scrollOffset 추적

```tsx
import { useRef, useState } from 'react';

const useContainer = () => {
  const containerRef = useRef<HTMLDivElement | null>(null);
  const [scrollOffset, setScrollOffset] = useState(0);

  return { containerRef, scrollOffset, setScrollOffset };
};

export default useContainer;

```
- 컨테이너에서 스크롤이 발생하면 scrollLeft 값을 scrollOffset으로 저장한다.
- 이후 드래그 좌표 계산 시 이 값을 활용해 보정한다.

### 2. 드래그 시작 시 offset 계산

```tsx
const handleStartDrag = useCallback(
  (e: PointerEvent, block: WorkBlockType) => {
    const rect = containerRef.current?.getBoundingClientRect();

    setDragOffset({
      x: e.clientX - (rect?.left ?? 0) + scrollOffset - block.position.x,
      y: e.clientY - (rect?.top ?? 0) - block.position.y,
    });

    setDraggingBlock(block);
    setDragPointerPosition(getContainerCoords(e));
  },
  [containerRef, getContainerCoords, scrollOffset]
);

```
- dragOffset은 마우스 클릭 지점과 블록 좌표의 차이를 계산해 저장
- 여기서 scrollOffset을 반영하여 스크롤 이후에도 마우스 기준으로 정확히 드래그가 시작

### 3. 드래그 중 좌표 계산 시 scrollOffset 보정
```tsx
const handlePointerMove = useCallback(
  (e: PointerEvent) => {
    if (!draggingBlock) return;

    const containerCoords = getContainerCoords(e);
    setDragPointerPosition(containerCoords);

    const newPosition = {
      x: containerCoords.x + scrollOffset - dragOffset.x,
      y: containerCoords.y - dragOffset.y,
    };
```
- 여기서 드래그 중 좌표(newPosition)를 계산할 때 scrollOffset을 더해줌으로써, 컨테이너 스크롤을 고려한 절대 좌표 계산
- 이 좌표를 기반으로 시간 계산 → 서버 업데이트

### 4. DraggingItem 렌더링 시 보정
```tsx

{draggingBlock && dragPointerPosition && (
  <DraggingItem
    position={{
      x: dragPointerPosition.x - dragOffset.x,
      y: dragPointerPosition.y - dragOffset.y,
    }}
  >
    <WorkCardRegister
      block={draggingBlock}
      isDragging={true}
      containerRef={containerRef}
      scrollOffset={scrollOffset}
      allBlocks={workBlocks}
      updateWorkBlocks={updateWorkBlocks}
    />
  </DraggingItem>
)}
```
- DraggingItem은 컨테이너 밖에 렌더링되기 때문에, 드래그 중 표시되는 위치 역시 scrollOffset을 반영 필요
- dragPointerPosition 자체가 scrollOffset을 고려해 갱신되므로, 여기서는 보정된 값을 그대로 사용함

---

## 📌 요약

- 문제 원인 → DraggingItem이 컨테이너 밖에 렌더링되기 때문에 스크롤 시 좌표가 어긋남.
- 해결 방법 → 컨테이너의 scrollOffset을 저장하고,
  - 드래그 시작·중·끝 모두 좌표 계산에 scrollOffset을 반영.
- 효과 → 스크롤을 해도 마우스와 블록 위치가 항상 일치하며, 시간 계산도 정확해짐.

---

## 📌 해결
