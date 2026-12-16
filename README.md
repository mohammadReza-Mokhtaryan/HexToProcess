&#x20;\<div align="center">

# ⚡ از کد تا اجرا

# FROM CODE TO EXECUTION

### Windows Internals • Low-Level Programming • Reverse Engineering

**از سورس‌کد تا حافظه؛ درک عمیق سازوکار اجرای برنامه در ویندوز**

\<p>   \<img src="[https://img.shields.io/badge/Language-Persian%20%7C%20English-2EA44F?style=for-the-badge](https://img.shields.io/badge/Language-Persian%20%7C%20English-2EA44F?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Focus-Windows%20Internals-6F42C1?style=for-the-badge](https://img.shields.io/badge/Focus-Windows%20Internals-6F42C1?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Module-01-00A8E8?style=for-the-badge](https://img.shields.io/badge/Module-01-00A8E8?style=for-the-badge)" /> \</p>

\<p>
&#x20; \<img src="[https://img.shields.io/badge/Lessons-06-00BFA5?style=flat-square](https://img.shields.io/badge/Lessons-06-00BFA5?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Slides-140-orange?style=flat-square](https://img.shields.io/badge/Slides-140-orange?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Edition-Persian-informational?style=flat-square](https://img.shields.io/badge/Edition-Persian-informational?style=flat-square)" />
&#x20; \<img src="[https://img.shields.io/badge/Status-Available-success?style=flat-square](https://img.shields.io/badge/Status-Available-success?style=flat-square)" />
\</p>

**یک مسیر آموزشی از دنیای زبان‌های برنامه‌نویسی تا ساختار داخلی ویندوز، حافظه و اجرای کد**

\</div>

---

\<div dir="rtl">

## 🚀 درباره این مجموعه

تا به حال فکر کرده‌اید وقتی یک برنامه را اجرا می‌کنید، دقیقاً در پشت صحنه چه اتفاقی می‌افتد؟

کد نوشته‌شده چگونه به دستورالعمل‌های پردازنده تبدیل می‌شود؟ فایل اجرایی چگونه ساختاربندی می‌شود؟ ویندوز چگونه آن را در حافظه بارگذاری می‌کند؟ پردازش و ریسه چگونه شکل می‌گیرند و اجزای مختلف سیستم‌عامل چگونه با یکدیگر تعامل دارند؟

**From Code to Execution** یک مجموعه آموزشی تخصصی برای پاسخ به همین پرسش‌هاست.

در این مسیر، از مفاهیم اولیه کامپایل و اسمبلی شروع می‌کنیم و قدم‌به‌قدم به ساختار فایل‌های اجرایی ویندوز (PE)، معماری پردازش‌ها، حافظه، WoW64، Shellcode و سازوکار بارگذاری کد می‌رسیم.

این مجموعه با رویکردی مفهومی و کاربردی، تلاش می‌کند موضوعات پیچیده سطح پایین را به زبانی روان و قابل‌درک آموزش دهد.

**هدف ما فقط یادگیری اصطلاحات نیست؛ هدف این است که بفهمیم در پشت صحنه ویندوز واقعاً چه اتفاقی می‌افتد.**

## 🧭 مسیر یادگیری

\</div>

```text
              SOURCE CODE
                   │
                   ▼
          COMPILATION & LINKING
                   │
                   ▼
             ASSEMBLY
                   │
                   ▼
             PE FORMAT
                   │
                   ▼
          WINDOWS LOADER
                   │
                   ▼
          PROCESS & THREADS
                   │
                   ▼
             MEMORY
                   │
                   ▼
             EXECUTION
```

\<div dir="rtl">

## 📚 ماژول اول | از کد تا پردازش در حال اجرا

\<kbd>MODULE 01\</kbd>  \<kbd>6 LESSONS\</kbd>  \<kbd>140 SLIDES\</kbd>

شش درس این ماژول، زنجیره تبدیل کد به یک برنامه در حال اجرا را از زوایای مختلف بررسی می‌کنند.

### 01 — Compilation & Linking

\<kbd>20 Slides\</kbd>

**از کد منبع تا فایل اجرایی**

- تفاوت زبان‌های Native، Interpreted و Intermediate.
- مراحل Preprocessing، Compilation، Assembling و Linking.
- آشنایی با MASM، YASM، MSVC و Crinkler.
- شناخت معماری .NET، CLR، JIT و FCL.
- درک تفاوت فایل اجرایی Native و کد میانی.

[📖 مشاهده درس اول (PDF)](./Module1/Module1_1_compilation.pdf)

---

### 02 — Portable Executable (PE)

\<kbd>44 Slides\</kbd>

**کالبدشکافی ساختار فایل‌های اجرایی ویندوز**

- ساختار DOS Header و NT Headers.
- شناخت File Header و Optional Header.
- Sections و تفاوت Raw Data با Virtual Data.
- مفاهیم RVA، VA و تبدیل آدرس‌ها.
- Data Directories.
- Relocation و ارتباط آن با ASLR.
- Export Table، Ordinal و Forwarded Functions.
- Import Table، IAT و INT.
- آشنایی با Section Caves و Code Caves.

[📖 مشاهده درس دوم (PDF)](./Module1/Module1_2_pe.pdf)

---

### 03 — Windows Processes & Threads

\<kbd>31 Slides\</kbd>

**درک ساختار پردازش‌ها و ریسه‌ها در ویندوز**

- تفاوت Process و Thread.
- PID، TID، Handle و Access Token.
- چرخه ایجاد و راه‌اندازی پردازش.
- بررسی CreateProcess و مراحل مقداردهی اولیه.
- آشنایی با LdrpInitialize و BaseProcessStart.
- مفهوم Suspended Process و Context Switching.
- آشنایی با User-Mode Scheduling (UMS).
- ساختارهای EPROCESS و KPROCESS.
- ساختارهای ETHREAD و KTHREAD.
- شناخت PEB و TEB و ارتباط آن‌ها با FS/GS.

[📖 مشاهده درس سوم (PDF)](./Module1/Module1_3_process.pdf)

---

### 04 — WoW64 Architecture

\<kbd>16 Slides\</kbd>

**چگونه برنامه‌های ۳۲ بیتی روی ویندوز ۶۴ بیتی اجرا می‌شوند؟**

- معماری WoW64.
- تفاوت System32 و SysWOW64.
- نقش ntoskrnl.exe.
- آشنایی با wow64.dll، wow64cpu.dll و wow64win.dll.
- بارگذاری نسخه‌های ۳۲ و ۶۴ بیتی ntdll.dll.
- تفاوت سگمنت‌های کد ۳۲ و ۶۴ بیتی.
- آشنایی با Heaven's Gate و دستور RETF.

[📖 مشاهده درس چهارم (PDF)](./Module1/Module1_4_wow64.pdf)

---

### 05 — Shellcode & Position Independent Code

\<kbd>14 Slides\</kbd>

**شناخت کد مستقل از موقعیت و نحوه تعامل آن با ویندوز**

- تفاوت Shellcode با فایل اجرایی PE.
- مفهوم Position Independent Code (PIC).
- آشنایی با PEB و LDR_DATA_TABLE_ENTRY.
- پیمایش ساختارهای حافظه برای شناسایی ماژول‌ها.
- شناخت LoadLibrary و GetProcAddress.
- نحوه بازیابی APIها.
- ساخت کد باینری با YASM.
- آشنایی با تبدیل کد C به اسمبلی با MSVC و MASM.

[📖 مشاهده درس پنجم (PDF)](./Module1/Module1_5_shellcode.pdf)

---

### 06 — PE Loaders & Manual Mapping

\<kbd>15 Slides\</kbd>

**درک سازوکار بارگذاری فایل‌های اجرایی در حافظه**

- آشنایی با PE Loaders.
- مفهوم Manual Mapping.
- شناخت مراحل بارگذاری دستی PE.
- آشنایی با Crypterها و نحوه عملکرد آن‌ها.
- بررسی Process Hollowing و RunPE.
- شناخت Process Doppelgänging.
- آشنایی با Transacted Hollowing.
- بررسی Module Overloading.

[📖 مشاهده درس ششم (PDF)](./Module1/Module1_6_pe_loaders.pdf)

---

## 🛠️ ابزارها و فناوری‌های مورد استفاده

| حوزه              | ابزارها              |
| ----------------- | -------------------- |
| Compiler & Linker | MSVC، MASM، Crinkler |
| Assembler         | YASM، MASM           |
| PE Analysis       | PE-bear              |
| .NET Analysis     | dnSpy                |
| Process Analysis  | Process Hacker       |
| Debugging         | WinDbg               |
| Memory Analysis   | PE-sieve             |

## 🎯 این مجموعه برای چه کسانی مناسب است؟

- علاقه‌مندان به Windows Internals.
- پژوهشگران Reverse Engineering.
- متخصصان برنامه‌نویسی C/C++ و Assembly.
- تحلیلگران SOC، CSIRT و DFIR.
- متخصصان Red Team و Blue Team.
- پژوهشگران امنیت سیستم‌عامل ویندوز.
- افرادی که می‌خواهند ساختار داخلی برنامه‌ها و نحوه اجرای آن‌ها را بهتر درک کنند.

## 🧩 پیش‌نیازهای پیشنهادی

برای یادگیری بهتر، آشنایی اولیه با موارد زیر مفید است:

- مفاهیم پایه سیستم‌عامل Windows.
- مبانی برنامه‌نویسی C/C++.
- آشنایی مقدماتی با معماری x86 و x64.
- مفاهیم پایه حافظه و آدرس‌دهی.
- آشنایی مقدماتی با اسمبلی.

نیازی نیست در تمام این موارد متخصص باشید؛ بسیاری از مفاهیم در طول مسیر آموزش داده می‌شوند.

## 🔬 رویکرد آموزشی

در طراحی این مجموعه، چند اصل آموزشی مورد توجه قرار گرفته است:

- **Concept First:** ابتدا مفهوم را درک می‌کنیم، سپس سراغ جزئیات فنی می‌رویم.
- **Step by Step:** مطالب از پایه به سمت موضوعات پیشرفته حرکت می‌کنند.
- **Practical Understanding:** ارتباط مفاهیم با رفتار واقعی ویندوز بررسی می‌شود.
- **Technical Accuracy:** اصطلاحات اصلی انگلیسی حفظ می‌شوند تا امکان مطالعه منابع تخصصی وجود داشته باشد.
- **Connected Learning:** هر درس به درس‌های بعدی متصل است تا یک تصویر یکپارچه از سازوکار اجرای برنامه شکل بگیرد.

## 📂 ساختار مخزن

\</div>

```text
From-Code-to-Execution/
│
├── README.md
│
└── Module1/
    │
    ├── Module1_1_compilation.pdf
    ├── Module1_2_pe.pdf
    ├── Module1_3_process.pdf
    ├── Module1_4_wow64.pdf
    ├── Module1_5_shellcode.pdf
    └── Module1_6_pe_loaders.pdf
```

\<div dir="rtl">

## 🔗 منابع و مطالعه بیشتر

برای مطالعه عمیق‌تر و مشاهده پیاده‌سازی‌های فنی، منابع زیر پیشنهاد می‌شوند:

| موضوع                          | منبع                                                                                                                           |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| مباحث پایه و پیشرفته ساختار PE | [PE Format Documentation](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)                                     |
| Windows Internals              | [Microsoft Learn](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/)                                  |
| Process و Thread               | [Microsoft Process and Thread Documentation](https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads) |
| Process Hollowing              | [libpeconv / run_pe](https://github.com/hasherezade/libpeconv/tree/master/run_pe)                                              |
| Process Doppelgänging          | [Technical Repository](https://github.com/hasherezade/process_doppelganging)                                                   |
| Module Overloading             | [Technical Repository](https://github.com/hasherezade/module_overloading)                                                      |
| WoW64 و Heaven's Gate          | [Wow64Ext](https://github.com/rwfpl/rewolf-wow64ext)                                                                           |
| مرجع آموزشی تکمیلی             | [Reference Repository](https://github.com/hasherezade/malware_training_vol1)                                                   |

## ⚠️ نکات استفاده و مالکیت معنوی

- این مجموعه نسخه فارسی آموزشی و تدوین‌شده با اعتبار Mohammad Reza Mokhtarian است.
- حقوق مالکیت معنوی محتوای اصلی، اسلایدها، نمودارها و کدهای متعلق به منابع مرجع محفوظ است.
- منابع و پروژه‌های خارجی مطابق مجوز و شرایط انتشار خودشان قابل استفاده هستند.
- این مطالب با اهداف آموزشی، پژوهشی و دفاعی تهیه شده‌اند.
- تمرین‌های مرتبط با Shellcode، Manual Mapping و دست‌کاری پردازش‌ها باید فقط در محیط آزمایشگاهی ایزوله و ماشین مجازی (VM) انجام شوند.

## ⭐ مشارکت در توسعه

اگر در ترجمه، توضیحات، اصطلاحات فنی یا منابع پیشنهادی نکته‌ای برای بهبود مشاهده کردید، از مشارکت شما استقبال می‌کنیم.

- ثبت Issue برای گزارش مشکلات.
- ارسال Pull Request برای پیشنهاد اصلاحات.
- معرفی منابع معتبر و تکمیلی.

---

\<div align="center">

### 🚀 مسیر یادگیری از اینجا آغاز می‌شود

**FROM CODE TO EXECUTION**

*Understand the Code. Explore the Internals. Master the Execution.*

**Persian Edition**

**Translation & Educational Development: Mohammad Reza Mokhtarian**

⭐ اگر این مجموعه برایتان مفید است، با دادن Star به مخزن از توسعه آن حمایت کنید.

\</div>
