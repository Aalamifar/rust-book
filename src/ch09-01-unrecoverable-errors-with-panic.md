## خطاهای غیرقابل‌جبران با `panic!` { #unrecoverable-errors-with-panic }

گاهی در کد اتفاقی می‌افتد که کاری از دست برنامه برنمی‌آید. برای این موقعیت‌ها Rust از macro به نام `panic!` استفاده می‌کند. panic عملاً دو راه دارد: عملی انجام می‌دهیم که باعث panic شود، مثل دسترسی بیرون از محدودهٔ array، یا خودمان مستقیم `panic!` را فراخوانی می‌کنیم. به‌طور پیش‌فرض، برنامه پیام خطا را چاپ می‌کند، stack را هنگام بازگشت پاک‌سازی می‌کند و خارج می‌شود. می‌توانیم با یک environment variable از Rust بخواهیم هنگام panic، زنجیرهٔ فراخوانی‌ها را هم نشان بدهد تا پیدا کردن منشأ مشکل آسان‌تر شود.

> ### باز کردن stack یا abort هنگام panic { #unwinding-the-stack-or-aborting-in-response-to-a-panic }
>
> به‌طور پیش‌فرض بعد از panic، برنامه شروع به _unwinding_ می‌کند. یعنی Rust در stack به عقب برمی‌گردد و داده‌های هر function را که در مسیر می‌بیند پاک‌سازی می‌کند. این کار هزینه دارد. برای همین می‌توانید به‌جای آن _abort_ را انتخاب کنید که برنامه را همان لحظه و بدون پاک‌سازی پایان می‌دهد.
>
> در این حالت سیستم‌عامل باید حافظهٔ استفاده‌شده را پس بگیرد. اگر لازم است binary برنامه تا جای ممکن کوچک باشد، می‌توانید در بخش‌های مناسب `[profile]` از فایل _Cargo.toml_، مقدار `panic = 'abort'` را بگذارید تا پس از panic به‌جای unwinding، برنامه abort کند. مثلاً برای این رفتار در حالت release، این تنظیم را اضافه کنید:
>
> ```toml
> [profile.release]
> panic = 'abort'
> ```

بیایید در یک برنامهٔ ساده `panic!` را فراخوانی کنیم:

<Listing file-name="src/main.rs">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-01-panic/src/main.rs}}
```

</Listing>

وقتی برنامه را اجرا کنید، چیزی شبیه این می‌بینید:

```console
{{#include ../listings/ch09-error-handling/no-listing-01-panic/output.txt}}
```

فراخوانی `panic!` باعث می‌شود پیام خطا را در دو خط آخر ببینید. خط اول هم پیام panic و هم محل وقوع آن را نشان می‌دهد. _src/main.rs:2:5_ یعنی نویسهٔ پنجم از خط دوم فایل _src/main.rs_.

در این مثال، خطی که پیام نشان می‌دهد در کد خودمان است و در همان خط فراخوانی `panic!` را می‌بینیم. گاهی کد ما کد دیگری را فراخوانی می‌کند که خودش `panic!` دارد. آن وقت نام فایل و شمارهٔ خط به محل فراخوانی macro در کد دیگری اشاره می‌کند، نه به خطی از کد خودمان که در نهایت باعث panic شده است.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-a-panic-backtrace"></a>

با backtrace می‌توانیم زنجیرهٔ function هایی را ببینیم که ما را به `panic!` رسانده‌اند و بخشی از کد خودمان را که مشکل از آن شروع شده پیدا کنیم. بیایید مثالی ببینیم که در آن bug کد ما باعث می‌شود یک library، خودش `panic!` را فراخوانی کند. کد نمونهٔ ۹-۱ می‌خواهد به index ی دسترسی پیدا کند که بیرون از محدودهٔ vector است.

<Listing number="9-1" file-name="src/main.rs" caption="تلاش برای دسترسی به عضو بیرون از محدودهٔ vector که باعث فراخوانی `panic!` می‌شود">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-01/src/main.rs}}
```

</Listing>

می‌خواهیم به عضو صدم vector دسترسی پیدا کنیم. چون شماره‌گذاری از صفر شروع می‌شود، index آن ۹۹ است. اما vector فقط سه عضو دارد و Rust در این موقعیت panic می‌کند. `[]` باید یک عضو برگرداند. اگر index نامعتبر باشد، هیچ عضو معتبری برای برگرداندن وجود ندارد.

در C، خواندن داده بعد از انتهای یک data structure از نوع undefined behavior است. ممکن است برنامه هرچه را در آن آدرس حافظه باشد برگرداند، حتی اگر حافظه متعلق به آن ساختار نباشد. به این حالت _buffer overread_ می‌گویند. اگر مهاجم بتواند index را طوری تغییر دهد که دادهٔ بعد از ساختار را بخواند، این رفتار می‌تواند به یک آسیب‌پذیری امنیتی تبدیل شود.

Rust برای محافظت از برنامه در برابر چنین مشکلی، وقتی خواندن از index ناموجود را امتحان کنید، اجرا را متوقف می‌کند. امتحان کنیم:

```console
{{#include ../listings/ch09-error-handling/listing-09-01/output.txt}}
```

خطا به خط ۴ فایل _main.rs_ اشاره می‌کند، همان‌جا که می‌خواستیم به index ۹۹ از vector به نام `v` دسترسی پیدا کنیم.

خط `note:` می‌گوید با تنظیم environment variable به نام `RUST_BACKTRACE` می‌توانیم backtrace بگیریم و دقیق‌تر بفهمیم چه اتفاقی افتاده است. _Backtrace_ فهرست function هایی است که تا رسیدن به این نقطه فراخوانی شده‌اند. از بالای فهرست شروع کنید و تا اولین فایلی که خودتان نوشته‌اید پایین بیایید. همان‌جا نقطهٔ شروع خوبی برای پیدا کردن خطاست. بالاتر از آن کدی را می‌بینید که کد شما فراخوانی کرده و پایین‌تر از آن کدی را که کد شما را فراخوانده است. این خطوط ممکن است به هستهٔ Rust، standard library یا crate هایی که استفاده می‌کنید مربوط باشند. با تنظیم `RUST_BACKTRACE` به هر مقداری جز `0` می‌توانیم backtrace بگیریم. نمونهٔ ۹-۲ خروجی مشابه را نشان می‌دهد.

<!-- manual-regeneration
cd listings/ch09-error-handling/listing-09-01
RUST_BACKTRACE=1 cargo run
copy the backtrace output below
check the backtrace number mentioned in the text below the listing
-->

<Listing number="9-2" caption="Backtrace حاصل از `panic!` وقتی environment variable به نام `RUST_BACKTRACE` تنظیم شده است">

```console
$ RUST_BACKTRACE=1 cargo run
thread 'main' panicked at src/main.rs:4:6:
index out of bounds: the len is 3 but the index is 99
stack backtrace:
   0: rust_begin_unwind
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/std/src/panicking.rs:692:5
   1: core::panicking::panic_fmt
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:75:14
   2: core::panicking::panic_bounds_check
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:273:5
   3: <usize as core::slice::index::SliceIndex<[T]>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:274:10
   4: core::slice::index::<impl core::ops::index::Index<I> for [T]>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:16:9
   5: <alloc::vec::Vec<T,A> as core::ops::index::Index<I>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/alloc/src/vec/mod.rs:3361:9
   6: panic::main
             at ./src/main.rs:4:6
   7: core::ops::function::FnOnce::call_once
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/ops/function.rs:250:5
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
```

</Listing>

خروجی مفصل است! شکل دقیقش ممکن است با توجه به سیستم‌عامل و نسخهٔ Rust فرق کند. برای دیدن این اطلاعات، debug symbol ها باید فعال باشند. مثل این مثال، اگر `cargo build` یا `cargo run` را بدون گزینهٔ `--release` اجرا کنید، این symbol ها به‌طور پیش‌فرض فعال‌اند.

در نمونهٔ ۹-۲، خط ۶ از backtrace به محل مشکل در پروژه اشاره می‌کند: خط ۴ فایل _src/main.rs_. برای جلوگیری از panic، از اولین خط backtrace که به یکی از فایل‌های خودمان اشاره دارد شروع می‌کنیم. در نمونهٔ ۹-۱ عمداً کد مشکل‌دار نوشتیم. کافی است دیگر عضوی بیرون از محدودهٔ vector درخواست نکنیم. دفعهٔ بعد که برنامه panic کرد، بررسی کنید کدام عمل با چه مقدارهایی باعث panic شده و برنامه به‌جای آن باید چه‌کار کند.

در بخش [«چه وقت از `panic!` استفاده کنیم؟»][to-panic-or-not-to-panic]<!-- ignore --> همین فصل دوباره به `panic!` و زمان استفاده از آن برمی‌گردیم. فعلاً ببینیم چطور با `Result` خطا را جبران کنیم.

{{#quiz ../quizzes/ch09-01-panic.toml}}

[to-panic-or-not-to-panic]: ch09-03-to-panic-or-not-to-panic.html#to-panic-or-not-to-panic
