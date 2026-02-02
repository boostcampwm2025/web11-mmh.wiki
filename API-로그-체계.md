# **개요**

이 문서는 NestJS API의 로그 출력 체계를 정의합니다. 일관된 로그 포맷과 레벨을 통해 디버깅, 모니터링, 운영을 효율적으로 수행할 수 있습니다.

## **로그 레벨 기준**

### **DEBUG**

- **목적**: 개발 및 디버깅 시 상세 정보 제공
- **사용 예시**:
    - 복잡한 비즈니스 로직의 중간 단계
    - 데이터베이스 쿼리 상세 정보
    - 외부 API 호출의 요청/응답 상세
- **환경**: 개발 환경에서만 활성화
- **예시**:
    
    ```tsx
    this.logger.debug(`Graph node calculation: ${JSON.stringify(nodeData)}`);
    ```
    

### **INFO**

- **목적**: 일반적인 애플리케이션 흐름 추적
- **사용 예시**:
    - API 요청 시작/완료
    - 주요 비즈니스 이벤트 (사용자 가입, 답변 제출 등)
    - 중요한 상태 변경 (업로드 완료, STT 완료 등)
- **환경**: 모든 환경에서 활성화
- **예시**:
    
    ```tsx
    this.logger.log(`Presigned URL issued for user ${userId}, assetId: ${assetId}`);
    this.logger.log(`Answer submission created: submissionId=${submissionId}`);
    ```
    

### **WARN**

- **목적**: 잠재적 문제나 예상치 못한 상황 알림
- **사용 예시**:
    - 재시도 가능한 실패
    - 외부 서비스 응답 지연
    - 비정상적이지만 복구 가능한 상태
    - Deprecated 기능 사용 경고
- **환경**: 모든 환경에서 활성화
- **예시**:
    
    ```tsx
    this.logger.warn(`STT request failed, will retry: audioAssetId=${audioAssetId}`);
    this.logger.warn(`Object storage connection timeout, retrying...`);
    ```
    

### **ERROR**

- **목적**: 에러 발생 시 상세 정보 기록
- **사용 예시**:
    - 예외 발생 (Exception)
    - 외부 API 호출 실패
    - 데이터베이스 오류
    - 복구 불가능한 상태
- **환경**: 모든 환경에서 활성화
- **예시**:
    
    ```tsx
    this.logger.error(`Failed to request STT for audioAssetId: ${audioAsset.id}`, error);
    this.logger.error(`Database query failed: ${query}`, error);
    ```
    

---

## **로그 종류 및 목적**

### **1. 요청/응답 로그 (Request/Response Logging)**

- **위치**: HTTP 인터셉터
- **레벨**: INFO
- **포함 정보**:
    - HTTP 메서드, URL, 경로
    - 요청 헤더 (선택적, 민감 정보 제외)
    - 응답 상태 코드
    - 처리 시간 (duration)
    - 사용자 ID (인증된 경우)
- **목적**: API 사용 패턴 분석, 성능 모니터링, 문제 추적

### **2. 에러 로그 (Error Logging)**

- **위치**: 예외 필터 (Exception Filter)
- **레벨**: ERROR
- **포함 정보**:
    - 에러 타입 및 메시지
    - 스택 트레이스
    - 요청 정보 (URL, 메서드, 사용자 ID)
    - HTTP 상태 코드
- **목적**: 에러 원인 분석, 버그 수정, 시스템 안정성 향상

### **3. 비즈니스 로그 (Business Logic Logging)**

- **위치**: 서비스 레이어
- **레벨**: INFO, WARN, ERROR
- **포함 정보**:
    - 비즈니스 이벤트 (사용자 액션, 상태 변경 등)
    - 중요한 데이터 ID (userId, submissionId 등)
    - 처리 결과
- **목적**: 비즈니스 플로우 추적, 감사(Audit), 문제 진단

### **4. 외부 서비스 로그 (External Service Logging)**

- **위치**: 외부 API 호출 서비스
- **레벨**: INFO (성공), WARN (재시도), ERROR (실패)
- **포함 정보**:
    - 서비스 이름 (STT, LLM, Object Storage 등)
    - 요청/응답 요약
    - 에러 정보
- **목적**: 외부 의존성 모니터링, 장애 대응

### **5. 데이터베이스 로그 (Database Logging)**

- **위치**: TypeORM 설정 또는 서비스 레이어
- **레벨**: DEBUG (상세 쿼리), ERROR (쿼리 실패)
- **포함 정보**:
    - 쿼리 실행 시간
    - 에러 정보
- **목적**: 성능 최적화, 쿼리 문제 진단

## **로그 포맷**

### **기본 포맷**

NestJS Logger는 기본적으로 다음 포맷을 사용합니다:

```
[Timestamp] [Context] [Level] Message
```

### **요청/응답 로그 포맷**

HTTP 인터셉터에서 생성되는 로그:

```
[LoggingInterceptor] [req-1234567890-abc123] GET /api/users/me - IP: 127.0.0.1 - UserAgent: Mozilla/5.0... - UserId: 1
[LoggingInterceptor] [req-1234567890-abc123] GET /api/users/me 200 - 45ms
```

### **에러 로그 포맷**

예외 필터에서 생성되는 로그:

```
[HttpExceptionFilter] GET /api/users/999 404 - User not found - UserId: 1 - IP: 127.0.0.1
[HttpExceptionFilter] POST /api/answers 500 - Internal server error - UserId: 1 - IP: 127.0.0.1
Error: Database connection failed
    at ...
```

### **비즈니스 로그 포맷**

서비스 레이어에서 생성되는 로그:

```
[SttController] Received STT callback for audioAssetId: 123
[AnswerSubmissionService] Failed to request STT for audioAssetId: 123 Error: Connection timeout
[UploadsService] Presigned URL issued for user 1, assetId: 456
```

### **구조화된 로그 (향후 확장)**

프로덕션 환경에서 로그 수집 시스템과 연동할 경우, JSON 포맷을 고려할 수 있습니다:

```json
{
  "timestamp": "2026-01-26T10:30:45.123Z",
  "level": "info",
  "context": "SttController",
  "message": "Received STT callback",
  "metadata": {
    "audioAssetId": 123,
    "userId": 456
  }
}
```

---

## **로그 출력 위치**

### **애플리케이션 로그**

- **개발 환경**: 콘솔 출력 (stdout)
- **프로덕션 환경**: 콘솔 출력 (stdout) - 컨테이너 로그 수집 시스템으로 전달

### **스크립트 및 시드 로그**

- **스크립트**: `console.log` 사용 가능 (일회성 작업)
- **시드**: `console.log` 사용 가능 (데이터 초기화 작업)

---

## **구현된 기능**

### **1. 요청/응답 로깅 인터셉터**

- **파일**: `src/common/interceptors/logging.interceptor.ts`
- **기능**:
    - 모든 HTTP 요청/응답 자동 로깅
    - 요청 ID 생성으로 요청 추적 가능
    - 처리 시간(duration) 측정
    - 사용자 ID, IP, User-Agent 정보 포함
    - 헬스체크, Swagger 등 특정 경로 제외

### **2. 예외 필터**

- **파일**: `src/common/filters/http-exception.filter.ts`
- **기능**:
    - 모든 HTTP 예외 일관된 형식으로 로깅
    - 에러 레벨에 따른 로그 레벨 자동 조정 (4xx: WARN, 5xx: ERROR)
    - 구조화된 에러 응답 제공
    - 스택 트레이스 포함 (5xx 에러)

### **3. 전역 설정**

- **파일**: `src/main.ts`
- **설정**:
    - 환경별 로그 레벨 자동 조정
    - 전역 인터셉터 및 필터 등록
    - 애플리케이션 시작 시 환경 정보 로깅

---

## **Logger 사용 가이드**

### **1. 서비스/컨트롤러에서 Logger 사용**

```tsx
import { Injectable, Logger } from '@nestjs/common';

@Injectable()
export class MyService {
  private readonly logger = new Logger(MyService.name);

  async doSomething() {
    this.logger.log('Processing started');
    try {
      // 비즈니스 로직
      this.logger.log('Processing completed successfully');
    } catch (error) {
      this.logger.error('Processing failed', error);
      throw error;
    }
  }
}
```

### **2. Logger 인젝션 (의존성 주입)**

```tsx
import { Injectable, Logger } from '@nestjs/common';

@Injectable()
export class MyService {
  constructor(private readonly logger: Logger) {
    this.logger.setContext(MyService.name);
  }
}
```

### **3. 로그 메시지 작성 원칙**

- **명확성**: 무엇이 일어났는지 명확하게 표현
- **컨텍스트**: 관련 ID나 식별자 포함
- **일관성**: 유사한 상황에서 유사한 포맷 사용
- **민감 정보 제외**: 비밀번호, 토큰 등은 로그에 포함하지 않음

**좋은 예시**:

```tsx
this.logger.log(`User ${userId} submitted answer for question ${questionId}`);
this.logger.error(`Failed to process STT for audioAssetId: ${audioAssetId}`, error);
```

**나쁜 예시**:

```tsx
this.logger.log('Error'); // 너무 모호함
this.logger.log(`Token: ${accessToken}`); // 민감 정보 노출
```

---

## **환경별 로그 레벨 설정**

### **개발 환경 (development)**

- 활성화 레벨: DEBUG, INFO, WARN, ERROR
- 목적: 상세한 디버깅 정보 제공

### **프로덕션 환경 (production)**

- 활성화 레벨: INFO, WARN, ERROR
- 목적: 운영에 필요한 정보만 출력

---

## **로그 필터링 및 제외**

다음 경로는 로그에서 제외하거나 최소화합니다:

- 헬스체크 엔드포인트 (`/health`)
- 정적 파일 요청
- Swagger 문서 요청 (`/api-docs`)

---

## **모니터링 및 알림 (향후 확장)**

프로덕션 환경에서 다음을 고려할 수 있습니다:

- ERROR 레벨 로그 발생 시 알림
- 특정 에러 패턴 감지
- 로그 기반 메트릭 수집 (요청 수, 에러율 등)

---

## **현재 console.log 사용 현황**

다음 위치에서 `console.log`를 사용하고 있으며, 이는 허용됩니다:

1. **시드 파일** (`src/seeds/*.ts`):
    - 데이터 초기화 작업의 진행 상황 표시
    - 사용자 친화적인 메시지 출력
    - 예: `seed.runner.ts`, `category.seed.ts`, `question.seed.ts` 등
2. **스크립트 파일** (`scripts/*.ts`):
    - 일회성 작업의 결과 표시
    - 예: `generate-openapi-spec.ts`

**권장사항**:

- 애플리케이션 코드(서비스, 컨트롤러)에서는 NestJS Logger 사용
- 시드 및 스크립트에서는 `console.log` 사용 가능

---

## **참고 자료**

- [[NestJS Logger 공식 문서](https://docs.nestjs.com/techniques/logger)](https://docs.nestjs.com/techniques/logger)