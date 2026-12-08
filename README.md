<h1>
  <img src="Logo.png" alt="KeepCut" width="100" align="middle">
  구독 서비스 가치 계산 플랫폼
</h1>

**KeepCut**
<br>
2025학년도 2학기 오픈소스SW실습 팀 프로젝트
<br>
구독료가 값어치를 하는지 알고 싶은 사용자를 위해, 휴대폰의 앱 사용 기록과 만족도를 바탕으로 **구독 서비스별 1회 이용 비용을 계산하고 해지 시 절약액을 보여 주는 Android 앱**입니다.

## 1. 주요 기능

**회원**
- 이메일, 비밀번호로 회원가입과 로그인(Firebase Authentication). 닉네임은 5자 이하입니다.
- 백엔드는 모든 사용자별 요청의 Firebase ID 토큰을 검증하고, 사용자 정보를 Redis에 1시간 캐싱합니다.

**구독 등록**
- OTT, Music, Contents, AI, LifeStyle 분류의 서비스 23종에서 선택하고, 요금제별 혜택을 확인해 고르거나 요금을 직접 입력합니다.
- 목록에 없는 서비스는 직접 입력해 추가합니다. Cloud 분류 화면은 준비 중입니다.
- Android의 사용 정보 접근 권한으로 최근 30일의 앱 사용 시간과 실행 횟수를 수집해 서버에 보냅니다.

**분석**
- 비용 분석: 이번 달 구독료 합계와 서비스별 비중(원형 그래프)
- 만족도: 서비스별 월 비용과 1회 이용 비용(막대 그래프). 별점(1~5)을 바꾸면 1회 비용을 다시 계산합니다.
- What-If: 서비스를 끄고 켜며 월 절약액과 6개월 예상 저축액을 확인합니다. (화면에서만 계산하며 저장하지 않습니다.)

**1회 이용 비용 계산**
- `1회 비용 = 월 요금 / (실행 횟수 + α × 사용 시간(분) / 60)` (α는 Music 1.5, 그 외 분류 1.0)
- 만족도 화면에서는 사용 시간, 실행 횟수, 별점으로 만든 가치 점수(0~100)를 반영해 `1회 비용 / (1 + 점수 / 100)`로 보정합니다.

## 2. 기술 스택

**Frontend**<br>
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=black)
![Firebase Auth](https://img.shields.io/badge/Firebase%20Auth-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)
![FL Chart](https://img.shields.io/badge/FL%20Chart-5B6BC8?style=for-the-badge&v=2)

**Backend**<br>
![Python](https://img.shields.io/badge/Python%203.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Firebase Admin](https://img.shields.io/badge/Firebase%20Admin-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)

**Database / Infra**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2015-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis%207-FF4438?style=for-the-badge&logo=redis&logoColor=white&v=2)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## 3. 시스템 아키텍처

<p align="center">
  <img src="docs/images/architecture.png" alt="KeepCut 시스템 아키텍처" width="100%">
</p>

앱은 Firebase Authentication으로 로그인해 ID 토큰을 받고, 이 토큰을 `Authorization: Bearer ...` 헤더에 담아 FastAPI 서버를 호출합니다. 서버는 Firebase Admin SDK로 토큰을 검증한 뒤 PostgreSQL에 데이터를 저장하며, 사용자 정보는 Redis에 캐싱합니다.

| 구성 | 하는 일 | 포트 |
| --- | --- | --- |
| Frontend (Flutter) | 화면, 앱 사용 기록 수집, 차트 | - |
| Backend (FastAPI) | 토큰 검증, 사용자, 구독, 분석 API | 8000 |
| PostgreSQL | 사용자, 구독, 분류 저장 | 5432 |
| Redis | 사용자 정보 캐싱 | 6379 |
| Firebase | 회원 인증 | - |

## 4. 실행 방법

이 프로젝트는 **Firebase**를 사용합니다. Firebase 프로젝트를 만들고 Authentication에서 **이메일/비밀번호** 로그인을 켠 뒤, 아래 두 파일을 받아 배치하세요. 두 파일은 git에 올리지 않습니다.

| 파일 | 발급 위치 | 배치 경로 |
| --- | --- | --- |
| `google-services.json` | Android 앱 등록 (패키지 이름 `com.example.poc_app_usage`) | `Frontend/poc_app_usage/android/app/google-services.json` |
| 비공개 키(JSON) | 프로젝트 설정 → 서비스 계정 → 새 비공개 키 생성 | `Backend/service_account_key.json` (이 이름으로 변경) |

각 폴더의 README에서 실행 방법을 확인하세요.

- [Backend (FastAPI)](Backend/README.md)
- [Frontend (Flutter)](Frontend/README.md)

**실행 순서**: backend(PostgreSQL, Redis 포함) → frontend 순으로 실행합니다.

**사전 준비**: Flutter 3.35.7, JDK 17, Android 10 이상 기기 또는 에뮬레이터, Docker

## 5. 프로젝트 구조

```
KeepCut/
├── README.md
├── Logo.png
├── docs/
│   └── images/                      # architecture.png
├── .github/workflows/               # CI (백엔드, Flutter)
├── Frontend/
│   ├── README.md                    #   앱 실행 방법
│   └── poc_app_usage/               #   Flutter 프로젝트
│       ├── lib/
│       │   ├── screens/             #     온보딩, 로그인, 권한, 구독 선택, 차트, What-If
│       │   ├── service/             #     API 호출, 사용 기록 전송
│       │   ├── datas/, model/       #     데이터 모델, 요금제 혜택 정보
│       │   ├── widgets/, utils/     #     공통 위젯, 로거, 네이티브 채널
│       │   └── config.dart          #     서버 주소
│       ├── android/                 #     실행 횟수 수집 코드(MainActivity.kt) 포함
│       ├── assets/                  #     앱 로고, 서비스 로고, 이미지
│       └── test/                    #     위젯, 연동 테스트
└── Backend/                         # FastAPI 서버
    ├── app/
    │   ├── routers/                 #   users, subscriptions, analysis, health
    │   ├── services/                #   사용자 캐싱, 가치 계산
    │   ├── db/                      #   models, schemas, session
    │   └── core/                    #   Firebase, Redis
    ├── init-db/                     #   분류 초기 데이터 SQL
    ├── k8s/                         #   Kubernetes 매니페스트
    ├── test/                        #   API 테스트
    ├── Dockerfile, docker-compose.yml, requirements.txt
    ├── README.md                    #   백엔드 실행 방법
    └── README-K8S.md                #   Docker Desktop Kubernetes 배포 가이드
```

## 6. 주요 API (backend)

| 경로 | 설명 |
| --- | --- |
| `POST /api/users/`, `GET /api/users/me`, `GET /api/users/` | 사용자 생성, 내 정보, 전체 목록 |
| `POST /api/subscriptions/`, `GET /api/subscriptions/` | 구독 등록, 내 구독 목록 |
| `GET /api/subscriptions/monthly?year=&month=` | 해당 월에 등록한 구독 |
| `GET`, `PUT`, `DELETE /api/subscriptions/{sub_id}` | 구독 조회, 수정, 삭제 |
| `PATCH /api/subscriptions/rating` | 별점 수정, 1회 비용 재계산 |
| `GET /api/statistic?month=YYYY-MM`, `GET /api/statistic/rating?month=YYYY-MM` | 월별 통계 (기본, 만족도 반영) |
| `GET /api/circleGraph?month=YYYY-MM`, `GET /api/whatif?month=YYYY-MM` | 원형 그래프, What-If 데이터 |
| `GET /health` | 서버 상태 확인 |

사용자별 API는 Firebase ID 토큰이 필요합니다. `GET /api/users/`와 `GET /health`는 토큰 없이 호출됩니다. 실행 후 Swagger UI(`/docs`)에서 전체 API를 확인할 수 있습니다.
