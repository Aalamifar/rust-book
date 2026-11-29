## نصب Rust { #installation }

برای شروع، Rust را نصب می‌کنیم. برای این کار از `rustup` استفاده می‌کنیم.
`rustup` ابزاری است که در command line اجرا می‌شود و نسخه‌های Rust و ابزارهای
مرتبط را مدیریت می‌کند. برای دانلود به اینترنت نیاز دارید.

> **نکته** اگر به هر دلیلی ترجیح می‌دهید از `rustup` استفاده نکنید، گزینه‌های دیگر
> را در [صفحهٔ روش‌های دیگر نصب Rust][otherinstall] ببینید.

با مراحل زیر، آخرین نسخهٔ stable از compiler زبان Rust را نصب می‌کنید.
compiler کدی را که می‌نویسید بررسی و آن را به برنامهٔ قابل اجرا تبدیل می‌کند. تضمین
پایداری Rust یعنی مثال‌های این کتاب که compile می‌شوند، در نسخه‌های جدیدتر هم
compile خواهند شد. البته ممکن است خروجی کمی فرق کند، چون Rust متن خطاها و
هشدارها را بهتر می‌کند. بنابراین، هر نسخهٔ stable جدیدتری که با این روش نصب
کنید، باید برای دنبال کردن کتاب مناسب باشد.

> ### شیوهٔ نمایش دستورهای command line { #command-line-notation }
>
> در این فصل و بخش‌های دیگر کتاب، دستورهایی را می‌بینید که باید در terminal اجرا
> کنید. خط‌هایی که باید وارد کنید با `$` شروع می‌شوند. لازم نیست خودِ `$` را تایپ
> کنید. این علامتِ prompt است و آغاز دستور را نشان می‌دهد. خط‌هایی که با `$` شروع
> نمی‌شوند معمولاً خروجی دستور قبلی‌اند. برای مثال‌های مخصوص PowerShell، به‌جای
> `$` از `>` استفاده می‌کنیم.

### نصب `rustup` در Linux یا macOS { #installing-rustup-on-linux-or-macos }

اگر از Linux یا macOS استفاده می‌کنید، یک terminal باز کنید و دستور زیر را وارد
کنید.

```console
$ curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

این دستور یک script دانلود می‌کند و نصب ابزار `rustup` را شروع می‌کند. سپس
`rustup` آخرین نسخهٔ stable از Rust را نصب می‌کند. ممکن است از شما رمز عبور
بخواهد. اگر نصب موفق باشد، این پیام را می‌بینید.

```text
Rust is installed now. Great!
```

به یک _linker_ هم نیاز دارید. Rust با این برنامه خروجی‌های compile را به هم وصل
می‌کند تا یک فایل بسازد. احتمالاً همین حالا یک linker روی سیستم دارید. اگر خطایی
دربارهٔ linker دیدید، یک compiler زبان C نصب کنید که معمولاً linker هم همراهش
می‌آید. بعضی packageهای رایج Rust هم به کد C وابسته‌اند و برای همین به compiler
زبان C نیاز دارند.

در macOS می‌توانید با دستور زیر یک compiler زبان C نصب کنید.

```console
$ xcode-select --install
```

در Linux معمولاً باید طبق مستندات توزیع خود، GCC یا Clang را نصب کنید. برای
مثال، اگر از Ubuntu استفاده می‌کنید، می‌توانید `build-essential` را نصب کنید.

### نصب `rustup` در Windows { #installing-rustup-on-windows }

در Windows به [https://www.rust-lang.org/tools/install][install]<!-- ignore -->
بروید و مراحل نصب Rust را دنبال کنید. در یکی از مراحل از شما خواسته می‌شود
Visual Studio را نصب کنید. Visual Studio یک linker و native libraryهای لازم برای
compile کردن برنامه‌ها را در اختیارتان می‌گذارد. اگر برای این مرحله به راهنمایی
بیشتری نیاز دارید، به
[https://rust-lang.github.io/rustup/installation/windows-msvc.html][msvc]<!--
ignore --> مراجعه کنید.

در ادامهٔ کتاب از دستورهایی استفاده می‌کنیم که هم در _cmd.exe_ و هم در
PowerShell کار می‌کنند. هر جا روش اجرا فرق کند، توضیح می‌دهیم کدام دستور را اجرا
کنید.

### رفع مشکل نصب { #troubleshooting }

برای اطمینان از نصب درست Rust، یک shell باز کنید و دستور زیر را وارد کنید.

```console
$ rustc --version
```

باید شمارهٔ نسخه، commit hash و تاریخ commit آخرین نسخهٔ stable منتشرشده را با
این قالب ببینید.

```text
rustc x.y.z (abcabcabc yyyy-mm-dd)
```

اگر این اطلاعات را می‌بینید، Rust با موفقیت نصب شده است! اگر آن‌ها را نمی‌بینید،
با یکی از دستورهای زیر بررسی کنید که مسیر Rust در متغیر سیستمی `PATH` باشد.

در Windows CMD این دستور را اجرا کنید.

```console
> echo %PATH%
```

در PowerShell این دستور را اجرا کنید.

```powershell
> echo $env:Path
```

در Linux و macOS این دستور را اجرا کنید.

```console
$ echo $PATH
```

اگر تنظیمات درست است و Rust همچنان کار نمی‌کند، چند راه برای کمک گرفتن وجود
دارد. در [صفحهٔ جامعهٔ Rust][community] می‌توانید ببینید چطور با دیگر
Rustaceanها ارتباط بگیرید. Rustacean لقب بامزه‌ای است که به خودمان می‌دهیم.

### به‌روزرسانی و حذف Rust { #updating-and-uninstalling }

وقتی Rust را با `rustup` نصب کرده باشید، به‌روزرسانی به نسخهٔ تازه ساده است.
برای به‌روزرسانی، دستور زیر را در shell اجرا کنید.

```console
$ rustup update
```

برای حذف Rust و `rustup`، دستور زیر را در shell اجرا کنید.

```console
$ rustup self uninstall
```

<!-- Old headings. Do not remove or links may break. -->
<a id="local-documentation"></a>

### خواندن مستندات روی سیستم { #reading-the-local-documentation }

با نصب Rust، یک نسخه از مستندات هم روی سیستم‌تان قرار می‌گیرد تا بتوانید آن را
آفلاین بخوانید. دستور `rustup doc` را اجرا کنید تا مستندات در مرورگرتان باز شود.

هر وقت به یک type یا function از standard library برخوردید و خواستید بدانید چه
کاری انجام می‌دهد یا چطور باید از آن استفاده کنید، به مستندات application
programming interface (API) سر بزنید.

<!-- Old headings. Do not remove or links may break. -->
<a id="text-editors-and-integrated-development-environments"></a>

### استفاده از text editor و IDE { #using-text-editors-and-ides }

برای نوشتن کد Rust در این کتاب می‌توانید ابزار دلخواهتان را انتخاب کنید. تقریباً
هر text editor برای این کار کافی است. با این حال، بسیاری از text editorها و
محیط‌های توسعهٔ یکپارچه (IDEها) امکانات داخلی برای کار با Rust دارند. فهرست
نسبتاً به‌روزی از این ابزارها را در [صفحهٔ ابزارها][tools] در وب‌سایت Rust پیدا
می‌کنید.

### کار آفلاین با این کتاب { #working-offline-with-this-book }

در چند مثال از packageهایی استفاده می‌کنیم که جزو standard library نیستند. برای
اجرای این مثال‌ها، یا به اینترنت نیاز دارید یا باید dependencyها را از قبل
دانلود کرده باشید. برای دانلود آن‌ها، دستورهای زیر را اجرا کنید. جلوتر توضیح
می‌دهیم که `cargo` چیست و هر کدام از این دستورها چه کاری انجام می‌دهد.

```console
$ cargo new get-dependencies
$ cd get-dependencies
$ cargo add rand@0.8.5 trpl@0.2.0
```

با این کار، packageهای دانلودشده در cache ذخیره می‌شوند و لازم نیست بعداً دوباره
آن‌ها را دانلود کنید. بعد از اجرای این دستورها، می‌توانید پوشهٔ
`get-dependencies` را حذف کنید. در ادامهٔ کتاب می‌توانید flag `--offline` را به
هر دستور `cargo` اضافه کنید تا Cargo از نسخه‌های موجود در cache استفاده کند و
سراغ اینترنت نرود.

{{#quiz ../quizzes/ch01-01-installation.toml}}

[otherinstall]: https://forge.rust-lang.org/infra/other-installation-methods.html
[install]: https://www.rust-lang.org/tools/install
[msvc]: https://rust-lang.github.io/rustup/installation/windows-msvc.html
[community]: https://www.rust-lang.org/community
[tools]: https://www.rust-lang.org/tools
