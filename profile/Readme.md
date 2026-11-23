
<div align="center">

# tikitaka

### 실시간 강의 필기 공유 및 AI 기반 질문 아카이빙 플랫폼

### 기록을 쌓고, 기억을 남기세요.

강의자료 위에 필기하고, 궁금한 위치에 질문하고,<br/>
강의가 끝난 뒤에도 질문과 답변을 다시 꺼내보세요.



![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

<br/>

**2026 캡스톤디자인 프로젝트**<br/>
🏆 2026 캡스톤디자인 경진대회 장려상



</div>

---

## 목차

- [프로젝트 소개](#프로젝트-소개)
- [서비스 링크](#서비스-링크)
- [팀 소개](#팀-소개)
- [주요 기능](#주요-기능)
- [서비스 이용 흐름](#서비스-이용-흐름)
- [화면 구성](#화면-구성)
- [기술 스택](#기술-스택)
- [시스템 아키텍처](#시스템-아키텍처)
- [핵심 설계](#핵심-설계)
- [운영 검증 및 개선](#운영-검증-및-개선)
- [시작 가이드](#시작-가이드)
- [향후 개선 방향](#향후-개선-방향)

<br/>

## 프로젝트 소개

> 질문의 부담은 낮추고, 질문과 답변을 저장하고 공유하며, 잊혀진 소통 방식을 되살리는 서비스.

강의 중 놓친 설명을 개인 노트에 적고, 궁금한 내용을 별도 게시판에 질문하면 강의자료와 학습 기록이 서로 떨어지기 쉽습니다. 같은 내용을 궁금해하는 학생들이 있어도 질문과 답변이 강의실 안에서 일회성으로 끝나기도 합니다.

**tikitaka는 강의자료를 중심으로 교수자의 실시간 필기, 학생의 개인 필기, 위치 기반 질문과 답변을 연결합니다.**

강의 중의 소통을 기록으로 남기고, 강의 이후에는 복습할 수 있는 학습 아카이브로 활용합니다.

| 해결하고자 하는 문제 | tikitaka의 접근 |
| --- | --- |
| 교수자의 필기를 따로 옮겨 적어야 하는 부담 | 교수자의 필기를 학생 화면에 실시간 공유 |
| 질문의 위치와 맥락을 설명하기 어려움 | 슬라이드의 특정 위치와 질문 연결 |
| 개인 필기와 공동 학습 기록이 뒤섞임 | 공유 필기와 개인 필기를 별도 레이어로 관리 |
| 강의 중 오간 질문과 답변이 사라짐 | 강의자료와 연결된 질문·답변 아카이브 제공 |
| 자료·공지·과제를 여러 도구에서 확인해야 함 | 강의 공간 중심으로 학습 활동 통합 |

<br/>


## 서비스 링크

| 구분 | 링크 |
| --- | --- |
| **서비스 바로가기** | [**tikitaka 서비스 이용하기**](https://tikitaka-frontend-v2.tikitakadev2026.workers.dev/) |
| Frontend | [tikitaka-frontend-v2](https://github.com/TikiTaka-devTeam/tikitaka-frontend-v2) |
| Backend | [tikitaka-backend-v2](https://github.com/TikiTaka-devTeam/tikitaka-backend-v2) |
| AI Service | [tikitaka-ai-server](https://github.com/TikiTaka-devTeam/tikitaka-ai-server) |


<br/>

## 팀 소개

<div align="center">

### Team tikitaka

**서로의 질문을 연결하고, 함께 성장하는 학습 환경을 만듭니다.**

<br/>

<table>
  <tr>
    <th align="center">GitHub ID</th>
    <th align="center">Role</th>
  </tr>
  <tr>
    <td align="center">chae-ring</td>
    <td align="center">Backend · AI</td>
  </tr>
  <tr>
    <td align="center">hyoddi</td>
    <td align="center">Backend </td>
  </tr>
  <tr>
    <td align="center">Novice-Dev-Robin</td>
    <td align="center">Frontend</td>
  </tr>
  <tr>
    <td align="center">choeyunjung</td>
    <td align="center">Frontend</td>
  </tr>
</table>

</div>

<br/>

## 주요 기능

### 1. 강의 공간 생성 및 참여

- 강의별 Space를 생성하고 참여 코드로 학생을 초대합니다.
- 강의자료, 공지, 과제, 질문을 하나의 강의 공간에서 관리합니다.
- 교수·조교·학생 역할과 조교에게 위임한 권한에 따라 이용 범위를 구분합니다.

### 2. 슬라이드 기반 실시간 필기 공유

- PDF 강의자료를 슬라이드 단위로 확인하며 필기합니다.
- 교수자의 공유 필기를 WebSocket으로 학생 화면에 전달하도록 설계했습니다.
- 필기 데이터를 저장해 강의 이후에도 다시 조회할 수 있도록 구성했습니다.

### 3. 학생 개인 필기

- 교수자의 공유 필기와 별도로 학생 자신의 필기를 작성합니다.
- 슬라이드별 개인 필기를 저장하고 다시 불러오는 구조를 제공합니다.
- 공유 내용과 개인 학습 기록을 함께 보며 복습할 수 있습니다.

### 4. 슬라이드 위치 기반 질문과 답변

- 강의자료의 궁금한 위치에 질문을 남깁니다.
- 질문을 자료와 슬라이드에 연결해 질문이 발생한 맥락을 유지합니다.
- 교수자는 질문을 확인하고 답변을 작성하며, 학생은 기존 질문과 답변을 다시 확인합니다.

### 5. 질문 아카이브

- 강의 중 생성된 질문과 답변을 강의 이후에도 조회합니다.
- 강의자료별 질문을 모아 확인하고 필요한 내용을 검색합니다.
- 다른 학생의 질문과 답변도 복습 자료로 활용합니다.

### 6. 강의 운영 통합 관리

- 강의 공지와 과제를 관리합니다.
- 시간표와 과제 마감일을 확인합니다.
- 강의 참여자 및 참여 요청을 관리합니다.

> 최신 Frontend v2 README 기준, 필기와 질문의 일부 기능은 구현 중입니다. 위 내용은 프로젝트 전체 기능과 설계 방향을 포함합니다.

### AI·음성 처리 연계

질문 아카이브의 탐색과 답변 기록을 보완하기 위해 별도 AI Service를 구성했습니다.

| 기능 | 처리 방향 |
| --- | --- |
| 강의자료 분석 | 강의자료 기반 Category 분석 |
| 질문 관련성 판단 | 질문이 강의자료와 관련되는지 판단 |
| 유사 질문 그룹화 | 질문 임베딩을 생성하고 관련 질문의 분류 지원 |
| Category 분류 | 기존 Category 분류 및 Primary Category 선정 |
| 질문 그룹 제목 생성 | 새로운 Question Cluster의 대표 제목 생성 |
| 음성 답변 기록 | 교수자의 음성 답변을 STT로 변환 |
| 음성 답변 정규화 | 음성 인식 결과를 읽기 쉬운 텍스트로 정리 |

**[AI Server Repository](https://github.com/TikiTaka-devTeam/tikitaka-ai-server)**

AI Server는 질문 분석과 음성 처리 결과를 생성하고, Spring Backend가 데이터 저장과 트랜잭션, Category 및 Cluster 관리, pgvector 검색을 담당합니다.

<br/>

## 서비스 이용 흐름

| 단계 | 교수자 | 학생 |
| --- | --- | --- |
| 강의 준비 | 강의 공간 생성, 자료 업로드, 참여 코드 공유 | 코드로 참여하고 강의자료 확인 |
| 강의 진행 | 슬라이드 필기 및 학생 질문 확인 | 공유 필기 확인, 개인 필기와 위치 기반 질문 작성 |
| 질의응답 | 질문에 답변하고 기록 관리 | 답변과 다른 학생의 질문 확인 |
| 강의 이후 | 자료·공지·과제 및 질문 아카이브 관리 | 필기·질문·답변을 다시 확인하며 복습 |

<br/>

## 화면 구성

<!-- 실제 UI 스크린샷 업로드 후 이미지 경로 추가 -->

| 대시보드 | 강의 공간 |
| --- | --- |
| 시간표와 과제 마감일 확인 | 강의자료·공지·과제 확인 |
| **강의 노트** | **질문 아카이브** |
| 슬라이드·공유 필기·개인 필기·위치 질문 | 자료별 질문 목록 및 답변 확인 |

<br/>

## 기술 스택

### Frontend

<p align="left">
  <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Vite_8-646CFF?style=flat-square&logo=vite&logoColor=white"/>
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square"/>
  <img src="https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white"/>
  <img src="https://img.shields.io/badge/PDF.js-E34F26?style=flat-square"/>
  <img src="https://img.shields.io/badge/STOMP.js-010101?style=flat-square"/>
  <img src="https://img.shields.io/badge/Tiptap-111111?style=flat-square"/>
</p>

### Backend

<p align="left">
  <img src="https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white"/>
  <img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white"/>
  <img src="https://img.shields.io/badge/Apache_PDFBox-D22128?style=flat-square"/>
</p>

### Database & Infrastructure

<p align="left">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/Amazon_S3-569A31?style=flat-square&logo=amazons3&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white"/>
</p>

### AI Service

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white"/>
  <img src="https://img.shields.io/badge/Sentence_Transformers-FF9D00?style=flat-square"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
</p>



</div>

<br/>

### 기술별 역할

| 영역 | 기술 | 역할 |
| --- | --- | --- |
| Frontend | React 19, Vite 8, JavaScript | 강의 UI 및 웹 서비스 개발 |
| 상태 관리 | Zustand | 클라이언트 상태 관리 |
| 화면 렌더링 | Canvas, PDF.js | 필기 및 PDF 슬라이드 표시 |
| API 통신 | Axios, REST API | 인증·강의·자료·질문 데이터 연동 |
| 실시간 통신 | WebSocket, STOMP.js | 실시간 필기 메시지 송수신 |
| Backend | Java 17, Spring Boot 4.1 | 서비스 비즈니스 로직 및 API |
| 데이터 접근 | Spring Data JPA | 영속성 계층 및 데이터 관리 |
| 인증 | Spring Security, JWT | 인증과 권한 검증 |
| DB 관리 | Flyway | 데이터베이스 스키마 마이그레이션 |
| Database | PostgreSQL, pgvector | 서비스 데이터 및 벡터 검색 |
| 파일 처리 | PDFBox, Amazon S3 | PDF 처리 및 파일 저장 연계 |
| AI Service | Python, FastAPI | AI 분석 및 음성 처리 API |
| AI 모델 | Sentence Transformers, PyTorch | 질문 임베딩 및 AI 처리 |
| 모니터링 | Spring Actuator, Prometheus | 서버 지표 수집 및 관측 |
| 웹 배포 | Cloudflare | Frontend 정적 리소스 제공 |

<br/>

## 시스템 아키텍처

### 서비스 배포 구성

**Frontend 서비스 주소**

https://tikitaka-frontend-v2.tikitakadev2026.workers.dev/

현재 제공된 서비스 주소는 Cloudflare의 `workers.dev` 도메인을 사용합니다.

Frontend는 React와 Vite 기반으로 구성되며, 사용자의 브라우저에서 Spring Boot Backend에 REST API 요청을 보내고 실시간 메시지를 주고받도록 설계했습니다.

기존 운영 환경에서는 Spring Boot와 Python AI Service를 하나의 EC2 인스턴스에서 운영하고 PostgreSQL 및 파일 저장 서비스를 연동했습니다.

아래는 기존 운영 환경을 기준으로 작성한 아키텍처입니다.

<div align="center">

<img width="900" alt="tikitaka 초기 아키텍처" src="https://github.com/user-attachments/assets/7e55b354-4c0c-4273-9d3a-1b966bff0409" />

</div>

> 최신 Frontend v2 저장소의 GitHub Actions는 빌드 검증 및 알림을 수행하도록 구성되어 있습니다. Cloudflare 서비스 주소와 해당 워크플로의 배포 자동화 여부는 구분합니다.

### 대규모 운영을 위한 확장 설계

동시 접속 증가와 AI 처리 부하를 고려해 서버 이중화와 자원 분리를 설계했습니다.

| 구성 요소 | 확장 방향 | 목적 |
| --- | --- | --- |
| 진입 지점 | ALB 도입 | 여러 Spring Boot 서버로 요청 분산 |
| Backend | Spring Boot 서버 이중화 및 인스턴스 확장 | 처리 용량 확대 및 단일 서버 의존도 완화 |
| 실시간 메시지 | RabbitMQ 외부 STOMP 브로커 연계 | 서로 다른 서버에 연결된 사용자 간 필기 전달 |
| AI Service | 별도 실행 자원으로 분리 | AI 처리 부하와 강의 서비스 부하 분리 |

<div align="center">

<img width="900" alt="tikitaka 확장 아키텍처" src="https://github.com/user-attachments/assets/5b0c8cef-5938-48a1-a33e-bf28ef5544de" />

</div>

> 위 구성은 향후 확장을 위한 설계안이며 실제 배포 완료 구조와 구분합니다.

<br/>

## 핵심 설계

### 1. 공유 필기와 개인 필기 분리

슬라이드에 표시되는 교수자의 필기와 학생 자신의 필기를 분리해 관리합니다.

공유 필기는 강의 참여자에게 전달하고, 개인 필기는 작성자에게 연결해 저장합니다.

이를 통해 학생은 교수자의 설명을 놓치지 않으면서 자신만의 학습 기록을 유지할 수 있습니다.

### 2. 필기 전송과 영속 저장

실시간 메시지는 강의 중 다른 사용자의 화면을 갱신하는 데 사용하고, 저장된 필기 데이터는 이후 조회와 복습에 사용합니다.

빠른 필기에서 저장 요청이 과도하게 누적되지 않도록 프론트엔드의 적응형 묶음 전송을 적용했습니다.

### 3. 자료와 질문의 맥락 연결

질문을 강의자료, 슬라이드, 위치 정보와 연결해 관리합니다.

질문 목록에서 답변을 찾은 뒤에도 어떤 자료의 어느 부분에서 나온 질문인지 확인할 수 있도록 구성했습니다.

### 4. 역할과 위임 권한

| 역할 | 권한 범위 |
| --- | --- |
| 교수 | 강의 공간 운영 및 권한 관리 |
| 조교 | 교수가 위임한 멤버·자료·공지·질문·과제 관리 권한 |
| 학생 | 참여 강의의 공개 자료 이용, 개인 필기 및 질문, 과제 참여 |

API 설계에서는 역할뿐 아니라 강의 참여 승인 상태와 조교의 개별 권한을 함께 검증합니다.

### 5. AI Service와 Backend의 책임 분리

AI Server는 문서 분석, 질문 분류 및 임베딩, 질문 그룹 제목 생성, 음성 인식 등을 담당합니다.

Spring Backend는 데이터 저장과 트랜잭션, Category 및 Cluster 관리, pgvector 검색을 담당합니다.

AI Service가 핵심 서비스 DB를 직접 수정하지 않도록 책임을 분리했습니다.

**[AI Server 상세 구현 보기](https://github.com/TikiTaka-devTeam/tikitaka-ai-server)**

<br/>

## 운영 검증 및 개선

### 필기 동시 처리 검증

**2026-11-01 검증 기록 기준**

| 항목 | 내용 |
| --- | --- |
| 환경 | EC2 t3.micro, Spring Boot·Nginx·Python AI 단일 인스턴스 운영 |
| 검증 조건 | 공유 필기 수신자 30명과 개인 필기 작성자 20명 동시 동작 |
| 확인 내용 | 해당 조건에서 필기 수신 및 저장 동작의 정합성 확인 |
| 발견 문제 | 빠른 필기 입력 시 저장 대기 누적 |
| 적용한 개선 | 프론트엔드 적응형 묶음 전송 |
| 후속 분석 | DB 연결 점유와 요청 처리 시간 프로파일링 |

이 결과는 해당 테스트 조건에서의 동작 검증이며, 서비스의 최대 수용 인원이나 지연 시간 SLA를 의미하지 않습니다.

### 교육 현장 피드백

강사 및 스터디 사용 경험을 바탕으로 개선 항목을 수집했습니다.

| 사용자 의견 | 반영 및 개선 방향 |
| --- | --- |
| 실시간 필기 공유로 반복 안내 부담 감소 | 핵심 강의 기능으로 유지 및 개선 |
| 질문 위치 확인과 통합 관리가 편리함 | 자료와 질문의 연결 유지 |
| 강의자료 업로드 지연 및 버퍼링 | 업로드 및 자료 처리 성능 개선 우선 |
| 자료 화질 개선 필요 | 화질 개선 완료 |
| 확대·축소와 동영상 활용 필요 | 후속 기능으로 검토 |

별도 설문 응답자 2명 모두 사용 의향을 밝혔습니다. 소규모 피드백이므로 전체 사용자 집단에 대한 검증과 구분해 해석합니다.

<br/>

## 시작 가이드

tikitaka는 Frontend, Backend, AI Service가 연동되는 프로젝트입니다.

최신 버전 기준으로 각 저장소에서 의존성과 환경 설정을 관리합니다.

### 1. Frontend

**Repository:** [tikitaka-frontend-v2](https://github.com/TikiTaka-devTeam/tikitaka-frontend-v2)

```bash
git clone https://github.com/TikiTaka-devTeam/tikitaka-frontend-v2.git
cd tikitaka-frontend-v2
pnpm install
cp .env.example .env
pnpm dev
```

`.env`에 실행할 Backend API 주소를 설정합니다.

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

빌드 및 정적 분석:

```bash
pnpm lint
pnpm build
```

**[Frontend 실행 및 개발 가이드](https://github.com/TikiTaka-devTeam/tikitaka-frontend-v2/blob/main/README.md)**

### 2. Backend

**Repository:** [tikitaka-backend-v2](https://github.com/TikiTaka-devTeam/tikitaka-backend-v2)

```bash
git clone https://github.com/TikiTaka-devTeam/tikitaka-backend-v2.git
cd tikitaka-backend-v2
```

Backend는 Java 17과 Gradle Wrapper 기반으로 구성되어 있습니다.

실행 전 PostgreSQL 연결, JWT 설정, 파일 저장 및 연동 서비스 환경 변수를 준비해야 합니다.

환경 설정 및 운영 문서는 저장소의 `.env.example`, `docs`, `compose.yaml` 등을 참고합니다.

**[Backend 저장소](https://github.com/TikiTaka-devTeam/tikitaka-backend-v2)**

### 3. AI Service

**Repository:** [tikitaka-ai-server](https://github.com/TikiTaka-devTeam/tikitaka-ai-server)

```bash
git clone https://github.com/TikiTaka-devTeam/tikitaka-ai-server.git
cd tikitaka-ai-server
```

AI Service는 Python과 FastAPI 기반으로 구성되어 있으며, 별도 Docker 컨테이너로 실행할 수 있도록 구성되어 있습니다.

환경 변수와 모델 설정, 내부 API 및 실행 방법은 AI Server의 README를 참고합니다.

**[AI Server 실행 가이드](https://github.com/TikiTaka-devTeam/tikitaka-ai-server/blob/main/README.md)**

### 4. 서비스 연동 확인

1. PostgreSQL 및 필요한 외부 서비스 연결을 준비합니다.
2. AI Service와 Spring Backend를 실행합니다.
3. Frontend 환경 변수에 Backend API 주소를 설정합니다.
4. Frontend를 실행합니다.
5. 강의 공간 생성 및 참여, 자료 조회, 필기와 질문 기능의 현재 구현 상태를 확인합니다.

<br/>

## 향후 개선 방향

| 방향 | 개선 항목 |
| --- | --- |
| 자료 이용 성능 | 강의자료 업로드 및 처리 시간 단축 |
| 필기 편의성 | 확대·축소, 올가미 선택, 필기 도구 확장 |
| 화면 선택권 | 학생 화면에서 교수 필기 표시 On/Off |
| 자료 편집 | 추가 필기를 위한 빈 페이지 삽입·삭제 |
| 학습 콘텐츠 | 동영상 업로드 및 사전학습 지원 |
| AI 학습 지원 | 질문 분류 및 유사 질문 그룹화 고도화 |
| 운영 확장 | 서버 이중화, 외부 메시지 브로커, AI 자원 분리 |
| 성능 관측 | 저장 대기 시간, 오류율, DB 연결 사용량 측정 |

<br/>

---

<div align="center">

### 📚 tikitaka

**질문부터 이해까지, 배움의 모든 순간을 함께.**

강의 중의 소통을, 강의 이후의 학습 자산으로.

<br/>

[서비스 바로가기](https://tikitaka-frontend-v2.tikitakadev2026.workers.dev/) |
[GitHub Organization](https://github.com/TikiTaka-devTeam) |
[Frontend](https://github.com/TikiTaka-devTeam/tikitaka-frontend-v2) |
[Backend](https://github.com/TikiTaka-devTeam/tikitaka-backend-v2) |
[AI Service](https://github.com/TikiTaka-devTeam/tikitaka-ai-server)

</div>
