## وارد کردن path به scope با `use` { #bringing-paths-into-scope-with-the-use-keyword }

نوشتن path کامل برای هر فراخوانی ممکن است تکراری و دست‌وپاگیر باشد. در Listing 7-7، چه absolute path را انتخاب کنیم و چه relative path را، هر بار که می‌خواهیم `add_to_waitlist` را فراخوانی کنیم، باید `front_of_house` و `hosting` را هم بنویسیم. با `use` می‌توانیم یک بار برای path راه کوتاه بسازیم و در بقیهٔ همان scope از نام کوتاه‌تر استفاده کنیم.

در Listing 7-11، module به نام `crate::front_of_house::hosting` را به scope مربوط به `eat_at_restaurant` می‌آوریم. حالا برای فراخوانی `add_to_waitlist` در آن function، کافی است `hosting::add_to_waitlist` را بنویسیم.

<Listing number="7-11" file-name="src/lib.rs" caption="وارد کردن یک module به scope با `use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-11/src/lib.rs}}
```

</Listing>

نوشتن `use` و یک path در scope، شبیه ساختن symbolic link در filesystem است. وقتی `use crate::front_of_house::hosting` را در crate root می‌نویسیم، `hosting` در آن scope نام معتبری می‌شود، انگار خود module در crate root تعریف شده است. pathهایی که با `use` وارد scope می‌شوند هم مثل pathهای دیگر تابع قواعد privacy هستند.

`use` فقط در همان scopeی که نوشته شده راه کوتاه می‌سازد. در Listing 7-12، `eat_at_restaurant` را به module فرزند تازه‌ای به نام `customer` می‌بریم. این module با statement مربوط به `use` در scope یکسانی نیست، پس بدنهٔ function compile نمی‌شود.

<Listing number="7-12" file-name="src/lib.rs" caption="`use` فقط در همان scopeی که نوشته شده اثر دارد.">

```rust,noplayground,test_harness,does_not_compile,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-12/src/lib.rs}}
```

</Listing>

خطای compiler نشان می‌دهد نام کوتاه داخل module به نام `customer` دیگر در دسترس نیست:

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-12/output.txt}}
```

یک warning هم می‌بینید که می‌گوید در scope فعلی از `use` استفاده نمی‌شود. برای حل مشکل، `use` را هم به داخل `customer` ببرید، یا از داخل این module با `super::hosting` به نام کوتاه در module والد اشاره کنید.

### شکل رایج نوشتن path در `use` { #creating-idiomatic-use-paths }

شاید در Listing 7-11 به این فکر کرده باشید که چرا اول `use crate::front_of_house::hosting` را نوشتیم و بعد در `eat_at_restaurant` از `hosting::add_to_waitlist` استفاده کردیم. می‌شد pathی را که برای `use` می‌نویسیم تا خودِ `add_to_waitlist` ادامه بدهیم. Listing 7-13 همین راه را نشان می‌دهد.

<Listing number="7-13" file-name="src/lib.rs" caption="وارد کردن مستقیم `add_to_waitlist` به scope با `use`، برخلاف روش رایج در Rust">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-13/src/lib.rs}}
```

</Listing>

Listing 7-11 و Listing 7-13 یک کار انجام می‌دهند، اما Listing 7-11 شکل رایج وارد کردن function با `use` را نشان می‌دهد. وقتی module والد را وارد scope می‌کنیم، هنگام فراخوانی نام آن module را هم می‌نویسیم. این کار روشن می‌کند که function در همین scope تعریف نشده و در عین حال لازم نیست path کامل تکرار شود. در Listing 7-13 معلوم نیست `add_to_waitlist` کجا تعریف شده است.

برای وارد کردن struct، enum و itemهای دیگر با `use`، معمولاً path کامل را می‌نویسیم. Listing 7-14 شکل رایج وارد کردن struct به نام `HashMap` از standard library به scope یک binary crate را نشان می‌دهد.

<Listing number="7-14" file-name="src/main.rs" caption="وارد کردن `HashMap` به scope به روش رایج در Rust">

```rust
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-14/src/main.rs}}
```

</Listing>

دلیل فنی خاصی پشت این روش نیست. این قراردادی است که بین برنامه‌نویس‌های Rust جا افتاده و به خواندن و نوشتن کد به این شکل عادت کرده‌اند.

وقتی می‌خواهیم دو item هم‌نام را با `use` به یک scope بیاوریم، این روش استثنا دارد. Rust اجازه نمی‌دهد هر دو را با یک نام وارد کنیم. Listing 7-15 نشان می‌دهد چطور دو type به نام `Result` را که module والد متفاوتی دارند وارد کنیم و از هم تشخیص بدهیم.

<Listing number="7-15" file-name="src/lib.rs" caption="برای وارد کردن دو type هم‌نام به یک scope، می‌توانیم نام moduleهای والد را به کار ببریم.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-15/src/lib.rs:here}}
```

</Listing>

همان‌طور که می‌بینید، نام moduleهای والد دو type به نام `Result` را از هم متمایز می‌کند. اگر به‌جای آن `use std::fmt::Result` و `use std::io::Result` را کنار هم می‌نوشتیم، با دو type هم‌نام در یک scope روبه‌رو می‌شدیم. آن‌وقت Rust نمی‌توانست بفهمد منظورمان از `Result` کدام است.

### انتخاب نام تازه با `as` { #providing-new-names-with-the-as-keyword }

برای وارد کردن دو type هم‌نام با `use` راه دیگری هم هست. بعد از path، `as` و یک نام محلی تازه برای type می‌نویسیم. به این نام _alias_ می‌گوییم. Listing 7-16 همان کد Listing 7-15 را به شکلی دیگر می‌نویسد و با `as` نام یکی از دو type به نام `Result` را عوض می‌کند.

<Listing number="7-16" file-name="src/lib.rs" caption="تغییر نام یک type هنگام وارد کردن آن به scope با `as`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-16/src/lib.rs:here}}
```

</Listing>

در دومین `use`، برای type به نام `std::io::Result` نام تازهٔ `IoResult` را انتخاب کردیم. این نام با `Result` که از `std::fmt` وارد scope کرده‌ایم، تداخل ندارد. استفاده از هر دو شکل Listing 7-15 و Listing 7-16 در Rust رایج است. هرکدام برای کدتان خواناتر است، همان را انتخاب کنید.

### در دسترس گذاشتن دوبارهٔ نام‌ها با `pub use` { #re-exporting-names-with-pub-use }

وقتی نامی را با `use` وارد scope می‌کنیم، آن نام به‌طور پیش‌فرض برای کد بیرون از همان scope در دسترس نیست. اگر می‌خواهید کد بیرونی بتواند طوری به آن نام اشاره کند که انگار همان‌جا تعریف شده، `pub` و `use` را با هم بنویسید. به این روش _re-export_ می‌گوییم، چون item را وارد scope می‌کنیم و هم‌زمان آن را برای import کردن در scopeهای دیگر در دسترس می‌گذاریم.

Listing 7-17 همان کد Listing 7-11 است، با این تفاوت که `use` در module ریشه به `pub use` تبدیل شده است.

<Listing number="7-17" file-name="src/lib.rs" caption="در دسترس گذاشتن نام یک item برای کد در scope دیگر با `pub use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-17/src/lib.rs}}
```

</Listing>

پیش از این تغییر، کد بیرونی باید `add_to_waitlist` را با path کامل `restaurant::front_of_house::hosting::add_to_waitlist()` فراخوانی می‌کرد. برای این کار `front_of_house` هم باید public می‌شد. حالا `pub use`، module به نام `hosting` را از module ریشه دوباره در دسترس گذاشته است، پس کد بیرونی می‌تواند از `restaurant::hosting::add_to_waitlist()` استفاده کند.

_Re-export_ وقتی مفید است که ساختار داخلی کد با تصوری که کاربران آن از مسئله دارند فرق کند. در مثال رستوران، کارکنان بین front of house و back of house فرق می‌گذارند، ولی مشتری‌ها معمولاً این‌طوری به بخش‌های رستوران نگاه نمی‌کنند. با `pub use` می‌توانیم کد را با یک ساختار بنویسیم و ساختاری دیگر به کاربران library نشان دهیم. این کار کمک می‌کند library برای برنامه‌نویس‌هایی که آن را توسعه می‌دهند و کسانی که از آن استفاده می‌کنند مرتب بماند. در [«طراحی یک public API ساده برای استفاده»][ch14-pub-use]<!-- ignore --> در فصل ۱۴، نمونهٔ دیگری از `pub use` و اثرش بر مستندات crate می‌بینیم.

### استفاده از packageهای خارجی { #using-external-packages }

در فصل ۲ برای تولید عدد تصادفی در بازی حدس عدد از package خارجی `rand` استفاده کردیم. برای استفاده از آن، این خط را به _Cargo.toml_ اضافه کردیم:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:
* ch02-00-guessing-game-tutorial.md
* ch14-03-cargo-workspaces.md
-->

<Listing file-name="Cargo.toml">

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:9:}}
```

</Listing>

وقتی `rand` را به‌عنوان dependency در _Cargo.toml_ معرفی می‌کنیم، Cargo آن package و dependencyهای آن را از [crates.io](https://crates.io/) دانلود می‌کند و `rand` را در اختیار پروژه می‌گذارد.

بعد برای دسترسی به تعریف‌های `rand` یک خط `use` نوشتیم که با نام crate، یعنی `rand`، شروع می‌شد. در ادامه itemهایی را مشخص کردیم که می‌خواستیم وارد scope کنیم. در [«تولید عدد تصادفی»][rand]<!-- ignore --> در فصل ۲، trait به نام `Rng` را وارد scope کردیم و `rand::thread_rng` را فراخواندیم:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:ch07-04}}
```

اعضای جامعهٔ Rust packageهای زیادی را در [crates.io](https://crates.io/) منتشر کرده‌اند. برای استفاده از هر کدام همین مراحل را دنبال می‌کنید. اول package را در _Cargo.toml_ معرفی می‌کنید و بعد itemهای crateهایش را با `use` وارد scope می‌کنید.

کتابخانهٔ استاندارد `std` هم crateی خارج از package ماست. چون همراه Rust عرضه می‌شود، لازم نیست برای استفاده از آن _Cargo.toml_ را تغییر بدهیم. ولی برای وارد کردن itemهای آن به scope، باید با `use` به آن‌ها ارجاع بدهیم. مثلاً برای `HashMap` این خط را می‌نویسیم:

```rust
use std::collections::HashMap;
```

این absolute path با `std`، یعنی نام crate مربوط به standard library، شروع می‌شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-nested-paths-to-clean-up-large-use-lists"></a>

### کوتاه کردن فهرست `use` با pathهای تودرتو { #using-nested-paths-to-clean-up-use-lists }

اگر چند item از یک crate یا module به کار ببریم، نوشتن هر کدام در خطی جدا جا می‌گیرد. مثلاً در Listing 2-4، در بازی حدس عدد با این دو statement مربوط به `use`، itemهایی از `std` را وارد scope کردیم:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-01-use-std-unnested/src/main.rs:here}}
```

</Listing>

با path تودرتو می‌توانیم همان itemها را در یک خط وارد scope کنیم. اول بخش مشترک path را می‌نویسیم، بعد دو دونقطه و سپس قسمت‌های متفاوت را به شکل فهرست در آکولاد می‌گذاریم. Listing 7-18 این شکل را نشان می‌دهد.

<Listing number="7-18" file-name="src/main.rs" caption="وارد کردن چند item که ابتدای path یکسانی دارند با path تودرتو">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-18/src/main.rs:here}}
```

</Listing>

در برنامه‌های بزرگ‌تر، برای وارد کردن itemهای یک crate یا module می‌توانیم از pathهای تودرتو استفاده کنیم و تعداد statementهای جداگانهٔ `use` را خیلی کم کنیم.

path تودرتو را می‌توان در هر سطحی به کار برد. این کار وقتی به درد می‌خورد که دو `use` بخشی از path را با هم شریک باشند. مثلاً Listing 7-19 دو `use` دارد. یکی `std::io` را وارد scope می‌کند و دیگری `std::io::Write` را.

<Listing number="7-19" file-name="src/lib.rs" caption="دو `use` که path اول، ابتدای path دوم است">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-19/src/lib.rs}}
```

</Listing>

قسمت مشترک، `std::io` است که خودش تمام path اول را تشکیل می‌دهد. برای یکی کردن این دو خط، می‌توانیم مثل Listing 7-20 در path تودرتو از `self` استفاده کنیم.

<Listing number="7-20" file-name="src/lib.rs" caption="ترکیب pathهای Listing 7-19 در یک `use`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-20/src/lib.rs}}
```

</Listing>

این خط هم `std::io` و هم `std::io::Write` را وارد scope می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-glob-operator"></a>

### وارد کردن itemها با glob operator { #importing-items-with-the-glob-operator }

اگر می‌خواهیم _همهٔ_ itemهای public در یک path را وارد scope کنیم، بعد از path از glob operator به شکل `*` استفاده می‌کنیم:

```rust
use std::collections::*;
```

این `use` همهٔ itemهای public تعریف‌شده در `std::collections` را به scope فعلی می‌آورد. در استفاده از glob دقت کنید. وقتی نام‌های زیادی یک‌جا وارد می‌شوند، تشخیص اینکه چه نامی در scope است و کجا تعریف شده سخت‌تر می‌شود. اگر dependency تعریف‌هایش را تغییر بدهد، چیزهایی هم که import می‌کنید عوض می‌شوند. مثلاً اگر dependency نام تازه‌ای اضافه کند که از قبل در همان scope تعریف کرده‌اید، بعد از به‌روزرسانی ممکن است از compiler خطا بگیرید.

در نوشتن test معمولاً با glob همهٔ چیزهایی را که می‌خواهیم آزمایش کنیم به module به نام `tests` می‌آوریم. در بخش [«نوشتن test»][writing-tests]<!-- ignore --> در فصل ۱۱ به این موضوع می‌پردازیم. گاهی در الگوی prelude هم از glob استفاده می‌شود. برای اطلاعات بیشتر دربارهٔ این الگو، [مستندات standard library](https://doc.rust-lang.org/std/prelude/index.html#other-preludes)<!-- ignore --> را ببینید.

{{#quiz ../quizzes/ch07-04-use.toml}}

[ch14-pub-use]: ch14-02-publishing-to-crates-io.html#exporting-a-convenient-public-api-with-pub-use
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
[writing-tests]: ch11-01-writing-tests.html#how-to-write-tests
