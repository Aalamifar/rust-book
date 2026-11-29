## بهتر کردن پروژهٔ I/O { #improving-our-io-project }

حالا که iterator را می‌شناسیم، می‌توانیم قسمت‌هایی از کد پروژهٔ I/O فصل ۱۲ را کوتاه‌تر و روشن‌تر کنیم. ببینیم iterator چطور در پیاده‌سازی `Config::build` و `search` کمک می‌کند.

### برداشتن یک `clone` با iterator { #removing-a-clone-using-an-iterator }

در Listing 12-6 کدی نوشتیم که یک slice از مقدارهای `String` می‌گرفت و با خواندن و clone کردن آن مقدارها، یک نمونه از struct به نام `Config` می‌ساخت. این‌طوری `Config` مالک مقدارهای خودش می‌شد. Listing 13-17 همان پیاده‌سازی `Config::build` در Listing 12-23 را نشان می‌دهد.

<Listing number="13-17" file-name="src/main.rs" caption="تعریف `Config::build` از Listing 12-23">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-23-reproduced/src/main.rs:ch13}}
```

</Listing>

آن موقع گفتیم فعلاً نگران سربار فراخوانی‌های `clone` نباشید، چون بعداً حذفشان می‌کنیم. وقتش رسیده است.

به `clone` نیاز داشتیم، چون در parameter به نام `args` یک slice با عنصرهای `String` داریم، ولی `build` مالک `args` نیست. برای اینکه `Config` خروجی مالک مقدارهای خودش باشد، مقدارهای fieldهای `query` و `file_path` را clone کردیم.

حالا می‌توانیم `build` را طوری تغییر دهیم که به‌جای قرض گرفتن slice، ownership یک iterator را بگیرد. به‌جای بررسی طول slice و خواندن جاهای مشخص با index، از خود iterator مقدارها را می‌گیریم. این‌طوری روشن‌تر است که `Config::build` چه می‌کند.

وقتی `Config::build` مالک iterator است و دیگر با index مقدار را قرض نمی‌گیرد، می‌توانیم خود مقدارهای `String` را از iterator به `Config` منتقل کنیم. دیگر به `clone` و گرفتن حافظهٔ تازه نیاز نیست.

#### استفادهٔ مستقیم از iterator برگشتی { #using-the-returned-iterator-directly }

فایل _src/main.rs_ را در پروژهٔ I/O باز کنید. باید شبیه این باشد.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-24-reproduced/src/main.rs:ch13}}
```

ابتدای `main` را که در Listing 12-24 داشتیم با کد Listing 13-18 عوض می‌کنیم. این بار از iterator استفاده می‌کنیم. تا `Config::build` را تغییر ندهیم کد compile نمی‌شود.

<Listing number="13-18" file-name="src/main.rs" caption="فرستادن مقدار برگشتی `env::args` به `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-18/src/main.rs:here}}
```

</Listing>

`env::args` خودش iterator برمی‌گرداند. این بار به‌جای جمع کردن مقدارهای آن در یک vector و فرستادن یک slice به `Config::build`، ownership همان iterator را مستقیم به `Config::build` می‌دهیم.

حالا signature مربوط به `Config::build` را مثل Listing 13-19 عوض می‌کنیم. تا بدنه را به‌روز نکنیم این تعریف هم compile نمی‌شود.

<Listing number="13-19" file-name="src/main.rs" caption="تغییر signature مربوط به `Config::build` برای گرفتن iterator">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-19/src/main.rs:here}}
```

</Listing>

در مستندات standard library می‌بینید که `env::args` یک iterator از نوع `std::env::Args` می‌دهد. این type، trait به نام `Iterator` را پیاده‌سازی می‌کند و مقدارهای `String` برمی‌گرداند.

در signature جدید `Config::build`، parameter به نام `args` به‌جای `&[String]` یک generic type با trait bound به شکل `impl Iterator<Item = String>` دارد. در بخش [«استفاده از trait در parameter»][impl-trait]<!-- ignore --> از فصل ۱۰، syntax به شکل `impl Trait` را دیدید. اینجا یعنی `args` می‌تواند هر typeی باشد که `Iterator` را پیاده‌سازی کند و عنصرهای `String` بدهد.

چون ownership `args` را می‌گیریم و موقع پیمایش مقدار آن تغییر می‌کند، در تعریف parameter به نام `args` از `mut` استفاده می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-iterator-trait-methods-instead-of-indexing"></a>

#### استفاده از methodهای trait به نام `Iterator` { #using-iterator-trait-methods }

حالا بدنهٔ `Config::build` را درست می‌کنیم. چون `args`، `Iterator` را پیاده‌سازی می‌کند، می‌توانیم `next` را روی آن صدا بزنیم. Listing 13-20 کد Listing 12-23 را به این شکل تغییر می‌دهد.

<Listing number="13-20" file-name="src/main.rs" caption="تغییر بدنهٔ `Config::build` برای استفاده از methodهای iterator">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-20/src/main.rs:here}}
```

</Listing>

اولین مقدار iterator برگشتی `env::args` نام برنامه است. به آن نیاز نداریم، پس یک بار `next` را صدا می‌زنیم و خروجی را کنار می‌گذاریم. بار دوم مقدار `query` در `Config` را می‌گیریم. اگر نتیجه `Some` باشد با `match` مقدار را بیرون می‌آوریم. اگر `None` باشد، یعنی argument کافی نداریم و با `Err` زودتر برمی‌گردیم. برای `file_path` همین کار را تکرار می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="making-code-clearer-with-iterator-adapters"></a>

### روشن‌تر کردن کد با iterator adapter { #clarifying-code-with-iterator-adapters }

در function به نام `search` از پروژهٔ I/O هم iterator به کار می‌آید. Listing 13-21 همان کد Listing 12-19 است.

<Listing number="13-21" file-name="src/lib.rs" caption="پیاده‌سازی `search` در Listing 12-19">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:ch13}}
```

</Listing>

می‌شود این کد را با methodهای adapter کوتاه‌تر نوشت. در این روش دیگر به vector میانی و mutable به نام `results` نیاز نداریم. در سبک functional ترجیح می‌دهیم mutable state را کمتر کنیم تا خواندن کد ساده‌تر باشد. اگر بعدها بخواهیم جست‌وجوها را موازی کنیم، این تغییر می‌تواند کمک کند، چون دسترسی هم‌زمان به `results` را مدیریت نمی‌کنیم. تغییر را در Listing 13-22 می‌بینید.

<Listing number="13-22" file-name="src/lib.rs" caption="پیاده‌سازی `search` با methodهای iterator adapter">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-22/src/lib.rs:here}}
```

</Listing>

هدف `search` برگرداندن همهٔ خط‌هایی از `contents` است که `query` در آن‌ها پیدا می‌شود. مثل Listing 13-16، با `filter` فقط خط‌هایی را نگه می‌داریم که `line.contains(query)` برایشان `true` بدهد. بعد با `collect` آن خط‌ها را در سطرهای یک vector جمع می‌کنیم. همین تغییر را می‌توانید در `search_case_insensitive` هم امتحان کنید.

برای بهبود بیشتر، می‌توانید `collect` را از `search` بردارید و return type را `impl Iterator<Item = &'a str>` کنید تا function خودش تبدیل به یک iterator adapter شود. به‌روز کردن testها یادتان نرود. قبل و بعد از این تغییر، یک فایل بزرگ را با `minigrep` جست‌وجو کنید. قبل از تغییر، برنامه تا همهٔ نتیجه‌ها را جمع نکند چیزی چاپ نمی‌کند. بعد از تغییر، همان لحظه که خط مطابق پیدا می‌شود چاپ می‌کند، چون loop به شکل `for` در `run` مستقیماً از lazy بودن iterator بهره می‌گیرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="choosing-between-loops-or-iterators"></a>

### انتخاب بین loop و iterator { #choosing-between-loops-and-iterators }

حالا برای کد خودمان کدام سبک را انتخاب کنیم، Listing 13-21 یا نسخهٔ iterator در Listing 13-22؟ فرض را بر این می‌گذاریم که مثل قبل همهٔ نتیجه‌ها را یک‌جا جمع می‌کنیم و iterator را مستقیم برنمی‌گردانیم. بیشتر برنامه‌نویس‌های Rust سبک iterator را ترجیح می‌دهند. شاید ابتدا سخت‌تر باشد، ولی وقتی adapterها را بشناسید، کد خواناتر می‌شود. به‌جای جزئیات loop و ساختن vector جدید، هدف اصلی را می‌بینید. منطق معمول پشت صحنه است و چیزی که برای این بخش خاص اهمیت دارد، مثل شرطی که خط باید برآورده کند، برجسته می‌شود.

آیا هر دو پیاده‌سازی از نظر عملکرد هم برابرند؟ در نگاه اول شاید loop سطح پایین سریع‌تر به نظر برسد. بیایید عملکردشان را بررسی کنیم.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
