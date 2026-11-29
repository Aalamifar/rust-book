<!-- Old headings. Do not remove or links may break. -->

<a id="treating-smart-pointers-like-regular-references-with-the-deref-trait"></a>
<a id="treating-smart-pointers-like-regular-references-with-deref"></a>

## رفتار smart pointerها مانند referenceهای معمولی { #treating-smart-pointers-like-regular-references }

پیاده‌سازی trait `Deref` به شما امکان می‌دهد رفتار **Dereference Operator** یعنی `*` را سفارشی کنید (آن را با عملگر ضرب یا Glob اشتباه نگیرید). اگر trait `Deref` را به‌گونه‌ای پیاده‌سازی کنید که یک smart pointer مانند reference معمولی رفتار کند، می‌توانید کدی بنویسید که با referenceها کار می‌کند و سپس همان کد را با smart pointerها نیز به کار ببرید.

ابتدا بررسی می‌کنیم Dereference Operator با referenceهای معمولی چگونه کار می‌کند. سپس تلاش می‌کنیم type سفارشی‌ای تعریف کنیم که مانند `Box<T>` رفتار کند و ببینیم چرا Dereference Operator به‌صورت پیش‌فرض با type جدید ما مانند یک reference رفتار نمی‌کند. در ادامه بررسی می‌کنیم پیاده‌سازی trait `Deref` چگونه باعث می‌شود smart pointerها رفتاری شبیه referenceها داشته باشند. در پایان نیز با قابلیت **deref coercion** در Rust آشنا می‌شویم و می‌بینیم چگونه کار با referenceها و smart pointerها را ساده‌تر می‌کند.

<!-- Old headings. Do not remove or links may break. -->

<a id="following-the-pointer-to-the-value-with-the-dereference-operator"></a>
<a id="following-the-pointer-to-the-value"></a>

### دنبال‌کردن reference تا رسیدن به مقدار { #following-the-reference-to-the-value }

یک reference معمولی نوعی pointer است و می‌توان pointer را مانند پیکانی در نظر گرفت که به مقداری در محل دیگری از حافظه اشاره می‌کند. در Listing 15-6 یک reference به مقدار `i32` ایجاد می‌کنیم و سپس با استفاده از Dereference Operator، reference را دنبال می‌کنیم تا به مقدار مورد اشاره برسیم.

<Listing number="15-6" file-name="src/main.rs" caption="استفاده از Dereference Operator برای دنبال‌کردن یک reference تا مقدار `i32` مورد اشاره">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-06/src/main.rs}}
```

</Listing>

متغیر `x` مقدار `5` از نوع `i32` را نگه می‌دارد. متغیر `y` را برابر با referenceای به `x` قرار می‌دهیم. می‌توانیم بررسی کنیم که مقدار `x` برابر با `5` است. اما اگر بخواهیم دربارهٔ مقدار داخل `y` یک Assertion بنویسیم، باید از `*y` استفاده کنیم تا reference را دنبال کرده و به مقداری برسیم که به آن اشاره می‌کند؛ به این عمل **Dereference** می‌گویند. به این ترتیب compiler می‌تواند مقدار واقعی را مقایسه کند. پس از Dereference کردن `y`، به مقدار عددی‌ای دسترسی داریم که `y` به آن اشاره می‌کند و می‌توانیم آن را با `5` مقایسه کنیم.

اگر به‌جای آن تلاش کنیم `assert_eq!(5, y);` را بنویسیم، با خطای Compile زیر روبه‌رو می‌شویم:

```console
{{#include ../listings/ch15-smart-pointers/output-only-01-comparing-to-reference/output.txt}}
```

مقایسهٔ یک عدد با referenceای به یک عدد مجاز نیست؛ زیرا این دو type متفاوتی دارند. باید از Dereference Operator استفاده کنیم تا reference را دنبال کرده و به مقداری برسیم که به آن اشاره می‌کند.

### استفاده از `Box<T>` مانند reference { #using-boxt-like-a-reference }

می‌توانیم کد Listing 15-6 را به‌گونه‌ای بازنویسی کنیم که به‌جای reference از `Box<T>` استفاده کند. Dereference Operator روی `Box<T>` در Listing 15-7 دقیقاً مانند Dereference Operator روی reference در Listing 15-6 عمل می‌کند.

<Listing number="15-7" file-name="src/main.rs" caption="استفاده از Dereference Operator روی یک `Box<i32>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-07/src/main.rs}}
```

</Listing>

تفاوت اصلی Listing 15-7 با Listing 15-6 این است که در اینجا `y` را نمونه‌ای از یک Box قرار می‌دهیم که به نسخهٔ Copyشده‌ای از مقدار `x` اشاره می‌کند؛ نه referenceای که مستقیماً به مقدار `x` اشاره داشته باشد. در Assertion آخر می‌توانیم از Dereference Operator استفاده کنیم تا pointer داخل Box را دنبال کنیم؛ درست همان‌طور که وقتی `y` یک reference بود این کار را انجام دادیم. در ادامه با تعریف type مخصوص خودمان برای Box بررسی می‌کنیم چه ویژگی‌ای در `Box<T>` باعث می‌شود بتوانیم از Dereference Operator استفاده کنیم.

### تعریف smart pointer سفارشی { #defining-our-own-smart-pointer }

برای درک تفاوت رفتار پیش‌فرض smart pointerها با referenceها، یک Wrapper type مشابه `Box<T>` موجود در standard library می‌سازیم. سپس بررسی می‌کنیم چگونه قابلیت استفاده از Dereference Operator را به آن اضافه کنیم.

> نکته: میان type `MyBox<T>` که قرار است بسازیم و `Box<T>` واقعی یک تفاوت مهم وجود دارد: نسخهٔ ما داده را روی heap ذخیره نمی‌کند. در این مثال روی `Deref` تمرکز داریم؛ بنابراین محل واقعی ذخیره‌سازی داده در مقایسه با رفتار pointerمانند آن اهمیت کمتری دارد.

type `Box<T>` در نهایت به‌صورت یک Tuple struct با یک عضو تعریف شده است؛ بنابراین در Listing 15-8 نیز type `MyBox<T>` را به همین شکل تعریف می‌کنیم. همچنین function `new` را تعریف می‌کنیم تا با function `new` موجود در `Box<T>` مطابقت داشته باشد.

<Listing number="15-8" file-name="src/main.rs" caption="تعریف type `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-08/src/main.rs:here}}
```

</Listing>

یک struct به نام `MyBox` تعریف می‌کنیم و parameter Generic به نام `T` را مشخص می‌کنیم؛ زیرا می‌خواهیم type ما بتواند مقدارهایی از هر typeای را نگه دارد. type `MyBox` یک Tuple struct با یک عضو از نوع `T` است. function `MyBox::new` یک parameter از نوع `T` دریافت می‌کند و یک نمونه از `MyBox` برمی‌گرداند که مقدار ورودی را در خود نگه می‌دارد.

بیایید function `main` در Listing 15-7 را به Listing 15-8 اضافه کنیم و آن را تغییر دهیم تا به‌جای `Box<T>` از typeای که تعریف کرده‌ایم، یعنی `MyBox<T>`، استفاده کند. کد Listing 15-9 Compile نمی‌شود؛ زیرا Rust نمی‌داند چگونه `MyBox` را Dereference کند.

<Listing number="15-9" file-name="src/main.rs" caption="تلاش برای استفاده از `MyBox<T>` مانند referenceها و `Box<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-09/src/main.rs:here}}
```

</Listing>

خطای Compile حاصل به این شکل است:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-09/output.txt}}
```

نمی‌توان type `MyBox<T>` را Dereference کرد؛ زیرا هنوز این قابلیت را برای type خود پیاده‌سازی نکرده‌ایم. برای فعال‌کردن Dereference با عملگر `*`، باید trait `Deref` را پیاده‌سازی کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="treating-a-type-like-a-reference-by-implementing-the-deref-trait"></a>

### پیاده‌سازی trait `Deref` { #implementing-the-deref-trait }

همان‌طور که در بخش [«پیاده‌سازی یک trait برای یک type»][impl-trait]<!-- ignore --> در فصل ۱۰ گفتیم، برای پیاده‌سازی یک trait باید پیاده‌سازی متدهای الزامی آن را ارائه کنیم. trait `Deref` که در standard library تعریف شده، از ما می‌خواهد متدی به نام `deref` پیاده‌سازی کنیم. این متد `self` را borrow می‌کند و referenceای به دادهٔ داخلی برمی‌گرداند. در Listing 15-10 پیاده‌سازی `Deref` را می‌بینید که باید به تعریف `MyBox<T>` اضافه کنیم.

<Listing number="15-10" file-name="src/main.rs" caption="پیاده‌سازی trait `Deref` برای `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-10/src/main.rs:here}}
```

</Listing>

Syntax به‌شکل `type Target = T;` یک Associated type تعریف می‌کند تا trait `Deref` از آن استفاده کند. Associated typeها روش متفاوتی برای تعریف یک parameter Generic هستند؛ اما فعلاً نیازی نیست نگران آن‌ها باشید. در فصل ۲۰ با جزئیات بیشتری آن‌ها را بررسی خواهیم کرد.

بدنهٔ متد `deref` را با `&self.0` پر می‌کنیم تا referenceای به مقداری برگرداند که می‌خواهیم با عملگر `*` به آن دسترسی پیدا کنیم. به یاد بیاورید که در بخش [«ایجاد typeهای متفاوت با Tuple structها»][tuple-structs]<!-- ignore --> در فصل ۵ گفتیم `.0` به اولین مقدار در یک Tuple struct دسترسی پیدا می‌کند. اکنون function `main` در Listing 15-9 که روی مقدار `MyBox<T>` از عملگر `*` استفاده می‌کند، Compile می‌شود و Assertionها نیز موفق خواهند بود!

بدون trait `Deref`، compiler فقط می‌تواند referenceهای `&` را Dereference کند. متد `deref` این امکان را به compiler می‌دهد که مقداری از هر typeای را که trait `Deref` را پیاده‌سازی کرده است دریافت کند و متد `deref` آن را فراخوانی کند تا referenceای به دست آورد که می‌داند چگونه آن را Dereference کند.

وقتی در Listing 15-9 عبارت `*y` را نوشتیم، Rust در پشت صحنه در واقع کد زیر را اجرا کرد:

```rust,ignore
*(y.deref())
```

Rust عملگر `*` را با فراخوانی متد `deref` و سپس یک Dereference معمولی جایگزین می‌کند؛ بنابراین لازم نیست خودمان به این فکر کنیم که آیا باید متد `deref` را فراخوانی کنیم یا نه. این قابلیت Rust اجازه می‌دهد کدی بنویسیم که چه با یک reference معمولی و چه با typeای که `Deref` را پیاده‌سازی کرده است، به‌شکل یکسان کار کند.

اینکه متد `deref` یک reference به مقدار برمی‌گرداند و Dereference معمولی بیرون از پرانتز در عبارت `*(y.deref())` همچنان لازم است، به سیستم ownership مربوط می‌شود. اگر متد `deref` به‌جای reference، خود مقدار را برمی‌گرداند، مقدار از `self` Move می‌شد. در این مثال و در بیشتر موقعیت‌هایی که از Dereference Operator استفاده می‌کنیم، نمی‌خواهیم مالکیت مقدار داخلی `MyBox<T>` را از آن بگیریم.

توجه کنید که هر بار در کد از عملگر `*` استفاده می‌کنیم، این عملگر فقط یک بار با فراخوانی متد `deref` و سپس یک بار با عملگر `*` جایگزین می‌شود. از آنجا که جایگزینی عملگر `*` به‌صورت بازگشتی و بی‌نهایت ادامه پیدا نمی‌کند، در نهایت به داده‌ای از نوع `i32` می‌رسیم که با مقدار `5` در `assert_eq!` در Listing 15-9 مطابقت دارد.

<!-- Old headings. Do not remove or links may break. -->

<a id="implicit-deref-coercions-with-functions-and-methods"></a>
<a id="using-deref-coercions-in-functions-and-methods"></a>

### استفاده از deref coercion در functionها و methodها { #using-deref-coercion-in-functions-and-methods }

**deref coercion** یک reference به typeای که trait `Deref` را پیاده‌سازی کرده است، به referenceای از type دیگر تبدیل می‌کند. برای مثال، deref coercion می‌تواند `&String` را به `&str` تبدیل کند؛ زیرا `String`، trait `Deref` را به‌گونه‌ای پیاده‌سازی کرده است که `&str` برمی‌گرداند. deref coercion قابلیتی برای ساده‌ترکردن فراخوانی functionها و methodهاست که Rust هنگام ارسال argument‌ها انجام می‌دهد و فقط برای typeهایی کار می‌کند که trait `Deref` را پیاده‌سازی کرده باشند. این تبدیل زمانی به‌صورت خودکار انجام می‌شود که referenceای به مقدار متعلق به یک type مشخص را به function یا methodای ارسال کنیم، اما type آن با type parameter تعریف‌شده در آن function یا method مطابقت نداشته باشد. در این حالت، زنجیره‌ای از فراخوانی‌های متد `deref`، type ورودی را به type موردنیاز parameter تبدیل می‌کند.

deref coercion به Rust اضافه شده است تا برنامه‌نویسان هنگام نوشتن فراخوانی functionها و methodها مجبور نباشند تعداد زیادی reference و Dereference صریح با `&` و `*` اضافه کنند. این قابلیت همچنین کمک می‌کند کد بیشتری بنویسیم که هم با referenceها و هم با smart pointerها کار کند.

برای مشاهدهٔ deref coercion در عمل، از type `MyBox<T>` که در Listing 15-8 تعریف کردیم و پیاده‌سازی `Deref` که در Listing 15-10 به آن اضافه کردیم استفاده می‌کنیم. Listing 15-11 تعریف functionای را نشان می‌دهد که یک parameter از نوع String Slice دارد.

<Listing number="15-11" file-name="src/main.rs" caption="function `hello` با parameter `name` از نوع `&str`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-11/src/main.rs:here}}
```

</Listing>

می‌توانیم function `hello` را با یک String Slice به‌عنوان argument فراخوانی کنیم؛ برای مثال `hello("Rust");`. deref coercion این امکان را فراهم می‌کند که function `hello` را با referenceای به مقداری از نوع `MyBox<String>` نیز فراخوانی کنیم؛ همان‌طور که در Listing 15-12 می‌بینید.

<Listing number="15-12" file-name="src/main.rs" caption="فراخوانی `hello` با referenceای به مقدار `MyBox<String>` که به‌لطف deref coercion امکان‌پذیر است">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-12/src/main.rs:here}}
```

</Listing>

در اینجا function `hello` را با argument `&m` فراخوانی می‌کنیم که referenceای به مقدار `MyBox<String>` است. از آنجا که در Listing 15-10، trait `Deref` را برای `MyBox<T>` پیاده‌سازی کردیم، Rust می‌تواند با فراخوانی `deref`، مقدار `&MyBox<String>` را به `&String` تبدیل کند. standard library پیاده‌سازی‌ای از `Deref` برای `String` ارائه می‌کند که یک String Slice برمی‌گرداند؛ این موضوع در API Documentation مربوط به `Deref` آمده است. سپس Rust دوباره `deref` را فراخوانی می‌کند تا `&String` را به `&str` تبدیل کند؛ typeای که با تعریف function `hello` مطابقت دارد.

اگر Rust قابلیت deref coercion را پیاده‌سازی نکرده بود، برای فراخوانی `hello` با مقداری از نوع `&MyBox<String>` باید به‌جای کد Listing 15-12، کد Listing 15-13 را می‌نوشتیم.

<Listing number="15-13" file-name="src/main.rs" caption="کدی که در نبود deref coercion در Rust باید می‌نوشتیم">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-13/src/main.rs:here}}
```

</Listing>

عبارت `(*m)` مقدار `MyBox<String>` را به `String` Dereference می‌کند. سپس `&` و `[..]` یک String Slice از `String` می‌سازند که تمام رشته را در بر می‌گیرد تا با Signature function `hello` مطابقت داشته باشد. خواندن، نوشتن و درک این کد بدون deref coercion به‌دلیل وجود تمام این نمادها دشوارتر است. deref coercion اجازه می‌دهد Rust این تبدیل‌ها را به‌صورت خودکار برای ما انجام دهد.

وقتی trait `Deref` برای typeهای درگیر تعریف شده باشد، Rust typeها را بررسی می‌کند و هر چند بار که لازم باشد از `Deref::deref` استفاده می‌کند تا referenceای با type موردنیاز parameter به دست آورد. تعداد دفعاتی که باید `Deref::deref` درج شود در compile time مشخص می‌شود؛ بنابراین استفاده از deref coercion هیچ جریمهٔ عملکردی در runtime ندارد!

<!-- Old headings. Do not remove or links may break. -->

<a id="how-deref-coercion-interacts-with-mutability"></a>

### رفتار deref coercion با mutable referenceها { #handling-deref-coercion-with-mutable-references }

همان‌طور که از trait `Deref` برای بازنویسی رفتار عملگر `*` روی immutable referenceها استفاده می‌کنید، می‌توانید از trait `DerefMut` نیز برای بازنویسی رفتار عملگر `*` روی mutable referenceها استفاده کنید.

Rust در سه حالت زیر و با توجه به typeها و پیاده‌سازی traitها، deref coercion را انجام می‌دهد:

1. از `&T` به `&U`، وقتی `T: Deref<Target=U>` باشد.
2. از `&mut T` به `&mut U`، وقتی `T: DerefMut<Target=U>` باشد.
3. از `&mut T` به `&U`، وقتی `T: Deref<Target=U>` باشد.

دو حالت اول مشابه یکدیگرند و تفاوتشان در mutable بودن reference در حالت دوم است. حالت اول می‌گوید اگر `&T` داشته باشید و `T`، trait `Deref` را برای typeای به نام `U` پیاده‌سازی کرده باشد، می‌توانید به‌صورت شفاف `&U` به دست آورید. حالت دوم می‌گوید همین deref coercion برای mutable referenceها نیز انجام می‌شود.

حالت سوم کمی پیچیده‌تر است: Rust یک mutable reference را نیز به immutable reference تبدیل می‌کند. اما عکس این کار **ممکن نیست**؛ immutable referenceها هرگز به mutable reference تبدیل نمی‌شوند. طبق قوانین borrowing، اگر یک mutable reference داشته باشید، آن reference باید تنها reference به آن داده باشد؛ در غیر این صورت برنامه Compile نخواهد شد. تبدیل یک mutable reference به یک immutable reference هرگز قوانین borrowing را نقض نمی‌کند. اما تبدیل یک immutable reference به mutable reference مستلزم آن است که reference اولیه تنها immutable reference به آن داده باشد؛ درحالی‌که قوانین borrowing چنین چیزی را تضمین نمی‌کنند. بنابراین Rust نمی‌تواند فرض کند تبدیل یک immutable reference به mutable reference امکان‌پذیر است.

{{#quiz ../quizzes/ch15-02-deref.toml}}

[impl-trait]: ch10-02-traits.html#implementing-a-trait-on-a-type
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
