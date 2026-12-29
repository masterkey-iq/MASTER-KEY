# MASTER KEY — مخطط المفتاح الذكي

مرجع عربي منظم لمخططات لوحات مفاتيح السيارات الذكية (PCB): اختر ماركة السيارة،
تصفح مخططاتها بمصغّرات حقيقية من صفحات الكتاب، وافتح أي مخطط بصفحته الكاملة
كما هي مع شرح عربي دقيق لبياناته ومكوناته.

**الصفحة المنشورة:** https://sjad20261420-oss.github.io/MASTER-KEY/

## ما هذا المشروع؟

تطبيق ويب بصفحة واحدة (HTML/CSS/JavaScript بلا أي إطار عمل أو خادم) يعرض
أطلساً مصوراً لإصلاح لوحات مفاتيح السيارات بحسب الماركة، مع:

- **105 ماركات** و**515 مخططاً** موجوداً بصور صفحاتها الكاملة ومصغّراتها.
- **شرح عربي لكل مخطط**: نوع الشريحة، التردد، الشريحة الرئيسية، شريحة التردد،
  الملف ثلاثي الأبعاد، المذبذب البلوري، عدد الأزرار ورقم الزر، تيار التشغيل،
  المقاومة، وملاحظات الصفحة مترجمة مع بقاء الرموز والأرقام حرفياً كما في الأصل.
- **دليل مكونات مرسوم بالأشكال نفسها**: مستطيلات ودوائر مفرّغة بحدودها الملونة
  (المحاثة الملفوفة، مكثف الترشيح، المقاومة، مكثف الإشارة، مكثف المذبذب
  البلوري، محاثة الإشارة) وبجانب كل شكل اسم المكوّن بالعربية فقط.
- بحث فوري بالعربية والإنجليزية، وفلاتر فئات (الكل، أوروبي، آسيوي، أمريكي، فاخر)
  في صف واحد قابل للتمرير، وبحث داخل الماركة برقم المخطط أو الشريحة أو التردد
  أو المعالج، وشريط قفز إلى مخطط.
- مفضلة محفوظة في المتصفح، وعارض مخطط بتكبير بالقرص والضغطة المزدوجة والسحب،
  وتنقّل للسابق والتالي.
- أقسام تعليمية ومراجع: أول ما يقال (اسمع، اسأل، انظر)، المقاومة، المحاثة،
  المكثف، طريقة إصلاح ضرر الماء والتآكل، الفهرس، جدول مقارنة الأزرار، ومرجع
  مقاومات الملفات ثلاثية الأبعاد، ولكل منها شرح عربي.
- واجهة عربية كاملة RTL بخط Cairo، وبطاقات ثلاث في الصف بشعارات الماركات
  الحقيقية، وتصميم كحلي داكن زجاجي سريع وسلس.

المخططات 162 و176 و206 غير موجودة في نسخة المصدر، وتظهر في التطبيق موسومة
«غير متاح».

## كيف يعمل؟

الصفحة كلها في `index.html`: البيانات والشروح مضمّنة فيها، والصور والشعارات
والخطوط ملفات محلية بجانبها. لا خادم ولا قاعدة بيانات ولا طلبات شبكة خارجية؛
بعد تحميل الصفحة وأصولها يعمل كل شيء داخل المتصفح، والمفضلة تُحفظ في
`localStorage`.

## بنية المستودع

```text
.
├── index.html                  # التطبيق كاملاً: الواجهة والبيانات والشروح
├── icon.webp                   # أيقونة التطبيق
├── cairo.ttf                   # خط Cairo
├── cairo-extrabold.ttf         # خط Cairo العريض جداً
├── assets/
│   ├── logos/                  # شعارات الماركات الحقيقية (99)
│   ├── logos-light/            # نسخ فاتحة للشعارات الداكنة (35)
│   └── pages/
│       ├── thumbs/             # مصغّرات المخططات (524)
│       └── full/               # صور المخططات الكاملة بجودتها (524)
├── data/
│   ├── app-index.json          # فهرس الماركات والمخططات
│   ├── specs-41.json           # بيانات مخططات كيا ودودج وجيب وهيونداي
│   └── specs-batches/          # دفعات نسخ نصوص المخططات والتحقق منها
├── docs/
│   ├── app-index.md            # فهرس التطبيق للقراءة
│   └── provenance-report.md    # تقرير تتبّع مصدر مادة الكتاب
└── .github/workflows/pages.yml # نشر GitHub Pages
```

## البيانات ومصدرها

مادة المخططات مأخوذة من كتاب إصلاح مفاتيح السيارات المتداول بعنوان
*CAR KEY REPAIR SECRET BOOK*. تتبّعنا مصدرها فتبيّن أن المادة الداخلية تحمل
علامة **车匙会汽车钥匙维修内部资料**، أي «مواد داخلية لإصلاح مفاتيح السيارات
من 车匙会» (Che Shi Hui)، فالمصدر الأصلي للمادة هو **车匙会** الصينية،
والأغلفة والأسماء المحلية المضافة على النسخ المتداولة ليست غلافها الأصلي.
تفاصيل الأدلة في [`docs/provenance-report.md`](docs/provenance-report.md).

لا ندّعي تأليف مادة الكتاب؛ عمل هذا المشروع هو التنظيم والفهرسة والترجمة
العربية الدقيقة والواجهة. نصوص كل مخطط نُسخت من صورتها حرفياً ومرّت بتحقق
ثانٍ حقلاً حقلاً مقابل الصورة، والحقول غير المقروءة معلّمة دون تخمين.

## التشغيل محلياً

لا حاجة لأي تثبيت أو بناء. شغّل خادماً محلياً بسيطاً من جذر المستودع:

```bash
python3 -m http.server 8000
# ثم افتح http://localhost:8000
```

أو افتح `index.html` مباشرة في المتصفح.

## النشر

يُنشر الموقع تلقائياً على GitHub Pages من الفرع الرئيسي عبر
`.github/workflows/pages.yml` عند كل دفع.

---

# MASTER KEY — Smart Key Schematics (English)

An Arabic, organized reference for car smart-key PCB schematics: pick a car
brand, browse its schematics as real page thumbnails, and open any schematic
as its full original page with an accurate Arabic explanation of its data and
components.

**Live page:** https://sjad20261420-oss.github.io/MASTER-KEY/

## What is this?

A single-page web app (plain HTML/CSS/JavaScript, no framework, no server)
presenting a pictured atlas for repairing car key boards by brand, with:

- **105 brands** and **515 available schematics** with full-page images and
  thumbnails.
- **An Arabic explanation for every schematic**: chip type, frequency, main
  IC, RF IC, 3D inductance, crystal oscillator, button count and number,
  working current, resistance, and translated page notes with symbols and
  numbers kept literally as printed.
- **A component guide drawn as the shapes themselves**: hollow rectangles and
  circles with their colored outlines (coiled inductance, filter capacitor,
  resistance, signal capacitor, crystal-oscillator capacitor, signal
  inductance), each with only its Arabic name beside it.
- Instant search in Arabic and English, category filters (All, European,
  Asian, American, Luxury) in one scrollable row, in-brand search by
  schematic number, chip, frequency or processor, and a jump-to strip.
- Browser-saved favorites, a schematic viewer with pinch/double-tap zoom and
  drag, and previous/next navigation.
- Educational sections and references with Arabic explanations.
- A fully Arabic RTL interface in the Cairo font, three cards per row with
  real brand logos, and a fast, smooth dark-navy glass design.

Schematics 162, 176 and 206 are missing from the source copy and are marked
"unavailable" in the app.

## How it works

Everything lives in `index.html`: data and explanations are embedded, and
images, logos and fonts are local files beside it. No server, no database, no
external network requests; after loading, everything runs in the browser and
favorites persist in `localStorage`.

## Repository structure

See the tree in the Arabic section above: `index.html` (the whole app),
`assets/` (logos, thumbnails, full schematic images), `data/` (brand index
and transcribed, verified schematic data), `docs/` (readable index and the
provenance report), and `.github/workflows/pages.yml` (Pages deployment).

## Data and its source

The schematic material comes from the circulating car-key repair book titled
*CAR KEY REPAIR SECRET BOOK*. Tracing its source showed the inner material
carries the watermark **车匙会汽车钥匙维修内部资料** — "internal car-key
repair material from 车匙会" (Che Shi Hui) — so the original source of the
material is the Chinese **车匙会**, and local covers/names added to
circulating copies are not its original cover. Evidence is detailed in
[`docs/provenance-report.md`](docs/provenance-report.md).

We do not claim authorship of the book material; this project's work is the
organization, indexing, accurate Arabic translation and interface. Every
schematic's text was transcribed literally from its image and passed a second
field-by-field verification against the image; unreadable fields are marked,
never guessed.

## Run locally

No install or build step. Serve the repository root:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Or open `index.html` directly in a browser.

## Deployment

The site deploys automatically to GitHub Pages from the main branch via
`.github/workflows/pages.yml` on every push.
