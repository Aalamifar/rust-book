## ساخت web server تک‌thread { #building-a-single-threaded-web-server }

اول یک web server با یک thread راه می‌اندازیم. قبل از شروع، مرور کوتاهی بر protocolهای موردنیاز داریم. وارد همهٔ جزئیات نمی‌شویم و فقط آنچه برای ساخت server لازم است می‌آوریم.

دو protocol اصلی اینجا _Hypertext Transfer Protocol_ یا _HTTP_ و _Transmission Control Protocol_ یا _TCP_ هستند. هر دو بر اساس _request-response_ کار می‌کنند. یعنی _client_ درخواست را شروع می‌کند و _server_ منتظر دریافت آن می‌ماند و پاسخ می‌دهد. هر protocol مشخص می‌کند پیام‌ها چطور ردوبدل شوند.

TCP در لایهٔ پایین‌تر قرار دارد و مشخص می‌کند اطلاعات چگونه از یک دستگاه به دستگاه دیگر برسد، بدون تعیین معنای آن اطلاعات. HTTP روی TCP، محتوای درخواست و پاسخ را تعریف می‌کند. می‌شود HTTP را با بعضی protocolهای دیگر هم به کار برد، ولی در این نمونه داده را روی TCP می‌فرستیم. با byteهای خام اتصال TCP و پیام‌های HTTP کار می‌کنیم.

### گوش دادن برای اتصال TCP { #listening-to-the-tcp-connection }

web server باید آمادهٔ پذیرش اتصال TCP باشد. module به نام `std::net` در standard library این امکان را می‌دهد. ابتدا مثل قبل یک پروژهٔ تازه بسازید.

```console
$ cargo new hello
     Created binary (application) `hello` project
$ cd hello
```

کد Listing 21-1 را در _src/main.rs_ بگذارید. برنامه روی نشانی محلی `127.0.0.1:7878` منتظر TCP stream ورودی می‌ماند. با رسیدن یک stream، پیام `Connection established!` را چاپ می‌کند.

<Listing number="21-1" file-name="src/main.rs" caption="گوش دادن برای stream ورودی و چاپ پیام هنگام دریافت">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-01/src/main.rs}}
```

</Listing>

با `TcpListener` برای اتصال در `127.0.0.1:7878` گوش می‌دهیم. بخش قبل از دونقطه IP address همین دستگاه است و روی همهٔ دستگاه‌ها همین معنی را دارد. `7878` هم port است. معمولاً HTTP روی این port ارائه نمی‌شود، پس کمتر با server دیگری روی دستگاه تداخل دارد. ضمن اینکه روی صفحه‌کلید تلفن، رقم‌های 7878 با حروف _rust_ جور درمی‌آیند.

اینجا `bind` مثل `new` یک `TcpListener` تازه می‌دهد. در شبکه، آماده کردن یک port برای گوش دادن را bind کردن به آن port می‌گویند.

`bind` یک `Result<T, E>` می‌دهد چون ممکن است موفق نشود. مثلاً دو بار برنامه را روی همان نشانی و port اجرا کنیم. برای این server آموزشی، در صورت خطا با `unwrap` برنامه را متوقف می‌کنیم.

method به نام `incoming` روی `TcpListener` یک iterator از تلاش‌های اتصال می‌دهد. مقدار موفق از نوع `TcpStream` است. هر _stream_ اتصال باز بین client و server را نشان می‌دهد. منظور از _connection_ در این مثال مسیر کامل از اتصال تا پاسخ و بستن ارتباط است. از `TcpStream` می‌خوانیم تا ببینیم client چه داده‌ای فرستاده و برای پاسخ روی همان stream می‌نویسیم. `for` تلاش‌ها را یکی‌یکی به ما می‌دهد.

فعلاً اگر نتیجه خطا باشد `unwrap` برنامه را متوقف می‌کند و اگر موفق باشد پیام چاپ می‌شود. جلوتر کار بیشتری انجام می‌دهیم. علت احتمال خطا این است که iterator، تلاش برای اتصال را می‌دهد و هر تلاش لزوماً موفق نیست. بسیاری از این علت‌ها به سیستم‌عامل مربوط‌اند. مثلاً ممکن است تعداد اتصال‌های باز به سقف تعیین‌شده برسد و تلاش‌های تازه تا بسته شدن بعضی اتصال‌ها خطا بدهند.

در terminal با `cargo run` برنامه را اجرا کنید و در مرورگر _127.0.0.1:7878_ را باز کنید. احتمالاً پیام «Connection reset» یا مشابه آن می‌بینید، چون هنوز پاسخی نمی‌فرستیم. در terminal، پیام اتصال‌هایی را که مرورگر برقرار کرده می‌بینید.

```text
     Running `target/debug/hello`
Connection established!
Connection established!
Connection established!
```

گاهی یک بار باز کردن صفحه چند پیام چاپ می‌کند. مرورگر ممکن است علاوه بر صفحه، فایل‌هایی مثل _favicon.ico_ را که آیکون tab مرورگر است درخواست کند.

گاهی هم مرورگر چون پاسخی نمی‌گیرد دوباره اتصال می‌زند. در پایان هر دور loop، وقتی `stream` از scope بیرون می‌رود و drop می‌شود، پیاده‌سازی `drop` اتصال را می‌بندد. مرورگر ممکن است آن را مشکلی موقت بداند و دوباره تلاش کند.

بعضی مرورگرها از قبل چند اتصال به server باز می‌کنند، بدون اینکه همان موقع درخواستی بفرستند. این کار ارسال درخواست‌های بعدی را سریع‌تر می‌کند. server همهٔ این اتصال‌ها را می‌بیند، حتی اگر پیامی از آن‌ها نرسد. بسیاری از نسخه‌های مرورگرهای مبتنی بر Chrome چنین‌اند. برای امتحان می‌توانید از حالت private browsing یا مرورگر دیگری استفاده کنید.

تا اینجا یک handle برای اتصال TCP داریم.

بعد از آزمایش هر نسخه، با <kbd>ctrl</kbd>-<kbd>C</kbd> برنامه را ببندید. پس از هر تغییر، دوباره `cargo run` بزنید تا نسخهٔ تازه اجرا شود.

### خواندن درخواست { #reading-the-request }

برای جدا کردن پذیرش اتصال از پردازش آن، function تازه‌ای به نام `handle_connection` می‌سازیم. در این function از TCP stream می‌خوانیم و داده را چاپ می‌کنیم تا ببینیم مرورگر چه فرستاده است. کد را مثل Listing 21-2 عوض کنید.

<Listing number="21-2" file-name="src/main.rs" caption="خواندن از `TcpStream` و چاپ دادهٔ دریافتی">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-02/src/main.rs}}
```

</Listing>

`std::io::BufReader` و `std::io::prelude` را وارد scope می‌کنیم تا type و traitهای لازم برای خواندن و نوشتن روی stream را داشته باشیم. در loop از نوع `for` در `main`، به‌جای چاپ پیام اتصال، `handle_connection` را با `stream` فراخوانی می‌کنیم.

در `handle_connection`، یک `BufReader` دور reference به `stream` می‌گذاریم. این wrapper از buffering استفاده می‌کند و فراخوانی methodهای trait به نام `std::io::Read` را مدیریت می‌کند.

lineهای درخواست مرورگر را در variable به نام `http_request` جمع می‌کنیم. type annotation به‌شکل `Vec<_>` می‌گوید نتیجه باید یک vector باشد.

`BufReader`، trait به نام `std::io::BufRead` و method به نام `lines` را دارد. این method هنگام دیدن newline، داده را به line تبدیل می‌کند و iterator از `Result<String, std::io::Error>` می‌دهد. با `map` و `unwrap`، از هر `Result` یک `String` می‌گیریم. اگر UTF-8 معتبر نباشد یا خواندن stream مشکل پیدا کند، ممکن است خطا بگیریم. در برنامهٔ واقعی بهتر است به خطا رسیدگی کنیم. اینجا برای سادگی برنامه را متوقف می‌کنیم.

درخواستی که اینجا می‌خوانیم پس از headerها یک خط خالی دارد. خط‌ها را تا رسیدن به string خالی می‌گیریم، در vector می‌گذاریم و با حالت خوانای debug چاپ می‌کنیم تا ببینیم مرورگر چه خواسته است.

برنامه را دوباره اجرا کنید و از مرورگر درخواست بفرستید. در مرورگر هنوز خطا می‌بینید، ولی خروجی terminal شبیه نمونهٔ زیر است.

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-02
cargo run
make a request to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.42s
     Running `target/debug/hello`
Request: [
    "GET / HTTP/1.1",
    "Host: 127.0.0.1:7878",
    "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:99.0) Gecko/20100101 Firefox/99.0",
    "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language: en-US,en;q=0.5",
    "Accept-Encoding: gzip, deflate, br",
    "DNT: 1",
    "Connection: keep-alive",
    "Upgrade-Insecure-Requests: 1",
    "Sec-Fetch-Dest: document",
    "Sec-Fetch-Mode: navigate",
    "Sec-Fetch-Site: none",
    "Sec-Fetch-User: ?1",
    "Cache-Control: max-age=0",
]
```

خروجی بسته به مرورگر فرق می‌کند. حالا می‌توان فهمید چرا یک بار باز کردن مرورگر چند اتصال می‌سازد. به path پس از `GET` در اولین line نگاه کنید. اگر همهٔ درخواست‌های تکراری _/_ هستند، مرورگر چون پاسخی نمی‌گیرد همان URL را دوباره می‌خواهد.

حالا بخش‌های درخواست را جداگانه بررسی کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-closer-look-at-an-http-request"></a>
<a id="looking-closer-at-an-http-request"></a>

### بررسی دقیق‌تر HTTP request { #looking-more-closely-at-an-http-request }

HTTP در این نسخه یک protocol متنی است و درخواست این شکل را دارد.

```text
Method Request-URI HTTP-Version CRLF
headers CRLF
message-body
```

line اول _request line_ است و می‌گوید client چه می‌خواهد. بخش اول، method مثل `GET` یا `POST` است و نوع کار را مشخص می‌کند. در این نمونه client، `GET` زده تا داده بگیرد.

بخش بعدی _/_ است و _uniform resource identifier_ یا _URI_ را مشخص می‌کند. URI و _uniform resource locator_ یا _URL_ دقیقاً یکی نیستند. تفاوتشان برای این پروژه مهم نیست. مشخصات HTTP از واژهٔ URI استفاده می‌کند و در این نمونه می‌توانید همان مسیر یا URL در نظرش بگیرید.

آخرین بخش نسخهٔ HTTP است و بعد از آن CRLF می‌آید. _CRLF_ یعنی _carriage return_ و _line feed_، دو اصطلاح قدیمی ماشین تحریر. آن را به‌شکل `\r\n` هم می‌نویسیم. `\r` اولی و `\n` دومی است. CRLF، request line را از بقیهٔ پیام جدا می‌کند. هنگام چاپ، به‌جای حروف `\r\n` به خط بعد می‌رویم.

در خروجی برنامه، method برابر `GET`، مقدار URI برابر _/_ و نسخه برابر `HTTP/1.1` است.

بعد از request line، خط‌هایی که از `Host:` به بعد می‌آیند header هستند. درخواست `GET` در این نمونه body ندارد.

با مرورگر دیگری درخواست بفرستید یا نشانی _127.0.0.1:7878/test_ را باز کنید تا تفاوت را ببینید.

حالا که می‌دانیم مرورگر چه می‌خواهد، می‌توانیم به آن پاسخ بدهیم.

### نوشتن پاسخ { #writing-a-response }

پاسخ را برای client می‌فرستیم. قالب کلی آن به این شکل است.

```text
HTTP-Version Status-Code Reason-Phrase CRLF
headers CRLF
message-body
```

خط اول _status line_ است. نسخهٔ HTTP، یک status code عددی که نتیجه را مشخص می‌کند، و یک reason phrase متنی دارد. بعد از CRLF، headerها می‌آیند. یک CRLF دیگر headerها را از body پاسخ جدا می‌کند.

نمونهٔ زیر HTTP نسخهٔ 1.1، کد 200 و عبارت OK دارد. header و body هم ندارد.

```text
HTTP/1.1 200 OK\r\n\r\n
```

کد 200 نتیجهٔ موفق است و این متن یک HTTP response کوتاه و معتبر است. در `handle_connection`، `println!` مربوط به چاپ دادهٔ درخواست را با کد Listing 21-3 عوض کنید تا پاسخ را روی stream بنویسیم.

<Listing number="21-3" file-name="src/main.rs" caption="نوشتن یک HTTP response کوتاه و موفق روی stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-03/src/main.rs:here}}
```

</Listing>

در خط اول `response` را با دادهٔ پیام موفق تعریف می‌کنیم. بعد با `as_bytes`، string آن را به byte تبدیل می‌کنیم. `write_all` روی `stream`، مقدار `&[u8]` را می‌گیرد و آن را روی اتصال می‌فرستد. این عمل ممکن است خطا بدهد، پس فعلاً با `unwrap` برنامه را متوقف می‌کنیم. در برنامهٔ واقعی، اینجا error handling اضافه کنید.

برنامه را اجرا کنید و درخواست بفرستید. دیگر در terminal جز خروجی Cargo پیامی نداریم. وقتی _127.0.0.1:7878_ را در مرورگر باز کنید، به‌جای خطا یک صفحهٔ خالی می‌بینید. خودتان یک HTTP request گرفتید و برایش response فرستادید.

### برگرداندن یک صفحهٔ HTML { #returning-real-html }

حالا به‌جای صفحهٔ خالی، HTML واقعی برگردانیم. در ریشهٔ پروژه، بیرون از _src_، فایل _hello.html_ بسازید. می‌توانید HTML دلخواهتان را در آن بگذارید. Listing 21-4 یک نمونه است.

<Listing number="21-4" file-name="hello.html" caption="فایل نمونهٔ HTML برای فرستادن در پاسخ">

```html
{{#include ../listings/ch21-web-server/listing-21-05/hello.html}}
```

</Listing>

این سند سادهٔ HTML5 یک عنوان و کمی متن دارد. برای فرستادنش، `handle_connection` را مانند Listing 21-5 عوض می‌کنیم تا فایل را بخواند و در body پاسخ بگذارد.

<Listing number="21-5" file-name="src/main.rs" caption="فرستادن محتوای *hello.html* در body پاسخ">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-05/src/main.rs:here}}
```

</Listing>

با اضافه کردن `fs` به `use`، module مربوط به filesystem را وارد scope می‌کنیم. خواندن محتوا در یک string شبیه کاری است که در پروژهٔ I/O در Listing 12-4 انجام دادیم.

با `format!` محتوای فایل را در body پاسخ موفق قرار می‌دهیم. برای معتبر بودن پاسخ، header به نام `Content-Length` را هم می‌دهیم. مقدارش طول body، یعنی طول محتوای `hello.html`، است.

با `cargo run` برنامه را اجرا کنید و _127.0.0.1:7878_ را باز کنید. مرورگر باید صفحهٔ HTML را نشان دهد.

فعلاً به `http_request` کاری نداریم و بی‌قیدوشرط همان فایل را می‌فرستیم. حتی _127.0.0.1:7878/something-else_ هم همان پاسخ را می‌دهد. می‌خواهیم server به درخواست‌های مختلف پاسخ مناسب دهد و فقط برای درخواست معتبر به _/_ فایل HTML را بفرستد.

### بررسی درخواست و انتخاب پاسخ { #validating-the-request-and-selectively-responding }

فعلاً server بدون توجه به درخواست HTML را برمی‌گرداند. قبل از فرستادن فایل، بررسی می‌کنیم مرورگر _/_ را خواسته باشد و برای هر مسیر دیگر خطا می‌دهیم. Listing 21-6، `handle_connection` را عوض می‌کند. محتوای درخواست را با شکل درخواست به _/_ مقایسه می‌کنیم و با `if` و `else` پاسخ مناسب را می‌فرستیم.

<Listing number="21-6" file-name="src/main.rs" caption="جدا کردن پاسخ درخواست‌های */* از بقیهٔ درخواست‌ها">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-06/src/main.rs:here}}
```

</Listing>

فقط line اول درخواست لازم است. به‌جای جمع کردن همهٔ lineها در vector، با `next` عضو اول iterator را می‌گیریم. `unwrap` اول برای `Option` است و اگر iterator خالی باشد برنامه را متوقف می‌کند. `unwrap` دوم برای `Result` است و همان کار `unwrap` داخل `map` در Listing 21-2 را انجام می‌دهد.

بعد بررسی می‌کنیم `request_line` با شکل درخواست GET به _/_ برابر باشد. اگر برابر است، block مربوط به `if`، محتوای فایل HTML را برمی‌گرداند.

اگر `request_line` چیز دیگری باشد، درخواست دیگری گرفته‌ایم. تا لحظه‌ای دیگر، کد پاسخ به این درخواست‌ها را در `else` می‌گذاریم.

الان _127.0.0.1:7878_ باید _hello.html_ را نشان دهد. برای درخواست دیگری مثل _127.0.0.1:7878/something-else_ فعلاً همان خطای اتصال نمونه‌های 21-1 و 21-2 را می‌گیرید.

کد Listing 21-7 را در `else` می‌گذاریم تا status code برابر 404 بدهیم. این کد یعنی منبع درخواست پیدا نشده است. یک صفحهٔ HTML خطا هم می‌فرستیم تا کاربر علت را در مرورگر ببیند.

<Listing number="21-7" file-name="src/main.rs" caption="فرستادن status code برابر 404 و صفحهٔ خطا برای مسیرهای غیر از */*">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-07/src/main.rs:here}}
```

</Listing>

status line با کد 404 و reason phrase به‌شکل `NOT FOUND` شروع می‌شود. body محتوای _404.html_ است. کنار _hello.html_ فایلی به نام _404.html_ بسازید. می‌توانید HTML دلخواهتان را بگذارید یا از Listing 21-8 استفاده کنید.

<Listing number="21-8" file-name="404.html" caption="محتوای نمونه برای صفحهٔ پاسخ 404">

```html
{{#include ../listings/ch21-web-server/listing-21-07/404.html}}
```

</Listing>

server را دوباره اجرا کنید. _127.0.0.1:7878_ باید محتوای _hello.html_ را برگرداند. مسیر دیگری مثل _127.0.0.1:7878/foo_ باید صفحهٔ خطای _404.html_ را نشان بدهد.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-touch-of-refactoring"></a>

### ساده‌سازی کد با refactor { #refactoring }

هر دو block مربوط به `if` و `else`، فایل می‌خوانند و محتوایش را روی stream می‌نویسند. فقط status line و نام فایل فرق دارد. بهتر است همان دو مقدار را داخل `if` و `else` انتخاب کنیم و خواندن فایل و نوشتن پاسخ را در یک جا انجام دهیم. Listing 21-9 نتیجهٔ جایگزین کردن این دو block را نشان می‌دهد.

<Listing number="21-9" file-name="src/main.rs" caption="جداسازی بخش متفاوت دو حالت در `if` و `else`">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-09/src/main.rs:here}}
```

</Listing>

حالا `if` و `else` فقط status line و نام فایل را در یک tuple می‌دهند. مثل فصل ۱۹، با pattern در statement به نام `let`، tuple را destructure می‌کنیم و مقدارها را به `status_line` و `filename` می‌دهیم.

کد مشترک از `if` و `else` بیرون آمده و با `status_line` و `filename` کار می‌کند. هم تفاوت دو حالت روشن‌تر است و هم اگر روش خواندن فایل یا فرستادن پاسخ عوض شود، فقط یک جا را تغییر می‌دهیم. رفتار Listing 21-9 همان رفتار Listing 21-7 است.

حالا با حدود ۴۰ خط کد Rust یک web server ساده داریم. یک مسیر را با صفحهٔ محتوا و بقیه را با پاسخ 404 جواب می‌دهد.

server فعلاً روی یک thread می‌چرخد و در هر لحظه فقط یک درخواست را پاسخ می‌دهد. در بخش بعد با شبیه‌سازی درخواست کند، مشکل را می‌بینیم و کاری می‌کنیم چند درخواست هم‌زمان رسیدگی شوند.
