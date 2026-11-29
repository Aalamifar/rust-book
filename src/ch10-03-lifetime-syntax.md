## اعتبار reference با lifetime { #validating-references-with-lifetimes }

lifetime نوع دیگری از generic است که قبلاً هم به کار برده‌ایم. به‌جای تضمین رفتار یک type، lifetime کمک می‌کند reference تا وقتی لازم داریم معتبر بماند.

در بخش [«reference و borrowing»][references-and-borrowing]<!-- ignore --> از فصل ۴ نگفتیم که هر reference در Rust یک lifetime دارد. یعنی در محدوده‌ای از کد معتبر است. مثل type ها، بیشتر lifetime ها به‌صورت ضمنی از کد فهمیده می‌شوند. وقتی چند type ممکن است لازم داریم type را صریح بنویسیم. به همین شکل، اگر رابطهٔ lifetime چند reference به چند صورت ممکن باشد، باید آن رابطه را مشخص کنیم. Rust برای این کار generic lifetime parameter می‌خواهد تا معتبر بودن reference های زمان اجرا را تضمین کند.

در بیشتر زبان‌ها اصلاً lifetime annotation نداریم، پس ممکن است اول ناآشنا باشد. قرار نیست در این فصل همهٔ جزئیات lifetime را پوشش بدهیم. کاربردهای رایج syntax را می‌بینیم تا کم‌کم با آن راحت شوید.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-dangling-references-with-lifetimes"></a>

### dangling reference { #dangling-references }

هدف اصلی lifetime جلوگیری از _dangling reference_ است. چنین reference ای اگر اجازهٔ وجود داشت، ممکن بود برنامه را به داده‌ای غیر از دادهٔ موردنظرش برساند. برنامهٔ نمونهٔ ۱۰-۱۶ را با یک scope بیرونی و یکی داخلی در نظر بگیرید.

<!-- TODO(aquascope): support for nested scopes -->
<Listing number="10-16" caption="تلاش برای استفاده از reference ای که مقدارش از scope خارج شده است">

```rust,ignore,does_not_compile
fn main() {
    let r;

    {
        let x = 5;
        r = &x;
    }

    println!("r: {}", r);
}
```

</Listing>

> **نکته:** در نمونه‌های ۱۰-۱۶، ۱۰-۱۷ و ۱۰-۲۳، بعضی variable ها بدون مقدار اولیه اعلان شده‌اند تا نام variable در scope بیرونی وجود داشته باشد. شاید اول به نظر برسد با نبودن مقدار null در Rust تناقض دارد. اما اگر پیش از مقداردهی از variable استفاده کنیم، در compile time خطا می‌گیریم. بنابراین Rust اجازه نمی‌دهد از این variable مانند مقدار null استفاده کنیم.

در scope بیرونی، `r` را بدون مقدار اولیه اعلان می‌کنیم. در scope داخلی، `x` با مقدار `5` تعریف می‌شود. داخل scope داخلی تلاش می‌کنیم مقدار `r` را reference به `x` کنیم. سپس scope داخلی تمام می‌شود و می‌خواهیم مقدار `r` را چاپ کنیم. کد compile نمی‌شود چون مقداری که `r` به آن اشاره دارد، پیش از استفاده از scope خارج شده است. پیام خطا را ببینید:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/output.txt}}
```

خطا می‌گوید `x` «به‌اندازهٔ کافی زنده نمی‌ماند». `x` با تمام شدن scope داخلی در خط ۷ از scope خارج می‌شود، ولی `r` هنوز در scope بیرونی معتبر است. چون scope آن بزرگ‌تر است، می‌گوییم «بیشتر زنده می‌ماند». اگر Rust اجازه می‌داد این کد کار کند، `r` به حافظه‌ای اشاره می‌کرد که با خروج `x` از scope آزاد شده و استفاده از `r` نتیجهٔ درست نمی‌داد. Rust این مشکل را با borrow checker تشخیص می‌دهد.

### چطور borrow checker مطمئن می‌شود داده بیشتر از referenceهایش زنده می‌ماند؟ { #the-borrow-checker-ensures-data-outlives-its-references }

compiler زبان Rust یک _borrow checker_ دارد که با مقایسهٔ scope ها معتبر بودن borrow ها را بررسی می‌کند. نمونهٔ ۱۰-۱۷ همان کد ۱۰-۱۶ است با نشانه‌هایی که lifetime مربوط به variable ها را نشان می‌دهند.

<Listing number="10-17" caption="نشانه‌گذاری lifetime مربوط به `r` و `x` به‌ترتیب با `'a` و `'b`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-17/src/main.rs}}
```

</Listing>

برای lifetime مربوط به `r` از `'a` و برای `x` از `'b` استفاده کرده‌ایم. block داخلی `'b` خیلی کوچک‌تر از block بیرونی `'a` است. در compile time، Rust این دو lifetime را مقایسه می‌کند. `r` با lifetime به نام `'a` به حافظه‌ای با lifetime به نام `'b` اشاره دارد. چون `'b` از `'a` کوتاه‌تر است، کد رد می‌شود. داده به‌اندازهٔ reference اش معتبر نمی‌ماند.

در نمونهٔ ۱۰-۱۸ کد را طوری اصلاح می‌کنیم که dangling reference نداشته باشد و بدون خطا compile شود.

<Listing number="10-18" caption="reference معتبر، چون lifetime داده از lifetime مربوط به reference بلندتر است">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-18/src/main.rs}}
```

</Listing>

اینجا lifetime مربوط به `x` همان `'b` است که از `'a` بزرگ‌تر است. پس `r` می‌تواند به `x` اشاره کند، چون Rust می‌داند `r` در تمام مدتی که لازم است، به `x` معتبر اشاره می‌کند.

حالا می‌دانیم lifetime مربوط به reference کجاست و Rust چطور معتبر بودن reference ها را بررسی می‌کند. ببینیم generic lifetime در parameter و مقدار برگشتی function چطور کار می‌کند.

### generic lifetime در function { #generic-lifetimes-in-functions }

می‌خواهیم function ی بنویسیم که دو string slice بگیرد و بلندتر را برگرداند. وقتی `longest` را پیاده‌سازی کنیم، کد نمونهٔ ۱۰-۱۹ باید `The longest string is abcd` را چاپ کند.

<Listing number="10-19" file-name="src/main.rs" caption="function به نام `main` که با `longest`، بلندترین string slice را پیدا می‌کند">

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-19/src/main.rs}}
```

</Listing>

ورودی‌های function باید string slice باشند که reference هستند، چون نمی‌خواهیم `longest`، ownership ورودی‌ها را بگیرد. برای دلیل این انتخاب در نمونهٔ ۱۰-۱۹، بخش [«string slice به‌عنوان parameter»][string-slices-as-parameters]<!-- ignore --> در فصل ۴ را ببینید.

اگر `longest` را مثل نمونهٔ ۱۰-۲۰ بنویسیم، کد compile نمی‌شود.

<Listing number="10-20" file-name="src/main.rs" caption="پیاده‌سازی `longest` برای برگرداندن بلندترین string slice که هنوز compile نمی‌شود">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/src/main.rs:here}}
```

</Listing>

به‌جایش این خطای مربوط به lifetime را می‌گیریم:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/output.txt}}
```

متن راهنما می‌گوید return type باید generic lifetime parameter داشته باشد، چون Rust نمی‌داند reference برگشتی به `x` اشاره می‌کند یا `y`. خودمان هم از قبل نمی‌دانیم. block مربوط به `if` به `x` اشاره می‌کند و block مربوط به `else` به `y`.

هنگام تعریف function، نه مقدارهای مشخصی را که خواهند آمد می‌دانیم، نه اینکه `if` اجرا می‌شود یا `else`. خود lifetime مربوط به reference های ورودی را هم نمی‌دانیم تا مثل نمونه‌های ۱۰-۱۷ و ۱۰-۱۸ با نگاه به scope ها معتبر بودن خروجی را تشخیص بدهیم. borrow checker هم نمی‌داند lifetime مربوط به `x` و `y` چه ارتباطی با lifetime خروجی دارد. برای رفع خطا، generic lifetime parameter هایی اضافه می‌کنیم تا رابطه را توضیح دهند و borrow checker بتواند تحلیلش کند.

### syntax مربوط به lifetime annotation { #lifetime-annotation-syntax }

lifetime annotation مدت معتبر بودن reference را عوض نمی‌کند. فقط رابطهٔ lifetime چند reference را بیان می‌کند. همان‌طور که function با generic type parameter در امضا می‌تواند هر type ی بگیرد، با generic lifetime parameter هم می‌تواند reference با lifetime های مختلف بگیرد.

syntax این annotation کمی متفاوت است. اسم lifetime parameter باید با apostrophe یعنی `'` شروع شود و معمولاً مثل generic type ها با حروف کوچک و کوتاه است. برای اولین lifetime annotation اغلب `'a` را به کار می‌برند. annotation را بعد از `&` می‌گذاریم و با یک فاصله از type مربوط به reference جدا می‌کنیم.

چند مثال: reference به `i32` بدون lifetime parameter، reference به `i32` با parameter به نام `'a`، و mutable reference به `i32` با همان `'a`:

```rust,ignore
&i32        // a reference
&'a i32     // a reference with an explicit lifetime
&'a mut i32 // a mutable reference with an explicit lifetime
```

یک lifetime annotation به‌تنهایی اطلاعات زیادی نمی‌دهد. هدف این است که Rust بفهمد generic lifetime parameter های چند reference چه رابطه‌ای با هم دارند. این رابطه را با مثال `longest` بررسی می‌کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-function-signatures"></a>

### در امضای function { #in-function-signatures }

برای نوشتن lifetime annotation در امضا، مثل generic type parameter، آن را در angle bracket بین نام function و فهرست parameter ها اعلان می‌کنیم.

می‌خواهیم امضا این شرط را بیان کند: reference برگشتی تا وقتی هر دو parameter معتبرند، معتبر است. این رابطهٔ lifetime ورودی‌ها و مقدار برگشتی است. lifetime را `'a` می‌نامیم و به هر reference می‌افزاییم، مثل نمونهٔ ۱۰-۲۱.

<Listing number="10-21" file-name="src/main.rs" caption="تعریف `longest` که همهٔ reference های امضا را با lifetime به نام `'a` مشخص می‌کند">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-21/src/main.rs:here}}
```

</Listing>

کد باید با function به نام `main` در نمونهٔ ۱۰-۱۹ compile شود و نتیجهٔ دلخواه را بدهد.

امضا به Rust می‌گوید یک lifetime به نام `'a` داریم و هر دو parameter، string slice هایی‌اند که دست‌کم به‌اندازهٔ `'a` معتبرند. خروجی هم یک string slice است که دست‌کم تا `'a` معتبر می‌ماند. در عمل، lifetime مربوط به reference خروجی `longest` تا پایان lifetime کوتاه‌ترِ دو مقداری است که argument ها به آن‌ها اشاره می‌کنند. می‌خواهیم Rust بر همین مبنا کد را بررسی کند.

نوشتن lifetime parameter در امضا، lifetime واقعی ورودی یا خروجی را تغییر نمی‌دهد. فقط به borrow checker می‌گوید هر مقداری که با شرط‌ها سازگار نیست رد شود. `longest` لازم ندارد بداند `x` و `y` دقیقاً چقدر زنده می‌مانند. کافی است محدوده‌ای پیدا شود که بتواند به‌جای `'a` بنشیند و شرط‌های امضا را برآورده کند.

lifetime annotation را در امضا می‌نویسیم، نه در بدنه. مثل type های امضا، این نشانه‌ها بخشی از contract مربوط به function هستند. این کار تحلیل compiler را ساده‌تر می‌کند. اگر annotation یا فراخوانی مشکل داشته باشد، compiler دقیق‌تر به کد و شرط مسئله‌دار اشاره می‌کند. اگر به‌جای آن compiler سعی می‌کرد قصد ما را حدس بزند، شاید مشکل را در محلی نشان می‌داد که چند مرحله با منشأ آن فاصله دارد.

وقتی reference مشخص به `longest` می‌دهیم، به‌جای `'a` بخشی از scope مربوط به `x` و `y` قرار می‌گیرد که هم‌پوشانی دارند. یعنی lifetime کوتاه‌ترِ `x` و `y`. چون reference برگشتی را هم با `'a` نشان داده‌ایم، فقط به‌اندازهٔ lifetime کوتاه‌تر معتبر است.

ببینیم lifetime annotation با دادن reference هایی با lifetime متفاوت به `longest`، چه محدودیتی ایجاد می‌کند. نمونهٔ سادهٔ ۱۰-۲۲ را ببینید.

<Listing number="10-22" file-name="src/main.rs" caption="استفاده از `longest` با reference به مقدارهای `String` که lifetime متفاوت دارند">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-22/src/main.rs:here}}
```

</Listing>

در این مثال، `string1` تا پایان scope بیرونی و `string2` تا پایان scope داخلی معتبر است. `result` به چیزی اشاره دارد که تا پایان scope داخلی معتبر است. کد را اجرا کنید. borrow checker آن را می‌پذیرد و برنامه `The longest string is long string is long` را چاپ می‌کند.

با مثال دیگری ببینیم که lifetime مربوط به reference درون `result` باید برابر lifetime کوتاه‌ترِ دو argument باشد. اعلان `result` را از scope داخلی بیرون می‌بریم، اما مقداردهی‌اش را در همان scope کنار `string2` نگه می‌داریم. بعد `println!` را که از `result` استفاده می‌کند به پس از پایان scope داخلی منتقل می‌کنیم. نمونهٔ ۱۰-۲۳ compile نمی‌شود.

<Listing number="10-23" file-name="src/main.rs" caption="تلاش برای استفاده از `result` بعد از خروج `string2` از scope">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/src/main.rs:here}}
```

</Listing>

وقتی compile می‌کنیم، این خطا را می‌گیریم:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/output.txt}}
```

خطا نشان می‌دهد برای اینکه `result` هنگام `println!` معتبر باشد، `string2` باید تا پایان scope بیرونی معتبر بماند. Rust این را از آنجا می‌داند که lifetime مربوط به parameter ها و مقدار برگشتی را با همان lifetime parameter به نام `'a` نشان داده‌ایم.

ما با نگاه به مقدارها می‌بینیم `string1` از `string2` بلندتر است. پس `result` به `string1` اشاره خواهد کرد. `string1` هنوز از scope بیرون نرفته، پس reference اش در `println!` معتبر خواهد بود. ولی compiler این مورد را تشخیص نمی‌دهد. در امضا گفته‌ایم lifetime برگشتی از `longest` برابر lifetime کوتاه‌ترِ reference های ورودی است. در نتیجه borrow checker نمونهٔ ۱۰-۲۳ را به‌خاطر احتمال reference نامعتبر رد می‌کند.

خودتان آزمایش‌های بیشتری بسازید و مقدار، lifetime مربوط به reference های ورودی `longest` و محل استفاده از reference خروجی را عوض کنید. قبل از compile حدس بزنید borrow checker کدام آزمایش را می‌پذیرد. بعد نتیجه را بررسی کنید.

{{#quiz ../quizzes/ch10-03-lifetimes-sec1.toml}}

<!-- Old headings. Do not remove or links may break. -->

<a id="thinking-in-terms-of-lifetimes"></a>

### رابطهٔ lifetime ها { #relationships }

نحوهٔ اعلان lifetime parameter به کاری که function انجام می‌دهد بستگی دارد. مثلاً اگر `longest` همیشه به‌جای بلندترین string slice، parameter اول را بدهد، لازم نیست lifetime ورودی `y` را مشخص کنیم. کد زیر compile می‌شود:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-08-only-one-reference-with-lifetime/src/main.rs:here}}
```

</Listing>

lifetime parameter به نام `'a` را برای `x` و return type مشخص کرده‌ایم، ولی برای `y` نه، چون lifetime آن هیچ ارتباطی با lifetime مربوط به `x` یا خروجی ندارد.

اگر از function یک reference برگردانیم، lifetime parameter مربوط به return type باید با lifetime parameter یکی از ورودی‌ها جور باشد. اگر reference به یکی از ورودی‌ها اشاره نکند و به مقداری اشاره کند که داخل function ساخته شده است، dangling می‌شود، چون مقدار در پایان function از scope خارج می‌شود. پیاده‌سازی زیر از `longest` به همین دلیل compile نمی‌شود:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/src/main.rs:here}}
```

</Listing>

با اینکه return type را با lifetime parameter به نام `'a` مشخص کرده‌ایم، این نسخه compile نمی‌شود چون lifetime خروجی به lifetime ورودی‌ها ربطی ندارد. پیام خطا این است:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/output.txt}}
```

مشکل این است که `result` در پایان `longest` از scope خارج و پاک‌سازی می‌شود. در عین حال تلاش می‌کنیم reference به همان `result` را برگردانیم. هیچ lifetime parameter ی این reference بی‌اعتبار را معتبر نمی‌کند و Rust اجازهٔ ساختنش را نمی‌دهد. راه بهتر این است که به‌جای reference، خود مقدار را با ownership برگردانیم تا کد فراخواننده مسئول پاک‌سازی آن باشد.

در نهایت، syntax مربوط به lifetime رابطهٔ lifetime ورودی‌ها و مقدار برگشتی function را مشخص می‌کند. با دانستن این رابطه، Rust می‌تواند کارهای سازگار با memory safety را بپذیرد و کارهایی را که dangling pointer می‌سازند یا ایمنی حافظه را نقض می‌کنند رد کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-struct-definitions"></a>

### در تعریف struct { #in-struct-definitions }

struct هایی که تا اینجا تعریف کرده‌ایم، مالک مقدارهایشان هستند. می‌توانیم struct ی بسازیم که reference نگه دارد، اما در آن صورت برای هر reference در تعریف آن به lifetime annotation نیاز داریم. نمونهٔ ۱۰-۲۴ یک string slice را در struct به نام `ImportantExcerpt` نگه می‌دارد.

<Listing number="10-24" file-name="src/main.rs" caption="struct که یک reference نگه می‌دارد و به lifetime annotation نیاز دارد">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-24/src/main.rs}}
```

</Listing>

این struct یک field به نام `part` دارد که string slice، یعنی یک reference، نگه می‌دارد. مانند generic data type، نام generic lifetime parameter را بعد از نام struct درون angle bracket اعلان می‌کنیم تا در بدنهٔ تعریف به کار ببریم. این annotation می‌گوید instance از `ImportantExcerpt` نمی‌تواند بیشتر از reference داخل `part` معتبر بماند.

`main` یک instance از `ImportantExcerpt` می‌سازد که به نخستین جملهٔ `String` متعلق به `novel` اشاره می‌کند. دادهٔ `novel` قبل از ساخت instance وجود دارد و بعد از خروج instance از scope هم هنوز معتبر است. بنابراین reference معتبر می‌ماند.

### lifetime elision { #lifetime-elision }

یاد گرفتید هر reference یک lifetime دارد و برای function یا struct دارای reference، lifetime parameter مشخص می‌کنیم. با این‌همه نمونه‌ای که در ۴-۹ نوشته بودیم و در ۱۰-۲۵ دوباره نشان می‌دهیم، بدون lifetime annotation هم compile می‌شد.

<Listing number="10-25" file-name="src/lib.rs" caption="function از نمونهٔ ۴-۹ که حتی با parameter و return type از جنس reference، بدون lifetime annotation compile شد">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-25/src/main.rs:here}}
```

</Listing>

دلیلش به تاریخ Rust برمی‌گردد. در نسخه‌های پیش از ۱٫۰، این کد compile نمی‌شد چون هر reference به lifetime صریح نیاز داشت. امضا آن موقع به این شکل نوشته می‌شد:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

تیم Rust بعد از نوشتن کدهای زیادی دید برنامه‌نویس‌ها در موقعیت‌های مشخص مدام همان lifetime annotation را تکرار می‌کنند. این حالت‌ها پیش‌بینی‌پذیر و تابع چند الگوی قطعی بودند. توسعه‌دهنده‌ها الگوها را در compiler گذاشتند تا borrow checker در آن حالت‌ها خودش lifetime را بفهمد و annotation صریح لازم نباشد.

این بخش از تاریخ مهم است چون ممکن است در آینده الگوهای بیشتری به compiler اضافه شود و annotation کمتری لازم باشد.

به این الگوها _lifetime elision rules_ می‌گویند. قانون‌هایی نیستند که برنامه‌نویس باید رعایت کند. مجموعه‌ای از موارد مشخص‌اند که compiler بررسی می‌کند. اگر کد با آن‌ها جور باشد، لازم نیست lifetime را صریح بنویسید.

این قانون‌ها نمی‌توانند همهٔ lifetime ها را حدس بزنند. اگر بعد از اجرای آن‌ها هنوز رابطهٔ lifetime بعضی reference ها مبهم باشد، compiler به‌جای حدس زدن خطا می‌دهد. با اضافه کردن annotation می‌توانید آن را رفع کنید.

lifetime روی parameter های function یا method، _input lifetime_ است. lifetime مربوط به مقدار برگشتی، _output lifetime_ است.

compiler سه قاعده دارد تا بدون annotation صریح، lifetime مربوط به reference ها را تعیین کند. قاعدهٔ اول برای input lifetime و قاعده‌های دوم و سوم برای output lifetime هستند. اگر بعد از هر سه هنوز lifetime بعضی reference ها نامشخص باشد، compiler متوقف می‌شود و خطا می‌دهد. قاعده‌ها هم برای تعریف `fn` و هم برای block از نوع `impl` معتبرند.

<!-- BEGIN INTERVENTION: d03748df-8dcf-4ec8-bd30-341927544665 -->
قاعدهٔ اول: compiler برای هر lifetime در type های ورودی، یک lifetime parameter جدا می‌گذارد. reference هایی مثل `&'_ i32` و struct هایی مثل `ImportantExcerpt<'_>` به lifetime parameter نیاز دارند. چند مثال:
* `fn foo(x: &i32)` یک lifetime parameter می‌گیرد و می‌شود `fn foo<'a>(x: &'a i32)`.
* `fn foo(x: &i32, y: &i32)` دو lifetime parameter می‌گیرد و می‌شود `fn foo<'a, 'b>(x: &'a i32, y: &'b i32)`.
* `fn foo(x: &ImportantExcerpt)` دو lifetime parameter می‌گیرد و می‌شود `fn foo<'a, 'b>(x: &'a ImportantExcerpt<'b>)`.
<!-- END INTERVENTION -->

قاعدهٔ دوم: اگر دقیقاً یک input lifetime parameter داشته باشیم، همهٔ output lifetime parameter ها همان lifetime را می‌گیرند: `fn foo<'a>(x: &'a i32) -> &'a i32`.

قاعدهٔ سوم: اگر چند input lifetime parameter باشد و یکی از parameter ها `&self` یا `&mut self` باشد، یعنی در method هستیم، همهٔ output lifetime parameter ها lifetime مربوط به `self` را می‌گیرند. این قاعده نوشتن و خواندن method را راحت‌تر می‌کند چون نشانهٔ کمتری لازم است.

فرض کنیم compiler هستیم. این قاعده‌ها را روی امضای `first_word` در نمونهٔ ۱۰-۲۵ اجرا می‌کنیم. امضای اولیه هیچ lifetime ای برای reference ها ندارد:

```rust,ignore
fn first_word(s: &str) -> &str {
```

compiler طبق قاعدهٔ اول به هر parameter، lifetime خودش را می‌دهد. طبق معمول نامش را `'a` می‌گذاریم. حالا امضا این است:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &str {
```

قاعدهٔ دوم برقرار است چون دقیقاً یک input lifetime داریم. همان lifetime ورودی به خروجی هم داده می‌شود. امضا حالا به این شکل است:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

حالا همهٔ reference های امضا lifetime دارند و compiler می‌تواند بدون annotation برنامه‌نویس، تحلیل را ادامه دهد.

این بار به `longest` برگردیم که در نمونهٔ ۱۰-۲۰ هیچ lifetime parameter ی نداشت:

```rust,ignore
fn longest(x: &str, y: &str) -> &str {
```

طبق قاعدهٔ اول، هر parameter یک lifetime جدا می‌گیرد. اینجا دو parameter داریم، پس دو lifetime خواهیم داشت:

```rust,ignore
fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &str {
```

قاعدهٔ دوم برقرار نیست چون چند input lifetime داریم. قاعدهٔ سوم هم برقرار نیست، چون `longest` یک function است و هیچ parameter ی `self` نیست. بعد از هر سه قاعده هنوز lifetime مربوط به return type روشن نشده است. برای همین در نمونهٔ ۱۰-۲۰ خطای compile گرفتیم. compiler همهٔ قاعده‌های lifetime elision را بررسی کرد ولی نتوانست lifetime همهٔ reference های امضا را پیدا کند.

قاعدهٔ سوم مخصوص امضای method است. بعدی lifetime در همین موقعیت را می‌بینیم تا روشن شود چرا معمولاً در امضای method لازم نیست annotation بنویسیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-method-definitions"></a>

### در تعریف method { #in-method-definitions }

برای پیاده‌سازی method روی struct دارای lifetime، از syntax مربوط به generic type parameter استفاده می‌کنیم که در نمونهٔ ۱۰-۱۱ دیدیم. جای اعلان و استفاده از lifetime parameter به این بستگی دارد که به field مربوط است یا به parameter و خروجی method.

lifetime مربوط به field باید همیشه پس از keyword به نام `impl` اعلان شود و بعد از نام struct بیاید، چون بخشی از type مربوط به struct است.

در امضای method های block از نوع `impl`، lifetime مربوط به reference ممکن است به lifetime مربوط به field های struct وصل باشد یا مستقل باشد. قاعده‌های lifetime elision هم معمولاً annotation در امضا را غیرضروری می‌کنند. چند مثال با همان `ImportantExcerpt` نمونهٔ ۱۰-۲۴ را ببینیم.

اول method به نام `level` را می‌نویسیم. تنها parameter آن یک reference به `self` است و خروجی یک `i32` است که reference نیست:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:1st}}
```

اعلان lifetime بعد از `impl` و استفادهٔ آن بعد از نام type ضروری است، ولی طبق قاعدهٔ اول لازم نیست lifetime مربوط به reference به `self` را annotate کنیم.

نمونه‌ای که قاعدهٔ سوم در آن برقرار است:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:3rd}}
```

دو input lifetime داریم. Rust طبق قاعدهٔ اول به `&self` و `announcement` هرکدام lifetime جدا می‌دهد. بعد چون یکی از parameter ها `&self` است، return type هم lifetime آن را می‌گیرد. حالا همهٔ lifetime ها مشخص‌اند.

### lifetime به نام `'static` { #the-static-lifetime }

یک lifetime ویژه داریم: `'static`. یعنی reference موردنظر *می‌تواند* در کل مدت اجرای برنامه معتبر بماند. همهٔ string literal ها lifetime به نام `'static` دارند. می‌توانیم آن را این‌طور بنویسیم:

```rust
let s: &'static str = "I have a static lifetime.";
```

متن string در خود binary برنامه ذخیره شده و همیشه در دسترس است. برای همین lifetime همهٔ string literal ها `'static` است.

ممکن است در پیام خطا پیشنهاد استفاده از `'static` ببینید. پیش از نوشتنش بررسی کنید آیا reference واقعاً می‌تواند تمام مدت اجرای برنامه معتبر باشد و آیا اصلاً چنین رفتاری می‌خواهید. این پیشنهاد اغلب از تلاش برای ساخت dangling reference یا ناهماهنگی lifetime ها می‌آید. آن‌وقت باید مشکل اصلی را حل کنید، نه اینکه صرفاً `'static` بنویسید.

<!-- Old headings. Do not remove or links may break. -->

<a id="generic-type-parameters-trait-bounds-and-lifetimes-together"></a>

## generic type parameter، trait bound و lifetime در کنار هم { #generic-type-parameters-trait-bounds-and-lifetimes }

کوتاه ببینیم چطور generic type parameter، trait bound و lifetime را در یک function بنویسیم.

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-11-generics-traits-and-lifetimes/src/main.rs:here}}
```

این همان `longest` نمونهٔ ۱۰-۲۱ است که بلندترین string slice را می‌دهد، ولی یک parameter اضافه به نام `ann` و از generic type به نام `T` دارد. طبق clause از نوع `where`، هر type ی که `Display` را پیاده کرده باشد می‌تواند جای آن بیاید. چون parameter اضافه را با `{}` چاپ می‌کنیم، trait bound به نام `Display` لازم است. lifetime هم نوعی generic است، پس اعلان `'a` و generic type parameter به نام `T` هر دو در یک فهرست داخل angle bracket بعد از نام function می‌آیند.

{{#quiz ../quizzes/ch10-03-lifetimes-sec2.toml}}

### جمع‌بندی { #summary }

در این فصل موضوع‌های زیادی دیدیم. با generic type parameter می‌توانید بدون تکرار، کدی بنویسید که روی چند type کار کند. trait و trait bound تضمین می‌کنند این type ها رفتار موردنیاز کد را داشته باشند. با lifetime annotation هم مطمئن می‌شویم این کد انعطاف‌پذیر dangling reference نمی‌سازد. همهٔ این تحلیل در compile time انجام می‌شود و اثری بر کارایی در runtime ندارد.

هنوز چیزهای بیشتری برای یادگیری هست. فصل ۱۸ trait object را نشان می‌دهد که راه دیگری برای استفاده از trait است. برای حالت‌های پیچیده‌تر lifetime annotation که فقط در موقعیت‌های پیشرفته لازم می‌شوند، [Rust Reference][reference] را بخوانید. در فصل بعد test می‌نویسیم تا مطمئن شویم برنامه همان‌طور که می‌خواهیم کار می‌کند.

[references-and-borrowing]: ch04-02-references-and-borrowing.html#references-and-borrowing
[lifetime-permissions]: ch04-02-references-and-borrowing.html#permissions-are-returned-at-the-end-of-a-references-lifetime
[string-slices-as-parameters]: ch04-04-slices.html#string-slices-as-parameters
[reference]: https://doc.rust-lang.org/reference/trait-bounds.html
