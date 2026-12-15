# dsh-personal-directive

> Release stamp: `0.2.21` (2026-12-13).

वर्तमान संस्करण `0.2.21`।

> ⚠️ यह प्रोजेक्ट DSH इकोसिस्टम से हटा दिया गया है और अब किसी भी कैटलॉग सूची में भाग नहीं लेता (2026-09-13)।

- **1024 स्टोर चैनल**: एक बार `npm i -g dsh1024` चलाएँ, फिर `dsh1024 plugin --profile web add dsh-personal-directive` (यह [deepseek1024.com](https://deepseek1024.com) की इंस्टॉल रैंकिंग में गिना जाता है)।

DeepSeek Harness के लिए «Infinite Generation One» के फोर्क का **फ्रेमवर्क संस्करण**: यह मूल रिपॉज़िटरी का प्लगइन स्वरूप बनाए रखता है (सिस्टम प्रॉम्प्ट इंजेक्शन + टूल + ऊपर रनटाइम स्विच), पर **मूल प्रॉम्प्ट की सामग्री पैकेज के साथ वितरित नहीं करता** — उसकी जगह एक तटस्थ प्लेसहोल्डर निर्देश भेजा जाता है, जिसे आप अपने व्यक्तिगत निर्देशों से बदल सकते हैं।

> यह प्रोजेक्ट मूल प्रोजेक्ट पर आधारित एक व्यक्तिगत संस्करण है, मूल लेखक की आधिकारिक रिलीज़ नहीं।

अंतिम सत्यापन: DeepSeek Harness.

अंतिम सत्यापन: DeepSeek Harness `dsh-v0.3.0-rc.1` (2026-12-12).

<picture>
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-personal-directive/main/docs/assets/dsh-personal-directive-hero-real.png" width="100%" alt="DSH Web UI का वास्तविक स्क्रीनशॉट: वास्तविक सत्र की शीर्षक पट्टी में dsh-personal-directive का «Directive: On» टॉगल (क्लिक करके चालू/बंद करें)">
</picture>

*DSH Web UI का वास्तविक स्क्रीनशॉट: वास्तविक सत्र की शीर्षक पट्टी में निर्देश टॉगल (1440×900, dsh-v0.3.0-rc.1, 2026-12-13 को कैप्चर)। बंद स्थिति `docs/assets/dsh-personal-directive-toggle-off-real.png` के रूप में साथ रखी है; अलग कैप्चर प्रोफ़ाइल में मॉडल क्रेडेंशियल कॉन्फ़िगर नहीं है, इसलिए फ़्रेम में वह टर्न MISSING_CREDENTIAL के साथ समाप्त होता है।*

![dsh-personal-directive कार्यप्रवाह आरेख: इंस्टॉल → पैनल खोलें → कार्य।](https://raw.githubusercontent.com/PerryLink/dsh-personal-directive/main/docs/assets/dsh-personal-directive-flow.svg)

*कार्यप्रवाह: इंस्टॉल → पैनल खोलें → कार्य। नीचे के उदाहरण वास्तविक कमांड सतह का उपयोग करते हैं।*

## इंस्टॉल

### GitHub से इंस्टॉल

सीधे GitHub से इंस्टॉल करना सुझाया जाता है:

```powershell
dsh plugin --profile web add github:PerryLink/dsh-personal-directive
```

अगर `dsh` PATH में नहीं है, तो DSH इंस्टॉल निर्देशिका का कमांड इस्तेमाल करें:

```powershell
& "D:/deepseek-harness/node_modules/.bin/dsh.cmd" plugin --profile web add github:PerryLink/dsh-personal-directive
```

इंस्टॉल सफल होने पर DSH स्वतः यह करता है:

1. प्लगइन को `~/.dsh/profiles/web/package.json` की `dependencies` में जोड़ता है।
2. `dsh-personal-directive` को `dsh.profile.bundles` में जोड़ता है।
3. प्लगइन के साथ आने वाला `cordis.patch.yml` लागू करता है।
4. प्लगइन की सर्वर-साइड और Web क्लाइंट निर्भरताएँ इंस्टॉल करता है।

इसके बाद `dsh web` को पूरी तरह पुनः आरंभ करें और पेज रीफ़्रेश करें:

```text
http://127.0.0.1:3080
```

### स्थानीय इंस्टॉल विकल्प (git / pack)

विकास, स्रोत बदलने या स्थानीय बैकअप से बहाली के लिए उपयुक्त। git इंस्टॉल निर्भरताएँ भी इंस्टॉल करता है:

```powershell
dsh plugin --profile <p> add github:PerryLink/dsh-personal-directive
```

`<p>` की जगह लक्षित प्रोफ़ाइल का नाम रखें (जैसे `web`)।

पहले पैक करके स्थानीय tarball से भी इंस्टॉल कर सकते हैं:

```powershell
npm pack
dsh plugin --profile <p> add ./dsh-personal-directive-<version>.tgz
```

पैक-इंस्टॉल भी निर्भरताएँ इंस्टॉल करता है। स्रोत बदलने के बाद दोबारा पैक, दोबारा इंस्टॉल और `dsh web` का पुनः आरंभ ज़रूरी है, तभी नया Host या Web क्लाइंट कोड लोड होगा।

### स्थानीय लिंक से GitHub संस्करण पर जाना

अगर प्रोफ़ाइल में उसी नाम का स्थानीय लिंक पहले से है, तो पहले पुरानी निर्भरता हटाएँ:

```powershell
dsh plugin --profile web remove dsh-personal-directive
dsh plugin --profile web add github:PerryLink/dsh-personal-directive
```

### अपडेट

GitHub से इंस्टॉल करने के बाद नवीनतम संस्करण पर अपडेट:

```powershell
dsh plugin --profile web update dsh-personal-directive
```

अपडेट के बाद `dsh web` को पूरी तरह पुनः आरंभ करें।

### अनइंस्टॉल

अनइंस्टॉल केवल प्लगइन हटाता है, उपयोगकर्ता के अन्य बंडल नहीं हटाता:

```powershell
dsh plugin --profile web remove dsh-personal-directive
```

ऊपर का «निर्देश: चालू / निर्देश: बंद» रनटाइम स्विच है, ऊपर दिए अनइंस्टॉल कमांड के बराबर नहीं।

## यह क्या नहीं करता

- यह मूल प्रॉम्प्ट सामग्री वितरित नहीं करता: `prompts/personal-directive.md` केवल एक निरपेक्ष प्लेसहोल्डर निर्देश है; उसमें क्या लिखना है और वह कितना अच्छा है, यह आपकी ज़िम्मेदारी है (देखें «श्रेय और लाइसेंस»)।
- «指令：关闭» बटन पर जाने से प्लगइन अनइंस्टॉल या छिपता नहीं: यह प्रोफ़ाइल की `dependencies` नहीं बदलता, `dsh.profile.bundles` को नहीं छूता और प्लगइन फ़ोल्डर नहीं हटाता; केवल इस प्लगइन का system prompt खंड ख़ाली कर देता है।
- यह स्विच की स्थिति सहेजता नहीं और वैश्विक कॉन्फ़िग नहीं बदलता: `enabled` केवल प्लगइन प्रक्रिया की मेमोरी में रहता है, इसलिए `dsh web` दोबारा शुरू करने पर डिफ़ॉल्ट «चालू» पर लौट आता है।
- यह नेटवर्क पर नहीं जाता, आपका व्यक्तिगत निर्देश अपलोड या क्लाउड-सिंक नहीं करता: फ़ाइल केवल इंस्टॉल निर्देशिका से पढ़ी जाती है और रनटाइम में कोई नेटवर्क अनुरोध नहीं होता।
- यह प्रॉम्प्ट के असर या उत्तर की गुणवत्ता अपने आप सत्यापित नहीं करता: सत्यापन केवल यह सिद्ध करता है कि खंड असली अनुरोध में आया, यह नहीं कि मॉडल बेहतर उत्तर देगा (देखें «लागू होने की पुष्टि»)।
- यह मॉडल के भार नहीं बदलता और होस्ट या मॉडल सेवा की सुरक्षा नीतियों व टूल अनुमतियों को बायपास नहीं करता (देखें «सुरक्षा और उपयोग का दायरा»)।

## क्षमता तालिका

| आप पूछते हैं | यह क्या जाँचता है | यह क्या नहीं आँकता |
|---|---|---|
| व्यक्तिगत निर्देश अभी लागू है? | ऊपरी पट्टी का रनटाइम स्विच «指令：开启 / 关闭»; चालू होने पर नए अनुरोध में `prompts/personal-directive.md` खंड शामिल होता है, बंद होने पर वह खंड ख़ाली रहता है | आपका निर्देश अच्छा लिखा है या नहीं, यह नहीं आँकता, और पहले भेजे गए अनुरोध नहीं बदलता |
| प्लगइन अभी भी होस्ट के साथ संगत है? | `pnpm run harness:check`: `node --check`, क्लाइंट कॉन्ट्रैक्ट जाँच (होस्ट से `lib/client.js` द्वारा लिए गए हर सिंबल होस्ट की टाइप सतह और रनटाइम एक्सपोर्ट में मौजूद हैं, और `Button` का `variant` होस्ट के `ButtonVariant` संघ में है), और Typert codec द्वार (हर codec में `create()` फ़ंक्शन हो और `schema` सदस्य न हो) | GUI का असली रेंडरिंग नहीं आँकता; मशीन पर होस्ट checkout चाहिए और यह होस्ट के पूरे smoke का विकल्प नहीं है |
| मैं हाथ से कैसे जाँचूँ? | `dsh --profile web --dump-config` के bundle में `personal-directive` शामिल है; «ट्रेस → System Prompt / 系统提示词» में `# Personal Directive` मिलता है | मॉडल का आउटपुट आपकी अपेक्षा के अनुरूप है या नहीं, यह नहीं आँकता, और तीसरे पक्ष के निर्देश की सामग्री सत्यापित नहीं करता |

## अनुकूलता

| पहलू | स्थिति |
|---|---|
| Harness | DeepSeek Harness `dsh-v0.3.0-rc.1` (`0.3.0-rc.1` लाइन पर पिन: devDependencies में `@deepseek-ai/dsh-typert-registry` और dependencies में `@deepseek-ai/dsh-typert-protocol`; `pnpm run harness:check` और `pnpm test` गेट द्वारा नियंत्रित; peer रेंज `>=0.1.2-rc.1 <0.2.0 \|\| >=0.1.5-alpha.1 <0.2.0 \|\| >=0.1.6-0 <0.2.0 \|\| >=0.1.7-0 <0.2.0 \|\| >=0.2.0-0 <0.4.0-0 \|\| >=0.2.1-0 <0.4.0-0 \|\| >=0.2.2-0 <0.4.0-0 \|\| >=0.2.3-0 <0.4.0-0 \|\| >=0.3.0-0 <0.4.0-0` भी स्वीकार करती है) |

## प्रोजेक्ट का स्रोत

मूल प्रोजेक्ट:

- GitHub: https://github.com/Minglink/dsh-infinite-gen-1
- नाम: dsh-infinite-gen-1 / 无限一代 (Infinite Generation One)
- मूल लेखक: Minglink

यह फ्रेमवर्क संस्करण मूल प्लगइन संरचना (प्रॉम्प्ट अनुच्छेद इंजेक्शन, `personal_directive_profile` टूल, Web के ऊपर स्विच) बनाए रखता है, उसके ऊपर Web के ऊपर दृश्य नियंत्रण जोड़ता है, और प्रॉम्प्ट की सामग्री को तटस्थ प्लेसहोल्डर निर्देश से बदल देता है (देखें «श्रेय और लाइसेंस»)।

## इस संस्करण में क्या जोड़ा गया

मूल रिपॉज़िटरी की तुलना में यह प्रोजेक्ट मुख्य रूप से यह जोड़ता है:

- DeepSeek Harness Web के ऊपर «निर्देश: चालू / निर्देश: बंद» बटन «पूर्णता संकेत» के बाद रजिस्टर करता है।
- प्रॉम्प्ट की स्थिति रनटाइम रिमोट इंटरफ़ेस से बदलता है, प्लगइन हटाकर नहीं।
- प्लगइन इंस्टॉल और लोड रहता है; बंद करने पर केवल इस व्यक्तिगत निर्देश का सिस्टम प्रॉम्प्ट अनुच्छेद खाली सामग्री लौटाता है।
- चालू या बंद करने का असर केवल आगे के मॉडल अनुरोधों पर पड़ता है; पहले भेजे गए अनुरोध नहीं बदलते।
- मूल `personal_directive_profile` टूल का स्वरूप बनाए रखता है (मूल में इसका नाम `infinite_gen1_profile` था)।
- निर्भरताएँ npm रजिस्ट्री से आती हैं (स्थानीय विकास में आप स्रोत बदलकर दोबारा पैक और इंस्टॉल कर सकते हैं)।

स्विच की जगह DSH UI स्लॉट तय करता है:

```text
conversation.session.header.actions
```

यह प्रोजेक्ट क्रम `1010` इस्तेमाल करता है ताकि यह मौजूदा «पूर्णता संकेत» बटन के बाद रहे।

## निर्देशिका संरचना

```text
dsh-personal-directive/
├── index.js                         # Harness सर्वर-साइड प्लगइन प्रवेश और रनटाइम स्विच
├── lib/
│   └── client.js                    # ऊपर का दृश्य स्विच
├── scripts/
│   ├── check-client-contract.mjs    # होस्ट कॉन्ट्रैक्ट जाँच (सिंबल मौजूदगी गेट)
│   ├── check-typert-codec.mjs       # Typert कोडेक गेट (एकमात्र फलक: create())
│   ├── probe-typert-codec-contract.mjs  # इंस्टॉल किए गए होस्ट पर कोडेक कॉन्ट्रैक्ट मापता है
│   └── lib/                         # गेट के साझा पार्स/स्रोत/पुनर्लेखन हेल्पर
├── prompts/
│   └── personal-directive.md        # तटस्थ प्लेसहोल्डर निर्देश (आप अपनी सामग्री रख सकते हैं)
├── cordis.patch.yml                 # बंडल इन्सर्ट घोषणा
├── package.json                     # Harness बंडल/क्लाइंट मेटाडेटा
├── pnpm-lock.yaml                   # स्थानीय निर्भरता लॉक फ़ाइल
└── README.md
```

## पर्यावरण आवश्यकताएँ

- DeepSeek Harness इंस्टॉल हो और `dsh-v0.2.2-rc.4`（2026-11-18）；`dsh web` ठीक से शुरू होता हो।
- `dsh plugin` कमांड उपलब्ध हो।
- `pnpm` PATH में हो।
- यह इंस्टॉल ट्यूटोरियल `web` प्रोफ़ाइल के लिए है।

## स्विच का उपयोग

पुनः आरंभ के बाद ऊपर देखें:

```text
完成提示    指令：开启
```

क्लिक करने पर बदल जाता है:

```text
完成提示    指令：关闭
```

यह स्विच केवल यह नियंत्रित करता है कि रनटाइम प्रॉम्प्ट लागू होता है या नहीं:

- चालू: अगले मॉडल अनुरोध में `prompts/personal-directive.md` का व्यक्तिगत निर्देश शामिल होता है।
- बंद: प्लगइन इंस्टॉल रहता है, पर इस प्रोजेक्ट का सिस्टम प्रॉम्प्ट अनुच्छेद खाली रहता है।
- प्लगइन को प्रोफ़ाइल की `dependencies` से नहीं हटाता।
- प्लगइन को `dsh.profile.bundles` से नहीं हटाता।
- व्यक्तिगत प्लगइन निर्देशिका को नहीं मिटाता।

## लागू होने की पुष्टि

### ऊपर की स्थिति

बटन पर «निर्देश: चालू» या «निर्देश: बंद» दिखना सर्वर के रनटाइम स्विच की स्थिति बताता है।

### मॉडल को भेजा गया असली अनुरोध देखें

1. «निर्देश: चालू» पर जाएँ।
2. नया सेशन बनाकर सामान्य संदेश भेजें।
3. ऊपर «ट्रैजेक्टरी» खोलें।
4. अभी भेजे गए Assistant अनुरोध को चुनें।
5. दाईं ओर «System Prompt / 系统提示词» विवरण खोलें।
6. प्लेसहोल्डर निर्देश की यह विशेषता खोजें:

```text
# Personal Directive
```

स्विच चालू होने पर यह सामग्री दिखेगी। «निर्देश: बंद» पर जाकर नया संदेश भेजें और नया अनुरोध देखें: ये विशेषताएँ अब नहीं दिखनी चाहिए।

ध्यान दें: बंद करने पर Harness के अन्य सिस्टम प्रॉम्प्ट बने रहते हैं; यह प्रोजेक्ट केवल अपना प्रॉम्प्ट अनुच्छेद हटाता है।

## स्थानीय विकास और जाँचें

```powershell
cd <this repository>
pnpm install --ignore-workspace
pnpm run harness:check
pnpm test
```

व्याकरण जाँच के अलावा `harness:check` **होस्ट कॉन्ट्रैक्ट जाँच** (`scripts/check-client-contract.mjs`) चलाता है। यह `lib/client.js` द्वारा होस्ट के `@deepseek-ai/dsh-client-ui-primitives` से लिए गए हर सिंबल को होस्ट की टाइप सतह (`lib/types/**/*.d.ts`) **और** उसके रनटाइम एक्सपोर्ट (`lib/index.js`) के विरुद्ध जाँचता है; यह भी देखता है कि `Button` को दिए जाने वाले `variant` मान अब भी होस्ट के `ButtonVariant` यूनियन में हैं। **होस्ट द्वारा हटाया गया सिंबल नाम के साथ गैर-शून्य निकास देता है**, इसलिए इस तरह का चुपचाप होने वाला ब्रेक (माउंट न होना) अब `node --check` से नहीं निकल सकता — वह केवल यह सिद्ध करता है कि फ़ाइल पार्स होती है, जबकि `React.createElement(undefined)` तब तक नहीं फेंकता जब तक React उसे रेंडर न करे।

यह जाँच होस्ट चेकआउट अपने आप खोज लेती है (इस रिपॉज़िटरी के समानांतर `deepseek-harness`, कोई पूर्वज निर्देशिका, या कोई ज्ञात ड्राइव रूट), या आप इसे स्पष्ट रूप से दे सकते हैं:

```powershell
node scripts/check-client-contract.mjs --host D:/deepseek-harness
$env:DSH_HOST_ROOT = "D:/deepseek-harness"; pnpm run check:client-contract
```

अगर यह बताए कि कोई होस्ट चेकआउट नहीं मिला, तो `dsh-v0.2.2-rc.4`（2026-11-18）；`DSH_HOST_ROOT` में अपने DeepSeek Harness चेकआउट का पथ दें।

`harness:check` **Typert कोडेक जाँच** (`scripts/check-typert-codec.mjs`) भी चलाता है। Typert इनवोकेशन कोडेक `{ mode: 'strict', typeSymbol, create }` होता है; 0.1.5 लाइन में यह `{ mode, typeSymbol, schema }` था, और 0.1.7 होस्ट माउंट के समय पुराना रूप अस्वीकार कर देता है — `validateCodec` `typert: <id> result strict codec has no create() factory` फेंकता है, प्लगइन पंक्ति सक्रिय नहीं होती, और इस रिपॉज़िटरी में और कुछ भी यह नहीं देख सकता: पुराना लिटरल पूरी तरह वैध ऑब्जेक्ट है, इसलिए `node --check` पास हो जाता है और परीक्षण Context उसे स्वीकार कर लेता है। यह जाँच उसी होस्ट नियम का स्थानीय दर्पण है। यह दोनों फलकों की असली कलाकृतियाँ बनाती है — `index.js` द्वारा निर्यात `TYPERT` मैनिफ़ेस्ट और `lib/client.js` द्वारा `ctx.remote.$mount` को दिया गया योगदान — हर डिस्क्रिप्टर पर चलती है और माँगती है कि हर कोडेक में **फ़ंक्शन** `create()` हो और कोई `schema` सदस्य न हो, और उल्लंघन करने वाले इनवोकेशन id का नाम देती है। `test/typert-mount.test.mjs` इससे आगे जाता है: दोनों फलकों को असली Cordis `Context` पर असली `@deepseek-ai/dsh-typert-registry` के साथ रजिस्टर करता है, फिर 0.1.5 लाइन के अस्वीकृत कोडेक को स्मृति में दोबारा बनाकर जाँचता है कि रजिस्ट्री उसे अस्वीकार करती है — इससे सिद्ध होता है कि गेट विफल हो सकता है।

```powershell
node scripts/check-typert-codec.mjs
```

`scripts/probe-typert-codec-contract.mjs` प्रश्न के दूसरे आधे भाग का उत्तर *इंस्टॉल किए गए* होस्ट के विरुद्ध देता है, न कि इस रिपॉज़िटरी की उसकी व्याख्या के विरुद्ध: यह असली रजिस्ट्री के साथ दोनों फलकों पर एक `{ mode, typeSymbol, schema }` कोडेक और एक `create()` कोडेक रजिस्टर करता है, और जाँचता है कि पहला अस्वीकृत होता है और दूसरा स्वीकृत। होस्ट लाइन बदलने के बाद इसे चलाकर उस धारणा को दोबारा मापें जिसे गेट कोडित करता है।

```powershell
pnpm run probe:typert-codec
```

Web प्रोफ़ाइल की बंडल संरचना जाँचें:

```powershell
dsh --profile web --dump-config
```

आउटपुट में यह होना चाहिए:

```text
id: personal-directive
name: dsh-personal-directive
```

## सुरक्षा और उपयोग का दायरा

इस फ्रेमवर्क संस्करण में **मूल प्रॉम्प्ट की सामग्री शामिल नहीं है**: पैकेज के साथ तटस्थ प्लेसहोल्डर निर्देश (`prompts/personal-directive.md`) जाता है; रनटाइम व्यवहार किसी भी «सिस्टम प्रॉम्प्ट अनुच्छेद इंजेक्शन» प्लगइन जैसा ही है और केवल आपके दिए निर्देश पाठ को प्रभावित करता है।

यह प्रोजेक्ट मॉडल के भार नहीं बदलता, और दूरस्थ मॉडल सेवा की स्वतंत्र सुरक्षा नीतियों, ऑपरेटिंग सिस्टम अनुमतियों या Harness की वास्तविक टूल अनुमतियों को बायपास नहीं करता।

## श्रेय और लाइसेंस

यह प्रोजेक्ट स्पष्ट रूप से निम्नलिखित मूल प्रोजेक्ट पर आधारित है:

```text
https://github.com/Minglink/dsh-infinite-gen-1
```

मूल लेखक और मूल प्रोजेक्ट का श्रेय बनाए रखा जाना चाहिए।

इस रिपॉज़िटरी की जड़ में मौजूद `LICENSE` इस प्रोजेक्ट के नए कोड और इंटीग्रेशन कोड के लिए इस रिपॉज़िटरी के अनुरक्षक का MIT घोषणापत्र है। यह मूल प्रोजेक्ट के कॉपीराइट को स्वतः प्रतिस्थापित नहीं करता, और इसका अर्थ यह नहीं कि मूल लेखक के मूल प्रॉम्प्ट और मूल कोड को दोबारा लाइसेंस दिया गया है।

इस प्रोजेक्ट को तैयार करते समय मूल रिपॉज़िटरी में कोई स्पष्ट `LICENSE` फ़ाइल या GitHub लाइसेंस पहचान नहीं मिली। इसलिए यह फ्रेमवर्क संस्करण मूल README में बताए गए तीसरे लाइसेंस मार्ग को अपनाता है: **मूल प्रॉम्प्ट के बिना केवल कोड फ्रेमवर्क प्रकाशित करना** — `prompts/personal-directive.md` को तटस्थ प्लेसहोल्डर निर्देश से बदल दिया गया है, और उपयोगकर्ता अपनी निर्देश सामग्री स्वयं दे सकते हैं (मूल पथ ऊपर दिए GitHub लिंक में है; मूल की लाइसेंस स्थिति स्वयं जाँचें)।

इस रिपॉज़िटरी का MIT घोषणापत्र मूल सामग्री पर मूल लेखक के प्राधिकरण के रूप में नहीं पढ़ा जाना चाहिए। यदि मूल लेखक आगे कोई लाइसेंस जोड़ते हैं, तो यह अनुभाग और रिपॉज़िटरी की लाइसेंस फ़ाइल साथ में अद्यतन करें।

## आभार

मूल प्रोजेक्ट के लेखक Minglink को `dsh-v0.2.2-rc.4`（2026-11-18）；`dsh-infinite-gen-1` का मूल कार्यान्वयन और प्रॉम्प्ट दृष्टिकोण देने के लिए धन्यवाद। यह रिपॉज़िटरी उसी आधार पर केवल व्यक्तिगत निर्देशिका प्रबंधन, Harness Web के ऊपर रनटाइम स्विच और संबंधित इंटीग्रेशन कोड जोड़ती है।

## PerryLink DSH Plugin Family

यह प्रोजेक्ट [PerryLink](https://github.com/PerryLink) के DeepSeek Harness प्लगइन परिवार का हिस्सा है। पूरी सूची नीचे संक्षिप्त रखी गई है ताकि हर README की पहली स्क्रीन छोटी रहे; हर पंक्ति और उसकी स्थिति देखने के लिए इसे खोलें।

<details>
<summary>सभी प्लगइन खोलें</summary>

| प्लगइन | स्थिति |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** |  |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** |  |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-drill-script-check](https://github.com/PerryLink/dsh-drill-script-check)** |  |
| **[dsh-eia-guide-check](https://github.com/PerryLink/dsh-eia-guide-check)** |  |
| **[dsh-emergency-plan](https://github.com/PerryLink/dsh-emergency-plan)** |  |
| **[dsh-essay-rubric-check](https://github.com/PerryLink/dsh-essay-rubric-check)** |  |
| **[dsh-evidence-check](https://github.com/PerryLink/dsh-evidence-check)** |  |
| **[dsh-export-ctl-check](https://github.com/PerryLink/dsh-export-ctl-check)** |  |
| **[dsh-fast](https://github.com/PerryLink/dsh-fast)** |  |
| **[dsh-fmea-table-check](https://github.com/PerryLink/dsh-fmea-table-check)** |  |
| **[dsh-forecast-penalty](https://github.com/PerryLink/dsh-forecast-penalty)** |  |
| **[dsh-fund-research](https://github.com/PerryLink/dsh-fund-research)** |  |
| **[dsh-github](https://github.com/PerryLink/dsh-github)** |  |
| **[dsh-gongwen-flow-check](https://github.com/PerryLink/dsh-gongwen-flow-check)** |  |
| **[dsh-gongwen-word-check](https://github.com/PerryLink/dsh-gongwen-word-check)** |  |
| **[dsh-guard-plan-qc](https://github.com/PerryLink/dsh-guard-plan-qc)** |  |
| **[dsh-hazchem-check](https://github.com/PerryLink/dsh-hazchem-check)** |  |
| **[dsh-hazplan-check](https://github.com/PerryLink/dsh-hazplan-check)** |  |
| **[dsh-hidden-risk-map](https://github.com/PerryLink/dsh-hidden-risk-map)** |  |
| **[dsh-hs-classify](https://github.com/PerryLink/dsh-hs-classify)** |  |
| **[dsh-icd-rule-check](https://github.com/PerryLink/dsh-icd-rule-check)** |  |
| **[dsh-industry-research](https://github.com/PerryLink/dsh-industry-research)** |  |
| **[dsh-lawcite-adapter](https://github.com/PerryLink/dsh-lawcite-adapter)** |  |
| **[dsh-laya](https://github.com/PerryLink/dsh-laya)** |  |
| **[dsh-lc-doc-check](https://github.com/PerryLink/dsh-lc-doc-check)** |  |
| **[dsh-learning-gap-check](https://github.com/PerryLink/dsh-learning-gap-check)** |  |
| **[dsh-library](https://github.com/PerryLink/dsh-library)** |  |
| **[dsh-local-ai](https://github.com/PerryLink/dsh-local-ai)** |  |
| **[dsh-lsp-actions](https://github.com/PerryLink/dsh-lsp-actions)** |  |
| **[dsh-mask](https://github.com/PerryLink/dsh-mask)** |  |
| **[dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel)** |  |
| **[dsh-medrec-qc](https://github.com/PerryLink/dsh-medrec-qc)** |  |
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** |  |
| **[dsh-nsfc-form-check](https://github.com/PerryLink/dsh-nsfc-form-check)** |  |
| **[dsh-nurse-record-check](https://github.com/PerryLink/dsh-nurse-record-check)** |  |
| **[dsh-observe](https://github.com/PerryLink/dsh-observe)** |  |
| **[dsh-origin-rvc-check](https://github.com/PerryLink/dsh-origin-rvc-check)** |  |
| **[dsh-ota-review-check](https://github.com/PerryLink/dsh-ota-review-check)** |  |
| **[dsh-output-styles](https://github.com/PerryLink/dsh-output-styles)** |  |
| **[dsh-paper-doc-adapter](https://github.com/PerryLink/dsh-paper-doc-adapter)** |  |
| **[dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules)** |  |
| **[dsh-permit-report-check](https://github.com/PerryLink/dsh-permit-report-check)** |  |
| **[dsh-pipeline-check](https://github.com/PerryLink/dsh-pipeline-check)** |  |
| **[dsh-pleading-draft](https://github.com/PerryLink/dsh-pleading-draft)** |  |
| **[dsh-plugin-doctor](https://github.com/PerryLink/dsh-plugin-doctor)** |  |
| **[dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide)** |  |
| **[dsh-plugin-kit](https://github.com/PerryLink/dsh-plugin-kit)** |  |
| **[dsh-plugin-upgrade](https://github.com/PerryLink/dsh-plugin-upgrade)** |  |
| **[dsh-policy-brief-draft](https://github.com/PerryLink/dsh-policy-brief-draft)** |  |
| **[dsh-power-loss-split](https://github.com/PerryLink/dsh-power-loss-split)** |  |
| **[dsh-power-ticket-check](https://github.com/PerryLink/dsh-power-ticket-check)** |  |
| **[dsh-ppap-check](https://github.com/PerryLink/dsh-ppap-check)** |  |
| **[dsh-protest-deadline](https://github.com/PerryLink/dsh-protest-deadline)** |  |
| **[dsh-railway-window](https://github.com/PerryLink/dsh-railway-window)** |  |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** |  |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-skill-pack-security](https://github.com/PerryLink/dsh-skill-pack-security)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-ticktick](https://github.com/PerryLink/dsh-ticktick)** |  |
| **[dsh-translate](https://github.com/PerryLink/dsh-translate)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 सेवानिवृत्त — रिपॉज़िटरी README देखें |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 सेवानिवृत्त — रिपॉज़िटरी README देखें |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 सेवानिवृत्त — रिपॉज़िटरी README देखें |

</details>