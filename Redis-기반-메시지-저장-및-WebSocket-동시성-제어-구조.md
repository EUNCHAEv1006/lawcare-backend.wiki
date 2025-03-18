Spring WebSocket 기반 실시간 채팅 서비스 운영 중 다중 클라이언트 환경에서 예기치 않은 동시성 문제가 발생했습니다. 수십 명의 사용자가 동시에 채팅방에 접속하여 메시지를 전송할 경우, 다수의 스레드가 동일한 WebSocketSession 객체에 대해 sendMessage() 메서드를 호출하면서 Tomcat 내부에서 TEXT_PARTIAL_WRITING 상태 충돌이 발생하고, 이로 인한 IllegalStateException이 대량으로 발생했습니다.

### 문제점
![에러가 뜬 서버 로그](https://github.com/user-attachments/assets/24cbcc96-2126-4b42-b7cf-0b1b2d9f9005)

* 상황: 여러 클라이언트가 동시에 메시지를 보낼 때 같은 WebSocketSession에 대해 sendMessage()가 동시에 호출되면서 Tomcat 내부에서 TEXT_PARTIAL_WRITING 상태가 발생하고 IllegalStateException 예외가 발생했습니다.

### 원인 분석
WebSocketSession의 sendMessage() 메서드는 내부적으로 스레드 안전(thread-safe)하지 않아 동시 호출 시 내부 상태 충돌을 일으킨다는 것을 확인했습니다. Spring WebSocket 문서와 Tomcat WebSocket 구현체를 조사한 결과, 아래와 같은 원인을 파악했습니다:
1. WebSocketSession 내부의 RemoteEndpoint 객체가 상태 기반 작동 방식을 사용함
2. 메시지 전송 도중 TEXT_PARTIAL_WRITING 상태에서 다른 스레드가 동일 세션에 쓰기 작업을 시도하면 상태 충돌 발생
3. 특히 고부하 상황에서 빈번한 예외 발생으로 서비스 안정성 저하 및 메시지 유실 문제 초래


### 대안
이 문제를 해결하기 위해 아래와 같은 3가지 대안을 고민하였습니다.

1. 메시지 큐 도입:
<br>각 WebSocketSession마다 별도의 메시지 큐를 두어, 메시지를 큐에 저장한 후 순차적으로 처리하는 방법을 고려했습니다.</br>
    * 메시지 큐를 도입하면, 각 세션마다 큐에 메시지를 push/pop하는 로직이 추가됩니다.
    * 세션당 추가 스레드 생성으로 인해 시스템 리소스 사용량이 증가합니다.
    * 큐 크기 제한 설정 및 초과 시 처리 전략 추가 개발이 필요합니다.

2. ExecutorService를 통한 비동기 처리:
<br>별도의 스레드 풀(ExecutorService)을 사용하여 메시지 전송 작업을 비동기적으로 처리하는 방식을 검토했습니다.</br>
    * 각 메시지 전송 작업을 ExecutorService 내의 스레드에서 실행하더라도, 동일한 WebSocketSession 객체에 대한 동시 접근 가능성이 존재합니다.
    * 추가적인 동기화 매커니즘 없이는 근본적인 문제 해결이 어렵습니다.
    * 스레드 풀 크기 및 작업 큐 설정에 따른 성능 튜닝이 필요합니다.
3. 명시적 Lock (ReentrantLock):
<br>ReentrantLock을 도입하여 좀 더 세밀하게 동기화 제어를 할 수도 있었습니다.</br>
    * ReentrantLock은 lock 획득과 해제에 대한 명시적 관리가 필요합니다.
    * try-finally 블록을 통해 반드시 unlock()을 호출해야 하므로, 코드가 길어지고 복잡해질 위험이 있습니다.
    * 잘못된 lock 관리로 인해 데드락(deadlock)이나 잠금 해제 누락 등의 추가 오버헤드가 발생할 가능성이 있습니다.


### 해결 방법
이러한 대안들을 비교 분석한 결과, 가장 간단하면서도 효과적인 방법은 동기화(synchronized) 를 활용하는 것이었습니다. synchronized 키워드는 Java에서 기본 제공하는 동기화 메커니즘으로, 별도의 추가 객체나 복잡한 로직 없이 한 번에 한 스레드만 접근할 수 있도록 보장해줍니다. 특히, WebSocketSession 객체 자체를 모니터로 사용하면, 동시 sendMessage() 호출을 쉽게 제어할 수 있어 개발 및 유지보수 측면에서 유리했습니다.
```java
for (WebSocketSession wsSession : roomSessions.get(roomId)) {
    if (wsSession.isOpen()) {
        // 각 세션에 대해 synchronized 블록을 사용하여 동시 접근 제어
        synchronized (wsSession) {
            wsSession.sendMessage(broadcastMessage);
        }
    }
}

```

### 참고 링크(커밋)
* [fix: WebSocketSession 동시성 문제 해결을 위한 synchronized 블록 적용](https://github.com/EUNCHAEv1006/lawcare-backend/commit/2ee21086348cdcb18aa00b2e6372453fd170cb44)