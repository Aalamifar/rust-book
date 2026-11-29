## syntax مربوط به pattern { #pattern-syntax }

در این بخش شکل‌های مجاز نوشتن pattern را یک‌جا می‌بینیم و بررسی می‌کنیم هر کدام چه کاربردی دارد.

### تطبیق با literal { #matching-literals }

همان‌طور که در فصل ۶ دیدید، می‌توانیم یک literal را مستقیم به‌عنوان pattern بنویسیم. کد زیر چند نمونه دارد.

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-01-literals/src/main.rs:here}}
```

چون مقدار `x` برابر `1` است، این کد `one` را چاپ می‌کند. این شکل وقتی به کار می‌آید که می‌خواهید کد برای یک مقدار مشخص کاری انجام دهد.

### تطبیق با نام variable { #matching-named-variables }

نام variable یک pattern از نوع irrefutable است و با هر مقداری جور می‌شود. تا اینجا بارها از آن استفاده کرده‌ایم. اما `match`، `if let` و `while let` یک scope تازه باز می‌کنند. اگر در pattern داخل آن‌ها نامی تعریف کنیم که بیرون هم وجود دارد، نام تازه variable قبلی را shadow می‌کند. در Listing 19-11، مقدار `Some(5)` را در `x` و مقدار `10` را در `y` می‌گذاریم. بعد روی `x` یک `match` می‌نویسیم. پیش از اجرا یا خواندن ادامه، به pattern ها و `println!` آخر نگاه کنید و حدس بزنید خروجی چیست.

<Listing number="19-11" file-name="src/main.rs" caption="ساخت یک variable تازه در شاخهٔ `match` که نام `y` قبلی را shadow می‌کند">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-11/src/main.rs:here}}
```

</Listing>

وقتی `match` اجرا می‌شود، اولین pattern با مقدار `x` جور نیست، پس سراغ شاخهٔ بعدی می‌رویم.

pattern شاخهٔ دوم، variable تازه‌ای به نام `y` می‌سازد که هر مقدارِ درون `Some` را می‌پذیرد. چون داخل scope تازهٔ `match` هستیم، این `y` همان variable اول با مقدار `10` نیست. مقدار `x` یک `Some` است، پس `y` تازه به مقدار درون آن bind می‌شود. آن مقدار `5` است و کد شاخه `Matched, y = 5` را چاپ می‌کند.

اگر `x` به‌جای `Some(5)` برابر `None` بود، دو شاخهٔ اول جور نبودند و `_` آن را می‌پذیرفت. چون در pattern این شاخه `x` تازه‌ای نساخته‌ایم، `x` در expression همان variable بیرونی است و shadow نشده. در آن حالت، `match` پیام `Default case, x = None` را چاپ می‌کرد.

با پایان `match`، scope آن و در نتیجه scope مربوط به `y` داخلی تمام می‌شود. آخرین `println!` پیام `at the end: x = Some(5), y = 10` را چاپ می‌کند.

اگر بخواهیم مقدارهای `x` و `y` بیرونی را مقایسه کنیم، نباید `y` تازه‌ای بسازیم که نام قبلی را shadow کند. در عوض به یک شرط از نوع match guard نیاز داریم. جلوتر در [بخش اضافه کردن شرط با match guard](#adding-conditionals-with-match-guards)<!-- ignore --> آن را می‌بینیم.

<!-- Old headings. Do not remove or links may break. -->
<a id="multiple-patterns"></a>

### تطبیق با چند pattern { #matching-multiple-patterns }

در `match` می‌توانیم چند pattern را با `|` کنار هم بگذاریم. این همان operator مربوط به _or_ در pattern است. در کد زیر مقدار `x` را با شاخه‌ها مقایسه می‌کنیم. در شاخهٔ اول دو حالت با _or_ کنار هم آمده‌اند و اگر هر کدام جور باشد، کد همان شاخه اجرا می‌شود.


```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-02-multiple-patterns/src/main.rs:here}}
```

این کد `one or two` را چاپ می‌کند.

### تطبیق با بازهٔ مقدارها به کمک `..=` { #matching-ranges-of-values-with }

با `..=` می‌توانیم همهٔ مقدارهای یک بازه را شامل دو سر آن پوشش دهیم. در کد زیر اگر مقدار در بازهٔ pattern باشد، همان شاخه اجرا می‌شود.

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-03-ranges/src/main.rs:here}}
```

اگر `x` یکی از مقدارهای `1`، `2`، `3`، `4` یا `5` باشد، شاخهٔ اول جور می‌شود. این شکل از کنار هم گذاشتن مقدارها با `|` کوتاه‌تر است. برای نوشتن همین شرط با `|` باید `1 | 2 | 3 | 4 | 5` می‌نوشتیم. وقتی مثلاً هر عددی از ۱ تا ۱٬۰۰۰ را می‌خواهیم، فایدهٔ بازه بیشتر معلوم می‌شود.

compiler در زمان compile بررسی می‌کند بازه خالی نباشد. Rust می‌تواند خالی بودن بازه را برای type های عددی و `char` تشخیص دهد و در pattern هم فقط همین نوع بازه‌ها را می‌پذیرد.

این نمونه از بازهٔ مقدارهای `char` استفاده می‌کند.

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-04-ranges-of-char/src/main.rs:here}}
```

Rust تشخیص می‌دهد `'c'` در بازهٔ اولین pattern است و `early ASCII letter` را چاپ می‌کند.

### جدا کردن اجزای مقدار با destructuring { #destructuring-to-break-apart-values }

با pattern می‌توانیم بخش‌های جداگانهٔ struct، enum و tuple را بیرون بکشیم. به این کار _destructuring_ می‌گوییم. حالا هر کدام را جدا می‌بینیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs"></a>

#### struct ها { #structs }

در Listing 19-12، struct به نام `Point` دو field به نام‌های `x` و `y` دارد. با pattern در یک statement از نوع `let` می‌توانیم مقدارهای این دو field را جدا کنیم.

<Listing number="19-12" file-name="src/main.rs" caption="جدا کردن field های struct و قرار دادن آن‌ها در variable های جدا">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-12/src/main.rs}}
```

</Listing>

این کد variable های `a` و `b` را از مقدار field های `x` و `y` در struct به نام `p` می‌سازد. نام variable در pattern می‌تواند با نام field فرق داشته باشد. با این حال هم‌نام گذاشتنشان رایج است، چون راحت‌تر می‌شود دید هر variable از کدام field آمده. نوشتن `let Point { x: x, y: y } = p;` هم تکرار دارد. برای همین، Rust شکل کوتاه‌تری دارد: فقط نام field های struct را می‌نویسیم و variable هایی با همان نام‌ها ساخته می‌شوند. رفتار Listing 19-13 مثل Listing 19-12 است، با این تفاوت که pattern در `let` به‌جای `a` و `b`، variable های `x` و `y` را می‌سازد.

<Listing number="19-13" file-name="src/main.rs" caption="جدا کردن field های struct با شکل کوتاه نام field">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-13/src/main.rs}}
```

</Listing>

این کد variable های `x` و `y` را می‌سازد که مقدارشان از field های هم‌نام در `p` می‌آید.

لازم نیست برای همهٔ field ها variable بسازیم. می‌توانیم در pattern مربوط به struct برای بعضی field ها literal بنویسیم و همان مقدارهای مشخص را بررسی کنیم. هم‌زمان می‌توانیم field های دیگر را در variable های جدا بگیریم.

در Listing 19-14، یک `match` مقدارهای `Point` را در سه حالت بررسی می‌کند. نقطه‌هایی که روی محور `x` هستند و `y = 0` دارند، نقطه‌های روی محور `y` که `x = 0` دارند، و نقطه‌هایی که روی هیچ‌کدام نیستند.

<Listing number="19-14" file-name="src/main.rs" caption="جدا کردن بخش‌های مقدار و بررسی literal در یک pattern">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-14/src/main.rs:here}}
```

</Listing>

شاخهٔ اول هر نقطهٔ روی محور `x` را می‌پذیرد، چون field به نام `y` را با literal به مقدار `0` تطبیق می‌دهد. در همان pattern، variable به نام `x` ساخته می‌شود تا در کد شاخه از آن استفاده کنیم.

به همین شکل، شاخهٔ دوم هر نقطهٔ روی محور `y` را می‌پذیرد، چون field به نام `x` باید `0` باشد. مقدار field به نام `y` را هم در variable به نام `y` می‌گذارد. شاخهٔ سوم literal ندارد، پس هر `Point` دیگری را می‌پذیرد و از هر دو field به نام‌های `x` و `y`، variable می‌سازد.

در این مثال `p` با شاخهٔ دوم جور است، چون `x` مقدار `0` دارد. پس کد `On the y axis at 7` را چاپ می‌کند.

به یاد داشته باشید `match` با پیدا کردن اولین pattern هم‌خوان، بررسی شاخه‌ها را متوقف می‌کند. با اینکه `Point { x: 0, y: 0 }` هم روی محور `x` است و هم روی محور `y`، این کد فقط `On the x axis at 0` را چاپ می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-enums"></a>

#### enum ها { #enums }

تا اینجا اجزای enum را جدا کرده‌ایم، مثلاً در Listing 6-5 فصل ۶. نکته این است که pattern باید با نحوهٔ تعریف دادهٔ درون variant جور باشد. در Listing 19-15 از enum به نام `Message` در Listing 6-2 استفاده می‌کنیم. یک `match` می‌نویسیم که pattern هایش مقدارهای درونی هر variant را جدا کنند.

<Listing number="19-15" file-name="src/main.rs" caption="جدا کردن مقدارهای variant های enum با شکل‌های مختلف">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-15/src/main.rs}}
```

</Listing>

این کد `Change color to red 0, green 160, and blue 255` را چاپ می‌کند. مقدار `msg` را عوض کنید تا اجرای شاخه‌های دیگر را هم ببینید.

یک variant مثل `Message::Quit` دادهٔ درونی ندارد که بخواهیم جدا کنیم. در pattern کافی است همان `Message::Quit` را بنویسیم.

برای variant شبیه struct، مثل `Message::Move`، همان شکل pattern مربوط به struct را به کار می‌بریم. بعد از نام variant، آکولادها را می‌گذاریم و field ها را با variable ها فهرست می‌کنیم. این‌طور بخش‌های مقدار را برای استفاده در شاخه جدا می‌کنیم. اینجا شکل کوتاه Listing 19-13 را به کار می‌بریم.

برای variant شبیه tuple هم pattern به همان شکل tuple است. مثلاً `Message::Write` یک عضو و `Message::ChangeColor` سه عضو دارد. تعداد variable ها در pattern باید با تعداد عضوهای variant موردنظر جور باشد.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-nested-structs-and-enums"></a>

#### struct و enum تودرتو { #nested-structs-and-enums }

تا اینجا pattern فقط یک سطح از struct یا enum را بررسی می‌کرد. می‌توانیم درون هر کدام هم pattern بنویسیم. مثلاً کد Listing 19-15 را طوری تغییر می‌دهیم که message به نام `ChangeColor` هم رنگ RGB و هم HSV را بپذیرد. نتیجه را در Listing 19-16 ببینید.

<Listing number="19-16" caption="تطبیق با enum های تودرتو">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-16/src/main.rs}}
```

</Listing>

pattern شاخهٔ اول `match` با variant به نام `Message::ChangeColor` جور است که درونش `Color::Rgb` دارد. بعد سه مقدار درونی از نوع `i32` را bind می‌کند. شاخهٔ دوم هم `Message::ChangeColor` را می‌پذیرد، اما variant درونی‌اش باید `Color::Hsv` باشد. با اینکه دو enum داریم، هر دو شرط را می‌توانیم در یک `match` بیان کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs-and-tuples"></a>

#### struct و tuple { #structs-and-tuples }

در حالت پیچیده‌تر هم می‌توانیم pattern های مختلف را درون هم بگذاریم. در مثال زیر، struct و tuple را داخل یک tuple داریم و همهٔ مقدارهای پایه را جدا می‌کنیم.

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-05-destructuring-structs-and-tuples/src/main.rs:here}}
```

با این کد می‌توانیم اجزای type های پیچیده را جدا کنیم و فقط بخش‌هایی را که لازم داریم به‌کار بگیریم.

destructuring با pattern کمک می‌کند بخش‌های یک مقدار، مثلاً مقدار هر field در یک struct، جداگانه در دسترس باشد.

### نادیده گرفتن مقدارها در pattern { #ignoring-values-in-a-pattern }

گاهی نادیده گرفتن یک مقدار مفید است. مثلاً شاخهٔ آخر `match` می‌تواند همهٔ حالت‌های باقی‌مانده را بپذیرد و کاری با آن‌ها نداشته باشد. برای نادیده گرفتن تمام یا بخشی از یک مقدار چند راه داریم: `_` به‌تنهایی، `_` درون یک pattern دیگر، نامی که با underscore شروع می‌شود، یا `..` برای بخش‌های باقی‌مانده. هر کدام را بررسی می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-entire-value-with-_"></a>

#### نادیده گرفتن کل مقدار با `_` { #an-entire-value-with-_ }

قبلاً underscore را به‌عنوان wildcard دیدیم. با هر مقداری جور می‌شود و آن را bind نمی‌کند. این ویژگی به‌خصوص در آخرین شاخهٔ `match` مفید است. در جاهای دیگر هم می‌توان از آن استفاده کرد، از جمله در parameter های function، مثل Listing 19-17.

<Listing number="19-17" file-name="src/main.rs" caption="استفاده از `_` در function signature">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-17/src/main.rs}}
```

</Listing>

این کد argument اول، یعنی `3`، را نادیده می‌گیرد و `This code only uses the y parameter: 4` را چاپ می‌کند.

معمولاً وقتی یک parameter لازم نیست، signature را تغییر می‌دهید و آن را برمی‌دارید. ولی گاهی signature مشخصی لازم است. مثلاً هنگام پیاده‌سازی یک trait، signature باید همان باشد، حتی اگر بدنه به یکی از parameter ها نیاز نداشته باشد. با `_`، compiler دربارهٔ parameter استفاده‌نشده هشدار نمی‌دهد، در حالی که اگر نامی برایش بگذارید ممکن است هشدار بدهد.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-parts-of-a-value-with-a-nested-_"></a>

#### نادیده گرفتن بخشی از مقدار با `_` درون pattern { #parts-of-a-value-with-a-nested-_ }

می‌توانیم `_` را داخل pattern دیگری بگذاریم تا فقط بخشی از مقدار را نادیده بگیریم. مثلاً شاید بخواهیم یک بخش را بررسی کنیم، اما در کدی که اجرا می‌شود به بخش‌های دیگر نیازی نداشته باشیم. Listing 19-18 مقدار یک تنظیم را مدیریت می‌کند. کاربر نباید بتواند یک تنظیم سفارشی موجود را مستقیم عوض کند. می‌تواند اول مقدار آن را پاک کند و بعد، وقتی تنظیم بدون مقدار است، مقدار تازه‌ای برایش بگذارد.

<Listing number="19-18" caption="استفاده از `_` در pattern هایی که با variant های `Some` منطبق می‌شوند، وقتی به مقدار درون `Some` نیازی نداریم">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-18/src/main.rs:here}}
```

</Listing>

این کد ابتدا `Can't overwrite an existing customized value` و بعد `setting is Some(5)` را چاپ می‌کند. در arm اول، لازم است بررسی کنیم که `setting_value` و `new_setting_value` هر دو از نوع variant `Some` باشند. مقدار داخل هیچ‌کدام برایمان مهم نیست. در این حالت، دلیل تغییر ندادن `setting_value` را چاپ می‌کنیم و مقدار آن همان قبلی می‌ماند.

در بقیهٔ حالت‌ها، یعنی وقتی یکی از `setting_value` و `new_setting_value` یا هر دو `None` باشند، pattern `_` در arm دوم منطبق می‌شود و مقدار `new_setting_value` را در `setting_value` قرار می‌دهیم.

می‌توانیم در چند جای یک pattern از `_` استفاده کنیم تا بعضی مقدارها را نادیده بگیریم. در Listing 19-19 مقدار دوم و چهارم یک tuple پنج‌عضوی را کنار می‌گذاریم.

<Listing number="19-19" caption="نادیده گرفتن چند بخش از یک tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-19/src/main.rs:here}}
```

</Listing>

این کد `Some numbers: 2, 8, 32` را چاپ می‌کند و مقدارهای `4` و `16` را نادیده می‌گیرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-unused-variable-by-starting-its-name-with-_"></a>

#### متغیرِ استفاده‌نشده با نامی که با `_` شروع می‌شود { #an-unused-variable-by-starting-its-name-with-_ }

اگر متغیری تعریف کنید و هیچ‌جا از آن استفاده نکنید، Rust معمولاً هشدار می‌دهد چون ممکن است نشانهٔ یک باگ باشد. گاهی هم عمداً متغیری می‌سازیم که فعلاً به آن نیازی نداریم، مثلاً موقع ساخت نمونهٔ اولیه یا شروع یک پروژه. در این حالت، اگر نام متغیر را با `_` شروع کنیم، Rust دیگر برای استفاده نشدنش هشدار نمی‌دهد. در Listing 19-20 دو متغیر استفاده‌نشده داریم و هنگام کامپایل فقط برای یکی از آن‌ها هشدار می‌گیریم.

<Listing number="19-20" file-name="src/main.rs" caption="شروع نام متغیر با `_` برای جلوگیری از هشدارِ استفاده‌نشدن">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-20/src/main.rs}}
```

</Listing>

برای متغیر `y` هشدار می‌گیریم. برای `_x` هشداری صادر نمی‌شود.

بین `_` به‌تنهایی و نامی که با `_` شروع می‌شود تفاوت ظریفی هست. `_x` مقدار را به یک متغیر bind می‌کند. `_` هیچ binding ای ایجاد نمی‌کند. خطایی که در Listing 19-21 می‌گیریم نشان می‌دهد این تفاوت کجا مهم است.

<Listing number="19-21" caption="متغیرِ استفاده‌نشده‌ای که نامش با `_` شروع می‌شود، مقدار را bind می‌کند و ممکن است ownership را بگیرد.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-21/src/main.rs:here}}
```

</Listing>

مقدار `s` به `_s` منتقل می‌شود و استفادهٔ دوباره از `s` خطا ایجاد می‌کند. `_` به‌تنهایی هیچ متغیری برای آن مقدار نمی‌سازد. به همین دلیل در Listing 19-22 مقدار `s` جابه‌جا نمی‌شود و کد بدون خطا کامپایل می‌شود.

<Listing number="19-22" caption="`_` به‌تنهایی مقداری را bind نمی‌کند.">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-22/src/main.rs:here}}
```

</Listing>

این کد درست کار می‌کند چون `s` را به هیچ متغیری bind نمی‌کنیم و مقدار آن منتقل نمی‌شود.

<a id="ignoring-remaining-parts-of-a-value-with-"></a>

#### بخش‌های باقی‌ماندهٔ مقدار با `..` { #remaining-parts-of-a-value-with }

وقتی مقداری چند بخش دارد، با `..` می‌توانیم بخش‌های لازم را در pattern بیاوریم و بقیه را نادیده بگیریم. این‌طوری لازم نیست برای تک‌تک بخش‌های اضافی `_` بنویسیم. pattern `..` همهٔ بخش‌هایی را پوشش می‌دهد که در جای دیگری از pattern مشخص نکرده‌ایم. در Listing 19-23 یک struct به نام `Point` مختصات نقطه‌ای را در فضای سه‌بعدی نگه می‌دارد. در عبارت `match` فقط با مختصات `x` کار می‌کنیم و فیلدهای `y` و `z` را نادیده می‌گیریم.

<Listing number="19-23" caption="نادیده گرفتن همهٔ فیلدهای `Point` به‌جز `x` با استفاده از `..`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-23/src/main.rs:here}}
```

</Listing>

کافی است `x` را بیاوریم و بعد `..` بنویسیم. این از نوشتن `y: _` و `z: _` کوتاه‌تر است، به‌خصوص اگر struct فیلدهای زیادی داشته باشد و فقط یک یا دو فیلد برایمان مهم باشد.

`..` به هر تعداد مقدار که لازم باشد گسترش پیدا می‌کند. در Listing 19-24 آن را در یک tuple به کار می‌بریم.

<Listing number="19-24" file-name="src/main.rs" caption="گرفتن فقط اولین و آخرین مقدار یک tuple و نادیده گرفتن مقدارهای دیگر">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-24/src/main.rs}}
```

</Listing>

در این کد، مقدار اول در `first` و مقدار آخر در `last` قرار می‌گیرد. `..` تمام مقدارهای بین این دو را نادیده می‌گیرد.

استفاده از `..` باید بدون ابهام باشد. اگر معلوم نباشد کدام مقدارها باید با کدام بخش از pattern منطبق شوند، Rust خطا می‌دهد. در Listing 19-25 استفاده از `..` مبهم است و کد کامپایل نمی‌شود.

<Listing number="19-25" file-name="src/main.rs" caption="استفادهٔ مبهم از `..`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-25/src/main.rs}}
```

</Listing>

با کامپایل این مثال خطای زیر را می‌گیریم.

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-25/output.txt}}
```

Rust راهی ندارد که تعیین کند چند مقدار قبل از `second` و چند مقدار بعد از آن باید نادیده گرفته شود. شاید منظورمان این باشد که `2` را کنار بگذاریم، `4` را در `second` بگیریم و بعد `8`، `16` و `32` را نادیده بگیریم. شاید هم بخواهیم `2` و `4` را کنار بگذاریم و `8` را در `second` بگیریم. نام `second` برای Rust معنای ویژه‌ای ندارد و چون دو بار آوردن `..` در اینجا مبهم است، کامپایلر خطا می‌دهد.

<!-- Old headings. Do not remove or links may break. -->

<a id="extra-conditionals-with-match-guards"></a>

### اضافه کردن شرط با match guard { #adding-conditionals-with-match-guards }

به شرط اضافی `if` که بعد از pattern در یک arm از `match` می‌آید، *match guard* می‌گوییم. برای انتخاب آن arm هم pattern باید منطبق شود و هم شرط برقرار باشد. به کمک match guard می‌توانیم شرط‌هایی را بنویسیم که از عهدهٔ خود pattern برنمی‌آیند. match guard فقط در عبارت `match` قابل استفاده است. `if let` و `while let` از این نحو استفاده نمی‌کنند.

در شرط می‌توانیم از متغیرهای تعریف‌شده در pattern استفاده کنیم. در Listing 19-26، arm اول یک pattern به شکل `Some(x)` و یک match guard به شکل `if x % 2 == 0` دارد. اگر عدد زوج باشد، شرط `true` می‌شود.

<Listing number="19-26" caption="اضافه کردن match guard به یک pattern">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-26/src/main.rs:here}}
```

</Listing>

این مثال `The number 4 is even` را چاپ می‌کند. مقدار `num` با pattern در arm اول مقایسه می‌شود و چون `Some(4)` با `Some(x)` منطبق است، نوبت به match guard می‌رسد. باقیماندهٔ تقسیم `x` بر ۲ صفر است، پس شرط برقرار است و arm اول انتخاب می‌شود.

اگر `num` برابر `Some(5)` بود، چون باقیماندهٔ تقسیم ۵ بر ۲ برابر ۱ است، شرط arm اول `false` می‌شد. Rust سراغ arm دوم می‌رفت. arm دوم match guard ندارد و با هر variant از نوع `Some` منطبق می‌شود.

شرط `if x % 2 == 0` را نمی‌توان فقط با pattern بیان کرد. match guard این امکان را می‌دهد. در عوض، کامپایلر در بررسی پوشش همهٔ حالت‌ها، arm هایی را که match guard دارند پوشش قطعی به حساب نمی‌آورد.

در Listing 19-11 دیدیم که یک متغیر جدید در pattern می‌تواند متغیر هم‌نام بیرون `match` را بپوشاند و مقایسه با مقدار بیرونی را دشوار کند. گفتیم که می‌توانیم با match guard این مشکل را حل کنیم. Listing 19-27 روش آن را نشان می‌دهد.

<Listing number="19-27" file-name="src/main.rs" caption="بررسی برابری با یک متغیر بیرونی به کمک match guard">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-27/src/main.rs}}
```

</Listing>

این کد حالا `Default case, x = Some(5)` را چاپ می‌کند. pattern در arm دوم متغیر تازه‌ای به نام `y` نمی‌سازد. پس `y` بیرونی همچنان در match guard قابل استفاده است. به جای `Some(y)` که `y` بیرونی را می‌پوشاند، از `Some(n)` استفاده می‌کنیم. متغیر `n` تازه است و چون بیرون `match` متغیر هم‌نامی وجود ندارد، چیزی را نمی‌پوشاند.

match guard یعنی `if n == y` یک شرط است و متغیر تازه‌ای تعریف نمی‌کند. `y` در این شرط همان متغیر بیرونی است و می‌توانیم مقدار `n` را با آن مقایسه کنیم.

اگر در pattern یک arm از عملگر *or* یعنی `|` استفاده کنیم، match guard برای همهٔ گزینه‌های آن pattern اعمال می‌شود. Listing 19-28 تقدم عملگرها را در این ترکیب نشان می‌دهد. شرط `if y` برای هر سه مقدار `4`، `5` و `6` است، هرچند ظاهر کد طوری است که شاید به نظر برسد فقط به `6` مربوط است.

<Listing number="19-28" caption="ترکیب چند pattern با یک match guard">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-28/src/main.rs:here}}
```

</Listing>

برای انتخاب arm اول، مقدار `x` باید `4`، `5` یا `6` باشد و `y` هم باید `true` باشد. در این مثال `x` برابر `4` است و با pattern منطبق می‌شود، اما شرط `if y` مقدار `false` دارد. Rust سراغ arm دوم می‌رود و برنامه `no` را چاپ می‌کند. شرط `if` به کل pattern یعنی `4 | 5 | 6` مربوط است. می‌توانیم تقدم را این‌طور تصور کنیم:

```text
(4 | 5 | 6) if y => ...
```

در حالت زیر، جای شرط فرق می‌کند:

```text
4 | 5 | (6 if y) => ...
```

اگر match guard فقط برای آخرین مقداری بود که با `|` فهرست کردیم، arm اول برای `x` برابر `4` انتخاب می‌شد و برنامه `yes` را چاپ می‌کرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="-bindings"></a>

### ساخت binding با `@` { #using--bindings }

عملگر `@` اجازه می‌دهد در یک pattern هم مقدار را بررسی کنیم و هم آن را در یک متغیر بگیریم. در Listing 19-29 می‌خواهیم بررسی کنیم که فیلد `id` در `Message::Hello` در بازهٔ `3..=7` باشد. همچنین مقدارش را به متغیر `id` وصل می‌کنیم تا در کد آن arm قابل استفاده باشد.

<Listing number="19-29" caption="بررسی یک مقدار در pattern و bind کردن هم‌زمان آن با `@`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-29/src/main.rs:here}}
```

</Listing>

این مثال `Found an id in range: 5` را چاپ می‌کند. با نوشتن `id @` قبل از بازهٔ `3..=7`، ابتدا انطباق با بازه را بررسی می‌کنیم و در صورت انطباق همان مقدار را در متغیر `id` می‌گیریم.

در arm دوم، pattern فقط یک بازه دارد و متغیری برای نگه‌داشتن مقدار واقعی فیلد `id` تعریف نمی‌کند. مقدار این فیلد می‌تواند ۱۰، ۱۱ یا ۱۲ باشد. داخل arm به مقدار دقیق دسترسی نداریم، چون آن را در یک متغیر نگرفته‌ایم.

در arm آخر، از شکل کوتاه نام فیلد در struct استفاده می‌کنیم و مقدار فیلد را در متغیری به نام `id` می‌گیریم. این arm برای مقدار `id` بازه یا شرطی ندارد، پس هر مقداری از این فیلد پذیرفته می‌شود.

با `@` هم می‌توانیم مقدار را در خود pattern بررسی کنیم و هم آن را در متغیری بگیریم.

{{#quiz ../quizzes/ch18-03-pattern-syntax.toml}}

## جمع‌بندی { #summary }

pattern ها در Rust کمک می‌کنند شکل‌های مختلف داده را از هم تشخیص دهیم. در عبارت `match`، Rust بررسی می‌کند که pattern ها همهٔ مقدارهای ممکن را پوشش بدهند. اگر پوشش کامل نباشد، برنامه کامپایل نمی‌شود. در دستور `let` یا پارامترهای تابع هم می‌توانیم با pattern یک مقدار را به بخش‌های کوچک‌تر باز کنیم و هر بخش را در متغیری بگیریم. بسته به نیاز، pattern می‌تواند ساده یا پیچیده باشد.

در فصل بعد، که فصل یکی‌مانده‌به‌آخر کتاب است، سراغ بعضی جنبه‌های پیشرفتهٔ قابلیت‌های Rust می‌رویم.
