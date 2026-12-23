---
layout: post
title: "Prometheus와 Grafana로 메트릭을 시간 축에 쌓고 한 화면에서 보기"
date: 2026-12-23
categories: [개념]
tags: [prometheus, grafana, promql, micrometer, observability, k6]
mermaid: true
---

어제는 Actuator와 Micrometer로 서버 안의 숫자를 **밖으로 꺼냈다.** 그런데 `/actuator/metrics`는 **지금 이 순간의 값**만 보여 준다. "10분 전에는 어땠지?", "결제가 몇 시부터 느려졌지?"에는 답할 수 없다. 오늘 `16_Observability`의 module03에서는 그 숫자를 **시간 축에 쌓고(Prometheus)**, **한 화면에 그려서(Grafana)** 지금 괜찮은지 알아차리는 법을 배웠다.

> 오늘 배운 내용은 수업 실습 폴더(`module03-prometheus-grafana`)와 설치 폴더의 설정 파일을 읽고 정리했다. 실습 중 화면에서 확인한 숫자는 없어서, 코드와 설정 주석에 적힌 값만 인용한다.

다섯 살 아이에게 설명한다면: "체온계로 지금 열이 몇 도인지 재는 건 어제 배웠어. 오늘은 **5초마다 체온을 재서 공책에 적어 두는 간호사**(Prometheus)와, 그 공책을 **한 장짜리 그래프로 그려 주는 게시판**(Grafana)을 배웠어. 그래프가 있으면 '언제부터 열이 올랐는지'를 알 수 있어."

## 1. 문제 상황 — 지금 값만으로는 "언제부터"를 모른다

| 질문 | 어제까지(Actuator만) | 오늘(Prometheus + Grafana) |
|---|---|---|
| 지금 결제 대기가 몇 건인가 | 볼 수 있다 | 볼 수 있다 |
| 30분 전보다 늘었나 | 볼 수 없다 | 그래프로 본다 |
| 결제 성공률이 언제부터 떨어졌나 | 볼 수 없다 | 시간 축에서 꺾이는 지점을 본다 |
| 서버 여러 지표를 한 번에 | 엔드포인트를 하나씩 호출 | 대시보드 한 화면 |

## 2. 전체 구조 — 앱은 내보내기만, 가져가는 건 Prometheus

![앱이 /actuator/prometheus로 내보내고 Prometheus가 5초마다 가져가 저장하며 Grafana가 PromQL로 질문해 대시보드로 그린다는 그림]({{ site.baseurl }}/assets/images/2026-12-23-prometheus-pull.svg)

Prometheus는 앱이 보내 주길 기다리지 않고 **직접 가져간다(pull).** 앱이 해야 할 일은 가져갈 수 있는 주소를 여는 것뿐이다. 수업 코드에서는 TODO 세 개가 이 연결이었다.

| TODO | 파일 | 하는 일 |
|---|---|---|
| 1 | `build.gradle` | `runtimeOnly 'io.micrometer:micrometer-registry-prometheus'` 추가. 메트릭을 Prometheus 형식으로 내보낸다. **자바 코드는 바꿀 것이 없다.** 코드가 Micrometer에만 의존하기 때문이다 |
| 2 | `application.yaml` | `management.endpoints.web.exposure.include`에 `prometheus` 추가. `/actuator/prometheus`가 열린다 |
| 3 | `prometheus.yml` | 가져갈 대상(job) 등록: `job_name: lms`, `metrics_path: /actuator/prometheus`, `targets: ['localhost:8081']` |

Actuator는 **관리 포트(8081)에만** 열려 있으므로 targets가 8080이 아니라 `localhost:8081`이다. 어제 열 것만 열라고 배운 이유가 여기서 이어진다.

설치 폴더(`C:\dev\prometheus-3.17.0.windows-amd64\prometheus.yml`)의 설정도 같은 구조다.

```yaml
# 설치한 Prometheus의 prometheus.yml (주석 제외)
global:
  scrape_interval: 5s        # 수업용: 5초마다 가져간다
  evaluation_interval: 5s
scrape_configs:
  - job_name: "prometheus"   # Prometheus 자기 자신도 대상
    static_configs:
      - targets: ["localhost:9090"]
  - job_name: lms
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['localhost:8081']
```

`scrape_interval`을 5초로 둔 이유는 수업 주석에 있다. **기본값(1분)이면 그래프가 너무 늦게 움직이기 때문**이고, 운영에서는 15초~1분을 쓴다. 가져가는 간격이 짧을수록 저장하는 양과 부하가 늘어나는 것이 대가다. 이 파일을 고치면 Prometheus를 `Ctrl+C`로 멈추고 다시 실행해야 한다.

## 3. 가져간 숫자는 어떻게 생겼나

`GET /actuator/prometheus`를 호출하면 텍스트로 **한 줄에 "이름{라벨} 값"** 이 나온다. 수업 주석(`prometheus.http`)에 적힌 예시다.

| 우리가 만든 메트릭 | Prometheus에서의 이름 | 규칙 |
|---|---|---|
| `lms.api` (Timer) | `lms_api_seconds_count`, `_sum`, `_max` | 이름의 `.`은 `_`로 바뀐다. Timer는 `_seconds_` 접미사와 count/sum/max |
| `lms.api` (히스토그램 켠 것) | `lms_api_seconds_bucket{le="..."}` | 구간별 개수. p95 계산용 |
| `lms.api.errors` (Counter) | `lms_api_errors_total` | Counter는 `_total` |
| JVM 기본 메트릭 | `jvm_memory_used_bytes{area="heap",...}` | 코드 없이 나오는 것 |

`percentiles-histogram`을 **`lms.api`와 `lms.external`에만** 켠 것도 기억할 부분이다. 구간(bucket)을 내보내면 시계열이 늘어나므로 p95가 필요한 것만 켠다.

## 4. PromQL — 쌓인 숫자에 질문하기

![Counter는 rate로 초당 증가량을, bucket은 histogram_quantile로 p95를 구한다는 그림]({{ site.baseurl }}/assets/images/2026-12-23-promql-rate-quantile.svg)

`prometheus.http`에 실습 쿼리가 있었다.

| 하고 싶은 일 | PromQL | 읽는 법 |
|---|---|---|
| 앱이 살아 있나 | `up{job="lms"}` | 1이면 가져가는 중, 0이면 못 가져간다 (`/targets`에서 `lastError` 확인) |
| 최근 1분 결제 결과 수(초당) | `sum by (result) (rate(lms_payment_results_total[1m]))` | `result`(completed/failed)별로 묶는다 |
| 결제 시스템 응답 p95 | `histogram_quantile(0.95, sum by (le) (rate(lms_external_seconds_bucket{system="payment-gateway"}[1m])))` | bucket의 증가율로 95번째 시간을 구한다 |

배운 포인트는 두 가지다.

**1) Counter는 `rate()`로 본다.** `lms_payment_results_total`은 계속 쌓이기만 하는 값이라 그대로 그리면 우상향 직선이다. `rate(...[1m])`로 "최근 1분 동안 초당 얼마나 늘었나"를 봐야 지금 속도가 보인다.

**2) p95는 정확한 값이 아니라 어림값이다.** 수업 주석의 예가 좋다. 결제 시스템의 실제 응답은 3.0초인데 `histogram_quantile`은 **3.2**쯤으로 나온다. 값이 구간(bucket) 2.86~3.22초 안에 있다는 것만 알고 그 안에서 **비율로 어림**하기 때문이다. 평균은 `_sum ÷ _count`로 정확히 3.0이다. 대신 평균은 느린 꼬리를 숨기므로, 둘을 같이 본다.

## 5. Grafana 대시보드 — 어떤 순서로 읽는가

수업에서 가져온 `lms-dashboard.json`("LMS 운영 대시보드")을 Grafana에 Import해서 썼다. 패널은 위에서 아래로 "넓게 → 깊게" 읽도록 6줄로 나뉘어 있었다.

| 줄 | 제목 | 보려는 것 |
|---|---|---|
| 1 | 한눈에 보기: 지금 괜찮은가? (SLO) | 서버 UP, 초당 요청, 5xx 오류율, API p95, 결제 성공률, 결제 대기 |
| 2 | API: 요청·오류·응답 시간 (RED) | 수강생이 느끼는 것. 평균이 숨기는 꼬리(p50/p95/p99), 오류, 분포 |
| 3 | 결제: 비즈니스 지표 | 도메인 코드가 직접 센 것. 수강 신청 → 결제하기 → 결제 완료 |
| 4 | 시간은 어디서 쓰나? | 우리 코드(command) · 외부 시스템 · DB 커넥션 풀 |
| 5 | 자원: 무엇이 먼저 차나? (USE) | `@Async` 스레드와 큐, 힙, CPU, GC, 경고·오류 로그 |
| 6 | 부하 테스트 (k6) | k6가 보낸 요청 vs 서버가 받은 요청 |

```mermaid
flowchart LR
    A["1. 한눈에: 괜찮은가?"] -->|이상 있음| B["2. API: 어디가 느리고 틀리나?"]
    B --> C["3·4. 결제·외부·DB: 시간은 어디서 쓰나?"]
    C --> D["5. 자원: 무엇이 먼저 차나?"]
```

12/22에 정리한 **RED**(요청·오류·시간)가 2줄, **USE**(사용률·포화·오류)가 5줄에 그대로 들어 있다. 3줄은 어제 강사님이 말씀하신 "핵심 비즈니스 지표"다. 지표를 정해서 도메인 코드가 직접 센 결과가 이 대시보드의 3번 줄이 된다.

## 6. 부하 테스트(k6) — 몇 명까지 SLO를 지키나

모듈에는 k6 스크립트(`k6/lms.js`)도 들어 있었다. 그래프가 움직이려면 트래픽이 필요하기 때문이다. 설계를 읽으며 정리한다.

| 항목 | 내용 |
|---|---|
| 시나리오 | 수강생 한 명 = 강좌 목록 → 강좌 조회 → 수강 신청 → 결제하기(202) → 결과를 1초마다 조회 |
| 부하 모양 | 동시 사용자 5 → 10 → 20 → 40명, 단계마다 30초 늘리고 1분 30초 유지 (모두 8분 30초) |
| SLO(단계별 판정) | 결제 결과 p95 < 5초, 실패율 < 1%, 강좌 목록 p95 < 300ms |
| 직접 잰 지표 | `lms_payment_result_time`: 결제하기부터 결과 확인까지(사용자가 느끼는 시간) |
| 예측(주석) | 스레드 4개는 8명쯤까지, 스레드 8개 + 큐 20이 넘치면 거절 = 40명이면 넘친다 |

`@Async` 스레드 풀(core 4, max 8, queue 20)을 일부러 작게 줄여 놓은 것도 이 때문이다. **결제가 몰리면 큐가 차는 것을 대시보드의 5번 줄에서 보려는 것**이다. 큐가 가득 차면 결제하기가 500(`TaskRejectedException`)으로 거절된다. 12/21에 배운 스레드 풀 거절이 눈에 보이는 지표로 돌아온 셈이다. 그리고 "과부하 단계에서 SLO를 어기는 것은 정상"이라는 주석이 중요하다. 이 테스트의 목적은 통과가 아니라 **"몇 명까지 지키나"를 알아내는 것**이다.

### 강사님이 일부러 만들어 주신 결과 — 결과 보는 법

실습 폴더의 `k6/results/lms.html`은 강사님이 **결과를 어떻게 읽는지 알려 주시려고 일부러 SLO를 어기게 만들어 준 실행**의 결과다. 그 내용을 그대로 적는다.

| 항목 | 값 |
|---|---|
| 보낸 요청 | 17,808건 (평균 초당 34.8건) |
| 실패한 요청 | 75.6% |
| 결과를 확인한 결제 | **0건** |
| 단계별 실패율 | 5명 82.0%, 10·20·40명 75.0% |
| 강좌 목록 p95 | 6~18ms (SLO 통과) |

조회(강좌 목록)는 SLO를 통과했는데 결제는 전 단계에서 어겼다. 이 모양이 "서버 전체가 아니라 결제 쪽이 먼저 무너진다"를 보여 준다. 보고서에도 같은 설명이 있다. 조회는 빠른데 결제 결과만 느리다면 **서버 전체가 아니라 결제 스레드 풀이 병목**이다. 결제하기가 500이면 스레드 8개와 큐 20이 모두 차서 거절된 것(`TaskRejectedException`)이다.

### 강사님 메모 — SLO와 부하 테스트

| 메모 | 정리 |
|---|---|
| SLO란 | **우리 솔루션의 목표**다. "~초 안에 들게 하겠다"는 약속이다. "몇 초 안에 들게 하겠다"를 숫자로 정한 것 (이 모듈: 결제 결과 p95 5초, 실패율 1% 미만, 강좌 목록 p95 300ms) |
| 100명, 200명은 통과 | 목표 안에 든다. 그러나 **통과했다고 끝이 아니다** |
| **10,000명일 때는 어떻게 해야 하나?** | 100명, 200명이 통과해도 **1만 명에서 실패하면 어떻게 할지 미리 생각해 봐야 한다**는 점을 강사님이 강조하셨다. 이 글에서는 질문으로 남겨 둔다 |
| **"1만 명으로 부하 테스트하면 인스턴스를 꺼 버린다"는 말** | 메모에 의미를 이해하지 못했다고 적혀 있다. 내 짐작은, 한계를 넘는 부하를 보내면 서버가 거절하는 수준을 넘어 **프로세스나 인스턴스가 죽을 수 있다**는 뜻이다. 강사님 설명과 같은지는 확인이 필요하다 |
| 백엔드는 **정제, 적재** | 모니터링 데이터(메트릭, 로그)도 모아서(적재) 쓸 수 있게 다듬는(정제) 일이 백엔드에게 있다는 맥락으로 이해했다 (다음 module04의 로그와 이어진다) |
| HTTP 요청을 통해 움직인다 | 부하 테스트(k6)도, Prometheus의 수집도, 대시보드도 모두 HTTP 요청으로 동작한다 |
| 대시보드를 어떻게 구현하고 (검증 및 운영) | **QA와 말을 맞춰 봐야 한다.** 어떤 지표를 어떤 기준으로 볼지 QA와 협의한다 |

### 끄는 방법 (실습 환경)

| 대상 | 끄는 방법 |
|---|---|
| Grafana (Windows 서비스) | **관리자 권한** PowerShell에서 `Stop-Service Grafana` |
| Prometheus (터미널에서 실행) | 실행한 cmd 창에서 `Ctrl+C` |

Prometheus는 서비스가 아니라 `prometheus.exe`를 터미널에서 직접 띄웠으므로 그 창에서 멈춘다. 설정 파일을 고친 뒤에도 같은 방법으로 멈췄다가 다시 실행한다.

## 7. 배운 점

- **쌓아야 "언제부터"를 안다.** 현재 값만 보는 것과 시간 축으로 보는 것은 다른 질문에 답한다.
- **Counter는 rate, 시간은 histogram_quantile.** 같은 메트릭도 어떤 함수로 읽느냐에 따라 의미가 달라진다.
- **p95는 어림값이다.** 구간 폭이 결과의 정밀도를 정한다.
- **대시보드는 순서가 있다.** 괜찮은가 → 어디가 문제인가 → 시간은 어디서 쓰나 → 무엇이 먼저 차나.
- **부하 테스트는 통과가 목적이 아니다.** 한계를 아는 것이 목적이고, SLO(우리의 목표)를 숫자로 정해 두면 어느 단계에서 무너지는지가 보인다.

## 더 학습하면 좋은 개념

- **Pull 방식과 Push 방식** — Prometheus는 가져가고(pull) 다른 시스템은 보내 준다(push). 단명하는 배치 작업은 왜 Pushgateway가 필요한가.
- **PromQL의 `rate`와 `increase`, `irate`** — 같은 Counter도 함수에 따라 평활도와 반응 속도가 다르다. 대시보드가 `$__rate_interval`을 쓰는 이유.
- **알림(Alertmanager)** — 보고 있어야만 알아차리는 대시보드에서 한 단계 나아가, 임계값을 넘으면 알려 주는 방식.
- **SLI / SLO / 에러 버짓** — "목표를 몇 %로 잡는가"를 정하는 틀. k6의 단계별 판정이 그 연습이다.
- **카디널리티(Cardinality)** — 라벨 값의 종류가 늘면 시계열이 폭발한다. 12/22에 배운 태그와 `percentiles-histogram` 선택적 활성화가 같은 맥락이다.

## 참고 자료

- [Prometheus 공식 문서 — Overview](https://prometheus.io/docs/introduction/overview/)
- [Prometheus 공식 문서 — Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [Prometheus 공식 문서 — Querying basics (PromQL)](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Prometheus 공식 문서 — Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- [Grafana 공식 문서](https://grafana.com/docs/grafana/latest/)
- [Spring Boot 공식 문서 — Metrics (Prometheus)](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Grafana k6 공식 문서](https://grafana.com/docs/k6/latest/)
