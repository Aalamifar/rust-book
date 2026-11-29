## سفارشی‌سازی build با release profileها { #customizing-builds-with-release-profiles }

در Rust، _Release Profileها_ مجموعه‌ای از profile‌های
ازپیش‌تعریف‌شده و قابل‌سفارشی‌سازی هستند. هر profile پیکربندی متفاوتی دارد
و به برنامه‌نویس اجازه می‌دهد گزینه‌های مختلف compile کد را با کنترل
بیشتری تنظیم کند. هر profile مستقل از profile‌های دیگر پیکربندی می‌شود.

Cargo دو profile اصلی دارد: profile `dev` که هنگام اجرای دستور
`cargo build` استفاده می‌شود و profile `release` که با اجرای
`cargo build --release` به کار می‌رود. تنظیمات پیش‌فرض profile `dev`
برای فرایند توسعه مناسب‌اند؛ در مقابل، تنظیمات profile `release` برای
ساخت نسخهٔ نهایی برنامه در نظر گرفته شده‌اند.

ممکن است نام این profile‌ها را در خروجی دستورهای ساخت دیده باشید:

<!-- manual-regeneration
anywhere, run:
cargo build
cargo build --release
and ensure output below is accurate
-->

```console
$ cargo build
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
$ cargo build --release
    Finished `release` profile [optimized] target(s) in 0.32s
```

عبارت‌های `dev` و `release` در خروجی بالا نام دو profileی هستند که
compiler برای ساخت برنامه از آن‌ها استفاده کرده است.

Cargo برای هر profile تنظیمات پیش‌فرضی دارد. این تنظیمات زمانی اعمال
می‌شوند که در فایل _Cargo.toml_ پروژه هیچ بخشی از نوع `[profile.*]`
تعریف نکرده باشید. با اضافه کردن بخش `[profile.*]` برای هر profileی که
می‌خواهید سفارشی کنید، می‌توانید هر تعداد از تنظیمات پیش‌فرض آن را که
لازم دارید بازنویسی کنید. برای نمونه، مقادیر پیش‌فرض گزینهٔ `opt-level`
در profile‌های `dev` و `release` به این صورت‌اند:

<span class="filename">نام فایل: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

تنظیم `opt-level` میزان بهینه‌سازی‌هایی را مشخص می‌کند که Rust روی کد
اعمال می‌کند. مقدار این گزینه می‌تواند از ۰ تا ۳ باشد. هرچه سطح
بهینه‌سازی بالاتر باشد، زمان compile نیز بیشتر می‌شود. بنابراین اگر در
مرحلهٔ توسعه هستید و مرتباً کدتان را compile می‌کنید، بهتر است سطح
بهینه‌سازی پایین‌تری انتخاب کنید تا compile سریع‌تر انجام شود؛ حتی اگر
برنامهٔ حاصل کمی کندتر اجرا شود.

به همین دلیل مقدار پیش‌فرض `opt-level` در profile `dev` برابر با `0`
است. اما وقتی آمادهٔ انتشار برنامه هستید، بهتر است زمان بیشتری را صرف
compile کنید. در حالت انتشار معمولاً برنامه را یک‌بار compile می‌کنید،
ولی ممکن است آن را بارها اجرا کنید. در نتیجه، release profile زمان
compile بیشتر را با سرعت اجرای بالاتر معاوضه می‌کند. به همین علت مقدار
پیش‌فرض `opt-level` در profile `release` برابر با `3` است.

برای بازنویسی یک تنظیم پیش‌فرض، کافی است مقدار دیگری برای آن در فایل
_Cargo.toml_ قرار دهید. برای مثال، اگر بخواهیم سطح بهینه‌سازی profile
توسعه را روی ۱ تنظیم کنیم، دو خط زیر را به فایل _Cargo.toml_ پروژه
اضافه می‌کنیم:

<span class="filename">نام فایل: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 1
```

این تنظیم، مقدار پیش‌فرض یعنی `0` را بازنویسی می‌کند. از این پس، هنگام
اجرای `cargo build`، Cargo تنظیمات پیش‌فرض profile `dev` را به همراه
تغییر سفارشی ما برای `opt-level` اعمال می‌کند. چون مقدار این گزینه را
روی `1` گذاشته‌ایم، Cargo کد را بیشتر از حالت پیش‌فرض بهینه‌سازی می‌کند،
اما میزان بهینه‌سازی همچنان از حالت انتشار کمتر خواهد بود.

برای مشاهدهٔ فهرست کامل گزینه‌های پیکربندی و مقادیر پیش‌فرض هر profile،
به [مستندات Cargo دربارهٔ profile‌ها](https://doc.rust-lang.org/cargo/reference/profiles.html)
مراجعه کنید.

{{#quiz ../quizzes/ch14-01-release-profiles.toml}}
