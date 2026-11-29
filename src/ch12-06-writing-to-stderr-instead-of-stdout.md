<!-- Old headings. Do not remove or links may break. -->

<a id="writing-error-messages-to-standard-error-instead-of-standard-output"></a>

## هدایت خطاها به standard error { #redirecting-errors-to-standard-error }

فعلاً با macro `println!` همهٔ خروجی را در terminal چاپ می‌کنیم. در بیشتر terminal ها دو مسیر خروجی وجود دارد. _standard output_ یا `stdout` برای اطلاعات معمول برنامه است و _standard error_ یا `stderr` برای پیام‌های خطا. با این تفکیک کاربر می‌تواند خروجی یک اجرای موفق را به فایل بفرستد و همچنان پیام‌های خطا را روی صفحه ببیند.

macro `println!` فقط روی standard output چاپ می‌کند، پس برای فرستادن متن به standard error باید راه دیگری داشته باشیم.

### بررسی مسیر خروجی خطاها { #checking-where-errors-are-written }

اول ببینیم `minigrep` در شکل فعلی چطور همهٔ متن‌ها را به standard output می‌فرستد، حتی پیام‌هایی را که می‌خواهیم در standard error ببینیم. برای این بررسی عمداً خطایی ایجاد می‌کنیم و مسیر standard output را به یک فایل تغییر می‌دهیم. مسیر standard error را دست نمی‌زنیم، پس هرچه به آن فرستاده شود همچنان روی صفحه دیده می‌شود.

از برنامه‌های خط فرمان انتظار می‌رود پیام خطا را به جریان standard error بفرستند. این‌طوری حتی اگر مسیر standard output را به یک فایل تغییر دهیم، باز هم خطاها را روی صفحه می‌بینیم. برنامهٔ ما فعلاً این رفتار را ندارد و تا لحظه‌ای دیگر می‌بینیم که پیام خطا را در فایل می‌نویسد.

برای دیدن این رفتار، برنامه را با `>` و مسیر _output.txt_ اجرا می‌کنیم تا standard output به آن فایل برود. هیچ argument ای نمی‌دهیم تا برنامه به خطا بخورد:

```console
$ cargo run > output.txt
```

syntax علامت `>` به shell می‌گوید محتوای standard output را در _output.txt_ بنویسد، به جای اینکه روی صفحه نمایش دهد. پیام خطایی که منتظرش بودیم روی صفحه نیامد، پس باید داخل فایل رفته باشد. محتوای _output.txt_ این است:

```text
Problem parsing arguments: not enough arguments
```

همان‌طور که دیدیم، برنامه پیام خطا را روی standard output چاپ می‌کند. بهتر است این پیام‌ها روی standard error چاپ شوند تا فقط داده‌های اجرای موفق داخل فایل بروند. حالا این رفتار را تغییر می‌دهیم.

### چاپ خطاها روی standard error { #printing-errors-to-standard-error }

روش چاپ پیام‌های خطا را طبق نمونهٔ ۱۲-۲۴ تغییر می‌دهیم. به لطف refactoring قبلی، تمام کدی که پیام خطا چاپ می‌کند در یک function یعنی `main` قرار دارد. macro `eprintln!` در standard library روی جریان standard error چاپ می‌کند. پس در دو جایی که برای چاپ خطا `println!` را فرا می‌خواندیم، از `eprintln!` استفاده می‌کنیم.

<Listing number="12-24" file-name="src/main.rs" caption="فرستادن پیام‌های خطا به standard error با `eprintln!`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-24/src/main.rs:here}}
```

</Listing>

حالا برنامه را دوباره به همان شکل اجرا می‌کنیم. هیچ argument ای نمی‌دهیم و با `>` مسیر standard output را تغییر می‌دهیم:

```console
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

حالا پیام خطا را روی صفحه می‌بینیم و _output.txt_ خالی است. از یک برنامهٔ خط فرمان همین رفتار را انتظار داریم.

این بار برنامه را با argument هایی اجرا می‌کنیم که باعث خطا نمی‌شوند. همچنان standard output را به فایل می‌فرستیم:

```console
$ cargo run -- to poem.txt > output.txt
```

چیزی در terminal چاپ نمی‌شود و نتیجه‌ها در _output.txt_ نوشته می‌شوند:

<span class="filename">نام فایل: output.txt</span>

```text
Are you nobody, too?
How dreary to be somebody!
```

حالا برنامه خروجی اجرای موفق را به standard output و پیام خطا را به standard error می‌فرستد.

## جمع‌بندی { #summary }

در این فصل بعضی از مفاهیم اصلی فصل‌های قبل را مرور کردیم و دیدیم عملیات رایج I/O در Rust چطور انجام می‌شوند. با argument های خط فرمان، فایل‌ها، environment variable ها و macro `eprintln!` برای چاپ خطا کار کردیم. حالا می‌توانید برنامهٔ خط فرمان بنویسید. با استفاده از چیزهایی که در فصل‌های قبل یاد گرفتید، می‌توانید کد را مرتب نگه دارید، داده را در data structure مناسب بگذارید، به خطاها رسیدگی کنید و برای کدتان test بنویسید.

در فصل بعد دو قابلیت Rust را بررسی می‌کنیم که از زبان‌های functional تأثیر گرفته‌اند. آن دو قابلیت closure و iterator هستند.
