# 🎮 GB PLAYER by MKLIUKANG1 v.2

![Главный экран](screenshots/Main.png)
![GM BANK](screenshots/Presets.png)
![ROM Export](screenshots/Exports.png)

**Чиптюн-плеер, MIDI-конвертер и экспортёр Game Boy DMG — прямо в браузере.**

Один HTML-файл. Без установки, без сборки, без интернета. Открыл — работает.

[▶ Открыть в браузере](https://mkliukang1.github.io/Game-Boy-Player-by-MKLIUKANG1/)

---

## 🆕 Обновление v2.1 — MIDI и звук

- Исправлена обработка повторных нот одной высоты: Note-Off теперь корректно учитывает несколько перекрывающихся Note-On.
- Исправлен расчёт полифонии при повторяющихся нотах.
- MIDI-парсер учитывает конечную позицию трека (End of Track), чтобы ползунок позиции и длительность соответствовали исходному MIDI.
- Добавлена проверка повреждённых MIDI-дорожек и понятное сообщение, если файл не содержит воспроизводимых событий.
- Добавлены четыре звуковых пресета: **ARCADE**, **BOSS**, **CINEMA** и **LO-FI**. Всего доступно 12 вариантов.

## ⚡ Возможности

### 🎵 MIDI → Game Boy
- Загрузка **Standard MIDI File** (format 0/1, SMPTE, tempo-map)
- Автоматический анализ дорожек по ролям: **Мелодия / Бас / Пэд / Ударные**
- Пул голосов на канал, полифония 1–8, точный Note-Off по высоте
- Voice-stealing, Mute/Solo, транспонирование ±24, арпеджио (Maj/Min/Oct/5th)
- **Бас всегда на WAV-канале** (как на настоящем DMG), ударные (канал 10) — только Noise

### 🎹 Банк GM 128 + 47
- **128 мелодических программ** по 16 семействам GM
- **47 ударных клавиш** (35–81) с выбором параметров: clock shift, LFSR (15/7-bit), divisor, envelope
- Покадровые огибающие **VOL / ARP / PITCH / DUTY** (60 Гц) с лупом и релизом
- Рисование огибающих мышью/пальцем, пресеты (ADSR, Tremolo, Pluck, Sweep…)
- Редактор **Wave RAM** (32×4-bit) с рисованием и заготовками (sine, tri, saw, sq50/25/12, organ, bell, grit, hollow)
- Экспорт/импорт банка в JSON, localStorage, применение на семейство или все дорожки

### 🎮 Банки пресетов в стиле игр
**12 звуковых пресетов** из классических игр Game Boy:
- **Mortal Kombat 2**: Kombat, Trilogy Grit
- **Tetris**: Korobeiniki, Type A Bass
- **Zelda: Link's Awakening**: Ballad, Overworld
- **Mega Man IV**: Metal Lead, Wily Rush
- **Pokémon R/B**: Kanto Battle, Route Theme
- **Donkey Kong Land**: Jungle Punch
- **Operation C**: Run & Gun
- **Kirby's Dream Land**: Float Dream
- **Metroid II**: Cave Echo
- **Castlevania: Belmont's Revenge**: Belmont Dark
- **Final Fantasy Adventure**: Quest Arp
- **Duck Tales**: Moon Bounce
- **Batman: Return of the Joker**: Gotham Drive
- **TMNT GB**: Sewer Grit
- **Ninja Gaiden GB**: Shinobi Fast
- **Bionic Commando GB**: Hook Punch
- **System**: DMG Standard
- **Новые профили v2.1**: Arcade, Boss, Cinema, Lo-Fi

Каждый банк разворачивается в полный GM-банк с шаблонами LEAD/HARM/BASS/PAD и китом.

### 💾 Экспорт
- **.GB ROM** — 32 КБ NROM без маппера, плеер опрашивает флаг таймера IF.2 (не зависит от прерываний и PPU), экран включён и залит сплошным фоном
- **.GBS** — модуль Game Boy Sound v1: init → RET, play → RETI, TMA $BC / TAC $04 (~60 Hz)
- **.WAV** — офлайн-рендер 44.1 кГц / стерео / 16-bit через тот же DSP, что и живое воспроизведение
- Огибающие разворачиваются в **покадровые записи регистров** $FF10–$FF3F
- Проверка драйвера встроенным эмулятором **SM83** перед скачиванием

### 🎛 Живой контроль
- Вибрато, скорость арпеджио, плотность нот
- Режим **1×–4× DMG** (до 16 голосов в браузере)
- Детюн, размер буфера, стерео/моно
- Осциллоскоп + бары голосов, раскрашенные по типам
- Drag & drop MIDI и JSON-банков

---

## 🚀 Как запустить

1. Откройте [онлайн-версию](https://mkliukang1.github.io/Game-Boy-Player-by-MKLIUKANG1/) или скачайте `GB.html`
2. Нажмите **«ЗВУК»** → **«ДЕМО»** или загрузите свой MIDI
3. Выберите банк пресетов 🎮 и экспортируйте `.GB` / `.GBS` / `.WAV`

> **Android:** открывайте через меню **⋮ → «Открыть в браузере»**. Просмотрщики файлов блокируют JavaScript.

**Горячие клавиши:** `Пробел` — play/stop, `Esc` — закрыть окна.

---

## 📌 Ограничения v.1

- **ROM — 32 КБ NROM без маппера.** Поток ограничен ~16 КБ, очень длинные треки обрезаются.
- **Режим 4× DMG (16 голосов)** работает только в браузере и WAV-рендере, не в ROM/GBS (ограничение железа).
- **GBS требует GBS-плеера**, а не обычного GB-эмулятора (RetroArch core `gbs`, Winamp/foobar2000 с GBS-плагином, gbsplay).
- Wave-канал имеет 4 ступени громкости (Mute / 100% / 50% / 25%) — как на настоящем DMG.

---

## 🛠 Технологии

- Чистый JavaScript, без зависимостей
- Web Audio API (ScriptProcessor + BufferSource fallback)
- Встроенный эмулятор **SM83** для верификации экспорта
- Кириллица собирается в рантайме из ASCII-таблицы → файл работает в любой кодировке

---

## 📜 Лицензия

MIT © MKLIUKANG1

Формат банка и подход к огибающим вдохновлены **FamiStudio**.

---

## 🏷 Tags

`gameboy` `dmg` `chiptune` `midi` `gbs` `rom` `sm83` `web-audio` `famistudio` `chipmusic` `retro` `offline`
