<img width="1911" alt="Image" src="https://github.com/user-attachments/assets/36c72595-fb50-41e0-a164-9ddeff8ea953" />

1. 테스트 목적
* WebSocket 기반의 채팅 서버가 동시 사용자와 메시지 전송을 어느 정도까지 안정적으로 처리할 수 있는지 검증
* k6로 WebSocket 부하를 발생시키고, Prometheus + Grafana로 메트릭을 수집/시각화
2. 테스트 환경
* k6: v0.42
* Prometheus: v2.40 (Docker Compose로 구동, --web.enable-remote-write-receiver 활성화)
* Grafana: v9.5 (Docker Compose로 구동)
* Spring Boot WebSocket 서버:
    * Actuator + Micrometer 사용 (추가로 CPU/메모리/HTTP 요청 메트릭도 노출 가능)
3. 테스트 시나리오
* k6 스크립트
```javascript
import ws from 'k6/ws';
import { sleep } from 'k6';

export let options = {
  stages: [
    { duration: '10m', target: 10 },  // 10분간 10VU
    { duration: '20m', target: 30 },  // 20분간 30VU
  ],
};

export default function () {
  const url = 'ws://localhost:8080/ws-chat';
  const params = {
    headers: {
      'Authorization': 'Bearer TOKEN',
      'Content-Type': 'application/json',
    },
  };

  ws.connect(url, params, (socket) => {
    socket.on('open', () => {
      // 무한 루프로 메시지 전송
      while (true) {
        socket.send(JSON.stringify({
          type: 'CHAT',
          content: '안녕하세요 - ' + new Date().toISOString(),
          roomId: '12',
        }));
        sleep(1); // 1초 간격
      }
    });
  });
}
```
4. 결과 분석
* 부하: 10~30 VU로 30분간 테스트
* 메시지 전송량: ~2만 건 (누적)
* p99 Conn Time: 평균 0.02~0.03초로 빠른 연결
* 서버: WebSocket 세션 수 증가에도 안정적으로 처리
5. 결론
* 30 VU 기준으로 2만 건 이상의 메시지를 안정적으로 처리
* p99 Conn Time이 0.03초 내외로 유지 → 실시간 채팅 시나리오에 적합