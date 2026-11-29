<!-- Old headings. Do not remove or links may break. -->

<a id="digging-into-the-traits-for-async"></a>

## نگاهی دقیق‌تر به traitهای async { #a-closer-look-at-the-traits-for-async }

در این فصل از traitهای `Future`، `Stream` و `StreamExt` به روش‌های مختلف استفاده کردیم. تا اینجا وارد جزئیات کار و ارتباط بینشان نشدیم، چون در کار روزمره معمولاً به آن جزئیات نیاز نیست. با این حال، گاهی لازم است این traitها و همچنین type به نام `Pin` و trait به نام `Unpin` را دقیق‌تر بشناسید. در این بخش به اندازهٔ لازم برای آن موقعیت‌ها پیش می‌رویم و جزئیات عمیق‌تر را به مستندات می‌سپاریم.

<!-- Old headings. Do not remove or links may break. -->

<a id="future"></a>

### trait به نام `Future` { #the-future-trait }

اول دقیق‌تر ببینیم trait به نام `Future` چطور کار می‌کند. Rust آن را این‌طور تعریف می‌کند:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

تعریف trait چند type تازه و syntaxی دارد که قبلاً ندیده‌ایم. جزءبه‌جزء بررسی‌اش کنیم.

اول، associated type به نام `Output` در `Future` می‌گوید نتیجهٔ future چه typeی دارد. این شبیه associated type به نام `Item` در trait مربوط به `Iterator` است. دوم، `Future` یک method به نام `poll` دارد. parameter به نام `self` را به صورت reference ویژه‌ای در `Pin` و یک mutable reference به type به نام `Context` می‌گیرد و `Poll<Self::Output>` برمی‌گرداند. کمی جلوتر دربارهٔ `Pin` و `Context` حرف می‌زنیم. فعلاً روی خروجی method یعنی `Poll` تمرکز کنیم:

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

`Poll` مثل `Option` یک variant با مقدار دارد، یعنی `Ready(T)`، و یکی بدون مقدار، یعنی `Pending`. اما معنایش با `Option` فرق دارد. `Pending` یعنی future هنوز کار دارد و باید بعداً دوباره بررسی شود. `Ready` یعنی `Future` کارش تمام شده و مقدار `T` آماده است.

> **نکته:** به‌ندرت لازم است `poll` را مستقیم صدا بزنید. اگر لازم شد، بعد از اینکه future مقدار `Ready` را برگرداند، در مورد بیشتر futureها نباید دوباره `poll` را صدا بزنید. بسیاری از futureها با poll دوباره بعد از آماده شدن panic می‌کنند. اگر futureی را بتوان دوباره با خیال راحت poll کرد، در مستنداتش صریحاً ذکر می‌شود. این شبیه رفتار `Iterator::next` است.

وقتی کدی `await` دارد، Rust پشت صحنه آن را به فراخوانی `poll` تبدیل می‌کند. در نمونهٔ ۱۷-۴ وقتی عنوان یک URL آماده شد آن را چاپ کردیم. Rust آن را به چیزی شبیه به این کد تبدیل می‌کند، هرچند دقیقاً همین نیست:

```rust,ignore
match page_title(url).poll() {
    Ready(page_title) => match page_title {
        Some(title) => println!("The title for {url} was {title}"),
        None => println!("{url} had no title"),
    }
    Pending => {
        // But what goes here?
    }
}
```

اگر future هنوز `Pending` بود چه کنیم؟ باید بتوانیم بارها امتحان کنیم تا بالاخره آماده شود. یعنی به یک loop نیاز داریم:

```rust,ignore
let mut page_title_fut = page_title(url);
loop {
    match page_title_fut.poll() {
        Ready(value) => match page_title {
            Some(title) => println!("The title for {url} was {title}"),
            None => println!("{url} had no title"),
        }
        Pending => {
            // continue
        }
    }
}
```

اگر Rust دقیقاً همین کد را تولید می‌کرد، هر `await`، blocking می‌شد، درست برعکس چیزی که می‌خواهیم. در عوض Rust اجازه می‌دهد loop کنترل را به چیزی واگذار کند که کار روی این future را متوقف کند، سراغ futureهای دیگر برود و بعداً باز آن را بررسی کند. همان‌طور که دیدیم، این کار با async runtime انجام می‌شود. زمان‌بندی و هماهنگ کردن کارها از وظایف اصلی آن است.

در بخش [«انتقال داده بین دو task با message passing»][message-passing]<!-- ignore -->دربارهٔ انتظار روی `rx.recv` حرف زدیم. فراخوانی `recv` یک future می‌دهد و await کردن آن، future را poll می‌کند. گفتیم runtime آن را تا آماده شدن `Some(message)` یا `None` هنگام بسته شدن channel موقتاً متوقف می‌کند. حالا با شناخت `Future` و به‌خصوص `Future::poll` می‌توانیم ببینیم چطور این اتفاق می‌افتد. وقتی `Poll::Pending` برمی‌گردد، runtime می‌فهمد future هنوز آماده نیست. وقتی `poll` مقدار `Poll::Ready(Some(message))` یا `Poll::Ready(None)` بدهد، runtime می‌فهمد future آماده است و اجرای آن را جلو می‌برد.

جزئیات نحوهٔ اجرای این سازوکار در runtime از محدودهٔ کتاب بیرون است. نکتهٔ مهم این است که runtime هر futureی را که مسئولش است poll می‌کند و اگر هنوز آماده نباشد، اجرای آن را دوباره به تعویق می‌اندازد.

<!-- Old headings. Do not remove or links may break. -->

<a id="pinning-and-the-pin-and-unpin-traits"></a>
<a id="the-pin-and-unpin-traits"></a>

### type به نام `Pin` و trait به نام `Unpin` { #the-pin-type-and-the-unpin-trait }

در نمونهٔ ۱۷-۱۳ با macro به نام `trpl::join!` منتظر سه future ماندیم. اما معمول است که مجموعه‌ای مثل vector داشته باشیم که تعداد futureهایش تا runtime معلوم نباشد. نمونهٔ ۱۷-۱۳ را به شکل کد نمونهٔ ۱۷-۲۳ عوض می‌کنیم که سه future را در vector می‌گذارد و این بار `trpl::join_all` را صدا می‌زند. این کد هنوز compile نمی‌شود.

<Listing number="17-23" caption="منتظر ماندن برای futureهای یک collection"  file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-23/src/main.rs:here}}
```

</Listing>

هر future را داخل `Box` می‌گذاریم تا به _trait object_ تبدیل شود، مثل کاری که در بخش «برگرداندن خطاها از `run`» در فصل ۱۲ کردیم. در فصل ۱۸ دربارهٔ trait object بیشتر حرف می‌زنیم. چون همهٔ futureهای بی‌نام در این نمونه trait به نام `Future` را پیاده می‌کنند، با trait object می‌توانیم همه را به شکل یک type واحد ببینیم.

شاید تعجب کنید، چون هیچ‌یک از blockهای async چیزی برنمی‌گرداند و هر کدام یک `Future<Output = ()>` می‌سازند. اما `Future` یک trait است و compiler برای هر block از نوع async یک enum یکتا می‌سازد، حتی اگر type خروجی آن‌ها یکی باشد. همان‌طور که نمی‌شود دو struct متفاوت را که با دست نوشته‌ایم در یک `Vec` گذاشت، نمی‌شود enumهای متفاوت ساخته‌شده توسط compiler را هم در آن ترکیب کرد.

بعد مجموعهٔ futureها را به `trpl::join_all` می‌دهیم و منتظر نتیجه می‌مانیم. کد compile نمی‌شود. بخش مرتبط پیام‌های خطا این است:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-23
cargo build
copy *only* the final `error` block from the errors
-->

```text
error[E0277]: `dyn Future<Output = ()>` cannot be unpinned
  --> src/main.rs:48:33
   |
48 |         trpl::join_all(futures).await;
   |                                 ^^^^^ the trait `Unpin` is not implemented for `dyn Future<Output = ()>`
   |
   = note: consider using the `pin!` macro
           consider using `Box::pin` if you need to access the pinned value outside of the current scope
   = note: required for `Box<dyn Future<Output = ()>>` to implement `Future`
note: required by a bound in `futures_util::future::join_all::JoinAll`
  --> file:///home/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/futures-util-0.3.30/src/future/join_all.rs:29:8
   |
27 | pub struct JoinAll<F>
   |            ------- required by a bound in this struct
28 | where
29 |     F: Future,
   |        ^^^^^^ required by this bound in `JoinAll`
```

پیام خطا می‌گوید با macro به نام `pin!`، مقدارها را _pin_ کنیم. یعنی آن‌ها را در type به نام `Pin` بگذاریم تا تضمین شود محلشان در حافظه عوض نشود. طبق پیام، pin کردن لازم است، چون انتظار می‌رود `dyn Future<Output = ()>`، trait به نام `Unpin` را پیاده کند، ولی چنین نیست.

`trpl::join_all` یک struct به نام `JoinAll` می‌دهد. این struct روی type به نام `F` از نوع generic است، با این شرط که `F`، trait به نام `Future` را پیاده کند. وقتی مستقیماً با `await` منتظر یک future می‌مانیم، future به صورت ضمنی pin می‌شود. برای همین لازم نیست هر جا از `await` استفاده می‌کنیم، `pin!` هم بنویسیم.

اما اینجا مستقیم منتظر یک future نیستیم. مجموعه‌ای از futureها را به `join_all` می‌دهیم و future تازه‌ای به نام `JoinAll` می‌سازیم. signature مربوط به `join_all` می‌گوید type همهٔ اعضای مجموعه باید `Future` را پیاده کند. `Box<T>` فقط زمانی `Future` را پیاده می‌کند که `T` داخل آن futureی باشد که `Unpin` را هم پیاده کرده باشد.

این نکته‌ها کمی فشرده‌اند. برای بهتر فهمیدن، به شیوهٔ کار `Future`، به‌خصوص دربارهٔ pin کردن، دقیق‌تر نگاه می‌کنیم. دوباره تعریف trait به نام `Future` را ببینید:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    // Required method
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

parameter به نام `cx` از type به نام `Context` کمک می‌کند runtime بفهمد چه زمانی کدام future را بررسی کند و همچنان lazy بماند. جزئیات این سازوکار در محدودهٔ این فصل نیست. معمولاً فقط هنگام نوشتن پیاده‌سازی اختصاصی `Future` به آن فکر می‌کنید. در عوض روی type مربوط به `self` تمرکز می‌کنیم. این اولین بار است که methodی می‌بینیم که برای `self`، type annotation می‌نویسد. این annotation مثل بقیهٔ parameterها کار می‌کند، با دو تفاوت مهم:

- به Rust می‌گوید برای فراخوانی method، type مربوط به `self` باید چه باشد.
- هر typeی پذیرفته نیست. انتخاب‌ها به typeی که method روی آن پیاده شده، reference یا smart pointer به همان type، یا `Pin` دور reference به آن محدود است.

در [فصل ۱۸][ch-18]<!-- ignore --> جزئیات این syntax را می‌بینیم. فعلاً کافی است بدانید که برای poll کردن future و بررسی `Pending` یا `Ready(Output)` بودن آن، به mutable reference از همان type نیاز داریم که داخل `Pin` قرار گرفته باشد.

`Pin` دور typeهای شبیه pointer مثل `&`، `&mut`، `Box` و `Rc` قرار می‌گیرد. دقیق‌تر اینکه با typeهایی کار می‌کند که `Deref` یا `DerefMut` را پیاده کنند، که عملاً همان reference و smart pointer هستند. `Pin` خودش pointer نیست و برخلاف `Rc` و `Arc` رفتار مستقلی مانند reference counting ندارد. فقط به compiler کمک می‌کند استفاده از pointer را محدود کند.

وقتی بدانیم `await` بر پایهٔ فراخوانی `poll` است، علت خطای قبلی روشن‌تر می‌شود. اما آن خطا از `Unpin` حرف می‌زد، نه `Pin`. این دو دقیقاً چه ارتباطی دارند و چرا برای فراخوانی `poll`، لازم است `self` از type به نام `Pin` باشد؟

پیش‌تر گفتیم مجموعهٔ await pointهای future به یک state machine تبدیل می‌شود و compiler مطمئن می‌شود که همهٔ قواعد ایمنی معمول Rust از جمله borrowing و ownership را رعایت کند. برای این کار، Rust دادهٔ لازم بین هر await point و نقطهٔ بعدی یا پایان block را پیدا می‌کند. بعد variant مرتبط را در state machine می‌سازد. هر variant به دادهٔ موردنیاز بخش خودش دسترسی می‌گیرد، چه با گرفتن ownership و چه با گرفتن reference از نوع mutable یا immutable.

اگر ownership یا referenceها را در block از نوع async اشتباه به کار ببریم، borrow checker تا اینجا می‌تواند خبرمان کند. اما وقتی بخواهیم future مربوط به block را جابه‌جا کنیم، مسئله پیچیده‌تر می‌شود. مثلاً بخواهیم آن را داخل `Vec` بگذاریم و به `join_all` بدهیم.

جابجایی یک future، چه با گذاشتن آن در یک ساختار داده برای استفاده با iterator در `join_all` و چه با برگرداندن آن از یک function، به معنای جابه‌جایی state machine ساخته‌شده توسط Rust است. برخلاف اکثر typeهای Rust، future مربوط به یک block از نوع async ممکن است در field هر variant، reference به بخشی از خودش داشته باشد، همان‌طور که در شکل ساده‌شدهٔ ۱۷-۴ می‌بینید.

<figure>

<img alt="جدول تک‌ستونه و سه‌ردیفهٔ future به نام fut1. ردیف اول و دوم به‌ترتیب 0 و 1 دارند. پیکانی از ردیف سوم به دوم می‌رود که یک reference داخلی را نشان می‌دهد." src="img/trpl17-04.svg" class="center" />

<figcaption>شکل ۱۷-۴: یک type دادهٔ خودارجاع</figcaption>

</figure>

به طور پیش‌فرض جابه‌جایی دادهٔ دارای reference به خودش ایمن نیست. reference همیشه به آدرس واقعی داده در حافظه اشاره می‌کند (شکل ۱۷-۵). با حرکت ساختار داده، referenceهای داخلی در آدرس قدیم باقی می‌مانند، در حالی که آن محل دیگر معتبر نیست. تغییرهای داده دیگر در آنجا منعکس نمی‌شود. مهم‌تر اینکه رایانه ممکن است آن فضا را برای کار دیگری استفاده کند و دفعهٔ بعد داده‌ای کاملاً نامرتبط بخوانید.

<figure>

<img alt="دو جدول تک‌ستونه و سه‌ردیفه برای fut1 و fut2 که نتیجهٔ جابه‌جایی future از fut1 به fut2 را نشان می‌دهند. جدول fut1 خاکستری و خانه‌هایش نامعلوم است. در fut2 دو ردیف اول مقدار 0 و 1 دارند و پیکانی از ردیف سوم به ردیف دوم fut1 می‌رود. این pointer هنوز به نشانی پیشین future اشاره می‌کند." src="img/trpl17-05.svg" class="center" />

<figcaption>شکل ۱۷-۵: نتیجهٔ ناایمن جابه‌جایی یک type دادهٔ خودارجاع</figcaption>

</figure>

در تئوری، compiler می‌تواند با هر جابه‌جایی، همهٔ referenceها را به‌روز کند. اما اگر مجموعهٔ بزرگی از referenceها نیاز به تغییر داشته باشد، این کار هزینهٔ زیادی دارد. اگر مطمئن شویم ساختار داده _در حافظه جابه‌جا نمی‌شود_، دیگر نیازی به تغییر referenceها نیست. borrow checker در کد safe دقیقاً همین نوع مراقبت را انجام می‌دهد و نمی‌گذارد داده‌ای با reference فعال جابه‌جا شود.

`Pin` از همین اصل برای تضمین موردنیاز استفاده می‌کند. وقتی pointer به یک مقدار را در `Pin` می‌گذاریم، خود مقدار دیگر نمی‌تواند جابه‌جا شود. بنابراین با `Pin<Box<SomeType>>` مقدار `SomeType` را ثابت می‌کنیم، نه pointer به نام `Box`. شکل ۱۷-۶ این فرایند را نشان می‌دهد.

<figure>

<img alt="سه کادر Pin، b1 و pinned در کنار هم. در کادر pinned، جدول تک‌ستونهٔ fut بخش‌های future را نشان می‌دهد. مقدار خانهٔ اول 0 است. از خانهٔ دوم پیکانی به خانهٔ آخر با مقدار 1 می‌رود. نقطه‌چین و سه‌نقطه در خانهٔ سوم نشان می‌دهند بخش‌های دیگری هم ممکن است وجود داشته باشد. جدول fut یک future خودارجاع است. پیکان از Pin به b1 و از آنجا به fut می‌رود." src="img/trpl17-06.svg" class="center" />

<figcaption>شکل ۱۷-۶: pin کردن Boxی که به یک future خودارجاع اشاره می‌کند</figcaption>

</figure>

pointer به نام `Box` همچنان می‌تواند آزادانه جابه‌جا شود. برای ما مهم است که دادهٔ پشت pointer جایش ثابت بماند. اگر pointer حرکت کند ولی _دادهٔ مورد اشاره_ همان‌جا بماند، مثل شکل ۱۷-۷، مشکلی پیش نمی‌آید. برای تمرین می‌توانید مستندات typeها و module به نام `std::pin` را بخوانید و ببینید چطور همین کار را با `Pin` دور یک `Box` انجام می‌دهید. نکته این است که type خودارجاع هنوز pinned است و نمی‌تواند حرکت کند.

<figure>

<img alt="همان نمودار قبلی، اما حالا ستون وسط دو کادر b1 و b2 دارد. b1 خاکستری است و پیکان Pin این بار از b2 عبور می‌کند. pointer از b1 به b2 منتقل شده، اما دادهٔ داخل pinned سر جایش مانده است." src="img/trpl17-07.svg" class="center" />

<figcaption>شکل ۱۷-۷: جابه‌جایی Boxی که به یک future خودارجاع اشاره می‌کند</figcaption>

</figure>

با این حال، جابه‌جایی بیشتر typeها مشکلی ندارد، حتی اگر پشت pointer دارای `Pin` باشند. فقط وقتی داده reference داخلی دارد باید نگران pin کردن باشیم. مقدارهای primitive مثل عدد و Boolean چنین referenceی ندارند. بیشتر typeهای عادی Rust هم ندارند. مثلاً می‌توانید یک `Vec` را جابه‌جا کنید. با این اطلاعات اگر `Pin<Vec<String>>` داشتید، به ظاهر مجبور بودید همه‌چیز را با APIهای safe اما محدودکنندهٔ `Pin` انجام دهید، با اینکه جابه‌جایی `Vec<String>` در نبود reference دیگر ایمن است. برای گفتن این موضوع به compiler از `Unpin` استفاده می‌کنیم.

`Unpin` مثل `Send` و `Sync` در فصل ۱۶ یک marker trait است و خودش قابلیت مستقلی ندارد. marker trait فقط به compiler می‌گوید استفاده از type پیاده‌کنندهٔ آن در موقعیتی خاص ایمن است. `Unpin` اطلاع می‌دهد که آن type به تضمین خاصی دربارهٔ ثابت ماندن محل مقدار در حافظه نیاز ندارد.

<!--
  The inline `<code>` in the next block is to allow the inline `<em>` inside it,
  matching what NoStarch does style-wise, and emphasizing within the text here
  that it is something distinct from a normal type.
-->

compiler مثل `Send` و `Sync`، هر جا بتواند ایمن بودن را ثابت کند، `Unpin` را برای type به صورت خودکار پیاده می‌کند. حالت خاص typeی است که `Unpin` را پیاده نمی‌کند. نمایش این حالت <code>impl !Unpin for <em>SomeType</em></code> است. <code><em>SomeType</em></code> نام typeی است که وقتی pointer به آن را در `Pin` می‌گذاریم، برای حفظ ایمنی باید آن تضمین‌ها را رعایت کند.

پس دربارهٔ رابطهٔ `Pin` و `Unpin` دو نکته به خاطر بسپارید. اول اینکه `Unpin` حالت معمول است و `!Unpin` حالت خاص. دوم اینکه این فرق _فقط_ زمانی مهم است که از pointer ثابت‌شده‌ای به آن type استفاده می‌کنیم، مثل <code>Pin<&mut <em>SomeType</em>></code>.

برای مثال `String` را در نظر بگیرید. طول دارد و از characterهای Unicode ساخته شده است. مثل شکل ۱۷-۸ می‌توانیم `String` را در `Pin` قرار دهیم. با این حال، `String` مثل بیشتر typeهای Rust خودکار `Unpin` را پیاده می‌کند.

<figure>

<img alt="کادر Pin با پیکانی به کادر String. کادر String طول 5usize و حرف‌های h، e، l، l و o را نگه می‌دارد. یک مستطیل نقطه‌چین دور String و برچسبش است که کادر Pin را در بر نمی‌گیرد." src="img/trpl17-08.svg" class="center" />

<figcaption>شکل ۱۷-۸: قرار دادن یک String در Pin. نقطه‌چین نشان می‌دهد String، trait به نام Unpin را پیاده می‌کند و بنابراین pinned نیست.</figcaption>

</figure>

به همین دلیل می‌توانیم کاری کنیم که اگر `String` به جای آن `!Unpin` بود، مجاز نبود. مثلاً در همان نقطهٔ حافظه یک string دیگر را جایگزین کنیم، مثل شکل ۱۷-۹. این کار قرارداد `Pin` را نقض نمی‌کند، چون `String` هیچ reference داخلی ندارد که جابه‌جایی آن را ناایمن کند. دلیل انتخاب `Unpin` به جای `!Unpin` هم همین است.

<figure>

<img alt="دادهٔ hello از شکل قبل با برچسب s1 خاکستری است. Pin حالا به یک String معتبر با برچسب s2، طول 7usize و حرف‌های goodbye اشاره می‌کند. دور s2 نقطه‌چین است، چون آن هم Unpin را پیاده می‌کند." src="img/trpl17-09.svg" class="center" />

<figcaption>شکل ۱۷-۹: جایگزینی String با یک String کاملاً متفاوت در همان محل حافظه</figcaption>

</figure>

اکنون می‌توانیم خطای فراخوانی `join_all` در نمونهٔ ۱۷-۲۳ را بفهمیم. سعی کردیم futureهای حاصل از blockهای async را به `Vec<Box<dyn Future<Output = ()>>>` منتقل کنیم. اما این futureها شاید reference داخلی داشته باشند، پس خودکار `Unpin` را پیاده نمی‌کنند. وقتی آن‌ها را pin کنیم می‌توانیم type به صورت `Pin` را به `Vec` بدهیم و مطمئن باشیم دادهٔ زیرین futureها _جابه‌جا نمی‌شود_. نمونهٔ ۱۷-۲۴ با فراخوانی macro به نام `pin!` در محل تعریف هر یک از سه future و اصلاح type مربوط به trait object، کد را درست می‌کند.

<Listing number="17-24" caption="pin کردن futureها تا بتوان آن‌ها را در vector گذاشت">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-24/src/main.rs:here}}
```

</Listing>

این بار کد compile و اجرا می‌شود. در runtime هم می‌شود futureها را از vector کم یا به آن اضافه کرد و منتظر همه ماند.

`Pin` و `Unpin` بیشتر هنگام ساخت libraryهای سطح‌پایین یا خود runtime اهمیت دارند و کمتر در کد روزمرهٔ Rust دیده می‌شوند. اما حالا اگر نامشان در پیام خطا آمد، سرنخ بهتری برای اصلاح کد دارید.

> **نکته:** کنار هم گذاشتن `Pin` و `Unpin` اجازه می‌دهد دسته‌ای از typeهای پیچیده و خودارجاع را به صورت safe در Rust پیاده کنیم. این کار در غیر این صورت سخت بود. typeهای نیازمند `Pin` در حال حاضر بیشتر در async Rust دیده می‌شوند، اما ممکن است جای دیگری هم به کار بروند.
>
> اگر می‌خواهید دربارهٔ جزئیات و قواعد `Pin` و `Unpin` بیشتر بخوانید، مستندات API مربوط به `std::pin` جای خوبی برای شروع است.
>
> برای آشنایی بیشتر با سازوکار پشت صحنه، فصل‌های [۲][under-the-hood]<!-- ignore --> و > [۴][pinning]<!-- ignore --> از > [_Asynchronous Programming in Rust_][async-book] را ببینید.

### trait به نام `Stream` { #the-stream-trait }

حالا که `Future`، `Pin` و `Unpin` را بهتر می‌شناسیم، سراغ trait به نام `Stream` می‌رویم. پیش‌تر دیدید که stream شبیه iterator غیرهمگام است. در زمان نوشتن این متن، برخلاف `Iterator` و `Future`، تعریفی از `Stream` در standard library نیست. با این حال تعریف crate به نام `futures` در اکوسیستم بسیار رایج است.

قبل از دیدن ترکیب آن‌ها در `Stream`، تعریف `Iterator` و `Future` را مرور می‌کنیم. `Iterator` مفهوم دنباله را می‌دهد و method به نام `next`، مقدار `Option<Self::Item>` را برمی‌گرداند. `Future` مفهوم آماده شدن در طول زمان را می‌دهد و method به نام `poll`، مقدار `Poll<Self::Output>` می‌دهد. برای بیان دنباله‌ای از آیتم‌ها که به مرور آماده می‌شوند، trait به نام `Stream` هر دو قابلیت را کنار هم می‌گذارد:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

trait Stream {
    type Item;

    fn poll_next(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>
    ) -> Poll<Option<Self::Item>>;
}
```

`Stream` برای type آیتم‌های تولیدشده، associated type به نام `Item` دارد. این شبیه `Iterator` است که صفر تا چند آیتم می‌دهد و با `Future` فرق دارد که همیشه یک `Output` دارد، حتی اگر آن فقط unit یعنی `()` باشد.

`Stream` methodی هم برای گرفتن آیتم‌ها دارد. نام آن `poll_next` است تا روشن باشد مانند `Future::poll` بررسی می‌کند و مانند `Iterator::next` دنباله‌ای از آیتم‌ها تولید می‌کند. type خروجی ترکیبی از `Poll` و `Option` است. لایهٔ بیرونی `Poll` است تا مثل future معلوم شود مقداری آماده است یا نه. لایهٔ درونی `Option` است تا مثل iterator نشان دهد که آیتم دیگری وجود دارد یا نه.

به احتمال زیاد تعریفی بسیار شبیه به این در آینده به standard library اضافه می‌شود. تا آن موقع، runtimeهای زیادی آن را در مجموعهٔ ابزارهایشان دارند و معمولاً توضیح‌های بعدی دربارهٔ آن‌ها هم صدق می‌کند.

در مثال‌های بخش [«Stream: دنباله‌ای از futureها»][streams]<!--
ignore -->، از `poll_next` یا `Stream` مستقیم استفاده نکردیم. به جایش `next` و `StreamExt` را به کار بردیم. همان‌طور که می‌شد با method به نام `poll` مستقیم با future کار کرد، اینجا هم می‌توانیم state machine مربوط به `Stream` را دستی بنویسیم و مستقیم سراغ API مربوط به `poll_next` برویم. اما `await` بسیار راحت‌تر است و `StreamExt` با دادن method به نام `next` همین کار را ممکن می‌کند:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-stream-ext/src/lib.rs:here}}
```

<!--
TODO: update this if/when tokio/etc. update their MSRV and switch to using async functions
in traits, since the lack thereof is the reason they do not yet have this.
-->

> **نکته:** تعریف واقعی مورد استفادهٔ قبلی کمی با این کد فرق دارد، چون باید نسخه‌هایی از Rust را پشتیبانی کند که هنوز functionهای async داخل trait نداشتند. بنابراین به این صورت نوشته شده است:
>
> ```rust,ignore
> fn next(&mut self) -> Next<'_, Self> where Self: Unpin;
> ```
>
> آن type به نام `Next` یک `struct` است که `Future` را پیاده می‌کند و اجازه می‌دهد lifetime مربوط به reference به `self` را با `Next<'_, Self>` مشخص کنیم تا `await` با method کار کند.

methodهای کاربردی برای stream هم در `StreamExt` قرار دارند. هر type که `Stream` را پیاده کند به صورت خودکار `StreamExt` را هم دارد. با تعریف جداگانهٔ این دو، جامعهٔ Rust می‌تواند APIهای کمکی را بدون دست زدن به trait پایه بهتر کند.

در نسخهٔ `StreamExt` که crate به نام `trpl` به کار می‌گیرد، trait علاوه بر تعریف method به نام `next`، یک پیاده‌سازی پیش‌فرض هم برای آن می‌دهد که جزئیات فراخوانی `Stream::poll_next` را درست مدیریت می‌کند. پس حتی اگر بخواهید type دادهٔ stream خودتان را بنویسید، فقط باید `Stream` را پیاده کنید. هر کسی که از type شما استفاده کند، `StreamExt` و methodهایش را خودکار در اختیار خواهد داشت.

بررسی سطح‌پایین این traitها را همین‌جا تمام می‌کنیم. برای جمع‌بندی، می‌بینیم futureها (از جمله streamها)، taskها و threadها چطور کنار هم قرار می‌گیرند.

{{#quiz ../quizzes/async-05-traits-for-async.toml}}

[message-passing]: ch17-02-concurrency-with-async.md#sending-data-between-two-tasks-using-message-passing
[ch-18]: ch18-00-oop.html
[async-book]: https://rust-lang.github.io/async-book/
[under-the-hood]: https://rust-lang.github.io/async-book/02_execution/01_chapter.html
[pinning]: https://rust-lang.github.io/async-book/04_pinning/01_chapter.html
[first-async]: ch17-01-futures-and-syntax.html#our-first-async-program
[any-number-futures]: ch17-03-more-futures.html#working-with-any-number-of-futures
[streams]: ch17-04-streams.html
