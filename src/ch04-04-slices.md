## type به نام slice { #the-slice-type }

با _slice_ می‌توانید به چند عضو پشت‌سرهم از یک [collection](ch08-00-common-collections.md) اشاره کنید، بدون اینکه کل collection را بگیرید. slice یک نوع reference است و ownership داده را نمی‌گیرد.

برای دیدن کاربرد slice، یک مسئلهٔ کوچک حل می‌کنیم. functionی بنویسید که stringی از کلمه‌های جداشده با فاصله بگیرد و اولین کلمه را برگرداند. اگر هیچ فاصله‌ای پیدا نشد، همهٔ string را یک کلمه حساب کند. اگر slice نداشتیم، شاید function signature را این‌طور می‌نوشتیم.

```rust,ignore
fn first_word(s: &String) -> ?
```

function به نام `first_word`، یک `&String` به‌عنوان parameter می‌گیرد. قرار نیست ownership مربوط به string را بگیریم، پس reference انتخاب خوبی است. اما چه چیزی برگردانیم؟ فعلاً راهی نداریم که به _بخشی_ از string اشاره کنیم. می‌توانیم index فاصله‌ای را برگردانیم که انتهای کلمه را نشان می‌دهد. در Listing 4-7 این راه را امتحان می‌کنیم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:here}}
```

<span class="caption">نمونهٔ ۴-۷: function به نام `first_word` یک byte index را در parameter به type `String` برمی‌گرداند</span>

باید عضوهای `String` را یکی‌یکی بررسی کنیم تا به فاصله برسیم. برای همین با method به نام `as_bytes`، آن را به آرایه‌ای از byteها تبدیل می‌کنیم.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:as_bytes}}
```

حالا با method به نام `iter` یک iterator روی array مربوط به byteها می‌سازیم.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:iter}}
```

در [فصل ۱۳][ch13]<!-- ignore --> دربارهٔ iterator بیشتر می‌خوانید. فعلاً بدانید که `iter` عضوهای collection را یکی‌یکی می‌دهد. `enumerate` آن‌ها را در یک tuple برمی‌گرداند. عضو اول tuple همان index است و عضو دوم یک reference به خود داده. این کار از حساب کردن دستی index ساده‌تر است.

چون `enumerate` یک tuple برمی‌گرداند، می‌توانیم با pattern مقدارهای آن را جدا کنیم. این کار destructuring است. در [فصل ۶][ch6]<!-- ignore --> بیشتر دربارهٔ pattern می‌خوانید. در loop به نام `for`، از `i` برای index و `&item` برای byte استفاده می‌کنیم. چون `.iter().enumerate()` به ما یک reference به عضو می‌دهد، در pattern از `&` استفاده می‌کنیم.

داخل loop به نام `for`، با syntax مربوط به byte literal دنبال byte نمایندهٔ فاصله می‌گردیم. اگر فاصله‌ای پیدا کردیم، موقعیتش را برمی‌گردانیم. اگر پیدا نشد، طول string را با `s.len()` برمی‌گردانیم.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:inside_for}}
```

حالا index پایان کلمهٔ اول را پیدا می‌کنیم، اما یک مشکل هست. یعنی عدد `usize` را جداگانه برمی‌گردانیم. این عدد فقط برای همان `&String` معنی دارد. چون از `String` جداست، اگر string بعداً تغییر کند، کسی اعتبار index را تضمین نمی‌کند. Listing 4-8 را ببینید که از `first_word` در Listing 4-7 استفاده می‌کند.

<span class="filename">نام فایل: src/main.rs</span>

```aquascope,interpreter+permissions,boundaries,stepper,horizontal
fn first_word(s: &String) -> usize {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return i;
        }
    }

    s.len()
}

fn main() {
    let mut s = String::from("hello world");`(focus)`
    let word = first_word(&s);`[]`
    s.clear();`[]``{}`    
}
``` 

<span class="caption">نمونهٔ ۴-۸: ذخیرهٔ نتیجهٔ `first_word` و سپس تغییر محتوای `String`</span>

برنامه بدون خطا compile می‌شود، چون `s` بعد از فراخوانی `first_word` هنوز اجازهٔ write دارد. `word` به وضعیت `s` وصل نیست و مقدار `5` را نگه می‌دارد. اگر با `5` بخواهیم کلمهٔ اول را از `s` بیرون بکشیم، به bug می‌رسیم، چون محتوا از زمانی که `5` را در `word` ذخیره کردیم عوض شده است.

هماهنگ نگه داشتن index داخل `word` با دادهٔ `s` سخت و خطاپذیر است. اگر یک function به نام `second_word` هم بنویسیم، مدیریت این indexها دشوارتر می‌شود. function signature آن باید شبیه این باشد.

```rust,ignore
fn second_word(s: &String) -> (usize, usize) {
```

حالا باید هم index شروع و هم index پایان را نگه داریم. این مقدارها از یک وضعیت مشخص داده به دست آمده‌اند، ولی به آن وصل نیستند. سه variable جدا داریم که باید همیشه با هم هماهنگ بمانند.

راه‌حل Rust برای این مشکل، string slice است.

### string slice { #string-slices }

یک _string slice_، reference به بخشی از یک `String` است و این‌طور نوشته می‌شود.

```aquascope,interpreter
#fn main() {
let s = String::from("hello world");

let hello: &str = &s[0..5];
let world: &str = &s[6..11];
let s2: &String = &s; `[]`
#}
```

`s2` به کل `String` اشاره می‌کند، ولی `hello` فقط همان قسمتی را می‌گیرد که `[0..5]` مشخص کرده است. برای ساختن slice، range را به شکل `[starting_index..ending_index]` داخل کروشه می‌نویسیم. `starting_index` اولین موقعیت slice است و `ending_index` یک خانه بعد از آخرین موقعیت آن قرار دارد.

slice یک reference با اطلاعات اضافه است. به آن **fat pointer** می‌گوییم، چون علاوه بر pointer، metadata هم دارد. اینجا metadata همان طول slice است. اگر نمای جزئیات نمودار را باز کنیم، این metadata را در ساختارهای دادهٔ Rust می‌بینیم.

```aquascope,interpreter,concreteTypes,hideCode
fn main() {
    let s = String::from("hello world");

    let hello: &str = &s[0..5];
    let world: &str = &s[6..11];
    let s2: &String = &s; // not a slice, for comparison
    `[]`
}
```

`hello` و `world` هر کدام دو field به نام `ptr` و `len` دارند. این دو مقدار قسمت‌های زیرخط‌دار string روی heap را مشخص می‌کنند. ساختار `String` را هم اینجا می‌بینیم. string یک vector از byte به شکل `Vec<u8>` است که طول `len` و یک buffer به نام `buf` دارد. buffer هم یک pointer به نام `ptr` و یک capacity به نام `cap` دارد.

چون slice از نوع reference است، ساختن آن permissionهای داده را تغییر می‌دهد. در نمونهٔ زیر، وقتی `hello` را به‌صورت slice از `s` می‌سازیم، `s` اجازهٔ write و own را از دست می‌دهد.

```aquascope,permissions,stepper,boundaries
fn main() {
    let mut s = String::from("hello");
    let hello: &str = &s[0..5];
    println!("{hello}");
    s.push_str(" world");
}
```

#### syntax مربوط به range { #range-syntax }

در syntax مربوط به range با `..`، اگر از index صفر شروع می‌کنید، می‌توانید مقدار قبل از دو نقطه را بردارید. دو شکل زیر هم‌ارزند.

```rust
let s = String::from("hello");

let slice = &s[0..2];
let slice = &s[..2];
```

اگر slice تا آخرین byte در `String` می‌رسد، می‌توانید عدد سمت راست را هم ننویسید. پس این دو شکل هم‌ارزند.

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[3..len];
let slice = &s[3..];
```

برای گرفتن slice از کل string، می‌توانید هر دو مقدار را حذف کنید. این دو شکل هم‌ارزند.

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[0..len];
let slice = &s[..];
```

> **نکته** index ابتدا و انتهای string slice باید روی مرز معتبر character در UTF-8 باشند. اگر یکی از آن‌ها وسط character چندبایتی باشد، برنامه با خطا متوقف می‌شود. برای معرفی string slice در این بخش فرض می‌کنیم متن ASCII است. در فصل ۸، بخش [«نگه‌داری متن UTF-8 با string»][strings]<!-- ignore -->، UTF-8 را دقیق‌تر بررسی می‌کنیم.

#### بازنویسی `first_word` با string slice { #rewriting-first_word-with-string-slices }

حالا `first_word` را طوری بازنویسی می‌کنیم که slice برگرداند. type مربوط به string slice به شکل `&str` نوشته می‌شود.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-18-first-word-slice/src/main.rs:here}}
```

مثل Listing 4-7 دنبال اولین فاصله می‌گردیم تا index پایان کلمه را پیدا کنیم. وقتی فاصله را پیدا کردیم، یک string slice برمی‌گردانیم که از ابتدای string شروع می‌شود و پیش از index فاصله تمام می‌شود.

حالا `first_word` یک مقدار برمی‌گرداند که به خود داده وصل است. آن مقدار یک reference به ابتدای slice و تعداد عضوهای آن را دارد.

function به نام `second_word` هم می‌تواند یک slice برگرداند.

```rust,ignore
fn second_word(s: &String) -> &str {
```

حالا API ساده‌تری داریم که اشتباه کردن با آن سخت‌تر است. compiler بررسی می‌کند referenceهایی که به `String` اشاره دارند معتبر بمانند. در Listing 4-8، index پایان کلمهٔ اول را گرفتیم و بعد string را خالی کردیم. آن کد از نظر منطقی اشتباه بود، اما خطا همان لحظه دیده نمی‌شد. مشکل وقتی ظاهر می‌شد که می‌خواستیم index را با string خالی‌شده به کار ببریم. با slice، compiler این خطا را همان اول پیدا می‌کند.

<span class="filename">نام فایل: src/main.rs</span>

```aquascope,permissions,boundaries,stepper,shouldFail
#fn first_word(s: &String) -> &str {
#    let bytes = s.as_bytes();
#
#    for (i, &item) in bytes.iter().enumerate() {
#        if item == b' ' {
#            return &s[0..i];
#        }
#    }
#
#    &s[..]
#}
fn main() {
    let mut s = String::from("hello world");
    let word = first_word(&s);`(focus,paths:s)`
    s.clear();`{}`
    println!("the first word is: {}", word);
}
```

با فراخوانی `first_word`، اجازهٔ write از `s` برداشته می‌شود و نمی‌توانیم `s.clear()` را فراخوانی کنیم. پیام compiler این است.

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/output.txt}}
```

طبق قواعد borrowing، در زمان استفاده از یک immutable reference نمی‌توانیم هم‌زمان یک mutable reference به همان داده بگیریم. `clear` می‌خواهد `String` را کوتاه کند و برای همین به mutable reference نیاز دارد. از طرفی، `println!` بعد از `clear` هنوز reference داخل `word` را استفاده می‌کند. پس آن immutable reference باید معتبر بماند. Rust وجود هم‌زمان این دو را نمی‌پذیرد و کد compile نمی‌شود. هم API ساده‌تر شده و هم این دسته از خطاها در compile time پیدا می‌شوند.

#### string literal یک slice است { #string-literals-are-slices }

گفتیم string literal داخل binary ذخیره می‌شود. حالا که slice را می‌شناسیم، این نکته روشن‌تر می‌شود.

```rust
let s = "Hello, world!";
```

type مربوط به `s` در اینجا `&str` است. این slice به همان قسمت از binary اشاره می‌کند. یک `&str`، immutable reference است. برای همین string literal را نمی‌توان تغییر داد.

#### گرفتن string slice به‌عنوان parameter { #string-slices-as-parameters }

حالا می‌دانیم هم از literal می‌شود slice گرفت و هم از `String`. این موضوع امکان یک تغییر دیگر را در function signature مربوط به `first_word` فراهم می‌کند.

```rust,ignore
fn first_word(s: &String) -> &str {
```

شکل معمول‌تر در Rust همان function signature در Listing 4-9 است. با این شکل، همان function هم با مقدار `&String` و هم با مقدار `&str` کار می‌کند.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:here}}
```

<span class="caption">نمونهٔ ۴-۹: استفاده از string slice به‌عنوان type مربوط به parameter به نام `s` در `first_word`</span>

اگر string slice داریم، همان را مستقیم می‌دهیم. اگر `String` داریم، می‌توانیم slice مربوط به `String` یا reference به خود `String` را بدهیم. این انعطاف از _deref coercion_ می‌آید که در فصل ۱۵، بخش [«تبدیل ضمنی deref در function و method»][deref-coercions]<!--ignore-->، می‌بینیم.

وقتی function یک string slice می‌گیرد، همان کاربرد قبلی reference به `String` را دارد و ورودی‌های بیشتری می‌پذیرد.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:usage}}
```

### slice برای داده‌های دیگر { #other-slices }

string slice مخصوص string است. اما type عمومی‌تری برای slice هم داریم. این array را در نظر بگیرید.

```rust
let a = [1, 2, 3, 4, 5];
```

همان‌طور که می‌توانیم به بخشی از یک string اشاره کنیم، می‌توانیم به بخشی از array هم اشاره کنیم.

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```

این slice، type به‌شکل `&[i32]` دارد. مثل string slice، reference به اولین عضو بخش و طول آن را نگه می‌دارد. برای انواع دیگر collection هم از این نوع slice استفاده می‌کنیم. در فصل ۸، هنگام کار با vector، collectionها را دقیق‌تر می‌بینیم.

{{#quiz ../quizzes/ch04-04-slices.toml}}

## جمع‌بندی { #summary }

slice نوع خاصی از reference است که به بخشی از یک دنباله مثل string یا vector اشاره می‌کند. در runtime به شکل یک fat pointer نمایش داده می‌شود که pointer به ابتدای range و طول آن را دارد. مزیت slice نسبت به نگه داشتن index جداگانه این است که تا وقتی از slice استفاده می‌کنیم، Rust اجازه نمی‌دهد دادهٔ مربوط به آن نامعتبر شود.

[ch13]: ch13-02-iterators.html
[ch6]: ch06-02-match.html#patterns-that-bind-to-values
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[deref-coercions]: ch15-02-deref.html#implicit-deref-coercions-with-functions-and-methods
