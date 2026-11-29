## ویژگی‌های زبان‌های object-oriented { #characteristics-of-object-oriented-languages }

در جامعهٔ برنامه‌نویسی توافقی نیست که یک زبان دقیقاً چه قابلیت‌هایی باید داشته باشد تا object-oriented به حساب بیاید. Rust از چندین سبک برنامه‌نویسی، از جمله OOP، اثر گرفته است. مثلاً در فصل ۱۳ قابلیت‌هایی را بررسی کردیم که از functional programming آمده‌اند. با این حال می‌توان گفت زبان‌های OOP معمولاً چند ویژگی مشترک دارند: object، encapsulation و inheritance. ببینیم این ویژگی‌ها چه معنایی دارند و Rust از کدام پشتیبانی می‌کند.

### object داده و رفتار را کنار هم نگه می‌دارد { #objects-contain-data-and-behavior }

کتاب _Design Patterns: Elements of Reusable Object-Oriented Software_ نوشتهٔ Erich Gamma، Richard Helm، Ralph Johnson و John Vlissides (Addison-Wesley، ۱۹۹۴) که با نام _Gang of Four_ هم شناخته می‌شود، فهرستی از design patternهای object-oriented دارد. این کتاب OOP را این‌طور تعریف می‌کند:

> برنامه‌های object-oriented از object ساخته می‌شوند. یک **object** داده و رویه‌هایی را که روی آن داده کار می‌کنند کنار هم می‌گذارد. به این رویه‌ها معمولاً **method** یا **operation** می‌گویند.

طبق این تعریف، Rust یک زبان object-oriented است. struct و enum داده دارند و با blockهای `impl` برایشان method تعریف می‌کنیم. به struct یا enum دارای method معمولاً object _نمی‌گوییم_، ولی طبق تعریف Gang of Four همان قابلیت را دارند.

### پنهان کردن جزئیات پیاده‌سازی با encapsulation { #encapsulation-that-hides-implementation-details }

ویژگی دیگر OOP، _encapsulation_ است. یعنی کدی که یک object را به کار می‌برد به جزئیات پیاده‌سازی آن دسترسی ندارد. تنها راه تعامل با object استفاده از API عمومی آن است. کد بیرونی نباید بتواند مستقیم وارد ساختار داخلی object شود و داده یا رفتارش را تغییر دهد. به این ترتیب می‌توانید پیاده‌سازی داخلی object را تغییر دهید یا بازآرایی کنید، بدون اینکه کد استفاده‌کننده عوض شود.

در فصل ۷ دیدیم چطور این مرز را تعریف کنیم. با keyword به نام `pub` مشخص می‌کنیم کدام module، type، function و method عمومی باشد. موارد دیگر به‌طور پیش‌فرض private هستند. مثلاً یک struct به نام `AveragedCollection` تعریف می‌کنیم که یک field برای vectorی از `i32` دارد. می‌توانیم field دیگری برای متوسط اعداد برداریم تا هر بار کسی متوسط را خواست، لازم نباشد دوباره آن را حساب کنیم. در واقع `AveragedCollection` نتیجهٔ محاسبه را cache می‌کند. تعریفش در نمونهٔ ۱۸-۱ آمده است.

<Listing number="18-1" file-name="src/lib.rs" caption="struct به نام `AveragedCollection` که فهرست عددهای صحیح و متوسطشان را نگه می‌دارد">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-01/src/lib.rs}}
```

</Listing>

struct با `pub` علامت خورده تا کد بیرونی بتواند آن را به کار ببرد، ولی fieldهایش private هستند. اینجا اهمیت دارد، چون با هر بار افزودن یا حذف آیتم باید متوسط را هم به‌روز کنیم. برای این کار methodهای `add`، `remove` و `average` را طبق نمونهٔ ۱۸-۲ روی struct پیاده می‌کنیم.

<Listing number="18-2" file-name="src/lib.rs" caption="پیاده‌سازی methodهای عمومی `add`، `remove` و `average` روی `AveragedCollection`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-02/src/lib.rs:here}}
```

</Listing>

برای دسترسی یا تغییر دادهٔ یک نمونه از `AveragedCollection` فقط از methodهای عمومی `add`، `remove` و `average` استفاده می‌کنیم. وقتی آیتمی با `add` به `list` اضافه یا با `remove` از آن حذف می‌شود، هر دو از method خصوصی `update_average` کمک می‌گیرند تا field به نام `average` به‌روز بماند.

fieldهای `list` و `average` را private نگه می‌داریم تا کد بیرونی نتواند مستقیم آیتمی به `list` اضافه یا از آن حذف کند. وگرنه بعد از تغییر `list` ممکن بود `average` با داده‌ها هماهنگ نباشد. method به نام `average` مقدار field هم‌نامش را برمی‌گرداند. در نتیجه کد بیرونی می‌تواند متوسط را بخواند اما نمی‌تواند آن را عوض کند.

چون جزئیات پیاده‌سازی `AveragedCollection` را با encapsulation پنهان کردیم، بعداً می‌توانیم آن‌ها را تغییر دهیم. مثلاً برای `list` از `HashSet<i32>` به جای `Vec<i32>` استفاده کنیم. تا وقتی signature مربوط به methodهای عمومی `add`، `remove` و `average` همان باشد، کد بیرونی نیازی به تغییر ندارد. اگر `list` را عمومی کرده بودیم، چه بسا لازم می‌شد آن کد را هم تغییر دهیم، چون methodهای افزودن و حذف در `HashSet<i32>` و `Vec<i32>` فرق دارند.

اگر encapsulation شرط object-oriented بودن باشد، Rust آن را دارد. اختیار انتخاب `pub` برای بخش‌های مختلف کد به ما اجازه می‌دهد جزئیات پیاده‌سازی را پنهان کنیم.

### inheritance برای رابطهٔ typeها و استفادهٔ دوباره از کد { #inheritance-as-a-type-system-and-as-code-sharing }

_inheritance_ سازوکاری است که با آن یک object بخش‌هایی از تعریف object دیگری را به ارث می‌برد. به این ترتیب داده و رفتار object والد را بدون تعریف دوباره در اختیار دارد.

اگر inheritance شرط لازم برای object-oriented بودن باشد، Rust چنین زبانی نیست. برای تعریف structی که fieldها و پیاده‌سازی methodهای struct والد را به ارث ببرد، راه مستقیمی بجز به‌کارگیری macro نیست.

اگر به داشتن inheritance عادت دارید، Rust روش‌های جایگزین دارد. انتخاب روش به دلیل نیاز شما به inheritance بستگی دارد.

معمولاً به دو دلیل از inheritance استفاده می‌کنند. اول برای استفادهٔ دوباره از کد. رفتاری را برای یک type پیاده می‌کنید و به کمک inheritance همان پیاده‌سازی برای type دیگری هم در دسترس است. در Rust تا حدی می‌توان با پیاده‌سازی پیش‌فرض methodهای trait همین کار را کرد. در نمونهٔ ۱۰-۱۴ برای `summarize` در trait به نام `Summary` پیاده‌سازی پیش‌فرض گذاشتیم. هر type که `Summary` را پیاده کند بدون کد اضافی به `summarize` دسترسی خواهد داشت. این شبیه class والدی است که یک method را پیاده می‌کند و class فرزند هم آن method را دارد. هنگام پیاده‌سازی `Summary` می‌توانیم نسخهٔ پیش‌فرض `summarize` را override کنیم، شبیه زمانی که class فرزند پیاده‌سازی method به‌ارث‌رسیده را عوض می‌کند.

دلیل دوم به type system مربوط است. می‌خواهیم type فرزند در همان جاهایی قابل استفاده باشد که type والد پذیرفته می‌شود. به این رفتار _polymorphism_ هم می‌گویند. یعنی اگر چند object ویژگی‌های مشترکی داشته باشند، بتوانید در runtime آن‌ها را به جای هم استفاده کنید.

> ### polymorphism { #polymorphism }
>
> برای خیلی‌ها polymorphism و inheritance مترادف‌اند. اما polymorphism مفهوم کلی‌تری است و به کدی اشاره می‌کند که می‌تواند با داده‌های چند type کار کند. در inheritance، این typeها معمولاً subclass هستند.
>
> Rust با generics رفتار مشترک typeهای متفاوت را بیان می‌کند و با trait bound محدود می‌کند که هر type چه امکاناتی باید بدهد. گاهی به این روش _bounded parametric polymorphism_ می‌گویند.

Rust با کنار گذاشتن inheritance، مجموعهٔ دیگری از هزینه‌ها و مزایا را انتخاب کرده است. در inheritance خطر این هست که بیشتر از حد لازم کد به اشتراک گذاشته شود. subclass همیشه به همهٔ ویژگی‌های class والد نیاز ندارد، ولی با inheritance همه را می‌گیرد. این می‌تواند انعطاف طراحی را کم کند. ممکن است methodی را روی subclass صدا بزنید که برای آن معنایی ندارد یا خطا می‌دهد. بعضی زبان‌ها فقط _single inheritance_ دارند، یعنی subclass فقط می‌تواند از یک class ارث ببرد. این هم انتخاب‌های طراحی را محدودتر می‌کند.

Rust به همین دلیل برای polymorphism در runtime از trait object استفاده می‌کند. در ادامه می‌بینیم trait object چطور کار می‌کند.

{{#quiz ../quizzes/ch17-01-what-is-oo.toml}}
