<p align="center">
  <img src="https://img.shields.io/badge/Language-Persian%20(فارسی)-2EA44F?style=flat-square" alt="Language: Persian">
  <img src="https://img.shields.io/badge/Platform-Windows%20Internals-0078D6?style=flat-square" alt="Platform: Windows">
  <img src="https://img.shields.io/badge/Topic-Malware%20Analysis%20%26%20RE-D73A4A?style=flat-square" alt="Topic: Malware Analysis">
  <img src="https://img.shields.io/badge/Module-1%20(6%20Lessons)-5391FE?style=flat-square" alt="Module 1">
</p>

<div dir="rtl">

# دوره آموزش تحلیل بدافزار — جلد اول (نسخه فارسی)

**Malware Training Vol. 1 (hasherezade) — Persian Edition**

این مخزن شامل نسخه فارسی، اسلایدها و یادداشت‌های آموزشی **ماژول اول** از دوره رایگان و شناخته‌شده **Malware Training Vol. 1** اثر **hasherezade** است؛ با عنوان اصلی:  
*«سفری از زبان‌های سطح بالا، از طریق اسمبلی تا پردازش در حال اجرا» (A journey from high level languages, through assembly to the running process)*.

هدف این مجموعه، فراهم کردن یک منبع فنی، دقیق و دسته‌بندی‌شده به زبان فارسی برای درک عمیق سازوکارهای سطح پایین ویندوز، فرمت فایل‌های اجرایی و نحوه بارگذاری و اجرای کد در حافظه است.

## مخاطبان این مجموعه

- پژوهشگران و علاقه‌مندان حوزه **تحلیل بدافزار (Malware Analysis)** و **مهندسی معکوس (Reverse Engineering)**
- تحلیلگران **SOC، CSIRT، DFIR** و متخصصان **تیم آبی (Blue Team)**
- برنامه‌نویسان C/C++ و سیستم که قصد آشنایی عملی با ساختار داخلی ویندوز و فایل‌های PE را دارند

## سرفصل‌ها و محتوای ماژول اول

| # | فایل / درس | تعداد اسلاید | مباحث کلیدی |
| :---: | --- | :---: | --- |
| ۱ | [Module1_1_compilation.pdf](./Module1/Module1_1_compilation.pdf) | ۲۰ | **کامپایل، اسمبل و لینک:** تفاوت زبان‌های Native، میانی (CIL/Java) و تفسیری؛ مراحل Preprocessing، Compilation، Assembling و Linking؛ کار با MASM، YASM، MSVC و لینکر Crinkler؛ آشنایی با معماری `.NET` (CLR، JIT و FCL). |
| ۲ | [Module1_2_pe.pdf](./Module1/Module1_2_pe.pdf) | ۴۴ | **مبانی ساختار PE (Portable Executable):** هدرهای DOS، NT، File و Optional؛ بخش‌ها (Sections) و تفاوت فرمت Raw و Virtual؛ مفاهیم Code/Section Caves و تبدیل آدرس‌های RVA/VA؛ جداول Data Directories، Relocation (ASLR)، Exports (شامل Ordinal و Forwarded Functions) و Imports (IAT/INT و لینک پویا). |
| ۳ | [Module1_3_process.pdf](./Module1/Module1_3_process.pdf) | ۳۱ | **پردازش‌ها و ریسه‌ها در ویندوز:** مفهوم Process، فضای آدرس اختصاصی، PID/TID، Handle و Access Token؛ چرخه راه‌اندازی (`CreateProcess`، `LdrpInitialize`، `BaseProcessStart` و حالت Suspended)؛ ریسه‌ها، Context Switching و UMS؛ ساختارهای `EPROCESS`، `KPROCESS`، `ETHREAD`، `KTHREAD`، `PEB` و `TEB` (دسترسی با ثبات‌های `FS`/`GS`). |
| ۴ | [Module1_4_wow64.pdf](./Module1/Module1_4_wow64.pdf) | ۱۶ | **زیرسیستم WoW64 (اجرای PEهای ۳۲ بیتی روی ویندوز ۶۴ بیتی):** تفاوت `System32` و `SysWOW64` و کرنل یکتای `ntoskrnl.exe`؛ DLLهای کلیدی (`wow64.dll`، `wow64cpu.dll`، `wow64win.dll`) و بارگذاری هم‌زمان دو نسخه `ntdll.dll`؛ ایزوله‌سازی سگمنت کد (`0x23` در برابر `0x33`) و تکنیک `Heaven's Gate` (`RETF`). |
| ۵ | [Module1_5_shellcode.pdf](./Module1/Module1_5_shellcode.pdf) | ۱۴ | **ساخت و تحلیل شل‌کد (Shellcode):** مزایا و تفاوت‌های ساختاری شل‌کد با فایل PE؛ اصول کد مستقل از موقعیت (PIC)؛ بازیابی دستی APIها از طریق پیمایش `PEB` و `LDR_DATA_TABLE_ENTRY` (`LoadLibraryA/W` و `GetProcAddress`)؛ ساخت شل‌کد با YASM (`-f bin`) و تبدیل پروژه C به شل‌کد با MSVC (`/FA`) و MASM. |
| ۶ | [Module1_6_pe_loaders.pdf](./Module1/Module1_6_pe_loaders.pdf) | ۱۵ | **تزریق و بارگذاری دستی PE (PE Loaders):** آشنایی با Crypterها و دلیل بارگذاری مستقیم از حافظه؛ مراحل Manual Mapping؛ بررسی تکنیک‌های Process Hollowing (RunPE)، Process Doppelgänging، Transacted Hollowing و Module Overloading. |

## ساختار مخزن

</div>

```text
malware-training-vol1-fa/
├── README.md
└── Module1/
    ├── Module1_1_compilation.pdf
    ├── Module1_2_pe.pdf
    ├── Module1_3_process.pdf
    ├── Module1_4_wow64.pdf
    ├── Module1_5_shellcode.pdf
    └── Module1_6_pe_loaders.pdf
```

<div dir="rtl">

## ابزارهای مورد استفاده در تمرین‌ها

- **اسمبلرها، کامپایلرها و لینکرها:** `MASM` (`ml`)، `YASM`، `MSVC` (`cl` / `link`) و `Crinkler`
- **تحلیل ساختار PE و دات‌نت:** `PE-bear` و `dnSpy`
- **تحلیل پردازش‌ها، حافظه و دیباگ:** `Process Hacker`، `WinDbg` و `PE-sieve`

## منبع اصلی و مخازن مرتبط

تمامی تمرین‌ها و کدهای نمونه اصلی در مخزن مرجع زیر در دسترس هستند:

- **مخزن اصلی دوره:** [hasherezade/malware_training_vol1](https://github.com/hasherezade/malware_training_vol1)
- **Process Hollowing (RunPE):** [hasherezade/libpeconv (run_pe)](https://github.com/hasherezade/libpeconv/tree/master/run_pe)
- **Process Doppelgänging:** [hasherezade/process_doppelganging](https://github.com/hasherezade/process_doppelganging)
- **Module Overloading:** [hasherezade/module_overloading](https://github.com/hasherezade/module_overloading)
- **کتابخانه Wow64Ext (Heaven's Gate):** [rwfpl/rewolf-wow64ext](https://github.com/rwfpl/rewolf-wow64ext)

## مشارکت در بهبود مخزن

اگر در ترجمه، اصطلاحات فنی، لینک‌ها یا توضیحات نکات قابل بهبودی مشاهده کردید، می‌توانید از طریق ثبت **Issue** یا ارسال **Pull Request** در تکمیل و ارتقای کیفیت این منبع فارسی مشارکت کنید.

## مالکیت معنوی و سلب مسئولیت

- تمامی حقوق معنوی اسلایدها، نمودارها و طراحی اصلی این دوره متعلق به **hasherezade** و نویسندگان منابعی است که درون اسلایدها به آن‌ها ارجاع داده شده است.
- این مطالب صرفاً با اهداف **آموزشی، پژوهشی و دفاعی** (تقویت توان تحلیل بدافزار و مهندسی معکوس) منتشر شده‌اند.
- تمامی تمرین‌های عملی مرتبط با شل‌کد و بارگذاری PE را منحصراً در یک **ماشین مجازی ایزوله (VM)** اجرا کنید.

</div>
