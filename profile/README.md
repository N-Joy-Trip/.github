<div align="center">
  <img src="https://raw.githubusercontent.com/N-Joy-Trip/.github/main/profile/njoy-logo.webp" width="210" alt="N-Joy Trip" />
  <h1>N-JoyTrip</h1>
  <p><strong>지도에서 고르고, AI와 함께 만드는 여행 일정</strong></p>
  <p>SSAFY 16기 · 01팀 · 김경한, 김원석</p>
  <a href="https://github.com/N-Joy-Trip/N-Joy-Trip-FE">프론트엔드</a> ·
  <a href="https://github.com/N-Joy-Trip/N-Joy-Trip-BE">백엔드</a> ·
  <a href="https://github.com/N-Joy-Trip/N-Joy-Trip-BE/tree/dev/docs">개발 문서</a>
</div>

## 1. 프로젝트 소개

> **“둘째 날에 비가 오면 어디로 가면 좋을까?”**

야외 일정을 바꾸려면 실내 장소를 찾고, 문을 여는지 확인하고, 기존 일정에 맞춰 방문 순서를 다시 정해야 합니다.

N-JoyTrip에서는 여행마다 지도, 일정, 대화방을 함께 관리합니다. 챗봇에 대체 장소를 물어보고 변경안을 미리 볼 수 있습니다. **여행자가 승인해야 일정이 바뀝니다.**

| 장소 찾기 | 날짜별 계획 | 여행 중 질문 |
| :---: | :---: | :---: |
| ![지도에서 관광지 검색과 상세 보기](https://raw.githubusercontent.com/N-Joy-Trip/.github/main/profile/assets/mockup-place.jpg) | ![가평 여행의 날짜별 방문지](https://raw.githubusercontent.com/N-Joy-Trip/.github/main/profile/assets/mockup-trip.jpg) | ![현재 일정에 대해 묻는 여행별 챗봇](https://raw.githubusercontent.com/N-Joy-Trip/.github/main/profile/assets/mockup-chat.jpg) |
| 장소명과 지역을 함께 검색 | 방문할 날짜와 순서 결정 | “다음 장소는 몇 시에 닫아?” |

<sub>기획 단계의 화면 목업입니다.</sub>

## 2. 주요 기능

| 기능 | 사용 방법 |
| --- | --- |
| 여행 관리 | Google 계정으로 로그인하고 여행 이름과 기간을 정합니다. |
| 지도 탐색 | ‘이 위치에서 검색’을 누르면 지도 중심에서 가까운 장소부터 볼 수 있습니다. |
| AI 추천 | “속초에서 비 오는 날 아이와 갈 곳”처럼 원하는 분위기와 조건을 함께 말합니다. |
| 일정 제안 | 추천한 장소를 일정에 넣어 달라고 요청하고 날짜와 방문 순서를 확인합니다. |
| 일정 변경 | 미리보기에서 승인한 변경만 저장합니다. 확정한 일정은 여행 중에도 다시 열어볼 수 있습니다. |

## 3. 기술 스택과 설계

![프론트엔드, 백엔드, 저장소, 테스트, 배포, 모니터링 기술](https://raw.githubusercontent.com/N-Joy-Trip/.github/main/profile/assets/N-JoyTrip.png)

<details>
<summary><strong>헥사고날 아키텍처로 추천 로직을 어떻게 테스트했나요?</strong></summary>

검색과 DB 조회를 인터페이스로 분리했습니다. 단위 테스트에서는 Mockito로 검색 후보와 장소 정보를 지정해 외부 시스템을 띄우지 않고 추천 순위를 검증합니다.

예를 들어 키워드 검색이 1, 2, 4번을, 의미 검색이 2, 3, 5번을 반환하도록 설정합니다. 속초의 문화시설만 남겼을 때 두 목록에 모두 등장한 2번이 1번보다 앞서는지 확인합니다.

![추천 로직과 외부 시스템의 의존 관계](https://raw.githubusercontent.com/N-Joy-Trip/.github/main/profile/assets/Hexagonal.png)

[추천 순위 테스트 코드](https://github.com/N-Joy-Trip/N-Joy-Trip-BE/blob/dev/src/test/java/com/njoytrip/application/attraction/AttractionCandidateFinderTest.java)

</details>

<details>
<summary><strong>관광지와 기사 수집, 임베딩 배치</strong></summary>

Spring Batch로 한국관광공사의 관광지 ID를 대조해 신규 장소를 추가하고 기존 장소를 갱신합니다. 검색 기능이 켜져 있으면 전체 색인을 교체합니다. 이후 여행 기사를 수집하고 기존 기사도 관광지에 다시 연결합니다.

임베딩은 별도 작업입니다. 소개가 있는 관광지의 이름과 소개를 벡터로 변환하고, 관광지 ID를 기준으로 저장합니다.

![관광지 동기화, 검색 색인, 기사 연결과 별도 임베딩 작업](https://raw.githubusercontent.com/N-Joy-Trip/.github/main/profile/assets/Batch-Architecture.png)

</details>

<details>
<summary><strong>데이터베이스 설계와 시스템 구성</strong></summary>

여행별로 일정과 대화방을 구분합니다. 관광지와 기사는 연결 테이블을 사용해 기사 하나를 여러 관광지에 연결할 수 있습니다.

![N-JoyTrip ERD](https://raw.githubusercontent.com/N-Joy-Trip/.github/main/profile/assets/erd.png)

[시스템 아키텍처](https://github.com/N-Joy-Trip/N-Joy-Trip-BE/blob/dev/docs/architecture/system-overview.md)

</details>

## 4. 기술적 고민과 해결 과정

### 4-1. ‘속초 물회’를 검색하면 원하는 장소가 나올까?

‘속초’는 주소에, ‘물회’는 상호나 소개에 들어 있을 수 있습니다. 한 필드에서 전체 문구를 찾으면 이런 장소를 놓칩니다.

Elasticsearch의 역색인을 활용해 장소명, 주소, 유형, 소개를 함께 검색했습니다. 운영에서는 OpenSearch를 사용합니다.

| 입력 | 검색 방식 |
| --- | --- |
| 속초 물회 | 주소와 장소명 등 서로 다른 필드에 있는 단어를 함께 검색 |
| 서울 숲 | 공백을 제거한 장소명도 비교 |
| 공능 | 주소 앞부분에 오타를 허용해 ‘공릉’도 후보에 포함 |

일반 검색은 관련도순입니다. 지도에서 검색하면 검색어가 없을 때는 화면 안의 장소를, 검색어가 있으면 지도 크기에 맞춘 반경 안의 장소를 가까운 순으로 보여 줍니다.

<details>
<summary>관광지 검색 흐름도</summary>

![일반 검색과 지도 검색의 조건 및 정렬 기준](https://raw.githubusercontent.com/N-Joy-Trip/.github/main/profile/assets/Attraction-Search.png)

</details>

### 4-2. ‘조용히 산책할 곳’은 어떻게 찾을까?

장소 이름이 분명할 때는 키워드 검색을 우선합니다. 분위기나 활동을 묻는 질문에는 관광지 소개와 질문의 의미를 비교한 결과에 더 높은 비중을 줍니다.

| 질문 | 키워드 가중치 | 벡터 가중치 |
| --- | ---: | ---: |
| “서울숲 운영시간은?” | 1 | 0 |
| “속초 바다 근처 카페는?” | 1 | 1 |
| “조용히 산책할 곳은?” | 1 | 2 |

두 목록을 관광지 ID로 합치고 각 목록의 `가중치 ÷ (60 + 순위)`를 더합니다. 상위 후보의 최신 정보는 MySQL에서 조회합니다.

### 4-3. “그중 두 번째 장소를 넣어 줘”를 어떻게 이해할까?

| 챗봇이 참고하는 정보 | 사용하는 이유 |
| --- | --- |
| 이전 대화 요약 | 초반에 정한 선호와 이동 제약을 유지합니다. |
| 최근 대화 원문 | 짧은 후속 질문이 가리키는 대상을 파악합니다. |
| 직전 추천 목록 | ‘두 번째 장소’를 실제 관광지와 연결합니다. |
| 현재 여행 일정 | 확정된 방문지와 제안만 받은 장소를 구분합니다. |

서버는 새 방문지가 실제 검색 후보인지 확인하고 방문 시각을 운영시간, 휴무일, 휴게시간과 대조합니다. 검증을 거친 변경안은 사용자가 승인할 때까지 미리보기로 남습니다.

### 4-4. 챗봇 답변은 어디서 늦어질까?

질문을 DB에 저장하면 워커가 주기적으로 대기 목록을 확인합니다. 처리 상태를 먼저 바꾼 워커가 답변을 생성하고, SSE로 답변 조각을 보냅니다.

**발표용 시나리오 · 동시 사용자 300명 × 1인당 10회 요청**

> 아래 수치는 개선 과정을 설명하기 위한 발표 예시입니다. 운영 실측값은 아래 비교표에 따로 정리했습니다.

| 단계 | 확인하고 싶은 점 | 답변 완료 p95 예시 |
| --- | --- | ---: |
| 초기 · 워커 8개 | 질문이 몰리면 얼마나 기다릴까? | 25초 |
| 1차 · 워커 30개 | 동시에 답변을 더 많이 만들면 빨라질까? | 12초 |
| 2차 · RDS Proxy 적용 | DB 연결 대기도 줄일 수 있을까? | 6.5초 |

<details>
<summary><strong>운영 부하 테스트 실측값과 해석</strong></summary>

3분 동안 300명이 18초 간격으로 10회씩 질문했습니다. 생성형 LLM 호출은 건당 0.5초의 모의 응답으로 대체했습니다. 완료 p95는 최종 답변을 수신한 요청을 기준으로 계산했습니다.

| 지표 | 플랫폼 워커 24개 · 직결 풀 10 | 가상 워커 제한 해제 · 직결 풀 10 | 가상 워커 제한 해제 · Proxy 경유 풀 80 |
| --- | ---: | ---: | ---: |
| 워커 대기 p95 | 30초 초과 | 3.31초 | 2.79초 |
| DB 연결 획득 p95 | 0.77초 | 3.16초 | 1.26초 |
| 답변 완료 p95 | 51.26초 | 27.90초 | 47.50초 |
| 최종 답변 수신 | 2,016 / 3,000 | 2,660 / 3,000 | 1,795 / 3,000 |

워커 대기가 줄면서 DB 연결 대기가 늘었습니다. 이후 Proxy 적용과 풀 확대로 DB 연결 획득 p95는 약 60% 줄었지만, 전체 답변 완료 p95는 늘었고 수신 건수도 줄었습니다. 두 설정을 함께 바꿔 Proxy 단독 효과는 구분할 수 없습니다.

다음 실험에서는 한 번에 한 조건만 바꾸고 완료 시간과 수신율을 함께 비교합니다.

</details>

## 5. 협업과 검증

- **기능 명세** — 요구사항, 설계, 검증 문서를 기능별로 묶고 요구사항 ID로 연결했습니다.
- **코드 리뷰** — PR에 변경 이유, 관련 이슈, 테스트 결과를 기록했습니다.
- **운영 관측** — Prometheus와 Grafana에서 워커 대기와 DB 연결 획득 시간을 나눠 확인했습니다.

## 6. 팀원과 저장소

| 팀원 | 주요 담당 |
| --- | --- |
| 김경한 | 대화 맥락과 질문 해석, 여행 일정 제안과 승인 |
| 김원석 | 관광지 수집과 검색, 챗봇 비동기 처리, 인프라와 성능 측정 |

[프론트엔드](https://github.com/N-Joy-Trip/N-Joy-Trip-FE) · [백엔드](https://github.com/N-Joy-Trip/N-Joy-Trip-BE) · [기능 명세와 검증 문서](https://github.com/N-Joy-Trip/N-Joy-Trip-BE/tree/dev/docs)
