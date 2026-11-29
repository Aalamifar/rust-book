## ownership چیست؟ { #what-is-ownership }

ownership مجموعه‌ای از قواعد است که به **ایمنی** برنامه‌های Rust کمک می‌کند. برای فهم این قواعد، اول باید بدانیم چه چیزی یک برنامهٔ Rust را امن یا ناامن می‌کند.

### ایمنی و undefined behavior { #safety-is-the-absence-of-undefined-behavior }

بیایید از یک مثال شروع کنیم. اجرای این برنامه امن است.

```rust
fn read(y: bool) {
    if y {
        println!("y is true!");
    }
}

fn main() {
    let x = true;
    read(x);
}
```

اگر فراخوانی `read` را به قبل از تعریف `x` ببریم، برنامه دیگر امن نیست.

```rust,ignore,does_not_compile
fn read(y: bool) {
    if y {
        println!("y is true!");
    }
}

fn main() {
    read(x); // oh no! x isn't defined!
    let x = true;
}
```

> **نکته** در این فصل مثال‌های زیادی داریم که compile نمی‌شوند. اگر نمی‌دانید قرار است یک مثال compile شود یا نه، دنبال نماد خرچنگ با علامت سؤال بگردید.

برنامهٔ دوم ناامن است، چون `read(x)` انتظار دارد `x` مقداری از type به نام `bool` داشته باشد، در حالی که هنوز مقداری ندارد.

اگر چنین برنامه‌ای در یک interpreter اجرا شود، خواندن `x` قبل از تعریفش یک exception مثل [`NameError`] در Python یا [`ReferenceError`] در JavaScript ایجاد می‌کند. این سازوکار هزینه دارد. هر بار برنامه یک variable را می‌خواند، interpreter باید بررسی کند که تعریف شده باشد.

Rust می‌خواهد برنامه را به binary کارآمدی تبدیل کند که در runtime به بررسی‌های کمی نیاز داشته باشد. برای همین، تعریف شدن variable قبل از استفاده را در _compile time_ بررسی می‌کند. اگر بخواهید برنامهٔ ناامن را compile کنید، این خطا را می‌گیرید.

```text
error[E0425]: cannot find value `x` in this scope
 --> src/main.rs:8:10
  |
8 |     read(x); // oh no! x isn't defined!
  |          ^ not found in this scope
```

احتمالاً به نظرتان منطقی می‌آید که variable قبل از استفاده تعریف شده باشد. دلیل این قانون چیست؟ **اگر Rust اجازه می‌داد برنامهٔ ردشده compile شود، چه پیش می‌آمد؟**

اول ببینیم برنامهٔ امن چطور compile و اجرا می‌شود. روی پردازنده‌ای با architecture از نوع [x86](https://en.wikipedia.org/wiki/X86)، زبان Rust برای function به نام `main` این کد assembly را می‌سازد ([کد کامل assembly را ببینید](https://rust.godbolt.org/z/xnT1fzsqv)).

```x86asm
main:
    ; ...
    mov     edi, 1
    call    read
    ; ...
```

> **نکته** برای فهم Rust معمولاً نیازی به دانستن assembly ندارید. چند نمونهٔ این بخش فقط نشان می‌دهند برنامه در سطح پردازنده چطور اجرا می‌شود.

این کد assembly دو کار انجام می‌دهد.

- عدد ۱ را که نمایندهٔ `true` است، در register به نام `edi` می‌گذارد. register را می‌توانید مثل یک variable در assembly در نظر بگیرید.
- function به نام `read` را فراخوانی می‌کند. این function انتظار دارد argument اول، یعنی `y`، در register به نام `edi` باشد.

اگر function ناامن اجازهٔ compile داشت، کد assembly آن می‌توانست این‌طور باشد.

```x86asm
main:
    ; ...
    call    read
    mov     edi, 1    ; mov is after call
    ; ...
```

این برنامه ناامن است. `read` انتظار دارد `edi` یک Boolean، یعنی عدد `0` یا `1`، باشد. اما `edi` می‌تواند هر مقداری مثل `2`، `100` یا `0x1337BEEF` داشته باشد. به‌محض اینکه `read` بخواهد از argument به نام `y` استفاده کند، _**undefined behavior**_ رخ می‌دهد.

Rust مشخص نمی‌کند اگر وقتی `y` برابر `true` یا `false` نیست، دستور `if y { .. }` را اجرا کنید چه می‌شود. به این وضعیت _undefined behavior_ می‌گوییم، یعنی زبان برای نتیجهٔ اجرا هیچ تضمینی ندارد. برای مثال ممکن است یکی از این اتفاق‌ها بیفتد.

- کد بدون توقف اجرا شود و کسی متوجه مشکل نشود.
- کد بلافاصله به‌دلیل [segmentation fault](https://en.wikipedia.org/wiki/Segmentation_fault) یا خطای دیگری از سیستم‌عامل متوقف شود.
- برنامه با ورودی‌های معمولی سالم به نظر برسد، اما ورودی خاصی باعث شود به داده‌های اصلی یا نسخه‌های پشتیبان آسیب برسد.

**یکی از هدف‌های اصلی Rust این است که برنامهٔ شما undefined behavior نداشته باشد.** منظور از safety در اینجا همین است. undefined behavior برای برنامه‌های low-level که مستقیم به حافظه دسترسی دارند خطر بیشتری دارد. حدود [۷۰ درصد از آسیب‌پذیری‌های گزارش‌شده](https://msrc.microsoft.com/blog/2019/07/a-proactive-approach-to-more-secure-code/) در سیستم‌های low-level به memory corruption مربوط است، که یکی از شکل‌های undefined behavior است.

Rust تلاش می‌کند جلو undefined behavior را در _compile time_ بگیرد. این رویکرد دو فایده دارد.

1. پیدا کردن bug در compile time کمک می‌کند باگ به production نرسد و برنامه قابل‌اتکاتر باشد.
2. تشخیص زودهنگام bug نیاز به بررسی در runtime را کمتر می‌کند و به کارایی برنامه کمک می‌کند.

Rust جلو همهٔ bugها را نمی‌گیرد. اگر برنامه یک endpoint عمومی مثل `/delete-production-database` داشته باشد و احراز هویت را بررسی نکند، کسی بدون استفاده از یک if مشکوک هم می‌تواند پایگاه داده را پاک کند. با این حال، حفاظت‌های Rust می‌توانند برنامه را از نمونهٔ مشابه در زبانی با حفاظت کمتر امن‌تر کنند. [تجربهٔ تیم Android در Google](https://security.googleblog.com/2022/12/memory-safe-languages-in-android-13.html) مثالی از این تفاوت است.

### نقش ownership در memory safety { #ownership-as-a-discipline-for-memory-safety }

برای فهمیدن ownership باید ببینیم جلو کدام شکل‌های undefined behavior را می‌گیرد. [فهرست رفتارهای تعریف‌نشده در Rust Reference](https://doc.rust-lang.org/reference/behavior-considered-undefined.html) مفصل است. فعلاً فقط روی عملیات مربوط به حافظه تمرکز می‌کنیم.

حافظه جایی است که داده در طول اجرای برنامه نگه داشته می‌شود. می‌شود از چند زاویه به حافظه نگاه کرد.

- اگر با systems programming آشنا نیستید، شاید حافظه را همان RAM کامپیوتر بدانید یا چیزی که با بار کردن دادهٔ زیاد پر می‌شود.
- اگر با systems programming کار کرده‌اید، شاید حافظه را یک array از byteها یا مجموعه‌ای از pointerها ببینید که مثلاً از `malloc` می‌گیرید.

هر دو دیدگاه درست‌اند، ولی برای توضیح Rust حد مناسب جزئیات را ندارند. دیدگاه اول چیزی مثل pointer را توضیح نمی‌دهد. دیدگاه دوم جزئی‌تر از مدل Rust است. مثلاً Rust اجازه نمی‌دهد همهٔ حافظه را یک array از byteها در نظر بگیرید.

Rust مدل مشخصی برای فکر کردن به حافظه دارد. ownership قواعد استفادهٔ امن از حافظه در این مدل را تعیین می‌کند. در ادامه با این مدل آشنا می‌شویم.

### نگهداری variableها روی stack { #variables-live-in-the-stack }

برنامه‌ای شبیه نمونهٔ بخش ۳.۳ داریم که عدد `n` را تعریف می‌کند و `plus_one` را با آن فراخوانی می‌کند. نمودار زیر برنامه نشان می‌دهد در سه نقطهٔ مشخص‌شده، حافظه چه وضعیتی دارد.

```aquascope,interpreter,horizontal
fn main() {
    let n = 5;`[]`
    let y = plus_one(n);`[]`
    println!("The value of y is: {y}");
}

fn plus_one(x: i32) -> i32 {
    `[]`x + 1
}
```

هر variable در یک **frame** قرار دارد. frame نشان می‌دهد در یک scope، مثل بدنهٔ یک function، چه variableهایی داریم و مقدار هر کدام چیست.

- در نقطهٔ L1، frame مربوط به `main` مقدار `n = 5` را دارد.
- در نقطهٔ L2، frame مربوط به `plus_one` مقدار `x = 5` را دارد.
- در نقطهٔ L3، frame مربوط به `main` مقدارهای `n = 5; y = 6` را دارد.

frameهای functionهایی که فراخوانی شده‌اند و هنوز برنگشته‌اند در یک **stack** قرار می‌گیرند. مثلاً در L2، در نمودار، frame مربوط به `main` بالای frame مربوط به `plus_one` دیده می‌شود. بعد از اینکه یک function برمی‌گردد، Rust حافظهٔ frame آن را آزاد می‌کند. برای این کار اصطلاح‌های **deallocation**، **freeing** و **dropping** را در این بخش به یک معنی به کار می‌بریم. به این ساختار stack می‌گوییم، چون آخرین frame اضافه‌شده، اولین frameی است که آزاد می‌شود.

> **نکته** این مدل همهٔ جزئیات اجرای Rust را نشان نمی‌دهد. همان‌طور که در کد assembly دیدید، compiler ممکن است `n` یا `x` را در register بگذارد. این جزئیات پیاده‌سازی روی فهم قواعد ایمنی اثر نمی‌گذارند، پس فعلاً فرض می‌کنیم variableها در frame هستند.

وقتی یک expression مقدار یک variable را می‌خواند، مقدار از جای آن در frame روی stack کپی می‌شود. این برنامه را در نظر بگیرید.

```aquascope,interpreter,horizontal
#fn main() {
let a = 5;`[]`
let mut b = a;`[]`
b += 1;`[]`
#}
```

مقدار `a` در `b` کپی می‌شود. اگر بعداً `b` را تغییر دهید، مقدار `a` همان قبلی می‌ماند.

### نگهداری داده‌های Box روی heap { #boxes-live-in-the-heap }

کپی کردن داده گاهی حافظهٔ زیادی می‌خواهد. نسخهٔ بعدی برنامه یک array با یک میلیون عضو را کپی می‌کند.

```aquascope,interpreter
#fn main() {
let a = [0; 1_000_000];`[]`
let b = a;`[]`
#}
```

با کپی `a` در `b`، frame مربوط به `main` دو میلیون عضو دارد.

Rust برای انتقال دسترسی به داده، بدون کپی کردن خود داده، از **pointer** استفاده می‌کند. pointer مقداری است که یک جای حافظه را مشخص می‌کند. به داده‌ای که pointer به آن اشاره می‌کند **pointee** می‌گوییم. یکی از راه‌های به‌دست آوردن pointer، تخصیص حافظه روی **heap** است. heap بخشی جدا از حافظه است که مدت ماندن داده در آن به یک frame مشخص روی stack وابسته نیست. Rust برای گذاشتن داده روی heap نوع [`Box`](https://doc.rust-lang.org/std/boxed/index.html) را دارد. مثلاً می‌توانیم array یک‌میلیون‌عضوی را با `Box::new` بسازیم.

```aquascope,interpreter
#fn main() {
let a = Box::new([0; 1_000_000]);`[]`
let b = a;`[]`
#}
```

این بار در هر لحظه فقط یک array داریم. در L1، مقدار `a` یک pointer به array روی heap است. نمودار آن را با یک نقطه و پیکان نشان می‌دهد. دستور `let b = a`، pointer را از `a` در `b` کپی می‌کند و خود داده سر جایش می‌ماند. حالا `a` خاکستری شده، چون روی آن _move_ انجام شده است. کمی جلوتر معنی‌اش را می‌بینیم.

{{#quiz ../quizzes/ch04-01-ownership-sec1-stackheap.toml}}

### مدیریت حافظه در Rust { #rust-does-not-permit-manual-memory-management }

مدیریت حافظه یعنی پیدا کردن حافظهٔ آزاد برای استفاده و آزاد کردن آن وقتی دیگر لازم نیست. Rust خودش frameهای روی stack را مدیریت می‌کند. هنگام فراخوانی، برای function یک frame می‌سازد و در پایان فراخوانی آن را آزاد می‌کند.

دیدیم که با فراخوانی `Box::new(..)` حافظه روی heap تخصیص پیدا می‌کند. چه زمانی حافظهٔ heap آزاد می‌شود؟ فرض کنید Rust یک function به نام `free()` داشت که می‌توانستید با آن هر وقت خواستید حافظهٔ heap را آزاد کنید. این شیوهٔ مدیریت دستی به‌راحتی باعث bug می‌شود. مثلاً شاید بعد از آزاد کردن حافظه، دوباره از pointer به همان حافظه داده بخوانید.

```aquascope,interpreter,shouldFail
#fn free<T>(_t: T) {}
#fn main() {
let b = Box::new([0; 100]);`[]`
free(b);`[]`
assert!(b[0] == 0);`[]`
#}
```

> **نکته** شاید بپرسید چطور نمونه‌ای را اجرا می‌کنیم که compile نمی‌شود. برای آموزش از [ابزارهای خاص](https://github.com/cognitive-engineering-lab/aquascope) استفاده می‌کنیم تا برنامه را طوری شبیه‌سازی کنیم که انگار borrow checker غیرفعال است. به‌این‌ترتیب می‌بینیم اگر Rust اجازهٔ compile این برنامه را می‌داد چه اتفاقی می‌افتاد.

اینجا یک array روی heap می‌سازیم. بعد `free(b)` حافظهٔ heap مربوط به `b` را آزاد می‌کند. از این لحظه `b` یک pointer به حافظهٔ نامعتبر است که با علامت «⦻» نشان می‌دهیم. در L2 هنوز undefined behavior رخ نداده است. داشتن pointer نامعتبر به‌خودی‌خود لزوماً مشکلی ایجاد نمی‌کند.

undefined behavior وقتی رخ می‌دهد که با خواندن `b[0]` از این pointer _استفاده_ کنیم. برنامه تلاش می‌کند از حافظهٔ نامعتبر بخواند. ممکن است متوقف شود یا، بدتر، به اجرا ادامه دهد و داده‌ای دلخواه برگرداند. برای همین برنامه **ناامن** است.

Rust اجازه نمی‌دهد برنامه در حالت عادی حافظه را به‌صورت دستی آزاد کند. این قاعده جلوی نوع خطایی را که همین‌جا دیدیم می‌گیرد.

### نقش owner در آزاد کردن حافظهٔ Box { #a-boxs-owner-manages-deallocation }

در Rust، حافظهٔ Box روی heap به‌طور خودکار آزاد می‌شود. برای شروع، این قاعدهٔ اولیه را در نظر بگیرید.

> **قاعدهٔ اولیهٔ آزادسازی Box:** اگر یک variable به یک Box وصل باشد، وقتی Rust حافظهٔ frame آن variable را آزاد می‌کند، حافظهٔ Box روی heap هم آزاد می‌شود.

بیایید اجرای برنامه‌ای را دنبال کنیم که یک Box می‌سازد و بعد آن را آزاد می‌کند.

```aquascope,interpreter,horizontal
fn main() {
    let a_num = 4;`[]`
    make_and_drop();`[]`
}

fn make_and_drop() {
    let a_box = Box::new(5);`[]`
}
```

در L1، قبل از فراخوانی `make_and_drop`، فقط frame مربوط به `main` روی stack قرار دارد. در L2، هنگام اجرای `make_and_drop`، مقدار `a_box` به `5` روی heap اشاره می‌کند. وقتی `make_and_drop` تمام می‌شود، Rust حافظهٔ frame آن را آزاد می‌کند. `a_box` در همان frame است، پس داده‌ای هم که روی heap دارد آزاد می‌شود. به همین دلیل heap در L3 خالی است.

این بار حافظه به‌درستی آزاد شد. اما اگر، مثل مثال قبلی، دو variable را به یک Box وصل کنیم چه می‌شود؟

```rust,ignore
# fn main() {
let a = Box::new([0; 1_000_000]);
let b = a;
# }
```

حالا `a` و `b` هر دو به array داخل Box اشاره می‌کنند. طبق قاعدهٔ اولیه، Rust باید یک بار برای هر variable حافظهٔ همان Box را آزاد کند. در نتیجه حافظهٔ یکسان دوبار آزاد می‌شود، که خودش undefined behavior است.

اینجاست که ownership به کار می‌آید. وقتی `a` به `Box::new([0; 1_000_000])` وصل می‌شود، می‌گوییم `a`، **owner** یا مسئول آن Box است. `let b = a` این مسئولیت را از `a` به `b` منتقل می‌کند. به این انتقال **move** می‌گوییم. حالا می‌توانیم قاعده را دقیق‌تر بنویسیم.

> **قاعدهٔ دقیق آزادسازی Box:** اگر یک variable، owner یک Box باشد، Rust هنگام آزاد کردن frame آن variable حافظهٔ Box روی heap را هم آزاد می‌کند.

در مثال بالا، `b`، owner آرایهٔ داخل Box است. در پایان scope، Rust فقط یک بار به‌خاطر `b` حافظهٔ Box را آزاد می‌کند. `a` دیگر مسئول آن نیست.

### استفادهٔ collectionها از حافظهٔ heap { #collections-use-boxes }

ساختارهای دادهٔ Rust مثل [`Vec`](https://doc.rust-lang.org/std/vec/struct.Vec.html)، [`String`](https://doc.rust-lang.org/std/string/struct.String.html) و [`HashMap`](https://doc.rust-lang.org/std/collections/struct.HashMap.html) برای نگه‌داری تعداد متغیری از عضوها از حافظه‌ای مثل Box استفاده می‌کنند.[^boxed-data-structures] این برنامه یک string می‌سازد، روی آن move انجام می‌دهد و مقدارش را تغییر می‌دهد.

```aquascope,interpreter,horizontal
fn main() {
    let first = String::from("Ferris");`[]`
    let full = add_suffix(first);`[]`
    println!("{full}");
}

fn add_suffix(mut name: String) -> String {
    `[]`name.push_str(" Jr.");`[]`
    name
}
```

مثال کمی طولانی‌تر است. بیایید هر مرحله را جدا ببینیم.

1. در L1، متن «Ferris» روی heap قرار دارد و `first`، owner آن است.
2. در L2، با فراخوانی `add_suffix(first)`، ownership از `first` به `name` منتقل می‌شود. فقط pointer کپی می‌شود. خود string کپی نمی‌شود.
3. در L3، فراخوانی `name.push_str(" Jr.")` فضای string روی heap را بزرگ‌تر می‌کند. اول حافظهٔ بزرگ‌تری می‌گیرد، بعد «Ferris Jr.» را آنجا می‌نویسد و در آخر حافظهٔ قبلی را آزاد می‌کند. حالا `first` به حافظه‌ای اشاره می‌کند که آزاد شده است.
4. در L4، frame مربوط به `add_suffix` آزاد شده است. این function مقدار `name` را برگرداند و ownership مربوط به string را به `full` منتقل کرد.

### استفاده از variable بعد از move { #variables-cannot-be-used-after-being-moved }

مثال string یکی از قواعد مهم ownership را نشان می‌دهد. فرض کنید بعد از فراخوانی `add_suffix` دوباره در `main` از `first` استفاده کنیم. با شبیه‌سازی می‌توانیم undefined behavior حاصل از این کار را ببینیم.

```aquascope,interpreter,shouldFail
fn main() {
    let first = String::from("Ferris");
    let full = add_suffix(first);
    println!("{full}, originally {first}");`[]` // first is now used here
}

fn add_suffix(mut name: String) -> String {
    name.push_str(" Jr.");
    name
}
```

بعد از فراخوانی `add_suffix`، مقدار `first` به حافظهٔ آزادشده اشاره می‌کند. خواندن آن در `println!`، memory safety را نقض می‌کند و undefined behavior است. مشکل از لحظه‌ای شروع می‌شود که از `first` بعد از نامعتبر شدن استفاده می‌کنیم.

Rust اجازه نمی‌دهد برنامه compile شود و این خطا را نشان می‌دهد.

```text
error[E0382]: borrow of moved value: `first`
 --> test.rs:4:35
  |
2 |     let first = String::from("Ferris");
  |         ----- move occurs because `first` has type `String`, which does not implement the `Copy` trait
3 |     let full = add_suffix(first);
  |                           ----- value moved here
4 |     println!("{full}, originally {first}"); // first is now used here
  |                                   ^^^^^ value borrowed here after move
```

Rust می‌گوید هنگام فراخوانی `add_suffix(first)` در خط ۳، روی `first` عمل move انجام شده است. علت این است که type آن `String` است و `Copy` را پیاده‌سازی نمی‌کند. به‌زودی دربارهٔ `Copy` می‌خوانیم. فعلاً بدانید اگر به‌جای `String` از `i32` استفاده می‌کردید، این خطا پیش نمی‌آمد. در آخر، پیام خطا می‌گوید برنامه بعد از move دوباره از `first` استفاده کرده است. آنجا اصطلاح borrowing را می‌بینید که در بخش بعد توضیح می‌دهیم.

وقتی روی یک variable، عمل move انجام دهید، Rust جلو استفادهٔ دوباره از آن را می‌گیرد. قاعدهٔ کلی compiler این است.

> **قاعدهٔ move برای دادهٔ heap:** اگر ownership داده‌ای روی heap از variable به نام `x` به variable به نام `y` منتقل شود، بعد از move نمی‌توان از `x` استفاده کرد.

حالا ارتباط ownership، move و safety روشن‌تر است. انتقال ownership کمک می‌کند داده از حافظه‌ای که آزاد شده خوانده نشود.

### استفاده از clone به‌جای move { #cloning-avoids-moves }

یک راه جلوگیری از move این است که با method به شکل `.clone()` از داده یک _clone_ یا نسخهٔ مستقل بسازیم. مثلاً می‌توانیم مشکل ایمنی برنامهٔ قبل را این‌طور حل کنیم.

```aquascope,interpreter
fn main() {
    let first = String::from("Ferris");
    let first_clone = first.clone();`[]`
    let full = add_suffix(first_clone);`[]`
    println!("{full}, originally {first}");
}

fn add_suffix(mut name: String) -> String {
    name.push_str(" Jr.");
    name
}
```

در L1، برنامه فقط pointer موجود در `first` را کپی نمی‌کند. به این کار shallow copy می‌گوییم. اینجا `first_clone` یک deep copy از خود string در حافظهٔ تازه روی heap دارد. در L2، فراخوانی `add_suffix` باعث move و نامعتبر شدن `first_clone` شده است، اما `first` همچنان معتبر است و می‌توانیم از آن استفاده کنیم.

{{#quiz ../quizzes/ch04-01-ownership-sec2-moves.toml}}

### جمع‌بندی { #summary }

ownership در درجهٔ اول مجموعه‌ای از قواعد مدیریت heap است.[^pointer-management]

- هر داده روی heap دقیقاً یک owner دارد.
- وقتی owner از scope بیرون می‌رود، Rust حافظهٔ آن داده را آزاد می‌کند.
- ownership با move منتقل می‌شود. assignment و فراخوانی function می‌توانند باعث move شوند.
- برای دسترسی به دادهٔ heap باید از owner فعلی آن استفاده کنیم.

تا اینجا دیدیم حفاظت‌های Rust چطور کار می‌کنند و چرا جلو undefined behavior را می‌گیرند. اگر پیام compiler دلیل یک خطا را برایتان روشن نکند، ممکن است کلافه‌کننده باشد. فهم این قواعد کمک می‌کند خطاها را بهتر بخوانید و APIهایی بسازید که با شیوهٔ کار Rust سازگارترند.

[^boxed-data-structures]: این ساختارهای داده مستقیماً از type به نام `Box` استفاده نمی‌کنند. مثلاً `String` با `Vec` پیاده‌سازی شده است و `Vec` از [`RawVec`](https://doc.rust-lang.org/nomicon/vec/vec-raw.html) استفاده می‌کند. با این حال، `RawVec` مثل `Box`، owner بخشی از حافظهٔ heap است.

[^pointer-management]: از زاویه‌ای دیگر، ownership مجموعه‌ای از قواعد مدیریت _pointer_ است. در این مرحله فقط دیدیم چطور به heap اشاره کنیم. در بخش بعد به راه‌های دیگر اشاره به داده در حافظه می‌رسیم.

[`NameError`]: https://docs.python.org/3/library/exceptions.html#NameError
[`ReferenceError`]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ReferenceError
