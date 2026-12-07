# Порты и сетевые идентификаторы

## Часто встречающиеся TCP/UDP-порты

| Порт | Транспорт | Протокол / назначение | Примечание |
|---:|---|---|---|
| 20/21 | TCP | FTP data/control | Режим передачи данных зависит от active/passive |
| 22 | TCP | SSH | Удалённый доступ и туннели |
| 25 | TCP | SMTP relay | Межсерверная доставка почты |
| 53 | UDP/TCP | DNS | UDP обычно для запросов; TCP также необходим |
| 67/68 | UDP | DHCPv4 | Server/client |
| 80 | TCP | HTTP | Обычный веб; может перенаправлять на HTTPS |
| 110 | TCP | POP3 | Незашифрованный порт; избегать в недоверенных сетях |
| 123 | UDP | NTP | Синхронизация времени |
| 143 | TCP | IMAP | Для защищённого IMAP обычно 993 |
| 179 | TCP | BGP | Междоменная маршрутизация |
| 443 | TCP | HTTPS / HTTP/2 | TLS поверх TCP |
| 443 | UDP | QUIC / HTTP/3 | QUIC поверх UDP |
| 445 | TCP | SMB | Не публиковать в интернет |
| 465 | TCP | SMTP submission over implicit TLS | Клиентская отправка |
| 500 | UDP | IKE/IPsec | Начало IKE |
| 502 | TCP | Modbus TCP | OT/industrial control |
| 554 | TCP | RTSP | Управление медиасеансом |
| 587 | TCP | SMTP submission | Обычно переход на TLS через STARTTLS |
| 993 | TCP | IMAP | Implicit TLS |
| 995 | TCP | POP3 | Implicit TLS |
| 1080 | TCP | SOCKS5 | Типичный порт, настраивается |
| 1812/1813 | UDP | RADIUS | Authentication / accounting |
| 1935 | TCP | RTMP | Часто ingest live-stream |
| 3128/8080 | TCP | HTTP forward proxy | Типичные порты, настраиваются |
| 4500 | UDP | IPsec NAT-T | ESP в UDP при NAT traversal |
| 5060 | UDP/TCP | SIP | Обычная сигнализация |
| 5061 | TCP | SIP поверх TLS | TLS — защита над TCP, а не отдельный транспорт |
| 51820 | UDP | WireGuard | Типичный default, может быть изменён |

Для режимов защищённой почты см. [RFC 8314](https://www.rfc-editor.org/rfc/rfc8314), для SIP — [RFC 3261](https://www.rfc-editor.org/rfc/rfc3261), для SOCKS5 — [RFC 1928](https://www.rfc-editor.org/rfc/rfc1928). Порты proxy настраиваются; 3128/8080 не являются обязательным свойством протокола. На 110/143 также возможен переход на TLS (STLS/STARTTLS); номер порта сам по себе не доказывает наличие шифрования.

## Не путать порт и IP protocol number

ICMPv4 использует IP Protocol 1, IGMP — IP Protocol 2, ESP — IP Protocol 50. Это номера протоколов внутри IP-заголовка, а не TCP/UDP-порты.

## Условные адреса для примеров

Документация использует зарезервированные диапазоны для примеров: IPv4 `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`; IPv6 `2001:db8::/32`. Это не реальные адреса сервисов.
