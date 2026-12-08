# Промпты для спрайтов «Не трожь Пиканту»

Как генерировать:
- Всё делай **в одном чате ChatGPT**, по порядку: так стиль будет одинаковым.
- Начиная с шага 2, прикладывай к сообщению готовый фон из шага 1 и пиши «в том же стиле, что этот фон».
- Если картинка не понравилась, проси «ещё вариант» прямо там же.
- Сохраняй файлы в эту папку (`art/`) **ровно с такими именами**. Если ChatGPT отдал непрозрачный фон, всё равно сохраняй — я вырежу.

Общий стиль (уже вшит в каждый промпт):
> flat 2D cartoon game art, clean vector shapes, soft dark outlines, slightly grotesque funny proportions, winter night, warm orange sodium streetlight vs cold blue shadows

---

## 1. `bg.png` — двор (широкий, 16:9)

```
Wide 16:9 background for a 2D side-view browser game. Flat 2D cartoon game art, clean vector shapes, soft dark outlines, winter night. A Russian residential courtyard: two rows of grey Soviet 9-storey panel apartment blocks (khrushchyovka / panelka) with many warm-lit and dark windows, balconies, antennas; distant blocks fade into orange city haze; deep navy starry sky with a small moon in the upper left. Bare black trees. Two old streetlights (one left, one right) casting warm orange sodium light cones and light pools on the snow. Bottom 40% of the image: trampled beige-orange snow of a parking lot with tire tracks and footprints, snowdrifts along the back. The center of the parking lot must be EMPTY — no cars, no people, no animals, no text. Camera is straight side view, horizon around 60% height.
```

## 2. `car.png` — Пиканта

Приложи фото машины или кадр из видео + фон из шага 1.

```
Same art style as the attached background. A single car sprite for a side-view 2D game: Kia Picanto 3rd generation (2017+) X-Line hatchback, dark graphite grey, PERFECTLY SIDE VIEW, facing RIGHT, completely covered with a thin layer of snow that looks beige-orange under sodium streetlight, thicker snow cap on the roof and hood, black plastic wheel arches and side skirts, dark alloy wheels. No license plate, no text, no people. Transparent background (PNG), car fills the frame edge to edge, no shadow under it.
```

## 3. `men.png` — мужики (спрайт-лист)

```
Same art style as the attached background. Sprite sheet for a 2D side-view game, transparent background (PNG). Three funny Russian men in winter clothes, each one is ONE ROW of 6 frames, all facing RIGHT, same scale, feet on the same baseline in every frame, frames evenly spaced with empty gaps between them:
Row 1 — average guy: dark padded jacket, black trousers, earflap fur hat (ushanka), red nose, stubble, grumpy face.
Row 2 — fat guy in a big red puffer jacket and brown ushanka, double chin.
Row 3 — skinny fast guy in a black tracksuit with three white stripes and a knitted beanie with a pompom.
Frames in every row: 1-4 = running cycle; 5 = standing and reaching forward-up with one hand, scribbling with a finger on something in front of him; 6 = knocked out lying flat on his back, eyes as X, cartoon style, no blood.
No text, no background, no shadows.
```

Если ChatGPT путается с шестью кадрами — попроси по одному мужику на картинку: `man_norm.png`, `man_fat.png`, `man_fast.png`, тот же текст, только одна строка.

## 4. `cat.png` — Нафаня

Приложи фото Нафани + фон.

```
Same art style as the attached background. Sprite sheet, transparent background (PNG). The cat from the attached photo: long-haired grey-brown tabby, big fluffy white chest and chin, huge round amber-yellow eyes, pink nose, long white whiskers. Cartoon style, a bit chubby and funny. All poses in PERFECT SIDE VIEW facing RIGHT, same scale, evenly spaced with gaps, in one row:
1-2 = running (two frames of a gallop); 3 = pouncing mid-air with mouth wide open; 4 = sitting with a huge round full belly, satisfied face, eyes half closed.
No text, no background.
```

## 5. `props.png` — реквизит

```
Same art style as the attached background. Sprite sheet of separate game props on a transparent background (PNG), every item isolated with big empty gaps between them, no overlaps, no text except where stated:
1) wooden ammo crate with a small red-white parachute attached on top;
2) the same wooden ammo crate without parachute, stencil text "ПАТРОНЫ" on the side;
3) a big two-man lumberjack crosscut saw, horizontal, wooden handles on both ends;
4) a huge red tartan house slipper (tapok) with a fur collar, side view;
5) a blue plastic snow shovel with a long wooden handle, pointing up;
6) a big sharp icicle pointing down;
7) a red firecracker with a fuse;
8) a small olive-green rocket flying right with a flame.
```

## 6. `hats.png` — шапки (слетают при выстреле в голову)

```
Same art style. Transparent background (PNG), two separate items with a big gap: a brown fur earflap hat (ushanka) and a knitted striped beanie with a pompom. Side view, facing right, no text.
```

---

Когда положишь файлы в `art/` (можно не все сразу, начни с фона и машины) — напиши, я вырежу фон, нарежу листы и встрою.

---

## 7. Плавный бег: `run_norm.png`, `run_fat.png`, `run_fast.png`

Отдельный чат-запрос на каждого мужика. Приложи `men.png` (старый лист) — чтобы мужик был тот же.

```
Same character and art style as the attached sprite sheet (the man in row 1 — change to row 2 / row 3 for the other files). Make a smooth 8-frame RUN CYCLE sprite sheet, ONE ROW, transparent background (PNG), facing RIGHT, perfect side view.
Strict rules: all 8 frames have exactly the same scale; the head stays at the same height (only a small 2-3 px bounce); the body does not move forward between frames (running in place, like a treadmill); frames are evenly spaced on an equal grid with empty gaps; feet on one common baseline.
Frames: 1 contact (right leg forward), 2 down, 3 passing, 4 up, 5 contact (left leg forward), 6 down, 7 passing, 8 up. Arms swing opposite to legs.
No text, no shadows, no background.
```

---

## 8. `cola.png` — банка для фаталити «Колой без сахара»

Приложи `props.png` (реквизит), чтобы стиль совпал.

```
Same art style as the attached props sheet. A single giant soda can, standing upright, perfect side view, transparent background (PNG). Glossy black aluminium can with silver top and bottom rims and a pull tab, a bold red horizontal band in the middle with big white Cyrillic text "КОЛА" and small white text "БЕЗ САХАРА" under it. Slightly dented and cartoonishly heavy-looking, a few drops of condensation. No real brand logos, no other text, no shadow, can fills the frame.
```

---

## 9. `hotpot.png` и `chopsticks.png` — фаталити «Сварен в хотпоте»

Приложи `props.png`, чтобы стиль совпал. Два отдельных запроса.

**Котёл:**
```
Same art style as the attached props sheet. A big Chinese hot pot on a small black portable gas burner with blue flames, side view seen slightly from above so the broth surface is visible as a wide flat ellipse. Wide shiny steel pot with two ring handles on the sides. Yin-yang divided pot: left half is bubbling red spicy chili-oil broth with dried red chilies and Sichuan peppercorns, right half is creamy white bone broth with mushrooms and tofu cubes. The broth surface must be a clean ellipse at the top with nothing sticking out above the rim (a character will be placed inside the pot later). Transparent background (PNG), no steam, no text, no shadow, pot fills the frame.
```

**Палочки:**
```
Same art style. A pair of giant wooden chopsticks held together, pointing down diagonally from top-right to bottom-left, tips slightly apart as if about to grab something. Light bamboo color with red lacquered top ends. Transparent background (PNG), no hands, no text, no shadow.
```
