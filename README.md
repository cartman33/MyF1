# MyF1 : F1 Trip Planner

> F1 레이스 일정을 기준으로 항공 · 숙박 · 직관 티켓을 한 화면에서 조합해 보는 여행 플래너 프로토타입

<p align="center">
  <img src="images/F1MainPage.png" width="85%" alt="MyF1 메인 화면">
</p>

## 소개

F1을 직접 보러 가려면 레이스 일정, 항공권, 숙소, 서킷 티켓을 서로 다른 사이트에서 따로 찾아 맞춰 봐야 합니다. 장거리 비행과 시차를 고려하지 않고 경기 날짜에 맞춰 예약하면, 도착했을 때 이미 연습 주행이나 예선이 끝나 있을 수도 있습니다.

MyF1은 그랑프리를 고르면 일정에 맞춰 항공 · 숙박 · 티켓 패키지를 조합해 보여 주고, 마음에 드는 패키지를 마이페이지에 저장하는 흐름을 구현한 프로토타입입니다.

| 항목 | 내용 |
|:---|:---|
| 기간 | 2026.01 |
| 형태 | 개인 프로젝트 (풀스택) |
| 상태 | 프로토타입. 일정은 실제 API, 항공 · 숙박 · 티켓 가격은 예시 데이터 |

## 구현 범위

| 기능 | 상태 | 설명 |
|:---|:---:|:---|
| 레이스 일정 조회 | ✅ | OpenF1 API의 그랑프리 일정을 백엔드가 받아 프론트엔드에 전달 |
| 회원가입 · 로그인 | ✅ | 아이디 중복 확인, 비밀번호 BCrypt 해시 저장 |
| 로그인 상태 유지 | ✅ | 새로고침 후에도 유지되도록 `localStorage`와 React Context로 복원 |
| 출발 공항 매핑 | ✅ | 도시 이름을 입력하면 가까운 국제공항 코드로 변환 (예: 서울 → ICN) |
| 패키지 검색 화면 | ✅ | 출발지, 날짜, 왕복 / 편도, 좌석 구역, 관람 일자 선택 |
| 패키지 저장 | ✅ | 마이페이지에 저장 · 조회 · 삭제 (MySQL) |
| 항공 · 숙박 가격 | 🔶 | `BookingMockService`가 돌려주는 예시 데이터. 가격 갱신도 모의 변동 |
| Amadeus 연동 | 🔶 | OAuth 2.0 토큰 발급까지 구현. 항공 · 호텔 검색 호출은 미구현 |
| 비밀번호 재설정 | 🔶 | 화면만 구현. 백엔드 API 미구현 |

## 아키텍처

```text
┌─────────────────────────────────────────────────────────────┐
│                    사용자 (Web Browser)                     │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTP / JSON (Axios)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│              Frontend (React 18 + Tailwind CSS)             │
└──────────────────────────────┬──────────────────────────────┘
                               │ REST API
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                Backend (Spring Boot 3.2)                    │
│   F1Controller / AuthController / WishlistController        │
└───────┬───────────────────────┬─────────────────────┬───────┘
        ▼                       ▼                     ▼
┌───────────────┐      ┌────────────────┐    ┌────────────────┐
│  OpenF1 API   │      │     MySQL      │    │  Amadeus API   │
│ (레이스 일정) │      │ (회원, 패키지) │    │ (토큰 발급만)  │
└───────────────┘      └────────────────┘    └────────────────┘
```

## 기술 스택

| 영역 | 기술 |
|:---|:---|
| Backend | Java 17, Spring Boot 3.2, Spring Data JPA, Spring Security(BCrypt), Lombok, Gradle |
| Database | MySQL |
| Frontend | JavaScript, React 18, Tailwind CSS 3, Axios |
| External API | OpenF1 API, Amadeus Self-Service API |

## API

| 메서드 | 경로 | 설명 |
|:---:|:---|:---|
| GET | `/api/f1/schedule` | 그랑프리 일정 조회 |
| POST | `/api/auth/signup` | 회원가입 |
| POST | `/api/auth/login` | 로그인 |
| GET | `/api/auth/check-username` | 아이디 중복 확인 |
| POST | `/api/booking/search` | 패키지 검색 (예시 데이터) |
| POST | `/api/booking/refresh-price` | 패키지 가격 갱신 (모의) |
| POST | `/api/wishlist` | 패키지 저장 |
| GET | `/api/mypage/packages` | 저장한 패키지 조회 |
| DELETE | `/api/mypage/packages/{id}` | 저장한 패키지 삭제 |

## 시작하기

### 준비물

- JDK 17
- Node.js, npm
- MySQL (스키마 이름 `f1_db`)

### 1. 환경 변수

프로젝트 루트에 `.env` 파일을 만듭니다. Amadeus 값은 비워 둬도 실행됩니다.

```properties
MYSQL_USER=root
MYSQL_PASSWORD=
AMADEUS_API_KEY=
AMADEUS_API_SECRET=
```

### 2. Backend

```bash
cd backend
./gradlew bootRun      # http://localhost:8080
```

테이블은 JPA(`ddl-auto: update`)가 자동으로 만듭니다.

### 3. Frontend

```bash
cd frontend
npm install
npm start              # http://localhost:3000
```

## 폴더 구조

```text
.
├── backend/
│   └── src/main/java/com/myf1/
│       ├── controller/   # F1, Auth, Wishlist
│       ├── service/      # F1ScheduleService, UserService, WishlistService, BookingMockService, AmadeusService
│       ├── domain/       # User, Wishlist
│       ├── dto/
│       └── config/       # Security, CORS, .env 로더
├── frontend/
│   └── src/
│       ├── components/   # HeroSection, Booking, Login, Signup, MyPage, PasswordReset, Header
│       ├── contexts/     # AuthContext
│       └── utils/        # airportService (도시 → 공항 코드)
├── docs/                 # 요구사항, 환경 설정 문서
└── images/
```

## 만들면서 고친 문제

- **출발일 제한**: 처음에는 출발일을 그랑프리 시작일에 맞춰 고정했습니다. 장거리 노선은 경기 전에 도착할 수 없어, 사용자가 출발일을 자유롭게 고를 수 있도록 제한을 풀었습니다.
- **로그인 상태 유실**: 새로고침하면 헤더의 로그인 / 로그아웃 버튼이 어긋났습니다. 로그인 정보를 `localStorage`에 두고 앱 시작 시 Context로 복원하도록 바꿨습니다.
- **출발지 입력**: 공항 코드를 직접 입력해야 했던 것을 도시 이름으로 입력하면 공항 코드로 바꿔 주도록 고쳤습니다.

## 한계와 개선 계획

- Amadeus 항공 · 호텔 검색 API를 연결해 예시 데이터를 실제 견적으로 교체
- 로그인 상태를 `localStorage` 플래그가 아니라 서버가 발급한 토큰으로 관리
- 비행 시간과 시차를 계산해 도착 가능한 출발일을 자동 추천
- 비밀번호 재설정 API 구현

## 문서

- [SRS.md](SRS.md) : 요구사항 명세
- [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) : 프로젝트 구조
- [backend/README.md](backend/README.md) · [frontend/README.md](frontend/README.md)
