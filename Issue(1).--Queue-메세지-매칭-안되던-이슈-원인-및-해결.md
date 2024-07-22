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