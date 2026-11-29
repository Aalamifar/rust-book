<!-- Old headings. Do not remove or links may break. -->

<a id="defining-modules-to-control-scope-and-privacy"></a>

## کنترل scope و privacy با module { #control-scope-and-privacy-with-modules }

در این بخش module و چند بخش دیگر از module system را می‌بینیم: _path_ که با آن از یک item نام می‌بریم، keyword به نام `use` که یک path را وارد scope می‌کند، و keyword به نام `pub` که یک item را public می‌کند. بعد سراغ keyword به نام `as`، packageهای خارجی و عملگر glob می‌رویم.

### راهنمای سریع module { #modules-cheat-sheet }

قبل از پرداختن به جزئیات module و path، این راهنمای سریع نشان می‌دهد compiler چطور با module، path و keywordهای `use` و `pub` کار می‌کند و بیشتر برنامه‌نویس‌ها چطور کدشان را می‌چینند. در طول فصل، برای هر قاعده مثال می‌بینیم. هر وقت لازم شد روش کار moduleها را مرور کنید، می‌توانید به همین بخش برگردید.

- **شروع از crate root**: هنگام compile، compiler اول در فایل crate root دنبال کد می‌گردد. این فایل معمولاً برای library crate همان _src/lib.rs_ و برای binary crate همان _src/main.rs_ است.
- **تعریف module**: در فایل crate root می‌توانید module جدیدی تعریف کنید. مثلاً اگر با `mod garden;` یک module به نام «garden» بسازید، compiler در این جاها دنبال کدش می‌گردد:
  - همان‌جا در فایل، داخل آکولادهایی که جای semicolon بعد از `mod garden` را می‌گیرند
  - در فایل _src/garden.rs_
  - در فایل _src/garden/mod.rs_
- **تعریف submodule**: در فایلی به‌جز crate root می‌توانید submodule تعریف کنید. برای نمونه، می‌توانید `mod vegetables;` را در _src/garden.rs_ بنویسید. compiler در پوشهٔ هم‌نام module والد، در این جاها دنبال کد submodule می‌گردد:
  - همان‌جا در فایل، داخل آکولادهایی که جای semicolon بعد از `mod vegetables` را می‌گیرند
  - در فایل _src/garden/vegetables.rs_
  - در فایل _src/garden/vegetables/mod.rs_
- **Path دسترسی به کد moduleها**: وقتی یک module بخشی از crate شد، اگر قواعد privacy اجازه بدهند، می‌توانید از هر جای همان crate با path به کد آن مراجعه کنید. مثلاً type به نام `Asparagus` در module مربوط به سبزیجات باغچه در path به نام `crate::garden::vegetables::Asparagus` قرار دارد.
- **تفاوت private و public**: کد داخل module به‌صورت پیش‌فرض از دید moduleهای والد private است. برای public کردن module، آن را با `pub mod` به‌جای `mod` تعریف کنید. برای public کردن itemهای درون یک module عمومی هم باید پیش از تعریف هر item، `pub` بیاورید.
- **keyword به نام `use`**: در یک scope می‌توانید با `use` برای itemها راه کوتاه بسازید تا لازم نباشد pathهای بلند را تکرار کنید. در هر scope که به `crate::garden::vegetables::Asparagus` دسترسی دارید، با `use crate::garden::vegetables::Asparagus;` نام کوتاه می‌سازید. از آنجا به بعد، برای استفاده از آن type در همان scope کافی است `Asparagus` بنویسید.

اینجا یک binary crate به نام `backyard` می‌سازیم تا این قاعده‌ها را در عمل ببینیم. پوشهٔ crate هم _backyard_ نام دارد و شامل این فایل‌ها و پوشه‌هاست:

```text
backyard
├── Cargo.lock
├── Cargo.toml
└── src
    ├── garden
    │   └── vegetables.rs
    ├── garden.rs
    └── main.rs
```

فایل crate root این نمونه، _src/main.rs_ است و این محتوا را دارد:

<Listing file-name="src/main.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/main.rs}}
```

</Listing>

خط `pub mod garden;` به compiler می‌گوید کدی را که در _src/garden.rs_ پیدا می‌کند، وارد برنامه کند. محتوای فایل این است:

<Listing file-name="src/garden.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden.rs}}
```

</Listing>

اینجا `pub mod vegetables;` یعنی کد _src/garden/vegetables.rs_ هم وارد برنامه شود. کد آن این است:

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden/vegetables.rs}}
```

حالا جزئیات این قواعد را با مثال‌های بیشتر می‌بینیم.

### گروه‌بندی کدهای مرتبط با module { #grouping-related-code-in-modules }

با _module_ کد را داخل crate طوری مرتب می‌کنیم که خواندن و استفادهٔ دوباره از آن آسان‌تر شود. module به ما اجازه می‌دهد _privacy_ هر item را هم کنترل کنیم، چون کد داخل module به‌صورت پیش‌فرض private است. itemهای private جزئیات داخلی پیاده‌سازی‌اند و کد بیرونی به آن‌ها دسترسی ندارد. می‌توانیم module و itemهای درون آن را public کنیم تا کدهای دیگر بتوانند از آن‌ها استفاده کنند و به آن‌ها وابسته شوند.

فرض کنید می‌خواهیم یک library crate برای کارهای یک رستوران بنویسیم. function signatureها را می‌نویسیم و بدنهٔ هر function را خالی می‌گذاریم تا روی سازمان‌دهی کد تمرکز کنیم.

در رستوران به بخشی که مشتری‌ها آنجا هستند _front of house_ می‌گویند. میزبان‌ها مشتری‌ها را سر میز می‌برند، کارکنان سفارش می‌گیرند و پول را دریافت می‌کنند و متصدی‌های بار نوشیدنی درست می‌کنند. آشپزخانه، ظرف‌شویی و کارهای اداری مدیرها در _back of house_ انجام می‌شوند.

برای چیدن crate به همین شکل، functionهایش را در moduleهای تودرتو می‌گذاریم. با اجرای `cargo new restaurant --lib` یک library به نام `restaurant` بسازید. بعد کد Listing 7-1 را در _src/lib.rs_ بگذارید تا moduleها و چند function signature تعریف شوند. این کد مربوط به بخش front of house است.

<Listing number="7-1" file-name="src/lib.rs" caption="module به نام `front_of_house` که چند module دیگر با functionهای مختلف در خود دارد">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-01/src/lib.rs}}
```

</Listing>

برای تعریف module، اول keyword به نام `mod` و بعد نام module را می‌نویسیم، که اینجا `front_of_house` است. بدنهٔ module داخل آکولاد قرار می‌گیرد. در یک module می‌توانیم moduleهای دیگری هم بگذاریم، مثل `hosting` و `serving` در این نمونه. moduleها می‌توانند تعریف itemهای دیگری مثل struct، enum، constant و trait و، مثل Listing 7-1، function را هم در خود داشته باشند.

با module می‌توانیم تعریف‌های مرتبط را کنار هم بگذاریم و با نامی روشن مشخص کنیم چرا به هم مربوط‌اند. کسی که با کد کار می‌کند به‌جای خواندن همهٔ تعریف‌ها، می‌تواند بین این گروه‌ها حرکت کند و راحت‌تر به تعریف مورد نیازش برسد. اگر کسی بخواهد قابلیت جدیدی اضافه کند، می‌داند کد مربوط به آن را کجا بگذارد تا برنامه مرتب بماند.

گفتیم _src/main.rs_ و _src/lib.rs_ را _crate root_ می‌نامیم. محتوای هرکدام از این فایل‌ها یک module به نام `crate` می‌سازد که در ریشهٔ ساختار moduleهای crate قرار دارد. به این ساختار _module tree_ می‌گوییم.

Listing 7-2، module tree مربوط به ساختار Listing 7-1 را نشان می‌دهد.

<Listing number="7-2" caption="module tree کد Listing 7-1">

```text
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

</Listing>

این درخت نشان می‌دهد کدام module داخل module دیگری قرار دارد. مثلاً `hosting` داخل `front_of_house` است. بعضی moduleها _sibling_ هستند، یعنی در یک module مشترک تعریف شده‌اند. مثلاً `hosting` و `serving` هر دو در `front_of_house` تعریف شده‌اند. اگر module A داخل module B باشد، می‌گوییم A فرزند (_child_) و B والد (_parent_) آن است. کل module tree زیر module ضمنی `crate` ریشه دارد.

این درخت احتمالاً شما را یاد درخت پوشه‌ها در filesystem می‌اندازد. این شباهت به فهمش کمک می‌کند. همان‌طور که پوشه‌ها فایل‌ها را مرتب می‌کنند، moduleها هم کد را مرتب می‌کنند. همان‌طور که برای پیدا کردن فایل به path نیاز داریم، برای پیدا کردن module هم باید راهی داشته باشیم.

{{#quiz ../quizzes/ch07-02-modules.toml}}
