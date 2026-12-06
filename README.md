# Haechan Kim (김해찬)

> 문제를 해결하기 위해 적절한 기술과 아키텍처를 선택하고,<br>
> 단단한 백엔드·보안 설계 위에 스펙 기반 AI 워크플로우를 결합해 검증 가능한 시스템을 끝까지 구현합니다.

[Portfolio](https://k-haechan.github.io/) · [Email](mailto:gibbm1127@naver.com) · [Solved.ac](https://solved.ac/gocks0203)

---

## Featured Projects

### Hakku (학꾸) — SSAFY 1학기 관통 프로젝트 최우수상 (서울 17반 1등)
AI 퍼스널컬러 커머스·커뮤니티 플랫폼 (폴리글랏 MSA) · 2인 페어프로그래밍 · `2026.05 – 06` · [Repo](https://github.com/k-haechan/hakku) · [Live](https://hakku.rearleg.com/)

- **Intent-first 멱등 결제**: `idempotency_key` UNIQUE로 PENDING 의도를 선커밋하고 PG 호출을 트랜잭션 밖에서 수행해 이중 결제·커밋-실패 갭 차단
- **Transactional Outbox + Kafka**: 상태 변경과 이벤트를 단일 트랜잭션으로 기록, `acks=all`·멱등 프로듀서·DEAD 격리로 이벤트 유실 0
- **웹훅·스토리지 보안**: PG 웹훅 HMAC-SHA256 상수시간 검증, 이미지 I/O를 Go 서버로 분리하고 Bearer JWT 소유자 검증 적용
- `Java 17` `Spring Boot` `Kafka` `PostgreSQL` `Redis` `Go` `FastAPI` `Docker`

### SSAFY Study Platform
AI 자동 퀴즈·실시간 알림 비동기 스터디 플랫폼 (**스터디원 20명 실사용**) · 1인 백엔드/인프라 · `2026.02 – 03` · [Repo](https://github.com/k-haechan/study_backend) · [Live](https://www.ssafy-study.site/)

- **LLM 퀴즈 파이프라인**: Groq(Llama 3.3-70B)로 학습 본문을 구조화된 객관식 퀴즈로 자동 생성·서버 자동 채점
- **S3 고아 이미지 정리**: `ImageStatus` 상태 추적과 `ImageCleanupScheduler`로 미연결 리소스 주기적 정리
- **이벤트 기반 SSE 알림**: `NotificationCreatedEvent → EventListener → PushService` 디커플링으로 경량 실시간 알림 구현
- `Spring Boot` `MySQL` `Redis` `Flyway` `Groq API` `AWS S3` `SSE`

| Project | Role & Stack | Key Result | Period |
|---|---|---|---|
| [**SNS Service**](https://github.com/k-haechan/sns1-server) | 1인 설계·인프라·배포 (`Spring Boot` · `Terraform` · `AWS`) | 193 커밋 직접 작성 · **AWS Java SDK 버그 발견·제보 (#6127)** | `2025.07 – 09` |
| [**Cotree**](https://github.com/k-haechan/WEB3_4_SsamMuDan_BE) | 온라인 교육 플랫폼 회원/인증 전담 (`Spring Boot` · `OAuth2` · `QueryDSL`) | 복합 인덱스 설계로 리뷰 조회 응답 **2배+ 개선** (783ms→) | `2025.03 – 05` |

---

## Stack & AI Workflow

| Area | Stack / Tools |
|---|---|
| **Backend & Data** | `Java` · `Spring Boot` · `Spring Security` · `JPA` · `MySQL` · `PostgreSQL` · `Redis` · `Kafka` |
| **Infra & Test** | `AWS (EC2·S3·RDS·CloudFront)` · `Docker` · `Terraform` · `GitHub Actions` · `JUnit5` · `Mockito` |
| **Languages** | `Java` · `Python` · `C/C++` · `Go` |
| **AI · Coding & Agents** | `Claude` · `ChatGPT` · `Antigravity` |
| **AI · Agent Workspace** | `Orca` · `Aside` |
| **AI · Research & Learning** | `Gemini` · `NotebookLM` |
| **Methodology** | `Spec-Driven Development` · `superpowers` · `gstack` · `bmad` |

---

## Background

- **삼성 청년 SW AI 아카데미 (SSAFY)** · SW 역량 강화 (`2026.01 – 현재`) — 1학기 관통 프로젝트 최우수상 (서울 17반 1등)
- **프로그래머스 데브코스** · 클라우드 기반 백엔드 엔지니어링 (`2024.11 – 2025.04`) — Spring · Terraform IaC · CI/CD
- **국민대학교** · 정보보안암호수학과 (`2018.03 – 2024.02`) — C/C++ 암호 모듈 최적화 · PKI 인증/서명 구현
- **자격증** · `정보처리기사` · `SQLD` · `빅데이터분석기사`

---

## Activity

<p>
  <a href="https://github.com/k-haechan">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/k-haechan/k-haechan/stats/stats-dark.svg" />
      <img src="https://raw.githubusercontent.com/k-haechan/k-haechan/stats/stats-light.svg" alt="GitHub Stats" height="165" />
    </picture>
  </a>
  <a href="https://github.com/k-haechan">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/k-haechan/k-haechan/stats/top-langs-dark.svg" />
      <img src="https://raw.githubusercontent.com/k-haechan/k-haechan/stats/top-langs-light.svg" alt="Top Languages" height="165" />
    </picture>
  </a>
</p>
