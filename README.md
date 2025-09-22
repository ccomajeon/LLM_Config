# 🎫 대규모 트래픽 처리를 위한 이벤트 기반 분산 티켓 예매 시스템
> A High-Performance, Event-Driven, Distributed Ticketing System

## 1. 프로젝트 소개 (Introduction)
본 프로젝트는 인기 콘서트 티켓 예매와 같이 특정 시간에 대규모 트래픽이 집중되는 상황(Spike)을 안정적으로 처리하는 것을 목표로 설계된 백엔드 시스템입니다.

단순한 CRUD 기반의 예매 시스템을 넘어, **MSA(마이크로서비스 아키텍처)**와 **이벤트 기반 아키텍처(Event-Driven Architecture)**를 적용하여 시스템의 확장성(Scalability)과 회복탄력성(Resilience)을 확보하는 데 중점을 두었습니다. 사용자의 예매 요청을 비동기적으로 처리함으로써 데이터베이스의 병목 현상을 최소화하고, 급작스러운 트래픽 증가에도 안정적인 서비스를 제공하는 것을 지향합니다.

## 2. 주요 기능 (Features)
*   **사용자 인증**: JWT(JSON Web Token) 기반의 인증 시스템
*   **공연 정보**: 공연 및 좌석 정보 조회 기능
*   **실시간 좌석 선택**: Redis를 활용하여 실시간으로 좌석 현황을 확인하고 선점(pre-occupation)하는 기능
*   **비동기 티켓 예매**: Kafka를 통해 예매 요청을 메시지 큐에 적재하고, 순차적으로 처리하여 동시성 문제를 해결
*   **결제 처리**: 실제 PG사 연동을 가정한 결제 모듈
*   **실시간 알림**: WebSocket을 이용해 예매 성공/실패 결과를 사용자에게 실시간으로 전송

## 3. 시스템 아키텍처 (System Architecture)
본 시스템은 각 기능별로 역할을 분리한 마이크로서비스 구조로 설계되었습니다. 서비스 간의 의존도를 낮추고 독립적인 배포를 가능하게 하기 위함입니다. API Gateway를 통해 모든 요청의 진입점을 단일화하고, 서비스 간의 통신은 Message Queue를 통해 비동기적으로 이루어집니다.

```
[ 아키텍처 이미지 추가 예정 ]
```

#### ▶︎ 주요 요청 처리 흐름 (티켓 예매 시)
1.  **Client**: 사용자가 특정 좌석 예매 요청
2.  **API Gateway**: 요청을 받아 인증/인가 처리 후 '예매 서비스'로 라우팅
3.  **예매 서비스 (Ticket Service)**: 예매 가능 여부 등 기본 검증 후, 예매 요청 이벤트를 Kafka에 발행(Produce)하고 사용자에게 '예매 요청이 접수되었습니다' 즉시 응답
4.  **예매 컨슈머 (Ticket Consumer)**: Kafka의 토픽을 구독(Subscribe)하며, 들어온 예매 이벤트를 순차적으로 처리
5.  **비즈니스 로직 수행**: Redis의 분산 락(Distributed Lock)을 이용해 좌석 동시성 문제를 제어하며, 데이터베이스에 예매 정보 저장
6.  **결과 알림**: 예매 성공/실패 이벤트를 다시 Kafka에 발행하면, '알림 서비스'가 이를 받아 WebSocket을 통해 Client에게 실시간으로 결과를 전송

## 4. 적용 기술 (Tech Stack)
#### Backend
*   Java 21
*   Spring Boot 3.x
*   Spring Cloud (Gateway, OpenFeign)
*   Spring Security (JWT)
*   Spring Data JPA, QueryDSL
*   WebSocket (STOMP)

#### Database
*   MySQL (RDBMS)
*   Redis (In-Memory Cache, Real-time data, Distributed Lock)

#### Message Broker
*   Apache Kafka (or RabbitMQ)

#### DevOps & CI/CD
*   Docker / Docker Compose
*   GitHub Actions

#### Observability (Monitoring)
*   Prometheus + Grafana (Metrics)
*   ELK Stack (Logging)

#### API & Docs
*   RESTful API
*   Swagger (Springdoc OpenAPI)
