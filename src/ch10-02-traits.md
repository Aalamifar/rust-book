<!-- Old headings. Do not remove or links may break. -->

<a id="traits-defining-shared-behavior"></a>

## تعریف رفتار مشترک با trait { #defining-shared-behavior-with-traits }

_Trait_ توانایی‌ای را تعریف می‌کند که یک type می‌تواند با type های دیگر به اشتراک بگذارد. با trait، رفتار مشترک را به‌شکل انتزاعی بیان می‌کنیم. با _trait bound_ هم می‌گوییم یک generic type می‌تواند هر type ی باشد که رفتاری مشخص داشته باشد.

> **نکته:** trait شبیه امکانی است که در بعضی زبان‌های دیگر interface می‌نامند، با چند تفاوت.

### تعریف trait { #defining-a-trait }

رفتار یک type از method هایی می‌آید که می‌توانیم روی آن صدا بزنیم. اگر بتوانیم method های یکسانی را روی چند type صدا بزنیم، رفتار مشترک دارند. در تعریف trait، امضاهای method را کنار هم می‌گذاریم تا مجموعهٔ رفتارهای لازم برای یک هدف را مشخص کنیم.

فرض کنید چند struct داریم که متن‌هایی از جنس و اندازهٔ متفاوت نگه می‌دارند. `NewsArticle` خبر نوشته‌شده در محلی مشخص را نگه می‌دارد. `SocialPost` حداکثر ۲۸۰ character و metadata ای دارد که نشان می‌دهد نوشتهٔ تازه، بازنشر یا پاسخ به نوشتهٔ دیگری است.

می‌خواهیم یک library crate به نام `aggregator` بسازیم که خلاصهٔ داده‌های یک instance از `NewsArticle` یا `SocialPost` را نمایش دهد. برای گرفتن خلاصهٔ هر type، method به نام `summarize` را روی یک instance صدا می‌زنیم. نمونهٔ ۱۰-۱۲ تعریف trait عمومی `Summary` را نشان می‌دهد که همین رفتار را بیان می‌کند.

<Listing number="10-12" file-name="src/lib.rs" caption="trait به نام `Summary` که رفتار method به نام `summarize` را تعریف می‌کند">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-12/src/lib.rs}}
```

</Listing>

با keyword به نام `trait` شروع می‌کنیم و بعد نام trait را می‌نویسیم که اینجا `Summary` است. آن را `pub` هم می‌کنیم تا crate های وابسته بتوانند از آن استفاده کنند. درون آکولادها امضای method های لازم را می‌نویسیم که در این مثال `fn summarize(&self) -> String` است.

بعد از امضا به‌جای بدنه در آکولاد، semicolon می‌گذاریم. هر type ی که این trait را پیاده کند، باید بدنهٔ مناسب خودش را بنویسد. compiler بررسی می‌کند که هر type دارای `Summary`، method به نام `summarize` را دقیقاً با همین امضا تعریف کرده باشد.

یک trait می‌تواند چند method داشته باشد. هر امضا را در یک خط می‌نویسیم و به انتهای آن semicolon می‌گذاریم.

### پیاده‌سازی trait روی یک type { #implementing-a-trait-on-a-type }

حالا که امضاهای لازم برای `Summary` را تعریف کرده‌ایم، آن را روی type های aggregator پیاده می‌کنیم. در نمونهٔ ۱۰-۱۳، `Summary` روی `NewsArticle` از عنوان، نویسنده و محل خبر برای ساختن مقدار برگشتی `summarize` استفاده می‌کند. روی `SocialPost`، خلاصه از نام کاربری و متن کامل نوشته ساخته می‌شود، با این فرض که متن از قبل به ۲۸۰ character محدود شده است.

<Listing number="10-13" file-name="src/lib.rs" caption="پیاده‌سازی trait به نام `Summary` روی `NewsArticle` و `SocialPost`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-13/src/lib.rs:here}}
```

</Listing>

پیاده‌سازی trait روی type شبیه تعریف method معمولی است. فرقش این است که بعد از `impl` نام trait، سپس keyword به نام `for` و بعد نام type را می‌نویسیم. در block از نوع `impl` امضاهای تعیین‌شده در تعریف trait را می‌آوریم. به‌جای semicolon انتهای هر امضا، در آکولادها بدنهٔ method را با رفتاری که برای این type می‌خواهیم می‌نویسیم.

چون library ما حالا `Summary` را روی `NewsArticle` و `SocialPost` پیاده کرده است، استفاده‌کنندهٔ crate می‌تواند method های trait را روی instance این type ها مثل method معمولی صدا بزند. تنها تفاوت این است که باید هم type و هم trait را در scope بیاورد. این هم نمونه‌ای از استفادهٔ یک binary crate از library crate به نام `aggregator`:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-01-calling-trait-method/src/main.rs}}
```

این کد `1 new post: horse_ebooks: of course, as you probably already know, people` را چاپ می‌کند.

crate های وابسته به `aggregator` می‌توانند `Summary` را در scope بیاورند و روی type های خودشان پیاده کنند. یک محدودیت وجود دارد: trait یا type، یا هر دو، باید در crate ما تعریف شده باشند. مثلاً در `aggregator` می‌توانیم trait از standard library مثل `Display` را روی `SocialPost` پیاده کنیم چون `SocialPost` در همین crate تعریف شده است. `Summary` را روی `Vec<T>` هم می‌توانیم پیاده کنیم، چون این بار خود trait به crate ما تعلق دارد.

نمی‌توانیم trait خارجی را روی type خارجی پیاده کنیم. مثلاً در `aggregator`، امکان پیاده‌سازی `Display` روی `Vec<T>` را نداریم چون هر دو در standard library تعریف شده‌اند. این محدودیت بخشی از ویژگی _coherence_ است و مشخصاً _orphan rule_ نام دارد، چون type والد حاضر نیست. این قاعده مانع می‌شود کد ما و دیگران همدیگر را خراب کنند. بدون آن، دو crate می‌توانستند همان trait را روی همان type پیاده کنند و Rust نمی‌دانست کدام را به کار بگیرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-implementations"></a>

### استفاده از پیاده‌سازی پیش‌فرض { #using-default-implementations }

گاهی خوب است برای بخشی یا همهٔ method های trait، رفتار پیش‌فرضی داشته باشیم تا لازم نباشد همهٔ type ها همهٔ بدنه‌ها را بنویسند. هنگام پیاده‌سازی trait روی یک type می‌توانیم برای هر method همان رفتار پیش‌فرض را نگه داریم یا آن را override کنیم.

در نمونهٔ ۱۰-۱۴، به‌جای اینکه مثل ۱۰-۱۲ فقط امضای `summarize` را بنویسیم، برای method متعلق به `Summary` یک string پیش‌فرض برمی‌گردانیم.

<Listing number="10-14" file-name="src/lib.rs" caption="تعریف `Summary` با پیاده‌سازی پیش‌فرض برای `summarize`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-14/src/lib.rs:here}}
```

</Listing>

برای خلاصه کردن instance های `NewsArticle` با رفتار پیش‌فرض، یک block خالی به‌شکل `impl Summary for NewsArticle {}` می‌نویسیم.

با اینکه `summarize` را مستقیم روی `NewsArticle` تعریف نکرده‌ایم، پیاده‌سازی پیش‌فرض آماده است و گفته‌ایم `NewsArticle` دارای `Summary` است. پس باز هم می‌توانیم `summarize` را روی یک instance صدا بزنیم:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-02-calling-default-impl/src/main.rs:here}}
```

این کد `New article available! (Read more...)` را چاپ می‌کند.

با اضافه کردن پیاده‌سازی پیش‌فرض، نیازی به تغییر پیاده‌سازی `Summary` روی `SocialPost` در نمونهٔ ۱۰-۱۳ نداریم. syntax مربوط به override کردن رفتار پیش‌فرض همان syntax پیاده‌سازی method ی است که پیش‌فرض ندارد.

پیاده‌سازی پیش‌فرض می‌تواند method دیگری از همان trait را صدا بزند، حتی اگر آن method پیش‌فرضی نداشته باشد. با این روش، trait رفتار زیادی ارائه می‌کند و از implementor فقط بخش کوچکی را می‌خواهد. مثلاً می‌توانیم برای `Summary`، پیاده‌سازی `summarize_author` را ضروری کنیم و در بدنهٔ پیش‌فرض `summarize`، آن را صدا بزنیم:

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:here}}
```

برای استفاده از این نسخهٔ `Summary`، موقع پیاده‌سازی trait روی type فقط لازم است `summarize_author` را تعریف کنیم:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:impl}}
```

بعد از تعریف `summarize_author` می‌توانیم `summarize` را روی instance های `SocialPost` صدا بزنیم. پیش‌فرض `summarize`، بدنه‌ای را که ما برای `summarize_author` نوشته‌ایم صدا می‌زند. با نوشتن همان بخش کوتاه، `Summary` رفتار `summarize` را در اختیارمان می‌گذارد. به این شکل:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/main.rs:here}}
```

این کد `1 new post: (Read more from @horse_ebooks...)` را چاپ می‌کند.

نمی‌شود از درون override یک method، پیاده‌سازی پیش‌فرض همان method را صدا زد.

{{#quiz ../quizzes/ch10-02-traits-sec1.toml}}

<!-- Old headings. Do not remove or links may break. -->

<a id="traits-as-parameters"></a>

### استفاده از trait در parameter { #using-traits-as-parameters }

حالا که تعریف و پیاده‌سازی trait را دیدید، ببینیم چطور function ی تعریف کنیم که چند type مختلف را بپذیرد. از `Summary` که در نمونهٔ ۱۰-۱۳ روی `NewsArticle` و `SocialPost` پیاده کردیم، برای تعریف `notify` استفاده می‌کنیم. این function، method به نام `summarize` را روی parameter به نام `item` صدا می‌زند. `item` از هر type ی است که `Summary` را پیاده کرده باشد. syntax به‌شکل `impl Trait` را به کار می‌بریم:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-04-traits-as-parameters/src/lib.rs:here}}
```

به‌جای type مشخص برای `item`، می‌نویسیم `impl` و بعد نام trait را می‌آوریم. این parameter هر type ی را با پیاده‌سازی trait مشخص‌شده می‌پذیرد. در بدنهٔ `notify` می‌توانیم method های `Summary` مثل `summarize` را روی `item` صدا بزنیم. هر instance از `NewsArticle` یا `SocialPost` را می‌توان به `notify` داد. اگر type دیگری مثل `String` یا `i32` بدهیم، compile نمی‌شود چون آن‌ها `Summary` را پیاده نکرده‌اند.

<!-- Old headings. Do not remove or links may break. -->

<a id="fixing-the-largest-function-with-trait-bounds"></a>

#### syntax مربوط به trait bound { #trait-bound-syntax }

`impl Trait` برای حالت ساده مناسب است. در اصل شکل کوتاه syntax مفصل‌تری به نام _trait bound_ است که به این شکل نوشته می‌شود:

```rust,ignore
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

این شکل بلندتر با مثال بخش پیش معادل است. trait bound را با اعلان generic type parameter، بعد از colon و داخل angle bracket، می‌نویسیم.

`impl Trait` در موارد ساده کوتاه و راحت است. syntax کامل trait bound می‌تواند شرط‌های پیچیده‌تری را بیان کند. مثلاً دو parameter داشته باشیم که هر دو `Summary` را پیاده می‌کنند. با `impl Trait` به این شکل نوشته می‌شود:

```rust,ignore
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```

`impl Trait` وقتی مناسب است که `item1` و `item2` بتوانند type های متفاوت داشته باشند، به شرط آنکه هر دو `Summary` را پیاده کنند. اگر بخواهیم type هر دو یکی باشد، باید از trait bound استفاده کنیم:

```rust,ignore
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```

`T` که type مربوط به هر دو parameter یعنی `item1` و `item2` است باعث می‌شود argument های هر دو، یک type مشخص داشته باشند.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-multiple-trait-bounds-with-the--syntax"></a>

#### چند trait bound با `+` { #multiple-trait-bounds-with-the--syntax }

می‌توانیم چند trait bound تعیین کنیم. مثلاً می‌خواهیم `notify` بتواند هم `summarize` را روی `item` صدا بزند و هم آن را برای نمایش format کند. در تعریف `notify` می‌گوییم `item` باید هم `Display` و هم `Summary` را پیاده‌سازی کند. با syntax به‌شکل `+`:

```rust,ignore
pub fn notify(item: &(impl Summary + Display)) {
```

syntax به‌شکل `+` برای trait bound روی generic type هم معتبر است:

```rust,ignore
pub fn notify<T: Summary + Display>(item: &T) {
```

با این دو trait bound، بدنهٔ `notify` هم می‌تواند `summarize` را صدا بزند و هم `item` را با `{}` format کند.

#### خواناتر کردن trait bound با `where` { #clearer-trait-bounds-with-where-clauses }

وقتی trait bound زیاد باشد، خواندن امضا دشوار می‌شود. هر generic، trait bound های خودش را دارد و در function با چند generic type parameter، این شرط‌ها بین نام function و فهرست parameter ها جمع می‌شوند. برای همین Rust syntax دیگری دارد که شرط‌ها را بعد از امضا در clause به نام `where` می‌آورد. به‌جای این شکل:

```rust,ignore
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

می‌توانیم از clause به نام `where` استفاده کنیم:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-07-where-clause/src/lib.rs:here}}
```

حالا امضا خلوت‌تر است. نام function، parameter ها و return type کنار هم‌اند، مثل function ی که trait bound زیادی ندارد.

### برگرداندن type ی با پیاده‌سازی trait { #returning-types-that-implement-traits }

با syntax به‌شکل `impl Trait` در جای return type می‌توانیم مقداری برگردانیم که type اش یک trait را پیاده می‌کند:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-05-returning-impl-trait/src/lib.rs:here}}
```

با `impl Summary` در return type می‌گوییم `returns_summarizable` از type ی مقدار برمی‌گرداند که `Summary` را پیاده می‌کند، بدون ذکر type مشخص. در مثال ما `returns_summarizable` یک `SocialPost` می‌دهد، اما فراخواننده لازم نیست بداند.

این شیوه، به‌خصوص برای closure و iterator که در فصل ۱۳ می‌بینیم، مفید است. آن‌ها type هایی دارند که فقط compiler می‌شناسد یا نوشتنشان خیلی طولانی است. با `impl Trait` کوتاه می‌گوییم function از type ی مقدار می‌دهد که `Iterator` را پیاده کرده است.

`impl Trait` فقط وقتی قابل‌استفاده است که یک type مشخص برگردانید. برای نمونه، کدی که با return type به‌شکل `impl Summary` گاهی `NewsArticle` و گاهی `SocialPost` بدهد، کار نمی‌کند:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-06-impl-trait-returns-one-type/src/lib.rs:here}}
```

به‌خاطر نحوهٔ پیاده‌سازی `impl Trait` در compiler، برگرداندن یکی از `NewsArticle` و `SocialPost` مجاز نیست. در بخش [«انتزاع رفتار مشترک با trait object»][trait-objects]<!-- ignore --> از فصل ۱۸ می‌بینیم چطور function ی با این رفتار بنویسیم.

### پیاده‌سازی شرطی method با trait bound { #using-trait-bounds-to-conditionally-implement-methods }

با trait bound روی block از نوع `impl` که generic type parameter دارد، می‌شود method را مشروط به پیاده‌سازی trait روی type کرد. مثلاً `Pair<T>` در نمونهٔ ۱۰-۱۵ همیشه function به نام `new` را برای ساخت instance تازهٔ `Pair<T>` دارد. از بخش [«syntax مربوط به method»][methods]<!-- ignore --> در فصل ۵ به یاد دارید که `Self` نام دیگر type مربوط به block از نوع `impl` است، یعنی اینجا `Pair<T>`. اما در block بعدی، `cmp_display` فقط وقتی برای `Pair<T>` تعریف می‌شود که `T` هم trait به نام `PartialOrd` برای مقایسه و هم `Display` برای چاپ را پیاده کند.

<Listing number="10-15" file-name="src/lib.rs" caption="پیاده‌سازی شرطی method روی generic type بر مبنای trait bound">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-15/src/lib.rs}}
```

</Listing>

می‌توانیم trait ی را برای همهٔ type هایی که trait دیگری دارند هم پیاده کنیم. به پیاده‌سازی trait روی هر type ی که trait bound ها را برآورده کند، _blanket implementation_ می‌گویند. standard library زیاد از آن استفاده می‌کند. مثلاً `ToString` را روی هر type دارای `Display` پیاده کرده است. block از نوع `impl` در standard library شبیه این است:

```rust,ignore
impl<T: Display> ToString for T {
    // --snip--
}
```

با این blanket implementation، می‌توانیم method به نام `to_string` از trait به نام `ToString` را روی هر type دارای `Display` صدا بزنیم. مثلاً چون integer ها `Display` را پیاده می‌کنند، می‌شود آن‌ها را به `String` مربوط به خودشان تبدیل کرد:

```rust
let s = 3.to_string();
```

در مستندات trait، blanket implementation ها زیر بخش «Implementors» می‌آیند.

با trait و trait bound، می‌توانیم با generic type parameter تکرار را کم کنیم و هم‌زمان به compiler بگوییم generic type چه رفتاری باید داشته باشد. compiler بررسی می‌کند هر type مشخصی که با کد استفاده می‌شود، آن رفتار را ارائه کند. در زبان با dynamic typing، فراخوانی method ی که روی type تعریف نشده ممکن است تازه در runtime خطا بدهد. Rust خطا را به compile time می‌آورد تا پیش از اجرا حلش کنیم. چون بررسی رفتار همان‌جا انجام شده، لازم نیست کد جداگانه‌ای برای بررسی در runtime بنویسیم. این کار کارایی را بهتر می‌کند و انعطاف generics را نگه می‌دارد.

{{#quiz ../quizzes/ch10-02-traits-sec2.toml}}

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[methods]: ch05-03-method-syntax.html#method-syntax
