# STOMP 와 WebScoket의 한계

### 실시간 채팅 적용을 위한 기술 요약

1. 실시간 채팅에 적합하지 않는 HTTP 방식보단 양방향 WebSocket 방식을 적용
   * 페이지 refresh(새로고침) 없이 양방향으로 채팅 결과를 받아볼 수 있는 결과를 도출
   * 끊기지 않고 연결된 상태를 유지할 수 있게 됨

2. WebSocket만으로는 지원되지 않는 브라우저에서의 호환성 이슈가 존재, 호환성 이슈를 해결하기 위하여 SockJS를 적용하여 WebSocket 보완

3. STOMP를 적용하여 publish/subscribe 구조를 통해 메세지를 간단하게 관리할 수 있도록 함


## 그렇다면 STOMP와 WebSocket의 한계점은 무엇인가? 왜 Message Queue를 적용하고자 하는가??

위 3가지 조건을 통해서 실시간 채팅 프로그램을 만들고 사용하는데는 어려움이 없습니다. 다만 그 전제는 사용자 수의 증가와 데이터 처리 횟수가 많아진다면, 말이 달라지게 됩니다.

`STOMP + WebSocket`은 SpringBoot에 내장되어있는 기능인 `SimpleBroker`를 이용하여 데이터를 실시간 처리를 하게 됩니다. 이 말 즉은, Spring Boot가 실행되는 곳에서의 메모리 사용량이 이용자 수와 데이터 수에 따라 비례하여 증가하게 된다는 의미이며, 여러 비즈니스 로직이 동작하는 하나의 서버에서 채팅 처리까지 많은 부담을 가지게 된다는 의미 입니다.

그렇다고 해서 채팅 기능 때문에 스케일 아웃을 진행한다는 것은 또 다른 문제가 됩니다. 비용문제, 운영문제, 여러 비즈니즈 로직들에 대한 세션관리 문제 등 다양한 문제가 존재하게 된다는 것입니다.

그렇다면, 만약 채팅 처리하는 서버만 분리를 한다면, 이러한 문제를 해결할 수 있지 않을까?? 라는 생각이 들 것입니다. 

그렇기 때문에 조금 더 서버에 무리가 가지 않고 채팅 프로그램을 유지할 수 있는 방법으로 Message Queue를 적용한 시스템을 고안하고자 하였습니다.

**왜 Kafka가 아닌 MQ를 선택하였는가??** 는 [Message Queue에 대한 이론 정리](https://github.com/rhkdgur/Chatting-Stomp-with-RabbitMQ-/wiki/Message-Queue%EC%97%90-%EB%8C%80%ED%95%9C-%EC%9D%B4%EB%A1%A0-%EC%A0%95%EB%A6%AC) 해당 링크를 참조해주시면 됩니다.


## STOMP에서는 Message Broker를 적용한 프로세스를 제공

![image](https://github.com/user-attachments/assets/ef9928a0-4983-4e4b-804c-f01e08667f36)

(출처 : https://docs.spring.io/spring-framework/reference/web/websocket/stomp/message-flow.html)


