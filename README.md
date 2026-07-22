<div align="center">

<img src="assets/icon.png" width="120" alt="Proxima" />

# Proxima

**Универсальный клиент для прокси-протоколов на базе Xray / sing-box.**
*A universal proxy client built on Xray / sing-box.*

iOS · macOS · Apple TV

</div>

---

## О приложении

Proxima — это клиент для подключения к серверам по открытым протоколам. Вы добавляете
конфигурацию **своего** сервера (ссылка, подписка или QR-код), и приложение устанавливает
защищённое соединение. Готовых серверов и трафика приложение не предоставляет — им управляете вы.

Proxima is a client for connecting to servers over open protocols. You add the configuration of
**your own** server (link, subscription or QR code), and the app establishes a secure connection.
The app ships no servers and no traffic of its own — you are in control.

## Возможности / Features

- **Протоколы:** VLESS, VMess, Shadowsocks, Trojan, Hysteria2
- **Импорт конфигураций:** `vless://` / подписка / QR-код / буфер обмена
- **Автовыбор по пингу** — приложение измеряет задержку и подключается к лучшему серверу
- **Сетевые инструменты** — диагностика соединения, проверка хоста и маршрутов
- **Конфигурации хранятся только на устройстве** — ничего не отправляется на сторонние серверы
- Родные версии для **iOS, macOS и Apple TV**

## Приватность / Privacy

Proxima **не собирает** содержимое трафика, историю просмотров, учётные данные или рекламные
идентификаторы. Приложение лишь устанавливает соединение по добавленной вами конфигурации.

Proxima **does not collect** traffic contents, browsing history, credentials, or advertising
identifiers. The app only establishes a connection using the configuration you provide.

## Установка / Download

- **App Store:** _скоро / coming soon_
- **TestFlight:** _скоро / coming soon_

## Технологии / Built with

- [Xray-core](https://github.com/XTLS/Xray-core) · [sing-box](https://github.com/SagerNet/sing-box)
- SwiftUI · NetworkExtension

---

<div align="center">
<sub>© Proxima. Приложение не предоставляет VPN-сервис и не включает серверы — вы подключаетесь к своей собственной конфигурации.</sub>
</div>
