<!-- Old headings. Do not remove or links may break. -->

<a id="extensible-concurrency-with-the-sync-and-send-traits"></a>
<a id="extensible-concurrency-with-the-send-and-sync-traits"></a>

## گسترش concurrency با `Send` و `Sync` { #extensible-concurrency-with-send-and-sync }

تقریباً همهٔ امکاناتی که تا اینجا برای concurrency دیدیم بخشی از standard library بودند. راه‌های شما فقط به خود زبان و standard library محدود نیست. می‌توانید امکانات تازه‌ای برای concurrency بنویسید یا از کار دیگران استفاده کنید.

با این حال، دو مفهوم کلیدی concurrency با خود زبان گره خورده‌اند: traitهای `Send` و `Sync` از `std::marker`.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-transference-of-ownership-between-threads-with-send"></a>

### انتقال ownership بین threadها { #transferring-ownership-between-threads }

`Send` یک _marker trait_ است، یعنی با آن ویژگی یک type را مشخص می‌کنیم. هر type که `Send` داشته باشد، می‌توان ownership مقدارش را از یک thread به دیگری داد. تقریباً همهٔ typeهای Rust، `Send` دارند، ولی استثناهایی مثل `Rc<T>` هم هست. اگر یک مقدار `Rc<T>` را clone کنید و مالکیت clone را به thread دیگری بدهید، ممکن است هر دو thread هم‌زمان شمارندهٔ reference را عوض کنند. برای همین `Rc<T>` برای کار تک-thread طراحی شده است، جایی که لازم نیست هزینهٔ thread safety را بپردازید.

type system و trait boundهای Rust جلوی فرستادن ناامن `Rc<T>` بین threadها را می‌گیرند. در Listing 16-14 این کار را امتحان کردیم و خطای `` the trait `Send` is not implemented for `Rc<Mutex<i32>>` `` گرفتیم. وقتی آن را با `Arc<T>` که `Send` دارد عوض کردیم، کد compile شد.

اگر تمام قسمت‌های یک type از نوع `Send` باشند، خود type هم خودکار `Send` است. تقریباً همهٔ primitive typeها `Send` هستند. raw pointer استثناست و در فصل ۲۰ به آن می‌پردازیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-access-from-multiple-threads-with-sync"></a>

### دسترسی از چند thread { #accessing-from-multiple-threads }

marker trait به نام `Sync` نشان می‌دهد که می‌توان از چند thread به مقدار یک type، reference گرفت و با آن به‌طور امن کار کرد. به بیان دیگر، type به نام `T` وقتی `Sync` است که `&T`، یعنی immutable reference به `T`، از نوع `Send` باشد و بتوان آن reference را امن به thread دیگری فرستاد. مثل `Send`، primitive typeهای دارای این ویژگی و typeهایی که همهٔ اجزایشان `Sync` است، خودشان `Sync` هستند.

<!-- BEGIN INTERVENTION: 43081862-aac8-4e18-9c55-1107ea4c7cc1 -->

`Sync` در Rust به معنای رایج thread-safe نزدیک است. یعنی چند thread concurrent می‌توانند به‌طور امن از یک داده استفاده کنند. `Send` و `Sync` را جدا داریم چون بعضی typeها یکی را دارند، بعضی هر دو و بعضی هیچ‌کدام را. چند مثال:
* smart pointer به نام `Rc<T>`، نه `Send` است نه `Sync`. دلیلش را در بخش قبل دیدید.
* `RefCell<T>` که در فصل ۱۵ دیدید و خانوادهٔ `Cell<T>`، اگر `T: Send` باشد، `Send` هستند، ولی `Sync` نیستند. می‌توان خود `RefCell` را به thread دیگر فرستاد، ولی چند thread نمی‌توانند هم‌زمان به آن دسترسی داشته باشند. borrow checking که `RefCell<T>` در runtime انجام می‌دهد، thread-safe نیست.
* smart pointer به نام `Mutex<T>`، با شرط مناسب روی type داخلش، هم `Send` است هم `Sync`. می‌شود دسترسی به آن را بین چند thread شریک کرد، همان‌طور که در بخش [«دسترسی مشترک به `Mutex<T>`»][sharing-a-mutext-between-multiple-threads]<!-- ignore --> دیدید.
* `MutexGuard<'a, T>` که `Mutex::lock` برمی‌گرداند، اگر `T: Sync` باشد، `Sync` است ولی `Send` نیست. دلیلش این است که [بعضی سیستم‌ها می‌خواهند همان thread که lock را گرفته آن را آزاد کند][mutex-guards-are-not-send].

<!-- END INTERVENTION: 43081862-aac8-4e18-9c55-1107ea4c7cc1 -->

### پیاده‌سازی دستی `Send` و `Sync` به unsafe نیاز دارد { #implementing-send-and-sync-manually-is-unsafe }

typeهایی که همهٔ اجزایشان `Send` و `Sync` دارند، این traitها را خودکار می‌گیرند. پس معمولاً خودمان آن‌ها را پیاده‌سازی نمی‌کنیم. marker trait حتی methodی برای پیاده‌سازی ندارد. این traitها کمک می‌کنند قواعد مربوط به concurrency برقرار بمانند.

برای پیاده‌سازی دستی این traitها باید از unsafe Rust استفاده کنیم. در فصل ۲۰ دربارهٔ unsafe بیشتر می‌خوانید. فعلاً کافی است بدانید اگر type تازهٔ concurrent از اجزای `Send` و `Sync` ساخته نشده باشد، باید با دقت بررسی کنیم که تضمین‌های ایمنی رعایت می‌شوند. [The Rustonomicon][nomicon] دربارهٔ این تضمین‌ها و حفظ آن‌ها بیشتر توضیح می‌دهد.

## جمع‌بندی { #summary }

در این کتاب باز هم سراغ concurrency می‌رویم. فصل بعد روی async programming تمرکز دارد. در پروژهٔ فصل ۲۱ هم مفهوم‌های این فصل را در موقعیتی واقعی‌تر از مثال‌های کوچک اینجا به کار می‌بریم.

همان‌طور که دیدید، بخش کمی از سازوکار concurrency در خود زبان است و خیلی از راه‌حل‌ها به‌شکل crate عرضه می‌شوند. این crateها سریع‌تر از standard library تغییر می‌کنند. پس برای یک پروژهٔ چند thread، راه‌حل‌های به‌روز را هم بررسی کنید.

standard library در Rust برای message passing، channel دارد و smart pointerهایی مثل `Mutex<T>` و `Arc<T>` را برای کار امن در محیط concurrent فراهم می‌کند. type system و borrow checker جلوی data race و reference نامعتبر را می‌گیرند. وقتی کد compile شود، می‌توانید آن را روی چند thread بدون بسیاری از bugهای سخت‌پیدای رایج در زبان‌های دیگر اجرا کنید. حالا می‌توانید با خیال راحت‌تر سراغ concurrent programming بروید.

{{#quiz ../quizzes/ch16-04-extensible-concurrency-send-and-sync.toml}}

[sharing-a-mutext-between-multiple-threads]: ch16-03-shared-state.html#sharing-a-mutext-between-multiple-threads
[nomicon]: https://doc.rust-lang.org/nomicon/index.html
[mutex-guards-are-not-send]: https://github.com/rust-lang/rust/issues/23465#issuecomment-82730326
