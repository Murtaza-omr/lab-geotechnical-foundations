# LAB 19 — مختبر الهندسة الجيوتقنية والأساسات | Geotechnical Engineering & Foundation Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · **المطور مرتضى / Developer Mortada**

- ▶️ المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-geotechnical-foundations/
- 🧪 المنصة الموحدة | Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🏠 منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/
- 📦 المستودع | Repository: https://github.com/Murtaza-omr/lab-geotechnical-foundations

## الفكرة | The idea

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / English LTR) بحسابات حقيقية في المتصفح،
بلوحة تحكم حية من 14 مؤشراً ومساعد **صابونة AI** يجيب عن بياناتك الحية محلياً
والأسئلة العامة عبر خدمة صابونة — بلا أي حقل مفتاح API.

An interactive bilingual university lab (Arabic RTL / English LTR) with real
in-browser calculations, a live 14-indicator dashboard and the **Sabouna AI**
assistant answering live-data questions locally and general questions via the
Sabouna service — with no API-key field anywhere.

## الوحدات | Modules

1. **علاقات الأطوار والتصنيف** — n وS والأوزان الحجمية، حدود أتربرغ وPI/LI
   وخط A ورمز USCS ناعم مبسط موسوم ونشاط الطين، مع مخطط لدونة.
   *Phase & classification — n, S, unit weights, Atterberg PI/LI, A-line,
   labelled simplified fine-grained USCS, clay activity, plasticity chart.*
2. **الدمك والنفاذية والإجهاد الفعّال** — دمك نسبي ومنحنى ZAV، دارسي وسرعة
   تسرب وتصريف، تدرج حرج وعامل أمان أنابيب، وσ/u/σ′ لطبقة واحدة.
   *Compaction, permeability & effective stress — relative compaction, ZAV
   curve, Darcy/seepage/discharge, critical gradient and piping FS, σ/u/σ′.*
3. **هبوط الانضغاط** — تيرزاغي Cc/Cr مع تقسيم OCR عند σ′p، وt50/t90
   وU(Tv) بسلسلة تيرزاغي.
   *Consolidation — Terzaghi Cc/Cr with OCR split at σ′p, t50/t90 and
   Terzaghi-series U(Tv).*
4. **مقاومة القص** — موهر–كولوم، إجهادات رئيسية ودائرة موهر، p/q،
   وφ ثلاثي بافتراض c=0 موسوم.
   *Shear strength — Mohr–Coulomb, principal stresses, Mohr's circle,
   p/q, triaxial φ under labelled c=0.*
5. **الأساسات وضغط التربة والمنحدر** — قدرة تحمل Nc/Nq/Nγ وعوامل شكل/عمق
   مايرهوف التجريبية الموسومة، رانكين Ka/Kp/K0 ودفع وشق شد، ومنحدر لانهائي مع ru.
   *Foundations, earth pressure & slope — Nc/Nq/Nγ with labelled empirical
   Meyerhof shape/depth factors, Rankine Ka/Kp/K0, thrust and tension
   crack, infinite slope with ru.*
6. **CSV** — قص مباشر `sigma_kpa,tau_kpa` لانحدار c/φ/R²، أو بروكتور
   `w_pct,rho_d` لملاءمة تربيعية وw أمثل/ρd قصوى؛ عيّنات اصطناعية موسومة.
   *CSV — direct shear `sigma_kpa,tau_kpa` regression for c/φ/R², or
   Proctor `w_pct,rho_d` quadratic fit for optimum w/max ρd; labelled
   synthetic samples.*

تصدير النتائج CSV/JSON. النماذج المبسطة/التجريبية موسومة وحدودها موثقة داخل
المختبر — تعليمي فقط، ليس تصميم أساسات ولا قياسات حقيقية؛ القياس الوحيد هو
CSV الذي تستورده أنت.
Results export to CSV/JSON. Simplified/empirical models are labelled with
documented limits inside the lab — teaching only, not foundation design or
real measurements; the only measurement is a CSV you import.

## طريقة الاستخدام | How to use

1. افتح المعاينة وابدأ من لوحة التحكم (14 مؤشراً حياً).
   Open the preview and start at the dashboard (14 live indicators).
2. أدخل Gs وw وe وLL/PL وراقب التشبع ورمز USCS على مخطط اللدونة.
   Enter Gs, w, e and LL/PL; watch saturation and USCS on the plasticity chart.
3. ارفع التدرج الهيدروليكي نحو التدرج الحرج وراقب عامل أمان الأنابيب.
   Raise the hydraulic gradient toward critical; watch piping FS.
4. غيّر Cc وOCR وراقب الهبوط وt90. Change Cc/OCR; watch settlement and t90.
5. حرّك c وφ وراقب دائرة موهر وقدرة التحمل وعامل أمان المنحدر.
   Move c/φ; watch Mohr's circle, bearing capacity and slope FS.
6. استورد CSV، صدّر النتائج، واسأل صابونة AI عن بياناتك الحية.
   Import a CSV, export results, and ask Sabouna AI about your live data.

## التواصل | Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** · MIT License (see `LICENSE`)
