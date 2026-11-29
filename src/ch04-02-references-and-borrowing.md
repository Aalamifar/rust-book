## reference و borrowing { #references-and-borrowing }

ownership، Box و move به ما کمک می‌کنند با heap امن کار کنیم. اما APIهایی که برای هر استفاده به move نیاز دارند، گاهی دست‌وپاگیرند. مثلاً فرض کنید می‌خواهید چند string را دو بار بخوانید.

```aquascope,interpreter,shouldFail,horizontal
fn main() {
    let m1 = String::from("Hello");
    let m2 = String::from("world");
    greet(m1, m2);`[]`
    let s = format!("{} {}", m1, m2);`[]` // Error: m1 and m2 are moved
}

fn greet(g1: String, g2: String) {
    println!("{} {}!", g1, g2);`[]`
}
```

در این نمونه، فراخوانی `greet` دادهٔ `m1` و `m2` را با move به parameterهای `greet` می‌دهد. هر دو string در پایان `greet` با drop آزاد می‌شوند و دیگر نمی‌توانیم در `main` از آن‌ها استفاده کنیم. خواندن دوبارهٔ آن‌ها، مثلاً در `format!(..)`، undefined behavior است. compiler زبان Rust برنامه را با همان خطای بخش قبل رد می‌کند.

```text
error[E0382]: borrow of moved value: `m1`
 --> test.rs:5:30
 (...rest of the error...)
```

این رفتار move گاهی کار را سخت می‌کند. برنامه‌ها اغلب به یک string بیش از یک بار نیاز دارند. یک راه این است که نسخهٔ دیگری از `greet` بنویسیم که ownership مربوط به stringها را برگرداند.

```aquascope,interpreter,horizontal
fn main() {
    let m1 = String::from("Hello");
    let m2 = String::from("world");`[]`
    let (m1_again, m2_again) = greet(m1, m2);
    let s = format!("{} {}", m1_again, m2_again);`[]`
}

fn greet(g1: String, g2: String) -> (String, String) {
    println!("{} {}!", g1, g2);
    (g1, g2)
}
```

این روش کد را طولانی می‌کند. Rust به کمک reference راه کوتاه‌تری برای خواندن و نوشتن بدون move دارد.

### دسترسی با reference بدون انتقال ownership { #references-are-non-owning-pointers }

یک **reference** نوعی pointer است که به ما اجازه می‌دهد به یک مقدار دسترسی داشته باشیم، در حالی که owner آن عوض نمی‌شود. در این نسخه از `greet`، استفاده از reference کد را ساده‌تر می‌کند.

```aquascope,interpreter,horizontal
fn main() {
    let m1 = String::from("Hello");
    let m2 = String::from("world");`[]`
    greet(&m1, &m2);`[]` // note the ampersands
    let s = format!("{} {}", m1, m2);
}

fn greet(g1: &String, g2: &String) { // note the ampersands
    `[]`println!("{} {}!", g1, g2);
}
```

expression به شکل `&m1` با operator به نام ampersand یک reference به `m1` می‌سازد. به این کار _borrowing_ می‌گوییم، یعنی دسترسی به مقدار را موقتاً می‌گیریم. type مربوط به parameter به نام `g1` در `greet` حالا `&String` است، یعنی reference به یک `String`.

<!-- At runtime, the references look like this:

<img src="img/experiment/ch04-02-stack1.jpg" class="center" width="350" /> -->

در L2 برای رسیدن از `g1` به string «Hello» دو قدم داریم. `g1` یک reference به `m1` روی stack است. خود `m1` یک String است و Box داخل آن به «Hello» روی heap اشاره می‌کند.

`m1`، owner دادهٔ «Hello» روی heap است. `g1` نه owner خود `m1` است و نه owner «Hello». در پایان `greet`، وقتی به L3 می‌رسیم، هیچ داده‌ای روی heap آزاد نشده و فقط frame مربوط به `greet` از stack برداشته شده است. این همان قاعدهٔ آزادسازی Box است. چون `g1` مسئول «Hello» نبود، Rust حافظهٔ «Hello» را به‌خاطر آن آزاد نکرد.

به referenceها **non-owning pointer** می‌گوییم، چون ownership داده‌ای را که به آن اشاره می‌کنند ندارند.

### دسترسی به داده با dereference { #dereferencing-a-pointer-accesses-its-data }

در مثال‌های Box و string هنوز ندیدیم Rust چطور یک pointer را تا داده‌اش دنبال می‌کند. مثلاً macro به نام `println!` هم برای مقدار `String` که ownership دارد کار می‌کرد و هم برای reference از type به نام `&String`. پشت این رفتار operator به نام **dereference** است. با نوشتن ستاره (`*`) به داده‌ای می‌رسیم که pointer به آن اشاره می‌کند. نمونهٔ زیر چند شکل استفاده را نشان می‌دهد.

```aquascope,interpreter
# fn main() {
let mut x: Box<i32> = Box::new(1);
let a: i32 = *x;         // *x reads the heap value, so a = 1
*x += 1;                 // *x on the left-side modifies the heap value,
                         //     so x points to the value 2

let r1: &Box<i32> = &x;  // r1 points to x on the stack
let b: i32 = **r1;       // two dereferences get us to the heap value

let r2: &i32 = &*x;      // r2 points to the heap value directly
let c: i32 = *r2;`[]`    // so only one dereference is needed to read it
# }
```

دقت کنید `r1` به `x` روی stack اشاره می‌کند، در حالی که `r2` به مقدار `2` روی heap اشاره دارد.

در کد Rust معمولاً operator مربوط به dereference را زیاد نمی‌بینید. Rust گاهی خودش reference یا dereference لازم را اضافه می‌کند، مثلاً وقتی با نقطه یک method را فراخوانی می‌کنید. این برنامه دو شیوهٔ هم‌ارز برای فراخوانی [`i32::abs`](https://doc.rust-lang.org/std/primitive.i32.html#method.abs) برای قدر مطلق و [`str::len`](https://doc.rust-lang.org/std/primitive.str.html#method.len) برای طول string نشان می‌دهد.

```rust,ignore
# fn main()  {
let x: Box<i32> = Box::new(-1);
let x_abs1 = i32::abs(*x); // explicit dereference
let x_abs2 = x.abs();      // implicit dereference
assert_eq!(x_abs1, x_abs2);

let r: &Box<i32> = &x;
let r_abs1 = i32::abs(**r); // explicit dereference (twice)
let r_abs2 = r.abs();       // implicit dereference (twice)
assert_eq!(r_abs1, r_abs2);

let s = String::from("Hello");
let s_len1 = str::len(&s); // explicit reference
let s_len2 = s.len();      // implicit reference
assert_eq!(s_len1, s_len2);
# }
```

در این مثال سه شکل از implicit conversion را می‌بینید.
1. function به نام `i32::abs` ورودی از type به نام `i32` می‌خواهد. برای فراخوانی آن با `Box<i32>`، می‌توانید Box را صریحاً مثل `i32::abs(*x)` dereference کنید. راه دیگر استفاده از syntax مربوط به method مثل `x.abs()` است، که در آن Rust خودش dereference را اضافه می‌کند. syntax نقطه‌ای شکل ساده‌تر همان فراخوانی function است.

2. implicit conversion برای چند لایه pointer هم کار می‌کند. مثلاً فراخوانی `abs` روی reference به یک Box به شکل `r: &Box<i32>`، دو dereference اضافه می‌کند.

3. تبدیل در جهت برعکس هم کار می‌کند. `str::len` یک reference از نوع `&str` می‌خواهد. اگر `len` را روی یک `String` فراخوانی کنید که ownership دارد، Rust خودش یک operator برای borrowing اضافه می‌کند. یک تبدیل دیگر هم از `String` به `str` انجام می‌شود.

در فصل‌های بعد دربارهٔ فراخوانی method و implicit conversion بیشتر می‌خوانیم. فعلاً همین‌قدر بدانید که این تبدیل‌ها در فراخوانی method و بعضی macroها، مثل `println`، اتفاق می‌افتند. هدف این است که بدانید Rust واقعاً چه می‌کند و رفتارش برایتان قابل‌پیش‌بینی باشد.

{{#quiz ../quizzes/ch04-02-references-sec1-basics.toml}}

### ترکیب aliasing و mutation { #rust-avoids-simultaneous-aliasing-and-mutation }

pointerها امکان **aliasing** را فراهم می‌کنند، یعنی چند variable می‌توانند به همان داده دسترسی داشته باشند. خود aliasing مشکلی ایجاد نمی‌کند. همراه شدن آن با **mutation**، یعنی تغییر دادن همان داده، می‌تواند خطرناک باشد. مثلاً یک variable ممکن است این‌طور روی دیگری اثر بگذارد.

- دادهٔ مشترک را آزاد کند و variable دیگر به حافظه‌ای اشاره کند که دیگر معتبر نیست.
- دادهٔ مشترک را تغییر دهد و شرطی را که variable دیگر در runtime روی آن حساب می‌کند برهم بزند.
- دادهٔ مشترک را هم‌زمان تغییر دهد و باعث data race شود، طوری که نتیجه برای variable دیگر قابل‌پیش‌بینی نباشد.

در مثال‌های بعد با ساختار دادهٔ vector کار می‌کنیم که با [`Vec`] شناخته می‌شود. طول array ثابت است. طول vector می‌تواند تغییر کند، چون عضوهایش روی heap هستند. برای مثال، [`Vec::push`] یک عضو به انتهای vector اضافه می‌کند.

```aquascope,interpreter,horizontal
#fn main() {
let mut v: Vec<i32> = vec![1, 2, 3];`[]`
v.push(4);`[]`
#}
```

macro به نام `vec!` با عضوهای بین کروشه‌ها یک vector می‌سازد. type مربوط به `v`، برابر `Vec<i32>` است. بخش `<i32>` می‌گوید عضوهای vector همگی type به نام `i32` دارند.

در پیاده‌سازی `v`، یک array با **capacity** مشخص روی heap تخصیص داده می‌شود. capacity یعنی چند عضو در فضای فعلی جا می‌گیرد. می‌توانیم داخل `Vec` را نگاه کنیم و این مقدار را ببینیم.

```aquascope,interpreter,horizontal,concreteTypes
#fn main() {
let mut v: Vec<i32> = vec![1, 2, 3];`[]`
#}
```

> **نکته** نماد دوربین دوچشمی در بالای نمودار، نمای جزئیات را در نمودار runtime باز و بسته می‌کند.

طول یا `len` برابر ۳ است و capacity یا `cap` هم ۳ است. فضای فعلی پر است. پس `push` باید روی heap فضای بزرگ‌تری بگیرد، همهٔ عضوها را به آنجا کپی کند و array قبلی را آزاد کند. در نمودار بالا ممکن است array به شکل `1 2 3 4` در جای دیگری از حافظه باشد و با نشانی array قبلی یعنی `1 2 3` فرق کند.

حالا این مثال را به memory safety ربط بدهیم. فرض کنید به دادهٔ یک vector روی heap یک reference گرفته‌ایم. با اجرای push، آن reference می‌تواند نامعتبر شود. شبیه‌سازی زیر این اتفاق را نشان می‌دهد.

```aquascope,interpreter,shouldFail,horizontal
#fn main() {
let mut v: Vec<i32> = vec![1, 2, 3];
let num: &i32 = &v[2];`[]`
v.push(4);`[]`
println!("Third element is {}", *num);`[]`
#}
```

در ابتدا `v` به array سه‌عضوی روی heap اشاره می‌کند. بعد، در L1، یک reference به عضو سوم می‌گیریم و در `num` می‌گذاریم. `v.push(4)` اندازهٔ `v` را عوض می‌کند. با این کار array قبلی آزاد می‌شود و array بزرگ‌تری جایش را می‌گیرد. `num` هنوز به جای قبلی اشاره می‌کند که دیگر معتبر نیست. بنابراین در L3، خواندن از راه `*num` حافظهٔ نامعتبر را می‌خواند و undefined behavior رخ می‌دهد.

اگر کلی‌تر نگاه کنیم، مشکل این است که از راه `num` به دادهٔ `v` دسترسی مشترک داریم و در همان زمان `v.push(4)` آن داده را تغییر می‌دهد. Rust برای پرهیز از این مشکل یک قاعدهٔ پایه دارد.

> **قاعدهٔ ایمنی pointer:** روی یک داده نباید هم‌زمان aliasing و mutation انجام شود.

داده می‌تواند alias داشته باشد یا تغییر کند. مشکل زمانی پیش می‌آید که هر دو هم‌زمان روی همان داده اتفاق بیفتند. مثلاً Rust برای Box که ownership دارد اجازهٔ aliasing نمی‌دهد. گذاشتن یک Box در variable دیگر باعث move می‌شود و variable قبلی دیگر معتبر نیست. برای دسترسی به دادهٔ owned فقط می‌شود از owner فعلی استفاده کرد.

reference خودش owner نیست. بنابراین برای رعایت قاعدهٔ ایمنی pointer به قواعد متفاوتی نیاز دارد. reference عمداً دسترسی موقت دیگری به همان داده ایجاد می‌کند. در ادامه می‌بینیم **borrow checker**، یعنی بخشی از compiler که استفاده از referenceها را بررسی می‌کند، چطور ایمنی آن‌ها را تضمین می‌کند.

### تغییر permission یک place هنگام borrowing { #references-change-permissions-on-places }

ایدهٔ borrow checker این است که هر variable برای کار با داده‌اش سه نوع **permission** دارد. permission یعنی compiler چه کاری را روی آن داده مجاز می‌داند.

- **Read** (@Perm{read}): می‌توان داده را در جای دیگری کپی کرد.
- **Write** (@Perm{write}): می‌توان داده را تغییر داد.
- **Own** (@Perm{own}): می‌توان روی داده move یا drop انجام داد.

این permissionها فقط در compiler وجود دارند. نشان می‌دهند compiler چطور برنامه را پیش از اجرا بررسی می‌کند و در runtime چیزی به برنامه اضافه نمی‌کنند.

یک variable به‌طور پیش‌فرض روی داده‌اش permissionهای read و own را دارد (@Perm{read}@Perm{own}). اگر آن را با `let mut` تعریف کنیم، permission مربوط به write را هم می‌گیرد (@Perm{write}). نکتهٔ اصلی این است که **reference می‌تواند این permissionها را موقتاً بگیرد.**

برای دیدن این رفتار، نسخهٔ امن همان برنامه را بررسی می‌کنیم. این بار `push` بعد از `println!` می‌آید. نمودار تازه نشان می‌دهد permissionها در هر خط چطور تغییر می‌کنند.

```aquascope,permissions,stepper
#fn main() {
let mut v: Vec<i32> = vec![1, 2, 3];
let num: &i32 = &v[2];
println!("Third element is {}", *num);
v.push(4);
#}
```

بیایید خط‌به‌خط جلو برویم.

1. بعد از `let mut v = (...)`، مقدار اولیهٔ `v` مشخص شده است (<i class="fa fa-arrow-turn-up"></i>). `v` permissionهای @Perm[gained]{read}@Perm[gained]{write}@Perm[gained]{own} را می‌گیرد. علامت جمع یعنی permission اضافه شده است.
2. بعد از `let num = &v[2]`، از راه `num` به بخشی از دادهٔ `v` **borrowing** کرده‌ایم (<i class="fa fa-arrow-right"></i>). سه تغییر رخ می‌دهد.
   - `v` permissionهای @Perm[lost]{write}@Perm[lost]{own} را از دست می‌دهد. خط مورب یعنی permission برداشته شده است. هنوز می‌شود `v` را خواند، اما نمی‌شود آن را تغییر داد یا روی آن move یا drop انجام داد.
   - `num` permissionهای @Perm{read}@Perm{own} را می‌گیرد. برای خود `num` نمی‌شود write کرد، چون با `let mut` تعریف نشده است. خط تیرهٔ <span class="perm write">‒</span> نبودن @Perm{write} را نشان می‌دهد.
   - place به شکل `*num`، permission مربوط به @Perm{read} را می‌گیرد.
3. بعد از `println!(...)` دیگر از `num` استفاده نمی‌شود، پس borrowing مربوط به `v` تمام می‌شود.
   - `v` دوباره permissionهای @Perm{write}@Perm{own} را می‌گیرد (<i class="fa fa-rotate-left"></i>).
   - `num` و `*num` همهٔ permissionهای خود را از دست می‌دهند (<i class="fa fa-arrow-turn-down"></i>).
4. بعد از `v.push(4)` دیگر از `v` استفاده نمی‌شود، پس همهٔ permissionهایش برداشته می‌شوند.

حالا دو نکتهٔ نمودار را دقیق‌تر ببینیم. چرا هم `num` را می‌بینید و هم `*num` را؟ چون کار با خود reference با دسترسی به داده از راه آن فرق دارد. مثلاً فرض کنید با `let mut` یک reference به عدد تعریف کرده باشیم.

```aquascope,permissions,stepper
#fn main() {
let x = 0;
let mut x_ref = &x;
# println!("{x_ref} {x}");
#}
```

`x_ref`، permission مربوط به @Perm{write} را دارد و `*x_ref` آن را ندارد. پس می‌توانیم یک reference دیگر به `x_ref` بدهیم، مثلاً `x_ref = &y`، اما نمی‌توانیم داده‌ای را که به آن اشاره می‌کند با چیزی مثل `*x_ref += 1` تغییر دهیم.

permission فقط برای variable نیست. روی هر **place** تعریف می‌شود. place چیزی است که می‌تواند سمت چپ assignment بیاید.

- variableی مثل `a`.
- dereference یک place، مثل `*a`.
- دسترسی به عضو array در یک place، مثل `a[0]`.
- field یک place، مثل `a.0` برای tuple یا `a.field` برای struct که در فصل بعد می‌بینید.
- ترکیبی از حالت‌های بالا، مثل `*((*a)[0].1)`.

چرا وقتی دیگر از یک place استفاده نمی‌کنیم، permissionهایش را از دست می‌دهد؟ چون بعضی permissionها را نمی‌توان هم‌زمان داشت. بعد از `num = &v[2]` تا وقتی `num` در استفاده است، نمی‌توانیم `v` را تغییر دهیم یا drop کنیم. می‌توانیم دوباره `num` را به کار ببریم. اگر یک `println!` دیگر به نمونه اضافه کنیم، برداشتن permissionهای `num` فقط یک خط عقب‌تر می‌افتد.

```aquascope,permissions,stepper
#fn main() {
let mut v: Vec<i32> = vec![1, 2, 3];
let num: &i32 = &v[2];
println!("Third element is {}", *num);
println!("Again, the third element is {}", *num);
v.push(4);
#}
```

مشکل زمانی پیش می‌آید که بخواهیم بعد از تغییر `v`، دوباره از `num` استفاده کنیم. حالا این حالت را دقیق‌تر می‌بینیم.

### تشخیص نقض permission با borrow checker { #the-borrow-checker-finds-permission-violations }

طبق قاعدهٔ ایمنی pointer، aliasing و mutation نباید هم‌زمان رخ دهند. permissionها کمک می‌کنند تا وقتی از چند مسیر به داده دسترسی داریم، نتوانیم آن را تغییر دهیم. با ساختن reference یا همان borrowing، داده موقتاً فقط خواندنی می‌شود. این وضعیت تا آخرین استفاده از reference ادامه دارد.

Rust در **borrow checker** از این permissionها استفاده می‌کند. این بخش compiler دنبال عملیات احتمالی ناامن با reference می‌گردد. به برنامهٔ قبلی برگردیم که `push` در آن reference را نامعتبر می‌کرد. این بار بخش تازه‌ای از نمودار permission را هم می‌بینیم.

```aquascope,permissions,boundaries,stepper,shouldFail
#fn main() {
let mut v: Vec<i32> = vec![1, 2, 3];
let num: &i32 = &v[2];`{}`
v.push(4);`{}`
println!("Third element is {}", *num);
#}
```

هر بار از یک place استفاده می‌کنیم، Rust بسته به نوع عملیات permission مشخصی انتظار دارد. مثلاً برای borrowing به شکل `&v[2]`، باید بتوانیم `v` را بخوانیم. به همین دلیل @Perm{read} بین operator به نام `&` و place به نام `v` دیده می‌شود. حرف توپر است، چون `v` در آن خط permission مربوط به read را دارد.

در مقابل، `v.push(4)` هم به read نیاز دارد و هم به write. در نمودار، @Perm{read} و @Perm{write} را کنار آن می‌بینید. ولی `num` از `v` borrowing کرده، پس `v` اجازهٔ write ندارد. علامت @Perm[missing]{write} توخالی است. یعنی این عملیات اجازهٔ write می‌خواهد و `v` آن را ندارد.

اگر بخواهید برنامه را compile کنید، compiler زبان Rust این خطا را نشان می‌دهد.

```text
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
 --> test.rs:4:1
  |
3 | let num: &i32 = &v[2];
  |                  - immutable borrow occurs here
4 | v.push(4);
  | ^^^^^^^^^ mutable borrow occurs here
5 | println!("Third element is {}", *num);
  |                                 ---- immutable borrow later used here
```

پیام خطا می‌گوید تا وقتی از `num` استفاده می‌کنیم، تغییر `v` مجاز نیست. دلیل اصلی این است که `push` می‌تواند `num` را نامعتبر کند. Rust این خطر برای memory safety را قبل از اجرا تشخیص می‌دهد.

### دسترسی انحصاری با mutable reference { #mutable-references-provide-unique-and-non-owning-access-to-data }

referenceهایی که تا اینجا دیدیم فقط خواندنی‌اند. به آن‌ها **immutable reference** یا **shared reference** می‌گوییم. می‌توانیم از چند reference به همان داده دسترسی داشته باشیم، ولی نمی‌توانیم آن داده را از این راه تغییر دهیم. گاهی هم لازم است بتوانیم داده را موقتاً تغییر دهیم، بدون اینکه روی آن move انجام دهیم.

برای این کار از **mutable reference** یا **unique reference** استفاده می‌کنیم. این مثال ساده تغییر permissionها را نشان می‌دهد.

```aquascope,permissions,stepper,boundaries
#fn main() {
let mut v: Vec<i32> = vec![1, 2, 3];
let num: &mut i32 = &mut v[2];
*num += 1;
println!("Third element is {}", *num);
println!("Vector is now {:?}", v);
#}
```

<blockquote><div style="margin-block-start: 1em; margin-block-end: 1em"><i>نکته</i> وقتی permissionهای مورد انتظار برای مثال مهم نیستند، آن‌ها را با نقطه‌هایی مثل <div class="permission-stack stack-size-2"><div class="perm read"><div class="small">•</div><div class="big">R</div></div><div class="perm write"><div class="small">•</div><div class="big">W</div></div></div> نشان می‌دهیم. برای دیدن حرف هر permission، نشانگر را روی دایره ببرید یا در صفحهٔ لمسی روی آن بزنید.</div></blockquote>

برای ساختن mutable reference از operator به نام `&mut` استفاده می‌کنیم. type مربوط به `num` به شکل `&mut i32` نوشته می‌شود. در مقایسه با immutable reference، دو تفاوت مهم در permissionها می‌بینیم.

1. وقتی `num` یک immutable reference بود، `v` هنوز @Perm{read} داشت. حالا که `num` یک mutable reference است، تا آخرین استفاده از آن، `v` _همهٔ_ permissionهایش را از دست می‌دهد.
2. قبلاً `*num` فقط @Perm{read} داشت. حالا که `num` یک mutable reference است، `*num` اجازهٔ @Perm{write} را هم می‌گیرد.

تفاوت اول دلیل _ایمنی_ mutable reference است. می‌توانیم داده را تغییر دهیم و هم‌زمان راه دیگری برای دسترسی به آن وجود ندارد. اگر از `v`، borrowing انجام دهیم، `v` موقتاً قابل استفاده نیست و نقش alias ندارد.

تفاوت دوم دلیل _کاربرد_ mutable reference است. از راه `*num` می‌توانیم مقدار `v[2]` را تغییر دهیم. مثلاً `*num += 1` همین کار را می‌کند. دقت کنید `*num` اجازهٔ @Perm{write} دارد و خود `num` ندارد. `num` خود mutable reference را نگه می‌دارد و نمی‌توانیم یک mutable reference دیگر به آن بدهیم.

می‌توانیم از یک mutable reference، موقتاً یک reference فقط‌خواندنی هم بگیریم.

```aquascope,permissions,stepper,boundaries
#fn main() {
let mut v: Vec<i32> = vec![1, 2, 3];
let num: &mut i32 = &mut v[2];`(focus,paths:*num)`
let num2: &i32 = &*num;`(focus,paths:*num)`
println!("{} {}", *num, *num2);
#}
```

> **نکته** تغییر permissionهایی را که برای مثال مهم نیستند پنهان می‌کنیم. برای دیدن مرحله‌های پنهان روی **»** و برای دیدن permissionهای پنهان در یک مرحله روی **● ● ●** بزنید.

در این برنامه borrowing به شکل `&*num` اجازهٔ @Perm{write} را از `*num` می‌گیرد، ولی @Perm{read} را باقی می‌گذارد. برای همین `println!(..)` می‌تواند هم `*num` را بخواند و هم `*num2` را.

### بازگشت permission در پایان lifetime یک reference { #permissions-are-returned-at-the-end-of-a-references-lifetime }

گفتیم reference تا وقتی در استفاده است permissionها را عوض می‌کند. به این بازهٔ استفاده، **lifetime** می‌گوییم. این بازه از جایی شروع می‌شود که reference ساخته می‌شود و تا آخرین استفادهٔ ممکن از آن ادامه دارد.

در این برنامه lifetime مربوط به `y` از `let y = &x` شروع می‌شود و با `let z = *y` به پایان می‌رسد.

```aquascope,permissions,stepper,boundaries
#fn main() {
let mut x = 1;
let y = &x;`(focus,paths:x)`
let z = *y;`(focus,paths:x)`
x += z;
#}
```

مثل قبل، اجازهٔ @Perm{write} بعد از پایان lifetime مربوط به `y` به `x` برمی‌گردد.

در مثال‌های قبلی، lifetime یک بخش پیوسته از کد بود. با ورود control flow همیشه این‌طور نیست. مثلاً این function اولین character یک vector از characterهای ASCII را به حرف بزرگ تبدیل می‌کند.

```aquascope,permissions,stepper,boundaries
fn ascii_capitalize(v: &mut Vec<char>) {
    let c = &v[0];`(focus,paths:*v)`
    if c.is_ascii_lowercase() {
        let up = c.to_ascii_uppercase();`(focus,paths:*v)`
        v[0] = up;
    } else {`(focus,paths:*v)`
        println!("Already capitalized: {:?}", v);
    }
}
```

در هر شاخهٔ if، lifetime مربوط به `c` فرق دارد. در شاخهٔ then، از `c` در expression به شکل `c.to_ascii_uppercase()` استفاده می‌شود. پس اجازهٔ @Perm{write} تا بعد از این خط به `*v` برنمی‌گردد.

در شاخهٔ else از `c` استفاده نمی‌شود. پس به‌محض ورود به else، اجازهٔ @Perm{write} به `*v` برمی‌گردد.

{{#quiz ../quizzes/ch04-02-references-sec2-perms.toml}}

### داده باید از همهٔ referenceهایش بیشتر عمر کند { #data-must-outlive-all-of-its-references }

در چارچوب قاعدهٔ ایمنی pointer، borrow checker تضمین می‌کند که **داده از همهٔ referenceهایش بیشتر عمر کند.** Rust این قاعده را به دو شیوه بررسی می‌کند. روش اول برای referenceهایی است که داخل scope یک function ساخته و کنار گذاشته می‌شوند. مثلاً فرض کنید بخواهیم یک string را drop کنیم در حالی که هنوز reference آن را داریم.

```aquascope,permissions,stepper,boundaries,shouldFail
#fn main() {
let s = String::from("Hello world");
let s_ref = &s;`(focus,rxpaths:s$)`
drop(s);`{}`
println!("{}", s_ref);
#}
```

Rust این خطا را با همان permissionهایی که دیدیم پیدا می‌کند. borrowing به شکل `&s`، اجازهٔ @Perm{own} را از `s` می‌گیرد. ولی `drop` به اجازهٔ @Perm{own} نیاز دارد، پس permission لازم را ندارد.

در این مثال Rust می‌داند `s_ref` تا کجا استفاده می‌شود. برای referenceهایی که ورودی یا خروجی یک function هستند، بررسی جداگانه‌ای لازم است. مثلاً این function امن یک reference به اولین عضو یک vector برمی‌گرداند.

```aquascope,permissions,boundaries,showFlows
fn first(strings: &Vec<String>) -> &String {
    let s_ref = &strings[0];
    s_ref`{}`
}
```

در این نمونه یک permission تازه داریم که **flow** نام دارد: @Perm{flow}. هر وقت expression از یک reference ورودی استفاده کند، مثل `&strings[0]`، یا یک reference را برگرداند، مثل `return s_ref`، compiler انتظار @Perm{flow} دارد.

برخلاف @Perm{read}@Perm{write}@Perm{own}، اجازهٔ @Perm{flow} در بدنهٔ function تغییر نمی‌کند. reference هنگامی اجازهٔ @Perm{flow} دارد که بتوان از آن در یک expression مشخص استفاده کرد. به این کار _flow_ می‌گوییم. فرض کنید `first` را به `first_or` تغییر دهیم و یک parameter به نام `default` اضافه کنیم.

```aquascope,permissions,boundaries,showFlows,shouldFail
fn first_or<'a, 'b, 'c>(strings: &'a Vec<String>, default: &'b String) -> &'c String {
    if strings.len() > 0 {
        &strings[0]`{}`
    } else {
        default`{}`
    }
}
```

function دیگر compile نمی‌شود، چون expressionهای `&strings[0]` و `default` برای برگردانده شدن اجازهٔ @Perm{flow} را ندارند. ولی چرا؟ Rust این خطا را نشان می‌دهد.

```text
error[E0106]: missing lifetime specifier
 --> test.rs:1:57
  |
1 | fn first_or(strings: &Vec<String>, default: &String) -> &String {
  |                      ------------           -------     ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `strings` or `default`
```

پیام «missing lifetime specifier» در نگاه اول چندان روشن نیست. بخش help سرنخ می‌دهد. اگر Rust فقط به function signature نگاه کند، نمی‌تواند بفهمد خروجی `&String` به `strings` اشاره دارد یا `default`. برای دیدن اهمیت این تفاوت، فرض کنید `first_or` را این‌طور به کار ببریم.

```rust,ignore
fn main() {
    let strings = vec![];
    let default = String::from("default");
    let s = first_or(&strings, &default);
    drop(default);
    println!("{}", s);
}
```

اگر `first_or` اجازه بدهد `default` به مقدار بازگشتی برسد، برنامه ناامن است. مثل نمونهٔ قبل، `drop` می‌تواند `s` را نامعتبر کند. Rust فقط وقتی اجازهٔ compile می‌دهد که مطمئن باشد `default` نمی‌تواند وارد مقدار بازگشتی شود.

برای مشخص کردن اینکه `default` می‌تواند برگردانده شود یا نه، Rust سازوکاری به نام _lifetime parameter_ دارد. در بخش ۱۰.۳، [«بررسی اعتبار referenceها با lifetime»](ch10-03-lifetime-syntax.html)، این قابلیت را یاد می‌گیریم. فعلاً دو نکته کافی است. Rust با referenceهای ورودی و خروجی یک function مثل referenceهای داخل بدنه رفتار نمی‌کند. برای بررسی ایمنی ورودی و خروجی، permission جداگانهٔ @Perm{flow} را به کار می‌برد.

برای دیدن @Perm{flow} در موقعیتی دیگر، فرض کنید بخواهید از یک function، reference به variable روی stack برگردانید.

```aquascope,permissions,boundaries,showFlows,shouldFail
fn return_a_string() -> &String {
    let s = String::from("Hello world");
    let s_ref = &s;
    s_ref`{}`
}
```

این برنامه ناامن است، چون با پایان `return_a_string`، مرجع `&s` نامعتبر می‌شود. Rust برنامه را با خطای مشابه `missing lifetime specifier` رد می‌کند. حالا می‌دانید این پیام یعنی `s_ref`، permission لازم برای flow را ندارد.

{{#quiz ../quizzes/ch04-02-references-sec3-safety.toml}}

### جمع‌بندی { #summary }

reference به ما اجازه می‌دهد داده را بخوانیم یا تغییر دهیم، بدون اینکه ownership آن را بگیریم. reference را با borrowing (`&` یا `&mut`) می‌سازیم و با dereference (`*`) به داده می‌رسیم. Rust گاهی این کارها را خودش اضافه می‌کند.

استفادهٔ اشتباه از reference آسان است. borrow checker با این قواعد بررسی می‌کند که استفاده از reference امن باشد.

- هر variable می‌تواند دادهٔ خود را بخواند و ownership آن را داشته باشد. بسته به تعریفش می‌تواند اجازهٔ تغییر دادن داده را هم داشته باشد.
- ساختن reference، permissionها را از place مربوط به داده به reference منتقل می‌کند.
- در پایان lifetime یک reference، permissionها برمی‌گردند.
- داده باید از همهٔ referenceهایی که به آن اشاره می‌کنند بیشتر عمر کند.

در این بخش محدودیت‌های زیادی دیدید. همین قواعد از ویژگی‌های مهم Rust پشتیبانی می‌کنند: می‌توانید از pointer بدون garbage collection استفاده کنید و همچنان از undefined behavior دور بمانید. فهم این قاعده‌ها خواندن پیام‌های compiler را در ادامه آسان‌تر می‌کند.

[`String::push_str`]: https://doc.rust-lang.org/std/string/struct.String.html#method.push_str
[`Vec`]: https://doc.rust-lang.org/std/vec/struct.Vec.html
[`Vec::push`]: https://doc.rust-lang.org/std/vec/struct.Vec.html#method.push
