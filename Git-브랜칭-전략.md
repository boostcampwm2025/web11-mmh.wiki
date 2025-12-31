## Flow

<img width="700" alt="image" src="https://github.com/user-attachments/assets/dc1f0a31-076f-4b95-9169-ab0482813861" />

- main: 항상 배포 가능한 상태 유지
- develop: active한 개발 브랜치, 배포 불가능 상태여도 됨
- feature: 작업 단위 브랜치, PR 단위

### 플로우 구성 이유

- main 브랜치를 직접 수정하지 않고 develop 브랜치를 두어서 배포 안정성을 높인다.
- Feature → Develop 단계에서 단위 테스트, 통합 테스트를 실행한다.

  - 함수나 모듈 단위의 테스트와 모듈 간의 결합을 먼저 확인해서 잘못된 코드가 develop에 섞이는 것을 방지하기 위함이다.
- Develop → Main 단계에서 E2E 테스트를 진행한다.

  - 배포 직전에 사용자 시나리오대로 시스템이 전체적으로 잘 작동하는지 확인하기 위함이다.
  - 단위 테스트와 통합 테스트를 건너뛰어 CI 실행 시간을 단축한다.

## 네이밍 컨벤션

> 브랜치헤더/#이슈번호

- feature/#123
- refactor
- fix