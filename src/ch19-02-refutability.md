## refutability: آیا ممکن است pattern جور نباشد؟ { #refutability-whether-a-pattern-might-fail-to-match }

pattern دو نوع دارد. _Irrefutable_ یعنی هر مقدار ممکنی را بپذیرد. مثلاً در `let x = 5;`، بخش `x` با هر مقداری جور می‌شود. _Refutable_ یعنی دست‌کم یک مقدار ممکن هست که با pattern جور درنمی‌آید. چند نمونه ببینیم.

<!-- BEGIN INTERVENTION: 3c29eb2d-cbe9-4a2c-99b8-aa5c6467c8b4 -->
* در expression به‌شکل `if let Some(x) = a_value`، بخش `Some(x)` از نوع refutable است. اگر مقدار `a_value` به‌جای `Some`، برابر `None` باشد، این pattern جور نمی‌شود.
* در expression به‌شکل `if let &[x, ..] = a_slice` هم `&[x, ..]` از نوع refutable است. اگر `a_slice` خالی باشد، با این pattern جور درنمی‌آید.
<!-- END INTERVENTION: 3c29eb2d-cbe9-4a2c-99b8-aa5c6467c8b4 -->

parameter های function، statement های `let` و loop های `for` فقط pattern از نوع irrefutable می‌پذیرند، چون برای حالتِ جور نبودن مقدار، مسیری در کد ندارند. `if let`، `while let` و `let...else` هر دو نوع را می‌پذیرند، ولی برای irrefutable هشدار می‌گیرید. این ساختارهای شرطی برای جایی به کار می‌روند که ممکن است pattern جور نباشد و بخواهید برای دو حالت رفتار متفاوتی داشته باشید.

در حالت عادی لازم نیست مدام به تمایز این دو فکر کنید. کافی است مفهوم refutability را بشناسید تا اگر در پیام خطا به آن برخوردید، بدانید چه اتفاقی افتاده است. بسته به رفتاری که از کد می‌خواهید، یا pattern را عوض می‌کنید یا ساختاری را که pattern در آن به کار رفته است.

ببینیم اگر در جای irrefutable یک pattern از نوع refutable بنویسیم چه می‌شود و حالت برعکس چه شکلی است. در Listing 19-8، از `let` با pattern به‌شکل `Some(x)` استفاده می‌کنیم. چون این pattern از نوع refutable است، کد compile نمی‌شود.

<Listing number="19-8" caption="تلاش برای استفاده از یک pattern از نوع refutable در `let`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-08/src/main.rs:here}}
```

</Listing>

اگر `some_option_value` برابر `None` باشد، با `Some(x)` جور نمی‌شود. همین نشان می‌دهد pattern از نوع refutable است. ولی `let` فقط irrefutable می‌پذیرد، چون کد نمی‌داند با مقدار `None` در این حالت چه کند. موقع compile، Rust دربارهٔ استفاده از این pattern خطا می‌دهد.

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-08/output.txt}}
```

چون `Some(x)` همهٔ مقدارهای معتبر را پوشش نمی‌دهد و اصولاً نمی‌تواند پوشش دهد، Rust خطای compiler می‌دهد.

اگر pattern از نوع refutable است و ساختار به irrefutable نیاز دارد، می‌توان ساختار را عوض کرد. اینجا به‌جای `let` از `let...else` استفاده می‌کنیم. اگر pattern جور نبود، کد داخل آکولادها آن حالت را مدیریت می‌کند. در Listing 19-9 می‌بینید چطور کد Listing 19-8 را درست کنیم.

<Listing number="19-9" caption="استفاده از `let...else` و یک block برای کار با pattern از نوع refutable">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-09/src/main.rs:here}}
```

</Listing>

حالا کد برای حالت جور نبودن pattern هم مسیر مشخصی دارد. این کد معتبر است. اگر به `let...else` یک pattern همیشه‌موفق مثل `x` بدهیم، مثل Listing 19-10، compiler هشدار می‌دهد.

<Listing number="19-10" caption="تلاش برای استفاده از pattern از نوع irrefutable با `let...else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-10/src/main.rs:here}}
```

</Listing>

Rust هشدار می‌دهد که با این pattern نیازی به `let...else` نیست.

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-10/output.txt}}
```

در `match` معمولاً pattern شاخه‌های اول از نوع refutable است. شاخهٔ آخر می‌تواند یک pattern از نوع irrefutable داشته باشد تا حالت‌های باقی‌مانده را بگیرد. Rust یک `match` تک‌شاخه با pattern از نوع irrefutable را هم می‌پذیرد، ولی در این حالت یک statement سادهٔ `let` معمولاً خواناتر است.

حالا که می‌دانید کجا از pattern استفاده کنید و refutable و irrefutable چه فرقی دارند، سراغ شکل‌های مختلف نوشتن pattern می‌رویم.

{{#quiz ../quizzes/ch18-02-refutability.toml}}
