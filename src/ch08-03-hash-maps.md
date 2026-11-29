## نگه داشتن key و مقدار مربوط به آن در hash map { #storing-keys-with-associated-values-in-hash-maps }

آخرین collection پرکاربرد این فصل، hash map است. type به نام `HashMap<K, V>`، keyهایی از نوع `K` را به مقدارهایی از نوع `V` وصل می‌کند. برای تعیین جای key و مقدار در حافظه از _hashing function_ استفاده می‌کند. خیلی از زبان‌ها data structure مشابهی دارند، ولی ممکن است نامش در آن‌ها _hash_، _map_، _object_، _hash table_، _dictionary_ یا _associative array_ باشد.

در vector برای پیدا کردن داده از index استفاده می‌کنیم. hash map وقتی به کار می‌آید که بخواهیم با key دنبال داده بگردیم. key لازم نیست عدد باشد. مثلاً در یک بازی می‌توانید امتیاز تیم‌ها را در hash map نگه دارید. نام هر تیم key است و امتیازش مقدار مربوط به همان key. اگر نام تیم را داشته باشید، می‌توانید امتیازش را پیدا کنید.

در این بخش با API پایهٔ hash map آشنا می‌شویم. برای دیدن قابلیت‌های بیشتر، به مستندات standard library و functionهای تعریف‌شده برای `HashMap<K, V>` سر بزنید.

### ساختن hash map جدید { #creating-a-new-hash-map }

برای ساختن hash map خالی می‌توانیم از `new` استفاده کنیم و بعد با `insert` به آن element اضافه کنیم. در Listing 8-20 امتیاز دو تیم _Blue_ و _Yellow_ را نگه می‌داریم. تیم Blue با ۱۰ امتیاز و تیم Yellow با ۵۰ امتیاز شروع می‌کند.

<Listing number="8-20" caption="ساختن hash map جدید و اضافه کردن چند key و مقدار">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-20/src/main.rs:here}}
```

</Listing>

دقت کنید که اول باید با `use`، `HashMap` را از بخش collections در standard library به scope بیاوریم. بین سه collection این فصل، hash map کمتر به کار می‌رود، پس در prelude نیست که خودبه‌خود وارد scope شود. standard library ابزارهای کمتری هم برای آن دارد. مثلاً macro داخلی برای ساختنش ندارد.

hash map مثل vector داده‌اش را روی heap ذخیره می‌کند. در این `HashMap`، type مربوط به keyها `String` و type مقدارها `i32` است. hash map هم مثل vector همگن است. همهٔ keyها باید از یک type باشند و همهٔ مقدارها هم باید یک type مشترک داشته باشند.

### خواندن مقدار از hash map { #accessing-values-in-a-hash-map }

برای خواندن مقدار از hash map، key آن را به method به نام `get` می‌دهیم. Listing 8-21 این کار را نشان می‌دهد.

<Listing number="8-21" caption="خواندن امتیاز تیم Blue از hash map">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-21/src/main.rs:here}}
```

</Listing>

اینجا `score` امتیاز تیم Blue، یعنی `10` را می‌گیرد. `get` یک `Option<&V>` برمی‌گرداند. اگر در hash map مقداری برای key پیدا نشود، نتیجه `None` است. برنامه اول `copied` را فراخوانی می‌کند تا `Option<&i32>` به `Option<i32>` تبدیل شود. بعد از `unwrap_or` استفاده می‌کند تا اگر `scores` برای key موردنظر مقداری نداشت، `score` صفر شود.

همان‌طور که روی elementهای vector پیمایش می‌کردیم، می‌توانیم با حلقهٔ `for` روی هر جفت key و مقدار در hash map پیمایش کنیم:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-03-iterate-over-hashmap/src/main.rs:here}}
```

این کد جفت‌ها را بدون ترتیب مشخص چاپ می‌کند:

```text
Yellow: 50
Blue: 10
```

<!-- Old headings. Do not remove or links may break. -->

<a id="hash-maps-and-ownership"></a>

### مدیریت ownership در hash map { #managing-ownership-in-hash-maps }

برای typeهایی که trait به نام `Copy` را پیاده می‌کنند، مثل `i32`، مقدار در hash map کپی می‌شود. برای مقدارهایی که ownership دارند، مثل `String`، مقدار به hash map منتقل می‌شود و hash map مالک آن خواهد بود. این رفتار را در Listing 8-22 می‌بینید.

<Listing number="8-22" caption="بعد از insert، ownership مربوط به key و مقدار به hash map منتقل می‌شود.">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-22/src/main.rs:here}}
```

</Listing>

بعد از اینکه `field_name` و `field_value` با فراخوانی `insert` به hash map منتقل شدند، دیگر نمی‌توانیم از این variableها استفاده کنیم.

اگر در hash map به‌جای خود مقدارها، reference آن‌ها را قرار بدهیم، ownership مقدارها منتقل نمی‌شود. مقداری که هر reference به آن اشاره می‌کند باید دست‌کم تا وقتی hash map معتبر است، معتبر بماند. در بخش [«معتبر نگه داشتن referenceها با lifetime»][validating-references-with-lifetimes]<!-- ignore --> در فصل ۱۰ بیشتر به این موضوع می‌پردازیم.

### به‌روزرسانی hash map { #updating-a-hash-map }

تعداد جفت‌های key و مقدار می‌تواند بیشتر شود، اما هر key یکتا در هر لحظه فقط می‌تواند یک مقدار داشته باشد. در مقابل، چند key می‌توانند مقدار یکسانی داشته باشند. مثلاً در hash map به نام `scores`، تیم Blue و تیم Yellow هر دو می‌توانند مقدار `10` داشته باشند.

وقتی می‌خواهید دادهٔ hash map را تغییر دهید، باید مشخص کنید اگر یک key از قبل مقدار داشته باشد چه اتفاقی می‌افتد. می‌توانید مقدار تازه را جای مقدار قبلی بگذارید. می‌توانید در صورت وجود مقدار قبلی، آن را نگه دارید و فقط وقتی key مقداری ندارد مقدار تازه را اضافه کنید. همچنین می‌توانید مقدار قبلی و تازه را با هم ترکیب کنید. هر سه روش را بررسی می‌کنیم.

#### جایگزین کردن مقدار { #overwriting-a-value }

اگر در hash map یک key را با یک مقدار بگذاریم و بعد همان key را با مقداری دیگر دوباره insert کنیم، مقدار پیشین جایگزین می‌شود. در Listing 8-23، دو بار `insert` را فراخوانی می‌کنیم، اما hash map فقط یک جفت key و مقدار خواهد داشت، چون هر دو بار برای key تیم Blue مقدار می‌گذاریم.

<Listing number="8-23" caption="جایگزین کردن مقدارِ ذخیره‌شده برای یک key">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-23/src/main.rs:here}}
```

</Listing>

خروجی این کد `{"Blue": 25}` است. مقدار قبلی، یعنی `10`، جایگزین شده است.

<!-- Old headings. Do not remove or links may break. -->

<a id="only-inserting-a-value-if-the-key-has-no-value"></a>

#### اضافه کردن key و مقدار فقط اگر key وجود نداشته باشد { #adding-a-key-and-value-only-if-a-key-isnt-present }

یکی از کارهای رایج این است که ببینیم key مورد نظر از قبل در hash map هست یا نه. اگر هست، مقدارش را نگه می‌داریم. اگر نیست، key و مقدار تازه را اضافه می‌کنیم.

hash map برای این کار API به نام `entry` دارد. این method، key موردنظر را به‌عنوان parameter می‌گیرد و یک enum به نام `Entry` برمی‌گرداند. این enum هر دو حالت وجود داشتن و نداشتن مقدار را نمایش می‌دهد. فرض کنید می‌خواهیم ببینیم key تیم Yellow مقداری دارد یا نه. اگر نداشت، مقدار `50` را اضافه کنیم. همین کار را برای تیم Blue هم انجام می‌دهیم. Listing 8-24 شکل کد با API مربوط به `entry` را نشان می‌دهد.

<Listing number="8-24" caption="استفاده از `entry` برای اضافه کردن مقدار فقط در صورتی که key از قبل مقداری نداشته باشد">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-24/src/main.rs:here}}
```

</Listing>

اگر key مربوط به `Entry` وجود داشته باشد، method به نام `or_insert` یک mutable reference به مقدار فعلی آن می‌دهد. اگر key وجود نداشته باشد، parameter را به‌عنوان مقدار تازه وارد می‌کند و یک mutable reference به همان مقدار می‌دهد. این روش از نوشتن دستی منطق تمیزتر است و کار را برای borrow checker هم ساده‌تر می‌کند.

با اجرای کد Listing 8-24، `{"Yellow": 50, "Blue": 10}` چاپ می‌شود. اولین فراخوانی `entry`، key تیم Yellow را با مقدار `50` اضافه می‌کند، چون Yellow هنوز مقداری ندارد. دومین فراخوانی `entry` چیزی را تغییر نمی‌دهد، چون Blue از قبل مقدار `10` را دارد.

#### به‌روزرسانی مقدار با استفاده از مقدار قبلی { #updating-a-value-based-on-the-old-value }

کاربرد رایج دیگری هم هست. مقدار یک key را پیدا می‌کنیم و مقدار تازه را بر اساس آن می‌سازیم. مثلاً در Listing 8-25 می‌شماریم هر واژه چند بار در یک متن آمده است. واژه‌ها را key می‌گیریم و هر بار واژه‌ای را می‌بینیم مقدار مربوط به آن را زیاد می‌کنیم. اگر اولین بار است که واژه را می‌بینیم، اول مقدار `0` را برایش می‌گذاریم.

<Listing number="8-25" caption="شمردن دفعات تکرار واژه‌ها با hash map که واژه و تعدادش را نگه می‌دارد">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-25/src/main.rs:here}}
```

</Listing>

خروجی این کد `{"world": 2, "hello": 1, "wonderful": 1}` است. ممکن است همین جفت‌ها را به ترتیبی دیگر ببینید. همان‌طور که در بخش [«خواندن مقدار از hash map»][access]<!-- ignore --> دیدیم، ترتیب پیمایش hash map مشخص نیست.

method به نام `split_whitespace` یک iterator از sliceهای کوچک‌ترِ `text` می‌دهد که با whitespace از هم جدا شده‌اند. `or_insert` یک mutable reference به‌شکل `&mut V` به مقدار key مورد نظر می‌دهد. این reference را در variable به نام `count` می‌گذاریم. برای تغییر مقدار پشت `count` باید اول آن را با ستاره (`*`) dereference کنیم. mutable reference در پایان هر دور حلقهٔ `for` از scope خارج می‌شود، پس این تغییرها ایمن‌اند و طبق قواعد borrowing مجازند.

### Hashing function { #hashing-functions }

`HashMap` به‌طور پیش‌فرض از hashing function به نام _SipHash_ استفاده می‌کند که می‌تواند در برابر حمله‌های denial-of-service یا DoS به hash tableها مقاومت ایجاد کند[^siphash]<!-- ignore -->. سریع‌ترین الگوریتم hashing موجود نیست، اما در برابر افت کارایی، امنیت بیشتری فراهم می‌کند. اگر با profiling دیدید hashing function پیش‌فرض برای کارتان خیلی کند است، می‌توانید با مشخص کردن hasher دیگری آن را عوض کنید. _Hasher_ یک type است که trait به نام `BuildHasher` را پیاده می‌کند. در [فصل ۱۰][traits]<!-- ignore --> دربارهٔ trait و روش پیاده‌سازی آن صحبت می‌کنیم. لازم نیست hasher را از صفر بنویسید. برنامه‌نویس‌های دیگر Rust در [crates.io](https://crates.io/)<!-- ignore --> libraryهایی منتشر کرده‌اند که برای بسیاری از الگوریتم‌های رایج hashing، hasher آماده دارند.

[^siphash]: [https://en.wikipedia.org/wiki/SipHash](https://en.wikipedia.org/wiki/SipHash)

{{#quiz ../quizzes/ch08-03-hashmap.toml}}

## جمع‌بندی { #summary }

برای ذخیره کردن، خواندن و تغییر داده در برنامه‌ها، vector و string و hash map خیلی از نیازها را پوشش می‌دهند. حالا می‌توانید چند تمرین را امتحان کنید:

1. فهرستی از عددهای صحیح بگیرید. با استفاده از vector، _median_ یعنی مقدار وسط پس از مرتب کردن و _mode_ یعنی پرتکرارترین مقدار را برگردانید. برای پیدا کردن mode می‌توانید از hash map کمک بگیرید.
1. stringها را به Pig Latin تبدیل کنید. در هر واژه‌ای که با حرف بی‌صدا شروع می‌شود، آن حرف را به انتها ببرید و _ay_ را اضافه کنید. مثلاً _first_ به _irst-fay_ تبدیل می‌شود. اگر واژه با حرف صدادار شروع می‌شود، فقط _hay_ را به آخر واژه اضافه کنید. مثلاً _apple_ به _apple-hay_ تبدیل می‌شود. جزئیات encoding از نوع UTF-8 را در نظر داشته باشید.
1. با hash map و vector یک رابط متنی بسازید که کاربر بتواند یک کارمند را به بخشی از شرکت اضافه کند. برای مثال، «Add Sally to Engineering» یا «Add Amir to Sales». بعد به کاربر امکان بدهید فهرست افرادِ یک بخش، یا فهرست همهٔ افراد شرکت را به تفکیک بخش و به ترتیب الفبا ببیند.

در مستندات API مربوط به standard library، methodهای vector، string و hash map را پیدا می‌کنید که در حل این تمرین‌ها به کار می‌آیند.

از اینجا به بعد برنامه‌های پیچیده‌تری می‌نویسیم که ممکن است بعضی عملیاتشان با شکست روبه‌رو شود. وقت آن رسیده که سراغ error handling برویم.

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[access]: #accessing-values-in-a-hash-map
[traits]: ch10-02-traits.html
