## کجا می‌توانیم از pattern استفاده کنیم؟ { #all-the-places-patterns-can-be-used }

تا اینجا بارها از pattern استفاده کرده‌اید، شاید بدون اینکه متوجه شده باشید. در این بخش همهٔ جاهایی را می‌بینیم که در Rust می‌توان pattern نوشت.

### شاخه‌های match { #match-arms }

همان‌طور که در فصل ۶ دیدیم، در هر arm یا شاخهٔ یک expression از نوع `match` از pattern استفاده می‌کنیم. اول keyword به نام `match` می‌آید، بعد مقداری که می‌خواهیم بررسی کنیم و سپس یک یا چند arm. هر arm یک pattern دارد و یک expression که اگر مقدار با آن pattern جور باشد، اجرا می‌شود.

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre><code>match <em>VALUE</em> {
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
}</code></pre>

برای مثال، این expression از Listing 6-5 را ببینید. مقدار `Option<i32>` در variable به نام `x` با pattern های `match` مقایسه می‌شود.

```rust,ignore
match x {
    None => None,
    Some(i) => Some(i + 1),
}
```

در این `match`، بخش‌های `None` و `Some(i)` در سمت چپ پیکان‌ها همان pattern ها هستند.

یک `match` باید _exhaustive_ باشد، یعنی همهٔ حالت‌های ممکنِ مقدار ورودی را پوشش دهد. یک راه این است که در شاخهٔ آخر یک pattern برای پذیرش همهٔ مقدارهای باقی‌مانده بگذاریم. برای مثال، نام یک variable با هر مقداری جور می‌شود و تمام حالت‌هایی را که هنوز بررسی نشده‌اند پوشش می‌دهد.

pattern به‌شکل `_` هم با هر مقداری جور می‌شود و آن مقدار را جایی نگه نمی‌دارد. برای همین در شاخهٔ آخر `match` زیاد به کار می‌رود. مثلاً وقتی می‌خواهید هر مقداری را که صریحاً مشخص نکرده‌اید نادیده بگیرید، می‌توانید از `_` استفاده کنید. جلوتر در [بخش نادیده گرفتن مقدارها در pattern][ignoring-values-in-a-pattern]<!-- ignore --> آن را دقیق‌تر بررسی می‌کنیم.

### statement های let { #let-statements }

تا اینجا صریحاً دربارهٔ استفاده از pattern در `match` و `if let` حرف زدیم. در عمل، جاهای دیگری هم از آن استفاده کرده‌ایم، از جمله در statement های `let`. این نمونهٔ ساده را ببینید.

```rust
let x = 5;
```

هر بار که `let` را به این شکل نوشته‌اید، از pattern استفاده کرده‌اید. شکل کلی یک statement از نوع `let` این است.

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre>
<code>let <em>PATTERN</em> = <em>EXPRESSION</em>;</code>
</pre>

در `let x = 5;`، نام variable در جای PATTERN آمده است. این نام یک pattern ساده است. Rust نتیجهٔ expression را با pattern می‌سنجد و بخش‌های هم‌خوان را به نام‌هایی که پیدا می‌کند bind می‌کند. اینجا `x` یعنی «هر چیزی که اینجا جور شد، به variable به نام `x` بده». چون خود `x` کل pattern است، هر مقداری که سمت راست باشد به `x` bind می‌شود.

در Listing 19-1 بهتر می‌بینید pattern در `let` چه می‌کند. اینجا با pattern اجزای یک tuple را جدا می‌کنیم.


<Listing number="19-1" caption="جدا کردن اجزای tuple با pattern و ساخت هم‌زمان سه variable">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-01/src/main.rs:here}}
```

</Listing>

Rust مقدار `(1, 2, 3)` را با pattern به‌شکل `(x, y, z)` مقایسه می‌کند. چون تعداد عضوها برابر است، `1` را به `x`، عدد `2` را به `y` و `3` را به `z` bind می‌کند. می‌توانید این pattern را یک pattern کلی ببینید که سه patternِ variable درون آن قرار گرفته‌اند.

اگر تعداد بخش‌های pattern با تعداد عضوهای tuple برابر نباشد، type کلی جور درنمی‌آید و compiler خطا می‌دهد. در Listing 19-2 تلاش می‌کنیم tuple سه‌عضوی را به دو variable بدهیم. این کد کار نمی‌کند.

<Listing number="19-2" caption="pattern اشتباه با تعداد variable کمتر از تعداد عضوهای tuple">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-02/src/main.rs:here}}
```

</Listing>

با compile کردن این کد، خطای type زیر را می‌گیریم.

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-02/output.txt}}
```

برای رفع خطا، می‌توانیم با `_` یا `..` یک یا چند مقدار tuple را نادیده بگیریم. این کار را در [بخش نادیده گرفتن مقدارها در pattern][ignoring-values-in-a-pattern]<!-- ignore --> می‌بینید. اگر مشکل این است که pattern بیش از حد variable دارد، تعدادشان را کم کنید تا با تعداد عضوهای tuple برابر شود.

### expression های شرطی if let { #conditional-if-let-expressions }

در فصل ۶ دیدیم `if let` شکل کوتاه‌تری برای `match` است وقتی فقط یک حالت برایمان مهم است. در صورت نیاز می‌توانیم یک `else` هم بنویسیم تا اگر مقدار با pattern در `if let` جور نبود، آن کد اجرا شود.

Listing 19-3 نشان می‌دهد چگونه `if let`، `else if` و `else if let` را کنار هم بگذارید. این ترکیب از `match` انعطاف‌پذیرتر است، چون در `match` فقط یک مقدار را با همهٔ pattern ها مقایسه می‌کنیم. Rust لازم نمی‌داند شرط‌های این زنجیره به هم مرتبط باشند.

کد Listing 19-3 با بررسی چند شرط، رنگ پس‌زمینه را انتخاب می‌کند. برای سادگی، مقدارها را مستقیم در کد گذاشته‌ایم. در برنامهٔ واقعی می‌توانستیم آن‌ها را از ورودی کاربر بگیریم.

<Listing number="19-3" file-name="src/main.rs" caption="ترکیب `if let`، `else if`، `else if let` و `else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-03/src/main.rs}}
```

</Listing>

اگر کاربر رنگ دلخواهش را مشخص کند، همان رنگ را برای پس‌زمینه به کار می‌بریم. اگر رنگ دلخواهی نباشد و امروز سه‌شنبه باشد، رنگ سبز می‌شود. در غیر این صورت اگر کاربر سنش را به‌صورت string داده باشد و بتوانیم آن را به عدد تبدیل کنیم، بسته به سن بنفش یا نارنجی انتخاب می‌شود. اگر هیچ‌کدام برقرار نباشد، پس‌زمینه آبی است.

با این شکل می‌توانیم چند شرط متفاوت را کنار هم بررسی کنیم. با مقدارهای این مثال، خروجی `Using purple as the background color` است.

`if let` هم مثل شاخهٔ `match` می‌تواند variable تازه‌ای بسازد که نام قبلی را در همان محدوده بپوشاند. خط `if let Ok(age) = age` یک `age` تازه از مقدار داخل variant به نام `Ok` می‌سازد و نام `age` قبلی را shadow می‌کند. در نمونهٔ این بخش، شرط `if age > 30` داخل همان block آمده است. در Edition 2024 با Rust 1.88 یا جدیدتر می‌توان این دو شرط را با یک _let chain_ ترکیب کرد و نوشت `if let Ok(age) = age && age > 30`. در این شکل، `age` تازه در بخش دوم شرط هم در دسترس است.

محدودیت `if let` این است که compiler بررسی نمی‌کند همهٔ حالت‌ها پوشش داده شده‌اند یا نه. در `match` این بررسی انجام می‌شود. مثلاً اگر `else` آخر را حذف کنیم و حالتی از قلم بیفتد، compiler به ما هشدار نمی‌دهد.

### loop شرطی با while let { #while-let-conditional-loops }

`while let` از نظر شکل شبیه `if let` است. loop تا وقتی ادامه پیدا می‌کند که مقدار با pattern جور باشد. در Listing 19-4 یک `while let` منتظر message هایی است که بین thread ها ردوبدل می‌شوند. این بار به‌جای `Option` یک `Result` را بررسی می‌کنیم.

<Listing number="19-4" caption="چاپ مقدارها با `while let` تا وقتی `rx.recv()` یک `Ok` برمی‌گرداند">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-04/src/main.rs:here}}
```

</Listing>

این مثال به‌ترتیب `1`، `2` و `3` را چاپ می‌کند. method به نام `recv` اولین message را از سمت receiver در channel برمی‌دارد و `Ok(value)` برمی‌گرداند. در فصل ۱۶ یا نتیجه را مستقیم unwrap می‌کردیم یا با `for`، receiver را مثل iterator به کار می‌بردیم. Listing 19-4 نشان می‌دهد `while let` هم مناسب است. تا وقتی sender برقرار است، `recv` با رسیدن هر message یک `Ok` می‌دهد. وقتی ارتباط sender قطع شود، یک `Err` برمی‌گرداند.

### loop های for { #for-loops }

در loop به‌شکل `for`، بخش درست بعد از keyword به نام `for` یک pattern است. مثلاً در `for x in y`، قسمت `x` همان pattern است. در Listing 19-5 با pattern اجزای یک tuple را هنگام پیمایش جدا می‌کنیم.


<Listing number="19-5" caption="جدا کردن عضوهای tuple با pattern در loop از نوع `for`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-05/src/main.rs:here}}
```

</Listing>

کد Listing 19-5 خروجی زیر را دارد.


```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-05/output.txt}}
```

با method به نام `enumerate`، iterator را طوری به کار می‌بریم که هر بار index و مقدار مربوط را در یک tuple بدهد. اولین tuple برابر `(0, 'a')` است. وقتی آن را با pattern به‌شکل `(index, value)` تطبیق می‌دهیم، `index` برابر `0` و `value` برابر `'a'` می‌شود. این همان خط اول خروجی است.


### parameter های function { #function-parameters }

parameter های function هم می‌توانند pattern باشند. در Listing 19-6، یک function به نام `foo` داریم که یک parameter به نام `x` از نوع `i32` می‌گیرد. این شکل کد باید برایتان آشنا باشد.

<Listing number="19-6" caption="function signature با pattern در parameter">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-06/src/main.rs:here}}
```

</Listing>

بخش `x` خودش یک pattern است. مثل `let`، می‌توانیم در parameter های function هم یک tuple را با pattern تطبیق دهیم. در Listing 19-7، هنگام فرستادن tuple به function، مقدارهایش را جدا می‌کنیم.

<Listing number="19-7" file-name="src/main.rs" caption="جدا کردن اجزای tuple در parameter های function">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-07/src/main.rs}}
```

</Listing>

این کد `Current location: (3, 5)` را چاپ می‌کند. مقدار `&(3, 5)` با pattern به‌شکل `&(x, y)` جور است. در نتیجه `x` برابر `3` و `y` برابر `5` می‌شود.

از pattern در فهرست parameter های closure هم به همین شکل استفاده می‌کنیم، چون closure از این نظر شبیه function است. در فصل ۱۳ دربارهٔ closure ها خواندیم.

تا اینجا چند جای مختلف برای استفاده از pattern دیدید. در بعضی از این جاها pattern باید irrefutable باشد. جاهای دیگر pattern از نوع refutable هم می‌پذیرند. حالا تفاوت این دو را می‌بینیم.

{{#quiz ../quizzes/ch18-01-all-the-places-for-patterns.toml}}

[ignoring-values-in-a-pattern]: ch19-03-pattern-syntax.html#ignoring-values-in-a-pattern
