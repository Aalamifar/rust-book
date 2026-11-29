## اجرای هم‌زمان کد با thread { #using-threads-to-run-code-simultaneously }

در بیشتر سیستم‌عامل‌های امروزی، کد برنامه‌ای که اجرا می‌کنید در یک _process_ اجرا می‌شود. سیستم‌عامل هم‌زمان چند process را مدیریت می‌کند. در یک برنامه هم می‌توانید بخش‌های مستقلی داشته باشید که هم‌زمان اجرا شوند. به مسیرهای اجرایی که این بخش‌ها روی آن‌ها پیش می‌روند _thread_ می‌گوییم. مثلاً یک web server می‌تواند چند thread داشته باشد تا در یک زمان به چند درخواست پاسخ دهد.

تقسیم کار یک برنامه بین چند thread می‌تواند سرعت را بیشتر کند، ولی کد پیچیده‌تر می‌شود. چون threadها می‌توانند هم‌زمان اجرا شوند، ترتیب اجرای قسمت‌های کد بین آن‌ها از پیش معلوم نیست. این وضع می‌تواند مشکل‌هایی به وجود آورد:

- _race condition_، وقتی threadها به داده یا منابع با ترتیبی دسترسی پیدا می‌کنند که نتیجه را ناپایدار می‌کند
- _deadlock_، وقتی دو thread منتظر یکدیگر می‌مانند و هیچ‌کدام نمی‌تواند ادامه دهد
- bugهایی که تنها در شرایط خاص رخ می‌دهند و بازسازی و رفعشان سخت است

Rust تلاش می‌کند اثر منفی این مشکل‌ها را کم کند. با این حال نوشتن برنامهٔ چند thread به دقت نیاز دارد، و ساختار کدش با برنامه‌ای که در یک thread اجرا می‌شود فرق دارد.

زبان‌های برنامه‌نویسی به روش‌های مختلف thread را پیاده‌سازی می‌کنند. بسیاری از سیستم‌عامل‌ها API ساختن thread را در اختیار زبان می‌گذارند. standard library در Rust از مدل _۱ به ۱_ استفاده می‌کند، یعنی برای هر thread برنامه یک thread در سیستم‌عامل دارد. crateهایی هم هستند که مدل‌های دیگری ارائه می‌دهند و میان سادگی، هزینه و کنترل انتخاب‌های دیگری دارند. سیستم async در Rust هم روش دیگری برای concurrency است که در فصل بعد می‌بینیم.

### ساختن یک thread تازه با `spawn` { #creating-a-new-thread-with-spawn }

برای ساختن thread، `thread::spawn` را با یک closure صدا می‌زنیم. کدی که قرار است در thread تازه اجرا شود داخل این closure است. closure را در فصل ۱۳ دیدید. کد Listing 16-1 یک متن را از thread اصلی و متن دیگری را از thread تازه چاپ می‌کند.

<Listing number="16-1" file-name="src/main.rs" caption="ساختن thread تازه برای چاپ یک متن، هم‌زمان با چاپ متن دیگری در thread اصلی">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-01/src/main.rs}}
```

</Listing>

وقتی thread اصلی برنامهٔ Rust تمام شود، threadهای ساخته‌شده هم بسته می‌شوند، حتی اگر کارشان تمام نشده باشد. خروجی هر بار ممکن است کمی فرق کند، ولی شبیه این خواهد بود.

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 1 from the spawned thread!
hi number 2 from the main thread!
hi number 2 from the spawned thread!
hi number 3 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the main thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
```

`thread::sleep` باعث می‌شود یک thread برای مدت کوتاهی مکث کند و فرصتی برای اجرای thread دیگر فراهم شود. احتمالاً به نوبت اجرا می‌شوند، ولی تضمینی نیست. زمان‌بندی threadها به سیستم‌عامل بستگی دارد. در این اجرا، thread اصلی زودتر چاپ کرد، با اینکه دستور چاپ thread تازه در کد بالاتر است. به thread تازه گفته بودیم تا رسیدن `i` به `9` چاپ کند، ولی قبل از بسته شدن thread اصلی فقط به `5` رسید.

اگر کد را اجرا کردید و فقط خروجی thread اصلی را دیدید یا خروجی‌ها با هم درنیامیختند، انتهای بازه‌ها را بزرگ‌تر کنید. این‌طوری سیستم‌عامل فرصت بیشتری دارد از یک thread به دیگری برود.

<!-- Old headings. Do not remove or links may break. -->

<a id="waiting-for-all-threads-to-finish-using-join-handles"></a>

### منتظر ماندن تا همهٔ threadها تمام شوند { #waiting-for-all-threads-to-finish }

در Listing 16-1، thread تازه بیشتر وقت‌ها با تمام شدن thread اصلی زودتر از موعد بسته می‌شود. حتی تضمینی نداریم که اصلاً اجرا شود، چون ترتیب اجرای threadها معلوم نیست.

برای حل هر دو مشکل، مقدار برگشتی `thread::spawn` را در یک variable نگه می‌داریم. type آن `JoinHandle<T>` است. این مقدارِ دارای ownership، نمایندهٔ thread ساخته‌شده است. با فراخوانی method به نام `join` روی آن، منتظر می‌مانیم تا آن thread تمام شود. Listing 16-2 نشان می‌دهد چطور `JoinHandle<T>` مربوط به Listing 16-1 را نگه داریم و با `join` کاری کنیم که thread تازه قبل از خروج از `main` تمام شود.

<Listing number="16-2" file-name="src/main.rs" caption="نگه‌داشتن `JoinHandle<T>` از `thread::spawn` تا thread فرصت داشته باشد کارش را تمام کند">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-02/src/main.rs}}
```

</Listing>

فراخوانی `join` روی handle، thread فعلی را تا پایان thread مربوط به handle متوقف می‌کند. به این مکث _blocking_ می‌گوییم. در این مدت thread نمی‌تواند کار کند یا از برنامه خارج شود. چون `join` را بعد از loop به‌شکل `for` در thread اصلی گذاشته‌ایم، اجرای Listing 16-2 باید چنین خروجی‌ای داشته باشد.

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 1 from the spawned thread!
hi number 3 from the main thread!
hi number 2 from the spawned thread!
hi number 4 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
```

دو thread هنوز به نوبت کار می‌کنند. با `handle.join()`، thread اصلی منتظر می‌ماند و قبل از کامل شدن thread تازه تمام نمی‌شود.

حالا `handle.join()` را به قبل از loop به‌شکل `for` در `main` ببرید و نتیجه را ببینید.

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/no-listing-01-join-too-early/src/main.rs}}
```

</Listing>

thread اصلی اول منتظر تمام شدن thread تازه می‌ماند و بعد loop به‌شکل `for` خودش را اجرا می‌کند. بنابراین دیگر خط‌های خروجی با هم درنمی‌آمیزند.

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the spawned thread!
hi number 2 from the spawned thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 3 from the main thread!
hi number 4 from the main thread!
```

جزئیات کوچکی مثل جای فراخوانی `join` روی اینکه threadها هم‌زمان اجرا شوند یا نه اثر دارد.

### استفاده از closure با `move` در thread { #using-move-closures-with-threads }

وقتی closure را به `thread::spawn` می‌دهیم، اغلب از keyword به نام `move` استفاده می‌کنیم. این کار باعث می‌شود closure مالک مقدارهایی شود که از محیط می‌گیرد و مالکیتشان از یک thread به دیگری منتقل شود. در بخش [«گرفتن reference یا انتقال ownership»][capture]<!-- ignore --> از فصل ۱۳، `move` را در closure دیدیم. حالا روی رابطهٔ `move` با `thread::spawn` تمرکز می‌کنیم.

در Listing 16-1، closure که به `thread::spawn` می‌دهیم هیچ argumentی نمی‌گیرد. در کد thread تازه هم از داده‌ای در thread اصلی استفاده نمی‌کنیم. برای استفاده از چنین داده‌ای، closure باید مقدار موردنیاز را capture کند. Listing 16-3 تلاش می‌کند در thread اصلی یک vector بسازد و در thread تازه از آن استفاده کند. فعلاً کد کار نمی‌کند. کمی جلوتر دلیلش را می‌بینید.

<Listing number="16-3" file-name="src/main.rs" caption="تلاش برای استفاده از یک vector ساخته‌شده در thread اصلی، در thread دیگری">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-03/src/main.rs}}
```

</Listing>

closure از `v` استفاده می‌کند، پس `v` بخشی از محیط آن خواهد بود. چون `thread::spawn` این closure را در thread تازه اجرا می‌کند، به نظر می‌رسد در همان thread به `v` دسترسی داریم. اما این کد هنگام compile خطای زیر را می‌دهد.

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-03/output.txt}}
```

Rust خودش تشخیص می‌دهد `v` چطور capture شود. چون `println!` فقط reference می‌خواهد، closure تلاش می‌کند `v` را قرض بگیرد. مشکل این است که Rust نمی‌داند thread تازه چقدر طول می‌کشد. پس نمی‌تواند تضمین کند reference به `v` در تمام این مدت معتبر است.

در Listing 16-4 نمونه‌ای می‌بینید که در آن احتمال نامعتبر شدن reference به `v` روشن‌تر است.

<Listing number="16-4" file-name="src/main.rs" caption="closure می‌خواهد به `v` دسترسی بگیرد، در حالی که thread اصلی `v` را drop می‌کند">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-04/src/main.rs}}
```

</Listing>

اگر Rust اجازهٔ اجرا می‌داد، ممکن بود thread تازه بدون اینکه کاری انجام دهد به پس‌زمینه برود. یک reference به `v` دارد، ولی thread اصلی فوراً با function به نام `drop` که در فصل ۱۵ دیدیم `v` را آزاد می‌کند. وقتی thread تازه شروع به اجرا کند، دیگر `v` وجود ندارد و reference هم نامعتبر است.

برای رفع خطای Listing 16-3، می‌توانیم از پیشنهاد خود پیام خطا استفاده کنیم.

<!-- manual-regeneration
after automatic regeneration, look at listings/ch16-fearless-concurrency/listing-16-03/output.txt and copy the relevant part
-->

```text
help: to force the closure to take ownership of `v` (and any other referenced variables), use the `move` keyword
  |
6 |     let handle = thread::spawn(move || {
  |                                ++++
```

با نوشتن `move` پیش از closure، به Rust می‌گوییم خود closure باید مالک مقدارهایی شود که به کار می‌برد. در غیر این صورت Rust می‌تواند تشخیص دهد قرض گرفتن کافی است. نسخهٔ اصلاح‌شده در Listing 16-5 compile می‌شود و به شکل مورد انتظار اجرا می‌شود.

<Listing number="16-5" file-name="src/main.rs" caption="دادن ownership مقدارهای مورداستفاده به closure با keyword به نام `move`">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-05/src/main.rs}}
```

</Listing>

شاید بخواهید همین روش را در Listing 16-4 هم امتحان کنید، جایی که thread اصلی `drop` را صدا می‌زد. اما آن کد به دلیل دیگری درست نیست. اگر `move` را اضافه کنیم، `v` به محیط closure منتقل می‌شود و دیگر نمی‌توانیم در thread اصلی روی آن `drop` اجرا کنیم. به جایش این خطای compiler را می‌گیریم.

```console
{{#include ../listings/ch16-fearless-concurrency/output-only-01-move-drop/output.txt}}
```

قواعد ownership دوباره جلوی خطا را گرفتند. در Listing 16-3، Rust برای احتیاط فقط `v` را قرض می‌گرفت. از نظر تئوری، thread اصلی می‌توانست reference thread تازه را نامعتبر کند. وقتی ownership `v` را به thread تازه منتقل می‌کنیم، تضمین می‌دهیم که thread اصلی دیگر از `v` استفاده نمی‌کند. اگر در Listing 16-4 همین تغییر را بدهیم و بعد در thread اصلی از `v` استفاده کنیم، قواعد ownership را زیر پا گذاشته‌ایم. `move` فقط پیش‌فرضِ قرض گرفتن را override می‌کند و تضمین‌های ownership همچنان برقرارند.

حالا که thread و methodهای API آن را دیدیم، چند نمونه از موقعیت‌هایی را بررسی می‌کنیم که thread به کار می‌آید.

{{#quiz ../quizzes/ch16-01-threads.toml}}

[capture]: ch13-01-closures.html#capturing-references-or-moving-ownership
