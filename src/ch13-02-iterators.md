## پردازش یک دنباله با iterator { #processing-a-series-of-items-with-iterators }

با الگوی iterator می‌توانید کاری را به‌ترتیب روی عنصرهای یک دنباله انجام دهید. iterator مشخص می‌کند چطور به هر عنصر برسد و چه موقع دنباله تمام شده است. لازم نیست خودتان دوباره این منطق را بنویسید.

iterator در Rust از نوع _lazy_ است. یعنی تا وقتی methodی را اجرا نکنید که از آن عنصر بگیرد، کاری انجام نمی‌شود. برای نمونه، Listing 13-10 با فراخوانی `iter` روی `Vec<T>` یک iterator برای عنصرهای vector به نام `v1` می‌سازد. این خط به‌تنهایی نتیجه‌ای ندارد.

<Listing number="13-10" file-name="src/main.rs" caption="ساختن یک iterator">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-10/src/main.rs:here}}
```

</Listing>

iterator را در `v1_iter` می‌گذاریم. بعد از ساخت آن، می‌توانیم به روش‌های مختلف به کارش ببریم. در Listing 3-5 با loop به شکل `for` روی آرایه حرکت کردیم تا کدی را برای هر عنصر اجرا کنیم. پشت صحنه، همان loop یک iterator ساخت و از آن element گرفت. تا اینجا وارد جزئیاتش نشده بودیم.

در Listing 13-11، ساختن iterator را از استفادهٔ آن در loop جدا می‌کنیم. با دادن `v1_iter` به `for`، در هر دور یک عنصر از iterator می‌گیریم و مقدار آن را چاپ می‌کنیم.

<Listing number="13-11" file-name="src/main.rs" caption="استفاده از iterator در یک loop به شکل `for`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-11/src/main.rs:here}}
```

</Listing>

در زبانی که standard library آن iterator ندارد، احتمالاً variableی را از index صفر شروع می‌کنید، مقدار را از همان جای vector می‌خوانید و index را در هر دور یکی زیاد می‌کنید تا به تعداد کل عنصرها برسید.

iterator این منطق را انجام می‌دهد و کد تکراری و مستعد خطا را کم می‌کند. با همان منطق می‌توانید با دنباله‌های مختلف کار کنید، حتی اگر مثل vector نتوانید با index به عنصرهایشان برسید. ببینیم چطور.

### Trait به نام `Iterator` و method به نام `next` { #the-iterator-trait-and-the-next-method }

همهٔ iteratorها trait به نام `Iterator` را که در standard library تعریف شده پیاده‌سازی می‌کنند. تعریفش به این شکل است.

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;

    // methods with default implementations elided
}
```

در این تعریف syntax تازه‌ای می‌بینید: `type Item` و `Self::Item`. این‌ها با هم یک associated type برای trait تعریف می‌کنند. در فصل ۲۰ مفصل‌تر درباره‌اش می‌خوانید. فعلاً کافی است بدانید که برای پیاده‌سازی `Iterator` باید یک type به نام `Item` هم تعریف کنید و `next` در type مقدار برگشتی از آن استفاده می‌کند. `Item` همان type هر عنصر برگشتی از iterator است.

`Iterator` تنها یک method لازم دارد: `next`. هر بار یک عنصر را در `Some` می‌گذارد و برمی‌گرداند. بعد از پایان پیمایش، `None` می‌دهد.

می‌شود `next` را مستقیم صدا زد. Listing 13-12 نشان می‌دهد اگر آن را چند بار روی iterator ساخته‌شده از vector صدا بزنیم، چه مقدارهایی برمی‌گردند.

<Listing number="13-12" file-name="src/lib.rs" caption="فراخوانی `next` روی یک iterator">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-12/src/lib.rs:here}}
```

</Listing>

اینجا `v1_iter` باید mutable باشد، چون `next` وضعیت داخلی iterator را عوض می‌کند تا جای فعلی در دنباله را بداند. به بیان دیگر، کد iterator را _consume_ می‌کند، یعنی هر فراخوانی `next` یک عنصر از آن مصرف می‌کند. در loop به شکل `for` لازم نبود `v1_iter` را mutable کنیم، چون loop خودش ownership آن را می‌گرفت و پشت صحنه آن را mutable می‌کرد.

مقدارهای `next` در این مثال immutable reference به مقدارهای داخل vector هستند. `iter` روی همین referenceها پیمایش می‌کند. اگر می‌خواهید iterator مالک `v1` شود و خود مقدارها را بدهد، به‌جای `iter` از `into_iter` استفاده کنید. برای mutable reference هم `iter_mut` را صدا بزنید.

### Methodهایی که iterator را مصرف می‌کنند { #methods-that-consume-the-iterator }

standard library برای trait به نام `Iterator` چند method با پیاده‌سازی پیش‌فرض دارد. آن‌ها را در مستندات API این trait پیدا می‌کنید. بعضی از این methodها در بدنه‌شان `next` را صدا می‌زنند. برای همین در پیاده‌سازی `Iterator` باید `next` را داشته باشیم.

به methodهایی که `next` را صدا می‌زنند _consuming adapter_ می‌گوییم، چون iterator را مصرف می‌کنند. یکی از نمونه‌ها `sum` است. ownership iterator را می‌گیرد و با فراخوانی چندبارهٔ `next` همهٔ عنصرها را می‌خواند. در هر دور، مقدار عنصر را به مجموع فعلی اضافه می‌کند و در پایان مجموع را می‌دهد. Listing 13-13 کار `sum` را با یک test نشان می‌دهد.

<Listing number="13-13" file-name="src/lib.rs" caption="گرفتن مجموع همهٔ عنصرهای iterator با `sum`">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-13/src/lib.rs:here}}
```

</Listing>

بعد از فراخوانی `sum` دیگر نمی‌توانیم از `v1_iter` استفاده کنیم، چون `sum` مالک iterator می‌شود.

### Methodهایی که iterator تازه می‌سازند { #methods-that-produce-other-iterators }

_iterator adapter_ به methodی از `Iterator` می‌گوییم که دنباله را تا آخر مصرف نمی‌کند. در عوض، با عوض کردن یکی از ویژگی‌های iterator قبلی، iterator دیگری می‌سازد.

در Listing 13-14، adapter به نام `map` را صدا می‌زنیم. یک closure می‌گیرد و هنگام پیمایش آن را روی هر عنصر اجرا می‌کند. نتیجهٔ `map` یک iterator تازه است که عنصرهای تغییرکرده را تولید می‌کند. closure در این مثال به هر عنصر vector یک واحد اضافه می‌کند.

<Listing number="13-14" file-name="src/main.rs" caption="ساختن یک iterator تازه با adapter به نام `map`">

```rust,not_desired_behavior
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-14/src/main.rs:here}}
```

</Listing>

با این حال، این کد هشدار می‌دهد.

```console
{{#include ../listings/ch13-functional-features/listing-13-14/output.txt}}
```

کد Listing 13-14 کاری انجام نمی‌دهد، چون closure اصلاً اجرا نمی‌شود. هشدار دلیل را هم می‌گوید. adapter از نوع lazy است و باید جایی iterator را مصرف کنیم.

برای رفع هشدار و مصرف iterator از `collect` استفاده می‌کنیم. قبلاً آن را با `env::args` در Listing 12-1 دیدید. `collect` مقدارهای iterator را می‌گیرد و در یک type از نوع collection جمع می‌کند.

در Listing 13-15، نتیجهٔ پیمایش iterator برگشتی از `map` را در یک vector می‌ریزیم. vector تازه به ازای هر عنصر vector اصلی مقداری دارد که یک واحد بیشتر است.

<Listing number="13-15" file-name="src/main.rs" caption="ساختن iterator با `map` و جمع کردن نتیجه در یک vector با `collect`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-15/src/main.rs:here}}
```

</Listing>

چون `map` یک closure می‌گیرد، می‌توانیم برای هر عنصر هر عملیات دلخواهی تعریف کنیم. این مثال نشان می‌دهد چطور رفتار مشخصی را با closure عوض می‌کنیم و منطق پیمایش را از trait به نام `Iterator` دوباره به کار می‌بریم.

می‌توانید چند adapter را پشت‌سرهم صدا بزنید تا عملیات پیچیده را خوانا بنویسید. چون iterator از نوع lazy است، برای گرفتن نتیجهٔ adapterها باید در آخر یک consuming adapter صدا بزنید.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-closures-that-capture-their-environment"></a>

### Closureهایی که از محیط مقدار می‌گیرند { #closures-that-capture-their-environment }

خیلی از adapterها یک closure به‌عنوان argument می‌گیرند. اغلب، closureی که می‌فرستیم از محیط تعریفش هم مقداری می‌گیرد.

برای این مثال از `filter` استفاده می‌کنیم. closure یک عنصر از iterator می‌گیرد و `bool` برمی‌گرداند. عنصرهایی که برایشان `true` برمی‌گردد در iterator خروجی `filter` می‌مانند. عنصرهایی که برایشان `false` برمی‌گردد حذف می‌شوند.

در Listing 13-16، `filter` را با closureی صدا می‌زنیم که variable به نام `shoe_size` را از محیط می‌گیرد. روی مجموعه‌ای از structهای `Shoe` می‌چرخیم و فقط کفش‌های اندازهٔ موردنظر را برمی‌گردانیم.

<Listing number="13-16" file-name="src/lib.rs" caption="استفاده از `filter` با closureی که `shoe_size` را می‌گیرد">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-16/src/lib.rs}}
```

</Listing>

function به نام `shoes_in_size` یک vector از کفش‌ها و اندازهٔ کفش را به‌عنوان parameter می‌گیرد و مالک vector می‌شود. خروجی یک vector است که فقط کفش‌های همان اندازه را دارد.

در بدنهٔ `shoes_in_size`، `into_iter` یک iterator می‌سازد که مالک vector می‌شود. بعد `filter` iterator تازه‌ای می‌سازد که فقط عنصرهایی را دارد که closure برایشان `true` داده است.

closure مقدار `shoe_size` را از محیط می‌گیرد و با اندازهٔ هر کفش مقایسه می‌کند. فقط کفش‌های اندازهٔ موردنظر باقی می‌مانند. در پایان `collect` مقدارهای iterator را در vector خروجی می‌ریزد.

test نشان می‌دهد که `shoes_in_size` فقط کفش‌هایی را برمی‌گرداند که اندازه‌شان با مقدار درخواستی یکی است.

{{#quiz ../quizzes/ch13-02-iterators.toml}}
