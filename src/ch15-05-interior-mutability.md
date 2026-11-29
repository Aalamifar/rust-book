## `RefCell<T>` و الگوی interior mutability { #refcellt-and-the-interior-mutability-pattern }

**interior mutability** یک design pattern در Rust است که به شما اجازه می‌دهد حتی زمانی که referenceهای immutable به یک داده وجود دارند، آن داده را تغییر دهید؛ کاری که طبق قوانین borrowing معمولاً مجاز نیست. این الگو برای تغییر داده از کد `unsafe` درون یک data structure استفاده می‌کند تا بتواند از قواعد معمول Rust دربارهٔ Mutation و borrowing عبور کند. کد `unsafe` به compiler اعلام می‌کند که به‌جای اتکا به بررسی خودکار compiler، خودمان قوانین را بررسی می‌کنیم. در فصل ۲۰ بیشتر دربارهٔ کد `unsafe` صحبت خواهیم کرد.

فقط زمانی می‌توانیم از typeهایی استفاده کنیم که الگوی interior mutability را به کار می‌گیرند که بتوانیم اطمینان حاصل کنیم قوانین borrowing در runtime رعایت می‌شوند؛ حتی اگر compiler نتواند این موضوع را تضمین کند. سپس کد `unsafe` موردنیاز درون یک Safe API قرار می‌گیرد و type بیرونی همچنان immutable باقی می‌ماند.

برای بررسی این مفهوم، type `RefCell<T>` را مطالعه می‌کنیم که از الگوی interior mutability پیروی می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="enforcing-borrowing-rules-at-runtime-with-refcellt"></a>

### اعمال قوانین borrowing در runtime { #enforcing-borrowing-rules-at-runtime }

برخلاف `Rc<T>`، type `RefCell<T>` نشان‌دهندهٔ Single ownership روی داده‌ای است که در خود نگه می‌دارد. پس چه چیزی `RefCell<T>` را از typeای مانند `Box<T>` متمایز می‌کند؟ قوانین borrowing را که در فصل ۴ یاد گرفتید به خاطر بیاورید:

- در هر لحظه می‌توانید **یا** یک mutable reference داشته باشید **یا** هر تعداد immutable reference؛ اما نمی‌توانید هر دو را هم‌زمان داشته باشید.
- referenceها باید همیشه معتبر باشند.

در referenceها و `Box<T>`، Invariantهای مربوط به قوانین borrowing در compile time اعمال می‌شوند. اما در `RefCell<T>` این Invariantها در **runtime** بررسی می‌شوند. اگر با referenceها این قوانین را نقض کنید، خطای compiler دریافت می‌کنید؛ اما اگر با `RefCell<T>` این قوانین را نقض کنید، برنامه Panic می‌کند و از اجرا خارج می‌شود.

مزیت بررسی قوانین borrowing در compile time این است که خطاها زودتر در فرایند توسعه شناسایی می‌شوند و چون تمام تحلیل‌ها پیش از اجرا انجام شده‌اند، هیچ تأثیری بر عملکرد runtime ندارند. به همین دلایل، در بیشتر موارد بررسی قوانین borrowing در compile time بهترین انتخاب است و به همین خاطر رفتار پیش‌فرض Rust محسوب می‌شود.

در مقابل، مزیت بررسی قوانین borrowing در runtime این است که برخی سناریوهای Memory-safe مجاز می‌شوند؛ سناریوهایی که بررسی‌های compile time آن‌ها را رد می‌کردند. Static Analysis، مانند کاری که Rust compiler انجام می‌دهد، ذاتاً محافظه‌کارانه است. تشخیص برخی ویژگی‌های کد از طریق تحلیل آن غیرممکن است. مشهورترین نمونه، **Halting Problem** است که بررسی آن خارج از محدودهٔ این کتاب است، اما موضوع جالبی برای مطالعه به شمار می‌رود.

از آنجا که انجام برخی تحلیل‌ها غیرممکن است، اگر Rust نتواند مطمئن شود کد با قوانین ownership مطابقت دارد، ممکن است یک برنامهٔ صحیح را نیز رد کند؛ این همان رویکرد محافظه‌کارانه است. اگر Rust یک برنامهٔ نادرست را بپذیرد، کاربران دیگر نمی‌توانند به تضمین‌هایی که Rust ارائه می‌کند اعتماد کنند. اما اگر Rust یک برنامهٔ صحیح را رد کند، برنامه‌نویس با زحمت و محدودیت روبه‌رو می‌شود، ولی اتفاق فاجعه‌باری رخ نمی‌دهد. type `RefCell<T>` زمانی مفید است که مطمئن هستید کدتان قوانین borrowing را رعایت می‌کند، اما compiler نمی‌تواند این موضوع را تشخیص دهد و تضمین کند.

مشابه `Rc<T>`، type `RefCell<T>` فقط برای سناریوهای Single-threaded مناسب است و اگر تلاش کنید از آن در یک Context چندنخی استفاده کنید، با خطای Compile مواجه می‌شوید. در فصل ۱۶ دربارهٔ روش دستیابی به قابلیت‌های `RefCell<T>` در یک برنامهٔ Multithreaded صحبت خواهیم کرد.

در اینجا دلایل انتخاب `Box<T>`، `Rc<T>` یا `RefCell<T>` را مرور می‌کنیم:

- `Rc<T>` امکان Multiple ownership روی یک دادهٔ مشترک را فراهم می‌کند؛ درحالی‌که `Box<T>` و `RefCell<T>` فقط یک owner دارند.
- `Box<T>` امکان borrow کردن به‌صورت immutable یا mutable را فراهم می‌کند و این borrowها در compile time بررسی می‌شوند. `Rc<T>` فقط immutable borrow را مجاز می‌داند که در compile time بررسی می‌شود. `RefCell<T>` هم immutable borrow و هم mutable borrow را مجاز می‌داند، اما بررسی آن‌ها در runtime انجام می‌شود.
- از آنجا که `RefCell<T>` اجازهٔ mutable borrowهایی را می‌دهد که در runtime بررسی می‌شوند، حتی وقتی خود `RefCell<T>` immutable است نیز می‌توانید مقدار داخل آن را تغییر دهید.

تغییر مقدار داخل یک مقدار immutable همان الگوی interior mutability است. بیایید موقعیتی را بررسی کنیم که این الگو در آن مفید است و ببینیم چگونه چنین کاری امکان‌پذیر می‌شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="interior-mutability-a-mutable-borrow-to-an-immutable-value"></a>

### استفاده از interior mutability { #using-interior-mutability }

یکی از پیامدهای قوانین borrowing این است که وقتی یک مقدار immutable دارید، نمی‌توانید آن را به‌صورت mutable borrow کنید. برای مثال، کد زیر Compile نمی‌شود:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/src/main.rs}}
```

اگر تلاش کنید این کد را Compile کنید، خطای زیر را دریافت خواهید کرد:

```console
{{#include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/output.txt}}
```

بااین‌حال، موقعیت‌هایی وجود دارند که در آن‌ها مفید است یک مقدار بتواند در methodهای خودش تغییر کند، اما از دید کدهای دیگر immutable به نظر برسد. کد بیرون از methodهای آن مقدار نباید قادر به تغییرش باشد. استفاده از `RefCell<T>` یکی از راه‌های دستیابی به interior mutability است؛ اما `RefCell<T>` قوانین borrowing را به‌طور کامل کنار نمی‌گذارد. borrow Checker در compiler این نوع interior mutability را مجاز می‌داند و قوانین borrowing به‌جای compile time در runtime بررسی می‌شوند. اگر این قوانین را نقض کنید، به‌جای خطای compiler با `panic!` روبه‌رو خواهید شد.

بیایید یک مثال کاربردی را بررسی کنیم که در آن می‌توانیم از `RefCell<T>` برای تغییر یک مقدار immutable استفاده کنیم و ببینیم چرا این قابلیت مفید است.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-use-case-for-interior-mutability-mock-objects"></a>

#### تست‌کردن با mock objectها { #testing-with-mock-objects }

گاهی برنامه‌نویس هنگام تست از یک type به‌جای type دیگری استفاده می‌کند تا رفتار مشخصی را مشاهده کند و بررسی کند که آیا آن رفتار به‌درستی پیاده‌سازی شده است یا نه. به این type جایگزین **test Double** می‌گویند. آن را مانند بدل‌کار در فیلم‌سازی در نظر بگیرید؛ فردی که به‌جای بازیگر قرار می‌گیرد تا صحنه‌ای دشوار را اجرا کند. test Doubleها هنگام اجرای تست، نقش typeهای دیگر را بر عهده می‌گیرند. **mock object**ها نوع مشخصی از test Doubleها هستند که اتفاقات رخ‌داده در طول تست را ثبت می‌کنند تا بتوانید بررسی کنید آیا عملیات موردنظر به‌درستی انجام شده‌اند یا خیر.

Rust دقیقاً به همان معنایی که برخی زبان‌های دیگر از Object استفاده می‌کنند، Object ندارد و برخلاف بعضی زبان‌ها، قابلیت mock object نیز در standard library آن تعبیه نشده است. بااین‌حال قطعاً می‌توانید structای ایجاد کنید که همان هدف را برآورده کند.

سناریویی را که قرار است تست کنیم در نظر بگیرید: یک library می‌سازیم که مقداری را در برابر یک مقدار حداکثری دنبال می‌کند و بر اساس میزان نزدیکی مقدار فعلی به مقدار حداکثری، پیام‌هایی ارسال می‌کند. برای مثال، این library می‌تواند برای پیگیری سهمیهٔ تعداد API Callهایی استفاده شود که یک کاربر مجاز به انجام آن‌هاست.

library ما فقط قابلیت پیگیری فاصلهٔ مقدار فعلی تا مقدار حداکثری و تعیین پیام مناسب در زمان‌های مختلف را فراهم می‌کند. انتظار داریم Applicationهایی که از library استفاده می‌کنند، سازوکار ارسال پیام‌ها را خودشان فراهم کنند: Application می‌تواند پیام را مستقیماً به کاربر نمایش دهد، Email ارسال کند، Text Message بفرستد یا کار دیگری انجام دهد. library نیازی ندارد از جزئیات این کار مطلع باشد. تنها چیزی که نیاز دارد مقداری است که traitای را که ما به نام `Messenger` ارائه می‌کنیم پیاده‌سازی کرده باشد. Listing 15-20 کد library را نشان می‌دهد.

<Listing number="15-20" file-name="src/lib.rs" caption="یک library برای پیگیری میزان نزدیکی مقدار به مقدار حداکثری و هشدار در سطوح مشخص">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-20/src/lib.rs}}
```

</Listing>

یکی از بخش‌های مهم این کد آن است که trait `Messenger` متدی به نام `send` دارد که یک immutable reference به `self` و متن پیام را دریافت می‌کند. این trait همان Interfaceای است که mock object ما باید پیاده‌سازی کند تا بتوان از Mock به همان شکلی استفاده کرد که از یک Object واقعی استفاده می‌شود. بخش مهم دیگر این است که می‌خواهیم رفتار متد `set_value` در `LimitTracker` را تست کنیم. می‌توانیم مقداری را که به parameter `value` می‌دهیم تغییر دهیم، اما متد `set_value` چیزی برنمی‌گرداند که بتوانیم روی آن Assertion بنویسیم. می‌خواهیم بتوانیم بگوییم اگر یک `LimitTracker` با مقداری که trait `Messenger` را پیاده‌سازی کرده و مقدار مشخصی برای `max` ایجاد کنیم، وقتی عددهای مختلفی را به `value` می‌دهیم، Messenger باید پیام‌های مناسب را برای ارسال دریافت کند.

به mock objectای نیاز داریم که به‌جای ارسال Email یا Text Message هنگام فراخوانی `send`، فقط پیام‌هایی را که از آن خواسته شده ارسال کند ثبت کند. می‌توانیم یک نمونهٔ جدید از mock object ایجاد کنیم، یک `LimitTracker` بسازیم که از آن Mock استفاده می‌کند، متد `set_value` را روی `LimitTracker` فراخوانی کنیم و سپس بررسی کنیم آیا mock object پیام‌هایی را که انتظار داریم ثبت کرده است یا نه. Listing 15-21 تلاشی برای پیاده‌سازی چنین mock objectای را نشان می‌دهد؛ اما borrow Checker اجازهٔ این کار را نمی‌دهد.

<Listing number="15-21" file-name="src/lib.rs" caption="تلاش برای پیاده‌سازی `MockMessenger` که borrow Checker آن را مجاز نمی‌داند">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-21/src/lib.rs:here}}
```

</Listing>

این کد تست structای به نام `MockMessenger` تعریف می‌کند که یک Field به نام `sent_messages` دارد. این Field یک `Vec` از مقدارهای `String` است تا پیام‌هایی را که Mock باید ارسال کند ثبت کند. همچنین یک Associated function `new` تعریف می‌کنیم تا ساختن مقدارهای جدید `MockMessenger` که با فهرستی خالی از پیام‌ها شروع می‌شوند آسان باشد. سپس trait `Messenger` را برای `MockMessenger` پیاده‌سازی می‌کنیم تا بتوانیم یک `MockMessenger` را به `LimitTracker` بدهیم. در تعریف متد `send`، پیام دریافتی به‌عنوان parameter را می‌گیریم و آن را در فهرست `sent_messages` متعلق به `MockMessenger` ذخیره می‌کنیم.

در تست، بررسی می‌کنیم وقتی به `LimitTracker` گفته می‌شود مقدار `value` را روی عددی بیشتر از ۷۵ درصد مقدار `max` تنظیم کند، چه اتفاقی می‌افتد. ابتدا یک `MockMessenger` جدید می‌سازیم که فهرست پیام‌های آن خالی است. سپس یک `LimitTracker` جدید ایجاد می‌کنیم و referenceای به `MockMessenger` جدید و مقدار `100` را برای `max` به آن می‌دهیم. متد `set_value` را روی `LimitTracker` با مقدار `80` فراخوانی می‌کنیم که بیشتر از ۷۵ درصدِ ۱۰۰ است. سپس Assertion می‌نویسیم که فهرست پیام‌های ثبت‌شده در `MockMessenger` باید اکنون شامل یک پیام باشد.

اما همان‌طور که در ادامه می‌بینید، این تست یک مشکل دارد:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-21/output.txt}}
```

نمی‌توانیم `MockMessenger` را برای ثبت پیام‌ها تغییر دهیم؛ زیرا متد `send` یک immutable reference به `self` دریافت می‌کند. همچنین نمی‌توانیم پیشنهاد پیام خطا را بپذیریم و در پیاده‌سازی متد و تعریف trait، از `&mut self` استفاده کنیم. نمی‌خواهیم صرفاً به‌خاطر تست، trait `Messenger` را تغییر دهیم. در عوض باید راهی پیدا کنیم که کد تست با طراحی فعلی ما به‌درستی کار کند.

این دقیقاً موقعیتی است که interior mutability می‌تواند کمک کند! فیلد `sent_messages` را داخل یک `RefCell<T>` ذخیره می‌کنیم تا متد `send` بتواند آن را تغییر دهد و پیام‌هایی را که مشاهده کرده‌ایم در آن ثبت کند. Listing 15-22 شکل این پیاده‌سازی را نشان می‌دهد.

<Listing number="15-22" file-name="src/lib.rs" caption="استفاده از `RefCell<T>` برای تغییر مقدار داخلی، درحالی‌که مقدار بیرونی immutable در نظر گرفته می‌شود">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-22/src/lib.rs:here}}
```

</Listing>

اکنون type فیلد `sent_messages` به‌جای `Vec<String>` برابر با `RefCell<Vec<String>>` است. در function `new` یک نمونهٔ جدید از `RefCell<Vec<String>>` می‌سازیم که یک Vector خالی را در بر می‌گیرد.

در پیاده‌سازی متد `send`، parameter اول همچنان یک immutable borrow از `self` است و با تعریف trait مطابقت دارد. متد `borrow_mut` را روی `RefCell<Vec<String>>` موجود در `self.sent_messages` فراخوانی می‌کنیم تا mutable referenceای به مقدار داخل `RefCell<Vec<String>>`، یعنی Vector، به دست آوریم. سپس می‌توانیم متد `push` را روی mutable reference مربوط به Vector فراخوانی کنیم تا پیام‌هایی را که در طول تست ارسال شده‌اند ثبت کنیم.

آخرین تغییری که باید انجام دهیم مربوط به Assertion است: برای مشاهدهٔ تعداد آیتم‌های داخل Vector، متد `borrow` را روی `RefCell<Vec<String>>` فراخوانی می‌کنیم تا یک immutable reference به Vector به دست آوریم.

اکنون که نحوهٔ استفاده از `RefCell<T>` را دیدید، بیایید با جزئیات بیشتری بررسی کنیم که چگونه کار می‌کند!

<!-- Old headings. Do not remove or links may break. -->

<a id="keeping-track-of-borrows-at-runtime-with-refcellt"></a>

#### پیگیری borrowها در runtime { #tracking-borrows-at-runtime }

هنگام ایجاد immutable reference و mutable reference، به‌ترتیب از Syntaxهای `&` و `&mut` استفاده می‌کنیم. اما با `RefCell<T>` از متدهای `borrow` و `borrow_mut` استفاده می‌کنیم که بخشی از Safe API متعلق به `RefCell<T>` هستند. متد `borrow` نوع smart pointer به نام `Ref<T>` را برمی‌گرداند و متد `borrow_mut` نوع smart pointer به نام `RefMut<T>` را برمی‌گرداند. هر دو type، trait `Deref` را پیاده‌سازی می‌کنند؛ بنابراین می‌توانیم مانند referenceهای معمولی با آن‌ها کار کنیم.

`RefCell<T>` تعداد smart pointerهای `Ref<T>` و `RefMut<T>` را که در حال حاضر فعال هستند دنبال می‌کند. هر بار که `borrow` را فراخوانی می‌کنیم، `RefCell<T>` شمارندهٔ borrowهای immutable فعال را افزایش می‌دهد. وقتی یک مقدار `Ref<T>` از scope خارج می‌شود، تعداد borrowهای immutable یک واحد کاهش پیدا می‌کند. درست مانند قوانین borrowing در compile time، `RefCell<T>` در هر لحظه یا تعداد زیادی immutable borrow یا فقط یک mutable borrow را مجاز می‌داند.

اگر تلاش کنیم این قوانین را نقض کنیم، به‌جای دریافت خطای compiler ــ همان‌طور که در صورت استفاده از referenceها رخ می‌دهد ــ پیاده‌سازی `RefCell<T>` در runtime باعث Panic می‌شود. Listing 15-23 نسخهٔ تغییریافته‌ای از پیاده‌سازی `send` در Listing 15-22 را نشان می‌دهد. عمداً تلاش می‌کنیم دو mutable borrow را در یک scope فعال ایجاد کنیم تا ببینیم `RefCell<T>` چگونه در runtime جلوی این کار را می‌گیرد.

<Listing number="15-23" file-name="src/lib.rs" caption="ایجاد دو mutable reference در یک scope برای مشاهدهٔ Panic کردن `RefCell<T>`">

```rust,ignore,panics
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-23/src/lib.rs:here}}
```

</Listing>

متغیری به نام `one_borrow` را برای smart pointer از نوع `RefMut<T>` ایجاد می‌کنیم که از `borrow_mut` برگردانده شده است. سپس به همین روش یک mutable borrow دیگر در متغیر `two_borrow` ایجاد می‌کنیم. در نتیجه دو mutable reference در یک scope داریم که مجاز نیست. وقتی تست‌های library را اجرا می‌کنیم، کد Listing 15-23 بدون هیچ خطایی Compile می‌شود، اما تست شکست می‌خورد:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-23/output.txt}}
```

توجه کنید که کد با پیام `already borrowed: BorrowMutError` دچار Panic شده است. این همان روشی است که `RefCell<T>` برای مدیریت نقض قوانین borrowing در runtime به کار می‌گیرد.

انتخاب بررسی خطاهای borrowing در runtime به‌جای compile time، همان‌طور که در این مثال انجام دادیم، یعنی ممکن است اشتباهات کد را دیرتر در فرایند توسعه پیدا کنید؛ شاید حتی تا زمانی که کد شما در Production Deploy شده باشد. همچنین کد شما به‌دلیل پیگیری borrowها در runtime به‌جای compile time، اندکی سربار عملکردی خواهد داشت. بااین‌حال، استفاده از `RefCell<T>` امکان نوشتن mock objectای را فراهم می‌کند که می‌تواند خودش را تغییر دهد تا پیام‌هایی را که دریافت کرده ثبت کند؛ آن هم در Contextای که فقط مقدارهای immutable مجاز هستند. با وجود این Trade-offها، می‌توانید از `RefCell<T>` برای دستیابی به قابلیت‌هایی فراتر از آنچه referenceهای معمولی ارائه می‌کنند استفاده کنید.

<!-- Old headings. Do not remove or links may break. -->

<a id="having-multiple-owners-of-mutable-data-by-combining-rc-t-and-ref-cell-t"></a>
<a id="allowing-multiple-owners-of-mutable-data-with-rct-and-refcellt"></a>

### داشتن چند owner برای دادهٔ mutable { #allowing-multiple-owners-of-mutable-data }

یکی از روش‌های رایج استفاده از `RefCell<T>`، ترکیب آن با `Rc<T>` است. به یاد بیاورید که `Rc<T>` امکان داشتن چند owner برای یک داده را فراهم می‌کند، اما فقط دسترسی immutable به آن داده را می‌دهد. اگر یک `Rc<T>` داشته باشید که `RefCell<T>` را در خود نگه می‌دارد، می‌توانید مقداری داشته باشید که هم چند owner دارد و هم قابل تغییر است!

برای مثال، مثال cons list در Listing 15-18 را به یاد بیاورید که در آن از `Rc<T>` استفاده کردیم تا چند لیست بتوانند در ownership یک لیست دیگر شریک شوند. از آنجا که `Rc<T>` فقط مقدارهای immutable را نگه می‌دارد، پس از ایجاد لیست نمی‌توانیم هیچ‌یک از مقدارهای آن را تغییر دهیم. حالا `RefCell<T>` را برای قابلیت تغییر مقدارهای داخل لیست به آن اضافه می‌کنیم. Listing 15-24 نشان می‌دهد که با استفاده از `RefCell<T>` در تعریف `Cons` می‌توانیم مقدار ذخیره‌شده در تمام لیست‌ها را تغییر دهیم.

<Listing number="15-24" file-name="src/main.rs" caption="استفاده از `Rc<RefCell<i32>>` برای ایجاد `List`ای که می‌توانیم آن را تغییر دهیم">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-24/src/main.rs}}
```

</Listing>

مقداری ایجاد می‌کنیم که نمونه‌ای از `Rc<RefCell<i32>>` است و آن را در متغیری به نام `value` ذخیره می‌کنیم تا بعداً بتوانیم مستقیماً به آن دسترسی داشته باشیم. سپس لیستی در `a` ایجاد می‌کنیم که Variant آن از نوع `Cons` است و `value` را در خود نگه می‌دارد. باید `value` را Clone کنیم تا هم `a` و هم `value` مالک مقدار داخلی `5` باشند؛ به‌جای اینکه ownership از `value` به `a` منتقل شود یا `a` از `value` borrow کند.

لیست `a` را داخل یک `Rc<T>` قرار می‌دهیم تا وقتی لیست‌های `b` و `c` را ایجاد می‌کنیم، هر دو بتوانند به `a` اشاره کنند؛ درست همان کاری که در Listing 15-18 انجام دادیم.

پس از ایجاد لیست‌های `a`، `b` و `c`، می‌خواهیم عدد ۱۰ را به مقدار موجود در `value` اضافه کنیم. این کار را با فراخوانی `borrow_mut` روی `value` انجام می‌دهیم. این فراخوانی از قابلیت Automatic Dereferencing که در فصل ۴ بررسی کردیم استفاده می‌کند تا `Rc<T>` را Dereference کرده و به مقدار داخلی `RefCell<T>` برسد. متد `borrow_mut` یک smart pointer از نوع `RefMut<T>` برمی‌گرداند و با استفاده از Dereference Operator روی آن، مقدار داخلی را تغییر می‌دهیم.

وقتی `a`، `b` و `c` را چاپ می‌کنیم، می‌بینیم که مقدار تغییر‌یافتهٔ `15` را دارند، نه `5`:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-24/output.txt}}
```

این روش واقعاً جالب است! با استفاده از `RefCell<T>`، یک مقدار `List` داریم که از بیرون immutable به نظر می‌رسد. اما می‌توانیم از متدهای `RefCell<T>` که دسترسی به قابلیت interior mutability را فراهم می‌کنند استفاده کنیم تا هر زمان لازم بود دادهٔ خود را تغییر دهیم. بررسی قوانین borrowing در runtime از ما در برابر data race محافظت می‌کند و گاهی ارزش دارد برای دستیابی به این انعطاف‌پذیری در data structureها، کمی از سرعت صرف‌نظر کنیم. توجه کنید که `RefCell<T>` برای کدهای Multithreaded مناسب نیست! `Mutex<T>` نسخهٔ Thread-safe از `RefCell<T>` است و در فصل ۱۶ دربارهٔ آن صحبت خواهیم کرد.

{{#quiz ../quizzes/ch15-05-interior-mutability.toml}}

[wheres-the---operator]: ch05-03-method-syntax.html#wheres-the---operator
