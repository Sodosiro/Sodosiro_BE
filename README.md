# <img height="28" width="28" src="https://github.com/user-attachments/assets/a7354324-3fe3-4044-ac25-3830fc1a01a9" alt=""/> 소도시로 Backend

<img width="100%" alt="소도시로 표지" src="https://github.com/user-attachments/assets/caca007a-1fa0-43fe-9934-2837b4a2b664" />

> 강원도 소도시의 새로운 매력을 발견하고, AI와 함께 만드는 나만의 여행 일정

휴무와 대중교통 변수가 많은 강원도 소도시의 숨은 명소를 모아, AI가 여행 코스를 추천하는 서비스입니다.

- **개발 기간:** 2026.04 ~ 2026.09
- **다운로드:** [원스토어](https://m.onestore.co.kr/v2/ko-kr/app/0001008443)
- **실행 방법 · 환경변수 · API 문서:** [docs/InitProject.md](docs/InitProject.md)

## 서비스 소개

<img width="100%" alt="프로젝트 개요" src="https://github.com/user-attachments/assets/7d914d2f-229d-4b74-9a6f-abcef21dd53f" />

<table>
  <tr>
    <td width="50%"><img alt="새로운 여행지 발견하기" src="https://github.com/user-attachments/assets/49e39729-2c93-4ba4-9d72-f1c8a54619ab" /></td>
    <td width="50%"><img alt="내 여행 일정 만들기" src="https://github.com/user-attachments/assets/1b057ec0-8572-4e9d-bdf5-f3ae60422375" /></td>
  </tr>
  <tr>
    <td align="center"><b>① 새로운 여행지 발견하기</b></td>
    <td align="center"><b>② 내 여행 일정 만들기</b></td>
  </tr>
  <tr>
    <td width="50%"><img alt="일정에 따라 여행하기" src="https://github.com/user-attachments/assets/0889f9d9-b950-434c-bdd2-bf6a5455ab4e" /></td>
    <td width="50%"><img alt="다녀온 여행 기록하기" src="https://github.com/user-attachments/assets/dd41c394-1809-4e53-8717-9c802df3abbd" /></td>
  </tr>
  <tr>
    <td align="center"><b>③ 일정에 따라 여행하기</b></td>
    <td align="center"><b>④ 다녀온 여행 기록하기</b></td>
  </tr>
</table>

## 주요 기능

| 기능 | 설명 |
|---|---|
| **AI 코스 추천** | 여행 기간, 취향, 필수 방문지에 맞춰 날짜별 코스 생성 |
| **대중교통 경로** | 코스의 모든 구간을 도보 → 버스·지하철 → 도보로 연결 |
| **여행지 탐색** | 지역별 여행지, 인기 여행지, 축제 조회와 좋아요 |
| **방문 인증** | GPS로 방문을 인증하고 지역 빙고와 뱃지 획득 |
| **여행 기록** | 다녀온 여행지의 리뷰와 사진 기록(디깅) 작성 |
| **알림** | 근처 찜 장소, 리뷰 작성 요청 등 푸시 알림 |

## 시스템 아키텍처

<img width="100%" alt="소도시로 시스템 아키텍처" src="docs/images/architecture.png" />

Airflow가 관광지 데이터를 배치로 수집하면, 서버가 LLM으로 검색용 문장을 만들고 임베딩해 pgvector에 저장합니다.

## 기술 스택

| 분류 | 기술 |
|---|---|
| **Backend** | Java 21 · Spring Boot 4.1 · Spring Security · JPA · QueryDSL |
| **AI** | Spring AI 2.0 · OpenAI · pgvector |
| **Data** | PostgreSQL · Redis · Airflow |
| **Infra** | AWS (EC2, RDS, S3) · Docker · Cloudflare |
| **External** | 카카오 로그인 · 카카오 길찾기 · TourAPI · FCM |
| **Docs / Ops** | Swagger · Spring REST Docs · Actuator · Prometheus |

## 트러블슈팅

### 1. RAG와 서버 검증으로 할루시네이션 차단

**문제:** 여행 코스 전체를 LLM에 맡기자 없는 관광지 ID가 나오거나 하루 식당 2곳 규칙이 깨졌습니다.

**판단:** LLM 응답은 틀릴 수 있으므로, 장소 선택만 LLM에 맡기고 규칙은 서버가 지킵니다.

| 지켜야 할 것 | 호출 전 (서버) | LLM | 응답 후 (서버) |
|---|---|---|---|
| **실재하는 장소** | 벡터 검색으로 후보를 찾고 휴무·중복 제외 | 후보 ID 안에서만 선택 | 후보에 없는 ID면 거부 |
| **자연스러운 순서** | - | 관광지 방문 순서 결정 | 식당을 점심·저녁 자리에 배치 |
| **하루 5곳, 식당 2곳** | 날짜별 후보 분리 | 규칙에 맞춰 구성 | 개수·중복·필수 방문지 검사 |

검증에 실패하면 한 번 더 요청하고, 그래도 실패하면 **같은 후보로 규칙 기반 코스**를 만듭니다. LLM 호출은 요청당 최대 2회입니다.

**검색 품질 개선**
- **문서 보강:** 관광지 소개문을 그대로 쓰지 않고, LLM이 `분류 · 키워드 · 설명`으로 다시 써서 임베딩합니다. 사용자의 자연어 질문과 더 비슷한 문장이 됩니다.
- **2단계 top-k:** 검색은 `하루 슬롯 × 일수 × 3`(최대 200)으로 넉넉하게 하고, LLM에는 날짜별로 `필요 개수 + 2`개만 전달합니다.

> 코드: [`CourseAiPlanner`](src/main/java/com/sodosiro/domain/course/service/CourseAiPlanner.java) · [`CourseCandidatePoolBuilder`](src/main/java/com/sodosiro/domain/course/service/CourseCandidatePoolBuilder.java) · [`TravelKeywordExtractor`](src/main/java/com/sodosiro/domain/dataextract/service/TravelKeywordExtractor.java)

### 2. 카카오 길찾기 API 동시 호출 제어

**문제:** 코스를 확정하면 구간마다 도보와 대중교통 경로를 조회해, 코스당 3~40회를 호출합니다. 가상 스레드로 병렬화하자 공개되지 않은 호출 한도를 넘어 경로가 누락됐습니다.

**판단:** 병렬 처리는 유지하고, 동시 호출 수만 세마포어로 제한합니다.

1. **동시 호출 제한:** 호출 직전에 permit을 얻습니다.
2. **지연 재시도:** 한도 초과 응답만 200ms → 400ms 간격으로 최대 2회 다시 시도합니다.
3. **permit 반납:** 기다리는 동안에는 permit을 반납해 다른 호출을 막지 않습니다.

| 동시 호출 | 1차 | 2차 | 결과 |
|---|---|---|---|
| 5 | 5건 모두 한도 초과 | 다시 한도 초과 | 마지막 재시도에서야 성공 |
| **2 (채택)** | 일부만 한도 초과 | 성공 | **누락 없이 전 구간 조회** |

> 코드: [`KakaoApiThrottler`](src/main/java/com/sodosiro/domain/route/kakao/client/KakaoApiThrottler.java) · [`KakaoTransitRouteService`](src/main/java/com/sodosiro/domain/route/service/KakaoTransitRouteService.java)

## 팀원

<div align="center">

| <img width="120" src="https://github.com/EomJuhyeon-design.png" alt="엄주현" /> | <img width="120" src="https://github.com/jjjuni.png" alt="이준희" /> | <img width="120" src="https://github.com/sun-kyo.png" alt="박선교" /> | <img width="120" src="https://github.com/wook099.png" alt="채우경" /> | <img width="120" src="https://github.com/CHISANW.png" alt="김민우" /> |
|:---:|:---:|:---:|:---:|:---:|
| [**엄주현**](https://github.com/EomJuhyeon-design) | [**이준희**](https://github.com/jjjuni) | [**박선교**](https://github.com/sun-kyo) | [**채우경**](https://github.com/wook099) | [**김민우**](https://github.com/CHISANW) |
| Designer | Frontend | Frontend | Backend | Backend |

</div>
