## 들어가며

웹에서 음성 기반 기능을 구현하면서, 녹음 중인 오디오를 실시간 파형 그래프로 보여주는 UI를 만들었습니다.

이 파형은 단순한 장식 요소라기보다는,
사용자가 “지금 내 목소리가 정상적으로 들어오고 있는지”를 바로 확인할 수 있게 해주는 역할에 가까웠습니다.

그래서 이 UI에서는 시각적으로 정확한 파형보다도,

* 입력이 끊기지 않고 보이는지
* 변화가 자연스럽게 이어지는지
* 화면 환경이 바뀌어도 안정적으로 유지되는지

같은 요소들이 더 중요하게 느껴졌습니다.

이런 조건들을 만족시키기 위해, 구현 과정에서 마주친 문제들과 그에 대한 정리 과정을 기록해보려 합니다.

<br />

## 실시간 파형 UI가 동시에 요구했던 것들

실시간 파형 그래프는 한 번 그리고 끝나는 UI가 아니었습니다.

* 녹음이 진행되는 동안 계속 다시 그려져야 했고
* 브라우저 렌더링 타이밍과도 맞아야 했으며
* 화면 크기나 DPR이 달라져도 크게 흐트러지지 않아야 했습니다

여기에 오디오 입력은 짧은 주기로 계속 들어오기 때문에,
렌더링 비용이 조금만 커져도 프레임 드랍으로 바로 이어질 수 있었습니다.

이런 특성 때문에, 이 파형 UI에서는
“얼마나 정확한가”보다는 **“얼마나 예측 가능하게 유지되는가”**가 더 중요하게 느껴졌습니다.

<br />

## Canvas를 선택했지만, 그대로 쓰기에는 신경 쓸 게 많았습니다

DOM 기반 그래프로도 파형을 그릴 수는 있었지만,
실시간으로 계속 갱신되는 상황에서는 Canvas 쪽이 부담을 통제하기에 수월하다고 판단했습니다.

그래서 파형 렌더링은 Canvas 2D로 시작했습니다.

다만, 막상 사용해보니 바로 몇 가지 문제가 눈에 들어왔습니다.

* 화면 리사이즈 시 캔버스 실제 픽셀 크기와 렌더링 영역이 어긋나는 문제
* DPR을 고려하지 않으면 선명도가 쉽게 깨지는 문제
* 이 처리를 컴포넌트마다 반복하게 될 것 같은 구조

Canvas 자체는 단순하지만,
대신 **해상도와 렌더링 환경에 대한 책임을 직접 챙겨야 한다**는 점이 부담으로 느껴졌습니다.

<br />

## Canvas 해상도 처리를 훅으로 분리했습니다

이 문제를 파형 컴포넌트 안에서 계속 다루기보다는,
Canvas 자체의 환경 설정을 담당하는 훅으로 분리하는 쪽이 낫겠다고 판단했습니다.

그래서 `useCanvas2D`라는 커스텀 훅을 만들었습니다.

이 훅은 다음 정도의 책임만 가집니다.

* 컨테이너 크기에 맞춰 canvas 크기 설정
* devicePixelRatio를 고려한 픽셀 버퍼 보정
* 기본적인 스케일 조정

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

이 훅을 사용한 이후에는,
파형 컴포넌트 쪽에서 Canvas 해상도나 DPR을 직접 신경 쓰지 않아도 되었습니다.

“어떻게 그릴지”보다는 **“무엇을 그릴지”에 집중할 수 있는 상태**가 되었다는 점이 가장 컸습니다.

<br />

## 실시간 렌더링 루프도 반복되는 패턴처럼 보였습니다

파형은 녹음이 끝날 때까지 계속 갱신되어야 했기 때문에,
렌더링 루프는 자연스럽게 `requestAnimationFrame`을 사용하게 되었습니다.

처음에는 컴포넌트 내부에서 rAF를 직접 관리했습니다.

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

다만 구현을 진행하다 보니,
이 패턴이 파형에만 쓰일 것 같지는 않았습니다.

Canvas를 사용하는 다른 그래프나 시각화에서도
비슷한 rAF 관리 코드가 반복될 가능성이 높아 보였습니다.

<br />

## `requestAnimationFrame` 관리도 훅으로 옮겼습니다

그래서 rAF의 생성과 정리를 담당하는 `useAnimationFrame` 훅을 따로 만들었습니다.

이 훅은

* rAF 루프를 한 번만 만들고
* 컴포넌트가 전달한 콜백을 매 프레임 실행하는 역할

정도로만 동작하도록 구성했습니다.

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

이렇게 분리한 이후에는,
파형 컴포넌트에서 렌더링 타이밍을 직접 관리하지 않아도 되었습니다.

```tsx
useAnimationFrame(() => {
  drawWaveform();
});
```

<br />

## 콜백 참조 문제는 훅 안에서 처리했습니다

rAF 루프와 실행할 콜백을 분리하면,
렌더링 과정에서 콜백 참조가 바뀔 수 있다는 점도 신경 쓰였습니다.

일반적으로는 `useCallback`으로 해결할 수 있지만,
훅을 사용하는 쪽에서 항상 이를 의식해야 하는 구조는 조금 부담스럽게 느껴졌습니다.

그래서 훅 내부에서 콜백을 `useRef`로 보관하고,
루프에서는 항상 최신 `ref.current`를 호출하도록 구성했습니다.

이 방식 덕분에,
훅을 사용하는 컴포넌트에서는 참조 안정성에 대해 크게 고민하지 않아도 되었습니다.

<br />

## 최종적으로 파형 컴포넌트는 단순해졌습니다

이런 분리를 거친 뒤,
파형 컴포넌트의 역할은 비교적 명확해졌습니다.

```tsx
const canvasRef = useRef<HTMLCanvasElement>(null);

useCanvas2D(canvasRef);

useAnimationFrame(() => {
  drawWaveform(ctx, waveformData);
});
```

* Canvas 환경 설정은 useCanvas2D가 담당하고
* 렌더링 타이밍은 useAnimationFrame이 관리하며
* 컴포넌트는 파형 데이터를 어떻게 그릴지만 결정합니다

실시간 UI에서 복잡해지기 쉬운 요소들을 바깥으로 밀어내면서,
구조적으로도 조금 더 숨 쉴 여유가 생겼다고 느꼈습니다.

<br />

## PCM 스트림은 그대로 쓰기보다, 그릴 수 있는 형태로 바꿨습니다

마이크 입력은 PCM 샘플 스트림으로 들어옵니다.
하지만 이 값을 그대로 Canvas에 옮기기에는 정보 밀도가 너무 높았습니다.

이 파형 그래프의 목적은 음질 재현보다는,

* 입력의 강약 변화
* 시간이 흐르며 이어지는 리듬

을 직관적으로 보여주는 것이었기 때문에,
PCM을 그대로 쓰기보다는 **그래프에 적합한 단위로 변환**하는 쪽을 선택했습니다.

그래서 PCM 샘플을 일정 시간 단위로 묶고,
각 구간의 에너지를 대표하는 RMS 값을 계산해 히스토리 배열로 만들었습니다.

PCM 샘플 → 시간 단위 집계 → RMS 값 히스토리

이 히스토리는 최근 값일수록 중요하다는 전제로,
그래프에서는 항상 오른쪽부터 소비됩니다.

<br />

## RMS 히스토리를 막대형 파형으로 표현했습니다

실제 렌더링은 `drawWaveform` 함수 하나에서 수행합니다.

이 함수는 오디오 처리에는 관여하지 않고,
이미 계산된 히스토리를 Canvas 좌표로 변환하는 역할만 합니다.

RMS 값은 그대로 높이로 사용하기보다는,

* 너무 작은 값은 최소 높이를 보장하고
* 너무 큰 값은 상한을 두어

UI가 과하게 흔들리지 않도록 조정했습니다.

이 값들은 음향적으로 정확한 수치라기보다는, 그래프를 읽기 쉽게 만들기 위한 표현 값에 가깝습니다.

결과적으로 파형은 PCM의 원형이라기보다는, PCM 에너지를 시간 축 위에서 읽기 쉬운 막대 형태로 재구성한 결과가 됩니다.

![speech](https://github.com/user-attachments/assets/483df25f-4420-4cdd-8b7f-9fb659160933)

<br />

## 마치며

이번 파형 그래프를 구현하면서 느낀 점은,
실시간 UI일수록 한 컴포넌트가 모든 걸 알고 있는 구조는 생각보다 빨리 부담이 된다는 점이었습니다.

Canvas 해상도, 렌더링 루프, 데이터 변환이 한 곳에 섞이기 시작하면
기능을 조금만 추가해도 전체를 다시 살펴봐야 하는 상황이 자주 생깁니다.

그래서 이번에는
“그래프를 어떻게 그릴지”보다
“그래프를 그릴 수 있는 상태를 어떻게 유지할지”를 먼저 정리보았고,

그 과정에서 훅 단위로 책임을 나누는 방식이 나름대로 도움이 되었습니다.

같은 방식이 항상 정답은 아니겠지만,
비슷한 실시간 Canvas UI를 만들 때 한 번쯤 참고해볼 수 있는 선택지로는 의미가 있지 않을까 생각합니다.
