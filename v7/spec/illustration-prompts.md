# labfem v6 — иллюстрации в стиле кватроченто (ревизия стиля, 2026-09-27)

Новый стиль всех живописных иллюстраций: раннее итальянское Возрождение / флорентийское
кватроченто (Боттичелли, Гирландайо) + влияние французских милфлёр-гобеленов («Дама
с единорогом»). Темпера на дереве, линейная тонкость рисунка, фарфоровая кожа с румянцем,
золотые плетёные причёски с жемчугом, декоративная флора на глубоком тёмном фоне.
Палитра остаётся фирменной: изумрудная глубь #0a2417, золото #c8a24a, слоновая кость
#ece3cf, приглушённая марена (розы) #7e2b26, патиновая зелень листвы.

Не перерисовываются (решение агента): портреты авторов (polina/veronika — живые люди,
сепия-дуотон), медальоны-символы 03 (sym-*), золото-орнаменты (fleuron), тайлы текстур.
Кракелюр снят из CSS; бархат затемнён на 15% (токены ×0.85 + вуаль .2→.32).

Сенсуальность: полупрозрачная сорочка/спущенный ворот, открытые плечи и ключицы,
«сексуально, но не пошло» — без явной наготы (мягче для модерации, точнее по ТЗ).

---

## Якорь стиля (STYLE — подставляется в каждый промпт)

```
early Italian Renaissance tempera on wood panel, Florentine quattrocento, Sandro
Botticelli style, elegant linear draughtsmanship, delicate porcelain skin with soft
rose blush, long elaborately braided golden hair adorned with pearls and ribbons,
decorative botanical motifs — roses, lilies, myrtle, ivy — rendered in fine gold-touched
detail, millefleur Flemish-French tapestry influence, matte mineral pigments, subtle
gold-leaf highlights, deep dark emerald-black background (#0a2417), mystical medieval
French tapestry atmosphere
```

## Негатив (NEG — подставляется в каждый промпт)

```
photograph, photorealism, 3d render, digital smooth skin, modern clothing, modern
interior, text, letters, signature, watermark, frame border, oversaturated colors,
oil painting impasto, thick brush strokes, extra fingers, missing fingers, deformed
hands, deformed face, asymmetrical eyes, lowres, jpeg artifacts
```

---

## Сюжеты по секциям

### 01 hero — «слепая повязка в цветах» (v9, 2026-09-27: шея видна, резкость, экспозиция оригинала)

Ветка правок по фидбеку на v8c («пропала шея; страдают чёткость/детализация;
картинка засвечена; затемнение под текстом слишком тёмное»). Найден источник
качества: i2i-реконструкция оригинала «neckport2» (1744×2400) — профиль яркости
ПОВТОРЯЕТ оригинал (лицо 0.482 vs 0.489), резкая, сочная, шея/грудь до низа.

- **land (десктоп)** = композит `work/img-raw/v8-neck-land.png` (2720×1536):
  1) neckport2 в центр канваса 4267×2400 (голова по центроиду яркости = 49.5%
     ширины, оффсет 1270);
  2) бока заполнялись зеркальными луговыми полосами (прототип) — на глаз
     призраки, поэтому пользователь предложил продление генерацией — ПРИНЯТО;
  3) композит отдан в i2i (qwen-image-3, ref JPEG 1024): «repaint ONLY left/right
     thirds into natural meadow, keep central figure exactly» → outpaint
     2720×1536, бока чистые (8/10);
  4) i2i смягчил лицо → резкий центр возвращён пером: блок исходника x 300-1560,
     маштаб fx=0.6376, выравнивание по центроиду лица (сдвиг +824px), фейдер
     110px по бокам + 50px сверху/снизу → `v8-neck-land.png`.
- **port (мобила)** = `work/img-raw/v8-neck-port-small.png` (1536×2720): отъезд
  из neckport2 (i2i «camera pulled back, chin ~42%, neck fades ~50%»): подбородок
  44-45%, шея до ~55%. Лицо вышло вдвое тусклее оригинала (0.269 vs 0.489) →
  гамма 0.78 + сатурация ×1.3 (face 0.346, грудь-клин остаётся ярким 0.37);
  кроп (71,0,1536,2720). Подводный камень: грудь 0.24-0.37 попадает под
  подзаголовок → мобильный скрим точечно уплотнён в поясе 48-70% (.52@48/
  .44@58/.28@66), остальное облегчено.
- post.py: НИКАКИХ bright_boost — экспозиция = оригинал; только сплит-тон +
  grain_vignette; имена файлов прежние. ЛОВУШКА: правка блока через python
  replace съела save_webp порта и def eye_grad — порт не пересобирался молча
  (вебп по таймстемпу старый); после правок пост.скрипта проверять метку
  времени вебпов и ls после rebuild.
- CSS: десктопный скрим облегчен (.72@20/.66@33/.52@44/.3@55/.13@65/.04@74) —
  грудь и так умеренная; мобильный см. выше; текстовые тени прежние.
- Итог (проверка глазами + числами): лэнд — мёдо сочно, шея видна, швов нет,
  метка/заголовок читаемы (метка лежит на носу — расплата за «голова по центру
  и крупная», та же логика что в одобренной v8c); порт — метка ПОД подбородком
  (как в одобренном кропе), шея видна, текст читаем.
- Геометрические уроки: подбородок 16:9-полосы при hair-to-chin > 640px не
  поднять выше ~42% — крупное лицо = текст на нём; шея — бледная полоса сразу
  под подбородком, i2i-промпт «grass covers right below the chin» против «neck
  visible» — взаимоисключающие требования, выбор зависит от того, где текст.
- Промежуточные: /tmp/lab6/blind-i2i-{neck-land,neck-port,neckland2,neckport2,
  port-small}.png, composite-base.png (tmp не персистентен).

### 02 feminity — «чаша плодов» (1280×1600 → 800×1000)

Смысл секции: женское естество — телесность, изобилие, право на желание.

```
{STYLE}. A sensual young woman with a live inviting gaze at the viewer, offering a
shallow ceramic bowl of ripe peaches and figs, one halved fig in her other hand near
her chest, translucent ivory chemise with gold-embroidered neckline slipping from one
shoulder, bare shoulders and collarbones, golden braided hair with pearls, dark
emerald-green interior with dark foliage and a few pale roses behind her
```
size: 1280x1600

### 03 optics — «девушка с птицей у глаза» (замена, 2026-09-27, v8)

Раздел 03 больше не на v7-optics-2 (зеркальце с тёплым светом) — вместо неё
внешний референс пользователя (крупный план лица, белая птица прижата к щеке
и закрывает один глаз, сграффитная фактура), обработанный в стиле сайта:

- источник: `work/img-raw/v8-face.png` (1178×1136 JPEG; скриншот с UI-мусором:
  крестик x 68–122 и точки x 1046–1116 (y 80–215), вертикальный красный текст
  x 10–50 y 247–539, скруглённые углы ~45px)
- кроп: (170, 50, 1005, 1094) — 835×1044 ≈ 4:5; кнопки исключены по горизонтали,
  углы и текст — вне кадра; первый кроп (300,240,980,1090) был слишком тесным,
  лицо упиралось во все края
- грейдинг в post.py: тот же рецепт, что для шеи (R−10/G+14/B+8, контраст ×1.03,
  resize 800×1000 → grain_vignette → `paint/optics-figure.webp`, имя файла прежнее)
- alt в HTML переписан: «Лицо девушки крупным планом, белая птица прижата к её щеке
  и закрывает один глаз»
- проверено: карточка в рамке целая, тёмные волосы по углам дают «воздух»,
  светлые пятна у левого края — живописная текстура плеча, не артефакты

Смысл: четыре линзы, зеркало как инструмент взгляда; в стекле — свет, не лицо.

```
{STYLE}. Head and shoulders of a young woman in three-quarter turn, holding a small
oval gilded hand mirror at her chest, in the mirror glass only a warm golden glow of
light, no reflection, eyes downcast with quiet attention, golden braided hair with
pearls and ribbons, translucent chemise, bare shoulders, deep dark emerald background
with delicate dark botanical ornaments and a few ivy leaves
```
size: 1280x1600

### 04 for-whom — «жемчужный каскад» (замена, 2026-09-27, v8)

Раздел 04 больше не на v7-forwhom-2 (крольчонок на пороге) — вместо неё
внешний референс пользователя: профиль девушки, плечи и грудь укрыты
каскадом жемчужных нитей. Обработка в post.py:

- источник: `work/img-raw/v8-pearls.png` (930×1280; скриншот с UI-мусором:
  крестик x 25–125 y 120–260, кнопка «…» x 795–915 y 115–255, светлые дуги
  скругления углов сверху)
- кнопки и дуги НЕ вышли кропом (лежат на тёмном фоне поверх кадра) —
  закрашены патчем: построчная горизонтальная интерполяция между полосами
  фона слева/справа от каждого прямоугольника + шум σ=2 (функция patch,
  seed 7); это работает только на почти однородном тёмном фоне
- кроп: (8, 103, 922, 1245) — 914×1142 ≈ 4:5; сверху срез чёрной макушки
  волос (люм 1–26, обрез незаметен), снизу жемчуг оставлен до y 1245
  (дальше — светлый уголок скриншота справа внизу)
- грейдинг: стандартный изумрудный сплит-тон (R−10/G+14/B+8) + ×1.03 →
  800×1000 → grain_vignette → `paint/for-whom-figure.webp` (имя прежнее)
- alt переписан: «Портрет девушки в профиль, плечи и грудь укрыты каскадом
  жемчужных нитей»
- проверено прокси: артефактов нет, тона согласованы (фон оливково-чёрный,
  кожа тёплая); нижние ряды жемчуга чуть приглушены виньеткой — художественно

Смысл: порог, уязвимость, «ничего не нужно доказывать»; жемчуг как
накопленное «должное» — слои ожиданий, под которыми ещё жива сама.

```
{STYLE}. A young woman with closed eyes and a tender guarded expression, holding a
small white rabbit against her chest with both slender hands, rabbit calm and trusting,
translucent ivory chemise with open neckline, bare shoulders and collarbones, golden
braided hair with pearls, deep dark emerald background with dark leaves and a few pale
roses, quiet threshold atmosphere
```
size: 1280x1600

```
{STYLE}. A young woman with closed eyes and a tender guarded expression, holding a
small white rabbit against her chest with both slender hands, rabbit calm and trusting,
translucent ivory chemise with open neckline, bare shoulders and collarbones, golden
braided hair with pearls, deep dark emerald background with dark leaves and a few pale
roses, quiet threshold atmosphere
```
size: 1280x1600

### 06 карточки (5 шт, 1280×1600 → 800×1000)

**1. cat-black — «кошка, которая живёт в тебе» (флагман)**

```
{STYLE}. A regal black cat with luminous amber eyes sitting in the arms of a young
woman, cat calm and dignified, woman in translucent ivory chemise with bare shoulders,
golden braided hair, a circular halo of gold leaf behind the cat, dark ivy and a
gilded branch around, deep emerald-black background, French medieval tapestry mood
```

**2. pomegranate — «granatum: зерно и кожура»**

```
{STYLE}. A young woman holding a split pomegranate in slender elegant hands, ruby
pomegranate seeds glistening like jewels, one hand opening the fruit, translucent
ivory chemise slipping from one shoulder, bare collarbones, golden braided hair with
pearls, pomegranate branches with dark red blossoms on deep emerald-black background,
Botticelli Primavera mood
```

**3. thread-spindle — «нить и веретено»**

```
{STYLE}. Close composition of a young woman's slender hands spinning golden thread
on a medieval distaff spindle, fine glowing thread winding through her fingers,
sleeves of a translucent ivory chemise slipping from shoulders, foreground millefleur
tapestry ground with small flowers and leaves, deep dark emerald background, medieval
French tapestry atmosphere
```

**4. water-dark — «тёмная вода»**

```
{STYLE}. A young woman kneeling at the edge of dark still water at night, touching
the water surface with one hand making soft circles, her faint reflection in the
water, white water lilies near the shore, a single lit candle on the bank, hair loose
and golden, translucent ivory chemise, deep emerald-black nocturne, mystical quiet
tapestry mood
```

**5. snake-skin — «змея, сброшенная кожа»**

```
{STYLE}. A slender snake coiling gently around a young woman's bare forearm, she
looks at it with calm attention, a shed snake skin lying on a stone nearby, translucent
ivory chemise off one shoulder, golden braided hair with pearls, dark emerald garden
background with ivy and dark leaves, mystical medieval tapestry mood
```

### АНТРАКТ — «звезда над ручьём» (1280×1600 → 1460×1825 кроп-ресайз)

Чистая живописная пауза без текста; элемент композиции из референса 4 — светящаяся
звезда в ладонях; «женщина у ручья» из примеров сюжетов.

```
{STYLE}. A young woman kneeling beside a dark forest stream at night, holding a small
glowing golden star cupped in her slender hands above the water, starlight reflecting
on the stream surface and on her face, long loose golden hair, translucent ivory
chemise slipping from one shoulder, bare shoulders, dark emerald forest depth around
with delicate dark leaves and a few pale flowers, mystical quiet medieval tapestry
nocturne
```

### feminity — замена иллюстрации раздела 02 (2026-09-27, v8)

Раздел 02 больше не на v7-feminity-1 (чаша с инжиром) — вместо неё внешний
референс пользователя (шея/затылок с жемчужной серьгой, обнажённое плечо),
обработанный в стиле сайта:

- источник: `work/img-raw/v8-neck.png` (872×1280; белые полосы x 0–7 и 863–871,
  белый уголок y 1268–1279 — всё вынесено кропом)
- кроп: (8, 57, 862, 1125) — 854×1068, ровно 4:5, артефакты вне кадра
- грейдинг в post.py: сплит-тон теней в изумруд (R−10/G+14/B+8 по мягкой маске
  L<0.45), контраст ×1.03, затем общий конвейер: resize 800×1000 → grain_vignette
  → webp q82 → `paint/feminity-figure-2.webp` (имя файла не менялось)
- alt в HTML переписан: «шея/затылок с жемчужной серьгой, обнажённая шея и плечо
  на тёмно-изумрудном фоне»
- проверено скриншотами d/m-раздела 02: фон сливается с бархатом, рамка-арка
  вокруг плеча читается, белых краёв нет

## 07 circle — «хоровод» (1280×1600 → 800×1000)

Смысл: круг, равенство, без сцены и эксперта.

```
{STYLE}. Five young women dancing in a circle holding hands in a night garden, like
Botticelli graces, joyful faces lit by candlelight, light translucent linen draperies
with bare shoulders and arms in classical measure, golden and chestnut braided hair
adorned with flowers, low stone table with lit candles and a clay bowl in the center,
dark emerald garden with ivy and roses around, medieval tapestry round dance mood
```

### 08 invite — «дверь, письмо и единорог» (1280×1600 → 800×1000)

Сюжет прежний (дверь, письмо с печатью) + единорог из разрешённого списка — гобелен
«Дама с единорогом».

```
{STYLE}. A sensual young woman opening a tall arched garden door, one hand lifting a
heavy dark emerald curtain, warm golden light from beyond the door on her shoulder and
cheek, in her other hand a folded letter with a dark red wax seal, a white unicorn with
a golden horn standing calmly beside her at the threshold, translucent ivory chemise
with open neckline, bare shoulders, golden braided hair with pearls, mystical medieval
French tapestry mood
```

---

## Постобработка (post.py, ревизия v7)

- paint/cards: resize (800,1000) LANCZOS → grain_vignette → webp q82; без inset-кропов
  (t2i-оригиналы чистые по краям).
- hero: land = v8-neck-land (комозит: резкий центр neckport2 + i2i-outpaint боков,
  весь кадр 0,0,2720,1536), голова по центру, шея видна, экспозиция оригинала;
  port = v8-neck-port-small (71,0,1536,2720), гамма 0.78 + сат ×1.3; сплит-тон +
  grain_vignette; скрим облегчен (мобила: точечный пояс 48-70%); хвост
  скролл-каемы скрыт ≥1024px — см. раздел 01.
  Старые v7-hero-1, v8-blindfold-hero(final3), v8-blindfold-topwide — в img-raw.
- антракт: v7-interlude-1 1280×1600 → 1460×1825, лёгкий UnsharpMask(2.0/55) без
  контраста (t2i не мылит, в отличие от i2i).
- og-cover: кроп v7-interlude-1 1200×630.
- Имена файлов ассетов НЕ меняются — HTML/CSS не трогаем (правки только alt-тексты).

---

## Итоги генерации v7 (2026-09-27, qc-вердикты)

24 кандидата (12 сюжетов × 2) + перегенерация spindle. Отбраковки: forwhom-1
(латинская надпись «PAX IN SILENTIO» на книге), circle-2 (картуш «VIRET SEMPER» +
пропорции ребёнка), invite-2 (надпись «HORTUS CONCLUSUS» на арке + рог прошивает
щёку), spindle-1/2 v7 (лица обрезаны верхним краем — перегенерация с «head and face
fully visible in upper third»).

Победители: feminity-1, optics-2, forwhom-2, cat-2, pomegranate-1, water-2,
snake-2, interlude-1, circle-1, invite-1, spindle — v7b-spindle-2 (перегенерация:
лён на дистафе фактурный, пальцы на веретене естественные), hero — v7-hero-1
(закрытый глаз, буквально «нюхает розу»; Боттичелли-профиль).

Ручная QC-методика: зум-кропы 520px по хватаам (пальцы/кисти читаются — «варёжки»
отбраковываются), зум-кропы лиц, контроль правого края на артефакты рам.
Правило «no text»: любой отрендеренный латинский текст = отбраковка.
