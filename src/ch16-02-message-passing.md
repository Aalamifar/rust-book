<!-- Old headings. Do not remove or links may break. -->

<a id="using-message-passing-to-transfer-data-between-threads"></a>

## انتقال داده بین threadها با message passing { #transfer-data-between-threads-with-message-passing }

یکی از روش‌های رایج برای concurrency ایمن، message passing است. threadها یا actorها با پیام‌هایی که داده درونشان است با هم ارتباط می‌گیرند. [مستندات Go](https://golang.org/doc/effective_go.html#concurrency) ایده را این‌طور بیان می‌کند: «از حافظهٔ مشترک برای ارتباط استفاده نکنید. با ارتباط، حافظه را به اشتراک بگذارید.»

standard library در Rust برای فرستادن پیام، channel را فراهم می‌کند. _channel_ راهی برای فرستادن داده از یک thread به thread دیگر است.

channel را مثل آبراهی تصور کنید که آب در آن در یک جهت می‌رود، مثلاً یک رودخانه. اگر یک اردک پلاستیکی در رودخانه بگذارید، جریان آن را تا انتهای آبراه می‌برد.

channel دو سر دارد: transmitter و receiver. transmitter جایی بالادست است که اردک را در آب می‌گذارید. receiver جایی پایین‌دست است که اردک به آن می‌رسد. بخشی از کد method مربوط به transmitter را با داده‌ای که می‌خواهد بفرستد صدا می‌زند. بخش دیگر در سمت receiver رسیدن پیام‌ها را بررسی می‌کند. اگر طرف ارسال یا دریافت drop شود، می‌گوییم channel بسته شده است.

می‌خواهیم برنامه‌ای بسازیم که یک thread در آن مقدار بسازد و از channel بفرستد، و thread دیگر مقدارها را بگیرد و چاپ کند. برای نشان دادن روش کار، مقدارهای ساده‌ای می‌فرستیم. بعداً می‌توانید هر جا چند thread نیاز به ارتباط دارند از channel استفاده کنید. مثلاً در یک سیستم گفت‌وگو یا در محاسبه‌ای که هر thread بخشی را انجام می‌دهد و نتیجه را به یک thread دیگر برای جمع‌بندی می‌فرستد.

در Listing 16-6 ابتدا یک channel می‌سازیم، ولی هنوز از آن استفاده نمی‌کنیم. این کد فعلاً compile نمی‌شود، چون Rust نمی‌داند چه typeی قرار است از channel بفرستیم.

<Listing number="16-6" file-name="src/main.rs" caption="ساختن channel و قرار دادن دو سر آن در `tx` و `rx`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-06/src/main.rs}}
```

</Listing>

با function به نام `mpsc::channel` یک channel می‌سازیم. `mpsc` مخفف _multiple producer, single consumer_ است. یعنی پیاده‌سازی standard library در Rust اجازه می‌دهد چند فرستنده مقدار تولید کنند، اما فقط یک گیرنده آن‌ها را می‌گیرد. تصور کنید چند جوی به یک رودخانهٔ بزرگ می‌ریزند. هر چیزی که از یکی از جوی‌ها بفرستید در نهایت به همان رود می‌رسد. اول با یک producer شروع می‌کنیم و بعد چند producer اضافه می‌کنیم.

`mpsc::channel` یک tuple برمی‌گرداند. عضو اول همان transmitter یا سمت ارسال است و عضو دوم receiver یا سمت دریافت. `tx` و `rx` در زمینه‌های مختلف مخفف رایج _transmitter_ و _receiver_ هستند. ما هم برای روشن بودن نقش هر سر از همین نام‌ها استفاده می‌کنیم. در statement به‌شکل `let`، با یک pattern اعضای tuple را جدا می‌کنیم. در فصل ۱۹ دربارهٔ pattern در `let` و destructuring بیشتر می‌خوانید. فعلاً این روش راه ساده‌ای برای گرفتن اعضای tuple برگشتی `mpsc::channel` است.

سمت ارسال را به یک thread تازه می‌بریم تا thread تازه با فرستادن یک string با thread اصلی ارتباط بگیرد. Listing 16-7 این کار را نشان می‌دهد. شبیه گذاشتن اردک در بالادست رودخانه یا فرستادن پیام گفت‌وگو از یک thread به thread دیگر است.

<Listing number="16-7" file-name="src/main.rs" caption='انتقال `tx` به یک thread تازه و فرستادن `"hi"`'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-07/src/main.rs}}
```

</Listing>

باز هم با `thread::spawn` یک thread تازه می‌سازیم. بعد با `move`، `tx` را به closure می‌بریم تا thread تازه مالک `tx` باشد. برای فرستادن پیام از channel، آن thread باید مالک transmitter باشد.

method به نام `send` روی transmitter مقداری را که می‌خواهیم بفرستیم می‌گیرد و `Result<T, E>` برمی‌گرداند. اگر receiver قبلاً drop شده باشد و جایی برای فرستادن مقدار نمانده باشد، `send` خطا می‌دهد. در این مثال برای panic در صورت خطا `unwrap` می‌زنیم. در برنامهٔ واقعی، خطا را مدیریت می‌کنیم. برای مرور روش‌ها به فصل ۹ برگردید.

در Listing 16-8، thread اصلی مقدار را از receiver می‌گیرد. این کار مثل بیرون آوردن اردک در پایین‌دست رودخانه یا دریافت پیام گفت‌وگوست.

<Listing number="16-8" file-name="src/main.rs" caption='گرفتن مقدار `"hi"` در thread اصلی و چاپ آن'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-08/src/main.rs}}
```

</Listing>

receiver دو method دارد: `recv` و `try_recv`. `recv` کوتاه‌شدهٔ _receive_ است. thread اصلی را متوقف می‌کند و منتظر می‌ماند تا مقداری از channel برسد. وقتی مقدار برسد، آن را در `Result<T, E>` برمی‌گرداند. وقتی سمت ارسال بسته شود، `recv` خطا می‌دهد تا بدانیم مقدار دیگری نمی‌رسد.

`try_recv` منتظر نمی‌ماند. همان لحظه یک `Result<T, E>` می‌دهد. اگر پیام باشد، `Ok` همراه پیام برمی‌گرداند. اگر نباشد، `Err` می‌دهد. این روش وقتی مناسب است که thread در مدت انتظار کار دیگری هم دارد. مثلاً می‌توانیم در یک loop هر چند وقت `try_recv` را صدا بزنیم، پیام موجود را پردازش کنیم و وقتی پیامی نیست، تا بررسی بعد کمی کار دیگر انجام دهیم.

اینجا برای سادگی از `recv` استفاده کردیم. thread اصلی کار دیگری جز منتظر ماندن برای پیام ندارد، پس blocking مشکلی ایجاد نمی‌کند.

وقتی Listing 16-8 را اجرا کنیم، thread اصلی این مقدار را چاپ می‌کند.

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
```

همان نتیجه‌ای که می‌خواستیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="channels-and-ownership-transference"></a>

### انتقال ownership از راه channel { #transferring-ownership-through-channels }

قواعد ownership موقع فرستادن پیام به ایمن نگه داشتن کد concurrent کمک می‌کنند. توجه به ownership در سراسر برنامه، این‌جور خطاها را زود پیدا می‌کند. برای دیدن رابطهٔ channel و ownership، در thread تازه _بعد از فرستادن_ `val` دوباره از آن استفاده می‌کنیم. Listing 16-9 را compile کنید تا ببینید چرا این کار مجاز نیست.

<Listing number="16-9" file-name="src/main.rs" caption="تلاش برای استفاده از `val` بعد از فرستادن آن از channel">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-09/src/main.rs}}
```

</Listing>

بعد از فرستادن `val` با `tx.send`، می‌خواهیم آن را چاپ کنیم. اگر این کار مجاز بود، thread گیرنده ممکن بود قبل از استفادهٔ دوبارهٔ ما مقدار را تغییر دهد یا drop کند. تغییر یا ناپدید شدن داده می‌توانست به خطا یا نتیجهٔ غیرمنتظره منجر شود. Rust موقع compile کردن Listing 16-9 این خطا را می‌دهد.

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-09/output.txt}}
```

خطای concurrency در compile time معلوم شد. `send` مالکیت parameter را می‌گیرد و هنگام انتقال، receiver مالک مقدار می‌شود. بنابراین نمی‌توانیم به‌اشتباه بعد از ارسال دوباره همان مقدار را به کار ببریم. قواعد ownership این را بررسی می‌کنند.

<!-- Old headings. Do not remove or links may break. -->

<a id="sending-multiple-values-and-seeing-the-receiver-waiting"></a>

### فرستادن چند مقدار { #sending-multiple-values }

Listing 16-8 compile و اجرا شد، ولی روشن نبود که دو thread جداگانه از طریق channel با هم ارتباط داشتند.

در Listing 16-10، برنامه را تغییر می‌دهیم تا concurrent بودن اجرای آن را ببینیم. thread تازه چند پیام می‌فرستد و بین هر دو پیام یک ثانیه مکث می‌کند.

<Listing number="16-10" file-name="src/main.rs" caption="فرستادن چند پیام با یک مکث بین پیام‌ها">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-10/src/main.rs}}
```

</Listing>

این بار thread تازه یک vector از stringهایی دارد که می‌خواهیم به thread اصلی بفرستیم. روی آن‌ها پیمایش می‌کنیم، هر کدام را جدا می‌فرستیم و بینشان `thread::sleep` را با `Duration` یک‌ثانیه‌ای صدا می‌زنیم.

در thread اصلی دیگر `recv` را مستقیم صدا نمی‌زنیم. به‌جایش با `rx` مثل یک iterator کار می‌کنیم. هر مقداری که برسد چاپ می‌شود. با بسته شدن channel، پیمایش تمام می‌شود.

اجرای Listing 16-10 این خروجی را می‌دهد. بین هر دو خط یک ثانیه مکث هست.

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: from
Got: the
Got: thread
```

در loop به‌شکل `for` در thread اصلی هیچ کدی برای مکث نداریم. پس مکث نشان می‌دهد که thread اصلی منتظر رسیدن مقدار از thread تازه است.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-multiple-producers-by-cloning-the-transmitter"></a>

### ساختن چند producer { #creating-multiple-producers }

گفتیم `mpsc` مخفف _multiple producer, single consumer_ است. حالا Listing 16-10 را طوری گسترش می‌دهیم که چند thread به همان receiver مقدار بفرستند. برای این کار transmitter را clone می‌کنیم، مثل Listing 16-11.

<Listing number="16-11" file-name="src/main.rs" caption="فرستادن چند پیام از چند producer">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-11/src/main.rs:here}}
```

</Listing>

این بار قبل از ساختن thread اول، `clone` را روی transmitter صدا می‌زنیم. یک transmitter دیگر می‌گیریم که به thread اول می‌دهیم. transmitter اصلی را به thread دوم می‌دهیم. حالا دو thread داریم که پیام‌های متفاوت را به یک receiver می‌فرستند.

با اجرای برنامه، خروجی‌ای شبیه این می‌بینید.

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: more
Got: from
Got: messages
Got: for
Got: the
Got: thread
Got: you
```

بسته به سیستم، ممکن است ترتیب مقدارها فرق کند. همین ویژگی concurrency را هم جالب و هم دشوار می‌کند. با دادن زمان‌های متفاوت به `thread::sleep` در threadها آزمایش کنید. ترتیب اجرا کمتر قابل پیش‌بینی می‌شود و خروجی می‌تواند هر بار فرق کند.

حالا که روش کار channel را دیدیم، سراغ راه دیگری برای concurrency می‌رویم.

{{#quiz ../quizzes/ch16-02-message-passing.toml}}
