# RADIUS / 802.1X — Enterprise Wi-Fi Authentication

> Раздел: **Безопасность и контроль доступа** · Слой: **AAA и контроль доступа на сетевой границе**

## Кратко

Организует централизованную аутентификацию, авторизацию и учёт (AAA). В Enterprise Wi-Fi точка доступа выступает authenticator и пересылает EAP-обмен между клиентом и RADIUS-сервером.

## Паспорт протокола

| Параметр | Значение |
|---|---|
| Полное название | Enterprise Wi-Fi Authentication |
| Категория каталога | Безопасность и контроль доступа |
| Уровень / роль | AAA и контроль доступа на сетевой границе |
| Транспорт / инкапсуляция | RADIUS обычно UDP; EAP переносится через 802.1X |
| Порты / идентификаторы | 1812/UDP authentication; 1813/UDP accounting (часто) |

## Как проходит обмен

1. Клиент подключается к SSID и сообщает идентичность
2. Точка доступа отправляет запрос аутентификации на RADIUS
3. EAP-TLS может проверить сертификат сервера и клиента
4. Клиент доказывает владение своим сертификатом/ключом
5. RADIUS возвращает Access-Accept или Reject и параметры доступа
6. Точка доступа использует ключевой материал в 4-way handshake

## Ключевые понятия

- AAA: Authentication / Authorization / Accounting
- 802.1X supplicant / authenticator / authentication server
- EAP и EAP-TLS
- RADIUS Access-Request / Challenge / Accept / Reject
- Dynamic VLAN / policy attributes

## Взаимосвязи

[Wi-Fi WPA2](../03-security/wpa2.md), [WPA3](../03-security/wpa3.md), [TLS/SSL](../03-security/tls.md), [DHCP](../01-core/dhcp.md)

## Ограничения и безопасность

- RADIUS/UDP сам по себе не равен сквозному TLS; защита EAP зависит от выбранного метода.
- Проверка сертификата RADIUS-сервера на клиенте критична для защиты от rogue AP.
- Обеспечьте отказоустойчивость и защиту общего секрета между AP и RADIUS.

## Стандарты и дополнительное чтение

- RFC 2865 — RADIUS: https://www.rfc-editor.org/rfc/rfc2865
- RFC 3748 — EAP: https://www.rfc-editor.org/rfc/rfc3748
- RFC 5216 — EAP-TLS (базовая спецификация): https://www.rfc-editor.org/rfc/rfc5216
- RFC 9190 — EAP-TLS 1.3 (обновляет RFC 5216): https://www.rfc-editor.org/rfc/rfc9190

## Вопросы для самопроверки

1. Какую задачу решает RADIUS / 802.1X и на каком уровне модели сети он работает?
2. Какие другие протоколы должны участвовать до или после него, чтобы пользовательский сценарий завершился?

---

[← К оглавлению базы знаний](../README.md) · [К матрице протоколов](../05-reference/protocol-matrix.md)
