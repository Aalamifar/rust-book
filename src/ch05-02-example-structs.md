## یک برنامهٔ نمونه با struct { #an-example-program-using-structs }

برای اینکه ببینیم struct کجا به کار می‌آید، برنامه‌ای برای محاسبهٔ مساحت مستطیل می‌نویسیم. اول از variableهای جداگانه استفاده می‌کنیم و بعد برنامه را refactor می‌کنیم تا داده‌ها در struct قرار بگیرند.

با Cargo یک پروژهٔ binary به نام _rectangles_ بسازید. برنامه باید عرض و ارتفاع یک مستطیل را بر حسب pixel بگیرد و مساحتش را حساب کند. Listing 5-8 یک راه ساده برای انجام این کار در فایل _src/main.rs_ نشان می‌دهد.

<Listing number="5-8" file-name="src/main.rs" caption="محاسبهٔ مساحت مستطیل با variableهای جداگانه برای عرض و ارتفاع">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:all}}
```

</Listing>

حالا برنامه را با `cargo run` اجرا کنید.

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/output.txt}}
```

با دادن هر دو اندازه به function به نام `area`، مساحت مستطیل درست حساب می‌شود. با این حال هنوز می‌توانیم کد را خواناتر کنیم.

مشکل را می‌شود از signature مربوط به `area` دید.

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:here}}
```

قرار است `area` مساحت یک مستطیل را حساب کند، اما دو parameter دارد و هیچ جا معلوم نیست این دو به هم مربوط‌اند. اگر عرض و ارتفاع را کنار هم نگه داریم، کد خواناتر می‌شود و کار با آن ساده‌تر است. در بخش [«نوع tuple»][the-tuple-type]<!-- ignore --> از فصل ۳، یک راه برای همین کار دیدیم.

### تغییر ساختار کد با tuple { #refactoring-with-tuples }

Listing 5-9 نسخهٔ دیگری از برنامه را نشان می‌دهد که از tuple استفاده می‌کند.

<Listing number="5-9" file-name="src/main.rs" caption="مشخص کردن عرض و ارتفاع مستطیل با یک tuple">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-09/src/main.rs}}
```

</Listing>

این نسخه از یک جهت بهتر است. tuple به داده‌ها کمی ساختار می‌دهد و حالا فقط یک argument می‌فرستیم. در عوض، عضوهای tuple اسم ندارند. برای خواندن آن‌ها باید از index استفاده کنیم و با دیدن محاسبه فوراً معلوم نیست هر عدد چه نقشی دارد.

در محاسبهٔ مساحت، جابه‌جا شدن عرض و ارتفاع فرقی ایجاد نمی‌کند، اما اگر بخواهیم مستطیل را روی صفحه بکشیم فرق دارد. باید به خاطر بسپاریم که index به مقدار `0` برای `width` و index به مقدار `1` برای `height` است. کسی که بعداً از کد ما استفاده کند سخت‌تر می‌تواند این قرارداد را پیدا کند و به خاطر بسپارد. وقتی معنی داده را در کد روشن نکنیم، احتمال خطا بیشتر می‌شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="refactoring-with-structs-adding-more-meaning"></a>

### تغییر ساختار کد با struct { #refactoring-with-structs }

با struct برای داده‌ها نام می‌گذاریم تا معنایشان روشن شود. می‌توانیم tuple را به struct تبدیل کنیم و هم برای کل آن و هم برای هر بخش نام بگذاریم. Listing 5-10 همین کار را نشان می‌دهد.

<Listing number="5-10" file-name="src/main.rs" caption="تعریف struct به نام `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-10/src/main.rs}}
```

</Listing>

یک struct به نام `Rectangle` تعریف کرده‌ایم. داخل آکولاد، fieldهای `width` و `height` را می‌نویسیم که هر دو از type به نام `u32` هستند. بعد در `main` یک instance از `Rectangle` با عرض `30` و ارتفاع `50` می‌سازیم.

function به نام `area` حالا یک parameter به نام `rectangle` دارد. این parameter یک reference به یک instance از struct به نام `Rectangle` است که اجازهٔ تغییر آن را نمی‌دهد. همان‌طور که در فصل ۴ دیدیم، می‌خواهیم struct را borrow کنیم تا ownership آن در `main` بماند و بتوانیم بعداً هم از `rect1` استفاده کنیم. برای همین، هم در signature و هم هنگام فراخوانی function از `&` استفاده می‌کنیم.

function به نام `area` به fieldهای `width` و `height` در instance از `Rectangle` دسترسی دارد. خواندن fieldهای struct از راه borrow لزوماً مقدار آن fieldها را move نمی‌کند. signature جدید `area` روشن می‌کند که داریم مساحت یک `Rectangle` را از روی `width` و `height` حساب می‌کنیم. هم ارتباط عرض و ارتفاع معلوم است و هم به‌جای indexهای `0` و `1` از نام‌های معنی‌دار استفاده می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-useful-functionality-with-derived-traits"></a>

### افزودن قابلیت با derived trait { #adding-functionality-with-derived-traits }

در زمان debugging، خوب است بتوانیم یک instance از `Rectangle` را چاپ کنیم و مقدار همهٔ fieldهایش را ببینیم. Listing 5-11 با همان [macro به نام `println!`][println]<!-- ignore --> که قبلاً دیدیم این کار را امتحان می‌کند. با این شکل، کد compile نمی‌شود.

<Listing number="5-11" file-name="src/main.rs" caption="تلاش برای چاپ یک instance از `Rectangle`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/src/main.rs}}
```

</Listing>

وقتی برنامه را compile کنیم، این پیام خطا را می‌بینیم.

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:3}}
```

macro به نام `println!` می‌تواند متن را به شکل‌های مختلفی قالب‌بندی کند. آکولاد خالی `{}` به‌طور پیش‌فرض از `Display` استفاده می‌کند. `Display` برای خروجی‌ای است که کاربر نهایی می‌بیند. typeهای primitive که تا اینجا دیدیم از ابتدا `Display` را پیاده‌سازی کرده‌اند، چون معمولاً می‌دانیم مثلاً عدد `1` را چطور نشان دهیم. برای struct انتخاب‌های بیشتری داریم. مقدارها را با ویرگول جدا کنیم؟ آکولاد هم نشان دهیم؟ همهٔ fieldها را چاپ کنیم؟ Rust خودش یک شکل را انتخاب نمی‌کند و structها به‌طور پیش‌فرض `Display` ندارند که `println!` بتواند با `{}` از آن استفاده کند.

کمی پایین‌تر، compiler نکتهٔ مفیدی پیشنهاد می‌دهد.

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:9:10}}
```

امتحان کنیم. این بار macro را با `println!("rect1 is {rect1:?}");` صدا می‌زنیم. وقتی داخل آکولاد `:?` می‌نویسیم، به `println!` می‌گوییم خروجی را با قالب `Debug` نشان دهد. trait به نام `Debug` کمک می‌کند هنگام debugging مقدار یک struct را به شکلی مناسب برای برنامه‌نویس ببینیم.

تغییر را اعمال کنید و کد را compile کنید. هنوز خطا می‌گیریم.

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:3}}
```

باز هم compiler یک پیشنهاد دارد.

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:9:10}}
```

Rust راه چاپ اطلاعات debugging را دارد، ولی باید صریحاً این قابلیت را برای struct خودمان فعال کنیم. همان‌طور که در Listing 5-12 می‌بینید، outer attribute به نام `#[derive(Debug)]` را درست قبل از تعریف struct می‌نویسیم.

<Listing number="5-12" file-name="src/main.rs" caption="افزودن attribute برای derive کردن `Debug` و چاپ instance از `Rectangle` با قالب Debug">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/src/main.rs}}
```

</Listing>

حالا برنامه بدون خطا اجرا می‌شود و این خروجی را می‌بینیم.

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/output.txt}}
```

خوب شد! خروجی خیلی مرتب نیست، اما مقدار همهٔ fieldهای instance را نشان می‌دهد و برای debugging مفید است. برای struct بزرگ‌تر، خروجی چندخطی خواناتر است. در format string مربوط به `println!`، به‌جای `{:?}` از `{:#?}` استفاده کنید. در این مثال، `{:#?}` چنین خروجی‌ای می‌دهد.

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-02-pretty-debug/output.txt}}
```

راه دیگری برای چاپ با قالب `Debug`، استفاده از [macro به نام `dbg!`][dbg]<!-- ignore --> است. `dbg!` نتیجهٔ expression را می‌گیرد، نام فایل و شمارهٔ خط فراخوانی را همراه با مقدار نتیجه چاپ می‌کند و ownership آن مقدار را به فراخواننده برمی‌گرداند. `println!` برای چاپ از reference استفاده می‌کند.

> **نکته** `dbg!` در جریان standard error یعنی `stderr` می‌نویسد و `println!` در جریان standard output یعنی `stdout`. در [بخش «فرستادن خطاها به standard error» از فصل ۱۲][err]<!-- ignore --> دربارهٔ `stderr` و `stdout` بیشتر می‌خوانید.

در مثال بعد، می‌خواهیم هم مقداری را که به field به نام `width` می‌دهیم ببینیم و هم مقدار کل struct در `rect1` را.

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/src/main.rs}}
```

می‌توانیم expression به شکل `30 * scale` را داخل `dbg!` بگذاریم. چون `dbg!` ownership نتیجه را پس می‌دهد، `width` همان مقداری را می‌گیرد که بدون `dbg!` می‌گرفت. در فراخوانی بعدی، می‌خواهیم ownership مربوط به `rect1` بماند، پس یک reference به `rect1` می‌دهیم. خروجی مثال این است.

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/output.txt}}
```

بخش اول خروجی از خط ۱۰ فایل _src/main.rs_ آمده است؛ همان‌جا که `30 * scale` را بررسی می‌کنیم. نتیجه `60` است و قالب `Debug` برای integer فقط خود عدد را چاپ می‌کند. فراخوانی `dbg!` در خط ۱۴ همان فایل، مقدار `&rect1`، یعنی struct به نام `Rectangle`، را با قالب خواناتر `Debug` چاپ می‌کند. اگر بخواهید بفهمید هر بخش کد چه مقداری می‌سازد، `dbg!` به کارتان می‌آید.

Rust به‌جز trait به نام `Debug`، چند trait دیگر هم دارد که با attribute به نام `derive` می‌توانند رفتاری به typeهای دلخواه ما اضافه کنند. فهرست traitها و رفتارشان در [پیوست C][app-c]<!-- ignore --> آمده است. در فصل ۱۰ می‌بینیم چطور این traitها را با رفتار دلخواه پیاده‌سازی کنیم و چطور trait خودمان را بسازیم. attributeهای دیگری هم کنار `derive` وجود دارند. برای اطلاعات بیشتر [بخش «Attributes» در Rust Reference][attributes] را ببینید.

function به نام `area` فقط مساحت مستطیل را حساب می‌کند. چون به type دیگری مربوط نیست، بهتر است این رفتار را به خود `Rectangle` وصل کنیم. در بخش بعد، کد را بازنویسی می‌کنیم تا `area` به‌صورت method روی type به نام `Rectangle` تعریف شود.

{{#quiz ../quizzes/ch05-02-example-structs.toml}}

[the-tuple-type]: ch03-02-data-types.html#the-tuple-type
[app-c]: appendix-03-derivable-traits.md
[println]: https://doc.rust-lang.org/std/macro.println.html
[dbg]: https://doc.rust-lang.org/std/macro.dbg.html
[err]: ch12-06-writing-to-stderr-instead-of-stdout.html
[attributes]: https://doc.rust-lang.org/reference/attributes.html
