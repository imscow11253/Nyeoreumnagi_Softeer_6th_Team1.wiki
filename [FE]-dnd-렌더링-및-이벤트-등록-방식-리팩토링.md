# 🛠 DnD 시 버벅임 문제

## 📌 상황

api를 연동, 충돌 감지 후 이동 로직을 추가한 이후로 드래그 시 버벅임이 잦아져 UX가 좋지 않은 문제가 있었다.

관련 PR: https://github.com/softeerbootcamp-6th/Team1-ImSnacks/pull/456 #456

https://github.com/user-attachments/assets/cf8eebf1-d920-4eb8-ba51-78866d63c149

변경 전

https://github.com/user-attachments/assets/b57708a7-c211-41a7-b09c-79ce2154177f

변경 후

---

## 📌 예상 원인

### 1. 불필요한 전체 블록 렌더링

- 드래그 중인 블록의 위치를 업데이트 하기 위해 전체 블록 리스트를 초단위로 setState로 업데이트하고, 드롭이 가능한 위치를 드래그할 때 마다 함께 계산하여 이 과정에서 연산량이 너무 많은 것이라고 예상되었다.
    - 드래그 할 때 마다 전체 배열 업데이트: n
        - 모든 블록과 충돌 여부를 계산: n
            - 충돌 시 주변에 이동 가능한 위치를 브루트포스로 계산: 500 (그 이상으로 넘어갈 시,  error throw)
            - ⇒ 드래그 시 마다 n^2*500의 연산이 수백번 일어남
- ⇒ 드래그 중인 블록을 draggingBlock으로 상태에 저장하여 해당 상태만 move 시 마다 업데이트 하였고, 드롭 가능한 위치는 드래그가 끝났을 때 1회만 계산하는 방식으로 변경하여 드래그 시 상태가 잦게 변경되는 문제 해결

### 2. ContextAPI에 구독하는 상태가 너무 많음

- 작업을 생성했을 때 타임라인에 작업을 추가하기 위해, 분리되어있는 두 컴포넌트의 상태를 ContextAPI로 공유했는데, containerRef, scrollOffset, workBlocks 등 구독되어있는 상태가 너무 많아 리렌더링이 자주 일어나는 것이 아닌가 예상
- ⇒  ContextAPI로 인해 리렌더링이 잦아지는 것 같아, 공유되던 상태를 하나의 컴포넌트(workContainer) 내부로 이동 시켰는데 유의미한 차이는 없었으며 오히려 부모 컴포넌트의 상태가 하나 바뀌면 내부의 다른 자식 컴포넌트들이 다 렌더링되어, 오히려 렌더링이 더 늘어났다.

### 3. 중복 이벤트 및 상태 관리 문제

- 리사이징 중인 블록과 아닌 드래그 중인 블록 모두에게 동일한 이벤트가 등록되어 **이벤트 관리 어려움**
- 상태 변경 및 이벤트 흐름 제어가 복잡해지고, 버그 발생 가능성이 높았다.
- ⇒ 이벤트를 분리하고 드래그 이벤트는 컴포넌트가 클릭되었을 때, 리사이즈 이벤트는 컴포넌트 가장자리의 리사이즈 핸들을 클릭했을 때만 등록되도록 수정

---

## 📌 리팩토링 방향
구분 | 리팩토링 전 | 리팩토링 후
-- | -- | --
상태 관리 | workBlocks 배열 전체를 매번 갱신 | draggingBlock 상태를 별도 관리
이벤트 등록 | 전체 모든 블록에 pointerDown, pointerup 이벤트를 등록 | 모든 블록에 pointerDown 이벤트를 등록하고, 드래그 중인 블록에만 pointerup, pointermove 이벤트 등록
렌더링 방식 | 모든 블록 다시 렌더링 | 드래그 중인 블록만 별도 렌더링

---

## 📌 변경된 로직

- 사용자가 블록을 누름 → `handleStartDrag` 호출(초기 오프셋 저장).
- 포인터 이동 → `handlePointerMove`가 계속 호출되어 블록의 위치를 스냅하면서 `draggingBlock` 갱신(뷰에서 실시간으로 이동/시간 표시).
- 포인터 뗌 → `handleEndDrag`로 충돌 검사/범위 검사:
    - 범위 밖: 원래 자리로 되돌림(애니메이션).
    - 범위 안: 충돌 해결 → UI 애니메이션 → 서버 업데이트.

## 📌 주요 변경 사항

### **1. 드래깅 상태 분리**

```tsx
// 드래그 중인 블록 상태 저장
const [draggingBlock, setDraggingBlock] = useState<WorkBlockType | null>(
    null
  );
  
//컨테이너 외부 뷰포트를 기준으로 렌더링 시에만 사용하는 위치, scrollOffset 보정 x
const [dragPointerPosition, setDragPointerPosition] =
    useState<Position | null>(null);
```

- 드래그 중인 블록을 `draggingBlock`으로 별도 관리
- 다른 블록은 그대로 유지 → **리사이징 중 블록만 별도로 업데이트**

---

### **2. PointerUp 이벤트 개선**

```tsx
useSetPointerEvents({
  onPointerMove: handlePointerMove,
  onPointerUp: handleResizeEnd,
});
```

- `useSetPointerEvents` 훅을 활용해 드래그 **중인 블록에만 이벤트 등록**
- 겹쳐진 블록으로 이벤트가 잘못 전달되는 문제 해결
- 리사이징이 끝나면 자동으로 이벤트 해제 → 안정적인 이벤트 흐름 확보

---

### **3. 드래그 중인 블록만 별도 렌더링**

- 다른 블록들은 상태 업데이트를 막고, 드래깅 중인 블록만 별도로 렌더링

```tsx
<div css={S.RightMaskGradientWrapper(scrollOffset)}>
            {workBlocks.map(block => {
              const { id, position } = block;
              if (resizingBlock?.id === id) return;

              return (
                <DraggableItem
                  key={id}
                  position={position}
                  isDragging={draggingBlock?.id === id}
                  handleStartDrag={e => handleStartDrag(e.nativeEvent, block)}
                >
                  <WorkCardRegister
                    block={block}
                    resizingBlock={resizingBlock}
                    isDragging={false}
                    onDelete={() => removeWorkBlock(id)}
                    handleResizeStart={(e, block, direction) =>
                      handleResizeStart(e.nativeEvent, block, direction)
                    }
                    handleResizeEnd={handleResizeEnd}
                    containerRef={containerRef}
                    scrollOffset={scrollOffset}
                    allBlocks={workBlocks}
                    updateWorkBlocks={updateWorkBlocks}
                  />
                </DraggableItem>
              );
            })}
            ...
          </div>
        </div>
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

### 4. 이벤트 핸들러

- `handleStartDrag` → 드래그 시작(포인터와 블록의 오프셋 계산, 로컬 상태 저장)
- `handlePointerMove` → 포인터 이동에 따라 블록 위치(및 시간)를 실시간으로 갱신(그리드 스냅 적용)
- `handleEndDrag` → 드래그 종료: 컨테이너 바깥이면 원상 복귀, 안쪽이면 충돌 해결 후 애니메이션 및 서버 업데이트
- `useSetPointerEvents`로 전역 포인터 이벤트(이동/업) 연결, `useBlocksTransition`으로 블록 재배치 애니메이션 처리

---

## 📌 개선 효과

구분 | 리팩토링 전 | 리팩토링 후 | 개선 효과
-- | -- | -- | --
렌더링 범위 | 모든 workBlock 갱신 | 드래그 중 블록만 갱신 | 렌더링 비용 대폭 감소
이벤트 처리 | 모든 블록에 이벤트 등록 | 드래그 블록 전용 이벤트 |  
코드 복잡도 | 다수의 이벤트 흐름 중첩 | 단일 상태(resizingBlock) 관리 | 유지보수성 개선


<!-- notionvc: 3130b256-c250-4584-b300-42f3004cd13e -->
