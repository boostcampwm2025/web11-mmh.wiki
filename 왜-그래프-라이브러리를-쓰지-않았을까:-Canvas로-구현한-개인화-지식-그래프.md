## 1. 우리 프로젝트에서 해결하려고 한 문제는 무엇인가

프로젝트에서 주요한 가치 중 하나인 “지식 구조화 및 시각화”를 사용자에게 효과적으로 제공하고자 하였습니다.

CS 관련 질문을 반복적으로 학습하다 보면 다양한 키워드가 축적되지만, 이들이 어떤 맥락과 관계로 연결되는지 사용자가 직관적으로 파악하기 어렵다는 문제가 있었습니다. ****이때 해당 키워드들이 어떤 연관관계로 묶이는지 사용자에게 제공하고자 하였습니다. Obsidian의 Graph view에서 아이디어를 착안하여 사용자에게 이러한 관계를 보여주는 그래프뷰를 제공하고자 하였습니다.

사용자 인터렉션(줌, 호버, 드래그)를 효과적으로 제공해주며 시각적으로 각 키워드와 질문별로 구분이 될 수 있어야한다는 목표를 두고 위 가치를 풀어가고자 하였습니다.

## 2. 그래프 라이브러리 vs Canvas: 우리 프로젝트에서의 선택

직접 구현하기 전 프로토타입을 통해 여러 그래프뷰 구현 방법에 대한 탐색을 진행하였습니다. 진행한 실험은 4가지입니다. 

1. SVG 기반 직접 구현 방법
2. D3.js 라이브러리 기반 구현 방법
3. react-force-graph-2d 라이브러리 기반 구현 방법
4. Canvas 기반 직접 구현 방법

D3.js와 Canvas 기반 직접 구현 방법 두 가지를 후보군으로 정하고 각종 측정을 하며 실험을 진행하였습니다.

프로젝트의 그래프뷰에서 핵심 요구는 “그래프가 커져도 부드러운 인터렉션”입니다.
Chrome 개발자도구의 Performance 탭에서 프레임 측정을 했을 때 D3 라이브러리의 초기 로딩 성능 및 마우스 드래그 성능이 Canvas로 직접 구현을 하였을 때보다 측정 지표가 좋게 나타났습니다. 또한 육안으로 보기에도 Canvas 직접 구현 방식이 더 부드러워보이는 느낌을 받았습니다.
따라서 위와 같은 실험을 통해 Canvas 구현이 D3보다 프레임 안정성이 좋다는 결론을 내리게 되었습니다.

- D3 라이브러리 초기 로딩 성능
<img width="1244" height="638" alt="image" src="https://github.com/user-attachments/assets/bbac555f-e5fa-4d7b-ab66-a13b9b1448e7" />

- D3 마우스 드래그 성능
<img width="1280" height="618" alt="image" src="https://github.com/user-attachments/assets/038b25ee-8803-4f01-85aa-1ca0eaabe465" />

- canvas 직접 구현 초기 로딩 성능
<img width="1312" height="612" alt="image" src="https://github.com/user-attachments/assets/51c1221c-9ec7-4b14-8141-df814e017371" />

- canvas 마우스 드래그시 성능
<img width="1256" height="578" alt="image" src="https://github.com/user-attachments/assets/885adffa-496b-464e-be95-c826f5737781" />

이에 따라 렌더링 성능과 인터렉션 안정성을 최우선 기준으로 삼아, Canvas 기반 직접 구현 방식을 채택하는 ADR을 작성하였습니다. [ADR-002: 개인화 CS 학습 그래프뷰 구현 방식으로 Canvas 직접 구현 채택](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90002)

위 ADR 문서를 기반으로 실제 구현을 맡아 진행하였습니다.

## 3. 그래프뷰에 물리엔진 적용하기

그래프뷰를 직접 구현하기 위한 시퀀스를 구성하며 아래와 같은 시퀀스를 설계하였습니다.

```mermaid
sequenceDiagram
    participant RAF as requestAnimationFrame
    participant User as useGraphRenderer
    participant NM as NodeMap
    participant Canvas as drawGraphView

    loop 매 프레임
        RAF->>User: drawGraph()

        Note over User,NM: 1. 물리 시뮬레이션
        User->>NM: applyPhysics(edges, center)

        Note over User,NM: 2. 인터랙션 애니메이션
        User->>NM: updateAnimations(hoveredNode)

        Note over User,Canvas: 3. 캔버스 렌더링
        User->>Canvas: drawGraphView(nodeMap, edges)
    end

```

이후 “1. 물리 시뮬레이션”을 구현하기 위한 물리 법칙을 구성하고자 하였습니다.

그래프뷰를 구현하기 위해 필요한 물리 법칙을 정리하였을 때 아래 세 가지의 공식을 기반으로 시뮬레이션이 동작해야된다고 판단하였습니다.

1. 척력: 각 노드들끼리 겹치지 않고 퍼지려는 힘
2. 인력: 노드끼리 연결된 엣지에 의해 노드가 근접하려는 힘
3. 중앙중력: 사용자 화면 기준으로 중앙에 위치하려는 힘

해당 내용을 기반으로 직접 구현을 진행하였습니다.

### I. 각 노드에 부여될 속성 정의하기 - NodeMap

```tsx
export interface NodePosition {
  x: number;
  y: number;
  vx: number; // x 방향 속도
  vy: number; // y 방향 속도
  fx: number | null; // 드래그시 사용하는 x좌표
  fy: number | null; // 드래그시 사용하는 y좌표
}
```

각 노드의 위치와 물리 상태를 관리하기 위해 `NodePosition` 타입을 정의했습니다.

`x, y`는 현재 좌표를, `vx, vy`는 물리 시뮬레이션에 의해 누적되는 속도를 의미합니다.

또한 사용자가 노드를 드래그하는 상황을 위해 `fx, fy`를 별도로 두었습니다.

드래그 중에도 물리엔진이 계속 적용되면 사용자의 입력과 시뮬레이션 힘이 충돌해 조작감이 떨어질 수 있습니다.

그래서 드래그 중에는 `fx, fy`를 설정해 노드를 고정하고, 위치 업데이트 단계에서 해당 좌표를 우선 적용하도록 설계했습니다.

### **II. 척력 적용**

노드끼리 겹치거나 비슷한 위치에 있는 상황을 막기 위해 척력을 적용했습니다.

```tsx
// 미는 힘 => F = strength / distance^2
function applyRepulsionForce(nodes: NodeMapType) {
  const nodeArr = [...nodes.values()];
  for (let i = 0; i < nodeArr.length; i++) {
    for (let j = i + 1; j < nodeArr.length; j++) {
      const nodeA = nodeArr[i];
      const nodeB = nodeArr[j];

      const dx = nodeB.x - nodeA.x;
      const dy = nodeB.y - nodeA.y;

      const distanceSquared = dx * dx + dy * dy;
      let distance = Math.sqrt(distanceSquared);
      if (distance < 1) distance = 1;

      const force = PHISICS_CONSTANT.REPULSION / distanceSquared;

      const forceX = (dx / distance) * force;
      const forceY = (dy / distance) * force;

      if (nodeA.fx === null) {
        nodeA.vx -= forceX;
        nodeA.vy -= forceY;
      }
      if (nodeB.fx === null) {
        nodeB.vx += forceX;
        nodeB.vy += forceY;
      }
    }
  }
}
```

핵심 공식: `F = REPULSION / distance²`
모든 노드 쌍에 대해 반발력을 계산합니다. 거리가 가까울수록 강한 반발력이 작용해 노드끼리 겹치지 않습니다.
드래그 중인 노드는 물리엔진의 영향을 받지 않도록 `fx === null` 조건을 확인합니다. 이를 통해 사용자가 노드를 드래그할 때 물리 시뮬레이션과 충돌하지 않고 자연스러운 조작감을 유지할 수 있습니다.

### III. 인력 적용

엣지로 연결된 노드끼리는 적정 거리를 유지하도록 인력을 적용했습니다.

```tsx
// 당기는 힘 => F = strength * (currentDistance - targetDistance)
function applySpringForce(edges: GraphEdge[], nodes: NodeMapType) {
  for (const edge of edges) {
    const sourceNode = nodes.get(edge.sourceId);
    const targetNode = nodes.get(edge.targetId);

    if (!sourceNode || !targetNode) continue;

    const dx = targetNode.x - sourceNode.x;
    const dy = targetNode.y - sourceNode.y;

    let distance = Math.sqrt(dx * dx + dy * dy);
    if (distance < 1) distance = 1;

    // edge에 targetDistance가 있으면 사용, 없으면 기본값 사용
    const targetDistance = edge.targetDistance ?? GRAPH_NUMBER_CONSTANT.EDGE_DISTANCE;

    const force = PHISICS_CONSTANT.SPRING_STRENGTH * (distance - targetDistance);

    const forceX = (dx / distance) * force;
    const forceY = (dy / distance) * force;

    if (sourceNode.fx === null) {
      sourceNode.vx += forceX;
      sourceNode.vy += forceY;
    }
    if (targetNode.fx === null) {
      targetNode.vx -= forceX;
      targetNode.vy -= forceY;
    }
  }
}
```

**핵심 공식**: `F = SPRING_STRENGTH × (현재거리 - 목표거리)`

스프링처럼 작동하는 힘입니다. 현재 거리가 목표 거리보다 크면 끌어당기고, 작으면 밀어냅니다. 연결된 노드들이 자연스럽게 적정 거리를 유지합니다.

각 엣지마다 `targetDistance`를 다르게 설정할 수 있어 그래프가 단조롭지 않고 유기적인 형태를 만들 수 있습니다.

### IV. **중앙 중력 적용**

노드들이 화면 밖으로 흩어지지 않도록 중앙으로 끌어당기는 약한 중력을 적용했습니다.

```tsx
function applyCenterGravity(nodes: NodeMapType, centerX: number, centerY: number) {
  for (const node of nodes.values()) {
    if (node.fx !== null) continue;

    node.vx += (centerX - node.x) * PHISICS_CONSTANT.CENTER_GRAVITY;
    node.vy += (centerY - node.y) * PHISICS_CONSTANT.CENTER_GRAVITY;
  }
}
```

**핵심 공식**: `F = CENTER_GRAVITY × (중앙 - 현재위치)`

매우 약한 힘(`CENTER_GRAVITY = 0.002`)으로 모든 노드를 캔버스 중앙으로 살짝 끌어당깁니다. 그래프 전체가 화면 중앙에 위치하고, 노드들이 무한히 흩어지는 것을 막을 수 있습니다.

### **V. 위치 업데이트**

세 가지 힘을 모두 계산한 후 속도를 기반으로 노드 위치를 업데이트합니다.

```tsx
function updatePositions(nodes: NodeMapType) {
  for (const node of nodes.values()) {
    // 고정된 노드는 고정 좌표로 설정하고 속도 초기화
    if (node.fx !== null) {
      node.x = node.fx;
      node.y = node.fy!;
      node.vx = 0;
      node.vy = 0;
      continue;
    }

    // 감쇠 적용 (빠른 수렴)
    node.vx *= PHISICS_CONSTANT.DAMPING;
    node.vy *= PHISICS_CONSTANT.DAMPING;

    const currentSpeed = Math.sqrt(node.vx * node.vx + node.vy * node.vy);

    // 작은 속도는 무시하여 진동 방지
    if (currentSpeed < GRAPH_NUMBER_CONSTANT.VELOCITY_THRESHOLD) {
      node.vx = 0;
      node.vy = 0;
      continue;
    }

    // 최대 속도 제한
    if (currentSpeed > PHISICS_CONSTANT.MAX_SPEED) {
      const ratio = PHISICS_CONSTANT.MAX_SPEED / currentSpeed;
      node.vx *= ratio;
      node.vy *= ratio;
    }

    // 위치 업데이트
    node.x += node.vx;
    node.y += node.vy;
  }
}
```

위치 업데이트 과정의 최적화 항목입니다

- 마찰력 적용: 속도에 마찰력을 적용해 이동 속도를 낮추어 그래프가 빠르게 안정화되도록 만듭니다.
- 최소 속도 임계값 적용: 매우 작은 속도는 0으로 처리해 미세한 진동을 막고 불필요한 연산을 줄입니다.
- 최대 속도 제한: 속도가 너무 커지는 것을 막아 노드가 급격히 튀어나가는 현상을 방지합니다.

위와 같은 최적화 항목을 적용하면서 계산된 속도를 현재 위치에 더해 노드의 새로운 위치를 결정하게 됩니다.

## **4. 사전 시뮬레이션으로 초기 상태 개선하기**

물리엔진을 구현하고 그래프를 렌더링했을 때, 초기 화면에서 노드들이 급격하게 움직이며 배치되는 모습이 시각적으로 불안정했습니다.

### I. 노드 초기 배치: 랜덤 배치에서 원형 배치로

NodeMap 클래스가 생성될 때 모든 노드는 화면 중앙을 기준으로 원형으로 균등하게 배치됩니다.

```tsx
class NodeMap {
  constructor(nodes: GraphNode[], width: number, height: number) {
    this._nodeMap = new Map();
    const centerX = width / 2;
    const centerY = height / 2;
    const nodeCount = nodes.length;
    // 화면 크기에 비례하는 원의 반지름 (화면의 50% 정도)
    const circleRadius = Math.min(width, height) * 0.5;

    nodes.forEach((node, index) => {
      // 원형으로 균등하게 배치
      const angle = (index / nodeCount) * 2 * Math.PI;
      const x = centerX + circleRadius * Math.cos(angle);
      const y = centerY + circleRadius * Math.sin(angle);

      this._nodeMap.set(node.id, {
        ...node,
        x,
        y,
        vx: 0,
        vy: 0,
        fx: null,
        fy: null,
        // ...
      });
    });
  }
}
```

원형 배치를 선택한 이유는 아래와 같습니다.

1. 균등한 간격: 모든 노드가 중심에서 같은 거리에 있어 초기 척력이 균등하게 분산됩니다.
2. 예측 가능성: 노드들이 중심을 기준으로 배치되어 물리 시뮬레이션이 안정적으로 수렴했습니다.
3. 심미성: 초기 상태부터 시각적으로 균형잡힌 모습을 보입니다.

각 노드는 `angle = (index / nodeCount) × 2π` 공식으로 계산된 각도에 따라 원 위에 배치됩니다. 360도를 노드 개수만큼 균등하게 나누어 배치합니다.

### II. 초기 배치 이후 문제 상황

특정 개수 이하의 노드를 가졌을 때는 랜덤 배치 했을 때에 비해 시각적 혼잡성이 줄었습니다. 다만 노드의 개수가 많아졌을 때 원형으로 초기 배치된 후 물리 시뮬레이션이 실시간으로 적용되면서 급격히 재배치되는 과정이 사용자에게 노출되어 UX가 좋지 않았습니다.

특히 연결 관계가 복잡한 그래프의 경우, 초기 원형 배치에서 최적 배치로 이동하는 과정에서 노드들이 빠르게 움직이며 시각적으로 혼란스러웠습니다.

### III. 해결 방법: 사전 시뮬레이션

렌더링 전에 물리엔진을 미리 동작시켜 노드 위치를 어느 정도 안정화시켰습니다.

```tsx
const PRE_SIMULATION_ITERATIONS = 80;

// NodeMap 초기화 및 물리엔진 미리 동작
React.useEffect(() => {
  const width = getWidth();
  const height = getHeight();
  if (width === 0 || height === 0) return;
  if (externalNodeMap || nodeMapRef.current) return;

  const newNodeMap = new NodeMap(graphData.nodes, width, height);

  // 물리엔진 미리 동작 - 렌더링 전에 안정화
  for (let i = 0; i < PRE_SIMULATION_ITERATIONS; i++) {
    newNodeMap.applyPhysics(processedEdges, width / 2, height / 2);
  }

  nodeMapRef.current = newNodeMap;
}, [getWidth, getHeight, graphData.nodes, externalNodeMap, processedEdges]);
```

초기화 단계에서 물리 시뮬레이션을 80회 반복 실행합니다. 사용자에게 그래프가 처음 보이는 순간 이미 어느 정도 안정된 상태의 레이아웃을 보여줍니다.

물리 시뮬레이션을 너무 많이 돌리면 초기 로딩 시간이 길어지고, 완전히 고정된 듯한 느낌을 받게 됩니다. 반대로 너무 적게 시뮬레이션을 돌리면 여전히 노드들이 급격히 움직이는 모습이 보이게 됩니다.

이에 따라 대부분의 급격한 움직임은 사전에 처리하고, 노드의 개수가 많은 경우 약간의 자연스러운 움직임만을 사용자에게 제공하고자 80회 사전 시뮬레이션을 적용하게 되었습니다.

## 5. 정리하며

처음 구현을 시작할 때는 최대한 **함수형 패러다임**에 맞춰 코드를 작성하고자 했습니다. 그러나 그래프의 물리 시뮬레이션과 애니메이션 로직을 점차 확장해 나가면서, 프레임마다 누적되는 상태를 관리해야 했고 내부 인스턴스를 직접 수정하는 상황이 빈번하게 발생했습니다.

이 과정에서 프론트엔드 코드라고 해서 반드시 함수형 스타일만을 고집할 필요는 없다고 판단했습니다. 명확한 책임과 생명주기를 가지는 상태를 다루는 경우에는, 클래스를 사용하는 편이 오히려 의도를 분명하게 드러낼 수 있다고 생각하여 `NodeMap`을 클래스로 설계했습니다.

이번 경험을 통해 특정 패러다임에 집착하기보다는, 문제의 성격과 코드의 역할에 따라 **유연하게 설계 방식을 선택하는 것이 더 중요하다는 점**을 깨달았습니다.

동시에 충분히 함수형으로도 풀 수 있었을 것이라는 아쉬움과 함께, 이러한 상황에서 적용할 수 있는 패턴이나 대안적인 설계 방식에 대해 더 깊이 학습할 필요성도 느끼게 되었습니다.