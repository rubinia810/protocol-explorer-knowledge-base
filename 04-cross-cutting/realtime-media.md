# Реальное время: сигнализация и медиаданные

## Разделение control plane и media plane

- [SIP](../02-application/sip.md) помогает найти абонента и согласовать сеанс.
- [SDP](https://www.rfc-editor.org/rfc/rfc8866) описывает параметры медиа.
- [RTP](https://www.rfc-editor.org/rfc/rfc3550) переносит аудио/видео; RTCP передаёт статистику и контроль.
- [RTSP](../02-application/rtsp.md) управляет воспроизведением потока.
- [RTMP](../02-application/rtmp.md) часто используется для ingest live-видео.
- [WebRTC](../02-application/webrtc.md) сочетает ICE, DTLS-SRTP и API браузера для real-time связи.

## Упрощённая схема вызова

```mermaid
sequenceDiagram
  participant A as Браузер/телефон A
  participant S as Signaling / SIP server
  participant B as Браузер/телефон B
  A->>S: INVITE / SDP offer
  S->>B: INVITE / SDP offer
  B-->>S: 200 OK / SDP answer
  S-->>A: 200 OK / SDP answer
  A->>B: ACK / ICE connectivity checks
  A<<->>B: RTP или DTLS-SRTP media
  A->>S: BYE
  S->>B: BYE
```

Схема концептуальная: реальные последовательности и серверная логика зависят от SIP/WebRTC-реализации.
