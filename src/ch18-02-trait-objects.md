<!-- Old headings. Do not remove or links may break. -->

<a id="using-trait-objects-that-allow-for-values-of-different-types"></a>

## بیان رفتار مشترک با trait object { #using-trait-objects-to-abstract-over-shared-behavior }

در فصل ۸ گفتیم یکی از محدودیت‌های vector این است که فقط می‌تواند آیتم‌های یک type را نگه دارد. در نمونهٔ ۸-۹، برای دور زدن این محدودیت enum به نام `SpreadsheetCell` را ساختیم که variantهایی برای عدد صحیح، عدد اعشاری و متن داشت. به این صورت دادهٔ متفاوت هر سلول را می‌توانستیم در یک vector بگذاریم که نمایندهٔ یک ردیف سلول بود. وقتی مجموعهٔ typeهایی که قرار است جایگزین هم شوند ثابت باشد و آن‌ها را در compile time بشناسیم، این راه‌حل مناسب است.

گاهی می‌خواهیم کاربر library بتواند در یک کاربرد خاص typeهای مجاز را گسترش دهد. برای دیدن راه‌حل، یک ابزار نمونه برای graphical user interface یا GUI می‌سازیم که روی فهرست آیتم‌ها iteration می‌کند و برای رسم هر کدام روی صفحه، method به نام `draw` را صدا می‌زند. این روش در ابزارهای GUI رایج است. ساختار یک library برای GUI را در library crate به نام `gui` می‌گذاریم. crate می‌تواند typeهایی مثل `Button` یا `TextField` را آماده بدهد. کاربران آن هم می‌توانند typeهای قابل رسم خودشان را بسازند. مثلاً یک نفر `Image` اضافه کند و دیگری `SelectBox`.

موقع نوشتن library نمی‌دانیم دیگر توسعه‌دهندگان چه typeهایی لازم خواهند داشت و نمی‌توانیم همه را تعریف کنیم. اما می‌دانیم `gui` باید چند مقدار از typeهای متفاوت نگه دارد و روی هر کدام `draw` را صدا بزند. لازم نیست بداند این فراخوانی دقیقاً چه می‌کند. همین که method در آن مقدار وجود داشته باشد کافی است.

در زبانی که inheritance دارد، شاید class به نام `Component` با یک method به نام `draw` تعریف می‌کردیم. classهای دیگر مانند `Button`، `Image` و `SelectBox` از `Component` ارث می‌بردند و `draw` را به دست می‌آوردند. هر کدام می‌توانستند `draw` را override کنند تا رفتار خاص خود را بدهند. framework هم با همه مثل نمونه‌ای از `Component` رفتار می‌کرد و `draw` را رویشان صدا می‌زد. چون Rust inheritance ندارد، باید `gui` را طوری دیگر بسازیم تا کاربر بتواند typeهای تازه‌ای تعریف کند که با library کار کنند.

### تعریف یک trait برای رفتار مشترک { #defining-a-trait-for-common-behavior }

برای ساخت رفتار موردنیاز `gui`، یک trait به نام `Draw` با تنها یک method به نام `draw` تعریف می‌کنیم. بعد vectorی تعریف می‌کنیم که trait object بگیرد. یک _trait object_ هم به نمونه‌ای از type پیاده‌کنندهٔ trait ما اشاره می‌کند و هم به جدولی که در runtime، methodهای trait را برای آن type پیدا می‌کند. برای ساختنش ابتدا نوعی pointer مثل reference یا smart pointer به شکل `Box<T>` می‌نویسیم. سپس keyword به نام `dyn` و نام trait را می‌آوریم. دربارهٔ اینکه چرا trait object به pointer نیاز دارد، در بخش [«typeهای با اندازهٔ پویا و trait به نام `Sized`»][dynamically-sized]<!-- ignore --> در فصل ۲۰ حرف می‌زنیم. می‌توانیم trait object را جای type از نوع generic یا concrete به کار ببریم. Rust در compile time مطمئن می‌شود هر مقدار مورد استفاده در آن موقعیت، trait موردنیاز را پیاده کرده است. پس لازم نیست همهٔ typeهای ممکن را از قبل بشناسیم.

گفتیم در Rust، struct و enum را «object» نمی‌نامیم تا آن‌ها را از object در زبان‌های دیگر جدا کنیم. در struct و enum، داده در fieldها و رفتار در blockهای `impl` است. در زبان‌های دیگر ترکیب این‌ها معمولاً یک object نام دارد. برخلاف object آن زبان‌ها، نمی‌توان به trait object دادهٔ تازه‌ای اضافه کرد. trait object هم دامنهٔ کاربرد محدودتری دارد. هدفش این است که رفتار مشترک بین چند type را بیان کند.

نمونهٔ ۱۸-۳ تعریف trait به نام `Draw` با method به نام `draw` را نشان می‌دهد.

<Listing number="18-3" file-name="src/lib.rs" caption="تعریف trait به نام `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-03/src/lib.rs}}
```

</Listing>

این syntax از بحث تعریف traitها در فصل ۱۰ آشناست. حالا یک syntax تازه می‌بینیم. در نمونهٔ ۱۸-۴، struct به نام `Screen` یک vector به نام `components` دارد. type عنصرهای آن `Box<dyn Draw>` است، یعنی یک trait object که جای هر type پیاده‌کنندهٔ `Draw` را در `Box` می‌گیرد.

<Listing number="18-4" file-name="src/lib.rs" caption="تعریف `Screen` با field به نام `components` که vectorی از trait objectهای پیاده‌کنندهٔ `Draw` است">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-04/src/lib.rs:here}}
```

</Listing>

روی `Screen`، method به نام `run` را تعریف می‌کنیم تا `draw` را روی تک‌تک `components` صدا بزند، مثل نمونهٔ ۱۸-۵.

<Listing number="18-5" file-name="src/lib.rs" caption="method به نام `run` روی `Screen` که `draw` را برای هر component صدا می‌زند">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-05/src/lib.rs:here}}
```

</Listing>

این رفتار با structی که از generic type parameter و trait bound استفاده می‌کند فرق دارد. در هر نمونه فقط یک type مشخص می‌تواند جای generic type parameter را بگیرد. اما با trait object، در runtime می‌توان چند type مختلف را جایگزین هم کرد. مثلاً می‌توانستیم `Screen` را با generic و یک trait bound تعریف کنیم، مثل نمونهٔ ۱۸-۶.

<Listing number="18-6" file-name="src/lib.rs" caption="پیاده‌سازی دیگر `Screen` و `run` با generics و trait bound">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-06/src/lib.rs:here}}
```

</Listing>

این نسخه ما را به نمونه‌ای از `Screen` محدود می‌کند که فهرستش یا همگی `Button` هستند یا همگی `TextField`. اگر collection همیشه هم‌نوع است، generics و trait bound مناسب‌ترند، چون تعریف‌ها در compile time برای typeهای مشخص monomorphize می‌شوند.

در نسخهٔ trait object، یک نمونه از `Screen` می‌تواند `Vec<T>`ی با هم `Box<Button>` و هم `Box<TextField>` داشته باشد. اول شیوهٔ کار را می‌بینیم، بعد به هزینهٔ runtime نگاه می‌کنیم.

### پیاده‌سازی trait { #implementing-the-trait }

حالا چند type اضافه می‌کنیم که `Draw` را پیاده کنند. از `Button` شروع می‌کنیم. پیاده‌سازی کامل GUI در محدودهٔ این کتاب نیست، پس در بدنهٔ `draw` کد واقعی رسم نداریم. برای تصور پیاده‌سازی، یک `Button` می‌تواند fieldهای `width`، `height` و `label` را داشته باشد، مثل نمونهٔ ۱۸-۷.

<Listing number="18-7" file-name="src/lib.rs" caption="struct به نام `Button` که trait به نام `Draw` را پیاده می‌کند">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-07/src/lib.rs:here}}
```

</Listing>

fieldهای `width`، `height` و `label` برای `Button` با fieldهای componentهای دیگر فرق دارند. مثلاً `TextField` شاید همین‌ها را به‌همراه `placeholder` داشته باشد. همهٔ typeهایی که می‌خواهیم روی صفحه رسم شوند `Draw` را پیاده می‌کنند، اما کد method به نام `draw` برای رسم هر type متفاوت است، مثل اسکلت `Button` در اینجا. `Button` شاید block دیگری به نام `impl` داشته باشد که methodهای مربوط به click کاربر را تعریف کند. این methodها لزوماً برای type دیگری مثل `TextField` کاربرد ندارند.

اگر کاربر library بخواهد struct به نام `SelectBox` با fieldهای `width`، `height` و `options` بسازد، برای آن هم trait به نام `Draw` را پیاده می‌کند، مثل نمونهٔ ۱۸-۸.

<Listing number="18-8" file-name="src/main.rs" caption="یک crate دیگر که از `gui` استفاده می‌کند و `Draw` را برای `SelectBox` پیاده می‌کند">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-08/src/main.rs:here}}
```

</Listing>

### استفاده از trait { #using-the-trait }

کاربر library می‌تواند در `main` یک نمونه از `Screen` بسازد. با قرار دادن `SelectBox` و `Button` در `Box<T>`، آن‌ها به trait object تبدیل می‌شوند و می‌توانند در `Screen` قرار بگیرند. بعد `run` را روی `Screen` صدا می‌زند تا برای هر component، `draw` اجرا شود. پیاده‌سازی در نمونهٔ ۱۸-۹ آمده است.

<Listing number="18-9" file-name="src/main.rs" caption="استفاده از trait object برای نگه داشتن typeهای متفاوتی که یک trait مشترک را پیاده می‌کنند">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-09/src/main.rs:here}}
```

</Listing>

وقتی library را می‌نوشتیم خبر نداشتیم کسی `SelectBox` اضافه می‌کند. با این حال `Screen` توانست روی type تازه کار کند و آن را رسم کند، چون `SelectBox`، trait به نام `Draw` و در نتیجه method به نام `draw` را پیاده کرده است.

این ایده که مهم باشد یک مقدار به چه پیام‌هایی پاسخ می‌دهد، برخلاف توجه به type دقیقش، شبیه _duck typing_ در زبان‌های dynamically typed است. اگر مثل اردک راه می‌رود و مثل اردک صدا می‌دهد، پس آن را اردک در نظر بگیر. در پیاده‌سازی `run` روی `Screen` در نمونهٔ ۱۸-۵، لازم نیست `run` type دقیق component را بداند. بررسی نمی‌کند که آیتم `Button` است یا `SelectBox`. فقط `draw` را صدا می‌زند. با تعریف type آیتم‌های vector به نام `components` به صورت `Box<dyn Draw>`، گفته‌ایم `Screen` فقط به مقداری احتیاج دارد که بتوان رویش `draw` را صدا زد.

مزیت این رویکرد در Rust این است که type system پیش از اجرا بررسی می‌کند method موردنیاز وجود دارد. نیازی نیست در runtime امتحان کنید مقدار method را دارد یا نگران باشید که فراخوانی ناخواسته به خاطر نبودن آن خطا بدهد. اگر مقدار trait موردنیاز trait object را نداشته باشد، Rust کد را compile نمی‌کند.

در نمونهٔ ۱۸-۱۰ می‌بینیم اگر برای component یک `Screen`، مقدار `String` بدهیم چه اتفاقی می‌افتد.

<Listing number="18-10" file-name="src/main.rs" caption="تلاش برای استفاده از typeی که trait موردنیاز trait object را پیاده نمی‌کند">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-10/src/main.rs}}
```

</Listing>

چون `String` trait به نام `Draw` را پیاده نمی‌کند، این خطا را می‌گیریم:

```console
{{#include ../listings/ch18-oop/listing-18-10/output.txt}}
```

خطا دو سرنخ می‌دهد. یا داریم چیزی را به اشتباه به `Screen` می‌دهیم و باید type دیگری بدهیم، یا لازم است `Draw` را برای `String` پیاده کنیم تا `Screen` بتواند `draw` را روی آن صدا بزند.

<!-- BEGIN INTERVENTION: cce62358-5291-4eb3-84d6-fbc570873ee3 -->

### trait object و type inference { #trait-objects-and-type-inference }

یکی از دشواری‌های trait object به type inference مربوط است. مثلاً در `Vec<T>`، وقتی `T` trait object نیست، Rust فقط باید type یک عنصر را بداند تا `T` را تشخیص دهد. بنابراین یک vector خالی به خطای type inference منجر می‌شود:

```rust,ignore,does_not_compile
# fn main() {
let v = vec![];
// error[E0282]: type annotations needed for `Vec<T>`
# }
```

با افزودن یک آیتم، Rust می‌تواند type بردار را تشخیص دهد:

```rust,ignore
# fn main() {
let v = vec!["Hello world"];
// ok, v : Vec<&str>
# }
```

تشخیص type برای trait object سخت‌تر است. مثلاً اگر در نمونهٔ ۱۸-۹، array به نام `components` را این‌طور در یک variable جدا بگذاریم:

```rust,ignore,does_not_compile
fn main() {
    let components = vec![
        Box::new(SelectBox { /* .. */ }),
        Box::new(Button { /* .. */ }),
    ];
    let screen = Screen { components };
    screen.run();
}
```

<span class="caption">نمونهٔ ۱۸-۱۱: جدا کردن array به نام components باعث خطای type می‌شود</span>

با این بازآرایی، برنامه دیگر compile نمی‌شود. compiler این خطا را می‌دهد:

```text
error[E0308]: mismatched types
   --> test.rs:55:14
    |
55  |       Box::new(Button {
    |  _____--------_^
    | |     |
    | |     arguments to this function are incorrect
56  | |       width: 50,
57  | |       height: 10,
58  | |       label: String::from("OK"),
59  | |     }),
    | |_____^ expected `SelectBox`, found `Button`
```

در نمونهٔ ۱۸-۹، compiler می‌داند vector به نام `components` باید از type به صورت `Vec<Box<dyn Draw>>` باشد، چون تعریف `Screen` آن را مشخص کرده است. اما در نمونهٔ ۱۸-۱۱ هنگام تعریف `components` این اطلاعات را ندارد. برای رفع مشکل باید سرنخی به type inference بدهید. مثلاً روی یکی از آیتم‌های vector یک cast صریح بگذارید:

```rust,ignore
let components = vec![
    Box::new(SelectBox { /* .. */ }) as Box<dyn Draw>,
    Box::new(Button { /* .. */ }),
];
```

یا type را در let-binding به‌صراحت بنویسید، مثل این:

```rust,ignore
let components: Vec<Box<dyn Draw>> = vec![
    Box::new(SelectBox { /* .. */ }),
    Box::new(Button { /* .. */ }),
];
```

به طور کلی بد نیست در نظر بگیرید که trait object ممکن است از نظر type inference، کار با API را برای مصرف‌کننده سخت‌تر کند.

<!-- END INTERVENTION: cce62358-5291-4eb3-84d6-fbc570873ee3 -->


<!-- Old headings. Do not remove or links may break. -->

<a id="trait-objects-perform-dynamic-dispatch"></a>

### dynamic dispatch چطور انجام می‌شود { #performing-dynamic-dispatch }

در بخش [«عملکرد کدی که generics دارد»][performance-of-code-using-generics]<!-- ignore --> در فصل ۱۰ دربارهٔ monomorphization حرف زدیم. compiler برای هر type مشخصی که به جای generic type parameter می‌گذاریم، یک نسخهٔ nongeneric از functionها و methodها تولید می‌کند. در کد حاصل _static dispatch_ داریم. یعنی compiler در compile time می‌داند کدام method را صدا می‌زنید. در _dynamic dispatch_ آن زمان هنوز معلوم نیست کدام method صدا زده می‌شود. compiler کدی می‌سازد که در runtime آن را پیدا کند.

Rust برای trait object از dynamic dispatch استفاده می‌کند. compiler همهٔ typeهای احتمالی را نمی‌شناسد، پس نمی‌داند method را از کدام پیاده‌سازی انتخاب کند. در runtime از pointerهای داخل trait object برای پیدا کردن method استفاده می‌کند. این جست‌وجو هزینه‌ای دارد که در static dispatch نیست. dynamic dispatch جلوی inline کردن method را هم می‌گیرد و در نتیجه بعضی بهینه‌سازی‌ها ممکن نیستند. Rust برای محل‌هایی که می‌شود dynamic dispatch را به کار برد مجموعه قواعدی به نام _dyn compatibility_ دارد. جزئیات این قواعد در محدودهٔ بحث نیست، اما در [مرجع Rust][dyn-compatibility]<!-- ignore --> می‌توانید بیشتر بخوانید. در مقابل، در کد نمونهٔ ۱۸-۵ انعطاف بیشتری به دست آوردیم و آن را در نمونهٔ ۱۸-۹ دیدیم. بنابراین این هزینه را در کنار مزیتش بسنجید.

{{#quiz ../quizzes/ch17-02-trait-objects.toml}}

[performance-of-code-using-generics]: ch10-01-syntax.html#performance-of-code-using-generics
[dynamically-sized]: ch20-03-advanced-types.html#dynamically-sized-types-and-the-sized-trait
[dyn-compatibility]: https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility
