<div align="center">

# 🎮 GB PLAYER by MKLIUKANG1

**Чиптюн-плеер, MIDI-конвертер и экспортёр Game Boy DMG — прямо в браузере**

[![Deploy](https://img.shields.io/github/actions/workflow/status/MKLIUKANG1/Game-Boy-Player-by-MKLIUKANG1/deploy.yml?branch=main&style=for-the-badge&logo=github&label=deploy)](https://github.com/MKLIUKANG1/Game-Boy-Player-by-MKLIUKANG1/actions/workflows/deploy.yml)
[![Release](https://img.shields.io/github/v/release/MKLIUKANG1/Game-Boy-Player-by-MKLIUKANG1?style=for-the-badge&logo=semver&logoColor=white)](https://github.com/MKLIUKANG1/Game-Boy-Player-by-MKLIUKANG1/releases)
[![License](https://img.shields.io/github/license/MKLIUKANG1/Game-Boy-Player-by-MKLIUKANG1?style=for-the-badge)](LICENSE)
[![Live](https://img.shields.io/badge/▶_играть_онлайн-9bbc0f?style=for-the-badge)](https://mkliukang1.github.io/Game-Boy-Player-by-MKLIUKANG1/)

![JS](https://img.shields.io/badge/vanilla-JS-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![deps](https://img.shields.io/badge/dependencies-0-8bd450?style=flat-square)
![file](https://img.shields.io/badge/single--file-HTML-4fb8d8?style=flat-square)
![offline](https://img.shields.io/badge/offline-ready-b03a68?style=flat-square)

Один HTML-файл. Без установки, без сборки, без интернета. Открыл — работает.

[**▶ Открыть в браузере**](https://mkliukang1.github.io/Game-Boy-Player-by-MKLIUKANG1/) ·
[Скачать](https://github.com/MKLIUKANG1/Game-Boy-Player-by-MKLIUKANG1/releases) ·
[Примеры MIDI](examples/) ·
[Сообщить о баге](https://github.com/MKLIUKANG1/Game-Boy-Player-by-MKLIUKANG1/issues)

<img src="screenshots/main.png" alt="GB PLAYER — главный экран" width="900">

</div>

---

## ⚡ Возможности

### 🔊 Звук
- Эмуляция **DMG APU**: 2× Pulse (у P1 — sweep), Wave (RAM 32×4-bit), Noise (15/7-bit LFSR)
- Аппаратные огибающая, length-счётчик, sweep, frame sequencer 512 Гц
- Режим **1× / 2× / 3× / 4× DMG** — до **16 независимых голосов** в браузере
- Панорама по каналам, детюн, вибрато

### 🎹 GM-банк 128 + 47
- **128 мелодических программ** по 16 семействам, каждая привязана к голосу DMG
- **47 ударных клавиш (35–81)** — целиком на Noise, с pitch-drop для бочки/томов
- Покадровые огибающие **VOL / ARP / PITCH / DUTY** (60 Гц): длина, точка лупа, точка релиза, делитель скорости
- Пресеты огибающих: Decay · Sustain · ADSR · Tremolo · Pluck · Maj · Min · Oct · 7th · UpDown · Drop · Rise · Vib · Sweep
- Редактор **Wave RAM** с рисованием мышью/пальцем и заготовками: sine, tri, saw, sq50/25/12, organ, bell, grit, hollow
- Copy / Paste / Default, применение на семейство (8 программ) или на все дорожки
- Сохранение в браузере, экспорт/импорт одним JSON

### 🎮 22 банка пресетов в стиле игр
Отдельное окно. Каждый банк разворачивается в **полный GM-банк 128 + 47**.

| Игра | Банки |
|---|---|
| **Mortal Kombat 2** | Kombat · Trilogy Grit |
| **Tetris** | Korobeiniki · Type A Bass |
| **Zelda: Link's Awakening** | Ballad · Overworld |
| **Mega Man IV** | Metal Lead · Wily Rush |
| **Pokémon R/B** | Kanto Battle · Route Theme |
| **Donkey Kong Land** | Jungle Punch |
| **Operation C** | Run & Gun |
| **Kirby's Dream Land** | Float Dream |
| **Metroid II** | Cave Echo |
| **Castlevania: Belmont's Revenge** | Belmont Dark |
| **Final Fantasy Adventure** | Quest Arp |
| **Duck Tales** | Moon Bounce |
| **Batman: Return of the Joker** | Gotham Drive |
| **TMNT GB** | Sewer Grit |
| **Ninja Gaiden GB** | Shinobi Fast |
| **Bionic Commando GB** | Hook Punch |
| **System** | DMG Standard |

Каждый банк задаёт шаблоны **LEAD / HARM / BASS / PAD** + кит + арпеджио, вибрато и панораму.

### 🧭 Маршрутизация нот
- Личный голос каждой активной дорожке; остальные делят пул совместимых голосов
- **Voice-stealing** по приоритету роли, возрасту и громкости ноты
- **Бас — всегда WAV** (как на настоящем DMG), ударные (канал 10) — только Noise
- При **4× DMG ударные полифоничны**: бочка + хэт + крэш звучат одновременно
- Точный **Note-Off по высоте**, педаль sustain (CC64)
- Роли, целевой голос, полифония 0–8, громкость, транспонирование ±24, Mute / Solo / 🔒

### 🎵 MIDI
- Standard MIDI File **format 0 / 1**, SMPTE, tempo-map
- CC64 sustain · CC7 громкость · CC120/123 all-notes-off · CC121 reset
- Загрузка файлом или **drag & drop**, встроенное демо
- Транспорт: play / stop / **seek** / loop / авто-старт, регулятор плотности нот

### 🎛 Живой контроль
Вибрато · скорость арпеджио · плотность · **число чипов DMG 1–4** · детюн · размер буфера · режим баса · выбор голоса и ноты · проба/удержание · маршрут / случайно / сброс.
Осциллоскоп и бары голосов на «LCD», индикатор уровня, лог событий.

---

## 📸 Скриншоты

| | |
|:---:|:---:|
| <img src="screenshots/cartridge.png" width="420" alt="Экран картриджа"> | <img src="screenshots/presets.png" width="420" alt="Банки пресетов"> |
| **Экран картриджа** — 160×144, шрифт в VRAM | **22 банка пресетов** по играм |
| <img src="screenshots/gm-bank.png" width="420" alt="Редактор GM"> | <img src="screenshots/mixer.png" width="420" alt="Микшер и маршрутизация"> |
| **Редактор GM** — параметры голоса + огибающие | **Микшер** — дорожки → голоса |

<div align="center">
<img src="screenshots/demo.gif" width="720" alt="Демо: прогресс-бар и мигающий индикатор">
</div>

---

## 💾 Экспорт

| Формат | Что внутри |
|---|---|
| **.GB ROM** | 32 КБ **NROM без маппера**. Настоящий экран Game Boy + покадровый поток регистров $FF10–$FF3F. Логотип Nintendo и обе контрольные суммы. |
| **.GBS** | Модуль Game Boy Sound v1: load `$0400`, `init → RET`, `play → RETI`, TMA `$BC` / TAC `$04` (~60 Гц), SP `$FFFE`, теги title/author/copyright. |
| **.WAV** | Офлайн-рендер **44.1 кГц / стерео / 16-bit** тем же DSP, что и живое воспроизведение. |

### 🖥 Экран картриджа
ROM — не «чёрный ящик», а программа с картинкой:

- шрифт **8×8 в VRAM** (67 тайлов), тайловая карта 32×32, палитра BGP
- название трека, длительность `MM:SS`, число нот, записей APU, имя пресета
- **живая полоса прогресса** на 16 клеток и **мигающий индикатор ▶**
- кириллица транслитерируется в латиницу (шрифт картриджа — ASCII)

Плеер синхронизируется по строке **LY=144 (VBlank)** с программным запасным таймером — звук не зависит от состояния экрана.

### ✅ Проверка перед скачиванием
Собранный драйвер **исполняется встроенным эмулятором SM83** и сверяется с эталоном кадр за кадром. Дополнительно: санитизация регистра (записи вне `$FF10–$FF3F` игнорируются) и сторож указателя потока. Скачивание не блокируется проверкой — результат виден в статусе.

---

## 🎼 Примеры MIDI

Готовые файлы лежат в [`examples/`](examples/) — каждый проверяет конкретную часть движка.

| Файл | Что демонстрирует | Ожидаемое поведение |
|---|---|---|
| `01-lead-pulse.mid` | одноголосный лид, GM 80 | дорожка садится на **P1**, sweep/огибающая из банка |
| `02-bass-wave.mid` | низкий бас, GM 33 | роль «БАС» → **только WAV-канал** |
| `03-drum-kit.mid` | бочка / снейр / хэт / крэш | канал 10 → **Noise**, у бочки pitch-drop |
| `04-chords.mid` | триады с удержанием | полифония и корректный **Note-Off по высоте** |
| `05-all-16-channels.mid` | все 16 каналов MIDI | при **4× DMG** каждая дорожка со своим голосом |
| `06-sustain-cc64.mid` | педаль sustain | ноты держатся до отпускания CC64 |
| `07-folk-korobeiniki.mid` | народная мелодия + бас + ударные | полный микс, готов к экспорту в ROM |

Сгенерировать заново:

```bash
python3 tools/make_test_midi.py
```

> ⚠️ **О правах:** в репозитории нет оригинальных саундтреков игр — они защищены авторским правом. `07-folk-korobeiniki.mid` — традиционная народная мелодия (public domain) в собственной простой аранжировке. Добавляйте только свои треки, public domain или CC0.

---

## 🚀 Как запустить

1. Откройте **[онлайн-версию](https://mkliukang1.github.io/Game-Boy-Player-by-MKLIUKANG1/)** или скачайте `index.html`
2. Нажмите **«ЗВУК»**, затем **«ДЕМО»** или загрузите свой MIDI
3. Выберите банк пресетов 🎮 и экспортируйте `.GB` / `.GBS` / `.WAV`

> **Android:** открывайте через меню **⋮ → «Открыть в браузере»**. Просмотрщики файлов часто блокируют JavaScript — если видите жёлтый баннер, файл нужно открыть именно в браузере.

**Требования:** браузер с Web Audio API (Chrome, Firefox, Edge, Safari).
**Горячие клавиши:** `Пробел` — play/stop, `Esc` — закрыть окна.

---

## 📌 Ограничения v.1

- **ROM — 1× DMG, 4 голоса.** Это ограничение настоящего железа; режим 2×/3×/4× доступен в браузере и в WAV.
- Поток ROM ограничен ~16 КБ (32 КБ NROM) — очень длинные треки обрезаются, программа сообщает об этом.
- Шрифт картриджа ASCII → кириллица в названии транслитерируется.
- **`.gbs` не запускается в обычных GB-эмуляторах.** Нужен GBS-плеер: RetroArch (ядро `gbs`), Winamp / foobar2000 с GBS-плагином, `gbsplay`.
- Wave-канал имеет 4 ступени громкости (Mute / 100 % / 50 % / 25 %) — как на железе.

---

## 🛠 Технологии

- Чистый JavaScript, ноль зависимостей, работает даже с `file://`
- Web Audio: ScriptProcessor + fallback на BufferSource-качку
- Собственный ассемблер **SM83** и эмулятор для верификации экспорта
- Покадровый поток APU: байт-счётчик на кадр, RLE пустых кадров (`$FE`), `$FF` — петля
- Самотест DSP при загрузке, диагностика движка и контекста

### Разработка

```bash
git clone https://github.com/MKLIUKANG1/Game-Boy-Player-by-MKLIUKANG1.git
cd Game-Boy-Player-by-MKLIUKANG1

node tools/check-syntax.mjs index.html   # проверка JS-синтаксиса
python3 tools/make_test_midi.py          #再生成 примеров
```

Деплой на GitHub Pages выполняется автоматически при пуше в `main`
([workflow](.github/workflows/deploy.yml)). Релиз собирается по тегу `v*`
([workflow](.github/workflows/release.yml)).

---

## 🗺 Планы

- Многобанковый MBC1 — снятие лимита потока
- Экспорт `.UGI` и создание пресетов с нуля
- Разбор дорожек по инструментам вместо ролей
- Расширение экрана картриджа

---

## 📜 Лицензия

MIT © MKLIUKANG1 — см. [LICENSE](LICENSE)

Формат банка и подход к огибающим вдохновлены **FamiStudio**.

---

<div align="center">

`gameboy` · `dmg` · `chiptune` · `midi` · `gbs` · `rom` · `sm83` · `web-audio` · `chipmusic` · `retro`

</div>
