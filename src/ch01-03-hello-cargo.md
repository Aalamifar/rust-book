## Hello, Cargo!

Cargo سیستم build و package manager زبان Rust است. بیشتر برنامه‌نویس‌های Rust
برای مدیریت پروژه‌هایشان از Cargo استفاده می‌کنند. Cargo کد را build می‌کند و
libraryهایی را هم که کد به آن‌ها نیاز دارد، دانلود و build می‌کند. به هر library
که کدتان به آن نیاز دارد، _dependency_ می‌گوییم.

برنامه‌های سادهٔ Rust، مثل برنامه‌ای که تا اینجا نوشتیم، هیچ dependency ندارند.
اگر پروژهٔ «Hello, world!» را با Cargo ساخته بودیم، فقط از بخشی از Cargo استفاده
می‌کردیم که کد را build می‌کند. وقتی برنامه‌های پیچیده‌تری می‌نویسید، به
dependencyهای بیشتری نیاز پیدا می‌کنید. اگر پروژه را از اول با Cargo بسازید،
اضافه کردن dependency خیلی راحت‌تر است.

چون تقریباً همهٔ پروژه‌های Rust از Cargo استفاده می‌کنند، در ادامهٔ کتاب فرض
می‌کنیم که شما هم از آن استفاده می‌کنید. اگر Rust را با یکی از روش‌های رسمی بخش
[«نصب»][installation]<!-- ignore --> نصب کرده‌اید، Cargo هم همراه آن نصب شده
است. اگر Rust را از راه دیگری نصب کرده‌اید، برای اینکه ببینید Cargo نصب شده است
یا نه، این دستور را در terminal وارد کنید:

```console
$ cargo --version
```

اگر شمارهٔ نسخه را می‌بینید، Cargo نصب شده است. اگر خطایی مثل
`command not found` می‌بینید، به مستندات روش نصب خودتان مراجعه کنید تا ببینید
چطور Cargo را جداگانه نصب کنید.

### ساخت پروژه با Cargo { #creating-a-project-with-cargo }

بیایید با Cargo یک پروژهٔ تازه بسازیم و ببینیم چه فرقی با پروژهٔ اولمان، «Hello,
world!»، دارد. به پوشهٔ _projects_ (یا هر جایی که برای نگه‌داری کدتان انتخاب
کرده‌اید) برگردید. بعد، دستورهای زیر را روی هر سیستم‌عاملی که دارید اجرا کنید:

```console
$ cargo new hello_cargo
$ cd hello_cargo
```

دستور اول یک پوشه و یک پروژهٔ تازه به نام _hello_cargo_ می‌سازد. ما اسم پروژه را
_hello_cargo_ گذاشتیم و Cargo فایل‌های آن را در پوشه‌ای به همین نام می‌سازد.

داخل پوشهٔ _hello_cargo_ بروید و فهرست فایل‌ها را ببینید. Cargo دو فایل و یک
پوشه ساخته است. فایل _Cargo.toml_ در پوشهٔ اصلی پروژه است و فایل _main.rs_ داخل
پوشهٔ _src_ قرار دارد.

Cargo یک Git repository تازه هم می‌سازد و فایل _.gitignore_ را در آن قرار
می‌دهد. اگر `cargo new` را داخل یک Git repository موجود اجرا کنید، فایل‌های Git
ساخته نمی‌شوند. برای تغییر این رفتار می‌توانید از `cargo new --vcs=git` استفاده
کنید.

> **نکته** Git یک version control system پرکاربرد است. با flag `--vcs` می‌توانید
> از `cargo new` بخواهید از یک version control system دیگر استفاده کند یا هیچ‌کدام
> را به کار نبرد. برای دیدن گزینه‌های موجود، `cargo new --help` را اجرا کنید.

فایل _Cargo.toml_ را در ویرایشگر دلخواهتان باز کنید. محتوای آن باید شبیه کد
Listing 1-2 باشد.

<Listing number="1-2" file-name="Cargo.toml" caption="محتوای فایل *Cargo.toml* که دستور `cargo new` می‌سازد">

```toml
[package]
name = "hello_cargo"
version = "0.1.0"
edition = "2024"

[dependencies]
```

</Listing>

این فایل با فرمت [_TOML_][toml]<!-- ignore --> (_Tom’s Obvious, Minimal
Language_) نوشته شده است. Cargo تنظیماتش را با همین فرمت می‌خواند.

خط اول، `[package]`، عنوان بخشی است که تنظیمات یک package را مشخص می‌کند. وقتی
اطلاعات بیشتری به فایل اضافه کنیم، بخش‌های دیگری هم به آن اضافه می‌شوند.

سه خط بعدی تنظیماتی را مشخص می‌کنند که Cargo برای compile کردن برنامه لازم دارد.
این تنظیمات شامل نام و نسخهٔ پروژه و edition زبان Rust هستند که پروژه از آن
استفاده می‌کند. در [پیوست E][appendix-e]<!-- ignore --> دربارهٔ کلید `edition`
صحبت می‌کنیم.

خط آخر، `[dependencies]`، شروع بخشی است که dependencyهای پروژه را در آن فهرست
می‌کنید. در Rust به واحدهای کد _crate_ می‌گوییم. این پروژه به crate دیگری نیاز
ندارد، اما در اولین پروژهٔ فصل ۲ به crate دیگری نیاز خواهیم داشت و آن موقع از
این بخش استفاده می‌کنیم.

حالا فایل _src/main.rs_ را باز کنید و محتوایش را ببینید.

<span class="filename">نام فایل: src/main.rs</span>

```rust
fn main() {
    println!("Hello, world!");
}
```

Cargo برایتان برنامهٔ «Hello, world!» را ساخته است، درست مثل برنامه‌ای که در
Listing 1-1 نوشتیم. تفاوت این دو پروژه تا اینجا این است که Cargo کد را در پوشهٔ
_src_ قرار داده و یک فایل تنظیمات _Cargo.toml_ هم در پوشهٔ اصلی پروژه داریم.

Cargo انتظار دارد فایل‌های کد در پوشهٔ _src_ باشند. پوشهٔ اصلی پروژه مخصوص
فایل‌های README، اطلاعات License، فایل‌های تنظیمات و چیزهای دیگری است که به خود
کد مربوط نمی‌شوند. Cargo کمک می‌کند پروژه را مرتب نگه دارید و هر فایل جای مشخصی
داشته باشد.

اگر پروژه‌ای را بدون Cargo شروع کرده‌اید، مثل کاری که برای «Hello, world!»
کردیم، می‌توانید آن را به یک پروژهٔ Cargo تبدیل کنید. کد پروژه را به پوشهٔ _src_
منتقل کنید و یک فایل _Cargo.toml_ مناسب بسازید. راه ساده‌ای برای این کار اجرای
دستور `cargo init` است که فایل _Cargo.toml_ را خودکار برایتان می‌سازد.

### روش build و اجرای پروژهٔ Cargo { #building-and-running-a-cargo-project }

حالا ببینیم build و اجرای برنامهٔ «Hello, world!» با Cargo چه فرقی دارد. در
پوشهٔ _hello_cargo_ دستور زیر را وارد کنید تا پروژه build شود:

```console
$ cargo build
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 2.85 secs
```

این دستور فایل executable را در مسیر _target/debug/hello_cargo_ (یا در Windows
در مسیر _target\debug\hello_cargo.exe_) می‌سازد. فایل در پوشه‌ای که الان در آن
هستید ساخته نمی‌شود. چون build پیش‌فرض از نوع debug است، Cargo فایل binary را در
پوشه‌ای به نام _debug_ می‌گذارد. برای اجرای فایل executable از این دستور استفاده
کنید:

```console
$ ./target/debug/hello_cargo # or .\target\debug\hello_cargo.exe on Windows
Hello, world!
```

اگر همه‌چیز درست پیش برود، `Hello, world!` در terminal چاپ می‌شود. با اولین
اجرای `cargo build`، Cargo یک فایل تازه به نام _Cargo.lock_ هم در پوشهٔ اصلی
پروژه می‌سازد. این فایل نسخهٔ دقیق هر dependency را ثبت می‌کند. چون این پروژه
هیچ dependency ندارد، محتوای فایل کوتاه است. Cargo خودش محتوای این فایل را
مدیریت می‌کند و نیازی نیست آن را دستی تغییر دهید.

تا اینجا پروژه را با `cargo build` ساختیم و با `./target/debug/hello_cargo` اجرا
کردیم. با `cargo run` می‌توانیم کد را compile کنیم و فایل executable حاصل را در
یک مرحله اجرا کنیم:

```console
$ cargo run
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

استفاده از `cargo run` راحت‌تر است، چون دیگر لازم نیست `cargo build` را جداگانه
اجرا کنید و بعد مسیر کامل فایل binary را وارد کنید. برای همین بیشتر
برنامه‌نویس‌ها از `cargo run` استفاده می‌کنند.

دقت کنید که این بار در خروجی خبری از compile شدن `hello_cargo` نبود. Cargo تشخیص
داد که فایل‌ها عوض نشده‌اند و همان فایل binary قبلی را اجرا کرد. اگر کد را تغییر
داده بودید، Cargo قبل از اجرای برنامه دوباره آن را build می‌کرد و این خروجی را
می‌دیدید:

```console
$ cargo run
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.33 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Cargo دستور دیگری هم به نام `cargo check` دارد. این دستور سریع بررسی می‌کند که
کد compile می‌شود یا نه، اما فایل executable نمی‌سازد:

```console
$ cargo check
   Checking hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.32 secs
```

چه موقع ساختن فایل executable لازم نیست؟ `cargo check` معمولاً خیلی سریع‌تر از
`cargo build` است، چون مرحلهٔ ساختن فایل executable را رد می‌کند. اگر در حین
نوشتن کد مرتب آن را بررسی می‌کنید، `cargo check` زودتر به شما می‌گوید که پروژه
همچنان compile می‌شود یا نه. برای همین خیلی از برنامه‌نویس‌های Rust هنگام نوشتن
برنامه هر چند وقت یک بار `cargo check` را اجرا می‌کنند. وقتی به فایل executable
نیاز دارند، `cargo build` را اجرا می‌کنند.

بیایید آنچه تا اینجا دربارهٔ Cargo یاد گرفتیم مرور کنیم.

- با `cargo new` می‌توانیم پروژه‌ای بسازیم.
- با `cargo build` می‌توانیم پروژه را build کنیم.
- با `cargo run` می‌توانیم پروژه را در یک مرحله build و اجرا کنیم.
- با `cargo check` می‌توانیم بدون ساختن فایل binary، کد را برای خطاها بررسی
  کنیم.
- Cargo خروجی build را در پوشهٔ _target/debug_ ذخیره می‌کند، نه در پوشه‌ای که کد
  در آن است.

مزیت دیگر Cargo این است که دستورهایش روی همهٔ سیستم‌عامل‌ها یکسان‌اند. برای همین
از اینجا به بعد دیگر برای Linux و macOS و Windows دستورهای جداگانه نمی‌آوریم.

### ساخت نسخهٔ release { #building-for-release }

وقتی پروژه برای release آماده شد، با `cargo build --release` می‌توانید آن را با
بهینه‌سازی compile کنید. این دستور فایل executable را در _target/release_
می‌سازد، نه در _target/debug_. این بهینه‌سازی‌ها باعث می‌شوند کد Rust سریع‌تر
اجرا شود، اما compile کردن برنامه بیشتر طول می‌کشد. برای همین دو profile داریم.
یکی برای زمان توسعه است که می‌خواهیم سریع و مرتب build بگیریم. دیگری برای ساخت
نسخهٔ نهایی است که به کاربر می‌دهیم. قرار نیست آن نسخه را مرتب build کنیم و
می‌خواهیم تا حد ممکن سریع اجرا شود. اگر سرعت اجرای کدتان را benchmark می‌کنید،
حتماً `cargo build --release` را اجرا کنید و برای benchmark از فایل executable
داخل _target/release_ استفاده کنید.

<!-- Old headings. Do not remove or links may break. -->
<a id="cargo-as-convention"></a>

### استفاده از قواعد Cargo { #leveraging-cargos-conventions }

برای پروژه‌های ساده، Cargo در مقایسه با اجرای مستقیم `rustc` امکانات چندان
بیشتری به کارتان نمی‌آورد. وقتی برنامه‌هایتان پیچیده‌تر شوند، ارزش Cargo روشن
می‌شود. وقتی برنامه چند فایل داشته باشد یا به یک dependency نیاز داشته باشد،
خیلی راحت‌تر است که هماهنگی build را به Cargo بسپارید.

پروژهٔ `hello_cargo` ساده است، اما همین حالا هم از بسیاری از ابزارهایی استفاده
می‌کند که در ادامهٔ کار با Rust به کارتان می‌آیند. برای کار روی یک پروژهٔ موجود،
می‌توانید با دستورهای زیر کد را با Git دریافت کنید، وارد پوشهٔ پروژه شوید و آن
را build کنید:

```console
$ git clone example.org/someproject
$ cd someproject
$ cargo build
```

برای آشنایی بیشتر با Cargo، [مستندات آن][cargo] را بخوانید.

{{#quiz ../quizzes/ch01-03-hello-cargo.toml}}

## جمع‌بندی { #summary }

یادگیری Rust را خوب شروع کرده‌اید. در این فصل یاد گرفتید چطور:

- آخرین نسخهٔ stable زبان Rust را با `rustup` نصب کنید.
- Rust را به نسخه‌ای جدیدتر به‌روزرسانی کنید.
- مستنداتی را که روی سیستم نصب شده‌اند باز کنید.
- برنامهٔ «Hello, world!» را بنویسید، آن را مستقیم با `rustc` compile کنید و بعد
  اجرا کنید.
- با قواعد Cargo یک پروژهٔ تازه بسازید و اجرا کنید.

حالا وقت خوبی است که برنامه‌ای کمی بزرگ‌تر بنویسید تا به خواندن و نوشتن کد Rust
عادت کنید. در فصل ۲ یک بازی حدس عدد می‌سازیم. اگر ترجیح می‌دهید اول با مفاهیم
رایج برنامه‌نویسی در Rust آشنا شوید، فصل ۳ را بخوانید و بعد به فصل ۲ برگردید.

[installation]: ch01-01-installation.html#installation
[toml]: https://toml.io
[appendix-e]: appendix-05-editions.html
[cargo]: https://doc.rust-lang.org/cargo/
