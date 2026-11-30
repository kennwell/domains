# Changelog

Все значимые изменения в репозитории фиксируются в этом файле.

## 2026-11-30

### Добавлено
- Добавлен файл `app-ru-direct.yaml` со списком русских десктопных приложений для macOS и Windows (`behavior: classical`, `format: yaml`, `PROCESS-NAME` — Яндекс Диск/Телемост/Музыка, Облако Mail.ru, VK/VK Teams/MAX, Контур.Толк, RuDesktop, СалютДжаз, КриптоПро, 1С, СБИС, МойОфис, Р7-Офис, 2ГИС, маркетплейсы/доставки и др.; браузеры намеренно исключены).
- Добавлен файл `app-direct.yaml` со списком приложений маршрутизации, прокси, VPN и туннелирования для macOS и Windows (`mihomo`, `Clash Verge`, `Koala Clash`, `FlClash`, `Clash Mi`, `Stash`, `Surge`, `Happ`, `INCY`, `Hiddify`, `Karing`, `AmneziaVPN`, `AmneziaWG`, `v2rayN`, `Throne`/`NekoRay`, `sing-box`/`SFM`, `xray`, `v2ray`, `hysteria`, `WireGuard`, `OpenVPN`, `Cloudflare WARP`, `Tailscale`, `ZeroTier`, `NetBird`, корпоративные VPN, средства обхода DPI и др.).
- Добавлен workflow `Update RU Android App List`. Каждые 8 часов он проверяет SHA-256 исходного списка Android-приложений и при изменении обновляет `app-ru-android.yaml`, исключая Яндекс Браузер и Яндекс Браузер Лайт.

## 2026-11-23

### Добавлено
- Добавлен файл `whitelist-exceptions.lst` со списком исключений (IP-чекеры), которые не должны попадать в `ru-mobile-whitelist.lst`.

### Изменено
- В `.github/workflows/merge.yml` добавлена фильтрация `ru-mobile-whitelist.lst` по `whitelist-exceptions.lst` (исключаются сами домены и их поддомены); хеш `Source-SHA256` теперь учитывает изменения как исходного списка, так и `whitelist-exceptions.lst`.

## 2026-11-22

### Добавлено
- В workflow `.github/workflows/merge.yml` добавлен шаг загрузки и конвертации белого списка мобильного интернета РФ из [ancored/ru-mobile-whitelist](https://github.com/ancored/ru-mobile-whitelist) (`ru-mobile-whitelist-sni.txt`) в `ru-mobile-whitelist.lst` с префиксом `+.` и проверкой изменений по `SHA-256`.
- Сгенерирован `ru-mobile-whitelist.lst` (1 394 домена).
- Созданы `readme.md` и `changelog.md`.

### Изменено
- Во всех доменных файлах `rule-*.lst` (`rule-direct.lst`, `rule-to-nl.lst`, `rule-to-proxy.lst`, `rule-to-us.lst`) префикс `.` заменён на `+.` для одинакового матчинга корня и поддоменов в Stash и mihomo.
