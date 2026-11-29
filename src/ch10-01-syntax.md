## generic data type { #generic-data-types }

با generics می‌شود تعریف یک آیتم، مثلاً امضای function یا یک struct، را یک بار نوشت و با چند data type مشخص به کار برد. اول می‌بینیم چطور function، struct، enum و method را به کمک generics تعریف کنیم. بعد اثر آن بر سرعت اجرا را بررسی می‌کنیم.

### در تعریف function { #in-function-definitions }

برای تعریف function عمومی، generics را در بخش امضا می‌گذاریم، همان‌جایی که معمولاً data type مربوط به parameter ها و مقدار برگشتی را می‌نویسیم. با این کار بدون تکرار کد، دست فراخواننده را بازتر می‌گذاریم.

در ادامهٔ مثال `largest`، نمونهٔ ۱۰-۴ دو function نشان می‌دهد که هر دو بزرگ‌ترین مقدار یک slice را پیدا می‌کنند. بعد آن‌ها را با generics در یک function ترکیب می‌کنیم.

<Listing number="10-4" file-name="src/main.rs" caption="دو function که فقط در نام و type های امضایشان تفاوت دارند">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-04/src/main.rs:here}}
```

</Listing>

`largest_i32` همان نسخهٔ نمونهٔ ۱۰-۳ است که بزرگ‌ترین `i32` را در slice پیدا می‌کند. `largest_char` بزرگ‌ترین `char` را پیدا می‌کند. بدنه‌ها یکسان‌اند. با اضافه کردن generic type parameter به یک function، تکرار را حذف می‌کنیم.

برای مشخص کردن type ها در function تازه، مثل parameter های مقداری باید برای type parameter هم نام بگذاریم. هر identifier مجازی قابل‌استفاده است. اینجا `T` را انتخاب می‌کنیم چون در Rust نام type parameter معمولاً کوتاه، اغلب یک حرف، و مطابق UpperCamelCase است. `T` کوتاه‌شدهٔ _type_ و انتخاب معمول برنامه‌نویس‌های Rust است.

وقتی از parameter در بدنه استفاده می‌کنیم، نامش را در امضا اعلان می‌کنیم تا compiler بداند به چه چیزی اشاره دارد. برای type parameter هم باید پیش از استفاده از نامش در امضا، آن را اعلان کنیم. برای تعریف `largest`، نام type را داخل angle bracket یعنی `<>` بین نام function و فهرست parameter ها می‌گذاریم:

```rust,ignore
fn largest<T>(list: &[T]) -> &T {
```

این تعریف را این‌طور می‌خوانیم: «`largest` برای یک type به نام `T` تعریف شده است.» یک parameter به نام `list` می‌گیرد که slice ای از مقدارهای `T` است. `largest` یک reference به مقداری از همان `T` برمی‌گرداند.

نمونهٔ ۱۰-۵ تعریف مشترک `largest` و generic type آن را در امضا نشان می‌دهد. همین نمونه نشان می‌دهد می‌شود آن را با slice ای از `i32` یا `char` صدا زد. البته هنوز compile نمی‌شود.

<Listing number="10-5" file-name="src/main.rs" caption="function به نام `largest` با generic type parameter. این نسخه هنوز compile نمی‌شود">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/src/main.rs}}
```

</Listing>

اگر همین حالا کد را compile کنیم، این خطا را می‌گیریم:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/output.txt}}
```

<!-- BEGIN INTERVENTION: 0aad53ff-89d7-4d14-8e3d-c17809220252 -->
مشکل این است که `largest` وقتی `&[T]` می‌گیرد، نمی‌تواند دربارهٔ `T` هیچ فرضی داشته باشد. ممکن است `i32`، `String` یا [`File`](https://doc.rust-lang.org/std/fs/struct.File.html) باشد. اما `largest` لازم دارد مقدارهای `T` با `>` مقایسه شوند. یعنی `T` باید `PartialOrd` را پیاده‌سازی کند، trait ی که در بخش بعد توضیح می‌دهیم. `i32` و `String` قابل‌مقایسه‌اند، ولی `File` این امکان را ندارد.

در زبانی مثل C++ با [template](https://en.cppreference.com/w/cpp/language/templates)، compiler به پیاده‌سازی `largest` ایراد نمی‌گیرد، ولی موقع فراخوانی روی slice ای مثل `&[File]` خطا می‌دهد. Rust می‌خواهد توانایی موردنیاز generic type را از قبل اعلام کنید. اگر `T` باید قابل‌مقایسه باشد، `largest` باید این شرط را بیان کند. خطای compiler می‌گوید تا `T` محدود نشود، `largest` compile نمی‌شود.

در Java همهٔ object ها method های پایه‌ای مثل [`Object.toString()`](https://docs.oracle.com/javase/7/docs/api/java/lang/Object.html#toString()) دارند. Rust چنین مجموعهٔ پایه‌ای ندارد. `T` بدون محدودیت توانایی مشخصی ندارد: نمی‌توان آن را چاپ، clone یا تغییر داد. البته می‌شود آن را drop کرد.
<!-- END INTERVENTION -->

### در تعریف struct { #in-struct-definitions }

با syntax به شکل `<>` می‌توانیم یک یا چند field در struct را با generic type parameter تعریف کنیم. نمونهٔ ۱۰-۶ یک `Point<T>` می‌سازد که مختصات `x` و `y` را از هر type ی می‌گیرد.

<Listing number="10-6" file-name="src/main.rs" caption="struct به نام `Point<T>` با مقدارهای `x` و `y` از type به نام `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-06/src/main.rs}}
```

</Listing>

syntax مربوط به generics در struct شبیه function است. اول type parameter را درست بعد از نام struct در angle bracket اعلان می‌کنیم. بعد در تعریف struct، هرجا type مشخص می‌نوشتیم، همان generic type را می‌گذاریم.

برای `Point<T>` تنها یک generic type داریم. یعنی `x` و `y` هر دو *همان* type به نام `T` هستند، هرچه که باشد. اگر مثل نمونهٔ ۱۰-۷ یک instance از `Point<T>` با دو type متفاوت بسازیم، کد compile نمی‌شود.

<Listing number="10-7" file-name="src/main.rs" caption="`x` و `y` باید یک type داشته باشند چون هر دو با همان `T` تعریف شده‌اند">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/src/main.rs}}
```

</Listing>

وقتی عدد صحیح `5` را به `x` می‌دهیم، compiler می‌فهمد `T` در این instance از `Point<T>` یک عدد صحیح است. بعد به `y` که همان type را دارد `4.0` می‌دهیم و خطای ناهماهنگی type می‌گیریم:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/output.txt}}
```

اگر بخواهیم `x` و `y` در `Point` بتوانند type های متفاوتی داشته باشند، دو generic type parameter تعریف می‌کنیم. در نمونهٔ ۱۰-۸، تعریف `Point` را روی `T` و `U` می‌گذاریم. `x` از `T` و `y` از `U` است.

<Listing number="10-8" file-name="src/main.rs" caption="`Point<T, U>` دو generic type دارد تا `x` و `y` بتوانند متفاوت باشند">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-08/src/main.rs}}
```

</Listing>

حالا همهٔ instance های `Point` در مثال معتبرند. می‌توانید هر تعداد generic type parameter که لازم دارید به تعریف اضافه کنید، ولی وقتی تعدادشان زیاد شود، خواندن کد دشوار می‌شود. این می‌تواند نشانه‌ای باشد که بهتر است برنامه را به بخش‌های کوچک‌تر تقسیم کنید.

### در تعریف enum { #in-enum-definitions }

مثل struct، می‌توانیم enum را طوری تعریف کنیم که variant های آن generic data type داشته باشند. دوباره به `Option<T>` از standard library نگاه کنید که در فصل ۶ دیدیم:

```rust
enum Option<T> {
    Some(T),
    None,
}
```

حالا تعریفش روشن‌تر است. `Option<T>` روی `T` تعریف شده و دو variant دارد. `Some` یک مقدار از type به نام `T` دارد و `None` هیچ مقداری ندارد. با `Option<T>` مفهوم داشتن یا نداشتن یک مقدار را بیان می‌کنیم و چون تعریف generic است، فرقی نمی‌کند آن مقدار چه type ی دارد.

enum می‌تواند چند generic type هم داشته باشد. `Result` که در فصل ۹ دیدیم یک نمونه است:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`Result` روی `T` و `E` تعریف شده و دو variant دارد. `Ok` یک مقدار از `T` دارد و `Err` یک مقدار از `E`. این تعریف برای هر عملی که ممکن است موفق شود و مقداری از `T` بدهد، یا شکست بخورد و خطایی از `E` بدهد، مناسب است. در نمونهٔ ۹-۳ برای باز کردن فایل از همین استفاده کردیم: `T` در موفقیت `std::fs::File` و `E` در صورت مشکل `std::io::Error` بود.

اگر چند تعریف struct یا enum دارید که فقط در type مقدارهایشان تفاوت دارند، می‌توانید با generic type از تکرار جلوگیری کنید.

### در تعریف method { #in-method-definitions }

همان‌طور که در فصل ۵ دیدیم، می‌شود برای struct و enum، method نوشت. در تعریف آن‌ها هم می‌توان از generic type استفاده کرد. نمونهٔ ۱۰-۹ همان `Point<T>` نمونهٔ ۱۰-۶ را با method به نام `x` نشان می‌دهد.

<Listing number="10-9" file-name="src/main.rs" caption="method به نام `x` روی `Point<T>` که یک reference به field به نام `x` از نوع `T` می‌دهد">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-09/src/main.rs}}
```

</Listing>

اینجا `x` روی `Point<T>` تعریف شده است و reference به دادهٔ درون field به نام `x` را برمی‌گرداند.

باید `T` را درست بعد از `impl` اعلان کنیم تا بتوانیم بنویسیم method ها روی `Point<T>` پیاده می‌شوند. با این اعلان، Rust می‌فهمد `T` داخل angle bracket در `Point` یک generic type است. می‌توانستیم نام parameter را با نامی که در تعریف struct آمده متفاوت انتخاب کنیم، ولی معمولاً یکی می‌گذارند. method در `impl` عمومی، روی هر instance تعریف می‌شود و فرقی نمی‌کند در نهایت چه type مشخصی جای generic type قرار بگیرد.

در تعریف method می‌شود generic type را هم محدود کرد. مثلاً method را فقط روی `Point<f32>` بنویسیم، نه `Point<T>` با هر type ی. در نمونهٔ ۱۰-۱۰ چون `f32` مشخص است، بعد از `impl` هیچ type ی اعلان نمی‌کنیم.

<Listing number="10-10" file-name="src/main.rs" caption="block از نوع `impl` که فقط برای struct با یک type مشخص به‌جای `T` کاربرد دارد">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-10/src/main.rs:here}}
```

</Listing>

یعنی `Point<f32>` یک method به نام `distance_from_origin` دارد و دیگر instance های `Point<T>` که `T` در آن‌ها `f32` نیست، این method را ندارند. method فاصلهٔ نقطه را از مبدأ با مختصات (۰٫۰، ۰٫۰) حساب می‌کند. عمل‌های ریاضی آن فقط برای floating-point type موجودند.

<!-- BEGIN INTERVENTION: 694bb2d0-f2e6-4b0b-a3e7-2d9f9e8b3d09 -->
نمی‌توانید به این شکل هم یک method عمومی و هم یک method اختصاصی هم‌نام پیاده کنید. اگر `distance_from_origin` را هم برای هر `T` و هم جداگانه برای `f32` بنویسید، compiler کد را رد می‌کند. Rust هنگام فراخوانی `Point<f32>::distance_from_origin` نمی‌داند کدام پیاده‌سازی را انتخاب کند. در کل، Rust سازوکاری مثل inheritance در زبان‌های object-oriented برای اختصاصی کردن method ندارد. یک استثنا، default trait method، را در بخش بعد می‌بینیم.
<!-- END INTERVENTION -->

generic type parameter های تعریف struct لزوماً همان parameter های امضای method آن نیستند. نمونهٔ ۱۰-۱۱ برای روشن‌تر شدن این فرق، در `Point` از `X1` و `Y1` و در امضای `mixup` از `X2` و `Y2` استفاده می‌کند. method یک `Point` تازه می‌سازد که `x` از `self` یعنی `Point` فعلی و از type به نام `X1`، و `y` از `Point` دریافتی و از type به نام `Y2` می‌آید.

<Listing number="10-11" file-name="src/main.rs" caption="method با generic type هایی متفاوت از تعریف struct">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-11/src/main.rs}}
```

</Listing>

در `main`، یک `Point` با `x` از نوع `i32` و مقدار `5` و `y` از نوع `f64` و مقدار `10.4` داریم. `p2` یک `Point` با string slice به‌عنوان `x` و مقدار `"Hello"` و `char` به‌عنوان `y` و مقدار `c` است. با فراخوانی `mixup` روی `p1` و دادن `p2`، مقدار `p3` را می‌گیریم. چون `x` از `p1` آمده، در `p3` از نوع `i32` است. چون `y` از `p2` آمده، در `p3` از نوع `char` است. فراخوانی `println!` عبارت `p3.x = 5, p3.y = c` را چاپ می‌کند.

این مثال نشان می‌دهد گاهی بعضی generic parameter ها کنار `impl` و بعضی در تعریف method اعلان می‌شوند. `X1` و `Y1` بعد از `impl` می‌آیند چون به تعریف struct مربوط‌اند. `X2` و `Y2` بعد از `fn mixup` می‌آیند چون فقط به همان method مربوط‌اند.

### عملکرد کدی که از generics استفاده می‌کند { #performance-of-code-using-generics }

شاید فکر کنید generic type parameter در runtime هزینه دارد. استفاده از آن برنامه را نسبت به استفاده از type های مشخص کندتر نمی‌کند.

Rust هنگام compile، برای کد generic کاری به نام _monomorphization_ انجام می‌دهد. یعنی type های مشخصی را که واقعاً استفاده شده‌اند جای generic type می‌گذارد و کد مخصوص آن‌ها را می‌سازد. compiler برعکس کاری عمل می‌کند که در نمونهٔ ۱۰-۵ برای ساختن function عمومی کردیم. همهٔ جاهایی را که کد generic فراخوانی شده بررسی می‌کند و برای type های مشخص کد تولید می‌کند.

با enum عمومی `Option<T>` از standard library ببینیم این کار چطور انجام می‌شود:

```rust
let integer = Some(5);
let float = Some(5.0);
```

هنگام compile، compiler از مقدارهای نمونه‌های `Option<T>` می‌فهمد دو نوع `Option<T>` داریم: یکی `i32` و یکی `f64`. تعریف عمومی را به دو تعریف ویژهٔ همان type ها گسترش می‌دهد و تعریف عمومی `Option<T>` را با آن‌ها جایگزین می‌کند.

نتیجهٔ monomorphization شبیه کد زیر است. compiler نام‌های دیگری انتخاب می‌کند و این نام‌ها فقط برای توضیح‌اند:

<Listing file-name="src/main.rs">

```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}

fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```

</Listing>

تعریف عمومی `Option<T>` با تعریف‌های مشخصی که compiler ساخته جایگزین می‌شود. چون Rust در زمان compile برای هر مورد کد با type مشخص می‌سازد، generics در runtime هزینهٔ اضافه ندارد. رفتار برنامه همان است که اگر هر تعریف را خودمان دستی نوشته بودیم. monomorphization دلیل کارایی بالای generics در Rust هنگام اجرا است.

{{#quiz ../quizzes/ch10-01-generics.toml}}
