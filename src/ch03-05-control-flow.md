## control flow { #control-flow }

در بیشتر زبان‌های برنامه‌نویسی دو کار پایه داریم. می‌توانیم کدی را وقتی یک شرط `true` است اجرا کنیم، یا تا وقتی شرط `true` است چند بار همان کد را اجرا کنیم. در Rust برای کنترل ترتیب اجرا، بیشتر از expressionهای `if` و loopها استفاده می‌کنیم.

### expressionهای if { #if-expressions }

با یک expression از نوع `if`، می‌توانیم بسته به یک شرط مسیر اجرای برنامه را تعیین کنیم. شرط را می‌نویسیم و مشخص می‌کنیم در صورت برقرار بودن آن، کدام block کد اجرا شود. اگر شرط برقرار نباشد، آن block اجرا نمی‌شود.

برای امتحان `if`، در پوشهٔ _projects_ پروژه‌ای به نام _branches_ بسازید. کد زیر را در _src/main.rs_ وارد کنید.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/src/main.rs}}
```

هر expression از نوع `if` با keyword به نام `if` و بعد یک شرط شروع می‌شود. شرط این نمونه بررسی می‌کند که مقدار variable به نام `number` کمتر از ۵ هست یا نه. درست بعد از شرط، کدی را که باید در صورت `true` بودن اجرا شود داخل آکولاد می‌گذاریم. گاهی به هر یک از این blockها _arm_ می‌گویند، مثل armهای `match` در [«مقایسهٔ حدس با عدد مخفی»][comparing-the-guess-to-the-secret-number]<!-- ignore --> از فصل ۲.

می‌توانیم یک expression از نوع `else` هم اضافه کنیم تا اگر نتیجهٔ شرط `false` شد، برنامه یک block دیگر را اجرا کند. ما در این نمونه همین کار را کرده‌ایم. اگر `else` نگذارید و شرط `false` شود، برنامه از block مربوط به `if` رد می‌شود و سراغ کد بعدی می‌رود.

کد را اجرا کنید. باید خروجی زیر را ببینید.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/output.txt}}
```

مقدار `number` را طوری تغییر دهید که شرط `false` شود تا ببینیم چه اتفاقی می‌افتد.

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/src/main.rs:here}}
```

دوباره برنامه را اجرا کنید و خروجی را ببینید.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/output.txt}}
```

شرط در این کد حتماً باید `bool` باشد. اگر type آن `bool` نباشد، خطا می‌گیریم. برای نمونه، کد زیر را اجرا کنید.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/src/main.rs}}
```

این بار نتیجهٔ شرط `if` مقدار `3` است و Rust خطا می‌دهد.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/output.txt}}
```

خطا می‌گوید Rust انتظار `bool` داشت ولی integer گرفت. برخلاف زبان‌هایی مثل Ruby و JavaScript، زبان Rust خودکار مقدارهای دیگر را به Boolean تبدیل نمی‌کند. شرط `if` را باید صریحاً به‌صورت Boolean بنویسید. برای مثال، اگر بخواهیم block مربوط به `if` فقط وقتی اجرا شود که عدد برابر `0` نیست، expression را این‌طور تغییر می‌دهیم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-29-if-not-equal-0/src/main.rs}}
```

اجرای این کد، `number was something other than zero` را چاپ می‌کند.

#### رسیدگی به چند شرط با else if { #handling-multiple-conditions-with-else-if }

با ترکیب `if` و `else` در یک expression به شکل `else if`، می‌توانید چند شرط داشته باشید.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/src/main.rs}}
```

این برنامه چهار مسیر ممکن دارد. با اجرای آن، خروجی زیر را می‌بینید.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/output.txt}}
```

برنامه هر `if` را به‌ترتیب بررسی می‌کند و بدنهٔ اولین شرط با نتیجهٔ `true` را اجرا می‌کند. ۶ بر ۲ هم بخش‌پذیر است، اما خروجی `number is divisible by 2` را نمی‌بینیم. متن `number is not divisible by 4, 3, or 2` از block مربوط به `else` هم چاپ نمی‌شود. Rust فقط block اولین شرط `true` را اجرا می‌کند و بعد از آن شرط‌های دیگر را بررسی نمی‌کند.

تعداد زیاد expressionهای `else if` خواندن کد را سخت می‌کند. اگر چند مورد دارید، شاید refactor کردن کد کمک کند. در فصل ۶ با `match` آشنا می‌شوید که در Rust ابزار خوبی برای چنین branchingی است.

#### استفاده از if در statement مربوط به let { #using-if-in-a-let-statement }

چون `if` یک expression است، می‌توانیم آن را سمت راست statement از نوع `let` بگذاریم تا نتیجه را به یک variable بدهیم. Listing 3-2 همین کار را نشان می‌دهد.

<Listing number="3-2" file-name="src/main.rs" caption="دادن نتیجهٔ یک expression از نوع `if` به variable">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-02/src/main.rs}}
```

</Listing>

مقداری که به `number` bind می‌شود به نتیجهٔ `if` بستگی دارد. کد را اجرا کنید تا نتیجه را ببینید.

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-02/output.txt}}
```

یادتان باشد مقدار یک block از آخرین expression می‌آید. خود یک عدد هم expression است. اینجا مقدار کل `if` به blockی بستگی دارد که اجرا می‌شود. نتیجهٔ هر arm از `if` باید type مشترکی داشته باشد. در Listing 3-2، نتیجهٔ arm مربوط به `if` و arm مربوط به `else` هر دو integer از نوع `i32` بودند. اگر typeها جور نباشند، مثل مثال بعدی خطا می‌گیریم.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/src/main.rs}}
```

این کد compile نمی‌شود. armهای `if` و `else` مقدارهایی با typeهای ناسازگار دارند و Rust دقیقاً محل مشکل را نشان می‌دهد.

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/output.txt}}
```

expression داخل block مربوط به `if` یک integer می‌دهد و expression مربوط به `else` یک string. هر variable فقط یک type دارد و Rust باید در compile time دقیقاً type مربوط به `number` را بداند. این‌طور compiler می‌تواند هر جا `number` را به کار بردیم سازگاری type را بررسی کند. اگر type مربوط به `number` تازه در runtime معلوم می‌شد، چنین بررسی‌ای ممکن نبود. دنبال کردن چند type احتمالی برای هر variable، compiler را پیچیده‌تر می‌کرد و تضمین‌های کمتری دربارهٔ کد می‌داد.

{{#quiz ../quizzes/ch03-05-control-flow-sec1-if.toml}}

### تکرار با loop { #repetition-with-loops }

اغلب می‌خواهیم یک block کد را بیش از یک بار اجرا کنیم. Rust چند نوع _loop_ دارد که بدنه را تا آخر اجرا می‌کنند و دوباره از اول شروع می‌کنند. برای آزمایش loopها پروژهٔ تازه‌ای به نام _loops_ بسازید.

سه نوع loop در Rust داریم: `loop`، `while` و `for`. هر کدام را امتحان می‌کنیم.

#### تکرار کد با loop { #repeating-code-with-loop }

keyword به نام `loop` به Rust می‌گوید یک block کد را پی‌درپی اجرا کند. این تکرار تا وقتی که صریحاً آن را متوقف کنید ادامه دارد.

برای نمونه، فایل _src/main.rs_ در پوشهٔ _loops_ را به این شکل تغییر دهید.

<span class="filename">نام فایل: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-loop/src/main.rs}}
```

با اجرای برنامه، `again!` پشت‌سرهم چاپ می‌شود تا برنامه را دستی قطع کنیم. بیشتر terminalها از میان‌بر <kbd>ctrl</kbd>-<kbd>C</kbd> برای قطع برنامه‌ای که در loop بی‌پایان مانده پشتیبانی می‌کنند. امتحان کنید.

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-32-loop
cargo run
CTRL-C
-->

```console
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.08s
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

علامت `^C` نشان می‌دهد کجا <kbd>ctrl</kbd>-<kbd>C</kbd> را زده‌اید.

بسته به اینکه هنگام رسیدن interrupt signal برنامه کجای loop باشد، ممکن است بعد از `^C` باز هم `again!` را ببینید.

با خود کد هم می‌توان از loop بیرون آمد. با keyword به نام `break` در بدنهٔ loop می‌گوییم تکرار کجا تمام شود. در بازی حدس عدد، در بخش [«خروج از بازی بعد از حدس درست»][quitting-after-a-correct-guess]<!-- ignore --> از فصل ۲، همین کار را کردیم تا با حدس درست بازی تمام شود.

در بازی از `continue` هم استفاده کردیم. این keyword باعث می‌شود باقی کد دور فعلی loop اجرا نشود و برنامه به دور بعدی برود.

#### برگرداندن مقدار از loop { #returning-values-from-loops }

یکی از کاربردهای `loop` تکرار کاری است که ممکن است همان بار اول موفق نشود، مثل بررسی اینکه کار یک thread تمام شده است یا نه. شاید لازم باشد نتیجهٔ کار را هم از loop بیرون بیاورید و در ادامهٔ کد به کار ببرید. برای این کار، مقدار مورد نظر را بعد از expression به نام `break` می‌نویسیم. آن مقدار نتیجهٔ loop می‌شود.

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-33-return-value-from-loop/src/main.rs}}
```

قبل از loop، variable به نام `counter` را تعریف می‌کنیم و مقدار اولیهٔ `0` می‌دهیم. بعد `result` را برای نگه داشتن مقدار برگشتی از loop تعریف می‌کنیم. در هر دور، `1` به `counter` اضافه می‌کنیم و می‌سنجیم آیا `counter` برابر `10` شده یا نه. اگر شده باشد، `break` را با مقدار `counter * 2` به کار می‌بریم. بعد از loop با semicolon، statement مربوط به مقداردهی `result` را تمام می‌کنیم. در آخر مقدار `result`، یعنی `20`، را چاپ می‌کنیم.

از داخل loop می‌توانید `return` هم کنید. `break` فقط از loop مربوطه خارج می‌شود و `return` کل function فعلی را تمام می‌کند.

> **نکته** semicolon بعد از `break counter * 2` اختیاری است. هم `break` و هم `return` می‌توانند یک expression اختیاری بگیرند و هر دو control flow را عوض می‌کنند. کد بعد از `break` یا `return` در همان مسیر اجرا نمی‌شود. برای همین در این نمونه می‌توانیم semicolon را بگذاریم یا برداریم.

<!-- Old headings. Do not remove or links may break. -->
<a id="loop-labels-to-disambiguate-between-multiple-loops"></a>

#### مشخص کردن loop با loop label { #disambiguating-with-loop-labels }

وقتی loopها داخل هم هستند، `break` و `continue` روی داخلی‌ترین loop در آن نقطه اثر می‌گذارند. برای تعیین یک loop دیگر، به آن _loop label_ بدهید و label را کنار `break` یا `continue` بیاورید. loop label باید با یک single quote شروع شود. این نمونه دو loop تودرتو دارد.

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/src/main.rs}}
```

loop بیرونی label به نام `'counting_up` دارد و از صفر تا ۲ می‌شمارد. loop داخلی بدون label، از ۱۰ تا ۹ می‌شمارد. اولین `break` که label ندارد فقط loop داخلی را تمام می‌کند. statement به‌شکل `break 'counting_up;` از loop بیرونی بیرون می‌آید. خروجی این است.

```console
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="conditional-loops-with-while"></a>

#### ساده کردن loop شرطی با while { #streamlining-conditional-loops-with-while }

خیلی وقت‌ها لازم است در loop شرطی را بررسی کنیم. تا وقتی شرط `true` باشد، loop اجرا می‌شود. وقتی شرط دیگر `true` نباشد، با `break` تکرار را متوقف می‌کنیم. می‌توانید همین رفتار را با ترکیب `loop`، `if`، `else` و `break` بنویسید و امتحان کنید. این الگو به‌قدری رایج است که Rust سازوکار داخلی `while` را برای آن دارد. در Listing 3-3 با `while` سه دور از شمارش معکوس را اجرا می‌کنیم و بعد از خروج پیام چاپ می‌کنیم.

<Listing number="3-3" file-name="src/main.rs" caption="اجرای کد با while تا وقتی شرط `true` است">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-03/src/main.rs}}
```

</Listing>

با این شکل، تودرتویی لازم برای ترکیب `loop`، `if`، `else` و `break` کم می‌شود و کد واضح‌تر است. تا وقتی شرط `true` است بدنه اجرا می‌شود و در غیر این صورت loop تمام می‌شود.

#### پیمایش collection با for { #looping-through-a-collection-with-for }

با `while` می‌شود روی عضوهای یک collection، مثلاً array، حرکت کرد. برای نمونه، loop در Listing 3-4 عضوهای array به نام `a` را چاپ می‌کند.

<Listing number="3-4" file-name="src/main.rs" caption="پیمایش عضوهای یک collection با loop از نوع `while`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-04/src/main.rs}}
```

</Listing>

کد از index به مقدار `0` شروع می‌کند و عضوها را یکی‌یکی جلو می‌رود تا از آخرین index بگذرد. یعنی وقتی `index < 5` دیگر `true` نباشد، متوقف می‌شود. اجرای کد همهٔ عضوها را چاپ می‌کند.

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-04/output.txt}}
```

هر پنج مقدار array در terminal دیده می‌شود. در نهایت `index` به `5` می‌رسد، ولی loop پیش از تلاش برای خواندن مقدار ششم متوقف می‌شود.

این روش جای خطا دارد. اگر index یا شرط اشتباه باشد، برنامه ممکن است panic کند. مثلاً اگر array به نام `a` را چهارعضوی کنید اما شرط را به `while index < 4` تغییر ندهید، برنامه panic می‌کند. در هر دور نیز compiler بررسی‌ای در runtime اضافه می‌کند تا معلوم شود index داخل بازهٔ array است. این کار می‌تواند هزینهٔ اضافی داشته باشد.

راه کوتاه‌تر یک loop از نوع `for` است که کد را برای هر عضو collection اجرا می‌کند. Listing 3-5 شکل آن را نشان می‌دهد.

<Listing number="3-5" file-name="src/main.rs" caption="پیمایش عضوهای یک collection با loop از نوع `for`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-05/src/main.rs}}
```

</Listing>

با اجرای کد همان خروجی Listing 3-4 را می‌بینیم. مهم‌تر اینکه دیگر لازم نیست نگران عبور از انتهای array یا جا انداختن عضوها باشیم. machine code حاصل از `for` هم می‌تواند کارآمدتر باشد، چون در هر دور نیازی به مقایسهٔ index با طول array نیست.

با loop از نوع `for` لازم نیست بعد از تغییر تعداد مقدارهای array جای دیگری را هم عوض کنید، کاری که در Listing 3-4 لازم بود.

ایمنی و کوتاهی `for` باعث شده این نوع loop در Rust بیشتر از بقیه استفاده شود. حتی اگر بخواهید کدی را تعداد مشخصی بار اجرا کنید، مثل شمارش معکوس با `while` در Listing 3-3، بیشتر برنامه‌نویس‌های Rust از `for` استفاده می‌کنند. برای این کار می‌توان از `Range` در standard library کمک گرفت. `Range` عددها را به‌ترتیب از عدد شروع تا پیش از عدد پایان می‌دهد.

این هم شمارش معکوس با `for` و method به نام `rev` که جهت range را برعکس می‌کند.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-34-for-range/src/main.rs}}
```

این نسخه خواناتر است، نه؟

{{#quiz ../quizzes/ch03-05-control-flow-sec2-loops.toml}}

## جمع‌بندی { #summary }

به پایان فصل رسیدید! در این فصل variable، data typeهای scalar و compound، function، comment، expressionهای `if` و loopها را یاد گرفتید. برای تمرین، برنامه‌هایی بنویسید که این کارها را انجام دهند.

- دما را بین Fahrenheit و Celsius تبدیل کنند.
- عدد *n*ام Fibonacci را پیدا کنند.
- با استفاده از تکرار، متن ترانهٔ «The Twelve Days of Christmas» را چاپ کنند.

در فصل بعد سراغ ownership می‌رویم، مفهومی که در بیشتر زبان‌های برنامه‌نویسی به شکل Rust وجود ندارد.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[quitting-after-a-correct-guess]: ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess
