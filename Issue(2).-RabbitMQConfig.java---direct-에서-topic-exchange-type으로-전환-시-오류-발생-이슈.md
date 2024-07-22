# 문제 발생 원인

## Docker RabbitMQ에 초기에 설정된 Exchange와 Queue에 대한 Type 불일치로 인한 RabbitMQ 통신 이슈

RabbitMQConfig.java에서 환경 세팅할 당시 Direct Exchange 타입으로 설정하여 작업을 하다 보니 추후 Topic Exchange로 변경하는 과정에서 

RabbitMQ 서버에서 충돌 나는 현상을 발견하였습니다.

**해당 발생 코드**
<pre><code>
inequivalent arg 'type' for exchange 'test-exchange' in vhost '/': received 'topic' but current is 'direct', class-id=40, method-id=10)
</code></pre>

위를 해석하면 `test-exchange에 대한 message type을 topic-exchange로 변경하고자 했지만 이미 direct-exchange로 선언되어 있어 불가능하다`라는 Log를 확인할 수 있었습니다.

## 해결 방안

1. 새로운 topic-exchange를 생성하여 기존 text-exchange와 충돌 나지 않도록 설정하는 방법
2. 기존 test-exchange를 삭제하고 새로 다시 생성하는 방법

저는 2번째 방법인 테스트로 생성했던 모든 exchange 값들을 제거하고 새로 작업을 진행하여 해당 오류를 해결 할 수 있었습니다.