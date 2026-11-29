## تعریف struct و ساختن instance { #defining-and-instantiating-structs }

هم struct و هم tuple چند مقدار مرتبط را کنار هم نگه می‌دارند. همان‌طور که در بخش [«نوع tuple»][tuples]<!-- ignore --> دیدید، این مقدارها می‌توانند typeهای متفاوتی داشته باشند. در struct به هر قسمت داده نام می‌دهید تا معلوم باشد هر مقدار چه معنایی دارد. برای همین، در ساختن یک instance یا خواندن مقدارهایش، لازم نیست به ترتیب داده‌ها تکیه کنید.

برای تعریف یک struct، keyword به نام `struct` و بعد نامی برای کل آن می‌نویسیم. نام باید نشان دهد داده‌هایی که کنار هم گذاشته‌ایم چه معنایی دارند. سپس داخل آکولاد، نام و type هر بخش را می‌نویسیم. به هر بخش _field_ می‌گوییم. برای نمونه، Listing 5-1 یک struct برای نگهداری اطلاعات حساب کاربر نشان می‌دهد.

<Listing number="5-1" file-name="src/main.rs" caption="تعریف struct به نام `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-01/src/main.rs:here}}
```

</Listing>

برای استفاده از یک struct، باید از آن _instance_ بسازیم. یعنی به هر field یک مقدار مشخص بدهیم. نام struct را می‌نویسیم و داخل آکولاد جفت‌های _`key: value`_ را قرار می‌دهیم. key نام field است و value داده‌ای است که می‌خواهیم در آن نگه داریم. ترتیب fieldها لازم نیست با ترتیب تعریف struct یکی باشد. تعریف struct مثل الگوی کلی یک type است و هر instance این الگو را با داده‌های مشخص پر می‌کند. مثلاً در Listing 5-2 یک کاربر مشخص می‌سازیم.

```aquascope,interpreter
#struct User {
#    active: bool,
#    username: String,
#    email: String,
#    sign_in_count: u64,
#}
fn main() {
    let user1 = User {
        email: String::from("someone@example.com"),
        username: String::from("someusername123"),
        active: true,
        sign_in_count: 1,
    };`[]`
}
```

برای گرفتن مقدار یک field از dot notation استفاده می‌کنیم. برای نمونه، با `user1.email` به نشانی ایمیل کاربر دسترسی داریم. اگر بتوانیم instance را تغییر دهیم، می‌توانیم با همین روش به یک field مقدار تازه بدهیم. Listing 5-3 نشان می‌دهد چطور field به نام `email` را در یک instance از `User` که mutable است تغییر دهیم.

```aquascope,interpreter
#struct User {
#    active: bool,
#    username: String,
#    email: String,
#    sign_in_count: u64,
#}
fn main() {
    let mut user1 = User {
        email: String::from("someone@example.com"),
        username: String::from("someusername123"),
        active: true,
        sign_in_count: 1,
    };`[]`

    user1.email = String::from("anotheremail@example.com");`[]`
}
```

تمام instance باید mutable باشد. Rust اجازه نمی‌دهد فقط چند field را mutable کنیم. همان‌طور که برای expressionهای دیگر دیدیم، می‌توان ساختن instance را به‌عنوان آخرین expression در بدنهٔ function گذاشت تا همان instance به‌طور ضمنی برگردد.

در Listing 5-4، function به نام `build_user` یک instance از `User` را با ایمیل و نام کاربری داده‌شده برمی‌گرداند. field به نام `active` مقدار `true` می‌گیرد و مقدار `sign_in_count` برابر `1` است.

<Listing number="5-4" file-name="src/main.rs" caption="function به نام `build_user` که ایمیل و نام کاربری می‌گیرد و یک instance از `User` برمی‌گرداند">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-04/src/main.rs:here}}
```

</Listing>

منطقی است که parameterهای function هم‌نام fieldهای struct باشند، ولی تکرار نام `email` و `username` کمی خسته‌کننده است. اگر fieldها بیشتر باشند، تکرار هر نام هم وقت بیشتری می‌گیرد. برای این حالت یک روش کوتاه‌تر داریم.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-field-init-shorthand-when-variables-and-fields-have-the-same-name"></a>

### مقداردهی کوتاه با field init shorthand { #using-the-field-init-shorthand }

در Listing 5-4، نام parameterها و fieldهای struct دقیقاً یکی است. با syntax به نام _field init shorthand_، می‌توانیم `build_user` را کوتاه‌تر بنویسیم و همان رفتار را داشته باشیم. در Listing 5-5 دیگر لازم نیست `username` و `email` را دوبار بنویسیم.

<Listing number="5-5" file-name="src/main.rs" caption="استفاده از field init shorthand در `build_user`، چون parameterهای `username` و `email` هم‌نام fieldها هستند">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-05/src/main.rs:here}}
```

</Listing>

اینجا از struct به نام `User` یک instance تازه می‌سازیم. می‌خواهیم مقدار field به نام `email` از parameter به نام `email` در function به نام `build_user` بیاید. چون هر دو هم‌نام‌اند، کافی است `email` بنویسیم. نیازی به تکرار آن به‌شکل `email: email` نیست.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-instances-from-other-instances-with-struct-update-syntax"></a>

### ساخت instance با struct update syntax { #creating-instances-with-struct-update-syntax }

گاهی می‌خواهیم یک instance تازه بسازیم که بیشتر مقدارهایش از یک instance دیگر از همان type بیاید و فقط چند مقدار عوض شود. برای این کار می‌توانیم از struct update syntax استفاده کنیم.

اول در Listing 5-6، بدون update syntax و به روش معمول، یک instance تازه از `User` در `user2` می‌سازیم. به `email` مقدار تازه می‌دهیم و باقی مقدارها را از `user1` می‌گیریم که در Listing 5-2 ساختیم.

```aquascope,interpreter
#struct User {
#    active: bool,
#    username: String,
#    email: String,
#    sign_in_count: u64,
#}
fn main() {
#   let user1 = User {
#      email: String::from("someone@example.com"),
#      username: String::from("someusername123"),
#      active: true,
#      sign_in_count: 1,
#   };
    // --snip--

    let user2 = User {
        active: user1.active,
        username: user1.username,
        email: String::from("another@example.com"),
        sign_in_count: user1.sign_in_count,
    };`[]`
}
```

<span class="caption">Listing 5-6: ساخت یک instance تازه از `User` با استفاده از همهٔ مقدارهای `user1` به‌جز یکی</span>

با struct update syntax می‌توانیم همان کار را با کد کمتری انجام دهیم. در Listing 5-7، `..` یعنی هر fieldی که به‌طور مستقیم مقدار نگرفته، مقدارش را از field هم‌نام در instance داده‌شده بگیرد.

<Listing number="5-7" file-name="src/main.rs" caption="دادن مقدار تازه به `email` در یک instance از `User` و گرفتن بقیهٔ مقدارها از `user1` با struct update syntax">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-07/src/main.rs:here}}
```

</Listing>

در Listing 5-7 هم instance تازهٔ `user2` مقدار متفاوتی برای `email` می‌گیرد، اما `username`، `active` و `sign_in_count` را از `user1` می‌گیرد. `..user1` باید آخر بیاید تا مشخص کند مقدار fieldهای باقی‌مانده از کجا می‌آید. می‌توانید پیش از آن به هر تعداد field و با هر ترتیبی مقدار بدهید. ترتیب تعریف struct مهم نیست.

در struct update syntax، علامت `=` مانند assignment عمل می‌کند، چون داده را move می‌کند. این رفتار را در بخش [«ownership چیست؟»][move]<!-- ignore --> دیدیم. اینجا بعد از ساختن `user2`، دیگر نمی‌توان از `user1` به‌صورت کامل استفاده کرد، چون `String` در field به نام `username` از `user1` به `user2` منتقل شده است. اگر برای هر دو field به نام `email` و `username` مقدارهای تازه‌ای از type به نام `String` می‌دادیم و فقط `active` و `sign_in_count` را از `user1` می‌گرفتیم، `user1` کاملاً معتبر می‌ماند. typeهای `active` و `sign_in_count`، trait به نام `Copy` را پیاده‌سازی می‌کنند. در این حالت، همان رفتاری را داریم که در [«گرفتن مقدار از collection با copy یا move»][copy]<!-- ignore --> توضیح دادیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-tuple-structs-without-named-fields-to-create-different-types"></a>

### ساخت typeهای متفاوت با tuple struct { #creating-different-types-with-tuple-structs }

Rust از _tuple struct_ هم پشتیبانی می‌کند. این شکل شبیه tuple است، اما نام struct به کل داده‌ها معنا می‌دهد. fieldها نام ندارند و فقط type آن‌ها را مشخص می‌کنیم. tuple struct وقتی مناسب است که بخواهید به کل tuple نام بدهید و آن را به type جداگانه‌ای تبدیل کنید، اما نام گذاشتن روی تک‌تک fieldها توضیح اضافی یا تکراری باشد.

برای تعریف tuple struct، اول keyword به نام `struct` و بعد نام struct را می‌نویسیم و typeها را در tuple می‌آوریم. اینجا دو tuple struct به نام‌های `Color` و `Point` را تعریف می‌کنیم و به کار می‌بریم.

<Listing file-name="src/main.rs">

```aquascope,interpreter
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);`[]`
}
```

</Listing>

مقدارهای `black` و `origin` typeهای متفاوتی دارند، چون از دو tuple struct متفاوت ساخته شده‌اند. هر struct یک type جداست، حتی اگر type مربوط به fieldهایش با struct دیگری یکی باشد. برای مثال، اگر parameter یک function از type به نام `Color` باشد، نمی‌توانید به آن `Point` بدهید، با اینکه هر دو سه مقدار `i32` دارند. در بقیهٔ موارد، instance یک tuple struct شبیه tuple است. می‌توانید آن را destructure کنید، یعنی مقدارهایش را جدا بگیرید. با نوشتن `.` و بعد index هم می‌توانید یک مقدار را بخوانید. هنگام destructuring یک tuple struct باید نام type را هم بیاورید. مثلاً با `let Point(x, y, z) = origin;` مقدارهای `origin` را در variableهای `x`، `y` و `z` می‌گذاریم.

<!-- Old headings. Do not remove or links may break. -->

<a id="unit-like-structs-without-any-fields"></a>

### تعریف unit-like struct { #defining-unit-like-structs }

می‌توانیم struct بدون field هم تعریف کنیم. به آن _unit-like struct_ می‌گوییم، چون رفتارش شبیه `()`، یعنی unit است که در بخش [«نوع tuple»][tuples]<!-- ignore --> دیدید. اگر لازم باشد یک trait را روی type پیاده‌سازی کنید، ولی داده‌ای برای نگهداری در خود type ندارید، این شکل به کارتان می‌آید. trait را در فصل ۱۰ بررسی می‌کنیم. این نمونه، یک unit struct به نام `AlwaysEqual` تعریف می‌کند و از آن instance می‌سازد.

```aquascope,interpreter
struct AlwaysEqual;

fn main() {
    let subject = AlwaysEqual;`[]`
}
```

برای تعریف `AlwaysEqual`، keyword به نام `struct`، نام دلخواه و بعد semicolon می‌آوریم. آکولاد یا پرانتز لازم نیست. برای ساختن یک instance در variable به نام `subject` هم فقط نام `AlwaysEqual` را می‌نویسیم. فرض کنید بعداً رفتاری برایش پیاده کنیم که هر instance از `AlwaysEqual` همیشه با هر instance از هر type دیگری برابر باشد. مثلاً شاید در یک test به نتیجه‌ای از پیش معلوم نیاز داشته باشیم. برای اجرای چنین رفتاری لازم نیست داده‌ای ذخیره کنیم. در فصل ۱۰ می‌بینید چطور trait تعریف کنید و آن را روی هر type، از جمله unit-like struct، پیاده‌سازی کنید.

> ### ownership داده‌های struct { #ownership-of-struct-data }
>
> برای تعریف struct به نام `User` در Listing 5-1، از type به نام `String`
> استفاده کردیم که ownership متن را دارد. اگر از string slice به‌شکل
> `&str` استفاده می‌کردیم، داده متعلق به جای دیگری بود. می‌خواهیم هر
> instance صاحب همهٔ داده‌هایش باشد. به این ترتیب، تا وقتی struct معتبر
> است، داده‌هایش هم معتبر می‌مانند.
>
> می‌شود در struct از reference به داده‌ای با owner دیگر هم استفاده کرد.
> برای این کار به _lifetime_ نیاز داریم که در فصل ۱۰ می‌بینید. lifetime
> تضمین می‌کند داده‌ای که struct به آن reference دارد، تا وقتی struct
> معتبر است، معتبر بماند. اگر مثل نمونهٔ *src/main.rs* بدون مشخص کردن
> lifetime یک reference را در struct نگه دارید، کد compile نمی‌شود.
>

> <Listing file-name="src/main.rs">
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore,does_not_compile
> struct User {
>     active: bool,
>     username: &str,
>     email: &str,
>     sign_in_count: u64,
> }
>
> fn main() {
>     let user1 = User {
>         active: true,
>         username: "someusername123",
>         email: "someone@example.com",
>         sign_in_count: 1,
>     };
> }
> ```
>
> </Listing>
>
> compiler خطا می‌دهد و می‌گوید که باید lifetime را مشخص کنیم.
>
> ```console
> $ cargo run
>    Compiling structs v0.1.0 (file:///projects/structs)
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:3:15
>   |
> 3 |     username: &str,
>   |               ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 ~     username: &'a str,
>   |
>
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:4:12
>   |
> 4 |     email: &str,
>   |            ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 |     username: &str,
> 4 ~     email: &'a str,
>   |
>
> For more information about this error, try `rustc --explain E0106`.
> error: could not compile `structs` (bin "structs") due to 2 previous errors
> ```
>
> در فصل ۱۰ یاد می‌گیریم چطور این خطاها را برطرف کنیم تا بتوانیم reference
> را در struct نگه داریم. فعلاً برای رفع این خطاها از typeهایی که ownership
> داده را دارند، مثل `String`، استفاده می‌کنیم.

### روش borrow کردن fieldهای struct { #borrowing-fields-of-a-struct }

همان‌طور که در بخش [«fieldهای متفاوت یک tuple»][differentfields] دیدیم، borrow checker زبان Rust permissionهای ownership را هم برای کل struct و هم برای هر field دنبال می‌کند. برای نمونه، اگر field به نام `x` را در ساختار `Point` به‌صورت mutable قرض بگیریم، هم `p` و هم `p.x` موقتاً permissionهایشان را از دست می‌دهند. `p.y` دست‌نخورده می‌ماند.

```aquascope,permissions,stepper,boundaries
#fn main() {
struct Point { x: i32, y: i32 }

let mut p = Point { x: 0, y: 0 };`(focus,paths:p)`
let x = &mut p.x;`(focus,paths:p)`
*x += 1;`(focus,paths:p)`
println!("{}, {}", p.x, p.y);
#}
```

در نتیجه، اگر تا وقتی `p.x` به‌شکل mutable در اختیار یک reference است بخواهیم از `p` استفاده کنیم، به این وضعیت می‌رسیم.

```aquascope,permissions,stepper,boundaries,shouldFail
struct Point { x: i32, y: i32 }

fn print_point(p: &Point) {
    println!("{}, {}", p.x, p.y);
}

fn main() {
    let mut p = Point { x: 0, y: 0 };`(focus,paths:p)`
    let x = &mut p.x;`(focus,paths:p)`
    print_point(&p);`{}`
    *x += 1;`(focus,paths:p)`
}
```

compiler برنامه را رد می‌کند و خطای زیر را نشان می‌دهد.

```text
error[E0502]: cannot borrow `p` as immutable because it is also borrowed as mutable
  --> test.rs:10:17
   |
9  |     let x = &mut p.x;
   |             -------- mutable borrow occurs here
10 |     print_point(&p);
   |                 ^^ immutable borrow occurs here
11 |     *x += 1;
   |     ------- mutable borrow later used here
```

به‌طور کلی، وقتی با خطای ownership در یک struct روبه‌رو می‌شوید، بررسی کنید دقیقاً کدام fieldها و با چه permissionهایی باید borrow شوند. محدودیت borrow checker را هم در نظر بگیرید. گاهی Rust بیش از تعداد fieldهایی که واقعاً borrow شده‌اند در نظر می‌گیرد.

{{#quiz ../quizzes/ch05-01-structs.toml}}

<!-- manual-regeneration
for the error above
after running update-rustc.sh:
pbcopy < listings/ch05-using-structs-to-structure-related-data/no-listing-02-reference-in-struct/output.txt
paste above
add `> ` before every line -->

[tuples]: ch03-02-data-types.html#the-tuple-type
[move]: ch04-01-what-is-ownership.html
[copy]: ch04-03-fixing-ownership-errors.html#fixing-an-unsafe-program-copying-vs-moving-out-of-a-collection
[differentfields]: ch04-03-fixing-ownership-errors.html#fixing-a-safe-program-mutating-different-tuple-fields
