<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1e1b4b,100:0369a1&height=210&section=header&text=FROM%20CODE%20TO%20EXECUTION&fontSize=36&fontColor=f8fafc&fontAlignY=38&desc=Windows%20Internals%20%7C%20Low-Level%20Programming%20%7C%20Reverse%20Engineering&descSize=14&descAlignY=58&descColor=cbd5e1" width="100%" alt="From Code to Execution Banner" />

<h1 dir="rtl">⚡ از کد تا اجرا</h1>

<p dir="rtl">
  <strong>از سورس‌کد تا حافظه؛ درک عمیق سازوکار اجرای برنامه در ویندوز</strong><br />
  <sub>یک مسیر آموزشی از دنیای زبان‌های برنامه‌نویسی تا ساختار داخلی ویندوز، حافظه و اجرای کد</sub>
</p>

<p>
  <img src="https://img.shields.io/badge/Language-Persian%20%7C%20English-0284c7?style=for-the-badge&labelColor=0d1117" alt="Language: Persian | English" />
  <img src="https://img.shields.io/badge/Platform-Windows-2563eb?style=for-the-badge&labelColor=0d1117" alt="Platform: Windows" />
  <img src="https://img.shields.io/badge/Focus-Windows%20Internals-7c3aed?style=for-the-badge&labelColor=0d1117" alt="Focus: Windows Internals" />
  <img src="https://img.shields.io/badge/Module-01-0891b2?style=for-the-badge&labelColor=0d1117" alt="Module: 01" />
</p>

<p>
  <img src="https://img.shields.io/badge/Lessons-06-10b981?style=flat-square&labelColor=1e293b" alt="Lessons: 06" />
  <img src="https://img.shields.io/badge/Slides-140-f59e0b?style=flat-square&labelColor=1e293b" alt="Slides: 140" />
  <img src="https://img.shields.io/badge/Edition-Persian-38bdf8?style=flat-square&labelColor=1e293b" alt="Edition: Persian" />
  <img src="https://img.shields.io/badge/Status-Available-22c55e?style=flat-square&labelColor=1e293b" alt="Status: Available" />
</p>

<p dir="rtl">
  <a href="#about">درباره مجموعه</a> •
  <a href="#roadmap">مسیر یادگیری</a> •
  <a href="#module-01">ماژول اول</a> •
  <a href="#tools">ابزارها</a> •
  <a href="#audience">مخاطبان و پیش‌نیازها</a> •
  <a href="#structure">ساختار مخزن</a> •
  <a href="#resources">منابع</a> •
  <a href="#contributing">مشارکت</a>
</p>

</div>

---

<a id="about"></a>
<div dir="rtl">

## 🚀 درباره این مجموعه

تا به حال فکر کرده‌اید وقتی یک برنامه را اجرا می‌کنید، دقیقاً در پشت صحنه چه اتفاقی می‌افتد؟ کد نوشته‌شده چگونه به دستورالعمل‌های پردازنده تبدیل می‌شود؟ فایل اجرایی چگونه ساختاربندی می‌شود؟ ویندوز چگونه آن را در حافظه بارگذاری می‌کند؟ پردازش و ریسه چگونه شکل می‌گیرند و اجزای مختلف سیستم‌عامل چگونه با یکدیگر تعامل دارند؟

**From Code to Execution** یک مجموعه آموزشی تخصصی برای پاسخ به همین پرسش‌هاست. در این مسیر، از مفاهیم اولیه کامپایل و اسمبلی شروع می‌کنیم و قدم‌به‌قدم به ساختار فایل‌های اجرایی ویندوز (`PE`)، معماری پردازش‌ها، حافظه، `WoW64`، `Shellcode` و سازوکار بارگذاری کد می‌رسیم. این مجموعه با رویکردی مفهومی و کاربردی، تلاش می‌کند موضوعات پیچیده سطح پایین را به زبانی روان و قابل‌درک آموزش دهد.

> **هدف ما فقط یادگیری اصطلاحات نیست؛ هدف این است که بفهمیم در پشت صحنه ویندوز واقعاً چه اتفاقی می‌افتد.**

</div>

<br />

<a id="roadmap"></a>
<div dir="rtl">

## 🧭 مسیر یادگیری

</div>

```mermaid
flowchart TB
    subgraph BUILD ["1. Build Time"]
        direction LR
        A("Source Code") --> B("Compilation & Linking") --> C("Assembly") --> D("PE Format")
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

<a id="module-01"></a>
<div dir="rtl">

## 📚 ماژول اول | از کد تا پردازش در حال اجرا

<p>
  <kbd>MODULE 01</kbd>&nbsp;
  <kbd>6 LESSONS</kbd>&nbsp;
  <kbd>140 SLIDES</kbd>
</p>

شش درس این ماژول، زنجیره تبدیل کد به یک برنامه در حال اجرا را از زوایای مختلف بررسی می‌کنند. برای مشاهده ریزسرفصل‌های هر درس، روی عنوان آن در بخش زیر جدول کلیک کنید.

<table dir="rtl" width="100%">
  <thead>
    <tr>
      <th align="center">#</th>
      <th align="right">عنوان درس</th>
      <th align="right">محور اصلی</th>
      <th align="center">اسلاید</th>
      <th align="center">فایل</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>01</strong></td>
      <td align="right"><a href="#lesson-01"><strong>Compilation &amp; Linking</strong></a></td>
      <td align="right">از کد منبع تا فایل اجرایی</td>
      <td align="center"><code>20</code></td>
      <td align="center"><a href="./Module1/Module1_1_compilation.pdf"><img src="https://img.shields.io/badge/PDF-Open-0284c7?style=flat-square&labelColor=0f172a" alt="درس اول" /></a></td>
    </tr>
    <tr>
      <td align="center"><strong>02</strong></td>
      <td align="right"><a href="#lesson-02"><strong>Portable Executable (PE)</strong></a></td>
      <td align="right">کالبدشکافی ساختار فایل‌های اجرایی ویندوز</td>
      <td align="center"><code>44</code></td>
      <td align="center"><a href="./Module1/Module1_2_pe.pdf"><img src="https://img.shields.io/badge/PDF-Open-0284c7?style=flat-square&labelColor=0f172a" alt="درس دوم" /></a></td>
    </tr>
    <tr>
      <td align="center"><strong>03</strong></td>
      <td align="right"><a href="#lesson-03"><strong>Windows Processes &amp; Threads</strong></a></td>
      <td align="right">درک ساختار پردازش‌ها و ریسه‌ها در ویندوز</td>
      <td align="center"><code>31</code></td>
      <td align="center"><a href="./Module1/Module1_3_process.pdf"><img src="https://img.shields.io/badge/PDF-Open-0284c7?style=flat-square&labelColor=0f172a" alt="درس سوم" /></a></td>
    </tr>
    <tr>
      <td align="center"><strong>04</strong></td>
      <td align="right"><a href="#lesson-04"><strong>WoW64 Architecture</strong></a></td>
      <td align="right">اجرای برنامه‌های ۳۲ بیتی روی ویندوز ۶۴ بیتی</td>
      <td align="center"><code>16</code></td>
      <td align="center"><a href="./Module1/Module1_4_wow64.pdf"><img src="https://img.shields.io/badge/PDF-Open-0284c7?style=flat-square&labelColor=0f172a" alt="درس چهارم" /></a></td>
    </tr>
    <tr>
      <td align="center"><strong>05</strong></td>
      <td align="right"><a href="#lesson-05"><strong>Shellcode &amp; PIC</strong></a></td>
      <td align="right">کد مستقل از موقعیت و نحوه تعامل آن با ویندوز</td>
      <td align="center"><code>14</code></td>
      <td align="center"><a href="./Module1/Module1_5_shellcode.pdf"><img src="https://img.shields.io/badge/PDF-Open-0284c7?style=flat-square&labelColor=0f172a" alt="درس پنجم" /></a></td>
    </tr>
    <tr>
      <td align="center"><strong>06</strong></td>
      <td align="right"><a href="#lesson-06"><strong>PE Loaders &amp; Manual Mapping</strong></a></td>
      <td align="right">سازوکار بارگذاری فایل‌های اجرایی در حافظه</td>
      <td align="center"><code>15</code></td>
      <td align="center"><a href="./Module1/Module1_6_pe_loaders.pdf"><img src="https://img.shields.io/badge/PDF-Open-0284c7?style=flat-square&labelColor=0f172a" alt="درس ششم" /></a></td>
    </tr>
  </tbody>
</table>

### 📑 جزئیات سرفصل‌ها

<a id="lesson-01"></a>
<details dir="rtl" open>
<summary><strong>01 — Compilation &amp; Linking</strong> &nbsp;·&nbsp; <kbd>20 Slides</kbd> &nbsp;·&nbsp; از کد منبع تا فایل اجرایی</summary>

<br />

- تفاوت زبان‌های `Native`، `Interpreted` و `Intermediate`.
- مراحل `Preprocessing`، `Compilation`، `Assembling` و `Linking`.
- آشنایی با `MASM`، `YASM`، `MSVC` و `Crinkler`.
- شناخت معماری `.NET`، `CLR`، `JIT` و `FCL`.
- درک تفاوت فایل اجرایی `Native` و کد میانی.

<p>
  <a href="./Module1/Module1_1_compilation.pdf"><strong>📖 مشاهده درس اول (PDF)</strong></a>
</p>

</details>

<a id="lesson-02"></a>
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

<p>
  <a href="./Module1/Module1_2_pe.pdf"><strong>📖 مشاهده درس دوم (PDF)</strong></a>
</p>

</details>

<a id="lesson-03"></a>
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

<p>
  <a href="./Module1/Module1_3_process.pdf"><strong>📖 مشاهده درس سوم (PDF)</strong></a>
</p>

</details>

<a id="lesson-04"></a>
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

<p>
  <a href="./Module1/Module1_4_wow64.pdf"><strong>📖 مشاهده درس چهارم (PDF)</strong></a>
</p>

</details>

<a id="lesson-05"></a>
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

<p>
  <a href="./Module1/Module1_5_shellcode.pdf"><strong>📖 مشاهده درس پنجم (PDF)</strong></a>
</p>

</details>

<a id="lesson-06"></a>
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

<p>
  <a href="./Module1/Module1_6_pe_loaders.pdf"><strong>📖 مشاهده درس ششم (PDF)</strong></a>
</p>

</details>

</div>

<br />

<a id="tools"></a>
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

<a id="audience"></a>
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

<a id="structure"></a>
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

<a id="resources"></a>
<div dir="rtl">

## 🔗 منابع و مطالعه بیشتر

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
      <td align="right"><a href="https://learn.microsoft.com/en-us/windows/win32/debug/pe-format">PE Format Documentation — Microsoft Learn</a></td>
    </tr>
    <tr>
      <td align="right"><code>Windows Internals</code></td>
      <td align="right"><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/">Windows Driver &amp; Internals — Microsoft Learn</a></td>
    </tr>
    <tr>
      <td align="right"><code>Process</code> و <code>Thread</code></td>
      <td align="right"><a href="https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads">Processes and Threads — Microsoft Learn</a></td>
    </tr>
    <tr>
      <td align="right"><code>Process Hollowing</code></td>
      <td align="right"><a href="https://github.com/hasherezade/libpeconv/tree/master/run_pe">hasherezade / libpeconv (run_pe)</a></td>
    </tr>
    <tr>
      <td align="right"><code>Process Doppelgänging</code></td>
      <td align="right"><a href="https://github.com/hasherezade/process_doppelganging">hasherezade / process_doppelganging</a></td>
    </tr>
    <tr>
      <td align="right"><code>Module Overloading</code></td>
      <td align="right"><a href="https://github.com/hasherezade/module_overloading">hasherezade / module_overloading</a></td>
    </tr>
    <tr>
      <td align="right"><code>WoW64</code> و <code>Heaven's Gate</code></td>
      <td align="right"><a href="https://github.com/rwfpl/rewolf-wow64ext">rwfpl / rewolf-wow64ext</a></td>
    </tr>
    <tr>
      <td align="right">مرجع آموزشی تکمیلی</td>
      <td align="right"><a href="https://github.com/hasherezade/malware_training_vol1">hasherezade / malware_training_vol1</a></td>
    </tr>
  </tbody>
</table>

## ⚠️ نکات استفاده و مالکیت معنوی

> [!NOTE]
> - این مجموعه نسخه فارسی آموزشی و تدوین‌شده با اعتبار **Mohammad Reza Mokhtarian** است.
> - حقوق مالکیت معنوی محتوای اصلی، اسلایدها، نمودارها و کدهای متعلق به منابع مرجع محفوظ است.
> - منابع و پروژه‌های خارجی مطابق مجوز و شرایط انتشار خودشان قابل استفاده هستند.

> [!CAUTION]
> - این مطالب صرفاً با اهداف **آموزشی، پژوهشی و دفاعی** تهیه شده‌اند.
> - تمرین‌های مرتبط با `Shellcode`، `Manual Mapping` و دست‌کاری پردازش‌ها باید **فقط در محیط آزمایشگاهی ایزوله و ماشین مجازی (VM)** انجام شوند.

</div>

<br />

<a id="contributing"></a>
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
  <sub>Persian Edition • Translation &amp; Educational Development: <strong>Mohammad Reza Mokhtarian</strong></sub>
</p>

<p dir="rtl">
  ⭐ اگر این مجموعه برایتان مفید است، با دادن <strong>Star</strong> به مخزن از توسعه آن حمایت کنید.
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0369a1,50:1e1b4b,100:0d1117&height=110&section=footer" width="100%" alt="Footer Wave" />

</div>
