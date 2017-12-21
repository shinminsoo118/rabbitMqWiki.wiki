
## RabbitMq

#### AMQP

프로그램밍에서 MQ는 프로세스 또는 프로그램 인스턴스가 데이터를 서로 교환할 때 사용하는 방법을 말한다. 이러한 MQ를 오픈 소스에 기반한 표준 프로토콜이 AMQP(Advanced Message Queuing Protocol)이다. AMQP 자체가 프로토콜을 의미하기 때문에 이 프로토콜을 구현한 MQ제품들은 여러가지가 있으며 그 중 하나가 RabbitMQ이다.


![](https://mblogthumb-phinf.pstatic.net/20150714_167/tmondev_1436844582589iKxDW_PNG/3.png?type=w2)

AMQP의 라우팅 모델은 Exchange와 Queue 그리고 Binding으로 구성된다.
Exchange는 Publisher(Producer)로부터 수신한 메세지를 큐에 분배하는 라우터의 역할을 하며, Queue는 메세지를 메모리나 디스크에 저장했다가 Consumer에게 메세지를 전달하는 역할을 한다. Binding은 Exchange와 Queue의 관계를 정의한 것을 말한다.
Exchange Type은 메세지를 어떠한 방법으로 라우팅할지 결정하는 일종의 알고리즘을 말하며 AMQP에서는 다음과 같이 Exchange Type을 정의하고 있다.<br />

Exchange Type
 - Direct exchange : exchange에 바인딩 된 Queue중에서 메세지의 라우팅 키와 매핑되어 있는 Queue로 메세지를 전달한다. 1:1 관계로 Unicast 방식에 적합하며, 주로 라운드 로빈 방식으로 여러 workers(Consumer)간 task를 분리에 사용된다.
 - Fanout exchange : 메세지의 라우팅 키를 무시하고 Exchange에 바인딩 된 모든 Queue에 메세지를 전달한다. 1:N관계로 메세지를 브로드캐스트하는 용도로 사용된다.
 - Topic exchange : Exchange에 바인딩 된 Queue 중에서 메세지의 라우팅 키가 패턴에 맞는 Queue에세 모두 메세지를 전달한다. Multicast방식에 적합하다.
 - Headers exchange : 라우팅 키 대신 메세지 헤더에 여러 속성들을 더해 속성들이 매칭되는 큐에 메세지를 전달한다.

#### RabbitMQ

RabbitMQ는 AMQP를 구현한 오픈 소스 메세지 브로커 소프트웨어로 Publisher(Producer)로부터 메세지를 받아 Consumer에게 라우트하는 것이 주된 역할이다. 이를 이용하면 작업큐, 발행 및 구독, 라우팅, 주제, 원격 프로시저 호출 등의 모델을 구현할 수 있다.

RabbitMQ의 Exchange Type

RabbitMQ는 AMQP를 구현하였기 때문에 Exchange Type이 미리 선언된 이름으로 정의되어 있다. 
 - Direct exchange  : amq.direct
 - Fanout exchange  : amq.fanout
 - Topic exchange   : amq.topic
 - Headers exchange : amq.match

외부연동 서버는 주문시스템에서 고객의 결제가 이루어지면 주문시스템으로부터 외부연동 서버로 파트너 사와 연동하여 핀 발급을 해달라는 요청을 받게 되고, 외부연동 서버는 이러한 요청이 들어올 때 대상 파트너 사에 전달할 주문정보들을 메세지로 만들어 RabbitMQ에 넣고 요청을 마무리한다. Consumer가 메세지를 꺼내 실제 파트너 사와 주문을 연동하여 핀을 발급 받으며 핀 발급이 완료되면 주문시스템에게 핀 번호를 전달하는 프로세스로 구현되어 있다. 이와 같이 구현하기 위해서 작업큐 모델이 적합하였다.

![](https://mblogthumb-phinf.pstatic.net/20150714_208/tmondev_14368445821112aqdS_PNG/6.png?type=w2)
 
#### Spring AMQP라이브러리

```xml
<dependency>
    <groupId>org.springframework.amqp</groupId>
    <artifactId>spring-rabbit</artifactId>
    <version>1.3.9.RELEASE</version>
</dependency>
```

##### Producer

```java

public class Producer {
    public static void main(final String[] args) {
        //RabbitMQ 연결
    CachingConnectionFactory cf 
    = new CachingConnectionFactory("127.0.0.1", 5672);
    cf.setUsername("guest");
    cf.setPassword("guest");
 
    //메시지 보내기
    RabbitTemplate template = new RabbitTemplate(cf);
    template.setExchange("amq.direct");
    template.setQueue("myQueue");
    template.convertAndSend("foo.bar", "Hello, world!");
    cf.destroy();
    }
}

```

설정
```xml

<!—- RabbitMQ 연결 설정 -->
<rabbit:connection-factory 
    id="rabbitConnectionFactory" 
    host="127.0.0.1" port="5672" 
    username="guest" password="guest"/>
        
<rabbit:admin connection-factory="rabbitConnectionFactory"/>
 
<!—- Queue 등록 -->
<rabbit:queue name="myQueue"/>
    
<!—- Queue 바인딩 -->
<rabbit:direct-exchange name="amq.direct">
    <rabbit:bindings>
        <rabbit:binding key="foo.bar" queue="myQueue"/>
    </rabbit:bindings>
</rabbit:direct-exchange> 
 
<!—- 메시지를 보내기 위한 template 설정 -->
<rabbit:template 
    id="rabbitTemplate" 
    connection-factory="rabbitConnectionFactory" 
    exchange="amq.direct" routing-key="foo.bar"/>
    
<!—- 메시지 리스너 설정 -->
<rabbit:listener-container connection-factory="rabbitConnectionFactory">
    <!—- 큐 myQueue 메시지는 bean id consumer의 method handleMessage가 처리한다 -->
    <rabbit:listener queues="myQueue" ref="consumer" method="handleMessage"/>
</rabbit:listener-container> 

```