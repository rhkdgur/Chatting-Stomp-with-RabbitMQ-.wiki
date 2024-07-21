## STOMP와 RabbitMQ 설정에 대한 회고
### 1. docker-compose yml RabbitMQ 이미지 설정에 대한 지식 부족

docker image를 생성할 때 처음 적용한 image는 rabbitmq:latest를 선언했었습니다. 

이렇게 선언한 경우 management에 대한 관리 기능이 없어 management plugin을 설치 해줘야하는 불필요함이 있었고 

management에 대한 enable이 true가 되어있지않아 직접 설정을 해주어야 하는 문제가 있었습니다.

docker-compose.yml으로 선언하고자 할 때는 rabbitmq:3.11.10-management 등 management를 사용하겠다는 이미지를 선언하는 것이 좋습니다.

<pre><code>
version: "3.8"
services:
  rabbitmq :
    image: rabbitmq:latest -> rabbitmq:3.11.10-management
    container_name: rabbitmq-chat
</code></pre>

만약 위 처럼 하지 않을 경우에는 직접 docker에 image를 선언하고 처리하는 것이 실수를 줄이는 방법 중 하나입니다.
<pre><code>
# latest RabbitMQ 3.13
$ docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management
</code></pre>

### 2. RabbitMq 포트 설정에 대한 오해

PORT를 설정할 때 5672만을 열면 자동적으로 `rabbitmq management`도 같이 사용 가능할 거라고 생각했습니다.

하지만 management에서 제공하는 포트 서버와 Spring 서버를 통해 통신하는데 사용하는 포트는 별도임을 management를 확인하고 나서야 오해가 풀렸습니다.

* `5672: rabbitmq 기본 통신 포트`
* `15672: rabbitmq-server의 통신 포트 `
* `이외에 클러스터 구성이 필요하다면 25672도 필요`

![image](https://github.com/user-attachments/assets/a8f022a1-21af-468c-bce9-faf2a2893be9)

* amqp : rabbitMQ 오픈소스 프로토콜에 해당
* http : rabbitMQ management 서버에 해당
* clustering : 클러스터 구성에 필요함


**docker-compose.yml 포트 설정**
<pre><code>
version: "3.8"
services:
  rabbitmq :
    image: rabbitmq:3.11.10-management
    container_name: rabbitmq-chat
    ports:
      - "5672:5672"
      - "15672:15672"
</code></pre>


### 3. STOMP 와 RabbitMQ와 통신 연결 설정 이슈

STOMP 에서 제공하는 SimpleBroker가 아닌 외부 Message Broker를 설정하게 되면서 통신 이슈가 발생하였습니다.

지속적으로 특정 포트 61613에 접근을 하지 못하는 이슈가 발생하였습니다. STOMP와 RabbitMQ간의 통신연결이 되지 않다 보니 제대로 채팅 시스템이 작동하지 않는 현상이 발생하였습니다.

docker-compose 설정 시 rabbitmq:latest로 설정하였을 경우 `rabbitmq-plugins enable rabbitmq_web_stomp` 명령어를 설정해줘야 STOMP와 통신할 수 있다는 것을 알았습니다. 

이 뿐만 아니라 port를 선언할 때 STOMP와 통신이 가능하도록 61613 또한 포트를 열어줘야 한다는 것에 주의해야합니다.

그리고 rabbitmq:3.13-management로 선언하고 plugin으로 rabbitmq_management을 선언한다면 기본적으로 stomp에 대한 plugin이 설치되는 것을 알 수 있었습니다.

<pre><code>
version: "3.8"
services:
  rabbitmq :
    image: rabbitmq:3.11.10-management
    container_name: rabbitmq-chat
    ports:
      - "5672:5672"
      - "15672:15672"
      - "61613:61613"
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
      RABBITMQ_PLUGINS: 'rabbitmq_management'
</code></pre>

아래 사진과 같이 STOMP를 설정하게 된다면 61613 port가 연결되어야 함 management를 통해 확인할 수 있습니다.

![image](https://github.com/user-attachments/assets/b599e837-c0fc-40a3-b034-9f52b7814df0)


## 마치며..

SimpleBroker를 설정하여 채팅 테스트를 하는 것까지는 정말 어렵지 않게 진행을 해온 것 같은데 

Message Queue를 추가하여 좀 더 보완된 시스템을 구축하는 과정에서 많은 시간이 투자가 되었습니다..

실질적으로 많이 사랑받는 RabbitMQ라하여 쉽게 적용할 수 있을거라 생각했지만 알아야할 지식들이 필요한데

그렇지 못한 상황에서 무작정 해보겠다고 덤빈것이... 어리석었다는 생각이 듭니다.

이 과정 뿐만 아니라 Message Qeueu가 주는 여러 데이터 처리 방법들에 대한 고촬도 남아있습니다... 

그래도 시행착오를 겪으면서 제 지식의 한 부분이 되지 않을까? 하는 희망을 가지면서 좀 더 MQ에 대해서 공부해보려고 합니다
