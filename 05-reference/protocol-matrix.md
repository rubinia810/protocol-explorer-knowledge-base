# Сравнительная матрица протоколов

Матрица помогает быстро увидеть различия между протоколами. Порты и транспорт указаны как типичные значения, а не как жёсткое требование всех реализаций.

| Протокол | Группа | Уровень / роль | Транспорт / инкапсуляция | Порты / идентификаторы |
|---|---|---|---|---|
| [TCP](../01-core/tcp.md) | core | Транспортный (L4) | IP (TCP: Protocol / Next Header 6) | Порты источника и назначения; номера портов задаются приложениями |
| [UDP](../01-core/udp.md) | core | Транспортный (L4) | IP (UDP: Protocol / Next Header 17) | Порты источника и назначения; часто DNS 53, NTP 123, QUIC 443 |
| [IP](../01-core/ip.md) | core | Сетевой (L3) | IP поверх канального уровня | IPv4: поле Protocol; IPv6: Next Header; портов нет |
| [BGP](../01-core/bgp.md) | core | Управляющая плоскость маршрутизации между автономными системами | TCP | 179/TCP |
| [IPv6](../01-core/ipv6.md) | core | Сетевой (L3) | IP; ICMPv6 для служебных сообщений | Адреса 128 бит; портов нет |
| [DNS](../01-core/dns.md) | core | Прикладной протокол инфраструктуры имён | Обычно UDP; TCP для отдельных ответов и операций | 53/UDP и 53/TCP |
| [DHCP](../01-core/dhcp.md) | core | Прикладной протокол конфигурации сети | UDP | 67/UDP сервер; 68/UDP клиент |
| [ICMP](../01-core/icmp.md) | core | Сетевой служебный протокол (L3) | Встроен в IP; ICMPv4 Protocol 1, ICMPv6 Next Header 58 | Портов нет |
| [IGMP](../01-core/igmp.md) | core | Сетевой протокол управления multicast-группами IPv4 | IP; не TCP/UDP | IP Protocol 2; портов нет |
| [NTP](../01-core/ntp.md) | core | Прикладной протокол синхронизации времени | UDP | 123/UDP |
| [Ethernet](../01-core/ethernet.md) | core | Канальный (L2) | Ethernet / IEEE 802.3 | MAC-адреса; портов TCP/UDP нет |
| [HTTP](../02-application/http.md) | application | Прикладной (L7) | В HTTP/1.1 и HTTP/2 обычно TCP; HTTP/3 — QUIC/UDP | 80/TCP (обычно); 443/TCP для HTTPS, 443/UDP для HTTP/3 |
| [HTTPS](../02-application/https.md) | application | Прикладной HTTP поверх TLS | Обычно TCP + TLS; HTTP/3 использует QUIC | 443/TCP; 443/UDP для HTTP/3 |
| [WebSocket](../02-application/websocket.md) | application | Прикладной (L7) | TCP; WSS — WebSocket поверх TLS | Обычно 80/TCP или 443/TCP через HTTP(S) |
| [WebRTC](../02-application/webrtc.md) | application | Прикладной API и набор транспортных/медиа-протоколов | UDP предпочтителен; при необходимости TCP/TLS relay | Порты динамические; STUN/TURN зависят от конфигурации |
| [SIP](../02-application/sip.md) | application | Прикладная сигнализация VoIP | UDP, TCP или TLS | 5060 (обычно SIP); 5061 (обычно SIPS/TLS) |
| [RTSP](../02-application/rtsp.md) | application | Прикладное управление медиасеансом | Обычно TCP для control; RTP может идти UDP или TCP interleaved | 554/TCP обычно |
| [RTMP](../02-application/rtmp.md) | application | Прикладной потоковый протокол | TCP | 1935/TCP часто используется по умолчанию |
| [QUIC](../02-application/quic.md) | application | Транспортный протокол поверх UDP; используется HTTP/3 | UDP с интегрированным TLS 1.3 | 443/UDP обычно |
| [PPPoE](../02-application/pppoe.md) | application | Канальный доступ / инкапсуляция PPP в Ethernet | Ethernet + PPP | Discovery EtherType 0x8863; Session 0x8864 |
| [SMTP](../02-application/smtp.md) | application | Прикладной протокол отправки почты | TCP | 25/TCP сервер-сервер; 587/TCP submission; 465/TCP implicit TLS |
| [POP3](../02-application/pop3.md) | application | Прикладной протокол получения почты | TCP | 110/TCP; 995/TCP implicit TLS |
| [IMAP](../02-application/imap.md) | application | Прикладной протокол доступа к почтовому ящику | TCP | 143/TCP; 993/TCP implicit TLS |
| [FTP](../02-application/ftp.md) | application | Прикладной протокол передачи файлов | TCP; отдельные control и data соединения | 21/TCP control; data ports динамические |
| [SMB](../02-application/smb.md) | application | Прикладной протокол доступа к файлам и ресурсам | TCP | 445/TCP |
| [SSH](../02-application/ssh.md) | application | Прикладной защищённый удалённый доступ | TCP | 22/TCP |
| [HTTP Proxy](../02-application/http-proxy.md) | application | Прикладной посредник / архитектурный шаблон | Обычно TCP; HTTPS через CONNECT туннель | 8080/TCP часто встречается, но порт настраиваемый |
| [SOCKS5](../02-application/socks5.md) | application | Прокси-протокол между приложением и транспортом | Обычно TCP; поддерживает UDP ASSOCIATE | 1080/TCP часто используется |
| [Reverse Proxy](../02-application/reverse-proxy.md) | application | Архитектурный шаблон на границе сервиса | HTTP(S), TCP или иной upstream transport | Публично часто 80/443; backend-порты определяются архитектурой |
| [Modbus](../02-application/modbus.md) | application | Прикладной протокол промышленной автоматизации | TCP | 502/TCP |
| [DNS over HTTPS (DoH)](../03-security/doh.md) | security | Прикладной DNS внутри HTTPS | HTTPS поверх TCP/TLS; возможно HTTP/3 | Обычно 443/TCP или 443/UDP для HTTP/3 |
| [DNSSEC](../03-security/dnssec.md) | security | Расширения DNS для целостности и подлинности | DNS поверх UDP/TCP | 53/UDP и 53/TCP; отдельного порта нет |
| [Wi-Fi WPA2](../03-security/wpa2.md) | security | Канальный доступ и защита Wi-Fi (L2) | IEEE 802.11; криптографическая защита кадров | 2.4/5 GHz; сетевых портов TCP/UDP нет |
| [WPA3](../03-security/wpa3.md) | security | Канальный доступ и защита Wi-Fi (L2) | IEEE 802.11; SAE для Personal, 802.1X для Enterprise | Порты TCP/UDP не применяются |
| [RADIUS / 802.1X](../03-security/radius.md) | security | AAA и контроль доступа на сетевой границе | RADIUS обычно UDP; EAP переносится через 802.1X | 1812/UDP authentication; 1813/UDP accounting (часто) |
| [Captive Portal](../03-security/captive-portal.md) | security | Контроль доступа до предоставления интернет-доступа | Обычно DHCP + перехват HTTP-проверки; страница входа — HTTP или HTTPS | Порты зависят от портала; часто HTTP/HTTPS |
| [TLS/SSL](../03-security/tls.md) | security | Криптографический протокол защиты канала | Поверх TCP; QUIC использует TLS 1.3 handshake | Порт определяется приложением: 443 HTTPS, 993 IMAPS и т. п. |
| [WireGuard](../03-security/wireguard.md) | security | VPN-туннель поверх IP | UDP | 51820/UDP часто используется по умолчанию, но порт настраиваемый |
| [IPsec / IKEv2](../03-security/ipsec.md) | security | Сетевой уровень (L3), VPN и защита IP-пакетов | IKE использует UDP; ESP — IP protocol 50; NAT-T инкапсулирует ESP в UDP | 500/UDP IKE; 4500/UDP NAT-T |

## Как читать матрицу

- Если указано «портов нет», протокол может быть инкапсулирован в IP напрямую или работать на другом уровне.
- Один сервис может использовать несколько портов в разных режимах (например, SMTP submission и межсерверный SMTP).
- Для VPN и прокси порт зависит от конфигурации.
- Категории Core/Application/Security повторяют группировку исходного каталога, а не являются уровнями OSI.
