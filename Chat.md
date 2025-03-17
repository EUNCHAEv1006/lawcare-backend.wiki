### 참고 링크(커밋)
* [feat: 일대일 채팅 기능 구현 및 Spring Batch 아카이빙 연동](https://github.com/EUNCHAEv1006/lawcare-backend/commit/8f1774e7aaae1ac49ce778cd3821068aef725dbf)

### 사용한 기술
1. 실시간 통신을 위한 Spring WebSocket
2. 메시지 저장을 위한 Redis
3. 메시지 아카이빙을 위한 Spring Batch

### 핵심 구성 요소
1. 채팅 컨트롤러 및 서비스
    - ChatService: 메시지를 처리하고 Redis에 저장
2. 웹소켓 핸들러
    - ChatWebSocketHandler: 실시간 웹소켓 연결 관리
    - 채팅방 기반 세션을 유지하고, 메시지를 브로드캐스트
3. Redis
    - 채팅방별 키로 채팅 메시지 저장
    - 메시지 객체에 JSON 직렬화 사용
4. Batch 처리
    - 5분마다 예약된 작업이 실행되어 메시지 아카이빙
    - RedisChatMessageReader가 Redis에서 메시지 검색
    - 처리 파이프라인: 읽기 → 처리 → 쓰기

### 메시지 흐름
1. 클라이언트가 WebSocket을 통해 메시지 전송
2. 서버가 메시지를 처리하고 Redis에 저장
3. 웹소켓 클라이언트의 경우, 같은 채팅방에 있는 모든 세션에 메시지가 브로드캐스트 됨
4. 주기적으로 Batch 작업이 메시지를 아카이빙