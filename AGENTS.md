# AGENTS.md

## 1. 프로젝트 목적
사용자가 자신의 운동 기록을 등록하고 조회할 수 있는 최소 기능의 운동 기록 서비스입니다.
현재 범위는 아래 두 기능으로 제한합니다.
- 운동 기록 등록
- 운동 기록 목록 조회

## 2. Frontend 기술
- React
- Vite
- 위치: `frontend/`

## 3. Backend 기술
- Java 21
- Spring Boot
- Gradle (Gradle Wrapper 사용, `./gradlew`)
- DB: Oracle 21c
- 위치: `backend/`

## 4. Backend 기본 구조
현재 합의된 최소 계층 구조를 따릅니다. 새 계층을 임의로 추가하지 않습니다.

```
backend/src/main/java/com/example/workout/
├── controller/   # REST API 엔드포인트
├── domain/       # 엔티티
├── repository/   # DB 접근
└── BackendApplication.java
```

- `service/`, `dto/`, `test/` 계층은 현재 범위에서 의도적으로 생략되어 있습니다. 로직이 단순히 저장/전체조회 수준을 넘어서기 전까지는 추가하지 마세요.
- 새 계층이나 폴더가 필요하다고 판단되면 임의로 추가하지 말고 먼저 이유를 설명하고 확인받으세요.

## 5. REST API 사용
- Frontend와 Backend는 REST API(JSON)로 통신합니다.
- Backend는 `controller` 계층에서만 HTTP 요청/응답을 처리합니다.
- API 경로, 요청/응답 형식을 변경할 경우 프론트와 백엔드 양쪽에 반영되었는지 확인하세요.

## 6. 불필요한 Library 추가 금지
- 기능 구현에 꼭 필요한 라이브러리만 추가합니다.
- 새 라이브러리(npm 패키지, Gradle 의존성)를 추가하기 전에는 왜 필요한지, 대안은 없는지 먼저 설명하세요.
- 예: 아직 라우팅이 필요 없다면 `react-router` 추가 금지, 아직 JPA/DB 연동이 없다면 `spring-boot-starter-data-jpa` 추가 금지 등.

## 7. Secret을 코드에 직접 작성하지 않기
- DB 접속 정보(Oracle 계정/비밀번호), API 키 등 민감 정보를 소스 코드나 설정 파일에 하드코딩하지 않습니다.
- `application.yml` 등에는 값을 직접 쓰지 말고 환경변수 또는 `.env` / 로컬 전용 설정 파일(git 미포함)을 사용하세요.
- 실수로 secret이 포함된 파일을 커밋하지 않도록 `.gitignore`를 확인하세요.

## 8. 기존 파일을 대량으로 삭제하지 않기
- 요청받지 않은 파일/폴더를 대량으로 삭제하거나 초기화하지 않습니다.
- 기존 파일 삭제가 필요하다고 판단되면 어떤 파일을, 왜 삭제하는지 먼저 설명하고 진행하세요.

## 9. 큰 변경 전에 계획 먼저 설명하기
- 여러 파일에 걸친 변경, 구조 변경, 새 의존성 추가 등 영향 범위가 큰 작업은 실행 전에 계획을 먼저 설명합니다.
- 계획에는 변경할 파일/폴더, 이유, 예상 영향을 포함합니다.
- 사용자의 확인 후 진행합니다.

## 10. 구현 후 Build 또는 테스트하기
- Backend 변경 후: `./gradlew build` (또는 최소한 `./gradlew compileJava`)로 컴파일 여부를 확인합니다.
- Frontend 변경 후: `npm run build` 또는 `npm run dev`로 정상 동작 여부를 확인합니다.
- 실패 시 원인을 숨기지 말고 사용자에게 알립니다.

## 11. 변경한 파일을 작업 마지막에 설명하기
- 작업을 마치면 이번에 생성/수정/삭제한 파일 목록과 각 변경의 목적을 간단히 정리해서 알려줍니다.
