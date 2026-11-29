## traitهای پیشرفته { #advanced-traits }

در فصل ۱۰، در بخش [«تعریف رفتار مشترک با trait»][traits]<!-- ignore --> با trait آشنا شدیم. حالا که Rust را بیشتر می‌شناسید، می‌توانیم جزئیات پیشرفته‌ترش را بررسی کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-placeholder-types-in-trait-definitions-with-associated-types"></a>
<a id="associated-types"></a>

### تعریف trait با associated type { #defining-traits-with-associated-types }

_Associated type_ نامی برای یک type در تعریف trait است. methodهای trait می‌توانند آن نام را در signature خود به کار ببرند. کسی که trait را پیاده می‌کند مشخص می‌کند در آن پیاده‌سازی چه type مشخصی جای آن می‌نشیند. این‌طور trait را می‌نویسیم بی‌آنکه از قبل type همهٔ مقدارهایش را بدانیم.

بسیاری از قابلیت‌های این فصل فقط در موقعیت‌های خاص به کار می‌آیند. associated type جایی در میانه است. از مباحث پایه کمتر، ولی از بسیاری از قابلیت‌های همین فصل بیشتر با آن روبه‌رو می‌شوید.

یکی از نمونه‌ها trait به نام `Iterator` در standard library است. associated type آن `Item` نام دارد و type مقدارهایی را نشان می‌دهد که iterator یکی‌یکی برمی‌گرداند. Listing 20-13 تعریف `Iterator` را نشان می‌دهد.

<Listing number="20-13" caption="تعریف trait به نام `Iterator` با associated type به نام `Item`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-13/src/lib.rs}}
```

</Listing>

`Item` فعلاً نامی برای type است که بعداً مشخص می‌شود. signature مربوط به `next` می‌گوید خروجی `Option<Self::Item>` است. در هر پیاده‌سازی `Iterator`، type واقعی `Item` مشخص می‌شود و `next` یک `Option` از همان type می‌دهد.

این قابلیت شبیه generic به نظر می‌رسد. generic هم اجازه می‌دهد function را بی‌آنکه از قبل type را مشخص کنیم بنویسیم. برای دیدن فرقشان، پیاده‌سازی `Iterator` روی `Counter` را ببینید. اینجا `Item` از نوع `u32` است.

<Listing file-name="src/lib.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-22-iterator-on-counter/src/lib.rs:ch19}}
```

</Listing>

ظاهر syntax شبیه generic است. پس چرا تعریف `Iterator` را مانند Listing 20-14 با generic نمی‌نویسیم؟

<Listing number="20-14" caption="تعریف فرضی `Iterator` با generic">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-14/src/lib.rs}}
```

</Listing>

در تعریف generic مربوط به Listing 20-14، می‌توان برای `Counter` چند پیاده‌سازی از `Iterator` داشت. مثلاً `Iterator<String> for Counter` هم ممکن است. هر بار type parameter مقدار مشخص دیگری می‌گیرد. آن وقت موقع فراخوانی `next` روی `Counter` باید type annotation بدهیم تا Rust بفهمد کدام پیاده‌سازی را می‌خواهیم.

با associated type لازم نیست این annotation را هر بار بنویسیم. فقط یک `impl Iterator for Counter` می‌تواند وجود داشته باشد و همان‌جا type مربوط به `Item` یک بار تعیین می‌شود. پس هر بار که `next` را روی `Counter` فراخوانی می‌کنیم لازم نیست دوباره بگوییم iterator از مقدارهای `u32` است.

associated type بخشی از قرارداد trait است. هر پیاده‌سازی باید type مشخصی برای آن بدهد. معمولاً نامی انتخاب می‌کنیم که کاربرد type را نشان دهد و در مستندات API هم توضیحش می‌دهیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-generic-type-parameters-and-operator-overloading"></a>

### type parameter پیش‌فرض و operator overloading { #using-default-generic-parameters-and-operator-overloading }

برای generic type parameter می‌توان یک type مشخص به‌عنوان پیش‌فرض گذاشت. اگر همان type مناسب باشد، پیاده‌ساز trait لازم نیست آن را دوباره بنویسد. در تعریف generic با syntax به‌شکل `<PlaceholderType=ConcreteType>` پیش‌فرض را تعیین می‌کنیم.

این امکان در _operator overloading_ به کار می‌آید. یعنی رفتار operatorی مثل `+` را برای typeهای موردنظر خودمان تعریف کنیم.

Rust اجازه نمی‌دهد operator تازه‌ای اختراع کنیم یا هر operator دلخواهی را overload کنیم. اما برای operatorهای موجود در `std::ops` می‌توان trait مربوط را پیاده کرد. مثلاً در Listing 20-15، با پیاده‌سازی `Add` روی struct به نام `Point`، دو instance از `Point` را با `+` جمع می‌کنیم.

<Listing number="20-15" file-name="src/main.rs" caption="پیاده‌سازی `Add` برای استفاده از `+` روی مقدارهای `Point`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-15/src/main.rs}}
```

</Listing>

method به نام `add`، مقدار `x` هر دو `Point` و سپس مقدار `y` هر دو را جمع و یک `Point` تازه می‌سازد. trait به نام `Add` یک associated type به نام `Output` دارد که type برگشتی از `add` را تعیین می‌کند.

generic پیش‌فرض را در خود تعریف `Add` می‌بینید.

```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```

بیشتر این تعریف آشناست. یک trait داریم با یک method و یک associated type. بخش تازه `Rhs=Self` است که به آن _default type parameter_ می‌گوییم. `Rhs` مخفف right-hand side است و type پارامتر `rhs` را در `add` تعیین می‌کند. اگر در پیاده‌سازی `Add` برای `Rhs` چیزی ننویسیم، از `Self`، یعنی همان typeی که `Add` را روی آن پیاده می‌کنیم، استفاده می‌شود.

در پیاده‌سازی `Add` برای `Point`، پیش‌فرض `Rhs` مناسب بود چون می‌خواستیم دو `Point` را جمع کنیم. حالا موردی را ببینیم که برای `Rhs` type دیگری لازم داریم.

دو struct به نام‌های `Millimeters` و `Meters` داریم که مقدارها را در دو واحد نگه می‌دارند. به پیچیدن یک type موجود در struct جدید و کوچک، _newtype pattern_ می‌گوییم. در [بخش پیاده‌سازی trait خارجی با newtype][newtype]<!-- ignore --> بیشتر می‌خوانید. می‌خواهیم میلی‌متر و متر را جمع کنیم و `Add` تبدیل واحد را انجام دهد. در Listing 20-16، برای `Millimeters`، مقدار `Rhs` را `Meters` می‌گذاریم.

<Listing number="20-16" file-name="src/lib.rs" caption="پیاده‌سازی `Add` برای جمع کردن `Millimeters` و `Meters`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-16/src/lib.rs}}
```

</Listing>

برای جمع دو واحد، `impl Add<Meters>` می‌نویسیم. این کار type مربوط به `Rhs` را مشخص می‌کند تا از `Self` پیش‌فرض استفاده نشود.

type parameter پیش‌فرض دو کاربرد اصلی دارد.

1. گسترش یک type بدون خراب کردن کد موجود
2. امکان سفارشی‌سازی در مواردی که بیشتر کاربران نیازی به آن ندارند

trait به نام `Add` در standard library نمونهٔ کاربرد دوم است. بیشتر وقت‌ها دو مقدار از یک type را جمع می‌کنیم، ولی `Add` اجازه می‌دهد حالت‌های دیگر را هم تعریف کنیم. type parameter پیش‌فرض باعث می‌شود در بیشتر پیاده‌سازی‌ها پارامتر اضافی ننویسیم و کد کوتاه‌تر بماند.

کاربرد اول همین ایده را برای کد موجود به کار می‌گیرد. اگر بخواهید type parameter تازه‌ای به trait موجود بدهید، با تعیین پیش‌فرض می‌توانید امکاناتش را گسترش دهید و پیاده‌سازی‌های قبلی همچنان کار کنند.

<!-- Old headings. Do not remove or links may break. -->

<a id="fully-qualified-syntax-for-disambiguation-calling-methods-with-the-same-name"></a>
<a id="disambiguating-between-methods-with-the-same-name"></a>

### انتخاب میان methodهای هم‌نام { #disambiguating-between-identically-named-methods }

دو trait می‌توانند method هم‌نام داشته باشند و Rust اجازه می‌دهد هر دو را روی یک type پیاده کنید. روی خود type هم می‌توان یک method مستقیم با همان نام داشت.

موقع فراخوانی باید معلوم باشد کدام method را می‌خواهید. در Listing 20-17، دو trait به نام‌های `Pilot` و `Wizard` هر دو method به نام `fly` دارند. هر دو را روی `Human` پیاده می‌کنیم. خود `Human` هم یک `fly` دارد و هر کدام کار متفاوتی انجام می‌دهند.

<Listing number="20-17" file-name="src/main.rs" caption="دو پیاده‌سازی `fly` از طریق trait و یک پیاده‌سازی مستقیم روی `Human`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-17/src/main.rs:here}}
```

</Listing>

وقتی `fly` را روی `Human` فراخوانی کنیم، پیش‌فرض compiler همان methodی است که مستقیم روی type تعریف شده. Listing 20-18 همین رفتار را نشان می‌دهد.

<Listing number="20-18" file-name="src/main.rs" caption="فراخوانی `fly` روی یک instance از `Human`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-18/src/main.rs:here}}
```

</Listing>

خروجی `*waving arms furiously*` است و نشان می‌دهد `fly` مستقیمِ `Human` اجرا شده است.

برای فراخوانی `fly` از trait به نام `Pilot` یا `Wizard`، باید صریح‌تر بگوییم کدام را می‌خواهیم. در Listing 20-19 این syntax را می‌بینید.

<Listing number="20-19" file-name="src/main.rs" caption="مشخص کردن trait برای فراخوانی `fly`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-19/src/main.rs:here}}
```

</Listing>

نوشتن نام trait پیش از نام method، پیاده‌سازی `fly` را مشخص می‌کند. می‌شد `Human::fly(&person)` هم نوشت که معادل `person.fly()` در Listing 20-19 است. اگر ابهامی نیست، شکل کوتاه‌تر کافی است.

خروجی این کد به شکل زیر است.

```console
{{#include ../listings/ch20-advanced-features/listing-20-19/output.txt}}
```

چون `fly` پارامتر `self` دارد، اگر دو type یک trait مشترک را پیاده کرده بودند، Rust از روی type مربوط به `self` تشخیص می‌داد کدام پیاده‌سازی را اجرا کند.

اما associated functionی که method نیست، `self` ندارد. اگر چند trait یا type چنین function هم‌نامی داشته باشند، شاید Rust نتواند type موردنظر را تشخیص دهد. اینجا از fully qualified syntax استفاده می‌کنیم. در Listing 20-20، یک پناهگاه حیوانات می‌خواهد نام همهٔ توله‌سگ‌ها را Spot بگذارد. trait به نام `Animal` یک associated function به نام `baby_name` دارد. آن را روی struct به نام `Dog` پیاده می‌کنیم و خود `Dog` هم یک associated function مستقیم به نام `baby_name` دارد.

<Listing number="20-20" file-name="src/main.rs" caption="یک associated function در trait و نمونهٔ هم‌نام آن روی type پیاده‌ساز">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-20/src/main.rs}}
```

</Listing>

نسخهٔ `baby_name` که مستقیم روی `Dog` تعریف شده نام توله‌سگ را Spot می‌دهد. `Dog`، trait به نام `Animal` را هم پیاده می‌کند که ویژگی‌های مشترک حیوانات را توصیف می‌کند. در پیاده‌سازی `baby_name` از طرف `Animal`، نام این مرحله از زندگی سگ را puppy می‌گذاریم.

در `main`، فراخوانی `Dog::baby_name` همان نسخه‌ای را اجرا می‌کند که مستقیم روی `Dog` تعریف شده. خروجی آن به این شکل است.

```console
{{#include ../listings/ch20-advanced-features/listing-20-20/output.txt}}
```

این خروجی هدف ما نیست. می‌خواهیم `baby_name` را از پیاده‌سازی `Animal` برای `Dog` فراخوانی کنیم تا `A baby dog is called a puppy` چاپ شود. نوشتن نام trait مثل Listing 20-19 اینجا کافی نیست. با تغییری که در Listing 20-21 می‌بینید، `main` خطای compile می‌دهد.

<Listing number="20-21" file-name="src/main.rs" caption="تلاش برای فراخوانی `baby_name` از `Animal` بدون تعیین پیاده‌سازی">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-21/src/main.rs:here}}
```

</Listing>

`Animal::baby_name` پارامتر `self` ندارد. چون شاید typeهای دیگری هم `Animal` را پیاده کنند، Rust نمی‌داند کدام نسخه را می‌خواهیم و خطای زیر را می‌دهد.

```console
{{#include ../listings/ch20-advanced-features/listing-20-21/output.txt}}
```

برای مشخص کردن اینکه پیاده‌سازی `Animal` برای `Dog` را می‌خواهیم، از fully qualified syntax استفاده می‌کنیم. شکلش را در Listing 20-22 می‌بینید.

<Listing number="20-22" file-name="src/main.rs" caption="فراخوانی صریح `baby_name` از پیاده‌سازی `Animal` برای `Dog`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-22/src/main.rs:here}}
```

</Listing>

درون angle bracket، type annotation می‌نویسیم تا Rust بداند `baby_name` را از پیاده‌سازی `Animal` برای `Dog` می‌خواهیم. یعنی برای این فراخوانی، با `Dog` از دید `Animal` کار کند. حالا خروجی همان چیزی است که می‌خواستیم.

```console
{{#include ../listings/ch20-advanced-features/listing-20-22/output.txt}}
```

شکل کلی fully qualified syntax این است.

```rust,ignore
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```

وقتی associated function یک method نیست، `receiver` نداریم و فقط argumentهای دیگر می‌آیند. می‌توانید برای هر فراخوانی شکل کامل را بنویسید، ولی بخش‌هایی را که Rust خودش تشخیص می‌دهد می‌شود حذف کرد. شکل بلندتر معمولاً فقط وقتی لازم است که چند پیاده‌سازی هم‌نام وجود داشته باشد.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-supertraits-to-require-one-traits-functionality-within-another-trait"></a>

### استفاده از supertrait { #using-supertraits }

گاهی تعریف یک trait به امکانات trait دیگری نیاز دارد. در این صورت هر type که trait اول را پیاده می‌کند باید trait دوم را هم داشته باشد. به trait دوم که تعریف اول به آن تکیه دارد، _supertrait_ می‌گوییم.

فرض کنید trait به نام `OutlinePrint` و method به نام `outline_print` می‌خواهیم که نمایش یک مقدار را میان ستاره‌ها چاپ کند. struct به نام `Point`، trait استاندارد `Display` را پیاده می‌کند و به‌شکل `(x, y)` نمایش می‌دهد. اگر روی نقطه‌ای با `x` برابر `1` و `y` برابر `3`، method به نام `outline_print` را صدا بزنیم، انتظار چنین خروجی‌ای داریم.

```text
**********
*        *
* (1, 3) *
*        *
**********
```

در پیاده‌سازی `outline_print` می‌خواهیم از امکانات `Display` استفاده کنیم. پس باید `OutlinePrint` فقط برای typeهایی در دسترس باشد که `Display` دارند. در تعریف trait با `OutlinePrint: Display` این شرط را می‌نویسیم. این کار شبیه گذاشتن trait bound است. Listing 20-23 پیاده‌سازی را نشان می‌دهد.

<Listing number="20-23" file-name="src/main.rs" caption="پیاده‌سازی `OutlinePrint` با اتکا به `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-23/src/main.rs:here}}
```

</Listing>

با شرط `Display` می‌توانیم از `to_string` استفاده کنیم که برای هر type دارای `Display` خودکار پیاده می‌شود. بدون نوشتن دونقطه و `Display`، خطایی می‌گرفتیم که می‌گوید method به نام `to_string` برای `&Self` در scope فعلی پیدا نشده است.

ببینیم اگر `OutlinePrint` را روی typeی مثل `Point` بدون `Display` پیاده کنیم چه می‌شود.

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/src/main.rs:here}}
```

</Listing>

خطا می‌گوید `Display` لازم است ولی پیاده نشده است.

```console
{{#include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/output.txt}}
```

برای رفع خطا، `Display` را روی `Point` پیاده می‌کنیم تا شرط `OutlinePrint` برقرار شود.

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-03-impl-display-for-point/src/main.rs:here}}
```

</Listing>

حالا پیاده‌سازی `OutlinePrint` روی `Point` compile می‌شود و `outline_print` می‌تواند نقطه را با قابی از ستاره‌ها نشان بدهد.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-to-implement-external-traits-on-external-types"></a>
<a id="using-the-newtype-pattern-to-implement-external-traits"></a>

### پیاده‌سازی trait خارجی با الگوی newtype { #implementing-external-traits-with-the-newtype-pattern }

در [بخش پیاده‌سازی trait برای type][implementing-a-trait-on-a-type]<!-- ignore --> در فصل ۱۰ گفتیم طبق orphan rule، دست‌کم یکی از trait و type باید در crate خودمان تعریف شده باشد. با الگوی newtype یک type تازه می‌سازیم که type قبلی را در field تکیِ یک tuple struct جا می‌دهد. (دربارهٔ [tuple struct][tuple-structs]<!-- ignore --> در فصل ۵ خواندید.) wrapper حالا در crate ماست، پس می‌توانیم trait را روی آن پیاده کنیم. اصطلاح _newtype_ از Haskell آمده است. این الگو هزینهٔ اضافی در runtime ندارد و compiler wrapper را از نمایش نهایی حذف می‌کند.

مثلاً orphan rule اجازه نمی‌دهد `Display` را مستقیم روی `Vec<T>` پیاده کنیم، چون هر دو خارج از crate ما تعریف شده‌اند. می‌توانیم struct به نام `Wrapper` بسازیم که یک `Vec<T>` نگه می‌دارد، سپس `Display` را روی `Wrapper` پیاده و از مقدار درونی استفاده کنیم. Listing 20-24 نمونه‌اش را نشان می‌دهد.

<Listing number="20-24" file-name="src/main.rs" caption="ساخت `Wrapper` دور `Vec<String>` برای پیاده‌سازی `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-24/src/main.rs}}
```

</Listing>

در پیاده‌سازی `Display` با `self.0` به `Vec<T>` درونی دسترسی داریم، چون `Wrapper` یک tuple struct است و vector در index صفر قرار دارد. از اینجا به بعد، امکانات trait به نام `Display` را روی `Wrapper` داریم.

نقطه‌ضعف این است که `Wrapper` یک type جدید است و methodهای دادهٔ درونی‌اش را خودکار ندارد. می‌توانیم methodهای `Vec<T>` را روی `Wrapper` تعریف کنیم تا کار را به `self.0` بسپارند. برای اینکه همهٔ methodهای type درونی در دسترس باشند، یک راه پیاده‌سازی `Deref` روی `Wrapper` برای برگرداندن type درونی است. در [بخش رفتار smart pointer مثل reference][smart-pointer-deref]<!-- ignore --> از فصل ۱۵ این trait را دیدیم. اگر بخواهیم فقط بعضی امکانات `Wrapper` در دسترس باشند، باید همان methodهای موردنیاز را خودمان پیاده کنیم.

newtype حتی وقتی trait در کار نیست هم به درد می‌خورد. در بخش بعد چند راه پیشرفته‌تر برای کار با type system می‌بینیم.

{{#quiz ../quizzes/ch19-03-advanced-traits.toml}}

[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
[implementing-a-trait-on-a-type]: ch10-02-traits.html#implementing-a-trait-on-a-type
[traits]: ch10-02-traits.html
[smart-pointer-deref]: ch15-02-deref.html#treating-smart-pointers-like-regular-references
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
