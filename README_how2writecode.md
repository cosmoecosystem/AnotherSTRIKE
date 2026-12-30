# Как писать моды для сервера

Мод — это C-файл (или несколько), который **подключается к игре через хуки** и меняет правила, не трогая основной код.
Каждый мод собирается в свою библиотеку `mods/<имя>/<имя>.so`, сервер загружает её сам и **перезагружает на лету** при пересборке.

- [1. Быстрый старт](#1-быстрый-старт)
- [2. Минимальный мод](#2-минимальный-мод)
- [3. Хуки](#3-хуки)
- [4. Что мод может вызывать](#4-что-мод-может-вызывать)
- [5. Настройки мода (mods.ini)](#5-настройки-мода-modsini)
- [6. Горячая перезагрузка: правила](#6-горячая-перезагрузка-правила)
- [7. Несколько модов одновременно](#7-несколько-модов-одновременно)
- [8. Примеры](#8-примеры)
- [9. Ограничения и подводные камни](#9-ограничения-и-подводные-камни)
- [10. Сборка внутрь сервера](#10-сборка-внутрь-сервера)

---

## 1. Быстрый старт

```
server/
  mods.ini                 <- список модов и их настройки
  mods/
    deathmatch/            <- одна папка = один мод
      deathmatch.c         <- имя файла любое, в .so попадают ВСЕ *.c из папки
      deathmatch.so        <- появляется после make mods
```

1. Создай папку `mods/mymod/` и положи туда `mymod.c`.
2. Добавь в `mods.ini`:
   ```ini
   [mymod]
   enabled = 1
   ```
   Имя секции = имя папки = имя `.so`.
3. Собери: `make mods` (собирает все моды; сам сервер для этого пересобирать не нужно).
4. Запусти сервер: `./anotherstrike -map de_dust2`. Если он уже запущен, ничего перезапускать не надо: за секунду он заметит новый `.so` и `mods.ini` и подгрузит мод.

В логе сервера увидишь:
```
mods: [mymod] loaded mods/mymod/mymod.so (1 mod)
game: mods: mymod
```

Другие способы:
| Действие | Как |
|---|---|
| Выключить мод, не удаляя секцию | `enabled = 0` в `mods.ini` |
| Перечитать всё принудительно | `kill -USR1 <pid сервера>` |
| Другой `mods.ini` | `./anotherstrike -mods путь/к/файлу.ini` |
| Другое расположение `.so` | `file = путь/к/мод.so` в секции |

---

## 2. Минимальный мод

```c
#include "mod.h"

static GameMod mymod;

static void my_killed(int victim, int killer) {
	eng_log("mymod: %s died", players[victim].name);
}

static GameMod mymod = { .name = "mymod", .PlayerKilled = my_killed };
MOD_REGISTER(mymod)          // обязательно: без этого загрузчик скажет "registers no mod"
```

Что здесь важно:
- `#include "mod.h"` подтягивает всё: `game.h`, `proto.h`, `em_math.h`, структуры `Player`, функции `eng_*` и `game_*`. Стандартные заголовки (`stdio.h`, `string.h`, `math.h`) подключай сам.
- Заполняешь структуру `GameMod`: имя и **только те хуки, которые нужны**. Остальные оставляй пустыми (`NULL`), они не вызываются.
- `MOD_REGISTER(структура)` в конце файла. В одном файле можно зарегистрировать несколько модов (до 8 на одну `.so`).
- `.name` — имя для лога. Оно **не обязано** совпадать с именем папки/секции в `mods.ini`.

---

## 3. Хуки

Все хуки необязательные. В структуре `GameMod` (файл `mod.h`):

| Хук | Когда вызывается | Возврат |
|---|---|---|
| `Load()` | Мод попал в цепочку: старт сервера или горячая перезагрузка. Здесь читай настройки. | — |
| `Unload()` | Мод уходит: перезагрузка, удалён/выключен в `mods.ini`, остановка сервера. Освободи всё, что выделил. | — |
| `MapStart()` | Карта загружена, можно принимать игроков. **Вызывается и после горячей перезагрузки**, поэтому может прийти больше одного раза за карту. | — |
| `MapEnd()` | Вышло время карты (`gv_gametime`). Счёт сбрасывается сразу после хука. | — |
| `RoundStart()` | Раунд начался, все уже респавнены. | — |
| `RoundEnd(winner)` | Раунд закончен. `winner`: `TEAM_T`, `TEAM_CT` или `0` (ничья). | — |
| `PlayerJoin(slot)` | Игрок зашёл на сервер (команды ещё нет: `TEAM_UNASSIGNED`). | — |
| `PlayerLeave(slot)` | Игрок уходит. Данные `players[slot]` ещё на месте. | — |
| `PlayerSpawn(slot)` | В `game_respawn()`: после стандартных hp/броня и выбора точки спавна. Тут можно менять `health`, `armor`, `pos`, `yaw`. | — |
| `PlayerKilled(victim, killer)` | Игрок убит. `killer == -1` — мир (падение, `kill`). Фраги и смерти уже посчитаны. | — |
| `TeamChange(slot, &team)` | Игрок хочет сменить команду. | `0` — запретить; можно изменить `*team` |
| `TakeDamage(victim, attacker, &damage)` | Перед нанесением урона (дружественный огонь уже отфильтрован). `attacker == -1` — мир. | `0` — отменить; можно изменить `*damage` |
| `TeamKnife(attacker, victim)` | Нож ищет цель: можно ли задеть союзника. Урон союзнику не наносится. | `1` — можно |
| `TeamKnifeHit(attacker, victim, stab)` | Нож попал в разрешённого союзника. | — |
| `MenuSelect(slot, key)` | Игрок нажал клавишу в меню из `eng_menu()`. `key` 1..10 (10 = клавиша 0). Хук получает **только мод, который показал это меню**, а не вся цепочка. | — |
| `RoundThink()` | **Каждый тик.** | `1` — «правила раунда мои», стандартные пропускаются |
| `Tick()` | Каждый тик, до правил раунда. Обычное уведомление: в отличие от `RoundThink` **не** забирает правила раунда себе. Для таймеров (голосования, объявления). | — |

### Порядок и детали

- **Уведомления** (`void`-хуки) получают **все** моды цепочки, по порядку `mods.ini`.
- **`TeamChange` и `TakeDamage`**: цепочка останавливается на первом моде, вернувшем `0`. Изменения `*team` / `*damage` видят следующие моды.
- **`PlayerSpawn` и оружие.** Хук вызывается *до* того, как игре сбрасывает патроны (`clip`, `reserve`) и режимы оружия. Здоровье и броню менять тут можно, а выдачу оружия и патронов — нет: стандартный код перезапишет их сразу после хука.
- **`RoundStart` / `RoundEnd`** вызывает стандартная логика раундов. Если мод забрал правила через `RoundThink`, эти хуки сами не сработают. Мод может вызвать `game_round_start()` и `game_round_end(winner)` сам.
- **`RoundThink` и возврат `1`.** Если хотя бы один мод вернул `1`, стандартная проверка «все умерли / время вышло» пропускается. Подробности — в [разделе 9](#9-ограничения-и-подводные-камни).

---

## 4. Что мод может вызывать

Всё объявлено в `game.h`; мод видит эти функции и переменные напрямую.

### Действия над игроками
```c
void game_respawn(int slot);                       // возродить (нужна команда T или CT)
void game_damage(int victim, int attacker, int dmg);   // нанести урон (проходит через TakeDamage)
void game_kill(int victim, int killer);            // убить сразу, killer = -1 — мир
void game_round_start(void);
void game_round_end(int winner);

// Смена карты (мод mapvote использует это)
int  game_change_map(const char *name);   // 1 = принято: в начале следующего тика грузится maps/<name>.bsp, все клиенты перезагружают страницу и заходят снова; 0 = такой карты нет
int  game_map_exists(const char *name);   // 1 = файл maps/<name>.bsp есть
int  game_map_time_left(void);            // секунд до конца времени карты (gv_gametime), -1 = без ограничения
extern char sv_map_name[64];              // имя текущей карты
```
Прямое присваивание полей тоже работает (`players[slot].health = 5000;`). После смены имени/команды/состояния «жив» вызови `eng_pinfo(slot)`, чтобы клиенты узнали.

### Вывод игрокам
```c
void eng_chat(int to_slot, int from_slot, const char *text);   // to_slot = -1 всем; from_slot = -1 от сервера
void eng_chat_team(int team, const char *text);

HudParams p = hud_params();                          // настройки по умолчанию (как set_hudmessage в AMX Mod X)
p.y = 0.2f; p.hold = 4.0f;                           // позиция, длительность, цвет (r1,g1,b1,a1) и т.д. см. HudParams в game.h
eng_hudtext(slot /* -1 = всем */, HUD_MSG, &p, "text");
eng_hudtext_team(TEAM_T, HUD_DHUD, &p, "text");
eng_hud_clear(slot, HUD_MSG, -1);

eng_menu(slot, keys, seconds, "1. Yes\n2. No");      // keys: бит0 = клавиша 1 ...; ответ придёт в MenuSelect
eng_menu_team(team, keys, seconds, text);
eng_menu_close(slot);

eng_killfeed(killer, victim, "d_ak47", headshot);    // строка в килфиде
eng_kick(slot, "reason");
eng_log("format %d", x);                             // в лог сервера
```
Цвет в HUD-тексте: `HUD_CLR("FF0000") "красный" HUD_RESET " обычный"`, иконка оружия: `HUD_ICON("d_ak47")`.
`game_team_color(team)` вернёт цвет команды в виде `"RRGGBB"`.

### Данные
```c
extern Player players[MAX_PLAYERS];   // индексируется слотом
extern int sv_maxplayers;             // перебирай слоты от 0 до sv_maxplayers-1
double eng_time(void);                // секунды, для таймеров
extern int game_score[3];             // game_score[TEAM_T], game_score[TEAM_CT]
extern float gv_gravity, gv_nofalldamage, gv_gametime, gv_roundtime, gv_friendlyfire,
             gv_spawnhealth, gv_spawnarmor, gv_respawndelay;   // переменные игры, можно менять
```
Основные поля `Player`:

| Поле | Смысл |
|---|---|
| `connected`, `in_game` | `in_game` = игрок уже на сервере; **проверяй его в циклах по слотам** |
| `name` | ник |
| `team` | `TEAM_UNASSIGNED / TEAM_T / TEAM_CT / TEAM_SPEC` |
| `alive`, `health`, `max_health`, `armor` | состояние |
| `frags`, `deaths`, `money` | статистика |
| `pos`, `vel`, `yaw`, `pitch` | положение (метры, ось Y вверх) |
| `weapon`, `clip[]`, `reserve[]` | оружие (индексы `WPN_*` из `weapons/weapon.h`) |
| `respawn_at` | время (по `eng_time()`) автоматического возрождения, `0` = не ждёт |

Слот, которого нет (`in_game == 0`), трогать нельзя.

---

## 5. Настройки мода (mods.ini)

```ini
; комментарий. Внутри строки комментарий — " ;" (с пробелом перед ;)
[deathmatch]
enabled = 1          ; 0 = выключен
file = mods/deathmatch/deathmatch.so    ; необязательно, по умолчанию mods/<имя>/<имя>.so
respawn_delay = 3    ; всё остальное — настройки мода
```

Читаются так (в `Load()`, к этому моменту значения окончательные):
```c
const char *s = mod_cfg(&mymod, "title", "default");   // строка
int   n = mod_cfg_int(&mymod, "respawn_delay", 3);     // целое
float f = mod_cfg_float(&mymod, "damage_mul", 2.0f);   // дробное
```
Если ключа нет или значение не число, вернётся значение по умолчанию. Ключ до 31 символа, значение до 127, настроек не больше 32 на мод.
Изменил настройку в `mods.ini` → сервер **перезагрузит этот мод** (`Unload` → `Load`) и значения подхватятся.

---

## 6. Горячая перезагрузка: правила

Сервер раз в секунду смотрит на `mods.ini` и на каждый `.so`. Изменение считается настоящим, только если файл выглядит одинаково на двух проверках подряд, так что недописанный компилятором файл не подхватится.

Что происходит при перезагрузке мода:
1. Сервер копирует `.so` в `mods/.cache` и открывает **новую** копию.
2. Если открылась — у старой версии вызывается `Unload()`, она закрывается, у новой вызывается `Load()`, а затем `MapStart()` (если карта уже запущена).
3. Если новая сборка битая или с другой версией API — в логе ошибка и **продолжает работать старая версия**.

Из этого следует:

- **Все `static`-переменные мода обнуляются при перезагрузке.** Таймеры, счётчики, «кто сейчас зомби» пропадут. Если состояние должно пережить перезагрузку, храни его в полях `players[...]` или пересчитывай в `MapStart()`.
- `Load()` и `MapStart()` могут вызваться, когда игроки уже играют. Не предполагай «пустой сервер».
- В `Unload()` освободи память (`free`), которую выделил мод. После него код библиотеки выгружается, и никакие указатели на её функции не должны остаться снаружи.
- Хочешь перезагрузить всё немедленно, например после смены `.ini` с ошибкой: `kill -USR1 <pid>`.

---

## 7. Несколько модов одновременно

Моды из `mods.ini` образуют цепочку в порядке секций. Каждый видит события, каждый может отменить `TakeDamage` / `TeamChange`.

```ini
[deathmatch]
[hardcore]
```
Здесь `hardcore` умножает урон, а `deathmatch` управляет респавном. Моды не знают друг о друге и не могут вызывать функции друг друга; общаются они только через игровые данные (`players[]`, `gv_*`).

Два мода, которые оба забирают `RoundThink` (например, два режима), вместе работать не будут: оба решат, что правила их. Включай один режим за раз.

---

## 8. Примеры

### Пример 1. `hardcore`: изменение урона и здоровья
Использует `Load`, `TakeDamage`, `PlayerSpawn` и настройки.

```c
// Мод "hardcore": весь урон умножается, здоровье при спавне уменьшено.
// mods.ini:  [hardcore]
//            damage_mul = 2
//            spawn_hp = 50
#include "mod.h"

static GameMod hc;                       // объявляем заранее: нужен адрес для mod_cfg
static float damage_mul = 2;
static int   spawn_hp = 50;

static void hc_load(void) {              // настройки читаем в Load()
	damage_mul = mod_cfg_float(&hc, "damage_mul", 2);
	spawn_hp   = mod_cfg_int(&hc, "spawn_hp", 50);
}

static int hc_damage(int victim, int attacker, int *damage) {
	(void)victim; (void)attacker;
	*damage = (int)(*damage * damage_mul);   // можно менять урон...
	return 1;                                // ...1 = пропустить дальше, 0 = отменить удар
}

static void hc_spawn(int slot) {         // вызывается ПОСЛЕ стандартных hp/armor
	players[slot].max_health = players[slot].health = spawn_hp;
	eng_chat(slot, -1, "Hardcore: HP reduced, damage multiplied");   // только этому игроку, от имени сервера
}

static GameMod hc = { .name = "hardcore", .Load = hc_load, .TakeDamage = hc_damage, .PlayerSpawn = hc_spawn };
MOD_REGISTER(hc)
```

### Пример 2. `greeter`: меню и HUD-сообщение
Использует `PlayerJoin`, `MenuSelect`, `eng_menu`, `eng_hudtext`.

```c
// Мод "greeter": при входе показывает меню; выбор пункта 1 выводит HUD-сообщение всем.
#include "mod.h"
#include <stdio.h>                  // snprintf (mod.h его не подключает)

static GameMod gr;

static void gr_join(int slot) {
	// keys: бит0 = клавиша 1, бит1 = клавиша 2 ...; seconds = 0 - без таймаута
	eng_menu(slot, (1 << 0) | (1 << 1), 0, "Welcome!\n1. Say hello\n2. Close");
}

static void gr_menu(int slot, int key) {
	if (key != 1) return;
	HudParams p = hud_params();              // значения по умолчанию, как в AMX Mod X
	p.y = 0.2f; p.hold = 4.0f;               // выше центра, показывать 4 секунды
	char text[96];
	snprintf(text, sizeof text, "%s says hello!", players[slot].name);
	eng_hudtext(-1, HUD_MSG, &p, text);      // -1 = всем
}

static GameMod gr = { .name = "greeter", .PlayerJoin = gr_join, .MenuSelect = gr_menu };
MOD_REGISTER(gr)
```

### Пример 3. `deathmatch`: свои правила раунда
Лежит в `mods/deathmatch/deathmatch.c`. Показывает `RoundThink` (мод забирает правила) и `PlayerKilled`.

```c
// Example mod: deathmatch. Dead players come back after N seconds, there are no rounds.
// Settings (mods.ini, section [deathmatch]):   respawn_delay = 3   (seconds)
#include "mod.h"

static GameMod dm;
static float respawn_delay = 3;

static void dm_load(void) {
	respawn_delay = mod_cfg_float(&dm, "respawn_delay", 3);
	eng_log("deathmatch: respawn after %.1f s", respawn_delay);
}

static void dm_killed(int victim, int killer) {
	(void)killer;
	players[victim].respawn_at = eng_time() + respawn_delay;     // game_kill() already set a default; this mod overrides it
}

// Owns the round rules: nobody waits for a round, everyone with a team is simply respawned after the delay.
static int dm_think(void) {
	double now = eng_time();
	for (int i = 0; i < sv_maxplayers; i++) {
		Player *p = &players[i];
		if (p->in_game && (p->team == TEAM_T || p->team == TEAM_CT) && !p->alive && p->respawn_at > 0 && now >= p->respawn_at) game_respawn(i);
	}
	return 1;
}

static GameMod dm = { .name = "deathmatch", .Load = dm_load, .PlayerKilled = dm_killed, .RoundThink = dm_think };
MOD_REGISTER(dm)
```

---

## 9. Ограничения и подводные камни

- **`RoundThink` включает «режим мода» одним своим наличием.** Даже если хук всегда возвращает `0`, сам факт `.RoundThink = ...` означает для игры «правила у мода»: пропадает таймер раунда на HUD, а игрок, вошедший в команду посреди раунда, возрождается сразу, не дожидаясь следующего. Поэтому `RoundThink` задавай только в модах, которые действительно ведут правила сами (дезматч, зомби). Отдельного хука «каждый тик» без этих эффектов пока нет.
- **Дружественный огонь.** Стандартный код отсекает урон по своей команде *до* `TakeDamage`, если `gv_friendlyfire = 0`. Мод не может разрешить такой урон из `TakeDamage`. Для режима «все против всех» включай `gv_friendlyfire = 1` (в `server.ini` или `-set gv_friendlyfire=1`), либо разводи игроков по командам.
- **Нет хука на консольные команды.** Игрок может посылать серверу команды, но мод их перехватить не может. Для интерактива используй меню (`eng_menu` + `MenuSelect`).
- **Выдача оружия в `PlayerSpawn` не сработает**: патроны и режимы сбрасываются после хука (см. раздел 3). Оружие можно менять позже, например в `RoundStart` или по таймеру в своём `RoundThink`.
- **Мод работает внутри процесса сервера.** Падение в моде (`NULL`, выход за массив) роняет весь сервер, а бесконечный цикл в хуке останавливает игру. Проверяй `slot` на `0 <= slot < MAX_PLAYERS` и `players[slot].in_game`.
- **Менял `game.h`, структуру `Player` или `GameMod`?** Увеличь `MOD_API_VERSION` в `mod.h` и выполни `make mods`. Старые `.so` будут отклонены с понятным сообщением, а не упадут на другой раскладке полей.
- **Чтобы мод мог вызвать новую функцию сервера, она не должна быть `static`** и должна быть объявлена в `game.h`.
- Только Linux (загрузка через `dlopen`).
- Не вызывай из мода `sleep`, сетевые запросы и чтение больших файлов в хуках: тик сервера ждёт ваш код.

---

## 10. Сборка внутрь сервера

Моды можно вкомпилировать прямо в `anotherstrike`, без `.so` и без горячей перезагрузки:

```
make STATIC_MODS=1
./anotherstrike -mod deathmatch
```
`-mod classic` или отсутствие `-mod` = обычные правила. `-mod` работает только для вкомпилированных модов; `.so` из `mods.ini` по-прежнему загружаются отдельно.

Полезно при отладке в `gdb`, когда нужно видеть код мода в одном процессе с сервером.


---

## Grenade trails (API 3)

The client draws a ribbon behind every flying grenade that has a *style*. Nothing is drawn until a mod defines one.

```c
TrailStyle s = { .life = 3.0f, .width_head = 0.05f, .width_tail = 0.01f,
                 .head = {255, 106, 0, 200}, .tail = {255, 106, 0, 0},   // RGBA at the grenade / at the end of the tail
                 .additive = 1, .soft = 0.8f, .step = 0.15f, .max_points = 0 };
eng_trail_style(1, &s);          // style 1..15; life = 0 switches a style off
eng_trail_grenade(1, 1);         // kind 1 (HE) uses style 1; kinds: 1 HE, 2 flash, 3 smoke
```

- Per grenade: hook `NadeThrown(owner, id, kind, int *trail_style)`, change `*trail_style` (0 = no trail).
- Call `eng_trail_reset()` from `Unload`, otherwise the styles stay after the mod is switched off.
- Cost is `points per trail x grenades in the air`. Points = `life / (step / speed)`. The client has its own ceiling (4096 / 8192 / 16384 points by quality, never above 65536) and makes the spacing coarser on phones, so a heavy style gets shorter or less smooth on a weak device, never a crash.
- Player side: `?trailpts=4000&traildetail=2` in the page URL lowers the ceiling.
- Changing `PROTO_VERSION` to 7 and `MOD_API_VERSION` to 3: rebuild the server and every mod (`make && make mods`).

### zombiemod: стак

`zmod_stack = 1` и `gv_playercollide = 2`. Настройки: `zmod_stack_power` (150), `zmod_stack_up` (100), `zmod_stack_max` (1200), юнитов/с. `zmod_stack_stab_mult` (2): во сколько раз ПКМ сильнее ЛКМ.

## Как добавлять ресурсы мода (без engine.data)

Клиент сам докачивает с сайта то, чего нет в `engine.data`. Пересобирать клиент не нужно.

### Куда класть

Папки лежат **рядом с `index.html`** (обычно `client/project/`):

| Путь | Что это |
|---|---|
| `models/<имя>.mdl` | модели игроков, шапки, модели оружия `v_`, `p_`, `w_` |
| `models/<имя>T.mdl` | отдельные текстуры модели, если они есть (буква `T` большая) |
| `sound/<папка>/<имя>.wav` | звуки |
| `sprites/<имя>.spr` | спрайты и их `.txt` |
| `sky/<имя>.jpg` | панорама неба для `gv_skybox = pano:<имя>` |

### Как использовать в моде

```c
eng_model(slot, "mymodel", "v_myknife", "myvoice");  // модель, нож, голос (sound/myvoice/death1..3.wav)
eng_hat(slot, "myhat");                              // models/myhatt.mdl (T) и models/myhatct.mdl (CT)
eng_sound(-1, "mymod/boom");                         // sound/mymod/boom.wav, слышат все
```

Имена моделей пишутся без `models/` и `.mdl`. В `zombiemod` то же задаётся ключами `zmod_model`, `zmod_knife`, `zmod_voice`, `zmod_sound_scream` в `mods.ini`.

### Сервер

Модель игрока нужна ещё и серверу, чтобы считать по ней попадания: `models/<имя>.mdl` в папке, откуда запущен `anotherstrike` (или `models/player/<имя>/<имя>.mdl`). Другая папка задаётся ключом `-modeldir`.

### Важно

- Файл из `engine.data` главнее файла на сайте. Чтобы заменить встроенный, дайте новому другое имя.
- Чтобы файл **не попал** в `engine.data`, не кладите его в `client/models`, `client/sound`, `client/sprites`: `build.bat` и `pack.py` упаковывают эти папки целиком.
- Регистр букв в именах должен совпадать (на Linux это критично). Проще всё писать маленькими.
- Если файла не было и вы его добавили, игроку нужно обновить страницу.
- Если файл не скачался, откройте консоль браузера (F12): там будут строки `[assets]` или `[sound]`.

---

## Свет

```c
LightParams p = light_params();     // тёплая лампа: радиус 6 м, яркость 1.5, горит пока не убрать
p.r = 255; p.g = 140; p.b = 40;     // цвет огня
p.flicker = 0.4f;                   // мерцание
p.life = 20; p.fadeout = 3;         // погаснет сама
int id = eng_light(pos, &p);        // 0 = заняты все 64
eng_light_set(id, new_pos, &p);     // передвинуть / изменить
eng_light_remove(id);
eng_light_clear();                  // все источники этого мода
```

`pos` в метрах (ось Y вверх), лампу лучше поднимать над полом хотя бы на 0.5 м.
Свет исчезает сам при смене карты и выгрузке мода, новые игроки получают его при входе.
Теней нет: свет проходит сквозь тонкие стены на грани, повёрнутые к нему. На воду и следы пуль не действует.
Одну поверхность освещают 4 ближайших источника, на экране одновременно 4, 8 или 16 (по качеству устройства).

Хук `NadeExploded(owner, id, kind, pos)`: фитиль догорел. Вернул `1` = урона, ослепления и дыма нет, граната исчезает.
Пример: `mods/lamp/lamp.c`.

---

## Замена моделей

`eng_model_replace(slot, from, to)`: вместо модели `from` показывать `to` (файлы в `models/` на сайте, без `.mdl`).

```c
eng_model_replace(-1,   "v_knife", "xmas/v_candy");   // вещи всех игроков
eng_model_replace(slot, "v_knife", "vip/v_katana");   // только вещи этого игрока
eng_model_replace(slot, "v_knife", "");               // убрать замену
eng_model_replace_clear();                            // убрать всё, что поставил этот мод
```

- `v_` — в своих руках (видит сам игрок), `p_` — в руках (видят другие), `w_` — на полу и в полёте.
- Порядок: личная замена, общая, обычная модель. Если файла нет, берётся следующая.
- Личные замены пропадают, когда игрок выходит: выдавай их заново в `PlayerJoin`. Замены мода пропадают при его выгрузке.
- `eng_model()` (когти зомби) главнее замены `v_knife`.
- Модели игроков и шапки по-прежнему задаются через `eng_model()` и `eng_hat()`.
- Функция `eng_nade_model()` убрана. Версия API модов 13: пересобери все моды.
