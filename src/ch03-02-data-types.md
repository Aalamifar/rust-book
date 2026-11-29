## data typeها { #data-types }

هر مقدار در Rust یک _data type_ دارد. data type مشخص می‌کند با چه نوع داده‌ای سروکار داریم تا Rust بداند چطور با آن کار کند. اینجا دو دسته را بررسی می‌کنیم: scalar و compound.

Rust یک زبان _statically typed_ است. یعنی type همهٔ variableها باید در compile time معلوم باشد. compiler معمولاً از مقدار و شیوهٔ استفاده از آن type را تشخیص می‌دهد. وقتی چند type ممکن باشند، باید type annotation اضافه کنیم. مثلاً در بخش [«مقایسهٔ حدس با عدد مخفی»][comparing-the-guess-to-the-secret-number]<!-- ignore --> از فصل ۲، هنگام تبدیل `String` به عدد با `parse`، به این شکل type را مشخص کردیم.

```rust
let guess: u32 = "42".parse().expect("Not a number!");
```

اگر type annotation به شکل `: u32` را از کد قبلی برداریم، Rust خطای زیر را نشان می‌دهد. compiler برای تشخیص type به اطلاعات بیشتری نیاز دارد.

```console
{{#include ../listings/ch03-common-programming-concepts/output-only-01-no-type-annotations/output.txt}}
```

برای data typeهای دیگر هم type annotationهای متفاوتی می‌بینید.

### typeهای scalar { #scalar-types }

یک type از دستهٔ _scalar_ یک مقدار تکی را نمایش می‌دهد. چهار دستهٔ اصلی scalar در Rust عبارت‌اند از integer، floating-point، Boolean و character. شاید از زبان‌های دیگر با آن‌ها آشنا باشید. ببینیم در Rust چطور کار می‌کنند.

#### typeهای integer { #integer-types }

_integer_ عددی بدون بخش کسری است. در فصل ۲ یکی از این typeها به نام `u32` را به کار بردیم. `u32` یعنی مقدار باید یک integer از نوع unsigned باشد و ۳۲ bit فضا بگیرد. typeهای signed با `i` به‌جای `u` شروع می‌شوند. جدول 3-1 typeهای integer داخلی Rust را نشان می‌دهد. برای تعیین type یک integer می‌توانید یکی از این موارد را انتخاب کنید.

<span class="caption">جدول 3-1: typeهای integer در Rust</span>

| اندازه | Signed | Unsigned |
| --- | --- | --- |
| ۸ bit | `i8` | `u8` |
| ۱۶ bit | `i16` | `u16` |
| ۳۲ bit | `i32` | `u32` |
| ۶۴ bit | `i64` | `u64` |
| ۱۲۸ bit | `i128` | `u128` |
| بسته به architecture | `isize` | `usize` |

هر type در جدول اندازهٔ مشخصی دارد و signed یا unsigned است. نوع _signed_ می‌تواند عدد منفی هم داشته باشد. نوع _unsigned_ فقط عددهای نامنفی را نگه می‌دارد و به علامت نیاز ندارد. مثل نوشتن عدد روی کاغذ است. وقتی علامت مهم باشد، می‌توانیم مثبت یا منفی بودن را بنویسیم. اگر از قبل معلوم باشد عدد منفی نمی‌شود، نیازی به علامت نیست. عددهای signed با نمایش [two’s complement][twos-complement]<!-- ignore --> ذخیره می‌شوند.

هر type از نوع signed عددهای <bdi dir="ltr">−(2<sup>n − 1</sup>)</bdi> تا <bdi dir="ltr">2<sup>n − 1</sup> − 1</bdi> را شامل می‌شود. _n_ تعداد bitهای آن type است. مثلاً `i8` از <bdi dir="ltr">−(2<sup>7</sup>)</bdi> تا <bdi dir="ltr">2<sup>7</sup> − 1</bdi>، یعنی منفی ۱۲۸ تا ۱۲۷، جا دارد. نوع unsigned از صفر تا <bdi dir="ltr">2<sup>n</sup> − 1</bdi> را نگه می‌دارد. پس `u8` از صفر تا <bdi dir="ltr">2<sup>8</sup> − 1</bdi>، یعنی ۲۵۵، جا دارد.

اندازهٔ `isize` و `usize` به architecture کامپیوتری بستگی دارد که برنامه روی آن اجرا می‌شود. روی architecture ۶۴ بیتی، ۶۴ bit و روی architecture ۳۲ بیتی، ۳۲ bit فضا می‌گیرند.

integer literal را به هر کدام از شکل‌های جدول 3-2 می‌شود نوشت. برای literal عددی که می‌تواند چند type داشته باشد، یک type suffix مثل `57u8` type را مشخص می‌کند. برای خواناتر شدن عدد می‌توانید از `_` به‌عنوان جداکننده استفاده کنید. مثلاً `1_000` و `1000` مقدار یکسانی دارند.

<span class="caption">جدول 3-2: integer literalها در Rust</span>

| شکل literal | نمونه |
| --- | --- |
| Decimal | `98_222` |
| Hex | `0xff` |
| Octal | `0o77` |
| Binary | `0b1111_0000` |
| Byte (فقط `u8`) | `b'A'` |

کدام type عددی مناسب است؟ اگر مطمئن نیستید، پیش‌فرض Rust معمولاً شروع خوبی است. type پیش‌فرض integer، `i32` است. بیشتر وقت‌ها `isize` یا `usize` را برای indexing در یک collection می‌بینید.

> ##### مفهوم integer overflow { #integer-overflow }
>
> فرض کنید variableی از نوع `u8` دارید که از صفر تا ۲۵۵ را نگه می‌دارد. اگر بخواهید مقدار بیرون از بازه مثل ۲۵۶ را در آن قرار دهید، _integer overflow_ رخ می‌دهد. این اتفاق دو رفتار ممکن دارد. در حالت debug، هنگام compile بررسی‌هایی اضافه می‌شوند که در صورت overflow در runtime باعث _panic_ می‌شوند. Rust وقتی برنامه با خطا خارج می‌شود به این رفتار _panicking_ می‌گوید. در بخش [«خطاهای غیرقابل‌بازیابی با `panic!`»][unrecoverable-errors-with-panic]<!-- ignore --> از فصل ۹ بیشتر درباره‌اش می‌خوانید.
>
> وقتی با flag به شکل `--release` در حالت release، برنامه را compile می‌کنید، Rust بررسی overflow که به panic منجر می‌شود را اضافه نمی‌کند. در عوض _two’s complement wrapping_ انجام می‌دهد. یعنی مقدارهای بالاتر از سقف type دوباره از پایین بازه شروع می‌شوند. برای `u8`، عدد ۲۵۶ به صفر و ۲۵۷ به یک تبدیل می‌شود. برنامه panic نمی‌کند، اما احتمالاً مقدار variable چیزی نیست که انتظار داشتید. تکیه به این wrapping خطا محسوب می‌شود.
>
> برای رسیدگی آگاهانه به overflow، می‌توانید از این گروه methodهای standard library برای typeهای عددی primitive استفاده کنید.
>
> - با methodهای `wrapping_*` مثل `wrapping_add` در همهٔ حالت‌ها wrapping انجام دهید.
> - با methodهای `checked_*` در صورت overflow مقدار `None` بگیرید.
> - با methodهای `overflowing_*` هم نتیجه را بگیرید و هم یک Boolean که نشان می‌دهد overflow رخ داده یا نه.
> - با methodهای `saturating_*` نتیجه را در کمینه یا بیشینهٔ بازه نگه دارید.

#### typeهای floating-point { #floating-point-types }

Rust دو type از دستهٔ primitive برای _floating-point number_ دارد، یعنی عددهایی که می‌توانند بخش اعشاری داشته باشند. `f32` و `f64` به‌ترتیب ۳۲ و ۶۴ bit هستند. پیش‌فرض `f64` است، چون روی CPUهای جدید سرعتش تقریباً مثل `f32` است و دقت بیشتری دارد. همهٔ typeهای floating-point از نوع signed هستند.

این مثال کاربرد floating-pointها را نشان می‌دهد.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-06-floating-point/src/main.rs}}
```

نمایش floating-pointها از استاندارد IEEE-754 پیروی می‌کند.

#### عملیات عددی { #numeric-operations }

Rust برای همهٔ typeهای عددی عملیات پایهٔ جمع، تفریق، ضرب، تقسیم و باقی‌مانده را دارد. تقسیم integer بخش کسری را به‌سمت صفر حذف می‌کند. کد زیر هر عملیات را در یک statement از نوع `let` نشان می‌دهد.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-07-numeric-operations/src/main.rs}}
```

هر expression در این statementها یک operator ریاضی دارد و به یک مقدار می‌رسد. آن مقدار را به یک variable bind می‌کنیم. [پیوست B][appendix_b]<!-- ignore --> فهرست operatorهای Rust را دارد.

#### نوع Boolean { #the-boolean-type }

مثل بیشتر زبان‌ها، Boolean در Rust دو مقدار ممکن دارد: `true` و `false`. هر Boolean یک byte فضا می‌گیرد. این type را با `bool` مشخص می‌کنیم. این هم یک مثال.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-08-boolean/src/main.rs}}
```

مقدارهای Boolean بیشتر در شرط‌ها استفاده می‌شوند، مثلاً در expression از نوع `if`. در بخش [«control flow»][control-flow]<!-- ignore --> با روش کار `if` در Rust آشنا می‌شویم.

#### نوع character { #the-character-type }

ابتدایی‌ترین type برای نمایش حرف‌ها و نشانه‌ها در Rust، `char` است. در این مثال چند مقدار `char` تعریف می‌کنیم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-09-char/src/main.rs}}
```

برای `char` از single quote و برای string literal از double quote استفاده می‌کنیم. `char` چهار byte است و یک Unicode scalar value را نمایش می‌دهد، پس خیلی بیشتر از ASCII را پوشش می‌دهد. حرف‌های دارای accent، نویسه‌های چینی، ژاپنی و کره‌ای، emojiها و فاصله‌های بدون عرض هم می‌توانند مقدار `char` باشند. بازه‌های معتبر Unicode scalar value از `U+0000` تا `U+D7FF` و از `U+E000` تا `U+10FFFF` هستند و دو سر بازه را شامل می‌شوند. با این حال، چیزی که ما در زبان روزمره یک «حرف» یا «نویسه» می‌دانیم همیشه با `char` یکی نیست. در [«ذخیرهٔ متن UTF-8 در string»][strings]<!-- ignore --> از فصل ۸ موضوع را دقیق‌تر بررسی می‌کنیم.

{{#quiz ../quizzes/ch03-02-data-types-sec1-scalar.toml}}

### typeهای compound { #compound-types }

با _compound type_ چند مقدار را در یک type کنار هم می‌گذاریم. Rust دو compound type پایه دارد: tuple و array.

#### نوع tuple { #the-tuple-type }

_tuple_ راهی عمومی برای گروه کردن چند مقدار با typeهای مختلف است. اندازهٔ tuple بعد از تعریف ثابت می‌ماند و تعداد عضوهایش کم یا زیاد نمی‌شود.

برای ساخت tuple، مقدارها را با ویرگول از هم جدا می‌کنیم و داخل پرانتز می‌گذاریم. هر جای tuple type خودش را دارد و این typeها لازم نیست یکسان باشند. در این مثال type annotation اختیاری را نوشته‌ایم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-10-tuples/src/main.rs}}
```

variable به نام `tup` به کل tuple bind می‌شود، چون tuple در مجموع یک مقدار compound است. برای بیرون آوردن مقدارهای تکی، می‌توانیم با pattern matching آن را destructure کنیم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-11-destructuring-tuples/src/main.rs}}
```

برنامه اول یک tuple می‌سازد و به `tup` می‌دهد. بعد با یک pattern در `let`، مقدارهای `tup` را به سه variable جداگانهٔ `x`، `y` و `z` می‌دهد. به این کار _destructuring_ می‌گوییم، چون یک tuple را به سه بخش می‌شکنیم. در آخر برنامه مقدار `y`، یعنی `6.4`، را چاپ می‌کند.

می‌توان به عضو tuple مستقیم هم دسترسی داشت. بعد از نقطه (`.`)، index عضو مورد نظر را بنویسید.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-12-tuple-indexing/src/main.rs}}
```

برنامه tuple به نام `x` را می‌سازد و بعد با index هر عضو به آن دسترسی پیدا می‌کند. مثل خیلی از زبان‌ها، اولین index در tuple صفر است.

tuple بدون عضو نام ویژه‌ای دارد: _unit_. هم مقدارش و هم type آن را به‌شکل `()` می‌نویسیم. این شکل می‌تواند مقدار خالی یا return type خالی را نشان دهد. expressionی که مقدار دیگری برنمی‌گرداند، به‌طور ضمنی unit می‌دهد.

عضوهای یک tuple از نوع mutable را جداگانه هم می‌توان تغییر داد.

<span class="filename">نام فایل: src/main.rs</span>

```rust
fn main() {
    let mut x: (i32, i32) = (1, 2);
    x.0 = 0;
    x.1 += 5;
}
```

برنامه عضو اول را صفر می‌کند و پنج واحد به عضو دوم می‌افزاید. مقدار نهایی `x` برابر `(0, 7)` است.

#### نوع array { #the-array-type }

_array_ راه دیگری برای نگه‌داشتن چند مقدار در یک collection است. در array همهٔ عضوها باید یک type داشته باشند، در حالی که در tuple ممکن است متفاوت باشند. در Rust، برخلاف بعضی زبان‌ها، طول array ثابت است.

برای نوشتن مقدارهای array، آن‌ها را با ویرگول جدا می‌کنیم و داخل کروشه می‌گذاریم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-13-arrays/src/main.rs}}
```

array وقتی مفید است که بخواهید داده روی stack باشد، مثل typeهایی که تا اینجا دیدیم، یا تعداد عضوهای ثابت داشته باشید. stack و heap را در [فصل ۴][stack-and-heap]<!-- ignore --> دقیق‌تر می‌بینیم. array به اندازهٔ vector انعطاف ندارد. vector در standard library نوع مشابهی از collection است که می‌تواند بزرگ و کوچک شود، چون محتوایش روی heap است. اگر میان array و vector شک دارید، احتمالاً vector انتخاب مناسب‌تری است. در [فصل ۸][vectors]<!-- ignore --> با vector بیشتر آشنا می‌شوید.

وقتی تعداد عضوها را می‌دانید و قرار نیست عوض شود، array مناسب‌تر است. مثلاً برای نام ماه‌ها احتمالاً array انتخاب می‌کنید، چون همیشه ۱۲ عضو دارید.

```rust
let months = ["January", "February", "March", "April", "May", "June", "July",
              "August", "September", "October", "November", "December"];
```

برای نوشتن type یک array، در کروشه ابتدا type عضو، بعد semicolon و سپس تعداد عضوها را می‌نویسیم.

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

اینجا `i32` type هر عضو است. عدد `5` بعد از semicolon یعنی array پنج عضو دارد.

اگر بخواهید در شروع همهٔ عضوها یک مقدار داشته باشند، در کروشه مقدار اولیه، semicolon و طول array را بنویسید.

```rust
let a = [3; 5];
```

array به نام `a`، تعداد `5` عضو دارد که همه در ابتدا مقدار `3` دارند. این شکل کوتاه‌تر `let a = [3, 3, 3, 3, 3];` است.

<!-- Old headings. Do not remove or links may break. -->
<a id="accessing-array-elements"></a>

#### دسترسی به عضوهای array { #array-element-access }

array یک تکهٔ پیوسته از حافظه با اندازهٔ ثابت و مشخص است که می‌تواند روی stack قرار بگیرد. با indexing به عضوهای array دسترسی پیدا می‌کنیم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-14-array-indexing/src/main.rs}}
```

در این مثال `first` مقدار `1` را می‌گیرد، چون این مقدار در index به‌شکل `[0]` است. `second` مقدار `2` را از index به‌شکل `[1]` می‌گیرد.

#### دسترسی با index نامعتبر { #invalid-array-element-access }

اگر index از آخر array عبور کند چه می‌شود؟ فرض کنید مثل بازی فصل ۲ با این کد یک index از کاربر بگیریم.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore,panics
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access/src/main.rs}}
```

کد compile می‌شود. اگر با `cargo run` اجرایش کنید و یکی از مقدارهای `0`، `1`، `2`، `3` یا `4` را بدهید، مقدار همان index در array چاپ می‌شود. اگر عددی خارج از بازه، مثلاً `10`، وارد کنید، خروجی شبیه نمونهٔ زیر است.

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access
cargo run
10
-->

```console
thread 'main' panicked at src/main.rs:19:19:
index out of bounds: the len is 5 but the index is 10
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

وقتی برنامه خواست از index نامعتبر استفاده کند، در runtime خطا گرفت. با پیام خطا خارج شد و به statement آخر `println!` نرسید. هنگام indexing، Rust بررسی می‌کند که index از طول array کوچک‌تر باشد. اگر برابر یا بزرگ‌تر باشد، برنامه panic می‌کند. این بررسی اینجا باید در runtime انجام شود، چون compiler نمی‌داند کاربر بعداً چه عددی می‌دهد.

این نمونه‌ای از memory safety در Rust است. در بسیاری از زبان‌های سطح پایین، این بررسی انجام نمی‌شود و index اشتباه ممکن است به دسترسی به حافظهٔ نامعتبر منجر شود. Rust در این موقعیت برنامه را متوقف می‌کند تا آن دسترسی رخ ندهد. در فصل ۹ می‌بینید چطور با error handling در Rust، کد خوانا و امن بنویسید که چنین خطاهایی را کنترل کند.

{{#quiz ../quizzes/ch03-02-data-types-sec2-compound.toml}}

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[twos-complement]: https://en.wikipedia.org/wiki/Two%27s_complement
[control-flow]: ch03-05-control-flow.html#control-flow
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[stack-and-heap]: ch04-01-what-is-ownership.html
[vectors]: ch08-01-vectors.html
[unrecoverable-errors-with-panic]: ch09-01-unrecoverable-errors-with-panic.html
[wrapping]: https://doc.rust-lang.org/std/num/struct.Wrapping.html
[appendix_b]: appendix-02-operators.md
