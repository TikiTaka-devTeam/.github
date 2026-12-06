<div align="center">

<img src="https://raw.githubusercontent.com/TikiTaka-devTeam/.github/main/profile/assets/logo.svg" width="220" alt="tikitaka">

# tikitaka (티키타카)

**기록을 쌓고, 기억을 남기세요**

강의자료 위에 필기하고, 궁금한 위치에 바로 질문하고, 강의가 끝난 뒤에도 질문과 답변을 다시 꺼내 보는 강의 노트 서비스예요.

[서비스 바로가기](https://tikitaka-frontend-v2.tikitakadev2026.workers.dev/) &nbsp;·&nbsp; [프론트엔드](https://github.com/TikiTaka-devTeam/tikitaka-frontend-v2) &nbsp;·&nbsp; [백엔드](https://github.com/TikiTaka-devTeam/tikitaka-backend-v2) &nbsp;·&nbsp; [AI 서버](https://github.com/TikiTaka-devTeam/tikitaka-ai-server)

<br>

<img src="https://raw.githubusercontent.com/TikiTaka-devTeam/.github/main/profile/assets/dashboard.webp" width="100%" alt="tikitaka 대시보드. 이번 학기 시간표에 운영체제, 데이터베이스, 컴퓨터네트워크, 캡스톤디자인 강의가 요일별로 놓여 있고, 오른쪽에 다음 강의와 마감이 가까운 과제 네 개가 보인다">

<br>

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)

2026 캡스톤디자인 프로젝트 · 2026 캡스톤디자인 경진대회 장려상 · 2026 캡스톤 페스티벌 우수상

</div>

<br>

## 왜 만들었나요

강의 중에 놓친 설명은 개인 노트에, 궁금한 점은 별도 게시판에 적다 보면 강의자료와 학습 기록이 따로 놀아요. 같은 내용을 궁금해하는 학생이 여럿이어도 질문과 답변은 강의실 안에서 한 번 오가고 사라져요.

| 불편한 점 | tikitaka의 방법 |
| --- | --- |
| 교수님 필기를 따로 옮겨 적어야 함 | 교수님 필기가 학생 화면에 실시간으로 그려져요 |
| 질문할 때 어디 내용인지 설명하기 어려움 | 슬라이드의 궁금한 위치를 눌러 그 자리에 질문을 남겨요 |
| 공유 필기와 내 필기가 섞임 | 교수님 필기와 내 필기를 다른 레이어로 따로 저장해요 |
| 강의 중 오간 질문과 답변이 사라짐 | 질문과 답변을 강의자료별로 모아 두고 AI가 주제별로 묶어 줘요 |

<br>

## 슬라이드 위에 바로 필기

PDF 강의자료를 슬라이드 단위로 넘기며 펜, 형광펜, 도형, 올가미, 키보드로 필기해요. 교수님 필기는 WebSocket(STOMP)으로 수업을 듣는 학생 화면에 바로 그려지고, 학생 필기는 본인에게만 보이는 레이어에 따로 저장돼요.

<div align="center">
<img src="https://raw.githubusercontent.com/TikiTaka-devTeam/.github/main/profile/assets/note.webp" width="820" alt="SJF 슬라이드에서 펜을 골라 빨간색으로 P4 막대에 동그라미를 치고 평균 대기 시간 식에 밑줄을 긋는다. 이어서 형광펜을 노란색으로 바꿔 평균 대기 시간이 최소인 최적 알고리즘 문장을 칠한다">
</div>

## 궁금한 자리에 질문

질문 등록을 누르고 슬라이드에서 궁금한 위치를 찍으면 그 자리에 질문이 붙어요. 질문 목록에서 다른 사람의 질문을 누르면 슬라이드 위 질문 위치와 교수님 답변이 함께 보여요.

<div align="center">
<img src="https://raw.githubusercontent.com/TikiTaka-devTeam/.github/main/profile/assets/question.webp" width="820" alt="질문 등록을 누르고 슬라이드의 P2 막대를 찍자 오른쪽에 질문하기 창이 열린다. 제목과 내용을 입력해 질문을 등록하고, 질문 목록에서 P4가 먼저 실행되는 이유가 뭔가요를 누르면 슬라이드의 P4 위치에 말풍선이 뜨고 오른쪽에 교수님 답변이 나온다">
</div>

## 질문 아카이브

강의가 끝나도 질문과 답변은 남아요. 강의자료를 고르면 AI가 나눈 주제(카테고리)가 나오고, 주제를 눌러 같은 내용을 물은 질문만 모아 볼 수 있어요. 질문을 열면 질문이 나온 슬라이드와 답변이 함께 보여요.

<div align="center">
<img src="https://raw.githubusercontent.com/TikiTaka-devTeam/.github/main/profile/assets/archive.webp" width="820" alt="질문 페이지에서 자료별 질문 탐색으로 5주차 CPU 스케줄링을 고르자 SJF, Round Robin, 평가 기준 카테고리가 나온다. SJF를 누르면 SJF 질문 세 개만 남고, 그중 하나를 열면 질문이 나온 슬라이드와 답변이 보인다">
</div>

<br>

## AI가 하는 일

AI 서버는 분석 결과만 돌려주고, 저장과 검색은 Spring 백엔드가 맡아요. AI 서버가 서비스 DB를 직접 고치지 않도록 역할을 나눴어요.

| 기능 | 방법 |
| --- | --- |
| 강의자료 주제 뽑기 | 강의자료를 올리면 GPT-5 mini가 내용을 읽고 질문을 나눌 카테고리를 만들어요 |
| 질문 분류 | 새 질문이 강의와 관련 있는지 판단하고, 확신도가 0.75 이상인 카테고리에 넣어요 |
| 비슷한 질문 묶기 | 다국어 Sentence Transformers 모델(768차원)로 질문을 임베딩하고, PostgreSQL pgvector로 비슷한 질문을 찾아 묶고 묶음 제목을 지어요 |
| 음성 답변 | 교수님이 말로 한 답변을 받아 적고 읽기 쉬운 문장으로 다듬어요 |

<br>

## 시스템 구성

```mermaid
flowchart LR
    U["브라우저 (React PWA)"] -->|"REST · STOMP"| API["백엔드<br/>Spring Boot"]
    API --> DB[("PostgreSQL<br/>pgvector")]
    API --> S3[("Amazon S3<br/>강의자료 PDF")]
    API -->|"질문 · 자료 분석 요청"| AI["AI 서버<br/>FastAPI"]
    AI --> LLM["OpenAI API<br/>GPT-5 mini · 음성 인식"]
```

- 필기는 획 단위로 모아 한 번에 저장하고, 빠르게 많이 그려도 저장 요청이 쌓이지 않도록 묶음 크기를 상황에 맞게 바꿔요.
- 교수, 조교, 학생 역할을 나누고, 조교에게는 교수가 맡긴 권한(자료, 공지, 질문, 과제 관리)만 열어 줘요.
- 강의자료, 공지, 과제, 멤버 관리까지 강의 하나에 필요한 일을 한 공간에서 처리해요.
- 프론트엔드는 Cloudflare에서 서비스하고, 백엔드와 AI 서버는 Docker로 띄워 AWS에서 운영해요. Prometheus로 서버 지표를 모아요.

<div align="center">
<img width="900" alt="tikitaka 운영 아키텍처" src="https://github.com/user-attachments/assets/7e55b354-4c0c-4273-9d3a-1b966bff0409" />
</div>

<br>

## 운영하며 확인한 것

| 항목 | 내용 |
| --- | --- |
| 동시 필기 | EC2 t3.micro 한 대에서 교수 필기를 받는 학생 30명과 개인 필기를 쓰는 학생 20명이 동시에 쓰는 상황을 시험해 필기가 빠짐없이 저장되는 것을 확인했어요 |
| 저장 지연 | 빠르게 필기하면 저장 대기가 쌓이는 문제를 찾아 프론트엔드에서 묶음 전송으로 고쳤어요 |
| 현장 피드백 | 실제 강의와 스터디에서 써 보고 받은 의견으로 자료 화질을 개선했고, 업로드 속도와 확대 · 축소를 다음 과제로 정했어요 |

<br>

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React 19, Vite 8, React Router, Zustand, Axios, PDF.js, STOMP.js, Tiptap, PWA |
| Backend | Java 17, Spring Boot 4.1, Spring Security, JWT, Spring Data JPA, WebSocket (STOMP), Flyway, Apache PDFBox |
| Database · Storage | PostgreSQL, pgvector, Amazon S3 |
| AI | Python, FastAPI, Pydantic, Sentence Transformers, PyTorch, OpenAI API |
| Infra | AWS EC2, Docker, GitHub Actions, Cloudflare, Prometheus |

<br>

## 저장소

| 저장소 | 내용 |
| --- | --- |
| [tikitaka-frontend-v2](https://github.com/TikiTaka-devTeam/tikitaka-frontend-v2) | 웹 앱 (현재 버전) |
| [tikitaka-backend-v2](https://github.com/TikiTaka-devTeam/tikitaka-backend-v2) | 강의 · 필기 · 질문 · 과제 API 서버 (현재 버전) |
| [tikitaka-ai-server](https://github.com/TikiTaka-devTeam/tikitaka-ai-server) | 자료 분석 · 질문 분류 · 음성 인식 서버 |
| [semantic-question-clustering](https://github.com/TikiTaka-devTeam/semantic-question-clustering) | 질문 묶기 실험 |
| [tikitaka-frontend](https://github.com/TikiTaka-devTeam/tikitaka-frontend) · [tikitaka-backend](https://github.com/TikiTaka-devTeam/tikitaka-backend) | 디자인 변경 전 첫 버전 |
