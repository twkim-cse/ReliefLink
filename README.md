# ReliefLink

재난 피해를 입은 개인과 사업자가 받을 수 있는 지원제도를 찾아주는 서비스입니다.
피해 상황을 입력하면 공공데이터의 복지·지원제도 중에서 관련 있는 것을 골라 추천 이유와 함께 보여줍니다.

## 주요 기능

- **재난 현황**: 행정안전부 긴급재난문자를 보여줍니다.
- **지원제도 수집**: 중앙부처·지자체 복지서비스 데이터를 가져오고, 법정동코드로 지역을 구분합니다.
- **지원제도 매칭**: 지역과 피해 대상으로 후보를 추린 뒤, Gemini 임베딩 유사도와 판정으로 추천합니다.
- **신청 정보 안내**: 마감일(D-day)과 구비서류를 함께 제공합니다.
- **회원 인증 (백엔드)**: 회원가입, 로그인, JWT 토큰 재발급을 지원합니다.

## 구현 상태

| 화면 / 기능 | 상태 |
|---|---|
| 재난 현황, 지원제도 매칭 | 백엔드 API 연동 |
| 피해 신고 | 화면 구현, 입력값을 다음 단계로 전달 |
| AI 피해 분석 | 화면 구현, 예시 데이터 사용 (사진 분석 미구현) |
| 신청 서류, 진행 추적, 마이페이지 | 화면 구현 (백엔드 미연동) |
| 로그인 | 백엔드 API 구현 (화면 미연동) |

## 기술 스택

| 구분 | 기술 |
|---|---|
| Frontend | React 18, Vite 6, React Router |
| Backend | Java 17, Spring Boot 4, Spring Security, JPA, Flyway, JWT |
| Database | PostgreSQL |
| AI | Google Gemini |
| 공공데이터 | 복지서비스, 법정동코드, 긴급재난문자 API |

## 구조

```
.
├── src/        # 프론트엔드
└── backend/    # Spring Boot 서버 (포트 8080)
```

## 실행 방법

필요한 것: JDK 17, Node.js 20 이상, PostgreSQL, 공공데이터 API 키, Gemini API 키

아래 명령은 Git Bash, macOS, Linux 기준입니다.

### 1. 데이터베이스

PostgreSQL에 `recovery_onestop` 데이터베이스를 만듭니다. 테이블은 서버 실행 시 Flyway가 생성합니다.

```sql
CREATE DATABASE recovery_onestop;
```

### 2. 백엔드

```bash
cd backend
export DB_PASSWORD=...
export JWT_SECRET=...               # 충분히 긴 임의의 문자열
export BOKJIRO_SERVICE_KEY=...      # 복지서비스
export LEGALDONG_SERVICE_KEY=...    # 법정동코드
export SAFETY_DATA_SERVICE_KEY=...  # 긴급재난문자
export GEMINI_API_KEY=...
SPRING_PROFILES_ACTIVE=local ./gradlew bootRun
```

### 3. 지원제도 데이터 적재 (최초 1회)

`local` 프로파일에서만 열리는 관리용 API입니다. 서버를 켠 채로 새 터미널에서 실행합니다.

```bash
for job in sync-region-codes sync-central sync-local map-region-codes assign-required-docs; do
  curl -X POST http://localhost:8080/api/admin/$job
done
```

### 4. 프론트엔드

저장소 루트에서 실행합니다.

```bash
cp .env.example .env    # API 주소와 카카오맵 키 설정
npm install
npm run dev             # http://localhost:5173
```

## API

| 메서드 | 경로 | 설명 | 인증 |
|---|---|---|---|
| POST | `/api/match` | 지원제도 매칭 | 불필요 |
| GET | `/api/disasters` | 재난 현황 | 불필요 |
| POST | `/api/auth/signup`, `/login`, `/refresh`, `/logout` | 회원 인증 | 불필요 |
| GET | `/api/users/me` | 내 정보 | 필요 |

## 팀 구성

| 이름 | 주요 담당 |
|---|---|
| 김태우 ([@twkim-cse](https://github.com/twkim-cse)) | 지원제도 매칭 백엔드, 공공데이터 연동, Gemini 연동 |
| [@juc211](https://github.com/juc211) | 회원 인증, 보안 |
| 장채령 ([@fud21](https://github.com/fud21)) | 프론트엔드, 재난 현황 연결 |

원본 저장소: [fud21/ReliefLink](https://github.com/fud21/ReliefLink)
