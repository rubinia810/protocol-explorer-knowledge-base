# Реальное время: сигнализация и медиаданные

## Разделение control plane и media plane

- [SIP](../02-application/sip.md) помогает найти абонента и согласовать сеанс.
- [SDP](https://www.rfc-editor.org/rfc/rfc8866) описывает параметры медиа.
- [RTP](https://www.rfc-editor.org/rfc/rfc3550) переносит аудио/видео; RTCP передаёт статистику и контроль.
- [RTSP](../02-application/rtsp.md) управляет воспроизведением потока.
- [RTMP](../02-application/rtmp.md) часто используется для ingest live-видео.
- [WebRTC](../02-application/webrtc.md) сочетает ICE, DTLS-SRTP и API браузера для real-time связи.

## SIP: сигнализация через proxy

Упрощённый путь сигнализации из демонстрации (регистрация и промежуточные ответы опущены):

```mermaid
sequenceDiagram
  participant A as Телефон Alice
  participant S as SIP proxy
  participant B as Телефон Bob
  A->>S: INVITE с SDP
  S->>B: INVITE с SDP
  B-->>S: 200 OK с SDP
  S-->>A: 200 OK с SDP
  A->>S: ACK
  S->>B: ACK
  Note over A,B: В демонстрации RTP передаётся через медиаретранслятор сервера
  B->>S: BYE
  S->>A: BYE
  A-->>S: 200 OK
  S-->>B: 200 OK
```

SIP и RTP — разные потоки. Совмещение proxy и медиаретранслятора на сервере — свойство показанной системы, а не требование SIP; в других системах медиа может идти напрямую.

## WebRTC: сигнализация приложения и прямой медиапуть

```mermaid
sequenceDiagram
  participant A as Браузер A
  participant S as Сервер сигнализации приложения
  participant B as Браузер B
  A->>S: SDP offer через WebSocket в TLS
  S->>B: SDP offer
  B->>S: SDP answer
  S->>A: SDP answer
  A->>B: ICE-проверка STUN
  B-->>A: Ответ STUN
  Note over A,B: Проверки в обоих направлениях. Выбрана рабочая пара
  B->>A: DTLS handshake
  A-->>B: DTLS handshake
  A->>B: SRTP медиа
  B->>A: SRTP медиа
```

Это отдельный сценарий WebRTC: SIP ACK и BYE здесь не используются. Получение кандидатов через STUN-сервер и часть служебных сообщений опущены. При невозможности прямого пути возможен TURN relay; групповые звонки могут использовать SFU. DTLS согласует ключи SRTP; медиапакеты не являются сообщениями SIP.
