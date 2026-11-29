## گرفتن argument از command line { #accepting-command-line-arguments }

مثل همیشه با `cargo new` یک پروژهٔ تازه می‌سازیم. نامش را `minigrep` می‌گذاریم تا با ابزار `grep` که شاید از قبل روی سیستم داشته باشید اشتباه نشود:

```console
$ cargo new minigrep
     Created binary (application) `minigrep` project
$ cd minigrep
```

اول باید کاری کنیم `minigrep` دو argument را از command line بگیرد: path فایل و string مورد جست‌وجو. می‌خواهیم بعد از `cargo run` دو خط تیره بنویسیم تا معلوم باشد argument های بعدی به برنامهٔ ما می‌رسند. سپس string مورد جست‌وجو و path فایل را می‌دهیم:

```console
$ cargo run -- searchstring example-filename.txt
```

برنامه‌ای که `cargo new` ساخته هنوز argument ها را پردازش نمی‌کند. در [crates.io](https://crates.io/) کتابخانه‌هایی برای گرفتن argument از command line هست، اما برای یاد گرفتن این سازوکار، خودمان آن را می‌نویسیم.

### خواندن مقدار argument ها { #reading-the-argument-values }

برای اینکه `minigrep` مقدار argument های command line را بخواند، از function `std::env::args` در standard library استفاده می‌کنیم. این function یک iterator برمی‌گرداند که argument های رسیده به `minigrep` را یکی‌یکی در اختیارمان می‌گذارد. در [فصل ۱۳][ch13]<!-- ignore
--> iterator ها را کامل بررسی می‌کنیم. فعلاً کافی است دو نکته را بدانید. iterator دنباله‌ای از مقدارها تولید می‌کند و method `collect` همهٔ آن مقدارها را در یک collection مثل vector قرار می‌دهد.

کد نمونهٔ ۱۲-۱ به `minigrep` اجازه می‌دهد argument های command line را بخواند و مقدارهایشان را در یک vector جمع کند.

<Listing number="12-1" file-name="src/main.rs" caption="جمع کردن argument های command line در vector و چاپ آن‌ها">

```rust
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-01/src/main.rs}}
```

</Listing>

اول با `use`، module به نام `std::env` را وارد scope می‌کنیم تا function به نام `args` در دسترسمان باشد. دقت کنید که `std::env::args` دو سطح module دارد. همان‌طور که در [فصل ۷][ch7-idiomatic-use]<!-- ignore --> دیدیم، وقتی function در چند module تودرتوست، معمولاً module والد را وارد scope می‌کنیم. این‌طوری بقیهٔ function های `std::env` را هم راحت‌تر به کار می‌بریم. همچنین ابهام کمتر می‌شود. اگر `use std::env::args` بنویسیم و بعد فقط `args` را فراخوانی کنیم، ممکن است خواننده آن را با function ای که در module فعلی تعریف شده اشتباه بگیرد.

> ### function به نام `args` و Unicode نامعتبر { #the-args-function-and-invalid-unicode }
>
> اگر یکی از argument ها Unicode نامعتبر داشته باشد، `std::env::args` دچار panic می‌شود. اگر برنامه باید چنین ورودی‌ای را بپذیرد، از `std::env::args_os` استفاده کنید. iterator برگشتی آن به‌جای `String`، مقدارهای `OsString` می‌دهد. اینجا برای سادگی از `std::env::args` استفاده می‌کنیم، چون `OsString` بسته به platform فرق می‌کند و کار با آن از `String` پیچیده‌تر است.

در خط اول `main`، `env::args` را فراخوانی می‌کنیم و بلافاصله با `collect` همهٔ مقدارهای iterator را در یک vector می‌ریزیم. `collect` می‌تواند چند نوع collection بسازد، پس type متغیر `args` را صریح می‌نویسیم تا مشخص باشد vector از string می‌خواهیم. در Rust به‌ندرت به type annotation نیاز دارید، اما همراه `collect` زیاد پیش می‌آید؛ Rust به‌تنهایی نمی‌تواند تشخیص دهد کدام collection را می‌خواهید.

در پایان، vector را با macro مربوط به debug چاپ می‌کنیم. یک بار بدون argument و بعد با دو argument برنامه را اجرا کنید:

```console
{{#include ../listings/ch12-an-io-project/listing-12-01/output.txt}}
```

```console
{{#include ../listings/ch12-an-io-project/output-only-01-with-args/output.txt}}
```

دقت کنید اولین مقدار vector، `"target/debug/minigrep"`، یعنی نام binary برنامهٔ ماست. فهرست argument ها در C هم همین رفتار را دارد و به برنامه اجازه می‌دهد نامی را که با آن اجرا شده بداند. این نام به درد چاپ پیام‌ها یا تغییر رفتار بر اساس alias استفاده‌شده در command line می‌خورد. در این فصل آن را کنار می‌گذاریم و فقط دو argument مورد نیاز را ذخیره می‌کنیم.

### ذخیره کردن مقدار argument ها در variable { #saving-the-argument-values-in-variables }

حالا برنامه به مقدار argument های command line دسترسی دارد. باید دو مقدار مورد نیاز را در variable ذخیره کنیم تا در بقیهٔ برنامه بتوانیم از آن‌ها استفاده کنیم. نمونهٔ ۱۲-۲ همین کار را انجام می‌دهد.

<Listing number="12-2" file-name="src/main.rs" caption="ساخت variable برای argument جست‌وجو و path فایل">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-02/src/main.rs}}
```

</Listing>

همان‌طور که در خروجی دیدیم، نام برنامه در ابتدای vector، یعنی `args[0]`، قرار دارد. پس argument ها از index شمارهٔ ۱ شروع می‌شوند. اولین argument مربوط به `minigrep`، string مورد جست‌وجو است و reference آن را در variable به نام `query` می‌گذاریم. argument دوم path فایل است و reference آن را در `file_path` نگه می‌داریم.

فعلاً مقدار این variable ها را چاپ می‌کنیم تا ببینیم کد طبق انتظار کار می‌کند. برنامه را با دو argument به نام `test` و `sample.txt` دوباره اجرا کنید:

```console
{{#include ../listings/ch12-an-io-project/listing-12-02/output.txt}}
```

برنامه درست کار می‌کند و هر argument در variable مورد نظر ذخیره می‌شود. بعداً برای حالت‌هایی مثل وقتی کاربر هیچ argument ای نمی‌دهد، error handling اضافه می‌کنیم. اینجا فعلاً سراغ خواندن فایل می‌رویم.

[ch13]: ch13-00-functional-features.html
[ch7-idiomatic-use]: ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#creating-idiomatic-use-paths
