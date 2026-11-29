## تعریف یک enum { #defining-an-enum }

با struct، داده‌ها و fieldهای مرتبط را کنار هم می‌گذاریم. نمونه‌اش `Rectangle` است که `width` و `height` دارد. با enum می‌گوییم یک مقدار فقط می‌تواند یکی از چند حالت باشد. مثلاً اگر یک شکل داشته باشیم، ممکن است `Rectangle`، `Circle` یا `Triangle` باشد. در Rust می‌توانیم این حالت‌ها را در یک enum تعریف کنیم.

فرض کنید برنامه‌ای می‌نویسیم که با آدرس IP کار می‌کند. ببینیم چرا اینجا enum انتخاب مناسبی است. دو استاندارد اصلی برای آدرس‌های IP وجود دارند: نسخهٔ ۴ و نسخهٔ ۶. چون برنامه فقط با همین دو حالت روبه‌رو می‌شود، می‌توانیم هر دو حالت را از قبل فهرست کنیم. نام enumeration هم از همین ایدهٔ فهرست کردن آمده است.

هر آدرس IP یا نسخهٔ ۴ است یا نسخهٔ ۶. یک مقدار از enum هم فقط یکی از variantهای آن را دارد، برای همین enum به این مسئله می‌خورد. با این حال، هر دو نسخه هنوز آدرس IP هستند. در کدی که با هر نوع آدرس IP کار می‌کند، باید هر دو را با یک type نشان دهیم.

این ایده را با تعریف enum به نام `IpAddrKind` و آوردن دو حالت ممکن `V4` و `V6` در کد بیان می‌کنیم. به این حالت‌ها variant می‌گوییم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:def}}
```

حالا `IpAddrKind` یک data type دلخواه است و می‌توانیم در قسمت‌های دیگر کد از آن استفاده کنیم.

### مقدارهای enum { #enum-values }

می‌توانیم به شکل زیر از هر دو variant مربوط به `IpAddrKind` یک instance بسازیم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:instance}}
```

variantهای enum در namespace نام آن قرار دارند و برای جدا کردن این دو از علامت دونقطهٔ دوتایی استفاده می‌کنیم. به این ترتیب، هر دو مقدار `IpAddrKind::V4` و `IpAddrKind::V6` از یک type به نام `IpAddrKind` هستند. حالا می‌توانیم functionی تعریف کنیم که هر مقدار از `IpAddrKind` را بگیرد.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn}}
```

این function را با هر کدام از دو variant می‌توانیم صدا بزنیم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn_call}}
```

enum کاربردهای دیگری هم دارد. تا اینجا فقط می‌دانیم آدرس IP از کدام نسخه است و جایی برای خود دادهٔ آدرس نداریم. بعد از فصل ۵ شاید اولین راهی که به ذهن برسد استفاده از struct باشد، همان‌طور که در Listing 6-1 می‌بینید.

```aquascope,interpreter
#fn main() {
enum IpAddrKind {
    V4,
    V6,
}

struct IpAddr {
    kind: IpAddrKind,
    address: String,
}

let home = IpAddr {
    kind: IpAddrKind::V4,
    address: String::from("127.0.0.1"),
};

let loopback = IpAddr {
    kind: IpAddrKind::V6,
    address: String::from("::1"),
};`[]`
#}
```

یک struct به نام `IpAddr` و دو field تعریف کرده‌ایم. type مربوط به `kind` همان enum به نام `IpAddrKind` است و `address` از type به نام `String` است. از آن دو instance داریم. در `home`، مقدار `kind` برابر `IpAddrKind::V4` و دادهٔ آدرس `127.0.0.1` است. در `loopback` از variant دیگر `IpAddrKind`، یعنی `V6`، استفاده می‌کنیم و آدرسش `::1` است. struct مقدارهای `kind` و `address` را کنار هم می‌گذارد تا مشخص شود هر variant به کدام آدرس مربوط است.

می‌شود همین ایده را فقط با enum کوتاه‌تر نوشت. به‌جای گذاشتن enum داخل struct، داده را مستقیم در هر variant می‌گذاریم. در تعریف جدید `IpAddr`، هر کدام از variantهای `V4` و `V6` یک مقدار `String` همراه خود دارند.

```aquascope,interpreter
#fn main() {    
enum IpAddr {
    V4(String),
    V6(String),
}

let home = IpAddr::V4(String::from("127.0.0.1"));

let loopback = IpAddr::V6(String::from("::1"));`[]`
#}
```

با این کار، struct اضافی لازم نیست. یک ویژگی دیگر enum هم روشن‌تر می‌شود. وقتی variant حاوی داده‌ای تعریف می‌کنیم، نام آن به‌عنوان function سازنده هم به کار می‌رود. یعنی `IpAddr::V4()` فراخوانی functionی است که یک `String` می‌گیرد و یک instance از `IpAddr` برمی‌گرداند. Rust این constructor را هنگام تعریف enum خودکار می‌سازد.

مزیت دیگر این است که type و تعداد داده‌ها می‌تواند از یک variant به variant دیگر فرق کند. آدرس IP نسخهٔ ۴ همیشه چهار بخش عددی دارد که مقدارشان بین ۰ تا ۲۵۵ است. اگر بخواهیم `V4` را با چهار مقدار `u8` و `V6` را با یک `String` نشان دهیم، struct به‌تنهایی این تفاوت را بیان نمی‌کند. در enum می‌توانیم آن را به‌روشنی بنویسیم.

```aquascope,interpreter
#fn main() {
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

let home = IpAddr::V4(127, 0, 0, 1);

let loopback = IpAddr::V6(String::from("::1"));`[]`
#}

```

چند روش برای نگهداری آدرس نسخهٔ ۴ و ۶ دیدیم. کار با آدرس IP و نگه داشتن نسخهٔ آن آن‌قدر رایج است که [standard library تعریف آماده‌ای برایش دارد][IpAddr]<!-- ignore -->. به تعریف `IpAddr` در standard library نگاه کنید. همان enum و variantها را دارد، اما دادهٔ آدرس در هر variant در یک struct متفاوت نگهداری می‌شود.

```rust
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

این کد نشان می‌دهد در variant یک enum می‌توانیم داده‌های مختلفی مثل string، typeهای عددی، struct یا حتی یک enum دیگر بگذاریم. نمونهٔ standard library هم چندان پیچیده‌تر از چیزی نیست که خودمان طراحی کردیم.

با اینکه standard library تعریف `IpAddr` را دارد، هنوز می‌توانیم تعریف خودمان را بدون تداخل به کار ببریم. تعریف standard library را وارد scope نکرده‌ایم. در فصل ۷ یاد می‌گیریم چطور یک type را وارد scope کنیم.

Listing 6-2 نمونهٔ دیگری از enum را نشان می‌دهد. این بار variantها داده‌هایی با typeهای مختلف دارند.

<Listing number="6-2" caption="enum به نام `Message` که variantهایش مقدارهایی با تعداد و type متفاوت نگه می‌دارند">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

</Listing>

این enum چهار variant با شکل‌های مختلف دارد.

- `Quit` هیچ داده‌ای همراهش ندارد.
- `Move` مثل struct چند field نام‌دار دارد.
- `Write` یک `String` دارد.
- `ChangeColor` سه مقدار `i32` دارد.

تعریف variantهای Listing 6-2 شبیه تعریف چند جور struct است. تفاوت این است که از keyword به نام `struct` استفاده نمی‌کنیم و همهٔ variantها زیر یک type به نام `Message` قرار می‌گیرند. اگر برای هر variant یک struct جدا داشتیم، تعریفشان می‌توانست مثل نمونهٔ زیر باشد.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-04-structs-similar-to-message-enum/src/main.rs:here}}
```

اگر از structهای جدا استفاده کنیم، هر کدام type خودش را دارد. آن‌وقت تعریف functionی که هر کدام از این پیام‌ها را بگیرد به سادگی استفاده از enum به نام `Message` در Listing 6-2 نیست. در آن enum همهٔ پیام‌ها یک type دارند.

enum و struct یک شباهت دیگر هم دارند. همان‌طور که با `impl` روی struct، method تعریف می‌کنیم، روی enum هم می‌توانیم method تعریف کنیم. اینجا یک method به نام `call` برای enum به نام `Message` می‌نویسیم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-05-methods-on-enums/src/main.rs:here}}
```

در بدنهٔ method، با `self` به همان مقداری دسترسی داریم که method روی آن صدا زده شده است. در این مثال برای variable به نام `m` مقدار `Message::Write(String::from("hello"))` را ساخته‌ایم. وقتی `m.call()` اجرا شود، `self` در بدنهٔ `call` همین مقدار خواهد بود.

حالا سراغ `Option` می‌رویم که یک enum رایج و مفید در standard library است.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-option-enum-and-its-advantages-over-null-values"></a>

### enum به نام Option { #the-option-enum }

در این بخش یک کاربرد رایج enum را با `Option` می‌بینیم. `Option` در standard library تعریف شده و بیان می‌کند که یک مقدار ممکن است وجود داشته باشد یا وجود نداشته باشد.

مثلاً اگر اولین عضو یک فهرست غیرخالی را بخواهید، یک مقدار می‌گیرید. اگر فهرست خالی باشد، چیزی برای برگشتن وجود ندارد. وقتی این تفاوت را در type system بیان کنیم، compiler می‌تواند بررسی کند که برای هر دو حالت کد نوشته‌اید. این قابلیت جلوی خیلی از bugهای رایج در زبان‌های دیگر را می‌گیرد.

در طراحی زبان، قابلیت‌هایی که کنار گذاشته می‌شوند هم به اندازهٔ قابلیت‌های موجود اهمیت دارند. Rust قابلیت null را که در خیلی از زبان‌ها هست ندارد. _null_ مقداری است که یعنی داده‌ای موجود نیست. در زبان‌های دارای null، variable می‌تواند در یکی از دو حالت null یا غیرـnull باشد.

Tony Hoare، کسی که null را معرفی کرد، در ارائهٔ «Null References: The Billion Dollar Mistake» در سال ۲۰۰۹ این‌طور توضیح داد.

> اسمش را اشتباه میلیارددلاری‌ام می‌گذارم. آن زمان داشتم اولین type system جامع را برای referenceها در یک زبان object-oriented طراحی می‌کردم. هدفم این بود که استفاده از reference همیشه امن باشد و compiler همه‌چیز را خودش بررسی کند. اما چون پیاده‌سازی null reference خیلی آسان بود، نتوانستم از اضافه کردنش صرف‌نظر کنم. این کار به خطاها، آسیب‌پذیری‌ها و از کار افتادن‌های بی‌شماری انجامیده و احتمالاً طی چهل سال گذشته حدود یک میلیارد دلار دردسر و خسارت به بار آورده است.

مشکل وقتی پیش می‌آید که سعی کنیم از null طوری استفاده کنیم که انگار مقدار واقعی دارد. در آن صورت به خطا می‌خوریم. چون در چنین زبان‌هایی null بودن یا نبودن تقریباً همه‌جا مطرح است، این اشتباه خیلی آسان رخ می‌دهد.

با این حال، خود ایدهٔ پشت null مفید است. گاهی یک مقدار به هر دلیلی معتبر نیست یا اصلاً وجود ندارد و باید بتوانیم این حالت را نشان دهیم.

مشکل از شیوهٔ پیاده‌سازی است. Rust null ندارد، اما برای نشان دادن وجود یا نبود یک مقدار، enum به نام `Option<T>` را ارائه می‌کند که [در standard library تعریف شده است][option]<!-- ignore -->.

```rust
enum Option<T> {
    None,
    Some(T),
}
```

`Option<T>` آن‌قدر پرکاربرد است که در prelude قرار دارد و نیازی نیست آن را صریحاً وارد scope کنیم. variantهایش هم در prelude هستند، پس `Some` و `None` را بدون پیشوند `Option::` می‌نویسیم. در عین حال، `Option<T>` یک enum معمولی است و `Some(T)` و `None` variantهای همین type هستند.

شکل `<T>` یک generic type parameter است. در فصل ۱۰ دربارهٔ generics بیشتر می‌خوانید. فعلاً کافی است بدانید `<T>` یعنی variant به نام `Some` در enum به نام `Option` می‌تواند یک داده از هر type بگیرد. هر type مشخصی که به‌جای `T` بگذارید، یک type متفاوت از شکل کلی `Option<T>` می‌سازد. در نمونهٔ زیر با `Option` مقدارهای عددی و char را نگه می‌داریم.

```aquascope,interpreter
#fn main() {
let some_number = Some(5);
let some_char = Some('e');

let absent_number: Option<i32> = None;`[]`
#}
```

type مربوط به `some_number`، `Option<i32>` است. type مربوط به `some_char`، `Option<char>` است و با اولی فرق دارد. Rust type هر دو را از روی مقدار داخل variant به نام `Some` تشخیص می‌دهد. برای `absent_number` باید خودمان type کلی `Option` را بنویسیم. compiler فقط با دیدن `None` نمی‌تواند بفهمد `Some` چه typeی می‌توانست داشته باشد. اینجا برای `absent_number`، type را `Option<i32>` می‌گذاریم.

وقتی `Some` داریم، مقدار وجود دارد و داخل آن است. وقتی `None` داریم، مثل null می‌فهمیم مقدار معتبری در دسترس نیست. پس برتری `Option<T>` چیست؟

`Option<T>` و `T` دو type متفاوت‌اند. compiler اجازه نمی‌دهد `Option<T>` را طوری به کار ببریم که انگار حتماً دادهٔ معتبر دارد. مثلاً کد زیر compile نمی‌شود، چون می‌خواهد یک `i8` را با `Option<i8>` جمع کند.

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/src/main.rs:here}}
```

اگر کد را اجرا کنیم، خطایی شبیه نمونهٔ زیر می‌گیریم.

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/output.txt}}
```

خطا می‌گوید Rust نمی‌داند چطور یک `i8` را با `Option<i8>` جمع کند، چون typeهایشان فرق دارد. وقتی variableی از type به نام `i8` داریم، compiler تضمین می‌کند مقدار معتبر در دسترس است. لازم نیست قبل از هر استفاده null بودن آن را بررسی کنیم. اگر `Option<i8>` یا `Option` مربوط به type دیگری داشته باشیم، باید حالت نبود مقدار را هم در نظر بگیریم و compiler قبل از استفاده از مقدار ما را وادار می‌کند این حالت را پوشش دهیم.

برای انجام عملیات مربوط به `T`، اول باید یک `T` را از `Option<T>` بیرون بیاورید. به این ترتیب از یک اشتباه رایج دربارهٔ null جلوگیری می‌شود: اینکه فکر کنیم مقداری داریم، در حالی که نداریم.

همین که نمی‌توانیم به‌اشتباه فرض کنیم مقداری موجود است، به قابل‌اعتمادتر شدن کد کمک می‌کند. اگر قرار است مقدار گاهی در دسترس نباشد، باید آگاهانه type آن را `Option<T>` بگذاریم. هنگام استفاده، باید حالت نبود مقدار را هم مشخص کنیم. در جاهایی که type شکل `Option<T>` ندارد، می‌توانیم مطمئن باشیم مقدار null نیست. این تصمیم در طراحی Rust، دامنهٔ نبود مقدار را محدود می‌کند و به امن‌تر شدن کد کمک می‌کند.

وقتی یک مقدار `Option<T>` داریم، چطور مقدار `T` را از `Some` بیرون بیاوریم؟ `Option<T>` برای حالت‌های مختلف methodهای زیادی دارد که می‌توانید در [مستنداتش][docs]<!-- ignore --> ببینید. شناخت این methodها هنگام کار با Rust خیلی به کارتان می‌آید.

معمولاً برای استفاده از `Option<T>` کدی می‌خواهیم که هر variant را جداگانه پوشش دهد. بخشی که فقط برای `Some(T)` اجرا می‌شود می‌تواند از `T` داخل آن استفاده کند. بخش دیگری هم مخصوص `None` است و مقدار `T` در دسترس ندارد. expression به نام `match` یک سازوکار control flow است که همین کار را برای enum انجام می‌دهد. بر اساس variant فعلی تصمیم می‌گیرد چه کدی اجرا شود و آن کد می‌تواند از دادهٔ داخل variant استفاده کند.

{{#quiz ../quizzes/ch06-01-defining-an-enum.toml}}

[IpAddr]: https://doc.rust-lang.org/std/net/enum.IpAddr.html
[option]: https://doc.rust-lang.org/std/option/enum.Option.html
[docs]: https://doc.rust-lang.org/std/option/enum.Option.html
