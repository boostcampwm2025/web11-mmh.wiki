## 들어가며

웹 환경에서 음성 기반 기능을 개발하며, 녹음 중 실시간으로 오디오 파형을 시각화하는 UI를 구현했습니다.

이 파형 그래프는 단순한 장식 요소가 아니라, 사용자가 지금 말하고 있는 소리가 정상적으로 입력되고 있는지, 강약과 리듬이 어떻게 흘러가고 있는지를 즉각적으로 확인하게 해주는 핵심 UI였습니다.

이번 글에서는 실시간 오디오 파형을 브라우저에서 안정적으로 렌더링하기 위해 어떤 문제를 마주했고, 그 문제를 어떻게 구조적으로 정리했는지를 이야기합니다.

<br />

## **실시간 파형은 생각보다 많은 것을 동시에 요구했습니다**

파형 그래프는 한 번 그려지고 끝나는 UI가 아닙니다. 녹음이 진행되는 동안 계속 갱신되어야 하고,

브라우저 렌더링 타이밍과도 맞아야 하며, 다양한 화면 해상도와 리사이즈 상황에서도 일관된 품질을 유지해야 했습니다.

여기에 더해,오디오 입력은 짧은 주기로 계속 들어오기 때문에 렌더링 비용이 조금만 커져도 프레임 드랍으로 바로 이어질 수 있었습니다.

즉, 실시간 파형은 정확함보다 **안정성과 예측 가능성**이 더 중요한 UI였습니다.

<br />

## **Canvas는 자연스러운 선택이었지만, 그대로 쓰기에는 거칠었습니다**

DOM 기반 그래프로도 파형을 그릴 수는 있었지만, 실시간으로 계속 갱신되는 시각화에서는 Canvas 쪽이 성능 특성과 비용을 통제하기에 더 적합했습니다.

그래서 파형 렌더링은 Canvas 2D 기반으로 구현했습니다. 하지만 Canvas를 바로 쓰기 시작하자,

금방 몇 가지 문제가 드러났습니다.

- 화면 리사이즈 시 캔버스 크기와 실제 렌더링 영역이 어긋났습니다.
- 이 로직을 컴포넌트마다 직접 처리하면 중복 코드가 빠르게 늘어날 것 같았습니다.

Canvas는 강력하지만, 그만큼 다뤄야 할 저수준 책임도 많다는 점을 다시 체감했습니다.

<br />

## 그래서 Canvas 해상도 처리를 훅으로 분리했습니다

이 문제를 해결하기 위해, Canvas 리사이즈와 해상도 보정을 담당하는 **useCanvas2D라는 커스텀 훅**을 먼저 만들었습니다.

useCanvas2D는 다음 책임을 가집니다.

- 컨테이너 크기에 맞춰 canvas 엘리먼트를 자동으로 리사이즈합니다.
- DPR을 고려해 실제 픽셀 버퍼 크기를 조정합니다.
- 어떤 화면 환경에서도 동일한 선명도로 렌더링되도록 보정합니다.

```tsx
function useCanvas2D(canvasRef: RefObject<HTMLCanvasElement>) {
  useLayoutEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;

    const dpr = window.devicePixelRatio || 1;
    const rect = canvas.getBoundingClientRect();

    canvas.width = rect.width * dpr;
    canvas.height = rect.height * dpr;

    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    ctx.scale(dpr, dpr);
  }, []);
}
```

이 훅을 도입한 이후, 파형 컴포넌트에서는 Canvas 해상도나 DPR을 직접 신경 쓸 필요가 없어졌습니다. “무엇을 그릴지”에만 집중할 수 있는 구조가 만들어졌습니다.

```tsx
const canvasRef = useRef<HTMLCanvasElement>(null);
useCanvas2D(canvasRef);
```

<br />

## 실시간 렌더링 루프 역시 반복되는 패턴이었습니다

파형은 녹음 중 계속 갱신되어야 했기 때문에, 렌더링 루프는 브라우저 렌더링 타이밍과 동기화되는 방식이 필요했습니다. 

자연스럽게 requestAnimationFrame(rAF)을 사용하게 되었고, 초기에는 컴포넌트 내부에서 rAF 등록과 해제, 콜백 실행 로직을 직접 관리했습니다.

```tsx
useEffect(() => {
  let rafId: number;

  const render = () => {
    drawWaveform();
    rafId = requestAnimationFrame(render);
  };

  rafId = requestAnimationFrame(render);
  return () => cancelAnimationFrame(rafId);
}, []);

```

하지만 구현을 진행하면서, 이 패턴이 파형에만 국한되지 않을 것이라는 점이 분명해졌습니다. 이후 다른 Canvas 기반 그래프에서도 동일한 rAF 루프 관리가 필요해질 가능성이 컸습니다.

<br />

## **requestAnimationFrame 관리도 훅으로 끌어냈습니다**

rAF 생명주기와 실행을 담당하는 **useAnimationFrame 커스텀 훅**을 분리했습니다. 

이 훅은 rAF 루프의 생성과 정리를 전담하고, Canvas를 사용하는 컴포넌트는 렌더링 타이밍 관리에서 벗어나 “현재 프레임에 무엇을 그릴지”만 정의하도록 설계했습니다. 

```tsx
function useAnimationFrame(callback: () => void) {
  const callbackRef = useRef(callback);

  useEffect(() => {
    callbackRef.current = callback;
  }, [callback]);

  useEffect(() => {
    let rafId: number;

    const loop = () => {
      callbackRef.current();
      rafId = requestAnimationFrame(loop);
    };

    rafId = requestAnimationFrame(loop);
    return () => cancelAnimationFrame(rafId);
  }, []);
}

```

그 결과 파형 컴포넌트의 책임은 눈에 띄게 줄었고, 렌더링 관련 코드의 재사용성도 함께 높아졌습니다.

```tsx
useAnimationFrame(() => {
  drawWaveform();
});
```

<br />

## **콜백 참조 문제는 훅 내부에서 해결했습니다**

useAnimationFrame을 만들면서 rAF 루프와 실행할 콜백을 분리할 경우, 렌더링마다 콜백 참조가 바뀔 수 있다는 문제가 있었습니다. 

일반적으로는 useCallback으로 해결할 수 있지만, 훅 사용자가 이를 항상 인지해야 하는 구조는 실수를 유발할 가능성이 크다고 판단했습니다.

그래서 훅 내부에서 실행할 콜백을 useRef에 저장하고, rAF 루프에서는 항상 최신 ref.current를 호출하도록 구현했습니다.

이 방식으로 훅을 사용하는 쪽에서는 참조 안정성을 별도로 고민하지 않아도 되었고, rAF 루프는 한 번만 생성된 상태에서 항상 최신 렌더링 로직을 실행할 수 있게 되었습니다.

<br />

## **결과적으로 파형 컴포넌트는 훨씬 단순해졌습니다**

최종적인 파형 컴포넌트의 역할은 명확해졌습니다.

```tsx
const canvasRef = useRef<HTMLCanvasElement>(null);

useCanvas2D(canvasRef);

useAnimationFrame(() => {
  drawWaveform(ctx, waveformData);
});
```

- Canvas 해상도와 DPR 문제는 useCanvas2D가 처리하고
- 렌더링 타이밍은 useAnimationFrame이 관리하며
- 컴포넌트는 파형 데이터를 어떻게 그릴지만 결정합니다

실시간 UI에서 얽히기 쉬운 문제들을 기반 훅으로 분리하면서, 구조는 훨씬 단순해졌습니다.

<br />

## PCM 스트림을 그대로 그리지 않고, “그릴 수 있는 단위”로 바꿨습니다

마이크 입력은 PCM 숫자 스트림으로 들어옵니다. 이 값들은 시간 순서대로 이어진 샘플들이지만, 그대로 Canvas에 옮기기에는 정보 밀도가 너무 높습니다.

파형 그래프의 목적은 음질 재현이 아니라, **시간에 따른 강약 변화와 입력 흐름을 보여주는 것**이었기 때문에

PCM을 그대로 쓰기보다는 “그래프에 적합한 형태”로 변환하는 과정이 필요했습니다. 그래서 입력 PCM은 일정 시간 단위로 묶고, 각 구간의 에너지를 대표하는 값(RMS)을 계산해

다음과 같은 형태의 히스토리 배열로 만들었습니다.

```
PCM 샘플들 → (시간 단위로 집계) → RMS 값 배열(history)
```

이 `history` 배열은 “최근 값일수록 중요하다”는 전제를 가지고, 그래프에서는 항상 오른쪽부터 왼쪽으로 소비됩니다.

<br />

## RMS 히스토리를 막대형 파형으로 매핑했습니다

실제 렌더링은 `drawWaveform` 함수 하나에서 수행합니다. 이 함수는 PCM이나 오디오 처리에는 전혀 관여하지 않고, 이미 계산된 `history` 값을 **Canvas 좌표와 크기로 변환**하는 역할만 합니다.

```tsx
const idxFromRight = history.length -1 - i;
const amp = history[idxFromRight];
```

히스토리의 마지막 값이 가장 최근 입력이므로, 이를 Canvas의 오른쪽에 배치합니다.

각 RMS 값은 그대로 높이로 쓰지 않고, Canvas 높이를 기준으로 시각적으로 보이도록 스케일링합니다.

```tsx
const maxAmplitude = h *0.6;
const newAmp = amp * maxAmplitude *6;
const finalAmp = Math.max(Math.min(newAmp, maxAmplitude),4);
```

여기서 중요한 점은, 이 값들이 음향적으로 “정확한 수치”라기보다는 **그래프 가독성을 위한 표현 값**이라는 점입니다.

- 너무 작은 값은 최소 높이를 보장해 “입력이 있다”는 신호를 유지하고
- 너무 큰 값은 상한을 두어 UI가 깨지지 않게 했습니다

막대는 오른쪽에서 왼쪽으로 일정 간격으로 배치되며, 화면 밖으로 나가는 순간 루프를 종료해 렌더링 비용을 제한합니다.

```tsx
const x = w - i * (barWidthPx + barGapPx) - barWidthPx;
if (x + barWidthPx <0)break;
```

결과적으로 파형은 “PCM의 원형”이 아니라, PCM 에너지를 시간 축 위에서 읽기 쉬운 막대 형태로 재구성한 결과물이 됩니다.

![speech](https://github.com/user-attachments/assets/483df25f-4420-4cdd-8b7f-9fb659160933)

<br />

## 마치며

이번 파형 그래프 구현에서 얻은 가장 큰 교훈은 실시간 UI일수록 “한 컴포넌트가 모든 걸 아는 구조”를 피해야 한다는 점이었습니다. Canvas 해상도, 렌더링 루프, 데이터 계산이 한 곳에 섞이기 시작하면 유지보수와 확장이 빠르게 어려워집니다.

그래서 이번에는 그래프를 그리는 로직보다 **그래프를 그리기 위한 기반을 먼저 정리하는 선택**을 했고, 그 결과 파형 그래프는 기능 추가나 다른 시각화로 확장하더라도 비슷한 패턴으로 계속 가져갈 수 있는 기반이 되었습니다.

<br />
