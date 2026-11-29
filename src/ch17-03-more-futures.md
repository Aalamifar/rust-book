
<!-- Old headings. Do not remove or links may break. -->

<a id="yielding"></a>

### واگذار کردن کنترل به runtime { #yielding-control-to-the-runtime }

در بخش [«اولین برنامهٔ async»][async-program]<!-- ignore -->
دیدیم که در هر await point، اگر future آماده نباشد Rust به runtime فرصت می‌دهد task جاری را موقتاً متوقف کند و سراغ task دیگری برود. عکس این حرف هم درست است. Rust اجرای blockهای async را _فقط_ در await point متوقف می‌کند و کنترل را به runtime می‌دهد. هر کاری بین این نقاط انجام شود، synchronous است.

پس اگر حجم زیادی از کار را در یک block بدون await point انجام دهید، futureهای دیگر فرصت پیش رفتن پیدا نمی‌کنند. گاهی به این وضعیت _starvation_ می‌گویند، یعنی یک future فرصت اجرا را از بقیه می‌گیرد. شاید در بعضی حالت‌ها مهم نباشد، اما اگر راه‌اندازی برنامه سنگین است، کاری طولانی انجام می‌دهید یا future باید تا مدت نامعلوم یک کار را ادامه دهد، باید به زمان و محل برگشت کنترل به runtime فکر کنید.

برای دیدن مشکل starvation یک عملیات زمان‌بر را شبیه‌سازی می‌کنیم و بعد راه‌حل را بررسی می‌کنیم. نمونهٔ ۱۷-۱۴ function به نام `slow` را معرفی می‌کند.

<Listing number="17-14" caption="شبیه‌سازی عملیات کند با `thread::sleep`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-14/src/main.rs:slow}}
```

</Listing>

کد به جای `trpl::sleep` از `std::thread::sleep` استفاده می‌کند تا فراخوانی `slow`، thread فعلی را برای چند میلی‌ثانیه مسدود کند. `slow` جایگزین ساده‌ای برای کارهای طولانی و blocking در برنامه‌های واقعی است.

در نمونهٔ ۱۷-۱۵، این‌گونه کار CPU-bound را در دو future با `slow` شبیه‌سازی می‌کنیم.

<Listing number="17-15" caption="فراخوانی `slow` برای شبیه‌سازی عملیات کند" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-15/src/main.rs:slow-futures}}
```

</Listing>

هر future فقط _پس از_ انجام چند کار کند، کنترل را به runtime برمی‌گرداند. خروجی اجرای این کد چنین است:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-15/
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'a' ran for 10ms
'a' ran for 20ms
'b' started.
'b' ran for 75ms
'b' ran for 10ms
'b' ran for 15ms
'b' ran for 350ms
'a' finished.
```

مثل نمونهٔ ۱۷-۵ که برای مقایسهٔ سرعت خواندن دو URL از `trpl::select` استفاده کردیم، اینجا هم `select` به محض اتمام `a` تمام می‌شود. اما فراخوانی‌های `slow` در دو future با هم یکی در میان اجرا نمی‌شوند. future به نام `a` تا وقتی که به await فراخوانی `trpl::sleep` برسد کارش را انجام می‌دهد، بعد `b` تا await خودش پیش می‌رود و در آخر `a` تمام می‌شود. برای اینکه هر دو future بین کارهای کند به نوبت پیش بروند، await point لازم داریم تا کنترل را به runtime برگردانیم. پس باید چیزی برای await کردن داشته باشیم.

در نمونهٔ ۱۷-۱۵ همین واگذاری را می‌بینیم. اگر `trpl::sleep` را از پایان `a` برداریم، `a` قبل از اینکه `b` _اصلاً_ اجرا شود تمام می‌شود. در نمونهٔ ۱۷-۱۶ با `trpl::sleep` شروع می‌کنیم تا دو عملیات بتوانند نوبتی پیش بروند.

<Listing number="17-16" caption="استفاده از `trpl::sleep` تا دو عملیات نوبتی پیش بروند" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-16/src/main.rs:here}}
```

</Listing>

بین فراخوانی‌های `slow`، فراخوانی‌های `trpl::sleep` و await point مربوط به آن‌ها را اضافه کردیم. حالا کار دو future یکی در میان پیش می‌رود:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-16
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'b' started.
'b' ran for 75ms
'a' ran for 10ms
'b' ran for 10ms
'a' ran for 20ms
'b' ran for 15ms
'a' finished.
```

`a` هنوز پیش از واگذاری کنترل به `b` کمی اجرا می‌شود، چون پیش از اولین `trpl::sleep`، `slow` را صدا می‌زند. پس از آن هر بار یکی از futureها به await point برسد، نوبت عوض می‌شود. اینجا بعد از هر فراخوانی `slow` چنین نقطه‌ای داریم، اما می‌توانیم کار را به هر شکلی که مناسب‌تر است تقسیم کنیم.

در واقع نمی‌خواهیم _صبر کنیم_، چون می‌خواهیم هر چه زودتر پیش برویم. فقط لازم است کنترل را به runtime بدهیم. function به نام `trpl::yield_now` همین کار را مستقیم انجام می‌دهد. در نمونهٔ ۱۷-۱۷ تمام فراخوانی‌های `trpl::sleep` را با `trpl::yield_now` عوض می‌کنیم.

<Listing number="17-17" caption="به‌کارگیری `yield_now` تا عملیات نوبتی پیش بروند" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-17/src/main.rs:yields}}
```

</Listing>

این کد هم قصد ما را واضح‌تر نشان می‌دهد و هم می‌تواند از `sleep` خیلی سریع‌تر باشد. timerهایی مثل timer مورد استفادهٔ `sleep` معمولاً وضوح زمانی محدودی دارند. مثلاً نسخهٔ `sleep` این مثال همیشه دست‌کم یک میلی‌ثانیه صبر می‌کند، حتی اگر یک `Duration` یک‌نانوثانیه‌ای به آن بدهیم. رایانهٔ امروزی در همان یک میلی‌ثانیه کار زیادی از پیش می‌برد.

بسته به اینکه برنامه چه کارهای دیگری انجام می‌دهد، async حتی برای taskهای compute-bound هم مفید است. با آن می‌شود رابطهٔ بخش‌های برنامه را بهتر ساختاربندی کرد، البته در برابر سربار state machine مربوط به async. این روش نوعی _cooperative multitasking_ است. هر future خودش با await point تعیین می‌کند چه زمانی کنترل را واگذار کند و مسئول است که برای مدت زیادی جلوی کار دیگران را نگیرد. بعضی سیستم‌عامل‌های embedded نوشته‌شده با Rust _فقط_ همین نوع multitasking را دارند.

در برنامه‌های واقعی معمولاً بعد از هر خطِ فراخوانیِ function یک await point نمی‌گذارید. واگذاری کنترل هزینهٔ نسبتاً کمی دارد، اما بی‌هزینه نیست. گاهی خرد کردن یک task از نوع compute-bound، آن را بسیار کندتر می‌کند. در نتیجه برای عملکرد _کل برنامه_ گاهی بهتر است اجازه دهید عملیاتی برای مدتی کوتاه blocking باشد. همیشه اندازه‌گیری کنید تا گلوگاه واقعی معلوم شود. با این حال، اگر می‌بینید کارهایی که انتظار داشتید concurrent باشند پشت سر هم اجرا می‌شوند، این رفتار را به خاطر بیاورید.

### ساخت ابزارهای انتزاعی خودمان برای async { #building-our-own-async-abstractions }

با ترکیب futureها می‌توانیم الگوهای تازه بسازیم. مثلاً می‌شود function به نام `timeout` را با امکانات async که همین حالا داریم پیاده کرد. نتیجه خودش قطعه‌ای خواهد بود که می‌توانیم برای ساخت ابزارهای بعدی async دوباره به کار ببریم.

نمونهٔ ۱۷-۱۸ نشان می‌دهد انتظار داریم `timeout` در برابر یک future کند چه رفتاری داشته باشد.

<Listing number="17-18" caption="به‌کارگیری `timeout` فرضی برای محدود کردن زمان اجرای یک عملیات کند" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-18/src/main.rs:here}}
```

</Listing>

برای پیاده‌سازی، اول به API مربوط به `timeout` فکر کنیم:

- باید خودش یک function از نوع async باشد تا بتوانیم با `await` منتظرش بمانیم.
- parameter اول futureی است که باید اجرا شود. می‌توان آن را generic تعریف کرد تا با هر future کار کند.
- parameter دوم حداکثر مدت انتظار است. اگر از `Duration` استفاده کنیم، به‌سادگی آن را به `trpl::sleep` می‌دهیم.
- باید یک `Result` برگرداند. اگر future زودتر تمام شود، نتیجه `Ok` همراه مقدار تولیدشده است. اگر مهلت زودتر بگذرد، نتیجه `Err` همراه مدت انتظاری است که برای timeout تعیین کردیم.

نمونهٔ ۱۷-۱۹ این تعریف را نشان می‌دهد.

<!-- This is not tested because it intentionally does not compile. -->

<Listing number="17-19" caption="تعریف signature مربوط به `timeout`" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-19/src/main.rs:declaration}}
```

</Listing>

شرط‌های type را پوشش دادیم. حالا به _رفتار_ فکر کنیم. future ورودی را به رقابت با مهلت زمانی می‌گذاریم. با `trpl::sleep` از مدت تعیین‌شده یک future برای timer می‌سازیم و با `trpl::select` آن را کنار future ورودی اجرا می‌کنیم.

در نمونهٔ ۱۷-۲۰، `timeout` را با `match` روی نتیجهٔ await کردن `trpl::select` پیاده می‌کنیم.

<Listing number="17-20" caption="تعریف `timeout` با `select` و `sleep`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-20/src/main.rs:implementation}}
```

</Listing>

پیاده‌سازی `trpl::select` رفتاری fair ندارد. همیشه argumentها را به همان ترتیب ورودی poll می‌کند. پیاده‌سازی‌های دیگر `select` ممکن است انتخاب کنند اول به طور تصادفی کدام argument را poll کنند. بنابراین `future_to_try` را اول می‌فرستیم تا حتی اگر `max_time` خیلی کم باشد، یک بار فرصت اتمام داشته باشد. اگر `future_to_try` زودتر تمام شود، `select` خروجی‌اش را در `Left` می‌گذارد. اگر `timer` زودتر تمام شود، خروجی timer یعنی `()` را در `Right` می‌گیریم.

اگر `future_to_try` موفق شود و `Left(output)` بگیریم، `Ok(output)` برمی‌گردانیم. اگر timer زودتر تمام شود و `Right(())` بیاید، `()` را با `_` نادیده می‌گیریم و `Err(max_time)` برمی‌گردانیم.

حالا `timeout` با ترکیب دو ابزار async دیگر کار می‌کند. اگر کد را اجرا کنیم، بعد از پایان مهلت پیام حالت خطا را می‌بینیم:

```text
Failed after 2 seconds
```

futureها با هم ترکیب می‌شوند و می‌توان از قطعه‌های async کوچک، ابزارهای قدرتمندی ساخت. مثلاً می‌توانید همین روش را برای ترکیب timeout با تلاش مجدد به کار ببرید و حاصل را روی عملیاتی مثل فراخوانی شبکه در نمونهٔ ۱۷-۵ اجرا کنید.

در عمل معمولاً مستقیم با `async` و `await` کار می‌کنید. در کنار آن‌ها هم functionهایی مثل `select` و macroهایی مثل `join!` به شما کمک می‌کنند شیوهٔ اجرای بیرونی‌ترین futureها را کنترل کنید.

تا اینجا چند راه برای کار هم‌زمان با چند future دیدیم. در ادامه با _stream_ کار می‌کنیم تا چند future را در طول زمان و به‌ترتیب پردازش کنیم.

{{#quiz ../quizzes/async-03-more-futures.toml}}

[async-program]: ch17-01-futures-and-syntax.html#our-first-async-program
