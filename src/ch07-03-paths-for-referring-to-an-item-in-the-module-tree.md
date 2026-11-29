## استفاده از path برای دسترسی به item در module tree { #paths-for-referring-to-an-item-in-the-module-tree }

برای نشان دادن جای یک item در module tree به Rust، از path استفاده می‌کنیم. این کار شبیه پیدا کردن فایل یا پوشه در filesystem است. برای فراخوانی یک function هم باید path آن را بدانیم.

یک path می‌تواند دو شکل داشته باشد:

- _Absolute path_ مسیر کامل از crate root است. برای کدِ یک crate خارجی، با نام همان crate شروع می‌شود. برای کدی در crate فعلی، با کلمهٔ `crate` شروع می‌شود.
- _Relative path_ از module فعلی شروع می‌شود و از `self`، `super` یا یک identifier در همان module استفاده می‌کند.

در هر دو حالت، بخش‌های path یک یا چند identifier هستند که با دو دونقطه (`::`) از هم جدا می‌شوند.

به Listing 7-1 برگردید و فرض کنید می‌خواهیم `add_to_waitlist` را فراخوانی کنیم. باید بدانیم path این function چیست. Listing 7-3 همان Listing 7-1 است که چند module و function آن حذف شده‌اند.

دو راه برای فراخوانی `add_to_waitlist` از یک function تازه به نام `eat_at_restaurant` نشان می‌دهیم. این function را در crate root تعریف کرده‌ایم. هر دو path درست‌اند، ولی مشکل دیگری باعث می‌شود مثال فعلاً compile نشود. کمی جلوتر دلیلش را می‌بینیم.

`eat_at_restaurant` بخشی از public API مربوط به library crate ماست. برای همین آن را با `pub` مشخص می‌کنیم. در بخش [«باز کردن دسترسی به path با pub»][pub]<!-- ignore --> دربارهٔ `pub` بیشتر می‌خوانید.

<Listing number="7-3" file-name="src/lib.rs" caption="فراخوانی `add_to_waitlist` با absolute path و relative path">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-03/src/lib.rs}}
```

</Listing>

بار اول که در `eat_at_restaurant`، `add_to_waitlist` را فراخوانی می‌کنیم، از absolute path استفاده می‌کنیم. این دو function در یک crate هستند، پس می‌توانیم path را با `crate` شروع کنیم. بعد نام moduleها را یکی‌یکی می‌نویسیم تا به `add_to_waitlist` برسیم. اگر filesystem ساختار مشابهی داشت، برای اجرای برنامهٔ `add_to_waitlist` مسیر `/front_of_house/hosting/add_to_waitlist` را می‌نوشتیم. شروع از `crate` شبیه این است که در shell مسیر را با `/` شروع کنید تا از ریشهٔ filesystem به راه بیفتید.

بار دوم، برای فراخوانی `add_to_waitlist` در `eat_at_restaurant` از relative path استفاده می‌کنیم. path با `front_of_house` شروع می‌شود. این module در همان سطح از module tree تعریف شده که `eat_at_restaurant` در آن است. معادل آن در filesystem مسیر `front_of_house/hosting/add_to_waitlist` است. این path از نام module شروع شده، پس relative است.

انتخاب relative path یا absolute path به پروژهٔ شما بستگی دارد. ببینید بیشتر پیش می‌آید که تعریف یک item را همراهِ کدی که از آن استفاده می‌کند جابه‌جا کنید یا جدا از آن. اگر module به نام `front_of_house` و function به نام `eat_at_restaurant` را با هم به module تازه‌ای به نام `customer_experience` ببریم، باید absolute path مربوط به `add_to_waitlist` را به‌روز کنیم، اما relative path همچنان معتبر است. اگر فقط `eat_at_restaurant` را به module دیگری به نام `dining` ببریم، absolute path فراخوانی `add_to_waitlist` سر جایش می‌ماند و باید relative path را عوض کنیم. معمولاً absolute path را ترجیح می‌دهیم، چون بیشتر پیش می‌آید تعریف‌ها و کدهای فراخواننده را جداگانه جابه‌جا کنیم.

سعی کنید Listing 7-3 را compile کنید تا معلوم شود چرا هنوز اجرا نمی‌شود. پیام‌های خطا در Listing 7-4 آمده‌اند.

<Listing number="7-4" caption="پیام‌های compiler هنگام build کردن کد Listing 7-3">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-03/output.txt}}
```

</Listing>

خطاها می‌گویند module به نام `hosting`، private است. یعنی pathهای `hosting` و `add_to_waitlist` درست‌اند، اما Rust اجازه نمی‌دهد از آن‌ها استفاده کنیم، چون به بخش‌های private دسترسی نداریم. در Rust، همهٔ itemها، از جمله function، method، struct، enum، module و constant، به‌صورت پیش‌فرض از دید moduleهای والد private هستند. اگر می‌خواهید itemی مثل function یا struct را private نگه دارید، آن را داخل یک module بگذارید.

itemهای module والد نمی‌توانند از itemهای private در module فرزند استفاده کنند. در جهت دیگر، itemهای module فرزند می‌توانند از itemهای moduleهایی که بالاتر از آن قرار دارند استفاده کنند. دلیلش این است که module فرزند جزئیات پیاده‌سازی خود را می‌پوشاند، اما به محیطی که در آن تعریف شده دسترسی دارد. به دفتر پشتی رستوران فکر کنید. کارهای دفتر برای مشتری‌ها private است، اما مدیر دفتر می‌تواند به بخش‌های رستورانی که اداره می‌کند دسترسی داشته باشد.

در module system زبان Rust، جزئیات پیاده‌سازی داخل module به‌صورت پیش‌فرض پنهان می‌مانند. این‌طوری معلوم است کدام قسمت‌های کد داخلی را می‌توانید عوض کنید بدون اینکه کد بیرونی از کار بیفتد. اگر لازم باشد moduleهای بالاتر به itemی از module فرزند دسترسی داشته باشند، می‌توانید آن item را با `pub`، public کنید.

### باز کردن دسترسی به path با `pub` { #exposing-paths-with-the-pub-keyword }

به خطای Listing 7-4 برگردیم که می‌گفت `hosting`، private است. می‌خواهیم `eat_at_restaurant` در module والد به `add_to_waitlist` در module فرزند دسترسی داشته باشد، پس مثل Listing 7-5، جلوی تعریف `hosting` keyword به نام `pub` می‌گذاریم.

<Listing number="7-5" file-name="src/lib.rs" caption="تعریف `hosting` با `pub` برای استفاده از آن در `eat_at_restaurant`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-05/src/lib.rs:here}}
```

</Listing>

با این حال، کد Listing 7-5 هنوز compile نمی‌شود. خطاها را در Listing 7-6 می‌بینید.

<Listing number="7-6" caption="پیام‌های compiler هنگام build کردن کد Listing 7-5">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-05/output.txt}}
```

</Listing>

چه شد؟ اضافه کردن `pub` قبل از `mod hosting` باعث می‌شود خودِ module، public شود. حالا اگر به `front_of_house` دسترسی داشته باشیم، به `hosting` هم دسترسی داریم. اما _محتوای_ `hosting` هنوز private است. public کردن module، itemهای درون آن را public نمی‌کند. گذاشتن `pub` روی module فقط اجازه می‌دهد کدِ moduleهای بالاتر از خود آن module نام ببرد. module ظرفی برای itemهاست و صرفِ public کردن ظرف کاربرد محدودی دارد. باید مشخص کنیم کدام itemهای داخلش هم public باشند.

خطاهای Listing 7-6 می‌گویند `add_to_waitlist`، private است. قواعد privacy علاوه بر module، برای struct، enum، function و method هم برقرار است.

مثل Listing 7-7، قبل از تعریف `add_to_waitlist` هم `pub` می‌گذاریم تا function، public شود.

<Listing number="7-7" file-name="src/lib.rs" caption="با گذاشتن `pub` جلوی `mod hosting` و `fn add_to_waitlist`، می‌توانیم function را از `eat_at_restaurant` فراخوانی کنیم.">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-07/src/lib.rs:here}}
```

</Listing>

حالا کد compile می‌شود. برای اینکه ببینیم `pub` چطور دسترسی را در `eat_at_restaurant` امکان‌پذیر کرده است، هر دو path را با توجه به قواعد privacy بررسی می‌کنیم.

در absolute path از `crate`، یعنی ریشهٔ module tree، شروع می‌کنیم. `front_of_house` در crate root تعریف شده و public نیست، اما `eat_at_restaurant` هم در همان module تعریف شده است. چون این دو در یک سطح‌اند، در `eat_at_restaurant` می‌توانیم به `front_of_house` اشاره کنیم. بعد به `hosting` می‌رسیم که با `pub` مشخص شده است. به module والدش دسترسی داریم، پس به `hosting` هم دسترسی داریم. در آخر، `add_to_waitlist` هم با `pub` مشخص شده و به module والدش دسترسی داریم، پس فراخوانی انجام می‌شود.

منطق relative path هم همین است و فقط قدم اول فرق دارد. به‌جای crate root، از `front_of_house` شروع می‌کنیم. `front_of_house` در همان moduleی تعریف شده که `eat_at_restaurant` در آن است، پس این شروع معتبر است. به‌خاطر `pub` بودن `hosting` و `add_to_waitlist`، بقیهٔ path هم معتبر است و function را می‌توانیم فراخوانی کنیم.

اگر می‌خواهید library crate خود را به اشتراک بگذارید، public API قرارداد شما با کاربران crate است. این API مشخص می‌کند پروژه‌های دیگر چطور با کد شما کار کنند. برای تغییر دادن public API به شکلی که استفاده از crate برای دیگران آسان بماند، نکات زیادی هست که در این کتاب به آن‌ها نمی‌پردازیم. اگر این موضوع برایتان جالب است، [راهنمای Rust API][api-guidelines] را ببینید.

> #### روش پیشنهادی برای package دارای binary و library { #best-practices-for-packages-with-a-binary-and-a-library }
>
> گفتیم یک package می‌تواند هم _src/main.rs_ را به‌عنوان crate root برای binary و هم _src/lib.rs_ را به‌عنوان crate root برای library داشته باشد. نام هر دو crate به‌صورت پیش‌فرض همان نام package است. در این الگو، معمولاً فقط آن‌قدر کد در binary crate می‌گذاریم که فایل اجرایی راه بیفتد و کد library crate را فراخوانی کند. با این کار، قسمت عمدهٔ قابلیت‌های package در library crate می‌ماند تا پروژه‌های دیگر هم بتوانند از آن‌ها استفاده کنند.
>
> module tree را در _src/lib.rs_ تعریف کنید. در binary crate می‌توانید از هر item که public است استفاده کنید، به این شرط که path را با نام package شروع کنید. binary crate هم مثل یک crate کاملاً خارجی فقط از public API مربوط به library crate استفاده می‌کند. این کار به شما کمک می‌کند API بهتری طراحی کنید، چون خودتان هم باید مثل بقیه از آن استفاده کنید.
>
> در [فصل ۱۲][ch12]<!-- ignore --> این روش سازمان‌دهی را با یک برنامهٔ command line نشان می‌دهیم که هم binary crate دارد و هم library crate.

{{#quiz ../quizzes/ch07-03-paths-sec1.toml}}

### شروع relative path با `super` { #starting-relative-paths-with-super }

برای نوشتن relative pathی که از module والد شروع شود، ابتدای path، `super` می‌گذاریم. این شبیه شروع مسیر فایل با `..` برای رفتن به پوشهٔ والد است. وقتی می‌دانیم یک item در module والد قرار دارد، `super` راه رسیدن به آن را مشخص می‌کند. اگر module فرزند به والدش نزدیک باشد و بعداً بخواهیم این بخش از module tree را جابه‌جا کنیم، این روش کار را راحت‌تر می‌کند.

در Listing 7-8 آشپز یک سفارش اشتباه را اصلاح می‌کند و خودش آن را به مشتری می‌رساند. `fix_incorrect_order` در module به نام `back_of_house` تعریف شده است. این function با pathی که از `super` شروع می‌شود، `deliver_order` را در module والد فراخوانی می‌کند.

<Listing number="7-8" file-name="src/lib.rs" caption="فراخوانی function با relative pathی که با `super` شروع می‌شود">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-08/src/lib.rs}}
```

</Listing>

`fix_incorrect_order` در `back_of_house` است، پس با `super` به module والد `back_of_house` می‌رویم. اینجا والد همان `crate`، یعنی ریشه است. از آنجا به `deliver_order` می‌رسیم. احتمالاً اگر بخواهیم module tree را دوباره مرتب کنیم، `back_of_house` و `deliver_order` را با هم جابه‌جا می‌کنیم و رابطه‌شان عوض نمی‌شود. برای همین از `super` استفاده کردیم تا در صورت جابه‌جایی، جاهای کمتری از کد به تغییر نیاز داشته باشند.

### public کردن struct و enum { #making-structs-and-enums-public }

با `pub` می‌توانیم struct و enum را هم public کنیم، اما رفتارشان یکسان نیست. اگر قبل از تعریف struct، `pub` بگذارید، خود struct، public می‌شود و fieldهایش private می‌مانند. می‌توانید جداگانه تصمیم بگیرید کدام field باید public باشد. در Listing 7-9، struct به نام `back_of_house::Breakfast` را public کرده‌ایم. field به نام `toast`، public است، اما `seasonal_fruit`، private می‌ماند. در رستوران، مشتری نوع نان وعده‌اش را انتخاب می‌کند، ولی آشپز با توجه به فصل و موجودی تعیین می‌کند چه میوه‌ای کنار غذا باشد. چون میوه‌های موجود زود عوض می‌شوند، مشتری نمی‌تواند میوه را انتخاب کند یا از قبل ببیند چه میوه‌ای می‌گیرد.

<Listing number="7-9" file-name="src/lib.rs" caption="یک struct با fieldهای public و private">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-09/src/lib.rs}}
```

</Listing>

چون `toast` در `back_of_house::Breakfast`، public است، در `eat_at_restaurant` می‌توانیم مقدارش را با dot notation بخوانیم یا عوض کنیم. چون `seasonal_fruit`، private است، در `eat_at_restaurant` به آن دسترسی نداریم. خطی را که مقدار `seasonal_fruit` را عوض می‌کند از حالت comment درآورید تا خطای compiler را ببینید.

چون `back_of_house::Breakfast` یک field خصوصی دارد، برای ساختن instance از `Breakfast` باید یک associated function عمومی ارائه دهد. اینجا اسمش را `summer` گذاشته‌ایم. بدون آن، در `eat_at_restaurant` نمی‌توانستیم instance بسازیم، چون اجازه نداریم مقدار field خصوصی `seasonal_fruit` را در آنجا تعیین کنیم.

وقتی یک enum را public می‌کنیم، همهٔ variantهای آن هم public می‌شوند. کافی است مثل Listing 7-10، قبل از keyword به نام `enum`، `pub` بنویسیم.

<Listing number="7-10" file-name="src/lib.rs" caption="public کردن enum، همهٔ variantهای آن را public می‌کند.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-10/src/lib.rs}}
```

</Listing>

چون enum به نام `Appetizer` را public کرده‌ایم، می‌توانیم از variantهای `Soup` و `Salad` در `eat_at_restaurant` استفاده کنیم.

enum وقتی کاربرد دارد که variantهایش در دسترس باشند. گذاشتن `pub` روی تک‌تک variantها هر بار دردسر درست می‌کرد، پس variantهای enum در این حالت به‌صورت پیش‌فرض public هستند. struct حتی با fieldهای private هم معمولاً کاربرد دارد. برای همین fieldهای struct از قاعدهٔ عمومی پیروی می‌کنند و تا وقتی با `pub` مشخص نشده‌اند، private می‌مانند.

هنوز یک کاربرد `pub` را ندیده‌ایم که به آخرین قابلیت module system مربوط می‌شود: keyword به نام `use`. اول `use` را جداگانه بررسی می‌کنیم و بعد می‌بینیم چطور آن را با `pub` ترکیب کنیم.

{{#quiz ../quizzes/ch07-03-paths-sec2.toml}}

[pub]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[api-guidelines]: https://rust-lang.github.io/api-guidelines/
[ch12]: ch12-00-an-io-project.html
