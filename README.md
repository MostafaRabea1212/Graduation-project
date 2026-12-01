# Graduation-project

# الدليل التفصيلي الشامل لأول ثلاثة فصول — مشروع AI Defense Committee

هذا الملف يقدّم شرحاً تفصيلياً كاملاً لكل ما تم إنجازه وتوثيقه في أول ثلاثة فصول من توثيق مشروع التخرج **AI Defense Committee**، بالإضافة إلى ملخص الدمج التقني لملف التوثيق النهائي ([AI_Defense_Committee_Documentation.docx](file:///home/mostafarabea/.gemini/antigravity/scratch/ai-defense-committee-docs/AI_Defense_Committee_Documentation.docx))، وقائمة مراجعة (Audit Checklist) بنقاط مهمة يُنصح بتوحيدها قبل التسليم النهائي.

---

## فهرس المحتويات

1. [نظرة عامة على المشروع وخريطة الملف المدمج](#1-نظرة-عامة-على-المشروع-وخريطة-الملف-المدمج)
2. [الصفحات التمهيدية والملخص (Front Matter & Abstract — ص 1–7)](#2-الصفحات-التمهيدية-والملخص-front-matter--abstract--ص-17)
3. [الفصل الأول: المقدمة (Chapter 1: Introduction — ص 8–11)](#3-الفصل-الأول-المقدمة-chapter-1-introduction--ص-811)
4. [الفصل الثاني: تخطيط المشروع (Chapter 2: Project Planning — ص 12–21)](#4-الفصل-الثاني-تخطيط-المشروع-chapter-2-project-planning--ص-1221)
5. [الفصل الثالث: تحليل النظام (Chapter 3: System Analysis — ص 22–38)](#5-الفصل-الثالث-تحليل-النظام-chapter-3-system-analysis--ص-2238)
6. [ما تم تنفيذه تقنياً في دمج وتنسيق ملف التوثيق](#6-ما-تم-تنفيذه-تقنياً-في-دمج-وتنسيق-ملف-التوثيق)
7. [ملاحظات مراجعة وتوحيد مهمة قبل التسليم والمناقشة (Audit Checklist)](#7-ملاحظات-مراجعة-وتوحيد-مهمة-قبل-التسليم-والمناقشة-audit-checklist)

---

## 1. نظرة عامة على المشروع وخريطة الملف المدمج

### الهوية الأكاديمية للمشروع
- **اسم المشروع:** `AI Defense Committee` (منصة ذكية لمحاكاة لجنة مناقشة مشاريع التخرج بالذكاء الاصطناعي متعدد الوكلاء والصوت التفاعلي).
- **الجامعة والكلية:** جامعة المنيا الأهلية (`Minia National University`) — كلية الحاسبات والذكاء الاصطناعي (`Faculty of Computer and Artificial Intelligence`).
- **الإشراف الأكاديمي:**
  - المشرف الرئيسي: **Prof. Dr. Marwa Mamdouh**
  - الهيئة المعاونة: **T.A. Amira Ali**
- **تاريخ التوثيق:** يناير 2027 (`January 2027`).
- **فريق العمل (10 طلاب كما في صفحة الغلاف):**
  1. Mostafa Rabie Shaaban
  2. Marwa Abdelkader Hassan
  3. Abdelrahman Mostafa Ibrahim
  4. Esraa Ramadan Abdelhamid
  5. Marwan Mohamed Badry
  6. Nada Hamdy Hantash
  7. Ahmed Ramadan Eid
  8. Menna Mohamed Abdelmoez
  9. Mostafa Ahmed Khalaf
  10. Nourhan Mostafa Hassan

### الخريطة الكاملة لصفحات الملف المدمج (38 صفحة)

| القسم / الفصل | أرقام الصفحات | عدد الجداول | عدد الأشكال (Figures) |
| --- | :---: | :---: | :---: |
| صفحة الغلاف (`Cover Page`) | 1 | — | شعار الجامعة |
| الفهارس (`Contents`, `Tables`, `List of Figures`) | 2–6 | — | — |
| الملخص (`Abstract`) | 7 | — | — |
| **Chapter 1: Introduction** | 8–11 | 1 (`Table 1.4`) | 2 صور توضيحية في `1.3` |
| **Chapter 2: Project Planning** | 12–21 | 8 (`Table 2.2` – `Table 2.9`) | 4 (`Fig 2.2.1`, `2.3.1`, `2.4.1`, `2.6.1`) |
| **Chapter 3: System Analysis** | 22–38 | 9 (`Table 3.2` – `Table 3.10`) | 3 (`Fig 3.1.1`, `3.4.1`, `3.5.1`) |
| **الإجمالي** | **38 صفحة** | **18 جدولاً** | **9 أشكال ورسوم معمارية وتوضيحية** |

---

## 2. الصفحات التمهيدية والملخص (Front Matter & Abstract — ص 1–7)

### 2.1 الغلاف والفهارس (ص 1–6)
- **صفحة 1:** تحتوي على شعار جامعة المنيا الأهلية، اسم الكلية، أسماء المشرفين، أسماء أعضاء الفريق العشرة في عمودين منسقين، وتاريخ `January 2027`.
- **صفحات 2–6:** تضم فهرس المحتويات (`Contents` ص 2–3)، قائمة الجداول (`Tables` ص 4)، وقائمة الأشكال (`List of Figures` ص 5–6). *(ملاحظة: راجع القسم 7 بخصوص تحديث أرقام وعناوين هذه الفهارس لاحقاً).*

### 2.2 الملخص (`Abstract` — ص 7)
يلخّص فكرة المنصة في أربع ركائز أساسية:
1. **طبيعة المنصة:** تطبيق ويب ذكي يهدف إلى مساعدة طلاب الحاسبات والذكاء الاصطناعي على الاستعداد لمناقشة مشروع التخرج عبر محاكاة واقعية للجنة تحكيم أكاديمية.
2. **المدخلات والتحليل متعدد الوكلاء (`Multi-Agent AI`):** يرفع الطلاب ملف توثيق المشروع بصيغة `PDF` ورابط مستودع `GitHub` عام، فيقوم النظام بتحليل المصدرين معاً لفهم المشروع، وكشف التناقضات (`Inconsistencies`) بين المكتوب في التوثيق والمنفّذ فعلياً في الكود، وتوليد أسئلة تقنية وأكاديمية دقيقة.
3. **المحاكاة الصوتية الواقعية:** يعمل النظام من خلال **5 شخصيات ممتحنين متخصصين** (`5 Specialized AI Examiner Profiles`)، مع تفاعل صوتي حي (`Real-time Voice Interaction`) يدعم **اللهجة المصرية العامية ممزوجة بالمصطلحات التقنية الإنجليزية** (`Code-Switching`).
4. **التكيّف والتقييم الموضوعي:** يوفّر أسئلة تكيّفية (`Adaptive Questioning`) لمساعدة الطالب عند التعثر، ويقيّم الإجابات وفق معايير أكاديمية مهيكلة (`Rubric`)، ثم يُخرج تقارير فردية وجماعية توضح نقاط القوة والضعف.

#### نوعا المستخدمين في الـ Abstract:
- **الطالب (`The Student`):** يتدرب على مناقشة مشروعه، يتفاعل صوتياً مع الممتحنين، يجيب عن الأسئلة التقنية، ويحصل على تغذية راجعة لتحسين معرفته ومهارات العرض.
- **المشرف الأكاديمي (`The Academic Supervisor`):** يرشّح المنصة لفرق مشاريع التخرج كأداة تقييم جاهزية لاكتشاف الثغرات والضعف قبل المناقشة الرسمية.

---

## 3. الفصل الأول: المقدمة (Chapter 1: Introduction — ص 8–11)

يضع هذا الفصل الإطار التأسيسي والمفاهيمي للمشروع، ويجيب عن أسئلة: **لماذا نكتب هذا التوثيق؟ ما المشكلة والحل؟ ما حدود النسخة الأولى؟ وما المصطلحات التقنية المعتمدة؟**

### 3.1 الغرض من الوثيقة (`1.1 Document Purpose` — ص 8)
- **الهدف الرئيسي (`Primary Objective`):** وضع المخطط المعماري والتخطيطي والتحليلي (`Architectural, Planning, and Analytical Blueprint`) لنظام **AI Defense Committee**.
- **الجمهور المستهدف (`Intended Audience`):**
  1. المشرفون الأكاديميون وأعضاء لجان مناقشة مشاريع التخرج لتقييم الصرامة الهندسية للنظام.
  2. فريق التطوير الهندسي (مذكور هنا كـ 10 أعضاء).
- **المخرجات الرئيسية (`Key Outcomes`):**
  1. تأسيس عقد تنفيذ ثابت وواقعي (`Frozen Implementation Contract`).
  2. توحيد الرؤية بين متطلبات البرمجيات، مسؤوليات الوكلاء متعددي المهام، بروتوكولات الصوت، ومصفوفة التقييم (`Evaluation Rubrics`) قبل البدء في كتابة الكود.

### 3.2 نطاق المنتج (`1.2 Product Scope` — ص 8–9)

ينقسم هذا البند إلى جزأين:

#### أولاً: المشكلة والرؤية (`Problem & Vision` — ص 8)
- **المشكلة (`The Problem`):**
  - يعتاد طلاب الحاسبات والذكاء الاصطناعي على التدرب للمناقشة مع زملائهم الذين يطرحون أسئلة سطحية أو سهلة.
  - يفتقر الطلاب إلى تجربة واقعية للأسئلة العابرة للتخصصات (`Cross-disciplinary Grilling`)، وللمراجعة الدقيقة التي تقارن الكود بالتوثيق (`Code-vs-Documentation Audits`)، وللتقييم الموضوعي المهيكل قبل المناقشة الحقيقية.
- **الحل المقترح (`Our Solution`):**
  - نظام مدعوم بالذكاء الاصطناعي يحاكي لجنة مناقشة حقيقية عبر ممتحنين متخصصين لكلٍّ منهم شخصية وأسلوب استجواب مستقل، ضمن بيئة صوتية تفاعلية مشتركة ومصممة خصيصاً لمشاريع تخرج الحاسبات والذكاء الاصطناعي.

#### ثانياً: القدرات الأساسية وحدود المرحلة الأولى (`Core Capabilities & Boundaries` — ص 9)
- **داخل النطاق (`In Scope`):**
  1. **الاستيعاب والفحص (`Ingestion`):** استخراج النصوص من ملفات `PDF` عبر `PyMuPDF`، واستنساخ آمن ومعزول لمستودعات `GitHub` العامة (`Sandboxed Shallow Clone`) مع تثبيت الـ `commit_sha`.
  2. **طاقم البحث قبل الجلسة (`Pre-Session Multi-Agent Research Crew`):** فحص الكود، كشف تناقضات الـ `PDF` مقابل الكود، توليد أسئلة مرتبطة بأدلة مصدرية (`Evidence-linked Questions`)، والتوليد المسبق لصوت الأسئلة (`Pre-generated Question Audio`).
  3. **غرفة المناقشة الصوتية الحية (`Live Voice Defense Room`):**
     - 5 ملفات ممتحنين متخصصين: `Front-end`, `Back-end`, `AI/ML`, `Project-Wide`, `Trade-offs`.
     - لوحة أدلة فورية (`Real-time Evidence Panel`) تعرض مقطع الكود أو نص الـ `PDF` المرتبط بالسؤال.
     - تحويل صوت لنص (`STT`) يدعم العامية المصرية + مصطلحات علوم الحاسب الإنجليزية.
     - سلم توضيح من 3 خطوات (`3-Step Clarification Ladder`).
  4. **التقييم البعدي بالمعايير (`Post-Session Per-Question Rubric Evaluation`):** تقييم كل سؤال على حدة لإخراج درجات فردية لكل طالب + ملخص جماعي شامل قابل للتصدير إلى `PDF`.
- **خارج النطاق في المرحلة الأولى (`Out of Scope — Phase 1 Boundaries`):**
  - المقاطعة الصوتية الحية في منتصف الجملة (`Live Mid-Sentence Interruption`).
  - التعرف البيومتري على هوية المتحدثين المتعددين (`Multi-Speaker Biometric Diarization / Speaker ID`).
  - قراءة الصور والمخططات داخل الـ `PDF` عبر الرؤية الحاسوبية (`PDF Image/Diagram OCR Vision Parsing`).
  - التخصصات الأكاديمية غير التابعة لعلوم الحاسب والذكاء الاصطناعي (`Non-CS Academic Disciplines`).

### 3.3 النظرة البصرية العامة (`1.3 Visual Placeholder — Product Overview` — ص 10)
يضم هذا القسم صورتين توضيحيتين تلخّصان التحول الذي يقدّمه النظام:
1. **الصورة الأولى (المقارنة):** *"From Traditional Project Defense to AI-Powered Intelligent Evaluation"* — تقارن بين قاعة المناقشة التقليدية أمام 5 أساتذة، وبين غرفة **AI Defense Committee** الرقمية التي تضم 5 ممتحنين بالذكاء الاصطناعي وتفاعلاً صوتياً مباشراً.
2. **الصورة الثانية (دورة العمل في 3 مراحل):** *"Three-stage AI defense workflow from uploading PDF and GitHub to live voice defense and rubric reporting"* — تلخص رحلة المستخدم في 3 خطوات:
   1. رفع الـ `PDF` ورابط `GitHub`.
   2. المناقشة الصوتية الحية (`Live Voice Defense`).
   3. تقرير التقييم المبني على الـ `Rubric`.

### 3.4 التعريفات والاختصارات (`1.4 Definitions, Acronyms and Abbreviations` — `Table 1.4` — ص 11)
يضم الجدول **12 مصطلحاً تقنياً** تمثل اللغة المشتركة لكامل التوثيق:

| # | المصطلح | المعنى ودوره في النظام |
| :---: | --- | --- |
| 1 | **LLM** | `Large Language Model` — النموذج اللغوي الأساسي المستخدم للاستدلال، وتوليد الأسئلة، والتقييم. |
| 2 | **Multi-Agent System** | معمارية يتعاون فيها وكلاء ذكاء اصطناعي مستقلون ومتخصصون عبر مراحل البحث والتخطيط والتقييم. |
| 3 | **ReAct Agent** | وكيل يجمع بين الاستدلال والفعل (`Reasoning + Acting`)، قادر على استدعاء أدوات لقراءة ملفات الكود تكرارياً لفحص المستودع. |
| 4 | **RAG / pgvector** | التوليد المعزز بالاسترجاع المدعوم بإضافة `pgvector` على `PostgreSQL` لتخزين واستعلام تضمينات (`Embeddings`) الكود والتوثيق. |
| 5 | **STT** | `Speech-to-Text` — تحويل إجابات الطلاب المنطوقة إلى نص مكتوب. |
| 6 | **Code-Switching** | التبديل اللغوي بين العامية المصرية والمصطلحات التقنية الإنجليزية داخل الجملة الواحدة. |
| 7 | **VAD** | `Voice Activity Detection` — اكتشاف نشاط الصوت من جهة المتصفح باستخدام `Silero VAD` عبر `ONNX Runtime Web`. |
| 8 | **Mic Gate** | آلية صوتية في الواجهة الأمامية تكتم الميكروفون تلقائياً أثناء حديث الممتحن لمنع الصدى (`Acoustic Echo`). |
| 9 | **PCM 16kHz** | `Pulse-Code Modulation` (`pcm_s16le`, `16kHz`, `Mono`) — صيغة البث الصوتي الثنائي الخام القياسية عبر `WebSocket`. |
| 10 | **Cross-Exam** | استجواب طالب خارج دوره الأساسي المعلن (بعد أخذ موافقته مسبقاً) للتحقق من فهم الفريق الكلي للمشروع. |
| 11 | **Evidence Panel** | مكوّن واجهة يعرض مقطع كود `GitHub` أو فقرة الـ `PDF` المرتبطة مباشرة بالسؤال الحالي. |
| 12 | **Rubric** | مصفوفة تقييم موزونة ومعيارية تُطبّق على كل سؤال: **40% دقة تقنية (`Accuracy`)، 30% عمق (`Depth`)، 20% وضوح (`Clarity`)، 10% استجابة للتلميحات (`Hints`)**. |

---

## 4. الفصل الثاني: تخطيط المشروع (Chapter 2: Project Planning — ص 12–21)

يركّز هذا الفصل على الجوانب الإدارية والمعمارية والمالية والزمنية التي تحكم تنفيذ النظام وتسليمه بنجاح.

### 4.1 بدء المشروع (`2.1 Project Initiation` — ص 12)
- **الفرصة الدافعة (`Triggering Opportunity`):** يفقد طلاب السنة النهائية درجات في مناقشة التخرج ليس لضعف التنفيذ البرمجي، بل لعدم جاهزيتهم لأسئلة المقايضات التقنية (`Trade-offs`)، والنقد المعماري، والفجوات بين التوثيق والكود.
- **تفويض المشروع (`Project Mandate`):** بناء محاكي مناقشة صوتي متكامل منخفض الكمون (`Low-latency`) ومتعدد الوكلاء، يتم تسليمه ضمن خطة عمل من **4 أسابيع** (`Four-week sprint window`).
- **النهج الاستراتيجي (`Strategic Approach` — 3 قرارات معمارية حاكمة):**
  1. **نقل العبء الثقيل إلى ما قبل الجلسة:** تنفيذ الفحص متعدد الوكلاء وتجهيز الأسئلة وتوليد صوتها قبل بدء المناقشة لحماية سرعة الاستجابة الحية.
  2. **محرك ممتحن واحد + آلة حالة حتمية:** تدار الجلسة الحية عبر `Examiner Engine` واحد يعمل من خلال 5 ملفات تعريف (`Profiles`)، وتنسّق بينها آلة حالة حتمية بلغة بايثون (`Deterministic Python Chair State Machine`) بزمن قرار `0 ms`.
  3. **التطوير المجاني أولاً والجاهزية للترقية (`Free-First, Paid-Ready`):** البدء بـ APIs سحابية مجانية أثناء التطوير، مع إمكانية الترقية لخدمات مدفوعة يوم العرض النهائي بتعديل سطر واحد في ملف `.env`.

### 4.2 طلب النظام والمعمارية النهائية (`2.2 System Request` — `Table 2.2` & `Figure 2.2.1` — ص 12–14)

#### ملخص `Table 2.2: System Request` (ص 12–13):
- **راعي المشروع (`Project Sponsor`):** Prof. Dr. Marwa Mamdouh، T.A. Amira Ali، كلية الحاسبات والذكاء الاصطناعي، وفريق تطوير `AI Defense Committee`.
- **حاجة العمل (`Business Need`):** توفير لجنة مناقشة تجريبية واقعية ومتاحة عند الطلب (`On-demand`) تدقّق في الكود الفعلي والتوثيق قبل التقييم الرسمي.
- **متطلبات العمل (`Business Requirement`):**
  1. تحليل ملفات `PDF` ومستودعات `GitHub` العامة تلقائياً.
  2. إجراء جلسات مناقشة صوتية مؤقتة (من **5 إلى 40 دقيقة**) تدعم من **1 إلى 12 طالباً** بأدوار مختلفة.
  3. تقديم مساعدة تكيّفية متدرجة (`Clarify ➔ Simplify ➔ Ask to Skip`) مع عرض الدليل المصدري حياً.
  4. إصدار درجات فردية موضوعية مبنية على `Rubric` مع تقرير ملخص للفريق.
- **قيمة العمل (`Business Value`):**
  - *فوائد ملموسة (`Tangible`):* تدريب أكاديمي قابل للتوسع بلا استهلاك لوقت أعضاء هيئة التدريس + تغذية راجعة موزونة وموضوعية بدل الملاحظات العشوائية.
  - *فوائد غير ملموسة (`Intangible`):* جاهزية أعلى للمناقشة عبر كشف النقاط العمياء وتناقضات الكود والتوثيق مبكراً + تقليل توتر المناقشة.
- **قيود خاصة (`Special Issues or Constraints`):**
  1. ضيق الوقت (يتطلب تجميد عقود الـ API منذ اليوم الأول).
  2. دقة التحويل الصوتي ثنائي اللغة (عامية مصرية + مصطلحات علوم حاسب إنجليزية).
  3. أمان المتصفح والمستودع: اشتراط `HTTPS` خارج `localhost` لصلاحية الميكروفون، وعزل تام لعملية `git clone`.

#### المعمارية النهائية المثبّتة (`Figure 2.2.1: Final System Architecture` — ص 14):
تتكوّن المعمارية من **4 طبقات (`4 Tiers`)** متكاملة:

```mermaid
flowchart TD
    T1["TIER 1: Frontend<br/>Setup Screen · Defense Room (Evidence Panel, Mic Gate) · Report Screen (PDF Export)<br/>Next.js (TS) · Tailwind · shadcn/ui · Shiki · Silero VAD (ONNX) · Web Audio API"]
    T2["TIER 2: Backend Gateway<br/>REST API · WebSocket Manager & Audio Buffer Manager · Chair State Machine & Session Persistence<br/>FastAPI (async, single worker) · Uvicorn · Pydantic v2 · SQLAlchemy 2.0 + asyncpg"]
    T3["TIER 3: AI & Voice Pipelines<br/>Pre-Session (Path Classifier, Docs Analyst, Code Auditor, Planner, Pre-Gen Audio)<br/>Live (Cloud STT PCM 16kHz, Examiner Engine 5 Profiles, JSON Decision, Streaming TTS)<br/>Post-Session (Evaluator Agent, Parallel Rubric Scoring, Team Summary)"]
    T4["TIER 4: Data Layer<br/>PostgreSQL 16 (Relational Tables) · pgvector (Embeddings) · Local File Storage (Pre-Gen Audio)"]
    EXT["External Services: GitHub (read-only shallow clone) · Cloud LLM / STT / TTS APIs"]

    T1 <--> T2
    T2 <--> T3
    T3 <--> T4
    T4 -.-> EXT
```

### 4.3 دراسة الجدوى (`2.3 Feasibility Study` — ص 15–17)

#### A) الجدوى التقنية (`Technical Feasibility` — ص 15)
1. **المكدس التقني (`Table 2.3: Technology Stack`):**
   - **Frontend:** `Next.js` (App Router, TypeScript), `Tailwind CSS`, `shadcn/ui`, `Shiki` (لتلوين الكود), `@ricky0123/vad-web` (`ONNX Runtime Web`), `Web Audio API`.
   - **Backend:** `Python 3.11+`, `FastAPI` (غير متزامن `async`, single worker), `Uvicorn`, `Pydantic v2`, `SQLAlchemy 2.0` (async) مع `asyncpg`.
   - **Data Layer:** `PostgreSQL 16` + `pgvector` عبر `Docker`، مع تخزين ملفات محلي للصوت المُولّد مسبقاً.
   - **AI & Voice:** `LangGraph`, `PyMuPDF`, نماذج `Groq / Gemini / OpenAI`، تحويل الصوت `Groq Whisper / OpenAI Transcribe`، وتوليد الصوت `edge-tts / ElevenLabs / Azure Neural TTS`.
2. **السلامة المعمارية (`Architectural Soundness`):** توليد صوت الأسئلة الأساسية مسبقاً + تفريغ عمليات المعالجة الثقيلة مثل `PyMuPDF` عبر `asyncio.to_thread` يحافظ على زمن استجابة حي منخفض دون تجميد حلقة الأحداث (`Event Loop`).
3. **مواءمة كفاءات الفريق (`Team Competency Alignment`):** توزيع المهام التخصصية على مسارات الذكاء الاصطناعي (الاستيعاب و`pgvector`، التخطيط والتقييم، محرك `LangGraph` الحي، واختبار الصوت و`STT`) + مسار `Backend` + مسار `Frontend` (3 شاشات فقط: `Setup`, `Defense Room`, `Report`).
4. **الحكم الفني:** **عالي الجدوى (`Highly Feasible`)** بعد استبعاد المزايا عالية المخاطرة من المرحلة الأولى.

#### B) الجدوى الاقتصادية والتكلفة التقديرية (`Economical Feasibility` & `2.3.1 Estimated Cost` — ص 16–17)
- **استراتيجية التحكم في التكلفة:** جميع مزودي الذكاء الاصطناعي والصوت موضوعون خلف طبقة تجريد موحدة (`Unified Provider Abstraction Layer`) تُضبط من ملف `.env`:
  - **مرحلة التطوير (الأسابيع 1–3):** بتكلفة **\$0** باستخدام الطبقات المجانية (`Gemini 2.5 Flash`, `Groq Llama-3.3-70B`, `Groq Whisper-large-v3`, `edge-tts`) وبنية `Docker` محلية.
  - **مرحلة العرض النهائي الاختيارية (الأسبوع 4):** ميزانية مدفوعة مسبقاً صغيرة (~**\$10 – \$20** إجمالاً) للترقية إلى `OpenAI gpt-4o-mini` / `gpt-4o-transcribe` / `ElevenLabs Flash v2.5` لأعلى دقة وواقعية صوتية.

**ملخص `Table 2.4` (مقارنة تكلفة التطوير مقابل العرض النهائي — ص 16) و`Figure 2.3.1` (ص 17):**

| بند التكلفة | مرحلة التطوير (مجاني) | مرحلة الديمو (ترقية اختيارية) |
| --- | --- | --- |
| استدلال النماذج (`LLM Inference`) | \$0 (`Gemini 2.5 Flash / Groq`) | ~\$3 – \$5 (`OpenAI gpt-4o-mini / gpt-4o`) |
| تحويل الصوت لنص (`STT`) | \$0 (`Groq whisper-large-v3`) | ~\$2 – \$4 (`OpenAI gpt-4o-transcribe`) |
| تحويل النص لصوت (`TTS`) | \$0 (`edge-tts` — 5 أصوات عربية/مصرية) | ~\$5 – \$11 (`ElevenLabs Flash v2.5 / Azure`) |
| قاعدة البيانات والاستضافة والأجهزة | \$0 (`Docker PostgreSQL` + `Cloudflare Tunnel` + أجهزة الفريق) | \$0 |
| **الإجمالي التقديري** | **\$0** | **~\$10 – \$20 (ميزانية مرة واحدة)** |

**ملخص `Table 2.5` (التكلفة التشغيلية لجلسة مدتها 15 دقيقة على الباقة المدفوعة — ص 17):**
- طاقم ما قبل الجلسة وبنك الأسئلة (~30K توكن): ~\$0.01 – \$0.03
- حلقة الممتحن الحية (~8–12 دوراً بصيغة JSON مهيكل): ~\$0.01 – \$0.02
- `STT` (~10 دقائق كلام): ~\$0.06
- `TTS` (~2,500 حرف مُولّد مسبقاً + ردود حية): ~\$0.04 – \$0.15
- المقيّم البعدي (مكالمات متوازية لكل طالب): ~\$0.02 – \$0.04
- **إجمالي تكلفة الجلسة الواحدة:** **\$0.00 (مجاني)** أو **~\$0.15 – \$0.30 (مدفوع)**.
- **الحكم الاقتصادي:** **عالي الجدوى (`Highly Feasible`)**.

#### C) الجدوى التنظيمية (`Organizational Feasibility` — ص 17–18)
- **مواءمة أصحاب المصلحة:** الطلاب متحفزون لتبنّي أداة ترفع درجاتهم وتقلل التوتر، والمشرفون يستفيدون من طلاب أكثر استعداداً بلا أي عبء تدريسي إضافي.
- **حوكمة الفريق:** ملكية واضحة لمجلدات الـ `Monorepo` لمنع تعارضات `Git`، وتزامن مبني على العقود (`Contract-first Synchronization`) بتجميد `contracts.py` من اليوم الأول وتسليم `Mock Stubs` في اليوم الثالث لفصل تقدم `Frontend/Backend` عن ضبط نماذج الذكاء الاصطناعي.
- **الحكم التنظيمي:** **مُجدٍ (`Feasible`)**.

### 4.4 إدارة المخاطر (`2.4 Risk Management` — `Table 2.6` & `Figure 2.4.1` — ص 18–19)
يُوثّق الجدول **8 مخاطر رئيسية (`R-01` إلى `R-08`)** مصنّفة على مصفوفة الاحتمالية والأثر (`Figure 2.4.1`):

| المعرّف | وصف الخطر | الاحتمالية / الأثر | التصنيف | استراتيجية التخفيف (`Mitigation Strategy`) |
| :---: | --- | :---: | :---: | --- |
| **R-01** | ضعف دقة الـ `STT` مع العامية المصرية الممزوجة بمصطلحات CS الإنجليزية | High / High | **Critical** | إجراء اختبار قياس `STT Benchmark` في الأسبوع 1 على عينات `Code-Switching` حقيقية + مفتاح تبديل بسطر واحد لـ `gpt-4o-transcribe`. |
| **R-02** | ارتفاع زمن الاستجابة الحي (`> 3 s`) بما يفسد الواقعية | Med / High | **High** | توليد صوت الأسئلة مسبقاً + استدعاء LLM واحد لكل دور + `Chair` بايثون حتمي (`0 ms`) + `Streaming TTS` للردود. |
| **R-03** | تجمّد حلقة `FastAPI` أحادية العامل أثناء معالجة `PDF` أو `Git` | Med / High | **High** | تفريغ `PyMuPDF` عبر `asyncio.to_thread` و`git clone` عبر `asyncio.create_subprocess_exec`. |
| **R-04** | حالات تسابق (`Race Conditions`) من حزم صوت/نص متأخرة عبر الأدوار | Med / Med | **Moderate** | ختم كل رسالة `WebSocket` وحزمة صوت بـ `(session_id, turn_id, seq)` وإسقاط الحزم القديمة فوراً. |
| **R-05** | الصدى الصوتي أو ضوضاء الغرفة تؤدي لإنهاء مبكر للكلام | High / Med | **High** | فرض `Mic Gate` أثناء صوت الممتحن + اعتماد مفتاح `Space` كزر أساسي لإنهاء الإجابة مع `Silero VAD` كمساعد فقط. |
| **R-06** | مستودع `GitHub` خبيث أو ضخم (`SSRF` / تسريب أسرار) | Low / High | **Moderate** | regex صارم (`github.com/owner/repo`) + حد `100 MB` / `30 s` + حظر `.env` والأسرار + قائمة بيضاء للامتدادات + **صفر تنفيذ للكود**. |
| **R-07** | حدود معدل الطلبات للـ APIs المجانية أو إعادة تشغيل الخادم وسط الجلسة | Med / Med | **Moderate** | حفظ كل دور فوراً في `PostgreSQL` (`Session Persistence`) + استخدام مفاتيح مدفوعة يوم العرض. |
| **R-08** | تجاوز جدول الـ 4 أسابيع بسبب تأخر التكامل | High / High | **Critical** | تجميد `contracts.py` يوم 1 + تكامل شامل على `Mock Stubs` في الأسبوع 1 + حذف الشاشات غير الضرورية مبكراً. |

> أخطر بندين في مصفوفة المخاطر (`Figure 2.4.1`) هما **R-01** (دقة الـ STT ثنائي اللغة) و**R-08** (ضغط جدول الـ 4 أسابيع).

### 4.5 خطة العمل (`2.5 Work Plan` — `Table 2.7` & `Table 2.8` — ص 19–20)

#### توزيع الملكية على الفريق (`Table 2.7: Team Ownership` — ص 19–20):
1. **AI Engineer 1:** مصنّف المسارات (`Path Classifier` مع `git clone` المعزول و`commit_sha` واكتشاف `FE/BE/AI`) + وكيل تحليل التوثيق (`Docs Analyst` عبر `PyMuPDF`) + وكيل فحص الكود (`Code Auditor` بأدوات `ReAct`) + فهرسة `pgvector`.
2. **AI Engineer 2:** مخطط الأسئلة والتناقضات (`Question & Consistency Planner` — تحجيم العدد حسب المدة وحجم الفريق، كشف التناقضات، ربط الأدلة) + وكيل التقييم (`Evaluator Agent` بالـ `Rubric` وملخص الفريق).
3. **AI Engineer 3:** محرك الممتحن (`Examiner Engine` بـ 5 شخصيات واستدعاء JSON واحد) + آلة حالة رئيس اللجنة (`Chair State Machine` بسلم التوضيح وموافقة `Cross-Exam` وتتبع `hints_used`) + مصنع مزودي الـ LLM (`LLM Provider Factory`).
4. **AI Engineer 4:** اختبار قياس `STT` في الأسبوع 1 + مزودو `STT/TTS` (التوليد المتوازي المسبق والبث الحي عبر 5 أصوات مميزة) + قياس زمن الاستجابة الشامل (`Latency Profiling`).
5. **Backend Engineer:** `Docker PostgreSQL/pgvector`، نماذج قاعدة البيانات، `REST APIs`، `WebSocket Manager`، `Audio Buffer Manager`، استمرارية الجلسة (`Session Persistence`)، وأمان التوكن والروابط.
6. **Frontend Engineer:** شاشات `Next.js` الثلاث (`Setup`, `Defense Room`, `Report`)، لوحة الأدلة بـ `Shiki`، `Silero VAD (ONNX)`، `Mic Gate`، تحكم مفتاح `Space`، وتصدير تقرير `PDF`.

#### جدول السبرنتات لأربعة أسابيع (`Table 2.8: Four-Week Sprint Schedule` — ص 20):
- **الأسبوع 1 (التأسيس والعقود والتكامل الوهمي):** تجميد `contracts.py` يوم 1، تشغيل `Docker DB`، تسليم `Mock Stubs` يوم 3، ربط الشاشات الثلاث كاملة على بيانات وهمية، إنهاء استيعاب `PDF/GitHub` (AI 1)، وحسم اختبار `STT` (AI 4).
- **الأسبوع 2 (ذكاء ما قبل الجلسة والتدفق الحي الأساسي):** دمج `Research Crew` وبنك الأسئلة وربط الأدلة والتوليد المسبق المتوازي للـ `TTS`، وتشغيل أسئلة منطوقة حقيقية والتقاط `PCM` وتحويله بـ `STT` وحفظ الأدوار في `PostgreSQL`.
- **الأسبوع 3 (الحوار التفاعلي وتقييم الـ Rubric):** تفعيل `Structured JSON` للممتحن، سلم التوضيح الثلاثي (`Clarify ➔ Simplify ➔ Ask Skip`)، موافقة `Cross-Exam`، بث `Streaming TTS`، ودمج `Evaluator Agent` المتوازي وشاشة التقرير وتصدير `PDF`.
- **الأسبوع 4 (الاختبار والتقوية وجاهزية الديمو):** اختبار متكامل على 3 مشاريع تخرج حقيقية، ضبط زمن الاستجابة، وبروفة العرض الحي (5 دقائق).

### 4.6 مخطط جانت والمعالم الرئيسية (`2.6 Gantt Charts` — `Table 2.9` & `Figure 2.6.1` — ص 21)

#### المعالم الخمسة (`Table 2.9: Key Project Milestones`):
- **M1 (اليوم 3):** دمج `contracts.py` المجمد وقاعدة `Docker` و`Mock Stubs` في فرع `dev`.
- **M2 (نهاية الأسبوع 1):** حلقة `WebSocket` عاملة بين الواجهة والخلفية على بيانات وهمية + حسم قرار `STT`.
- **M3 (نهاية الأسبوع 2):** اكتمال `Pre-Session Crew` وتوليد أسئلة حقيقية مرتبطة بأدلة وصوت جاهز مسبقاً.
- **M4 (نهاية الأسبوع 3):** اكتمال حلقة المناقشة الحية التفاعلية وتقرير الـ `Rubric` الشامل من البداية للنهاية.
- **M5 (نهاية الأسبوع 4):** نسخة عرض مختبرة ومحققة لزمن الاستجابة مع التوثيق النهائي.

#### المسار الحرج (`Critical Path`):
`contracts.py` ➔ `WebSocket & Audio Buffer Manager` ➔ `Pre-Session Question Bank` ➔ `Live Examiner Loop` ➔ `Post-Session Evaluator` ➔ `Full System Testing`

---

## 5. الفصل الثالث: تحليل النظام (Chapter 3: System Analysis — ص 22–38)

يحوّل هذا الفصل الخطة الهندسية من الفصل الثاني إلى نموذج تشغيلي وتحليلي دقيق يصف سير العمل، والمتطلبات الوظيفية وغير الوظيفية، والجهات الفاعلة (`Actors`)، ومخطط ومواصفات حالات الاستخدام (`Use Cases`).

### 5.1 سير العمل (`3.1 Workflow` — `Figure 3.1.1` — ص 22–24)

يُقسّم سير العمل إلى **3 مراحل متسلسلة** عبر **4 مسارات (`4 Swimlanes`)** في `Figure 3.1.1` (فريق الطلاب، واجهة `Next.js`، خلفية `FastAPI` + `Chair`، ووكلاء الذكاء الاصطناعي وواجهات الصوت السحابية):

#### المرحلة 1: الإعداد المسبق وطاقم البحث متعدد الوكلاء (`Stage 1: Pre-Session Setup & Multi-Agent Research Crew`)
1. **إعداد الجلسة:** رفع ملف `PDF`، إدخال رابط `GitHub` عام، تسجيل من **1 إلى 12 طالباً** بأدوار (`Frontend`, `Backend`, `AI`, `Fullstack`)، واختيار مدة الجلسة (**5–40 دقيقة**).
2. **التحقق والاستيعاب المعزول:** يتحقق `FastAPI` من المدخلات، يُصدر `session_id` و`session_token`، ويطلق استيعاباً غير حاجب (`Non-blocking`). ينفّذ `Path Classifier` أمر `git clone --depth 1`، يثبّت `commit_sha`، يكشف المسارات الموجودة (`FE/BE/AI`)، يحظر `.env` وملفات الأسرار، يقتصر على امتدادات الكود المسموحة، ويُعطّل تلقائياً شخصيات الممتحنين التي لا يوجد لها كود في المستودع.
3. **الفحص متعدد الوكلاء والفهرسة:** يستخرج `Docs Analyst Agent` نص الـ `PDF` عبر `PyMuPDF` (`asyncio.to_thread`)، بينما يفحص `ReAct Code Auditor Agent` ملفات الكود المسموحة ويُفهرس المقاطع مع بياناتها الوصفية (`Metadata`) في `pgvector`.
4. **تخطيط الأسئلة وتوليد الصوت المسبق:** يكشف `Question & Consistency Planner Agent` تناقضات الـ `PDF` مقابل الكود، يحسب عدد الأسئلة حسب المدة وحجم الفريق، يربط كل سؤال بـ `EvidenceItem` و`reference_points`، ويولّد صوت الأسئلة الأساسية بالتوازي عبر `asyncio.gather` حتى تصل الحالة إلى `READY` (`100%`).

#### المرحلة 2: حلقة المناقشة الصوتية الحية (`Stage 2: Live Voice Defense Loop`)
1. **إرسال السؤال وقفل الميكروفون (`Mic Gate`):** تتصل غرفة المناقشة عبر `WebSocket`، تضيء بطاقة الممتحن النشط من بين الـ 5 شخصيات، تعرض الدليل المرتبط في `Evidence Panel`، تقفل `Mic Gate`، وتُشغّل الصوت المُولّد مسبقاً.
2. **التقاط الصوت ثنائي اللغة:** بعد انتهاء الصوت يُفتح الميكروفون؛ يجيب الطالب المستهدف بالعامية المصرية + مصطلحات CS الإنجليزية، وينهي دوره بزر `Space` (الأساسي) أو بسكوت `Silero VAD` (المساعد)، مع بث حزم `PCM 16kHz` (`pcm_s16le`) مختومة بـ `(session_id, participant_id, turn_id, seq)` إلى `Audio Buffer Manager` ثم `Cloud STT`.
3. **قرار الممتحن الواحد وتوجيه الـ Chair:** يُقيّم `Examiner Engine` النص في **استدعاء LLM واحد** يعيد `Structured JSON` يحتوي على:
   - `decision`, `reply_text`, `covered_points`, `missing_points`, `confidence`
   - تقوم آلة `Chair State Machine` الحتمية بتحديث `attempt_level` و`hints_used`، وحفظ الدور فوراً في `PostgreSQL` (`qa_turns`)، وتوجيه المسار التالي: قبول (`Accept`)، أو سلم التوضيح (`clarify ➔ simplify ➔ ask_skip`)، أو طلب موافقة `ask_cross_exam`، ثم بث الرد عبر `Streaming TTS`.

```mermaid
flowchart LR
    Q["Dispatch Question<br/>(Pre-Gen Audio + Evidence)"] --> L["Unlock Mic<br/>Student Answers (PCM 16kHz)"]
    L --> STT["Cloud STT<br/>(Egyptian Arabic + EN CS)"]
    STT --> LLM["Examiner Engine<br/>(1 LLM Call -> Structured JSON)"]
    LLM --> C{"Chair State Machine<br/>Decision"}
    C -->|Correct| A["Accept & Next Turn"]
    C -->|Attempt 1| C1["Clarify (Level 1)"]
    C -->|Attempt 2| C2["Simplify (Level 2)"]
    C -->|Attempt 3| C3["Ask to Skip (Level 3)"]
    C1 --> TTS["Persist qa_turns + Streaming TTS"]
    C2 --> TTS
    C3 --> TTS
    A --> TTS
```

#### المرحلة 3: التقييم البعدي والتقرير (`Stage 3: Post-Session Rubric Evaluation & Reporting`)
1. **الإطلاق وتقسيم المحاضر:** يبدأ تلقائياً بعد آخر سؤال أو يدوياً عبر زر `End Defense`؛ يستعلم الباك إند من جدول `qa_turns` ويفصل الإجابات بدقة حسب `student_id`.
2. **التقييم المتوازي وتصدير التقرير:** يُقيّم `Evaluator Agent` أسئلة كل طالب بالتوازي (`asyncio.gather`) بالـ `Rubric` الموزون (`40% Technical Accuracy`، `30% Depth`، `20% Clarity`، `10% Response to Hints`) مع أخذ `hints_used` في الاعتبار، ويولّد `team_summary` شمولياً (وليس مجرد متوسط حسابي)، ثم يعرض شاشة `/report/{sessionId}` مع زر تصدير `PDF` جاهز للطباعة.

---

### 5.2 المتطلبات الوظيفية (`3.2 Functional Requirements` — `Table 3.2` — ص 24–25)

تضم القائمة **13 متطلباً وظيفياً (`FR-01` إلى `FR-13`)** موزعة على 3 مراحل:

#### أولاً: الإعداد وما قبل الجلسة (`Setup & Pre-Session`)
- **FR-01 (Session Setup):** رفع `PDF`، إدخال رابط `GitHub` عام، تسجيل 1–12 طالباً بأدوار (`Frontend`, `Backend`, `AI`, `Fullstack`)، وتحديد المدة (5–40 دقيقة).
- **FR-02 (Repository Sandboxing & Classification):** تنفيذ `git clone --depth 1`، تثبيت `commit_sha`، تصنيف الملفات إلى `FE/BE/AI` بمنطق بايثون قائم على القواعد، وتعطيل شخصيات الممتحنين التي لا يوجد لها كود.
- **FR-03 (Document & Code Auditing):** استخراج نص الـ `PDF` عبر `PyMuPDF`، فحص ملفات الكود المسموحة عبر `ReAct Code Auditor Agent`، وتخزين التضمينات مع بيانات المصدر في `pgvector`.
- **FR-04 (Question Planning & Pre-Generated Audio):** كشف تناقضات الـ `PDF` مقابل الكود، حساب عدد الأسئلة لكل طالب حسب المدة وحجم الفريق، إرفاق `EvidenceItem` و`reference_points` لكل سؤال، والتوليد المسبق لصوت الأسئلة.

#### ثانياً: غرفة المناقشة الحية (`Live Defense Room`)
- **FR-05 (Real-Time Status & Transition):** عرض تقدم التحليل عبر استطلاع `GET /status` والانتقال التلقائي لغرفة المناقشة عند وصول الحالة إلى `READY`.
- **FR-06 (Question Presentation & Evidence):** إبراز بطاقة الممتحن النشط من بين الشخصيات الخمس، تشغيل صوت السؤال، عرض اسم الطالب المستهدف، وإظهار مقطع الكود أو نص الـ `PDF` في `Evidence Panel`.
- **FR-07 (Voice Capture & Transcription):** فرض `Mic Gate` أثناء صوت الممتحن، التقاط صوت الطالب بصيغة `PCM 16kHz` مع إنهائه بزر `Space` أو `Silero VAD`، وتحويل العامية المصرية + المصطلحات الإنجليزية إلى نص.
- **FR-08 (Interactive Clarification Ladder):** استدعاء LLM واحد يعيد `Structured JSON` إما لقبول الإجابة الصحيحة مع تعليق مختصر، أو قيادة الطالب المتعثر عبر: `clarify` (المحاولة 1) ➔ `simplify` (المحاولة 2) ➔ `ask_skip` (المحاولة 3).
- **FR-09 (Cross-Exam Consent):** قبل سؤال طالب خارج دوره المعلن، يطلب الممتحن موافقته (`ask_cross_exam`) ويرجع لسؤال داخل دوره إذا رفض.

#### ثالثاً: الحفظ والتقارير (`Persistence & Reporting`)
- **FR-10 (Live Turn Persistence):** حفظ كل دور مكتمل (السؤال، النص، القرار، وعدد التلميحات `hints_used`) في `PostgreSQL` (`qa_turns`) فور انتهاء الدور.
- **FR-11 (Manual Session Termination):** السماح بإنهاء المناقشة مبكراً في أي لحظة عبر `End Defense` وتوليد التقييم بناءً على الأدوار المكتملة فقط.
- **FR-12 (Per-Question Rubric Evaluation):** فصل المحاضر لكل طالب وتقييم كل سؤال باستقلالية بالـ `Rubric` الموزون (`40/30/20/10`).
- **FR-13 (Report Viewing & Export):** عرض درجات كل طالب، تفصيل الـ `Rubric`، نقاط القوة والضعف، و`team_summary` الشامل مع تصدير `PDF` بضغطة واحدة.

---

### 5.3 المتطلبات غير الوظيفية (`3.3 Non-Functional Requirements` — `Table 3.3` — ص 26–27)

مُصنفة في **5 محاور جودة رئيسية (`NFR-01` إلى `NFR-05`)**:

| المعرّف | سمة الجودة | المقاييس المستهدفة والآليات المعمارية المنفّذة |
| :---: | --- | --- |
| **NFR-01** | **الأداء والتوسع وزمن الاستجابة** (`3.3.1`) | تشغيل شبه فوري للأسئلة الأساسية عبر الصوت المُولّد مسبقاً؛ زمن استجابة حي للردود `< 2.5 ثانية`؛ تنفيذ غير حاجب لـ `PyMuPDF` (`asyncio.to_thread`) و`git clone` (`asyncio.create_subprocess_exec`)؛ وتوسع سلس لفرق 1–12 طالباً عبر `asyncio.gather`. |
| **NFR-02** | **الأمان وعزل المستودع** (`3.3.2`) | تحقق regex صارم `^https://github\.com/owner/repo$` لمنع `SSRF`؛ حد أقصى `100 MB` و`30 ثانية` للـ clone؛ حظر `.env` والأسرار؛ قائمة بيضاء لامتدادات الكود؛ **عدم تنفيذ أي كود مستنسخ إطلاقاً**؛ مصادقة `WebSocket` عبر `session_token`؛ وإلزام `HTTPS` خارج `localhost`. |
| **NFR-03** | **سهولة الاستخدام وبيئة العرض** (`3.3.3`) | واجهة `Dark Mode` عالية التباين بخط عربي واضح (`Cairo`) مقروء من مسافة `1.5–2 متر`، مع كود LTR ملوّن بخط `JetBrains Mono` عبر `Shiki`؛ اختصار مفتاح `Space`؛ ومؤشر بصري واضح لحالة `Mic Gate`. |
| **NFR-04** | **الموثوقية والإتاحة وسلامة البيانات** (`3.3.4`) | ختم كل إطار `WebSocket` وحزمة صوت بـ `(session_id, participant_id, turn_id, seq)` لإسقاط الحزم القديمة ومنع `Race Conditions`؛ حفظ فوري لكل دور في `PostgreSQL 16` لمنع فقد البيانات عند إعادة التشغيل؛ وآلية إعادة محاولة واحدة (`Single-retry TTS fallback`). |
| **NFR-05** | **قابلية الصيانة والتشغيل البيني** (`3.3.5`) | مصنع مزودين موحد (`Unified Provider Factory`) يسمح بالتبديل الكامل بين الباقة المجانية والمدفوعة عبر `.env` فقط بدون تعديل الكود، مع تجميد العقود في `contracts.py`. |

---

### 5.4 نموذج حالات الاستخدام (`3.4 Use Case Model` — `Table 3.4` & `Figure 3.4.1` — ص 28–29)

#### أولاً: الجهات الفاعلة وأهدافها (`3.4.1 Actors and Goals List` — `Table 3.4` — ص 28)

| الجهة الفاعلة (`Actor`) | النوع | الأهداف الأساسية في النظام |
| --- | --- | --- |
| **Student Team (1–12 Students)** | `Primary Actor` | إعداد جلسة المناقشة (PDF، GitHub، الأدوار، المدة)، الإجابة صوتياً، التفاعل مع التوضيحات أو موافقة `Cross-Exam`، إنهاء الجلسة مبكراً، وعرض وتصدير التقرير النهائي. |
| **AI Defense Engine** (`Crew, Examiner, Evaluator`) | `Secondary / System Actor` | فحص التوثيق والكود، توليد خطة الأسئلة المدعومة بالأدلة، إدارة الاستجواب الصوتي المهيكل، وتقييم الإجابات بالـ `Rubric`. |
| **External Cloud AI & Voice APIs** (`LLM, STT, TTS`) | `External System Actor` | تنفيذ مكالمات الاستدلال اللغوي، تحويل الكلام المصري/الإنجليزي إلى نص، وتوليد أصوات الممتحنين المميزة. |
| **GitHub Platform** | `External System Actor` | توفير ملفات المستودع العام وبيانات الـ commit للنسخ المعزول للقراءة فقط. |

#### ثانياً: مخطط حالات الاستخدام (`3.4.2 Use Case Diagram` — `Figure 3.4.1` — ص 28–29)
داخل حدود المنصة (`AI Defense Committee Platform`) توجد **6 حالات استخدام رئيسية (`UC-01` إلى `UC-06`)** مع علاقات `<<include>>` و`<<extend>>`:
- **UC-01:** `Configure Defense Session`
- **UC-02:** `Analyze Project & Generate Question Bank`
  - `<<include>>` ➔ `Validate & Clone GitHub Repo` (مرتبط بـ GitHub Platform)
  - `<<include>>` ➔ `Extract PDF Text (PyMuPDF)`
  - `<<include>>` ➔ `Pre-generate Question Audio` (مرتبط بـ Cloud AI & Voice APIs)
- **UC-03:** `Conduct Live Voice Defense Session`
  - `<<include>>` ➔ `Display Source Evidence`
  - `<<include>>` ➔ `Transcribe Spoken Answer`
  - `<<extend>>` ⬅ `Run Clarification Ladder`
  - `<<extend>>` ⬅ `Request Cross-Exam Consent`
  - `<<extend>>` ⬅ **UC-04:** `End Defense Session Early`
- **UC-05:** `Generate Per-Question Evaluation Report`
- **UC-06:** `View & Export Evaluation Report (PDF)`

---

### 5.5 صيغ حالات الاستخدام الثلاث (`3.5 Use Case Formats` — ص 29–38)

تم توثيق حالات الاستخدام الست وفق منهجية هندسة البرمجيات كائنية التوجه (`OOA`) عبر **3 مستويات متدرجة من التفصيل**:
1. **`3.5.1 Brief Use Case Formats` (ص 29–30):** فقرة موجزة تشرح الهدف والتدفق الأساسي لكل من `UC-01` إلى `UC-06`.
2. **`3.5.2 Casual Use Case Formats` (ص 30–31):** تقسيم كل حالة إلى سيناريو النجاح الرئيسي (`Main Success Scenario`) والسيناريوهات البديلة (`Alternative Scenarios`).
3. **`3.5.3 Fully Dressed Use Cases` (`Tables 3.5 – 3.10` — ص 32–37):** المواصفة الرسمية الكاملة لكل حالة استخدام بجميع الحقول الـ 13 (الوصف، الفاعل الرئيسي والثانوي، أصحاب المصلحة، الشروط المسبقة، الشروط البعدية للنجاح والفشل، الخطوات المرقّمة، الاستثناءات والامتدادات، المتطلبات الخاصة، التكرار، والملاحظات).

#### ملخص الجداول الكاملة (`Tables 3.5 – 3.10`):

| الحالة والجدول | الصفحة | الشروط المسبقة (`Preconditions`) | ناتج النجاح (`Success Postcondition`) | أبرز السيناريوهات البديلة (`Extensions`) |
| --- | :---: | --- | --- | --- |
| **UC-01: Configure Defense Session** (`Table 3.5`) | 32 | فتح شاشة `Setup` بمتصفح مدعوم وإنترنت. | حفظ بيانات الجلسة والفريق والـ `PDF` في `PostgreSQL` وإصدار `session_id` و`session_token` وإطلاق `UC-02`. | `2a` ملف PDF مفقود/تالف ➔ منع الإرسال برسالة خطأ.<br>`3a` رابط GitHub يخالف الـ regex أو خاص ➔ خطأ فوري دون بدء الاستيعاب. |
| **UC-02: Analyze Project & Generate Question Bank** (`Table 3.6`) | 33 | `PDF` صالح + رابط `GitHub` عام + قائمة 1–12 طالباً والمدة محفوظة في القاعدة. | تثبيت `commit_sha`، حفظ التضمينات في `pgvector`، اختيار الممتحنين النشطين، حفظ بنك الأسئلة والأدلة والصوت، والحالة `READY`. | `2a` تجاوز الـ clone حد `100 MB` أو `30 s` ➔ إيقاف وحذف المجلد المؤقت والحالة `FAILED`.<br>`2b` لا توجد ملفات AI ➔ تعطيل ممتحن AI (`is_active = false`).<br>`6a` فشل TTS ➔ إعادة محاولة واحدة ثم تحويله لـ live fallback. |
| **UC-03: Conduct Live Voice Defense Session** (`Table 3.7`) | 34 | الحالة `READY` + وجود بنك الأسئلة والصوت + `session_token` صالح + صلاحية الميكروفون (`HTTPS`/`localhost`). | اكتمال وحفظ جميع الأدوار في `qa_turns` وتحول الحالة إلى `EVALUATING`. | `2a` سؤال `Cross-Exam` ➔ طلب الموافقة أولاً والبديل سؤال داخل الدور عند الرفض.<br>`4a` حزمة قديمة (`frame.turn_id != active_turn_id`) ➔ إسقاطها بصمت.<br>`6a` إجابة خاطئة/ناقصة ➔ `clarify` (1) ➔ `simplify` (2) ➔ `ask_skip` (3). |
| **UC-04: End Defense Session Early** (`Table 3.8`) | 35 | وجود جلسة مناقشة حية نشطة (`UC-03`). | إغلاق حلقة الـ `WebSocket` بنظافة، إرسال `SESSION_COMPLETED`، وتشغيل `UC-05` على الأدوار المكتملة. | `3a` الضغط على `Cancel` في نافذة التأكيد ➔ استمرار المناقشة بلا انقطاع أو فقدان بيانات. |
| **UC-05: Generate Per-Question Evaluation Report** (`Table 3.9`) | 36 | انتهاء الجلسة ووجود دور واحد مكتمل على الأقل في `qa_turns`. | حفظ درجات الـ `Rubric` الفردية (0–100 + حتى 3 نقاط قوة و3 ضعف) و`team_summary` الشامل في جدول `reports` والحالة `COMPLETED`. | `1a` طالب لم يُجب على أي دور بسبب الإنهاء المبكر ➔ وسمه `Not Evaluated` بدلاً من إعطائه `0%`. |
| **UC-06: View & Export Evaluation Report** (`Table 3.10`) | 37 | اكتمال توليد التقرير (`UC-05`) وحفظه في `PostgreSQL`. | عرض التقرير على `/report/{sessionId}` وإتاحة تصديره كملف `PDF` منسّق للطباعة. | `1a` انتهاء الجلسة بصفر أدوار مجابة ➔ عرض إشعار `Insufficient Data` بدل درجات وهمية. |

#### تخطيط غرفة المناقشة وتسلسل رسائل `WebSocket` (`Figure 3.5.1` — ص 38)
يربط الشكل الأخير في الفصل الثالث بين واجهة المستخدم والبروتوكول الشبكي في لوحتين متجاورتين:
- **اللوحة A (تصميم واجهة `Defense Room` بوضع `Dark Mode`):**
  - شريط علوي: رقم الجلسة (`Session #4821`)، عدّاد الأدوار (`Turn 3 / 10`)، المؤقت (`Timer`)، وزر `End Defense`.
  - صف بطاقات الممتحنين الخمسة (`Frontend`, `Backend [Speaking]`, `AI/ML`, `Project`, `Trade-off`).
  - عمود أيسر: السؤال النشط، اسم الطالب المستهدف، مستوى المحاولة (`Attempt Level`)، عدد التلميحات (`Hints Used`)، وحالة الـ `STT`.
  - عمود أيمن: `Evidence Panel (Shiki)` يعرض اسم الملف ورقم السطور والكود الملوّن.
  - شريط سفلي: حالة الميكروفون (`MIC UNLOCKED / LOCKED`)، حالة `Silero VAD`، وزر `Press [SPACE] to Finish`.
- **اللوحة B (تسلسل رسائل دور `turn_id` واحد عبر `WebSocket`):**

```mermaid
sequenceDiagram
    participant FE as Next.js Frontend
    participant BE as FastAPI WS & Chair
    participant AI as STT / LLM / TTS
    participant DB as PostgreSQL

    FE->>BE: SESSION_START (session_token)
    BE->>FE: EXAMINER_SPEAK_START + AUDIO_URL
    Note over FE: Mic Gate LOCK + Play Pre-Gen Audio
    BE->>FE: EXAMINER_SPEAK_END
    Note over FE: Mic UNLOCK + Listen
    FE->>BE: PCM 16kHz Chunks (turn_id, seq)
    FE->>BE: ANSWER_DONE (Space / Silero VAD)
    BE->>AI: Buffered Audio -> Cloud STT
    AI-->>BE: Bilingual Transcript
    BE->>AI: Examiner Engine (1 LLM Call)
    AI-->>BE: Structured JSON (decision, reply_text)
    BE->>DB: Persist Turn (qa_turns, hints_used)
    BE->>AI: Stream reply_text -> Streaming TTS
    AI-->>FE: Streaming TTS Audio Reply (< 2.5 s) -> Advance Turn
```

---

## 6. ما تم تنفيذه تقنياً في دمج وتنسيق ملف التوثيق

عند دمج ملفي الـ Word المرفقين لإنتاج الملف النهائي [AI_Defense_Committee_Documentation.docx](file:///home/mostafarabea/.gemini/antigravity/scratch/ai-defense-committee-docs/AI_Defense_Committee_Documentation.docx)، تم تنفيذ الخطوات الهندسية التالية لضمان عدم تلف أي تنسيق أو صورة أو جدول:

1. **فصل الجزء الصحيح فقط من الملف الأول:** استخراج الصفحات التمهيدية و`Abstract` و`Chapter 1` بالكامل (حتى نهاية `Table 1.4`) واستبعاد فصول المشروع القديم (`Arrhythmia` — شباتر 2 إلى 5) بالكامل مع حذف ~6 ميجابايت من الصور القديمة غير المستخدمة.
2. **عزل الأنماط والترقيم (`Style & Numbering Isolation`):** استيراد أنماط الملف الأول ببادئة مستقلة (`Front_*`) وترحيل معرّفات القوائم (`abstractNumId` و`numId` بزيادة `+100`) حتى لا تتداخل مع أنماط وترقيم القوائم في شابتر 2 و3.
3. **إعادة تعيين المعرّفات والعلاقات (`Relationships & IDs`):** نسخ الصور الست الخاصة بالغلاف والفصل الأول بأسماء مستقلة (`front_image1.jpeg`–`front_image6.jpeg`) وإعادة ترقيم معرّفات `rId` و`docPr/@id` و`bookmark/@id` لمنع أي تعارض XML داخل Word أو WPS Office.
4. **إصلاح مشاكل العرض والصفحات:**
   - إصلاح سطر عنوان `Chapter 1: Introduction` الذي كان يحمل خاصية `line="0" lineRule="exact"` مما كان يخفيه في بعض المحررات.
   - استبدال 24 سطراً فارغاً قبل `Chapter 1` والأسطر الفارغة قبل `1.4 Definitions` بفواصل صفحات نظيفة (`pageBreakBefore`) وربط إطارات الصفحات بالعناوين لتظهر كل صفحة بإطارها الكامل.
   - تنظيف الأسطر الفارغة الزائدة داخل خلايا `Table 1.4` بحيث يظهر الجدول بالكامل داخل صفحة 11 دون خروج الصف الأخير (`Rubric`) في صفحة منفصلة.
   - حذف الأسطر الفارغة بعد `Table 1.4` لمنع ظهور صفحة بيضاء فارغة قبل `Chapter 2`.
5. **توحيد ترقيم الصفحات المستمر:** إزالة إعادة تعيين الترقيم (`pgNumType start`) من المقاطع الوسطى ومن بداية شابتر 2 بحيث يبدأ `Chapter 2` تلقائياً في صفحة **12 (`12 | Page`)** ويستمر الترقيم التلقائي بسلاسة حتى صفحة **38**.
6. **التحقق الشامل:** فحص سلامة أرشيف الـ ZIP وجميع ملفات XML وفتح الملف عبر `python-docx` وتحويله إلى PDF ومراجعة الصفحات بصرياً.

---

## 7. ملاحظات مراجعة وتوحيد مهمة قبل التسليم والمناقشة (Audit Checklist)

أثناء المراجعة التفصيلية للفصول الثلاثة، رصدنا **5 نقاط تناقضية صغيرة** يُفضّل توحيدها قبل الطباعة والتسليم النهائي للجنة الإشراف:

- [ ] **1. توحيد عدد أعضاء الفريق والمدة الزمنية بين الفصل الأول والثاني:**
  - صفحة الغلاف والفصل الأول (`1.1`) يذكران **10 أعضاء** وعقد تنفيذ **4 أشهر** (`4-month implementation contract`).
  - الفصل الثاني (`2.1`, `2.3`, `2.5`, `2.6`) يذكر **6 مهندسين** (`six engineers`) ونافذة تنفيذ **4 أسابيع** (`four-week sprint window`).
  - داخل القسم `2.3(A)(3)` (`Team Competency Alignment`) يوجد خطأ مطبعي في توزيع الأرقام: مكتوب *"The six-engineer team is assigned: **Six** AI Engineers... **One** Backend Engineer... **Four** Frontend Engineer"* (ومجموعهم 11 بينما `Table 2.7` يعرض 4 AI + 1 BE + 1 FE = 6). يُنصح بتوحيد الأرقام لتطابق واقع الفريق العشرة (أو توضيح أن الـ 6 أدوار في `Table 2.7` موزعة على أعضاء الفريق الـ 10).
- [ ] **2. توحيد رقم زمن الاستجابة المستهدف (`Live Latency Target`):**
  - الفصل الثاني (`2.3`, `2.5`) يذكر `under 2 seconds` (و`R-02` يذكر `> 3 s`).
  - الفصل الثالث (`3.3.1`, `Figure 3.1.1`, `Figure 3.5.1`) يذكر `< 2.5 seconds`.
  - يُفضّل اعتماد رقم واحد موحّد (مثلاً `< 2.5 seconds`) في الفصلين.
- [ ] **3. تحديث الفهارس في الصفحات 2–6 (`Contents`, `Tables`, `List of Figures`):**
  - هذه الصفحات لا تزال تحتوي على عناوين وأرقام صفحات من تمبليت مشروع `Arrhythmia` القديم (مثل `Upload ECG`, `Patient Profile`, `Chapter 4` و`Chapter 5`). يجب تحديثها لتطابق عناوين وجداول وأشكال وأرقام صفحات **AI Defense Committee** الفعلية المذكورة في هذا الدليل.
- [ ] **4. تعديل عنوان القسم `1.3`:**
  - العنوان الحالي هو `1.3 Visual Placeholder — Product Overview`، وبما أن الصور النهائية أصبحت مضافة فعلياً في الصفحة 10، يُفضّل تغيير العنوان إلى `1.3 Product Overview` (وحذف كلمة `Placeholder`).
- [ ] **5. إضافة أرقام الصفحات في تذييل الصفحات 7–11 (اختياري للتناسق):**
  - الصفحات 2–6 مرقمة نصياً (`2 | P a g e` – `6 | P a g e`)، والصفحات 12–38 مرقمة تلقائياً في الـ Footer (`12 | Page` – `38 | Page`)، بينما صفحات `Abstract` و`Chapter 1` (7–11) بدون ترقيم ظاهر في الأسفل. توحيد الـ Footer في الصفحات 7–11 سيعطي التوثيق مظهراً أكاديمياً متكاملاً.
