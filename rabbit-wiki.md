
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
Spring에서 @Component 어노테이션을 붙혀 등록하여 사용하거나 xml설정에 bean을 등록하여 사용하면 RabbitMQ에 메세지를 넣을 수 있다.

##### Comsumer

```java

public class Consumer {
    
    //메시지를 처리한다.
    public void handleMessage(Object message) {
        //do Something
    }
}

```

Producer와 마찬가지로 @Component 어노테이션을 붙여 등록하여 사용하거나 xml 설정에 bean을 등록하여 사용하면 RabbitMQ에 메세지를 꺼내올 수 있다. 단, 예제의 설정에서 listener가 참조된 id가 consumer이기 때문에 Bean id가 consumer이여야 한다. 이렇게 간단한 작업 큐역할을 하는  Producer와 Consumer.

##### 궁금증

Exception가 발생하지 않겠지만, 만약 예외가 발생한다면 어떻게 될까? 답은 Consumer의 handleMessage가 계속 호출될 것이다. 왜냐하면 RabbitMQ는 메세지를 받아간 worker가 죽더라도 그 메세지는 Queue에 계속 남아 다른 worker에게 전달될 수 있도록 acknowledgement를 지원하기 때문이다. 메세지는 worker가 정상적으로 작업을 끝 마치면 RabbitMQ로 ack를 날리고, RabbitMQ는 메세지를 Queue에서 삭제하게 되는데 예외가 발생하면 ack를 받지 못해 메세지를 삭제하지 못하고 계속 worker에 전달된다. <br />
Worker가 정상적으로 작업을 끝마치치 못하였을 경우 정해진 횟수만큼 재시도하도록 설정 변경

```xml

<!—- 메시지를 보내기위한 template 설정, 재시도할 경우 retryTemplate을 이용한다 -->
<rabbit:template 
    id="rabbitTemplate" 
    connection-factory=" rabbitConnectionFactory" 
    exchange="amq.direct" routing-key="foo.bar"
    retry-template="retryTemplate"/>
 
<!—- 재시도를 위한 template 설정 -->
<bean 
    id="retryTemplate" 
    class="org.springframework.retry.support.RetryTemplate">
        <property name="retryPolicy">
            <!—- 실패 시 재시도 횟수 설정 -->
            <bean class="org.springframework.retry.policy.SimpleRetryPolicy">
                <property name="maxAttempts" value="5"/>
            </bean>
        </property>
</bean>

```

위와 같이 RetryTemplate의 retry policy를 적용하면 최대 5회를 반복하고 이 후 실패 시에는 caller에게 Exception을 전달하게 된다. 하지만 위와 같이 retry policy만 적용하면 재시도 시 간격(interval)이 없다. 재시도 간격을 두려면 아래와 같이 backoff policy를 적용하면 된다.

```xml

<bean 
    id="retryTemplate" 
    class="org.springframework.retry.support.RetryTemplate">
        <property name="backOffPolicy">
            <!—- 재시도 시 간격 설정 -->
            <bean 
                class="org.springframework.retry.backoff.ExponentialBackOffPolicy">
                    <property name="initialInterval" value="500" />
                    <property name="multiplier" value="2.0" />
                    <property name="maxInterval" value="20000" />
            </bean>
        </property>
 
        <property name="retryPolicy">
            <bean class="org.springframework.retry.policy.SimpleRetryPolicy">
                <property name="maxAttempts" value="5" />
            </bean>
        </property>
</bean>

```

위와 같이 backoff policy를 적용하면 최초 0.5초 간격으로 최대 20초 간격까지 간격이 2배수로 늘어나면서 재시도를 하게 된다. 만약 retry policy를 적용하지 않고 backoff policy만 적용하였을 경우 기본적으로 최대 3회의 SimpleRetryPolicy 가 적용되므로 참고.

RetryTemplate을 이용하여 재시도에 대한 설정을 하였다 하더라도 최종적으로 실패하였을 경우 caller에게 Exception을 전달하기 때문에 성공적으로 처리하지 못한 메세지는 다시 Queue에 쌓이게 된다. 때문에 worker는 다시 메세지를 전달 받을 것이며, 여전히 Consumer의 handleMessage가 호출되는 문제가 계속된다. 이러한 경우 MessageRecoverer를 이용하여 예외처리를 하고 Queue에 메세지가 다시 쌓이지 않도록 할 수 있다. 

```xml

<rabbit:template 
    id="rabbitTemplate" 
    connection-factory="rabbitConnectionFactory" 
    exchange="amq.direct" routing-key="foo.bar"/>
 
    <bean id="recoverer" class="com.tmoncorp.rabbitmq.Recoverer" />
 
    <!—- retry interceptor 설정 -->
    <bean id="retryInterceptor" 
        class="org.springframework.amqp.rabbit.config.StatelessRetryOperationsInterceptorFactoryBean">
        <property name="messageRecoverer" ref="recoverer"/>
        <property name="retryOperations" ref="retryTemplate" />
    </bean>
    
    <!—- retry interceptor를 AOP advice로 적용 -->
    <rabbit:listener-container 
        connection-factory="rabbitConnectionFactory"
        advice-chain="retryInterceptor"
        <rabbit:listener queues="myQueue" ref="consumer" method="handleMessage" />
    </rabbit:listener-container>

```

Recoverer와 retryTemplate을 Interceptor 객체로 만들어 listner container에 AOP Advice로 적용한다.

```java

public class ErrorRecoverer extends RejectAndDontRequeueRecoverer {
 
    //Exception이 발생하면 recover 메소드가 호출된다.
    @Override
    public void recover(Message message, Throwable cause) {
        //do Something
    }
}

```

위와 같이 RejectAndDontRequeueRecoverer를 상속받는 Recoverer를 구현하면 caller에 Exception을 전달할 때 Recoverer의 recover 메소드가 호출된다. 인자로 메시지와 예외를 받을 수 있기 때문에 예외 처리를 할 수 있으며, ReQueuing이 되지 않기 때문에 Queue에 메시지를 다시 쌓지 않는다.

 

구현한 예제의 내용을 정리하면 다음과 같다. 

Direct Exchange Type인 amq.direct exchange의 myQueue라는 이름이 Queue에 foo.bar라는 라우팅 키로 메시지를 생산하는 Producer와 그것을 처리하는 Consumer를 만들었다. 이 Consumer가 작업을 처리하는 도중 실패한다면 Exception이 발생하기까지 최대 5회의 반복을 가지며, 간격은 최초 0.5초로 시작하여 2의 배수로 간격이 길어지고 이 간격은 최대 20초로 작동한다. 발생한 Exception은 Recoverer가 가로채 예외 처리하며, 작업 중 예외가 발생한 메시지는 다시 Queue에 쌓이지 않는다.