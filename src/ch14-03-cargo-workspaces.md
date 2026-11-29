## workspace در Cargo { #cargo-workspaces }

در فصل ۱۲ یک package ساختیم که شامل یک crate اجرایی و یک crate کتابخانه‌ای
بود. با رشد پروژه ممکن است متوجه شوید که crate کتابخانه‌ای بزرگ‌تر و
بزرگ‌تر می‌شود و می‌خواهید package خود را به چند crate کتابخانه‌ای کوچک‌تر
تقسیم کنید. Cargo قابلیتی به نام _Workspace_ ارائه می‌دهد
که به مدیریت چند package مرتبط با یکدیگر کمک می‌کند؛ packageهایی که هم‌زمان
توسعه داده می‌شوند.

### ساختن یک workspace { #creating-a-workspace }

یک _Workspace_ مجموعه‌ای از packageهاست که فایل `Cargo.lock` و پوشهٔ
خروجی مشترکی دارند. بیایید با استفاده از workspace یک پروژه بسازیم.
برای اینکه بتوانیم روی ساختار workspace تمرکز کنیم، از کدی ساده و
ابتدایی استفاده خواهیم کرد. روش‌های مختلفی برای سازمان‌دهی یک workspace
وجود دارد؛ ما یکی از ساختارهای رایج را نشان می‌دهیم.

workspace ما شامل سه package خواهد بود: یک برنامهٔ اجرایی و دو کتابخانه. برنامهٔ
اجرایی، که قابلیت اصلی را فراهم می‌کند، به آن دو کتابخانه وابسته است.
یکی از کتابخانه‌ها functionی به نام `add_one` و دیگری functionی به نام
`add_two` ارائه می‌کند. هر سه package عضو این workspace خواهند بود.
ابتدا یک پوشهٔ جدید برای workspace می‌سازیم:

```console
$ mkdir add
$ cd add
```

سپس در پوشهٔ _add_ فایلی به نام _Cargo.toml_ ایجاد می‌کنیم تا کل
workspace را پیکربندی کند. این فایل بخش `[package]` نخواهد داشت؛
در عوض با بخش `[workspace]` شروع می‌شود که به ما اجازه می‌دهد اعضای
workspace را به آن اضافه کنیم. همچنین با قرار دادن مقدار `"3"` برای
گزینهٔ `resolver`، از جدیدترین الگوریتم حل وابستگی Cargo استفاده
می‌کنیم:

<span class="filename">نام فایل: Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-01-workspace/add/Cargo.toml}}
```

در مرحلهٔ بعد، با اجرای `cargo new` درون پوشهٔ _add_، crate اجرایی
`adder` را ایجاد می‌کنیم:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-01-adder-crate/add
remove `members = ["adder"]` from Cargo.toml
rm -rf adder
cargo new adder
copy output below
-->

```console
$ cargo new adder
     Created binary (application) `adder` package
      Adding `adder` as member of workspace at `file:///projects/add`
```

اجرای `cargo new` درون یک workspace، package تازه‌ساخته‌شده را به‌طور
خودکار به فهرست کلید `members` در بخش `[workspace]` فایل
_Cargo.toml_ اضافه می‌کند؛ چیزی شبیه به این:

```toml
{{#include ../listings/ch14-more-about-cargo/output-only-01-adder-crate/add/Cargo.toml}}
```

در این مرحله می‌توانیم با اجرای `cargo build`، کل workspace را
compile کنیم. فایل‌ها و پوشه‌های موجود در مسیر _add_ باید ساختاری
شبیه به این داشته باشند:

```text
├── Cargo.lock
├── Cargo.toml
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

workspace فقط یک پوشهٔ `target` در سطح ریشه دارد و فایل‌های compile‌شده
در همان‌جا قرار می‌گیرند؛ package `adder` پوشهٔ `target` جداگانه‌ای
ندارد. حتی اگر دستور `cargo build` را از داخل پوشهٔ _adder_ اجرا کنیم،
خروجی compile همچنان در مسیر _add/target_ قرار می‌گیرد، نه در
_add/adder/target_.

Cargo پوشهٔ `target` را در workspace به این شکل سازمان‌دهی می‌کند،
چون packageهای عضو یک workspace ممکن است به یکدیگر وابسته باشند. اگر هر package
پوشهٔ `target` جداگانه‌ای داشت، برای قرار دادن خروجی‌ها در پوشهٔ
مخصوص خودش مجبور بود packageهای دیگر workspace را دوباره compile کند.
با به‌اشتراک‌گذاشتن یک پوشهٔ `target`، از compile‌های غیرضروری جلوگیری
می‌شود.

### ساختن دومین package در workspace { #creating-the-second-package-in-the-workspace }

حالا بیایید عضو دیگری به workspace اضافه کنیم و نام آن را `add_one`
بگذاریم. یک crate کتابخانه‌ای جدید با همین نام ایجاد کنید:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-02-add-one/add
remove `"add_one"` from `members` list in Cargo.toml
rm -rf add_one
cargo new add_one --lib
copy output below
-->

```console
$ cargo new add_one --lib
     Created library `add_one` package
      Adding `add_one` as member of workspace at `file:///projects/add`
```

اکنون فایل _Cargo.toml_ در ریشه، مسیر _add_one_ را نیز در فهرست
`members` خواهد داشت:

<span class="filename">نام فایل: Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/Cargo.toml}}
```

در این مرحله پوشهٔ _add_ باید شامل فایل‌ها و پوشه‌هایی با ساختار زیر
باشد:

```text
├── Cargo.lock
├── Cargo.toml
├── add_one
│   ├── Cargo.toml
│   └── src
│       └── lib.rs
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

در فایل _add_one/src/lib.rs_ functionی به نام `add_one` اضافه می‌کنیم:

<span class="filename">نام فایل: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/add_one/src/lib.rs}}
```

حالا می‌توانیم کاری کنیم که package `adder`، که برنامهٔ اجرایی ما را
در خود دارد، به package `add_one` که کتابخانهٔ ماست وابسته شود. ابتدا
باید یک Path dependency به `add_one` در فایل
_adder/Cargo.toml_ اضافه کنیم:

<span class="filename">نام فایل: adder/Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/adder/Cargo.toml:6:7}}
```

Cargo فرض نمی‌کند که packageهای عضو یک workspace لزوماً به یکدیگر
وابسته‌اند؛ بنابراین باید رابطهٔ وابستگی میان آن‌ها را به‌صراحت مشخص
کنیم.

در مرحلهٔ بعد، از function `add_one` (متعلق به crate کتابخانه‌ای
`add_one`) در crate مربوط به `adder` استفاده می‌کنیم. فایل
_adder/src/main.rs_ را باز کنید و function `main` را طوری تغییر دهید
که function `add_one` را فراخوانی کند؛ همان‌طور که در Listing 14-7
می‌بینید.

<Listing number="14-7" file-name="adder/src/main.rs" caption="استفاده از crate کتابخانه‌ای add_one در crate مربوط به adder">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-07/add/adder/src/main.rs}}
```

</Listing>

حالا با اجرای دستور `cargo build` در پوشهٔ ریشهٔ _add_، کل workspace
را compile می‌کنیم!

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-07/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.22s
```

برای اجرای crate باینری از پوشهٔ _add_، می‌توانیم با استفاده از argument
`-p` و نام package به Cargo بگوییم کدام package از workspace را اجرا کند:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-07/add
cargo run -p adder
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo run -p adder
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/adder`
Hello, world! 10 plus one is 11!
```

این دستور کد موجود در _adder/src/main.rs_ را اجرا می‌کند؛ کدی که به
crate کتابخانه‌ای `add_one` وابسته است.

<!-- Old headings. Do not remove or links may break. -->

<a id="depending-on-an-external-package-in-a-workspace"></a>

### افزودن یک وابستگی خارجی به workspace { #depending-on-an-external-package }

توجه کنید که workspace فقط یک فایل `Cargo.lock` در پوشهٔ ریشه دارد،
نه یک فایل `Cargo.lock` در پوشهٔ هر package. بنابراین اطلاعات مربوط به
dependency resolution برای کل workspace در یک فایل نگهداری می‌شود.
اگر محدودیت‌های نسخهٔ یک وابستگی با هم سازگار باشند، Cargo می‌تواند
یک نسخهٔ مشترک از آن را برای packageهای مختلف انتخاب کند.

اگر crate مربوط به `rand` را به فایل‌های _adder/Cargo.toml_ و
_add_one/Cargo.toml_ اضافه کنیم و محدودیت‌های نسخهٔ درخواستی سازگار
باشند، Cargo یک نسخهٔ مشترک از `rand` را برای هر دو package انتخاب
می‌کند و اطلاعات آن را در همان فایل `Cargo.lock` ثبت می‌کند. یکسان بودن نسخهٔ وابستگی‌ها در تمام packageهای workspace
باعث می‌شود آن‌ها همواره با یکدیگر سازگار باشند.

بیایید crate مربوط به `rand` را به بخش `[dependencies]` در فایل
_add_one/Cargo.toml_ اضافه کنیم تا بتوانیم در crate `add_one` از
آن استفاده کنیم:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch02-00-guessing-game-tutorial.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
-->

<span class="filename">نام فایل: add_one/Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-03-workspace-with-external-dependency/add/add_one/Cargo.toml:6:7}}
```

اکنون می‌توانیم عبارت `use rand;` را به فایل
_add_one/src/lib.rs_ اضافه کنیم. با اجرای `cargo build` در پوشهٔ
_add_، کل workspace ساخته می‌شود و crate مربوط به `rand` نیز دریافت
و compile خواهد شد. چون هنوز از `rand`ای که وارد محدوده کرده‌ایم
استفاده‌ای نمی‌کنیم، یک هشدار دریافت خواهیم کرد:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-03-workspace-with-external-dependency/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
    Updating crates.io index
  Downloaded rand v0.8.5
   --snip--
   Compiling rand v0.8.5
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
warning: unused import: `rand`
 --> add_one/src/lib.rs:1:5
  |
1 | use rand;
  |     ^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: `add_one` (lib) generated 1 warning (run `cargo fix --lib -p add_one` to apply 1 suggestion)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.95s
```

اکنون فایل `Cargo.lock` در ریشه، اطلاعات وابستگی `add_one` به
`rand` را در خود دارد. با این حال، با اینکه در بخشی از workspace
از `rand` استفاده شده است، نمی‌توانیم در packageهای دیگر workspace
از آن استفاده کنیم، مگر اینکه `rand` را به فایل _Cargo.toml_ همان
packageها نیز اضافه کنیم.

برای مثال، اگر عبارت `use rand;` را به فایل _adder/src/main.rs_
در package `adder` اضافه کنیم، با خطا روبه‌رو می‌شویم:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-03-use-rand/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
  --snip--
   Compiling adder v0.1.0 (file:///projects/add/adder)
error[E0432]: unresolved import `rand`
 --> adder/src/main.rs:2:5
  |
2 | use rand;
  |     ^^^^ no external crate `rand`
```

برای رفع این خطا، فایل _Cargo.toml_ مربوط به package `adder` را ویرایش
کنید و مشخص کنید که `rand` یکی از وابستگی‌های آن package نیز هست.
با ساخت package `adder`، وابستگی `rand` به فهرست وابستگی‌های این package
در فایل `Cargo.lock` اضافه می‌شود؛ اما نسخهٔ دیگری از `rand`
دانلود نخواهد شد.

Cargo سازگاری را فقط در چارچوب قواعد [Semantic Versioning] می‌سنجد.
فرض کنید یک crate در workspace به نسخهٔ `0.8.0` از `rand` وابسته است و
crate دیگری به نسخهٔ `0.8.1` نیاز دارد. طبق قواعد semver، نسخهٔ ۰٫۸٫۱
با نسخهٔ ۰٫۸٫۰ سازگار است. پس هر دو می‌توانند از ۰٫۸٫۱ یا نسخهٔ patch
جدیدتری مثل ۰٫۸٫۲ استفاده کنند. ولی اگر یکی نسخهٔ ۰٫۷٫۰ و دیگری نسخهٔ
۰٫۸٫۰ را بخواهد، این دو با هم سازگار نیستند و Cargo برای هر crate
نسخهٔ جداگانه‌ای از `rand` به کار می‌برد.

Cargo تضمین می‌کند که تمام crateهایی که در packageهای workspace قرار دارند و از
`rand` استفاده می‌کنند، تا زمانی که نسخه‌های سازگاری از آن را
درخواست کرده باشند، از همان نسخه استفاده کنند. این کار هم در فضای
دیسک صرفه‌جویی می‌کند و هم سازگاری packageهای workspace با یکدیگر را
حفظ می‌کند.

اگر packageهای موجود در workspace نسخه‌های ناسازگاری از یک وابستگی
مشترک درخواست کنند، Cargo می‌تواند هر دو نسخه را انتخاب کند؛ با این
حال تلاش می‌کند تعداد نسخه‌های متفاوت را تا حد امکان کم نگه دارد.

### اضافه کردن آزمون به workspace { #adding-a-test-to-a-workspace }

برای بهبود بیشتر، بیایید آزمونی برای function `add_one::add_one` درون
crate مربوط به `add_one` بنویسیم:

<span class="filename">نام فایل: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add/add_one/src/lib.rs}}
```

حالا دستور `cargo test` را در پوشهٔ ریشهٔ _add_ اجرا کنید. اجرای
`cargo test` در workspaceای با این ساختار، آزمون‌های تمام packageهای
عضو workspace را اجرا می‌کند:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add
cargo test
copy output below; the output updating script doesn't handle subdirectories in
paths properly
-->

```console
$ cargo test
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.20s
     Running unittests src/lib.rs (target/debug/deps/add_one-93c49ee75dc46543)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running unittests src/main.rs (target/debug/deps/adder-3a47283c568d2b6a)

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

بخش اول خروجی نشان می‌دهد آزمون `it_works` در crate مربوط به
`add_one` با موفقیت اجرا شده است. بخش بعدی نشان می‌دهد که در crate
`adder` هیچ آزمونی پیدا نشده و بخش پایانی نیز نشان می‌دهد که هیچ
آزمون مستندسازی‌ای (Documentation test) در crate `add_one` وجود
نداشته است.

همچنین می‌توانیم از پوشهٔ ریشه، آزمون‌های یک package مشخص در workspace
را اجرا کنیم. برای این کار از پرچم `-p` استفاده می‌کنیم و نام package
موردنظر را به آن می‌دهیم:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add
cargo test -p add_one
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo test -p add_one
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running unittests src/lib.rs (target/debug/deps/add_one-93c49ee75dc46543)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

این خروجی نشان می‌دهد که دستور `cargo test` فقط آزمون‌های crate
`add_one` را اجرا کرده و آزمون‌های crate `adder` را اجرا نکرده است.

اگر packageهای عضو workspace را در
[crates.io](https://crates.io/)<!-- ignore --> منتشر کنید، هر crate
باید جداگانه منتشر شود. درست مانند `cargo test`، برای انتشار یک crate
مشخص از workspace نیز می‌توانیم از پرچم `-p` استفاده کنیم و نام
package موردنظر را مشخص کنیم.

برای تمرین بیشتر، یک package دیگر به نام `add_two` به همین روش و با
الگو گرفتن از crate `add_one` به workspace اضافه کنید!

با بزرگ‌تر شدن پروژه، استفاده از workspace را در نظر بگیرید. workspace
به شما اجازه می‌دهد پروژه را به بخش‌های کوچک‌تر و قابل‌فهم‌تری تقسیم
کنید، به‌جای اینکه همه‌چیز در یک تودهٔ بزرگ از کد قرار بگیرد. علاوه بر
این، اگر crateها اغلب هم‌زمان تغییر می‌کنند، نگهداری آن‌ها در یک
workspace هماهنگی میانشان را آسان‌تر می‌کند.

{{#quiz ../quizzes/ch14-03-cargo-workspaces.toml}}

[Semantic Versioning]: https://semver.org/
