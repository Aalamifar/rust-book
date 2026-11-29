<!-- Old headings. Do not remove or links may break. -->

<a id="closures-anonymous-functions-that-can-capture-their-environment"></a>
<a id="closures-anonymous-functions-that-capture-their-environment"></a>

## Closure { #closures }

closure در Rust شبیه یک function بی‌نام است. می‌توانید آن را در یک variable ذخیره کنید یا به‌عنوان argument به function دیگری بدهید. می‌شود آن را جایی تعریف کرد و جای دیگری فراخواند تا در موقعیت دیگری اجرا شود. closure می‌تواند مقدارهایی را از scope محل تعریف خودش بگیرد. به این کار capture می‌گوییم. با مثال می‌بینید که این ویژگی چطور به استفادهٔ دوباره از کد و تغییر رفتار آن کمک می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-an-abstraction-of-behavior-with-closures"></a>
<a id="refactoring-using-functions"></a>
<a id="refactoring-with-closures-to-store-code"></a>
<a id="capturing-the-environment-with-closures"></a>

### گرفتن مقدار از محیط با capture { #capturing-the-environment }

اول ببینیم چطور می‌شود با closure مقداری را از محیط تعریفش گرفت و بعداً به کار برد. فرض کنید شرکت ما هرچند وقت یک بار برای تبلیغ، یک تی‌شرت تولید محدود به یکی از اعضای فهرست ایمیلش هدیه می‌دهد. افراد می‌توانند رنگ موردعلاقه‌شان را در پروفایلشان بنویسند. اگر برنده رنگی مشخص کرده باشد، تی‌شرتی از همان رنگ می‌گیرد. وگرنه از رنگی هدیه می‌گیرد که فعلاً موجودی بیشتری دارد.

روش‌های زیادی برای پیاده‌سازی این مثال هست. ما برای سادگی فقط دو رنگ در نظر می‌گیریم و enum به نام `ShirtColor` را با variantهای `Red` و `Blue` تعریف می‌کنیم. موجودی شرکت در struct به نام `Inventory` است. field به نام `shirts` از نوع `Vec<ShirtColor>` است و رنگ تی‌شرت‌های موجود را نگه می‌دارد. method به نام `giveaway` روی `Inventory`، ترجیح اختیاری برنده را می‌گیرد و رنگی را که قرار است بگیرد برمی‌گرداند. Listing 13-1 ساختار را نشان می‌دهد.

<Listing number="13-1" file-name="src/main.rs" caption="هدیهٔ تبلیغاتی شرکت فروش تی‌شرت">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-01/src/main.rs}}
```

</Listing>

در `main`، فروشگاه `store` دو تی‌شرت آبی و یک تی‌شرت قرمز برای این برنامه دارد. `giveaway` را یک بار برای کسی با ترجیح قرمز و یک بار برای کسی بدون ترجیح فراخوانی می‌کنیم.

برای تمرکز روی closure، بیشتر کد را با چیزهایی نوشته‌ایم که تا اینجا یاد گرفته‌اید. قسمت تازه بدنهٔ `giveaway` است. ترجیح کاربر را به‌صورت یک parameter از نوع `Option<ShirtColor>` می‌گیریم و `unwrap_or_else` را روی `user_preference` فراخوانی می‌کنیم. [`unwrap_or_else` در `Option<T>`][unwrap-or-else]<!-- ignore --> در standard library تعریف شده است. یک argument می‌گیرد: یک closure بدون argument که مقداری از نوع `T` برمی‌گرداند. این همان type درون `Some` از `Option<T>` است که اینجا `ShirtColor` است. اگر حالت `Some` باشد، `unwrap_or_else` مقدار داخلش را می‌دهد. اگر حالت `None` باشد، closure را اجرا می‌کند و نتیجهٔ آن را برمی‌گرداند.

به‌عنوان argument، expression به شکل `|| self.most_stocked()` را به `unwrap_or_else` می‌دهیم. این closure هیچ parameterی ندارد. اگر داشت، بین دو خط عمودی می‌آمد. در بدنهٔ آن `self.most_stocked()` را فراخوانی می‌کنیم. اینجا فقط closure را تعریف می‌کنیم. `unwrap_or_else` بعداً و در صورت نیاز آن را اجرا می‌کند.

با اجرای برنامه این خروجی را می‌بینیم.

```console
{{#include ../listings/ch13-functional-features/listing-13-01/output.txt}}
```

closure روی نمونهٔ فعلی `Inventory`، کد `self.most_stocked()` را صدا می‌زند. standard library لازم نیست `Inventory` یا `ShirtColor` را بشناسد یا دربارهٔ سیاست هدیهٔ ما چیزی بداند. closure یک immutable reference به نمونهٔ `Inventory` یعنی `self` می‌گیرد و همراه کدی که نوشته‌ایم به `unwrap_or_else` می‌دهد. function معمولی نمی‌تواند به این شکل از محیط خودش مقدار بگیرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="closure-type-inference-and-annotation"></a>

### تشخیص type در closure و نوشتن آن { #inferring-and-annotating-closure-types }

فرق دیگری هم هست. برخلاف functionهایی که با `fn` می‌نویسیم، در closure معمولاً لازم نیست type هر parameter یا مقدار برگشتی را مشخص کنیم. type در function بخشی از interface مشخصی است که به کاربران ارائه می‌دهید. این قرارداد باید روشن باشد تا همه بدانند function چه می‌گیرد و چه پس می‌دهد. closure معمولاً بخشی از چنین interface عمومی نیست. در یک variable نگه داشته می‌شود و بدون انتشار آن به‌عنوان یک function نام‌دار در library به کار می‌رود.

closure معمولاً کوتاه است و در محدودهٔ مشخصی کاربرد دارد. در همین محدوده، compiler می‌تواند type ورودی و خروجی را از شیوهٔ استفاده تشخیص دهد، شبیه تشخیص type بیشتر variableها. گاهی هم compiler به type annotation صریح برای closure نیاز دارد، ولی این موارد کم‌اند.

مثل variableها، می‌توانیم خودمان type را بنویسیم تا کد روشن‌تر شود، هرچند کمی طولانی‌تر می‌شود. Listing 13-2 این روش را نشان می‌دهد. این بار closure را در یک variable می‌گذاریم، در حالی که در Listing 13-1 درست همان‌جایی آن را تعریف کردیم که به‌عنوان argument می‌فرستادیم.

<Listing number="13-2" file-name="src/main.rs" caption="نوشتن type اختیاری برای ورودی و خروجی closure">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-02/src/main.rs:here}}
```

</Listing>

وقتی type را می‌نویسیم، syntax مربوط به closure بیشتر شبیه function می‌شود. برای مقایسه، یک function و یک closure تعریف می‌کنیم که هر دو یک واحد به ورودی اضافه می‌کنند. در مثال کمی فاصله اضافه کرده‌ایم تا بخش‌های متناظر زیر هم بیفتند. تفاوت در خط‌های عمودی و بخش‌هایی است که می‌شود حذفشان کرد.

```rust,ignore
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

خط اول یک function و خط دوم یک closure با تمام typeهاست. در خط سوم type را ننوشته‌ایم. در خط چهارم آکولادها را هم برداشته‌ایم، چون بدنه فقط یک expression است. هر چهار تعریف همان رفتار را دارند. برای compile کردن `add_one_v3` و `add_one_v4` باید جایی از closure استفاده کنیم تا type معلوم شود. این شبیه `let v = Vec::new();` است که برای تشخیص type، یا باید type annotation داشته باشد یا مقداری با type مشخص داخل `Vec` بگذاریم.

compiler برای هر parameter و مقدار برگشتی closure یک type مشخص در نظر می‌گیرد. در Listing 13-3، closure کوتاهی داریم که همان مقداری را که می‌گیرد پس می‌دهد. این closure بیشتر برای نشان دادن همین نکته است. type آن را ننوشته‌ایم و برای اولین فراخوانی می‌توانیم هر type سازگاری را انتخاب کنیم. در اینجا بار اول `String` می‌دهیم. اگر بعد از آن `example_closure` را با یک عدد صحیح صدا بزنیم، خطا می‌گیریم.

<Listing number="13-3" file-name="src/main.rs" caption="تلاش برای فراخوانی یک closure با دو type متفاوت، بدون نوشتن type آن">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-03/src/main.rs:here}}
```

</Listing>

compiler این خطا را نشان می‌دهد.

```console
{{#include ../listings/ch13-functional-features/listing-13-03/output.txt}}
```

با اولین فراخوانی `example_closure` با مقدار `String`، compiler تشخیص می‌دهد که هم `x` و هم مقدار برگشتی از نوع `String` هستند. از آن به بعد، type در تعریف `example_closure` مشخص است. تلاش برای استفادهٔ همان closure با type دیگری خطا می‌دهد.

{{#quiz ../quizzes/ch13-01-closures-sec1.toml}}

### گرفتن reference یا انتقال ownership { #capturing-references-or-moving-ownership }

closure به سه شکل مقدار را از محیط می‌گیرد، درست مثل سه روش گرفتن parameter در function: قرض گرفتن بدون امکان تغییر، قرض گرفتن با امکان تغییر، یا گرفتن ownership. کاری که بدنه با مقدار می‌کند مشخص می‌کند کدام روش لازم است.

در Listing 13-4، closure یک immutable reference به vector به نام `list` می‌گیرد. برای چاپ مقدار، همین دسترسی خواندن کافی است.

<Listing number="13-4" file-name="src/main.rs" caption="تعریف و فراخوانی closure با یک immutable reference">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-04/src/main.rs}}
```

</Listing>

مثال نشان می‌دهد که می‌توانیم تعریف closure را در یک variable بگذاریم. بعداً نام variable را با پرانتز می‌نویسیم تا آن را مثل یک function فراخوانی کنیم.

چون برای `list` می‌توانیم هم‌زمان چند immutable reference داشته باشیم، هم قبل از تعریف closure و هم بعد از تعریف و قبل از اجرا به `list` دسترسی داریم. بعد از فراخوانی هم همچنان قابل استفاده است. کد compile و اجرا می‌شود و خروجی زیر را می‌دهد.

```console
{{#include ../listings/ch13-functional-features/listing-13-04/output.txt}}
```

در Listing 13-5 بدنه را تغییر می‌دهیم تا یک عنصر به vector به نام `list` اضافه کند. حالا closure یک mutable reference می‌گیرد.

<Listing number="13-5" file-name="src/main.rs" caption="تعریف و فراخوانی closure با یک mutable reference">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-05/src/main.rs}}
```

</Listing>

کد compile و اجرا می‌شود و این خروجی را می‌دهد.

```console
{{#include ../listings/ch13-functional-features/listing-13-05/output.txt}}
```

بین تعریف و فراخوانی `borrows_mutably` دیگر `println!` نداریم. هنگام تعریف، closure یک mutable reference به `list` می‌گیرد. بعد از فراخوانی دیگر از closure استفاده نمی‌کنیم، پس mutable borrow تمام می‌شود. تا پیش از اجرا نمی‌توانیم برای چاپ کردن یک immutable borrow دیگر بگیریم، چون در مدت mutable borrow هیچ borrow دیگری مجاز نیست. یک `println!` در همان فاصله اضافه کنید تا پیام compiler را ببینید.

اگر بخواهید closure مالک مقدارهایی باشد که از محیطش استفاده می‌کند، حتی اگر بدنه به ownership نیاز نداشته باشد، پیش از فهرست parameterها keyword به نام `move` را بنویسید.

این روش بیشتر موقع دادن closure به یک thread جدید به کار می‌آید. داده منتقل می‌شود و thread جدید مالک آن خواهد بود. در فصل ۱۶ دربارهٔ thread و concurrency مفصل‌تر صحبت می‌کنیم. فعلاً بیایید با یک closure که به `move` نیاز دارد یک thread بسازیم. Listing 13-6 را از Listing 13-4 تغییر داده‌ایم تا vector در thread تازه چاپ شود.

<Listing number="13-6" file-name="src/main.rs" caption="انتقال ownership مربوط به `list` به closure یک thread با `move`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-06/src/main.rs}}
```

</Listing>

یک thread تازه می‌سازیم و closure را به‌عنوان argument می‌دهیم تا آن را اجرا کند. بدنه فهرست را چاپ می‌کند. در Listing 13-4 یک immutable reference به `list` کافی بود، چون فقط آن را می‌خواندیم. اینجا بدنه هنوز فقط لازم است بخواند، ولی با `move` در ابتدای تعریف، ownership مربوط به `list` را به closure می‌دهیم. اگر thread اصلی قبل از `join` روی thread تازه کارهای دیگری انجام دهد، ممکن است هر کدام زودتر تمام شود. اگر thread اصلی مالک `list` بماند و زودتر تمام شود، آن را drop می‌کند و reference در thread تازه نامعتبر می‌شود. برای همین compiler می‌خواهد `list` به closure منتقل شود تا دسترسی به داده معتبر بماند. `move` را بردارید یا بعد از تعریف closure در thread اصلی دوباره از `list` استفاده کنید و خطا را ببینید.

<!-- Old headings. Do not remove or links may break. -->

<a id="storing-closures-using-generic-parameters-and-the-fn-traits"></a>
<a id="limitations-of-the-cacher-implementation"></a>
<a id="moving-captured-values-out-of-the-closure-and-the-fn-traits"></a>
<a id="moving-captured-values-out-of-closures-and-the-fn-traits"></a>

### بیرون بردن مقدارهای گرفته‌شده از closure { #moving-captured-values-out-of-closures }

اول closure یک reference یا ownership یک مقدار را از محیط تعریفش می‌گیرد. این مشخص می‌کند چه چیزی وارد closure می‌شود. بعد، کد بدنه تعیین می‌کند هنگام اجرا با آن reference یا مقدار چه اتفاقی می‌افتد و آیا چیزی از closure بیرون می‌رود یا نه.

بدنهٔ closure می‌تواند مقدار گرفته‌شده را بیرون ببرد، آن را تغییر دهد، هیچ‌کدام از این دو را انجام ندهد یا اصلاً مقداری از محیط نگیرد.

نحوهٔ گرفتن و استفاده از مقدارهای محیط تعیین می‌کند closure کدام trait را پیاده‌سازی می‌کند. function و struct هم با همین traitها مشخص می‌کنند چه نوع closureی می‌پذیرند. بسته به بدنه، closure به‌طور خودکار یک، دو یا هر سه trait این خانواده را پیاده‌سازی می‌کند.

* `FnOnce` برای closureی است که می‌شود آن را یک بار صدا زد. هر closure دست‌کم این trait را دارد، چون همهٔ آن‌ها امکان فراخوانی دارند. اگر بدنه مقدار گرفته‌شده را از closure بیرون ببرد، فقط `FnOnce` پیاده‌سازی می‌شود، چون بار دوم دیگر نمی‌شود آن را اجرا کرد.
* `FnMut` برای closureی است که مقدارهای گرفته‌شده را بیرون نمی‌برد، ولی ممکن است آن‌ها را تغییر دهد. می‌شود آن را بیش از یک بار فراخواند.
* `Fn` برای closureی است که نه مقداری را بیرون می‌برد و نه آن را تغییر می‌دهد. closureی که چیزی از محیط نمی‌گیرد هم در همین گروه است. می‌توان چنین closureی را چند بار بدون تغییر محیط صدا زد. مثلاً وقتی قرار است هم‌زمان چند بار فراخوانی شود، این ویژگی مهم است.

بیایید تعریف `unwrap_or_else` روی `Option<T>` را ببینیم، همان method که در Listing 13-1 به کار بردیم.

```rust,ignore
impl<T> Option<T> {
    pub fn unwrap_or_else<F>(self, f: F) -> T
    where
        F: FnOnce() -> T
    {
        match self {
            Some(x) => x,
            None => f(),
        }
    }
}
```

به یاد بیاورید که `T` یک generic type برای مقدار درون `Some` از `Option` است. همان `T`، return type مربوط به `unwrap_or_else` هم هست. مثلاً اگر `unwrap_or_else` را روی `Option<String>` صدا بزنید، یک `String` می‌گیرید.

`unwrap_or_else` یک generic type دیگر به نام `F` هم دارد. `F`، type مربوط به parameter به نام `f` است، یعنی همان closure که هنگام فراخوانی `unwrap_or_else` می‌فرستیم.

برای generic type به نام `F`، یک trait bound به شکل `FnOnce() -> T` گذاشته‌ایم. یعنی `F` باید یک بار قابل فراخوانی باشد، هیچ argument نگیرد و `T` برگرداند. با `FnOnce` اعلام می‌کنیم که `unwrap_or_else` بیش از یک بار `f` را صدا نمی‌زند. در بدنه می‌بینید که وقتی `Option` از نوع `Some` است، `f` اصلاً اجرا نمی‌شود. وقتی `None` است، `f` یک بار اجرا می‌شود. از آنجا که همهٔ closureها `FnOnce` را پیاده‌سازی می‌کنند، `unwrap_or_else` هر سه نوع را می‌پذیرد.

> **نکته** اگر لازم نیست مقداری از محیط بگیرید، می‌توانید هرجا به یکی از traitهای `Fn` نیاز هست نام یک function را بدهید. مثلاً روی `Option<Vec<T>>`، با `unwrap_or_else(Vec::new)` در حالت `None` یک vector خالی می‌گیرید. compiler برای function تعریف‌شده، traitهای `Fn` مناسب را خودکار پیاده‌سازی می‌کند.

حالا `sort_by_key` از standard library را ببینیم که روی slice تعریف شده است. می‌خواهیم بدانیم چه فرقی با `unwrap_or_else` دارد و چرا trait bound آن `FnMut` است. closure برای عنصر فعلی slice یک reference می‌گیرد و مقداری از نوع قابل‌ترتیب `K` پس می‌دهد. وقتی بخواهید یک slice را با توجه به ویژگی مشخصی از عنصرها مرتب کنید، این function به کار می‌آید. در Listing 13-7 چند نمونه از `Rectangle` داریم و با `sort_by_key` آن‌ها را بر اساس `width` از کم به زیاد مرتب می‌کنیم.

<Listing number="13-7" file-name="src/main.rs" caption="مرتب کردن مستطیل‌ها بر اساس عرض با `sort_by_key`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-07/src/main.rs}}
```

</Listing>

کد چنین خروجی‌ای دارد.

```console
{{#include ../listings/ch13-functional-features/listing-13-07/output.txt}}
```

`sort_by_key` closure را چند بار، یک بار برای هر عنصر slice، فراخوانی می‌کند. به همین دلیل به `FnMut` نیاز دارد. closure به شکل `|r| r.width` چیزی از محیط نمی‌گیرد، تغییر نمی‌دهد یا بیرون نمی‌برد. پس trait bound را برآورده می‌کند.

Listing 13-8 نمونه‌ای از closureی است که فقط `FnOnce` را پیاده‌سازی می‌کند، چون مقداری را از محیط بیرون می‌برد. compiler اجازه نمی‌دهد این closure را با `sort_by_key` به کار ببریم.

<Listing number="13-8" file-name="src/main.rs" caption="تلاش برای استفاده از closure از نوع `FnOnce` در `sort_by_key`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-08/src/main.rs}}
```

</Listing>

این مثال عمداً روش پیچیده‌ای را برای شمردن تعداد فراخوانی closure هنگام مرتب کردن `list` نشان می‌دهد که کار نمی‌کند. قرار است هر بار `value`، که یک `String` از محیط closure است، به vector به نام `sort_operations` اضافه شود. closure ابتدا `value` را می‌گیرد و بعد با دادن ownership به `sort_operations`، آن را از خودش بیرون می‌برد. برای بار دوم دیگر `value` در محیط نیست تا دوباره اضافه شود. به همین دلیل closure فقط `FnOnce` را پیاده‌سازی می‌کند. هنگام compile خطا می‌گیریم که نمی‌شود `value` را بیرون برد، چون closure باید `FnMut` را داشته باشد.

```console
{{#include ../listings/ch13-functional-features/listing-13-08/output.txt}}
```

خطا دقیقاً به خطی اشاره می‌کند که `value` را از محیط بیرون می‌برد. برای حل مشکل باید بدنه را طوری تغییر دهیم که این انتقال را انجام ندهد. راه ساده‌تر برای شمردن فراخوانی‌ها این است که یک شمارنده در محیط داشته باشیم و در بدنه آن را یکی زیاد کنیم. closure در Listing 13-9 با `sort_by_key` کار می‌کند، چون فقط یک mutable reference به شمارندهٔ `num_sort_operations` می‌گیرد و بیش از یک بار قابل فراخوانی است.

<Listing number="13-9" file-name="src/main.rs" caption="`sort_by_key` می‌تواند یک closure از نوع `FnMut` بگیرد">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-09/src/main.rs}}
```

</Listing>

<!-- TODO: consider adding a section on the use<> operator -->

وقتی function یا typeی می‌نویسید یا به کار می‌برید که closure می‌گیرد، traitهای `Fn` مهم می‌شوند. در بخش بعد سراغ iterator می‌رویم. خیلی از methodهای iterator یک closure می‌گیرند، پس این نکته‌ها را در ادامه به خاطر داشته باشید.

{{#quiz ../quizzes/ch13-01-closures-sec2.toml}}

[unwrap-or-else]: https://doc.rust-lang.org/std/option/enum.Option.html#method.unwrap_or_else
[lifetime elision]: ch10-03-lifetime-syntax.html#lifetime-elision
