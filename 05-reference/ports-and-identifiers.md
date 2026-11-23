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
| 5060/5061 | UDP/TCP/TLS | SIP | 5061 обычно для SIP over TLS |
| 554 | TCP | RTSP | Управление медиасеансом |
| 1812/1813 | UDP | RADIUS | Authentication / accounting |
| 1935 | TCP | RTMP | Часто ingest live-stream |
| 4500 | UDP | IPsec NAT-T | ESP в UDP при NAT traversal |
| 51820 | UDP | WireGuard | Типичный default, может быть изменён |

## Не путать порт и IP protocol number

ICMPv4 использует IP Protocol 1, IGMP — IP Protocol 2, ESP — IP Protocol 50. Это номера протоколов внутри IP-заголовка, а не TCP/UDP-порты.

## Условные адреса для примеров

Документация использует зарезервированные диапазоны для примеров: IPv4 `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`; IPv6 `2001:db8::/32`. Это не реальные адреса сервисов.
