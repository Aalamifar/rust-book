<!-- Old headings. Do not remove or links may break. -->

<a id="turning-our-single-threaded-server-into-a-multithreaded-server"></a>
<a id="from-single-threaded-to-multithreaded-server"></a>

## از یک thread به چند thread { #from-a-single-threaded-to-a-multithreaded-server }

server درخواست دوم را تا تمام شدن پردازش اتصال اول نمی‌پذیرد. هرچه درخواست بیشتر شود، این اجرای سری کارایی کمتری دارد. اگر یکی طول بکشد، بقیه باید پشت آن بمانند، حتی اگر سریع پاسخ داده شوند. ابتدا مشکل را در عمل ببینیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="simulating-a-slow-request-in-the-current-server-implementation"></a>

### شبیه‌سازی درخواست کند { #simulating-a-slow-request }

در Listing 21-10، پاسخ به _/sleep_ را عمداً کند می‌کنیم. server پیش از پاسخ پنج ثانیه sleep می‌کند تا اثرش روی بقیهٔ درخواست‌ها را ببینیم.

<Listing number="21-10" file-name="src/main.rs" caption="شبیه‌سازی درخواست کند با پنج ثانیه sleep">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-10/src/main.rs:here}}
```

</Listing>

چون سه حالت داریم، `if` را با `match` عوض کردیم. برای تطبیق با string literal، صریحاً slice مربوط به `request_line` را به `match` می‌دهیم. برخلاف مقایسهٔ برابری، `match` اینجا خودکار reference یا dereference نمی‌گیرد.

arm اول همان block مربوط به `if` در Listing 21-9 است. arm دوم با درخواست به _/sleep_ جور است. server به‌مدت پنج ثانیه صبر می‌کند و سپس صفحهٔ موفق را می‌فرستد. arm سوم همان `else` قبلی است.

اینجا سادگی server معلوم است. libraryهای واقعی تشخیص درخواست‌های مختلف را با کد کوتاه‌تر و روشن‌تری انجام می‌دهند.

با `cargo run`، server را بالا بیاورید. دو پنجرهٔ مرورگر باز کنید: _http://127.0.0.1:7878_ و _http://127.0.0.1:7878/sleep_. اگر چند بار _/_ را باز کنید سریع پاسخ می‌گیرد. ولی اگر اول _/sleep_ و بلافاصله _/_ را باز کنید، پاسخ _/_ تا تمام شدن پنج ثانیهٔ `sleep` می‌ماند.

چند راه داریم تا درخواست‌ها پشت درخواست کند جمع نشوند. یکی async است که در فصل ۱۷ دیدیم. اینجا thread pool می‌سازیم.

### رسیدگی به درخواست‌های بیشتر با thread pool { #improving-throughput-with-a-thread-pool }

_Thread pool_ گروهی از threadهای از قبل ساخته‌شده است که منتظر کارند. وقتی کار تازه می‌رسد، یک thread آن را انجام می‌دهد و بقیه می‌توانند کارهای دیگر را بگیرند. با تمام شدن کار، thread دوباره در دسترس قرار می‌گیرد. این‌طور چند اتصال را به‌شکل concurrent پردازش می‌کنیم و throughput، یعنی تعداد کارهای انجام‌شده در واحد زمان، بالا می‌رود.

تعداد threadها را محدود می‌کنیم تا حجم زیاد درخواست‌ها به اضافه شدن بی‌حساب thread منجر نشود. ساخت thread تازه برای هر درخواست می‌تواند در برابر denial of service یا _DoS_ حافظه و دیگر منابع server را تمام کند و پاسخ‌گویی را بخواباند.

تعداد ثابتی thread در pool منتظر می‌مانند. کارهای ورودی در queue قرار می‌گیرند. هر thread یک کار را برمی‌دارد، انجام می‌دهد و سراغ بعدی می‌رود. تا _`N`_ درخواست را concurrent پردازش می‌کنیم که _`N`_ تعداد threadهاست. اگر همه مشغول درخواست‌های کند باشند، کارهای بعدی همچنان در queue می‌مانند، ولی ظرفیت پاسخ‌گویی پیش از رسیدن به آن وضع بیشتر است.

thread pool فقط یکی از راه‌های بهتر کردن throughput است. مدل fork/join، async I/O تک‌threadی و async I/O چندthreadی هم انتخاب‌های دیگرند. اگر به موضوع علاقه دارید، می‌توانید درباره‌شان بخوانید و خودتان امتحان کنید. با زبانی سطح پایین مثل Rust هر کدام شدنی است.

پیش از پیاده‌سازی، ببینیم API از دید استفاده‌کننده باید چه شکلی باشد. اول نمونهٔ فراخوانی را بنویسید تا طراحی روشن شود. بعد امکانات را مطابق همان API پیاده کنید. این کار کمک می‌کند interface عمومی بر اساس نیاز کاربر تعریف شود.

مثل test-driven development در پروژهٔ فصل ۱۲، اینجا از compiler-driven development استفاده می‌کنیم. اول کد فراخوانی را می‌نویسیم و بعد با پیام خطای compiler قدم بعد را پیدا می‌کنیم. ولی پیش از ساخت pool، یک راه ساده‌تر را به‌عنوان نقطهٔ شروع امتحان می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="code-structure-if-we-could-spawn-a-thread-for-each-request"></a>

#### ساخت thread جدا برای هر درخواست { #spawning-a-thread-for-each-request }

اول ببینیم اگر هر اتصال thread خودش را داشته باشد کد چه شکلی می‌شود. گفتیم تعداد نامحدود thread مشکل دارد، ولی راه خوبی است که اول یک server چندthreadی ساده ببینیم. بعد thread pool را جایگزین می‌کنیم تا فرقشان روشن باشد.

Listing 21-11 نشان می‌دهد داخل loop از نوع `for` در `main` برای هر stream یک thread بسازیم.

<Listing number="21-11" file-name="src/main.rs" caption="ساخت یک thread تازه برای هر stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-11/src/main.rs:here}}
```

</Listing>

در فصل ۱۶ دیدید که `thread::spawn` یک thread می‌سازد و closure را آنجا اجرا می‌کند. این نسخه را اجرا کنید، در یک tab مسیر _/sleep_ و در دو tab دیگر _/_ را باز کنید. می‌بینید _/_ دیگر منتظر تمام شدن _/sleep_ نیست. اما اگر تعداد درخواست بالا برود، بدون سقف thread اضافه می‌کنیم و ممکن است منابع سیستم تمام شود.

در فصل ۱۷ دیدید که async و await برای چنین موقعیتی مناسب‌اند. هنگام ساخت thread pool به این فکر کنید که اگر async استفاده می‌کردیم، کدام قسمت‌ها عوض می‌شدند.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-similar-interface-for-a-finite-number-of-threads"></a>

#### تعیین سقف تعداد threadها { #creating-a-finite-number-of-threads }

می‌خواهیم کار با pool شبیه روش قبلی باشد تا کدی که از API استفاده می‌کند زیاد عوض نشود. Listing 21-12 رابطی را نشان می‌دهد که برای struct به نام `ThreadPool` در نظر داریم تا جای `thread::spawn` را بگیرد.

<Listing number="21-12" file-name="src/main.rs" caption="رابط موردنظر برای `ThreadPool`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-12/src/main.rs:here}}
```

</Listing>

با `ThreadPool::new` یک pool با تعداد قابل‌تنظیم thread می‌سازیم، اینجا چهار عدد. داخل `for`، فراخوانی `pool.execute` شبیه `thread::spawn` است و برای هر stream یک closure می‌گیرد. باید آن را طوری پیاده کنیم که closure را به یکی از threadهای pool بدهد. کد فعلاً compile نمی‌شود. پیام‌های compiler راهنمای قدم‌های بعدمان هستند.

<!-- Old headings. Do not remove or links may break. -->

<a id="building-the-threadpool-struct-using-compiler-driven-development"></a>

#### ساخت ThreadPool با راهنمایی compiler { #building-threadpool-using-compiler-driven-development }

تغییرهای Listing 21-12 را در _src/main.rs_ بدهید و `cargo check` بزنید. اولین خطا به این شکل است.

```console
{{#include ../listings/ch21-web-server/listing-21-12/output.txt}}
```

خطا می‌گوید `ThreadPool` نداریم. چون پیاده‌سازی‌اش به کار ویژهٔ web server وابسته نیست، کد مربوط به آن را در library crate به نام `hello` می‌گذاریم و برنامهٔ اصلی از آن استفاده می‌کند. بعد می‌شود همین pool را برای کارهای دیگر هم به کار برد.

فایل _src/lib.rs_ را با ساده‌ترین تعریف فعلی `ThreadPool` بسازید.

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/lib.rs}}
```

</Listing>

بعد از library crate، `ThreadPool` را با این تغییر در ابتدای _src/main.rs_ وارد scope کنید.

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/main.rs:here}}
```

</Listing>

هنوز compile نمی‌شود. دوباره بررسی کنیم تا خطای بعدی را بگیریم.

```console
{{#include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/output.txt}}
```

حالا لازم است associated function به نام `new` برای `ThreadPool` داشته باشیم. `new` باید یک پارامتر داشته باشد که `4` می‌پذیرد و یک `ThreadPool` بدهد. ساده‌ترین تعریف ممکن این است.

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/src/lib.rs}}
```

</Listing>

برای `size` از `usize` استفاده کردیم، چون تعداد thread منفی معنی ندارد. ضمن اینکه `4` تعداد عضوهای یک collection خواهد بود و `usize` برای چنین کاربردی مناسب است. در فصل ۳، [بخش typeهای integer][integer-types]<!-- ignore --> این موضوع را دیدید.

دوباره کد را بررسی کنید.

```console
{{#include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/output.txt}}
```

این بار `ThreadPool`، method به نام `execute` ندارد. در [بخش محدود کردن تعداد threadها](#creating-a-finite-number-of-threads)<!-- ignore --> گفتیم interface شبیه `thread::spawn` می‌خواهیم. `execute` باید closure را بگیرد و برای اجرا به یک thread آزاد بدهد.

`execute` روی `ThreadPool` یک closure می‌گیرد. در [بخش بیرون بردن مقدارهای captureشده از closure][moving-out-of-closures]<!-- ignore --> از فصل ۱۳ دیدیم که برای این پارامتر یکی از `Fn`، `FnMut` یا `FnOnce` را می‌نویسیم. چون رفتار موردنظر شبیه `thread::spawn` است، از signature آن در مستندات شروع می‌کنیم.

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

اینجا `F` مهم است. `T` به مقدار برگشتی مربوط است و فعلاً به آن کاری نداریم. `spawn` برای `F`، bound به‌شکل `FnOnce` دارد. برای `execute` هم همین مناسب است، چون closure هر درخواست فقط یک بار روی thread اجرا می‌شود؛ همان Once در `FnOnce`.

`F`، trait bound به نام `Send` و lifetime bound به‌شکل `'static` هم دارد. `Send` اجازه می‌دهد closure از یک thread به دیگری برود. `'static` لازم است چون از قبل نمی‌دانیم thread چقدر طول می‌کشد. حالا `execute` را با generic parameter به‌شکل `F` و همین boundها تعریف می‌کنیم.

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-03-define-execute/src/lib.rs:here}}
```

</Listing>

بعد از `FnOnce` همچنان `()` می‌آید، چون closure پارامتر ندارد و unit یعنی `()` برمی‌گرداند. مثل تعریف function می‌توان return type را ننوشت، ولی حتی بدون پارامتر هم پرانتزها لازم‌اند.

این ساده‌ترین تعریف `execute` است و فعلاً کاری انجام نمی‌دهد. هدف این مرحله فقط compile شدن است. دوباره بررسی کنیم.

```console
{{#include ../listings/ch21-web-server/no-listing-03-define-execute/output.txt}}
```

کد compile می‌شود، ولی اگر `cargo run` بزنید و در مرورگر درخواست بدهید، همان خطاهای ابتدای فصل را می‌بینید. library هنوز closureی را که `execute` می‌گیرد صدا نمی‌زند.

> **نکته** دربارهٔ زبان‌هایی با compiler سخت‌گیر مثل Haskell و Rust گاهی می‌گویند «اگر compile شود، کار می‌کند». همیشه این‌طور نیست. کد ما compile می‌شود، ولی کار موردنظر را هنوز انجام نمی‌دهد. در یک پروژهٔ واقعی، اینجا وقت خوبی برای نوشتن unit test است تا هم compile شدن و هم رفتار را بررسی کنیم.

به این فکر کنید که اگر به‌جای closure قرار بود future اجرا کنیم، چه چیزی فرق می‌کرد.

#### بررسی تعداد threadها در new { #validating-the-number-of-threads-in-new }

هنوز با پارامترهای `new` و `execute` کاری نمی‌کنیم. از بدنهٔ `new` شروع کنیم. `size` را unsigned انتخاب کردیم چون تعداد thread منفی معنی ندارد. صفر هم برای pool کاربردی نیست، ولی یک `usize` معتبر است. پیش از ساخت `ThreadPool` با `assert!` بررسی می‌کنیم `size` بزرگ‌تر از صفر باشد. اگر صفر بود برنامه panic می‌کند. Listing 21-13 این تغییر را دارد.

<Listing number="21-13" file-name="src/lib.rs" caption="panic کردن `ThreadPool::new` وقتی `size` صفر است">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-13/src/lib.rs:here}}
```

</Listing>

با doc comment برای `ThreadPool` مستندات نوشتیم و شرایط panic را جدا مشخص کردیم، مثل فصل ۱۴. `cargo doc --open` بزنید و در مستندات روی struct به نام `ThreadPool` کلیک کنید تا نتیجهٔ `new` را ببینید.

به‌جای `assert!` می‌شد نام `new` را به `build` تغییر دهیم و `Result` بدهیم، مثل `Config::build` در Listing 12-9. اینجا تصمیم گرفتیم pool بدون thread یک خطای غیرقابل‌بازیابی باشد. برای تمرین، یک `build` با signature زیر بنویسید و با `new` مقایسه کنید.

```rust,ignore
pub fn build(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

#### جا برای نگه‌داری threadها { #creating-space-to-store-the-threads }

حالا می‌دانیم تعداد معتبری thread داریم. می‌توانیم آن‌ها را بسازیم و پیش از برگرداندن `ThreadPool` درونش نگه داریم. ولی چطور یک thread را ذخیره کنیم؟ دوباره signature مربوط به `thread::spawn` را ببینید.

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

`spawn` یک `JoinHandle<T>` می‌دهد که `T` نتیجهٔ closure است. ما هم از `JoinHandle` استفاده می‌کنیم. closureها فقط به اتصال پاسخ می‌دهند و چیزی برنمی‌گردانند، پس `T` همان unit یا `()` است.

Listing 21-14، compile می‌شود ولی هنوز thread نمی‌سازد. `ThreadPool` را برای نگه‌داری یک vector از `thread::JoinHandle<()>` آماده کرده‌ایم. ظرفیت vector را `size` گذاشته‌ایم و `for` را برای ساختن threadها داریم. در پایان `ThreadPool` را با همان vector برمی‌گردانیم.

<Listing number="21-14" file-name="src/lib.rs" caption="ساخت vector در `ThreadPool` برای نگه‌داری handleهای thread">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-14/src/lib.rs:here}}
```

</Listing>

در library crate، مسیر `std::thread` را وارد scope کردیم تا به `thread::JoinHandle` به‌عنوان type عضوهای vector در `ThreadPool` دسترسی داشته باشیم.

پس از دریافت اندازهٔ معتبر، vector تازه‌ای با ظرفیت `size` می‌سازیم. `with_capacity` مثل `Vec::new` یک vector خالی می‌دهد، ولی از قبل برای آن جا می‌گیرد. چون تعداد عضوها از اول معلوم است، این شکل کمی کارآمدتر است و نیازی نیست مثل `Vec::new` با اضافه شدن عضوها ظرفیت را دوباره افزایش دهیم.

`cargo check` این بار باید موفق شود.

<!-- Old headings. Do not remove or links may break. -->
<a id ="a-worker-struct-responsible-for-sending-code-from-the-threadpool-to-a-thread"></a>

#### فرستادن کار از ThreadPool به thread { #sending-code-from-the-threadpool-to-a-thread }

در `for` در Listing 21-14 یک comment دربارهٔ ساخت thread گذاشتیم. `thread::spawn`، کدی را می‌گیرد که از همان شروع در thread اجرا می‌شود. ولی ما اول thread می‌سازیم و می‌خواهیم تا رسیدن کدی که بعداً می‌فرستیم منتظر بماند. استاندارد threadها این رفتار را آماده ندارد و باید خودمان آن را بسازیم.

یک data structure بین `ThreadPool` و thread قرار می‌دهیم که این رفتار را مدیریت کند. نامش را _Worker_ می‌گذاریم. `Worker` کار آماده را می‌گیرد و در thread خودش اجرا می‌کند.

آشپزخانهٔ رستوران را تصور کنید. کارکنان منتظر سفارش می‌مانند، بعد هر کس یکی را برمی‌دارد و انجامش می‌دهد.

به‌جای vector از `JoinHandle<()>`، نمونه‌های struct به نام `Worker` را نگه می‌داریم. هر `Worker` یک `JoinHandle<()>` دارد. می‌خواهیم closure را به thread از قبل ساخته‌شده برسانیم و برای log یا debug هم به هر `Worker` یک `id` بدهیم.

اول `Worker` را آماده می‌کنیم، بعد فرستادن closure به thread را اضافه می‌کنیم. برای ساخت `ThreadPool` این چهار قدم را داریم.

1. struct به نام `Worker` با یک `id` و یک `JoinHandle<()>` تعریف کنید.
2. در `ThreadPool`، vector از `Worker` نگه دارید.
3. برای `Worker::new` یک `id` بگیرید، با closure خالی یک thread راه بیندازید و `Worker` را با `id` و handle برگردانید.
4. در `ThreadPool::new` از شمارندهٔ `for` برای `id` استفاده کنید، `Worker` را بسازید و در vector بگذارید.

اگر دوست دارید تمرین کنید، پیش از دیدن کد Listing 21-15 این تغییرها را خودتان پیاده کنید.

Listing 21-15 یکی از روش‌های انجام همان تغییرهاست.

<Listing number="21-15" file-name="src/lib.rs" caption="نگه‌داری `Worker` در `ThreadPool` به‌جای thread به‌شکل مستقیم">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-15/src/lib.rs:here}}
```

</Listing>

نام field را از `threads` به `workers` عوض کردیم، چون به‌جای `JoinHandle<()>`، مقدار `Worker` دارد. شمارندهٔ `for` را به `Worker::new` می‌دهیم و هر `Worker` تازه را در `workers` می‌گذاریم.

کد بیرونی مثل server در _src/main.rs_ لازم نیست بداند `ThreadPool` از `Worker` استفاده می‌کند. پس خود struct و function به نام `new` را private می‌کنیم. `Worker::new`، `id` ورودی را می‌گیرد و `JoinHandle<()>` حاصل از ساخت thread با closure خالی را نگه می‌دارد.

> **نکته** اگر سیستم‌عامل به‌اندازهٔ کافی منابع نداشته باشد، `thread::spawn`، panic می‌کند. حتی اگر بعضی threadها ساخته شده باشند، تمام server ممکن است متوقف شود. برای نمونه ساده مشکلی ندارد. در production بهتر است از [`std::thread::Builder`][builder]<!-- ignore --> و method به نام [`spawn`][builder-spawn]<!-- ignore --> که `Result` می‌دهد استفاده کنید.

این کد compile می‌شود و همان تعداد `Worker` را که به `ThreadPool::new` داده‌ایم نگه می‌دارد. هنوز closure ورودی `execute` اجرا نمی‌شود. حالا به آن می‌رسیم.

#### فرستادن درخواست‌ها با channel { #sending-requests-to-threads-via-channels }

closureهایی که به `thread::spawn` می‌دهیم خالی‌اند. closure واقعی در `execute` به دستمان می‌رسد، ولی `thread::spawn` هنگام ساخت هر `Worker` به یک closure برای اجرا نیاز دارد.

می‌خواهیم `Worker`، کد موردنیاز را از queue در `ThreadPool` بگیرد و در thread خود اجرا کند.

در فصل ۱۶ از channel برای ارتباط threadها استفاده کردیم. اینجا هم channel نقش queue کارها را دارد. `execute` یک کار را از `ThreadPool` می‌فرستد تا یکی از `Worker`ها در thread خودش انجام دهد.

1. `ThreadPool` یک channel می‌سازد و sender را نگه می‌دارد.
2. هر `Worker` به receiver دسترسی دارد.
3. یک `Job` برای نگه‌داری closureهایی که می‌فرستیم تعریف می‌کنیم.
4. `execute` کار را با sender می‌فرستد.
5. `Worker` در thread خودش از receiver کار می‌گیرد و closure هر کار را اجرا می‌کند.

مثل Listing 21-16، channel را در `ThreadPool::new` می‌سازیم و sender را در `ThreadPool` نگه می‌داریم. struct به نام `Job` فعلاً خالی است و type پیام ارسالی خواهد بود.

<Listing number="21-16" file-name="src/lib.rs" caption="نگه‌داری sender مربوط به channel برای فرستادن `Job`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-16/src/lib.rs:here}}
```

</Listing>

در `ThreadPool::new`، channel تازه ساختیم و sender را در pool گذاشتیم. این کد compile می‌شود.

حالا سعی کنیم receiver را موقع ساخت pool به هر `Worker` بدهیم. چون در thread مربوط به `Worker` به آن نیاز داریم، داخل closure از پارامتر `receiver` استفاده می‌کنیم. Listing 21-17 فعلاً compile نمی‌شود.

<Listing number="21-17" file-name="src/lib.rs" caption="فرستادن receiver به هر `Worker`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-17/src/lib.rs:here}}
```

</Listing>

دو تغییر کوچک داریم. receiver را به `Worker::new` می‌دهیم و از آن درون closure استفاده می‌کنیم.

بررسی کد این خطا را می‌دهد.

```console
{{#include ../listings/ch21-web-server/listing-21-17/output.txt}}
```

کد سعی می‌کند `receiver` را به چند `Worker` بدهد. در فصل ۱۶ دیدید که channel استاندارد Rust می‌تواند چند _producer_ ولی فقط یک _consumer_ داشته باشد. نمی‌توانیم گیرنده را clone کنیم. هدف ما هم پخش چندبارهٔ پیام نیست. یک queue مشترک می‌خواهیم که هر پیام فقط یک بار پردازش شود.

برداشتن کار از queue، وضعیت `receiver` را تغییر می‌دهد. اگر threadها آن را بدون هماهنگی به اشتراک بگذارند ممکن است race رخ دهد، مثل مثال‌های فصل ۱۶.

برای به اشتراک گذاشتن ownership و اجازهٔ تغییر امن میان چند thread، در فصل ۱۶ از `Arc<Mutex<T>>` استفاده کردیم. `Arc` می‌گذارد چند `Worker` مالک مشترک receiver باشند و `Mutex` تضمین می‌کند فقط یکی از آن‌ها در هر لحظه کار بعدی را بگیرد. Listing 21-18 تغییرها را نشان می‌دهد.

<Listing number="21-18" file-name="src/lib.rs" caption="اشتراک receiver بین `Worker`ها با `Arc` و `Mutex`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-18/src/lib.rs:here}}
```

</Listing>

در `ThreadPool::new`، receiver را در `Arc` و `Mutex` می‌گذاریم. برای هر `Worker` تازه، فقط `Arc` را clone می‌کنیم تا reference count زیاد شود و همهٔ workerها در ownership receiver سهیم باشند.

با این تغییر کد compile می‌شود.

#### پیاده‌سازی method به نام execute { #implementing-the-execute-method }

حالا `execute` روی `ThreadPool` را کامل می‌کنیم. `Job` را هم از struct به type alias برای trait object عوض می‌کنیم تا همان closure ورودی را نگه دارد. در [بخش type alias][type-aliases]<!-- ignore --> از فصل ۲۰ دیدید چطور با alias، type بلند را کوتاه می‌کنیم. Listing 21-19 را ببینید.

<Listing number="21-19" file-name="src/lib.rs" caption="تعریف `Job` به‌عنوان alias برای `Box` حامل closure و فرستادن کار از channel">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-19/src/lib.rs:here}}
```

</Listing>

وقتی `execute` یک closure گرفت، از آن `Job` می‌سازیم و با sender می‌فرستیم. اگر `send` خطا بدهد `unwrap` اجرا را متوقف می‌کند. مثلاً اگر همهٔ threadها بسته شوند، دیگر receiver پیام نمی‌گیرد. در این مرحله هنوز راهی برای بستن آن‌ها نداریم و تا وقتی pool زنده است به کار ادامه می‌دهند. دلیل `unwrap` این است که ما می‌دانیم این وضعیت فعلاً رخ نمی‌دهد، ولی compiler آن را نمی‌داند.

هنوز تمام نشده. closure ورودی `thread::spawn` فقط به receiver اشاره می‌کند. باید در طول عمر worker، کار بگیرد و هر کار را همان موقع اجرا کند. تغییر Listing 21-20 را در `Worker::new` بدهید.

<Listing number="21-20" file-name="src/lib.rs" caption="گرفتن و اجرای کارها در thread مربوط به `Worker`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-20/src/lib.rs:here}}
```

</Listing>

اول `lock` را روی `receiver` صدا می‌زنیم تا mutex را بگیریم و با `unwrap` در صورت خطا panic می‌کنیم. اگر thread دیگری هنگام نگه داشتن lock دچار panic شده باشد، mutex ممکن است _poisoned_ باشد. در این وضعیت توقف thread مناسب است. می‌توانید `unwrap` را با `expect` و پیام واضح عوض کنید.

وقتی lock گرفتیم، با `recv` از channel یک `Job` می‌گیریم. آخرین `unwrap` خطایی را می‌گیرد که مثلاً با بسته شدن سمت sender رخ می‌دهد، همان‌طور که `send` هنگام بسته شدن receiver می‌تواند `Err` بدهد.

`recv` یک فراخوانی blocking است. اگر کار نرسیده باشد، thread فعلی صبر می‌کند. `Mutex<T>` تضمین می‌کند در هر لحظه فقط یک thread از `Worker` سراغ receiver برود.

thread pool حالا کار می‌کند. با `cargo run` اجرا و چند درخواست را امتحان کنید.

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-20
cargo run
make some requests to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
warning: field `workers` is never read
 --> src/lib.rs:7:5
  |
6 | pub struct ThreadPool {
  |            ---------- field in this struct
7 |     workers: Vec<Worker>,
  |     ^^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: fields `id` and `thread` are never read
  --> src/lib.rs:48:5
   |
47 | struct Worker {
   |        ------ fields in this struct
48 |     id: usize,
   |     ^^
49 |     thread: thread::JoinHandle<()>,
   |     ^^^^^^

warning: `hello` (lib) generated 2 warnings
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 4.91s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
```

حالا thread pool اتصال‌ها را concurrent پردازش می‌کند. برای هر درخواست thread تازه نمی‌سازیم و حداکثر چهار worker داریم. وقتی یک worker مشغول _/sleep_ است، worker دیگر می‌تواند به درخواست دیگری جواب بدهد.

> **نکته** اگر _/sleep_ را هم‌زمان در چند پنجره باز کنید، شاید پاسخ‌ها هر پنج ثانیه یکی‌یکی برسند. بعضی مرورگرها برای caching درخواست‌های یکسان را پشت‌سرهم اجرا می‌کنند. این رفتار از server ما نیست.

فکر کنید اگر در Listingهای 21-18 تا 21-20 به‌جای closure، future برای کار داشتیم، چه typeها یا signatureهایی تغییر می‌کردند و چه قسمت‌هایی می‌ماندند.

در فصل‌های ۱۷ و ۱۹ با loop از نوع `while let` آشنا شدید. شاید بپرسید چرا کد `Worker` را مثل Listing 21-21 ننوشتیم.

<Listing number="21-21" file-name="src/lib.rs" caption="پیاده‌سازی جایگزین `Worker::new` با `while let`">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-21/src/lib.rs:here}}
```

</Listing>

این کد compile و اجرا می‌شود، ولی درخواست کند دوباره مانع بقیه می‌شود. دقت کنید `Mutex`، method عمومی `unlock` ندارد. گرفتن و آزاد کردن lock به مدت اعتبار `MutexGuard<T>` بستگی دارد که از `LockResult<MutexGuard<T>>` برگشتی از `lock` می‌گیریم. borrow checker هنگام compile تضمین می‌کند بدون guard به دادهٔ محافظت‌شده دست نزنیم. اگر حواسمان به طول عمر guard نباشد، ممکن است lock بیشتر از حد لازم نگه داشته شود.

در Listing 21-20، statement به‌شکل `let job = receiver.lock().unwrap().recv().unwrap();` درست کار می‌کند. مقدارهای موقت سمت راست در پایان `let`، drop می‌شوند. ولی در `while let` و نیز `if let` و `match`، مقدارهای موقت ممکن است تا پایان block مربوط بمانند. در Listing 21-21 هنگام اجرای `job()` هنوز lock داریم، پس بقیهٔ `Worker`ها نمی‌توانند کار بگیرند.

[type-aliases]: ch20-03-advanced-types.html#type-synonyms-and-type-aliases
[integer-types]: ch03-02-data-types.html#integer-types
[moving-out-of-closures]: ch13-01-closures.html#moving-captured-values-out-of-closures
[builder]: https://doc.rust-lang.org/std/thread/struct.Builder.html
[builder-spawn]: https://doc.rust-lang.org/std/thread/struct.Builder.html#method.spawn
