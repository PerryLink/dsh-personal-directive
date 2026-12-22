# dsh-personal-directive

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

[English](README-en.md) | [简体中文](README.md) | हिन्दी

**DeepSeek Harness के लिए रिपॉजिटरी प्रॉम्प्ट प्लगइन फ़्रेमवर्क जिसमें शीर्ष बार में लाइव सक्षम/अक्षम स्विच और एक तटस्थ प्लेसहोल्डर निर्देश शामिल है जिसे आप अपने स्वयं के निर्देश से बदल सकते हैं।**

> ⚠️ **वापसी सूचना (`2026-09-13`)**: यह प्रोजेक्ट DSH इकोसिस्टम से वापस ले लिया गया है और अब किसी भी कैटलॉग सूची में शामिल नहीं है। यह [`Minglink/dsh-infinite-gen-1`](https://github.com/Minglink/dsh-infinite-gen-1) का एक स्वतंत्र फ़्रेमवर्क-संस्करण व्युत्पन्न है जो मूल अपस्ट्रीम प्रॉम्प्ट टेक्स्ट नहीं भेजता है।

![dsh-personal-directive live toggle in the DeepSeek Harness Web UI title bar](docs/assets/dsh-personal-directive-hero-real.png)

<!-- automd:compat -->
DSH `>=0.3.0-rc.4 <0.4.0-0` · Node `>=24.9.0 <25` · Apache-2.0 · Web title-bar toggle
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm कुल डाउनलोड: **3,489** (2026-09-03 से 2026-12-21, [आधिकारिक API](https://api.npmjs.org/downloads/point/2026-09-03:2026-12-21/dsh-personal-directive); npm आधिकारिक गणना, CI/मिरर/बॉट सहित)
<!-- /automd:npm-downloads -->

## अवलोकन

`dsh-personal-directive` सिस्टम-प्रॉम्प्ट निर्देश इंजेक्शन, `personal_directive_profile` टूल और लाइव Web UI टाइटल-बार टॉगल के लिए प्लगइन संरचना प्रदान करता है, जबकि अपस्ट्रीम प्रॉम्प्ट टेक्स्ट को एक तटस्थ प्लेसहोल्डर (`prompts/personal-directive.md`) से बदल देता है जिसे आप स्थानीय रूप से कस्टमाइज़ करते हैं।

टाइटल-बार बटन को टॉगल करने से प्लगइन को अनइंस्टॉल किए बिना या प्रोफ़ाइल कॉन्फ़िगरेशन बदले बिना रनटाइम API पर वास्तविक समय में इंजेक्शन चालू या बंद हो जाता है।

## त्वरित शुरुआत

GitHub से अपने `web` प्रोफ़ाइल में इंस्टॉल करें:

```powershell
dsh plugin --profile web add github:PerryLink/dsh-personal-directive
```

`dsh web` को पूरी तरह से पुनरारंभ करें और `http://127.0.0.1:3080` खोलें। टॉगल सत्र हेडर बार में दिखाई देता है; अपना स्वयं का निर्देश इंजेक्ट करने के लिए अपने स्थानीय चेकआउट में `prompts/personal-directive.md` को कस्टमाइज़ करें।

## मुख्य क्षमताएँ

- **लाइव वेब टाइटल-बार टॉगल**: रनटाइम पर निर्देश इंजेक्शन चालू या बंद करने के लिए `conversation.session.header.actions` (क्रम `1010`) में माउंट होता है।
- **गैर-विनाशकारी अक्षमीकरण**: बंद करने पर प्लगइन इंस्टॉल रहता है और प्रोफ़ाइल मैनिफ़ेस्ट अपरिवर्तित रहते हैं जबकि अगले टर्न के लिए एक खाली प्रॉम्प्ट अनुभाग उत्सर्जित होता है।
- **तटस्थ प्लेसहोल्डर फ़्रेमवर्क**: अपस्ट्रीम प्रॉम्प्ट सामग्री के बिना एक तटस्थ `prompts/personal-directive.md` भेजता है।
- **प्रोफ़ाइल निरीक्षण टूल**: `personal_directive_profile` (`infinite_gen1_profile` का फ़्रेमवर्क-संस्करण समकक्ष) पंजीकृत करता है।
- **होस्ट कॉन्ट्रैक्ट और Typert गेट्स**: होस्ट UI सिंबल एक्सपोर्ट और Typert कोडेक अनुपालन सत्यापित करने के लिए `pnpm run harness:check` शामिल है।

## यह कैसे काम करता है

![dsh-personal-directive workflow diagram](docs/assets/dsh-personal-directive-flow.svg)

1. **सर्वर और क्लाइंट पंजीकरण**: `index.js` प्रॉम्प्ट-अनुभाग असेंबली और इन-मेमोरी `enabled` स्थिति प्रबंधित करता है; `lib/client.js` हेडर-बार टॉगल बटन माउंट करता है।
2. **रनटाइम स्थिति टॉगल**: बटन पर क्लिक करने से रनटाइम एंडपॉइंट के माध्यम से इन-मेमोरी स्थिति पलट जाती है ताकि बाद के मॉडल टर्न `prompts/personal-directive.md` को शामिल करें या छोड़ दें।
3. **कॉन्ट्रैक्ट जाँच**: `scripts/check-client-contract.mjs` और `scripts/check-typert-codec.mjs` लक्षित DSH होस्ट संस्करण के साथ संगतता मान्य करते हैं।

## कमांड, टूल और UI

| सतह | नाम | उद्देश्य |
| --- | --- | --- |
| Web UI बटन | टाइटल-बार निर्देश टॉगल | प्रॉम्प्ट इंजेक्शन टॉगल करने के लिए `conversation.session.header.actions` (क्रम `1010`) पर माउंट किया गया |
| एजेंट टूल | `personal_directive_profile` | सक्रिय निर्देश प्रोफ़ाइल मेटाडेटा उजागर करता है |
| सत्यापन CLI | `pnpm run harness:check` | सिंटैक्स, होस्ट क्लाइंट-कॉन्ट्रैक्ट और Typert कोडेक गेट्स चलाता है |

पूर्ण विवरण के लिए [docs/configuration.md](docs/configuration.md) देखें।

## कॉन्फ़िगरेशन

किसी Schemastery कॉन्फ़िगरेशन कुंजी की आवश्यकता नहीं है। `prompts/personal-directive.md` संपादित करें, स्थानीय रूप से रीपैक या लिंक करें, और परिवर्तन लागू करने के लिए `dsh web` पुनरारंभ करें। [docs/configuration.md](docs/configuration.md) देखें।

## सुरक्षा सीमाएँ, अनुमतियाँ और ज्ञात सीमाएँ

- **केवल-स्थानीय, शून्य नेटवर्क**: शून्य आउटबाउंड नेटवर्क अनुरोधों के साथ स्थानीय इंस्टॉल निर्देशिका से `prompts/personal-directive.md` पढ़ता है।
- **गैर-स्थायी टॉगल**: `enabled` प्लगइन प्रक्रिया मेमोरी में रहता है और `dsh web` पुनरारंभ होने पर `true` पर रीसेट हो जाता है।
- **होस्ट नीतियों का सम्मान करता है**: मॉडल वेट नहीं बदलता और न ही DSH होस्ट या प्रदाता सुरक्षा तथा टूल अनुमतियों को बायपास करता है।
- **कैटलॉग से वापस लिया गया**: `2026-09-13` से आधिकारिक या सामुदायिक प्लगइन निर्देशिकाओं में शामिल नहीं है।

## संगतता

- **DeepSeek Harness**: `>=0.3.0-rc.4 <0.4.0-0` (`web` प्रोफ़ाइल)
- **Node.js**: `>=24.9.0 <25`
- **पीयर निर्भरताएँ**: React `^18.0.0 || ^19.0.0` और DSH Web Client पैकेज

## एक्सटेंशन और उन्नत उपयोग

- **कस्टम स्थानीय पैकेजिंग**: `prompts/personal-directive.md` संपादित करें, `npm pack` चलाएँ, और `dsh plugin --profile web add ./dsh-personal-directive-<version>.tgz` से इंस्टॉल करें।
- **मैन्युअल सत्यापन**: पुष्टि करें कि `dsh --profile web --dump-config` में `personal-directive` दिखाई देता है और सत्र सिस्टम प्रॉम्प्ट ट्रेस में `# Personal Directive` खोजें।

## अक्सर पूछे जाने वाले प्रश्न

**क्या टॉगल बंद करने से प्लगइन अनइंस्टॉल हो जाता है या `package.json` संपादित होता है?**
नहीं। यह केवल इन-मेमोरी `enabled` को `false` पर सेट करता है ताकि बाद के अनुरोध निर्देश अनुभाग को छोड़ दें।

**`dsh web` पुनरारंभ करने के बाद टॉगल वापस ऑन क्यों हो जाता है?**
टॉगल स्थिति को जानबूझकर प्रक्रिया मेमोरी में रखा जाता है और डिस्क पर नहीं लिखा जाता।

**क्या इस रिपॉजिटरी में मूल `dsh-infinite-gen-1` प्रॉम्प्ट टेक्स्ट शामिल है?**
नहीं। `prompts/personal-directive.md` एक तटस्थ प्लेसहोल्डर है जिसे आप अपने स्वयं के निर्देशों से बदलते हैं।

## इकोसिस्टम और अंतरसंचालनीयता

`dsh-personal-directive` को PerryLink DeepSeek Harness प्लगइन सुइट के भीतर बनाया गया था और बाद में इसे कैटलॉग सूचियों से वापस ले लिया गया। PerryLink प्लगइन परिवार कैटलॉग के लिए [docs/family.md](docs/family.md) देखें।

## विकास और लाइसेंस

```bash
pnpm run harness:check
pnpm test
```

[Apache-2.0](LICENSE) लाइसेंस के तहत लाइसेंस प्राप्त।

<!-- automd:footer -->
