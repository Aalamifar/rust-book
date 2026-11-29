## جدا کردن moduleها در فایل‌های مختلف { #separating-modules-into-different-files }

در نمونه‌های این فصل تا اینجا چند module را در یک فایل تعریف کرده‌ایم. وقتی moduleها بزرگ‌تر می‌شوند، می‌توانید تعریف هرکدام را به فایل جدا ببرید تا پیدا کردن بخش‌های مختلف کد راحت‌تر شود.

از کد Listing 7-17 شروع می‌کنیم که چند module برای رستوران داشت. به‌جای تعریف همهٔ moduleها در فایل crate root، آن‌ها را به فایل‌های جدا می‌بریم. در این نمونه crate root همان _src/lib.rs_ است، ولی این روش برای binary crateهایی که crate root آن‌ها _src/main.rs_ است هم کار می‌کند.

اول module به نام `front_of_house` را به فایل خودش می‌بریم. بدنهٔ داخل آکولاد را حذف کنید و فقط خط `mod front_of_house;` را نگه دارید تا _src/lib.rs_ شبیه Listing 7-21 شود. تا فایل _src/front_of_house.rs_ را طبق Listing 7-22 نسازیم، کد compile نمی‌شود.

<Listing number="7-21" file-name="src/lib.rs" caption="تعریف module به نام `front_of_house` که بدنه‌اش در *src/front_of_house.rs* خواهد بود">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/lib.rs}}
```

</Listing>

بعد کدی را که داخل آکولاد بود، مثل Listing 7-22 در فایل تازهٔ _src/front_of_house.rs_ بگذارید. compiler به این دلیل سراغ این فایل می‌رود که در crate root تعریف یک module به نام `front_of_house` را دیده است.

<Listing number="7-22" file-name="src/front_of_house.rs" caption="تعریف‌های داخل module به نام `front_of_house` در فایل *src/front_of_house.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/front_of_house.rs}}
```

</Listing>

برای وارد کردن یک فایل به module tree کافی است _یک بار_ آن را با `mod` تعریف کنید. compiler از روی محل همین `mod` می‌فهمد فایل بخشی از پروژه است و کد آن در کدام نقطه از module tree قرار دارد. در فایل‌های دیگر پروژه، برای استفاده از کد این فایل، path تعریف آن را بنویسید، همان‌طور که در بخش [«استفاده از path برای دسترسی به item در module tree»][paths]<!-- ignore --> دیدیم. رفتار `mod` با عملیات include که شاید در زبان‌های دیگر دیده باشید فرق دارد.

حالا `hosting` را به فایل جدا می‌بریم. اینجا روند کمی فرق می‌کند، چون `hosting` فرزند `front_of_house` است، نه module ریشه. فایل `hosting` را در پوشه‌ای می‌گذاریم که نامش از moduleهای بالاتر در module tree می‌آید. در این مثال، پوشهٔ تازه _src/front_of_house_ است.

برای شروع انتقال `hosting`، محتوای _src/front_of_house.rs_ را طوری تغییر می‌دهیم که فقط تعریف module به نام `hosting` در آن بماند:

<Listing file-name="src/front_of_house.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house.rs}}
```

</Listing>

بعد پوشهٔ _src/front_of_house_ را می‌سازیم و تعریف‌های داخل `hosting` را در فایل _hosting.rs_ می‌گذاریم:

<Listing file-name="src/front_of_house/hosting.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house/hosting.rs}}
```

</Listing>

اگر _hosting.rs_ را در پوشهٔ _src_ بگذاریم، compiler انتظار دارد module به نام `hosting` در crate root تعریف شده باشد، نه داخل `front_of_house`. این قواعد جست‌وجو کمک می‌کنند چیدمان فایل‌ها و پوشه‌ها با module tree هماهنگ بماند.

> ### مسیرهای جایگزین فایل { #alternate-file-paths }
>
> تا اینجا مسیرهای رایجی را دیدیم که Rust compiler بررسی می‌کند. Rust از شکل قدیمی‌تری هم پشتیبانی می‌کند. برای module به نام `front_of_house` که در crate root تعریف شده، compiler کد را در یکی از این دو فایل جست‌وجو می‌کند:
>
> - _src/front_of_house.rs_، همان مسیری که دیدیم
> - _src/front_of_house/mod.rs_، شکل قدیمی که هنوز پشتیبانی می‌شود
>
> برای `hosting` که submodule مربوط به `front_of_house` است، compiler به سراغ این فایل‌ها می‌رود:
>
> - _src/front_of_house/hosting.rs_، همان مسیری که دیدیم
> - _src/front_of_house/hosting/mod.rs_، شکل قدیمی که هنوز پشتیبانی می‌شود
>
> اگر برای یک module هم‌زمان از هر دو شکل استفاده کنید، compiler خطا می‌دهد. استفاده از دو شکل برای moduleهای متفاوت در یک پروژه مجاز است، اما پیدا کردن کد را برای دیگران سخت‌تر می‌کند.
>
> ایراد اصلی استفاده از فایل‌های هم‌نام _mod.rs_ این است که ممکن است چندین فایل با همین نام داشته باشید. اگر چند فایل را هم‌زمان در ویرایشگر باز کنید، تشخیصشان از هم سخت می‌شود.

کد هر module را به فایلی جدا بردیم، در حالی که module tree همان شکل پیشین را دارد. فراخوانی‌ها در `eat_at_restaurant` بدون هیچ تغییری کار می‌کنند، حتی اگر تعریف‌ها در فایل‌های مختلف باشند. با این روش، هر وقت module بزرگ‌تر شد، می‌توانید آن را به فایل تازه‌ای منتقل کنید.

statement مربوط به `pub use crate::front_of_house::hosting` در _src/lib.rs_ هم تغییری نکرده است. `use` تعیین نمی‌کند چه فایل‌هایی همراه crate compile شوند. keyword به نام `mod`، module را تعریف می‌کند و Rust برای کد مربوط به آن، دنبال فایلی هم‌نام module می‌گردد.

{{#quiz ../quizzes/ch07-05-files.toml}}

## جمع‌بندی { #summary }

با Rust می‌توانید package را به چند crate و هر crate را به چند module تقسیم کنید. برای استفاده از item یک module در module دیگر، absolute path یا relative path آن را می‌نویسید. با `use` می‌توانید path را به scope بیاورید تا دفعه‌های بعد از راه کوتاه‌تر استفاده کنید. کد داخل module به‌طور پیش‌فرض private است. با افزودن `pub` می‌توانید تعریف‌های موردنیاز را public کنید.

در فصل بعد، چند data structure برای collection را در standard library می‌بینیم که می‌توانید در کدی که مرتب کرده‌اید به کار ببرید.

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
