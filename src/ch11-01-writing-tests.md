## چگونه test بنویسیم؟ { #how-to-write-tests }

_Test_ در Rust یک function است که بررسی می‌کند کد اصلی طبق انتظار کار کند. بدنهٔ test معمولاً این سه کار را می‌کند:

- داده یا وضعیت لازم را آماده می‌کند.
- کدی را که می‌خواهیم بررسی کنیم اجرا می‌کند.
- بررسی می‌کند نتیجه همان چیزی است که انتظار داشتیم.

حالا امکانات Rust برای همین کارها را می‌بینیم، از جمله attribute به نام `test`، چند macro و attribute به نام `should_panic`.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-anatomy-of-a-test-function"></a>

### ساختار function مربوط به test { #structuring-test-functions }

ساده‌ترین test در Rust، یک function با attribute به نام `test` است. attribute اطلاعاتی دربارهٔ بخشی از کد می‌دهد. مثلاً در فصل ۵ برای struct از attribute به نام `derive` استفاده کردیم. برای تبدیل یک function به test، در خط قبل از `fn` عبارت `#[test]` را بگذارید. وقتی `cargo test` را اجرا می‌کنید، Rust یک test runner binary می‌سازد که function های علامت‌گذاری‌شده را اجرا می‌کند و می‌گوید هرکدام موفق شده یا شکست خورده است.

هر بار پروژهٔ library تازه‌ای با Cargo می‌سازیم، یک test module با یک function آزمایشی برایمان تولید می‌شود. از آن به‌عنوان الگو استفاده می‌کنیم تا در شروع هر پروژه دوباره دنبال ساختار و syntax نگردیم. می‌توانید هر تعداد function یا module آزمایشی که لازم دارید اضافه کنید.

اول با test الگو کار می‌کنیم تا بفهمیم test ها چطور اجرا می‌شوند. بعد test های واقعی می‌نویسیم که کد خودمان را صدا می‌زنند و درستی رفتارش را بررسی می‌کنند.

یک library به نام `adder` می‌سازیم که دو عدد را جمع می‌کند:

```console
$ cargo new adder --lib
     Created library `adder` project
$ cd adder
```

محتوای _src/lib.rs_ در library به نام `adder` باید مثل نمونهٔ ۱۱-۱ باشد.

<Listing number="11-1" file-name="src/lib.rs" caption="کدی که `cargo new` خودکار می‌سازد">

<!-- manual-regeneration
cd listings/ch11-writing-automated-tests
rm -rf listing-11-01
cargo new listing-11-01 --lib --name adder
cd listing-11-01
echo "$ cargo test" > output.txt
RUSTFLAGS="-A unused_variables -A dead_code" RUST_TEST_THREADS=1 cargo test >> output.txt 2>&1
git diff output.txt # commit any relevant changes; discard irrelevant ones
cd ../../..
-->

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

</Listing>

اول فایل یک function نمونه به نام `add` داریم تا چیزی برای آزمایش باشد.

فعلاً فقط به `it_works` نگاه کنید. `#[test]` نشان می‌دهد که test runner باید این function را به‌عنوان test اجرا کند. ممکن است در module به نام `tests`، function های عادی هم برای آماده‌سازی حالت‌های مشترک یا کارهای تکراری داشته باشیم. پس باید مشخص کنیم کدام‌ها test هستند.

بدنهٔ نمونه از macro به نام `assert_eq!` استفاده می‌کند تا مطمئن شود `result`، یعنی حاصل `add` برای ۲ و ۲، برابر ۴ است. این یک assertion یا بررسی معمول در test است. امتحان کنیم تا ببینیم test موفق می‌شود.

`cargo test` همهٔ test های پروژه را اجرا می‌کند، مثل نمونهٔ ۱۱-۲.

<Listing number="11-2" caption="خروجی اجرای test خودکارِ اولیه">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-01/output.txt}}
```

</Listing>

Cargo، test را compile و اجرا کرده است. اول `running 1 test` را می‌بینیم. خط بعد نام function ساخته‌شده، یعنی `tests::it_works`، را نشان می‌دهد و می‌گوید نتیجه `ok` است. `test result: ok.` یعنی همهٔ test ها موفق شده‌اند. `1 passed; 0 failed` هم تعداد موفق و ناموفق را نشان می‌دهد.

می‌شود یک test را ignored علامت زد تا در مواقعی اجرا نشود. در بخش [«نادیده گرفتن test مگر با درخواست صریح»][ignoring]<!-- ignore --> سراغش می‌رویم. اینجا test ای را نادیده نگرفته‌ایم، پس `0 ignored` می‌بینیم. همچنین می‌شود به `cargo test` یک argument داد تا فقط test هایی با نام مطابق یک string اجرا شوند. این کار _filtering_ نام دارد و در بخش [«اجرای بخشی از test ها بر اساس نام»][subset]<!-- ignore --> می‌بینید. اینجا فیلتر نداریم، پس آخر خلاصه `0 filtered out` است.

آمار `0 measured` برای benchmark test هایی است که کارایی را اندازه می‌گیرند. هنگام نگارش کتاب این test ها فقط در nightly Rust در دسترس‌اند. برای اطلاعات بیشتر [مستندات benchmark test][bench] را ببینید.

از خط `Doc-tests adder` به بعد، خروجی documentation test هاست. هنوز چنین test ای نداریم، اما Rust می‌تواند نمونه‌های کد مستندات API را compile کند. این کمک می‌کند مستندات و کد با هم هماهنگ بمانند. در بخش [«documentation comment به‌عنوان test»][doc-comments]<!-- ignore --> از فصل ۱۴ شیوهٔ نوشتنشان را می‌بینید. فعلاً خروجی `Doc-tests` را کنار می‌گذاریم.

حالا test را مطابق نیازمان عوض می‌کنیم. اول نام `it_works` را مثلاً به `exploration` تغییر دهید:

<span class="filename">نام فایل: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/src/lib.rs}}
```

دوباره `cargo test` را اجرا کنید. حالا `exploration` به‌جای `it_works` در خروجی آمده است:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/output.txt}}
```

یک test دیگر اضافه می‌کنیم که عمداً شکست می‌خورد. وقتی چیزی در function مربوط به test، panic کند، test شکست می‌خورد. هر test در thread جدا اجرا می‌شود. اگر thread اصلی ببیند thread مربوط به test از کار افتاده، test را failed ثبت می‌کند. در فصل ۹ دیدیم که ساده‌ترین راه panic کردن فراخوانی `panic!` است. test تازه را با نام `another` در فایل _src/lib.rs_ وارد کنید، مثل نمونهٔ ۱۱-۳.

<Listing number="11-3" file-name="src/lib.rs" caption="اضافه کردن test دومی که به‌خاطر فراخوانی `panic!` شکست می‌خورد">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-03/src/lib.rs}}
```

</Listing>

دوباره `cargo test` را اجرا کنید. خروجی باید شبیه نمونهٔ ۱۱-۴ باشد: `exploration` موفق می‌شود و `another` شکست می‌خورد.

<Listing number="11-4" caption="نتیجهٔ یک test موفق و یک test ناموفق">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-03/output.txt}}
```

</Listing>

<!-- manual-regeneration
rg panicked listings/ch11-writing-automated-tests/listing-11-03/output.txt
check the line number of the panic matches the line number in the following paragraph
 -->

در خط `test tests::another` به‌جای `ok`، عبارت `FAILED` آمده است. بین نتیجه‌های جداگانه و خلاصه، دو بخش تازه می‌بینید. اولی دلیل دقیق هر شکست را نشان می‌دهد. اینجا `tests::another` در خط ۱۷ فایل _src/lib.rs_ با پیام `Make this test fail` panic کرده است. بخش بعد فقط نام test های ناموفق را فهرست می‌کند. این فهرست وقتی خروجی آزمون مفصل باشد کمک می‌کند یک test ناموفق را جدا اجرا و راحت‌تر debug کنیم. در بخش [«کنترل شیوهٔ اجرای test»][controlling-how-tests-are-run]<!-- ignore --> روش‌های بیشتری می‌بینیم.

در پایان خلاصه می‌گوید نتیجهٔ کلی `FAILED` است. یک test موفق و یکی ناموفق داشتیم.

حالا که نتیجه‌ها را در چند موقعیت دیده‌اید، سراغ چند macro دیگر، به‌جز `panic!`، می‌رویم که در test به کار می‌آیند.

<!-- Old headings. Do not remove or links may break. -->

<a id="checking-results-with-the-assert-macro"></a>

### بررسی نتیجه با `assert!` { #checking-results-with-assert }

macro به نام `assert!` در standard library وقتی مفید است که می‌خواهیم در test مطمئن شویم شرطی برابر `true` است. یک argument با نتیجهٔ Boolean به آن می‌دهیم. اگر مقدار `true` باشد اتفاقی نمی‌افتد و test موفق است. اگر `false` باشد، `assert!` آن‌قدر جلو می‌رود که `panic!` را صدا بزند و test شکست بخورد. به این شکل می‌توانیم بررسی کنیم کد همان کاری را انجام می‌دهد که می‌خواستیم.

در نمونهٔ ۵-۱۵ فصل ۵، struct به نام `Rectangle` و method به نام `can_hold` را دیدیم. در نمونهٔ ۱۱-۵ دوباره همان کد آمده است. آن را در _src/lib.rs_ بگذارید تا با `assert!` برایش test بنویسیم.

<Listing number="11-5" file-name="src/lib.rs" caption="struct به نام `Rectangle` و method به نام `can_hold` از فصل ۵">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-05/src/lib.rs}}
```

</Listing>

`can_hold` یک Boolean می‌دهد، پس برای `assert!` مناسب است. در نمونهٔ ۱۱-۶ یک `Rectangle` با عرض ۸ و ارتفاع ۷ می‌سازیم و بررسی می‌کنیم مستطیل دیگری با عرض ۵ و ارتفاع ۱ در آن جا می‌شود.

<Listing number="11-6" file-name="src/lib.rs" caption="test مربوط به `can_hold` برای بررسی اینکه مستطیل بزرگ‌تر، کوچک‌تر را در خود جا می‌دهد">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-06/src/lib.rs:here}}
```

</Listing>

خط `use super::*;` را در module به نام `tests` ببینید. این یک module معمولی است و قواعد visibility بخش [«مسیر دسترسی به آیتم در درخت module»][paths-for-referring-to-an-item-in-the-module-tree]<!-- ignore --> از فصل ۷ را دارد. چون `tests` داخلی است، کد مورد آزمایش از module بیرونی باید به scope آن بیاید. با glob هر آنچه در module بیرونی تعریف شده در `tests` در دسترس می‌شود.

test را `larger_can_hold_smaller` نامیده‌ایم و هر دو `Rectangle` لازم را ساخته‌ایم. بعد نتیجهٔ `larger.can_hold(&smaller)` را به `assert!` داده‌ایم. این expression باید `true` بدهد و test موفق شود. امتحانش کنیم.

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-06/output.txt}}
```

موفق شد. test دیگری اضافه می‌کنیم تا مطمئن شویم یک مستطیل کوچک نمی‌تواند مستطیل بزرگ‌تر را در خود جا بدهد:

<span class="filename">نام فایل: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/src/lib.rs:here}}
```

چون خروجی درست `can_hold` این بار `false` است، پیش از دادن نتیجه به `assert!` آن را معکوس می‌کنیم. پس test وقتی موفق می‌شود که `can_hold` مقدار `false` بدهد:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/output.txt}}
```

هر دو test موفق‌اند. حالا عمداً یک bug به کد اضافه می‌کنیم. در `can_hold` هنگام مقایسهٔ عرض‌ها، علامت بزرگ‌تر `>` را با کوچک‌تر `<` عوض می‌کنیم:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/src/lib.rs:here}}
```

بعد از اجرای دوبارهٔ test ها این خروجی را می‌بینیم:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/output.txt}}
```

test، bug را پیدا کرد. مقدار `larger.width` برابر `8` و مقدار `smaller.width` برابر `5` است. در `can_hold`، مقایسهٔ عرض‌ها حالا `false` می‌شود چون ۸ کوچک‌تر از ۵ نیست.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-equality-with-the-assert_eq-and-assert_ne-macros"></a>

### بررسی برابری با `assert_eq!` و `assert_ne!` { #testing-equality-with-assert_eq-and-assert_ne }

یکی از بررسی‌های معمول این است که ببینیم خروجی کد با مقدار موردانتظار برابر است. می‌توانیم expression ی با operator به نام `==` به `assert!` بدهیم. چون چنین test ی خیلی رایج است، standard library دو macro آسان‌تر، `assert_eq!` و `assert_ne!`، دارد که به‌ترتیب برابری و نابرابری دو argument را بررسی می‌کنند. اگر assertion شکست بخورد، هر دو مقدار را چاپ می‌کنند تا دلیلش روشن باشد. در آن موقعیت `assert!` فقط می‌گوید نتیجهٔ `==`، مقدار `false` بوده و مقدارهای مقایسه‌شده را نشان نمی‌دهد.

در نمونهٔ ۱۱-۷ یک function به نام `add_two` می‌نویسیم که `2` به parameter خود اضافه می‌کند. بعد با `assert_eq!` آن را آزمایش می‌کنیم.

<Listing number="11-7" file-name="src/lib.rs" caption="آزمودن `add_two` با macro به نام `assert_eq!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-07/src/lib.rs}}
```

</Listing>

ببینیم test موفق می‌شود یا نه.

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-07/output.txt}}
```

یک variable به نام `result` می‌سازیم تا مقدار برگشتی `add_two(2)` را نگه دارد. بعد `result` و `4` را به `assert_eq!` می‌دهیم. خروجی `test tests::it_adds_two ... ok` است. `ok` یعنی test موفق شده است.

یک bug به کد اضافه کنیم تا شکست `assert_eq!` را ببینیم. پیاده‌سازی `add_two` را طوری تغییر دهید که به‌جای ۲، مقدار `3` را اضافه کند:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/src/lib.rs:here}}
```

دوباره test ها را اجرا کنید:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/output.txt}}
```

test، bug را پیدا کرد. `tests::it_adds_two` شکست خورد و پیام هم assertion ناموفق `left == right` و هم دو مقدار `left` و `right` را نشان می‌دهد. این پیام به پیدا کردن مشکل کمک می‌کند: `left` که حاصل `add_two(2)` است `5` بود، ولی `right` برابر `4` بود. وقتی تعداد test ها زیاد است، این جزئیات اهمیت بیشتری دارد.

در بعضی زبان‌ها و test framework ها، parameter های بررسی برابری `expected` و `actual` هستند و ترتیبشان مهم است. در Rust به آن‌ها `left` و `right` می‌گویند و مهم نیست مقدار موردانتظار را اول می‌نویسید یا مقدار تولیدشده را. با `assert_eq!(4, result)` هم همان پیام `` assertion `left == right` failed `` را می‌گیریم.

`assert_ne!` وقتی دو مقدار نابرابر باشند موفق می‌شود و وقتی برابر باشند شکست می‌خورد. این برای موقعیتی مفید است که دقیقاً نمی‌دانیم مقدار چه می‌شود، ولی می‌دانیم چه نباید بشود. مثلاً اگر function حتماً ورودی را تغییر دهد، اما شیوهٔ تغییر به روز اجرای test بستگی داشته باشد، بهتر است فقط بررسی کنیم خروجی با ورودی یکی نیست.

`assert_eq!` و `assert_ne!` به‌ترتیب از operator های `==` و `!=` استفاده می‌کنند. در صورت شکست assertion، argument ها را با debug formatting چاپ می‌کنند. بنابراین مقدارهای مقایسه‌شده باید trait های `PartialEq` و `Debug` را پیاده کنند. همهٔ primitive type ها و بیشتر type های standard library این trait ها را دارند. برای struct یا enum خودتان، با `PartialEq` می‌شود برابری را بررسی کرد و با `Debug` هنگام شکست مقدارها را چاپ کرد. هر دو derivable هستند. همان‌طور که در نمونهٔ ۵-۱۲ فصل ۵ دیدیم، معمولاً افزودن `#[derive(PartialEq, Debug)]` به تعریف struct یا enum کافی است. در پیوست C، [«trait های قابل derive»][derivable-traits]<!-- ignore --> جزئیات بیشتری هست.

### پیام اختصاصی برای شکست test { #adding-custom-failure-messages }

می‌توانید یک پیام دلخواه را به‌عنوان argument اختیاری به `assert!`، `assert_eq!` یا `assert_ne!` بدهید تا همراه پیام شکست چاپ شود. argument های بعد از بخش اجباری به `format!` فرستاده می‌شوند. در بخش [«چسباندن string با `+` یا `format!`»][concatenating]<!-- ignore --> از فصل ۸ آن را دیدیم. می‌توانید format string با جای خالی `{}` و مقدارهای لازم بدهید. پیام اختصاصی روشن می‌کند assertion چه هدفی دارد. اگر test شکست بخورد، بهتر می‌فهمید کد چه مشکلی دارد.

فرض کنید function به آدم‌ها با نامشان سلام می‌کند. می‌خواهیم بررسی کنیم نامی که به function می‌دهیم در خروجی دیده شود:

<span class="filename">نام فایل: src/lib.rs</span>
```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-05-greeter/src/lib.rs}}
```

هنوز شکل نهایی برنامه معلوم نیست و احتمالاً `Hello` ابتدای پیام عوض می‌شود. نمی‌خواهیم با عوض شدن نیازمندی‌ها test را تغییر دهیم. پس به‌جای مقایسهٔ کامل خروجی `greeting`، بررسی می‌کنیم خروجی متن parameter ورودی را داشته باشد.

حالا `greeting` را طوری خراب می‌کنیم که `name` را نیاورد، تا شکل پیش‌فرض شکست test را ببینیم:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/src/lib.rs:here}}
```

اجرای test این نتیجه را می‌دهد:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/output.txt}}
```

نتیجه فقط می‌گوید assertion در کدام خط شکست خورده است. پیام مفیدتر مقدار واقعی `greeting` را هم چاپ می‌کند. بیایید پیام اختصاصی با format string و یک جای خالی برای مقدار برگشتی از `greeting` اضافه کنیم:

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/src/lib.rs:here}}
```

حالا اجرای test پیام خطای روشن‌تری دارد:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/output.txt}}
```

در خروجی می‌بینیم واقعاً چه مقداری گرفتیم. همین کمک می‌کند بفهمیم چه اتفاقی افتاده و چه فرقی با انتظار ما داشته است.

### بررسی panic با `should_panic` { #checking-for-panics-with-should_panic }

علاوه بر مقدار برگشتی، باید ببینیم کد در حالت خطا هم طبق انتظار رفتار می‌کند. مثلاً `Guess` را در نمونهٔ ۹-۱۳ فصل ۹ ساخته بودیم. کدهایی که از آن استفاده می‌کنند به این تضمین تکیه دارند که مقدار `Guess` بین ۱ و ۱۰۰ است. می‌توانیم test بنویسیم تا مطمئن شویم ساخت `Guess` با عدد بیرون از بازه، باعث panic می‌شود.

برای این کار attribute به نام `should_panic` را به function مربوط به test اضافه می‌کنیم. اگر کد داخل function، panic کند test موفق است و اگر panic نکند شکست می‌خورد.

نمونهٔ ۱۱-۸ بررسی می‌کند `Guess::new` درست وقتی انتظار داریم، به خطا برسد.

<Listing number="11-8" file-name="src/lib.rs" caption="بررسی اینکه یک وضعیت باعث `panic!` می‌شود">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-08/src/lib.rs}}
```

</Listing>

`#[should_panic]` را بعد از `#[test]` و پیش از function موردنظر می‌گذاریم. نتیجهٔ test موفق را ببینیم:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-08/output.txt}}
```

خوب است. حالا شرطی را که باعث می‌شد `new` برای مقدار بزرگ‌تر از ۱۰۰ panic کند، حذف می‌کنیم تا یک bug بسازیم:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/src/lib.rs:here}}
```

این بار test نمونهٔ ۱۱-۸ شکست می‌خورد:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/output.txt}}
```

پیام خیلی مفید نیست، ولی در تعریف test نشانهٔ `#[should_panic]` را می‌بینیم. این شکست یعنی بدنهٔ test، panic نکرده است.

`should_panic` ممکن است دقیق نباشد. حتی اگر test به دلیلی غیر از دلیل موردنظر panic کند، باز هم موفق می‌شود. برای دقیق‌تر شدن می‌توانیم parameter اختیاری `expected` را به `should_panic` بدهیم. test harness بررسی می‌کند پیام شکست متن موردنظر را داشته باشد. مثلاً در نسخهٔ تغییرکردهٔ `Guess` در نمونهٔ ۱۱-۹، `new` بسته به کوچک یا بزرگ بودن مقدار، با پیام متفاوتی panic می‌کند.

<Listing number="11-9" file-name="src/lib.rs" caption="بررسی `panic!` با پیامی که بخش مشخصی از متن را دارد">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-09/src/lib.rs:here}}
```

</Listing>

این test موفق می‌شود چون مقدار `expected` در `should_panic` بخشی از پیام panic در `Guess::new` است. می‌توانستیم همهٔ پیام را بنویسیم که اینجا `Guess value must be less than or equal to 100, got 200` است. انتخاب متن به این بستگی دارد که چه بخشی از پیام یکتا یا متغیر است و چه دقتی می‌خواهیم. اینجا بخشی از پیام کافی است تا مطمئن شویم کد وارد حالت `else if value > 100` می‌شود.

برای دیدن شکست test با `should_panic` و متن `expected`، جای بدنهٔ `if value < 1` و `else if value > 100` را عوض می‌کنیم تا دوباره کد را خراب کنیم:

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/src/lib.rs:here}}
```

این بار test از نوع `should_panic` ناموفق است:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/output.txt}}
```

پیام می‌گوید همان‌طور که انتظار داشتیم panic رخ داده، اما متن آن شامل `less than or equal to 100` نیست. پیام واقعی `Guess value must be greater than or equal to 1, got 200` بود. حالا سرنخی برای پیدا کردن bug داریم.

### استفاده از `Result<T, E>` در test { #using-resultt-e-in-tests }

test هایی که تا اینجا دیدیم هنگام شکست panic می‌کنند. می‌توانیم test با `Result<T, E>` هم بنویسیم. این همان test نمونهٔ ۱۱-۱ است که نسخهٔ تازه‌اش در صورت شکست، به‌جای panic، یک `Err` برمی‌گرداند:

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-10-result-in-tests/src/lib.rs:here}}
```

حالا return type مربوط به `it_works` برابر `Result<(), String>` است. در بدنه به‌جای فراخوانی `assert_eq!`، برای موفقیت `Ok(())` و برای شکست `Err` حاوی یک `String` می‌دهیم.

وقتی test مقدار `Result<T, E>` برمی‌گرداند، می‌توانیم در بدنه‌اش از operator به شکل علامت سؤال استفاده کنیم. این برای test ی مفید است که باید با برگشت `Err` از هر عملیات داخلی شکست بخورد.

نمی‌شود `#[should_panic]` را روی test ی گذاشت که `Result<T, E>` دارد. برای اطمینان از برگشت `Err` از یک عملیات، از operator به شکل علامت سؤال روی `Result<T, E>` استفاده نکنید. `assert!(value.is_err())` را به کار ببرید.

حالا که چند راه نوشتن test را دیدید، ببینیم در زمان اجرا چه می‌گذرد و `cargo test` چه گزینه‌هایی دارد.

{{#quiz ../quizzes/ch11-01-writing-tests.toml}}

[concatenating]: ch08-02-strings.html#concatenating-with--or-format
[bench]: https://doc.rust-lang.org/unstable-book/library-features/test.html
[ignoring]: ch11-02-running-tests.html#ignoring-tests-unless-specifically-requested
[subset]: ch11-02-running-tests.html#running-a-subset-of-tests-by-name
[controlling-how-tests-are-run]: ch11-02-running-tests.html#controlling-how-tests-are-run
[derivable-traits]: appendix-03-derivable-traits.html
[doc-comments]: ch14-02-publishing-to-crates-io.html#documentation-comments-as-tests
[paths-for-referring-to-an-item-in-the-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
