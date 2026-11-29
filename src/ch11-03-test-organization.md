## سازمان‌دهی test ها { #test-organization }

همان‌طور که اول فصل گفتیم، testing موضوع گسترده‌ای است و همه از نام‌ها و شیوهٔ سازمان‌دهی یکسانی استفاده نمی‌کنند. جامعهٔ Rust معمولاً test ها را به دو دسته تقسیم می‌کند: unit test و integration test. یک _unit test_ کوچک و متمرکز است، هر بار یک module را جداگانه بررسی می‌کند و می‌تواند interface های private را هم امتحان کند. یک _integration test_ کاملاً بیرون از library قرار دارد. مثل هر کد بیرونی دیگری فقط از interface عمومی استفاده می‌کند و ممکن است در یک test چند module را درگیر کند.

هر دو نوع test لازم‌اند تا مطمئن شوید بخش‌های library هم جداگانه و هم در کنار هم طبق انتظار کار می‌کنند.

### Unit test ها { #unit-tests }

هدف unit test این است که هر بخش کد را جدا از بقیه بررسی کنیم تا زود بفهمیم کجای کد طبق انتظار رفتار می‌کند و کجا اشکال دارد. unit test را در directory به نام _src_، در همان فایلی می‌گذارید که کد مورد آزمایش در آن است. طبق قرارداد، در هر فایل یک module به نام `tests` می‌سازیم، function های test را در آن می‌گذاریم و module را با `cfg(test)` علامت می‌زنیم.

#### module به نام `tests` و `#[cfg(test)]` { #the-tests-module-and-cfgtest }

attribute به نام `#[cfg(test)]` روی module مربوط به `tests` به Rust می‌گوید کد test را فقط هنگام اجرای `cargo test`، compile و اجرا کند. در اجرای `cargo build` این کد وارد build نمی‌شود. وقتی فقط library را می‌سازید، هم compile سریع‌تر است و هم خروجی فضای کمتری می‌گیرد. integration test ها در directory دیگری قرار دارند و به این attribute نیاز ندارند. unit test ها کنار کد اصلی هستند، پس با `#[cfg(test)]` مشخص می‌کنیم که در خروجی build عادی قرار نگیرند.

به یاد بیاورید که در بخش اول فصل وقتی پروژهٔ `adder` را ساختیم، Cargo این کد را برایمان ایجاد کرد:

<span class="filename">نام فایل: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

در module تولیدشدهٔ `tests`، نام `cfg` کوتاه‌شدهٔ _configuration_ است. این attribute می‌گوید item بعدی فقط در یک configuration مشخص وارد build شود. اینجا گزینهٔ `test` را داریم که Rust برای compile و اجرای test ها فراهم می‌کند. به این ترتیب Cargo فقط وقتی `cargo test` را اجرا می‌کنیم، کد test را compile می‌کند. این قاعده هم function های علامت‌خورده با `#[test]` را شامل می‌شود، هم هر helper function دیگری را که داخل module گذاشته‌ایم.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-private-functions"></a>

#### test کردن function های private { #private-function-tests }

دربارهٔ اینکه function های private را باید مستقیم test کرد یا نه اختلاف نظر وجود دارد. در بعضی زبان‌ها این کار دشوار یا ناممکن است. هر روشی که برای testing ترجیح می‌دهید، قواعد privacy در Rust اجازه می‌دهد function های private را هم test کنید. در نمونهٔ ۱۱-۱۲، function خصوصی `internal_adder` را در نظر بگیرید.

<Listing number="11-12" file-name="src/lib.rs" caption="test کردن یک function از نوع private">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-12/src/lib.rs}}
```

</Listing>

دقت کنید `internal_adder` با `pub` علامت نخورده است. test ها هم کد Rust هستند و `tests` هم مثل هر module دیگری است. همان‌طور که در [«path برای اشاره به یک item در درخت module»][paths]<!-- ignore --> دیدیم، item های یک module فرزند می‌توانند از item های module های بالاتر استفاده کنند. اینجا با `use super::*` همهٔ item های module والد را وارد scope مربوط به `tests` می‌کنیم و بعد test می‌تواند `internal_adder` را فراخوانی کند. اگر ترجیح می‌دهید function های private را مستقیم test نکنید، Rust شما را به این کار ملزم نمی‌کند.

### Integration test ها { #integration-tests }

در Rust، integration test کاملاً بیرون از library است و مثل هر کد دیگری از library استفاده می‌کند. پس می‌تواند فقط function هایی را فراخوانی کند که بخشی از API عمومی library هستند. هدف این است که ببینیم چند بخش library در کنار هم درست کار می‌کنند یا نه. ممکن است قطعه‌های کد جداگانه درست باشند، اما ترکیبشان مشکل پیدا کند. به همین دلیل بررسی رفتار کد یکپارچه هم مهم است. برای ساخت integration test اول یک directory به نام _tests_ لازم داریم.

#### directory به نام _tests_ { #the-_tests_-directory }

در سطح اول پروژه و کنار _src_، یک directory به نام _tests_ می‌سازیم. Cargo فایل‌های integration test را در اینجا پیدا می‌کند. می‌توانیم هر تعداد فایل test بسازیم و Cargo هر فایل را به صورت یک crate جداگانه compile می‌کند.

بیایید یک integration test بسازیم. کد نمونهٔ ۱۱-۱۲ را در _src/lib.rs_ نگه دارید، directory به نام _tests_ را بسازید و در آن فایل _tests/integration_test.rs_ را ایجاد کنید. ساختار directory باید این‌طور باشد:

```text
adder
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

کد نمونهٔ ۱۱-۱۳ را در فایل _tests/integration_test.rs_ وارد کنید.

<Listing number="11-13" file-name="tests/integration_test.rs" caption="یک integration test برای function داخل crate به نام `adder`">

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-13/tests/integration_test.rs}}
```

</Listing>

هر فایل در _tests_ یک crate جداست. بنابراین باید library خودمان را وارد scope هر crate آزمایشی کنیم. برای همین بالای کد `use adder::add_two;` را اضافه می‌کنیم. در unit test به این کار نیاز نداشتیم.

در _tests/integration_test.rs_ نیازی به `#[cfg(test)]` نیست. Cargo برای directory به نام _tests_ رفتار خاصی دارد و فایل‌های آن را فقط وقتی `cargo test` را اجرا می‌کنیم، compile می‌کند. حالا `cargo test` را اجرا کنید:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-13/output.txt}}
```

خروجی سه بخش دارد: unit test ها، integration test و doc test ها. اگر test یکی از بخش‌ها شکست بخورد، بخش‌های بعدی اجرا نمی‌شوند. مثلاً اگر یک unit test شکست بخورد، خروجی integration test و doc test را نمی‌بینید. آن‌ها فقط وقتی اجرا می‌شوند که همهٔ unit test ها موفق باشند.

بخش اول، یعنی unit test ها، همان ساختاری را دارد که تا اینجا دیده‌ایم. برای هر unit test یک خط می‌بینیم، از جمله `internal` که در نمونهٔ ۱۱-۱۲ اضافه کردیم، و بعد یک خط جمع‌بندی برای unit test ها.

بخش integration test با خط `Running tests/integration_test.rs` شروع می‌شود. بعد برای هر function آزمایشی آن یک خط داریم و درست پیش از شروع بخش `Doc-tests adder`، نتیجهٔ کلی همان integration test را می‌بینیم.

هر فایل integration test بخش خودش را در خروجی دارد. اگر فایل‌های بیشتری به _tests_ اضافه کنیم، بخش‌های بیشتری هم در خروجی خواهیم داشت.

هنوز می‌شود یک function مشخص از integration test را با دادن نام آن به `cargo test` اجرا کرد. برای اجرای همهٔ test های یک فایل، argument به نام `--test` را به `cargo test` بدهید و نام فایل را بعد از آن بنویسید:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-05-single-integration/output.txt}}
```

این دستور فقط test های فایل _tests/integration_test.rs_ را اجرا می‌کند.

#### submodule ها در integration test { #submodules-in-integration-tests }

وقتی integration test های بیشتری اضافه می‌کنید، شاید بخواهید چند فایل در _tests_ بسازید و test ها را بر اساس قابلیتی که بررسی می‌کنند گروه‌بندی کنید. هر فایل داخل _tests_ یک crate جداگانه است. scope های جدا باعث می‌شوند شیوهٔ استفادهٔ واقعی کاربران از crate را بهتر شبیه‌سازی کنیم. همین رفتار یعنی فایل‌های _tests_ مثل فایل‌های _src_ عمل نمی‌کنند، برخلاف سازوکاری که برای تفکیک module ها و فایل‌ها در فصل ۷ یاد گرفتید.

این تفاوت وقتی بیشتر به چشم می‌آید که چند helper function مشترک برای چند فایل integration test دارید و می‌خواهید مثل بخش [«جدا کردن module ها در فایل‌های مختلف»][separating-modules-into-files]<!-- ignore --> فصل ۷، آن‌ها را در یک module مشترک بگذارید. مثلاً می‌توانیم _tests/common.rs_ را بسازیم و function به نام `setup` را در آن بگذاریم. بعد کدی را که چند function آزمایشی در چند فایل به آن نیاز دارند، داخل `setup` می‌نویسیم:

<span class="filename">نام فایل: tests/common.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/tests/common.rs}}
```

وقتی test ها را دوباره اجرا کنیم، برای _common.rs_ یک بخش جدید در خروجی می‌بینیم. با اینکه این فایل function آزمایشی ندارد و از هیچ‌جا `setup` را فراخوانی نکرده‌ایم:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/output.txt}}
```

قرار نبود `common` با پیام `running 0 tests` در نتایج ظاهر شود. فقط می‌خواستیم مقداری کد را بین فایل‌های integration test به اشتراک بگذاریم. برای اینکه `common` در خروجی test نیاید، به‌جای _tests/common.rs_، فایل _tests/common/mod.rs_ را می‌سازیم. حالا ساختار پروژه این‌طور است:

```text
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    ├── common
    │   └── mod.rs
    └── integration_test.rs
```

این همان قرارداد قدیمی نام‌گذاری است که Rust هنوز آن را می‌شناسد و در [«file path های جایگزین»][alt-paths]<!-- ignore --> فصل ۷ دیدیم. با این نام، Rust با module به نام `common` مثل یک فایل integration test رفتار نمی‌کند. وقتی کد `setup` را به _tests/common/mod.rs_ منتقل و _tests/common.rs_ را حذف کنیم، آن بخش دیگر در نتایج ظاهر نمی‌شود. فایل‌های داخل زیرشاخه‌های _tests_ به صورت crate جدا compile نمی‌شوند و بخش جداگانه‌ای در خروجی test ندارند.

بعد از ساخت _tests/common/mod.rs_، در هر فایل integration test می‌توانیم از آن به‌عنوان module استفاده کنیم. اینجا فراخوانی `setup` را از test به نام `it_adds_two` در _tests/integration_test.rs_ می‌بینید:

<span class="filename">نام فایل: tests/integration_test.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-13-fix-shared-test-code-problem/tests/integration_test.rs}}
```

تعریف `mod common;` همان الگوی تعریف module است که در Listing 7-21 نشان دادیم. بعد می‌توانیم داخل function آزمایشی، `common::setup()` را فراخوانی کنیم.

#### integration test برای binary crate ها { #integration-tests-for-binary-crates }

اگر پروژه یک binary crate باشد که فقط _src/main.rs_ دارد و _src/lib.rs_ ندارد، نمی‌توانیم در _tests_ یک integration test بسازیم و از طریق `use`، function های تعریف‌شده در _src/main.rs_ را وارد scope آن کنیم. فقط library crate ها function هایی در اختیار crate های دیگر می‌گذارند. binary crate برای اجرا شدن ساخته می‌شود.

به همین دلیل در بسیاری از پروژه‌های Rust که binary دارند، _src/main.rs_ ساده است و logic اصلی را از _src/lib.rs_ فراخوانی می‌کند. در این ساختار، integration test می‌تواند با `use` به قابلیت‌های اصلی library crate دسترسی داشته باشد و آن‌ها را test کند. اگر آن قابلیت‌ها درست کار کنند، چند خط سادهٔ باقی‌مانده در _src/main.rs_ هم کار می‌کند و نیازی به test مستقیم آن بخش کوچک نیست.

## جمع‌بندی { #summary }

امکانات testing در Rust به شما اجازه می‌دهد رفتار مورد انتظار کد را مشخص کنید و مطمئن شوید بعد از تغییرات هم همان رفتار حفظ می‌شود. unit test بخش‌های مختلف library را جداگانه بررسی می‌کند و می‌تواند جزئیات private پیاده‌سازی را هم test کند. integration test بررسی می‌کند که بخش‌ها کنار هم درست کار می‌کنند و از API عمومی library، درست مثل کد بیرونی، استفاده می‌کند. type system و قواعد ownership در Rust از بعضی bug ها جلوگیری می‌کنند، اما test ها همچنان برای کم کردن logic bug هایی که رفتار برنامه را از انتظار ما دور می‌کنند مهم‌اند.

حالا آموخته‌های این فصل و فصل‌های قبلی را کنار هم می‌گذاریم و یک پروژه انجام می‌دهیم.

{{#quiz ../quizzes/ch11-03-test-organization.toml}}

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[separating-modules-into-files]: ch07-05-separating-modules-into-different-files.html
[alt-paths]: ch07-05-separating-modules-into-different-files.html#alternate-file-paths
