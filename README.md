# anotherstrike

Браузерный сетевой шутер в духе Counter-Strike 1.6. Ничего устанавливать не нужно — открыл ссылку и играешь.

**Попробовать можно прямо здесь: https://ecosmo.space/games/webstrike/**

## Скачать

**Готовую сборку можно скачать в разделе [Releases](../../releases).**

## Быстрый старт

1. Скачайте `release.zip` из Releases и распакуйте.
2. Запустите сервер: `server/start_server.bat` (Windows) или `server/start_server.sh` (Linux).
3. Запустите сайт: `client/start_site.bat`, откройте `http://localhost:8000`.
4. По желанию — боты: `cbot/start_bots.bat`.

Подробное руководство — в `docs/anotherstrike_docs.html`.

## Что внутри

- `server/` — игровой сервер (C, SQLite)
- `client/` — клиент (C → WebAssembly, WebGL2) и веб-часть
- `cbot/` — боты
- `server/mods/` — моды на C с горячей перезагрузкой

## Лицензия

Независимый проект, не связан с Valve.
