<!-- Old headings. Do not remove or links may break. -->

<a id="concurrency-with-async"></a>

## کار با concurrency به کمک async { #applying-concurrency-with-async }

در این بخش، بعضی از مسئله‌های concurrency فصل ۱۶ را این بار با async حل می‌کنیم. چون ایده‌های اصلی را آنجا توضیح دادیم، تمرکزمان روی فرق thread و future است.

در بسیاری از موارد، APIهای مربوط به concurrency در async به APIهای thread شباهت دارند. گاهی هم کاملاً متفاوت‌اند. حتی وقتی از بیرون شبیه به نظر برسند، اغلب رفتار متفاوتی دارند و تقریباً همیشه عملکردشان فرق دارد.

<!-- Old headings. Do not remove or links may break. -->

<a id="counting"></a>

### ساختن task تازه با `spawn_task` { #creating-a-new-task-with-spawn_task }

اولین کاری که در بخش [«ساختن thread تازه با `spawn`»][thread-spawn]<!-- ignore --> فصل ۱۶ انجام دادیم، شمارش روی دو thread جدا بود. حالا همین کار را با async انجام می‌دهیم. crate به نام `trpl` دارای function به نام `spawn_task` است که شبیه API مربوط به `thread::spawn` است. function به نام `sleep` هم نسخهٔ async از `thread::sleep` است. این دو را در نمونهٔ ۱۷-۶ کنار هم می‌گذاریم تا مثال شمارش را بسازیم.

<Listing number="17-6" caption="ساخت یک task تازه تا هم‌زمان با task اصلی پیام متفاوتی چاپ کند" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-06/src/main.rs:all}}
```

</Listing>

اول `trpl::block_on` را در `main` می‌گذاریم تا کد سطح بالای برنامه بتواند async باشد.

> **نکته:** از اینجا به بعد، همهٔ مثال‌های فصل همین کد فراخوانی `trpl::block_on` در `main` را دارند. معمولاً آن را مثل خود `main` حذف می‌کنیم تا نمونه‌ها کوتاه‌تر شوند. یادتان باشد در کد خودتان آن را بنویسید.

داخل block دو loop می‌نویسیم. هر کدام یک فراخوانی `trpl::sleep` دارد که پیش از پیام بعدی نیم ثانیه (۵۰۰ میلی‌ثانیه) صبر می‌کند. یکی از loopها را در بدنهٔ `trpl::spawn_task` می‌گذاریم و دیگری را به صورت یک `for` در سطح اصلی می‌نویسیم. بعد از فراخوانی‌های `sleep` هم `await` می‌آوریم.

رفتار کد شبیه پیاده‌سازی با thread است. از جمله ممکن است پیام‌ها در terminal شما به ترتیب دیگری ظاهر شوند:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
```

این نسخه به محض اتمام `for` در بدنهٔ block اصلی async پایان می‌یابد، چون task ساخته‌شده با `spawn_task` هنگام پایان `main` متوقف می‌شود. اگر می‌خواهید task اول کارش را تمام کند، باید با یک join handle منتظرش بمانید. در threadها از method به نام `join` استفاده می‌کردیم تا اجرای کد تا پایان thread مسدود بماند. در نمونهٔ ۱۷-۷ می‌توانیم همین کار را با `await` بکنیم، چون task handle خودش یک future است. type مربوط به `Output` هم `Result` است، پس بعد از `await` آن را unwrap می‌کنیم.

<Listing number="17-7" caption="به‌کارگیری `await` با یک join handle تا task به پایان برسد" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-07/src/main.rs:handle}}
```

</Listing>

این نسخه تا اتمام _هر دو_ loop اجرا می‌شود:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

تا اینجا async و thread نتیجه‌ای مشابه می‌دهند. فقط syntax فرق دارد. به جای فراخوانی `join` روی join handle از `await` استفاده کردیم و بعد از فراخوانی `sleep` هم `await` گذاشتیم.

تفاوت مهم‌تر این است که نیازی به ساخت thread دیگری در سیستم‌عامل نداشتیم. حتی لازم نیست task جدا بسازیم. چون blockهای async به futureهای بی‌نام تبدیل می‌شوند، می‌توانیم هر loop را در یک block بگذاریم و با `trpl::join` از runtime بخواهیم هر دو را تا پایان اجرا کند.

در بخش [«منتظر ماندن برای اتمام همهٔ threadها»][join-handles]<!-- ignore -->
در فصل ۱۶ دیدیم چطور method به نام `join` را روی `JoinHandle` برگشتی از `std::thread::spawn` صدا بزنیم. function به نام `trpl::join` مشابه آن است، ولی با future کار می‌کند. دو future می‌گیرد و یک future تازه می‌سازد که بعد از پایان _هر دو_، خروجی آن‌ها را در قالب یک tuple می‌دهد. در نمونهٔ ۱۷-۸ با `trpl::join` منتظر می‌مانیم `fut1` و `fut2` هر دو تمام شوند. `await` را روی هر کدام جدا نمی‌گذاریم، بلکه روی future تازهٔ برگشتی از `trpl::join` می‌گذاریم. به خروجی هم کاری نداریم، چون فقط tupleی با دو مقدار unit است.

<Listing number="17-8" caption="به‌کارگیری `trpl::join` برای انتظار دو future بی‌نام" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-08/src/main.rs:join}}
```

</Listing>

با اجرای این کد می‌بینیم که هر دو future تا پایان اجرا می‌شوند:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the first task!
hi number 1 from the second task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

این بار ترتیب پیام‌ها همیشه یکسان است و با چیزی که در threadها و `trpl::spawn_task` در نمونهٔ ۱۷-۷ دیدیم فرق دارد. دلیلش این است که `trpl::join` رفتاری _fair_ دارد. به نوبت هر future را به تعداد برابر بررسی می‌کند و اجازه نمی‌دهد یکی از دیگری جلو بزند وقتی دیگری آماده است. برای thread، سیستم‌عامل تصمیم می‌گیرد کدام thread بررسی شود و تا چه مدت اجرا شود. در async Rust، runtime تصمیم می‌گیرد کدام task بررسی شود. البته در عمل، runtime شاید برای مدیریت concurrency از threadهای سیستم‌عامل استفاده کند. تضمین fairness در آن شرایط دشوارتر است، اما هنوز ممکن است. runtimeها موظف نیستند برای هر کاری fairness را تضمین کنند و بیشترشان APIهای مختلف می‌دهند تا بتوانید در این مورد انتخاب کنید.

برای انتظار futureها، چند مورد از این تغییرها را امتحان کنید و نتیجه را ببینید:

- block از نوع async را از دور یکی یا هر دو loop بردارید.
- با `await` بلافاصله بعد از ساخت هر block، منتظر نتیجه‌اش بمانید.
- فقط loop اول را داخل block از نوع async بگذارید و بعد از بدنهٔ loop دوم، با `await` منتظر future آن بمانید.

برای تمرین بیشتر، سعی کنید _پیش از اجرای کد_ خروجی هر حالت را حدس بزنید.

<!-- Old headings. Do not remove or links may break. -->

<a id="message-passing"></a>
<a id="counting-up-on-two-tasks-using-message-passing"></a>

### انتقال داده بین دو task با message passing { #sending-data-between-two-tasks-using-message-passing }

روش به‌اشتراک گذاشتن داده بین futureها هم آشناست. دوباره از message passing استفاده می‌کنیم، این بار با نسخهٔ async از typeها و functionها. اینجا مسیری کمی متفاوت از بخش [«انتقال داده بین threadها با message passing»][message-passing-threads]<!-- ignore --> در فصل ۱۶ می‌رویم تا تفاوت‌های مهم concurrency با thread و با future روشن شود. در نمونهٔ ۱۷-۹ کار را فقط با یک block از نوع async شروع می‌کنیم و به جای ساخت thread، حتی task جدا هم نمی‌سازیم.

<Listing number="17-9" caption="ساخت یک channel از نوع async و دادن دو سر آن به `tx` و `rx`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-09/src/main.rs:channel}}
```

</Listing>

از `trpl::channel` استفاده می‌کنیم، نسخهٔ async از channel با چند producer و یک consumer که در فصل ۱۶ با thread به کار بردیم. API آن فقط کمی با نسخهٔ مبتنی بر thread فرق دارد. این بار receiver یعنی `rx` mutable است و method به نام `recv` به جای مقدار مستقیم، یک future می‌سازد که باید با `await` منتظرش بمانیم. حالا فرستنده می‌تواند برای گیرنده پیام بفرستد. نیازی نیست thread یا حتی task دیگری بسازیم. کافی است بعد از فراخوانی `rx.recv` از `await` استفاده کنیم.

method معمولی `Receiver::recv` در `std::mpsc::channel` تا دریافت پیام، blocking است. method به نام `trpl::Receiver::recv` چون async است، حین انتظار کنترل را به runtime می‌دهد. این انتظار تا رسیدن پیام یا بسته شدن سمت فرستنده ادامه دارد. برای فراخوانی `send`، بر عکس، از `await` استفاده نمی‌کنیم. ارسال روی channel بدون محدودیت ظرفیت است و لازم نیست مسدود شود.

> **نکته:** همهٔ این کد async در block داخل فراخوانی `trpl::block_on` است، پس داخل آن می‌توان از blocking دوری کرد. با این حال، کد _بیرون_ آن تا برگشتن `block_on` منتظر می‌ماند. هدف `trpl::block_on` همین است. به شما اجازه می‌دهد انتخاب کنید کجا منتظر یک مجموعه کد async بمانید و مرز کد sync و async را کجا بگذارید.

به دو نکته دقت کنید. اول اینکه پیام بلافاصله می‌رسد. دوم اینکه با وجود استفاده از future، هنوز concurrency نداریم. همه‌چیز در این نمونه به‌ترتیب رخ می‌دهد، درست مثل وقتی که اصلاً future نداشتیم.

برای تغییر بخش اول، چند پیام پشت سر هم می‌فرستیم و بینشان صبر می‌کنیم، مثل نمونهٔ ۱۷-۱۰.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-10" caption="فرستادن و گرفتن چند پیام از channel غیرهمگام با مکث `await` بین پیام‌ها" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-10/src/main.rs:many-messages}}
```

</Listing>

در کنار ارسال پیام‌ها باید آن‌ها را دریافت کنیم. اینجا تعداد پیام‌ها را می‌دانیم و می‌توانیم چهار بار `rx.recv().await` را دستی صدا بزنیم. اما معمولاً از قبل نمی‌دانیم چند پیام در راه است و باید تا وقتی منتظر بمانیم که معلوم شود پیام دیگری نمی‌آید.

در نمونهٔ ۱۶-۱۰ با یک loop به صورت `for` همهٔ آیتم‌های یک channel معمولی را پردازش کردیم. در Rust هنوز نمی‌توان برای دنبالهٔ آیتم‌هایی که به صورت _async_ تولید می‌شوند `for` نوشت. پس سراغ loop شرطی `while let` می‌رویم که تا حالا ندیده‌ایم. این نسخهٔ loop از ساختار `if let` است که در بخش [«control flow کوتاه با `if let` و `let...else`»][if-let]<!-- ignore --> در فصل ۶ دیدیم. loop تا وقتی pattern مشخص‌شده با مقدار جور باشد ادامه پیدا می‌کند.

فراخوانی `rx.recv` یک future می‌دهد و ما با `await` منتظر آن می‌مانیم. runtime اجرای آن را تا زمان آمادگی موقتاً متوقف می‌کند. هر بار پیامی برسد، future به `Some(message)` می‌رسد. وقتی channel بسته شود، چه پیامی دریافت شده باشد چه نه، خروجی `None` می‌شود تا بفهمیم مقدار دیگری نیست و باید polling، یعنی await کردن، را متوقف کنیم.

loop با `while let` این بخش‌ها را کنار هم می‌گذارد. اگر نتیجهٔ `rx.recv().await` برابر `Some(message)` باشد، همان‌طور که در `if let` دیدیم، می‌توانیم در بدنهٔ loop به پیام دسترسی داشته باشیم. اگر `None` باشد، loop تمام می‌شود. در پایان هر دور، دوباره به نقطهٔ await می‌رسیم و runtime تا پیام بعدی اجرای آن را متوقف می‌کند.

حالا برنامه همهٔ پیام‌ها را می‌فرستد و می‌گیرد، اما دو مشکل مانده است. اول اینکه پیام‌ها با فاصلهٔ نیم ثانیه نمی‌آیند. همه یکجا و دو ثانیه (۲۰۰۰ میلی‌ثانیه) بعد می‌آیند. دوم اینکه برنامه هیچ وقت خارج نمی‌شود و برای پیام تازه تا ابد منتظر می‌ماند. باید آن را با <kbd>ctrl</kbd>-<kbd>C</kbd> متوقف کنید.

#### کد داخل یک block از نوع async به‌ترتیب اجرا می‌شود { #code-within-one-async-block-executes-linearly }

اول ببینیم چرا همهٔ پیام‌ها بعد از طی کل زمان انتظار یک‌جا می‌رسند. داخل یک block از نوع async، ترتیب اجرای `await`ها همان ترتیبی است که در کد آمده‌اند.

نمونهٔ ۱۷-۱۰ فقط یک block از نوع async دارد، پس کارها در آن به‌ترتیب اجرا می‌شوند و هنوز concurrency نداریم. همهٔ فراخوانی‌های `tx.send` با فراخوانی‌های `trpl::sleep` و نقاط await مربوط به آن‌ها انجام می‌شوند. تازه بعد از آن، loop با `while let` به `await`های مربوط به `recv` می‌رسد.

برای اینکه مکث‌ها بین دریافت تک‌تک پیام‌ها باشند، عملیات `tx` و `rx` را در دو block جدا از نوع async می‌گذاریم، مثل نمونهٔ ۱۷-۱۱. آن‌وقت runtime می‌تواند به کمک `trpl::join` هر کدام را جداگانه اجرا کند، درست مثل نمونهٔ ۱۷-۸. باز هم با `await` منتظر نتیجهٔ `trpl::join` می‌مانیم. اگر futureهای جدا را به‌ترتیب await کنیم، دوباره همان اجرای خطی را خواهیم داشت که می‌خواهیم از آن دور شویم.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-11" caption="جدا کردن `send` و `recv` در دو block از نوع `async` و انتظار برای futureهای مربوط به آن‌ها" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-11/src/main.rs:futures}}
```

</Listing>

با کد تازه در نمونهٔ ۱۷-۱۱، پیام‌ها هر ۵۰۰ میلی‌ثانیه چاپ می‌شوند و بعد از دو ثانیه همه یک‌جا نمی‌آیند.

#### انتقال ownership به داخل block از نوع async { #moving-ownership-into-an-async-block }

برنامه هنوز بیرون نمی‌آید. دلیل آن به ارتباط loop با `while let` و `trpl::join` برمی‌گردد:

- future برگشتی از `trpl::join` فقط وقتی تمام می‌شود که _هر دو_ future ورودی تمام شوند.
- `tx_fut` بعد از فرستادن آخرین پیام `vals` و اتمام آخرین مکثش تمام می‌شود.
- `rx_fut` تا پایان loop با `while let` تمام نمی‌شود.
- loop تا وقتی `rx.recv` بعد از `await` مقدار `None` ندهد، پایان نمی‌یابد.
- `rx.recv` فقط وقتی `None` می‌دهد که سر دیگر channel بسته شود.
- channel فقط وقتی بسته می‌شود که `rx.close` را صدا بزنیم یا سمت فرستنده، یعنی `tx`، آزاد شود.
- هیچ‌جا `rx.close` را صدا نمی‌زنیم. `tx` هم تا پایان بیرونی‌ترین block از نوع async که به `trpl::block_on` داده‌ایم آزاد نمی‌شود.
- block نمی‌تواند تمام شود، چون هنوز منتظر تمام شدن `trpl::join` است. پس دوباره به اول فهرست برمی‌گردیم.

حالا block ارسال پیام فقط از `tx` یک borrow می‌گیرد، چون ارسال به ownership نیاز ندارد. اگر `tx` را به داخل همان block _move_ کنیم، با پایان block آزاد خواهد شد. در بخش [«گرفتن reference یا انتقال ownership»][capture-or-move]<!-- ignore -->
در فصل ۱۳ با keyword به نام `move` برای closure آشنا شدید. همان‌طور که در بخش [«به‌کارگیری closure به صورت `move` با thread»][move-threads]<!-- ignore --> در فصل ۱۶ گفتیم، در کار با thread اغلب لازم است داده را به داخل closure منتقل کنیم. همین منطق برای blockهای async هم برقرار است و `move` همان کاربرد را دارد.

در نمونهٔ ۱۷-۱۲، block فرستادن پیام را از `async` به `async move` تغییر می‌دهیم.

<Listing number="17-12" caption="نسخهٔ اصلاح‌شدهٔ کد نمونهٔ ۱۷-۱۱ که بعد از اتمام درست پایان می‌یابد" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-12/src/main.rs:with-move}}
```

</Listing>

این نسخه بعد از ارسال و دریافت آخرین پیام به‌درستی خارج می‌شود. حالا ببینیم برای فرستادن داده از چند future باید چه چیزی عوض شود.

#### منتظر چند future ماندن با macro به نام `join!` { #joining-a-number-of-futures-with-the-join-macro }

این channel از چند producer پشتیبانی می‌کند. پس اگر بخواهیم از چند future پیام بفرستیم، می‌توانیم `clone` را روی `tx` صدا بزنیم، مثل نمونهٔ ۱۷-۱۳.

<Listing number="17-13" caption="به‌کارگیری چند producer با blockهای async" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-13/src/main.rs:here}}
```

</Listing>

اول از `tx` یک clone می‌گیریم و `tx1` را بیرون اولین block می‌سازیم. مثل کاری که قبلاً با `tx` کردیم، `tx1` را به داخل همان block می‌بریم. بعد `tx` اصلی را به block _تازه‌ای_ می‌دهیم که چند پیام دیگر با فاصلهٔ کمی بیشتر می‌فرستد. این block را بعد از block دریافت پیام گذاشته‌ایم، ولی می‌توانست قبل از آن هم باشد. مهم ترتیب await کردن futureهاست، نه ترتیب ساختنشان.

هر دو block ارسال باید `async move` باشند تا `tx` و `tx1` با پایان blockهایشان آزاد شوند. وگرنه دوباره همان loop بی‌پایان را خواهیم داشت.

برای اضافه شدن future سوم، `trpl::join` را با `trpl::join!` عوض می‌کنیم. macro به نام `join!` می‌تواند منتظر هر تعداد future بماند، به شرط اینکه تعدادشان در compile time معلوم باشد. جلوتر بررسی می‌کنیم چطور منتظر مجموعه‌ای از futureها بمانیم که تعدادشان از قبل معلوم نیست.

حالا پیام‌های هر دو future ارسال را می‌بینیم. چون فرستنده‌ها بعد از هر ارسال با فاصله‌های کمی متفاوتی مکث می‌کنند، پیام‌ها هم با همان فاصله‌ها می‌رسند:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
received 'hi'
received 'more'
received 'from'
received 'the'
received 'messages'
received 'future'
received 'for'
received 'you'
```

دیدیم چطور با message passing بین futureها داده ردوبدل کنیم، کد داخل block غیرهمگام چطور به ترتیب اجرا می‌شود، چطور ownership را به داخل آن ببریم و چطور چند future را با هم await کنیم. در ادامه می‌گوییم چطور و چرا به runtime خبر بدهیم که می‌تواند سراغ task دیگری برود.

{{#quiz ../quizzes/async-02-concurrency-with-async.toml}}

[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[join-handles]: ch16-01-threads.html#waiting-for-all-threads-to-finish
[message-passing-threads]: ch16-02-message-passing.html
[if-let]: ch06-03-if-let.html
[capture-or-move]: ch13-01-closures.html#capturing-references-or-moving-ownership
[move-threads]: ch16-01-threads.html#using-move-closures-with-threads
