## خطاهای قابل‌جبران با `Result` { #recoverable-errors-with-result }

بیشتر خطاها آن‌قدر جدی نیستند که برنامه را متوقف کنند. گاهی دلیل شکست یک function روشن است و می‌شود به آن واکنش نشان داد. مثلاً اگر باز کردن فایل شکست خورده چون فایل وجود ندارد، می‌توانیم فایل را بسازیم و اجرای برنامه را ادامه بدهیم.

در بخش [«مدیریت شکست احتمالی با `Result`»][handle_failure]<!-- ignore --> از فصل ۲ دیدیم که enum به نام `Result` دو variant به نام‌های `Ok` و `Err` دارد:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`T` و `E` دو generic type parameter هستند. در فصل ۱۰ بیشتر دربارهٔ generics می‌خوانید. فعلاً کافی است بدانید `T` نوع مقدار داخل `Ok` را در حالت موفقیت و `E` نوع خطای داخل `Err` را در حالت شکست مشخص می‌کند. با این parameter ها، همان type و function های `Result` را در موقعیت‌های مختلف به کار می‌بریم، حتی وقتی نوع مقدار موفقیت یا خطا فرق می‌کند.

بیایید یک function را فراخوانی کنیم که چون ممکن است شکست بخورد، مقدار `Result` برمی‌گرداند. در نمونهٔ ۹-۳ می‌خواهیم فایلی را باز کنیم.

<Listing number="9-3" file-name="src/main.rs" caption="باز کردن فایل">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-03/src/main.rs}}
```

</Listing>

return type مربوط به `File::open`، مقدار `Result<T, E>` است. پیاده‌سازی آن به‌جای `T`، type به نام `std::fs::File` را گذاشته است. این یک file handle است، یعنی مقداری که با آن به فایل دسترسی داریم. نوع خطا، یعنی `E`، برابر `std::io::Error` است. اگر فراخوانی موفق شود، با handle برگشتی می‌توانیم از فایل بخوانیم یا در آن بنویسیم. اگر شکست بخورد، مثلاً چون فایل وجود ندارد یا اجازهٔ دسترسی نداریم، باید هم وضعیت عملیات و هم جزئیات خطا را بدانیم. enum به نام `Result` همین اطلاعات را می‌دهد.

اگر `File::open` موفق شود، `greeting_file_result` یک `Ok` خواهد بود که file handle را در خود دارد. اگر شکست بخورد، یک `Err` خواهیم داشت که نوع خطا را دقیق‌تر توضیح می‌دهد.

باید کد نمونهٔ ۹-۳ را کامل کنیم تا بر اساس مقدار برگشتی از `File::open` تصمیم بگیرد. نمونهٔ ۹-۴ از expression به نام `match` که در فصل ۶ دیدیم برای بررسی `Result` استفاده می‌کند.

<Listing number="9-4" file-name="src/main.rs" caption="بررسی variant های ممکن `Result` با `match`">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-04/src/main.rs}}
```

</Listing>

مثل `Option`، خود `Result` و variant های آن از طریق prelude در scope هستند. برای همین در شاخه‌های `match` لازم نیست پیش از `Ok` و `Err` عبارت `Result::` را بنویسیم.

اگر نتیجه `Ok` باشد، مقدار داخلی `file` را بیرون می‌آوریم و به variable به نام `greeting_file` می‌دهیم. پس از `match` می‌توانیم از file handle برای خواندن یا نوشتن استفاده کنیم.

شاخهٔ دیگر `match` حالتی را بررسی می‌کند که `File::open` یک `Err` به ما می‌دهد. اینجا تصمیم گرفته‌ایم `panic!` را صدا بزنیم. اگر فایل _hello.txt_ در directory فعلی نباشد، اجرای این کد خروجی زیر را از `panic!` نشان می‌دهد:

```console
{{#include ../listings/ch09-error-handling/listing-09-04/output.txt}}
```

مثل همیشه، خروجی دقیقاً نشان می‌دهد چه مشکلی پیش آمده است.

### بررسی انواع خطا با `match` { #matching-on-different-errors }

کد نمونهٔ ۹-۴ برای هر دلیلی که `File::open` شکست بخورد، `panic!` را صدا می‌زند. ما می‌خواهیم برای دلیل‌های مختلف واکنش جداگانه داشته باشیم. اگر فایل وجود ندارد، آن را می‌سازیم و handle فایل تازه را می‌دهیم. اگر دلیل دیگری در کار است، مثلاً اجازهٔ باز کردن فایل را نداریم، مثل نمونهٔ ۹-۴ برنامه `panic!` می‌کند. یک `match` داخلی اضافه می‌کنیم، همان‌طور که نمونهٔ ۹-۵ نشان می‌دهد.

<Listing number="9-5" file-name="src/main.rs" caption="رسیدگی به انواع خطا به روش‌های متفاوت">

<!-- ignore this test because otherwise it creates hello.txt which causes other
tests to fail lol -->

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-05/src/main.rs}}
```

</Listing>

مقداری که `File::open` داخل `Err` برمی‌گرداند، از نوع `io::Error` است. این struct از standard library می‌آید و method به نام `kind` دارد که `io::ErrorKind` می‌دهد. این enum برای انواع خطاهای ممکن در عملیات `io` یک variant دارد. اینجا `ErrorKind::NotFound` به کارمان می‌آید چون یعنی فایل هنوز وجود ندارد. اول `greeting_file_result` را بررسی می‌کنیم، سپس در match داخلی `error.kind()` را.

در match داخلی می‌پرسیم آیا `error.kind()`، variant به نام `NotFound` از enum به نام `ErrorKind` را برگردانده است. اگر همین باشد با `File::create` فایل را می‌سازیم. خود `File::create` هم ممکن است شکست بخورد، پس در `match` داخلی شاخهٔ دوم لازم داریم تا در این صورت پیام دیگری چاپ کند. شاخهٔ دوم `match` بیرونی سر جایش است و برای هر خطای دیگری panic می‌کند.

> #### راه‌های دیگر رسیدگی به `Result<T, E>` به‌جای `match` { #alternatives-to-using-match-with-resultt-e }
>
> این همه `match`! این expression مفید است، ولی ابزار پایه‌ای است. در فصل ۱۳ با closure آشنا می‌شوید. method های زیادی که روی `Result<T, E>` تعریف شده‌اند با closure کار می‌کنند. به کمک آن‌ها گاهی می‌شود رسیدگی به `Result<T, E>` را کوتاه‌تر از `match` نوشت.
>
> این هم راه دیگری برای پیاده‌سازی منطق نمونهٔ ۹-۵، این بار با closure و method به نام `unwrap_or_else`:
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore
> use std::fs::File;
> use std::io::ErrorKind;
>
> fn main() {
>     let greeting_file = File::open("hello.txt").unwrap_or_else(|error| {
>         if error.kind() == ErrorKind::NotFound {
>             File::create("hello.txt").unwrap_or_else(|error| {
>                 panic!("Problem creating the file: {error:?}");
>             })
>         } else {
>             panic!("Problem opening the file: {error:?}");
>         }
>     });
> }
> ```
>
> این کد مثل نمونهٔ ۹-۵ رفتار می‌کند، ولی `match` ندارد و خواندنش ساده‌تر است. بعد از فصل ۱۳ برگردید و `unwrap_or_else` را در مستندات standard library ببینید. method های دیگری هم هست که برای رسیدگی به خطا جای `match` های طولانی و تودرتو را می‌گیرند.

{{#quiz ../quizzes/ch09-02-recoverable-errors-sec1.toml}}

<!-- Old headings. Do not remove or links may break. -->

<a id="shortcuts-for-panic-on-error-unwrap-and-expect"></a>

#### میان‌برهای panic هنگام خطا { #shortcuts-for-panic-on-error }

`match` کار می‌کند، ولی گاهی طولانی است و هدف کد را روشن نشان نمی‌دهد. روی `Result<T, E>` چندین method کمکی برای کارهای مشخص تعریف شده است. `unwrap` میان‌بری برای کاری است که `match` در نمونهٔ ۹-۴ انجام می‌داد. اگر `Result` به شکل `Ok` باشد، `unwrap` مقدار داخل `Ok` را می‌دهد. اگر `Err` باشد، خودش `panic!` را صدا می‌زند. این هم یک نمونه:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-04-unwrap/src/main.rs}}
```

</Listing>

اگر این کد را بدون فایل _hello.txt_ اجرا کنیم، پیام خطای `panic!` را می‌بینیم که `unwrap` فراخوانی کرده است:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-04-unwrap
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:4:49:
called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

method به نام `expect` هم به همین شکل کار می‌کند و می‌گذارد پیام `panic!` را انتخاب کنیم. با `expect` و یک پیام خوب، خواننده می‌فهمد چه انتظاری داشته‌ایم و اگر panic پیش بیاید، پیدا کردن منشأ آن راحت‌تر می‌شود. به این شکل از `expect` استفاده می‌کنیم:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-05-expect/src/main.rs}}
```

</Listing>

`expect` مثل `unwrap` یا file handle می‌دهد یا `panic!` را صدا می‌زند. پیام `panic!` همان parameter ی است که به `expect` داده‌ایم. `unwrap` پیام پیش‌فرض را به کار می‌برد. نتیجه را ببینید:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-05-expect
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:5:10:
hello.txt should be included in this project: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

در کدی که قرار است در محیط واقعی اجرا شود، بیشتر برنامه‌نویس‌های Rust به‌جای `unwrap` از `expect` استفاده می‌کنند و توضیح می‌دهند چرا عملیات باید موفق شود. اگر روزی این فرض درست از آب درنیامد، برای debugging اطلاعات بیشتری دارید.

### منتقل کردن خطا { #propagating-errors }

وقتی پیاده‌سازی یک function کاری انجام می‌دهد که ممکن است شکست بخورد، می‌توانید خطا را به کد فراخواننده برگردانید تا آنجا تصمیم گرفته شود. به این روش _propagating_ یا منتقل کردن خطا می‌گویند. فراخواننده ممکن است اطلاعات بیشتری دربارهٔ موقعیت یا منطق مناسب‌تری برای رسیدگی به خطا داشته باشد.

در نمونهٔ ۹-۶ یک function نام کاربری را از فایل می‌خواند. اگر فایل نباشد یا خوانده نشود، خطا را به فراخواننده برمی‌گرداند.

<Listing number="9-6" file-name="src/main.rs" caption="function ی که با `match` خطا را به فراخواننده برمی‌گرداند">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-06/src/main.rs:here}}
```

</Listing>

می‌شود این function را کوتاه‌تر نوشت. اول بیشتر کارها را دستی انجام می‌دهیم تا روش رسیدگی به خطا روشن شود و بعد شکل کوتاه‌تر را می‌بینیم. return type برابر `Result<String, io::Error>` است. یعنی همان `Result<T, E>` که جای `T` با `String` و جای `E` با `io::Error` پر شده است.

اگر function موفق شود، فراخواننده یک `Ok` حاوی `String` می‌گیرد که همان `username` خوانده‌شده است. اگر مشکلی پیش بیاید، یک `Err` با instance ای از `io::Error` و جزئیات خطا می‌گیرد. `io::Error` را انتخاب کرده‌ایم چون هر دو عملیات این function که ممکن است شکست بخورند، یعنی `File::open` و `read_to_string`، همین خطا را برمی‌گردانند.

بدنه با `File::open` شروع می‌شود. بعد مثل نمونهٔ ۹-۴، مقدار `Result` را با `match` بررسی می‌کنیم. اگر `File::open` موفق شود، file handle که pattern آن را به `file` وصل کرده، به variable قابل‌تغییر `username_file` می‌رسد و function ادامه پیدا می‌کند. در حالت `Err`، به‌جای `panic!`، با `return` زودتر از function خارج می‌شویم و خطای `File::open` که در variable مربوط به pattern یعنی `e` است را به فراخواننده برمی‌گردانیم.

اگر `username_file` یک file handle داشته باشد، در `username` یک `String` تازه می‌سازیم و `read_to_string` را روی handle صدا می‌زنیم تا محتوای فایل را در `username` بخواند. `read_to_string` هم `Result` برمی‌گرداند چون ممکن است خواندن فایل شکست بخورد، حتی وقتی باز کردن آن موفق بوده است. پس یک `match` دیگر داریم. اگر `read_to_string` موفق شود، function موفق بوده و `username` را در `Ok` برمی‌گردانیم. اگر خطا کند، مثل `match` مربوط به `File::open` خطا را برمی‌گردانیم. اینجا لازم نیست `return` بنویسیم چون `match` آخرین expression در function است.

فراخواننده یا `Ok` حاوی نام کاربری می‌گیرد یا `Err` حاوی `io::Error`. تصمیم بعدی با فراخواننده است. مثلاً بعد از `Err` می‌تواند `panic!` کند، از نام پیش‌فرض استفاده کند یا نام را از جایی به‌جز فایل بگیرد. چون نمی‌دانیم فراخواننده چه هدفی دارد، همهٔ اطلاعات موفقیت یا خطا را به آن می‌دهیم تا خودش رسیدگی کند.

این شیوهٔ منتقل کردن خطا آن‌قدر رایج است که Rust برای ساده‌تر کردنش operator به شکل علامت سؤال، یعنی `?`، دارد.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-shortcut-for-propagating-errors-the--operator"></a>

#### میان‌بر `?` { #the--operator-shortcut }

نمونهٔ ۹-۷ همان کار نمونهٔ ۹-۶ را برای `read_username_from_file` انجام می‌دهد. فرقش استفاده از operator به شکل `?` است.

<Listing number="9-7" file-name="src/main.rs" caption="برگرداندن خطا به کد فراخواننده با `?`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-07/src/main.rs:here}}
```

</Listing>

`?` بعد از یک `Result` تقریباً مثل expression های `match` در نمونهٔ ۹-۶ عمل می‌کند. اگر نتیجه `Ok` باشد، مقدار داخل `Ok` نتیجهٔ expression می‌شود و برنامه ادامه دارد. اگر `Err` باشد، function همان‌جا `Err` را برمی‌گرداند، انگار `return` نوشته بودیم. به این ترتیب خطا به کد فراخواننده می‌رسد.

یک تفاوت بین `match` نمونهٔ ۹-۶ و `?` هست: مقدار خطا از function به نام `from` می‌گذرد. این function در trait به نام `From` در standard library تعریف شده است و برای تبدیل مقداری از یک type به type دیگر به کار می‌رود. وقتی `?`، مقدار خطا را به `from` می‌دهد، نوع خطای دریافتی به نوع خطای تعریف‌شده در return type همان function تبدیل می‌شود. این به کارمان می‌آید وقتی می‌خواهیم برای همهٔ دلیل‌های شکست یک error type داشته باشیم.

مثلاً می‌توانیم return type مربوط به `read_username_from_file` در نمونهٔ ۹-۷ را تغییر دهیم تا error type دلخواه `OurError` بدهد. اگر با `impl From<io::Error> for OurError` هم مشخص کنیم چطور یک `OurError` از `io::Error` ساخته شود، `?` در بدنهٔ `read_username_from_file`، خودش `from` را صدا می‌زند و نوع خطا را تبدیل می‌کند. کد اضافه‌ای در بدنه لازم نیست.

در نمونهٔ ۹-۷، `?` بعد از `File::open` مقدار داخل `Ok` را به `username_file` می‌دهد. اگر خطایی رخ دهد، `?` زودتر از function خارج می‌شود و `Err` به کد فراخواننده می‌رسد. `?` بعد از فراخوانی `read_to_string` هم همین رفتار را دارد.

`?` کد تکراری را کم و پیاده‌سازی را ساده می‌کند. با زنجیره کردن فراخوانی method ها درست بعد از `?`، مثل نمونهٔ ۹-۸، می‌توانیم آن را حتی کوتاه‌تر کنیم.

<Listing number="9-8" file-name="src/main.rs" caption="زنجیره کردن فراخوانی method ها بعد از `?`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-08/src/main.rs:here}}
```

</Listing>

ساختن `String` تازه برای `username` را به ابتدای function برده‌ایم. به‌جای ساخت variable به نام `username_file`، فراخوانی `read_to_string` را مستقیم به نتیجهٔ `File::open("hello.txt")?` وصل می‌کنیم. بعد از `read_to_string` هنوز `?` داریم. اگر `File::open` و `read_to_string` موفق شوند، `Ok` حاوی `username` را می‌دهیم. رفتار همان نمونه‌های ۹-۶ و ۹-۷ است، با شکلی که نوشتن و خواندنش راحت‌تر است.

نمونهٔ ۹-۹ با `fs::read_to_string` شکل کوتاه‌تری را نشان می‌دهد.

<Listing number="9-9" file-name="src/main.rs" caption="استفاده از `fs::read_to_string` به‌جای باز کردن فایل و سپس خواندن آن">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-09/src/main.rs:here}}
```

</Listing>

خواندن یک فایل در string کار رایجی است. standard library برایش `fs::read_to_string` را دارد. این function فایل را باز می‌کند، `String` تازه‌ای می‌سازد، محتوای فایل را در آن می‌خواند و آن را برمی‌گرداند. شکل بلندتر را اول دیدیم تا بتوانیم روی جزئیات رسیدگی به خطا مکث کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="where-the--operator-can-be-used"></a>

#### کجا می‌توان از `?` استفاده کرد؟ { #where-to-use-the--operator }

`?` فقط در function هایی قابل استفاده است که return type آن‌ها با مقدار سمت چپ `?` سازگار باشد. چون `?` ممکن است، مثل `match` در نمونهٔ ۹-۶، زودتر از function مقداری برگرداند. آن `match` یک `Result` را بررسی می‌کرد و شاخهٔ خروج زودهنگام `Err(e)` می‌داد. return type مربوط به function باید `Result` باشد تا با این `return` سازگار شود.

در نمونهٔ ۹-۱۰ خطایی را می‌بینیم که از استفاده از `?` در `main` با return type ناسازگار به وجود می‌آید.

<Listing number="9-10" file-name="src/main.rs" caption="استفاده از `?` در `main` که `()` برمی‌گرداند compile نمی‌شود">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-10/src/main.rs}}
```

</Listing>

این کد می‌خواهد فایلی را باز کند و ممکن است موفق نشود. `?` بعد از مقدار `Result` برگشتی از `File::open` است، اما این `main` مقدار `()` برمی‌گرداند. هنگام compile کردن این خطا را می‌گیریم:

```console
{{#include ../listings/ch09-error-handling/listing-09-10/output.txt}}
```

خطا می‌گوید `?` را تنها در function ی می‌توان به کار برد که `Result`، `Option` یا type دیگری برگرداند که `FromResidual` را پیاده‌سازی می‌کند.

برای رفع خطا دو راه هست. اگر محدودیتی برای تغییر امضا نیست، return type را طوری تغییر بدهید که با مقداری که `?` رویش کار می‌کند سازگار شود. راه دیگر این است که با `match` یا یکی از method های `Result<T, E>`، مقدار را هر طور لازم است بررسی کنید.

خطا گفت `?` با `Option<T>` هم کار می‌کند. مثل `Result`، آن را روی `Option` در function ی استفاده می‌کنیم که `Option` برمی‌گرداند. اگر `None` باشد، همان‌جا `None` برمی‌گردد. اگر `Some` باشد، مقدار داخل آن حاصل expression می‌شود و اجرا ادامه دارد. نمونهٔ ۹-۱۱ آخرین character در خط اول یک متن را پیدا می‌کند.

<Listing number="9-11" caption="استفاده از `?` روی مقدار `Option<T>`">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-11/src/main.rs:here}}
```

</Listing>

این function مقدار `Option<char>` می‌دهد چون ممکن است character در آن محل وجود داشته باشد یا نه. argument به نام `text` یک string slice است. `lines` را روی آن صدا می‌زنیم تا iterator خط‌ها را بگیریم. چون فقط خط اول را می‌خواهیم، `next` را صدا می‌زنیم تا اولین مقدار iterator را بدهد. اگر `text` خالی باشد، `next` مقدار `None` می‌دهد و با `?` همان‌جا از `last_char_of_first_line`، مقدار `None` برمی‌گردد. وگرنه `next` یک `Some` حاوی string slice خط اول `text` می‌دهد.

`?`، string slice را از داخل آن بیرون می‌آورد. با `chars` از character های slice یک iterator می‌گیریم و با `last` آخرین عضو را پیدا می‌کنیم. نتیجه `Option` است چون شاید خط اول خالی باشد، مثلاً در `"\nhi"`. اگر خط اول character داشته باشد، آخرین character در variant به نام `Some` برمی‌گردد. `?` در وسط کد این منطق را در یک خط بیان می‌کند. بدون `?` برای `Option`، به method های بیشتر یا یک `match` نیاز داشتیم.

می‌شود `?` را روی `Result` در function ی که `Result` می‌دهد و روی `Option` در function ی که `Option` می‌دهد به کار برد. `?` خودش `Result` را به `Option` یا برعکس تبدیل نمی‌کند. اگر تبدیل می‌خواهید، مثلاً `ok` را روی `Result` یا `ok_or` را روی `Option` صریحاً فراخوانی کنید.

تا اینجا همهٔ `main` ها مقدار `()` داده‌اند. `main` نقطهٔ ورود و خروج برنامهٔ اجرایی است. برای اجرای درست برنامه، return type آن محدودیت‌هایی دارد.

`main` می‌تواند `Result<(), E>` هم برگرداند. نمونهٔ ۹-۱۲ همان کد نمونهٔ ۹-۱۰ است، با این تفاوت که return type مربوط به `main` را `Result<(), Box<dyn Error>>` کرده‌ایم و آخرش `Ok(())` را برمی‌گردانیم. حالا کد compile می‌شود.

<Listing number="9-12" file-name="src/main.rs" caption="تغییر `main` برای برگرداندن `Result<(), E>` تا استفاده از `?` روی `Result` ممکن شود">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-12/src/main.rs}}
```

</Listing>

`Box<dyn Error>` یک trait object است که در بخش [«انتزاع رفتار مشترک با trait object»][trait-objects]<!-- ignore --> از فصل ۱۸ سراغش می‌رویم. فعلاً `Box<dyn Error>` را «هر نوع خطا» بخوانید. با این error type در `main`، می‌توانیم از `?` روی یک `Result` استفاده کنیم و هر `Err` را زودتر برگردانیم. این `main` فقط خطای `std::io::Error` دارد، اما اگر بعداً کدی با خطای دیگر به بدنه اضافه کنیم، امضای `Box<dyn Error>` همچنان مناسب است.

اگر `main` یک `Result<(), E>` برگرداند، برنامهٔ اجرایی بعد از `Ok(())` با `0` و بعد از `Err` با مقداری غیرصفر خارج می‌شود. برنامه‌های C هنگام خروج عدد صحیح می‌دهند. برنامهٔ موفق `0` می‌دهد و برنامه‌ای که خطا دارد عدد صحیحی غیر از `0`. Rust برای سازگاری با این قرارداد از برنامه‌های اجرایی عدد صحیح می‌دهد.

`main` می‌تواند هر type ی را برگرداند که [trait به نام `std::process::Termination`][termination]<!-- ignore --> را پیاده‌سازی می‌کند. این trait یک function به نام `report` دارد که `ExitCode` می‌دهد. برای پیاده‌سازی `Termination` برای type های خودتان، مستندات standard library را ببینید.

حالا که `panic!` و برگرداندن `Result` را دقیق‌تر دیدیم، برگردیم به اینکه هر کدام برای چه موقعیتی مناسب است.

{{#quiz ../quizzes/ch09-02-recoverable-errors-sec2.toml}}

[handle_failure]: ch02-00-guessing-game-tutorial.html#handling-potential-failure-with-result
[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[termination]: https://doc.rust-lang.org/std/process/trait.Termination.html
