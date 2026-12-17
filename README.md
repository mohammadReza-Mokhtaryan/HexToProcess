<div align="center">

<h1 dir="rtl">⚡ از کد تا اجرا</h1>

<p dir="rtl">
  <strong>از سورس‌کد تا حافظه؛ درک عمیق سازوکار اجرای برنامه در ویندوز</strong><br />
  <sub>یک مسیر آموزشی از دنیای زبان‌های برنامه‌نویسی تا ساختار داخلی ویندوز، حافظه و اجرای کد</sub>
</p>

<p>
  <kbd>Language: Persian | English</kbd>
  <kbd>Platform: Windows</kbd>
  <kbd>Focus: Windows Internals</kbd>
  <kbd>Module: 01</kbd>
</p>

<p>
  <kbd>Lessons: 06</kbd>
  <kbd>Slides: 140</kbd>
  <kbd>Edition: Persian | English</kbd>
  <kbd>Status: Available</kbd>
</p>

</div>

---

<div dir="rtl">

## 🚀 درباره این مجموعه

تا به حال فکر کرده‌اید وقتی یک برنامه را اجرا می‌کنید، دقیقاً در پشت صحنه چه اتفاقی می‌افتد؟ کد نوشته‌شده چگونه به دستورالعمل‌های پردازنده تبدیل می‌شود؟ فایل اجرایی چگونه ساختاربندی می‌شود؟ ویندوز چگونه آن را در حافظه بارگذاری می‌کند؟ پردازش و ریسه چگونه شکل می‌گیرند و اجزای مختلف سیستم‌عامل چگونه با یکدیگر تعامل دارند؟

**From Code to Execution** یک مجموعه آموزشی تخصصی برای پاسخ به همین پرسش‌هاست. در این مسیر، از مفاهیم اولیه کامپایل و اسمبلی شروع می‌کنیم و قدم‌به‌قدم به ساختار فایل‌های اجرایی ویندوز (`PE`)، معماری پردازش‌ها، حافظه، `WoW64`، `Shellcode` و سازوکار بارگذاری کد می‌رسیم. این مجموعه با رویکردی مفهومی و کاربردی، تلاش می‌کند موضوعات پیچیده سطح پایین را به زبانی روان و قابل‌درک آموزش دهد.

> **هدف ما فقط یادگیری اصطلاحات نیست؛ هدف این است که بفهمیم در پشت صحنه ویندوز واقعاً چه اتفاقی می‌افتد.**

</div>

<br />

<div dir="rtl">

## 🧭 مسیر یادگیری

</div>

```mermaid
flowchart TB
    subgraph BUILD ["1. Build Time"]
        direction LR
        A("Source Code") --> B("Compilation") --> C("Assembly & Object Files") --> D("Linking & PE Format")
    end

    subgraph RUN ["2. Runtime"]
        direction LR
        E("Windows Loader") --> F("Process & Threads") --> G("Memory") --> H("Execution")
    end

    BUILD ==> RUN

    style BUILD fill:#0f172a,stroke:#6366f1,stroke-width:2px,color:#e2e8f0
    style RUN fill:#0f172a,stroke:#0ea5e9,stroke-width:2px,color:#e2e8f0

    classDef buildNode fill:#1e1b4b,stroke:#818cf8,stroke-width:1.5px,color:#f8fafc
    classDef runNode fill:#0c4a6e,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc

    class A,B,C,D buildNode
    class E,F,G,H runNode

    linkStyle default stroke:#94a3b8,stroke-width:2px
```

<br />

<div dir="rtl">

## 📚 ماژول اول | از کد تا پردازش در حال اجرا

<p>
  <kbd>MODULE 01</kbd>&nbsp;
  <kbd>6 LESSONS</kbd>&nbsp;
  <kbd>140 SLIDES</kbd>
</p>

شش درس این ماژول، زنجیره تبدیل کد به یک برنامه در حال اجرا را از زوایای مختلف بررسی می‌کنند. ریزسرفصل‌های هر درس در بخش «جزئیات سرفصل‌ها» پس از جدول آمده‌اند.

<table dir="rtl" width="100%">
  <thead>
    <tr>
      <th align="center">#</th>
      <th align="right">عنوان درس</th>
      <th align="right">محور اصلی</th>
      <th align="center">اسلاید</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>01</strong></td>
      <td align="right"><strong>Compilation &amp; Linking</strong></td>
      <td align="right">از کد منبع تا فایل اجرایی</td>
      <td align="center"><code>20</code></td>
    </tr>
    <tr>
      <td align="center"><strong>02</strong></td>
      <td align="right"><strong>Portable Executable (PE)</strong></td>
      <td align="right">کالبدشکافی ساختار فایل‌های اجرایی ویندوز</td>
      <td align="center"><code>44</code></td>
    </tr>
    <tr>
      <td align="center"><strong>03</strong></td>
      <td align="right"><strong>Windows Processes &amp; Threads</strong></td>
      <td align="right">درک ساختار پردازش‌ها و ریسه‌ها در ویندوز</td>
      <td align="center"><code>31</code></td>
    </tr>
    <tr>
      <td align="center"><strong>04</strong></td>
      <td align="right"><strong>WoW64 Architecture</strong></td>
      <td align="right">اجرای برنامه‌های ۳۲ بیتی روی ویندوز ۶۴ بیتی</td>
      <td align="center"><code>16</code></td>
    </tr>
    <tr>
      <td align="center"><strong>05</strong></td>
      <td align="right"><strong>Shellcode &amp; PIC</strong></td>
      <td align="right">کد مستقل از موقعیت و نحوه تعامل آن با ویندوز</td>
      <td align="center"><code>14</code></td>
    </tr>
    <tr>
      <td align="center"><strong>06</strong></td>
      <td align="right"><strong>PE Loaders &amp; Manual Mapping</strong></td>
      <td align="right">سازوکار بارگذاری فایل‌های اجرایی در حافظه</td>
      <td align="center"><code>15</code></td>
    </tr>
  </tbody>
</table>

### 📑 جزئیات سرفصل‌ها

<details dir="rtl" open>
<summary><strong>01 — Compilation &amp; Linking</strong> &nbsp;·&nbsp; <kbd>20 Slides</kbd> &nbsp;·&nbsp; از کد منبع تا فایل اجرایی</summary>

<br />

- تفاوت زبان‌های `Native`، `Interpreted` و `Intermediate`.
- مراحل `Preprocessing`، `Compilation`، `Assembling` و `Linking`.
- آشنایی با `MASM`، `YASM`، `MSVC` و `Crinkler`.
- شناخت معماری `.NET`، `CLR`، `JIT` و `FCL`.
- درک تفاوت فایل اجرایی `Native` و کد میانی.

</details>

<details dir="rtl">
<summary><strong>02 — Portable Executable (PE)</strong> &nbsp;·&nbsp; <kbd>44 Slides</kbd> &nbsp;·&nbsp; کالبدشکافی ساختار فایل‌های اجرایی ویندوز</summary>

<br />

- ساختار `DOS Header` و `NT Headers`.
- شناخت `File Header` و `Optional Header`.
- مفهوم `Sections` و تفاوت `Raw Data` با `Virtual Data`.
- مفاهیم `RVA`، `VA` و تبدیل آدرس‌ها.
- آشنایی با `Data Directories`.
- مکانیزم `Relocation` و ارتباط آن با `ASLR`.
- ساختار `Export Table`، `Ordinal` و `Forwarded Functions`.
- ساختار `Import Table`، `IAT` و `INT`.
- آشنایی با `Section Caves` و `Code Caves`.

</details>

<details dir="rtl">
<summary><strong>03 — Windows Processes &amp; Threads</strong> &nbsp;·&nbsp; <kbd>31 Slides</kbd> &nbsp;·&nbsp; درک ساختار پردازش‌ها و ریسه‌ها در ویندوز</summary>

<br />

- تفاوت `Process` و `Thread`.
- مفاهیم `PID`، `TID`، `Handle` و `Access Token`.
- چرخه ایجاد و راه‌اندازی پردازش.
- بررسی `CreateProcess` و مراحل مقداردهی اولیه.
- آشنایی با `LdrpInitialize` و `BaseProcessStart`.
- مفهوم `Suspended Process` و `Context Switching`.
- آشنایی با `User-Mode Scheduling (UMS)`.
- ساختارهای `EPROCESS` و `KPROCESS`.
- ساختارهای `ETHREAD` و `KTHREAD`.
- شناخت `PEB` و `TEB` و ارتباط آن‌ها با `FS/GS`.

</details>

<details dir="rtl">
<summary><strong>04 — WoW64 Architecture</strong> &nbsp;·&nbsp; <kbd>16 Slides</kbd> &nbsp;·&nbsp; چگونه برنامه‌های ۳۲ بیتی روی ویندوز ۶۴ بیتی اجرا می‌شوند؟</summary>

<br />

- معماری `WoW64`.
- تفاوت `System32` و `SysWOW64`.
- نقش `ntoskrnl.exe`.
- آشنایی با `wow64.dll`، `wow64cpu.dll` و `wow64win.dll`.
- بارگذاری نسخه‌های ۳۲ و ۶۴ بیتی `ntdll.dll`.
- تفاوت سگمنت‌های کد ۳۲ و ۶۴ بیتی.
- آشنایی با `Heaven's Gate` و دستور `RETF`.

</details>

<details dir="rtl">
<summary><strong>05 — Shellcode &amp; Position Independent Code</strong> &nbsp;·&nbsp; <kbd>14 Slides</kbd> &nbsp;·&nbsp; شناخت کد مستقل از موقعیت و نحوه تعامل آن با ویندوز</summary>

<br />

- تفاوت `Shellcode` با فایل اجرایی `PE`.
- مفهوم `Position Independent Code (PIC)`.
- آشنایی با `PEB` و `LDR_DATA_TABLE_ENTRY`.
- پیمایش ساختارهای حافظه برای شناسایی ماژول‌ها.
- شناخت `LoadLibrary` و `GetProcAddress`.
- نحوه بازیابی APIها.
- ساخت کد باینری با `YASM`.
- آشنایی با تبدیل کد C به اسمبلی با `MSVC` و `MASM`.

</details>

<details dir="rtl">
<summary><strong>06 — PE Loaders &amp; Manual Mapping</strong> &nbsp;·&nbsp; <kbd>15 Slides</kbd> &nbsp;·&nbsp; درک سازوکار بارگذاری فایل‌های اجرایی در حافظه</summary>

<br />

- آشنایی با `PE Loaders`.
- مفهوم `Manual Mapping`.
- شناخت مراحل بارگذاری دستی `PE`.
- آشنایی با Crypterها و نحوه عملکرد آن‌ها.
- بررسی `Process Hollowing` و `RunPE`.
- شناخت `Process Doppelgänging`.
- آشنایی با `Transacted Hollowing`.
- بررسی `Module Overloading`.

</details>

</div>

<br />

<div dir="rtl">

## 🛠️ ابزارها و فناوری‌های مورد استفاده

<table dir="rtl" width="100%">
  <thead>
    <tr>
      <th align="right">حوزه</th>
      <th align="right">ابزارها</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="right"><strong>Compiler &amp; Linker</strong></td>
      <td align="right"><code>MSVC</code> &nbsp;•&nbsp; <code>MASM</code> &nbsp;•&nbsp; <code>Crinkler</code></td>
    </tr>
    <tr>
      <td align="right"><strong>Assembler</strong></td>
      <td align="right"><code>YASM</code> &nbsp;•&nbsp; <code>MASM</code></td>
    </tr>
    <tr>
      <td align="right"><strong>PE Analysis</strong></td>
      <td align="right"><code>PE-bear</code></td>
    </tr>
    <tr>
      <td align="right"><strong>.NET Analysis</strong></td>
      <td align="right"><code>dnSpy</code></td>
    </tr>
    <tr>
      <td align="right"><strong>Process Analysis</strong></td>
      <td align="right"><code>Process Hacker</code></td>
    </tr>
    <tr>
      <td align="right"><strong>Debugging</strong></td>
      <td align="right"><code>WinDbg</code></td>
    </tr>
    <tr>
      <td align="right"><strong>Memory Analysis</strong></td>
      <td align="right"><code>PE-sieve</code></td>
    </tr>
  </tbody>
</table>

</div>

<br />

<div dir="rtl">

## 🎯 مخاطبان و پیش‌نیازها

<table dir="rtl" width="100%">
  <thead>
    <tr>
      <th align="right" width="50%">🎯 این مجموعه برای چه کسانی مناسب است؟</th>
      <th align="right" width="50%">🧩 پیش‌نیازهای پیشنهادی</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="right" valign="top">
        <ul>
          <li>علاقه‌مندان به <code>Windows Internals</code></li>
          <li>پژوهشگران <code>Reverse Engineering</code></li>
          <li>متخصصان برنامه‌نویسی <code>C/C++</code> و <code>Assembly</code></li>
          <li>تحلیلگران <code>SOC</code>، <code>CSIRT</code> و <code>DFIR</code></li>
          <li>متخصصان <code>Red Team</code> و <code>Blue Team</code></li>
          <li>پژوهشگران امنیت سیستم‌عامل ویندوز</li>
          <li>افرادی که می‌خواهند ساختار داخلی برنامه‌ها و نحوه اجرای آن‌ها را بهتر درک کنند</li>
        </ul>
      </td>
      <td align="right" valign="top">
        <ul>
          <li>مفاهیم پایه سیستم‌عامل ویندوز</li>
          <li>مبانی برنامه‌نویسی <code>C/C++</code></li>
          <li>آشنایی مقدماتی با معماری <code>x86</code> و <code>x64</code></li>
          <li>مفاهیم پایه حافظه و آدرس‌دهی</li>
          <li>آشنایی مقدماتی با اسمبلی</li>
        </ul>
        <p><em>نیازی نیست در تمام این موارد متخصص باشید؛ بسیاری از مفاهیم در طول مسیر آموزش داده می‌شوند.</em></p>
      </td>
    </tr>
  </tbody>
</table>

## 🔬 رویکرد آموزشی

<table dir="rtl" width="100%">
  <thead>
    <tr>
      <th align="right">اصل آموزشی</th>
      <th align="right">توضیح</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="right"><strong>Concept First</strong></td>
      <td align="right">ابتدا مفهوم را درک می‌کنیم، سپس سراغ جزئیات فنی می‌رویم.</td>
    </tr>
    <tr>
      <td align="right"><strong>Step by Step</strong></td>
      <td align="right">مطالب از پایه به سمت موضوعات پیشرفته حرکت می‌کنند.</td>
    </tr>
    <tr>
      <td align="right"><strong>Practical Understanding</strong></td>
      <td align="right">ارتباط مفاهیم با رفتار واقعی ویندوز بررسی می‌شود.</td>
    </tr>
    <tr>
      <td align="right"><strong>Technical Accuracy</strong></td>
      <td align="right">اصطلاحات اصلی انگلیسی حفظ می‌شوند تا امکان مطالعه منابع تخصصی وجود داشته باشد.</td>
    </tr>
    <tr>
      <td align="right"><strong>Connected Learning</strong></td>
      <td align="right">هر درس به درس‌های بعدی متصل است تا یک تصویر یکپارچه از سازوکار اجرای برنامه شکل بگیرد.</td>
    </tr>
  </tbody>
</table>

</div>

<br />

<div dir="rtl">

## 📂 ساختار مخزن

</div>

```text
From-Code-to-Execution/
├── README.md
└── Module1/
    ├── Module1_1_compilation.pdf   # 20 Slides — Compilation & Linking
    ├── Module1_2_pe.pdf            # 44 Slides — Portable Executable (PE)
    ├── Module1_3_process.pdf       # 31 Slides — Windows Processes & Threads
    ├── Module1_4_wow64.pdf         # 16 Slides — WoW64 Architecture
    ├── Module1_5_shellcode.pdf     # 14 Slides — Shellcode & PIC
    └── Module1_6_pe_loaders.pdf    # 15 Slides — PE Loaders & Manual Mapping
```

<br />

<div dir="rtl">

## 📚 منابع و مطالعه بیشتر

<table dir="rtl" width="100%">
  <thead>
    <tr>
      <th align="right">موضوع</th>
      <th align="right">منبع</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="right">مباحث پایه و پیشرفته ساختار <code>PE</code></td>
      <td align="right">PE Format Documentation — Microsoft Learn</td>
    </tr>
    <tr>
      <td align="right"><code>Windows Internals</code></td>
      <td align="right">Windows Driver &amp; Internals — Microsoft Learn</td>
    </tr>
    <tr>
      <td align="right"><code>Process</code> و <code>Thread</code></td>
      <td align="right">Processes and Threads — Microsoft Learn</td>
    </tr>
    <tr>
      <td align="right"><code>Process Hollowing</code></td>
      <td align="right">hasherezade / libpeconv (run_pe)</td>
    </tr>
    <tr>
      <td align="right"><code>Process Doppelgänging</code></td>
      <td align="right">hasherezade / process_doppelganging</td>
    </tr>
    <tr>
      <td align="right"><code>Module Overloading</code></td>
      <td align="right">hasherezade / module_overloading</td>
    </tr>
    <tr>
      <td align="right"><code>WoW64</code> و <code>Heaven's Gate</code></td>
      <td align="right">rwfpl / rewolf-wow64ext</td>
    </tr>
    <tr>
      <td align="right">مرجع آموزشی تکمیلی</td>
      <td align="right">hasherezade / malware_training_vol1</td>
    </tr>
  </tbody>
</table>

## ⚠️ نکات استفاده و مالکیت معنوی

> [!NOTE]
> - این مجموعه به‌صورت آموزشی تدوین شده و با اعتبار **Mohammad Reza Mokhtarian** است.
> - حقوق مالکیت معنوی محتوای اصلی، اسلایدها، نمودارها و کدهای متعلق به منابع مرجع محفوظ است.
> - منابع و پروژه‌های خارجی مطابق مجوز و شرایط انتشار خودشان قابل استفاده هستند.

> [!CAUTION]
> - این مطالب صرفاً با اهداف **آموزشی، پژوهشی و دفاعی** تهیه شده‌اند.
> - تمرین‌های مرتبط با `Shellcode`، `Manual Mapping` و دست‌کاری پردازش‌ها باید **فقط در محیط آزمایشگاهی ایزوله و ماشین مجازی (VM)** انجام شوند.

</div>

<br />

<div dir="rtl">

## ⭐ مشارکت در توسعه

اگر در ترجمه، توضیحات، اصطلاحات فنی یا منابع پیشنهادی نکته‌ای برای بهبود مشاهده کردید، از مشارکت شما استقبال می‌کنیم:

- **ثبت Issue** برای گزارش مشکلات یا اشکالات فنی و ترجمه.
- **ارسال Pull Request** برای پیشنهاد اصلاحات و بهبود ساختار.
- **معرفی منابع معتبر** و تکمیلی برای غنی‌تر شدن مخزن.

</div>

<br />

<div align="center">

<h3 dir="rtl">🚀 مسیر یادگیری از اینجا آغاز می‌شود</h3>

<strong>FROM CODE TO EXECUTION</strong><br />
<em>Understand the Code. Explore the Internals. Master the Execution.</em>

<p>
  <sub>Persian &amp; English Editions • Educational Development: <strong>Mohammad Reza Mokhtarian</strong></sub>
</p>

<p dir="rtl">
  ⭐ اگر این مجموعه برایتان مفید است، با دادن <strong>Star</strong> به مخزن از توسعه آن حمایت کنید.
</p>

</div>
