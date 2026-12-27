<div align="center">

<h1>고르디 (Gordi)</h1>

<h3>친구와 함께 고르는 의상 티어메이커</h3>

AI가 추천한 옷을 아바타에 입혀 보고 친구들과 순위를 매기며 고르는 서비스

<br />

<img src="docs/images/6_티어메이킹방.png" width="100%" alt="가상 피팅과 티어메이커, 피팅 보관함이 있는 공동 티어메이커 방" />

</div>

<br />

## 프로젝트 소개

옷을 고르고 다른 사람에게 어떻게 보일지 고민하는 과정은 번거롭습니다. 그러다 보니 대충 사거나 어떻게 코디해야 할지 몰라 망설이는 경우가 많습니다.

친구나 가족과 쇼핑을 가면 서로 의견을 주고받으며 옷을 고르는 재미가 있습니다. 고르디는 온라인에서도 함께 고를 수 있도록 의상에 등급을 매기는 티어메이커를 활용했습니다.

삼성 청년 SW·AI 아카데미 공통 프로젝트로 2026년 7월 6일부터 8월 14일까지 7명이 함께 개발했습니다.

<br />

## 주요 기능

### 1. AI 의상 추천

카테고리와 예산, 선호하는 분위기를 선택하면 어울리는 옷을 추천합니다.

- **상황에 맞는 추천**<br />
  면접이나 여행처럼 옷을 입을 상황을 직접 입력할 수 있습니다.
- **일부만 다시 추천받기**<br />
  마음에 들지 않는 옷만 골라 다른 옷으로 바꿀 수 있습니다.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/images/3_의상추천옵션.png" width="100%" alt="의상 추천 조건을 입력하는 화면" /></td>
    <td width="50%" valign="top"><img src="docs/images/4_의상추천결과.png" width="100%" alt="추천받은 의상 목록" /></td>
  </tr>
  <tr>
    <td align="center">추천 조건 입력</td>
    <td align="center">추천 결과</td>
  </tr>
</table>

<br />

### 2. 친구와 함께 고르는 티어메이커

추천받은 옷으로 방을 만들고 최대 4명이 함께 순위를 정합니다.

- **초대하기**<br />
  방 코드나 링크를 공유해 친구를 초대합니다.
- **실시간 보드**<br />
  옷을 드래그해 등급을 정하고 서로의 커서를 확인합니다.
- **음성 대화**<br />
  티어메이커 화면에서 바로 대화할 수 있습니다.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/images/5_티어메이킹대기실.png" width="100%" alt="방 코드와 참여자를 확인하는 대기실" /></td>
    <td width="50%" valign="top"><img src="docs/images/7_티어메이킹결과.png" width="100%" alt="확정된 의상 순위와 가상 피팅 결과" /></td>
  </tr>
  <tr>
    <td align="center">참여자를 기다리는 대기실</td>
    <td align="center">티어메이커 결과</td>
  </tr>
</table>

<br />

### 3. 아바타 가상 피팅

나와 비슷한 체형의 아바타에 고른 옷을 입혀 봅니다.

- **체형 설정**<br />
  성별과 키, 몸무게, 체형을 선택해 아바타를 설정합니다.
- **착용 방식**<br />
  상의를 넣어 입을지 등을 선택하고 추가 요청을 입력할 수 있습니다.
- **결과 공유**<br />
  생성한 이미지는 방에 있는 친구들과 함께 봅니다.

가상 피팅 이미지는 옷을 비교하기 위한 참고용이며 실제 치수나 핏과 다를 수 있습니다.

<br />

### 4. 기록

마이페이지에서 프로필과 아바타를 수정하고 이전에 함께 정한 순위를 다시 볼 수 있습니다.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/images/8_마이페이지.png" width="100%" alt="프로필과 아바타를 수정하는 마이페이지" /></td>
    <td width="50%" valign="top"><img src="docs/images/9_마이페이지2.png" width="100%" alt="이전 티어메이커 기록 목록" /></td>
  </tr>
  <tr>
    <td align="center">프로필과 아바타</td>
    <td align="center">티어메이커 기록</td>
  </tr>
</table>

<br />

## 팀 구성

| 구분 | 인원 | 담당 |
| --- | :-: | --- |
| 프론트엔드 | 3명 | 화면 설계와 구현, 실시간 티어메이커, 음성 대화 |
| 백엔드 | 3명 | API와 인증, WebSocket, 데이터베이스, 배포 |
| AI | 1명 | 의상 추천, 가상 피팅, 상품 데이터 구축 |

<br />

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| 프론트엔드 | React, JavaScript, TanStack Query, Zustand, Tailwind CSS |
| 실시간 통신 | WebSocket(STOMP), LiveKit |
| 백엔드 | Java, Spring Boot, Spring Security, JPA, MySQL, Redis |
| AI | Python, FastAPI, Gemini Embedding 2, Nano Banana 2 |
| 배포 | Docker, Nginx, Jenkins, AWS EC2, S3 |

<br />

## 시스템 구조

Nginx에서 요청을 받아 화면과 API, AI 서버, 음성 서버로 전달합니다.

<img src="docs/images/아키텍처.png" width="720" alt="Nginx가 React, Spring Boot, FastAPI, LiveKit을 연결하는 시스템 구조" />

### 의상 추천 과정

입력한 조건과 비슷한 상품을 찾은 뒤 색상과 계절, 스타일을 기준으로 순위를 정합니다.

<img src="docs/images/추천파이프라인.png" width="100%" alt="입력 검증부터 추천 이유 생성까지 7단계로 이루어진 의상 추천 과정" />

### 가상 피팅 과정

아바타의 체형과 옷의 치수를 비교해 핏을 계산하고 착용 이미지를 생성합니다.

<img src="docs/images/가상피팅파이프라인.png" width="100%" alt="핏 계산, 프롬프트 구성, 이미지 생성, 결과 저장으로 이루어진 가상 피팅 과정" />

<br />

## 문제 해결

- **화면이 달라도 같은 옷을 가리키는 커서**<br />
  화면마다 보드의 크기가 달라 좌표 대신 어떤 옷의 어느 위치인지를 공유했습니다.
- **모든 참여자에게 같은 보드 보여주기**<br />
  보드의 버전을 비교해 늦게 들어온 참여자의 화면을 맞추고 드래그 중인 옷은 다른 참여자가 옮기지 못하도록 했습니다.
- **상황에 맞는 옷 추천하기**<br />
  부족한 상품과 상황 정보를 추가해 팀원이 평가한 적합률을 77.2%에서 92.7%로 높였습니다.
- **가상 피팅 모델 선정**<br />
  모델의 이름을 가리고 7개 모델의 결과를 비교해 선택했습니다.

자세한 과정은 [문제 해결 기록](docs/problemSolving.md)에 정리했습니다.

<br />

## AI 활용

개발 과정에서 아래처럼 AI 도구를 사용했습니다.

- **프론트엔드 개발 규칙**<br />
  AI로 작성한 코드도 같은 구조를 따르도록 폴더 위치와 API 요청 방식을 [agents.md](frontend/agents.md)에 정했습니다.
- **추천 기능 개발**<br />
  Claude Code와 Codex를 사용하면서 현재 상태와 다음 작업을 [인수인계 문서](docs/ai/CLAUDE_CODE_HANDOFF_AI_RECOMMENDATION_2026-08-01.md)로 남겨 이어서 작업했습니다.
- **상품 데이터 구축**<br />
  Grok Build로 상품 데이터를 수집하고 정리했습니다. 수집 간격과 중단 조건은 [수집 정책](docs/ai/garment-data-collection-policy-v1.md)으로 먼저 정했습니다.

<br />

## 실행 방법

Docker와 OpenRouter API 키가 필요합니다.

1. 저장소를 받습니다.

   ```bash
   git clone https://github.com/ghida5130/gordi.git
   cd gordi
   ```

2. 환경 변수 파일을 만들고 값을 입력합니다.

   ```bash
   cp .env.example .env
   cp ai/.env.example ai/.env
   ```

3. Docker 네트워크를 만들고 데이터베이스와 전체 서비스를 차례로 실행합니다.

   ```bash
   docker network create app-network
   docker compose up -d
   docker compose -f docker-compose.local.yml up -d --build
   ```

| 서비스 | 주소 |
| --- | --- |
| 화면 | `http://localhost` |
| 백엔드 API | `http://localhost/api/` |
| AI API | `http://localhost/ai/` |
| API 문서 | `http://localhost/api/swagger-ui/index.html` |

환경 변수와 배포 방법은 [빌드 및 배포 환경](exec/빌드_및_배포_환경_정리.md)에서 확인할 수 있습니다.

### 폴더 구조

```text
gordi/
├── frontend/   React 화면
├── backend/    Spring Boot API와 WebSocket
├── ai/         의상 추천과 가상 피팅
├── docs/       문제 해결 기록, AI와 백엔드 문서, 이미지
└── exec/       빌드와 배포 문서
```
