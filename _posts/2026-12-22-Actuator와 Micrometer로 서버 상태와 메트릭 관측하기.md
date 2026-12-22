---
layout: post
title: "Actuator와 Micrometer로 서버 상태와 메트릭 관측하기"
date: 2026-12-22
categories: [개념]
tags: [spring, actuator, micrometer, metrics, observability, healthindicator]
mermaid: true
---

오늘부터 `16_Observability` 수업이 시작됐다. 지금까지는 기능을 만들었다면, 이제는 **운영 중인 서버가 지금 어떤 상태인지 밖에서 보는 법**을 배운다. 오늘은 두 모듈을 했다. module01은 서버 안을 들여다보는 창인 **Actuator**, module02는 우리가 필요한 숫자를 직접 세는 **메트릭(Micrometer)**이다.

| 모듈 | 질문 | 도구 |
|---|---|---|
| module01-actuator | 서버는 건강한가? 지금 얼마나 쓰고 있나? | `health`, `metrics`, `loggers` |
| module02-metrics | **무엇을, 어디서** 셀 것인가? | Interceptor, AOP, `RestControllerAdvice`, `MeterRegistry` |

## 1. Actuator — 서버 밖에서 서버 안을 보는 창

의존성 하나(`spring-boot-starter-actuator`)를 더하면 운영에 필요한 엔드포인트가 생긴다. 다섯 살 아이에게 설명한다면: "병원에서 체온계·혈압계를 몸에 대면 안 열어 봐도 건강 상태를 알잖아? Actuator는 서버에 대는 체온계야. 서버를 뜯지 않고도 '열이 나요(DOWN)', '심장이 몇 번 뛰어요(요청 수)'를 알려 줘."

![서버는 API 8080 포트와 관리 8081 포트로 나뉘고 관리 포트에서 health, metrics, loggers 엔드포인트를 연다는 그림. 열 것만 연다는 안내 포함]({{ site.baseurl }}/assets/images/2026-12-22-observability-actuator.svg)

```yaml
management:
  server:
    port: 8081                       # 관리 포트: Actuator는 여기에만 열린다
  endpoints:
    web:
      exposure:
        include: health, metrics, loggers   # 열 것만 연다
  endpoint:
    health:
      show-details: always           # 사내망 포트라서 세부 정보를 보여 준다
```

세 가지 보안 결정이 이 설정에 담겨 있다.

| 설정 | 이유 |
|---|---|
| **관리 포트 분리(8081)** | API 포트(8080)는 수강생(인터넷)에게, 관리 포트는 운영자·모니터링 도구(사내망)에게만 연다. API 포트로 `/actuator/health`를 부르면 404다 |
| **`exposure.include`로 열 것만 지정** | 웹으로는 기본으로 `health`만 열려 있다. `heapdump`, `shutdown`처럼 위험한 것은 열지 않는다 |
| **`show-details: always`는 사내망 포트에서만** | 밖에 열린 포트라면 기본값(`never`)으로 둔다. DB·디스크 정보가 노출되기 때문이다 |

### health — 서버가 건강한가?

`GET /actuator/health`는 `status = UP`과 함께 DB(MySQL), diskSpace, ping 등 구성 요소를 보여 준다. 그리고 **하나라도 DOWN이면 전체가 DOWN(503)**이다. 모니터링 도구는 이 503을 보고 알림을 보낸다.

### 커스텀 HealthIndicator — 외부 시스템 상태까지 health에

서버가 여러 외부 시스템(결제 시스템 등)과 결합되어 있으면, **외부 시스템이 죽었을 때도 서버의 상태에 반영**해야 한다. 그래서 `HealthIndicator`를 구현한다.

```java
@Component
@RequiredArgsConstructor
public class PaymentGatewayHealthIndicator implements HealthIndicator {
    private final PaymentGateway paymentGateway;

    @Override
    public Health health() {
        return paymentGateway.isFailMode()
                ? Health.down().withDetail("message", "외부 결제 시스템 거부").build()
                : Health.up().build();
    }
}
```

빈 이름(`paymentGatewayHealthIndicator`)에서 `HealthIndicator`를 뗀 **`paymentGateway`가 health의 항목 이름**이 된다. 결제 시스템 거절 모드를 켜고 `/health`를 부르면 503, `status = DOWN`이 되고, 끄면 다시 UP이 된다.

### metrics — 코드 한 줄 없이 60개쯤

`GET /actuator/metrics`에는 아무것도 하지 않았는데도 `jvm.memory.used`, `process.cpu.usage`, `jvm.threads.live`, `hikaricp.connections.active` 등 60개쯤의 이름이 나온다. 실습에서 자주 본 것들이다.

| 메트릭 | 보는 법 |
|---|---|
| `jvm.memory.used` / `jvm.memory.max` (`area:heap`) | 사용률 = used ÷ max. **계속 오르기만 하고 내려오지 않으면 메모리 누수를 의심**한다. GC가 치우면 줄어든다 |
| `process.cpu.usage` | 0~1 사이(0.05 = 5%). `system.cpu.usage`는 PC 전체 |
| `jvm.threads.live` | 살아 있는 스레드 수(Tomcat, HikariCP, 관리 포트 …) |
| `process.uptime` | 서버가 켜진 뒤 지난 초. **갑자기 작아졌다면 재시작**한 것 |
| `http.server.requests?tag=uri:/courses` | `COUNT`(요청 수), `TOTAL_TIME`(합), `MAX`(가장 느린 한 번). 평균 = TOTAL_TIME ÷ COUNT |
| `executor.active?tag=name:applicationTaskExecutor` | 지금 일하는 `@Async` 스레드 수. 결제 직후 3초 안에 1, 지나면 0 |

마지막 줄이 지난 수업과 이어진다. 결제를 호출하면 결제 시스템 응답(3초)을 기다리느라 `@Async` 스레드가 하나 잡히는데, 이걸 메트릭으로 **숫자로** 볼 수 있다. 수업에서는 풀을 (core 4, max 8, **큐 20**)로 줄여서 "결제가 몰리면 큐가 차는" 것을 볼 계획이고, 이는 3일차 k6 부하 테스트(stress)에서 한다고 한다.

또 하나 눈에 띈 발견이 있었다. 정원이 가득 찬 강좌에 수강 신청하면 **정상적인 거절인데 `500`(서버 에러)으로 세어지고 있었다.** 이 문제를 module02에서 `409`로 바로잡는다.

### loggers — 재시작 없이 로그 레벨 바꾸기

```http
POST http://localhost:8081/actuator/loggers/com.wanted.lms.payment
Content-Type: application/json

{"configuredLevel": "DEBUG"}
```

운영 중인 서버의 특정 패키지 로그만 DEBUG로 올려서, **서버를 재시작하지 않고** 자세한 로그를 볼 수 있다. `configuredLevel: null`로 되돌리면 `application.yaml`의 `INFO`를 다시 물려받는다. 수업에서 강조한 것은 **원인 조사가 끝나면 반드시 되돌린다**는 점이다. DEBUG 로그는 양이 많다.

## 2. 메트릭 — 무엇을, 어디서 셀 것인가 (module02)

기본 메트릭(`http.server.requests`)에는 **우리 비즈니스의 의미**가 없다. 수업 코드 주석의 말을 빌리면, "시스템이 제공하는 메트릭만 보는 것이 아니라 우리가 필요로 하는 핵심 비즈니스 메트릭을 직접 커스텀해서 등록할 수 있다." 그래서 같은 요청 하나를 **여러 지점에서 다른 관점으로** 센다.

![같은 결제 요청을 Interceptor, AOP Service, AOP @ExternalSystem, RestControllerAdvice, 도메인 코드가 각자 세는 위치와 메트릭 이름, 알 수 있는 것을 정리한 표 그림]({{ site.baseurl }}/assets/images/2026-12-22-observability-metrics-where.svg)

```mermaid
sequenceDiagram
    participant U as 수강생
    participant I as Interceptor
    participant C as Controller
    participant S as PaymentService (AOP)
    participant G as PaymentGateway @ExternalSystem
    U->>I: POST /payments
    I->>I: Timer.start
    I->>C: 통과
    C->>S: start() [lms.command 시작]
    S->>G: approve() [lms.external 시작, 3초]
    G-->>S: 승인
    S-->>I: lms.command 종료 → 응답
    I->>I: afterCompletion: lms.api 기록 (domain, api, status)
```

### ① Interceptor — 모든 API 요청 (`lms.api`)

```java
@Override
public boolean preHandle(...) {
    request.setAttribute(SAMPLE, Timer.start(meterRegistry));   // 시간 재기 시작
    return true;
}

@Override
public void afterCompletion(...) {
    Timer timer = Timer.builder("lms.api")
        .tag("domain", StringUtils.unqualify(method.getBeanType().getPackageName()))   // course, enrollment, payment
        .tag("api", request.getMethod() + " " + request.getAttribute(HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE))
        .tag("status", String.valueOf(response.getStatus()))
        .register(meterRegistry);
    ((Timer.Sample) request.getAttribute(SAMPLE)).stop(timer);
}
```

기본 메트릭에는 **도메인이 없어서** 컨트롤러의 패키지 이름을 `domain` 태그로 붙였다. `api` 태그에는 `/payments/1`이 아니라 **경로 패턴**(`/payments/{paymentId}`)을 쓴다. 안 그러면 결제 ID마다 시계열이 무한히 생긴다. 그리고 기록은 `preHandle`이 아니라 **`afterCompletion`**에서 한다. `ControllerAdvice`가 정한 최종 상태 코드(409, 500 …)까지 봐야 하기 때문이다.

### ② AOP — 서비스 메서드와 외부 시스템 (`lms.command`, `lms.external`)

```java
@Around("within(com.wanted.lms..*Service)")                 // *Service 클래스의 모든 메서드 = 보드의 Command
public Object command(ProceedingJoinPoint jp) throws Throwable { ... "lms.command", domain, command ... }

@Around("@annotation(externalSystem)")                       // @ExternalSystem 이 붙은 메서드
public Object external(ProceedingJoinPoint jp, ExternalSystem externalSystem) throws Throwable { ... "lms.external", system ... }
```

10월에 배운 AOP가 여기서 쓰인다. **Interceptor는 웹 요청만** 보지만, AOP는 **웹 요청이 아닌 곳**(다른 스레드에서 도는 결제 완료 처리)도 잴 수 있다. `@ExternalSystem("이름")`이라는 **직접 만든 어노테이션**을 외부 시스템 호출 메서드에 붙이면 "느리고 실패할 수 있다"는 특징으로 묶어서 잰다. 실습에서 결제 한 건 뒤 `lms.external`의 `TOTAL_TIME`이 3.0초쯤으로 나왔다.

시간을 재는 `record()`는 한 가지를 신경 썼다. `Timer.start` → `proceed()` → **`finally`에서 `stop`**, 그리고 예외가 나면 `exception` 태그에 예외 이름을 남기고 **예외를 다시 던진다.** 예외를 삼키면 서비스의 동작이 바뀌기 때문이다.

### ③ RestControllerAdvice — 오류 수와 상태 코드 (`lms.api.errors`)

```java
HttpStatus status = switch (e) {
    case IllegalStateException rejected -> HttpStatus.CONFLICT;       // 정책이 막았다 (정원 초과)
    case NoSuchElementException notFound -> HttpStatus.NOT_FOUND;     // 없는 강좌·수강·결제
    default -> HttpStatus.INTERNAL_SERVER_ERROR;                       // 진짜 서버 오류
};
meterRegistry.counter("lms.api.errors",
    "domain", domain, "status", String.valueOf(status.value()), "exception", e.getClass().getSimpleName()).increment();
```

**정원이 가득 찬 것은 정상적인 거절(409)**이다. 500으로 응답하면 서버 오류율에 섞여서 **진짜 장애를 가린다.** 서버 오류율 = 5xx 오류 수 ÷ 전체 요청 수인데, 거절이 500으로 세어지면 이 숫자가 의미를 잃는다. 수정 뒤 `GET /metrics/lms.api.errors`에서 5xx가 한 번도 없으면 **404**가 나온다. Counter와 Timer는 **처음 셀 때 만들어지기** 때문이다.

### ④ 도메인 코드가 직접 — 결제 결과 (`lms.payment.results`)

결제 시스템이 거절해도 API는 `202`로 성공한다. 이건 **API 오류가 아닌 실패**라서 위 세 곳에서는 안 잡힌다. 그래서 `PaymentService`가 결과를 직접 `lms.payment.results{result=completed|failed}`로 센다. "어디서 셀 것인가"의 답은 **"알고 싶은 사건이 일어나는 곳"**이다.

### 백분위 히스토그램

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        lms.api: true
        lms.external: true
```

평균은 느린 요청 몇 개를 가린다. p95(95%가 이 시간 안에 끝남) 같은 백분위를 Prometheus에서 계산하려면 응답 시간을 구간(bucket)별로 내보내야 한다. 이 설정이 그 준비다. (다음 모듈에서 `histogram_quantile`로 쓴다고 한다.)

## 3. 오늘의 핵심 키워드 — 구현 위주가 아니라 운영 위주의 개발자

강사님이 오늘 수업의 핵심 키워드로 정리해 주신 다섯 줄이다. 위 1~2장의 실습이 각각 어디에 해당하는지 붙여 본다.

| 강사님의 키워드 | 위 실습에서는 |
|---|---|
| **구현 위주의 개발자가 아닌 운영 위주의 개발자** | 기능이 동작하는 것에서 끝나지 않고, 배포한 뒤 "지금 괜찮은가?"에 스스로 답할 수 있게 만든다 |
| actuator를 통해 시스템 지표들이 노출되고 있다 | `health`, `metrics`, `loggers`를 관리 포트(8081)에, 열 것만 노출 |
| 우리 프로젝트의 핵심 비즈니스 지표 설계 | 무엇을 셀지 먼저 정한다. 예: 결제 성공/실패, 정원 초과 거절 |
| AOP, Interceptor 등 모듈화를 통한 유지보수 가능한 구조 설계 | 비즈니스 코드마다 `counter.increment()`를 흩뿌리지 않고, 현관(Interceptor)·주방 문(AOP)·고객센터(Advice)에서 한 번에 센다 |
| 커스텀 메트릭들을 통한 핵심 비즈니스 지표 구현 및 적용 | `MeterRegistry`로 `lms.api`, `lms.command`, `lms.external`, `lms.payment.results` 등록 |

강사님이 비즈니스 지표 설계 아래에 덧붙여 쓰신 문장이 이 수업의 이유다. **"데이터 기반의 의사결정을 하기 위해!"** 서버가 느린 것 같다, 결제가 자주 실패하는 것 같다는 **느낌**으로 고치지 않고, 숫자를 보고 어디가 문제인지 정한다. 예를 들어 `lms.payment.results`에서 실패 비율이 오르면 결제 시스템 쪽을, `lms.api.errors`에서 500이 오르면 우리 코드 쪽을 먼저 본다. 거절(409)을 장애(500)와 섞지 않는 이유도 같다. 지표가 오염되면 의사결정이 틀어진다.

```mermaid
flowchart LR
    A[핵심 비즈니스 지표 설계<br/>무엇을 알고 싶은가] --> B[모듈화로 구현<br/>Interceptor · AOP · Advice]
    B --> C[Actuator로 노출<br/>/actuator/metrics]
    C --> D[숫자를 보고 판단<br/>데이터 기반 의사결정]
    D -->|지표 추가·수정| A
```

"구현 위주"는 기능을 만들고 끝나는 개발이고, "운영 위주"는 만든 기능이 운영 중에 어떻게 동작하는지 보고 개선하는 개발이다. 이 두 줄 차이가 오늘 배운 모든 것을 묶는다.

> **이번 프로젝트 미션: 핵심 비즈니스 지표 수집 ⭐** — 강사님이 이번 프로젝트의 미션으로 정해 주셨다. 우리 서비스에서 "이 숫자를 봐야 의사결정을 한다"고 말할 수 있는 지표를 먼저 정하고, 위 방식(Interceptor·AOP·Advice·`MeterRegistry`)으로 모아야 한다. 그리고 "어려운 걸 썼다"가 아니라 **왜 이 지표를 모으는지**를 설명할 수 있어야 한다.


## 오늘의 정리

| 구분 | 도구 | 한 줄 |
|---|---|---|
| 상태 | `health` + 커스텀 `HealthIndicator` | 하나라도 DOWN이면 전체 DOWN(503) |
| 숫자 | `metrics` | 코드 없이 60개쯤. 메모리, CPU, 스레드, 요청 수 |
| 로그 | `loggers` | 재시작 없이 레벨 변경, 끝나면 되돌리기 |
| 보안 | 관리 포트 분리 + `exposure.include` | 열 것만, 사내망에만 |
| 비즈니스 숫자 | `MeterRegistry` + Interceptor / AOP / Advice | **알고 싶은 사건이 일어나는 곳**에서 센다 |
| 오류 | 거절은 409, 장애만 500 | 오류율이 진짜 장애를 가리지 않게 |

한 줄 요약: **기본 메트릭은 서버의 몸 상태, 커스텀 메트릭은 우리 서비스의 건강 상태다. 둘 다 있어야 "지금 괜찮은가?"에 답할 수 있다.**

## 더 학습하면 좋은 개념

- **Prometheus와 Grafana** — Actuator/Micrometer가 내보낸 숫자를 모아 두고(Prometheus) 그래프로 보는(Grafana) 다음 단계. 수업의 다음 모듈이 이것을 다룬다.
- **Counter, Gauge, Timer, DistributionSummary** — Micrometer 메트릭 타입별로 무엇을 재는지. 오늘 쓴 Counter(오류 수)와 Timer(시간)의 차이를 먼저 정확히 알아 두자.
- **태그 카디널리티(Cardinality)** — `api` 태그에 실제 경로가 아니라 패턴을 쓴 이유. 태그 값의 종류가 폭발하면 메트릭 저장소가 터진다.
- **RED / USE 메서드** — 무엇을 모니터링할지 정하는 틀. Rate(요청 수), Errors(오류), Duration(시간)이 오늘 `lms.api`가 센 것과 같다.
- **Liveness와 Readiness 프로브** — health 항목에 보였던 `livenessState`, `readinessState`. 쿠버네티스가 이것으로 재시작과 트래픽 차단을 결정한다.

## 참고 자료

- [Spring Boot 공식 문서 — Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Spring Boot 공식 문서 — Endpoints (노출·보안)](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [Spring Boot 공식 문서 — Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Micrometer 공식 문서 — Concepts](https://docs.micrometer.io/micrometer/reference/concepts.html)
