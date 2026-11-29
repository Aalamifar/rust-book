## رفع خطاهای ownership { #fixing-ownership-errors }

رفع خطاهای ownership یکی از مهارت‌های پایه در Rust است. وقتی borrow checker کدتان را رد می‌کند، چه کار می‌کنید؟ چند خطای رایج را با مثال بررسی می‌کنیم. در هر مثال، اول functionی را می‌بینیم که compiler رد کرده، بعد دلیل خطا و چند راه رفع آن را مرور می‌کنیم.

سؤال مشترک این است که function واقعاً ناامن است یا نه. Rust برنامهٔ ناامن را رد می‌کند.[^safe-subset] اما گاهی یک برنامهٔ امن هم از بررسی compiler عبور نمی‌کند. مثال‌ها نشان می‌دهند در هر دو وضعیت چطور مشکل را برطرف کنید.

<!-- The last two sections have shown how a Rust program can be **unsafe** if it triggers undefined behavior. The ownership guarantee is that Rust will reject all unsafe programs. However, Rust will also reject *some* safe programs. Fixing an ownership error will depend on whether your program is *actually* safe or unsafe. -->

### رفع برنامهٔ ناامن: برگرداندن reference به stack { #fixing-an-unsafe-program-returning-a-reference-to-the-stack }

نمونهٔ اول، برگرداندن reference به stack است. در بخش [«داده باید از همهٔ referenceهایش بیشتر عمر کند»](ch04-02-references-and-borrowing.html#data-must-outlive-all-of-its-references) این function را دیدیم.

```rust,ignore,does_not_compile
fn return_a_string() -> &String {
    let s = String::from("Hello world");
    &s
}
```

برای درست کردن function، اول بپرسید **چرا این برنامه ناامن است؟** مسئله lifetime داده‌ای است که reference به آن اشاره می‌کند. اگر می‌خواهید reference یک string را جایی بفرستید، خود string باید تا آخرین استفاده از آن معتبر بماند.

بسته به موقعیت، چهار راه برای کنترل lifetime آن string داریم. یک راه این است که ownership را از function بیرون ببریم و `&String` را به `String` تغییر دهیم.

```rust
fn return_a_string() -> String {
    let s = String::from("Hello world");
    s
}
```

راه دیگر، برگرداندن یک string literal است که تا پایان برنامه معتبر می‌ماند. `'static` همین را نشان می‌دهد. این راه وقتی مناسب است که قرار نیست string را تغییر دهیم و به تخصیص حافظه روی heap نیازی نداریم.

```rust
fn return_a_string() -> &'static str {
    "Hello world"    
}
```

می‌توانیم با garbage collection، بخشی از مدیریت lifetime را به runtime بسپاریم. برای این کار مثلاً یک [reference-counted pointer][rc] به کار می‌آید.

```rust
use std::rc::Rc;
fn return_a_string() -> Rc<String> {
    let s = Rc::new(String::from("Hello world"));
    Rc::clone(&s)
}
```

در بخش ۱۵.۴، [«`Rc<T>`، یک smart pointer با reference counting»](ch15-04-rc.html)، این روش را دقیق‌تر می‌بینید. خلاصه اینکه `Rc::clone` فقط از pointer به `s` نسخهٔ دیگری می‌سازد و خود داده را کپی نمی‌کند. در runtime، وقتی آخرین `Rc` که به داده اشاره می‌کند drop شود، حافظهٔ داده آزاد می‌شود.

راه دیگر این است که کد فراخواننده با یک mutable reference جایی برای نوشتن string به function بدهد.

```rust
fn return_a_string(output: &mut String) {
    output.replace_range(.., "Hello world");
}
```

در این روش، ایجاد فضای لازم برای string بر عهدهٔ فراخواننده است. کد کمی طولانی‌تر می‌شود، اما اگر فراخواننده لازم داشته باشد زمان تخصیص حافظه را خودش کنترل کند، می‌تواند با حافظه بهتر کار کند.

انتخاب مناسب به نیاز برنامه بستگی دارد. مهم این است که دلیل اصلی خطای ownership را بشناسید. string باید تا چه زمانی معتبر بماند؟ مسئول آزاد کردن حافظه چه کسی است؟ وقتی جواب این سؤال‌ها روشن باشد، می‌توانید API را بر همان اساس تغییر دهید.

### رفع برنامهٔ ناامن: نبود permission لازم { #fixing-an-unsafe-program-not-enough-permissions }

یک خطای رایج دیگر، تلاش برای تغییر دادهٔ فقط‌خواندنی یا drop کردن داده از راه reference است. فرض کنید می‌خواهیم function به نام `stringify_name_with_title` را بنویسیم. این function از یک vector شامل بخش‌های نام، نام کامل فرد را همراه با یک عنوان می‌سازد.

```aquascope,permissions,stepper,boundaries,shouldFail
fn stringify_name_with_title(name: &Vec<String>) -> String {
    name.push(String::from("Esq."));`{}`
    let full = name.join(" ");
    full
}

// ideally: ["Ferris", "Jr."] => "Ferris Jr. Esq."
```

borrow checker برنامه را رد می‌کند، چون `name` یک immutable reference است و `name.push(..)` به @Perm{write} نیاز دارد. برنامه ناامن است چون ممکن است `push`، referenceهای دیگری را که بیرون از `stringify_name_with_title` به دادهٔ `name` اشاره می‌کنند نامعتبر کند.

```aquascope,interpreter,shouldFail,horizontal
#fn stringify_name_with_title(name: &Vec<String>) -> String {
#    name.push(String::from("Esq."));
#    let full = name.join(" ");
#    full
#}
fn main() {
    let name = vec![String::from("Ferris")];
    let first = &name[0];`[]`
    stringify_name_with_title(&name);`[]`
    println!("{}", first);`[]`
}
```

در این مثال قبل از فراخوانی `stringify_name_with_title`، یک reference به `name[0]` به نام `first` می‌سازیم. `name.push(..)` می‌تواند محتوای `name` را به حافظهٔ تازه منتقل کند. در این حالت `first` نامعتبر می‌شود و `println` از حافظه‌ای می‌خواند که آزاد شده است.

چطور این API را درست کنیم؟ یک راه ساده این است که type مربوط به `name` را از `&Vec<String>` به `&mut Vec<String>` تغییر دهیم.

```rust,ignore
fn stringify_name_with_title(name: &mut Vec<String>) -> String {
    name.push(String::from("Esq."));
    let full = name.join(" ");
    full
}
```

اما این راه برای این API مناسب نیست. **function بهتر است ورودی را تغییر ندهد، مگر اینکه فراخواننده انتظار تغییر داشته باشد.** کسی که `stringify_name_with_title` را فراخوانی می‌کند، احتمالاً انتظار ندارد vector اصلی‌اش تغییر کند. نامی مثل `add_title_to_name` این رفتار را القا می‌کند، ولی function ما فقط قرار است یک string بسازد.

راه دیگر گرفتن ownership از `name` است. برای این کار `&Vec<String>` را به `Vec<String>` تغییر می‌دهیم.

```rust,ignore
fn stringify_name_with_title(mut name: Vec<String>) -> String {
    name.push(String::from("Esq."));
    let full = name.join(" ");
    full
}
```

این روش هم نسبت به کاری که function انجام می‌دهد محدودیت زیادی دارد. **در Rust، functionها به‌ندرت ownership ساختارهایی مثل `Vec` و `String` را می‌گیرند که خودشان مالک داده روی heap هستند.** با این نسخه از `stringify_name_with_title`، فراخواننده دیگر نمی‌تواند از ورودی `name` استفاده کند. در ابتدای بخش [«reference و borrowing»](ch04-02-references-and-borrowing.html) دیدیم چرا این رفتار مفید نیست.

انتخاب `&Vec` را نگه می‌داریم و به‌جای type، بدنهٔ function را عوض می‌کنیم. چند راه با مصرف حافظهٔ متفاوت داریم. یکی این است که از ورودی `name` یک clone بگیریم.

```rust,ignore
fn stringify_name_with_title(name: &Vec<String>) -> String {
    let mut name_clone = name.clone();
    name_clone.push(String::from("Esq."));
    let full = name_clone.join(" ");
    full
}
```

با clone گرفتن از `name`، می‌توانیم نسخهٔ محلی vector را تغییر دهیم. اما این روش همهٔ stringهای ورودی را کپی می‌کند. برای جلوگیری از کپی اضافه، می‌توانیم عنوان را در آخر به string اضافه کنیم.

```rust,ignore
fn stringify_name_with_title(name: &Vec<String>) -> String {
    let mut full = name.join(" ");
    full.push_str(" Esq.");
    full
}
```

این روش کار می‌کند، چون [`slice::join`] خودش دادهٔ `name` را در string به نام `full` کپی می‌کند.

در کل، برای هر function در Rust باید به‌اندازهٔ نیازش permission بخواهیم. در این مثال فقط اجازهٔ read روی `name` کافی است.

{{#quiz ../quizzes/ch04-03-fixing-ownership-errors-sec1-idioms.toml}}

### رفع برنامهٔ ناامن: aliasing و mutation روی ساختار داده { #fixing-an-unsafe-program-aliasing-and-mutating-a-data-structure }

یک کار ناامن دیگر استفاده از reference به داده‌ای روی heap است که از یک مسیر دیگر آزاد می‌شود. در این نمونه، یک function به بلندترین string در vector یک reference می‌گیرد و هم‌زمان خود vector را تغییر می‌دهد.

```aquascope,permissions,stepper,boundaries,shouldFail
fn add_big_strings(dst: &mut Vec<String>, src: &[String]) {`(focus,paths:*dst)`
    let largest: &String = 
      dst.iter().max_by_key(|s| s.len()).unwrap();`(focus,paths:*dst)`
    for s in src {
        if s.len() > largest.len() {
            dst.push(s.clone());`{}`
        }
    }
}
```

> **نکته** مثال با [iterator][iterators] و [closure][closures]، reference به بلندترین string را در چند خط پیدا می‌کند. در فصل‌های بعد با این دو قابلیت آشنا می‌شوید. فعلاً همین‌قدر بدانید که این قسمت، بلندترین string را پیدا می‌کند.

borrow checker برنامه را رد می‌کند. `let largest = ..` اجازهٔ @Perm{write} را از `dst` می‌گیرد، اما `dst.push(..)` به @Perm{write} نیاز دارد. **چرا برنامه ناامن است؟** چون `dst.push(..)` می‌تواند حافظهٔ قبلی `dst` را آزاد کند و reference به نام `largest` را نامعتبر کند.

برای رفع مشکل، باید lifetime مربوط به `largest` را کوتاه کنیم تا به `dst.push(..)` نرسد. یک راه این است که از `largest` یک clone بگیریم.

```rust
fn add_big_strings(dst: &mut Vec<String>, src: &[String]) {
    let largest: String = dst.iter().max_by_key(|s| s.len()).unwrap().clone();
    for s in src {
        if s.len() > largest.len() {
            dst.push(s.clone());
        }
    }
}
```

تخصیص حافظهٔ تازه و کپی کردن دادهٔ string ممکن است کارایی را کم کند.

راه دیگر این است که اول همهٔ طول‌ها را مقایسه کنیم و بعد `dst` را تغییر دهیم.

```rust
fn add_big_strings(dst: &mut Vec<String>, src: &[String]) {
    let largest: &String = dst.iter().max_by_key(|s| s.len()).unwrap();
    let to_add: Vec<String> = 
        src.iter().filter(|s| s.len() > largest.len()).cloned().collect();
    dst.extend(to_add);
}
```

این راه هم برای تخصیص حافظهٔ vector به نام `to_add` هزینه دارد.

راه آخر این است که فقط طول `largest` را کپی کنیم. برای این مسئله خود string لازم نیست. این روش هم با شیوهٔ معمول Rust سازگار است و هم سربار کمتری دارد.

```rust
fn add_big_strings(dst: &mut Vec<String>, src: &[String]) {
    let largest_len: usize = dst.iter().max_by_key(|s| s.len()).unwrap().len();
    for s in src {
        if s.len() > largest_len {
            dst.push(s.clone());
        }
    }
}
```

ایدهٔ مشترک هر سه راه این است که نتیجهٔ لازم را پیش از mutation بگیریم تا lifetime مربوط به borrowing از `dst` با تغییر خود `dst` هم‌پوشانی نداشته باشد.

### رفع برنامهٔ ناامن: تفاوت copy و move از collection { #fixing-an-unsafe-program-copying-vs-moving-out-of-a-collection }

وقتی می‌خواهید داده‌ای را از یک collection مثل vector بردارید، فرق copy و move مهم می‌شود. این برنامهٔ امن عددی را از vector کپی می‌کند.

```aquascope,permissions,stepper,boundaries
#fn main() {
let v: Vec<i32> = vec![0, 1, 2];
let n_ref: &i32 = &v[0];`(focus,paths:*n_ref)`
let n: i32 = *n_ref;`{}`
#}
```

برای dereference به‌شکل `*n_ref` فقط اجازهٔ @Perm{read} لازم است که `*n_ref` دارد. اگر type عضوهای vector را از `i32` به `String` تغییر دهیم، دیگر permission لازم برای همین کار را نداریم.

```aquascope,permissions,stepper,boundaries,shouldFail
#fn main() {
let v: Vec<String> = 
  vec![String::from("Hello world")];
let s_ref: &String = &v[0];`(focus,paths:*s_ref)`
let s: String = *s_ref;`[]``{}`
#}
```

برنامهٔ اول compile می‌شود و برنامهٔ دوم با این خطا رد می‌شود.

```text
error[E0507]: cannot move out of `*s_ref` which is behind a shared reference
 --> test.rs:4:9
  |
4 | let s = *s_ref;
  |         ^^^^^^
  |         |
  |         move occurs because `*s_ref` has type `String`, which does not implement the `Copy` trait
```

مالک string «Hello world»، vector به نام `v` است. با dereference کردن `s_ref`، برنامه می‌خواهد ownership مربوط به string را از vector بگیرد. reference یک non-owning pointer است، پس نمی‌توان از راه آن ownership را گرفت. به همین دلیل Rust خطای «cannot move out of \[...\] a shared reference» را نشان می‌دهد.

چرا این کد ناامن است؟ می‌توانیم برنامهٔ ردشده را شبیه‌سازی کنیم تا مشکل را ببینیم.

```aquascope,interpreter,shouldFail,horizontal
#fn main() {
let v: Vec<String> = 
  vec![String::from("Hello world")];
let s_ref: &String = &v[0];`(focus,paths:*s_ref)`
let s: String = *s_ref;`[]``{}`

// These drops are normally implicit, but we've added them for clarity.
drop(s);`[]`
drop(v);`[]`
#}
```

اینجا **double-free** اتفاق می‌افتد، یعنی یک قسمت از حافظه دو بار آزاد می‌شود. بعد از `let s = *s_ref`، هم `v` و هم `s` خود را owner متن «Hello world» می‌دانند. با drop شدن `s`، حافظهٔ string آزاد می‌شود. بعد `v` هم drop می‌شود و آزادسازی دوبارهٔ همان حافظه باعث undefined behavior می‌شود.

> **نکته** بعد از `s = *s_ref` حتی نیازی به استفاده از `v` یا `s` نیست تا double-free رخ دهد. اگر move از راه `s_ref` مجاز بود، undefined behavior در زمان drop شدن داده اتفاق می‌افتاد.

وقتی اعضای vector، type به نام `i32` دارند، با این مشکل روبه‌رو نمی‌شویم. کپی کردن `String` می‌تواند فقط pointer به heap را کپی کند. این مسئله برای `i32` وجود ندارد. در اصطلاح Rust، type به نام `i32`، trait به نام `Copy` را پیاده‌سازی می‌کند و `String` آن را پیاده‌سازی نمی‌کند. در فصل دیگری دربارهٔ trait می‌خوانید.

در مجموع، **مقداری که خودش owner داده روی heap نیست، در موارد زیر بدون move کپی می‌شود.**

* مقدار `i32`، owner داده روی heap نیست و **می‌توان** آن را بدون move کپی کرد.
* مقدار `String`، owner داده روی heap است و با assignment از آن **move** می‌گیریم.
* مقدار `&String`، owner داده روی heap نیست و **می‌توان** آن را بدون move کپی کرد.

> **نکته** mutable reference از استثناهای این قاعده است. برای مثال، `&mut i32` از typeهایی نیست که `Copy` دارند. اگر چنین کدی بنویسید:
> ```rust,ignore
> let mut n = 0;
> let a = &mut n;
> let b = a;
> ```
> بعد از assignment به `b`، دیگر نمی‌توانید از `a` استفاده کنید. این محدودیت جلوی استفادهٔ هم‌زمان از دو mutable reference به همان داده را می‌گیرد.

اگر vector ما عضوی از type بدون `Copy` مثل `String` داشته باشد، چطور امن به عضو دسترسی پیدا کنیم؟ چند راه داریم. اول اینکه یک immutable reference بگیریم و ownership را همان‌جا نگه داریم.

```rust,ignore
# fn main() {
let v: Vec<String> = vec![String::from("Hello world")];
let s_ref: &String = &v[0];
println!("{s_ref}!");
# }
```

اگر لازم دارید owner یک نسخه از string شوید و vector هم تغییر نکند، از داده clone بگیرید.

```rust,ignore
# fn main() {
let v: Vec<String> = vec![String::from("Hello world")];
let mut s: String = v[0].clone();
s.push('!');
println!("{s}");
# }
```

در نهایت، با methodی مثل [`Vec::remove`] می‌توانید string را از vector بیرون بیاورید و ownership آن را بگیرید.

```rust,ignore
# fn main() {
let mut v: Vec<String> = vec![String::from("Hello world")];
let mut s: String = v.remove(0);
s.push('!');
println!("{s}");
assert!(v.len() == 0);
# }
```

### رفع برنامهٔ امن: تغییر fieldهای جداگانهٔ tuple { #fixing-a-safe-program-mutating-different-tuple-fields }

تا اینجا مثال‌هایی دیدیم که ناامن بودند. گاهی Rust برنامهٔ امن را هم رد می‌کند. Rust معمولاً permissionها را جداگانه برای بخش‌های کوچک یک ساختار دنبال می‌کند، ولی همیشه نمی‌تواند دو place مختلف را از هم تشخیص دهد.
⏎ ابتدا نمونه‌ای را می‌بینیم که borrow checker می‌پذیرد. این برنامه نشان می‌دهد چطور می‌توانیم از یک field در tuple، borrowing بگیریم و در همان زمان field دیگری از همان tuple را تغییر دهیم.

```aquascope,permissions,stepper,boundaries
#fn main() {
let mut name = (
    String::from("Ferris"), 
    String::from("Rustacean")
);`(focus,paths:name)`
let first = &name.0;`(focus,paths:name)`
name.1.push_str(", Esq.");`{}`
println!("{first} {}", name.1);
#}
```

دستور `let first = &name.0` یک reference به `name.0` می‌سازد. با این کار permissionهای @Perm{write}@Perm{own} از `name.0` برداشته می‌شوند و کل `name` هم اجازهٔ @Perm{write}@Perm{own} را از دست می‌دهد. مثلاً در آن زمان نمی‌توان `name` را به functionی داد که یک مقدار از type به شکل `(String, String)` می‌گیرد. ولی `name.1` هنوز اجازهٔ @Perm{write} دارد، پس `name.1.push_str(...)` مجاز است.

Rust همیشه نمی‌فهمد از کدام place دقیق borrowing گرفته‌ایم. مثلاً فرض کنید expression به شکل `&name.0` را به functionی به نام `get_first` ببریم. بعد از `get_first(&name)`، compiler دیگر permission مربوط به @Perm{write} را روی `name.1` نمی‌دهد.

```aquascope,permissions,stepper,boundaries,shouldFail
fn get_first(name: &(String, String)) -> &String {
    &name.0
}

fn main() {
    let mut name = (
        String::from("Ferris"), 
        String::from("Rustacean")
    );
    let first = get_first(&name);`(focus,paths:name)`
    name.1.push_str(", Esq.");`{}`
    println!("{first} {}", name.1);
}
```

حالا `name.1.push_str(..)` دیگر مجاز نیست. Rust این خطا را نشان می‌دهد.

```text
error[E0502]: cannot borrow `name.1` as mutable because it is also borrowed as immutable
  --> test.rs:11:5
   |
10 |     let first = get_first(&name);
   |                           ----- immutable borrow occurs here
11 |     name.1.push_str(", Esq.");
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^ mutable borrow occurs here
12 |     println!("{first} {}", name.1);
   |                ----- immutable borrow later used here
```

عجیب به نظر می‌رسد. قبل از این تغییر، برنامه امن بود و رفتار آن در runtime هم تفاوت مهمی نکرده است. پس چه فرقی می‌کند `&name.0` داخل یک function باشد؟

وقتی Rust می‌خواهد تعیین کند `get_first(&name)` از چه داده‌ای borrowing می‌گیرد، به پیاده‌سازی `get_first` نگاه نمی‌کند. فقط type signature را می‌بیند که می‌گوید از _یکی از_ مقدارهای `String` در ورودی borrowing می‌گیریم. برای احتیاط فرض می‌کند هم `name.0` و هم `name.1` در borrowing هستند و اجازهٔ write و own را از هر دو می‌گیرد.

نکتهٔ اصلی این است که **برنامهٔ بالا امن است** و undefined behavior ندارد. شاید نسخه‌ای از Rust در آینده آن را بپذیرد. فعلاً می‌توانیم expression به‌شکل `&name.0` را مثل نمونهٔ اول همان‌جا بنویسیم. راه دیگر سپردن borrow checking به runtime با [cellها][cells] است که در فصل‌های بعد می‌بینید.

### رفع برنامهٔ امن: تغییر عضوهای جداگانهٔ array { #fixing-a-safe-program-mutating-different-array-elements }

برای borrowing از عضوهای array هم مسئلهٔ مشابهی پیش می‌آید. در نمونهٔ زیر ببینید گرفتن یک mutable reference روی کدام placeها اثر می‌گذارد.

```aquascope,permissions,stepper,boundaries
#fn main() {
let mut a = [0, 1, 2, 3];
let x = &mut a[1];`(focus,paths:a[_])`
*x += 1;`(focus,paths:a[_])`
println!("{a:?}");
#}
```

borrow checker در Rust برای `a[0]`، `a[1]` و بقیهٔ indexها، place جداگانه نمی‌سازد. همهٔ indexهای `a` را با یک place به‌شکل `a[_]` نشان می‌دهد. دلیلش این است که Rust همیشه نمی‌تواند مقدار index را تعیین کند. مثلاً این حالت پیچیده‌تر را در نظر بگیرید.

```rust,ignore
let idx = a_complex_function();
let x = &mut a[idx];
```

مقدار `idx` چیست؟ Rust آن را حدس نمی‌زند و فرض می‌کند هر indexی می‌تواند باشد. حالا فرض کنید بخواهیم از یک index بخوانیم و هم‌زمان روی index دیگری بنویسیم.

```aquascope,permissions,boundaries,stepper,shouldFail
#fn main() {
let mut a = [0, 1, 2, 3];
let x = &mut a[1];`(focus,paths:a[_])`
let y = &a[2];`{}`
*x += *y;
#}
```

Rust برنامه را رد می‌کند، چون `a`، اجازهٔ read خود را به `x` داده است. پیام compiler همین موضوع را توضیح می‌دهد.

```text
error[E0502]: cannot borrow `a[_]` as immutable because it is also borrowed as mutable
 --> test.rs:4:9
  |
3 | let x = &mut a[1];
  |         --------- mutable borrow occurs here
4 | let y = &a[2];
  |         ^^^^^ immutable borrow occurs here
5 | *x += *y;
  | -------- mutable borrow later used here
```

<!-- However, Rust will reject this program because `a` gave its read permission to `x`. -->

**این برنامه هم امن است.** برای چنین موقعیت‌هایی معمولاً functionی در standard library هست که کار را به شکل قابل‌قبول برای borrow checker انجام می‌دهد. مثلاً می‌توانیم از [`slice::split_at_mut`][split_at_mut] استفاده کنیم.

```rust,ignore
# fn main() {
let mut a = [0, 1, 2, 3];
let (a_l, a_r) = a.split_at_mut(2);
let x = &mut a_l[1];
let y = &a_r[0];
*x += *y;
# }
```

ممکن است بپرسید `split_at_mut` چطور پیاده‌سازی شده است. در بعضی libraryهای Rust، به‌خصوص در typeهای پایه مثل `Vec` یا `slice`، به **blockهای `unsafe`** برمی‌خورید. در یک block از نوع `unsafe` می‌توان از raw pointer استفاده کرد. borrow checker ایمنی این pointerها را بررسی نمی‌کند. برای نمونه، می‌توانیم کارمان را با چنین blockی انجام دهیم.

```rust,ignore
# fn main() {
let mut a = [0, 1, 2, 3];
let x = &mut a[1] as *mut i32;
let y = &a[2] as *const i32;
unsafe { *x += *y; } // DO NOT DO THIS unless you know what you're doing!
# }
```

گاهی برای اجرای الگویی که borrow checker نمی‌تواند ایمنی آن را بررسی کند، کد unsafe لازم است. اگر borrow checker برنامه‌ای را رد کرد که فکر می‌کنید در واقع امن است، ببینید آیا functionی از standard library، مثل `split_at_mut`، وجود دارد که کار را برایتان انجام دهد. در [فصل ۲۰][unsafe] دربارهٔ unsafe بیشتر می‌خوانید. فعلاً بدانید Rust بعضی الگوها را با محصور کردن کد unsafe در یک function ارائه می‌کند.

{{#quiz ../quizzes/ch04-03-fixing-ownership-errors-sec2-safety.toml}}

### جمع‌بندی { #summary }

وقتی می‌خواهید خطای ownership را رفع کنید، اول بپرسید آیا برنامه واقعاً ناامن است. اگر ناامن است، دلیل اصلی را پیدا کنید. اگر برنامه امن است، ببینید borrow checker دقیقاً چه چیزی را نمی‌تواند بررسی کند و راهی پیدا کنید که همان کار را به شکلی قابل‌بررسی انجام دهید.

[rc]: https://doc.rust-lang.org/std/rc/index.html
[cells]: https://doc.rust-lang.org/std/cell/index.html
[split_at_mut]: https://doc.rust-lang.org/std/primitive.slice.html#method.split_at_mut
[unsafe]: ch19-01-unsafe-rust.html
[`Vec::remove`]: https://doc.rust-lang.org/std/vec/struct.Vec.html#method.remove
[`slice::join`]: https://doc.rust-lang.org/std/primitive.slice.html#method.join
[iterators]: ch13-02-iterators.html
[closures]: ch13-01-closures.html

[^safe-subset]: این تضمین برای برنامه‌هایی است که در safe subset زبان Rust نوشته شده‌اند. اگر از کد `unsafe` یا ابزاری با عملیات unsafe مثل یک library زبان C استفاده کنید، جلوگیری از undefined behavior به بررسی بیشتری نیاز دارد.
