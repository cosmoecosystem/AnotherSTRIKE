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

---

# anotherstrike

A browser-based multiplayer shooter in the spirit of Counter-Strike 1.6. Nothing to install — open the link and play.

**Try it right here: https://ecosmo.space/games/webstrike/**

## Download

**The ready-to-run build is available in [Releases](../../releases).**

## Quick start

1. Download `release.zip` from Releases and unpack it.
2. Start the server: `server/start_server.bat` (Windows) or `server/start_server.sh` (Linux).
3. Start the site: `client/start_site.bat`, then open `http://localhost:8000`.
4. Optional — bots: `cbot/start_bots.bat`.

Full guide — in `docs/anotherstrike_docs.html`.

## What's inside

- `server/` — game server (C, SQLite)
- `client/` — client (C → WebAssembly, WebGL2) and web layer
- `cbot/` — bots
- `server/mods/` — C mods with hot reload

## License

Independent project, not affiliated with Valve.
