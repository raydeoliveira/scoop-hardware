# اختبار بطاقة التقاط HDMI أو شاشة ثلاثية الأبعاد وفحص ملفات الطباعة

[English](../README.md) · [Español](../docs/es.md) · [Português (Brasil)](../docs/pt-BR.md) · [Français](../docs/fr.md) · [简体中文](../docs/zh-CN.md)

يمكنك محاكاة بطاقة التقاط على ويندوز أو فحص ملف G-code قبل الطباعة. لاختبار النظارات ثلاثية الأبعاد، اختر التنسيق نفسه على الشاشة وفي [صفحة الاختبار](https://raydeoliveira.github.io/glassweave/?src=scoop#ar). غطِّ كل عين على حدة. يفترض أن ترى الحرف L بالعين اليسرى والحرف R باليمنى.

[هل يمكنك إرسال ضغطة زر F2 إلى الحاسوب الآخر؟](https://raydeoliveira.github.io/scoop-hardware/uvcpipe.html?src=scoop#ar/f2) · [هل يفيدك كابل بقدرة 5 أمبير مع شاحن شاومي أو سامسونج؟](https://raydeoliveira.github.io/scoop-hardware/pdprobe.html?src=scoop#ar)

## تجربة الأدوات على ويندوز باستخدام Scoop

افتح PowerShell على جهاز يعمل بنظام ويندوز 64 بت ومثبّت عليه [Scoop](https://scoop.sh/). يمكنك تخطي أمر تثبيت الأداة التي لا تحتاج إليها.

```powershell
scoop bucket add ray https://github.com/raydeoliveira/scoop-hardware
scoop install ray/uvcpipe
scoop install ray/gcodeguard
```

### [UVCpipe](https://github.com/raydeoliveira/uvcpipe)

```powershell
uvcpipe probe --sim --json
uvcpipe view --sim --port 0
```

يعرض UVCpipe أجهزة افتراضية من بينها بطاقة التقاط HDMI متصلة عبر USB. افتح العنوان المحلي الذي يظهر في الطرفية لرؤية أشرطة الألوان. للإيقاف اضغط Ctrl+C. العرض والتقاط الصور مجانيان. لإرسال ضغطات المفاتيح وحركات الفأرة تحتاج إلى كابل CH9329 وترخيص [UVCpipe Pro](https://buy.polar.sh/polar_cl_ZYe4DgatGrujYxoXUQ80f2zwwuM71Jspoxdew1Iac1c?reference_id=v1.uvcpipe.scoop.listing.catalog.ar&utm_source=scoop&utm_medium=listing&utm_campaign=uvcpipe&utm_content=catalog&utm_term=ar) بسعر 19 دولارًا أمريكيًا يُدفع مرة واحدة.

### [GCodeGuard](https://github.com/raydeoliveira/gcodeguard)

```powershell
$sample = Join-Path (scoop prefix gcodeguard) 'examples\wrong-printer.gcode'
gcodeguard check $sample --machine ender3 --json
```

أُعد ملف المثال لطابعة MK4S. عند فحصه وفق حدود حركة طابعة Ender-3 سترى خطأ واحدًا وتحذيرين. يعني رمز الخروج 1 أن GCodeGuard اكتشف عدم التطابق. يبقى الملف على جهازك ولا يتصل البرنامج بالطابعة.

## هل يفيد كابل 5 أمبير مع شاحن سامسونج بقدرة 45 واط؟

في وضع PPS عند 11 فولت، تصل قدرة [شاحن سامسونج EP-T4510XBEGAE](https://www.samsung.com/ae/mobile-accessories/45w-power-adapter-black-ep-t4510xbegae/) إلى 33 واط مع كابل 3 أمبير. ومع كابل 5 أمبير، يرتفع الحد الأقصى إلى 44.55 واط. وتختلف قدرة الشحن الفعلية حسب هاتفك. [قارن بين الكابلين عند 11 فولت](https://raydeoliveira.github.io/scoop-hardware/pdprobe.html?src=scoop#ar/EP-T4510XBEGAE/11000)

## ربط خدمة بوكيل الذكاء الاصطناعي

ثبّت الإضافة التي تحتاج إليها فقط. يضيف المثال حاسبة عرض النطاق الترددي إلى Claude Code أو Codex. في التطبيقات الأخرى انسخ الرابط من عمود HTTP واختر Streamable HTTP.

[جرّب الأمثلة مجانًا في المتصفح](https://raydeoliveira.github.io/scoop-hardware/try.html#ar) · [ZIP](https://github.com/raydeoliveira/scoop-hardware/releases/latest/download/scoop-hardware.zip)

**Codex**

```sh
codex plugin marketplace add raydeoliveira/scoop-hardware
codex plugin add spatial-mcp-worker@ray-hardware
```

**Claude Code**

```sh
claude plugin marketplace add raydeoliveira/scoop-hardware
claude plugin install spatial-mcp-worker@ray-hardware
```

| تجربة مجانية | HTTP | سعر الطلب المدفوع بالدولار الأمريكي | الترخيص |
|---|---|---|---|
| [حساب عرض نطاق HDMI أو USB-C](https://github.com/raydeoliveira/spatial-mcp-worker) · [`spatial-mcp-worker`](../plugins/spatial-mcp-worker/.mcp.json) | `https://spatial-mcp-worker.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.01](https://spatial-mcp-worker.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_KTtCY3iQC4bzjqp93aC6LCog8UZqzZzuDgkAs3BvF74?reference_id=v1.spatial-bundle.scoop.listing.catalog.ar&utm_source=scoop&utm_medium=listing&utm_campaign=spatial-bundle&utm_content=catalog&utm_term=ar) |
| [حساب نسبة الموجة الواقفة من المعاوقة](https://github.com/raydeoliveira/rfbench) · [`rfbench`](../plugins/rfbench/.mcp.json) | `https://rfbench-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.02](https://rfbench-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_mOqAzUHFS8WLUnO5GA1QR7C7933zfjDqIA4h44MLSGA?reference_id=v1.rfbench.scoop.listing.catalog.ar&utm_source=scoop&utm_medium=listing&utm_campaign=rfbench&utm_content=catalog&utm_term=ar) |
| [تقدير المقاومة الداخلية لبطارية الطائرة المسيّرة](https://github.com/raydeoliveira/flightmortem) · [`flightmortem`](../plugins/flightmortem/.mcp.json) | `https://flightmortem-mcp.raymond-deoliveira.workers.dev/mcp` | [0.01 – 0.015](https://flightmortem-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_qBGivPZfy8sSjg81OkKqtWmXZqGorfs4jLAQC4QojVO?reference_id=v1.flightmortem.scoop.listing.catalog.ar&utm_source=scoop&utm_medium=listing&utm_campaign=flightmortem&utm_content=catalog&utm_term=ar) |
| [فحص صياغة OpenQASM](https://github.com/raydeoliveira/qasmguard) · [`qasmguard`](../plugins/qasmguard/.mcp.json) | `https://qasmguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.02](https://qasmguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_jVwE1kenBe8QH2J2JyEQxsjXMpWUCopxTr42o0i1fJj?reference_id=v1.qasmguard.scoop.listing.catalog.ar&utm_source=scoop&utm_medium=listing&utm_campaign=qasmguard&utm_content=catalog&utm_term=ar) |
| [فحص نموذج أخطاء الكواشف في Stim](https://github.com/raydeoliveira/qecguard) · [`qecguard`](../plugins/qecguard/.mcp.json) | `https://qecguard-mcp.raymond-deoliveira.workers.dev/mcp` | [0.005 – 0.015](https://qecguard-mcp.raymond-deoliveira.workers.dev/.well-known/mcp/server-card.json) | [Polar](https://buy.polar.sh/polar_cl_wR1HjdzKCoTLuPz0At9APGLuKvnQkTBMBJIZj0gNPG9?reference_id=v1.qecguard.scoop.listing.catalog.ar&utm_source=scoop&utm_medium=listing&utm_campaign=qecguard&utm_content=catalog&utm_term=ar) |

اسأل الوكيل إن كان اتصال USB-C بأربعة مسارات HBR3 يكفي لنقل صورة بدقة 3840 × 1080 وتردد 60 هرتز. باستخدام القيم أدناه، تُظهر الحاسبة المجانية أن الإشارة تشغل 24.2٪ من السعة. يجب أن تدعم الشاشة هذا الوضع أيضًا.

`spatial_link_budget`

```json
{"width":3840,"height":1080,"refresh_hz":60,"link":"usbc-4lane-hbr3"}
```

تتلقى الخدمات عبر الإنترنت البيانات التي ترسلها. ابدأ ببيانات المثال. لا تتطلب الأدوات المجانية مفتاحًا. تحقّق من السعر قبل أي طلب مدفوع. استخدم ترخيص Polar يشمل الأداة أو وافق على المبلغ في تطبيق يدعم x402. احفظ المفتاح في إعدادات التطبيق السرية ضمن ترويسة `X-Polar-License-Key`. لا تتضمن الإضافات محفظة أو بيانات اعتماد.

## إزالة الأدوات المثبّتة

```powershell
scoop uninstall uvcpipe
scoop uninstall gcodeguard
scoop bucket rm ray
```

**Codex**

```sh
codex plugin remove spatial-mcp-worker@ray-hardware
codex plugin marketplace remove ray-hardware
```

**Claude Code**

```sh
claude plugin uninstall spatial-mcp-worker@ray-hardware
claude plugin marketplace remove ray-hardware
```

## أدلة أخرى

[فيديو ثلاثي الأبعاد](https://github.com/raydeoliveira/stereoweave) · [شواحن USB-C](https://github.com/raydeoliveira/pdprobe) · [نظارات ثلاثية الأبعاد](https://github.com/raydeoliveira/xrctl)
