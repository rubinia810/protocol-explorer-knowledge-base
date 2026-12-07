# Карта понятий и взаимосвязей

## Главная идея

Сетевой обмен — это цепочка взаимозависимых решений. Приложение формирует данные; DNS помогает найти адрес; транспорт задаёт способ доставки; IP выбирает маршрут; Ethernet/Wi-Fi доставляет кадр по локальному сегменту; механизмы безопасности защищают отдельные участки пути.

```mermaid
flowchart TD
  APP[Приложение: HTTP, SMTP, SMB, SIP] --> NAME[DNS: имя → адрес]
  NAME --> ROUTE[IP / IPv6: адресация и маршрутизация]
  ROUTE --> LINK[Ethernet / Wi-Fi: кадры и локальная доставка]
  APP --> TRANS[TCP / UDP / QUIC: транспорт]
  TRANS --> ROUTE
  SEC[TLS / DNSSEC / DoH / WPA / VPN] -. защищает или проверяет .-> APP
  SEC -. защищает или проверяет .-> NAME
  SEC -. защищает или проверяет .-> TRANS
  CTRL[DHCP / ICMP / NTP / IGMP / BGP] -. конфигурация, диагностика, маршруты .-> ROUTE
```

## Четыре группы связей

### 1. Зависимости пользовательского веб-запроса

- [HTTP](../02-application/http.md) использует адрес сервера, который обычно получают через [DNS](../01-core/dns.md).
- В HTTP/1.1 и HTTP/2 типичный транспорт — [TCP](../01-core/tcp.md); защищённый вариант добавляет [TLS](../03-security/tls.md) и называется [HTTPS](../02-application/https.md).
- [HTTP/3](../02-application/quic.md) переносит HTTP поверх [QUIC](../02-application/quic.md), работающего на [UDP](../01-core/udp.md) поверх [IP](../01-core/ip.md).
- [DoH](../03-security/doh.md) защищает канал DNS-запроса до резолвера; [DNSSEC](../03-security/dnssec.md) проверяет подлинность DNS-ответов. Это разные свойства.

### 2. Доставка по сети

- [Ethernet](../01-core/ethernet.md) доставляет кадр в пределах локального сегмента.
- [IP](../01-core/ip.md) маршрутизирует пакет между сетями; [IPv6](../01-core/ipv6.md) — современная версия с 128-битными адресами.
- [TCP](../01-core/tcp.md) обеспечивает упорядоченный поток; [UDP](../01-core/udp.md) — простые датаграммы; [QUIC](../02-application/quic.md) добавляет надёжные потоки поверх UDP.
- [BGP](../01-core/bgp.md) обменивается маршрутами между автономными системами.

### 3. Конфигурация и наблюдаемость

- [DHCP](../01-core/dhcp.md) выдаёт сетевые параметры.
- [ICMP](../01-core/icmp.md) помогает диагностировать путь и ошибки доставки.
- [NTP](../01-core/ntp.md) синхронизирует время.
- [IGMP](../01-core/igmp.md) сообщает о подписках на IPv4 multicast-группы.

### 4. Прикладные сценарии и защита

- Почта: [SMTP](../02-application/smtp.md) отправляет, [IMAP](../02-application/imap.md) и [POP3](../02-application/pop3.md) получают.
- Реальное время: [SIP](../02-application/sip.md) сигнализирует вызов; [RTP](https://www.rfc-editor.org/rfc/rfc3550) переносит медиа; [WebRTC](../02-application/webrtc.md) соединяет браузеры.
- Доступ к ресурсам: [FTP](../02-application/ftp.md), [SMB](../02-application/smb.md), [SSH](../02-application/ssh.md).
- Защита Wi-Fi: [WPA2](../03-security/wpa2.md), [WPA3](../03-security/wpa3.md), корпоративная аутентификация через [RADIUS/802.1X](../03-security/radius.md).
- VPN: [WireGuard](../03-security/wireguard.md) и [IPsec](../03-security/ipsec.md).

## Быстрые различия, которые важно запомнить

| Пара | В чём разница |
|---|---|
| DNSSEC vs DoH | DNSSEC проверяет подлинность данных; DoH шифрует канал до резолвера. |
| TCP vs UDP | TCP — упорядоченный поток с подтверждениями; UDP — независимые датаграммы без гарантий доставки. |
| HTTP proxy vs reverse proxy | Forward proxy представляет клиента; reverse proxy представляет сервер/сервис. |
| SIP vs RTP | SIP управляет сеансом; RTP переносит медиа. |
| SMTP vs IMAP/POP3 | SMTP отправляет; IMAP/POP3 читают почту. |
| WPA2 vs RADIUS | WPA2 защищает Wi-Fi-канал; RADIUS/802.1X централизует корпоративную аутентификацию. |
