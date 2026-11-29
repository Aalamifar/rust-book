## Concurrency با shared state { #shared-state-concurrency }

message passing روش خوبی برای concurrency است. راه دیگری هم هست که در آن چند thread به همان دادهٔ مشترک دسترسی دارند. بخش اول جملهٔ مستندات Go را دوباره ببینید: «از حافظهٔ مشترک برای ارتباط استفاده نکنید.»

ارتباط با حافظهٔ مشترک چه شکلی دارد؟ پیروان message passing چرا دربارهٔ اشتراک حافظه هشدار می‌دهند؟

channel در زبان‌های مختلف به ownership با یک مالک شباهت دارد. وقتی مقدار را از channel فرستادید، دیگر نباید خودتان از آن استفاده کنید. concurrency با حافظهٔ مشترک شبیه مالکیت چندنفره است: چند thread می‌توانند هم‌زمان به یک جای حافظه دسترسی داشته باشند. در فصل ۱۵ دیدید که smart pointer امکان چند مالک را فراهم می‌کند و مدیریت این مالک‌ها پیچیده‌تر است. type system و قواعد ownership در Rust به مدیریت درست کمک می‌کنند. برای نمونه، mutex را بررسی می‌کنیم که یکی از ابزارهای پایهٔ concurrency برای حافظهٔ مشترک است.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-mutexes-to-allow-access-to-data-from-one-thread-at-a-time"></a>

### کنترل دسترسی با mutex { #controlling-access-with-mutexes }

_mutex_ کوتاه‌شدهٔ _mutual exclusion_ است. به کمک آن هر لحظه فقط یک thread اجازهٔ دسترسی به داده را دارد. برای دسترسی به دادهٔ داخل mutex، thread اول درخواست گرفتن lock می‌کند. _lock_ ساختاری در mutex است که نشان می‌دهد کدام thread فعلاً دسترسی انحصاری دارد. برای همین می‌گوییم mutex به کمک lock از دادهٔ درونش محافظت می‌کند.

کار با mutex به دقت نیاز دارد، چون باید دو قاعده را به یاد داشته باشید.

1. پیش از استفاده از داده باید تلاش کنید lock را بگیرید.
2. وقتی کارتان با داده تمام شد، lock را آزاد کنید تا thread دیگری بتواند آن را بگیرد.

یک جلسه با چند سخنران و فقط یک میکروفون را تصور کنید. هر سخنران پیش از صحبت باید درخواست میکروفون کند. بعد از گرفتن آن، هر قدر لازم است حرف می‌زند و در پایان میکروفون را به نفر بعدی می‌دهد که درخواست کرده است. اگر کسی فراموش کند میکروفون را پس بدهد، هیچ‌کس دیگری نمی‌تواند حرف بزند. مدیریت نادرست میکروفون مشترک برنامهٔ جلسه را به هم می‌زند.

مدیریت mutex می‌تواند سخت باشد و برای همین خیلی‌ها channel را ترجیح می‌دهند. با این حال type system و ownership در Rust جلوی اشتباه‌های مربوط به گرفتن و آزاد کردن lock را می‌گیرند.

#### API مربوط به `Mutex<T>` { #the-api-of-mutext }

برای شروع، در Listing 16-12 از mutex در یک محیط تک-thread استفاده می‌کنیم تا روش کار روشن باشد.

<Listing number="16-12" file-name="src/main.rs" caption="بررسی API مربوط به `Mutex<T>` در محیط تک-thread">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-12/src/main.rs}}
```

</Listing>

مثل بسیاری از typeها، `Mutex<T>` را با associated function به نام `new` می‌سازیم. برای دسترسی به دادهٔ داخل mutex از `lock` استفاده می‌کنیم. این فراخوانی thread فعلی را متوقف می‌کند تا نوبت گرفتن lock برسد.

اگر thread دیگری که lock را دارد panic کند، فراخوانی `lock` خطا می‌دهد. در این مثال با `unwrap` کاری می‌کنیم که thread فعلی هم در چنین حالتی panic کند.

بعد از گرفتن lock، مقدار برگشتی را که اینجا `num` نام دارد می‌توانیم مثل یک mutable reference به دادهٔ داخلش به کار ببریم. type system مطمئن می‌شود قبل از استفاده از مقدار `m`، lock را گرفته‌ایم. type مربوط به `m`، برابر `Mutex<i32>` است. برای دسترسی به مقدار `i32` باید `lock` را صدا بزنیم. type system راه دیگری به مقدار داخلی نمی‌دهد.

`lock` مقداری از نوع `MutexGuard` در یک `LockResult` می‌دهد که با `unwrap` بازش کردیم. `MutexGuard`، `Deref` را پیاده‌سازی می‌کند تا به دادهٔ داخلی برسیم. پیاده‌سازی `Drop` هم دارد و وقتی `MutexGuard` از scope داخلی بیرون برود، lock خودکار آزاد می‌شود. پس ممکن نیست یادمان برود lock را آزاد کنیم و از این راه دسترسی threadهای دیگر را ببندیم.

بعد از آزاد شدن lock، می‌توانیم مقدار mutex را چاپ کنیم و ببینیم که مقدار `i32` داخل آن به `6` تغییر کرده است.

<!-- Old headings. Do not remove or links may break. -->

<a id="sharing-a-mutext-between-multiple-threads"></a>

#### دسترسی مشترک به `Mutex<T>` { #shared-access-to-mutext }

حالا می‌خواهیم با `Mutex<T>` یک مقدار را بین چند thread شریک کنیم. ده thread می‌سازیم تا هر کدام یک واحد به شمارنده اضافه کنند و مقدار از صفر به ده برسد. Listing 16-13 خطای compiler دارد. از همین خطا یاد می‌گیریم چطور `Mutex<T>` را درست به کار ببریم.

<Listing number="16-13" file-name="src/main.rs" caption="ده thread که هر کدام شمارندهٔ محافظت‌شده با `Mutex<T>` را یکی زیاد می‌کنند">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-13/src/main.rs}}
```

</Listing>

مثل Listing 16-12، یک variable به نام `counter` می‌سازیم که `i32` را داخل `Mutex<T>` نگه دارد. سپس روی یک بازهٔ عددی می‌چرخیم و ده thread می‌سازیم. به هر `thread::spawn` همان closure را می‌دهیم. closure شمارنده را به thread منتقل می‌کند، `lock` را روی `Mutex<T>` صدا می‌زند و مقدار داخل mutex را یکی زیاد می‌کند. وقتی thread اجرای closure را تمام کند، `num` از scope بیرون می‌رود و lock آزاد می‌شود تا thread دیگری آن را بگیرد.

در thread اصلی، همهٔ join handleها را جمع می‌کنیم. مثل Listing 16-2، روی هر handle، `join` را صدا می‌زنیم تا منتظر تمام شدن همهٔ threadها بمانیم. آخر کار، thread اصلی lock را می‌گیرد و نتیجه را چاپ می‌کند.

گفتیم این مثال compile نمی‌شود. حالا دلیلش را ببینیم.

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-13/output.txt}}
```

خطا می‌گوید مقدار `counter` در دور قبلی loop منتقل شده است. Rust اجازه نمی‌دهد ownership مربوط به یک `counter` را به چند thread منتقل کنیم. بیایید با روشی که در فصل ۱۵ برای چند مالک دیدیم خطا را رفع کنیم.

#### چند مالک برای چند thread { #multiple-ownership-with-multiple-threads }

در فصل ۱۵ با smart pointer به نام `Rc<T>` مقداری ساختیم که reference count داشت و چند بخش می‌توانستند مالک آن باشند. اینجا هم آن را امتحان می‌کنیم. در Listing 16-14، `Mutex<T>` را داخل `Rc<T>` می‌گذاریم و پیش از انتقال ownership به thread، آن را clone می‌کنیم.

<Listing number="16-14" file-name="src/main.rs" caption="تلاش برای دادن ownership مشترک `Mutex<T>` به چند thread با `Rc<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-14/src/main.rs}}
```

</Listing>

دوباره compile می‌کنیم، ولی این بار خطای دیگری می‌بینیم.

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-14/output.txt}}
```

پیام طولانی است. قسمت اصلی‌اش این است: `` `Rc<Mutex<i32>>` cannot be sent between threads safely ``. دلیل را هم می‌گوید: `` the trait `Send` is not implemented for `Rc<Mutex<i32>>` ``. در بخش بعد `Send` را می‌بینیم. این trait کمک می‌کند مطمئن شویم type مورداستفاده در چند thread برای concurrency مناسب است.

به اشتراک گذاشتن `Rc<T>` بین threadها امن نیست. `Rc<T>` با هر `clone` شمارندهٔ reference را زیاد می‌کند و با drop شدن هر clone آن را کم می‌کند. اما سازوکاری ندارد که نگذارد thread دیگری در میانهٔ تغییر شمارنده دخالت کند. شمارنده ممکن است غلط شود و در نتیجه حافظه آزاد نشود، یا مقداری قبل از تمام شدن کارمان drop شود. typeی می‌خواهیم که مثل `Rc<T>` باشد و تغییر شمارنده را به‌شکل thread-safe انجام دهد.

#### شمارش atomic برای reference با `Arc<T>` { #atomic-reference-counting-with-arct }

`Arc<T>` شبیه `Rc<T>` است و استفاده از آن در محیط concurrent امن است. حرف _a_ از _atomic_ می‌آید، یعنی reference count را با عملیات atomic تغییر می‌دهد. atomic نوع دیگری از ابزار پایهٔ concurrency است. برای جزئیات می‌توانید [مستندات `std::sync::atomic`][atomic]<!-- ignore --> را بخوانید. فعلاً کافی است بدانید این typeها شبیه primitive typeها کار می‌کنند و می‌شود آن‌ها را بین threadها به‌طور امن شریک کرد.

شاید بپرسید چرا همهٔ primitive typeها atomic نیستند یا چرا standard library به‌طور پیش‌فرض از `Arc<T>` استفاده نمی‌کند. thread safety هزینهٔ عملکرد دارد و بهتر است فقط وقتی لازم است آن را بپذیریم. اگر فقط داخل یک thread کار می‌کنید، برنامه بدون تضمین‌های atomic می‌تواند سریع‌تر اجرا شود.

به مثال برگردیم. `Arc<T>` و `Rc<T>` API یکسانی دارند. کافی است خط `use` و فراخوانی‌های `new` و `clone` را عوض کنیم. Listing 16-15 حالا compile و اجرا می‌شود.

<Listing number="16-15" file-name="src/main.rs" caption="قرار دادن `Mutex<T>` داخل `Arc<T>` برای مالکیت مشترک بین threadها">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-15/src/main.rs}}
```

</Listing>

کد این نتیجه را چاپ می‌کند.

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Result: 10
```

از صفر تا ده شمردیم. کار بزرگی نیست، ولی `Mutex<T>` و thread safety را در عمل دیدیم. همین ساختار برای کارهایی پیچیده‌تر از زیاد کردن شمارنده هم مناسب است. مثلاً یک محاسبه را به چند قسمت مستقل تقسیم کنید، هر قسمت را به یک thread بدهید و با `Mutex<T>` اجازه دهید هر thread سهم خودش را در نتیجهٔ نهایی ثبت کند.

اگر فقط چند عملیات عددی ساده انجام می‌دهید، [module به نام `std::sync::atomic` در standard library][atomic]<!-- ignore --> typeهایی ساده‌تر از `Mutex<T>` دارد. این typeها دسترسی atomic، concurrent و امن به primitive typeها می‌دهند. اینجا عمداً `Mutex<T>` را با یک primitive type به کار بردیم تا روی رفتار خود `Mutex<T>` تمرکز کنیم.

<!-- Old headings. Do not remove or links may break. -->

<a id="similarities-between-refcelltrct-and-mutextarct"></a>

### مقایسهٔ `RefCell<T>` و `Rc<T>` با `Mutex<T>` و `Arc<T>` { #comparing-refcelltrct-and-mutextarct }

شاید دیده باشید که `counter` را immutable تعریف کردیم، ولی توانستیم mutable reference به مقدار درونش بگیریم. یعنی `Mutex<T>` هم مثل خانوادهٔ `Cell` از interior mutability پشتیبانی می‌کند. در فصل ۱۵ برای تغییر محتوای `Rc<T>` از `RefCell<T>` استفاده کردیم. اینجا برای تغییر محتوای `Arc<T>` از `Mutex<T>` استفاده می‌کنیم.

با `Mutex<T>` هم Rust نمی‌تواند جلوی همهٔ خطاهای منطقی را بگیرد. در فصل ۱۵ دیدیم که دو مقدار `Rc<T>` می‌توانند با اشاره به یکدیگر reference cycle درست کنند و باعث memory leak شوند. `Mutex<T>` هم ممکن است به _deadlock_ برسد. فرض کنید یک عملیات به دو lock نیاز دارد و دو thread هر کدام یکی از آن‌ها را گرفته‌اند. اگر هر کدام منتظر lock دیگری بماند، هر دو برای همیشه متوقف می‌شوند. اگر دوست دارید، برنامه‌ای در Rust بنویسید که deadlock داشته باشد. بعد دربارهٔ روش‌های کم کردن خطر deadlock با mutex در زبان دلخواهتان بخوانید و آن‌ها را در Rust امتحان کنید. مستندات API مربوط به `Mutex<T>` و `MutexGuard` در standard library هم مفید است.

در پایان فصل، traitهای `Send` و `Sync` و کاربردشان با typeهایی که خودمان تعریف می‌کنیم را می‌بینیم.

{{#quiz ../quizzes/ch16-03-shared-state.toml}}

[atomic]: https://doc.rust-lang.org/std/sync/atomic/index.html
