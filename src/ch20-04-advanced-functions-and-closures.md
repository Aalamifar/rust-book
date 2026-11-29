## function و closure پیشرفته { #advanced-functions-and-closures }

در این بخش چند قابلیت دیگر مثل function pointer و برگرداندن closure را بررسی می‌کنیم.

### function pointer { #function-pointers }

دیدیم چطور یک closure را به function بدهیم. function معمولی هم می‌تواند argument باشد. این راه وقتی به کار می‌آید که می‌خواهید از همان function تعریف‌شده استفاده کنید. type به‌شکل `fn` با f کوچک، _function pointer_ است. آن را با closure trait به نام `Fn` اشتباه نگیرید. Rust می‌تواند function را به `fn` تبدیل کند تا آن را به function دیگری بدهید.

syntax پارامتر function pointer شبیه closure است. در Listing 20-28، `add_one` یک واحد به پارامترش اضافه می‌کند. `do_twice` دو پارامتر دارد: pointer به functionی که `i32` می‌گیرد و `i32` می‌دهد، و یک مقدار `i32`. این function، `f` را دو بار با `arg` فراخوانی و نتیجه‌ها را با هم جمع می‌کند. `main` هم `do_twice` را با `add_one` و `5` فراخوانی می‌کند.

<Listing number="20-28" file-name="src/main.rs" caption="پذیرفتن function pointer به‌عنوان argument با type به‌شکل `fn`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-28/src/main.rs}}
```

</Listing>

خروجی `The answer is: 12` است. در `do_twice`، پارامتر `f` از نوع `fn` است که یک `i32` می‌گیرد و `i32` می‌دهد. پس در بدنه می‌شود `f` را فراخواند. در `main` هم می‌توان نام `add_one` را به‌عنوان argument اول به `do_twice` داد.

`fn` خودش یک type است. پس آن را مستقیم به‌عنوان type پارامتر می‌نویسیم. برای closure معمولاً یک generic type parameter با trait bound از خانوادهٔ `Fn` می‌گذاریم.

function pointer هر سه closure trait، یعنی `Fn`، `FnMut` و `FnOnce` را پیاده می‌کند. پس هر جا function منتظر closure است می‌توانید function pointer بدهید. معمولاً بهتر است از generic و یکی از این traitها استفاده کنید تا هم function و هم closure پذیرفته شوند.

وقتی با کد بیرونی‌ای کار می‌کنید که closure ندارد، ممکن است فقط `fn` مناسب باشد. مثلاً در C می‌توانید function را به‌عنوان argument بدهید، اما خود C closure ندارد.

به عنوان نمونه‌ای که هر دو شکل ممکن‌اند، method به نام `map` از trait استاندارد `Iterator` را ببینید. برای تبدیل vector عدد به vector متن، مثل Listing 20-29 می‌توانیم به `map` یک closure بدهیم.

<Listing number="20-29" caption="تبدیل عددها به string با closure و `map`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-29/src/main.rs:here}}
```

</Listing>

به‌جای closure، می‌شود نام یک function را مستقیماً به `map` داد. Listing 20-30 همین روش را دارد.

<Listing number="20-30" caption="تبدیل عددها به string با `String::to_string` و `map`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-30/src/main.rs:here}}
```

</Listing>

چون چند function به نام `to_string` در دسترس‌اند، باید از fully qualified syntax استفاده کنیم که در [بخش traitهای پیشرفته][advanced-traits]<!-- ignore --> توضیح دادیم.

اینجا `to_string` از trait به نام `ToString` می‌آید. standard library برای هر type که `Display` دارد، `ToString` را پیاده کرده است.

در [بخش مقدارهای enum][enum-values]<!-- ignore --> از فصل ۶ دیدیم که نام هر variant می‌تواند نقش initializer function داشته باشد. این functionها می‌توانند به‌عنوان function pointer، closure traitها را پیاده کنند. پس می‌توان آن‌ها را مانند Listing 20-31 به methodهایی داد که closure می‌پذیرند.

<Listing number="20-31" caption="ساخت مقدار `Status` از عدد با initializer مربوط به enum و `map`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-31/src/main.rs:here}}
```

</Listing>

به‌ازای هر `u32` در range، initializer به نام `Status::Value` یک مقدار می‌سازد. انتخاب بین این شکل و closure سلیقه‌ای است. نتیجهٔ compile یکسان است، پس شکلی را بنویسید که برای شما خواناتر است.

### برگرداندن closure { #returning-closures }

closureها را با trait بیان می‌کنیم، پس نمی‌توان خود trait را مستقیم به‌عنوان مقدار بازگرداند. برای بسیاری از traitها می‌توان type مشخصی را که trait را پیاده می‌کند نوشت. برای closure معمولاً نامی برای type مشخص نداریم که در signature بنویسیم. مثلاً closureی که مقداری از scope خود capture کرده، نمی‌تواند return type به‌شکل function pointer یعنی `fn` داشته باشد.

در عوض معمولاً از `impl Trait` استفاده می‌کنیم که در فصل ۱۰ دیدیم. بسته به نوع استفاده، می‌شود از `Fn`، `FnOnce` یا `FnMut` کمک گرفت. Listing 20-32 compile می‌شود.

<Listing number="20-32" caption="برگرداندن closure از function با syntax به‌شکل `impl Trait`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-32/src/lib.rs}}
```

</Listing>

در [بخش type annotation برای closure][closure-types]<!-- ignore --> از فصل ۱۳ گفتیم هر closure type جداگانه‌ای دارد. اگر چند function با signature یکسان ولی پیاده‌سازی متفاوت داریم، می‌توان با یک trait object آن‌ها را به‌شکل مشترک نگه داشت. ببینیم کد Listing 20-33 چه می‌کند.

<Listing file-name="src/main.rs" number="20-33" caption="ساخت `Vec<T>` از closureهای برگشتی با `impl Fn`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-33/src/main.rs}}
```

</Listing>

هر دو function یعنی `returns_closure` و `returns_initialized_closure`، مقدار `impl Fn(i32) -> i32` می‌دهند. closureها با هم فرق دارند، هرچند trait یکسانی دارند. اگر آن‌ها را به این شکل کنار هم بگذاریم، Rust خطای زیر را می‌دهد.

```text
{{#include ../listings/ch20-advanced-features/listing-20-33/output.txt}}
```

هر بار `impl Trait` را در return type به کار می‌بریم، Rust یک _opaque type_ جدا می‌سازد. جزئیات type مشخص را از بیرون نمی‌بینیم و نامی هم نداریم که خودمان همان type را بنویسیم. پس دو closure با trait مشترک `Fn(i32) -> i32` همچنان دو opaque type متفاوت دارند. این شبیه typeهای متفاوت برای async blockهای مجزاست که در [بخش `Pin` و `Unpin`][future-types]<!-- ignore --> از فصل ۱۷ دیدیم. راهی که قبلاً هم به کار بردیم trait object است. Listing 20-34 شکل آن را دارد.

<Listing number="20-34" caption="ساخت `Vec<T>` از closureهایی که با `Box<dyn Fn>` type مشترک دارند">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-34/src/main.rs:here}}
```

</Listing>

این کد compile می‌شود. برای جزئیات بیشتر، [بخش استفاده از trait object برای رفتار مشترک][trait-objects]<!-- ignore --> در فصل ۱۸ را ببینید.

حالا نوبت macroهاست.

{{#quiz ../quizzes/ch19-05-advanced-functions-and-closures.toml}}

[advanced-traits]: ch20-02-advanced-traits.html#advanced-traits
[enum-values]: ch06-01-defining-an-enum.html#enum-values
[closure-types]: ch13-01-closures.html#closure-type-inference-and-annotation
[future-types]: ch17-03-more-futures.html
[trait-objects]: ch18-02-trait-objects.html
