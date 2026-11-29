## functionها { #functions }

در کد Rust زیاد با function سروکار دارید. تا اینجا یکی از مهم‌ترینشان، یعنی `main`، را دیده‌اید که نقطهٔ شروع بسیاری از برنامه‌هاست. keyword به نام `fn` را هم دیده‌اید که برای تعریف function تازه استفاده می‌شود.

رسم Rust برای نام function و variable، استفاده از _snake case_ است. یعنی همهٔ حروف کوچک‌اند و کلمه‌ها با underscore از هم جدا می‌شوند. این برنامه نمونه‌ای از تعریف function دارد.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-16-functions/src/main.rs}}
```

برای تعریف function، اول `fn`، بعد نام function و سپس یک جفت پرانتز می‌نویسیم. آکولادها به compiler نشان می‌دهند بدنهٔ function از کجا شروع می‌شود و کجا تمام می‌شود.

برای فراخوانی functionی که تعریف کرده‌ایم، نامش را با یک جفت پرانتز می‌نویسیم. چون `another_function` در برنامه تعریف شده، می‌توان آن را از داخل `main` فراخواند. در source code، ما `another_function` را بعد از `main` تعریف کرده‌ایم. اگر قبل از آن هم بود فرقی نمی‌کرد. کافی است function در scope قابل‌دسترسی برای کد فراخواننده باشد.

یک پروژهٔ binary به نام _functions_ بسازید تا functionها را بیشتر امتحان کنیم. مثال `another_function` را در _src/main.rs_ بگذارید و اجرا کنید. این خروجی را می‌بینید.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-16-functions/output.txt}}
```

خط‌های `main` به همان ترتیبی که نوشته شده‌اند اجرا می‌شوند. اول «Hello, world!» چاپ می‌شود. بعد `another_function` فراخوانی می‌شود و پیام خودش را چاپ می‌کند.

### parameterها { #parameters }

می‌توانیم برای functionها _parameter_ تعریف کنیم. parameterها variableهای ویژه‌ای هستند که در function signature می‌آیند. موقع فراخوانی می‌توانیم برای هر parameter مقدار مشخصی بدهیم. نام دقیق مقدارهای ورودی _argument_ است. در صحبت روزمره معمولاً _parameter_ و _argument_ را به‌جای هم برای variable داخل تعریف یا مقدار فرستاده‌شده هنگام فراخوانی به کار می‌برند.

در این نسخه از `another_function` یک parameter اضافه می‌کنیم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/src/main.rs}}
```

برنامه را اجرا کنید. باید این خروجی را ببینید.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/output.txt}}
```

در تعریف `another_function` یک parameter به نام `x` با type مشخص `i32` داریم. وقتی `5` را به `another_function` می‌دهیم، macro به نام `println!` مقدار `5` را جای آکولادهای حاوی `x` در format string می‌گذارد.

در function signature باید type تک‌تک parameterها را بنویسید. این تصمیم در طراحی Rust عمدی است. وقتی type annotation را در تعریف function می‌نویسید، compiler تقریباً هیچ‌وقت به type annotation دیگری برای فهم منظور شما نیاز ندارد. اگر compiler بداند function چه typeهایی انتظار دارد، پیام خطای دقیق‌تری هم می‌دهد.

برای تعریف چند parameter، آن‌ها را با ویرگول جدا کنید.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/src/main.rs}}
```

در این مثال `print_labeled_measurement` دو parameter دارد. `value` از نوع `i32` است و `unit_label` از نوع `char`. برنامه هر دو مقدار را کنار هم چاپ می‌کند.

بیایید امتحانش کنیم. کد قبلی در _src/main.rs_ پروژهٔ _functions_ را با همین نمونه جایگزین کنید و `cargo run` بزنید.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/output.txt}}
```

چون برای `value` مقدار `5` و برای `unit_label` مقدار `'h'` را فرستادیم، همین دو مقدار را در خروجی می‌بینیم.

{{#quiz ../quizzes/ch03-03-functions-sec1-parameters.toml}}

### تفاوت statement و expression { #statements-and-expressions }

بدنهٔ هر function از چند statement تشکیل می‌شود و می‌تواند با یک expression تمام شود. functionهایی که تا اینجا دیدیم expression پایانی نداشتند، ولی داخل statement از expression استفاده کردیم. Rust یک زبان expression-based است و این تفاوت در آن اهمیت دارد. همهٔ زبان‌ها statement و expression را به همین شکل از هم جدا نمی‌کنند. ببینیم هر کدام چیست و چه اثری روی بدنهٔ function می‌گذارد.

- _statement_ کاری انجام می‌دهد و مقدار برنمی‌گرداند.
- _expression_ ارزیابی می‌شود و نتیجه‌اش یک مقدار است.

تا اینجا هم statement و هم expression داشته‌ایم. ساختن variable و مقدار دادن به آن با keyword به نام `let` یک statement است. در Listing 3-1، خط `let y = 6;` یک statement است.

<Listing number="3-1" file-name="src/main.rs" caption="تعریف function به نام `main` که یک statement دارد">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-01/src/main.rs}}
```

</Listing>

تعریف function هم statement است. پس کل نمونهٔ قبلی خودش یک statement است. کمی جلوتر می‌بینید که فراخوانی function یک expression است.

statement مقدار برنمی‌گرداند. پس نمی‌شود یک statement از نوع `let` را به variable دیگری نسبت داد. نمونهٔ زیر همین کار را می‌کند و خطا می‌گیرد.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/src/main.rs}}
```

اگر این برنامه را اجرا کنید، خطایی شبیه این می‌گیرید.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/output.txt}}
```

statement به شکل `let y = 6` مقداری نمی‌دهد که به `x` bind شود. در زبان‌هایی مثل C و Ruby، assignment خود مقدار را برمی‌گرداند. برای همین می‌شود `x = y = 6` نوشت و هم `x` و هم `y` مقدار `6` می‌گیرند. Rust این رفتار را ندارد.

expression به یک مقدار می‌رسد و بخش زیادی از کد Rust را تشکیل می‌دهد. مثلاً `5 + 6` یک expression است که نتیجه‌اش `11` است. expression می‌تواند داخل statement هم باشد. در Listing 3-1، مقدار `6` در statement به شکل `let y = 6;` یک expression است که مقدار `6` می‌دهد. فراخوانی function یا macro هم expression است. یک block که با آکولاد scope جدید می‌سازد نیز expression است.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-20-blocks-are-expressions/src/main.rs}}
```

این expression را ببینید.

```rust,ignore
{
    let x = 3;
    x + 1
}
```

این block مقدار `4` را می‌دهد و statement از نوع `let` آن را به `y` bind می‌کند. دقت کنید آخر خط `x + 1` semicolon ندارد. تا اینجا بیشتر خط‌هایی که دیدید با semicolon تمام می‌شدند. اگر به آخر expression یک semicolon اضافه کنید، آن را به statement تبدیل می‌کنید و دیگر مقدارش از block بیرون نمی‌آید. در بخش بعد، هنگام کار با return value، این تفاوت را دوباره می‌بینید.

### functionهایی با return value { #functions-with-return-values }

function می‌تواند مقداری را به کدی که آن را فراخوانده برگرداند. return value نام ندارد، ولی type آن را بعد از پیکان (`->`) می‌نویسیم. در Rust، return value برابر مقدار آخرین expression در block بدنهٔ function است. با keyword به نام `return` و نوشتن یک مقدار می‌توانید زودتر از function خارج شوید. بیشتر functionها مقدار آخرین expression را به‌طور ضمنی برمی‌گردانند. این نمونه یک مقدار برمی‌گرداند.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/src/main.rs}}
```

بدنهٔ `five` فقط عدد `5` است. بدون فراخوانی function، استفاده از macro یا نوشتن statement با `let`، همین تعریف در Rust معتبر است. return type هم با `-> i32` مشخص شده است. کد را اجرا کنید تا این خروجی را ببینید.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/output.txt}}
```

عدد `5` در `five` همان return value است، پس return type برابر `i32` است. دو نکته داریم. اول، `let x = five();` از return value برای مقداردهی اولیهٔ variable استفاده می‌کند. چون `five` مقدار `5` می‌دهد، این خط معادل شکل زیر است.

```rust
let x = 5;
```

دوم، function به نام `five` parameter ندارد و type مقدار برگشتی را مشخص می‌کند. در بدنه فقط یک `5` بدون semicolon هست، چون این expression همان مقداری است که می‌خواهیم برگردانیم.

این هم یک مثال دیگر.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-22-function-parameter-and-return/src/main.rs}}
```

با اجرای کد، `The value of x is: 6` چاپ می‌شود. اگر بعد از `x + 1` یک semicolon بگذاریم و expression را به statement تبدیل کنیم، چه می‌شود؟

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/src/main.rs}}
```

با compile کردن این کد، خطای زیر را می‌گیریم.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/output.txt}}
```

پیام اصلی، `mismatched types`، مسئله را مشخص می‌کند. در تعریف `plus_one` گفته‌ایم که function باید `i32` برگرداند. اما statement نتیجه‌ای برای برگرداندن ندارد، بنابراین بدنه به unit، یعنی `()`، می‌رسد. این type با تعریف function جور نیست و خطا می‌گیریم. Rust پیشنهاد می‌دهد semicolon را برداریم، که همین کار خطا را رفع می‌کند.

{{#quiz ../quizzes/ch03-03-functions-sec2-expressions.toml}}
