## کار با environment variable ها { #working-with-environment-variables }

با یک قابلیت تازه، binary مربوط به `minigrep` را بهتر می‌کنیم. کاربر می‌تواند با یک environment variable، یعنی متغیری که از محیط اجرای برنامه می‌آید، جست‌وجوی case-insensitive را فعال کند تا بزرگی و کوچکی حروف اهمیتی نداشته باشد. می‌توانستیم این قابلیت را به‌عنوان یک گزینهٔ خط فرمان اضافه کنیم، اما در آن صورت کاربر باید برای هر جست‌وجو گزینه را وارد می‌کرد. با environment variable، کافی است آن را یک بار تنظیم کند تا همهٔ جست‌وجوهای همان نشست terminal بدون حساسیت به بزرگی و کوچکی حروف انجام شوند.

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-a-failing-test-for-the-case-insensitive-search-function"></a>

### نوشتن یک test ردشونده برای جست‌وجوی case-insensitive { #writing-a-failing-test-for-case-insensitive-search }

قرار است به library `minigrep` یک function تازه به نام `search_case_insensitive` اضافه کنیم تا وقتی environment variable مقدار دارد فراخوانی شود. مراحل TDD را ادامه می‌دهیم، پس اولین قدم دوباره نوشتن یک test ردشونده است. برای `search_case_insensitive` یک test جدید می‌نویسیم. برای روشن شدن تفاوت دو test، نام test قدیمی را از `one_result` به `case_sensitive` تغییر می‌دهیم، همان‌طور که در نمونهٔ ۱۲-۲۰ می‌بینید.

<Listing number="12-20" file-name="src/lib.rs" caption="نوشتن یک test ردشونده برای جست‌وجوی case-insensitive که قرار است اضافه کنیم">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-20/src/lib.rs:here}}
```

</Listing>

مقدار `contents` در test قدیمی را هم تغییر داده‌ایم. یک خط تازه با متن `"Duct tape."` و حرف بزرگ _D_ اضافه کردیم. در جست‌وجوی case-sensitive این خط نباید با عبارت `"duct"` مطابقت داشته باشد. این تغییر کمک می‌کند مطمئن شویم جست‌وجوی case-sensitive قبلی از کار نمی‌افتد. این test باید الان قبول شود و در طول کار روی جست‌وجوی case-insensitive هم همچنان قبول بماند.

test جدید جست‌وجوی case-insensitive از `"rUsT"` به‌عنوان عبارت جست‌وجو استفاده می‌کند. در `search_case_insensitive` که قرار است اضافه کنیم، عبارت `"rUsT"` باید هم با خطی که شامل `"Rust:"` با _R_ بزرگ است و هم با خط `"Trust me."` مطابقت داشته باشد، با اینکه بزرگی و کوچکی حروف هر دو با عبارت جست‌وجو فرق دارد. این همان test ردشوندهٔ ماست. هنوز `search_case_insensitive` را تعریف نکرده‌ایم، پس کد حتی compile نمی‌شود. اگر می‌خواهید رد شدن خود test را ببینید، می‌توانید مثل `search` در نمونهٔ ۱۲-۱۶ موقتاً implementation ساده‌ای بنویسید که همیشه vector خالی برگرداند. این‌طوری test compile می‌شود و بعد رد می‌شود.

### پیاده‌سازی function `search_case_insensitive` { #implementing-the-search_case_insensitive-function }

function `search_case_insensitive` در نمونهٔ ۱۲-۲۱ تقریباً مثل `search` است. فقط `query` و هر `line` را به حروف کوچک تبدیل می‌کنیم. به این ترتیب، فرقی نمی‌کند حروف argument های ورودی کوچک باشند یا بزرگ. وقتی دنبال عبارت جست‌وجو در خط می‌گردیم، حروف هر دو کوچک‌اند.

<Listing number="12-21" file-name="src/lib.rs" caption="تعریف function `search_case_insensitive` برای کوچک کردن حروف عبارت جست‌وجو و خط پیش از مقایسه">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-21/src/lib.rs:here}}
```

</Listing>

اول، حروف string `query` را کوچک می‌کنیم و نتیجه را در یک متغیر جدید با همان نام نگه می‌داریم. این کار با shadowing، یعنی تعریف متغیر تازه با نام یک متغیر قبلی، انجام می‌شود. با فراخوانی `to_lowercase` فرقی نمی‌کند کاربر `"rust"`، `"RUST"`، `"Rust"` یا `"rUsT"` را جست‌وجو کند. با همه مثل `"rust"` رفتار می‌کنیم. `to_lowercase` حالت‌های سادهٔ Unicode را پوشش می‌دهد، اما در همهٔ حالت‌ها نتیجهٔ دقیق نمی‌دهد. در یک برنامهٔ واقعی لازم است این بخش را کامل‌تر کنیم. در این مثال، برای تمرین کار با environment variable همین مقدار کافی است.

دقت کنید که `query` حالا یک `String` است. `to_lowercase` دادهٔ جدید می‌سازد و دیگر فقط یک reference به دادهٔ فعلی نداریم. فرض کنید عبارت جست‌وجو `"rUsT"` باشد. آن string slice حروف کوچک `u` و `t` را ندارد که بتوانیم همان‌ها را استفاده کنیم، پس باید برای یک `String` تازه با محتوای `"rust"` حافظه بگیریم. حالا برای دادن `query` به‌عنوان argument به method `contains` باید یک `&` اضافه کنیم، چون در signature تابع `contains`، ورودی یک string slice است.

بعد برای هر `line`، method `to_lowercase` را فرا می‌خوانیم تا همهٔ حروفش کوچک شوند. حالا که حروف `line` و `query` هر دو کوچک شده‌اند، جست‌وجو به بزرگی و کوچکی حروف عبارت وابسته نیست.

ببینیم test ها با این implementation قبول می‌شوند یا نه:

```console
{{#include ../listings/ch12-an-io-project/listing-12-21/output.txt}}
```

test ها قبول شدند. حالا باید function جدید `search_case_insensitive` را از `run` فرا بخوانیم. اول، یک گزینه به struct `Config` اضافه می‌کنیم تا بتوانیم بین جست‌وجوی case-sensitive و case-insensitive انتخاب کنیم. با اضافه کردن این field خطای compiler می‌گیریم، چون هنوز جایی به آن مقدار اولیه نداده‌ایم:

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:here}}
```

field `ignore_case` را اضافه کردیم که یک مقدار Boolean نگه می‌دارد. بعد باید `run` مقدار این field را بررسی کند و بر اساس آن تصمیم بگیرد `search` را فرا بخواند یا `search_case_insensitive` را. این تغییر را در نمونهٔ ۱۲-۲۲ می‌بینید. این کد هنوز compile نمی‌شود.

<Listing number="12-22" file-name="src/main.rs" caption="فراخوانی `search` یا `search_case_insensitive` بر اساس مقدار `config.ignore_case`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:there}}
```

</Listing>

در آخر باید بررسی کنیم که environment variable تنظیم شده است یا نه. function های کار با environment variable در module `env` از standard library قرار دارند. این module از قبل در ابتدای _src/main.rs_ به scope آورده شده است. مطابق نمونهٔ ۱۲-۲۳، از function `var` در module `env` استفاده می‌کنیم تا ببینیم برای environment variable به نام `IGNORE_CASE` مقداری تنظیم شده است یا نه.

<Listing number="12-23" file-name="src/main.rs" caption="بررسی اینکه آیا environment variable به نام `IGNORE_CASE` مقدار دارد">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-23/src/main.rs:here}}
```

</Listing>

اینجا متغیر جدید `ignore_case` را می‌سازیم. برای تعیین مقدارش، `env::var` را با نام environment variable یعنی `IGNORE_CASE` فرا می‌خوانیم. `env::var` یک `Result` برمی‌گرداند. اگر environment variable تنظیم شده باشد و مقدار آن Unicode معتبر باشد، نتیجه variant موفق `Ok` است و مقدار متغیر را در خود دارد. اگر متغیر تنظیم نشده باشد، نتیجه variant `Err` است.

با method `is_ok` روی `Result` بررسی می‌کنیم که environment variable تنظیم شده و قابل‌خواندن است یا نه. اگر این‌طور باشد، برنامه باید جست‌وجوی case-insensitive انجام دهد. اگر `IGNORE_CASE` تنظیم نشده باشد، `is_ok` مقدار `false` را برمی‌گرداند و جست‌وجو case-sensitive می‌ماند. خودِ _مقدار_ متغیر برایمان مهم نیست؛ فقط وضعیتش را بررسی می‌کنیم. برای همین از `is_ok` استفاده می‌کنیم و لازم نیست سراغ `unwrap`، `expect` یا method های دیگر `Result` برویم.

مقدار متغیر `ignore_case` را در نمونهٔ `Config` می‌گذاریم تا `run` بتواند آن را بخواند و مثل نمونهٔ ۱۲-۲۲ تشخیص دهد که باید `search_case_insensitive` را فرا بخواند یا `search` را.

امتحانش کنیم. اول برنامه را بدون تنظیم environment variable و با عبارت `to` اجرا می‌کنیم. باید هر خطی پیدا شود که _to_ با حروف کوچک در آن آمده است:

```console
{{#include ../listings/ch12-an-io-project/listing-12-23/output.txt}}
```

جست‌وجوی قبلی همچنان کار می‌کند. حالا `IGNORE_CASE` را روی `1` تنظیم می‌کنیم و برنامه را دوباره با همان عبارت `to` اجرا می‌کنیم:

```console
$ IGNORE_CASE=1 cargo run -- to poem.txt
```

اگر از PowerShell استفاده می‌کنید، تنظیم environment variable و اجرای برنامه را با دو دستور جدا انجام دهید:

```console
PS> $Env:IGNORE_CASE=1; cargo run -- to poem.txt
```

با این کار، `IGNORE_CASE` تا پایان همین نشست shell فعال می‌ماند. می‌توانید با cmdlet `Remove-Item` آن را حذف کنید:

```console
PS> Remove-Item Env:IGNORE_CASE
```

حالا باید خط‌هایی را هم بگیریم که _to_ در آن‌ها با یک یا چند حرف بزرگ نوشته شده است:

<!-- manual-regeneration
cd listings/ch12-an-io-project/listing-12-23
IGNORE_CASE=1 cargo run -- to poem.txt
can't extract because of the environment variable
-->

```console
Are you nobody, too?
How dreary to be somebody!
To tell your name the livelong day
To an admiring bog!
```

این بار خط‌هایی که _To_ داشتند هم پیدا شدند. حالا برنامهٔ `minigrep` می‌تواند با یک environment variable جست‌وجوی case-insensitive انجام دهد. تا اینجا دیدید که چطور می‌شود گزینه‌های برنامه را با argument های خط فرمان یا با environment variable تنظیم کرد.

بعضی برنامه‌ها برای یک تنظیم، هم argument خط فرمان می‌پذیرند و هم environment variable. در این حالت خود برنامه تعیین می‌کند کدام‌یک اولویت دارد. برای تمرین، کاری کنید که حساسیت به بزرگی و کوچکی حروف هم با یک argument خط فرمان و هم با یک environment variable قابل‌تنظیم باشد. بعد تصمیم بگیرید اگر یکی جست‌وجوی case-sensitive و دیگری جست‌وجوی case-insensitive را بخواهد، برنامه کدام را در اولویت بگذارد.

module `std::env` قابلیت‌های دیگری هم برای کار با environment variable ها دارد. برای دیدن آن‌ها، مستندات این module را بخوانید.
