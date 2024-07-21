1. docker-compose yml RabbitMQ 이미지 설정에 대한 지식 부족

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

    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
      RABBITMQ_PLUGINS: 'rabbitmq_management'
</code></pre>

만약 위 처럼 하지 않을 경우에는 직접 docker에 image를 선언하고 처리하는 것이 실수를 줄이는 방법 중 하나입니다.
<pre><code>
# latest RabbitMQ 3.13
$ docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management
</code></pre>

2. RabbitMq 포트 설정에 대한 오해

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
