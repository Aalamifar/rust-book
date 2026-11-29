## refactoring برای جدا کردن بخش‌های کد و مدیریت بهتر خطا { #refactoring-to-improve-modularity-and-error-handling }

برای بهتر کردن برنامه، چهار مشکل در ساختار و مدیریت خطا را برطرف می‌کنیم. اول اینکه `main` هم argument ها را parse می‌کند و هم فایل می‌خواند. با بزرگ شدن برنامه، کارهای بیشتری به `main` اضافه می‌شوند. هرچه یک function مسئولیت بیشتری داشته باشد، فهمیدن، test کردن و تغییر دادنش بدون خراب کردن بخشی از کد سخت‌تر است. بهتر است وظیفه‌ها را جدا کنیم تا هر function یک کار مشخص انجام دهد.

این موضوع به مشکل دوم هم مربوط است. `query` و `file_path` تنظیمات برنامه‌اند، اما variable هایی مثل `contents` برای اجرای logic برنامه به کار می‌روند. هرچه `main` بلندتر شود، variable های بیشتری وارد scope می‌شوند و به خاطر سپردن نقش هرکدام سخت‌تر است. بهتر است variable های تنظیمات را در یک ساختار گروه‌بندی کنیم تا معلوم باشد چه نقشی دارند.

مشکل سوم این است که برای خطای خواندن فایل از `expect` استفاده کرده‌ایم، اما پیام فقط می‌گوید `Should have been able to read the file`. خواندن فایل به دلایل مختلفی ممکن است شکست بخورد. شاید فایل وجود نداشته باشد یا مجوز باز کردنش را نداشته باشیم. فعلاً در همهٔ حالت‌ها یک پیام یکسان چاپ می‌کنیم و کاربر علت را نمی‌فهمد.

چهارم اینکه از `expect` برای مدیریت خطا استفاده می‌کنیم، اما اگر کاربر argument کافی ندهد، از Rust پیام `index out of bounds` می‌گیرد و معلوم نیست چه کار باید بکند. بهتر است همهٔ کد مربوط به خطا یک جا باشد تا اگر نیاز به تغییر داشت، نگه‌دارندهٔ برنامه فقط به همان قسمت سر بزند. جمع کردن آن در یک جا همچنین کمک می‌کند پیام‌هایی به کاربر بدهیم که برایش معنی داشته باشند.

با refactoring پروژه، این چهار مشکل را برطرف می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="separation-of-concerns-for-binary-projects"></a>

### جدا کردن مسئولیت‌ها در پروژهٔ binary { #separating-concerns-in-binary-projects }

اینکه `main` مسئول چند کار جداگانه باشد در پروژه‌های binary رایج است. برای همین، وقتی `main` بزرگ می‌شود، بسیاری از برنامه‌نویسان Rust مسئولیت‌های برنامه را از هم جدا می‌کنند. روال کار این است:

- برنامه را به دو فایل _main.rs_ و _lib.rs_ تقسیم کنید و logic اصلی را به _lib.rs_ ببرید.
- تا وقتی کد parse کردن command line کوچک است، می‌تواند در `main` بماند.
- اگر parse کردن command line پیچیده شد، آن را از `main` بیرون بکشید و در function یا type دیگری بگذارید.

بعد از این کار، مسئولیت‌های `main` باید به این موارد محدود شوند:

- دادن مقدار argument ها به کد parse کردن command line
- آماده کردن بقیهٔ تنظیمات
- فراخوانی function به نام `run` در _lib.rs_
- مدیریت خطا، اگر `run` خطایی برگرداند

در این الگو، _main.rs_ برنامه را راه می‌اندازد و _lib.rs_ logic کار اصلی را در بر می‌گیرد. چون نمی‌توانید `main` را مستقیم test کنید، با بیرون آوردن logic از آن می‌توانید همهٔ رفتارهای اصلی برنامه را test کنید. کدی که در `main` می‌ماند آن‌قدر کوتاه است که با خواندنش می‌شود درستی آن را بررسی کرد. همین مراحل را روی برنامهٔ خودمان انجام می‌دهیم.

#### جدا کردن argument parser { #extracting-the-argument-parser }

کد parse کردن argument ها را به function جداگانه‌ای می‌بریم که `main` آن را فراخوانی کند. نمونهٔ ۱۲-۵ ابتدای جدید `main` را نشان می‌دهد. این نسخه، function تازهٔ `parse_config` را فراخوانی می‌کند که در _src/main.rs_ تعریف می‌کنیم.

<Listing number="12-5" file-name="src/main.rs" caption="جدا کردن function به نام `parse_config` از `main`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-05/src/main.rs:here}}
```

</Listing>

هنوز argument های command line را در یک vector جمع می‌کنیم. قبلاً در `main` مقدار index شمارهٔ ۱ را در `query` و مقدار index شمارهٔ ۲ را در `file_path` می‌گذاشتیم. حالا کل vector را به `parse_config` می‌دهیم. این function تعیین می‌کند هر argument به کدام variable برسد و نتیجه را به `main` برمی‌گرداند. `query` و `file_path` هنوز در `main` ایجاد می‌شوند، اما تعیین رابطهٔ argument ها و variable ها دیگر وظیفهٔ `main` نیست.

برای برنامه‌ای به این کوچکی شاید این تغییر ضروری به نظر نرسد، اما refactoring را در قدم‌های کوچک انجام می‌دهیم. حالا برنامه را دوباره اجرا کنید تا مطمئن شوید parse کردن argument ها همچنان درست کار می‌کند. بررسی مکرر کمک می‌کند اگر مشکلی پیش آمد، زودتر علتش را پیدا کنید.

#### گروه‌بندی مقدارهای تنظیمات { #grouping-configuration-values }

می‌توانیم `parse_config` را یک قدم دیگر بهتر کنیم. فعلاً یک tuple برمی‌گردانیم و بلافاصله آن را دوباره به اجزای جدا تبدیل می‌کنیم. این نشانه‌ای است که شاید هنوز abstraction مناسبی انتخاب نکرده‌ایم.

بخش `config` از نام `parse_config` هم سرنخ دیگری است. دو مقدار برگشتی به هم مربوط‌اند و اجزای یک تنظیم مشترک هستند. الان تنها چیزی که در ساختار داده این رابطه را نشان می‌دهد، کنار هم بودن دو مقدار در tuple است. به‌جای آن، هر دو را در یک struct می‌گذاریم و برای هر field نامی روشن انتخاب می‌کنیم. این‌طوری کسانی که بعداً کد را نگه می‌دارند راحت‌تر می‌فهمند مقدارها چه رابطه و کاربردی دارند.

نمونهٔ ۱۲-۶ تغییرهای `parse_config` را نشان می‌دهد.

<Listing number="12-6" file-name="src/main.rs" caption="بازآرایی `parse_config` برای برگرداندن یک instance از struct به نام `Config`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-06/src/main.rs:here}}
```

</Listing>

یک struct به نام `Config` با دو field به نام‌های `query` و `file_path` اضافه کرده‌ایم. signature مربوط به `parse_config` حالا می‌گوید که خروجی آن یک `Config` است. قبلاً در بدنهٔ `parse_config`، string slice هایی برمی‌گرداندیم که به مقدارهای `String` در `args` اشاره می‌کردند. حالا `Config` را طوری تعریف می‌کنیم که خودش owner مقدارهای `String` باشد. `args` در `main` مالک argument هاست و `parse_config` فقط آن‌ها را borrow می‌کند. اگر `Config` بخواهد ownership مقدارهای داخل `args` را بگیرد، قواعد borrowing در Rust را نقض می‌کنیم.

برای مدیریت داده‌های `String` چند راه داریم. ساده‌ترین راه این است که method به نام `clone` را روی مقدارها فراخوانی کنیم، هرچند بهینه‌ترین نیست. `clone` یک کپی کامل از داده‌ها می‌سازد تا instance مربوط به `Config` مالک آن باشد. این کار از نگه داشتن یک reference به string، وقت و حافظهٔ بیشتری می‌خواهد. در عوض، کد ساده می‌ماند چون نیازی به مدیریت lifetime مربوط به reference ها نداریم. در این موقعیت، کمی هزینهٔ بیشتر در برابر سادگی ارزشش را دارد.

> ### هزینه و فایدهٔ `clone` { #the-trade-offs-of-using-clone }
>
> خیلی از برنامه‌نویسان Rust برای رفع مسئله‌های ownership از `clone` دوری می‌کنند، چون در runtime هزینه دارد. در [فصل ۱۳][ch13]<!-- ignore --> روش‌های بهینه‌تری برای این موقعیت یاد می‌گیرید. فعلاً کپی کردن چند string اشکالی ندارد. این کار فقط یک بار انجام می‌شود و path فایل و عبارت جست‌وجو هم کوچک‌اند. بهتر است اول برنامه‌ای داشته باشید که کار می‌کند، حتی اگر کمی کندتر باشد. هرچه تجربه‌تان در Rust بیشتر شود، پیدا کردن راه بهینه از همان ابتدا آسان‌تر می‌شود. فعلاً استفاده از `clone` کاملاً قابل قبول است.

`main` را تغییر داده‌ایم تا instance مربوط به `Config` را که از `parse_config` می‌گیرد در variable به نام `config` بگذارد. بخش‌هایی از کد هم که قبلاً از `query` و `file_path` جداگانه استفاده می‌کردند، حالا field های struct به نام `Config` را می‌خوانند.

حالا روشن‌تر است که `query` و `file_path` به هم مربوط‌اند و رفتار برنامه را تنظیم می‌کنند. کدی که به این مقدارها نیاز دارد، می‌داند آن‌ها را در instance به نام `config` و در field هایی با نام مشخص پیدا کند.

#### ساخت constructor برای `Config` { #creating-a-constructor-for-config }

تا اینجا logic مربوط به parse کردن argument های command line را از `main` بیرون آوردیم و در `parse_config` گذاشتیم. با این کار دیدیم که `query` و `file_path` به هم مربوط‌اند و بهتر است کد این رابطه را نشان دهد. بعد struct به نام `Config` را اضافه کردیم تا نقش مشترک این دو روشن باشد و بتوانیم آن‌ها را با نام field هایشان از `parse_config` برگردانیم.

حالا که وظیفهٔ `parse_config` ساختن یک instance از `Config` است، می‌توانیم آن را از یک function عادی به associated function به نام `new` برای struct به نام `Config` تبدیل کنیم. این شیوه در Rust رایج‌تر است. مثلاً در standard library با `String::new` یک instance از `String` می‌سازیم. اینجا هم با تبدیل `parse_config` به `new` مرتبط با `Config`، می‌توانیم با `Config::new` یک instance از `Config` بسازیم. نمونهٔ ۱۲-۷ تغییرها را نشان می‌دهد.

<Listing number="12-7" file-name="src/main.rs" caption="تبدیل `parse_config` به `Config::new`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-07/src/main.rs:here}}
```

</Listing>

در `main`، به‌جای `parse_config` حالا `Config::new` را فراخوانی می‌کنیم. نام `parse_config` را به `new` تغییر داده‌ایم و آن را در یک block از نوع `impl` گذاشته‌ایم تا به `Config` مرتبط شود. دوباره کد را compile کنید تا مطمئن شوید درست کار می‌کند.

### بهتر کردن error handling { #fixing-the-error-handling }

حالا به error handling می‌رسیم. اگر vector به نام `args` کمتر از سه عضو داشته باشد، دسترسی به index شمارهٔ ۱ یا ۲ باعث panic می‌شود. برنامه را بدون argument اجرا کنید. نتیجه شبیه این خواهد بود:

```console
{{#include ../listings/ch12-an-io-project/listing-12-07/output.txt}}
```

عبارت `index out of bounds: the len is 1 but the index is 1` پیامی برای برنامه‌نویس است. به کاربر نهایی نمی‌گوید برای ادامه چه کاری باید انجام دهد. این را اصلاح می‌کنیم.

#### بهتر کردن پیام خطا { #improving-the-error-message }

در نمونهٔ ۱۲-۸ به `new` یک بررسی اضافه می‌کنیم تا پیش از دسترسی به index شمارهٔ ۱ و ۲، طول slice را بسنجیم. اگر slice به‌اندازهٔ کافی بلند نباشد، برنامه panic می‌کند و پیام روشن‌تری نشان می‌دهد.

<Listing number="12-8" file-name="src/main.rs" caption="بررسی تعداد argument ها پیش از دسترسی به آن‌ها">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-08/src/main.rs:here}}
```

</Listing>

این شبیه [function به نام `Guess::new` در نمونهٔ ۹-۱۳][ch9-custom-types]<!-- ignore --> است. آنجا اگر argument به نام `value` خارج از محدوده بود، `panic!` را فراخوانی می‌کردیم. اینجا بررسی می‌کنیم طول `args` دست‌کم `3` باشد تا بقیهٔ function با خیال راحت به آن تکیه کند. اگر `args` کمتر از سه عضو داشته باشد، شرط `true` است و با فراخوانی macro به نام `panic!` برنامه را فوری پایان می‌دهیم.

با چند خطی که به `new` اضافه کردیم، برنامه را دوباره بدون argument اجرا کنید تا پیام جدید را ببینید:

```console
{{#include ../listings/ch12-an-io-project/listing-12-08/output.txt}}
```

حالا پیام معقولی داریم، اما خروجی هنوز اطلاعات اضافه‌ای دارد که به کاربرمان کمکی نمی‌کند. روشی که در نمونهٔ ۹-۱۳ به کار بردیم شاید اینجا مناسب نباشد. همان‌طور که [در فصل ۹ گفتیم][ch9-error-guidelines]<!-- ignore -->، `panic!` بیشتر برای اشکال در کد مناسب است تا اشتباه موقع استفاده از برنامه. از روش دیگر فصل ۹ استفاده می‌کنیم: [برگرداندن `Result`][ch9-result]<!-- ignore --> برای نشان دادن موفقیت یا خطا.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-a-result-from-new-instead-of-calling-panic"></a>

#### برگرداندن `Result` به‌جای فراخوانی `panic!` { #returning-a-result-instead-of-calling-panic }

می‌توانیم `Result` برگردانیم که اگر کار موفق شد، یک instance از `Config` داشته باشد و اگر خطا رخ داد، مشکل را توضیح دهد. نام function را از `new` به `build` تغییر می‌دهیم، چون بسیاری از برنامه‌نویسان انتظار دارند `new` شکست نخورد. `Config::build` با `Result` به `main` خبر می‌دهد که مشکلی پیش آمده است. بعد `main` می‌تواند variant مربوط به `Err` را به پیامی تبدیل کند که به کاربر کمک کند، بدون توضیحات اضافی `thread 'main'` و `RUST_BACKTRACE` که `panic!` چاپ می‌کند.

نمونهٔ ۱۲-۹ تغییرهای خروجی و بدنهٔ function را نشان می‌دهد. حالا نامش `Config::build` است و `Result` می‌دهد. تا وقتی `main` را در listing بعدی تغییر ندهیم، این کد compile نمی‌شود.

<Listing number="12-9" file-name="src/main.rs" caption="برگرداندن `Result` از `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-09/src/main.rs:here}}
```

</Listing>

در حالت موفق، `build` یک `Result` با instance از `Config` برمی‌گرداند و در صورت خطا، یک string literal دارد. مقدار خطا همیشه یک string literal با lifetime از نوع `'static` است.

در بدنه دو تغییر داده‌ایم. اگر کاربر argument کافی ندهد، به‌جای `panic!` یک `Err` برمی‌گردانیم. مقدار برگشتی `Config` را هم داخل `Ok` گذاشته‌ایم. به این ترتیب function با type signature جدید سازگار است.

با برگشتن `Err` از `Config::build`، `main` می‌تواند `Result` برگشتی را بررسی کند و در صورت خطا، process را مرتب‌تر پایان دهد.

<!-- Old headings. Do not remove or links may break. -->

<a id="calling-confignew-and-handling-errors"></a>

#### فراخوانی `Config::build` و رسیدگی به خطاها { #calling-configbuild-and-handling-errors }

برای رسیدگی به خطا و نمایش یک پیام روشن، باید `main` را تغییر بدهیم تا `Result` برگشتی از `Config::build` را بررسی کند. این تغییر را در نمونهٔ ۱۲-۱۰ می‌بینید. تا اینجا `panic!` ابزار خط فرمان را با یک کد خطای غیرصفر می‌بست. حالا خودمان این کار را انجام می‌دهیم. طبق یک قرارداد رایج، exit status غیرصفر به process ای که برنامهٔ ما را اجرا کرده خبر می‌دهد که برنامه با خطا پایان یافته است.

<Listing number="12-10" file-name="src/main.rs" caption="پایان دادن به برنامه با کد خطا وقتی ساختن `Config` ناموفق است">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-10/src/main.rs:here}}
```

</Listing>

در این مثال از method ای استفاده کردیم که هنوز به‌تفصیل ندیده‌ایم. standard library، `unwrap_or_else` را روی `Result<T, E>` تعریف می‌کند. با آن می‌توانیم بدون `panic!` مشخص کنیم در صورت خطا چه اتفاقی بیفتد. اگر `Result` از نوع `Ok` باشد، رفتار این method مثل `unwrap` است و مقدار داخل `Ok` را برمی‌گرداند. اگر مقدار `Err` باشد، کد داخل closure را اجرا می‌کند. این closure یک function بی‌نام است که تعریف می‌کنیم و به‌عنوان argument به `unwrap_or_else` می‌دهیم. در [فصل ۱۳][ch13]<!-- ignore --> closure ها را دقیق‌تر بررسی می‌کنیم. فعلاً کافی است بدانید که `unwrap_or_else` مقدار داخل `Err` را به closure می‌دهد. اینجا آن مقدار همان string ثابت `"not enough arguments"` است که در نمونهٔ ۱۲-۹ اضافه کردیم. این مقدار به argument ای به نام `err` داده می‌شود که بین دو خط عمودی قرار دارد. کد داخل closure می‌تواند هنگام اجرا از `err` استفاده کند.

یک خط `use` اضافه کردیم تا `process` را از standard library به scope بیاوریم. کدی که در صورت خطا داخل closure اجرا می‌شود فقط دو خط است. مقدار `err` را چاپ می‌کنیم و بعد `process::exit` را فرا می‌خوانیم. این function برنامه را همان لحظه متوقف می‌کند و عددی را که به آن داده‌ایم به‌عنوان exit status برمی‌گرداند. رفتارش شبیه رسیدگی به خطا با `panic!` در نمونهٔ ۱۲-۸ است، با این تفاوت که خروجی اضافه را نمی‌بینیم. امتحانش کنیم:

```console
{{#include ../listings/ch12-an-io-project/listing-12-10/output.txt}}
```

این خروجی برای کاربر خواناتر است.

<!-- Old headings. Do not remove or links may break. -->

<a id="extracting-logic-from-the-main-function"></a>

### بیرون آوردن منطق برنامه از `main` { #extracting-logic-from-main }

حالا که refactoring مربوط به خواندن تنظیمات تمام شده، سراغ منطق برنامه برویم. همان‌طور که در [«تفکیک مسئولیت‌ها در پروژه‌های binary»](#separation-of-concerns-for-binary-projects)<!-- ignore --> گفتیم، یک function به نام `run` بیرون می‌کشیم. این function همهٔ بخش‌های فعلی `main` را که به آماده کردن تنظیمات یا رسیدگی به خطا مربوط نیستند در خودش جا می‌دهد. در پایان، `main` کوتاه می‌شود و با خواندن کد به‌راحتی می‌توان آن را بررسی کرد. برای بقیهٔ منطق هم می‌توانیم test بنویسیم.

نمونهٔ ۱۲-۱۱ این تغییر کوچک را نشان می‌دهد. یک function به نام `run` از `main` بیرون می‌کشیم.

<Listing number="12-11" file-name="src/main.rs" caption="انتقال باقی منطق برنامه به function ای به نام `run`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-11/src/main.rs:here}}
```

</Listing>

حالا `run` همهٔ منطق باقی‌ماندهٔ `main` را دارد، از خواندن فایل به بعد. این function نمونهٔ `Config` را به‌عنوان argument می‌گیرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-errors-from-the-run-function"></a>

#### برگرداندن خطا از `run` { #returning-errors-from-run }

حالا که باقی منطق برنامه را به `run` منتقل کرده‌ایم، می‌توانیم مثل کاری که با `Config::build` در نمونهٔ ۱۲-۹ کردیم، رسیدگی به خطا را بهتر کنیم. در صورت بروز مشکل، `run` به‌جای آن‌که با فراخوانی `expect` باعث panic شود، یک `Result<T, E>` برمی‌گرداند. با این کار، بخش بیشتری از رسیدگی به خطا در `main` جمع می‌شود و کاربران پیام‌های خواناتری می‌بینند. نمونهٔ ۱۲-۱۲ تغییرات لازم در signature و بدنهٔ `run` را نشان می‌دهد.

<Listing number="12-12" file-name="src/main.rs" caption="تغییر function `run` برای برگرداندن `Result`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-12/src/main.rs:here}}
```

</Listing>

اینجا سه تغییر مهم داده‌ایم. اول، return type تابع `run` را به `Result<(), Box<dyn Error>>` تغییر دادیم. این function پیش‌تر unit type، یعنی `()`، را برمی‌گرداند و همان را به‌عنوان مقدار حالت `Ok` نگه می‌داریم.

برای نوع خطا از trait object به شکل `Box<dyn Error>` استفاده کرده‌ایم و با دستور `use` در ابتدای فایل، `std::error::Error` را به scope آورده‌ایم. در [فصل ۱۸][ch18]<!-- ignore --> trait object ها را بررسی می‌کنیم. فعلاً کافی است بدانید `Box<dyn Error>` یعنی function می‌تواند مقداری از هر type ای که trait `Error` را implement کرده برگرداند، بدون اینکه مجبور باشیم type دقیق آن مقدار را مشخص کنیم. بنابراین در وضعیت‌های مختلف می‌توانیم خطاهایی با type های متفاوت برگردانیم. keyword `dyn` کوتاه‌شدهٔ _dynamic_ است.

دوم، فراخوانی `expect` را برداشته‌ایم و از عملگر `?` استفاده کرده‌ایم که در [فصل ۹][ch9-question-mark]<!-- ignore --> درباره‌اش صحبت کردیم. موقع خطا، `?` به‌جای `panic!` مقدار خطا را از function فعلی برمی‌گرداند تا کدی که آن را فراخوانده به خطا رسیدگی کند.

سوم، `run` حالا در حالت موفقیت مقدار `Ok` را برمی‌گرداند. در signature گفته‌ایم که type مقدار موفقیت `()` است، پس باید مقدار unit type را داخل `Ok` بگذاریم. syntax عبارت `Ok(())` شاید اول کمی عجیب به نظر برسد. استفاده از `()` به این شکل در Rust رایج است و نشان می‌دهد `run` را فقط برای side effect هایش، مثل چاپ کردن، فرا می‌خوانیم. مقدار برگشتی دیگری لازم نداریم.

وقتی این کد را اجرا کنید، compile می‌شود اما یک warning نمایش می‌دهد:

```console
{{#include ../listings/ch12-an-io-project/listing-12-12/output.txt}}
```

Rust به ما می‌گوید کد مقدار `Result` را کنار گذاشته، در حالی‌که ممکن است این مقدار از وقوع خطا خبر بدهد. ما بررسی نمی‌کنیم که خطایی رخ داده یا نه و compiler یادآوری می‌کند که احتمالاً می‌خواستیم اینجا به خطا رسیدگی کنیم. حالا این مشکل را برطرف کنیم.

#### رسیدگی به خطاهای برگشتی از `run` در `main` { #handling-errors-returned-from-run-in-main }

برای بررسی و رسیدگی به خطاها تقریباً همان شیوهٔ `Config::build` در نمونهٔ ۱۲-۱۰ را دنبال می‌کنیم، با یک تفاوت کوچک:

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/no-listing-01-handling-errors-in-main/src/main.rs:here}}
```

با `if let` بررسی می‌کنیم آیا `run` مقدار `Err` برگردانده است یا نه. اگر خطایی برگردد، `process::exit(1)` را فرا می‌خوانیم. در `Config::build` می‌خواستیم مقدار داخل `Ok` را با `unwrap_or_else` بگیریم چون آن مقدار نمونهٔ `Config` بود. اما `run` در حالت موفقیت فقط `()` برمی‌گرداند. برای ما همین که خطا را تشخیص بدهیم کافی است، پس نیازی نداریم `unwrap_or_else` مقدار موفقیت را بیرون بیاورد.

بدنهٔ `if let` و بدنهٔ closure در `unwrap_or_else` در هر دو حالت یک کار می‌کنند. خطا را چاپ می‌کنیم و از برنامه خارج می‌شویم.

### انتقال کد به یک library crate { #splitting-code-into-a-library-crate }

پروژهٔ `minigrep` تا اینجا به‌خوبی پیش رفته است. حالا بخشی از کد _src/main.rs_ را به _src/lib.rs_ منتقل می‌کنیم. به این ترتیب می‌توانیم کد را test کنیم و مسئولیت‌های _src/main.rs_ کمتر می‌شود.

کدی را که مسئول جست‌وجوی متن است در _src/lib.rs_ تعریف می‌کنیم. این‌طوری ما و هر کسی که از library `minigrep` استفاده کند می‌توانیم function جست‌وجو را بیرون از binary خودِ `minigrep` هم فرا بخوانیم.

ابتدا signature تابع `search` را در _src/lib.rs_ مطابق نمونهٔ ۱۲-۱۳ تعریف می‌کنیم و در بدنهٔ آن macro `unimplemented!` را فرا می‌خوانیم. وقتی implementation آن را کامل کنیم، signature را دقیق‌تر توضیح می‌دهیم.

<Listing number="12-13" file-name="src/lib.rs" caption="تعریف function `search` در *src/lib.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-13/src/lib.rs}}
```

</Listing>

در تعریف function از keyword `pub` استفاده کرده‌ایم تا `search` بخشی از public API این library crate باشد. حالا یک library crate داریم که می‌توانیم از binary crate خودمان آن را فرا بخوانیم و برایش test بنویسیم.

حالا باید کد تعریف‌شده در _src/lib.rs_ را به scope مربوط به binary crate در _src/main.rs_ بیاوریم و آن را طبق نمونهٔ ۱۲-۱۴ فرا بخوانیم.

<Listing number="12-14" file-name="src/main.rs" caption="استفاده از function `search` در library crate مربوط به `minigrep` از *src/main.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-14/src/main.rs:here}}
```

</Listing>

یک خط `use minigrep::search` اضافه می‌کنیم تا function `search` را از library crate به scope مربوط به binary crate بیاوریم. بعد در `run`، به‌جای چاپ کردن محتوای فایل، `search` را فرا می‌خوانیم و `config.query` و `contents` را به‌عنوان argument به آن می‌دهیم. سپس `run` با یک حلقهٔ `for` هر خطی را که `search` مطابق عبارت جست‌وجو تشخیص داده و برگردانده چاپ می‌کند. این فرصت خوبی است که فراخوانی‌های `println!` را از `main` برداریم؛ همان‌هایی که عبارت جست‌وجو و مسیر فایل را نشان می‌دادند. از این به بعد، اگر خطایی رخ ندهد، برنامه فقط نتیجهٔ جست‌وجو را چاپ می‌کند.

function جست‌وجو قبل از اینکه چیزی چاپ شود همهٔ نتایج را در یک vector جمع می‌کند و آن را برمی‌گرداند. برای فایل‌های بزرگ، این implementation ممکن است نتایج را با تأخیر نشان دهد، چون هر نتیجه بلافاصله بعد از پیدا شدن چاپ نمی‌شود. در فصل ۱۳ یک راه احتمالی برای حل این مسئله با iterator ها بررسی می‌کنیم.

کار زیادی کردیم، اما این تغییرها کار بعدی را آسان‌تر می‌کنند. حالا هم رسیدگی به خطاها ساده‌تر است و هم کد از بخش‌های مستقل‌تری تشکیل شده است. از اینجا به بعد تقریباً همهٔ تغییرهای ما در _src/lib.rs_ انجام می‌شوند.

از این ساختار تازه استفاده می‌کنیم و سراغ کاری می‌رویم که با کد قبلی سخت بود و حالا ساده شده است. چند test می‌نویسیم.

[ch13]: ch13-00-functional-features.html
[ch9-custom-types]: ch09-03-to-panic-or-not-to-panic.html#creating-custom-types-for-validation
[ch9-error-guidelines]: ch09-03-to-panic-or-not-to-panic.html#guidelines-for-error-handling
[ch9-result]: ch09-02-recoverable-errors-with-result.html
[ch18]: ch18-00-oop.html
[ch9-question-mark]: ch09-02-recoverable-errors-with-result.html#a-shortcut-for-propagating-errors-the--operator
