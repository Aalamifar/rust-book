## Future و syntax مربوط به async { #futures-and-the-async-syntax }

عناصر اصلی برنامه‌نویسی غیرهمگام در Rust، _future_ و دو keyword به نام‌های `async` و `await` هستند.

یک _future_ مقداری است که شاید هنوز آماده نباشد، اما در آینده آماده می‌شود. همین ایده در زبان‌های دیگر هم دیده می‌شود، گاهی با نام _task_ یا _promise_. در Rust عملیات async می‌توانند ساختار دادهٔ متفاوتی داشته باشند و با trait مشترک `Future` از یک interface پیروی کنند. به typeهایی که این trait را پیاده می‌کنند future می‌گوییم. هر future اطلاعات پیشرفت خود را نگه می‌دارد و مشخص می‌کند آماده بودن برای همان عملیات چه معنایی دارد.

با افزودن `async` به یک block یا function مشخص می‌کنید که اجرای آن می‌تواند موقتاً متوقف شود و بعد ادامه پیدا کند. داخل block یا function غیرهمگام، با `await` منتظر آماده شدن یک future می‌مانید. هر جایی که این کار را انجام می‌دهید، یکی از نقاط احتمالی مکث و ازسرگیری است. به بررسی اینکه نتیجهٔ future حاضر شده یا نه، _polling_ می‌گوییم.

بعضی زبان‌های دیگر، مثل C# و JavaScript، از `async` و `await` برای برنامه‌نویسی غیرهمگام استفاده می‌کنند. اگر آن‌ها را می‌شناسید، شاید بعضی تفاوت‌های syntax در Rust توجهتان را جلب کند. در ادامه دلیلشان را می‌بینیم.

در async Rust بیشتر با `async` و `await` کار می‌کنیم. Rust آن‌ها را به کدی معادل با trait مربوط به `Future` تبدیل می‌کند، همان‌طور که loopهای `for` را با trait مربوط به `Iterator` پیاده می‌کند. خود trait یعنی `Future` هم در دسترس است تا در صورت نیاز آن را برای typeهای خودتان پیاده کنید. بسیاری از functionهایی که در این فصل می‌بینیم typeهایی برمی‌گردانند که هر کدام `Future` را به روش خود پیاده کرده‌اند. آخر فصل به تعریف این trait برمی‌گردیم. برای شروع کار همین مقدار کافی است.

برای ملموس‌تر شدن، یک برنامهٔ async کوچک برای برداشتن اطلاعات صفحات وب می‌نویسیم. دو URL از command line می‌گیریم و هر دو را به‌صورت concurrent می‌خوانیم. نتیجهٔ صفحه‌ای را برمی‌گردانیم که زودتر تمام شود. شاید syntax مثال در نگاه اول تازه باشد. هر نکته‌ای را همان‌جا که لازم می‌شود توضیح می‌دهیم.

## اولین برنامهٔ async { #our-first-async-program }

برای تمرکز روی async و اینکه مجبور نباشیم از اول با چند ابزار متفاوت کار کنیم، crate به نام `trpl` را آماده کرده‌ایم. نامش مخفف «The Rust Programming Language» است. typeها، traitها و functionهای لازم را دوباره صادر می‌کند و بیشتر آن‌ها را از crateهای [`futures`][futures-crate]<!-- ignore --> و [`tokio`][tokio]<!-- ignore --> می‌گیرد. `futures` محل رسمی آزمایش کد async برای Rust است و trait به نام `Future` هم ابتدا آنجا طراحی شد. Tokio پرکاربردترین async runtime در Rust است، به‌خصوص برای برنامه‌های وب. runtimeهای خوب دیگری هم هست که شاید برای نیاز شما مناسب‌تر باشند. `trpl` در پشت صحنه از `tokio` استفاده می‌کند، چون خوب آزمایش شده و کاربران زیادی دارد.

در بعضی موارد `trpl` نام API اصلی را عوض می‌کند یا آن را در لایه‌ای ساده‌تر قرار می‌دهد تا توجهتان به جزئیات همین فصل بماند. برای دیدن شیوهٔ کار crate، [کد منبع آن][crate-source] را ببینید. در آن مشخص است هر موردی که دوباره صادر شده از کدام crate آمده و با commentهای مفصل توضیح داده‌ایم هر بخش چه می‌کند.

یک پروژهٔ binary تازه به نام `hello-async` بسازید و crate به نام `trpl` را به عنوان dependency اضافه کنید:

```console
$ cargo new hello-async
$ cd hello-async
$ cargo add trpl
```

حالا می‌توانیم با امکانات `trpl` اولین برنامهٔ async را بنویسیم. ابزار کوچک command line ما دو صفحهٔ وب را می‌خواند، از هر صفحه عنصر `<title>` را استخراج می‌کند و عنوان صفحه‌ای را چاپ می‌کند که این مراحل را زودتر تمام کند.

### تعریف function به نام page_title { #defining-the-page_title-function }

اول functionی می‌نویسیم که URL یک صفحه را به عنوان parameter بگیرد، به آن درخواست بدهد و متن عنصر `<title>` را برگرداند (نمونهٔ ۱۷-۱).

<Listing number="17-1" file-name="src/main.rs" caption="تعریف یک function از نوع async برای گرفتن عنصر عنوان یک صفحهٔ HTML">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-01/src/main.rs:all}}
```

</Listing>

ابتدا function به نام `page_title` را با keyword به نام `async` تعریف می‌کنیم. با `trpl::get` برای URL ورودی درخواست می‌فرستیم و با `await` منتظر پاسخ می‌مانیم. برای گرفتن متن `response`، method به نام `text` را صدا می‌زنیم و باز از `await` استفاده می‌کنیم. هر دو مرحله غیرهمگام هستند. در `get` باید منتظر بخش اول پاسخ سرور بمانیم که headerهای HTTP و cookieها و موارد دیگر را دارد و می‌تواند جدا از بدنه برسد. اگر بدنه بزرگ باشد، رسیدن همهٔ آن زمان می‌برد. چون برای خواندن متن به کل پاسخ نیاز داریم، `text` هم async است.

باید صریحاً منتظر هر دو future بمانیم. future در Rust _lazy_ است، یعنی تا با `await` از آن نخواهید کاری شروع نمی‌کند. اگر future را استفاده نکنید، compiler حتی به شما هشدار می‌دهد. شاید این شما را یاد بحث [«پردازش یک دنباله با iterator»][iterators-lazy]<!-- ignore --> در فصل ۱۳ بیندازد. iterator تا وقتی `next` را صدا نزنید، کاری نمی‌کند. ممکن است آن را مستقیم صدا بزنید یا از loop به صورت `for` یا methodهایی مثل `map` استفاده کنید که خودشان `next` را صدا می‌زنند. future هم تا صریحاً از آن نخواهید کاری نمی‌کند. این رفتار اجازه می‌دهد Rust اجرای کد async را تا وقتی واقعاً لازم شود به تأخیر بیندازد.

> **نکته:** این رفتار با چیزی که از `thread::spawn` در بخش [«ساخت یک thread تازه با spawn»][thread-spawn]<!-- ignore -->
> در فصل ۱۶ دیدیم فرق دارد. آنجا closure به thread دیگری فرستاده می‌شد و بلافاصله شروع به کار می‌کرد. رفتار Rust با بسیاری از زبان‌های دیگر که async دارند هم فرق دارد. درست مثل iterator، این ویژگی برای تضمین‌های عملکرد Rust اهمیت دارد.

وقتی `response_text` را گرفتیم، با `Html::parse` آن را به نمونه‌ای از type به نام `Html` تبدیل می‌کنیم. به جای string خام، حالا ساختار داده‌ای داریم که کار با HTML را ساده‌تر می‌کند. با method به نام `select_first` اولین عنصری را که با CSS selector داده‌شده تطبیق دارد پیدا می‌کنیم. با فرستادن `"title"`، اولین عنصر `<title>` سند را می‌گیریم، البته اگر وجود داشته باشد. چون شاید عنصری پیدا نشود، `select_first` مقدار `Option<ElementRef>` برمی‌گرداند. در پایان `Option::map` را به کار می‌بریم تا اگر `Option` آیتمی داشت، روی آن کار کنیم و اگر خالی بود، کاری نکنیم. اینجا `match` هم ممکن است، اما `map` برای این کار رایج‌تر است. در function ورودی `map`، method به نام `inner_html` را روی `title` صدا می‌زنیم و محتوای آن را به صورت `String` می‌گیریم. نتیجهٔ نهایی `Option<String>` است.

در Rust، keyword به نام `await` _بعد_ از expressionی می‌آید که منتظرش هستید. به چنین keywordی _postfix_ می‌گوییم. شاید این با زبان‌های دیگری که `async` دارند فرق داشته باشد، اما زنجیره کردن methodها را راحت‌تر می‌کند. می‌توانیم بدنهٔ `page_title` را مثل نمونهٔ ۱۷-۲ عوض کنیم تا `trpl::get` و `text` با `await` زنجیر شوند.

<Listing number="17-2" file-name="src/main.rs" caption="زنجیره کردن فراخوانی‌ها با keyword به نام `await`">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-02/src/main.rs:chaining}}
```

</Listing>

اولین function از نوع async را نوشتیم. قبل از اینکه در `main` کدی برای فراخوانی آن اضافه کنیم، بهتر است ببینیم Rust کدی را که نوشته‌ایم چطور می‌فهمد.

وقتی Rust یک _block_ علامت‌گذاری‌شده با `async` می‌بیند، آن را به type یکتا و بی‌نامی تبدیل می‌کند که trait به نام `Future` را پیاده می‌کند. وقتی `async` روی یک _function_ می‌آید، Rust آن را به function معمولی تبدیل می‌کند که در بدنه‌اش یک block از نوع async دارد. type خروجی function همان type بی‌نامی است که compiler برای block می‌سازد.

پس `async fn` معادل functionی است که یک _future_ برای type خروجی می‌دهد. از دید compiler، تعریف `async fn page_title` در نمونهٔ ۱۷-۱ تقریباً معادل این function معمولی است:

```rust
# extern crate trpl; // required for mdbook test
use std::future::Future;
use trpl::Html;

fn page_title(url: &str) -> impl Future<Output = Option<String>> {
    async move {
        let text = trpl::get(url).await.text().await;
        Html::parse(&text)
            .select_first("title")
            .map(|title| title.inner_html())
    }
}
```

بخش‌های این نسخه را به‌ترتیب بررسی کنیم:

- از syntax به صورت `impl Trait` استفاده می‌کند که در بخش [«Trait به عنوان parameter»][impl-trait]<!-- ignore --> فصل ۱۰ دیدیم.
- مقدار خروجی، trait به نام `Future` را با associated type به نام `Output` پیاده می‌کند. دقت کنید `Output` همان `Option<String>` و برابر با type خروجی نسخهٔ `async fn` از `page_title` است.
- کل بدنهٔ اصلی داخل یک block به صورت `async move` قرار می‌گیرد. block یک expression است و اینجا کل block به عنوان خروجی function برمی‌گردد.
- این block مقدار `Option<String>` تولید می‌کند که با `Output` در type خروجی جور است، درست مانند blockهای دیگری که تا اینجا دیده‌اید.
- بدنهٔ تازه به دلیل شیوهٔ استفاده از parameter به نام `url`، یک block به صورت `async move` است. بعدتر بیشتر دربارهٔ فرق `async` و `async move` حرف می‌زنیم.

حالا می‌توانیم `page_title` را در `main` صدا بزنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id ="determining-a-single-pages-title"></a>

### اجرای function از نوع async با runtime { #executing-an-async-function-with-a-runtime }

اول فقط عنوان یک صفحه را می‌گیریم، مثل نمونهٔ ۱۷-۳. کد فعلاً compile نمی‌شود.

<Listing number="17-3" file-name="src/main.rs" caption="فراخوانی `page_title` از `main` با argument واردشده توسط کاربر">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-03/src/main.rs:main}}
```

</Listing>

از همان روشی برای گرفتن argumentهای command line استفاده می‌کنیم که در بخش [«گرفتن argumentهای command line»][cli-args]<!-- ignore --> فصل ۱۲ دیدیم. بعد URL را به `page_title` می‌دهیم و با `await` منتظر نتیجه می‌مانیم. چون future مقدار `Option<String>` می‌دهد، با `match` بسته به اینکه صفحه `<title>` داشته باشد یا نه، پیام مناسب را چاپ می‌کنیم.

از `await` فقط داخل function یا block از نوع async می‌توان استفاده کرد. Rust هم اجازه نمی‌دهد function ویژهٔ `main` را با `async` علامت بزنیم.

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-03
cargo build
copy just the compiler error
-->

```text
error[E0752]: `main` function is not allowed to be `async`
 --> src/main.rs:6:1
  |
6 | async fn main() {
  | ^^^^^^^^^^^^^^^ `main` function is not allowed to be `async`
```

دلیلش این است که کد async به _runtime_ نیاز دارد، یعنی crateی که جزئیات اجرای کد غیرهمگام را مدیریت کند. `main` می‌تواند یک runtime _راه بیندازد_، اما خودش runtime نیست. کمی بعد دلیلش معلوم می‌شود. هر برنامهٔ Rust که کد async اجرا می‌کند، دست‌کم در یک جا runtime را برای اجرای futureها تنظیم می‌کند.

بیشتر زبان‌هایی که async دارند، runtime را همراه خود می‌آورند. Rust به شما امکان انتخاب از میان چند async runtime را می‌دهد که هر کدام با توجه به کاربرد هدفشان دادوستد متفاوتی دارند. مثلاً نیاز یک web server پرترافیک با چند هستهٔ CPU و RAM زیاد با نیاز microcontroller تک‌هسته‌ای با RAM کم و بدون امکان تخصیص heap فرق می‌کند. crateهای مربوط به این runtimeها اغلب نسخهٔ async کارهای رایجی مثل file I/O یا network I/O را هم ارائه می‌دهند.

اینجا و در بقیهٔ فصل از function به نام `block_on` در crate به نام `trpl` استفاده می‌کنیم. این function یک future می‌گیرد و thread فعلی را تا پایان اجرای آن مسدود نگه می‌دارد. در پشت صحنه، `block_on` با کمک crate به نام `tokio` یک runtime راه می‌اندازد تا future ورودی را اجرا کند. رفتار `block_on` در `trpl` شبیه نمونه‌های هم‌نام در crateهای runtime دیگر است. به محض اتمام future، مقدار تولیدشده را برمی‌گرداند.

می‌توانستیم future برگشتی از `page_title` را مستقیم به `block_on` بدهیم و بعد از آماده شدن، با `match` روی `Option<String>` کار کنیم، همان‌طور که در نمونهٔ ۱۷-۳ تلاش کردیم. اما در بیشتر نمونه‌های فصل و در بیشتر کدهای واقعی async یک فراخوانی async تنها نداریم. برای همین یک block به صورت `async` می‌دهیم و نتیجهٔ `page_title` را صریحاً با `await` می‌گیریم، مثل نمونهٔ ۱۷-۴.

<Listing number="17-4" caption="منتظر ماندن برای یک block از نوع async با `trpl::block_on`" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook test does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-04/src/main.rs:run}}
```

</Listing>

وقتی کد را اجرا کنیم، همان رفتاری را می‌بینیم که از اول انتظار داشتیم:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-04
cargo build # skip all the build noise
cargo run -- "https://www.rust-lang.org"
# copy the output here
-->

```console
$ cargo run -- "https://www.rust-lang.org"
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.05s
     Running `target/debug/async_await 'https://www.rust-lang.org'`
The title for https://www.rust-lang.org was
            Rust Programming Language
```

حالا کد async ما کار می‌کند. قبل از اینکه دو سایت را به رقابت بگذاریم، کمی دقیق‌تر ببینیم futureها چطور کار می‌کنند.

هر _await point_، یعنی هر جایی که از `await` استفاده می‌شود، نقطه‌ای است که کنترل می‌تواند به runtime برگردد. Rust باید وضعیت block مربوط به async را نگه دارد تا runtime بتواند کار دیگری را شروع کند و بعد، وقتی زمان ادامه رسید، به کار اول برگردد. پشت صحنه یک state machine داریم، انگار enumی مثل این نوشته‌اید که وضعیت جاری را در هر نقطهٔ await ذخیره کند:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-state-machine/src/lib.rs:enum}}
```

نوشتن گذار بین حالت‌ها با دست هم خسته‌کننده است و هم خطاپذیر، به‌خصوص وقتی بعداً قابلیت و حالت تازه‌ای اضافه می‌کنید. compiler ساختار دادهٔ state machine را برای کد async خودکار می‌سازد و مدیریت می‌کند. قواعد معمول borrowing و ownership همچنان برقرارند. compiler همان قواعد را بررسی می‌کند و خطاهای مفیدی می‌دهد. جلوتر چند نمونه را با هم بررسی می‌کنیم.

بالاخره چیزی باید state machine را اجرا کند و آن runtime است. برای همین وقتی runtimeها را بررسی می‌کنید به اصطلاح _executor_ برمی‌خورید. executor بخشی از runtime است که اجرای کد async را بر عهده دارد.

حالا می‌شود فهمید compiler چرا در نمونهٔ ۱۷-۳ نگذاشت خود `main` را async کنیم. اگر چنین بود، برای مدیریت state machine مربوط به future خروجی `main` به چیز دیگری نیاز داشتیم، در حالی که خود `main` نقطهٔ شروع برنامه است. در عوض در `main` از `trpl::block_on` استفاده کردیم تا runtime را راه بیندازد و future برگشتی از block به صورت `async` را تا پایان اجرا کند.

> **نکته:** بعضی runtimeها macroهایی می‌دهند که با آن‌ها می‌توانید `main` را به صورت async بنویسید. آن macroها `async fn main() { ... }` را به `fn main` عادی تبدیل می‌کنند که همان کار دستی نمونهٔ ۱۷-۴ را انجام می‌دهد. یعنی functionی را صدا می‌زند که مثل `trpl::block_on` یک future را تا پایان اجرا می‌کند.

حالا این بخش‌ها را کنار هم می‌گذاریم تا کد concurrent بنویسیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="racing-our-two-urls-against-each-other"></a>

### رقابت هم‌زمان دو URL { #racing-two-urls-against-each-other-concurrently }

در نمونهٔ ۱۷-۵، `page_title` را با دو URL متفاوت که از command line گرفته‌ایم صدا می‌زنیم و آن‌ها را به رقابت می‌گذاریم. futureی را انتخاب می‌کنیم که زودتر تمام شود.

<Listing number="17-5" caption="فراخوانی `page_title` برای دو URL تا معلوم شود کدام زودتر برمی‌گردد" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-05/src/main.rs:all}}
```

</Listing>

اول برای هر URL ورودی، `page_title` را صدا می‌زنیم. futureها را با نام `title_fut_1` و `title_fut_2` ذخیره می‌کنیم. یادتان باشد هنوز کاری نمی‌کنند، چون lazy هستند و منتظرشان نمانده‌ایم. بعد هر دو را به `trpl::select` می‌دهیم. مقدار برگشتی نشان می‌دهد کدام future اول تمام شده است.

> **نکته:** پشت صحنه، `trpl::select` روی function عمومی‌تری به نام `select` از crate به نام `futures` ساخته شده است. `select` آن crate قابلیت‌های بیشتری دارد، اما کمی هم پیچیده‌تر است و فعلاً لازم نیست وارد آن جزئیات شویم.

هر کدام از دو future می‌تواند زودتر تمام شود و هیچ‌کدام به معنای خطا نیست. پس `Result` انتخاب مناسبی نیست. در عوض `trpl::select` نوع تازه‌ای به نام `trpl::Either` برمی‌گرداند. `Either` مثل `Result` دو حالت دارد، اما این حالت‌ها نشان‌دهندهٔ موفقیت یا شکست نیستند. `Left` و `Right` فقط می‌گویند کدام طرف انتخاب شده است:

```rust
enum Either<A, B> {
    Left(A),
    Right(B),
}
```

اگر argument اول زودتر تمام شود، `select` خروجی‌اش را در `Left` برمی‌گرداند. اگر future دوم جلو بزند، خروجی آن در `Right` قرار می‌گیرد. این نام‌گذاری همان ترتیب argumentها در فراخوانی را دنبال می‌کند. argument اول سمت چپ argument دوم است.

`page_title` را هم تغییر می‌دهیم تا همان URL ورودی را برگرداند. این‌طوری اگر صفحه‌ای که زودتر رسید `<title>` قابل استخراج نداشته باشد، هنوز می‌توانیم پیام معناداری بدهیم. در آخر، خروجی `println!` را طوری تغییر می‌دهیم که هم URL برنده را نشان دهد، هم عنوان صفحه را در صورت وجود.

حالا یک ابزار کوچک برای خواندن اطلاعات صفحات وب دارید. دو URL انتخاب کنید و ابزار command line را اجرا کنید. ممکن است بعضی سایت‌ها همیشه سریع‌تر باشند، اما گاهی نتیجه در هر بار اجرا فرق می‌کند. مهم این است که اصول کار با future را دیدیم و حالا می‌توانیم استفاده‌های دیگر async را بررسی کنیم.

{{#quiz ../quizzes/async-01-futures-and-syntax.toml}}

[impl-trait]: ch10-02-traits.html#traits-as-parameters
[iterators-lazy]: ch13-02-iterators.html
[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[cli-args]: ch12-01-accepting-command-line-arguments.html

<!-- TODO: map source link version to version of Rust? -->

[crate-source]: https://github.com/rust-lang/book/tree/main/packages/trpl
[futures-crate]: https://crates.io/crates/futures
[tokio]: https://tokio.rs
