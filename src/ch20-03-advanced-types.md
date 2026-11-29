## typeهای پیشرفته { #advanced-types }

در type system زبان Rust چند قابلیت باقی مانده که فقط به آن‌ها اشاره کرده‌ایم. اول می‌بینیم newtype در چه موقعیت‌هایی مفید است. بعد سراغ type alias می‌رویم که شبیه newtype به نظر می‌رسد، ولی رفتار متفاوتی دارد. در پایان هم type به نام `!` و dynamically sized type را بررسی می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-for-type-safety-and-abstraction"></a>

### ایمنی type و پنهان کردن جزئیات با newtype { #type-safety-and-abstraction-with-the-newtype-pattern }

برای این بخش بهتر است [پیاده‌سازی trait خارجی با الگوی newtype][newtype]<!-- ignore --> را خوانده باشید. به‌کمک newtype می‌شود هنگام compile جلوی اشتباه گرفتن مقدارها را گرفت. مثلاً می‌توانیم واحدشان را بخشی از type کنیم. در Listing 20-16، structهای `Millimeters` و `Meters` هر دو دور مقدار `u32` ساخته شده بودند. اگر پارامتر function از نوع `Millimeters` باشد، اشتباهی با `Meters` یا `u32` ساده نمی‌توان آن را فراخواند و compiler خطا می‌گیرد.

newtype برای جدا کردن جزئیات پیاده‌سازی هم مفید است. type تازه می‌تواند API عمومی متفاوتی از type خصوصی داخلش ارائه کند.

مثلاً می‌توانیم type به نام `People` بسازیم که یک `HashMap<i32, String>` برای نگه‌داری ID و نام افراد دارد. استفاده‌کننده فقط با API عمومی مثل method اضافه کردن نام کار می‌کند و نیاز ندارد بداند درون آن به هر نام یک ID از نوع `i32` داده‌ایم. newtype راهی سبک برای encapsulation، یعنی پنهان کردن جزئیات داخلی، است. در [بخش پنهان کردن جزئیات پیاده‌سازی][encapsulation-that-hides-implementation-details]<!-- ignore --> از فصل ۱۸ بیشتر درباره‌اش می‌خوانید.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-type-synonyms-with-type-aliases"></a>

### دادن نام دیگر به type با type alias { #type-synonyms-and-type-aliases }

با _type alias_ به یک type موجود نام دیگری می‌دهیم. برای این کار از keyword به نام `type` استفاده می‌کنیم. مثلاً برای `i32` می‌توان نام `Kilometers` را تعریف کرد.

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:here}}
```

حالا `Kilometers` یک نام دیگر برای `i32` است. برخلاف `Millimeters` و `Meters` در Listing 20-16، اینجا type تازه‌ای نساخته‌ایم. Rust مقدارهای `Kilometers` را همان `i32` می‌بیند.

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:there}}
```

چون `Kilometers` و `i32` یکی هستند، می‌توانیم آن‌ها را با هم جمع کنیم یا `Kilometers` را به functionی بدهیم که `i32` می‌گیرد. در عوض، همان بررسی type که newtype فراهم می‌کرد را نداریم. اگر این دو نام را اشتباه بگیریم، compiler خطایی نمی‌دهد.

کاربرد اصلی type alias کم کردن تکرار است. برای نمونه، ممکن است type بلندی مثل این داشته باشیم.

```rust,ignore
Box<dyn Fn() + Send + 'static>
```

تکرار این type در signature و type annotation خسته‌کننده و مستعد خطاست. تصور کنید پروژه پر از کدهایی مثل Listing 20-25 باشد.

<Listing number="20-25" caption="تکرار یک type بلند در چند بخش">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-25/src/main.rs:here}}
```

</Listing>

با type alias تکرار کمتر می‌شود. در Listing 20-26 نام کوتاه `Thunk` را برای type بلند تعریف می‌کنیم و هر جا لازم شد از همین نام استفاده می‌کنیم.

<Listing number="20-26" caption="کم کردن تکرار با type alias به نام `Thunk`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-26/src/main.rs:here}}
```

</Listing>

حالا خواندن و نوشتن کد آسان‌تر است. نام خوب به خواننده می‌گوید type برای چه کاری است. _thunk_ به کدی می‌گویند که قرار است بعداً ارزیابی شود، پس برای closure ذخیره‌شده نام مناسبی است.

برای کم کردن تکرار در `Result<T, E>` هم type alias رایج است. در module استاندارد `std::io`، عملیات ورودی و خروجی معمولاً `Result<T, E>` می‌دهند تا بتوانیم خطا را کنترل کنیم. این module، struct به نام `std::io::Error` را برای نمایش خطاهای I/O دارد. جواب بسیاری از functionها، مثل نمونه‌های trait به نام `Write`، یک `Result<T, E>` است که در آن `E` همان `std::io::Error` است.

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-05-write-trait/src/lib.rs}}
```

شکل `Result<..., Error>` بارها تکرار می‌شود، پس `std::io` این type alias را دارد.

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:here}}
```

چون این تعریف در `std::io` است، نام کاملش `std::io::Result<T>` می‌شود. یعنی `Result<T, E>` که در آن `E` را با `std::io::Error` پر کرده‌ایم. حالا signatureهای trait به نام `Write` این شکل را دارند.

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:there}}
```

این alias هم نوشتن کد را ساده‌تر می‌کند و هم در `std::io` یک رابط یکسان می‌دهد. چون فقط یک نام دیگر برای `Result<T, E>` است، همان methodها و syntaxهایی مثل operator به نام `?` همچنان در دسترس‌اند.

### never type برای کدی که برنمی‌گردد { #the-never-type-that-never-returns }

Rust یک type ویژه به نام `!` دارد که در type theory به آن _empty type_ می‌گویند، چون هیچ مقداری ندارد. ما به آن _never type_ می‌گوییم، چون وقتی function هیچ‌وقت برنمی‌گردد، در جای return type قرار می‌گیرد.

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-07-never-type/src/lib.rs:here}}
```

این را این‌طور می‌خوانیم: «`bar` هیچ‌وقت برنمی‌گردد.» به این functionها _diverging function_ می‌گوییم. چون نمی‌توان مقداری از `!` ساخت، `bar` هم نمی‌تواند چیزی برگرداند.

type بدون مقدار چه کاربردی دارد؟ بخشی از بازی حدس عدد در Listing 2-5 را در Listing 20-27 دوباره آورده‌ایم.

<Listing number="20-27" caption="یک `match` با armی که با `continue` تمام می‌شود">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:ch19}}
```

</Listing>

آن موقع جزئیات این قسمت را کنار گذاشتیم. در [بخش control flow با `match`][the-match-control-flow-construct]<!-- ignore --> از فصل ۶ گفتیم armها باید به type سازگاری برسند. مثلاً کد زیر کار نمی‌کند.

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-08-match-arms-different-types/src/main.rs:here}}
```

در اینجا `guess` باید هم integer و هم string باشد، در حالی که فقط یک type می‌تواند داشته باشد. پس `continue` چه typeی دارد؟ در Listing 20-27 چطور یک arm، `u32` می‌دهد و arm دیگر با `continue` تمام می‌شود؟

type مربوط به `continue`، `!` است. موقع تشخیص type مربوط به `guess`، Rust یک arm از نوع `u32` و یک arm از نوع `!` می‌بیند. چون arm دوم هیچ مقداری تولید نمی‌کند، type مربوط به `guess` همان `u32` است.

دقیق‌تر اینکه expression از نوع `!` می‌تواند به هر type دیگری coerce شود. `continue` مقدار نمی‌دهد و اجرا را به آغاز loop می‌برد. پس در حالت `Err` اصلاً به `guess` مقدار نمی‌دهیم.

never type برای macro به نام `panic!` هم به کار می‌آید. `unwrap` را به خاطر بیاورید که روی `Option<T>` یا مقدار را می‌دهد یا panic می‌کند.

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-09-unwrap-definition/src/lib.rs:here}}
```

مثل `match` در Listing 20-27، اینجا `val` از نوع `T` و `panic!` از نوع `!` است. پس نتیجهٔ کل `match` از نوع `T` است. در حالت `None`، `panic!` مقدار تولید نمی‌کند و اجرای عادی متوقف می‌شود. پس لازم نیست `unwrap` در آن مسیر مقداری برگرداند.

یک expression دیگر از نوع `!`، loopی است که پایان ندارد.

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-10-loop-returns-never/src/main.rs:here}}
```

چون این loop هیچ‌وقت تمام نمی‌شود، type آن `!` است. اگر `break` داشتیم، loop می‌توانست همان‌جا تمام شود و این نتیجه برقرار نبود.

### dynamically sized type و trait به نام Sized { #dynamically-sized-types-and-the-sized-trait }

Rust باید پیش از قرار دادن مقدار در حافظه، اندازهٔ آن را بداند. در مقابل، _dynamically sized type_ یا _DST_ اجازه می‌دهد با داده‌ای کار کنیم که اندازه‌اش فقط در runtime معلوم می‌شود. به این دسته _unsized type_ هم می‌گویند.

با `str` نمونه را بررسی کنیم. خود `str` یک DST است، در حالی که `&str` اندازهٔ مشخصی دارد. مثلاً وقتی کاربر متن می‌دهد تا runtime تعداد byteها را نمی‌دانیم. نمی‌توان یک variable یا argument عادی به‌شکل `str` داشت. کد زیر کار نمی‌کند.

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-11-cant-create-str/src/main.rs:here}}
```

Rust باید بداند برای مقدار یک type چقدر حافظه بگیرد. اگر این دو مقدار به‌شکل مستقیم `str` بودند، باید اندازهٔ یکسانی داشتند. اما `s1` به ۱۲ byte و `s2` به ۱۵ byte نیاز دارد. به همین دلیل نمی‌توان DST را مستقیم در یک variable نگه داشت.

برای `s1` و `s2` از string slice یعنی `&str` استفاده می‌کنیم. در [بخش string slice][string-slices]<!-- ignore --> از فصل ۴ گفتیم slice نقطهٔ شروع و طول دارد. `&T` برای یک type با اندازهٔ معلوم فقط نشانی `T` است، ولی string slice دو جزء دارد: نشانی `str` و طولش. پس اندازهٔ خود slice هنگام compile معلوم است و دو برابر `usize` است، هر قدر که متن طول داشته باشد. به‌طور کلی DST پشت یک pointer قرار می‌گیرد و metadata اضافی برای اطلاعاتی مثل طول دارد.

می‌توان `str` را با pointerهای مختلف داشت، مثلاً `Box<str>` یا `Rc<str>`. شکل دیگری از DST را قبلاً در trait object دیدید. هر trait را می‌توان در قالب `dyn Trait` به‌شکل DST در نظر گرفت. در [بخش trait object][using-trait-objects-to-abstract-over-shared-behavior]<!-- ignore --> از فصل ۱۸ گفتیم آن را پشت pointer می‌گذاریم، مثل `&dyn Trait` یا `Box<dyn Trait>`. `Rc<dyn Trait>` هم ممکن است.

trait به نام `Sized` می‌گوید اندازهٔ type در compile time معلوم است. Rust آن را خودکار برای typeهای با اندازهٔ ثابت پیاده می‌کند. همچنین به‌طور ضمنی برای generic function، bound به‌شکل `Sized` می‌گذارد. یعنی تعریف زیر:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-12-generic-fn-definition/src/lib.rs}}
```

در عمل مثل این تعریف است.

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-13-generic-implicit-sized-bound/src/lib.rs}}
```

پس generic function پیش‌فرض فقط type با اندازهٔ معلوم را می‌پذیرد. برای برداشتن این شرط، از syntax زیر استفاده کنید.

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-14-generic-maybe-sized/src/lib.rs}}
```

bound به‌شکل `?Sized` یعنی `T` می‌تواند `Sized` باشد یا نباشد. این syntax پیش‌فرض را عوض می‌کند. `?Trait` با چنین معنایی فقط برای `Sized` کاربرد دارد.

دقت کنید type پارامتر `t` را از `T` به `&T` عوض کردیم. چون شاید type اندازهٔ معلوم نداشته باشد، باید پشت یک pointer باشد. در این نمونه از reference استفاده می‌کنیم.

در بخش بعد سراغ function و closure می‌رویم.

{{#quiz ../quizzes/ch19-04-advanced-types.toml}}

[encapsulation-that-hides-implementation-details]: ch18-01-what-is-oo.html#encapsulation-that-hides-implementation-details
[string-slices]: ch04-04-slices.html#string-slices
[the-match-control-flow-construct]: ch06-02-match.html#the-match-control-flow-construct
[using-trait-objects-to-abstract-over-shared-behavior]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
