## variableها و mutability { #variables-and-mutability }

همان‌طور که در [«ذخیرهٔ مقدارها در variable»][storing-values-with-variables]<!-- ignore --> دیدید، variableها پیش‌فرض immutable هستند. این یکی از راه‌هایی است که Rust تشویقتان می‌کند کدی بنویسید که از ایمنی و سادگی concurrency در این زبان بهره ببرد. با این حال می‌توانید variableها را mutable کنید. ببینیم Rust چرا immutability را ترجیح می‌دهد و چرا گاهی mutability انتخاب بهتری است.

وقتی یک variable _immutable_ است، بعد از اینکه مقدارش را تعیین کردید، دیگر نمی‌توانید مستقیم مقدار تازه‌ای به آن بدهید. برای دیدن این رفتار، در پوشهٔ _projects_ با دستور `cargo new variables` پروژه‌ای به نام _variables_ بسازید.

در پوشهٔ تازهٔ _variables_، فایل _src/main.rs_ را باز کنید و کدش را با نمونهٔ زیر عوض کنید. این نمونه هنوز compile نمی‌شود.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/src/main.rs}}
```

فایل را ذخیره کنید و با `cargo run` برنامه را اجرا کنید. خطایی دربارهٔ immutable بودن variable می‌بینید که شبیه خروجی زیر است.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/output.txt}}
```

این مثال نشان می‌دهد compiler چطور خطاهای برنامه را پیدا می‌کند. خطاهای compiler گاهی کلافه‌کننده‌اند، ولی یعنی برنامه هنوز کاری را که می‌خواهید به شکل امن انجام نمی‌دهد. حتی برنامه‌نویس‌های باتجربهٔ Rust هم خطای compiler می‌گیرند.

خطای `` cannot assign twice to immutable variable `x` `` را گرفتید چون بعد از مقداردهی `x` دوباره به آن مقدار دادید، در حالی که `x` از ابتدا immutable بود.

اگر مقداری را immutable تعریف کنیم و بعد بخواهیم عوضش کنیم، بهتر است خطا را در compile time بگیریم. فرض کنید یک قسمت کد روی ثابت بودن مقدار حساب کند و قسمت دیگری مقدار را عوض کند. در این صورت بخش اول ممکن است طبق انتظار کار نکند. پیدا کردن دلیل این bug بعداً سخت است، به‌خصوص اگر بخش دوم فقط گاهی مقدار را تغییر دهد. compiler زبان Rust تضمین می‌کند مقداری که گفته‌اید تغییر نمی‌کند، همان‌طور باقی بماند. لازم نیست خودتان هر مورد را دنبال کنید و فهم رفتار کد ساده‌تر می‌شود.

mutability هم می‌تواند مفید باشد و نوشتن کد را راحت‌تر کند. variableها پیش‌فرض immutable هستند، اما همان‌طور که در [فصل ۲][storing-values-with-variables]<!-- ignore --> دیدید، با `mut` قبل از نام می‌توان آن‌ها را mutable کرد. `mut` به کسی که بعداً کد را می‌خواند هم می‌گوید ممکن است بخش دیگری مقدار این variable را تغییر دهد.

برای نمونه، _src/main.rs_ را این‌طور تغییر دهید.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/src/main.rs}}
```

با اجرای برنامه این خروجی را می‌گیریم.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/output.txt}}
```

وقتی `mut` داریم، می‌توانیم مقدار متصل به `x` را از `5` به `6` تغییر دهیم. استفاده از mutability به خودتان بستگی دارد. ببینید در هر موقعیت کدام انتخاب کد را واضح‌تر می‌کند.

{{#quiz ../quizzes/ch03-01-variables-and-mutability-sec1-variables.toml}}

<!-- Old headings. Do not remove or links may break. -->
<a id="constants"></a>

### تعریف constant { #declaring-constants }

به یک مقدار که نام دارد و قابل تغییر نیست، _constant_ می‌گوییم. variable از نوع immutable هم مقدار ثابتی دارد. در ادامه تفاوت‌های تعریف و کاربرد این دو را می‌بینیم.

اول اینکه برای constant نمی‌توانید `mut` بگذارید. constant همیشه immutable است. برای تعریفش به‌جای `let` از keyword به نام `const` استفاده می‌کنید و قسمت type را هم حتماً می‌نویسید. در بخش [«data typeها»][data-types]<!-- ignore --> با type و type annotation آشنا می‌شوید. فعلاً همین را بدانید که type را باید مشخص کنید.

می‌توانید constant را در هر scope، حتی global scope، تعریف کنید. این ویژگی برای مقدارهایی مفید است که چند بخش کد به آن‌ها نیاز دارند.

تفاوت آخر این است که مقدار constant باید از یک constant expression به دست بیاید. نتیجه‌ای که فقط در runtime قابل محاسبه باشد برای constant قابل استفاده نیست.

این نمونه‌ای از تعریف constant است.

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

نام این constant، `THREE_HOURS_IN_SECONDS` است. مقدارش از ضرب ۶۰ ثانیه در دقیقه، در ۶۰ دقیقه در ساعت، در ۳ ساعت به دست می‌آید. رسم نام‌گذاری constantها در Rust این است که تمام حروف بزرگ باشند و کلمه‌ها با underscore از هم جدا شوند. compiler می‌تواند مجموعهٔ محدودی از عملیات را در compile time انجام دهد. برای همین به‌جای نوشتن مستقیم ۱۰٬۸۰۰، می‌توانیم محاسبه را طوری بنویسیم که فهم و بررسی‌اش راحت‌تر باشد. برای عملیات مجاز، [بخش constant evaluation در Rust Reference][const-eval] را ببینید.

constant در scope خودش، در تمام مدت اجرای برنامه معتبر است. برای مقدارهای مربوط به مسئلهٔ برنامه که چند بخش لازمشان دارند، مثل سقف امتیاز هر بازیکن یا سرعت نور، انتخاب مناسبی است.

اگر مقدارهای hardcoded که در بخش‌های مختلف برنامه استفاده می‌شوند نام مشخصی به‌عنوان constant داشته باشند، نگه‌دارنده‌های آینده راحت‌تر منظورشان را می‌فهمند. اگر مقدار بعداً عوض شود، کافی است یک جا را تغییر دهید.

{{#quiz ../quizzes/ch03-01-variables-and-mutability-sec2-constants.toml}}

### روش shadowing { #shadowing }

در بازی حدس عدد در [فصل ۲][comparing-the-guess-to-the-secret-number]<!-- ignore --> دیدید که می‌شود variable تازه‌ای با همان نام یک variable قبلی تعریف کرد. به تعریف دوبارهٔ همان نام _shadowing_ می‌گوییم. از این لحظه، آن نام به variable تازه اشاره می‌کند. این وضع تا پایان scope یا تا تعریف دوبارهٔ همان نام ادامه دارد. برای این کار نام را دوباره با keyword به نام `let` می‌نویسیم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/src/main.rs}}
```

برنامه اول مقدار `5` را به `x` bind می‌کند. بعد با تکرار `let x =` یک `x` تازه می‌سازد و با اضافه کردن `1` به مقدار قبلی، `6` را به آن می‌دهد. سپس در scope داخلی که با آکولاد ساخته شده، سومین statement از نوع `let` دوباره `x` را shadow می‌کند. این بار با ضرب مقدار قبلی در `2`، مقدار `12` را به `x` می‌دهد. وقتی scope داخلی تمام شود، `x` دوباره به همان variable بیرونی با مقدار `6` اشاره می‌کند. برنامه این خروجی را دارد.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/output.txt}}
```

shadowing با علامت‌گذاری یک variable با `mut` فرق دارد. اگر بدون keyword به نام `let` بخواهیم دوباره به این variable مقدار بدهیم، در compile time خطا می‌گیریم. با `let` می‌توانیم یک مقدار را در چند مرحله تغییر دهیم و نتیجهٔ آخر را به‌صورت immutable نگه داریم.

تفاوت دیگر `mut` و shadowing به type مربوط است. وقتی دوباره از keyword به نام `let` استفاده می‌کنیم در عمل variable تازه‌ای می‌سازیم. پس می‌توانیم با همان نام، type دیگری داشته باشیم. فرض کنید برنامه از کاربر می‌خواهد با زدن کلید فاصله نشان دهد بین دو بخش متن چند فاصله می‌خواهد. بعد می‌خواهیم تعداد فاصله‌ها را به‌شکل عدد ذخیره کنیم.

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-04-shadowing-can-change-types/src/main.rs:here}}
```

اولین `spaces` از نوع string است و دومی type عددی دارد. با shadowing لازم نیست برایشان نام‌های جداگانه‌ای مثل `spaces_str` و `spaces_num` پیدا کنیم. همان نام سادهٔ `spaces` را دوباره می‌نویسیم. اگر بخواهیم همین کار را با `mut` انجام دهیم، مثل نمونهٔ زیر در compile time خطا می‌گیریم.

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/src/main.rs:here}}
```

خطا می‌گوید اجازه نداریم type یک variable را عوض کنیم.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/output.txt}}
```

حالا که روش کار variableها را دیدیم، سراغ data typeهای دیگر می‌رویم.

{{#quiz ../quizzes/ch03-01-variables-and-mutability-sec3-shadowing.toml}}

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[data-types]: ch03-02-data-types.html#data-types
[storing-values-with-variables]: ch02-00-guessing-game-tutorial.html#storing-values-with-variables
[const-eval]: https://doc.rust-lang.org/reference/const_eval.html
