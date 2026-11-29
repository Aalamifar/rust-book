<!-- Old headings. Do not remove or links may break. -->

<a id="the-match-control-flow-operator"></a>

## کنترل مسیر اجرا با match { #the-match-control-flow-construct }

expression به نام `match` در Rust یک سازوکار control flow است. می‌توانید یک مقدار را با چند pattern مقایسه کنید و بر اساس patternی که با مقدار جور درمی‌آید، کد مناسب را اجرا کنید. در pattern می‌توان از literal، نام variable، wildcard و شکل‌های دیگری استفاده کرد. در [فصل ۱۹][ch19-00-patterns]<!-- ignore --> همهٔ این حالت‌ها را می‌بینید. دلیل مفید بودن `match` این است که حالت‌ها را دقیق بیان می‌کند و compiler هم بررسی می‌کند که هیچ حالت ممکنی جا نمانده باشد.

`match` را می‌توانید مثل دستگاه جداکنندهٔ سکه در نظر بگیرید. سکه‌ها روی یک مسیر رد می‌شوند که چند سوراخ با اندازه‌های مختلف دارد. هر سکه از اولین سوراخی رد می‌شود که اندازه‌اش مناسب باشد. در `match` هم مقدار به‌ترتیب با patternها مقایسه می‌شود و به محض اینکه با یکی جور درآمد، block مربوط به همان pattern اجرا می‌شود.

از همین سکه‌ها برای نمونهٔ `match` استفاده می‌کنیم. در Listing 6-3، functionی می‌نویسیم که یک سکهٔ آمریکایی را می‌گیرد، نوعش را مثل دستگاه جداکننده مشخص می‌کند و ارزشش را به سنت برمی‌گرداند.

<Listing number="6-3" caption="یک enum و یک expression به نام `match` که variantهای enum را به‌عنوان pattern می‌گیرد">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-03/src/main.rs:here}}
```

</Listing>

بیایید `match` در function به نام `value_in_cents` را بخش‌بخش بخوانیم. اول keyword به نام `match` را می‌نویسیم و بعد expression را می‌آوریم که در این مثال مقدار `coin` است. این شکل شبیه شرط `if` است، اما یک تفاوت دارد. شرط `if` باید یک Boolean بدهد، در حالی که اینجا مقدار از هر typeی می‌تواند باشد. type مربوط به `coin` در این مثال، همان enum به نام `Coin` است که در خط اول تعریف کردیم.

بعد از آن armهای `match` را داریم. هر arm یک pattern و مقداری کد دارد. در اولین arm، `Coin::Penny` همان pattern است. operator به‌شکل `=>` آن را از کدی که باید اجرا شود جدا می‌کند. اینجا کد فقط مقدار `1` است. هر arm را با ویرگول از بعدی جدا می‌کنیم.

وقتی expression به نام `match` اجرا می‌شود، مقدار حاصل را به‌ترتیب با pattern هر arm مقایسه می‌کند. اگر pattern با مقدار جور باشد، کد آن اجرا می‌شود. اگر جور نباشد، سراغ arm بعدی می‌رود، مثل همان دستگاه جداکنندهٔ سکه. به تعداد لازم می‌توانیم arm داشته باشیم. در Listing 6-3، چهار arm داریم.

کد هر arm یک expression است. نتیجهٔ expression در armی که جور درآمده، نتیجهٔ کل expression به نام `match` می‌شود.

اگر کد arm کوتاه باشد، معمولاً آکولاد نمی‌گذاریم. در Listing 6-3 هر arm فقط یک مقدار برمی‌گرداند. اگر در یک arm چند خط کد می‌خواهید، باید از آکولاد استفاده کنید و آن وقت ویرگول بعد از arm اختیاری است. برای مثال، کد زیر هر بار که با `Coin::Penny` صدا زده شود، پیام «Lucky penny!» را چاپ می‌کند و همچنان آخرین مقدار block، یعنی `1`، را برمی‌گرداند.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-08-match-arm-multiple-lines/src/main.rs:here}}
```

### گرفتن مقدار با pattern { #patterns-that-bind-to-values }

مزیت دیگر arm در match این است که می‌تواند به بخش‌های مقداری که با pattern جور درآمده bind شود. با این کار می‌توانیم داده‌ها را از داخل variantهای enum بیرون بیاوریم.

در این مثال یکی از variantها را تغییر می‌دهیم تا داده‌ای را هم همراه خودش نگه دارد. از ۱۹۹۹ تا ۲۰۰۸ در آمریکا سکه‌های ۲۵ سنتی با طرحی متفاوت برای هر یک از ۵۰ ایالت ضرب شدند. هیچ سکهٔ دیگری طرح ایالتی نگرفت، پس فقط این سکه‌ها دادهٔ اضافی دارند. در Listing 6-4، این اطلاعات را به `enum` اضافه می‌کنیم تا variant به نام `Quarter` یک مقدار `UsState` هم نگه دارد.

<Listing number="6-4" caption="enum به نام `Coin` که variant به نام `Quarter` در آن یک مقدار `UsState` هم دارد">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-04/src/main.rs:here}}
```

</Listing>

فرض کنید دوستی می‌خواهد سکهٔ ۲۵ سنتی هر ۵۰ ایالت را جمع کند. وقتی سکه‌ها را بر اساس نوعشان جدا می‌کنیم، می‌توانیم نام ایالت روی هر سکهٔ ۲۵ سنتی را هم بلند بگوییم. اگر آن ایالت را نداشته باشد، می‌تواند سکه را به مجموعه‌اش اضافه کند.

در expression به نام match، یک variable به نام `state` به pattern مربوط به variant به نام `Coin::Quarter` اضافه می‌کنیم. وقتی مقداری از `Coin::Quarter` با آن جور شود، `state` به مقدار ایالت آن سکه bind می‌شود. بعد می‌توانیم در کد همان arm از `state` استفاده کنیم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-09-variable-in-pattern/src/main.rs:here}}
```

فرض کنید `value_in_cents(Coin::Quarter(UsState::Alaska))` را صدا می‌زنیم. مقدار `coin` می‌شود `Coin::Quarter(UsState::Alaska)`. هیچ‌کدام از armها تا قبل از `Coin::Quarter(state)` با مقدار جور نمی‌شوند. آنجا `state` به `UsState::Alaska` bind می‌شود. بعد می‌توانیم از آن در expression به نام `println!` استفاده کنیم و به مقدار ایالت داخل variant به نام `Quarter` از enum به نام `Coin` دسترسی پیدا کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="matching-with-optiont"></a>

### pattern مربوط به `Option<T>` در `match` { #the-optiont-match-pattern }

در بخش قبل می‌خواستیم مقدار داخلی `T` را از حالت `Some` در `Option<T>` بیرون بیاوریم. می‌توانیم برای `Option<T>` هم از `match` استفاده کنیم، همان‌طور که برای enum به نام `Coin` کردیم. این بار به‌جای سکه‌ها، با variantهای `Option<T>` سروکار داریم و روش کار `match` همان است.

فرض کنید می‌خواهیم functionی بنویسیم که `Option<i32>` بگیرد و اگر مقداری در آن هست، ۱ به آن اضافه کند. اگر مقداری در آن نباشد، function باید `None` برگرداند و محاسبه‌ای انجام ندهد.

با `match` نوشتن این function ساده است. Listing 6-5 نشان می‌دهد چطور آن را می‌نویسیم.

<Listing number="6-5" caption="functionی که روی `Option<i32>` از expression به نام `match` استفاده می‌کند">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:here}}
```

</Listing>

اولین اجرای `plus_one` را دقیق‌تر ببینیم. وقتی `plus_one(five)` را صدا بزنیم، مقدار variable به نام `x` در بدنهٔ `plus_one` برابر `Some(5)` است. این مقدار را به‌ترتیب با armها مقایسه می‌کنیم.

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

مقدار `Some(5)` با pattern به نام `None` جور نیست، پس سراغ arm بعدی می‌رویم.

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:second_arm}}
```

آیا `Some(5)` با `Some(i)` جور است؟ بله، variant یکی است. عبارت `i` به مقدار داخل `Some` bind می‌شود، پس مقدار `i` برابر `5` است. بعد کد arm اجرا می‌شود. ۱ به مقدار `i` اضافه می‌کنیم و یک `Some` تازه می‌سازیم که عدد `6` را در خود دارد.

حالا به دومین فراخوانی `plus_one` در Listing 6-5 نگاه کنید که در آن `x` برابر `None` است. وارد `match` می‌شویم و آن را با اولین arm مقایسه می‌کنیم.

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

این بار جور درمی‌آید. عددی برای جمع کردن نداریم، پس همان `None` سمت راست `=>` برمی‌گردد. چون اولین arm جور درآمده، arm دیگری بررسی نمی‌شود.

ترکیب `match` و enum در خیلی از موقعیت‌ها مفید است. این الگو را در کد Rust زیاد می‌بینید. با `match` روی یک enum حالت‌ها را بررسی می‌کنیم، variableی به دادهٔ داخلش bind می‌کنیم و بر اساس آن کد مناسب را اجرا می‌کنیم. شاید اول کمی پیچیده به نظر برسد، اما وقتی به آن عادت کنید می‌بینید چرا بسیاری از برنامه‌نویس‌ها از این قابلیت استفاده می‌کنند.

### پوشش همهٔ حالت‌ها در match { #matches-are-exhaustive }

یک نکتهٔ دیگر دربارهٔ `match` مانده است. patternهای armها باید همهٔ حالت‌های ممکن را پوشش دهند. برای مثال، نسخهٔ زیر از `plus_one` اشکال دارد و compile نمی‌شود.

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/src/main.rs:here}}
```

حالت `None` را پوشش نداده‌ایم. Rust می‌تواند این اشکال را پیدا کند. اگر این کد را compile کنیم، خطای زیر را می‌بینیم.

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/output.txt}}
```

Rust می‌فهمد که همهٔ حالت‌ها را نپوشانده‌ایم و حتی می‌گوید کدام pattern جا افتاده است. match در Rust باید _exhaustive_ باشد؛ یعنی هیچ حالت ممکنی جا نماند تا کد معتبر باشد. این نکته به‌خصوص برای `Option<T>` مفید است. وقتی Rust مجبورمان می‌کند برای `None` هم تصمیم بگیریم، دیگر همان اشتباه میلیارددلاری پیش نمی‌آید که فکر کنیم مقدار داریم، در حالی که چیزی در دسترس نیست.

### catch-all pattern و placeholder به‌شکل `_` { #catch-all-patterns-and-the-_-placeholder }

می‌توانیم برای چند مقدار مشخص رفتار ویژه‌ای در نظر بگیریم و برای همهٔ مقدارهای دیگر یک رفتار پیش‌فرض داشته باشیم. فرض کنید در بازی‌ای که می‌نویسیم، اگر تاس ۳ بیاورد، بازیکن به‌جای حرکت یک کلاه قشنگ می‌گیرد. اگر ۷ بیاورد، یک کلاه از دست می‌دهد. در حالت‌های دیگر به تعداد عدد روی تاس خانه جلو می‌رود. `match` زیر این قاعده‌ها را اجرا می‌کند. برای تمرکز روی مثال، نتیجهٔ تاس را ثابت نوشته‌ایم و بدنهٔ functionهای مربوط به کارهای دیگر را خالی گذاشته‌ایم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-15-binding-catchall/src/main.rs:here}}
```

در دو arm اول، patternها literalهای `3` و `7` هستند. آخرین arm همهٔ مقدارهای دیگر را پوشش می‌دهد و pattern آن variableی به نام `other` است. کد این arm مقدار `other` را به function به نام `move_player` می‌دهد.

هرچند همهٔ مقدارهای ممکن یک `u8` را فهرست نکردیم، کد compile می‌شود. آخرین pattern با هر مقداری که جداگانه نیاورده‌ایم جور درمی‌آید. به این نوع، catch-all pattern می‌گوییم؛ یعنی patternی که همهٔ حالت‌های باقی‌مانده را می‌پوشاند. با آن شرط پوشش کامل `match` برقرار می‌شود. چون patternها به‌ترتیب امتحان می‌شوند، catch-all باید آخر باشد. اگر آن را زودتر بگذاریم، armهای بعدی هیچ‌وقت اجرا نمی‌شوند و Rust هشدار می‌دهد.

اگر یک catch-all بخواهیم و به خود مقدار نیاز نداشته باشیم، از `_` استفاده می‌کنیم. `_` یک pattern ویژه است که با هر مقداری جور درمی‌آید و آن را به variableی bind نمی‌کند. Rust می‌فهمد قصد نداریم مقدار را به کار ببریم و دربارهٔ variable استفاده‌نشده هشدار نمی‌دهد.

قانون بازی را تغییر بدهیم. اگر تاس چیزی جز ۳ یا ۷ آورد، بازیکن باید دوباره تاس بیندازد. دیگر لازم نیست مقدار catch-all را به کار ببریم، پس به‌جای variable به نام `other` از `_` استفاده می‌کنیم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-16-underscore-catchall/src/main.rs:here}}
```

این مثال هم همهٔ حالت‌ها را پوشش می‌دهد. در آخرین arm صریحاً از همهٔ مقدارهای دیگر صرف‌نظر کرده‌ایم و هیچ حالتی جا نیفتاده است.

یک بار دیگر قانون بازی را عوض کنیم. اگر عدد تاس ۳ یا ۷ نباشد، در آن نوبت هیچ اتفاقی نمی‌افتد. برای کد مربوط به arm آخر، `_`، از مقدار unit استفاده می‌کنیم؛ همان tuple خالی که در بخش [«نوع tuple»][tuples]<!-- ignore --> دیدیم.

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-17-underscore-unit/src/main.rs:here}}
```

صریحاً به Rust می‌گوییم از مقدارهایی که با patternهای قبلی جور درنیامده‌اند استفاده نمی‌کنیم و برایشان کدی اجرا نمی‌کنیم.

در [فصل ۱۹][ch19-00-patterns]<!-- ignore --> دربارهٔ pattern و matching بیشتر می‌خوانید.

<!-- BEGIN INTERVENTION: 1e4f082c-ffa4-4d33-8726-2dbcd72e1aa2 -->
### تأثیر match بر ownership { #how-matches-interact-with-ownership }

اگر یک enum داده‌ای داشته باشد که قابلیت copy ندارد، مثل String، باید دقت کنید که match آن داده را move می‌کند یا borrow. برای نمونه، برنامهٔ زیر که از `Option<String>` استفاده می‌کند، compile می‌شود.

```aquascope,permissions,stepper,boundaries
# fn main() {
let opt: Option<String> = 
    Some(String::from("Hello world"));

match opt {
    Some(_) => println!("Some!"),
    None => println!("None!")
};

println!("{:?}", opt);
# }
```

اما اگر در `Some(_)` به‌جای placeholder یک نام variable بگذاریم، مثلاً `Some(s)`، برنامه compile نمی‌شود.

```aquascope,permissions,stepper,boundaries,shouldFail
#fn main() {
let opt: Option<String> = 
    Some(String::from("Hello world"));

match opt {
    // _ became s
    Some(s) => println!("Some: {}", s),
    None => println!("None!")
};

println!("{:?}", opt);`{}`
#}
```

مقدار `opt` یک enum است. type آن `Option<String>` است و reference مثل `&Option<String>` نیست. در نتیجه، match روی `opt` داده‌ای را که در field نادیده نگرفته‌ایم move می‌کند، مثل داده‌ای که به `s` می‌دهیم. دقت کنید که `opt` در برنامهٔ دوم زودتر از برنامهٔ اول permissionهای read و own را از دست می‌دهد. بعد از expression به نام match، دادهٔ داخل `opt` منتقل شده است و نمی‌توانیم آن را در `println` بخوانیم.

اگر بخواهیم دادهٔ داخل `opt` را بدون move کردن ببینیم، روش رایج این است که match را روی یک reference انجام دهیم.

```aquascope,permissions,stepper,boundaries
#fn main() {
let opt: Option<String> = 
    Some(String::from("Hello world"));

// opt became &opt
match &opt {
    Some(s) => println!("Some: {}", s),
    None => println!("None!")
};

println!("{:?}", opt);
#}
```

Rust اثر reference را از enum بیرونی، `&Option<String>`، به field درونی، `&String`، می‌رساند. در نتیجه، type مربوط به `s` همان `&String` می‌شود و بعد از match هنوز می‌توانیم از `opt` استفاده کنیم. برای جزئیات این رفتار، [بخش binding modes](https://doc.rust-lang.org/reference/patterns.html#binding-modes) را در Rust Reference ببینید.
<!-- END INTERVENTION -->

{{#quiz ../quizzes/ch06-02-match.toml}}

[tuples]: ch03-02-data-types.html#the-tuple-type

[ch19-00-patterns]: ch19-00-patterns.html
