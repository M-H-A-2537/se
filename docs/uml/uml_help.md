# نمودارهای UML پروژه TermPilot

مشخصه | مقدار
--- | ---
نام پروژه | TermPilot
عنوان | مترجم هوشمند و چندسکویی دستورات خط فرمان
شناسه سند | `02`
نسخه سند | `0.2`
تاریخ | `2026-12-28` (28 December 2026)
سند مبنا | `SRS-TP-0.2`
سند فنی مرتبط | `Translation_Matrix_v0.1.md`
زبان پیاده‌سازی | Rust
سیستم‌عامل‌های هدف | Windows، Linux و macOS
Shellهای اصلی | PowerShell، Bash و Zsh
وضعیت | نسخه دوم UML برای نسخه 1.0

---

## 1. هدف سند

این سند، نسخه دوم مدل‌های UML پروژه TermPilot را بر اساس نیازمندی‌های سند `SRS_README.md` نسخه `SRS-TP-0.2` و ماتریس ترجمه `Translation_Matrix_v0.1.md` مشخص می‌کند. هدف، توصیف ساختار ایستا، رفتار زمان اجرا، تعامل اجزای اصلی و مرزهای سیستم است تا طراحی، پیاده‌سازی Rust و آزمون‌های نسخه 1.0 بر مبنای یک طرح مشترک انجام شوند.

TermPilot ورودی را از دو مسیر دریافت می‌کند: (1) درخواست زبان طبیعی انگلیسی در موتور قاعده‌محور، یا زبان طبیعی دیگر در صورت فعال‌بودن و اتصال موفق AI؛ و (2) دستور Shell از زیرمجموعه تعریف‌شده Bash، PowerShell یا Zsh. ورودی پذیرفته‌شده به نمایش میانی مستقل از سیستم‌عامل (IR) تبدیل می‌شود. دستور استاندارد مبتنی بر Linux و دستور مقصد هر دو مستقل از همان IR تولید می‌شوند.

**اصل مهم مدل‌سازی:** دستور متنی Linux صرفاً خروجی قابل‌نمایش مرحله اول است. منبع اصلی معنا برای ترجمه مقصد و اجرای عملیات، شیء IR معتبر است؛ بنابراین Backend مقصد نباید متن دستور Linux را دوباره تجزیه کند.

## 2. دامنه مدل‌ها و فرض‌های طراحی

1. مدل‌ها فقط قابلیت‌های تعریف‌شده در SRS نسخه 0.2 و کاتالوگ `Translation_Matrix_v0.1.md` را پوشش می‌دهند.
2. نسخه 1.0 ده عملیات ضروری `OP-001` تا `OP-010` را در سه Backend اصلی پوشش می‌دهد. `OP-011` و `OP-012` عملیات مهم و تکمیلی‌اند و برای پذیرش پایه نسخه 1.0 الزامی نیستند.
3. موتور قاعده‌محور زبان طبیعی در نسخه اول فقط انگلیسی است. درخواست زبان طبیعی غیرانگلیسی فقط در صورت فعال‌بودن AI، اتصال موفق به API و اعتبارسنجی خروجی ساخت‌یافته پذیرفته می‌شود.
4. پشتیبانی از دستور Shell به زبان طبیعی وابسته نیست؛ دستورات در محدوده Parser و نحو تعریف‌شده برای Shell مبدأ پردازش می‌شوند.
5. حالت پیش‌فرض `Translate` است. ترجمه هیچ‌گاه به‌تنهایی باعث اجرا نمی‌شود.
6. اجرای نسخه 1.0 محلی است. اگر سیستم‌عامل مقصد با محیط اجرایی میزبان سازگار نباشد، برنامه فقط دستور مقصد را نمایش می‌دهد و اجرا را غیرفعال می‌کند.
7. `pwd` و `cd` باید در نشست TermPilot مدیریت شوند تا تغییر مسیر در فرمان‌های بعدی همان نشست باقی بماند؛ اجرای یک Shell فرزند برای `cd` کافی نیست.
8. نمایش دستور مقصد و اجرای عملیات دو مسئولیت جدا هستند. اجرای برنامه‌های مستقل باید با آرگومان‌های ساخت‌یافته یا API مناسب انجام شود. رشته Shell فقط در صورت ضرورت و از مسیر قالب ثابت، اعتبارسنجی و نقل‌قول‌گذاری امن مجاز است.
9. در نمودارها، «Backend» به معنی تولیدکننده دستور متنی مقصد است و لزوماً همان مؤلفه‌ای نیست که عملیات را اجرا می‌کند.

## 3. بازیگران و سیستم‌های خارجی

بازیگر / سیستم | نقش در ارتباط با TermPilot
--- | ---
کاربر (User) | واردکردن درخواست یا دستور، انتخاب مبدأ و مقصد، مشاهده ترجمه و درخواست صریح اجرا
سیستم‌عامل میزبان (Host OS) | فراهم‌کردن محیط اجرای TermPilot، مسیر جاری، فایل‌سیستم و امکان اجرای محلی
Shell میزبان | محیط Shell در دسترس برای تعامل یا اجرای کنترل‌شده در میزبان؛ در نسخه 1.0 یکی از PowerShell، Bash یا Zsh
ارائه‌دهنده API هوش مصنوعی (AI Provider) | سرویس خارجی اختیاری برای تبدیل درخواست‌های زبان طبیعی، به‌ویژه زبان‌های غیرانگلیسی، به خروجی ساخت‌یافته پیشنهادی
ذخیره‌سازی محلی | نگهداری اختیاری تنظیمات و تاریخچه ترجمه یا اجرا

## 4. فهرست نمودارها

شناسه | نمودار | هدف اصلی | ارتباط با SRS
--- | --- | --- | ---
UML-01 | نمودار موردکاربرد (Use Case) | نمایش خدمات قابل مشاهده از دید کاربر و سیستم‌های خارجی | UR-1.x، UR-2.x، UR-3.x، UR-5.x
UML-02 | نمودار فعالیت (Activity) | نمایش گردش کامل دریافت ورودی تا ترجمه و اجرای اختیاری | FR-0.x تا FR-8.x، BR-1 تا BR-17
UML-03 | نمودار توالی ترجمه (Translation Sequence) | نمایش همکاری Parser، IR و Backendها در ترجمه | FR-0.x، FR-1.x، FR-2.x، FR-3.x، FR-4.x
UML-04 | نمودار توالی اجرا (Execution Sequence) | نمایش اعتبارسنجی، کنترل میزبان، ریسک و اجرای امن | FR-5.3 تا FR-6.9، NFR-SEC1 تا NFR-SEC6
UML-05 | نمودار کلاس (Class) | نمایش کلاس‌ها، رابط‌ها، تاریخچه، وضعیت اجرا، گزینه‌ها و گزارش خطا | FR-7.1 تا FR-7.5، FR-8.1 تا FR-8.4، BR-1، BR-12، BR-14، NFR-M1، NFR-M2
UML-06 | نمودار مؤلفه‌ها (Component) | نمایش مرزبندی ماژول‌های نرم‌افزار و وابستگی‌ها | C-1 تا C-12، FR-0.x تا FR-8.x
UML-07 | نمودار وضعیت (State Machine) | نمایش چرخه عمر درخواست و نگاشت آن به ExecutionStatus | FR-0.6، FR-1.4، FR-6.x، FR-7.x، FR-8.x
UML-08 | نمودار استقرار (Deployment) | نمایش محل اجرای برنامه، وابستگی‌های محلی و سرویس AI | C-2، C-8، C-9، NFR-C1، NFR-E1 تا NFR-E3

> نمودارها با Mermaid نوشته شده‌اند تا در نمایشگر Markdown گیت‌هاب قابل مشاهده و در مخزن قابل نگهداری باشند. نمودار موردکاربرد با نمودار جریان و شکل‌های بیضی نمایش داده شده است؛ روابط `<<include>>` و `<<extend>>` در برچسب ارتباط‌ها مشخص شده‌اند.

---

## 5. UML-01 — نمودار موردکاربرد (Use Case Diagram)

### 5.1 هدف

این نمودار مرز TermPilot و خدماتی را که کاربر یا سامانه‌های خارجی از آن دریافت می‌کنند نشان می‌دهد. پردازش AI، تاریخچه و اجرای دستور قابلیت‌های مشروط یا اختیاری هستند؛ ترجمه پایه باید بدون AI و بدون اجرای دستور کار کند.

### 5.2 نمودار

```mermaid
flowchart LR
    User["👤 کاربر"]
    Host["🖥️ سیستم‌عامل میزبان"]
    AI["☁️ ارائه‌دهنده API هوش مصنوعی"]
    Store[("ذخیره‌سازی محلی")]

    subgraph TP["مرز سیستم TermPilot"]
        UC1(["واردکردن درخواست زبان طبیعی انگلیسی"])
        UC2(["واردکردن دستور Shell"])
        UC3(["انتخاب Shell مبدأ"])
        UC4(["انتخاب سیستم‌عامل و Shell مقصد"])
        UC5(["تشخیص نوع و تحلیل ورودی"])
        UC6(["ساخت و اعتبارسنجی IR"])
        UC7(["تولید دستور استاندارد Linux"])
        UC8(["تولید دستور مقصد"])
        UC9(["مشاهده توضیح و هشدار ترجمه"])
        UC10(["اجرای کنترل‌شده عملیات با درخواست صریح"])
        UC11(["اعتبارسنجی امنیتی و بررسی میزبان"])
        UC12(["تأیید عملیات حساس"])
        UC14(["مشاهده نتیجه و خطا"])
        UC15(["مدیریت تنظیمات و تاریخچه"])
        UC16(["فعال‌سازی AI و پردازش زبان غیرانگلیسی"])
    end

    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC9
    User --> UC10
    User --> UC12
    User --> UC14
    User --> UC15

    UC1 --> UC5
    UC2 --> UC5
    UC3 --> UC5
    UC4 --> UC8
    UC5 -.->|"<<include>>"| UC6
    UC6 -.->|"<<include>>"| UC7
    UC6 -.->|"<<include>>"| UC8
    UC7 --> UC9
    UC8 --> UC9
    UC10 -.->|"<<include>>"| UC11
    UC12 -.->|"در صورت حساس‌بودن: <<extend>>"| UC10
    UC10 --> UC14
    UC15 --> Store
    UC16 -.->|"<<extend>> تحلیل زبان طبیعی"| UC5
    AI --> UC16
    Host --> UC5
    Host --> UC11
    Host --> UC10
    Store --> UC15
```

### 5.3 توضیح مواردکاربرد

شناسه | موردکاربرد | پیش‌شرط / توضیح | نیازمندی‌های مرتبط
--- | --- | --- | ---
UC-01 | دریافت ورودی طبیعی | موتور قاعده‌محور فقط درخواست انگلیسی را می‌پذیرد؛ زبان دیگر به AI فعال و متصل نیاز دارد. | UR-1.1، UR-1.11، FR-2.1، FR-2.8، FR-2.9
UC-02 | دریافت دستور Shell | ورودی باید متعلق به زیرمجموعه Bash، PowerShell یا Zsh باشد. | UR-1.2، UR-2.1 تا UR-2.5، FR-1.1
UC-03 | تعیین مبدأ و مقصد | کاربر می‌تواند Shell مبدأ، سیستم‌عامل و Shell مقصد را مشخص کند. | UR-1.3، UR-1.4، UR-2.4، FR-0.3، FR-0.4
UC-04 | ترجمه ورودی | ورودی تحلیل و به IR تبدیل می‌شود؛ سپس خروجی Linux و مقصد از IR تولید می‌شوند. | UR-1.5، BR-1، FR-1.5، FR-3.1، FR-4.1
UC-05 | مشاهده ترجمه | دستورهای دو مرحله با برچسب جدا، توضیح و هشدار نمایش داده می‌شوند. | UR-1.5، UR-1.6، UR-5.3، FR-3.2، FR-4.5
UC-06 | اجرای کنترل‌شده | فقط با انتخاب صریح کاربر و سازگاری مقصد با میزبان؛ عملیات حساس نیازمند تأیید است. | UR-1.7، UR-1.8، FR-0.6، FR-6.1 تا FR-6.9
UC-07 | مدیریت تنظیمات و تاریخچه | قابلیت ذخیره‌سازی و تاریخچه قابل غیرفعال‌سازی است. | UR-3.1 تا UR-3.4، FR-7.1 تا FR-7.5
UC-08 | استفاده از AI | استفاده اختیاری است؛ خروجی AI باید ساخت‌یافته و با IR اعتبارسنجی شود. | UR-1.11، UR-3.2، UR-3.3، FR-2.4 تا FR-2.9، NFR-E2، NFR-E3

---

## 6. UML-02 — نمودار فعالیت (Activity Diagram)

### 6.1 هدف

این نمودار مسیر اصلی یک درخواست را از دریافت ورودی تا نمایش ترجمه و، در صورت درخواست صریح، اجرای کنترل‌شده نشان می‌دهد. مسیرهای خطا و رد امن نیز مشخص شده‌اند.

### 6.2 نمودار

```mermaid
flowchart TD
    Start((شروع)) --> Receive["دریافت ورودی و مقصد"]
    Receive --> StatusInit["مقدار اولیه ExecutionStatus = NOT_EXECUTED"]
    StatusInit --> Detect["تشخیص نوع ورودی و Shell مبدأ"]
    Detect --> Type{"نوع ورودی چیست؟"}

    Type -->|"دستور Shell"| ParseShell["اجرای Parser مربوط به Bash / PowerShell / Zsh"]
    Type -->|"زبان طبیعی انگلیسی"| RuleNLP["پردازش با موتور قاعده‌محور انگلیسی"]
    Type -->|"زبان طبیعی غیرانگلیسی"| AIEnabled{"AI فعال، متصل و مجاز است؟"}
    Type -->|"نامشخص یا مبهم"| Clarify["درخواست تعیین نوع ورودی یا Shell مبدأ"]

    AIEnabled -->|"بله"| AIRequest["ارسال درخواست به API و دریافت خروجی ساخت‌یافته"]
    AIEnabled -->|"خیر"| UnsupportedLanguage["ساخت ErrorReport: زبان پشتیبانی‌نشده؛ عدم اجرا"]
    AIRequest --> ValidateAI["اعتبارسنجی پاسخ و تبدیل آن به CandidateIR"]

    ParseShell --> IRCheck["اعتبارسنجی CandidateIR و کاتالوگ عملیات"]
    RuleNLP --> IRCheck
    ValidateAI --> IRCheck
    Clarify --> Detect

    IRCheck --> Valid{"IR معتبر و عملیات/گزینه‌ها پشتیبانی می‌شوند؟"}
    Valid -->|"خیر"| Reject["ساخت ErrorReport و رد امن"]
    Valid -->|"بله"| LinuxRender["تولید دستور استاندارد مبتنی بر Linux از CommandIR"]

    LinuxRender --> TargetRender["تولید دستور مقصد از همان CommandIR"]
    TargetRender --> TargetValid{"معادل معتبر در مقصد وجود دارد؟"}
    TargetValid -->|"خیر"| Reject
    TargetValid -->|"بله"| Display["نمایش دستور Linux، دستور مقصد و توضیح"]

    Display --> Mode{"کاربر اجرای صریح را درخواست کرده است؟"}
    Mode -->|"خیر؛ حالت ترجمه"| SaveTranslate["ساخت HistoryEntry و ذخیره در صورت فعال‌بودن تاریخچه"]
    Mode -->|"بله"| HostCheck{"مقصد روی میزبان فعلی قابل اجراست؟"}

    HostCheck -->|"خیر"| BlockHost["ExecutionStatus = BLOCKED؛ ثبت ErrorReport"]
    HostCheck -->|"بله"| BuildPlan["ساخت ExecutionPlan از CommandIR؛ نه از متن دستور"]
    BuildPlan --> Security["اعتبارسنجی مسیر، آرگومان، گزینه و سیاست اجرا"]
    Security --> Safe{"اعتبارسنجی موفق است؟"}
    Safe -->|"خیر"| BlockSecurity["ExecutionStatus = BLOCKED؛ ثبت ErrorReport"]
    Safe -->|"بله"| Risk{"عملیات حساس است؟"}
    Risk -->|"بله"| Await["ExecutionStatus = AWAITING_CONFIRMATION"]
    Risk -->|"خیر"| Execute
    Await --> Confirm["نمایش هدف و اثر؛ دریافت تأیید صریح"]
    Confirm --> Approved{"کاربر تأیید می‌کند؟"}
    Approved -->|"خیر"| Cancel["ExecutionStatus = CANCELLED"]
    Approved -->|"بله"| Execute["ExecutionStatus = RUNNING؛ اجرای کنترل‌شده"]

    Execute --> Result{"نتیجه اجرا؟"}
    Result -->|"موفق"| Success["ExecutionStatus = SUCCEEDED"]
    Result -->|"ناموفق یا Timeout"| Failure["ExecutionStatus = FAILED؛ ساخت ErrorReport"]

    UnsupportedLanguage --> SaveError["ثبت HistoryEntry در صورت فعال‌بودن تاریخچه"]
    Reject --> SaveError
    BlockHost --> SaveError
    BlockSecurity --> SaveError
    Cancel --> SaveError
    Success --> SaveResult["ثبت HistoryEntry و نتیجه اجرا"]
    Failure --> SaveError
    SaveTranslate --> End((پایان))
    SaveResult --> End
    SaveError --> End
```

### 6.3 قواعد مهم فعالیت

- اگر ورودی مبهم باشد، جریان باید در مرحله تشخیص متوقف و از کاربر رفع ابهام بخواهد؛ نباید IR اجرایی حدس زده شود.
- برای ورودی غیرانگلیسی، نبود AI یا رضایت/اتصال معتبر به معنی رد ورودی است.
- دستور Linux و دستور مقصد هر دو از IR تولید می‌شوند؛ متن Linux واسطه ترجمه دوم نیست.
- در حالت ترجمه، هیچ عملیات تغییردهنده‌ای اجرا نمی‌شود.
- اجرای `OP-001` و `OP-002` از طریق `SessionContext` داخلی مدیریت می‌شود. عملیات دیگر از Execution Plan اعتبارسنجی‌شده و فراخوانی ساخت‌یافته استفاده می‌کنند.
- در صورت ناسازگاری مقصد با میزبان، ترجمه قابل نمایش است اما اجرا انجام نمی‌شود.

---

## 7. UML-03 — نمودار توالی ترجمه (Translation Sequence Diagram)

### 7.1 هدف

این نمودار ترتیب پیام‌ها میان رابط CLI، تحلیل‌گر ورودی، Parser یا موتور زبان طبیعی، IR، Renderer استاندارد Linux و Backend مقصد را نشان می‌دهد.

### 7.2 نمودار

```mermaid
sequenceDiagram
    autonumber
    actor User as کاربر
    participant CLI as CliController
    participant Analyzer as InputAnalyzer
    participant Parser as SourceParser
    participant NLP as RuleBasedNlpEngine
    participant AI as AiProviderAdapter
    participant IRV as IRValidator
    participant Catalog as OperationCatalog
    participant Linux as CanonicalLinuxRenderer
    participant Factory as BackendFactory
    participant Backend as TargetBackend
    participant History as HistoryService

    User->>CLI: submit(rawInput, sourceShell, targetSpec)
    CLI->>Analyzer: classifyAndResolve(rawInput, sourceShell)

    alt ورودی دستور Shell است
        Analyzer->>Parser: parse(rawInput, sourceShell)
        alt نحو و گزینه‌ها قابل تحلیل‌اند
            Parser-->>Analyzer: CandidateIR(rawOperation, rawArguments, rawOptions)
        else نحو نامعتبر یا خارج از دامنه است
            Parser-->>Analyzer: ErrorReport(PARSE_ERROR / UNSUPPORTED_OPERATION)
        end
    else درخواست طبیعی انگلیسی است
        Analyzer->>NLP: interpret(NaturalLanguageRequest)
        alt الگوی شناخته‌شده و پارامترها کامل‌اند
            NLP-->>Analyzer: CandidateIR ساخت‌یافته
        else درخواست مبهم یا ناقص است
            NLP-->>Analyzer: ErrorReport(AMBIGUOUS_INPUT / INVALID_INPUT)
        end
    else درخواست طبیعی غیرانگلیسی است
        alt AI فعال، متصل و رضایت کاربر ثبت شده است
            Analyzer->>AI: interpret(NaturalLanguageRequest)
            alt پاسخ ساخت‌یافته معتبر دریافت شد
                AI-->>Analyzer: CandidateIR ساخت‌یافته
            else خطای API یا پاسخ نامعتبر
                AI-->>Analyzer: ErrorReport(AI_PROVIDER_ERROR)
            end
        else AI فعال/متصل نیست یا رضایت وجود ندارد
            Analyzer-->>CLI: ErrorReport(UNSUPPORTED_LANGUAGE)
            CLI-->>User: اعلام زبان پشتیبانی‌نشده؛ بدون ترجمه و اجرا
            opt تاریخچه فعال است
                CLI->>History: append(HistoryEntry, NOT_EXECUTED, ErrorReport)
                History-->>CLI: stored
            end
        end
    end

    alt CandidateIR با موفقیت تولید شده است
        Analyzer->>IRV: validateAndNormalize(candidateIR)
        IRV->>Catalog: validateOperationAndOptions(rawOperation, rawArguments, rawOptions)
        Catalog-->>IRV: operationDefinition / unsupportedReason
        alt IR معتبر است
            IRV-->>Analyzer: ValidationResult(VALIDATED, CommandIR)
            Analyzer-->>CLI: validatedCommandIR
            CLI->>Linux: render(validatedCommandIR)
            Linux-->>CLI: canonicalLinuxCommand
            CLI->>Factory: create(targetSpec)
            Factory-->>CLI: targetBackend
            CLI->>Backend: translate(validatedCommandIR)
            Backend-->>CLI: targetCommand + warnings
            CLI-->>User: نمایش دستور Linux و دستور مقصد جداگانه
            Note over CLI,User: ترجمه به معنی اجرا نیست؛ ExecutionStatus برابر NOT_EXECUTED باقی می‌ماند.
            opt تاریخچه فعال است
                CLI->>History: append(HistoryEntry, NOT_EXECUTED)
                History-->>CLI: stored
            end
        else IR، عملیات یا گزینه نامعتبر است
            IRV-->>CLI: ValidationResult(REJECTED, ErrorReport)
            CLI-->>User: نمایش علت رد و توقف
            opt تاریخچه فعال است
                CLI->>History: append(HistoryEntry, NOT_EXECUTED, ErrorReport)
                History-->>CLI: stored
            end
        end
    else CandidateIR تولید نشده و ErrorReport موجود است
        Analyzer-->>CLI: ErrorReport
        CLI-->>User: نمایش خطا؛ بدون ترجمه و بدون اجرا
        opt تاریخچه فعال است
            CLI->>History: append(HistoryEntry, NOT_EXECUTED, ErrorReport)
            History-->>CLI: stored
        end
    end
```

### 7.3 قرارداد تعامل

پیام / داده | توضیح
--- | ---
`rawInput` | متن خامی که کاربر وارد کرده است
`sourceShell` | Shell مبدأ انتخاب‌شده یا تشخیص‌داده‌شده
`targetSpec` | ترکیب سیستم‌عامل و Shell مقصد
`candidateIR` | خروجی اولیه Parser یا موتور NLP؛ داده غیرقابل‌اعتماد و هنوز مجاز به ترجمه اجرایی یا اجرا نیست
`validatedIR` | IR نرمال‌شده و معتبر که عملیات و آرگومان‌های آن در کاتالوگ تأیید شده‌اند
`canonicalLinuxCommand` | رشته نمایشی مرحله اول که از IR تولید شده است
`targetCommand` | رشته نمایشی مقصد که Backend از همان IR تولید می‌کند
`warnings` | هشدار تفاوت معنا، محدودیت یا نیاز به بررسی کاربر

**قید طراحی:** Backend مقصد نباید `canonicalLinuxCommand` را به‌عنوان ورودی Parser دریافت کند. ورودی Backend مقصد فقط `validatedIR` و `targetSpec` است. این قید از BR-1 و NFR-M1 ناشی می‌شود.

---

## 8. UML-04 — نمودار توالی اجرای کنترل‌شده (Execution Sequence Diagram)

### 8.1 هدف

این نمودار نشان می‌دهد چرا تولید دستور متنی با اجرای آن یکی نیست. اجرای عملیات تنها پس از درخواست صریح، کنترل سازگاری میزبان، اعتبارسنجی و تأیید لازم انجام می‌شود.

### 8.2 نمودار

```mermaid
sequenceDiagram
    autonumber
    actor User as کاربر
    participant CLI as CliController
    participant Controller as ExecutionController
    participant Host as HostCapabilityChecker
    participant Validator as SecurityValidator
    participant Risk as RiskClassifier
    participant Confirm as ConfirmationService
    participant Builder as ExecutionPlanBuilder
    participant Session as SessionOperationHandler
    participant File as FileOperationHandler
    participant Output as OutputHandler
    participant Runner as SafeProcessRunner
    participant History as HistoryService

    User->>CLI: requestExecute(validatedCommandIR)
    CLI->>Controller: execute(validatedCommandIR, targetSpec)
    Controller->>Host: canExecuteLocally(targetSpec)

    alt مقصد با میزبان سازگار نیست
        Host-->>Controller: false
        Controller->>Controller: setStatus(BLOCKED)
        Controller-->>CLI: ErrorReport(TARGET_UNAVAILABLE)
        CLI-->>User: نمایش ترجمه؛ اعلام عدم امکان اجرای محلی
        opt تاریخچه فعال است
            Controller->>History: append(HistoryEntry, BLOCKED, ErrorReport)
            History-->>Controller: stored
        end
    else مقصد در میزبان قابل اجراست
        Host-->>Controller: true
        Controller->>Validator: validate(validatedCommandIR, targetSpec)
        alt اعتبارسنجی ناموفق
            Validator-->>Controller: ErrorReport(VALIDATION_ERROR_OR_SECURITY_VIOLATION)
            Controller->>Controller: setStatus(BLOCKED)
            Controller-->>CLI: ExecutionBlocked(ErrorReport)
            CLI-->>User: نمایش دلیل رد؛ هیچ عملیاتی اجرا نشد
            opt تاریخچه فعال است
                Controller->>History: append(HistoryEntry, BLOCKED, ErrorReport)
                History-->>Controller: stored
            end
        else اعتبارسنجی موفق
            Validator-->>Controller: valid
            Controller->>Risk: classify(validatedCommandIR)
            Risk-->>Controller: riskLevel
            opt عملیات نیازمند تأیید است
                Controller->>Controller: setStatus(AWAITING_CONFIRMATION)
                Controller->>Confirm: requestConfirmation(target, effect, riskLevel)
                Confirm-->>User: نمایش هدف دقیق، اثر و سطح ریسک
                User-->>Confirm: approve / cancel
                Confirm-->>Controller: confirmationResult
                alt کاربر لغو کرده است
                    Controller->>Controller: setStatus(CANCELLED)
                end
            end
            alt وضعیت CANCELLED است
                Controller-->>CLI: ExecutionCancelled
                CLI-->>User: اعلام لغو؛ بدون اجرا
                opt تاریخچه فعال است
                    Controller->>History: append(HistoryEntry, CANCELLED)
                    History-->>Controller: stored
                end
            else اجرا مجاز است
                Controller->>Builder: build(validatedCommandIR, targetSpec)
                Builder-->>Controller: executionPlan
                Controller->>Controller: setStatus(RUNNING)
                alt عملیات داخلی نشست (OP-001 یا OP-002)
                    Controller->>Session: executeSessionOperation(executionPlan)
                    Session-->>Controller: executionResult
                else خواندن فایل متنی (OP-009)
                    Controller->>File: readUtf8(path, maxBytes)
                    File-->>Controller: content / readError
                else چاپ متن (OP-010)
                    Controller->>Output: writeLiteral(text)
                    Output-->>Controller: outputResult
                else عملیات مبتنی بر فرایند ساخت‌یافته
                    Controller->>Runner: run(program, structuredArgs, timeout)
                    Runner-->>Controller: stdout, stderr, exitCode
                end
                alt عملیات موفق است
                    Controller->>Controller: setStatus(SUCCEEDED)
                else عملیات شکست خورده یا Timeout شده است
                    Controller->>Controller: setStatus(FAILED)
                    Controller->>Controller: create ErrorReport(EXECUTION_ERROR_OR_TIMEOUT)
                end
                opt تاریخچه فعال است
                    Controller->>History: append(HistoryEntry, executionStatus, optional ErrorReport)
                    History-->>Controller: stored
                end
                Controller-->>CLI: ExecutionResult
                CLI-->>User: نمایش نتیجه، خروجی، کد خروج و گزارش خطا در صورت وجود
            end
        end
    end
```

### 8.3 قواعد امنیتی مستفاد از SRS

1. `ExecutionController` متن خام ورودی کاربر یا رشته دستور تولیدشده را مستقیماً اجرا نمی‌کند.
2. `ExecutionPlanBuilder` از IR معتبر، برنامه اجرایی و آرگومان‌های ساخت‌یافته تولید می‌کند.
3. عملیات مسیر جاری و تغییر مسیر باید توسط `SessionOperationHandler` در خود نشست انجام شوند.
4. برای عملیات حساس، تأیید شامل هدف دقیق و محدوده اثر است؛ پاسخ لغو باید پیش از هر تغییر وضعیت، اجرای عملیات را متوقف کند.
5. اگر استفاده از Shell string اجتناب‌ناپذیر باشد، تنها قالب کنترل‌شده مختص Shell مقصد مجاز است و مسیر مربوط باید آزمون تزریق فرمان داشته باشد.
6. در صورت شکست اعتبارسنجی یا نامشخص‌بودن اثر، عملیات اجرا نمی‌شود.

---

## 9. UML-05 — نمودار کلاس (Class Diagram)

### 9.1 هدف

این نمودار ساختار ایستای هسته TermPilot را نشان می‌دهد. کلاس‌های ورودی، Parserها، IR، Rendererها، Backendها، امنیت، اجرا و ذخیره‌سازی از یکدیگر جدا شده‌اند تا وابستگی به سیستم‌عامل وارد هسته معنایی نشود.

### 9.2 نمودار

```mermaid
classDiagram
    direction TB

    class TermPilotApp {
        +run() Result
    }
    class CliController {
        +readRequest() InputRequest
        +displayTranslation(result) void
        +displayExecution(result) void
        +displayError(error) void
    }
    class TranslationService {
        +translate(request) TranslationResult
    }
    class InputRequest {
        +rawText: String
        +inputType: InputType
        +sourceShell: OptionalShellType
        +target: TargetSpec
        +mode: ExecutionMode
    }
    class InputAnalyzer {
        +classify(request) InputType
        +resolveSource(request) ShellType
    }
    class InputType {
        <<enumeration>>
        SHELL_COMMAND
        NATURAL_LANGUAGE
        UNKNOWN
    }
    class SourceParser {
        <<interface>>
        +parse(text, shell) Result
    }
    class BashParser
    class PowerShellParser
    class ZshParser

    class NaturalLanguageRequest {
        +text: String
        +language: String
        +aiConsent: bool
    }
    class NaturalLanguageProcessor {
        <<interface>>
        +interpret(request: NaturalLanguageRequest) Result
        +supportsLanguage(language: String) bool
    }
    class RuleBasedNlpEngine {
        +interpret(request: NaturalLanguageRequest) Result
        +supportsLanguage(language: String) bool
    }
    class AiProviderAdapter {
        +interpret(request: NaturalLanguageRequest) Result
        +supportsLanguage(language: String) bool
        +isAvailable() bool
    }

    class CandidateIR {
        +rawOperation: String
        +rawArguments: Map
        +rawOptions: Map
    }
    class ValidationResult {
        +status: ValidationStatus
        +validatedCommand: OptionalCommandIR
        +errors: List
    }
    class ValidationStatus {
        <<enumeration>>
        UNVALIDATED
        VALIDATED
        REJECTED
    }
    class CommandIR {
        +operation: OperationKind
        +arguments: OperationArguments
        +options: OperationOptions
    }
    class OperationKind {
        <<enumeration>>
        GET_CURRENT_DIRECTORY
        CHANGE_DIRECTORY
        LIST_DIRECTORY
        CREATE_DIRECTORY
        COPY_FILE
        MOVE_OR_RENAME
        REMOVE_FILE
        FIND_FILE
        READ_TEXT_FILE
        PRINT_TEXT
        CHECK_PATH_EXISTS
        GET_FILE_INFO
    }
    class OperationArguments {
        +path: OptionalPath
        +source: OptionalPath
        +destination: OptionalPath
        +pattern: OptionalString
        +text: OptionalString
    }
    class OperationOptions {
        +includeHidden: OptionalBoolean
        +detailed: OptionalBoolean
        +createParents: OptionalBoolean
        +encoding: OptionalString
        +includeType: OptionalBoolean
        +includeSize: OptionalBoolean
        +includeModified: OptionalBoolean
        +recursive: OptionalBoolean
        +force: OptionalBoolean
    }
    class OperationCatalog {
        +isSupported(ir) bool
        +getDefinition(operation) OperationDefinition
        +validateOptions(operation, options) ValidationResult
    }
    class OperationDefinition {
        +id: String
        +requiredArguments: List
        +allowedOptions: List
        +isDestructive: bool
        +isVersion10Required: bool
    }

    class TargetSpec {
        +os: TargetOS
        +shell: ShellType
    }
    class TargetOS {
        <<enumeration>>
        WINDOWS
        LINUX
        MACOS
    }
    class ShellType {
        <<enumeration>>
        POWERSHELL
        BASH
        ZSH
    }
    class ExecutionMode {
        <<enumeration>>
        TRANSLATE
        EXECUTE
    }

    class IRValidator {
        +validateAndNormalize(candidate) ValidationResult
    }
    class CanonicalLinuxRenderer {
        +render(ir) String
    }
    class BackendFactory {
        +create(target) TargetBackend
    }
    class TargetBackend {
        <<interface>>
        +translate(ir) TranslationResult
    }
    class BashBackend {
        +translate(ir) TranslationResult
    }
    class PowerShellBackend {
        +translate(ir) TranslationResult
    }
    class ZshBackend {
        +translate(ir) TranslationResult
    }
    class TranslationResult {
        +canonicalLinuxCommand: String
        +targetCommand: String
        +warnings: List
    }

    class ExecutionController {
        +execute(ir, target) ExecutionResult
    }
    class HostCapabilityChecker {
        +canExecuteLocally(target) bool
    }
    class SecurityValidator {
        +validate(ir, target) ValidationResult
    }
    class RiskClassifier {
        +classify(ir) RiskLevel
    }
    class RiskLevel {
        <<enumeration>>
        LOW
        MEDIUM
        HIGH
        CRITICAL
    }
    class ConfirmationService {
        +confirm(summary) bool
    }
    class ExecutionPlanBuilder {
        +build(ir, target) ExecutionPlan
    }
    class ExecutionPlan {
        +kind: PlanKind
        +executable: OptionalString
        +arguments: List
        +workingDirectory: Path
    }
    class PlanKind {
        <<enumeration>>
        SESSION_OPERATION
        FILE_READ
        OUTPUT
        STRUCTURED_PROCESS
    }
    class SessionContext {
        +workingDirectory: Path
        +changeDirectory(path) Result
        +currentDirectory() Path
    }
    class SessionOperationHandler {
        +execute(plan, context) ExecutionResult
    }
    class FileOperationHandler {
        +readUtf8(path, maxBytes) ExecutionResult
    }
    class OutputHandler {
        +writeLiteral(text) ExecutionResult
    }
    class SafeProcessRunner {
        +run(program, args, timeout) ExecutionResult
    }
    class ExecutionStatus {
        <<enumeration>>
        NOT_EXECUTED
        AWAITING_CONFIRMATION
        RUNNING
        SUCCEEDED
        FAILED
        CANCELLED
        BLOCKED
    }
    class ExecutionResult {
        +stdout: String
        +stderr: String
        +exitCode: OptionalInteger
        +status: ExecutionStatus
        +errorReport: OptionalErrorReport
    }

    class ErrorReport {
        +errorCode: String
        +errorType: ErrorType
        +message: String
        +stage: ErrorStage
        +sourceShell: OptionalShellType
        +target: OptionalTarget
        +isRetryable: bool
        +suggestion: OptionalString
    }
    class ErrorType {
        <<enumeration>>
        INVALID_INPUT
        AMBIGUOUS_INPUT
        UNSUPPORTED_LANGUAGE
        PARSE_ERROR
        UNSUPPORTED_OPERATION
        BACKEND_UNAVAILABLE
        UNSUPPORTED_OPTION
        VALIDATION_ERROR
        TRANSLATION_ERROR
        TARGET_UNAVAILABLE
        SECURITY_VIOLATION
        PERMISSION_DENIED
        EXECUTION_ERROR
        TIMEOUT
        AI_PROVIDER_ERROR
        STORAGE_ERROR
        INTERNAL_ERROR
    }
    class ErrorStage {
        <<enumeration>>
        INPUT_ANALYSIS
        PARSING
        NATURAL_LANGUAGE
        IR_VALIDATION
        LINUX_RENDERING
        TARGET_TRANSLATION
        SECURITY_VALIDATION
        HOST_COMPATIBILITY_CHECK
        EXECUTION
        HISTORY_STORAGE
    }

    class HistoryEntry {
        +id: String
        +timestamp: DateTime
        +redactedInput: String
        +inputType: InputType
        +sourceShell: OptionalShellType
        +irSnapshot: String
        +canonicalLinuxCommand: String
        +target: TargetSpec
        +targetCommand: String
        +executionStatus: ExecutionStatus
        +exitCode: OptionalInteger
        +durationMs: OptionalInteger
    }
    class HistoryService {
        +append(entry) Result
        +list(filter) List
        +clear() Result
    }
    class HistoryRepository {
        <<interface>>
        +insert(entry) Result
        +query(filter) List
        +deleteAll() Result
    }
    class SettingsRepository {
        +load() Settings
        +save(settings) Result
    }
    class Settings {
        +aiEnabled: bool
        +historyEnabled: bool
        +defaultTarget: TargetSpec
        +messageLanguage: String
    }

    TermPilotApp *-- CliController
    TermPilotApp *-- TranslationService
    TermPilotApp *-- ExecutionController
    TermPilotApp *-- SessionContext
    TermPilotApp *-- HistoryService
    TermPilotApp *-- SettingsRepository
    CliController --> TranslationService

    TranslationService --> InputAnalyzer
    TranslationService --> IRValidator
    TranslationService --> OperationCatalog
    TranslationService --> CanonicalLinuxRenderer
    TranslationService --> BackendFactory
    InputAnalyzer --> SourceParser
    InputAnalyzer --> NaturalLanguageProcessor
    InputAnalyzer ..> NaturalLanguageRequest : creates
    NaturalLanguageProcessor ..> NaturalLanguageRequest : consumes
    SourceParser <|.. BashParser
    SourceParser <|.. PowerShellParser
    SourceParser <|.. ZshParser
    NaturalLanguageProcessor <|.. RuleBasedNlpEngine
    NaturalLanguageProcessor <|.. AiProviderAdapter
    SourceParser ..> CandidateIR : creates untrusted candidate
    NaturalLanguageProcessor ..> CandidateIR : creates untrusted candidate
    IRValidator ..> CandidateIR : validates
    IRValidator --> OperationCatalog
    IRValidator ..> ValidationResult : returns
    ValidationResult --> ValidationStatus
    ValidationResult --> CommandIR : when valid
    ValidationResult o-- ErrorReport : zero or more errors
    CommandIR --> OperationKind
    CommandIR *-- OperationArguments
    CommandIR *-- OperationOptions
    OperationCatalog --> OperationDefinition
    InputRequest --> InputType
    InputRequest --> ExecutionMode
    InputRequest *-- TargetSpec
    TargetSpec --> TargetOS
    TargetSpec --> ShellType

    BackendFactory --> TargetBackend
    TargetBackend <|.. BashBackend
    TargetBackend <|.. PowerShellBackend
    TargetBackend <|.. ZshBackend
    CanonicalLinuxRenderer ..> CommandIR
    TargetBackend ..> CommandIR
    TranslationService --> TranslationResult

    ExecutionController --> HostCapabilityChecker
    ExecutionController --> SecurityValidator
    ExecutionController --> RiskClassifier
    ExecutionController --> ConfirmationService
    ExecutionController --> ExecutionPlanBuilder
    ExecutionController --> SessionOperationHandler
    ExecutionController --> FileOperationHandler
    ExecutionController --> OutputHandler
    ExecutionController --> SafeProcessRunner
    ExecutionController --> SessionContext
    ExecutionController --> HistoryService
    ExecutionPlanBuilder --> ExecutionPlan
    ExecutionPlanBuilder ..> CommandIR
    SessionOperationHandler --> SessionContext
    ExecutionController --> ExecutionResult
    ExecutionResult --> ExecutionStatus
    ExecutionResult o-- ErrorReport : optional error
    ErrorReport --> ErrorType
    ErrorReport --> ErrorStage
    ErrorReport ..> TargetSpec : optional context (Option<TargetSpec>)

    HistoryService --> HistoryRepository
    HistoryRepository ..> HistoryEntry
    HistoryEntry --> ExecutionStatus
    HistoryEntry --> TargetSpec
    HistoryEntry o-- ErrorReport : optional error
    CliController --> HistoryService
    CliController --> SettingsRepository
    SettingsRepository ..> Settings : loads / saves
```


> **قرارداد نمایش انواع داده:** نام‌هایی مانند `OptionalString`، `OptionalPath`، `OptionalBoolean`، `OptionalInteger`، `OptionalShellType`، `OptionalTarget` و `OptionalErrorReport` در نمودار، نمایش مفهومی مقدار اختیاری‌اند و در Rust با `Option<T>` پیاده‌سازی می‌شوند. بنابراین `OptionalTarget` دقیقاً معادل `Option<TargetSpec>` است. `Map` و `List` نیز نوع‌های مجموعه‌ای مفهومی هستند که نوع دقیق آن‌ها در `IR Specification v0.1` تعیین می‌شود.

### 9.3 مسئولیت کلاس‌های کلیدی

کلاس / رابط | مسئولیت | نکته طراحی
--- | --- | ---
`InputRequest` | بسته‌بندی متن خام، نوع ورودی، Shell مبدأ، مقصد و حالت درخواست | متن خام تا زمان تحلیل و اعتبارسنجی داده غیرقابل‌اعتماد است.
`TranslationService` | هماهنگ‌سازی تحلیل ورودی، اعتبارسنجی IR، Renderer لینوکسی و Backend مقصد | فقط `CommandIR` معتبر را به Renderer و Backend تحویل می‌دهد.
`InputAnalyzer` | تشخیص نوع ورودی و Shell مبدأ | تشخیص نامطمئن باید به رفع ابهام منجر شود.
`SourceParser` | قرارداد مشترک Parserهای Bash، PowerShell و Zsh | فقط نحوهای تعریف‌شده در کاتالوگ را می‌پذیرد؛ هرگز اجرا نمی‌کند.
`NaturalLanguageRequest` | بسته‌بندی متن و زمینه درخواست زبان طبیعی | متن، کد زبان و وضعیت رضایت صریح برای استفاده از AI را حمل می‌کند؛ کلید یا داده محرمانه در آن نگهداری نمی‌شود.
`NaturalLanguageProcessor` | قرارداد پردازش زبان طبیعی | موتور قاعده‌محور انگلیسی و Adapter اختیاری AI را از طریق امضای یکسان `interpret(request)` یکپارچه می‌کند.
`CandidateIR` | نگهداری نتیجه خام و هنوز اعتبارسنجی‌نشده Parser یا NLP | `rawOperation`، `rawArguments` و `rawOptions` صرفاً داده خام‌اند و مجوز ترجمه اجرایی یا اجرا نیستند.
`ValidationResult` | اعلام وضعیت اعتبارسنجی و برگرداندن IR معتبر یا گزارش خطا | فقط وضعیت `VALIDATED` اجازه ورود به Renderer و Backend را می‌دهد.
`CommandIR` | نگهداری معنای مستقل از سیستم‌عامل | مرجع یگانه تولید دستور Linux، دستور مقصد و Execution Plan است.
`OperationOptions` | نگهداری گزینه‌های معنایی عملیات | گزینه‌ها باید بر اساس `OperationDefinition` مجاز باشند؛ وجود فیلد در مدل به معنی پشتیبانی آن در نسخه 1.0 نیست.
`OperationCatalog` | تعیین عملیات، آرگومان‌ها و گزینه‌های مجاز | ده عملیات ضروری نسخه 1.0 باید در هر سه Backend نگاشت شوند.
`CanonicalLinuxRenderer` | تولید دستور قابل‌نمایش مبتنی بر Linux | دستور خروجی از IR تولید می‌شود، نه با تغییر متن خام ورودی.
`TargetBackend` | تولید دستور متنی Shell مقصد | Backendها فقط IR معتبر و TargetSpec دریافت می‌کنند.
`SecurityValidator` | بررسی نوع عملیات، مسیرها، آرگومان‌ها و سیاست اجرا | اعتبارسنجی پیش از ساخت یا اجرای برنامه اجرایی انجام می‌شود.
`ExecutionPlanBuilder` | ساخت برنامه اجرایی از IR | رشته دستور نمایشی را به‌عنوان ورودی اجرا استفاده نمی‌کند.
`SessionContext` | نگهداری مسیر جاری نشست | `pwd` و `cd` باید در همین نشست معنا داشته باشند.
`ExecutionStatus` | نمایش وضعیت مستقل از ترجمه برای هر تلاش اجرا | ترجمه موفق، وضعیت اجرا را از `NOT_EXECUTED` تغییر نمی‌دهد.
`ErrorReport` و `ErrorType` | نمایش خطای ساخت‌یافته و دسته‌بندی علت آن | پیام کاربرپسند باید نوع، مرحله و علت قابل تشخیص را پوشش دهد.
`HistoryEntry` | ثبت یک درخواست ترجمه/اجرا و نتیجه آن | ورودی و آرگومان‌های حساس باید پیش از ذخیره پالایش یا پوشانده شوند.
`HistoryService` | مدیریت تاریخچه اختیاری | ذخیره‌سازی باید قابل غیرفعال‌کردن و پاک‌کردن باشد.
`SafeProcessRunner` | اجرای برنامه مستقل با آرگومان ساخت‌یافته | اجرای رشته خام کنترل‌نشده مجاز نیست.

### 9.3.1 قرارداد وضعیت اجرا (`ExecutionStatus`)

مقدار | معنی | زمان استفاده
--- | --- | ---
`NOT_EXECUTED` | هیچ عملیات اجرایی انجام نشده است. | حالت پیش‌فرض ترجمه؛ همچنین تا پیش از درخواست صریح اجرا.
`AWAITING_CONFIRMATION` | اجرای عملیات حساس منتظر تأیید صریح کاربر است. | پس از بررسی ریسک و پیش از هر اثر جانبی.
`RUNNING` | Execution Plan معتبر در حال اجرا است. | پس از عبور از کنترل‌های امنیتی و تأیید لازم.
`SUCCEEDED` | عملیات با نتیجه موفق پایان یافته است. | پس از نتیجه موفق Handler یا فرایند.
`FAILED` | عملیات شروع شده اما به خطا یا Timeout رسیده است. | همراه با `ErrorReport` مناسب.
`CANCELLED` | کاربر اجرای درخواست‌شده را لغو کرده است. | پیش از شروع اثر جانبی.
`BLOCKED` | اجرای عملیات به دلیل ناسازگاری مقصد، اعتبارسنجی یا سیاست امنیتی مجاز نیست. | بدون اجرای فرمان.

### 9.3.2 قرارداد گزارش خطا (`ErrorReport` و `ErrorType`)

- هر خطای قابل ارائه به کاربر باید حداقل `errorCode`، `errorType`، `message` و `stage` داشته باشد.
- `ErrorType` دسته خطا را مشخص می‌کند؛ `ErrorStage` نشان می‌دهد خطا در کدام مرحله رخ داده است. این دو مفهوم جایگزین هم نیستند. هر مقدار در `ErrorStage` باید یکتا باشد؛ `HOST_COMPATIBILITY_CHECK` فقط یک بار تعریف می‌شود.
- فیلد `sourceShell` از نوع `OptionalShellType` و فیلد `target` از نوع `OptionalTarget` است؛ `OptionalTarget` معادل `Option<TargetSpec>` در Rust است. این مقدار در خطاهایی که پیش از تشخیص مقصد رخ می‌دهند `None` خواهد بود.
- `isRetryable` فقط پیشنهاد امکان تلاش مجدد است و نباید باعث تکرار خودکار عملیات تغییردهنده شود.
- گزارش خطا نباید کلید API، رمز عبور یا مقدار محرمانه آرگومان را افشا کند.

### 9.3.3 قرارداد گزینه‌های عملیات (`OperationOptions`)

فیلدهای `OperationOptions` باید فقط در عملیات مربوط به خود و مطابق گزینه‌های صریح `Translation_Matrix_v0.1.md` پذیرفته شوند. وجود یک فیلد در ساختار مشترک به‌تنهایی مجوز استفاده از آن برای همه عملیات نیست.

| فیلد مدل Rust | شناسه عملیات | نام گزینه در Translation Matrix | نوع / مقدار پیش‌فرض | قرارداد نسخه 1.0 |
|---|---|---|---|---|
| `includeHidden` | `OP-003` | `include_hidden` | `OptionalBoolean`؛ مقدار پیش‌فرض در ماتریس مشخص نشده | در صورت `true` موارد مخفی نیز فهرست می‌شوند؛ در PowerShell به `-Force` نگاشت معنایی می‌شود. |
| `detailed` | `OP-003` | `detailed` | `OptionalBoolean`؛ مقدار پیش‌فرض در ماتریس مشخص نشده | در صورت `true` خروجی دست‌کم نام، نوع/حالت و اندازه در صورت دسترس‌بودن را نمایش می‌دهد؛ قالب خام سه Shell لازم نیست یکسان باشد. |
| `createParents` | `OP-004` | `create_parents` | `OptionalBoolean`؛ پیش‌فرض `false` | فقط در صورت `true` ایجاد والدهای ناموجود مجاز است؛ در Linux/macOS به `mkdir -p` و در PowerShell به رفتار معادل Backend نگاشت می‌شود. |
| `encoding` | `OP-009` | `encoding` | `OptionalString`؛ تنها مقدار تضمین‌شده `UTF-8` است | نسخه 1.0 فقط UTF-8 را تضمین می‌کند؛ رفتار مقدار حذف‌شده باید در ماتریس صریحاً به‌عنوان UTF-8 پیش‌فرض تثبیت شود. مقدار ناشناخته یا پشتیبانی‌نشده باید رد شود. |
| `includeType` | `OP-012` | `include_type` | `OptionalBoolean`؛ پیش‌فرض `true` | ویژگی نوع نرمال‌شده فایل/پوشه را در خروجی نگه می‌دارد. |
| `includeSize` | `OP-012` | `include_size` | `OptionalBoolean`؛ پیش‌فرض `true` | اندازه فایل معمولی را بر حسب بایت نگه می‌دارد؛ در صورت نامعنا یا ناموجود بودن، مقدار باید ناموجود گزارش شود. |
| `includeModified` | `OP-012` | `include_modified` | `OptionalBoolean`؛ پیش‌فرض `true` | زمان آخرین تغییر محتوا را به UTC نرمال می‌کند؛ مقدار ساختگی مجاز نیست. |
| `recursive` | — | در ماتریس نسخه 0.1 گزینه عمومی نیست | `OptionalBoolean` | برای نسخه 1.0 رزروشده و در همه عملیات رد می‌شود، مگر آنکه نسخه بعدی ماتریس آن را برای یک عملیات مشخص تعریف کند. بازگشتی‌بودن `OP-008` بخشی از معنای ثابت عملیات است و با این فیلد کنترل نمی‌شود. |
| `force` | — | در ماتریس نسخه 0.1 گزینه عمومی نیست | `OptionalBoolean` | برای نسخه 1.0 رزروشده و در همه عملیات رد می‌شود؛ هرگز تأیید کاربر، کنترل ریسک یا سیاست امنیتی TermPilot را دور نمی‌زند. |

**قواعد هم‌ترازی با ماتریس:**

- نام‌های camelCase در مدل Rust به نام‌های snake_case ماتریس نگاشت می‌شوند؛ این نگاشت باید صریح و آزمون‌پذیر باشد.
- `OP-003` تنها عملیات نسخه 1.0 است که `include_hidden` و `detailed` را می‌پذیرد. مسیر در این عملیات اختیاری است و در صورت نبودن، `SessionContext.workingDirectory` استفاده می‌شود. توجه شود که `-Force` در فرمان PowerShell این عملیات، نگاشت فنی `include_hidden` است و با فیلد عمومی `OperationOptions.force` یکسان نیست؛ فیلد عمومی `force` در نسخه 1.0 پشتیبانی نمی‌شود.
- `OP-004` فقط `create_parents` را به‌عنوان گزینه معنایی می‌پذیرد. بازنویسی بی‌اعلان مقصد موجود مجاز نیست.
- `OP-009` فقط UTF-8 را در نسخه 1.0 تضمین می‌کند؛ مقدار دیگری نباید بی‌صدا به UTF-8 تبدیل شود. ماتریس باید در بازبینی بعدی صریحاً تعیین کند که حذف گزینه `encoding` معادل UTF-8 است یا نیازمند مقداردهی صریح.
- **ابهام‌های باقی‌مانده در Translation Matrix v0.1:** مقدار پیش‌فرض `include_hidden` و `detailed` در `OP-003` مشخص نشده است؛ همچنین نگاشت دقیق `detailed=true` به رفتار/قالب PowerShell به توضیح بیشتری نیاز دارد. UML این موارد را عمداً به‌عنوان مقدار پیش‌فرض قطعی جعل نمی‌کند. پیش از تثبیت پیاده‌سازی، این موارد باید در نسخه بعدی ماتریس تعیین شوند.
- `OP-012` دارای اولویت «مهم» است؛ فیلدهای آن در مدل مشترک تعریف شده‌اند، اما پیاده‌سازی این عملیات برای پذیرش پایه نسخه 1.0 الزامی نیست. اگر پیاده‌سازی شود، مقدار پیش‌فرض هر سه ویژگی `true` است و مقدار `false` فقط همان ویژگی را از خروجی حذف می‌کند؛ مسیر و نام مورد هدف همچنان باقی می‌مانند.
- گزینه‌ای که برای شناسه عملیات مربوط در Translation Matrix تعریف نشده باشد، باید با `UNSUPPORTED_OPTION` رد شود؛ Backend نباید آن را نادیده بگیرد یا معنای ضمنی برای آن بسازد.
- `recursive` به معنی مجازشدن خودکار حذف بازگشتی نیست؛ به‌ویژه `OP-007` در نسخه 1.0 فقط حذف یک فایل مشخص را پوشش می‌دهد. جستجوی بازگشتی `OP-008` بخشی از معنای ثابت آن عملیات است.

### 9.3.4 قرارداد تاریخچه (`HistoryEntry`)

- هر `HistoryEntry` یک درخواست را ثبت می‌کند و می‌تواند نتیجه ترجمه یا تلاش اجرای آن را بازنمایی کند.
- فیلدهای کلیدی با `FR-7.1` هماهنگ‌اند: ورودی پالایش‌شده، Shell مبدأ، Snapshot از IR، دستور Linux، مقصد، دستور مقصد و زمان ثبت.
- `executionStatus` وضعیت اجرا را مستقل از موفقیت ترجمه نگه می‌دارد؛ برای ترجمه‌ای که اجرا نشده مقدار `NOT_EXECUTED` ثبت می‌شود.
- در صورت وجود خطا، یک `ErrorReport` اختیاری به رکورد متصل می‌شود.
- تاریخچه فقط در صورت فعال‌بودن تنظیم مربوط ذخیره می‌شود و باید امکان مشاهده، جستجو و پاک‌کردن داشته باشد.
- ورودی‌ها، آرگومان‌ها و Snapshotهای ذخیره‌شده باید پیش از ماندگارشدن از نظر اطلاعات محرمانه پالایش شوند؛ کلید API هرگز ذخیره نمی‌شود.

### 9.4 نگاشت عملیات IR

شناسه IR | مقدار `OperationKind` | کلاس / مسئول اصلی در اجرا
--- | --- | ---
`OP-001` | `GET_CURRENT_DIRECTORY` | `SessionContext`
`OP-002` | `CHANGE_DIRECTORY` | `SessionOperationHandler` و `SessionContext`
`OP-003` | `LIST_DIRECTORY` | `ExecutionPlanBuilder` و `SafeProcessRunner` یا API معادل
`OP-004` | `CREATE_DIRECTORY` | `ExecutionPlanBuilder` و `SafeProcessRunner` یا API معادل
`OP-005` | `COPY_FILE` | `ExecutionPlanBuilder` و `SafeProcessRunner` یا API معادل
`OP-006` | `MOVE_OR_RENAME` | `ExecutionPlanBuilder` و `SafeProcessRunner` یا API معادل
`OP-007` | `REMOVE_FILE` | `SecurityValidator`، `ConfirmationService` و Runner
`OP-008` | `FIND_FILE` | `ExecutionPlanBuilder` و `SafeProcessRunner` یا API معادل
`OP-009` | `READ_TEXT_FILE` | `FileOperationHandler` با کنترل UTF-8 و حداکثر اندازه
`OP-010` | `PRINT_TEXT` | `OutputHandler` برای خروجی لفظی؛ بدون تفسیر ورودی به‌عنوان کد

**یادداشت هم‌ترازی با Translation Matrix:** این نگاشت کلاس/مسئول اجرا فقط ده عملیات ضروری `OP-001` تا `OP-010` را به‌عنوان دامنه پذیرش پایه نسخه 1.0 نشان می‌دهد. `OP-011` و `OP-012` در کاتالوگ و مدل IR شناخته می‌شوند، اما اولویت آن‌ها «مهم» است و تکمیلشان برای پذیرش پایه نسخه 1.0 الزامی نیست. نحوهای دقیق Linux/Bash، Windows/PowerShell و macOS/Zsh، نام گزینه‌ها، مقادیر پیش‌فرض و محدودیت هر عملیات باید از `Translation_Matrix_v0.1.md` خوانده شوند؛ این سند UML جایگزین ماتریس نیست.

---

## 10. UML-06 — نمودار مؤلفه‌ها (Component Diagram)

### 10.1 هدف

این نمودار مرز ماژول‌ها و جهت وابستگی‌ها را نشان می‌دهد. هسته IR باید مستقل از سیستم‌عامل باقی بماند؛ Backendهای مقصد به IR وابسته‌اند، نه به Parser یکدیگر یا متن دستور Linux.

### 10.2 نمودار

```mermaid
flowchart TB
    User["کاربر"] --> CLI

    subgraph Presentation["لایه ارائه"]
        CLI["CLI / Interactive Shell"]
        ConfigUI["فرمان‌های تنظیمات و تاریخچه"]
    end

    subgraph Application["لایه کاربرد"]
        Orchestrator["Translation / Execution Orchestrator"]
        InputAnalyzer["Input Analyzer"]
        NL["Natural Language Processor"]
        ParserFactory["Source Parser Factory"]
    end

    subgraph Core["هسته مستقل از سیستم‌عامل"]
        IR["CandidateIR / CommandIR"]
        IRValidator["IR Validator"]
        Catalog["Operation Catalog / Definition"]
        LinuxRenderer["Canonical Linux Renderer"]
        Security["Security Policy / Risk Classifier"]
        PlanBuilder["Execution Plan Builder"]
        ErrorModel["ErrorReport / ErrorType"]
    end

    subgraph Adapters["آداپتورهای ورودی و مقصد"]
        BashParser["Bash Parser"]
        PsParser["PowerShell Parser"]
        ZshParser["Zsh Parser"]
        BashBE["Linux / Bash Backend"]
        PsBE["Windows / PowerShell Backend"]
        ZshBE["macOS / Zsh Backend"]
        AIAdapter["Optional AI Provider Adapter"]
    end

    subgraph Runtime["لایه اجرا و داده"]
        HostCheck["Host Capability Checker"]
        Session["Session Context / Built-in Handler"]
        Runner["Safe Process Runner"]
        FileOutput["File / Output Handlers"]
        Status["ExecutionStatus"]
        History["History Service / HistoryEntry"]
        Settings["Settings Repository"]
    end

    AI[("External AI API")]
    OS["Host OS / File System"]
    DB[("Local Config / History Store")]

    CLI --> Orchestrator
    ConfigUI --> History
    ConfigUI --> Settings
    Orchestrator --> InputAnalyzer
    InputAnalyzer --> ParserFactory
    InputAnalyzer --> NL
    ParserFactory --> BashParser
    ParserFactory --> PsParser
    ParserFactory --> ZshParser
    NL --> AIAdapter
    AIAdapter -.->|"اختیاری؛ با فعال‌سازی و رضایت"| AI
    BashParser --> IRValidator
    PsParser --> IRValidator
    ZshParser --> IRValidator
    NL --> IRValidator
    IRValidator --> IR
    IRValidator --> Catalog
    IRValidator -.-> ErrorModel
    IR --> LinuxRenderer
    IR --> BashBE
    IR --> PsBE
    IR --> ZshBE
    Orchestrator --> Security
    Security --> PlanBuilder
    Security -.-> ErrorModel
    PlanBuilder --> HostCheck
    HostCheck --> Session
    HostCheck --> Runner
    Session --> OS
    Runner --> OS
    FileOutput --> OS
    Orchestrator --> Status
    Orchestrator --> History
    Orchestrator -.-> ErrorModel
    History --> DB
    Settings --> DB
```

### 10.3 قواعد وابستگی مؤلفه‌ها

- `IR Model` و `Operation Catalog` در هسته مستقل قرار دارند و نباید به API اختصاصی Windows، Linux یا macOS وابسته شوند.
- Parserها فقط ساختار ورودی Shell مبدأ را به IR تبدیل می‌کنند؛ اجرای عملیات در Parser ممنوع است.
- `Canonical Linux Renderer` و سه Backend مقصد، مصرف‌کننده IR معتبر هستند.
- `AI API` یک وابستگی خارجی و اختیاری است؛ خطای آن نباید موتور قاعده‌محور انگلیسی را متوقف کند.
- لایه اجرا از `ExecutionPlan` استفاده می‌کند و نباید مستقیماً متن نمایشی دستور را اجرا کند.
- History و Settings در صورت فعال‌بودن از ذخیره‌سازی محلی استفاده می‌کنند؛ `HistoryEntry` وضعیت اجرا و در صورت وجود `ErrorReport` را ثبت می‌کند. کلید API نباید در تاریخچه یا لاگ معمولی ثبت شود.
- `ErrorReport` و `ErrorType` قرارداد مشترک انتقال خطا از Parser، NLP، IR Validator، Backend، Security و Executor به CLI هستند؛ خطاهای زبان پشتیبانی‌نشده و Backend در دسترس‌نبودن نیز باید نوع مستقل داشته باشند.

---

## 11. UML-07 — نمودار وضعیت درخواست (State Machine Diagram)

### 11.1 هدف

این نمودار وضعیت یک درخواست را از ورود تا تکمیل ترجمه یا اجرای اختیاری نشان می‌دهد. حالت‌های خطا و لغو به‌صورت پایانه مستقل مدل شده‌اند.

### 11.2 نمودار

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Classified : ورودی دریافت شد
    Classified --> ParsingShell : ورودی Shell
    Classified --> ProcessingEnglish : زبان طبیعی انگلیسی
    Classified --> WaitingForAI : زبان غیرانگلیسی و AI فعال
    Classified --> ClarificationRequired : نوع یا Shell مبهم

    ParsingShell --> IRValidation : Parser موفق
    ProcessingEnglish --> IRValidation : CandidateIR ساخته شد
    WaitingForAI --> IRValidation : پاسخ ساخت‌یافته API
    WaitingForAI --> Rejected : AI غیرفعال / قطع / پاسخ نامعتبر
    ClarificationRequired --> Classified : پاسخ کاربر
    ClarificationRequired --> Rejected : لغو یا ابهام حل‌نشده

    IRValidation --> Rejected : IR نامعتبر یا عملیات/گزینه پشتیبانی‌نشده
    IRValidation --> IRReady : CommandIR معتبر
    IRReady --> LinuxRendered : دستور استاندارد Linux تولید شد
    LinuxRendered --> TargetRendered : Backend مقصد موفق
    LinuxRendered --> TranslationFailed : Renderer خطا داد
    TargetRendered --> TranslationFailed : معادل مقصد موجود نیست
    TargetRendered --> TranslationCompleted : ترجمه آماده نمایش

    TranslationCompleted --> TranslatedOnly : حالت پیش‌فرض Translate
    TranslationCompleted --> ExecutionRequested : درخواست صریح اجرا
    ExecutionRequested --> HostChecked : بررسی سیستم‌عامل و Shell میزبان
    HostChecked --> ExecutionBlocked : مقصد روی میزبان قابل اجرا نیست
    HostChecked --> SecurityChecked : مقصد محلی و قابل اجرا
    SecurityChecked --> ExecutionBlocked : اعتبارسنجی یا سیاست امنیتی ناموفق
    SecurityChecked --> AwaitingConfirmation : عملیات حساس
    SecurityChecked --> ExecutionReady : عملیات غیرحساس و معتبر
    AwaitingConfirmation --> ExecutionCancelled : کاربر رد کرد
    AwaitingConfirmation --> ExecutionReady : کاربر تأیید کرد
    ExecutionReady --> Executing : اجرای ExecutionPlan معتبر
    Executing --> ExecutionSucceeded : نتیجه موفق
    Executing --> ExecutionFailed : خطا یا Timeout

    TranslatedOnly --> [*]
    ExecutionBlocked --> [*]
    ExecutionCancelled --> [*]
    ExecutionSucceeded --> [*]
    ExecutionFailed --> [*]
    TranslationFailed --> [*]
    Rejected --> [*]
```

### 11.3 تعریف وضعیت‌های چرخه درخواست و نگاشت به `ExecutionStatus`

وضعیت چرخه درخواست | معنی | مقدار متناظر `ExecutionStatus`
--- | --- | ---
`Received` | ورودی خام دریافت شده است. | هنوز درخواست اجرا نشده؛ `NOT_EXECUTED`
`Classified` | نوع ورودی و مبدأ تعیین شده یا در حال رفع ابهام است. | `NOT_EXECUTED`
`IRValidation` | CandidateIR از نظر ساختار و کاتالوگ بررسی می‌شود. | `NOT_EXECUTED`
`IRReady` | CommandIR معتبر و نرمال‌شده آماده تولید خروجی است. | `NOT_EXECUTED`
`LinuxRendered` | دستور نمایشی مبتنی بر Linux تولید شده است. | `NOT_EXECUTED`
`TargetRendered` | دستور متنی مقصد تولید شده است. | `NOT_EXECUTED`
`TranslationCompleted` | نتیجه ترجمه آماده نمایش است؛ هنوز اجرا نشده است. | `NOT_EXECUTED`
`TranslatedOnly` | درخواست در حالت ترجمه خاتمه یافته است. | `NOT_EXECUTED`
`ExecutionRequested` | کاربر صریحاً حالت اجرا را درخواست کرده است. | `NOT_EXECUTED` تا تعیین وضعیت بعدی
`AwaitingConfirmation` | اجرای عملیات حساس منتظر تأیید صریح کاربر است. | `AWAITING_CONFIRMATION`
`Executing` | Execution Plan معتبر در میزبان مجاز اجرا می‌شود. | `RUNNING`
`ExecutionSucceeded` | عملیات با موفقیت پایان یافته است. | `SUCCEEDED`
`ExecutionFailed` | عملیات شروع شده اما با خطا یا Timeout پایان یافته است. | `FAILED`
`ExecutionCancelled` | کاربر اجرای درخواست‌شده را لغو کرده است. | `CANCELLED`
`ExecutionBlocked` | مقصد، اعتبارسنجی یا سیاست امنیتی اجازه اجرا نمی‌دهد. | `BLOCKED`
`Rejected` | ورودی، IR یا درخواست ترجمه به دلیل خطا رد شده است. | `NOT_EXECUTED`؛ همراه با `ErrorReport`
`TranslationFailed` | تولید دستور Linux یا مقصد ناموفق بوده است. | `NOT_EXECUTED`؛ همراه با `ErrorReport`

**تفکیک مهم:** وضعیت‌های نمودار، چرخه عمر کل درخواست را مدل می‌کنند؛ `ExecutionStatus` فقط وضعیت اجرای عملیات را نگه می‌دارد. بنابراین موفقیت ترجمه هیچ‌گاه به‌اشتباه به‌عنوان `SUCCEEDED` ثبت نمی‌شود.

---

## 12. UML-08 — نمودار استقرار (Deployment Diagram)

### 12.1 هدف

TermPilot باید به‌صورت بومی روی Windows، Linux و macOS قابل ساخت و اجرا باشد. نمودار زیر یک نمونه استقرار را نشان می‌دهد؛ در هر اجرای واقعی فقط یکی از گره‌های میزبان فعال است. سیستم‌عامل مقصدی که در میزبان در دسترس نیست صرفاً برای ترجمه قابل انتخاب است.

### 12.2 نمودار

```mermaid
flowchart LR
    User["کاربر"] --> Terminal["ترمینال سیستم‌عامل"]

    subgraph Host["دستگاه میزبان: یکی از Windows / Linux / macOS"]
        Terminal --> App["TermPilot executable (Rust)"]
        App --> Config[("تنظیمات محلی")]
        App --> History[("تاریخچه اختیاری")]
        App --> Shell["Shell میزبان: PowerShell / Bash / Zsh"]
        App --> FS["فایل‌سیستم محلی"]
    end

    App -.->|"HTTPS؛ فقط در صورت فعال‌سازی و رضایت"| AI["ارائه‌دهنده API هوش مصنوعی"]

    subgraph Targets["Backendهای ترجمه؛ تولید دستور، نه لزوماً اجرا"]
        Win["Windows / PowerShell Backend"]
        Lin["Linux / Bash Backend"]
        Mac["macOS / Zsh Backend"]
    end

    App --> Win
    App --> Lin
    App --> Mac
```

### 12.3 ملاحظات استقرار

- باینری TermPilot باید برای سیستم‌عامل میزبان ساخته شود؛ Backendهای ترجمه سه‌گانه می‌توانند در همان باینری حضور داشته باشند.
- وجود Backend ترجمه به معنی نصب یا دسترسی به Shell مقصد نیست.
- اجرای محلی تنها برای مقصدی مجاز است که با سیستم‌عامل میزبان سازگار باشد و قابلیت لازم در آن موجود باشد.
- ارتباط با AI فقط هنگام فعال‌بودن قابلیت، اتصال موفق و رعایت رضایت و حریم خصوصی برقرار می‌شود.
- بدون AI، عملیات قاعده‌محور باید به‌صورت محلی قابل استفاده باشند.

---

## 13. ردیابی نمودارها به نیازمندی‌های SRS

شناسه نمودار | نیازمندی‌های اصلی | نحوه پوشش
--- | --- | ---
UML-01 | `UR-1.1` تا `UR-1.12`، `UR-2.1` تا `UR-2.6`، `UR-3.1` تا `UR-3.4`، `UR-5.1` تا `UR-5.5` | نمایش قابلیت‌های قابل مشاهده و بازیگران خارجی
UML-02 | `FR-0.1` تا `FR-8.4`، `BR-1` تا `BR-17` | پوشش مسیر موفق، مسیر ابهام، زبان غیرپشتیبانی‌شده، ترجمه و اجرای اختیاری
UML-03 | `FR-0.1` تا `FR-4.8`، `FR-1.5`، `FR-2.5`، `FR-2.8`، `FR-5.1` و `FR-5.2` | نشان‌دادن تولید IR، تولید مستقل دو خروجی و الزام پوشش ده عملیات ضروری در سه Backend
UML-04 | `FR-5.3` تا `FR-6.9`، به‌ویژه `FR-6.4`، `BR-9` تا `BR-15`، به‌ویژه `BR-14` و `BR-15`، `NFR-SEC1` تا `NFR-SEC6`، به‌ویژه `NFR-SEC2` | نشان‌دادن کنترل امنیت، اجرای ساخت‌یافته، تأیید و اجرای محلی
UML-05 | `FR-7.1` تا `FR-7.5`، `FR-8.1` تا `FR-8.4`، `BR-1`، `BR-12`، `BR-14`، `BR-15`، `NFR-M1`، `NFR-M2` | نمایش IR، گزینه‌های عملیات، وضعیت اجرا، تاریخچه پالایش‌شده و گزارش خطا
UML-06 | `C-1` تا `C-12`، `FR-0.x` تا `FR-8.x`، `NFR-E1` تا `NFR-E3` | نمایش مرز ماژول‌ها و وابستگی به سرویس‌های خارجی
UML-07 | `FR-0.6`، `FR-1.4`، `FR-2.8`، `FR-2.9`، `FR-6.1` تا `FR-6.9`، `FR-7.1`، `FR-8.1` تا `FR-8.4` | نمایش چرخه عمر درخواست و نگاشت صریح به وضعیت اجرای ثبت‌شده
UML-08 | `C-2`، `C-8`، `C-9`، `NFR-C1`، `NFR-C2`، `NFR-E1` تا `NFR-E3` | نمایش محل نصب و وابستگی‌های زمان اجرا

## 14. تصمیم‌های طراحی تثبیت‌شده و موارد نیازمند جزئیات بیشتر

### 14.1 تصمیم‌های تثبیت‌شده بر اساس SRS

1. IR مرجع اصلی معنای عملیات است.
2. دستور Linux و دستور مقصد به‌طور مستقل از IR تولید می‌شوند.
3. موتور قاعده‌محور زبان طبیعی نسخه 1.0 فقط انگلیسی را می‌پذیرد.
4. AI اختیاری است و خروجی آن باید ساخت‌یافته و اعتبارسنجی‌شده باشد.
5. Backendهای اصلی نسخه اول PowerShell، Bash و Zsh هستند.
6. حالت پیش‌فرض فقط ترجمه است.
7. اجرای محلی نیازمند سازگاری مقصد با میزبان است.
8. اجرای `pwd` و `cd` در زمینه نشست داخلی TermPilot انجام می‌شود.
9. برای عملیات برنامه‌های مستقل، اجرای ساخت‌یافته بر رشته Shell ترجیح دارد.
10. عملیات `OP-001` تا `OP-010` الزامات ضروری نسخه 1.0 هستند.
11. `ExecutionStatus` مستقل از نتیجه ترجمه است؛ درخواست ترجمه‌شده ولی اجرا‌نشده دارای وضعیت `NOT_EXECUTED` خواهد بود.
12. هر خطای قابل گزارش با `ErrorReport` و یک مقدار از `ErrorType` طبقه‌بندی می‌شود.
13. `HistoryEntry` در صورت فعال‌بودن تاریخچه، اطلاعات لازم برای ردیابی ترجمه و اجرا را با پالایش داده‌های حساس نگهداری می‌کند.
14. `OperationOptions` می‌تواند فیلدهای توسعه‌پذیر `recursive` و `force` را داشته باشد؛ اما کاتالوگ نسخه 1.0 فقط گزینه‌هایی را می‌پذیرد که در Translation Matrix صریحاً تعریف شده باشند.

### 14.2 مواردی که در اسناد طراحی/پیاده‌سازی باید دقیق شوند

- طرح‌واره دقیق JSON/Serde برای `CommandIR` و انواع پارامترها در `IR Specification v0.1`.
- نحو دقیق قابل‌قبول هر Parser، نگاشت نام گزینه‌های snake_case به فیلدهای camelCase، مقادیر پیش‌فرض و رفتار هر Backend در `Translation_Matrix_v0.1.md`.
- در بازبینی بعدی Translation Matrix باید پیش‌فرض‌های `include_hidden` و `detailed` در `OP-003`، رفتار دقیق `detailed=true` در PowerShell و رفتار حذف گزینه `encoding` در `OP-009` صریح شوند؛ تا آن زمان UML آن‌ها را تصمیم باز نگه می‌دارد.
- تعریف سطوح ریسک و جدول عملیات نیازمند تأیید در سند امنیت یا طراحی تفصیلی.
- سیاست انتخاب نسخه‌های حداقل PowerShell، Bash، Zsh و ابزارهای لازم هر سیستم‌عامل در راهنمای نصب و Test Plan.
- جزئیات ذخیره تاریخچه، حفاظت از کلید API و مدت نگهداری تنظیمات در طراحی ذخیره‌سازی.
- پیاده‌سازی واقعی عملیات فایل از طریق APIهای سیستم‌عامل یا فرایندهای ساخت‌یافته، و تعیین موارد محدود نیازمند Shell.

## 15. تاریخچه نسخه‌ها

نسخه | تاریخ | تغییرات
--- | --- | ---
0.1 | 2026-12-28 | انتشار اولیه هشت نمودار UML بر مبنای SRS-TP-0.2 و Translation_Matrix_v0.1.
0.2 | 2026-12-28 | اصلاح قراردادهای ErrorStage، OptionalTarget و AiProviderAdapter؛ تکمیل رابطه SettingsRepository با Settings؛ افزودن ردیابی دقیق گزینه‌های OperationOptions به شناسه‌ها و محدودیت‌های Translation Matrix؛ یکسان‌سازی امضای پردازش زبان طبیعی در نمودار توالی و کلاس.

## 16. منابع و اسناد مرتبط

1. `SRS_README.md`، سند نیازمندی‌های نرم‌افزار TermPilot، نسخه `SRS-TP-0.2`.
2. `Translation_Matrix_v0.1.md`، ماتریس عملیات و نگاشت سه Backend اصلی TermPilot.
3. الگوی UML درس مهندسی نرم‌افزار، مخزن درس: `https://github.com/srznu/se/blob/main/docs/uml/uml_help.md`.
4. Object Management Group (OMG)، Unified Modeling Language (UML), Version 2.5.1: `https://www.omg.org/spec/UML/2.5.1`.

---

## راهنمای بازبینی پیش از تحویل

- [ ] نمودارها در Markdown مخزن GitHub به‌درستی رندر می‌شوند.
- [ ] نام عملیات و تعداد ده عملیات ضروری با SRS و Translation Matrix تطابق دارد.
- [ ] در همه نمودارها IR مرجع معنای عملیات باقی مانده است.
- [ ] هیچ نموداری اجرای خودکار پس از ترجمه را القا نمی‌کند.
- [ ] حالت AI اختیاری و پردازش زبان غیرانگلیسی مشروط به AI نمایش داده شده است.
- [ ] محدودیت اجرای محلی روی سیستم‌عامل مقصد در دسترس در نمودارها رعایت شده است.
- [ ] `pwd` و `cd` به‌عنوان عملیات نشست داخلی مدل شده‌اند.
- [ ] شماره نیازمندی‌های ارجاع‌شده با نسخه `SRS-TP-0.2` تطابق دارد.
- [ ] `ExecutionStatus` از وضعیت ترجمه مستقل است و ترجمه صرفاً `NOT_EXECUTED` ثبت می‌شود.
- [ ] `HistoryEntry` داده‌های لازم را ثبت می‌کند و اطلاعات محرمانه پیش از ذخیره پالایش می‌شوند.
- [ ] `ErrorReport` و `ErrorType` در مسیرهای خطا قابل استفاده‌اند.
- [ ] `recursive` و `force` فقط در صورت مجازبودن صریح در کاتالوگ پذیرفته می‌شوند و `force` کنترل‌های امنیتی را دور نمی‌زند.
- [ ] پیش‌فرض‌ها و نگاشت‌های گزینه‌های `OP-003`، `OP-004`، `OP-009` و `OP-012` با Translation Matrix تطبیق داده شده‌اند؛ ابهام‌های باز `OP-003` و `OP-009` پیش از تثبیت پیاده‌سازی در ماتریس رفع می‌شوند.
