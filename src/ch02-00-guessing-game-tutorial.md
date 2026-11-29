# ساخت بازی حدس عدد { #programming-a-guessing-game }

بیایید Rust را با ساختن یک برنامه شروع کنیم! در این فصل چند مفهوم رایج Rust را در عمل می‌بینید. با `let`، `match`، methodها، associated functionها، crateهای خارجی و چند مفهوم دیگر آشنا می‌شوید. در فصل‌های بعدی با جزئیات بیشتری سراغشان می‌رویم. اینجا قرار است اصول اولیه را تمرین کنید.

یک تمرین کلاسیک برای شروع برنامه‌نویسی می‌سازیم: بازی حدس عدد. برنامه یک integer تصادفی از ۱ تا ۱۰۰ می‌سازد و از بازیکن می‌خواهد عددی را حدس بزند. بعد می‌گوید حدس کوچک‌تر یا بزرگ‌تر از عدد مخفی است. اگر حدس درست باشد، بازی پیام تبریک چاپ می‌کند و تمام می‌شود.

> **نکته** در نسخهٔ اصلی، این فصل quiz ندارد. هدف این است که با نوشتن یک برنامه، دستتان با Rust راه بیفتد.

## راه‌اندازی یک پروژهٔ تازه { #setting-up-a-new-project }

به پوشهٔ _projects_ که در فصل ۱ ساختید بروید و با Cargo یک پروژهٔ تازه بسازید.

```console
$ cargo new guessing_game
$ cd guessing_game
```

دستور اول، `cargo new`، نام پروژه (`guessing_game`) را به‌عنوان اولین argument می‌گیرد. دستور دوم شما را به پوشهٔ پروژهٔ تازه می‌برد.

فایل _Cargo.toml_ را که Cargo ساخته است باز کنید.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial
rm -rf no-listing-01-cargo-new
cargo new no-listing-01-cargo-new --name guessing_game
cd no-listing-01-cargo-new
cargo run > output.txt 2>&1
cd ../../..
-->

<span class="filename">نام فایل: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/Cargo.toml}}
```

همان‌طور که در فصل ۱ دیدید، `cargo new` یک برنامهٔ «Hello, world!» برایتان می‌سازد. محتوای فایل _src/main.rs_ را ببینید.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/src/main.rs}}
```

حالا با `cargo run` برنامهٔ «Hello, world!» را در یک مرحله compile و اجرا می‌کنیم.

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/output.txt}}
```

دستور `run` وقتی به کار می‌آید که بخواهید تغییرهای کوچک را سریع امتحان کنید. در این بازی هم هر تغییر را آزمایش می‌کنیم و بعد به قدم بعدی می‌رویم.

فایل _src/main.rs_ را دوباره باز کنید. همهٔ کد این فصل را در همین فایل می‌نویسیم.

## پردازش حدس بازیکن { #processing-a-guess }

بخش اول برنامه از کاربر ورودی می‌گیرد، آن را پردازش می‌کند و می‌سنجد که به شکل مورد انتظار باشد. فعلاً فقط کاری می‌کنیم که بازیکن بتواند حدسش را وارد کند. کد Listing 2-1 را در _src/main.rs_ بنویسید.

<Listing number="2-1" file-name="src/main.rs" caption="کدی که حدس را از کاربر می‌گیرد و چاپ می‌کند">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:all}}
```

</Listing>

در این کد چند نکته هست. بیایید خط‌به‌خط جلو برویم. برای گرفتن ورودی از کاربر و چاپ آن، باید library ورودی و خروجی `io` را وارد scope کنیم. این library از standard library می‌آید که با `std` شناخته می‌شود.

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:io}}
```

scope محدوده‌ای از کد است که در آن یک نام در دسترس است. Rust به‌طور پیش‌فرض تعدادی از نام‌های standard library را در scope هر برنامه در دسترس می‌گذارد. به این مجموعه _prelude_ می‌گوییم. فهرست کاملش را در [مستندات standard library][prelude] می‌بینید.

اگر type موردنیازتان در prelude نباشد، باید آن را با یک statement از نوع `use` وارد scope کنید. library به نام `std::io` چند قابلیت به برنامه می‌دهد، از جمله گرفتن ورودی از کاربر.

در فصل ۱ دیدید که function به نام `main` نقطهٔ شروع برنامه است.

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:main}}
```

با `fn` یک function جدید تعریف می‌کنیم. پرانتزهای `()` نشان می‌دهند که function هیچ parameterی ندارد. آکولاد `{` هم بدنهٔ function را شروع می‌کند.

در فصل ۱ دیدید که `println!` یک macro است و یک string را روی صفحه چاپ می‌کند.

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print}}
```

این کد اول نام بازی را چاپ می‌کند و بعد از کاربر می‌خواهد حدسش را وارد کند.

### ذخیرهٔ مقدارها در variable { #storing-values-with-variables }

حالا یک _variable_ برای ذخیرهٔ ورودی کاربر می‌سازیم.

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:string}}
```

در همین یک خط چند اتفاق می‌افتد. با statement به نام `let` یک variable می‌سازیم. این هم یک مثال دیگر.

```rust,ignore
let apples = 5;
```

این خط نام `apples` را به مقدار `5` وصل می‌کند. به این کار bind کردن می‌گوییم. در Rust، variable به‌طور پیش‌فرض immutable است. یعنی وقتی مقدارش را تعیین کردید، نمی‌توانید آن را عوض کنید. این موضوع را در بخش [«variableها و mutability»][variables-and-mutability]<!-- ignore --> از فصل ۳ توضیح می‌دهیم. اگر بخواهید مقدار variable را بعداً تغییر بدهید، قبل از نامش `mut` می‌گذارید. به چنین variableی mutable می‌گوییم.

```rust,ignore
let apples = 5; // immutable
let mut bananas = 5; // mutable
```

> **نکته** علامت `//` یک comment را شروع می‌کند که تا آخر خط ادامه دارد. Rust محتوای comment را نادیده می‌گیرد. در [فصل ۳][comments]<!-- ignore --> بیشتر دربارهٔ commentها می‌خوانید.

برگردیم سراغ بازی. با `let mut guess` می‌گوییم قرار است مقدار `guess` را بتوانیم بعداً تغییر دهیم. علامت مساوی (`=`) به Rust می‌گوید می‌خواهیم مقداری را به آن bind کنیم. سمت راست علامت مساوی، مقداری است که به `guess` می‌دهیم. این مقدار از فراخوانی `String::new` به دست می‌آید و یک instance تازه از `String` است. [`String`][string]<!-- ignore --> یک string type در standard library است که می‌تواند بزرگ‌تر شود و متن را با UTF-8 نگه می‌دارد.

علامت `::` در `::new` نشان می‌دهد `new` یک associated function برای type به نام `String` است. _associated function_ روی یک type پیاده‌سازی می‌شود. اینجا `new` یک string خالی می‌سازد. روی خیلی از typeها functionی به نام `new` می‌بینید. این نام برای ساختن یک مقدار تازه رایج است.

پس `let mut guess = String::new();`، مقدار `guess` را با یک `String` خالی شروع می‌کند و اجازه می‌دهد بعداً محتوایش را تغییر دهیم.

### گرفتن ورودی از کاربر { #receiving-user-input }

در خط اول برنامه با `use std::io;` امکانات ورودی و خروجی standard library را آوردیم. حالا function به نام `stdin` را از module به نام `io` فراخوانی می‌کنیم تا ورودی کاربر را بگیریم.

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:read}}
```

اگر اول برنامه `io` را با `use std::io;` وارد نکرده بودیم، باز هم می‌توانستیم آن را با `std::io::stdin` فراخوانی کنیم. function به نام `stdin` یک instance از [`std::io::Stdin`][iostdin]<!-- ignore --> برمی‌گرداند. این type یک handle برای standard input در terminal است.

در خط `.read_line(&mut guess)`، روی handle مربوط به standard input، method به نام [`read_line`][read_line]<!-- ignore --> را فراخوانی می‌کنیم. با argument به شکل `&mut guess` مشخص می‌کنیم ورودی کاربر در کدام string ذخیره شود. کار `read_line` این است که هرچه کاربر در standard input می‌نویسد به انتهای string اضافه کند، بدون اینکه محتوای قبلی پاک شود. چون method قرار است محتوای string را تغییر دهد، این argument باید mutable باشد.

علامت `&` نشان می‌دهد این argument یک _reference_ است. reference به بخش‌های مختلف کد اجازه می‌دهد به یک داده دسترسی داشته باشند، بی‌آنکه آن داده چند بار در حافظه کپی شود. یکی از مزیت‌های Rust این است که استفاده از referenceها را امن و ساده می‌کند. برای تکمیل این برنامه فقط باید بدانید referenceها مثل variableها پیش‌فرض immutable هستند. پس برای ساختن reference از نوع mutable، `&mut guess` می‌نویسیم. `&guess` در اینجا اجازهٔ تغییر نمی‌دهد. فصل ۴ این موضوع را باز می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="handling-potential-failure-with-the-result-type"></a>

### رسیدگی به خطای احتمالی با Result { #handling-potential-failure-with-result }

هنوز همان خط کد را بررسی می‌کنیم. هرچند به سومین خط متن رسیده‌ایم، این سه خط از نظر منطق برنامه یک خط‌اند. بخش بعدی این method است.

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:expect}}
```

می‌شد همین کد را این‌طور نوشت.

```rust,ignore
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

خواندن یک خط بلند سخت است. وقتی method را با syntax به شکل `.method_name()` فراخوانی می‌کنید، شکستن خط و اضافه کردن فاصله خواندنش را راحت‌تر می‌کند. حالا ببینیم این خط چه می‌کند.

گفتیم `read_line` ورودی کاربر را به string می‌افزاید. این method یک مقدار `Result` هم برمی‌گرداند. [`Result`][result]<!-- ignore --> یک [enumeration][enums]<!-- ignore --> یا به‌اختصار _enum_ است. یک enum چند حالت ممکن دارد. به هر حالت _variant_ می‌گوییم.

در [فصل ۶][enums]<!-- ignore --> enumها را دقیق‌تر می‌بینید. typeهایی مثل `Result` اطلاعات لازم برای رسیدگی به خطا را نگه می‌دارند.

variantهای `Result` عبارت‌اند از `Ok` و `Err`. variant به نام `Ok` یعنی عملیات موفق بوده و مقدار به‌دست‌آمده را در خود دارد. variant به نام `Err` یعنی عملیات موفق نبوده و اطلاعات مربوط به خطا را در خود دارد.

مقدارهای `Result` هم مثل typeهای دیگر method دارند. یکی از آن‌ها [method به نام `expect`][expect]<!-- ignore --> است. اگر `Result` از نوع `Err` باشد، `expect` برنامه را متوقف می‌کند و پیامی را که به آن داده‌اید نشان می‌دهد. اگر `read_line` مقدار `Err` برگرداند، احتمالاً خطا از سیستم‌عامل آمده است. اگر `Result` از نوع `Ok` باشد، `expect` فقط مقدار داخل `Ok` را به ما می‌دهد. اینجا آن مقدار تعداد byteهای ورودی کاربر است.

اگر `expect` را فراخوانی نکنید، برنامه compile می‌شود، ولی این warning را می‌بینید.

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-02-without-expect/output.txt}}
```

Rust هشدار می‌دهد که مقدار `Result` برگشتی از `read_line` را به کار نبرده‌اید. یعنی برنامه به یک خطای احتمالی رسیدگی نکرده است.

راه درست رفع warning، نوشتن کد برای رسیدگی به خطاست. فعلاً همین که برنامه در صورت خطا متوقف شود کافی است، پس از `expect` استفاده می‌کنیم. در [فصل ۹][recover]<!-- ignore --> با روش‌های ادامه دادن بعد از خطا آشنا می‌شوید.

### چاپ مقدارها با placeholderهای println! { #printing-values-with-println-placeholders }

به‌جز آکولاد پایانی، یک خط دیگر برای بررسی مانده است.

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print_guess}}
```

این خط string حاوی ورودی کاربر را چاپ می‌کند. آکولادهای `{}` یک placeholder هستند. می‌توانید آن‌ها را مثل دو چنگک کوچک در نظر بگیرید که جا را برای یک مقدار نگه می‌دارند. برای چاپ مقدار یک variable، نامش را داخل آکولادها بگذارید. برای چاپ نتیجهٔ یک expression، در format string آکولاد خالی بگذارید و بعد از format string، expressionها را به‌ترتیب و جداشده با ویرگول بنویسید. برای چاپ یک variable و نتیجهٔ یک expression در یک فراخوانی `println!`، این‌طور عمل کنید.

```rust
let x = 5;
let y = 10;

println!("x = {x} and y + 2 = {}", y + 2);
```

این کد `x = 5 and y + 2 = 12` را چاپ می‌کند.

### آزمایش بخش اول { #testing-the-first-part }

با `cargo run` بخش اول بازی حدس عدد را امتحان کنید.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-01/
cargo clean
cargo run
input 6 -->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 6.44s
     Running `target/debug/guessing_game`
Guess the number!
Please input your guess.
6
You guessed: 6
```

بخش اول بازی آماده است. برنامه از صفحه‌کلید ورودی می‌گیرد و آن را چاپ می‌کند.

## ساخت عدد مخفی { #generating-a-secret-number }

حالا باید عددی بسازیم که کاربر آن را حدس بزند. برای اینکه بازی در هر بار اجرا جذاب باشد، عدد را تصادفی انتخاب می‌کنیم. بازهٔ ۱ تا ۱۰۰ بازی را بیش از حد سخت نمی‌کند. standard library زبان Rust فعلاً ابزاری برای ساخت عدد تصادفی ندارد، اما تیم Rust برای این کار [crate به نام `rand`][randcrate] را ارائه کرده است.

<!-- Old headings. Do not remove or links may break. -->
<a id="using-a-crate-to-get-more-functionality"></a>

### اضافه کردن قابلیت با یک crate { #increasing-functionality-with-a-crate }

crate مجموعه‌ای از source fileهای Rust است. پروژهٔ ما یک binary crate است که می‌توان آن را اجرا کرد. crate به نام `rand` یک library crate است. کد آن برای استفاده در برنامه‌های دیگر نوشته شده و به‌تنهایی اجرا نمی‌شود.

مدیریت crateهای خارجی یکی از کارهایی است که Cargo خوب انجام می‌دهد. قبل از نوشتن کدی که از `rand` استفاده کند، باید در فایل _Cargo.toml_ این crate را به‌عنوان dependency اضافه کنیم. فایل را باز کنید و خط زیر را زیر سرآیند `[dependencies]` که Cargo ساخته است اضافه کنید. `rand` و شمارهٔ نسخه را دقیقاً به همین شکل بنویسید تا مثال‌های این فصل درست کار کنند.

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

<span class="filename">نام فایل: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:8:}}
```

در _Cargo.toml_ هر خط بعد از یک سرآیند، تا شروع بخش بعدی، به همان بخش تعلق دارد. در `[dependencies]` به Cargo می‌گویید پروژه به کدام crateهای خارجی و کدام نسخه‌هایشان نیاز دارد. اینجا برای `rand` از مشخص‌کنندهٔ نسخهٔ `0.8.5` استفاده می‌کنیم. Cargo از [Semantic Versioning][semver]<!-- ignore --> یا _SemVer_ پیروی می‌کند. SemVer استانداردی برای شماره‌گذاری نسخه‌هاست. `0.8.5` در اینجا شکل کوتاه `^0.8.5` است و هر نسخه‌ای از 0.8.5 تا قبل از 0.9.0 را می‌پذیرد.

Cargo فرض می‌کند API عمومی این نسخه‌ها با نسخهٔ 0.8.5 سازگار است. به این ترتیب آخرین patch release سازگار با کد این فصل را می‌گیرید. سازگاری API نسخهٔ 0.9.0 یا بالاتر با مثال‌های بعدی تضمین نمی‌شود.

حالا بدون تغییر کد، پروژه را مثل Listing 2-2 build کنید.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
rm Cargo.lock
cargo clean
cargo build -->

<Listing number="2-2" caption="خروجی اجرای `cargo build` بعد از اضافه کردن `rand` به‌عنوان dependency">

```console
$ cargo build
  Updating crates.io index
   Locking 15 packages to latest Rust 1.85.0 compatible versions
    Adding rand v0.8.5 (available: v0.9.0)
 Compiling proc-macro2 v1.0.93
 Compiling unicode-ident v1.0.17
 Compiling libc v0.2.170
 Compiling cfg-if v1.0.0
 Compiling byteorder v1.5.0
 Compiling getrandom v0.2.15
 Compiling rand_core v0.6.4
 Compiling quote v1.0.38
 Compiling syn v2.0.98
 Compiling zerocopy-derive v0.7.35
 Compiling zerocopy v0.7.35
 Compiling ppv-lite86 v0.2.20
 Compiling rand_chacha v0.3.1
 Compiling rand v0.8.5
 Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
  Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.48s
```

</Listing>

ممکن است شمارهٔ نسخه‌ها متفاوت باشد، ولی به کمک SemVer همچنان با کد سازگارند. بسته به سیستم‌عامل ممکن است خط‌هایی که می‌بینید یا ترتیبشان هم فرق کند.

وقتی یک dependency خارجی اضافه می‌کنیم، Cargo نسخه‌های تازهٔ چیزهایی را که آن dependency لازم دارد از _registry_ می‌گیرد. این registry کپی‌ای از داده‌های [Crates.io][cratesio] است. اعضای جامعهٔ Rust پروژه‌های open source خود را در Crates.io قرار می‌دهند تا دیگران از آن‌ها استفاده کنند.

بعد از به‌روزرسانی registry، ابزار Cargo بخش `[dependencies]` را می‌خواند و crateهایی را که هنوز دانلود نشده‌اند می‌گیرد. ما فقط `rand` را در فهرست گذاشتیم، اما Cargo crateهای موردنیاز خود `rand` را هم می‌گیرد. بعد Rust ابتدا آن crateها و بعد پروژه را با dependencyهای آماده compile می‌کند.

اگر بدون هیچ تغییری بلافاصله دوباره `cargo build` بزنید، فقط خط `Finished` را می‌بینید. Cargo می‌داند dependencyها را قبلاً دانلود و compile کرده و در _Cargo.toml_ هم چیزی عوض نشده است. کد خودتان هم تغییر نکرده، پس Cargo آن را دوباره compile نمی‌کند و کار تمام می‌شود.

اگر _src/main.rs_ را باز کنید، تغییر کوچکی بدهید، فایل را ذخیره کنید و دوباره build بگیرید، فقط دو خط خروجی می‌بینید.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
touch src/main.rs
cargo build -->

```console
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
```

این دو خط نشان می‌دهند Cargo فقط build را با تغییر کوچک _src/main.rs_ به‌روز کرده است. چون dependencyها تغییری نکرده‌اند، می‌تواند از نتیجهٔ دانلود و compile قبلی استفاده کند.

<!-- Old headings. Do not remove or links may break. -->
<a id="ensuring-reproducible-builds-with-the-cargo-lock-file"></a>

#### ساخت build قابل تکرار { #ensuring-reproducible-builds }

Cargo سازوکاری دارد که کمک می‌کند شما یا هر کس دیگری با build همین کد، دوباره همان artifact را بسازید. Cargo تا وقتی از آن نخواهید، نسخه‌های dependencyها را عوض نمی‌کند. فرض کنید هفتهٔ بعد نسخهٔ 0.8.6 از `rand` می‌آید و یک bug مهم را رفع می‌کند، اما regressionی دارد که کد شما را از کار می‌اندازد. برای همین Rust اولین بار که `cargo build` را اجرا می‌کنید فایل _Cargo.lock_ را می‌سازد. حالا این فایل در پوشهٔ _guessing_game_ است.

در اولین build، ابزار Cargo نسخه‌هایی را که با شرط‌ها سازگارند پیدا می‌کند و در _Cargo.lock_ می‌نویسد. دفعهٔ بعد به‌جای انتخاب دوباره، نسخه‌های همان فایل را به کار می‌برد. به این ترتیب build به‌طور خودکار قابل تکرار است. در این مثال، پروژه تا زمانی که خودتان آن را به‌روز کنید روی نسخهٔ 0.8.5 می‌ماند. چون _Cargo.lock_ برای تکرار build مهم است، معمولاً آن را همراه کد پروژه در version control نگه می‌دارند.

#### به‌روزرسانی crate به نسخهٔ جدید { #updating-a-crate-to-get-a-new-version }

وقتی بخواهید crate را به‌روز کنید، می‌توانید از دستور `update` در Cargo استفاده کنید. Cargo نسخه‌های ثبت‌شده در _Cargo.lock_ را کنار می‌گذارد، آخرین نسخه‌های سازگار با شرط‌های _Cargo.toml_ را پیدا می‌کند و در _Cargo.lock_ می‌نویسد. با شرط فعلی، نسخهٔ جدید باید بالاتر از 0.8.5 و پایین‌تر از 0.9.0 باشد. اگر دو نسخهٔ 0.8.6 و 0.999.0 از `rand` منتشر شوند، اجرای `cargo update` این خروجی را خواهد داشت.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
cargo update
assuming there is a new 0.8.x version of rand; otherwise use another update
as a guide to creating the hypothetical output shown here -->

```console
$ cargo update
    Updating crates.io index
     Locking 1 package to latest Rust 1.85.0 compatible version
    Updating rand v0.8.5 -> v0.8.6 (available: v0.999.0)
```

Cargo نسخهٔ 0.999.0 را کنار می‌گذارد و در _Cargo.lock_ می‌نویسد که حالا از نسخهٔ 0.8.6 برای `rand` استفاده می‌کنید. اگر بخواهید نسخهٔ 0.999.0 یا نسخه‌ای از سری 0.999._x_ را استفاده کنید، باید _Cargo.toml_ را به شکل زیر تغییر دهید. برای ادامهٔ این تمرین این تغییر را انجام ندهید، چون مثال‌ها برای `rand` نسخهٔ 0.8 نوشته شده‌اند.

```toml
[dependencies]
rand = "0.999.0"
```

دفعهٔ بعد که `cargo build` را بزنید، Cargo اطلاعات registry را به‌روز می‌کند و نیاز پروژه به `rand` را بر اساس مشخص‌کنندهٔ جدید می‌سنجد.

دربارهٔ [Cargo][doccargo]<!-- ignore --> و [ابزارهای پیرامونش][doccratesio]<!-- ignore --> در فصل ۱۴ بیشتر می‌خوانید. فعلاً همین را به خاطر بسپارید که Cargo استفادهٔ دوباره از libraryها را آسان می‌کند. برنامه‌نویس‌های Rust می‌توانند پروژه‌های کوچک‌تر را با کنار هم گذاشتن چند package بسازند.

### ساخت یک عدد تصادفی { #generating-a-random-number }

حالا با `rand` عددی می‌سازیم که بازیکن حدس بزند. فایل _src/main.rs_ را مثل Listing 2-3 به‌روز کنید.

<Listing number="2-3" file-name="src/main.rs" caption="اضافه کردن کد برای ساخت عدد تصادفی">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:all}}
```

</Listing>

اول خط `use rand::Rng;` را اضافه می‌کنیم. trait به نام `Rng` methodهایی را تعریف می‌کند که مولدهای عدد تصادفی پیاده‌سازی می‌کنند. برای استفاده از این methodها، trait باید در scope باشد. در فصل ۱۰ traitها را دقیق‌تر می‌بینیم.

بعد در وسط برنامه دو خط اضافه می‌کنیم. در خط اول، function به نام `rand::thread_rng` مولدی را به ما می‌دهد که مخصوص thread فعلی است و seed آن را سیستم‌عامل تعیین می‌کند. بعد method به نام `gen_range` را روی همین مولد فراخوانی می‌کنیم. این method در trait به نام `Rng` تعریف شده که با statement به شکل `use rand::Rng;` وارد scope کردیم. `gen_range` یک range expression می‌گیرد و عددی تصادفی در آن بازه می‌سازد. شکلی که اینجا به کار می‌بریم، یعنی `start..=end`، هر دو سر بازه را شامل می‌شود. پس برای گرفتن عددی از ۱ تا ۱۰۰، `1..=100` می‌نویسیم.

> **نکته** برای اینکه بدانید در هر crate کدام trait، method یا function را باید استفاده کنید، به مستندات همان crate سر بزنید. با دستور `cargo doc --open` می‌توانید مستندات تمام dependencyها را روی سیستم build کنید و در مرورگر باز کنید. برای دیدن امکانات دیگر `rand`، دستور `cargo doc --open` را بزنید و در فهرست سمت چپ روی `rand` کلیک کنید.

خط تازهٔ دوم عدد مخفی را چاپ می‌کند تا حین توسعه بتوانیم برنامه را امتحان کنیم. در نسخهٔ نهایی این خط را پاک می‌کنیم. اگر جواب از همان اول معلوم باشد، بازی جذابیتی ندارد!

برنامه را چند بار اجرا کنید.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-03/
cargo run
4
cargo run
5
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4

$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

باید عددهای مختلفی ببینید که همگی از ۱ تا ۱۰۰ هستند. عالی است!

## مقایسهٔ حدس با عدد مخفی { #comparing-the-guess-to-the-secret-number }

حالا که هم ورودی کاربر را داریم و هم عدد تصادفی را، می‌توانیم آن دو را مقایسه کنیم. Listing 2-4 این مرحله را نشان می‌دهد. فعلاً کد compile نمی‌شود. جلوتر دلیلش را می‌بینید.

<Listing number="2-4" file-name="src/main.rs" caption="رسیدگی به نتیجه‌های ممکنِ مقایسهٔ دو عدد">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-04/src/main.rs:here}}
```

</Listing>

ابتدا با statement دیگری از نوع `use`، یکی از typeهای standard library به نام `std::cmp::Ordering` را وارد scope می‌کنیم. `Ordering` یک enum دیگر است و سه variant به نام‌های `Less`، `Greater` و `Equal` دارد. با مقایسهٔ دو مقدار یکی از این سه نتیجه را می‌گیریم.

پایین برنامه پنج خط اضافه می‌کنیم که از `Ordering` استفاده می‌کنند. method به نام `cmp` دو مقدار قابل‌مقایسه را با هم می‌سنجد. یک reference به مقداری می‌گیرد که قرار است با آن مقایسه کند. اینجا `guess` را با `secret_number` می‌سنجد و یک variant از `Ordering` برمی‌گرداند. با یک expression از نوع [`match`][match]<!-- ignore --> تصمیم می‌گیریم که بعد از نتیجهٔ `cmp` برای `guess` و `secret_number` چه کنیم.

یک expression از نوع `match` از چند _arm_ تشکیل می‌شود. هر arm یک _pattern_ دارد و کدی که در صورت تطبیق مقدار با آن pattern اجرا می‌شود. Rust مقدار را می‌گیرد و pattern هر arm را به‌ترتیب امتحان می‌کند. patternها و `match` کمک می‌کنند حالت‌های مختلف برنامه را مشخص کنید و هیچ حالتی را جا نیندازید. در فصل‌های ۶ و ۱۹ دربارهٔ آن‌ها بیشتر می‌خوانید.

بیایید `match` را با یک مثال دنبال کنیم. فرض کنید حدس کاربر ۵۰ است و این بار عدد مخفی ۳۸ شده است.

برای مقایسهٔ ۵۰ با ۳۸، method به نام `cmp` مقدار `Ordering::Greater` را می‌دهد. `match` با همین مقدار شروع می‌کند و pattern هر arm را بررسی می‌کند. اول `Ordering::Less` را می‌بیند. `Ordering::Greater` با `Ordering::Less` جور نیست، پس کد آن arm اجرا نمی‌شود. pattern بعدی `Ordering::Greater` است و با `Ordering::Greater` جور درمی‌آید. کد همین arm روی صفحه `Too big!` را چاپ می‌کند. `match` بعد از اولین تطبیق تمام می‌شود و این بار به arm آخر نمی‌رسد.

با این حال، کد Listing 2-4 هنوز compile نمی‌شود. امتحان کنید.

<!--
The error numbers in this output should be that of the code **WITHOUT** the
anchor or snip comments
-->

```console
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-04/output.txt}}
```

نکتهٔ اصلی خطا _mismatched types_ است. Rust یک type system ایستا و قوی دارد و در عین حال از type inference پشتیبانی می‌کند. وقتی `let mut guess = String::new()` را نوشتیم، Rust خودش فهمید `guess` باید `String` باشد. اما `secret_number` از یک type عددی است. عددهای ۱ تا ۱۰۰ را می‌توان در چند type نگه داشت، از جمله `i32` برای عدد ۳۲ بیتی، `u32` برای عدد ۳۲ بیتی unsigned و `i64` برای عدد ۶۴ بیتی. پیش‌فرض Rust برای integer، نوع `i32` است. اگر جای دیگری type را مشخص نکنیم، `secret_number` هم `i32` می‌شود. دلیل خطا این است که Rust نمی‌تواند یک string را مستقیماً با یک عدد مقایسه کند.

می‌خواهیم `String` ورودی را به یک type عددی تبدیل کنیم تا بتوانیم آن را با عدد مخفی مقایسه کنیم. برای این کار، این خط را به بدنهٔ `main` اضافه می‌کنیم.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/src/main.rs:here}}
```

خط تازه این است.

```rust,ignore
let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

یک variable به نام `guess` می‌سازیم. مگر قبلاً variableی به همین نام نداشتیم؟ چرا. Rust اجازه می‌دهد با تعریف دوبارهٔ `guess`، تعریف قبلی را shadow کنیم. _Shadowing_ به ما اجازه می‌دهد همان نام `guess` را به کار ببریم و لازم نباشد دو نام مثل `guess_str` و `guess` بسازیم. در [فصل ۳][shadowing]<!-- ignore --> بیشتر می‌خوانید. فعلاً بدانید این قابلیت را معمولاً هنگام تبدیل مقدار از یک type به type دیگر به کار می‌برند.

variable تازه را به نتیجهٔ `guess.trim().parse()` bind می‌کنیم. `guess` در این expression همان variable قبلی است که ورودی را به‌صورت string نگه می‌داشت. method به نام `trim` روی `String` فاصله‌ها و whitespace ابتدا و انتهای متن را حذف می‌کند. این کار را قبل از تبدیل متن به `u32` انجام می‌دهیم، چون آن type فقط یک عدد نگه می‌دارد. کاربر برای فرستادن حدس به `read_line` باید <kbd>enter</kbd> بزند و این کار یک newline به string اضافه می‌کند. مثلاً اگر <kbd>5</kbd> بزند و بعد <kbd>enter</kbd> را فشار دهد، `guess` شکل `5\n` دارد. `\n` نمایندهٔ newline است. در Windows، زدن <kbd>enter</kbd> یک carriage return و یک newline، یعنی `\r\n`، اضافه می‌کند. `trim`، مقدار `\n` یا `\r\n` را برمی‌دارد و فقط `5` می‌ماند.

با [method به نام `parse` روی string][parse]<!-- ignore --> یک string را به type دیگری تبدیل می‌کنیم. اینجا می‌خواهیم از string به عدد برسیم. با `let guess: u32` به Rust می‌گوییم دقیقاً چه type عددی لازم داریم. دونقطه (`:`) بعد از `guess` شروع type annotation است. Rust چند type عددی داخلی دارد. `u32` یک integer از نوع unsigned و ۳۲ بیتی است و برای عدد مثبت کوچک انتخاب مناسبی است. در [فصل ۳][integers]<!-- ignore --> typeهای عددی دیگر را می‌بینید.

از آنجا که `guess` را به‌صورت `u32` مشخص کرده‌ایم و آن را با `secret_number` مقایسه می‌کنیم، Rust نتیجه می‌گیرد `secret_number` هم باید `u32` باشد. به این ترتیب دو مقدار هم‌نوع را مقایسه می‌کنیم.

`parse` فقط می‌تواند متنی را به عدد تبدیل کند که نمایش عدد معتبری باشد. مثلاً `A👍%` را نمی‌توان عدد کرد. چون ممکن است تبدیل موفق نشود، `parse` هم مانند `read_line` یک `Result` برمی‌گرداند. همان‌طور که در [«رسیدگی به خطای احتمالی با `Result`»](#handling-potential-failure-with-result)<!-- ignore --> دیدید، دوباره از `expect` استفاده می‌کنیم. اگر `parse` نتواند از متن عدد بسازد، variant به نام `Err` از `Result` می‌دهد و `expect` بازی را با پیام ما متوقف می‌کند. اگر تبدیل موفق باشد، `parse` variant به نام `Ok` از `Result` را می‌دهد و `expect` عدد داخل `Ok` را برمی‌گرداند.

حالا برنامه را اجرا کنید.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/
touch src/main.rs
cargo run
  76
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.26s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
  76
You guessed: 76
Too big!
```

خوب است! با وجود فاصله‌های قبل از ورودی، برنامه فهمید حدس کاربر ۷۶ بوده است. چند بار با ورودی‌های مختلف امتحان کنید. یک بار جواب درست، یک بار عدد بزرگ‌تر و یک بار عدد کوچک‌تر وارد کنید.

بخش زیادی از بازی کار می‌کند، ولی کاربر فقط یک بار می‌تواند حدس بزند. با یک loop این را تغییر می‌دهیم.

## چند بار حدس زدن با loop { #allowing-multiple-guesses-with-looping }

keyword به نام `loop` یک loop بی‌پایان می‌سازد. آن را اضافه می‌کنیم تا کاربر چند بار فرصت حدس زدن داشته باشد.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-04-looping/src/main.rs:here}}
```

همه‌چیز را از جایی که از کاربر حدس می‌خواهیم به بعد، داخل loop گذاشته‌ایم. ابتدای هر خط داخل loop چهار فاصلهٔ دیگر بگذارید و برنامه را اجرا کنید. حالا برنامه پشت‌سرهم حدس می‌خواهد. مشکل اینجاست که ظاهراً کاربر راهی برای خروج از بازی ندارد!

کاربر همیشه می‌تواند برنامه را با <kbd>ctrl</kbd>-<kbd>C</kbd> قطع کند. یک راه دیگر هم از بحث `parse` در [«مقایسهٔ حدس با عدد مخفی»](#comparing-the-guess-to-the-secret-number)<!-- ignore --> یاد گرفتیم. اگر بازیکن چیزی غیر از عدد وارد کند، برنامه متوقف می‌شود. فعلاً می‌توانیم از همین رفتار برای خروج استفاده کنیم.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-04-looping/
touch src/main.rs
cargo run
(too small guess)
(too big guess)
(correct guess)
quit
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.23s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 59
Please input your guess.
45
You guessed: 45
Too small!
Please input your guess.
60
You guessed: 60
Too big!
Please input your guess.
59
You guessed: 59
You win!
Please input your guess.
quit

thread 'main' panicked at src/main.rs:28:47:
Please type a number!: ParseIntError { kind: InvalidDigit }
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

با وارد کردن `quit` بازی تمام می‌شود، اما هر ورودی دیگری که عدد نباشد همین اثر را دارد. این رفتار ایدئال نیست. می‌خواهیم با حدس درست هم بازی تمام شود.

### خروج از بازی بعد از حدس درست { #quitting-after-a-correct-guess }

با یک statement از نوع `break` کاری می‌کنیم که بازی بعد از برنده شدن کاربر تمام شود.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-05-quitting/src/main.rs:here}}
```

وقتی خط `break` را بعد از `You win!` می‌گذاریم، با حدس درست از loop خارج می‌شویم. چون loop آخرین بخش `main` است، خروج از loop به معنی پایان برنامه هم هست.

### رسیدگی به ورودی نامعتبر { #handling-invalid-input }

بهتر است ورودی غیرعددی بازی را متوقف نکند. می‌توانیم این ورودی را نادیده بگیریم و حدس دیگری بخواهیم. خط تبدیل `guess` از `String` به `u32` را مثل Listing 2-5 تغییر دهید.

<Listing number="2-5" file-name="src/main.rs" caption="نادیده گرفتن ورودی غیرعددی و گرفتن حدس تازه، بدون توقف برنامه">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:here}}
```

</Listing>

فراخوانی `expect` را با یک expression از نوع `match` عوض می‌کنیم تا به‌جای توقف برنامه، به خطا رسیدگی کنیم. `parse` یک `Result` می‌دهد و `Result` یک enum با دو variant به نام `Ok` و `Err` است. همان‌طور که برای نتیجهٔ `Ordering` از method به نام `cmp` از `match` استفاده کردیم، اینجا هم همین کار را می‌کنیم.

اگر `parse` بتواند متن را به عدد تبدیل کند، یک `Ok` حاوی آن عدد می‌دهد. `Ok` با pattern مربوط به arm اول جور است و `match` فقط مقدار `num` را که `parse` در `Ok` گذاشته برمی‌گرداند. به این ترتیب عدد درست در variable تازهٔ `guess` قرار می‌گیرد.

اگر `parse` نتواند متن را عدد کند، یک `Err` همراه اطلاعات خطا می‌دهد. `Err` با pattern به شکل `Ok(num)` از arm اول `match` جور نیست، ولی با pattern به شکل `Err(_)` از arm دوم جور درمی‌آید. underscore یا `_` هر مقدار داخلی را می‌پذیرد. اینجا یعنی همهٔ مقدارهای `Err` را صرف‌نظر از اطلاعات داخلشان می‌گیریم. کد arm دوم، یعنی `continue`، اجرا می‌شود. برنامه به دور بعدی `loop` می‌رود و حدس تازه می‌خواهد. به این ترتیب همهٔ خطاهای `parse` را نادیده می‌گیریم.

حالا برنامه باید طبق انتظار کار کند. امتحانش کنید.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-05/
cargo run
(too small guess)
(too big guess)
foo
(correct guess)
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
10
You guessed: 10
Too small!
Please input your guess.
99
You guessed: 99
Too big!
Please input your guess.
foo
Please input your guess.
61
You guessed: 61
You win!
```

عالی است! فقط یک تغییر کوچک مانده. برنامه هنوز عدد مخفی را چاپ می‌کند. این کار برای آزمایش مفید بود، اما حالا جواب را لو می‌دهد. `println!` مربوط به عدد مخفی را حذف کنید. کد نهایی در Listing 2-6 آمده است.

<Listing number="2-6" file-name="src/main.rs" caption="کد کامل بازی حدس عدد">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-06/src/main.rs}}
```

</Listing>

بازی حدس عدد آماده است. تبریک!

## جمع‌بندی { #summary }

این پروژه فرصتی بود که `let`، `match`، functionها، crateهای خارجی و چند مفهوم دیگر Rust را در عمل ببینید. در چند فصل بعدی این موضوع‌ها را دقیق‌تر بررسی می‌کنیم. فصل ۳ نشان می‌دهد مفاهیمی مثل variable، data type و function که در بیشتر زبان‌ها وجود دارند در Rust چطور کار می‌کنند. فصل ۴ به ownership می‌پردازد که یکی از تفاوت‌های Rust با زبان‌های دیگر است. در فصل ۵ سراغ struct و syntax مربوط به method می‌رویم و در فصل ۶ enum را یاد می‌گیریم.

[prelude]: https://doc.rust-lang.org/std/prelude/index.html
[variables-and-mutability]: ch03-01-variables-and-mutability.html#variables-and-mutability
[comments]: ch03-04-comments.html
[string]: https://doc.rust-lang.org/std/string/struct.String.html
[iostdin]: https://doc.rust-lang.org/std/io/struct.Stdin.html
[read_line]: https://doc.rust-lang.org/std/io/struct.Stdin.html#method.read_line
[result]: https://doc.rust-lang.org/std/result/enum.Result.html
[enums]: ch06-00-enums.html
[expect]: https://doc.rust-lang.org/std/result/enum.Result.html#method.expect
[recover]: ch09-02-recoverable-errors-with-result.html
[randcrate]: https://crates.io/crates/rand
[semver]: http://semver.org
[cratesio]: https://crates.io/
[doccargo]: https://doc.rust-lang.org/cargo/
[doccratesio]: https://doc.rust-lang.org/cargo/reference/publishing.html
[match]: ch06-02-match.html
[shadowing]: ch03-01-variables-and-mutability.html#shadowing
[parse]: https://doc.rust-lang.org/std/primitive.str.html#method.parse
[integers]: ch03-02-data-types.html#integer-types
