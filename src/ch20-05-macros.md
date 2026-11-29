## macroها { #macros }

در طول کتاب از macroهایی مثل `println!` استفاده کردیم. حالا می‌بینیم macro چیست و چطور کار می‌کند. در Rust، _macro_ نام خانواده‌ای از قابلیت‌هاست. یک دسته declarative macro با `macro_rules!` است و دستهٔ دیگر سه نوع procedural macro دارد.

- macro سفارشی `#[derive]` مشخص می‌کند attribute به نام `derive` چه کدی برای struct یا enum اضافه کند.
- attribute-like macro برای هر item یک attribute سفارشی تعریف می‌کند.
- function-like macro شبیه فراخوانی function است، اما روی tokenهایی که به آن می‌دهیم کار می‌کند.

هر کدام را جداگانه می‌بینیم. اول ببینیم وقتی function داریم، macro چه چیزی اضافه می‌کند.

### فرق macro و function { #the-difference-between-macros-and-functions }

با macro کدی می‌نویسیم که خودش کد تولید می‌کند. به این کار _metaprogramming_ می‌گوییم. در پیوست C با attribute به نام `derive` آشنا می‌شوید که پیاده‌سازی بعضی traitها را تولید می‌کند. `println!` و `vec!` هم در طول کتاب همین ویژگی را داشتند. هر کدام هنگام _expand_ شدن، کد بیشتری می‌سازد.

metaprogramming مقدار کدی را که باید بنویسید و نگه دارید کم می‌کند. function هم این فایده را دارد، ولی macro چند امکان دیگر به ما می‌دهد.

signature یک function تعداد و type پارامترهایش را تعیین می‌کند. macro می‌تواند تعداد متفاوتی argument بگیرد. مثلاً `println!("hello")` یک argument و `println!("hello {}", name)` دو argument دارد. compiler پیش از تفسیر معنای کد، macro را expand می‌کند. پس macro می‌تواند مثلاً یک trait را برای type پیاده کند. function در runtime صدا زده می‌شود و برای پیاده‌سازی trait که در compile time انجام می‌شود دیر است.

در عوض تعریف macro پیچیده‌تر است، چون کد Rustی می‌نویسید که کد Rust دیگری می‌سازد. همین مرحلهٔ اضافه معمولاً خواندن، فهمیدن و نگه‌داری macro را سخت‌تر می‌کند.

فرق دیگر این است که macro را باید پیش از فراخوانی در فایل تعریف کنید یا وارد scope کنید. ترتیب تعریف و فراخوانی function چنین محدودیتی ندارد.

<!-- Old headings. Do not remove or links may break. -->

<a id="declarative-macros-with-macro_rules-for-general-metaprogramming"></a>

### declarative macro برای metaprogramming { #declarative-macros-for-general-metaprogramming }

پرکاربردترین دسته در Rust، _declarative macro_ است. به آن macros by example، macro با `macro_rules!` یا فقط macro هم می‌گویند. ایده‌اش شبیه expression از نوع `match` است. در فصل ۶ دیدیم که `match` نتیجهٔ یک expression را با patternها می‌سنجد و کد مربوط به pattern مطابق را اجرا می‌کند. در macro، ورودی خودِ source code است. patternها با ساختار آن کد مقایسه می‌شوند و با پیدا شدن تطبیق، بدنهٔ arm جای فراخوانی macro می‌نشیند. همهٔ این مراحل هنگام compile انجام می‌شوند.

برای تعریف از `macro_rules!` استفاده می‌کنیم. تعریف `vec!` نمونهٔ خوبی است. در فصل ۸ دیدیم که `vec!` یک vector با مقدارهای مشخص می‌سازد. مثلاً فراخوانی زیر سه integer را در یک vector می‌گذارد.

```rust
let v: Vec<u32> = vec![1, 2, 3];
```

همین `vec!` می‌تواند vectorی با دو integer یا پنج string slice بسازد. function عادی به همین شکل کار نمی‌کند، چون تعداد یا type مقدارها را از پیش نمی‌دانیم.

Listing 20-35 نسخهٔ ساده‌شدهٔ تعریف `vec!` را نشان می‌دهد.

<Listing number="20-35" file-name="src/lib.rs" caption="نسخهٔ ساده‌شدهٔ تعریف macro به نام `vec!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-35/src/lib.rs}}
```

</Listing>

> **نکته** تعریف واقعی `vec!` در standard library از همان ابتدا به اندازهٔ لازم حافظه می‌گیرد. برای ساده ماندن نمونه، آن بهینه‌سازی را اینجا نیاورده‌ایم.

attribute به‌شکل `#[macro_export]`، macro را از crate بیرون می‌دهد تا بتوان آن را در scope دیگری وارد کرد. بدون این attribute، macro به این شکل در دسترس قرار نمی‌گیرد.

تعریف با `macro_rules!` شروع می‌شود. بعد نام macro، اینجا `vec`، را بدون علامت تعجب می‌نویسیم. آکولادها بدنهٔ تعریف را مشخص می‌کنند.

ساختار بدنهٔ `vec!` شبیه `match` است. یک arm با pattern به‌شکل `( $( $x:expr ),* )` داریم و پس از `=>` کد همان arm می‌آید. اگر pattern مطابق باشد، کد آن arm تولید می‌شود. چون اینجا یک pattern بیشتر نداریم، هر شکل دیگر خطا می‌دهد. macro پیچیده‌تر می‌تواند چند arm داشته باشد.

syntax مربوط به pattern در تعریف macro با فصل ۱۹ فرق دارد. اینجا pattern با ساختار کد Rust جور می‌شود. حالا اجزای این pattern را بررسی می‌کنیم. برای تمام شکل‌های مجاز، [Rust Reference][ref] را ببینید.

یک جفت پرانتز کل pattern را در بر می‌گیرد. علامت `$` نشان می‌دهد با variable سیستم macro سروکار داریم که بخشی از کد منطبق را می‌گیرد. بعد با پرانتز دیگری بخشی را مشخص می‌کنیم که قرار است برای کد جایگزین capture شود. درون `$()`، نوشتهٔ `$x:expr` با هر expression زبان Rust جور می‌شود و نام `$x` را به آن می‌دهد.

ویرگول پس از `$()` یعنی نمونه‌های کدِ مطابق باید با یک ویرگول واقعی از هم جدا شوند. ستارهٔ `*` یعنی بخش پیش از آن صفر بار یا بیشتر تکرار می‌شود.

در `vec![1, 2, 3];`، pattern مربوط به `$x` سه بار با expressionهای `1`، `2` و `3` جور می‌شود.

حالا بدنهٔ arm را ببینید. `temp_vec.push()` در `$()*` به تعداد بخش‌هایی که با `$()` جور شده‌اند تولید می‌شود. هر `$x` با expression همان بار عوض می‌شود. در نتیجه به‌جای فراخوانی `vec![1, 2, 3];`، کد زیر تولید می‌شود.

```rust,ignore
{
    let mut temp_vec = Vec::new();
    temp_vec.push(1);
    temp_vec.push(2);
    temp_vec.push(3);
    temp_vec
}
```

حالا یک macro داریم که هر تعداد argument می‌پذیرد و کد ساخت vector از عضوهای داده‌شده را تولید می‌کند. خود vector همچنان قواعد type خودش را دارد.

برای یادگیری بیشتر به مستندات آنلاین یا [The Little Book of Rust Macros][tlborm] سر بزنید که Daniel Keep شروع کرده و Lukas Wirth ادامه داده است.

### ساخت کد از attribute با procedural macro { #procedural-macros-for-generating-code-from-attributes }

_Procedural macro_ بیشتر شبیه یک function کار می‌کند. کد را می‌گیرد، روی آن تغییر انجام می‌دهد و کد دیگری می‌دهد. declarative macro برای این کار pattern را با ساختار کد می‌سنجد. سه شکل procedural macro، یعنی `derive` سفارشی، attribute-like و function-like، همین ایدهٔ کلی را دارند.

تعریف procedural macro باید در crate جداگانه‌ای با یک crate type ویژه باشد. این محدودیت دلیل فنی دارد و شاید در آینده برداشته شود. Listing 20-36 یکی از تعریف‌ها را نشان می‌دهد. `some_attribute` جای نوع مشخصی از macro آمده است.

<Listing number="20-36" file-name="src/lib.rs" caption="نمونه‌ای از تعریف procedural macro">

```rust,ignore
use proc_macro::TokenStream;

#[some_attribute]
pub fn some_name(input: TokenStream) -> TokenStream {
}
```

</Listing>

function مربوط به procedural macro یک `TokenStream` می‌گیرد و یک `TokenStream` می‌دهد. این type در crate همراه Rust به نام `proc_macro` است و دنباله‌ای از tokenها را نمایش می‌دهد. source code ورودی به‌شکل دنبالهٔ token وارد می‌شود و کد تولیدشده هم به همین شکل برمی‌گردد. یک attribute روی function نوع procedural macro را مشخص می‌کند. می‌شود در یک crate چند نوع macro داشت.

اول با `derive` سفارشی شروع می‌کنیم و بعد تفاوت‌های دو شکل دیگر را می‌گوییم.

<!-- Old headings. Do not remove or links may break. -->

<a id="how-to-write-a-custom-derive-macro"></a>

### macro سفارشی derive { #custom-derive-macros }

می‌خواهیم در crate به نام `hello_macro`، trait به نام `HelloMacro` و associated function به نام `hello_macro` بسازیم. به‌جای اینکه استفاده‌کننده برای هر type آن را دستی پیاده کند، procedural macro می‌دهیم. با `#[derive(HelloMacro)]`، پیاده‌سازی پیش‌فرض function تولید می‌شود. خروجی آن `Hello, Macro! My name is TypeName!` است که در آن `TypeName` نام type پیاده‌ساز است. هدف این است که برنامه‌نویس بتواند با crate ما کدی مثل Listing 20-37 بنویسد.

<Listing number="20-37" file-name="src/main.rs" caption="کدی که کاربر crate با procedural macro ما می‌نویسد">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-37/src/main.rs}}
```

</Listing>

پس از تکمیل کار، خروجی `Hello, Macro! My name is Pancakes!` خواهد بود. اول یک library crate تازه می‌سازیم.

```console
$ cargo new hello_macro --lib
```

در Listing 20-38، trait به نام `HelloMacro` و associated function آن را تعریف می‌کنیم.

<Listing file-name="src/lib.rs" number="20-38" caption="تعریف trait ساده برای استفاده با macro مربوط به `derive`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-38/hello_macro/src/lib.rs}}
```

</Listing>

حالا trait و function مربوط به آن را داریم. استفاده‌کننده می‌تواند مثل Listing 20-39 خودش trait را پیاده کند.

<Listing number="20-39" file-name="src/main.rs" caption="نمونهٔ پیاده‌سازی دستی `HelloMacro` توسط استفاده‌کننده">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-39/pancakes/src/main.rs}}
```

</Listing>

ولی آن وقت برای هر type که می‌خواهد با `hello_macro` به کار ببرد باید یک block پیاده‌سازی جدا بنویسد. می‌خواهیم این تکرار را حذف کنیم.

همچنین نمی‌شود این رفتار را فقط با بدنهٔ پیش‌فرض `hello_macro` به دست آورد. Rust قابلیت reflection عمومی ندارد که در runtime نام type پیاده‌ساز را این‌طور پیدا کند. باید با macro در compile time کد بسازیم.

قدم بعد تعریف procedural macro است. در زمان نگارش کتاب این macro باید در crate جدا باشد. نام رایج crate از نوع custom `derive` برای crate به نام `foo`، برابر `foo_derive` است. پس داخل پروژهٔ `hello_macro`، crate به نام `hello_macro_derive` می‌سازیم.

```console
$ cargo new hello_macro_derive --lib
```

این دو crate به هم وابسته‌اند، پس crate مربوط به macro را در پوشهٔ `hello_macro` می‌سازیم. اگر تعریف trait در `hello_macro` عوض شود، macro در `hello_macro_derive` هم باید هماهنگ شود. هر دو crate جداگانه منتشر می‌شوند و استفاده‌کننده باید هر دو را dependency کند و وارد scope کند. می‌شد `hello_macro_derive` وابستگی `hello_macro` باشد و macro را re-export کنیم. در این چیدمان، کاربر می‌تواند حتی بدون امکانات `derive` از `hello_macro` استفاده کند.

باید `hello_macro_derive` را از نوع procedural macro اعلام کنیم. به امکانات دو crate به نام `syn` و `quote` هم نیاز داریم. آن‌ها را در _Cargo.toml_ مربوط به `hello_macro_derive` اضافه کنید.

<Listing file-name="hello_macro_derive/Cargo.toml">

```toml
{{#include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/Cargo.toml:6:12}}
```

</Listing>

برای آغاز تعریف، کد Listing 20-40 را در _src/lib.rs_ مربوط به `hello_macro_derive` قرار دهید. تا وقتی `impl_hello_macro` را تعریف نکنیم، این کد compile نمی‌شود.

<Listing number="20-40" file-name="hello_macro_derive/src/lib.rs" caption="بخش مشترک procedural macroها برای پردازش کد Rust">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/src/lib.rs}}
```

</Listing>

کد را به دو بخش تقسیم کرده‌ایم. `hello_macro_derive` از `TokenStream` ساختار می‌سازد و `impl_hello_macro`، syntax tree را به کد تازه تبدیل می‌کند. بخش بیرونی در بیشتر procedural macroها شبیه همین است. داخل `impl_hello_macro` بسته به هدف macro تغییر می‌کند.

سه crate تازه داریم: `proc_macro`، [`syn`][syn]<!-- ignore --> و [`quote`][quote]<!-- ignore -->. `proc_macro` همراه Rust است و نیازی به اضافه کردن آن به _Cargo.toml_ نداریم. این crate بخشی از API مربوط به compiler برای خواندن و تغییر کد Rust است.

`syn`، کد Rust را از متن به data structure قابل‌پردازش تبدیل می‌کند. `quote`، ساختارهای `syn` را دوباره به کد تبدیل می‌کند. این ابزارها کار با کد را ساده می‌کنند و لازم نیست خودمان parser کامل Rust بنویسیم.

وقتی کاربر روی یک type، `#[derive(HelloMacro)]` بگذارد، `hello_macro_derive` صدا زده می‌شود. ما با attribute به نام `proc_macro_derive` و مقدار `HelloMacro` این رابطه را مشخص کرده‌ایم. نام macro با نام trait یکی است، که قرارداد رایج این نوع macro است.

`hello_macro_derive`، ورودی `input` را از `TokenStream` به ساختار قابل‌پردازش تبدیل می‌کند. function به نام `parse` در `syn` یک `TokenStream` می‌گیرد و struct به نام `DeriveInput` را می‌دهد. Listing 20-41 اجزای مهم `DeriveInput` از تجزیهٔ `struct Pancakes;` را نشان می‌دهد.

<Listing number="20-41" caption="مقدار `DeriveInput` پس از parse کردن کد علامت‌گذاری‌شده در Listing 20-37">

```rust,ignore
DeriveInput {
    // --snip--

    ident: Ident {
        ident: "Pancakes",
        span: #0 bytes(95..103)
    },
    data: Struct(
        DataStruct {
            struct_token: Struct,
            fields: Unit,
            semi_token: Some(
                Semi
            )
        }
    )
}
```

</Listing>

از fieldها معلوم می‌شود کد ورودی یک unit struct با `ident` یا identifier به نام `Pancakes` است. fieldهای دیگری هم برای توصیف شکل‌های مختلف کد Rust وجود دارند. جزئیات در [مستندات `DeriveInput` در `syn`][syn-docs] آمده است.

کمی جلوتر `impl_hello_macro` را تعریف می‌کنیم تا کد جدید بسازد. قبل از آن دقت کنید که خروجی macro مربوط به `derive` هم `TokenStream` است. compiler آن را به کد کاربر اضافه می‌کند تا هنگام build، قابلیت تازه در برنامه‌اش باشد.

اینجا `unwrap` در صورت خطای `syn::parse` باعث می‌شود `hello_macro_derive`، panic کند. API می‌خواهد functionهای `proc_macro_derive` به‌جای `Result`، مقدار `TokenStream` بدهند. برای سادگی از `unwrap` استفاده کردیم. در کد واقعی، با `panic!` یا `expect` پیام مشخص‌تری برای خطا بدهید.

حالا از `TokenStream`، مقدار `DeriveInput` ساخته‌ایم. در Listing 20-42 کدی را تولید می‌کنیم که `HelloMacro` را روی type علامت‌گذاری‌شده پیاده کند.

<Listing number="20-42" file-name="hello_macro_derive/src/lib.rs" caption="تولید پیاده‌سازی `HelloMacro` از کد Rust تجزیه‌شده">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-42/hello_macro/hello_macro_derive/src/lib.rs:here}}
```

</Listing>

`ast.ident` یک struct از نوع `Ident` می‌دهد که نام type را در خود دارد. طبق Listing 20-41، پس از اجرای `impl_hello_macro` روی Listing 20-37، نام در `ident` برابر `"Pancakes"` می‌شود. پس `name` در Listing 20-42 یک `Ident` دارد که هنگام چاپ همان `"Pancakes"` است.

با `quote!` تعیین می‌کنیم چه کد Rustی برگردد. خروجی مستقیم `quote!` همان type موردنیاز compiler نیست. با `into`، نمایش میانی مصرف و مقدار `TokenStream` لازم تولید می‌شود.

`quote!` امکانات template هم دارد. می‌نویسید `#name` و macro مقدار `name` را جای آن می‌گذارد. شکل‌هایی برای تکرار شبیه macro عادی هم دارد. برای جزئیات [مستندات crate به نام `quote`][quote-docs] را ببینید.

می‌خواهیم برای type علامت‌گذاری‌شده، که نامش را با `#name` می‌گیریم، پیاده‌سازی `HelloMacro` بسازیم. در این پیاده‌سازی فقط `hello_macro` داریم که `Hello, Macro! My name is` و نام type را چاپ می‌کند.

`stringify!` درون Rust است. یک expression مثل `1 + 2` را در compile time به string literal مثل `"1 + 2"` تبدیل می‌کند. `format!` و `println!` برعکس expression را ارزیابی می‌کنند و بعد نتیجه را به متن تبدیل می‌کنند. چون می‌خواهیم input به‌شکل `#name` لفظ‌به‌لفظ چاپ شود، از `stringify!` استفاده می‌کنیم. تولید string literal در compile time از یک تخصیص حافظه هم جلوگیری می‌کند.

حالا `cargo build` باید برای `hello_macro` و `hello_macro_derive` موفق باشد. برای دیدن macro در عمل، در _projects_ با `cargo new pancakes` یک binary project بسازید. در _Cargo.toml_ مربوط به `pancakes`، هر دو crate را dependency کنید. اگر `hello_macro` و `hello_macro_derive` را روی [crates.io](https://crates.io/)<!-- ignore --> منتشر می‌کنید، dependency عادی خواهند بود. وگرنه به این شکل از `path` استفاده کنید.

```toml
{{#include ../listings/ch20-advanced-features/no-listing-21-pancakes/pancakes/Cargo.toml:6:8}}
```

کد Listing 20-37 را در _src/main.rs_ بگذارید و `cargo run` بزنید. باید `Hello, Macro! My name is Pancakes!` را ببینید. `pancakes` خودش `HelloMacro` را پیاده نکرده است. `#[derive(HelloMacro)]` آن کد را اضافه کرده است.

ببینیم شکل‌های دیگر procedural macro چه فرقی با `derive` سفارشی دارند.

### attribute-like macro { #attribute-like-macros }

attribute-like macro شبیه `derive` سفارشی است، ولی اجازه می‌دهد attribute تازه‌ای تعریف کنید. `derive` روی struct و enum کار می‌کند. attribute سفارشی روی itemهای دیگر مثل function هم می‌آید. فرض کنید یک framework وب، attribute به نام `route` دارد که روی functionها قرار می‌گیرد.

```rust,ignore
#[route(GET, "/")]
fn index() {
```

framework این `#[route]` را به‌عنوان procedural macro تعریف می‌کند. signature مربوط به function تعریف‌کننده چنین شکلی دارد.

```rust,ignore
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
```

دو پارامتر از نوع `TokenStream` داریم. اولی محتوای attribute، یعنی `GET, "/"`، را می‌گیرد. دومی item علامت‌گذاری‌شده، یعنی `fn index() {}` و بدنهٔ function را می‌گیرد.

به‌جز این تفاوت، روش شبیه `derive` سفارشی است. crate از نوع `proc-macro` می‌سازید و functionی می‌نویسید که کد لازم را تولید کند.

### function-like macro { #function-like-macros }

function-like macro از بیرون شبیه فراخوانی function است. مثل `macro_rules!`، مثلاً می‌تواند تعداد argument از پیش نامشخصی بگیرد. ولی تعریف `macro_rules!` باید از ساختار شبیه match در [بخش declarative macro][decl]<!-- ignore --> پیروی کند. function-like macro یک `TokenStream` می‌گیرد و مثل دو نوع procedural دیگر با کد Rust آن را پردازش می‌کند. مثلاً macro به نام `sql!` می‌تواند چنین شکلی داشته باشد.

```rust,ignore
let sql = sql!(SELECT * FROM posts WHERE id=1);
```

این macro می‌تواند statement به زبان SQL را parse و درستی syntax را بررسی کند. این کار پیچیده‌تر از پردازشی است که معمولاً با `macro_rules!` می‌کنیم. تعریف `sql!` چنین شکلی دارد.

```rust,ignore
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
```

این signature شبیه `derive` سفارشی است. tokenهای درون پرانتز را می‌گیریم و کد تولیدشده را برمی‌گردانیم.

{{#quiz ../quizzes/ch19-06-macros.toml}}

## جمع‌بندی { #summary }

حالا چند قابلیت Rust را می‌شناسید که شاید هر روز به کارتان نیایند، ولی در موقعیت‌های خاص مفیدند. اگر در پیام خطا یا کد دیگری به یکی از این syntaxها برخوردید، می‌توانید برای یادآوری و پیدا کردن راه‌حل به این فصل برگردید.

در فصل بعد، چیزهایی را که در کتاب یاد گرفتیم در یک پروژهٔ دیگر به کار می‌گیریم.

[ref]: https://doc.rust-lang.org/reference/macros-by-example.html
[tlborm]: https://veykril.github.io/tlborm/
[syn]: https://crates.io/crates/syn
[quote]: https://crates.io/crates/quote
[syn-docs]: https://docs.rs/syn/2.0/syn/struct.DeriveInput.html
[quote-docs]: https://docs.rs/quote
[decl]: #declarative-macros-with-macro_rules-for-general-metaprogramming
