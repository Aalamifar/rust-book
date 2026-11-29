## نگه داشتن فهرستی از مقدارها در vector { #storing-lists-of-values-with-vectors }

اولین collection که بررسی می‌کنیم `Vec<T>` است. به آن vector هم می‌گوییم. با vector چند مقدار را در یک data structure نگه می‌دارید که همه را در حافظه کنار هم می‌گذارد. همهٔ مقدارهای یک vector باید از یک type باشند. وقتی فهرستی از itemها دارید، مثل خط‌های یک فایل متنی یا قیمت‌های یک سبد خرید، vector به کار می‌آید.

### ساختن vector جدید { #creating-a-new-vector }

برای ساختن vector خالی، مثل Listing 8-1، `Vec::new` را فراخوانی می‌کنیم.

<Listing number="8-1" caption="ساختن vector خالی برای نگه داشتن مقدارهای `i32`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-01/src/main.rs:here}}
```

</Listing>

دقت کنید که اینجا type annotation نوشته‌ایم. چون هنوز چیزی در vector نریخته‌ایم، Rust نمی‌داند چه نوع مقداری قرار است در آن بگذاریم. vector با generics پیاده می‌شود. در فصل ۱۰ می‌بینیم چطور از generics برای typeهای خودتان استفاده کنید. فعلاً همین‌قدر بدانید که `Vec<T>` در standard library می‌تواند مقدارهای هر typeی را نگه دارد. برای اینکه بگوییم vector موردنظرمان چه typeی نگه دارد، type را بین angle bracketها می‌نویسیم. در Listing 8-1 مشخص کردیم که `Vec<T>` در `v`، elementهایی از نوع `i32` خواهد داشت.

بیشتر وقت‌ها `Vec<T>` را با چند مقدار اولیه می‌سازید. Rust هم از روی همان مقدارها type را تشخیص می‌دهد و لازم نیست خودتان type annotation بنویسید. macro به نام `vec!` برای این کار آماده است. مقدارها را به آن می‌دهید و vector جدید را می‌سازد. Listing 8-2 یک `Vec<i32>` با مقدارهای `1`، `2` و `3` می‌سازد. همان‌طور که در بخش [«Data typeها»][data-types]<!-- ignore --> از فصل ۳ گفتیم، type پیش‌فرض عدد صحیح `i32` است.

<Listing number="8-2" caption="ساختن vector جدید با چند مقدار اولیه">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-02/src/main.rs:here}}
```

</Listing>

چون مقدارهای اولیه از نوع `i32` هستند، Rust تشخیص می‌دهد type مربوط به `v` همان `Vec<i32>` است و type annotation لازم نیست. حالا ببینیم چطور vector را تغییر بدهیم.

### به‌روزرسانی vector { #updating-a-vector }

برای اضافه کردن element به vector از method به نام `push` استفاده می‌کنیم، مثل Listing 8-3.

<Listing number="8-3" caption="اضافه کردن مقدار به vector با `push`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-03/src/main.rs:here}}
```

</Listing>

همان‌طور که در فصل ۳ گفتیم، برای اینکه بتوانیم مقدار یک variable را عوض کنیم، آن را با `mut`، mutable می‌کنیم. چون عددهای داخل vector همه `i32` هستند، Rust خودش type را تشخیص می‌دهد و لازم نیست `Vec<i32>` را بنویسیم.

### خواندن elementهای vector { #reading-elements-of-vectors }

دو راه برای گرفتن reference به مقداری در vector داریم: indexing و method به نام `get`. در نمونه‌های بعدی type مقدارهایی را که برمی‌گردند مشخص کرده‌ایم تا تفاوت دو روش دیده شود.

Listing 8-4 هر دو روش دسترسی به مقدار داخل vector را نشان می‌دهد، یکی با syntax مربوط به indexing و دیگری با `get`.

<Listing number="8-4" caption="دسترسی به item در vector با indexing و `get`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-04/src/main.rs:here}}
```

</Listing>

اینجا چند نکته هست. از index برابر `2` برای گرفتن element سوم استفاده می‌کنیم، چون شمارهٔ elementهای vector از صفر شروع می‌شود. با `&` و `[]` یک reference به element موردنظر می‌گیریم. اگر index را به `get` بدهیم، یک `Option<&T>` می‌گیریم که می‌توانیم آن را با `match` بررسی کنیم.

Rust این دو روش را در اختیارمان می‌گذارد تا خودمان انتخاب کنیم اگر index خارج از محدوده بود چه اتفاقی بیفتد. در Listing 8-5، هر دو روش را برای دسترسی به index برابر ۱۰۰ در vectorی با پنج element امتحان می‌کنیم.

<Listing number="8-5" caption="تلاش برای دسترسی به element با index برابر ۱۰۰ در یک vector پنج‌عضوی">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-05/src/main.rs:here}}
```

</Listing>

وقتی کد اجرا می‌شود، راه اول با `[]` باعث panic می‌شود، چون element موردنظر وجود ندارد. اگر می‌خواهید برنامه در صورت درخواست elementی خارج از محدوده همان‌جا متوقف شود، این روش مناسب است.

اگر index خارج از محدوده را به `get` بدهید، برنامه panic نمی‌کند. method مقدار `None` برمی‌گرداند. این روش وقتی به درد می‌خورد که index نامعتبر ممکن است در جریان معمول برنامه پیش بیاید. در کد می‌توانید هر دو حالت `Some(&element)` و `None` را جداگانه بررسی کنید، همان‌طور که در فصل ۶ دیدیم. فرض کنید کاربر باید عددی وارد کند. اگر عدد بزرگ‌تر از محدوده بود و برنامه `None` گرفت، می‌توانید تعداد itemهای vector را بگویید و به کاربر فرصت بدهید دوباره عدد معتبری وارد کند. برای کاربر، این بهتر از توقف برنامه به‌خاطر اشتباه تایپی است.

وقتی reference معتبر است، borrow checker قواعد ownership و borrowing را اجرا می‌کند تا آن reference و هر reference دیگری به محتوای vector معتبر بمانند. این قواعد را در فصل ۴ دیدیم. به یاد بیاورید وقتی یک mutable reference فعال است، نمی‌توانیم هم‌زمان از یک immutable reference به همان داده استفاده کنیم. این قاعده در Listing 8-6 هم اثر دارد. اول یک immutable reference به element اول نگه می‌داریم، بعد تلاش می‌کنیم elementی به آخر vector اضافه کنیم. اگر بعدتر در همان function دوباره از آن reference استفاده کنیم، برنامه compile نمی‌شود.

<Listing number="8-6" caption="تلاش برای اضافه کردن element به vector در حالی که reference به یکی از itemها را نگه داشته‌ایم">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-06/src/main.rs:here}}
```

</Listing>

با compile این کد خطای زیر را می‌گیریم:

```console
{{#include ../listings/ch08-common-collections/listing-08-06/output.txt}}
```

شاید اول به نظر برسد Listing 8-6 باید کار کند. چرا تغییر آخر vector روی reference به element اول اثر دارد؟ دلیلش این است که vector مقدارها را در حافظه کنار هم می‌گذارد. اگر در جای فعلی فضای کافی نباشد، اضافه کردن element ممکن است نیاز به تخصیص حافظهٔ تازه و کپی کردن elementهای قبلی به آنجا داشته باشد. در این صورت reference به element اول به حافظه‌ای اشاره می‌کند که دیگر آزاد شده است. قواعد borrowing جلوی این وضعیت را می‌گیرند.

> نکته: برای جزئیات پیاده‌سازی `Vec<T>`، [«The Rustonomicon»][nomicon] را ببینید.

### پیمایش مقدارهای vector { #iterating-over-the-values-in-a-vector }

اگر می‌خواهیم همهٔ elementهای vector را به‌ترتیب بخوانیم، می‌توانیم آن‌ها را پیمایش کنیم و لازم نیست indexها را یکی‌یکی بنویسیم. Listing 8-7 نشان می‌دهد چطور با حلقهٔ `for` به هر مقدار `i32` یک immutable reference بگیریم و مقدار را چاپ کنیم.

<Listing number="8-7" caption="چاپ تک‌تک elementهای vector با پیمایش در حلقهٔ `for`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-07/src/main.rs:here}}
```

</Listing>

برای اینکه قبل از اضافه کردن ۱، عددی را که `i` به آن اشاره می‌کند بخوانیم، باید با dereference operator یعنی `*` به مقدار برسیم. این عملگر را در بخش [«دسترسی به داده با dereference کردن pointer»][deref] دیدیم.

می‌توانیم در یک vector که mutable است، با mutable reference روی همهٔ elementها هم پیمایش کنیم و تغییرشان بدهیم. حلقهٔ `for` در Listing 8-8، `50` به هر element اضافه می‌کند.

<Listing number="8-8" caption="پیمایش با mutable reference روی elementهای یک vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-08/src/main.rs:here}}
```

</Listing>

برای تغییر مقداری که mutable reference به آن اشاره می‌کند، باز هم از dereference operator یعنی `*` استفاده می‌کنیم. این‌طوری قبل از به‌کار بردن `+=` به مقدار پشت `i` می‌رسیم.

{{#quiz ../quizzes/ch08-01-vec-sec1.toml}}

### استفادهٔ ایمن از iterator { #safely-using-iterators }

در فصل ۱۳٫۲ [«پیمایش مجموعه‌ای از itemها با iterator»](ch13-02-iterators.html) بیشتر دربارهٔ کار iteratorها می‌خوانیم. فعلاً این نکته مهم است که iterator یک pointer به داده‌ای درون vector دارد. برای دیدن روش کارش، می‌توانیم حلقهٔ for را به فراخوانی methodهای معادل، یعنی [`Vec::iter`] و [`Iterator::next`]، بازنویسی کنیم:

```aquascope,interpreter,horizontal
#fn main() {
#use std::slice::Iter;  
let mut v: Vec<i32>         = vec![1, 2];
let mut iter: Iter<'_, i32> = v.iter();`[]`
let n1: &i32                = iter.next().unwrap();`[]`
let n2: &i32                = iter.next().unwrap();`[]`
let end: Option<&i32>       = iter.next();`[]`
#}
```

دقت کنید که `iter` یک iterator است که با یک pointer روی elementهای vector جلو می‌رود. method به نام `next`، iterator را یک قدم جلو می‌برد و یک reference اختیاری به element قبلی می‌دهد. اگر element وجود داشته باشد، `Some` می‌گیریم و مقدارش را بیرون می‌آوریم. در انتهای vector، `None` برمی‌گردد.

این جزئیات در استفادهٔ ایمن از vector مهم است. فرض کنید می‌خواهیم یک vector را در همان محل دو برابر کنیم، مثلاً `[1, 2]` را به `[1, 2, 1, 2]` تبدیل کنیم. یک پیاده‌سازی ساده ممکن است این شکلی باشد. در نمونه، permissionهایی که compiler تشخیص می‌دهد هم مشخص شده‌اند:

```aquascope,permissions,stepper,boundaries,shouldFail
fn dup_in_place(v: &mut Vec<i32>) {
    for n_ref in v.iter() {`(focus,paths:*v)`
        v.push(*n_ref);`{}`
    }
}
```

ببینید `v.iter()`، permission به نام @Perm{write} را از `*v` می‌گیرد. به همین دلیل `v.push(..)`، permission لازم یعنی @Perm{write} را ندارد. Rust compiler برنامه را رد می‌کند و این پیام را می‌دهد:

```text
error[E0502]: cannot borrow `*v` as mutable because it is also borrowed as immutable
 --> test.rs:3:9
  |
2 |     for n_ref in v.iter() {
  |                  --------
  |                  |
  |                  immutable borrow occurs here
  |                  immutable borrow later used here
3 |         v.push(*n_ref);
  |         ^^^^^^^^^^^^^^ mutable borrow occurs here
```

همان‌طور که در فصل ۴ گفتیم، مسئلهٔ اصلی خواندن حافظه‌ای است که آزاد شده است. در این مثال به محض اجرای `v.push(1)`، vector برای محتوایش حافظهٔ تازه می‌گیرد و pointer مربوط به iterator نامعتبر می‌شود. برای استفادهٔ ایمن از iterator، Rust به ما اجازه نمی‌دهد هنگام پیمایش elementی را به vector اضافه یا از آن حذف کنیم.

<!-- TODO: add loop support and make this diagram look reasonable -->
<!-- ```aquascope,interpreter,shouldFail,horizontal
fn dup_in_place(v: &mut Vec<i32>) {`[]`
    for n_ref in v.iter() {
        v.push(*n_ref);
    }`[]`
}
fn main() {
    let mut v = vec![1, 2, 3];
    dup_in_place(&mut v);
}
``` -->

برای پیمایش vector بدون این pointer، می‌توانیم از range استفاده کنیم. قبلاً برای string sliceها در [فصل ۴٫۴](ch04-04-slices.html#range-syntax) از range استفاده کردیم. مثلاً `0 .. v.len()` روی همهٔ indexهای vector به نام `v` پیمایش می‌کند، مثل این نمونه:

```aquascope,interpreter,horizontal
#fn main() {
#use std::ops::Range; 
let mut v: Vec<i32>        = vec![1, 2];
let mut iter: Range<usize> = 0 .. v.len();`[]`
let i1: usize              = iter.next().unwrap();
let n1: &i32               = &v[i1];`[]`
#}
```

### نگه داشتن چند type با enum { #using-an-enum-to-store-multiple-types }

vector فقط مقدارهایی از یک type نگه می‌دارد. گاهی این محدودیت دست‌وپاگیر است، چون لازم داریم فهرستی از itemهایی با typeهای مختلف کنار هم داشته باشیم. همهٔ variantهای یک enum، type خود enum را دارند. پس می‌توانیم یک enum تعریف کنیم تا مقدارهای typeهای مختلف را در قالب یک type نمایش بدهد.

فرض کنید می‌خواهیم مقدارهای یک ردیف از صفحهٔ گسترده را برداریم. بعضی ستون‌ها عدد صحیح دارند، بعضی عدد اعشاری و بعضی string. می‌توانیم یک enum با variantهای متفاوت تعریف کنیم تا هر variant یکی از این typeها را نگه دارد. بعد vector را از type همان enum می‌سازیم و به این شکل چند نوع مقدار را در یک vector نگه می‌داریم. Listing 8-9 همین کار را نشان می‌دهد.

<Listing number="8-9" caption="تعریف enum برای نگه داشتن مقدارهایی با typeهای مختلف در یک vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-09/src/main.rs:here}}
```

</Listing>

Rust باید در compile time بداند vector چه typeی دارد تا حساب کند برای هر element دقیقاً چه‌قدر حافظه روی heap لازم است. باید روشن باشد چه typeهایی در این vector مجازند. اگر می‌شد هر typeی را در یک vector گذاشت، ممکن بود بعضی عملیات برای برخی elementها معتبر نباشند. اگر enum را همراه یک expression از نوع `match` به کار ببریم، Rust همان compile time بررسی می‌کند همهٔ حالت‌های ممکن پوشش داده شده‌اند. این روش را در فصل ۶ دیدیم.

اگر از قبل نمی‌دانید در زمان اجرا دقیقاً چه مجموعه‌ای از typeها را می‌خواهید در vector بگذارید، روش enum جواب نمی‌دهد. می‌توانید به‌جای آن از trait object استفاده کنید که در فصل ۱۸ می‌بینیم.

حالا که چند روش رایج استفاده از vector را دیدیم، [مستندات API][vec-api]<!-- ignore --> را ببینید تا با methodهای دیگر `Vec<T>` در standard library آشنا شوید. مثلاً در کنار `push`، یک method به نام `pop` هم داریم که آخرین element را برمی‌دارد و برمی‌گرداند.

### drop شدن vector و elementهای آن { #dropping-a-vector-drops-its-elements }

مثل هر `struct` دیگر، وقتی vector از scope خارج شود حافظه‌اش آزاد می‌شود. در Listing 8-10 محل این اتفاق مشخص شده است.

<Listing number="8-10" caption="نقطه‌ای که vector و elementهایش drop می‌شوند">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-10/src/main.rs:here}}
```

</Listing>

وقتی vector drop شود، محتوای آن هم drop می‌شود. یعنی عددهایی که در آن نگه داشته‌ایم هم پاک می‌شوند. borrow checker مطمئن می‌شود تا وقتی خود vector معتبر است، می‌توانیم از referenceها به محتوایش استفاده کنیم.

حالا سراغ collection بعدی، یعنی `String`، می‌رویم.

{{#quiz ../quizzes/ch08-01-vec-sec2.toml}}

[data-types]: ch03-02-data-types.html#data-types
[nomicon]: https://doc.rust-lang.org/nomicon/vec/vec.html
[vec-api]: https://doc.rust-lang.org/std/vec/struct.Vec.html
[deref]: ch04-02-references-and-borrowing.html#dereferencing-a-pointer-accesses-its-data
[`Vec::iter`]: https://doc.rust-lang.org/std/vec/struct.Vec.html#method.iter
[`Iterator::next`]: https://doc.rust-lang.org/std/iter/trait.Iterator.html#tymethod.next
