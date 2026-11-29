## پیاده‌سازی یک design pattern به روش object-oriented { #implementing-an-object-oriented-design-pattern }

_state pattern_ یک design pattern از نوع object-oriented است. در این الگو مجموعه‌ای از حالت‌های داخلی ممکن را برای یک مقدار تعریف می‌کنیم. هر حالت یک _state object_ دارد و رفتار مقدار با توجه به حالتش عوض می‌شود. در مثال، یک struct برای پست وبلاگ می‌سازیم که یک field برای حالتش دارد. state object آن یکی از سه حالت «پیش‌نویس»، «بازبینی» یا «منتشرشده» است.

state objectها قابلیت‌های مشترکی دارند. در Rust به جای object و inheritance، از struct و trait استفاده می‌کنیم. هر state object رفتار خودش و قواعد رفتن به حالت دیگر را تعیین می‌کند. مقداری که state object را نگه می‌دارد، از تفاوت رفتار حالت‌ها یا زمان جابه‌جایی بینشان خبر ندارد.

مزیت state pattern این است که اگر نیازهای برنامه عوض شوند، لازم نیست کدی را که state را نگه می‌دارد یا کد مصرف‌کنندهٔ آن را تغییر دهیم. کافی است قواعد داخل یک state object را عوض کنیم یا شاید state object بیشتری اضافه کنیم.

اول state pattern را به شیوهٔ سنتی object-oriented پیاده می‌کنیم. بعد روشی را می‌بینیم که در Rust طبیعی‌تر است. مراحل کار روی یک پست وبلاگ را قدم‌به‌قدم با state pattern می‌سازیم.

رفتار نهایی این‌طور است:

1. پست وبلاگ به صورت یک پیش‌نویس خالی شروع می‌شود.
1. وقتی پیش‌نویس آماده است، برایش درخواست بازبینی می‌دهیم.
1. وقتی پست تأیید شد، منتشر می‌شود.
1. فقط پست منتشرشده متن قابل چاپ دارد تا پست تأییدنشده سهواً منتشر نشود.

هر تغییر دیگری که روی پست امتحان کنیم باید بی‌اثر باشد. مثلاً اگر قبل از درخواست بازبینی تلاش کنیم پیش‌نویس را تأیید کنیم، پست باید همان پیش‌نویسِ منتشرنشده بماند.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-traditional-object-oriented-attempt"></a>

### امتحان سبک سنتی object-oriented { #attempting-traditional-object-oriented-style }

برای ساختاربندی کد و حل یک مسئله راه‌های زیادی هست و هر کدام مزایا و هزینه‌های خود را دارند. پیاده‌سازی این بخش بیشتر به روش سنتی object-oriented نزدیک است. در Rust شدنی است، اما از بعضی نقاط قوت Rust بهره‌ای نمی‌برد. جلوتر راه دیگری می‌بینیم که همچنان از design pattern به سبک object-oriented استفاده می‌کند، ولی ساختارش شاید برای برنامه‌نویس عادت‌کرده به این سبک کمتر آشنا باشد. دو راه‌حل را مقایسه می‌کنیم تا فرق طراحی در Rust و زبان‌های دیگر را در عمل ببینیم.

نمونهٔ ۱۸-۱۱ این گردش کار را در کد نشان می‌دهد. این نمونهٔ استفاده از API است که در library crate به نام `blog` پیاده می‌کنیم. فعلاً compile نمی‌شود، چون `blog` را هنوز نساخته‌ایم.

<Listing number="18-11" file-name="src/main.rs" caption="نمونهٔ رفتار مورد انتظار از crate به نام `blog`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:all}}
```

</Listing>

کاربر باید بتواند با `Post::new` پیش‌نویس تازه‌ای بسازد و به پست متن اضافه کند. اگر پیش از تأیید متن پست را بخواهیم، نباید چیزی بگیریم، چون پست هنوز پیش‌نویس است. برای نشان دادن این رفتار، `assert_eq!` را به کد اضافه کرده‌ایم. یک unit test خوب می‌توانست بررسی کند که `content` برای پیش‌نویس string خالی می‌دهد، ولی برای این مثال test نمی‌نویسیم.

حالا باید بتوانیم برای پست درخواست بازبینی بدهیم. تا وقتی منتظر بازبینی است، `content` همچنان string خالی برمی‌گرداند. با تأیید، پست منتشر می‌شود و بعد از آن، فراخوانی `content` متن پست را می‌دهد.

دقت کنید تنها typeی که مستقیماً از crate به کار می‌بریم `Post` است. این type از state pattern استفاده می‌کند و یکی از سه state object را نگه می‌دارد: پیش‌نویس، در انتظار بازبینی یا منتشرشده. جابه‌جایی بین حالت‌ها به صورت داخلی در `Post` مدیریت می‌شود. فراخوانی methodها روی نمونهٔ `Post` می‌تواند حالت را تغییر دهد، اما کاربر خودش حالت‌ها را مدیریت نمی‌کند و نمی‌تواند اشتباهی پست را پیش از بازبینی منتشر کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-post-and-creating-a-new-instance-in-the-draft-state"></a>

#### تعریف `Post` و ساختن نمونهٔ تازه { #defining-post-and-creating-a-new-instance }

پیاده‌سازی library را شروع کنیم. به یک struct عمومی به نام `Post` نیاز داریم که متن را نگه دارد. پس با تعریف struct و یک associated function عمومی به نام `new` برای ساخت نمونهٔ `Post` شروع می‌کنیم، مثل نمونهٔ ۱۸-۱۲. یک trait خصوصی به نام `State` هم می‌سازیم تا رفتار لازم برای همهٔ state objectهای پست را مشخص کند.

`Post` در field خصوصی `state`، یک trait object به صورت `Box<dyn State>` داخل `Option<T>` نگه می‌دارد. کمی جلوتر دلیل نیاز به `Option<T>` روشن می‌شود.

<Listing number="18-12" file-name="src/lib.rs" caption="تعریف struct به نام `Post`، function به نام `new` برای ساخت نمونهٔ تازه، trait به نام `State` و struct به نام `Draft`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-12/src/lib.rs}}
```

</Listing>

`State` رفتار مشترک حالت‌های پست را تعریف می‌کند. state objectها `Draft`، `PendingReview` و `Published` هستند و همگی `State` را پیاده می‌کنند. فعلاً trait هیچ methodی ندارد و فقط `Draft` را تعریف می‌کنیم، چون پست باید کارش را از این حالت شروع کند.

هنگام ساخت `Post` تازه، در `state` یک `Some` می‌گذاریم که حاوی `Box` است. `Box` به نمونهٔ تازهٔ struct به نام `Draft` اشاره می‌کند. بنابراین هر `Post` تازه پیش‌نویس است. چون `state` خصوصی است، راهی برای ساختن `Post` در حالت دیگری نیست. در `Post::new`، field به نام `content` را با `String` تازه و خالی شروع می‌کنیم.

#### ذخیره کردن متن پست { #storing-the-text-of-the-post-content }

در نمونهٔ ۱۸-۱۱ دیدیم می‌خواهیم بتوانیم یک `&str` به method به نام `add_text` بدهیم تا به متن پست اضافه شود. این را به صورت method پیاده می‌کنیم و `content` را `pub` نمی‌کنیم، تا جلوتر method جداگانه‌ای داشته باشیم که روش خواندن دادهٔ آن را کنترل کند. پیاده‌سازی `add_text` ساده است. بخش نمونهٔ ۱۸-۱۳ را به block مربوط به `impl Post` اضافه می‌کنیم.

<Listing number="18-13" file-name="src/lib.rs" caption="پیاده‌سازی `add_text` برای اضافه کردن متن به `content` یک پست">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-13/src/lib.rs:here}}
```

</Listing>

method به نام `add_text` یک mutable reference به `self` می‌گیرد، چون داریم همان نمونهٔ `Post` را تغییر می‌دهیم. سپس `push_str` را روی `String` موجود در `content` صدا می‌زنیم و `text` را می‌دهیم تا به متن ذخیره‌شده اضافه شود. این رفتار به حالت پست بستگی ندارد، بنابراین جزئی از state pattern نیست. `add_text` اصلاً با `state` کاری ندارد، ولی بخشی از رفتار موردنیاز ماست.

<!-- Old headings. Do not remove or links may break. -->

<a id="ensuring-the-content-of-a-draft-post-is-empty"></a>

#### اطمینان از خالی بودن خروجیِ متن پیش‌نویس { #ensuring-that-the-content-of-a-draft-post-is-empty }

حتی وقتی با `add_text` پست را پر کردیم، `content` باید string slice خالی بدهد، چون پست هنوز پیش‌نویس است. اولین `assert_eq!` در نمونهٔ ۱۸-۱۱ همین را نشان می‌دهد. فعلاً ساده‌ترین پیاده‌سازی را می‌نویسیم که همیشه string slice خالی برمی‌گرداند. بعد از اینکه تغییر حالت برای انتشار پست را پیاده کردیم، آن را عوض می‌کنیم. تا اینجا پست فقط می‌تواند پیش‌نویس باشد، پس خروجی متن همیشه باید خالی بماند. پیاده‌سازی موقت در نمونهٔ ۱۸-۱۴ است.

<Listing number="18-14" file-name="src/lib.rs" caption="پیاده‌سازی موقت `content` روی `Post` که همیشه یک string slice خالی می‌دهد">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-14/src/lib.rs:here}}
```

</Listing>

با اضافه شدن `content`، همه‌چیز در نمونهٔ ۱۸-۱۱ تا اولین `assert_eq!` طبق انتظار کار می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="requesting-a-review-of-the-post-changes-its-state"></a>
<a id="requesting-a-review-changes-the-posts-state"></a>

#### تغییر حالت پست با درخواست بازبینی { #requesting-a-review-which-changes-the-posts-state }

مرحلهٔ بعدی افزودن امکان درخواست بازبینی است. این کار حالت را از `Draft` به `PendingReview` تغییر می‌دهد. کد آن را در نمونهٔ ۱۸-۱۵ می‌بینید.

<Listing number="18-15" file-name="src/lib.rs" caption="پیاده‌سازی `request_review` روی `Post` و trait به نام `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-15/src/lib.rs:here}}
```

</Listing>

به `Post` یک method عمومی به نام `request_review` می‌دهیم که mutable reference به `self` می‌گیرد. سپس روی حالت فعلی `Post` یک `request_review` داخلی صدا می‌زنیم. این method دوم حالت قبلی را مصرف می‌کند و حالت تازه‌ای برمی‌گرداند.

`request_review` را به `State` اضافه می‌کنیم تا همهٔ typeهایی که آن را پیاده می‌کنند، این method را هم داشته باشند. دقت کنید parameter اول به جای `self`، `&self` یا `&mut self`، به شکل `self: Box<Self>` است. پس method فقط وقتی معتبر است که روی `Box` حاوی type فراخوانی شود. این syntax، ownership مربوط به `Box<Self>` را می‌گیرد تا حالت قدیمی دیگر معتبر نباشد و `Post` بتواند به حالت تازه برود.

برای مصرف حالت قبلی، `request_review` باید ownership حالت را بگیرد. اینجا `Option` داخل field به نام `state` به کار می‌آید. با `take` مقدار `Some` را از `state` خارج می‌کنیم و جایش `None` می‌گذاریم، چون Rust اجازه نمی‌دهد fieldهای struct خالی بمانند. به این ترتیب مقدار `state` را از `Post` به بیرون move می‌کنیم، بدون اینکه borrow کنیم. بعد نتیجهٔ عملیات را در `state` می‌گذاریم.

برای گرفتن ownership مقدار `state`، لازم است موقتاً آن را `None` کنیم. جایگزینی مستقیم با کدی مثل `self.state = self.state.request_review();` کافی نیست. این کار تضمین می‌کند `Post` بعد از ساخت حالت تازه، نتواند حالت قبلی را دوباره به کار ببرد.

method به نام `request_review` روی `Draft`، نمونه‌ای تازه از struct به نام `PendingReview` درون `Box` می‌دهد. این حالت نشان می‌دهد پست منتظر بازبینی است. خود `PendingReview` هم `request_review` را پیاده می‌کند، اما تغییری نمی‌دهد. خودش را برمی‌گرداند، چون درخواست بازبینی دوباره برای پستی که از قبل در این حالت است نباید آن را عوض کند.

حالا مزیت state pattern معلوم می‌شود. method به نام `request_review` روی `Post`، فارغ از مقدار `state`، یکسان است. هر حالت مسئول قواعد خودش است.

فعلاً `content` روی `Post` همان string slice خالی را می‌دهد. حالا `Post` می‌تواند هم در `Draft` باشد، هم در `PendingReview` و می‌خواهیم رفتار هر دو برای متن یکسان باشد. نمونهٔ ۱۸-۱۱ تا دومین `assert_eq!` کار می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-the-approve-method-that-changes-the-behavior-of-content"></a>
<a id="adding-approve-to-change-the-behavior-of-content"></a>

#### تغییر رفتار `content` با اضافه کردن `approve` { #adding-approve-to-change-contents-behavior }

method به نام `approve` شبیه `request_review` است. `state` را به مقداری عوض می‌کند که حالت فعلی بعد از تأیید تعیین می‌کند، مثل نمونهٔ ۱۸-۱۶.

<Listing number="18-16" file-name="src/lib.rs" caption="پیاده‌سازی `approve` روی `Post` و trait به نام `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-16/src/lib.rs:here}}
```

</Listing>

`approve` را به trait به نام `State` اضافه می‌کنیم و یک struct تازه به نام `Published` می‌سازیم که آن را پیاده کند.

مثل رفتار `request_review` روی `PendingReview`، اگر `approve` را روی `Draft` صدا بزنیم، تغییری رخ نمی‌دهد، چون `approve` مقدار `self` را برمی‌گرداند. اگر آن را روی `PendingReview` صدا بزنیم، نمونه‌ای تازه از struct به نام `Published` درون `Box` می‌گیریم. `Published` trait به نام `State` را پیاده می‌کند و در هر دو method یعنی `request_review` و `approve`، خودش را برمی‌گرداند. در هر دو حالت پست باید منتشرشده بماند.

حالا باید `content` روی `Post` را به‌روز کنیم تا مقدار برگشتی به حالت فعلی `Post` بستگی داشته باشد. پس مسئولیت را به method به نام `content` روی `state` می‌سپاریم، مثل نمونهٔ ۱۸-۱۷.

<Listing number="18-17" file-name="src/lib.rs" caption="تغییر `content` روی `Post` تا کار را به `content` روی `State` بسپارد">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-17/src/lib.rs:here}}
```

</Listing>

چون می‌خواهیم قواعد داخل structهای پیاده‌کنندهٔ `State` بمانند، روی مقدار `state`، method به نام `content` را صدا می‌زنیم و نمونهٔ پست یعنی `self` را به آن می‌دهیم. نتیجهٔ همین فراخوانی از `Post` برمی‌گردد.

روی `Option` از `as_ref` استفاده می‌کنیم، چون از مقدار درون آن reference می‌خواهیم و قرار نیست ownership بگیریم. چون `state` از type به شکل `Option<Box<dyn State>>` است، `as_ref` به ما `Option<&Box<dyn State>>` می‌دهد. بدون آن خطا می‌گیریم، چون نمی‌توانیم `state` را از داخل `&self`، که فقط borrow شده، به بیرون move کنیم.

بعد `unwrap` را صدا می‌زنیم. می‌دانیم اینجا panic نمی‌کند، چون methodهای `Post` تضمین می‌کنند پس از اتمامشان `state` همیشه `Some` است. این همان حالتی است که در بخش [«وقتی بیشتر از compiler اطلاعات دارید»][more-info-than-rustc]<!-- ignore --> در فصل ۹ دیدیم. مقدار `None` ممکن نیست، هرچند compiler نمی‌تواند این را تشخیص دهد.

وقتی `content` را روی `&Box<dyn State>` صدا می‌زنیم، deref coercion روی `&` و `Box` اثر می‌گذارد تا method روی typeی اجرا شود که `State` را پیاده کرده است. در نتیجه باید `content` را به تعریف `State` اضافه کنیم. منطق انتخاب متن بر اساس حالت را همان‌جا می‌گذاریم، مثل نمونهٔ ۱۸-۱۸.

<Listing number="18-18" file-name="src/lib.rs" caption="افزودن method به نام `content` به trait به نام `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-18/src/lib.rs:here}}
```

</Listing>

پیاده‌سازی پیش‌فرض `content` یک string slice خالی می‌دهد. پس برای structهای `Draft` و `PendingReview` لازم نیست آن را جدا بنویسیم. struct به نام `Published` آن را override می‌کند تا مقدار `post.content` را برگرداند. این روش کار را آسان می‌کند، اما اجازه دادن به `State` برای تعیین متن `Post`، مرز مسئولیت این دو را کم‌رنگ می‌کند.

دقت کنید این method به lifetime annotation نیاز دارد. علت را در فصل ۱۰ دیدیم. reference به یک `post` به عنوان argument می‌گیریم و reference به بخشی از همان `post` می‌دهیم. پس lifetime مقدار خروجی به lifetime مربوط به `post` وابسته است.

کار تمام است و همهٔ نمونهٔ ۱۸-۱۱ کار می‌کند. state pattern را با قواعد انتشار پست پیاده کردیم. منطق این قواعد در state objectهاست و در بخش‌های مختلف `Post` پراکنده نشده است.

> ### چرا enum به کار نبریم؟ { #why-not-an-enum }
>
> شاید پرسیده باشید چرا یک enum با variantهای حالت‌های پست تعریف نکردیم. این هم راه‌حل معتبری است. آن را امتحان کنید و نتیجه را مقایسه کنید. یکی از عیب‌های enum این است که هر جا مقدار آن را بررسی کنید، به `match` یا چیزی شبیه آن برای همهٔ variantها نیاز دارید. شاید این کار از راه‌حل trait object تکراری‌تر شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="trade-offs-of-the-state-pattern"></a>

#### ارزیابی state pattern { #evaluating-the-state-pattern }

دیدیم Rust می‌تواند state pattern به شیوهٔ object-oriented را پیاده کند تا رفتار پست در هر حالت جداگانه مدیریت شود. methodهای روی `Post` از جزئیات این رفتارها خبر ندارند. به خاطر ساختار کد، برای دیدن همهٔ رفتارهای یک پست منتشرشده کافی است یک جا را بررسی کنید: پیاده‌سازی trait به نام `State` روی `Published`.

اگر راه دیگری بدون state pattern پیاده می‌کردیم، شاید داخل methodهای `Post` یا حتی در `main` عبارت‌های `match` می‌گذاشتیم تا حالت پست را بررسی کنند و رفتار همان‌جا تغییر کند. آن وقت برای فهمیدن همهٔ اثرهای منتشرشده بودن پست باید چند جای کد را بررسی می‌کردیم.

با state pattern، methodهای `Post` و جاهایی که از `Post` استفاده می‌کنند به `match` نیاز ندارند. برای افزودن حالت تازه هم فقط یک struct تازه اضافه و methodهای trait را روی همان struct پیاده می‌کنیم.

این پیاده‌سازی را می‌شود راحت گسترش داد. برای اینکه نگه‌داری کد مبتنی بر state pattern را در عمل ببینید، چند مورد از تمرین‌های زیر را امتحان کنید:

- یک method به نام `reject` اضافه کنید که `PendingReview` را به `Draft` برگرداند.
- برای رفتن به `Published` دو فراخوانی `approve` لازم باشد.
- افزودن متن فقط وقتی ممکن باشد که پست در `Draft` است. سرنخ: state object دربارهٔ تغییر مجاز روی متن تصمیم بگیرد، اما خودش `Post` را تغییر ندهد.

یکی از ضعف‌های state pattern این است که چون هر حالت گذارهایش را پیاده می‌کند، بعضی حالت‌ها به هم وابسته می‌شوند. اگر بین `PendingReview` و `Published` حالتی مثل `Scheduled` اضافه کنیم، باید `PendingReview` را هم تغییر دهیم تا به `Scheduled` برود. اگر با افزودن حالت تازه لازم نبود `PendingReview` را عوض کنیم، کار کمتر می‌شد، اما آن وقت باید design pattern دیگری انتخاب می‌کردیم.

ضعف دیگر این است که بخشی از منطق تکرار شده. شاید بخواهیم روی `State` پیاده‌سازی پیش‌فرض برای `request_review` و `approve` بگذاریم که فقط `self` برگردانند. اما وقتی `State` را به صورت trait object به کار می‌بریم، trait دقیقاً نمی‌داند type مشخص `self` چیست، بنابراین type خروجی در compile time معلوم نیست. این یکی از قواعد dyn compatibility است که قبل‌تر گفتیم.

نمونهٔ دیگر تکرار، شباهت میان `request_review` و `approve` روی `Post` است. هر دو روی `state` از `Option::take` استفاده می‌کنند. اگر حالت `Some` باشد، method هم‌نام روی مقدار داخلی را صدا می‌زنند و نتیجه را در `state` می‌گذارند. اگر روی `Post` methodهای زیادی با همین الگو داشتیم، شاید برای کم کردن تکرار macro تعریف می‌کردیم (بخش [«macroها»][macros]<!-- ignore --> در فصل ۲۰ را ببینید).

وقتی state pattern را دقیقاً مثل زبان‌های object-oriented پیاده می‌کنیم، از امکانات Rust به‌اندازهٔ ممکن بهره نمی‌بریم. ببینیم چطور می‌توان `blog` را تغییر داد تا حالت‌ها و گذارهای نامعتبر در compile time خطا بدهند.

### نمایش حالت و رفتار با typeها { #encoding-states-and-behavior-as-types }

اگر کمی متفاوت به state pattern نگاه کنیم، می‌توانیم هزینه‌ها و مزایای متفاوتی به دست بیاوریم. به جای پنهان کردن کامل حالت‌ها و گذارها از کد بیرونی، آن‌ها را در typeهای جدا بیان می‌کنیم. آن وقت type checker زبان Rust، استفاده از پیش‌نویس در جایی که فقط پست منتشرشده مجاز است را با خطای compiler متوقف می‌کند.

بخش اول `main` در نمونهٔ ۱۸-۱۱ را دوباره ببینید:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:here}}
```

</Listing>

همچنان با `Post::new` یک پست در حالت پیش‌نویس می‌سازیم و می‌توانیم متن به آن اضافه کنیم. اما به جای `content` که متن خالی بدهد، پیش‌نویس اصلاً method به نام `content` نخواهد داشت. اگر بخواهیم متن پیش‌نویس را بگیریم، compiler می‌گوید method وجود ندارد. در نتیجه نمی‌توانیم سهواً پیش‌نویس را در نسخهٔ واقعی برنامه نمایش دهیم، چون چنین کدی اصلاً compile نمی‌شود. در نمونهٔ ۱۸-۱۹ تعریف structهای `Post` و `DraftPost` و methodهای هر کدام را می‌بینید.

<Listing number="18-19" file-name="src/lib.rs" caption="`Post` با method به نام `content` و `DraftPost` بدون آن method">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-19/src/lib.rs}}
```

</Listing>

هر دو struct یعنی `Post` و `DraftPost` یک field خصوصی به نام `content` دارند که متن پست را نگه می‌دارد. دیگر field به نام `state` ندارند، چون حالت را در خود type نشان می‌دهیم. struct به نام `Post` برای پست منتشرشده است و method به نام `content` مقدار `content` را برمی‌گرداند.

همچنان `Post::new` داریم، اما به جای نمونهٔ `Post`، نمونهٔ `DraftPost` برمی‌گرداند. چون `content` خصوصی است و فعلاً هیچ functionی `Post` نمی‌دهد، الان نمی‌شود نمونه‌ای از `Post` ساخت.

`DraftPost` یک method به نام `add_text` دارد، پس مثل قبل به `content` متن اضافه می‌کنیم. اما method به نام `content` برای `DraftPost` تعریف نشده است. به این صورت برنامه تضمین می‌کند همهٔ پست‌ها به صورت پیش‌نویس شروع شوند و نتوانیم محتوای پیش‌نویس را نمایش دهیم. هر تلاش برای دور زدن این محدودیت‌ها خطای compiler می‌دهد.

<!-- Old headings. Do not remove or links may break. -->

<a id="implementing-transitions-as-transformations-into-different-types"></a>

پس چطور پست منتشرشده می‌گیریم؟ می‌خواهیم پیش‌نویس حتماً بازبینی و تأیید شود. متن پست در انتظار بازبینی هم نباید نمایش داده شود. برای اعمال این قواعد یک struct دیگر به نام `PendingReviewPost` اضافه می‌کنیم. `request_review` روی `DraftPost`، مقدار `PendingReviewPost` می‌دهد و `approve` روی `PendingReviewPost`، مقدار `Post` می‌دهد، مثل نمونهٔ ۱۸-۲۰.

<Listing number="18-20" file-name="src/lib.rs" caption="ساخت `PendingReviewPost` با `request_review` روی `DraftPost` و تبدیل آن به `Post` منتشرشده با `approve`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-20/src/lib.rs:here}}
```

</Listing>

methodهای `request_review` و `approve`، ownership مربوط به `self` را می‌گیرند. اولی `DraftPost` را مصرف می‌کند و به `PendingReviewPost` تبدیل می‌کند و دومی `PendingReviewPost` را مصرف می‌کند و `Post` منتشرشده می‌دهد. بنابراین مثلاً بعد از `request_review`، نمونهٔ قبلی `DraftPost` دیگر باقی نمانده است. `PendingReviewPost` هم مثل `DraftPost`، method به نام `content` ندارد، پس خواندن متنش خطای compiler می‌دهد. تنها راه گرفتن `Post` منتشرشده که `content` دارد، فراخوانی `approve` روی `PendingReviewPost` است و تنها راه گرفتن `PendingReviewPost`، فراخوانی `request_review` روی `DraftPost` است. به این ترتیب مراحل انتشار را در type system قرار دادیم.

در `main` هم باید کمی تغییر دهیم. `request_review` و `approve` نمونهٔ تازه می‌دهند و struct قبلی را تغییر نمی‌دهند. پس برای ذخیرهٔ خروجی، با چند `let post =` دیگر از shadowing استفاده می‌کنیم. assertهای مربوط به خالی بودن متنِ پیش‌نویس و پست در انتظار بازبینی هم دیگر ممکن و لازم نیستند. کدی که متن پست را در آن حالت‌ها بخواهد اصلاً compile نمی‌شود. `main` تازه را در نمونهٔ ۱۸-۲۱ می‌بینید.

<Listing number="18-21" file-name="src/main.rs" caption="تغییر `main` برای استفاده از پیاده‌سازی تازهٔ مراحل انتشار">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-21/src/main.rs}}
```

</Listing>

چون در `main` لازم شد `post` را دوباره تعریف کنیم، این پیاده‌سازی دقیقاً شبیه state pattern به سبک object-oriented نیست. تغییر حالت‌ها کاملاً در پیاده‌سازی `Post` پنهان نشده‌اند. در عوض به کمک type system و بررسی compile time، حالت نامعتبر عملاً قابل ساختن نیست. بنابراین بعضی bugها، مثل نمایش محتوای پستی که هنوز منتشر نشده، قبل از رسیدن به نسخهٔ عملیاتی کشف می‌شوند.

تمرین‌های ابتدای بخش را روی نسخهٔ `blog` در نمونهٔ ۱۸-۲۱ امتحان کنید و ببینید این طراحی چه مزایا و هزینه‌هایی دارد. شاید بعضی از تمرین‌ها همین حالا در این نسخه قابل انجام باشند.

دیدیم Rust می‌تواند design patternهای object-oriented را اجرا کند و در عین حال الگوهای دیگری مثل نمایش state در type system هم دارد. هر الگو دادوستد خودش را دارد. شاید به الگوهای object-oriented عادت داشته باشید، اما اگر مسئله را با قابلیت‌های Rust دوباره بررسی کنید، می‌توانید بعضی bugها را در compile time بگیرید. به خاطر تفاوت‌هایی مانند ownership، راه object-oriented همیشه بهترین انتخاب در Rust نیست.

## جمع‌بندی { #summary }

صرف‌نظر از اینکه Rust را object-oriented می‌دانید یا نه، حالا می‌دانید با trait object می‌توان بخشی از امکانات این سبک را در Rust به دست آورد. dynamic dispatch در برابر کمی هزینه در runtime، انعطاف بیشتری به کد می‌دهد. با این انعطاف می‌توان الگوهای object-oriented را پیاده کرد و نگه‌داری بعضی بخش‌ها را آسان‌تر کرد. Rust ویژگی‌های دیگری مثل ownership هم دارد که در زبان‌های object-oriented معمولاً وجود ندارند. الگوهای object-oriented همیشه بهترین راه بهره گرفتن از نقاط قوت Rust نیستند، اما یکی از انتخاب‌ها هستند.

فصل بعد سراغ pattern می‌رویم، ویژگی دیگری که به Rust انعطاف می‌دهد. در چند جای کتاب کوتاه از آن استفاده کردیم، اما هنوز همهٔ کاربردهایش را ندیده‌ایم.

{{#quiz ../quizzes/ch17-03-oo-design-patterns.toml}}

[more-info-than-rustc]: ch09-03-to-panic-or-not-to-panic.html#cases-in-which-you-have-more-information-than-the-compiler
[macros]: ch20-05-macros.html#macros
