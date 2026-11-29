## کنترل شیوهٔ اجرای test { #controlling-how-tests-are-run }

همان‌طور که `cargo run` کد را compile می‌کند و binary حاصل را اجرا می‌کند، `cargo test` هم کد را در test mode، compile و test binary را اجرا می‌کند. رفتار پیش‌فرض binary این است که test ها را موازی اجرا کند و خروجی را بگیرد ولی نشان ندهد. این کار خواندن نتیجهٔ test را راحت‌تر می‌کند. با گزینه‌های command line می‌توانیم رفتار پیش‌فرض را عوض کنیم.

بعضی گزینه‌ها به `cargo test` و بعضی به test binary می‌رسند. اول argument های `cargo test`، بعد جداکنندهٔ `--` و در پایان argument های binary را بنویسید. `cargo test --help` گزینه‌های `cargo test` و `cargo test -- --help` گزینه‌های بعد از جداکننده را نشان می‌دهد. در [بخش «Tests» از _The `rustc` Book_][tests] هم مستند شده‌اند.

[tests]: https://doc.rust-lang.org/rustc/tests/index.html

### اجرای موازی یا پشت‌سرهم test ها { #running-tests-in-parallel-or-consecutively }

test ها به‌طور پیش‌فرض با thread، موازی اجرا می‌شوند تا زودتر نتیجه بگیریم. چون هم‌زمان اجرا می‌شوند، نباید به هم یا به وضعیت مشترک تکیه کنند، حتی اگر آن وضعیت directory فعلی یا environment variable باشد.

فرض کنید هر test روی disk فایلی به نام _test-output.txt_ می‌سازد، در آن داده می‌نویسد، بعد همان فایل را می‌خواند و انتظار مقدار متفاوتی دارد. چون test ها موازی‌اند، ممکن است یک test بین نوشتن و خواندنِ test دیگر، فایل را بازنویسی کند. test دوم آن‌وقت به‌خاطر دخالت اجرای موازی شکست می‌خورد، نه به‌خاطر اشکال کد. می‌توانید برای هر test فایل جداگانه بنویسید یا test ها را یکی‌یکی اجرا کنید.

اگر اجرای موازی نمی‌خواهید یا می‌خواهید تعداد thread دقیقاً در اختیار خودتان باشد، `--test-threads` و تعداد موردنظر را به test binary بدهید. این مثال را ببینید:

```console
$ cargo test -- --test-threads=1
```

تعداد thread را `1` گذاشته‌ایم، یعنی اجرای موازی نداریم. اجرا با یک thread بیشتر زمان می‌برد، اما اگر test ها وضعیت مشترکی داشته باشند، در کار هم دخالت نمی‌کنند.

### نمایش خروجی function { #showing-function-output }

وقتی test موفق شود، Rust به‌طور پیش‌فرض هرچه در standard output چاپ شده می‌گیرد و پنهان می‌کند. مثلاً اگر `println!` در یک test موفق اجرا شود، در terminal فقط خط موفقیت test را می‌بینیم. برای test ناموفق، خروجی standard output همراه پیام شکست نمایش داده می‌شود.

در نمونهٔ ۱۱-۱۰ یک function ساده داریم که parameter اش را چاپ می‌کند و ۱۰ برمی‌گرداند. یک test موفق و یکی ناموفق هم کنار آن است.

<Listing number="11-10" file-name="src/lib.rs" caption="test هایی برای function ی که `println!` را فراخوانی می‌کند">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-10/src/lib.rs}}
```

</Listing>

اگر با `cargo test` اجرا کنیم، این خروجی را می‌بینیم:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-10/output.txt}}
```

در خروجی `I got the value 4` را نمی‌بینیم، چون از test موفق آمده و پنهان شده است. خروجی test ناموفق یعنی `I got the value 8` در بخش مربوط به همان test، کنار علت شکست آمده است.

اگر خروجی test موفق را هم می‌خواهیم، با `--show-output` به Rust می‌گوییم آن را نشان بدهد:

```console
$ cargo test -- --show-output
```

با اجرای دوبارهٔ نمونهٔ ۱۱-۱۰ و گزینهٔ `--show-output`، این خروجی را می‌بینیم:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-01-show-output/output.txt}}
```

### اجرای بخشی از test ها بر اساس نام { #running-a-subset-of-tests-by-name }

اجرای همهٔ test ها گاهی طولانی است. اگر روی بخشی از کد کار می‌کنید، شاید فقط test های همان بخش را بخواهید. می‌توانید نام test یا بخشی از نام‌ها را به‌عنوان argument به `cargo test` بدهید.

برای دیدن اجرای بخشی از test ها، مثل نمونهٔ ۱۱-۱۱ سه test برای `add_two` می‌سازیم و انتخاب می‌کنیم کدام اجرا شوند.

<Listing number="11-11" file-name="src/lib.rs" caption="سه test با سه نام متفاوت">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-11/src/lib.rs}}
```

</Listing>

همان‌طور که دیدیم، اگر بدون argument اجرا کنیم، همهٔ test ها موازی اجرا می‌شوند:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-11/output.txt}}
```

#### اجرای یک test { #running-single-tests }

نام یک function مربوط به test را به `cargo test` بدهید تا فقط همان test اجرا شود:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-02-single-test/output.txt}}
```

فقط test به نام `one_hundred` اجرا شد. نام دو test دیگر با آن جور نبود. `2 filtered out` در پایان می‌گوید دو test دیگر اجرا نشده‌اند.

نمی‌شود چند نام را به این روش داد، چون `cargo test` تنها مقدار اول را به کار می‌برد. البته روش دیگری برای اجرای چند test داریم.

#### اجرای چند test با filter { #filtering-to-run-multiple-tests }

می‌شود بخشی از نام test را داد تا همهٔ test هایی که در نامشان آن عبارت را دارند اجرا شوند. مثلاً دو test ما `add` دارند. با `cargo test add` هر دو را اجرا می‌کنیم:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-03-multiple-tests/output.txt}}
```

این دستور همهٔ test هایی را که در نامشان `add` بود اجرا کرد و `one_hundred` را کنار گذاشت. نام module هم جزئی از نام test است، پس با نام module می‌شود همهٔ test های درون آن را انتخاب کرد.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-some-tests-unless-specifically-requested"></a>

### نادیده گرفتن test مگر با درخواست صریح { #ignoring-tests-unless-specifically-requested }

بعضی test ها خیلی زمان می‌گیرند و شاید نخواهید بیشتر وقت‌ها در `cargo test` اجرا شوند. به‌جای اینکه فهرست test های موردنظر را بدهید، روی test های طولانی attribute به نام `ignore` بگذارید:

<span class="filename">نام فایل: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/src/lib.rs:here}}
```

بعد از `#[test]` برای test ی که باید کنار بماند، `#[ignore]` می‌گذاریم. حالا `it_works` اجرا می‌شود، ولی `expensive_test` اجرا نمی‌شود:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/output.txt}}
```

`expensive_test` با وضعیت `ignored` در فهرست آمده است. برای اجرای فقط test های کنارگذاشته‌شده، `cargo test -- --ignored` را بزنید:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-04-running-ignored/output.txt}}
```

با انتخاب test ها می‌توانید سریع از `cargo test` نتیجه بگیرید. وقتی بررسی نتیجهٔ test های `ignored` لازم است و وقت دارید، `cargo test -- --ignored` را اجرا کنید. اگر می‌خواهید همهٔ test ها، چه علامت‌خورده و چه معمولی، اجرا شوند، `cargo test -- --include-ignored` را بزنید.

{{#quiz ../quizzes/ch11-02-running-tests.toml}}
