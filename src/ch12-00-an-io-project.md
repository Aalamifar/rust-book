# پروژهٔ I/O: ساخت یک برنامهٔ command line { #an-io-project-building-a-command-line-program }

در این فصل مهارت‌هایی را که تا اینجا یاد گرفتید مرور می‌کنیم و با چند قابلیت دیگر standard library آشنا می‌شویم. یک ابزار command line می‌سازیم که با فایل و ورودی و خروجی command line کار می‌کند. I/O همان ورودی و خروجی است. در این پروژه چند مفهوم Rust را که تا اینجا یاد گرفته‌اید به کار می‌برید.

> **نکته:** این فصل quiz ندارد. هدف این است که یک پروژه را قدم‌به‌قدم خودتان پیاده کنید.

سرعت، safety، ساخت یک فایل binary و امکان اجرا روی چند platform، Rust را برای ساخت ابزار command line مناسب می‌کنند. پروژهٔ ما نسخه‌ای ساده از ابزار جست‌وجوی `grep` است. نامش از عبارت **g**lobally search a **r**egular **e**xpression and **p**rint می‌آید. در ساده‌ترین حالت، `grep` دنبال یک string مشخص در یک فایل می‌گردد. path فایل و string را به‌عنوان argument می‌گیرد، فایل را می‌خواند و خط‌هایی را که آن string در آن‌ها هست چاپ می‌کند.

در طول کار می‌بینیم چطور ابزارمان از امکاناتی استفاده کند که در بسیاری از برنامه‌های command line رایج‌اند. مقدار یک environment variable را می‌خوانیم تا کاربر بتواند رفتار ابزار را تنظیم کند. پیام‌های خطا را به stream مربوط به standard error، یعنی `stderr`، می‌فرستیم تا از standard output یا `stdout` جدا باشند. به این ترتیب کاربر می‌تواند خروجی موفق را در فایل ذخیره کند و همچنان خطاها را روی صفحه ببیند.

Andrew Gallant، یکی از اعضای جامعهٔ Rust، نسخه‌ای سریع و پرامکانات از `grep` به نام `ripgrep` ساخته است. نسخهٔ ما ساده‌تر است، اما این فصل بخشی از دانش لازم برای درک پروژه‌ای واقعی مثل `ripgrep` را به شما می‌دهد.

در پروژهٔ `grep` چند مفهوم از فصل‌های قبل را کنار هم می‌گذاریم:

- سازمان‌دهی کد ([فصل ۷][ch7]<!-- ignore -->)
- استفاده از vector و string ([فصل ۸][ch8]<!-- ignore -->)
- مدیریت خطا ([فصل ۹][ch9]<!-- ignore -->)
- استفاده از trait و lifetime در جاهایی که لازم است ([فصل ۱۰][ch10]<!-- ignore -->)
- نوشتن test ([فصل ۱۱][ch11]<!-- ignore -->)

همچنین آشنایی کوتاهی با closure، iterator و trait object پیدا می‌کنیم. در [فصل ۱۳][ch13]<!-- ignore --> و [فصل ۱۸][ch18]<!-- ignore --> مفصل‌تر به آن‌ها می‌پردازیم.

[ch7]: ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[ch8]: ch08-00-common-collections.html
[ch9]: ch09-00-error-handling.html
[ch10]: ch10-00-generics.html
[ch11]: ch11-00-testing.html
[ch13]: ch13-00-functional-features.html
[ch18]: ch18-00-oop.html
