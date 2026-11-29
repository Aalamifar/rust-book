## نگه داشتن متن UTF-8 در string { #storing-utf-8-encoded-text-with-strings }

در فصل ۴ دربارهٔ string صحبت کردیم. حالا دقیق‌تر سراغش می‌رویم. برنامه‌نویس‌هایی که تازه Rust را شروع کرده‌اند معمولاً به سه دلیل با string به مشکل می‌خورند. Rust خطاهای احتمالی را از همان اول نشان می‌دهد، خود string پیچیده‌تر از چیزی است که خیلی وقت‌ها تصور می‌کنیم، و UTF-8 هم قواعد خودش را دارد. اگر از زبان دیگری به Rust آمده باشید، کنار هم قرار گرفتن این سه مورد ممکن است کار را سخت جلوه دهد.

string را کنار collectionها بررسی می‌کنیم، چون از مجموعه‌ای از byteها ساخته شده و methodهایی دارد که موقع تفسیر آن byteها به‌صورت متن به کار می‌آیند. در این بخش، ساختن، به‌روزرسانی و خواندن `String` را می‌بینیم. این عملیات در collectionهای دیگر هم هستند. بعد تفاوت `String` با بقیه را بررسی می‌کنیم: فرق بین درک انسان و کامپیوتر از متن، indexing در `String` را پیچیده می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="what-is-a-string"></a>

### تعریف string { #defining-strings }

اول روشن کنیم منظورمان از _string_ چیست. خود زبان Rust فقط یک string type دارد، یعنی string slice به شکل `str` که بیشتر آن را به‌شکل borrowed، یعنی `&str`، می‌بینید. در فصل ۴ دربارهٔ string slice حرف زدیم. این‌ها referenceهایی به دادهٔ string با encoding از نوع UTF-8 هستند که جای دیگری ذخیره شده است. مثلاً string literal در فایل binary برنامه ذخیره می‌شود و از نوع string slice است.

type به نام `String` در standard library تعریف شده است. یک string با encoding از نوع UTF-8 است که داده‌اش را در اختیار دارد و می‌تواند تغییر کند و بزرگ‌تر شود. وقتی برنامه‌نویس‌های Rust می‌گویند «string»، ممکن است منظورشان `String` یا string slice به شکل `&str` باشد. تمرکز این بخش بیشتر روی `String` است، اما هر دو type در standard library زیاد به کار می‌روند و هر دو از UTF-8 استفاده می‌کنند.

### ساختن string جدید { #creating-a-new-string }

خیلی از کارهایی که با `Vec<T>` انجام می‌دهیم با `String` هم ممکن است. دلیلش این است که `String` در اصل wrapperی دور یک vector از byteهاست که چند تضمین، محدودیت و قابلیت بیشتر دارد. مثلاً برای ساختن یک نمونهٔ جدید، function به نام `new` برای `Vec<T>` و `String` به شکل مشابهی کار می‌کند. نمونه‌اش را در Listing 8-11 می‌بینید.

<Listing number="8-11" caption="ساختن `String` خالی">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-11/src/main.rs:here}}
```

</Listing>

این خط string خالی تازه‌ای به نام `s` می‌سازد که بعداً می‌توانیم در آن داده بگذاریم. معمولاً از همان اول متنی داریم که می‌خواهیم string را با آن شروع کنیم. در این حالت از method به نام `to_string` استفاده می‌کنیم. هر typeی که trait به نام `Display` را پیاده کند، از جمله string literal، این method را دارد. Listing 8-12 دو نمونه نشان می‌دهد.

<Listing number="8-12" caption="ساختن `String` از string literal با `to_string`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-12/src/main.rs:here}}
```

</Listing>

این کد stringی می‌سازد که مقدار `initial contents` را در خود دارد.

برای ساختن `String` از string literal می‌توانیم از `String::from` هم استفاده کنیم. کد Listing 8-13 همان نتیجه‌ای را می‌دهد که Listing 8-12 با `to_string` به دست می‌آورد.

<Listing number="8-13" caption="ساختن `String` از string literal با `String::from`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-13/src/main.rs:here}}
```

</Listing>

چون string کاربردهای زیادی دارد، چندین API عمومی برای کار با آن داریم. ممکن است بعضی گزینه‌ها مشابه به نظر برسند، ولی هرکدام جای خودشان را دارند. در این مثال، `String::from` و `to_string` یک کار می‌کنند. ببینید کدام‌یک خواناتر است و به سبک کدتان می‌خورد.

string از encoding به شکل UTF-8 استفاده می‌کند، پس هر داده‌ای که درست با UTF-8 کدگذاری شده باشد در آن جا می‌گیرد. در Listing 8-14 چند نمونه می‌بینید.

<Listing number="8-14" caption="ذخیرهٔ عبارت‌های سلام به زبان‌های مختلف در string">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:here}}
```

</Listing>

همهٔ این‌ها مقدارهای معتبر برای `String` هستند.

### به‌روزرسانی string { #updating-a-string }

مثل `Vec<T>`، وقتی دادهٔ بیشتری اضافه می‌کنیم، `String` هم می‌تواند بزرگ‌تر شود و محتوایش تغییر کند. با عملگر `+` یا macro به نام `format!` هم می‌توانیم چند `String` را به هم بچسبانیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="appending-to-a-string-with-push_str-and-push"></a>

#### اضافه کردن متن با `push_str` یا `push` { #appending-with-push_str-or-push }

همان‌طور که در Listing 8-15 می‌بینید، با `push_str` یک string slice را به انتهای `String` اضافه می‌کنیم.

<Listing number="8-15" caption="اضافه کردن string slice به انتهای `String` با `push_str`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-15/src/main.rs:here}}
```

</Listing>

بعد از این دو خط، مقدار `s` برابر `foobar` است. ورودی `push_str` یک string slice است، چون همیشه نمی‌خواهیم ownership ورودی را بگیریم. مثلاً در Listing 8-16 می‌خواهیم بعد از اضافه کردن محتوای `s2` به `s1`، همچنان بتوانیم از `s2` استفاده کنیم.

<Listing number="8-16" caption="استفاده از string slice پس از اضافه کردن محتوایش به `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-16/src/main.rs:here}}
```

</Listing>

اگر `push_str`، ownership مربوط به `s2` را می‌گرفت، دیگر نمی‌توانستیم مقدارش را در خط آخر چاپ کنیم. با string slice، کد همان‌طور که انتظار داریم کار می‌کند.

ورودی `push` یک character است و آن را به انتهای `String` اضافه می‌کند. Listing 8-17 با این method، حرف _l_ را به یک `String` اضافه می‌کند.

<Listing number="8-17" caption="اضافه کردن یک character به `String` با `push`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-17/src/main.rs:here}}
```

</Listing>

در نتیجه مقدار `s`، `lol` می‌شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="concatenation-with-the--operator-or-the-format-macro"></a>

#### چسباندن stringها با `+` یا `format!` { #concatenating-with--or-format }

گاهی می‌خواهیم دو string موجود را به هم بچسبانیم. یکی از راه‌ها، استفاده از عملگر `+` است که در Listing 8-18 می‌بینید.

<Listing number="8-18" caption="ساختن `String` جدید با چسباندن دو `String` به‌وسیلهٔ عملگر `+`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-18/src/main.rs:here}}
```

</Listing>

مقدار `s3`، `Hello, world!` می‌شود. برای اینکه بفهمیم چرا بعد از جمع، دیگر `s1` معتبر نیست و چرا از reference به `s2` استفاده کردیم، باید signature مربوط به method پشت عملگر `+` را ببینیم. این عملگر از method به نام `add` استفاده می‌کند که signature آن تقریباً به این شکل است:

```rust,ignore
fn add(self, s: &str) -> String {
```

در standard library، تعریف `add` را با generics و associated type می‌بینید. اینجا typeهای مشخص را جای آن‌ها گذاشته‌ایم، همان‌طور که موقع فراخوانی این method با مقدارهای `String` رخ می‌دهد. در فصل ۱۰ دربارهٔ generics بیشتر می‌خوانید. با همین signature می‌شود رفتار عملگر `+` را دقیق‌تر فهمید.

اول اینکه جلوی `s2` یک `&` هست. یعنی به string اول، reference مربوط به string دوم را اضافه می‌کنیم. دلیلش parameter به نام `s` در `add` است: به یک `String` فقط می‌توانیم string slice اضافه کنیم و نمی‌شود دو مقدار `String` را مستقیماً جمع کرد. اما `&s2` از نوع `&String` است، در حالی که `add` برای parameter دوم، `&str` می‌خواهد. پس چرا Listing 8-18 compile می‌شود؟

compiler می‌تواند هنگام فراخوانی `add` مقدار `&String` را به `&str` تبدیل کند. Rust برای این کار از deref coercion استفاده می‌کند. اینجا `&s2` به `&s2[..]` تبدیل می‌شود. در فصل ۱۵ دربارهٔ deref coercion بیشتر حرف می‌زنیم. چون `add`، ownership مربوط به parameter به نام `s` را نمی‌گیرد، `s2` بعد از این عملیات همچنان `String` معتبری است.

<!-- BEGIN INTERVENTION: f1ab2171-96f0-4380-b16d-9055a9a00415 -->
دوم اینکه از signature معلوم است `add`، ownership مربوط به `self` را می‌گیرد، چون `self` با `&` نیامده است. پس در Listing 8-18 مقدار `s1` به فراخوانی `add` منتقل می‌شود و بعد از آن نمی‌توانیم از `s1` استفاده کنیم. شاید `let s3 = s1 + &s2;` طوری به نظر برسد که انگار هر دو string کپی می‌شوند و string تازه‌ای ساخته می‌شود. در عمل این سه مرحله انجام می‌شود:
1. `add`، ownership مربوط به `s1` را می‌گیرد،
2. یک کپی از محتوای `s2` به انتهای `s1` اضافه می‌کند،
3. و ownership نتیجه را برمی‌گرداند.

اگر `s1` برای `s2` ظرفیت کافی داشته باشد، حافظهٔ تازه‌ای تخصیص داده نمی‌شود. اگر ظرفیت کافی نباشد، `s1` در داخل فضای بزرگ‌تری می‌گیرد تا محتوای هر دو string در آن جا شود.
<!-- END INTERVENTION -->

اگر بخواهیم چند string را به هم بچسبانیم، استفاده از عملگر `+` سخت می‌شود:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-01-concat-multiple-strings/src/main.rs:here}}
```

در اینجا مقدار `s`، `tic-tac-toe` می‌شود. وجود این همه `+` و `"` خواندن کد را سخت می‌کند. برای چسباندن stringها در حالت‌های پیچیده‌تر، می‌توانیم از macro به نام `format!` استفاده کنیم:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-02-format/src/main.rs:here}}
```

این کد هم `s` را برابر `tic-tac-toe` می‌گذارد. `format!` شبیه `println!` کار می‌کند، ولی خروجی را روی صفحه چاپ نمی‌کند. به‌جایش `String` حاوی خروجی را برمی‌گرداند. نسخهٔ `format!` خواناتر است و کدی که این macro می‌سازد از reference استفاده می‌کند. در نتیجه، این فراخوانی ownership هیچ‌کدام از parameterهایش را نمی‌گیرد.

{{#quiz ../quizzes/ch08-02-string-sec1.toml}}

### استفاده از index در string { #indexing-into-strings }

در خیلی از زبان‌های دیگر، دسترسی به تک‌تک characterهای string با index کاری عادی است. اما اگر با syntax مربوط به indexing بخواهید به بخشی از `String` در Rust دسترسی پیدا کنید، خطا می‌گیرید. کد نامعتبر Listing 8-19 را ببینید.

<Listing number="8-19" caption="تلاش برای دسترسی به یک بخش از `String` با syntax مربوط به indexing">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-19/src/main.rs:here}}
```

</Listing>

این کد به خطای زیر منجر می‌شود:

```console
{{#include ../listings/ch08-common-collections/listing-08-19/output.txt}}
```

پیام خطا روشن است. stringهای Rust از indexing پشتیبانی نمی‌کنند. برای فهمیدن دلیلش، باید ببینیم Rust چطور string را در حافظه نگه می‌دارد.

#### نمایش داخلی { #internal-representation }

`String` یک wrapper روی `Vec<u8>` است. از نمونه‌های معتبر UTF-8 که در Listing 8-14 دیدیم، اول این یکی را در نظر بگیرید:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:spanish}}
```

اینجا `len` برابر `4` است. یعنی vector حاوی string به شکل `"Hola"` چهار byte طول دارد. هر حرف این string در UTF-8 یک byte می‌گیرد. نتیجهٔ خط بعدی شاید غافلگیرتان کند. دقت کنید که حرف اول string، حرف بزرگ سیریلیک _Ze_ است، نه عدد ۳:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:russian}}
```

اگر بپرسیم این string چقدر طول دارد، شاید بگویید ۱۲. جواب Rust در واقع ۲۴ است. این تعداد byte لازم برای encoding متن «Здравствуйте» به UTF-8 است، چون هر Unicode scalar value این عبارت دو byte فضا می‌گیرد. پس index مربوط به byteها همیشه به یک Unicode scalar value کامل نمی‌رسد. برای دیدن مشکل، این کد نامعتبر Rust را در نظر بگیرید:

```rust,ignore,does_not_compile
let hello = "Здравствуйте";
let answer = &hello[0];
```

می‌دانیم که `answer`، حرف اول یعنی `З` نمی‌شود. در UTF-8، byte اول `З` برابر `208` و byte دوم برابر `151` است. شاید به نظر برسد `answer` باید `208` باشد، اما `208` به‌تنهایی character معتبری نیست. کسی که حرف اول را خواسته، احتمالاً انتظار `208` را ندارد، با اینکه در index صفر فقط همین byte وجود دارد. این مسئله برای حروف لاتین هم هست: اگر `&"hi"[0]` معتبر بود و مقدار byte را می‌داد، `104` برمی‌گشت، نه `h`.

Rust جلوی compile چنین کدی را می‌گیرد، چون نتیجه ممکن است برخلاف انتظار باشد و به bugهایی منجر شود که دیر متوجهشان می‌شویم. به این ترتیب سوءتفاهم از همان اول در فرایند توسعه روشن می‌شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="bytes-and-scalar-values-and-grapheme-clusters-oh-my"></a>

#### تفاوت byte، scalar value و grapheme cluster { #bytes-scalar-values-and-grapheme-clusters }

در UTF-8 از دید Rust سه راه مهم برای نگاه کردن به string داریم: به شکل byte، به شکل Unicode scalar value، و به شکل grapheme cluster. grapheme cluster از همه بیشتر به چیزی نزدیک است که در متن یک «حرف» می‌بینیم.

واژهٔ هندی «नमस्ते» به خط Devanagari را در نظر بگیرید. این واژه به شکل vectorی از مقدارهای `u8` ذخیره می‌شود:

```text
[224, 164, 168, 224, 164, 174, 224, 164, 184, 224, 165, 141, 224, 164, 164,
224, 165, 135]
```

این نمایش ۱۸ byte دارد و کامپیوتر در نهایت داده را به همین شکل نگه می‌دارد. اگر همین داده را به شکل Unicode scalar value ببینیم، یعنی همان چیزی که type به نام `char` در Rust نمایش می‌دهد، به این نتیجه می‌رسیم:

```text
['न', 'म', 'स', '्', 'त', 'े']
```

اینجا شش مقدار `char` داریم. مورد چهارم و ششم حرف جداگانه نیستند. آن‌ها نشانه‌هایی‌اند که به‌تنهایی معنی ندارند و به حرف دیگری اضافه می‌شوند. اگر از دید grapheme cluster نگاه کنیم، به چهار واحدی می‌رسیم که یک نفر در آن واژه به شکل حرف می‌بیند:

```text
["न", "म", "स्", "ते"]
```

Rust راه‌های مختلفی برای تفسیر دادهٔ خام string دارد. هر برنامه می‌تواند شیوه‌ای را که به کارش می‌آید انتخاب کند، فرقی نمی‌کند متن به چه زبانی باشد.

دلیل دیگرِ اینکه نمی‌توانیم با index از `String` یک character بگیریم این است که انتظار می‌رود indexing همیشه در زمان ثابت، O(1)، انجام شود. برای `String` نمی‌شود این زمان را تضمین کرد. Rust باید از ابتدای داده تا index موردنظر جلو برود تا بفهمد چند character معتبر آنجا بوده است.

### گرفتن slice از string { #slicing-strings }

indexing در string معمولاً انتخاب خوبی نیست، چون معلوم نیست چه typeی باید برگردد: مقدار byte، character، grapheme cluster یا string slice. اگر واقعاً برای ساختن string slice به index نیاز دارید، Rust می‌خواهد منظورتان را دقیق مشخص کنید.

به‌جای یک عدد در `[]`، می‌توانید درون `[]` یک range بنویسید تا string slice شامل byteهای مشخصی به دست بیاورید:

```rust
let hello = "Здравствуйте";

let s = &hello[0..4];
```

اینجا `s` یک `&str` است که چهار byte اول string را دارد. گفتیم هر کدام از این characterها دو byte می‌گیرد، پس مقدار `s`، `Зд` خواهد بود.

اگر با عبارتی مثل `&hello[0..1]` فقط بخشی از byteهای یک character را در slice بگذاریم، Rust هنگام اجرا panic می‌کند. این شبیه دسترسی به index نامعتبر در vector است:

```console
{{#include ../listings/ch08-common-collections/output-only-01-not-char-boundary/output.txt}}
```

موقع ساختن string slice با range حواستان باشد. range نامعتبر می‌تواند برنامه را متوقف کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="methods-for-iterating-over-strings"></a>

### پیمایش string { #iterating-over-strings }

برای کار با بخش‌های string، از اول مشخص کنید byte می‌خواهید یا character. برای Unicode scalar valueهای جداگانه، از method به نام `chars` استفاده کنید. فراخوانی `chars` روی «Зд» دو مقدار از نوع `char` می‌دهد. می‌توانید روی نتیجه پیمایش کنید و به هر کدام برسید:

```rust
for c in "Зд".chars() {
    println!("{c}");
}
```

خروجی کد این است:

```text
З
д
```

اگر کارتان به دادهٔ خام نیاز دارد، `bytes` هر byte را جداگانه برمی‌گرداند:

```rust
for b in "Зд".bytes() {
    println!("{b}");
}
```

این کد چهار byte تشکیل‌دهندهٔ string را چاپ می‌کند:

```text
208
151
208
180
```

یادتان باشد یک Unicode scalar value معتبر ممکن است از بیش از یک byte تشکیل شده باشد.

جدا کردن grapheme clusterها از string، مثل نمونهٔ خط Devanagari، پیچیده است. standard library برای این کار methodی ارائه نمی‌دهد. اگر به این قابلیت نیاز دارید، crateهای مربوط را در [crates.io](https://crates.io/)<!-- ignore --> پیدا می‌کنید.

<!-- Old headings. Do not remove or links may break. -->

<a id="strings-are-not-so-simple"></a>

### کار با پیچیدگی‌های string { #handling-the-complexities-of-strings }

در مجموع، string جزئیات زیادی دارد و زبان‌های برنامه‌نویسی این جزئیات را به شکل‌های متفاوتی نشان می‌دهند. Rust به‌صورت پیش‌فرض درست رفتار کردن با دادهٔ `String` را در اولویت می‌گذارد، پس لازم است از اول به نحوهٔ کار با UTF-8 فکر کنیم. این انتخاب بعضی پیچیدگی‌هایی را که در زبان‌های دیگر کمتر دیده می‌شوند آشکار می‌کند. در عوض، بعداً درگیر خطاهایی نمی‌شوید که از کار با characterهای غیر ASCII پیش می‌آیند.

standard library با `String` و `&str` ابزارهای زیادی برای این موقعیت‌ها دارد. در مستندات، methodهایی مثل `contains` برای جست‌وجو در string و `replace` برای جایگزین کردن بخشی از string با string دیگر را ببینید.

حالا به موضوع ساده‌تری می‌رسیم: hash map.

{{#quiz ../quizzes/ch08-02-string-sec2.toml}}
