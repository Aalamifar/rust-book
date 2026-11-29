## کنترل مسیر اجرا با `if let` و `let...else` { #concise-control-flow-with-if-let-and-letelse }

با syntax به‌شکل `if let`، می‌توانید `if` و `let` را ترکیب کنید تا در چند خط کوتاه‌تر فقط به مقداری رسیدگی کنید که با یک pattern جور است. در Listing 6-6، مقدار `Option<u8>` در variable به نام `config_max` را بررسی می‌کنیم، اما فقط برای variant به نام `Some` می‌خواهیم کدی اجرا شود.

<Listing number="6-6" caption="matchی که فقط برای مقدار `Some` کدی اجرا می‌کند">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-06/src/main.rs:here}}
```

</Listing>

اگر مقدار `Some` باشد، مقدار داخل variant را به variable به نام `max` در pattern می‌دهیم و آن را چاپ می‌کنیم. برای `None` کاری نداریم. با این حال، برای کامل شدن expression به نام `match` باید بعد از رسیدگی به تنها variant مورد نظرمان، `_ => ()` را هم اضافه کنیم.

با `if let` می‌توانیم همین کار را کوتاه‌تر بنویسیم. کد زیر همان رفتار `match` در Listing 6-6 را دارد.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-12-if-let/src/main.rs:here}}
```

در `if let`، یک pattern و یک expression داریم که علامت مساوی آن‌ها را جدا می‌کند. رفتار آن شبیه `match` است. expression همان مقداری است که به `match` می‌دهیم و pattern همان arm اول آن است. اینجا pattern به‌شکل `Some(max)` است و `max` به مقدار داخل `Some` bind می‌شود. بعد می‌توانیم از `max` در بدنهٔ block مربوط به `if let` استفاده کنیم، همان‌طور که در arm مربوط به `match` از آن استفاده کردیم. کد داخل block فقط وقتی اجرا می‌شود که مقدار با pattern جور باشد.

با `if let` کد کمتری می‌نویسیم، تورفتگی‌ها کمتر می‌شوند و کد تکراری هم کمتر است. در عوض، دیگر بررسی پوشش کامل `match` را نداریم که مطمئن شود هیچ حالتی جا نمانده است. انتخاب بین `match` و `if let` به موقعیت بستگی دارد. ببینید آیا کوتاه‌تر شدن کد ارزش کنار گذاشتن آن بررسی را دارد.

می‌توانیم `if let` را یک syntactic sugar برای `match` بدانیم. اگر مقدار با یک pattern جور شد کد را اجرا می‌کند و در حالت‌های دیگر کاری انجام نمی‌دهد.

کنار `if let` می‌توانیم `else` هم بیاوریم. block مربوط به `else` همان کدی است که در expression به نام `match` معادل آن برای حالت `_` می‌نوشتیم. در Listing 6-4، enum به نام `Coin` را داشتیم که variant به نام `Quarter` در آن یک `UsState` هم نگه می‌داشت. اگر بخواهیم همهٔ سکه‌های دیگر را بشماریم و برای سکه‌های ۲۵ سنتی نام ایالت را اعلام کنیم، با `match` به این شکل می‌نویسیم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-13-count-and-announce-match/src/main.rs:here}}
```

با `if let` و `else` هم می‌توانیم این‌طور بنویسیم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-14-count-and-announce-if-let-else/src/main.rs:here}}
```

## روشن نگه داشتن مسیر اصلی با `let...else` { #staying-on-the-happy-path-with-letelse }

یک الگوی رایج این است که اگر مقدار وجود داشت، محاسبه‌ای انجام بدهیم و در غیر این صورت، مقدار پیش‌فرض برگردانیم. مثال سکه با مقدار `UsState` را ادامه دهیم. فرض کنید بر اساس قدمت ایالت روی سکه قرار است چیزی بامزه بگوییم. می‌توانیم روی `UsState` یک method برای بررسی قدمت ایالت بنویسیم، مثل نمونهٔ زیر.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:state}}
```

بعد می‌توانیم با `if let` نوع سکه را بررسی کنیم و یک variable به نام `state` در بدنهٔ شرط بسازیم، مثل Listing 6-7.

<Listing number="6-7" caption="بررسی اینکه ایالت در سال ۱۹۰۰ وجود داشته است، با چند شرط تو در تو در `if let`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:describe}}
```

</Listing>

این راه کار می‌کند، اما منطق اصلی داخل بدنهٔ `if let` قرار گرفته است. اگر منطق پیچیده‌تر شود ممکن است دنبال کردن شاخه‌های اصلی سخت باشد. می‌توانیم از این ویژگی استفاده کنیم که expression مقدار تولید می‌کند. در Listing 6-8، یا مقدار `state` را از `if let` می‌گیریم یا زودتر از function بیرون می‌آییم. با `match` هم می‌شود کاری مشابه کرد.

<Listing number="6-8" caption="گرفتن مقدار یا خروج زودهنگام از function با `if let`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-08/src/main.rs:describe}}
```

</Listing>

دنبال کردن این شکل هم کمی سخت است. یکی از شاخه‌های `if let` مقدار تولید می‌کند و شاخهٔ دیگر از کل function خارج می‌شود.

برای نوشتن راحت‌تر این الگوی رایج، Rust شکل `let...else` را دارد. در `let...else`، سمت چپ یک pattern و سمت راست یک expression می‌آید، شبیه `if let`. شاخهٔ `if` ندارد و فقط شاخهٔ `else` را می‌نویسیم. اگر pattern جور شود، مقدار در scope بیرونی bind می‌شود. اگر جور نشود، اجرا وارد arm به نام `else` می‌شود و باید از مسیر معمول ادامه پیدا نکند، مثلاً با برگشتن از function.

در Listing 6-9، نسخهٔ بازنویسی‌شدهٔ Listing 6-8 را می‌بینید که به‌جای `if let` از `let...else` استفاده می‌کند.

<Listing number="6-9" caption="روشن کردن مسیر اجرای function با `let...else`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-09/src/main.rs:describe}}
```

</Listing>

به این شکل، بدنهٔ اصلی function روی مسیر معمولِ موفق می‌ماند. دیگر مثل نسخهٔ `if let` دو شاخه با رفتارهای کاملاً متفاوت در بدنه نداریم.

وقتی نوشتن منطق برنامه با `match` زیادی طولانی شد، به یاد داشته باشید که `if let` و `let...else` هم در Rust در دسترس‌اند.

{{#quiz ../quizzes/ch06-03-if-let.toml}}

## جمع‌بندی { #summary }

دیدیم چطور با enum یک type دلخواه بسازیم که مقدارش یکی از حالت‌های مشخص باشد. همچنین دیدیم type به نام `Option<T>` در standard library چطور به کمک type system از خطا جلوگیری می‌کند. وقتی در مقدار enum داده‌ای وجود دارد، بسته به تعداد حالت‌هایی که باید پوشش دهید، می‌توانید با `match` یا `if let` داده را بیرون بیاورید و به کار ببرید.

حالا در برنامه‌های Rust خودتان می‌توانید مفاهیم مسئله را با struct و enum بیان کنید. ساختن type دلخواه برای API به type safety کمک می‌کند. compiler بررسی می‌کند که هر function فقط مقدارهایی از type مورد انتظار خودش بگیرد.

حالا سراغ moduleهای Rust می‌رویم تا API را مرتب کنیم و استفاده از آن ساده باشد. همچنین می‌بینیم چطور فقط همان بخش‌هایی را در دسترس بگذاریم که کاربر API به آن‌ها نیاز دارد.
