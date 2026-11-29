## Package و crate { #packages-and-crates }

اول دو بخش از module system را می‌شناسیم: package و crate.

_Crate_ کوچک‌ترین واحد کدی است که Rust compiler یک‌جا بررسی می‌کند. حتی اگر مثل بخش [«اصول برنامهٔ Rust»][basics]<!-- ignore --> در فصل ۱، به‌جای `cargo` از `rustc` استفاده کنید و فقط یک فایل کد به آن بدهید، compiler همان فایل را یک crate در نظر می‌گیرد. هر crate می‌تواند چند module داشته باشد. این moduleها حتی ممکن است در فایل‌های دیگری تعریف شده باشند که همراه crate compile می‌شوند. در بخش‌های بعدی این حالت را هم می‌بینیم.

هر crate یکی از دو شکل را دارد: binary crate یا library crate. _Binary crate_ برنامه‌ای است که می‌توانید آن را به یک فایل اجرایی تبدیل کنید و اجرا کنید، مثل برنامه‌ای برای command line یا یک server. هر binary crate باید functionی به نام `main` داشته باشد که رفتار برنامه را هنگام اجرا مشخص کند. همهٔ crateهایی که تا اینجا ساخته‌ایم، binary crate بوده‌اند.

_Library crate_ function به نام `main` ندارد و به فایل اجرایی تبدیل نمی‌شود. در عوض، مجموعه‌ای از قابلیت‌ها را تعریف می‌کند تا در چند پروژهٔ دیگر به کار بروند. برای مثال، crate به نام `rand` که در [فصل ۲][rand]<!-- ignore --> به کار بردیم، عدد تصادفی تولید می‌کند. وقتی برنامه‌نویس‌های Rust می‌گویند «crate»، بیشتر وقت‌ها منظورشان library crate است و crate را به همان معنای عمومی library به کار می‌برند.

_Crate root_ فایل کدی است که Rust compiler کارش را از آن شروع می‌کند. همان فایل، module ریشهٔ crate را هم می‌سازد. در بخش [«کنترل scope و privacy با module»][modules]<!-- ignore --> دربارهٔ moduleها بیشتر توضیح می‌دهیم.

_Package_ مجموعه‌ای از یک یا چند crate است که در کنار هم چند قابلیت ارائه می‌دهند. در هر package فایلی به نام _Cargo.toml_ هست که می‌گوید crateها چطور build شوند. خود Cargo هم یک package است. این package یک binary crate برای ابزار command line دارد که تا حالا با آن کدتان را build کرده‌اید. یک library crate هم دارد که binary crate به آن وابسته است. پروژه‌های دیگر می‌توانند library crate مربوط به Cargo را به‌عنوان dependency اضافه کنند و از همان منطق ابزار command line آن استفاده کنند.

یک package می‌تواند هر تعداد binary crate داشته باشد، ولی حداکثر یک library crate دارد. در هر package باید دست‌کم یک crate، از هر کدام از این دو نوع، وجود داشته باشد.

ببینیم هنگام ساختن یک package چه اتفاقی می‌افتد. اول دستور `cargo new my-project` را می‌زنیم:

```console
$ cargo new my-project
     Created binary (application) `my-project` package
$ ls my-project
Cargo.toml
src
$ ls my-project/src
main.rs
```

بعد از اجرای `cargo new my-project`، با `ls` می‌بینیم Cargo چه فایل‌هایی ساخته است. پوشهٔ _my-project_ یک فایل _Cargo.toml_ دارد و همین یعنی یک package داریم. پوشهٔ _src_ هم فایل _main.rs_ را در خود دارد. _Cargo.toml_ را در ویرایشگر باز کنید. می‌بینید اشاره‌ای به _src/main.rs_ نشده است. طبق قرارداد Cargo، فایل _src/main.rs_ همان crate root برای binary crate هم‌نام package است. اگر در پوشهٔ package فایل _src/lib.rs_ هم وجود داشته باشد، Cargo آن را crate root یک library crate هم‌نام package می‌داند. Cargo این فایل‌های ریشه را به `rustc` می‌دهد تا library یا binary را بسازد.

در این نمونه، package فقط _src/main.rs_ را دارد و برای همین فقط یک binary crate به نام `my-project` دارد. اگر package هر دو فایل _src/main.rs_ و _src/lib.rs_ را داشته باشد، دو crate خواهد داشت: یکی binary و یکی library که هر دو هم‌نام package هستند. برای ساختن چند binary crate، می‌توانید فایل‌ها را در پوشهٔ _src/bin_ بگذارید. هر فایل یک binary crate جدا خواهد بود.

{{#quiz ../quizzes/ch07-01-packages-and-crates.toml}}

[basics]: ch01-02-hello-world.html#rust-program-basics
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
