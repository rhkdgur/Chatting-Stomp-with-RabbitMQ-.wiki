# 문제 발생 원인

## 1. RabbitMQ Exchange Type에 대한 이해 부족

Spring에 Config로 설정하는 과정에서 Message Queue의 Exchange Type에 대한 이해도가 부족하여, 블로그에서 얘기하는 기본적인 환경 설정 만을 따라했습니다.

그래서 Direct Exchange로 초기 설정하여 테스트를 하였을 경우, 여러 채팅방에 대한 큐를 무한으로 생성 해야하는 것과 별개로 Message Queue 처리하는 service 단에서

@RabbitListner를 여러 개를 지정해줘야 하는 문제가 발생했었습니다.

### Exchange Type에 대한 이해 부족 해결 방안

RabbitMQ에 대한 여러 Exchange Type에 대한 지식을 공부하였으며, 현재 우리 시스템에 어울리는 Exchange Type이 어떤 것인지 찾았습니다.

채팅 프로그램이기 때문에 각 채팅 방 별로 데이터가 관리가 되어야 하고 또한 메세지 전송 또한 각 채팅 방 라우팅 키 별로 전송이 되어야 혼동이 발생하지 않는다는 것을 

알았습니다. 그래서 특정 라우팅 키 패턴으로 Queue로 바인딩을 구분 짓는 Topic Exchange를 통해 이를 해결하고자 하였습니다.

Topic Exchange를 통해 Direct Exchange 때와 달리 여러 @RabbitLisnter를 생성할 필요 없을 거라고 판단하였습니다.

### 적용 코드

![image](https://github.com/user-attachments/assets/8e812bf4-3a0b-4354-829d-f736652663d1)

`exchange 메소드`는 `TopicExchange`를 반환하는 형태로 하여 해당 Exchange Type은 Topic임을 설정하였습니다.

`binding 메소드`는 받는 바인딩 되는 Queue와 Exchange를 설정하는 구간으로 Topic Exchange의 특성인 특정 패턴에 대한 Queue 바인딩을 위해

`chat.room.#`로 설정하였습니다. 

이로써 chat.room.*** 으로 라우팅 키를 설정할 수 있게 되어 메세지 전송에 혼동이 없을 수 있게 되었습니다.


## 2. @RabbitListener 사용법에 대한 지식 부족

위의 RabbitMQ에 대한 Config를 설정하는 과정에서 `binding 메소드`에 생성한 Queue와 exchange를 연결해주는 설정을 해주었습니다.

메세지를 입력하면 `sendMessage 메소드`를 통해 `rabbitEtmplate.convertAndSend`가 실행이 되고 exchange 이름 기준으로 라우팅 키를 세팅하여 전송하게 됩니다.

하지만 Queue에 들어간 값을 온전히 @RabbitListener에서 받지 못하는 현상이 있었습니다.

* 해당 이슈가 발생했던 코드

![image](https://github.com/user-attachments/assets/6ba6c258-3fca-4a1d-a9bc-387ad731d69e)


* rabbitEtmplate.convertAndSend를 통해 Queue로 데이터를 전달하였지만, @RabbitListener로 받지 못하는 현상이 발생
  * 그리하여 `rabbitTemplate.convertAndSend(queueName, messageDto);` 라는 Queue 값에 직접 전송하는 방식을 한번 더 추가하여 두 번의 message가 날라가도록 설계...
  * 이 결과 불필요하게 한번 메세지를 전달할 때 두번의 메세지를 전달하게 되고 그 결과 지속될 경우 dumy 메모리가 사용될 우려가 존재함을 확인

### 문제 원인 확인..

분명히 RabbitMQConfig에서는 설정을 잘했기 때문에 Topic Exchange 형태로 chat.room.# 패턴으로 되어 메세지가 잘 쌓이는 것을 확인할 수 있었습니다.

그렇다면 문제의 원인은 @RabbitListener에 선언된 `queues = "${rabbitmq.queue.name}"` 여기서 문제가 있다는 것을 알게 되었습니다.

무작정 블로그를 참고하여 작성하다보니 direct Exchange Type과 동일한 형태를 가지도록 작업을 했다는 것을 알았습니다. 

${rabbitmq.queue.name} 은 application.yml에 선언된 값으로 `chat.queue`에 해당하였습니다. 그렇다 보니 chat.room.#로 아무리 메세지를 전달한다고 할지라도

@RabbitListener로는 받을 수 없었던 형태였습니다...

RabbitMQConfig에 설정된 binding 값을 그대로 사용하기 위해서는 @Bean으로 선언한 Queue chatQueue 명칭을 사용해야 합니다.

그 힌트는 RabbitMQConfig에 선언한 binding 메소드에 있었습니다.
<pre><code>
    @Bean
    public Binding binding(Queue chatQueue, TopicExchange exchange){
        return BindingBuilder.bind(chatQueue).to(exchange).with("chat.room.#");
    }
</code></pre>

**수정한 @RabbitListener**

![image](https://github.com/user-attachments/assets/99fc162c-adc8-4648-a32a-e49d03e10cdd)


* `@RabbitListener(queues = "${rabbitmq.queue.name}")` -> `@RabbitListener(queues = "#{chatQueue.name}")` 변경된 것을 알 수 있습니다.
* 이렇게 된다면 위에 sendMessage에서 불필요하게 선언했던  `rabbitTemplate.convertAndSend(queueName, messageDto);` 메소드를 사용하지 않아도 되게 되었습니다. 


## 마치며...

이번에 있었던 메세지 응답 이슈를 통해 무작정 블로그 만을 보고 따라해서는 안되고... 기술에 대하여 직접 공부를 하고 그 의도를 파악해야 한다는 것을 뼈저리게 느끼게 되는 

시간이었습니다. 어떻게 보면 정말 작은 실수이지만 이 문제를 잡기까지 하루가.. 걸렸습니다.. 아주 작은 실수이지만 이러한 실수로 인해 나비효과를 불러온다고 생각하기에

조금 더 신중하게 생각하는 자세를 갖추어야겠다고 생각이 들었습니다.