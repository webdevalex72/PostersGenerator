# PostersGenerator

[English](#english) | [Русский](#русский)

---

## English

A collection of standalone, single-file browser utilities for designing and printing inserts, J-Cards, and spine stickers for physical audio media (audio cassettes, CD jewel cases, and reel-to-reel tape boxes).

No build tools, package managers, or backend are required — simply open any `.html` file in a modern browser.

> **Note:** Styling, fonts, and icons are loaded from CDNs (Tailwind CSS, Google Fonts, and Font Awesome for the reel-to-reel tool), so an internet connection is recommended for proper appearance.

### Included Tools

| File | Purpose | Default Size | UI Language | Persistence / Export |
| :--- | :--- | :--- | :--- | :--- |
| [`Cassette_print.html`](./Cassette_print.html) | Audio cassette J-Card insert designer with optional tracklist panel | Height `102 mm` (adjustable panel widths) | EN (default) / RU | Print queue (in-memory) |
| [`CD_print_scalable.html`](./CD_print_scalable.html) | CD Jewel-box insert & booklet maker | `120×120`, `240×120`, `150×118 mm` | EN (default) / RU | JSON save/load; UI language saved in `localStorage` |
| [`reel-to-reel_sticker_print.html`](./reel-to-reel_sticker_print.html) | 1100 m / 10.5" reel-to-reel tape box spine sticker generator | `190×15 mm` (cut ~`188×13 mm`) | RU | Theme & sticker queue saved in `localStorage` |

---

### 1. Cassette J-Card Designer (`Cassette_print.html`)

Generates printable audio cassette J-Card inserts with dashed fold guides and an optional 4th tracklist panel.

- **Adjustable Geometry (`mm`):** Fixed height `102 mm`; configurable **Front Cover** (`65 mm`), **Spine** (`12 mm`), **Flap** (`16 mm`), **Tracklist** (`64 mm`), and **Fold margins** (`1 mm`).
- **Side A / Side B Metadata:** Separate artist and album fields (leave Artist B empty for single-artist tapes; dual-artist compilations automatically switch to split layout on the cover, spine, and flap).
- **Technical Badges:** Noise reduction (`Dolby B`, `Dolby C`, `Dolby S`, `None`) and tape type (`Normal / Type I`, `Chrome / Type II`, `Metal / Type IV`).
- **Tracklist Panel:** Optional insert with 4 layout modes: horizontal 2 blocks (`-90°` / `+90°`), vertical 2 columns, and vertical stack (Side A over Side B). Includes text size slider (`4.5–12 px`) and automatic font fitting down to `4.25 px` with an overflow warning.
- **Cover Artwork & Typography:** Single image, vertical split, or horizontal split; image rotation (`0°`, `-90°`, `180°`, `+90°` with automatic scale compensation to prevent blank borders); zoom (`0.5×–3.0×`); toggles for artist/album overlay and `"Master Recording"` label; 6 Google Fonts (`Inter`, `Roboto`, `Oswald`, `Bebas Neue`, `Playfair Display`, `Courier Prime`) and text scale (`0.7×–1.5×`).
- **Print Sheet:** Queue multiple J-Cards and print on **A4 Portrait** (`5 mm` margin).

---

### 2. CD Jewel-Box Insert Generator (`CD_print_scalable.html`)

WYSIWYG editor for standard CD jewel-case inserts and booklets with drag-and-drop backgrounds and auto-scaling text boxes.

- **Templates (`mm`):**
  - **Front (1-page booklet):** `120 × 120 mm`
  - **Spread (2-page booklet):** `240 × 120 mm` with center fold guide
  - **Back (Inlay with spines):** `150 × 118 mm` (`6 mm` left/right spines + `138 mm` center panel)
- **Background Controls:** Base fill color picker (plus browser `EyeDropper` button where supported). Image uploads support **Single** or **Split** mode (left/right pages for spreads, center/spines for inlays). Drag to reposition, adjust scale (`10%–500%`, dynamically expanded for narrow `6 mm` spines), soften edges with feathering (`0–100 px`), or re-center.
- **Auto-Fitting Text Boxes:** Double-click to edit rich text inline, drag corners/edges (8 handles) to resize, and the text automatically wraps and scales proportionally to fill the box. Supports rotation (`-90°`, `0°`, `+90°`), bold/italic, alignment, text color, and 9 font choices.
- **Project Save / Load:** Save and restore designs as `.json` files (`cd_box_<type>_project.json`). Loaded HTML content and image data URLs are sanitized before rendering.
- **Adaptive Printing:** Print directly or build a multi-item sheet. Automatically switches `@page` orientation to **A4 Landscape** when printing a `240 × 120 mm` booklet spread, and **A4 Portrait** otherwise (`5 mm` margin).

---

### 3. Reel-to-Reel Spine Sticker Generator (`reel-to-reel_sticker_print.html`)

Builds exact-size spine labels for 1100 m / 10.5" open-reel tape boxes, with rotary-cutter crop marks placed outside the printable cut area. *(Interface is in Russian.)*

- **Dimensions & Crop Marks:** Exact `190 × 15 mm` layout with **Field C** fixed at `38 mm` (movable left or right) and **Fields A & B** sharing the remaining width via a balance slider (`20%–80%`, `±30%` shift). Outer crop marks are offset `1 mm` inward (`0.15 mm`, `0.3 mm`, or `0.5 mm` line weight) so trimmed labels (~`188 × 13 mm`) have no stray ink marks.
- **Content & Typography:** Dual-album mode toggle, automatic 2-line wrap toggle, 8 Google Fonts (`Inter`, `Montserrat`, `Roboto Condensed`, `Oswald`, `Playfair Display`, `Lora`, `JetBrains Mono`, `Courier Prime`), font sizes (`5–18 pt`), bold/italic, and alignment.
- **Technical Block (Field C):** Date (`DD-MM-YY`), noise reduction badge (`DBX: OFF`, `DBX: ON`, `DBX I`, `DBX II`, `DOLBY B`, `DOLBY C`), and speed / tape stock string (e.g., `19.05 cm/s | NAB`).
- **Styling & Themes:** Light/dark UI toggle, 3 quick presets (*Studio*, *Vintage*, *Minimal*), configurable corner radius (`0–5 mm`), outer border, inner dividers, and per-field background colors.
- **Queue & Samples:** Built-in sample dataset (`Демо-набор`, 5 classic albums), duplicate/delete/clear actions, estimated page count (`12` stickers per A4 sheet), and automatic queue persistence in `localStorage`.

---

### Quick Start

```bash
git clone https://github.com/webdevalex72/PostersGenerator.git
cd PostersGenerator
```

Open any of the three HTML files in your browser:
- `Cassette_print.html`
- `CD_print_scalable.html`
- `reel-to-reel_sticker_print.html`

### Printing Tips (Accurate Physical Scale)

To preserve exact millimeter dimensions when printing from the browser:
1. Set **Paper size** to **A4**.
2. Set **Scale** to **100%** (or **Actual size**). Turn off *Fit to page* / *Shrink to fit*.
3. Enable **Background graphics** so images, fills, and tinted panels print correctly.
4. Keep margins at **Default** or **Minimum / 5 mm** (all three tools define `@page { margin: 5mm; }`).
5. **Orientation:** Leave orientation to the page default — `CD_print_scalable.html` automatically requests **Landscape** for `240 × 120 mm` booklet spreads and **Portrait** for the other formats.

---

## Русский

Набор автономных однофайловых веб-приложений для создания и печати вкладышей, обложек и торцевых наклеек для физических аудионосителей (аудиокассет, CD в корпусах jewel-box и катушек магнитной ленты).

Сборка, сервер и установка зависимостей не требуются — достаточно открыть нужный `.html`-файл в современном браузере.

> **Примечание:** стили, шрифты и иконки подключаются через CDN (Tailwind CSS, Google Fonts, а в генераторе для катушек — Font Awesome), поэтому для корректного отображения требуется подключение к интернету.

### Состав репозитория

| Файл | Назначение | Размеры по умолчанию | Язык интерфейса | Сохранение / экспорт |
| :--- | :--- | :--- | :--- | :--- |
| [`Cassette_print.html`](./Cassette_print.html) | Дизайнер вкладышей J-Card для аудиокассет (с опциональным треклистом) | Высота `102 мм` (ширина панелей настраивается) | EN (по умолчанию) / RU | Очередь печати в памяти страницы |
| [`CD_print_scalable.html`](./CD_print_scalable.html) | Генератор вкладышей и буклетов для CD (jewel-box) | `120×120`, `240×120`, `150×118 мм` | EN (по умолчанию) / RU | Сохранение/загрузка JSON; язык интерфейса в `localStorage` |
| [`reel-to-reel_sticker_print.html`](./reel-to-reel_sticker_print.html) | Генератор торцевых наклеек для катушек 1100 м / 10.5" | `190×15 мм` (после реза ~`188×13 мм`) | RU | Тема и очередь наклеек в `localStorage` |

---

### 1. Вкладыши J-Card для аудиокассет (`Cassette_print.html`)

Создание печатных развёрток J-Card с пунктирными линиями сгиба и необязательной 4-й панелью для треклиста.

- **Настраиваемая геометрия (`мм`):** фиксированная высота `102 мм`; редактируемые ширина **основной обложки** (`65 мм`), **корешка** (`12 мм`), **заднего клапана** (`16 мм`), **треклиста** (`64 мм`) и **припусков на сгибы** (`1 мм`).
- **Данные сторон A / B:** раздельные поля исполнителя и альбома (если оставить «Исполнитель B» пустым, оформление работает как один альбом; при разных исполнителях обложка, корешок и клапан автоматически делятся на два блока).
- **Технические метки:** шумоподавление (`Dolby B`, `Dolby C`, `Dolby S`, `None`) и тип ленты (`Normal / Type I`, `Chrome / Type II`, `Metal / Type IV`).
- **Панель треклиста:** 4 варианта раскладки — горизонтальная в 2 блока (`-90°` / `+90°`), вертикальная в 2 колонки и вертикальный стек (A над B). Есть регулятор размера шрифта (`4.5–12 px`), автоподбор кегля до `4.25 px` и предупреждение о переполнении.
- **Обложка и типографика:** режимы «Одиночный», «Вертикальный стек» и «Горизонтальный стек»; поворот фото (`0°`, `-90°`, `180°`, `+90°` с автокомпенсацией масштаба без пустых полос); масштаб (`0.5×–3.0×`); отключаемые подписи и бейдж `Master Recording`; 6 шрифтов Google Fonts (`Inter`, `Roboto`, `Oswald`, `Bebas Neue`, `Playfair Display`, `Courier Prime`) и масштаб текста (`0.7×–1.5×`).
- **Лист печати:** очередь из нескольких вкладышей с выводом на **A4 Portrait** (поля `5 мм`).

---

### 2. Вкладыши CD Jewel-box (`CD_print_scalable.html`)

Визуальный редактор обложек, двухстраничных буклетов и задних инлеев для стандартных коробок CD с перетаскиваемыми фонами и автомасштабированием текста.

- **Шаблоны (`мм`):**
  - **Лицевой (1 стр.):** `120 × 120 мм`
  - **Разворот (буклет 2 стр.):** `240 × 120 мм` с линией сгиба по центру
  - **Задний (инлей с корешками):** `150 × 118 мм` (корешки по `6 мм` + центр `138 мм`)
- **Работа с фоном:** выбор базового цвета заливки и кнопка пипетки (`EyeDropper API`, если поддерживается браузером). Загрузка изображений в режиме **одного** или **раздельного** фона (левая/правая страница для разворота, центр/корешки для инлея). Перетаскивание мышью, масштаб (`10%–500%`, расширяется автоматически для узких корешков `6 мм`), смягчение краёв (`0–100 px`) и центрирование.
- **Масштабируемый текст:** двойной клик включает редактирование прямо на макете; при растягивании любой из 8 ручек текст автоматически переносится по строкам и масштабируется под размер рамки. Поддерживаются поворот (`-90°`, `0°`, `+90°`), жирный/курсив, выравнивание, цвет и 9 шрифтов.
- **Сохранение проектов:** экспорт и импорт всех настроек, фонов и текстовых блоков в JSON (`cd_box_<type>_project.json`). При загрузке выполняется санитизация HTML и проверка `data:image/`-ссылок.
- **Адаптивная печать:** можно печатать текущий макет сразу или собрать лист из нескольких элементов. Для разворота `240 × 120 мм` автоматически включается альбомная ориентация **A4 Landscape**, для остальных шаблонов — **A4 Portrait** (поля `5 мм`).

---

### 3. Торцевые наклейки на катушки 1100 м (`reel-to-reel_sticker_print.html`)

Генератор торцевых наклеек для коробок катушек 1100 м / 10.5" с выносными метками реза под линейку и роликовый нож.

- **Геометрия и метки реза:** точный размер `190 × 15 мм`, **Поле C** фиксировано (`38 мм`, можно разместить слева или справа), остаток ширины распределяется между **полями A и B** ползунком (`20%–80%`, диапазон ±30% от 50/50). Метки смещены на `1 мм` внутрь контура (толщина `0.15`, `0.3` или `0.5 мм`), но вынесены за границы наклейки — после обрезки (~`188 × 13 мм`) на бумаге не остаётся линий.
- **Контент и шрифты:** переключатель режима «2 Альбома», автоперенос на 2 строки, 8 шрифтов Google Fonts (`Inter`, `Montserrat`, `Roboto Condensed`, `Oswald`, `Playfair Display`, `Lora`, `JetBrains Mono`, `Courier Prime`), размер шрифта (`5–18 pt`), жирный/курсив и выравнивание.
- **Служебный блок (Поле C):** дата (`ДД-ММ-ГГ`), шумопонижение (`DBX: OFF`, `DBX: ON`, `DBX I`, `DBX II`, `DOLBY B`, `DOLBY C`) и строка скорости/ленты (например, `19.05 cm/s | NAB`).
- **Оформление и темы:** светлая и тёмная темы интерфейса, 3 пресета (*Студийный*, *Винтаж*, *Минимал*), скругление углов (`0–5 мм`), стиль внешней рамки, разделителей и раздельные цвета фона для полей A, B и C.
- **Очередь и примеры:** встроенный «Демо-набор» из 5 записей, дублирование, удаление отдельных элементов, очистка, счётчик страниц (`12` наклеек на лист A4) и автосохранение очереди в `localStorage`.

---

### Быстрый запуск

```bash
git clone https://github.com/webdevalex72/PostersGenerator.git
cd PostersGenerator
```

Откройте любой из трёх файлов в браузере:
- `Cassette_print.html`
- `CD_print_scalable.html`
- `reel-to-reel_sticker_print.html`

### Рекомендации по печати (масштаб 1:1)

Чтобы физические размеры в миллиметрах совпали с реальными:
1. Выберите формат бумаги **A4**.
2. Установите масштаб **100%** (или **Фактический размер**) — отключите опции *«По размеру страницы»* / *«Вместить»*.
3. Включите **Печать фоновых изображений и цветов** (Background graphics).
4. Оставьте поля по умолчанию (**5 мм**, задано через `@page { margin: 5mm; }`).
5. **Ориентация:** не переопределяйте вручную — `CD_print_scalable.html` сам переключает лист в **Альбомную** ориентацию для разворота `240 × 120 мм` и в **Книжную** для остальных форматов.