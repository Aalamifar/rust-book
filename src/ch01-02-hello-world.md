## Hello, World!

حالا که Rust را نصب کرده‌اید، وقت آن است که اولین برنامه‌تان را با Rust بنویسید.
موقع یادگیری یک زبان جدید، معمولاً با برنامهٔ کوچکی شروع می‌کنند که
`Hello, world!` را روی صفحه نشان می‌دهد. ما هم از همین‌جا شروع می‌کنیم!

> **نکته**
>
> در این کتاب فرض می‌کنیم که کمی با command line آشنا هستید. Rust دربارهٔ روش
> ویرایش کد، ابزارها یا جایی که کدتان را نگه می‌دارید شرط خاصی ندارد. اگر با IDE
> راحت‌ترید، می‌توانید از IDE دلخواهتان استفاده کنید. خیلی از IDEها تا حدی از Rust
> پشتیبانی می‌کنند. جزئیات را در مستندات IDE خودتان ببینید. تیم Rust روی بهتر کردن
> پشتیبانی IDEها با `rust-analyzer` تمرکز دارد. برای جزئیات بیشتر،
> [پیوست D][devtools]<!-- ignore --> را ببینید.

<!-- Old headings. Do not remove or links may break. -->
<a id="creating-a-project-directory"></a>

### ساخت پوشهٔ پروژه { #project-directory-setup }

ابتدا یک پوشه می‌سازید تا کد Rust را در آن بگذارید. محل نگهداری کد برای Rust
فرقی ندارد، اما برای تمرین‌ها و پروژه‌های این کتاب، پیشنهاد می‌کنیم در home
directory خودتان پوشه‌ای به نام _projects_ بسازید و همهٔ پروژه‌هایتان را آنجا
نگه دارید.

یک terminal باز کنید و دستورهای زیر را وارد کنید تا ابتدا پوشهٔ _projects_ و
بعد، داخل آن، پوشهٔ پروژهٔ «Hello, world!» ساخته شود.

در Linux، macOS یا PowerShell در Windows این دستورها را وارد کنید.

```console
$ mkdir ~/projects
$ cd ~/projects
$ mkdir hello_world
$ cd hello_world
```

در CMD در Windows این دستورها را وارد کنید.

```cmd
> mkdir "%USERPROFILE%\projects"
> cd /d "%USERPROFILE%\projects"
> mkdir hello_world
> cd hello_world
```

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-and-running-a-rust-program"></a>

### مبانی یک برنامهٔ Rust { #rust-program-basics }

حالا یک source file بسازید و نام آن را _main.rs_ بگذارید. نام فایل‌های Rust
همیشه به پسوند _.rs_ ختم می‌شود. اگر نام فایل چند کلمه دارد، معمولاً آن‌ها را با
underscore از هم جدا می‌کنند. برای مثال، به‌جای _helloworld.rs_ از
_hello_world.rs_ استفاده کنید.

فایل _main.rs_ را که تازه ساخته‌اید باز کنید و کد Listing 1-1 را در آن وارد
کنید.

<Listing number="1-1" file-name="main.rs" caption="برنامه‌ای که `Hello, world!` را چاپ می‌کند">

```rust
fn main() {
    println!("Hello, world!");
}
```

</Listing>

فایل را ذخیره کنید و به پنجرهٔ terminal برگردید. باید در پوشهٔ
_~/projects/hello_world_ باشید. در Linux یا macOS، دستورهای زیر را وارد کنید تا
برنامه compile و اجرا شود.

```console
$ rustc main.rs
$ ./main
Hello, world!
```

در Windows، دستور `.\main` را به‌جای `./main` وارد کنید.

```powershell
> rustc main.rs
> .\main
Hello, world!
```

در هر سیستم‌عاملی، باید string با مقدار `Hello, world!` را در terminal ببینید.
اگر این خروجی را نمی‌بینید، برای راهنمایی به قسمت
[«رفع مشکل نصب»][troubleshooting]<!-- ignore --> در بخش نصب برگردید.

اگر `Hello, world!` را دیدید، تبریک! اولین برنامه‌تان را با Rust نوشته‌اید. به
جمع برنامه‌نویس‌های Rust خوش آمدید!

<!-- Old headings. Do not remove or links may break. -->

<a id="anatomy-of-a-rust-program"></a>

### اجزای یک برنامهٔ Rust { #the-anatomy-of-a-rust-program }

بیایید برنامهٔ «Hello, world!» را دقیق‌تر بررسی کنیم. از این قسمت شروع می‌کنیم.

```rust
fn main() {

}
```

این خط‌ها `main` را تعریف می‌کنند. یک function بخشی از کد است که کار
مشخصی انجام می‌دهد و می‌توان آن را با نامش فراخواند. اجرای کد خود برنامه
در یک برنامهٔ اجرایی Rust از `main` شروع می‌شود. اینجا خط اول function `main` را تعریف می‌کند که هیچ parameter
نمی‌گیرد و مقداری هم برنمی‌گرداند. parameterها، اگر وجود داشته باشند، داخل
پرانتزها (`()`) می‌آیند.

function body بین `{}` قرار می‌گیرد. در Rust باید function body را داخل این
آکولادها بگذارید. در شیوهٔ رایج نوشتن کد، آکولاد باز را در همان خط تعریف
function می‌گذارند و قبل از آن یک فاصله می‌آورند.

> **نکته**
>
> اگر می‌خواهید در پروژه‌های Rust از یک سبک یکسان پیروی کنید، می‌توانید از ابزار
> formatter خودکار `rustfmt` استفاده کنید. در [پیوست D][devtools]<!-- ignore -->
> دربارهٔ `rustfmt` بیشتر می‌خوانید. تیم Rust این ابزار را مثل `rustc` در توزیع
> استاندارد Rust گنجانده است، پس احتمالاً روی کامپیوترتان نصب شده است!

در function body مربوط به `main` این کد را داریم.

```rust
println!("Hello, world!");
```

همین یک خط تمام کار برنامه را انجام می‌دهد و متن را روی صفحه چاپ می‌کند. سه نکته
در این خط مهم است.

اول، `println!` یک macro در Rust را فراخوانی می‌کند. اگر قرار بود یک function را
فراخوانی کند، آن را به‌شکل `println`، بدون `!`، می‌نوشتیم. macroها راهی برای
نوشتن کدی هستند که خودش کد تولید می‌کند و syntax زبان Rust را گسترش می‌دهد. در
[فصل ۲۰][ch20-macros]<!-- ignore --> دربارهٔ آن‌ها بیشتر توضیح می‌دهیم. فعلاً
همین را بدانید که `!` یعنی یک macro را فراخوانی می‌کنید و macroها همیشه از قواعد
functionها پیروی نمی‌کنند.

دوم، `"Hello, world!"` یک string است. این string را به‌عنوان argument به
`println!` می‌دهیم و روی صفحه چاپ می‌شود.

سوم، خط را با semicolon (`;`) تمام می‌کنیم. این علامت نشان می‌دهد این expression
تمام شده و expression بعدی می‌تواند شروع شود. بیشتر خط‌های کد Rust با semicolon
تمام می‌شوند.

<!-- Old headings. Do not remove or links may break. -->
<a id="compiling-and-running-are-separate-steps"></a>

### روش compile و اجرای برنامه { #compilation-and-execution }

همین حالا برنامه‌ای را که نوشته‌اید اجرا کردید. بیایید مرحله‌های این کار را
جداگانه بررسی کنیم.

قبل از اجرای برنامهٔ Rust، باید آن را با compiler زبان Rust، یعنی `rustc`،
compile کنید. برای این کار، نام source file را به `rustc` بدهید.

```console
$ rustc main.rs
```

اگر قبلاً با C یا C++ کار کرده‌اید، می‌بینید که این کار شبیه استفاده از `gcc` یا
`clang` است. اگر compile موفق باشد، Rust یک binary executable می‌سازد.

در Linux، macOS یا PowerShell در Windows، با دستور `ls` در shell می‌توانید فایل
اجرایی را ببینید.

```console
$ ls
main  main.rs
```

در Linux و macOS دو فایل می‌بینید. در PowerShell در Windows همان سه فایلی را
می‌بینید که CMD نشان می‌دهد. برای دیدن آن‌ها در CMD این دستور را وارد کنید.

```cmd
> dir /B %= the /B option says to only show the file names =%
main.exe
main.pdb
main.rs
```

این خروجی source file با پسوند _.rs_ و فایل اجرایی را نشان می‌دهد. نام فایل
اجرایی در Windows به‌شکل _main.exe_ و در بقیهٔ سیستم‌ها _main_ است. در Windows
یک فایل دیگر با پسوند _.pdb_ هم وجود دارد که اطلاعات debugging را نگه می‌دارد.
حالا می‌توانید _main_ یا _main.exe_ را اجرا کنید.

```console
$ ./main # or .\main on Windows
```

اگر فایل _main.rs_ همان برنامهٔ «Hello, world!» باشد، این دستور `Hello, world!`
را در terminal چاپ می‌کند.

اگر بیشتر با یک dynamic language مثل Ruby، Python یا JavaScript آشنا هستید، شاید
عادت نداشته باشید که compile و اجرای برنامه دو مرحلهٔ جدا باشند. Rust یک زبان
_ahead-of-time compiled_ است. یعنی می‌توانید برنامه‌ای را compile کنید و فایل
اجرایی را به کس دیگری بدهید تا آن را اجرا کند، حتی اگر Rust روی کامپیوترش نصب
نباشد. اگر به‌جای آن فایل _.rb_، _.py_ یا _.js_ بدهید، او باید به‌ترتیب یک
پیاده‌سازی Ruby، Python یا JavaScript روی سیستمش نصب کرده باشد. در عوض، در این
زبان‌ها یک دستور برای compile و اجرای برنامه کافی است. در طراحی زبان، هر انتخابی
مزایا و محدودیت‌هایی دارد.

برای برنامه‌های ساده، compile کردن با `rustc` کافی است. اما وقتی پروژه بزرگ‌تر
شود، لازم است گزینه‌های مختلف را مدیریت کنید و بتوانید کدتان را به‌راحتی با
دیگران به اشتراک بگذارید. در بخش بعدی با Cargo آشنا می‌شوید، ابزاری که در نوشتن
برنامه‌های کاربردی Rust کمک می‌کند.

{{#quiz ../quizzes/ch01-02-hello-world.toml}}

[troubleshooting]: ch01-01-installation.html#troubleshooting
[devtools]: appendix-04-useful-development-tools.html
[ch20-macros]: ch20-05-macros.html
