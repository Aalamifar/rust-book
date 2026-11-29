<!-- Old headings. Do not remove or links may break. -->

<a id="streams"></a>

## Stream: دنباله‌ای از futureها { #streams-futures-in-sequence }

در بخش [«انتقال پیام»][17-02-messages]<!-- ignore -->با گیرندهٔ channel به صورت async کار کردیم. method به نام `recv` به مرور دنباله‌ای از آیتم‌ها تولید می‌کند. این نمونه‌ای از الگویی کلی‌تر به نام _stream_ است. چیزهای زیادی را می‌توان به شکل stream بیان کرد. مثلاً آیتم‌هایی که به‌مرور در یک صف آماده می‌شوند، قطعه‌هایی از فایل که یکی‌یکی می‌خوانیم چون کل داده در حافظه جا نمی‌شود و داده‌هایی که به‌تدریج از شبکه می‌رسند. چون آیتم‌های stream به صورت async آماده می‌شوند، می‌توانیم آن‌ها را در کنار futureهای دیگر به کار ببریم و ترکیب کنیم. مثلاً می‌شود رویدادها را گروهی پردازش کرد تا بیش از حد شبکه را صدا نزنیم، برای دنباله‌ای از کارهای طولانی timeout گذاشت یا نرخ پردازش رویدادهای UI را محدود کرد تا کار بیهوده انجام نشود.

در فصل ۱۳، در بخش [«trait به نام Iterator و method به نام `next`»][iterator-trait]<!--
ignore -->هم دنباله‌ای از آیتم‌ها دیدیم. iterator با گیرندهٔ channel از نوع async دو تفاوت دارد. اولی زمان است. iterator به صورت synchronous کار می‌کند و channel receiver به صورت asynchronous. دومی API است. در کار مستقیم با `Iterator`، method معمولی `next` را صدا می‌زنیم. اما در stream به نام `trpl::Receiver`، method غیرهمگام `recv` را صدا می‌زدیم. بقیهٔ APIها به هم شبیه‌اند و این تصادفی نیست. stream شبیه iteration به صورت غیرهمگام است. `trpl::Receiver` مخصوص انتظار برای دریافت پیام است، ولی API عمومی stream کاربرد گسترده‌تری دارد. مثل `Iterator` آیتم بعدی را می‌دهد، اما به صورت async.

این شباهت در Rust به ما اجازه می‌دهد از هر iterator یک stream بسازیم. مثل iterator، با فراخوانی `next` با stream کار می‌کنیم، ولی بعد باید با `await` منتظر نتیجه بمانیم. نمونهٔ ۱۷-۲۱ این شکل را نشان می‌دهد، هرچند هنوز compile نمی‌شود.

<Listing number="17-21" caption="ساخت stream از iterator و چاپ مقدارهای آن" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-21/src/main.rs:stream}}
```

</Listing>

با arrayی از اعداد شروع می‌کنیم و آن را به iterator تبدیل می‌کنیم. بعد با `map` همهٔ مقدارها را دو برابر می‌کنیم. با `trpl::stream_from_iter`، iterator به stream تبدیل می‌شود. در پایان با loop به شکل `while let`، آیتم‌ها را به محض رسیدن پردازش می‌کنیم.

وقتی کد را اجرا کنیم، compiler آن را رد می‌کند و می‌گوید method به نام `next` در دسترس نیست:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-21
cargo build
copy only the error output
-->

```text
error[E0599]: no method named `next` found for struct `tokio_stream::iter::Iter` in the current scope
  --> src/main.rs:10:40
   |
10 |         while let Some(value) = stream.next().await {
   |                                        ^^^^
   |
   = help: items from traits can only be used if the trait is in scope
help: the following traits which provide `next` are implemented but not in scope; perhaps you want to import one of them
   |
1  + use crate::trpl::StreamExt;
   |
1  + use futures_util::stream::stream::StreamExt;
   |
1  + use std::iter::Iterator;
   |
1  + use std::str::pattern::Searcher;
   |
help: there is a method `try_next` with a similar name
   |
10 |         while let Some(value) = stream.try_next().await {
   |                                        ~~~~~~~~
```

خروجی توضیح می‌دهد که برای استفاده از `next` باید trait مربوط به آن را در scope بیاوریم. ممکن است انتظار داشته باشید این trait همان `Stream` باشد، ولی در واقع `StreamExt` است. `Ext` مخفف _extension_ است و در Rust معمولاً از این الگو برای گسترش یک trait با کمک traitی دیگر استفاده می‌کنند.

trait به نام `Stream` یک interface سطح‌پایین تعریف می‌کند که عملاً `Iterator` و `Future` را کنار هم می‌آورد. `StreamExt` روی `Stream` مجموعه‌ای API سطح بالاتر می‌دهد، از جمله method به نام `next` و methodهای کمکی مشابه `Iterator`. `Stream` و `StreamExt` هنوز در standard library نیستند، ولی بیشتر crateهای اکوسیستم Rust تعریف‌های مشابهی دارند.

برای رفع خطای compiler در نمونهٔ ۱۷-۲۲ با `use`، مورد `trpl::StreamExt` را وارد scope می‌کنیم.

<Listing number="17-22" caption="استفادهٔ موفق از iterator به عنوان پایهٔ stream" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-22/src/main.rs:all}}
```

</Listing>

با کنار هم گذاشتن این بخش‌ها، کد همان‌طور که می‌خواهیم کار می‌کند. حالا که `StreamExt` در scope است، مثل iterator می‌توانیم همهٔ methodهای کمکی آن را هم به کار ببریم.

{{#quiz ../quizzes/async-04-streams.toml}}

[17-02-messages]: ch17-02-concurrency-with-async.html#message-passing
[iterator-trait]: ch13-02-iterators.html#the-iterator-trait-and-the-next-method
