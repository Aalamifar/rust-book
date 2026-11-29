## کار با unsafe Rust { #unsafe-rust }

تا اینجا compiler هنگام compile تضمین‌های memory safety را برای کدهایی که دیدیم بررسی می‌کرد. Rust بخشی هم به نام _unsafe Rust_ دارد. این بخش شبیه همان Rustی است که تا اینجا یاد گرفتیم، با این تفاوت که بعضی کارها را می‌توانید با مسئولیت خودتان انجام دهید.

دلیل وجود unsafe Rust این است که static analysis محتاط است. اگر compiler نتواند مطمئن شود برنامه قواعد ایمنی را رعایت می‌کند، آن را رد می‌کند، حتی اگر در عمل درست باشد. با unsafe می‌گویید ایمنی آن کار را خودتان بررسی کرده‌اید. اگر اشتباه کنید، ممکن است برنامه مثلاً یک null pointer را dereference کند و دچار خطای حافظه شود.

سخت‌افزار هم به‌خودی‌خود قواعد ایمنی Rust را رعایت نمی‌کند. برای ارتباط مستقیم با سیستم‌عامل یا حتی ساختن یک سیستم‌عامل، گاهی به عملیات سطح پایین نیاز داریم. Rust برای این کاربردها هم طراحی شده است. ببینیم unsafe Rust چه امکاناتی در اختیارمان می‌گذارد.

<!-- Old headings. Do not remove or links may break. -->

<a id="unsafe-superpowers"></a>

### کارهایی که در unsafe مجازند { #performing-unsafe-superpowers }

با keyword به نام `unsafe` یک block برای کد unsafe باز می‌کنیم. پنج کاری که safe Rust به‌تنهایی اجازه نمی‌دهد در این block ممکن است.

1. یک raw pointer را dereference کنید. یعنی از طریق آن به داده‌ای که به آن اشاره می‌کند دسترسی بگیرید.
1. یک function یا method از نوع unsafe را فراخوانی کنید.
1. یک static variable از نوع mutable را بخوانید یا تغییر دهید.
1. یک unsafe trait را پیاده‌سازی کنید.
1. به fieldهای `union` دسترسی داشته باشید.

`unsafe`، borrow checker یا دیگر بررسی‌های Rust را خاموش نمی‌کند. اگر داخل این block از reference استفاده کنید، Rust باز هم آن را بررسی می‌کند. مسئولیت بررسی ایمنی حافظه فقط برای همان عملیات ویژه‌ای بر عهدهٔ شماست که با `unsafe` مجاز می‌شوند.

نوشتن `unsafe` هم به این معنی نیست که کد حتماً به حافظهٔ نامعتبر دسترسی دارد. معنی‌اش این است که بررسی درستی آن دسترسی با برنامه‌نویس است.

همه ممکن است اشتباه کنند. چون این عملیات باید داخل block با علامت `unsafe` باشند، موقع پیدا کردن علت bug حافظه می‌دانید کجا را بررسی کنید. هر block را تا جای ممکن کوچک نگه دارید.

بهتر است کد unsafe را پشت یک safe abstraction پنهان کنید و API امنی بدهید. در همین فصل نمونه‌اش را در functionها و methodهای unsafe می‌بینیم. بعضی بخش‌های standard library همین کار را با کد unsafe بازبینی‌شده انجام می‌دهند. به این ترتیب هر کس از API استفاده کند لازم نیست خودش `unsafe` بنویسد.

هر پنج مورد را جداگانه بررسی می‌کنیم. در ضمن چند نمونه از رابط امن برای کد unsafe را می‌بینیم.

### دسترسی به داده از طریق raw pointer { #dereferencing-a-raw-pointer }

در بخش [«borrow checker چطور نقض permission را پیدا می‌کند»][permission-violations]<!-- ignore --> از فصل ۴ دیدید که compiler چطور اعتبار referenceها را بررسی می‌کند. unsafe Rust دو type شبیه reference دارد که به آن‌ها _raw pointer_ می‌گوییم. شکل immutable آن‌ها `*const T` و شکل mutable آن‌ها `*mut T` است. ستاره در اینجا جزئی از نام type است و عمل dereference انجام نمی‌دهد. در مورد raw pointer، immutable یعنی نمی‌توانید از راه dereference کردن pointer به دادهٔ زیر آن مقدار تازه بدهید.

برخلاف reference و smart pointer، یک raw pointer این ویژگی‌ها را دارد.

- می‌تواند قواعد borrowing را نادیده بگیرد. مثلاً می‌شود هم‌زمان یک pointer از هر نوع یا چند mutable pointer به یک محل داشت.
- تضمینی نیست که به حافظهٔ معتبر اشاره کند.
- می‌تواند null باشد.
- پاک‌سازی خودکار ندارد.

گاهی با کنار گذاشتن این تضمین‌ها می‌توانید کار را سریع‌تر انجام دهید یا با زبان و سخت‌افزاری ارتباط بگیرید که تضمین‌های Rust در آن صدق نمی‌کند.

Listing 20-1 روش ساخت raw pointer از نوع immutable و mutable را نشان می‌دهد.

<Listing number="20-1" caption="ساخت raw pointer با raw borrow operator">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-01/src/main.rs:here}}
```

</Listing>

در این کد `unsafe` نداریم. ساخت raw pointer در safe Rust مجاز است. چیزی که به block از نوع unsafe نیاز دارد، dereference کردن آن است.

اینجا از raw borrow operator استفاده کردیم. `&raw const num` یک raw pointer به‌شکل `*const i32` و `&raw mut num` یک raw pointer به‌شکل `*mut i32` می‌سازد. چون آن‌ها را مستقیم از یک variable محلی ساختیم، می‌دانیم فعلاً معتبرند. دربارهٔ هر pointer دلخواهی چنین تضمینی نداریم.

در نمونهٔ بعد، به‌جای raw borrow operator با `as` یک مقدار را به pointer تبدیل می‌کنیم. Listing 20-2 نشان می‌دهد که می‌توان pointerی به یک نشانی دلخواه ساخت. تلاش برای استفاده از آن حافظه undefined behavior است. شاید داده‌ای در آن نشانی باشد و شاید نباشد. compiler ممکن است دسترسی را کلاً حذف کند یا برنامه با segmentation fault تمام شود. معمولاً دلیل خوبی برای این کار ندارید، مخصوصاً وقتی می‌توانید از raw borrow operator استفاده کنید.

<Listing number="20-2" caption="ساخت raw pointer به یک نشانی دلخواه در حافظه">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-02/src/main.rs:here}}
```

</Listing>

در safe Rust می‌توانیم pointer را بسازیم ولی نمی‌توانیم با dereference مقدار زیر آن را بخوانیم. در Listing 20-3 عملگر `*` را روی raw pointer به کار می‌بریم، پس به یک block از نوع `unsafe` نیاز داریم.

<Listing number="20-3" caption="دسترسی به دادهٔ raw pointer در یک block از نوع `unsafe`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-03/src/main.rs:here}}
```

</Listing>

خودِ ساختن pointer مشکلی ایجاد نمی‌کند. خطر زمانی پیش می‌آید که بخواهیم به مقداری که نشان می‌دهد دسترسی بگیریم و آن مقدار معتبر نباشد.

در Listingهای 20-1 و 20-3، هر دو pointer به‌شکل `*const i32` و `*mut i32` به محل ذخیرهٔ `num` اشاره می‌کنند. اگر به‌جای آن‌ها یک immutable reference و یک mutable reference به `num` می‌گرفتیم، Rust کد را رد می‌کرد. قواعد ownership این دو دسترسی هم‌زمان را اجازه نمی‌دهند. با raw pointer می‌توان هر دو را داشت و از راه mutable pointer مقدار را تغییر داد. اگر مراقب نباشید، چنین کاری ممکن است data race ایجاد کند.

با وجود این خطرها، raw pointer کاربرد دارد. یک کاربرد رایج ارتباط با کد C است که در بخش بعد می‌بینیم. کاربرد دیگر ساخت safe abstraction برای کاری است که borrow checker به‌تنهایی نمی‌تواند بررسی کند. ابتدا با functionهای unsafe آشنا می‌شویم و بعد یک safe abstraction روی آن‌ها می‌سازیم.

### فراخوانی function یا method از نوع unsafe { #calling-an-unsafe-function-or-method }

دومین کار مجاز در block از نوع unsafe، فراخوانی یک unsafe function است. تعریف آن مثل function معمولی است، با این فرق که `unsafe` قبل از تعریف می‌آید. این علامت یعنی هنگام فراخوانی باید شرط‌هایی رعایت شوند که Rust نمی‌تواند خودش آن‌ها را بررسی کند. وقتی فراخوانی را در block از نوع `unsafe` می‌گذاریم، مسئولیت رعایت قرارداد ایمنی را می‌پذیریم.

این یک unsafe function به نام `dangerous` است که بدنه‌اش کاری انجام نمی‌دهد.

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-01-unsafe-fn/src/main.rs:here}}
```

فراخوانی `dangerous` باید در block جداگانه‌ای از نوع `unsafe` باشد. بدون آن، compiler این خطا را می‌دهد.

```console
{{#include ../listings/ch20-advanced-features/output-only-01-missing-unsafe/output.txt}}
```

block از نوع `unsafe` یعنی مستندات function را خوانده‌ایم، روش استفادهٔ درست را می‌دانیم و بررسی کرده‌ایم که قراردادش رعایت شود.

حتی در بدنهٔ یک unsafe function هم برای اجرای عملیات unsafe به یک block از نوع `unsafe` نیاز داریم. اگر آن را جا بیندازیم، compiler هشدار می‌دهد. این کار کمک می‌کند فقط همان چند خط لازم داخل block قرار بگیرند.

#### ساختن یک رابط امن روی کد unsafe { #creating-a-safe-abstraction-over-unsafe-code }

وجود چند خط کد unsafe در بدنه به این معنی نیست که کل function باید unsafe باشد. می‌شود پشت یک function امن، عملیات unsafe را طوری انجام داد که برای استفاده‌کننده خطری نداشته باشد. نمونهٔ ما `split_at_mut` در standard library است. این method روی mutable slice تعریف شده است و با indexی که می‌گیرد یک slice را به دو بخش تقسیم می‌کند. Listing 20-4 روش استفاده‌اش را نشان می‌دهد.

<Listing number="20-4" caption="استفاده از function امن `split_at_mut`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-04/src/main.rs:here}}
```

</Listing>

این پیاده‌سازی با safe Rust به‌تنهایی ممکن نیست. Listing 20-5 یک تلاش را نشان می‌دهد که compile نمی‌شود. برای سادگی فقط slice از مقدارهای `i32` را می‌گیریم، نه type عمومی `T`، و آن را به‌شکل function می‌نویسیم، نه method.

<Listing number="20-5" caption="تلاش برای پیاده‌سازی `split_at_mut` فقط با safe Rust">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-05/src/main.rs:here}}
```

</Listing>

اول طول slice را می‌گیریم. بعد بررسی می‌کنیم index ورودی از طول بیشتر نباشد. اگر index بزرگ‌تر باشد، assertion قبل از استفاده از index باعث panic می‌شود.

سپس دو mutable slice را در یک tuple می‌دهیم. اولی از ابتدای slice تا پیش از `mid` است و دومی از `mid` تا آخر.

اگر Listing 20-5 را compile کنیم، این خطا را می‌گیریم.

```console
{{#include ../listings/ch20-advanced-features/listing-20-05/output.txt}}
```

borrow checker می‌بیند دو بار از یک slice قرض گرفته‌ایم، ولی نمی‌تواند تشخیص دهد که بخش‌ها جدا هستند. borrowing از دو بخش بدون هم‌پوشانی مشکلی ندارد. چون اینجا درستی کد را می‌دانیم و compiler نمی‌تواند آن را اثبات کند، از unsafe استفاده می‌کنیم.

در Listing 20-6، یک block از نوع `unsafe`، یک raw pointer و چند فراخوانی unsafe به ما امکان می‌دهند `split_at_mut` را پیاده کنیم.

<Listing number="20-6" caption="استفاده از کد unsafe در پیاده‌سازی `split_at_mut`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-06/src/main.rs:here}}
```

</Listing>

در [بخش slice][the-slice-type]<!-- ignore --> از فصل ۴ دیدید که slice از pointer به داده و طول آن تشکیل شده است. `len` طول را می‌دهد و `as_mut_ptr`، raw pointer را. چون slice از مقدارهای `i32` است و می‌توان آن را تغییر داد، `as_mut_ptr` یک `*mut i32` برمی‌گرداند و آن را در `ptr` نگه می‌داریم.

همان بررسی معتبر بودن `mid` را نگه می‌داریم. سپس `slice::from_raw_parts_mut` را صدا می‌زنیم که از یک raw pointer و یک طول، slice می‌سازد. اول sliceی به طول `mid` می‌سازیم که از `ptr` شروع می‌شود. بعد `add` را با `mid` روی `ptr` فراخوانی می‌کنیم تا pointer ابتدای بخش دوم را بگیریم. با آن pointer و طول باقیمانده، slice دوم را می‌سازیم.

`slice::from_raw_parts_mut` نمی‌تواند خودش اعتبار pointer ورودی را بررسی کند. `add` هم فرض می‌کند جایی که به آن می‌رسد معتبر است. پس فراخوانی هر دو باید در `unsafe` باشد. از روند کد و بررسی اینکه `mid` حداکثر `len` است، می‌دانیم pointerها برای ساخت این دو slice معتبرند. این نمونه‌ای از استفادهٔ درست از `unsafe` است.

لازم نیست خود `split_at_mut` را `unsafe` اعلام کنیم. فراخواننده می‌تواند از safe Rust از آن استفاده کند. درون function فقط از دادهٔ ورودی معتبر pointer می‌سازیم و شرط‌های عملیات unsafe رعایت شده‌اند، پس API امنی داریم.

در مقابل، Listing 20-7 با `slice::from_raw_parts_mut` از یک نشانی دلخواه در حافظه، slice به طول ۱۰٬۰۰۰ می‌سازد. استفاده از آن احتمالاً برنامه را متوقف می‌کند.

<Listing number="20-7" caption="ساخت slice از یک محل دلخواه در حافظه">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-07/src/main.rs:here}}
```

</Listing>

مالک آن حافظه نیستیم و تضمینی نیست که slice مقدارهای معتبر `i32` داشته باشد. استفاده از `values` مثل یک slice معتبر باعث undefined behavior می‌شود.

#### فراخوانی کد بیرونی با extern { #using-extern-functions-to-call-external-code }

گاهی کد Rust باید با کدی که به زبان دیگری نوشته شده ارتباط بگیرد. keyword به نام `extern` ساختن _Foreign Function Interface (FFI)_ را ممکن می‌کند. با FFI، یک زبان می‌تواند functionهای زبان دیگری را فراخوانی کند.

در Listing 20-8 با `abs` از standard library زبان C ارتباط می‌گیریم. فراخوانی functionهای تعریف‌شده در block از نوع `extern` معمولاً unsafe است، برای همین خود block هم باید `unsafe` داشته باشد. زبان دیگر قواعد Rust را تحمیل نمی‌کند و Rust هم نمی‌تواند آن‌ها را بررسی کند. بررسی ایمنی با ماست.

<Listing number="20-8" file-name="src/main.rs" caption="تعریف و فراخوانی یک function با `extern` که در زبان دیگری پیاده شده است">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-08/src/main.rs}}
```

</Listing>

در `unsafe extern "C"` نام و signature مربوط به functionهایی را می‌نویسیم که می‌خواهیم از زبان دیگر فراخوانی کنیم. بخش `"C"` به _application binary interface (ABI)_ اشاره می‌کند. ABI می‌گوید فراخوانی در سطح assembly چطور انجام می‌شود. رایج‌ترین ABI در اینجا `"C"` است و از قرارداد زبان C پیروی می‌کند. فهرست ABIهای پشتیبانی‌شده در [Rust Reference][ABI] آمده است.

itemهای داخل `unsafe extern` پیش‌فرض unsafe هستند، ولی فراخوانی بعضی FFI functionها از نظر حافظه امن است. برای نمونه `abs` در standard library زبان C ملاحظات memory safety ندارد و با argument به‌شکل `i32` فراخوانی می‌شود. برای اعلام امن بودن چنین functionی درون `unsafe extern`، می‌توان از keyword به نام `safe` استفاده کرد. در Listing 20-9، خود فراخوانی دیگر به `unsafe` نیاز ندارد.

<Listing number="20-9" file-name="src/main.rs" caption="اعلام `safe` بودن یک function در `unsafe extern` و فراخوانی امن آن">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-09/src/main.rs}}
```

</Listing>

گذاشتن علامت `safe` خودش کد را امن نمی‌کند. شما به Rust قول می‌دهید فراخوانی امن است و بررسی درستی این قول همچنان با شماست.

#### فراخوانی functionهای Rust از زبان‌های دیگر { #calling-rust-functions-from-other-languages }

با `extern` می‌توان رابطی ساخت که زبان‌های دیگر از طریق آن functionهای Rust را صدا بزنند. این بار به‌جای block، درست پیش از `fn` از `extern` و ABI استفاده می‌کنیم. attribute به‌شکل `#[unsafe(no_mangle)]` به compiler می‌گوید نام function را mangle نکند. _Name mangling_ یعنی compiler نامی را که می‌بینید به نام دیگری تبدیل کند تا اطلاعات لازم برای مرحله‌های دیگر build در آن جا بگیرد. چون زبان‌ها این نام‌ها را به یک شکل نمی‌سازند، برای اینکه کد زبان دیگر بتواند function را با نامش پیدا کند، باید mangling را غیرفعال کنیم. این کار unsafe است. بدون آن، ممکن است نامی با نامی در library دیگر یکی شود و باید خودمان مطمئن شویم که نام exportشده مشکلی ایجاد نمی‌کند.

در این نمونه، پس از build کردن کد به‌شکل shared library و link کردن آن از C، کد C می‌تواند `call_from_c` را فراخوانی کند.

```
#[unsafe(no_mangle)]
pub extern "C" fn call_from_c() {
    println!("Just called a Rust function from C!");
}
```

این کاربرد `extern` فقط داخل attribute به `unsafe` نیاز دارد. اینجا block از نوع `extern` نداریم.

### خواندن یا تغییر دادن static variable از نوع mutable { #accessing-or-modifying-a-mutable-static-variable }

Rust از global variable پشتیبانی می‌کند، ولی استفاده از آن می‌تواند با قواعد ownership مشکل پیدا کند. مثلاً اگر دو thread هم‌زمان به یک global variable از نوع mutable دسترسی بگیرند، امکان data race وجود دارد.

در Rust به global variable از این نوع، _static variable_ می‌گوییم. Listing 20-10 static variableی را تعریف و استفاده می‌کند که مقدارش یک string slice است.

<Listing number="20-10" file-name="src/main.rs" caption="تعریف و استفاده از یک static variable با مقدار immutable">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-10/src/main.rs}}
```

</Listing>

static variableها شبیه constantهایی هستند که در [بخش تعریف constant][constants]<!-- ignore --> در فصل ۳ دیدیم. معمولاً نامشان را به‌شکل `SCREAMING_SNAKE_CASE` می‌نویسیم. reference در static variable باید lifetime به‌شکل `'static` داشته باشد. Rust می‌تواند این lifetime را تشخیص دهد، پس لازم نیست خودمان آن را بنویسیم. خواندن یک immutable static variable امن است.

تفاوت ظریف این است که static variable نشانی ثابتی در حافظه دارد و هر بار استفاده به همان داده می‌رسد. مقدار constant می‌تواند هر جا استفاده شد جداگانه کپی شود. تفاوت دیگر این است که static variable می‌تواند mutable باشد. خواندن و تغییر دادن mutable static variable از عملیات unsafe هستند. در Listing 20-11، آن را برای `COUNTER` می‌بینید.

<Listing number="20-11" file-name="src/main.rs" caption="خواندن یا نوشتن در mutable static variable به unsafe نیاز دارد">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-11/src/main.rs}}
```

</Listing>

مثل variableهای دیگر، `mut` می‌گوید مقدار قابل‌تغییر است. خواندن یا نوشتن `COUNTER` باید در block از نوع `unsafe` باشد. Listing 20-11 فقط یک thread دارد، پس همان `COUNTER: 3` را چاپ می‌کند. دسترسی چند thread ممکن است data race ایجاد کند که undefined behavior است. بنابراین کل function را `unsafe` می‌کنیم و محدودیتش را در مستندات می‌آوریم تا فراخواننده بداند چه کارهایی امن‌اند.

رسم Rust این است که برای یک unsafe function، comment را با `SAFETY` شروع کنید و بنویسید فراخواننده برای استفادهٔ امن باید چه کند. برای عملیات unsafe هم با commentی که از `SAFETY` شروع می‌شود توضیح بدهید خود کد چطور قواعد ایمنی را رعایت می‌کند.

compiler با یک lint به‌طور پیش‌فرض ساخت reference به mutable static variable را رد می‌کند. باید یا با attribute به‌شکل `#[allow(static_mut_refs)]` صریحاً از این lint صرف‌نظر کنید، یا از raw borrow operator برای ساخت raw pointer استفاده کنید. این شامل referenceهای ضمنی هم هست، مثل مورد `println!` در Listing. گذشتن از مرحلهٔ raw pointer کمک می‌کند مسئولیت ایمنی پنهان نماند.

برای دادهٔ mutable که در همه‌جا در دسترس است، پیشگیری از data race سخت است. Rust به همین دلیل این عملیات را unsafe می‌داند. در صورت امکان از روش‌های concurrency و smart pointerهای thread-safe فصل ۱۶ استفاده کنید تا compiler ایمنی دسترسی چند thread را بررسی کند.

### پیاده‌سازی unsafe trait { #implementing-an-unsafe-trait }

با `unsafe` می‌توان یک unsafe trait را پیاده کرد. چنین traitی شرطی دارد که دست‌کم یکی از methodها به آن تکیه می‌کند ولی compiler نمی‌تواند درستی‌اش را بررسی کند. برای اعلام آن قبل از `trait`، keyword به نام `unsafe` می‌آوریم. پیاده‌سازی هم باید `unsafe` داشته باشد، همان‌طور که در Listing 20-12 می‌بینید.

<Listing number="20-12" caption="تعریف و پیاده‌سازی یک unsafe trait">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-12/src/main.rs:here}}
```

</Listing>

`unsafe impl` یعنی شرط‌هایی را که compiler نمی‌تواند بررسی کند، خودمان رعایت می‌کنیم.

در [بخش concurrency با `Send` و `Sync`][send-and-sync]<!-- ignore --> از فصل ۱۶ با این marker traitها آشنا شدید. اگر همهٔ اجزای یک type آن‌ها را پیاده کنند، compiler آن‌ها را خودکار برای کل type در نظر می‌گیرد. اگر جزئی مثل raw pointer این traitها را پیاده نکند و بخواهیم type را `Send` یا `Sync` اعلام کنیم، باید از `unsafe` استفاده کنیم. Rust نمی‌تواند تضمین کند انتقال یا دسترسی چند thread امن است. باید خودمان آن را بررسی و مسئولیتش را اعلام کنیم.

### دسترسی به fieldهای union { #accessing-fields-of-a-union }

پنجمین عملیات unsafe، دسترسی به fieldهای union است. _union_ تا حدی شبیه `struct` است، ولی در هر لحظه فقط از یکی از fieldهای تعریف‌شده در یک instance استفاده می‌کنیم. کاربرد اصلی آن سازگاری با union در C است. خواندن field به بررسی دستی نیاز دارد، چون Rust نمی‌تواند تضمین کند داده‌ای که اکنون ذخیره شده از type همان field است. دربارهٔ union در [Rust Reference][unions] بیشتر بخوانید.

### بررسی کد unsafe با Miri { #using-miri-to-check-unsafe-code }

وقتی کد unsafe می‌نویسید، می‌خواهید مطمئن شوید واقعاً امن و درست است. Miri یکی از بهترین ابزارهای رسمی Rust برای پیدا کردن undefined behavior است. borrow checker یک ابزار _static_ است و هنگام compile کار می‌کند. Miri از نوع _dynamic_ است و برنامه یا test suite آن را اجرا می‌کند تا نقض قواعدی را که می‌شناسد پیدا کند.

برای Miri به nightly Rust نیاز داریم. دربارهٔ آن در [پیوست G؛ ساخت Rust و Nightly Rust][nightly]<!-- ignore --> می‌خوانید. با `rustup +nightly component add miri` می‌توانید Miri را برای nightly نصب کنید. این کار نسخهٔ Rust پروژه را عوض نمی‌کند. برای اجرای ابزار روی پروژه، `cargo +nightly miri run` یا `cargo +nightly miri test` را بزنید.

برای دیدن کاربردش، Miri را روی Listing 20-7 اجرا کنیم.

```console
{{#include ../listings/ch20-advanced-features/listing-20-07/output.txt}}
```

Miri هشدار می‌دهد یک integer را به pointer تبدیل می‌کنیم. خودش نمی‌داند pointer از کجا آمده و آیا همین تبدیل مشکلی ایجاد می‌کند. بعد به محلی می‌رسد که به‌دلیل dangling pointer، undefined behavior داریم و خطا می‌دهد. حالا می‌دانیم باید ایمنی کد را در همین بخش بررسی کنیم. گاهی Miri پیشنهاد اصلاح هم می‌دهد.

Miri همهٔ اشتباه‌های ممکن را پیدا نمی‌کند. چون dynamic analysis است، فقط کدی را می‌بیند که واقعاً اجرا شود. برای اطمینان بیشتر، آن را همراه testهای مناسب به کار ببرید. همهٔ شکل‌های ناامن بودن کد هم در پوشش Miri نیست.

اگر Miri مشکلی پیدا کند، می‌دانید bug دارید. اگر چیزی پیدا نکند، هنوز ایمنی همهٔ حالت‌ها اثبات نشده است. این ابزار با این حال خطاهای زیادی پیدا می‌کند. آن را روی بقیهٔ مثال‌های unsafe فصل امتحان کنید.

دربارهٔ Miri در [مخزن GitHub آن][miri] بیشتر بخوانید.

<!-- Old headings. Do not remove or links may break. -->

<a id="when-to-use-unsafe-code"></a>

### استفادهٔ درست از کد unsafe { #using-unsafe-code-correctly }

اگر به یکی از پنج عملیات گفته‌شده نیاز دارید، استفاده از `unsafe` بخشی عادی از Rust است. فقط درستی این کد را باید با دقت بیشتری بررسی کنید، چون compiler نمی‌تواند ایمنی حافظه را برای آن عملیات تضمین کند. علامت صریح `unsafe` پیدا کردن منشأ مشکل را راحت‌تر می‌کند. برای اطمینان بیشتر از رعایت قواعد Rust، از Miri هم کمک بگیرید.

برای یادگیری دقیق‌تر کار با `unsafe`، [The Rustonomicon][nomicon]، راهنمای رسمی Rust را بخوانید.

{{#quiz ../quizzes/ch19-01-unsafe-rust.toml}}

[permission-violations]: ch04-02-references-and-borrowing.html#the-borrow-checker-finds-permission-violations
[ABI]: https://doc.rust-lang.org/reference/items/external-blocks.html#abi
[the-slice-type]: ch04-04-slices.html#the-slice-type
[constants]: ch03-01-variables-and-mutability.html#declaring-constants
[send-and-sync]: ch16-04-extensible-concurrency-sync-and-send.html
[the-slice-type]: ch04-03-slices.html#the-slice-type
[unions]: https://doc.rust-lang.org/reference/items/unions.html
[miri]: https://github.com/rust-lang/miri
[editions]: appendix-05-editions.html
[nightly]: appendix-07-nightly-rust.html
[nomicon]: https://doc.rust-lang.org/nomicon/
