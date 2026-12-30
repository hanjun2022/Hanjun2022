<div align="center">

# 전한준 · Hanjoon Jeon

한국항공대학교 소프트웨어학과

인프라와 백엔드에 관심 많은 엔지니어입니다.

[![Blog](https://img.shields.io/badge/Blog-20C997?style=flat-square)](https://try2022.tistory.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/hanjun2022)
[![Email](https://img.shields.io/badge/Email-03C75A?style=flat-square)](mailto:hjun16@naver.com)

</div>

## Activity

| 기간 | 활동 | 역할·내용 |
| --- | --- | --- |
| 2024.09–2025.03 | UMC 7기 · Farm-on | 게시판 Spring 백엔드 개발 |
| 2025.09–2025.11 | 스위프 앱 3기 · Kori **(1등)** | 추천 모델 및 팔로우 기능 개발 |
| 2026.03–2026.06 | 산학 프로젝트 · Fresh Kitchen | 조장, AWS 인프라 설계, Spring AI·pgvector 기반 RAG 챗봇 및 알림 시스템 개발 |
| 2026.09–2026.12 | 캡스톤 · SmartHealthDog | 반려동물 건강 서비스 백엔드, 산책·조도 시스템 개발 |
| 2026.09–2026.12 | 온디바이스 AI · 지하철 PM 반입 감지 | 라즈베리 파이 기반 YOLO 모델 파인튜닝 및 NPU 변환 |

## Development Experience

<table>
<tr>
<td width="50%" valign="top">

### Fresh Kitchen — 산학 프로젝트

**조장 · 인프라 설계·챗봇·알림 시스템 개발**

식재료를 사진으로 등록하고 유통기한을 관리하는 서비스입니다.

- AWS ALB·Auto Scaling·S3 기반 인프라 설계, GitHub Actions·CodeDeploy CI/CD 구축
- Spring AI·pgvector를 활용한 RAG 기반 레시피 챗봇 개발
- FCM 기반 유통기한 임박 알림 개발
- PostgreSQL 인덱스 적용으로 식재료 검색 실행 시간 31.0ms → 1.08ms 단축
- 동시 사용자 200명 부하 테스트, CloudWatch 모니터링 구성

[Backend →](https://github.com/hanjun2022/FreshKitchenProject)

</td>
<td width="50%" valign="top">

### Kori — 스위프 앱 3기 1등

**추천 모델·팔로우 기능 개발**

한국에 사는 외국인이 친구를 만나고 소통하는 소셜 앱입니다.

- Reddit 설문으로 외국인 예비 사용자의 요구사항 수집
- 목적·나이·국가·언어·최근 활동에 가중치를 둔 사용자 추천 모델 개발
- 팔로우 요청·수락·거절·취소 기능 개발
- 한 달 만에 사용자 약 300명 확보

[Backend →](https://github.com/hanjun2022/Foregin-Kori-dev)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### SmartHealthDog — 캡스톤

**백엔드 개발**

반려동물의 건강 관리를 돕는 서비스입니다.

- 휴식 시간을 제외한 실제 산책 시간 저장 기능 개발
- 조도 센서 기반 날짜별 햇빛 노출 달성률 조회 기능 개발
- 시·도, 시·군·구 기준 보호소 검색 기능 개선

[Backend →](https://github.com/hanjun2022/Capsone_SmartHealthDog)

</td>
<td width="50%" valign="top">

### 지하철 PM 반입 감지 — 온디바이스 AI

**모델 학습·변환**

전동 킥보드 등의 지하철 반입을 실시간으로 감지합니다.

- YOLO11n 파인튜닝으로 9개 클래스 탐지, 반입 규정에 따라 위험 여부 판정
- ONNX 모델을 INT8로 양자화해 DEEPX NPU용 .dxnn으로 변환
- 라즈베리 파이 5 + DEEPX DX-M1에서 비동기 파이프라인으로 구동

[Code →](https://github.com/hanjun2022/Yolo_pm_project)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### Farm-on — UMC 7기

**게시판 백엔드 개발**

농업인과 농업 전문가를 연결하는 커뮤니티 플랫폼입니다.

- Spring Boot·JPA 기반 자유·Q&A·전문가 칼럼 게시판 API 개발
- 게시글 작성·조회·삭제 및 검색 기능 개발

[Backend →](https://github.com/hanjun2022/Farm-on-Project)

</td>
</tr>
</table>

## Currently Learning

- **Infra** — AWS와 Kubernetes 구조·배포 방법 정리 [Blog](https://try2022.tistory.com/)
- **Algorithms** — 자료구조와 알고리즘 문제 풀이

## Tech Stack

### Languages

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

### Backend & Database

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

### Infrastructure

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
