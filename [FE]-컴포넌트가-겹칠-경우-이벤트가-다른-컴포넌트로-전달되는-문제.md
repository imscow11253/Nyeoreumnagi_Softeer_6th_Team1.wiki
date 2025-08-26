# 🛠 리사이징 이벤트 개선 및 성능 최적화

관련 PR: [[Fix] 시간 리사이즈 시 PointerUp 이벤트가 발생하지 않는 문제 해결](https://github.com/softeerbootcamp-6th/Team1-ImSnacks/pull/506)
#506

https://github.com/user-attachments/assets/acfc6238-2ea2-4b7a-afda-73a30a740233



변경 전

https://github.com/user-attachments/assets/011481ad-39ed-43c8-8e91-16c8a021a4cb



변경 후

## 📌 상황


작업 블록(work block)을 리사이징할 때 **겹치는 블록**이 있는 경우 `PointerUp` 이벤트가 현재 리사이징 중인 블록이 아닌 **겹쳐진 다른 블록**에 전달되는 문제가 있었다.

또한, 리사이징 중 **모든 블록을 업데이트**하는 방식 때문에 성능 저하 및 불필요한 렌더링이 발생했다.

이 문제를 해결하기 위해 **리사이징 이벤트 처리 로직을 전반적으로 리팩토링**하고, **리사이징 중인 블록만 별도로 관리하는 방식으로 로직을 변경하였다.**

---

## 📌 리팩토링 전 문제점

### 1. PointerUp 이벤트 버그

- 모든 블록에 `pointermove` 및 `pointerup` 이벤트를 등록하여, 리사이징 후 블록이 겹치면 이벤트가 리사이징 중인 블록이 아니라 **겹쳐진 블록**으로 전달되는 문제가 있었다.
- 결과적으로, 리사이징이 끝났음에도 `handleResizeEnd`가 호출되지 않아 **UI와 상태가 불일치**했다.

### 2. 불필요한 전체 블록 렌더링

- 리사이징 중 **모든 workBlock을 업데이트**하는 방식이었기 때문에
    - 매번 `setWorkBlocks([...])` 호출 → 불필요한 전체 렌더링 발생
    - 리사이징 시 렌더링 비용 증가 → **프레임 드랍 및 UX 저하**

### 3. 중복 이벤트 및 상태 관리 문제

- 리사이징 중인 블록과 아닌 블록 모두에게 동일한 이벤트가 등록되어 **이벤트 관리가 어려웠다.**
- 상태 변경 및 이벤트 흐름 제어가 복잡해지고, 버그 발생 가능성이 높았다.

---

## 📌 리팩토링 방향

구분 | 리팩토링 전 | 리팩토링 후
-- | -- | --
이벤트 등록 | 모든 블록에 pointerup, pointermove 등록 | 리사이징 중인 블록에만 이벤트 등록
상태 관리 | workBlocks 배열 전체를 매번 갱신 | resizingBlock 상태를 별도 관리
렌더링 방식 | 모든 블록 다시 렌더링 | 리사이징 중인 블록만 별도 드래그 계층에서 렌더링

---

## 📌 주요 변경 사항

### **1. 리사이징 상태 분리**

```tsx
const [resizingBlock, setResizingBlock] = useState<WorkBlockType | null>(null);
const [resizeDirection, setResizeDirection] = useState<'left' | 'right' | null>(null);
```

- 리사이징 중인 블록을 `resizingBlock`으로 별도 관리
- 다른 블록은 그대로 유지 → **리사이징 중 블록만 별도로 업데이트**

---

### **2. PointerUp 이벤트 개선**

```tsx
useSetPointerEvents({
  onPointerMove: handlePointerMove,
  onPointerUp: handleResizeEnd,
});
```

- `useSetPointerEvents` 훅을 활용해 **리사이징 중인 블록에만 이벤트 등록**
- 겹쳐진 블록으로 이벤트가 잘못 전달되는 문제 해결
- 리사이징이 끝나면 자동으로 이벤트 해제 → 안정적인 이벤트 흐름 확보

---

### **3. 리사이징 중 블록만 별도 렌더링**

리팩토링 전

```tsx
{workBlocks.map(block => {
   const { id, position } = block;
   return (
			<ResizableItem
				key={id}
				position={position}
				isDragging={draggingBlock?.id === id}
				handleStartDrag={e => handleStartDrag(e.nativeEvent, block)}>
				onResize={updatedBlock =>
					handleResize(updatedBlock.id, updatedBlock)
					updateWorkBlocks={updateWorkBlocks}
        />
	);
}
```

리팩토링 후

```tsx
{workBlocks.map(block => {
   const { id, position } = block;
   if (resizingId==block.id) return;
   return (
			<ResizableItem
				key={id}
				position={position}
				isDragging={draggingBlock?.id === id}
				// handleResizeStart 핸들러 부착
				handleResizeStart={(e, block, direction) =>
	        handleResizeStart(e.nativeEvent, block, direction)
        }
        />
	);
}

...

//컨테이너 밖에서 별도로 렌더링

{resizingBlock && (
  <ResizingItem
		  position={{
      x: resizingBlock.position.x - scrollOffset,
      y: resizingBlock.position.y,
    }}
      resizingBlock={resizingBlock}
      // handleResizeEnd 핸들러는 리사이징 중인 컴포넌트에만 부착
      handleResizeEnd={handleResizeEnd}
      updateWorkBlocks={updateWorkBlocks}
  />
)}
```

- 리사이징 중인 블록을 **드래그 전용 레이어**에서 별도로 렌더링
- 다른 블록들의 렌더링을 차단 → **성능 최적화**

---
## 📌 개선 효과


구분 | 리팩토링 전 | 리팩토링 후 | 개선 효과
-- | -- | -- | --
렌더링 범위 | 모든 workBlock 갱신 | 리사이징 중 블록만 갱신 | 렌더링 비용 대폭 감소
이벤트 처리 | 모든 블록에 이벤트 등록 | 리사이징 블록 전용 이벤트 | PointerUp 버그 해결
코드 복잡도 | 다수의 이벤트 흐름 중첩 | 단일 상태(resizingBlock) 관리 | 유지보수성 개선

