<!-- Old headings. Do not remove or links may break. -->
<a id="developing-the-librarys-functionality-with-test-driven-development"></a>

## اضافه کردن قابلیت‌ها با Test-Driven Development { #adding-functionality-with-test-driven-development }

حالا که منطق جست‌وجو در _src/lib.rs_ و جدا از function `main` قرار دارد، برای بخش اصلی برنامه آسان‌تر test می‌نویسیم. می‌توانیم function ها را مستقیم با argument های مختلف فرا بخوانیم و return value ها را بررسی کنیم. لازم نیست binary برنامه را از خط فرمان اجرا کنیم.

در این بخش با Test-Driven Development (یا TDD)، یعنی روشی که در آن از نوشتن test شروع می‌کنیم، جست‌وجو را به برنامهٔ `minigrep` اضافه می‌کنیم. مراحل کار این‌ها هستند:

1. یک test بنویسید که رد شود. آن را اجرا کنید و مطمئن شوید به همان دلیلی رد می‌شود که انتظار دارید.
2. فقط به اندازه‌ای کد بنویسید یا تغییر بدهید که test جدید قبول شود.
3. کدی را که اضافه یا تغییر داده‌اید refactor کنید و مطمئن شوید test ها همچنان قبول می‌شوند.
4. دوباره از مرحلهٔ اول شروع کنید.

TDD یکی از چندین روش نوشتن نرم‌افزار است و می‌تواند به طراحی کد جهت بدهد. وقتی test را قبل از کدی می‌نویسید که آن را قبول می‌کند، در طول کار راحت‌تر می‌توانید پوشش test ها را بالا نگه دارید.

برای پیاده‌سازی جست‌وجو از test شروع می‌کنیم. برنامه عبارت جست‌وجو را در محتوای فایل پیدا می‌کند و فهرستی از خط‌هایی می‌دهد که آن عبارت را دارند. این قابلیت را در function ای به نام `search` اضافه می‌کنیم.

### نوشتن یک test که رد می‌شود { #writing-a-failing-test }

در _src/lib.rs_ یک module به نام `tests` با یک test function اضافه می‌کنیم، همان‌طور که در [فصل ۱۱][ch11-anatomy]<!-- ignore --> انجام دادیم. این test رفتار مورد انتظار از `search` را مشخص می‌کند. `search` یک عبارت جست‌وجو و یک متن می‌گیرد و فقط خط‌هایی از متن را برمی‌گرداند که آن عبارت را داشته باشند. این test را در نمونهٔ ۱۲-۱۵ می‌بینید.

<Listing number="12-15" file-name="src/lib.rs" caption="نوشتن یک test ردشونده برای رفتار مورد انتظار از function `search`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-15/src/lib.rs:here}}
```

</Listing>

این test دنبال string `"duct"` می‌گردد. متن سه خط دارد و فقط یکی از آن‌ها شامل `"duct"` است. دقت کنید backslash بعد از دابل کوتیشن اول به Rust می‌گوید که در ابتدای محتوای این string literal کاراکتر newline نگذارد. با یک assertion بررسی می‌کنیم که نتیجهٔ `search` فقط همان خط مورد انتظار را داشته باشد.

اگر الان test را اجرا کنیم، رد می‌شود چون macro `unimplemented!` با پیام «not implemented» باعث panic می‌شود. طبق مراحل TDD، فعلاً فقط به اندازه‌ای کد اضافه می‌کنیم که فراخوانی function در test باعث panic نشود. مطابق نمونهٔ ۱۲-۱۶، `search` را طوری تعریف می‌کنیم که همیشه vector خالی برگرداند. بعد test باید compile شود و این بار به دلیل دیگری رد شود. vector خالی با vector ای که خط `"safe, fast, productive."` را دارد یکسان نیست.

<Listing number="12-16" file-name="src/lib.rs" caption="تعریف function `search` به اندازه‌ای که فراخوانی آن باعث panic نشود">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-16/src/lib.rs:here}}
```

</Listing>

حالا ببینیم چرا در signature تابع `search` باید lifetime صریح `'a` را تعریف کنیم و آن را هم برای argument `contents` و هم برای return value به کار ببریم. از [فصل ۱۰][ch10-lifetimes]<!-- ignore --> به یاد بیاورید که lifetime parameter ها مشخص می‌کنند lifetime کدام argument با lifetime مقدار برگشتی ارتباط دارد. اینجا مشخص می‌کنیم که string slice های موجود در vector برگشتی به بخش‌هایی از argument `contents` اشاره دارند، نه به `query`.

به بیان دیگر، به Rust می‌گوییم داده‌ای که `search` برمی‌گرداند تا زمانی معتبر است که دادهٔ ورودی در `contents` معتبر باشد. اعتبار reference به اعتبار داده‌ای بستگی دارد که slice به آن اشاره می‌کند. اگر compiler تصور کند داریم از `query` string slice می‌گیریم، بررسی درستی reference ها را بر اساس دادهٔ اشتباهی انجام می‌دهد.

اگر lifetime annotation ها را جا بیندازیم و بخواهیم این function را compile کنیم، این خطا را می‌بینیم:

```console
{{#include ../listings/ch12-an-io-project/output-only-02-missing-lifetimes/output.txt}}
```

Rust نمی‌داند کدام یک از دو parameter به خروجی مربوط است، پس باید آن را صریح مشخص کنیم. متن راهنما پیشنهاد می‌کند برای همهٔ parameter ها و type خروجی از یک lifetime parameter استفاده کنیم. این پیشنهاد برای این مثال دقیق نیست. تمام متن در `contents` است و می‌خواهیم بخش‌هایی از همان متن را برگردانیم که با عبارت جست‌وجو مطابقت دارند. بنابراین تنها parameter ای که باید با syntax مربوط به lifetime به مقدار برگشتی وصل کنیم، `contents` است.

در زبان‌های برنامه‌نویسی دیگر معمولاً لازم نیست در signature مشخص کنید کدام argument به return value مربوط است. این کار با تمرین آسان‌تر می‌شود. می‌توانید این مثال را با مثال‌های بخش [«اعتبارسنجی reference ها با lifetime ها»][validating-references-with-lifetimes]<!-- ignore --> در فصل ۱۰ مقایسه کنید.

### نوشتن کدی که test را قبول کند { #writing-code-to-pass-the-test }

حالا test رد می‌شود چون همیشه یک vector خالی برمی‌گردانیم. برای رفع این مشکل و تکمیل `search`، برنامه باید این مراحل را انجام دهد:

1. تک‌تک خط‌های محتوا را بررسی کند.
2. ببیند آیا خط فعلی عبارت جست‌وجو را دارد.
3. اگر دارد، آن خط را به فهرست مقادیر برگشتی اضافه کند.
4. اگر ندارد، کاری نکند.
5. فهرست خط‌های پیدا‌شده را برگرداند.

این مراحل را یکی‌یکی جلو می‌بریم. ابتدا روی خط‌ها حرکت می‌کنیم.

#### حرکت روی خط‌ها با method `lines` { #iterating-through-lines-with-the-lines-method }

Rust برای حرکت خط‌به‌خط روی string ها یک method به نام `lines` دارد. روش استفاده از آن را در نمونهٔ ۱۲-۱۷ می‌بینید. این کد هنوز compile نمی‌شود.

<Listing number="12-17" file-name="src/lib.rs" caption="حرکت روی تک‌تک خط‌های `contents`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-17/src/lib.rs:here}}
```

</Listing>

method `lines` یک iterator برمی‌گرداند، یعنی چیزی که عضوهای یک دنباله را یکی‌یکی در اختیارمان می‌گذارد. در [فصل ۱۳][ch13-iterators]<!-- ignore --> iterator ها را دقیق‌تر بررسی می‌کنیم. نمونهٔ این شیوه را در [نمونهٔ ۳-۵][ch3-iter]<!-- ignore --> هم دیدید. آنجا با یک حلقهٔ `for` و یک iterator کدی را برای هر عضو collection اجرا کردیم.

#### جست‌وجوی عبارت در هر خط { #searching-each-line-for-the-query }

حالا بررسی می‌کنیم آیا خط فعلی عبارت جست‌وجو را دارد یا نه. string ها method ای به نام `contains` دارند که همین کار را انجام می‌دهد. مثل نمونهٔ ۱۲-۱۸، فراخوانی `contains` را به `search` اضافه کنید. این کد هنوز compile نمی‌شود.

<Listing number="12-18" file-name="src/lib.rs" caption="بررسی اینکه آیا خط، string موجود در `query` را دارد">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-18/src/lib.rs:here}}
```

</Listing>

فعلاً داریم بخش‌های این قابلیت را یکی‌یکی اضافه می‌کنیم. برای اینکه کد compile شود، باید از بدنهٔ function مقداری برگردانیم، همان‌طور که در signature مشخص کردیم.

#### نگه‌داشتن خط‌های پیدا‌شده { #storing-matching-lines }

برای کامل کردن این function، باید خط‌هایی را که قرار است برگردانیم جایی نگه داریم. می‌توانیم قبل از حلقهٔ `for` یک vector از نوع mutable بسازیم و با method `push` هر `line` پیدا‌شده را در vector بگذاریم. بعد از حلقهٔ `for`، vector را برمی‌گردانیم. این را در نمونهٔ ۱۲-۱۹ می‌بینید.

<Listing number="12-19" file-name="src/lib.rs" caption="ذخیره کردن خط‌های پیدا‌شده برای برگرداندن آن‌ها">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:here}}
```

</Listing>

حالا `search` باید فقط خط‌هایی را برگرداند که `query` در آن‌ها آمده و test باید قبول شود. test را اجرا کنیم:

```console
{{#include ../listings/ch12-an-io-project/listing-12-19/output.txt}}
```

test قبول شد و همان رفتاری را که انتظار داشتیم بررسی کرد.

در این مرحله می‌توانیم ببینیم چطور implementation تابع جست‌وجو را refactor کنیم و test ها همچنان قبول شوند تا رفتار همان بماند. کد فعلی قابل‌قبول است، ولی از بعضی قابلیت‌های iterator ها استفاده نمی‌کند. در [فصل ۱۳][ch13-iterators]<!-- ignore -->، که iterator ها را دقیق‌تر بررسی می‌کنیم، به این مثال برمی‌گردیم و می‌بینیم چطور می‌شود آن را بهتر کرد.

حالا کل برنامه باید کار کند. اول کلمهٔ _frog_ را امتحان می‌کنیم که باید دقیقاً یک خط از شعر Emily Dickinson را برگرداند.

```console
{{#include ../listings/ch12-an-io-project/no-listing-02-using-search-in-run/output.txt}}
```

حالا کلمه‌ای را امتحان کنیم که باید در چند خط پیدا شود، مثلاً _body_:

```console
{{#include ../listings/ch12-an-io-project/output-only-03-multiple-matches/output.txt}}
```

در پایان، مطمئن شویم اگر کلمه‌ای در هیچ خطی از شعر نباشد، برنامه خطی برنمی‌گرداند. مثلاً _monomorphization_ را امتحان کنیم:

```console
{{#include ../listings/ch12-an-io-project/output-only-04-no-matches/output.txt}}
```

نسخهٔ کوچک خودمان از یک ابزار قدیمی را ساختیم و در این مسیر با ساختاردهی برنامه‌ها آشنا شدیم. چیزهایی هم دربارهٔ ورودی و خروجی فایل، lifetime ها، testing و parsing ورودی خط فرمان یاد گرفتیم.

برای کامل کردن این پروژه، کوتاه توضیح می‌دهیم که چطور با environment variable ها کار کنید و چطور روی standard error چاپ کنید. هر دو در نوشتن برنامه‌های خط فرمان به کار می‌آیند.

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[ch11-anatomy]: ch11-01-writing-tests.html#the-anatomy-of-a-test-function
[ch10-lifetimes]: ch10-03-lifetime-syntax.html
[ch3-iter]: ch03-05-control-flow.html#looping-through-a-collection-with-for
[ch13-iterators]: ch13-02-iterators.html
