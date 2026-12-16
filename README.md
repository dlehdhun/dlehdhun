<div align="center">

# 안녕하세요, 백엔드 개발자 이동훈입니다 👋

문제가 될 지점을 먼저 찾아 막고, 만든 기능을 배포와 운영까지 책임지는 백엔드 개발자입니다.

</div>

## 🗓 히스토리

| 기간 | 내용 |
|---|---|
| 2022 ~ 2027.02 | 인덕대학교 컴퓨터소프트웨어학과 졸업 예정 |
| 2025.04 ~ 2025.12 | Code-Archive 교내 알고리즘 스터디 |
| 2025.06 ~ 2026.02 | 모던애자일 개발 동아리 10기, 백엔드 |
| 2026.05 ~ 2026.11 | LG CNS AM Inspire Camp 5기, AI 서비스 개발 풀스택 과정 수료 |

## 💻 Projects

### 폴리카소

**"팀원들과 직접 기획한 갈틱폰 형식의 실시간 웹 게임"** [[GitHub](https://github.com/modern-agile-team/10term-pollycasso-back)] - _(2025.09.01 ~ 2026.02.27)_

`TypeScript, NestJS, Socket.IO, PostgreSQL, Prisma, Redis, Swagger, Docker`

- 로그인, 게임 진행, 랭킹 서버를 NestJS로 직접 작성
- [종료 처리가 결산 타이머와 전원 준비 두 곳에서 불려 보상이 두 번 나갈 수 있어, 고유키와 조건부 업데이트로 한 번만 지급되게 설계](https://github.com/modern-agile-team/10term-pollycasso-back/pull/143)
- [멘토 리뷰를 반영해 모든 방이 같이 쓰던 타이머를 방별 타이머로 나누고, 같은 방의 단계 전환이 중복 실행되지 않게 설계](https://github.com/modern-agile-team/10term-pollycasso-back/pull/132)
- [OAuth 콜백에서 토큰이 전달되지 않던 문제를 쿠키 전달로 해결하고, 허용 목록 검증으로 오픈 리다이렉트 차단](https://github.com/modern-agile-team/10term-pollycasso-back/pull/52)
- [그리는 동안 들어오는 선 데이터는 Redis에 두고, 평가 단계에서 최종본만 DB에 저장해 선마다 DB에 쓰지 않도록 구성](https://github.com/modern-agile-team/10term-pollycasso-back/pull/102)

<br>

### 무중이

**"OpenAI 실시간 음성 대화로 6세에서 12세 아이의 대화 능력을 돕는 서비스"** [[GitHub](https://github.com/team-jomyung/mujungi)] - _(2026.09.01 ~ 2026.11.05)_

`Java, Spring Boot, TypeScript, Next.js, PostgreSQL, GitHub Actions, Docker, AWS ECS, Terraform`

- LG CNS AM Inspire Camp 5기 최종 프로젝트, 팀장과 인프라 담당
- AI-DLC 방식으로 설계부터 초기 구현까지 진행하고, 이후 Claude Code와 Codex로 개발하며 설계와 검증을 맡음
- [AI 사용량과 비용 관리자 기능을 맡아 Spring Boot 관리자 조회 API 8개와 Next.js 화면 구성](https://github.com/team-jomyung/mujungi/pull/82)
- [AI가 짚은 배포 판정 오류 원인을 AWS 콘솔의 실제 배포 상태로 확인해 바로잡고, 이후 main 자동 배포 32회 모두 성공](https://github.com/team-jomyung/mujungi/pull/49)
- GitHub Actions와 AWS ECS 자동 배포를 설계하고, main CI 시간 중앙값 9분 31초에서 7분 13초로 단축

<br>

## 🛠 기술 스택

**Back-end**  
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)

**Database**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**Infra**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)

## 📫 연락

- 📝 블로그: [huncompile.tistory.com](https://huncompile.tistory.com/)
- ✉️ 이메일: [leedoh03@naver.com](leedoh03@naver.com)
