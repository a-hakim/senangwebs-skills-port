---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> أُنجزت هذه الترجمة بمساعدة الترجمة الآلية. يُرجى الرجوع إلى [ملف README باللغة الإنجليزية](README.md) بوصفه المرجع الأساسي. تبقى أمثلة الشيفرة ومعرّفات API كما هي.

هذه هي المهارة الرئيسية لجميع مكتبات SenangWebs. لا تكرر تفاصيل API. يساعدك على اختيار المكتبة المناسبة، ثم يرسلك إلى مكتبة `SKILLS.md` الخاصة بها، والتي هي المرجع المعتمد.

<a id="how-to-use-this-skill"></a>
## كيفية استخدام هذه المهارة

1. **ابحث عن المكتبة** استخدم اسم الحزمة (`senangwebs-*`) العالمي (`SWM`, `SWN`، ...) ، مقدمة صفة (`data-swm-*`) أو مقدمة CSS (`swm-`). إذا كنت تبدأ من مهمة بدلاً من ذلك، انظر [اختر حسب المهمة](#choose-by-task).
2. "**O" يفتح `SKILLS.md`** من "[catalog](#library-catalog)". قم بتحميل المهارات التي تحتاجها فقط
3. **اتبع هذه المهارة** حيث تختلف عن [الاتفاقيات المشتركة](#shared-conventions) أدناه، مكتبة `SKILLS.md` فاز.

<a id="naming-scheme"></a>
## نظام الإسم

هناك مكتبة واحدة لكل حرف من الأبجدية، وكل مقدمة هي `sw` بالإضافة إلى الحرف الأول من اسم المكتبة:

| قطعة | النمط | المثال (موديلات) |
|---|---|---|
| حزمة / إعادة التأمين | `senangwebs-<name>` | `senangwebs-modals` |
| الاسم القصير / العالمي | `SW` + الحرف الأول | `SWM` |
| صفات HTML | `data-sw<letter>-*` | `data-swm-btn` |
| فصول CSS | `sw<letter>-*` | `.swm-overlay` |
| أحداث DOM | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| ملفات Dist | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

يتم سرد الاستثناءات تحت [ المختلفات المعروفة](#known-quirks).

<a id="library-catalog"></a>
## كتالوج المكتبة

كل خلية **Skill** ترتبط إلى `SKILLS.md` من تلك المكتبة على GitHub.

| المفتاح | المكتبة | الدخول / العالمي | استخدمها | المهارات |
|---|---|---|---|---|
| A | الرسوم المتحركة | `SWA.init()` | تحريك العناصر أثناء تحريكها في الرؤية، باستخدام صفات البيانات | [SKILLS.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | شراء | `SWB.refresh()` | متجر WhatsApp: أسطوانات المنتجات، العربات، التصفية، العديد من المتاجر، التسجيل | [SKILLS.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | الـ (تشاتبوت) | `new SWC.SenangWebsChatbot()` | شبكة الويب التي تجيب عن طريق الكلمة الرئيسية، من خلال الذكاء الاصطناعي المتوافق مع OpenRouter، أو كليهما | [SKILLS.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | السطح | `new SWD()` | عروض النقطة من HTML أو Markdown أو JSON ، مع الموضوعات والانتقالات والتصدير | [SKILLS.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | العصر | `new SWE()` | العد التنازلي إلى تاريخ، وقتا مدته و ساعات الحياة | [SKILLS.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | الإطار | `new SWF()` | صديقة لللمس carousel/slider مع ألعاب تلقائية ومقاطع توقف | [SKILLS.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | المعرض | `new SWG()` | صندوق مصباح الصورة المتاحة مع العناوين الرئيسية و keyboard/swipe الملاحة | [SKILLS.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | القطيع | `new SWH()` | مدير علامات التبويب الذي يقوم بتحميل الصفحات في الإطار على الطلب ويذكر علامات التابويب المفتوحة | [SKILLS.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | المؤشر | `new SWI()` | قوائم HTML قابلة للبحث والصفحات التي تم بناؤها من JSON | [SKILLS.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | (يوت) | `SWJ.init()` | أزرار النسخة copied/failed ردود الفعل | [SKILLS.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | حفرة | `new SWK()` | محرر نمذجة ثلاثية الأبعاد مبني على Three.js (شكلات، تحولات، تصدير إلى GLTF/GLB/STL) | [SKILLS.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | التحميل | التشغيل الذاتي فقط | شاشة تحميل صفحة كاملة (الدوارة أو النبض أو الصورة) | [SKILLS.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | المودال | `SWM.createModal()` | الحوارات الموسيقية مع المحتوى الخاص بك، والتي يتم تعريفها في علامة أو JS | [SKILLS.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | الإشعارات | `new SWN()` | تحذيرات و تأكيدات و خطوات محادثات و نخب و صفوف على أساس الوعد | [SKILLS.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | واحد | `new SWO()` | حية قابلة للتثبيت HTML/CSS/JS محرر مع عرض مسبق في مربع رمال ومكاني | [SKILLS.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | المكتب الفوتوغرافي | `new SWP()` | محرر صورة متصفح مع طبقات وأوضاع الخليط والأدوات والمرشات | [SKILLS.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | السؤال | `SWQ.init()` | استبيانات مع 5 أنواع الأسئلة، 3 أساليب ردود الفعل والوقت | [SKILLS.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | أدوار | `new SWR()` | إرسال وسائل الإعلام العمودية المتحركة في نمط الرول أو القصيرات | [SKILLS.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | القصة | `new SWS()` | الروايات المرئية: المشاهد والشخصيات وحوار آلة الكتابة | [SKILLS.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | جولة | `new SWT.Tour()` | جولات افتراضية 360 درجة (A-Frame) ، بالإضافة إلى محرر بصري بدون رمز | [SKILLS.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | إفتح | `new SWU()` | مُشاهد ومحرر مخطط التدفق JSON الذي يبقى متزامنًا مع النص الخام | [SKILLS.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | الآية | `data-swv-player` (مكونة الإطار) | تحكم اللاعب في شخص ثالث A-Frame/WebXR المشاهد | [SKILLS.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | اللوح البيضاء | `SWW.init()` | لوحة بيضاء رقمية للرسم المتجه، مع طبقات وتصدير | [SKILLS.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | الخبرة | `new SWX()` | الألعاب القائمة على الشبكة والدروسات والألغاز في نمط سوكوبان | [SKILLS.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | العائد | `SWY.initBarChart()` … | الرسوم البيانية للشرائح والخطوط بدون اعتمادات | [SKILLS.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | الصفر | `new SWZ()` | إدخال الممرات التي تسليط الضوء على أجزاء من الصفحة خطوة بخطوة | [SKILLS.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### ملفات مهارات إضافية

سينينغيبس-تور لديها أيضا دليل العملاء أكثر تفصيلا:

- [نظرة عامة على الهندسة المعمارية](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): كيف كان المشاهد (`SWT.Tour`) والحاكم يتناسب معًا
- [ إنشاء وإعداد الجولات](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md): تنسيق JSON للجولات
- [ تطوير المحرر المرئي](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md): كيفية تغيير أو توسيع المحرر الرئي

<a id="choose-by-task"></a>
## اختر حسب المهمة

| أنت بحاجة... | الاستخدام |
|---|---|
| حوار يظهر علامتك أو المحتوى الخاص بك | **المودال** (M) |
| `alert` / `confirm` / `prompt` استبدال أو نخب أو نتائج متوقعة | **الإشعارات** (N) |
| شحن صفحة كاملة يبقى حتى يتم تحميل الصفحة | **التحميل** (L) |
| العناصر التي تتحرك أثناء التداول | **الرسوم المتحركة** (A) |
| زر النسخة إلى اللوحة | **(يوت)** (J) |
| خطوة بخطوة من خلال واجهتك الذاتية | **الصفر** (Z). هذه ليست جولة |
| جولة بانوراما 360 درجة في مكان | **جولة** (T). هذه ليست صفر |
| كروسل أفقي من السلائيد | **الإطار** (F) |
| صندوق مصباح لتنسيق الصورة | **المعرض** (G) |
| إمدادات المضربة عمودية كاملة الشاشة | **أدوار** (R) |
| عرض عرض لقطات | **السطح** (D) |
| قصة تفاعلية مع حوار متفرق | **القصة** (S) |
| قائمة قابلة للبحث من JSON | **المؤشر** (I) |
| الرسوم البياني | **العائد** (Y) |
| طريقة لرؤية أو تحرير هيكل JSON كجراف | **إفتح** (U) |
| العد التنازلي، التوقيت أو الساعات | **العصر** (E) |
| متجر يتحقق من خلال WhatsApp | **شراء** (B) |
| ويدجيت الدردشة، المخطوطة أو المدعومة بالذكاء الاصطناعي | **الـ (تشاتبوت)** (C) |
| اختبار أو تقييم | **السؤال** (Q) |
| العديد من الصفحات في علامات التبويب داخل القبو الواحد | **القطيع** (H) |
| مساحة لعب حية | **واحد** (O) |
| تحرير الصورة | **المكتب الفوتوغرافي** (P) |
| الرسم أو الرسم البياني أو اللوحة البيضاء | **اللوح البيضاء** (W) |
| التصوير ثلاثي الأبعاد | **حفرة** (K) |
| -إنها قابلة للمشي 3D/WebXR الافاتار | **الآية** (V) |
| A 2D tile/grid اللعبة أو اللغز | **الخبرة** (X) |

<a id="shared-conventions"></a>
## الإجتماعات المشتركة

هذه القواعد تنطبق على كل مكتبة ما لم تقول `SKILLS.md` خلاف ذلك.

<a id="workflow"></a>
### تدفق العمل

- كل مكتبة هي مخزن Git الخاص بها (`github.com/a-hakim/senangwebs-<name>`). العمل، تشغيل الأوامر والالتزام داخل هذا المستودع، مستودع واحد في كل مرة.
- قبل التحرير، اقرأ `README.md`، `package.json` وملفات المصدر التي ستلمسها. تطابق الأسلوب القائم المكتبات لا تستخدم إطار معظمها مكتوب بالفانيليا JS؛ صفر وواحد مكتوب في النموذج.
- الفرع الافتراضية تختلف: تستخدم بعض المستودعات `main` والبعض الآخر `master`. وصلات GitHub في نقطة الكتالوج على اليمين.

<a id="compatibility"></a>
### التوافق

- الحفاظ على API الموثقة متوافقة إلى الوراء: صفات HTML، توقيعات طريقة، أسماء التصدير، أسماء الأحداث، فئات CSS وأسماء الملفات dist.
- عندما تتغير API العامة أو السلوك ، قم بتحديث `README.md` و `SKILLS.md` من تلك المكتبة أيضًا ، والحفاظ على الأمثلة قابلة للنسخ والتمزق.

<a id="build-and-release"></a>
### بناء وإطلاق

- `dist/` هو الأثرية المنشورة. تشغيل `npm run build` بعد أي تغيير مصدر أو CSS.
- بعض المكتبات لديها أيضًا فحص الحزم مثل `check:package`, `verify:package`, `test:package` أو `npm pack --dry-run`. إشغلهم عند لمس نقاط الدخول أو `package.json`.
- لا تنشر أبداً إلى npm تلقائياً.

<a id="testing"></a>
### الاختبار

- **اسأل قبل إجراء اختبارات الوحدة** في أي مكتبة، إلا إذا سمح المستخدم بذلك بالفعل في هذه الجلسة. وهذا يشمل النصوص التي تدعو الاختبارات، مثل `prepublishOnly`, `check` أو `release`. كل واحد `SKILLS.md` ينتهي بهذه القاعدة
- قم بتشغيل الأوامر في قسم **Validation** من مكتبة `SKILLS.md`.
- تحقق من مكتبات التصوير بعين في المتصفح ، لأن إضافة مرورية لا تثبت أنها ترسم أي شيء:
  - حفرة (شريحة WebGL)
  - الكاميرا الصورية واللوحة البيضاء (قماش 2D)
  - الجولة والآية (مشاهد الإطار)
  - واحد (مشاهدة إضافية الإطار والكنسول)
  - رول (تشغيل الفيديو واللمس)

<a id="security"></a>
### الأمن

- قم ببناء DOM ديناميكي مع `createElement` / `textContent` ، واستخدم المستمعين المفوضين بدلاً من المحاكم الداخلية.
- خيارات تقبل HTML (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`، وتحديد صفات الدولة، وهلم جرا) تأخذ المحتوى الموثوق بها فقط. النص البسيط هو الافتراض الآمن.
- ديك و تشاتبوت تصفية HTML مع DOMPurify. أبقيه في مكانه
- فقط السماح بمدخلات `http`/`https` حيث تصبح بيانات المستخدم رابطًا (انظر Buy's `isSafeUrl()`).
- حافظ على مفاتيح API الحقيقية على الخادم (Chatbot).

<a id="lifecycle"></a>
### دورة الحياة

- معظم المكتبات تقوم بتشغيل الذاتية من `data-sw*` الحاوية على DOM جاهزة. للمحتوى المضاف لاحقا، استخدام `refresh()` / `init()` / `autoInit()` لإعادة مسح الصفحة.
- يجب على `destroy()` إزالة كل المستمع والوقت والمراقب وإطار الرسوم المتحركة ومصدر WebGL الذي تم إنشاؤه. حيث تقوم المكتبة بتوثيقها، فإن `destroy()` غير فعالة ويمكن إعادة تشكيل العنصر بعد ذلك.

<a id="shared-dependency"></a>
### الإعتماد المشترك

- الملامح تأتي من `@bookklik/senangstart-icons`. شراء والمعرض نسخ الرموز القليلة التي يستخدمونها في المصدر الخاص بهم، و كيلن، واحد، فوتوبوت، جولة واللوحة البيضاء تعتمد على الحزمة أو حزمة. احتفظ بالخصة عند إضافة الرموز.

<a id="known-quirks"></a>
## المختلفات المعروفة

لا تخلع هذه إنها سلوكيات مُوثقة، وبعضها موجود فقط حتى يظل الكود القديم يعمل.

- **الخبرة** يقرأ صفات الشبكة وموقعها `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` و `data-swx-size` من 1.0.4. الكبار `data-swc-*` لا يزال يتم قراءة التكليف (مضيف Chatbot) للتوافق الخلفي. اكتب `data-swx-*` في علامة جديدة، وقراءة السياق قبل أن نفترض `data-swc-*` هذه الصفة تنتمي لـ (تشاتبوت)
- **اللوح البيضاء** يبدأ `SWW.init()`. الحروف الصغرى العالمية `sww` هو اسم مستعار `SWW` تم احتفاظها للشفرة القديمة
- **الصفر** يحدد العالم `SWZ` (المصنع) من 0.9.4، والصادرات `SWZ` كـ مستعار `SenangWebsZero`. مساحة الأسماء القديمة العالمية `swz` (`new swz.SenangWebsZero()`) لا يزال يعمل. ملفها الأخير هو `swz.umd.js`.
- **شراء** يخلق حالة مشتركة واحدة تلقائيًا. من 1.4.1، دعوة أساليبها من خلال `SWB` العالمية (`SWB.refresh()`, `SWB.addToCart()`، ...) والحصول على الحالة نفسها مع `SWB.getInstance()`. كما تم الكشف عن الحالة `window.swb`، كبيرا جدا `window.swb.refresh()` الشفرة لا تزال تعمل
- تسجل **Verse** مكون A-Frame `data-swv-player` ، الذي تقوم بتكوينه باستخدام نحو خاصية A-Frake ، وليس خصائص بيانات منفصلة.
- **جولة** و **الـ (تشاتبوت)** استخدم البناءات ذات المساحة الاسمية: `SWT.Tour` و `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## تنسيق SKILLS.md

كل مكتبة `SKILLS.md` تتبع نفس التخطيط، حتى يمكن للعملاء العثور على نفس المعلومات في نفس المكان.

1. **المادة الأمامية** مع بالضبط `name` (`senangwebs-<name>`), `description` (جملة واحدة) `version` (يجب أن يكون مساوياً) `package.json`) و `package`.
2. **Title**: `# SenangWebs <Name> (SW<Letter>)`
3. **`## Quick Reference`**: الرصاصات `Purpose`, `Entry` (المصدر: الملفات المنشورة) `Global`, `Types` (فقط عندما يتم إرسال الإعلانات) `Dependencies` (وقت التشغيل) و `Scripts` (كل نص في `package.json`، بالترتيب). إختياري `Node.js (development)` الرصاصة هي الأخيرة
4. **`## Workflow`**: يبدأ بـ "العمل من جذور المخبز. " إنه يطلق اسم مقدمة CSS ، وبشكل ضخم ، أي فحص بصري يحتاجه المكتبة. لا يحتوي على مسارات الملفات المحلية
5. **`## HTML Data Attributes`**: فقط عندما تقرأ المكتبة `data-sw<letter>-*` الصفات.
6. **`## JavaScript API`**، مع `###` الفرعيات مثل الأساليب والأحداث والخيارات أو دورة الحياة.
7. القسمات الخيارية الخاصة بالمكتبة مثل التحكم أو نموذج البيانات، وضعت هنا.
8. **`## Focus Areas`**، ثم **`## Implementation Guidance`**.
9. **`## Validation`** الأخير: كتلة قيود `bash` ، والملاحظات التي تقوم بها النصوص بتشغيل اختبارات الوحدة ، وهذه السطر النهائي:
   > اسأل المستخدم قبل تشغيل أي اختبارات وحدة، بما في ذلك النصوص التي تشغيلها، ما لم يسمح بذلك بالفعل في هذه الجلسة.

<a id="maintaining-this-index"></a>
## الحفاظ على هذا المؤشر

عند إضافة المكتبة أو إعادة تسميتها أو إلغائها:

1. إضافة أو تحديث صفها في [الكتالوج](#library-catalog)، مع فرع GitHub الصحيح، وفي [اختر حسب المهمة](#choose-by-task).
2. تأكد من أن المكتبة لديها `SKILLS.md` في الجذر الذي يتبع [SKILLS.md صيغة](#skillsmd-format).
3. احتفظ بأرقام الإصدارات في كل مكتبة خاصة `SKILLS.md`، ليس هنا، حتى لا يبتعد هذا المؤشر عن التاريخ.
