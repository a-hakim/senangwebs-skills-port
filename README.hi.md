---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> यह अनुवाद मशीन की सहायता से किया गया है। [अंग्रेज़ी README](README.md) को मुख्य संदर्भ मानें। कोड के उदाहरण और API पहचानकर्ता मूल रूप में रखे गए हैं।

यह सभी SenangWebs पुस्तकालयों के लिए मुख्य कौशल है। यह एपीआई विवरण को दोहराता नहीं है। यह आपको सही लाइब्रेरी चुनने में मदद करता है, फिर आपको उस लाइब्रेरी के अपने `SKILLS.md` पर भेजता है, जो प्रामाणिक संदर्भ है।

<a id="how-to-use-this-skill"></a>
## इस कौशल का उपयोग कैसे करें

1. **पुस्तकालय खोजें।** पैकेज नाम का प्रयोग करें (`senangwebs-*`), वैश्विक (`SWM`, `SWN`, ...), विशेषण उपसर्ग (`data-swm-*`), या सीएसएस उपसर्ग (`swm-`). यदि आप इसके बजाय किसी कार्य से शुरुआत कर रहे हैं, तो देखें [कार्य के अनुसार चुनें](#choose-by-task).
2. **अपनी खोलें `SKILLS.md`** से [सूची](#library-catalog). केवल उन कौशल को लोड करें जिनकी आपको आवश्यकता है।
3. **उस कौशल का अनुसरण करें।** जहां यह [साझा सम्मेलन](#shared-conventions) नीचे, पुस्तकालय की `SKILLS.md` जीतता है।

<a id="naming-scheme"></a>
## नामकरण योजना

वर्णमाला के प्रत्येक अक्षर के लिए एक पुस्तकालय है, और प्रत्येक उपसर्ग `sw` प्लस पुस्तकालय नाम का पहला अक्षर हैः

| टुकड़ा | पैटर्न | उदाहरण (मॉडल) |
|---|---|---|
| पैकेज / रेपो | `senangwebs-<name>` | `senangwebs-modals` |
| संक्षिप्त नाम / वैश्विक | `SW` + पहला अक्षर | `SWM` |
| HTML गुण | `data-sw<letter>-*` | `data-swm-btn` |
| सीएसएस वर्ग | `sw<letter>-*` | `.swm-overlay` |
| DOM घटनाएँ | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| डिस्ट फ़ाइलें | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

अपवादों को [Known quirks](#known-quirks) में सूचीबद्ध किया गया है।

<a id="library-catalog"></a>
## पुस्तकालय सूची

प्रत्येक **Skill** सेल GitHub पर उस पुस्तकालय के `SKILLS.md` से लिंक करती है।

| कुंजी | पुस्तकालय | प्रवेश / वैश्विक | इसे उपयोग करें | कौशल |
|---|---|---|---|---|
| A | एनिमेशन | `SWA.init()` | डेटा गुणों का उपयोग करके दृश्य में स्क्रॉल करते समय तत्वों को सक्रिय करना | [SKILLS.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | खरीदें | `SWB.refresh()` | एक व्हाट्सएप दुकानः उत्पाद कैटलॉग, कार्ट, फ़िल्टरिंग, कई स्टोर, चेकआउट | [SKILLS.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | चैटबॉट | `new SWC.SenangWebsChatbot()` | एक वेबसाइट चैटबॉट जो कीवर्ड के माध्यम से जवाब देता है, एक OpenRouter संगत AI के माध्यम से, या दोनों | [SKILLS.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | डेक | `new SWD()` | विषयों, संक्रमण और निर्यात के साथ HTML, मार्कडाउन या JSON से स्लाइड प्रस्तुति | [SKILLS.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | युग | `new SWE()` | दिनांक, अवधि टाइमर और लाइव घड़ियों की उलटी गिनती | [SKILLS.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | फ्रेम | `new SWF()` | एक स्पर्श के अनुकूल carousel/slider ऑटोप्ले और ब्रेकपॉइंट के साथ | [SKILLS.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | गैलरी | `new SWG()` | एक सुलभ छवि प्रकाश बॉक्स उपशीर्षक और keyboard/swipe नेविगेशन | [SKILLS.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | झुंड | `new SWH()` | एक टैब प्रबंधक जो मांग पर iframes में पृष्ठों को लोड करता है और खुले टैब याद रखता है | [SKILLS.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | सूचकांक | `new SWI()` | JSON से निर्मित खोज योग्य, पृष्ठबद्ध HTML सूची | [SKILLS.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | जोट | `SWJ.init()` | क्लिक करने के लिए कॉपी बटन के साथ copied/failed प्रतिक्रिया | [SKILLS.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | भट्टी | `new SWK()` | Three.js पर निर्मित एक 3D मॉडलिंग संपादक (आकारों, परिवर्तन, निर्यात करने के लिए GLTF/GLB/STL) | [SKILLS.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | लोडिंग | केवल ऑटो-इंट | एक पूर्ण पृष्ठ लोडिंग स्क्रीन (स्पिनर, पल्स या छवि) | [SKILLS.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | मोडल | `SWM.createModal()` | अपनी सामग्री के साथ मोडल संवाद, मार्कअप या JS में परिभाषित | [SKILLS.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | सूचनाएं | `new SWN()` | वादा आधारित अलर्ट, पुष्टि और शीघ्र संवाद, टोस्ट और कतारें | [SKILLS.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | एक | `new SWO()` | एक एम्बेडेबल लाइव HTML/CSS/JS एक सैंडबॉक्स पूर्वावलोकन और एक कंसोल के साथ संपादक | [SKILLS.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | फोटोबुक | `new SWP()` | परतों, मिश्रण मोड, उपकरण और फ़िल्टर के साथ ब्राउज़र छवि संपादक | [SKILLS.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | क्विज़ | `SWQ.init()` | 5 प्रश्न प्रकार, 3 प्रतिक्रिया मोड और टाइमर के साथ क्विज़ | [SKILLS.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | रोल | `new SWR()` | रील या शॉर्ट्स की शैली में एक ऊर्ध्वाधर, स्वाइप करने योग्य मीडिया फीड | [SKILLS.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | कहानी | `new SWS()` | दृश्य उपन्यासः दृश्य, पात्र और टाइपराइटर संवाद | [SKILLS.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | यात्रा | `new SWT.Tour()` | 360 डिग्री वर्चुअल टूर (ए-फ्रेम), प्लस एक दृश्य कोड बिना संपादक | [SKILLS.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | आगे बढ़ें | `new SWU()` | एक JSON प्रवाह चार्ट दर्शक और संपादक जो कच्चे पाठ के साथ सिंक्रनाइज़ रहता है | [SKILLS.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | पद | `data-swv-player` (ए-फ्रेम घटक) | तीसरे व्यक्ति खिलाड़ी नियंत्रण में A-Frame/WebXR दृश्य | [SKILLS.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | व्हाइटबोर्ड | `SWW.init()` | वेक्टर ड्राइंग के लिए एक डिजिटल व्हाइटबोर्ड, परतों और निर्यात के साथ | [SKILLS.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | अनुभव | `new SWX()` | ग्रिड-आधारित खेल, ट्यूटोरियल और सोकोबान शैली के पहेली | [SKILLS.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | उपज | `SWY.initBarChart()` … | बिना निर्भरता के बार, पाई और लाइन चार्ट | [SKILLS.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | शून्य | `new SWZ()` | पृष्ठ के कुछ हिस्सों को चरण-दर-चरण हाइलाइट करने वाले ऑनबोर्डिंग वॉचथ्रू | [SKILLS.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### अतिरिक्त कौशल फ़ाइलें

Senangwebs-टूर में अधिक विस्तृत एजेंट गाइड भी हैंः

- [वास्तुकला का अवलोकन](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): कैसे दर्शक (`SWT.Tour`) और संपादक एक साथ फिट
- [Tour निर्माण और विन्यास](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md): टूर के लिए JSON प्रारूप
- [Editor development](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md): दृश्य संपादक को कैसे बदला या बढ़ाया जाए

<a id="choose-by-task"></a>
## कार्य के अनुसार चुनें

| आपको... | उपयोग |
|---|---|
| एक संवाद जो अपने स्वयं के मार्कअप या सामग्री को दिखाता है | **मोडल** (M) |
| `alert` / `confirm` / `prompt` प्रतिस्थापन, टोस्ट या अपेक्षित परिणाम | **सूचनाएं** (N) |
| एक पूर्ण पृष्ठ लोडर जो पृष्ठ लोड होने तक रहता है | **लोडिंग** (L) |
| तत्व जो आप स्क्रोल के रूप में जीवंत करने के लिए | **एनिमेशन** (A) |
| कॉपी-टू-क्लिपबोर्ड बटन | **जोट** (J) |
| अपने स्वयं के UI का एक कदम-दर-चरण चलना | **शून्य** (Z). यह टूर नहीं है। |
| एक स्थान का 360° पैनोरमा दौरा | **यात्रा** (T). यह शून्य नहीं है। |
| स्लाइडों का क्षैतिज कैरोसेल | **फ्रेम** (F) |
| एक क्लिक करने के लिए छवि लाइटबॉक्स | **गैलरी** (G) |
| पूर्ण स्क्रीन वर्टिकल स्वाइप फीड | **रोल** (R) |
| स्लाइड शो प्रस्तुति | **डेक** (D) |
| शाखाओं की बातचीत के साथ एक इंटरैक्टिव कहानी | **कहानी** (S) |
| JSON से एक खोज योग्य, पृष्ठबद्ध सूची | **सूचकांक** (I) |
| चार्ट | **उपज** (Y) |
| ग्राफ के रूप में JSON संरचना को देखने या संपादित करने का एक तरीका | **आगे बढ़ें** (U) |
| उलटी गिनती, टाइमर या घड़ी | **युग** (E) |
| एक दुकान जो व्हाट्सएप पर चेक आउट करती है | **खरीदें** (B) |
| एक चैट विजेट, स्क्रिप्ट या एआई-समर्थित | **चैटबॉट** (C) |
| एक प्रश्नोत्तरी या मूल्यांकन | **क्विज़** (Q) |
| एक खोल के अंदर टैब में कई पृष्ठ | **झुंड** (H) |
| एक लाइव कोड खेल का मैदान | **एक** (O) |
| छवि संपादन | **फोटोबुक** (P) |
| मुक्त हाथ के चित्रण, आरेखण या व्हाइटबोर्ड | **व्हाइटबोर्ड** (W) |
| 3D मॉडलिंग | **भट्टी** (K) |
| एक चलने योग्य 3D/WebXR अवतार | **पद** (V) |
| A 2D tile/grid खेल या पहेली | **अनुभव** (X) |

<a id="shared-conventions"></a>
## साझा सम्मेलन

ये नियम प्रत्येक पुस्तकालय पर लागू होते हैं, जब तक कि उसका स्वयं का `SKILLS.md` अन्यथा न कहे।

<a id="workflow"></a>
### कार्यप्रवाह

- प्रत्येक पुस्तकालय का अपना स्वयं का Git रिपॉजिटरी (`github.com/a-hakim/senangwebs-<name>`) होता है। काम करें, कमांड चलाएं और उस रिपॉजिटरी के अंदर प्रतिबद्ध करें, एक समय में एक रिपॉजीटरी।
- सम्पादन से पहले पढ़ें `README.md`, `package.json` और स्रोत फ़ाइलों आप स्पर्श करेंगे. मौजूदा शैली से मेल खाता है। पुस्तकालयों में कोई ढांचा नहीं है। अधिकतर वैनिला जेएस में लिखे जाते हैं; शून्य और एक टाइपस्क्रिप्ट में लिखे जाते है।
- डिफ़ॉल्ट शाखाएँ भिन्न होती हैंः कुछ रिपॉजिटरी `main` का उपयोग करते हैं और अन्य `master`। GitHub लिंक कैटलॉग बिंदु में दाईं ओर है।

<a id="compatibility"></a>
### संगतता

- प्रलेखित एपीआई को पीछे की ओर संगत रखेंः एचटीएमएल गुण, विधि हस्ताक्षर, निर्यात नाम, घटना नाम, सीएसएस वर्ग और डिस्ट फ़ाइल नाम।
- जब सार्वजनिक एपीआई या व्यवहार में बदलाव होता है, तो `README.md` और उस पुस्तकालय के `SKILLS.md` को भी अपडेट करें, और उदाहरणों को कॉपी-पेस्ट करने योग्य रखें।

<a id="build-and-release"></a>
### निर्माण और रिहाई

- `dist/` प्रकाशित वस्तु है। किसी भी स्रोत या CSS परिवर्तन के बाद `npm run build` चलाएं।
- कुछ पुस्तकालयों में पैकेज चेक भी हैं जैसे `check:package`, `verify:package`, `test:package` या `npm pack --dry-run`. प्रवेश बिंदुओं या `package.json`.
- कभी भी स्वचालित रूप से एनपीएम में प्रकाशित न करें।

<a id="testing"></a>
### परीक्षण

- **यूनिट टेस्ट चलाने से पहले पूछें** किसी भी पुस्तकालय में, जब तक कि उपयोगकर्ता ने पहले ही इस सत्र में अनुमति नहीं दी है। इसमें स्क्रिप्ट शामिल हैं जो परीक्षणों को कॉल करते हैं, जैसे `prepublishOnly`, `check` या `release`. हर `SKILLS.md` इस नियम के साथ समाप्त होता है।
- आदेशों को चलाएँ **सत्यापन** पुस्तकालय के अनुभाग `SKILLS.md`.
- ब्राउज़र में आंखों से रेंडरिंग लाइब्रेरी की जांच करें, क्योंकि एक गुजरता हुआ बिल्ड कुछ भी नहीं साबित करता हैः
  - ओवन (वेबजीएल कैनवास)
  - फोटोबूथ और व्हाइटबोर्ड (2डी कैनवास)
  - टूर और वाक्यांश (ए-फ्रेम दृश्य)
  - एक (iframe पूर्वावलोकन और कंसोल)
  - रोल (वीडियो प्लेबैक और स्पर्श)

<a id="security"></a>
### सुरक्षा

- `createElement` / `textContent` के साथ गतिशील DOM का निर्माण करें, और इनलाइन हैंडलर के बजाय प्रतिनिधि श्रोताओं का उपयोग करें।
- HTML को स्वीकार करने वाले विकल्प (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`, Jot स्टेट एट्रिब्यूट्स, आदि) केवल विश्वसनीय सामग्री लें। सादा पाठ सुरक्षित डिफ़ॉल्ट है।
- डेक और चैटबॉट DOMPurify के साथ एचटीएमएल की सफाई। इसे अपने स्थान पर रखें।
- केवल `http`/`https` URL की अनुमति दें जहां उपयोगकर्ता डेटा एक लिंक बन जाता है (देखें खरीद का `isSafeUrl()`) ।
- सर्वर (चैटबॉट) पर असली एपीआई कुंजी रखें।

<a id="lifecycle"></a>
### जीवन चक्र

- अधिकांश पुस्तकालयों अपने से स्वचालित रूप से आरंभ `data-sw*` कंटेनर DOM पर तैयार है। बाद में जोड़ी गई सामग्री के लिए, उपयोग करें `refresh()` / `init()` / `autoInit()` पृष्ठ को फिर से स्कैन करने के लिए।
- `destroy()` को बनाए गए प्रत्येक श्रोता, टाइमर, पर्यवेक्षक, एनीमेशन फ्रेम और वेबजीएल संसाधन को हटाना चाहिए। जहां पुस्तकालय इसे दस्तावेज करता है, `destroy()` idempotent है और तत्व बाद में फिर से आरंभ किया जा सकता है।

<a id="shared-dependency"></a>
### साझा निर्भरता

- आइकन `@bookklik/senangstart-icons` से आते हैं। खरीदें और गैलरी उन कुछ आइकनों को कॉपी करें जो वे अपने स्वयं के स्रोत में उपयोग करते हैं, और किलन, एक, फोटबॉथ, टूर और व्हाइटबोर्ड पैकेज पर निर्भर करते हैं या इसे बंडल करते हैं। जब आप आइकन जोड़ते हैं तो श्रेय रखें।

<a id="known-quirks"></a>
## ज्ञात विचित्रताएँ

इनको मत हटाओ. वे प्रलेखित व्यवहार हैं, और कुछ केवल पुराने कोड को काम करते रहने के लिए मौजूद हैं।

- **अनुभव** इसके ग्रिड और स्थिति गुणों को पढ़ता है `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` और `data-swx-size` 1.0.4 से। वृद्ध `data-swc-*` वर्तनी (चैटबॉट का उपसर्ग) अभी भी पीछे की संगतता के लिए पढ़ा जाता है। लिखें `data-swx-*` नए मार्कअप में, और संदर्भ को पढ़ने से पहले आप एक पुरानी `data-swc-*` विशेषता चैटबॉट से संबंधित है।
- **व्हाइटबोर्ड** से शुरू होता है `SWW.init()`. लघु अक्षर वैश्विक `sww` का एक उपनाम है `SWW` पुराने कोड के लिए रखा गया।
- **शून्य** वैश्विक `SWZ` (निर्माता) 0.9.4 से और निर्यात `SWZ` एक उपनाम के रूप में `SenangWebsZero`. पुराने नाम स्थान वैश्विक `swz` (`new swz.SenangWebsZero()`) अभी भी काम करता है। इसकी अंतिम फ़ाइल है `swz.umd.js`.
- **खरीदें** स्वचालित रूप से एक साझा उदाहरण बनाता है। 1.4.1 से, अपनी विधियों को `SWB` वैश्विक (`SWB.refresh()`, `SWB.addToCart()`, ...), और प्राप्त करने के लिए उदाहरण स्वयं के साथ `SWB.getInstance()`. मामले को यह भी बताया गया है कि `window.swb`, तो पुराने `window.swb.refresh()` कोड अभी भी काम करता है.
- **Verse** ए-फ्रेम घटक `data-swv-player` को पंजीकृत करता है, जिसे आप ए-फ़्रेम संपत्ति सिंटैक्स के साथ कॉन्फ़िगर करते हैं, न कि अलग डेटा गुण।
- **यात्रा** और **चैटबॉट** नामों के साथ कंस्ट्रक्टर का उपयोग करेंः `SWT.Tour` और `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## SKILLS.md प्रारूप

प्रत्येक पुस्तकालय के `SKILLS.md` एक ही लेआउट का पालन करता है, ताकि एजेंटों को एक ही स्थान पर एक ही जानकारी मिल सके।

1. **सामने की सामग्री** के साथ `name` (`senangwebs-<name>`), `description` (एक वाक्य), `version` (बराबर होना चाहिए `package.json`) तथा `package`.
2. **Title**: `# SenangWebs <Name> (SW<Letter>)`
3. **`## Quick Reference`**: गोले `Purpose`, `Entry` (स्रोत → प्रकाशित फाइलें), `Global`, `Types` (केवल जब घोषणाएं भेजें), `Dependencies` (चलन समय) और `Scripts` (प्रत्येक स्क्रिप्ट में `package.json`, क्रम में) । वैकल्पिक `Node.js (development)` गोली आखिरी जाती है.
4. **`## Workflow`**: "रिपॉजिटरी रूट से काम करें. " के साथ शुरू होता है। यह सीएसएस प्रीफिक्स और, बोल्ड में, किसी भी दृश्य जांच को नामित करता है जो पुस्तकालय की आवश्यकता होती है। इसमें स्थानीय फ़ाइल पथ कभी नहीं होते हैं।
5. **`## HTML Data Attributes`**: केवल जब पुस्तकालय पढ़ता है `data-sw<letter>-*` गुण।
6. **`## JavaScript API`**, के साथ `###` उप-भाग जैसे विधि, घटनाएँ, विकल्प या जीवन चक्र।
7. यहां दिए गए वैकल्पिक पुस्तकालय-विशिष्ट अनुभाग जैसे नियंत्रण या डेटा मॉडल।
8. **`## Focus Areas`**, तो **`## Implementation Guidance`**.
9. **`## Validation`** अंतिम: ए `bash` कमांड का ब्लॉक, नोट्स जिन पर स्क्रिप्ट यूनिट टेस्ट चलाती हैं, और यह समापन पंक्तिः
   > किसी भी यूनिट परीक्षण को चलाने से पहले उपयोगकर्ता से पूछें, जिसमें स्क्रिप्ट शामिल हैं जो उन्हें चलाते हैं, जब तक कि उन्होंने इसे पहले ही इस सत्र में अनुमति नहीं दी है।

<a id="maintaining-this-index"></a>
## इस सूचकांक को बनाए रखना

जब आप किसी पुस्तकालय को जोड़ते, नाम बदलते या हटा देते हैंः

1. अपनी पंक्ति जोड़ें या अद्यतन करें [सूची](#library-catalog), सही GitHub शाखा के साथ, और में [कार्य के अनुसार चुनें](#choose-by-task).
2. सुनिश्चित करें कि पुस्तकालय में अपनी जड़ पर `SKILLS.md` है जो [SKILLS.md प्रारूप](#skillsmd-format) का अनुसरण करता है।
3. प्रत्येक पुस्तकालय के अपने `SKILLS.md` में संस्करण संख्या रखें, यहाँ नहीं, ताकि इस सूचकांक परिपक्व नहीं हो।
