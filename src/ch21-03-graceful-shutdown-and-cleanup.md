## خاموش کردن برنامه و آزاد کردن منابع { #graceful-shutdown-and-cleanup }

کد Listing 21-20 با thread pool به چند درخواست رسیدگی می‌کند. در عوض دربارهٔ fieldهای `workers`، `id` و `thread` که مستقیم استفاده نشده‌اند warning می‌گیریم. هنوز برای پاک‌سازی کاری نکرده‌ایم. اگر با <kbd>ctrl</kbd>-<kbd>C</kbd>، thread اصلی را قطع کنیم، دیگر threadها همان لحظه می‌ایستند، حتی اگر وسط پاسخ به یک درخواست باشند.

می‌خواهیم با پیاده‌سازی trait به نام `Drop` روی هر thread، `join` بزنیم تا کار فعلی‌اش را تمام کند. بعد روشی اضافه می‌کنیم که threadها کار تازه قبول نکنند و بسته شوند. برای دیدن نتیجه، server را طوری تغییر می‌دهیم که فقط دو درخواست بگیرد و بعد thread pool را به‌شکل مرتب ببندد.

هیچ‌کدام از این تغییرها بخش اجرای closure را دست نمی‌زند. اگر thread pool را برای async runtime به کار می‌بردیم هم روند کلی پاک‌سازی همین بود.

### پیاده‌سازی trait به نام Drop برای ThreadPool { #implementing-the-drop-trait-on-threadpool }

با `Drop` شروع می‌کنیم. وقتی pool از scope خارج شد، باید منتظر همهٔ threadها بمانیم تا کارشان تمام شود. Listing 21-22 اولین تلاش است و هنوز compile نمی‌شود.

<Listing number="21-22" file-name="src/lib.rs" caption="انتظار برای پایان هر thread وقتی pool از scope بیرون می‌رود">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-22/src/lib.rs:here}}
```

</Listing>

روی `workers` پیمایش می‌کنیم. چون `self` یک mutable reference است و باید `worker` را هم تغییر دهیم، `&mut` به کار می‌بریم. برای هر `worker`، پیام پایان کار چاپ می‌کنیم و `join` را روی thread مربوط به آن `Worker` فراخوانی می‌کنیم. اگر `join` خطا بدهد، فعلاً `unwrap`، panic می‌کند و خاموش شدن مرتب انجام نمی‌شود.

هنگام compile این خطا را می‌گیریم.

```console
{{#include ../listings/ch21-web-server/listing-21-22/output.txt}}
```

`join`، ownership را می‌گیرد ولی فقط یک mutable borrow از `worker` داریم. باید handle مربوط به `thread` را از `Worker` بیرون move کنیم. مثل Listing 18-15 می‌توانیم یک `Option<thread::JoinHandle<()>>` نگه داریم و با `take` مقدار `Some` را بیرون بیاوریم و `None` بگذاریم. به این شکل، `Worker` فعال یک `Some` در `thread` دارد و هنگام پاک‌سازی آن را با `None` عوض می‌کنیم.

مشکل این است که این حالت فقط هنگام drop کردن `Worker` رخ می‌دهد، ولی از آن به بعد هر بار به `worker.thread` دست بزنیم باید با `Option<thread::JoinHandle<()>>` کار کنیم. `Option` در Rust رایج است. بااین‌حال اگر مقداری عملاً همیشه حاضر است و فقط برای دور زدن یک محدودیت آن را در `Option` می‌گذارید، دنبال راه خواناتر و کم‌خطاتری هم بگردید.

اینجا راه بهتر، method به نام `Vec::drain` است. یک range می‌گیرد تا تعیین کند کدام عضوها حذف شوند و iterator همان عضوها را می‌دهد. range به‌شکل `..` همهٔ مقدارها را بیرون می‌آورد.

پس پیاده‌سازی `drop` برای `ThreadPool` را این‌طور تغییر دهید.

<Listing file-name="src/lib.rs">

```rust
{{#rustdoc_include ../listings/ch21-web-server/no-listing-04-update-drop-definition/src/lib.rs:here}}
```

</Listing>

خطای compiler رفع می‌شود و لازم نیست جای دیگری را عوض کنیم. دقت کنید `drop` ممکن است وقتی برنامه مشغول panic است اجرا شود. در آن صورت `unwrap` ممکن است panic دومی ایجاد کند و برنامه پیش از پایان پاک‌سازی فوراً متوقف شود. برای نمونهٔ آموزشی قابل‌قبول است، ولی برای production مناسب نیست.

### خبر دادن به threadها برای پایان انتظار { #signaling-to-the-threads-to-stop-listening-for-jobs }

با این تغییرها کد بدون warning، compile می‌شود، ولی رفتار هنوز درست نیست. closure در threadهای `Worker` با `loop` بی‌وقفه دنبال کار است. `join` فقط منتظر پایان thread می‌ماند و خودش thread را متوقف نمی‌کند. اگر pool را با `drop` فعلی رها کنیم، thread اصلی برای پایان اولین worker تا ابد منتظر می‌ماند.

برای رفع مشکل، هم `drop` در `ThreadPool` را تغییر می‌دهیم و هم loop مربوط به `Worker` را.

اول `sender` را پیش از انتظار برای threadها صریحاً drop می‌کنیم. Listing 21-23 تغییر را نشان می‌دهد. این بار به `Option` نیاز داریم تا با `Option::take`، `sender` را از `ThreadPool` بیرون move کنیم.

<Listing number="21-23" file-name="src/lib.rs" caption="drop کردن `sender` پیش از `join` روی threadهای `Worker`">

```rust,noplayground,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-23/src/lib.rs:here}}
```

</Listing>

با drop شدن `sender`، channel بسته می‌شود و دیگر پیامی نمی‌رسد. بعد از تخلیهٔ کارهای صف، `recv` در loop مربوط به `Worker` خطا می‌دهد. در Listing 21-24، در این حالت از loop بیرون می‌آییم. این‌طور وقتی `ThreadPool` در `drop` برای threadها `join` می‌زند، هر کدام فرصت پایان عادی دارند.

<Listing number="21-24" file-name="src/lib.rs" caption="خروج از loop هنگام خطای `recv`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-24/src/lib.rs:here}}
```

</Listing>

برای امتحان، `main` را مثل Listing 21-25 طوری عوض کنید که فقط دو درخواست بپذیرد و بعد server را مرتب ببندد.

<Listing number="21-25" file-name="src/main.rs" caption="بستن server با خروج از loop بعد از پاسخ به دو درخواست">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/listing-21-25/src/main.rs:here}}
```

</Listing>

یک web server واقعی بعد از دو درخواست خاموش نمی‌شود. این محدودیت فقط برای آزمایش خاموش شدن و پاک‌سازی است.

method به نام `take` در `Iterator` قرار دارد و پیمایش را به حداکثر دو عضو اول محدود می‌کند. در پایان `main`، `ThreadPool` از scope خارج می‌شود و `drop` اجرا می‌شود.

با `cargo run` آغاز کنید و سه درخواست بدهید. سومی باید خطا بگیرد. خروجی terminal شبیه نمونهٔ زیر است.

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-25
cargo run
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
third request will error because server will have shut down
copy output below
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.41s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Shutting down.
Shutting down worker 0
Worker 3 got a job; executing.
Worker 1 disconnected; shutting down.
Worker 2 disconnected; shutting down.
Worker 3 disconnected; shutting down.
Worker 0 disconnected; shutting down.
Shutting down worker 1
Shutting down worker 2
Shutting down worker 3
```

ترتیب شناسه‌ها و پیام‌های `Worker` ممکن است فرق کند. در نمونه، workerهای ۰ و ۳ دو کار اول را گرفته‌اند. server بعد از اتصال دوم، اتصال تازه قبول نمی‌کند و `Drop` روی `ThreadPool` حتی قبل از شروع کار `Worker 3` وارد عمل می‌شود. drop شدن `sender`، channel را برای همه می‌بندد. هر `Worker` هنگام قطع شدن پیام می‌دهد و pool با `join` منتظر اتمام thread می‌ماند.

در همین اجرای نمونه، بعد از drop کردن `sender` و پیش از رسیدن خطا به workerها، تلاش کردیم `Worker 0` را join کنیم. چون `Worker 0` هنوز از `recv` خطا نگرفته بود، thread اصلی منتظر ماند. در همین فاصله `Worker 3` کارش را گرفت و بعد همهٔ threadها خطا دریافت کردند. پس از پایان `Worker 0`، thread اصلی منتظر بقیه ماند. آن‌ها هم از loop بیرون آمده و تمام شده بودند.

تبریک! پروژه کامل شد. یک web server ساده با thread pool داریم که درخواست‌ها را concurrent پاسخ می‌دهد و هنگام خاموش شدن همهٔ threadها را مرتب جمع می‌کند.

برای مراجعه، این کد کامل برنامه است.

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/main.rs}}
```

</Listing>

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/lib.rs}}
```

</Listing>

اگر بخواهید پروژه را ادامه دهید، چند ایده دارید.

- مستندات `ThreadPool` و methodهای عمومی آن را کامل‌تر کنید.
- برای رفتار library، test بنویسید.
- به‌جای `unwrap`، error handling مطمئن‌تری اضافه کنید.
- از `ThreadPool` برای کاری غیر از پاسخ دادن به web request استفاده کنید.
- از [crates.io](https://crates.io/) یک crate مربوط به thread pool پیدا کنید، همین server را با آن بسازید و API و رفتار آن در برابر خطا را با نسخهٔ خودمان مقایسه کنید.

## جمع‌بندی { #summary }

به پایان کتاب رسیدید. ممنون که در این مسیر یادگیری Rust همراه بودید. حالا می‌توانید پروژهٔ Rust خودتان را بسازید و در پروژه‌های دیگران مشارکت کنید. جامعهٔ Rust هم از پرسش‌های تازه استقبال می‌کند و برای حل مسئله‌های بعدی می‌توانید از تجربهٔ دیگران کمک بگیرید.
