# سنجیدن گزینه‌های طراحی { #design-trade-offs }

این بخش دربارهٔ **مزایا و هزینه‌های تصمیم‌های طراحی** در Rust است. برای کار حرفه‌ای با Rust، تنها دانستن سازوکار زبان کافی نیست. باید تشخیص دهید کدام یک از ابزارهای Rust برای یک کار مشخص مناسب است. در این بخش چند آزمون دربارهٔ همین انتخاب‌ها می‌بینید. بعد از هر آزمون، دلیل پاسخ هر سؤال را با جزئیات توضیح می‌دهیم.

این یک نمونه از شکل سؤال‌هاست. هر سؤال با معرفی یک موقعیت طراحی نرم‌افزار و چند طرح ممکن شروع می‌شود:

> **زمینه:** برنامه‌ای می‌سازید که تنظیمات سراسری دارد. مثلاً flagهای command line در آن قرار می‌گیرند.
>
> **قابلیت:** برنامه باید بتواند immutable reference به این تنظیمات را در بخش‌های مختلف دست‌به‌دست کند.
>
> **طرح‌ها:** چند روش پیشنهادی برای پیاده‌سازی این قابلیت در ادامه می‌آید.
>
> ```rust,ignore
> use std::rc::Rc;
> use std::sync::Arc;
>
> struct Config { 
>     flags: Flags,
>     // .. more fields ..
> }
> 
> // Option 1: use a reference
> struct ConfigRef<'a>(&'a Config);
> 
> // Option 2: use a reference-counted pointer
> struct ConfigRef(Rc<Config>);
> 
> // Option 3: use an atomic reference-counted pointer
> struct ConfigRef(Arc<Config>);
> ```

با توجه به زمینه و قابلیت اصلی، هر سه طرح گزینه‌های معتبری هستند. برای انتخاب مناسب‌ترین گزینه باید دربارهٔ هدف‌های سیستم بیشتر بدانیم. پس یک شرط تازه می‌گذاریم:

> هر گزینهٔ طراحی را که شرط زیر را دارد انتخاب کنید:
>
> **شرط:** باید بتوان reference مربوط به تنظیمات را بین چند thread به اشتراک گذاشت.
>
> **پاسخ:**
>
> <input type="checkbox" checked disabled> گزینهٔ ۱ <br>
> <input type="checkbox" disabled> گزینهٔ ۲ <br>
> <input type="checkbox" checked disabled> گزینهٔ ۳ <br>

به زبان دقیق‌تر، `ConfigRef` باید [`Send`] و [`Sync`] را پیاده کند. با فرض `Config: Send + Sync`، هر دو `&Config` و `Arc<Config>` این شرط را دارند، اما [`Rc`] ندارد، چون pointer با reference count غیراتمی thread-safe نیست. پس گزینهٔ ۲ شرط را ندارد و گزینهٔ ۳ دارد.

شاید فکر کنید گزینهٔ ۱ هم شرط را ندارد، چون functionهایی مثل [`thread::spawn`] می‌خواهند تمام داده‌ای که به thread منتقل می‌شود فقط referenceهایی با lifetime به صورت `'static` داشته باشد. اما این دلیل برای رد گزینهٔ ۱ کافی نیست:
1. می‌توان `Config` را در یک static variable سراسری، مثلاً با [`OnceLock`]، ذخیره کرد تا reference از نوع `&'static Config` بسازیم.
2. همهٔ روش‌های concurrency به lifetime از نوع `'static` نیاز ندارند. [`thread::scope`] یکی از نمونه‌هاست.

پس شرط آن‌طور که نوشته شده فقط typeهای بدون [`Send`] را رد می‌کند. گزینه‌های ۱ و ۳ پاسخ درست‌اند.

[`thread::spawn`]: https://doc.rust-lang.org/std/thread/fn.spawn.html
[`Send`]: https://doc.rust-lang.org/std/marker/trait.Send.html
[`Sync`]: https://doc.rust-lang.org/std/marker/trait.Sync.html
[`Rc`]: https://doc.rust-lang.org/std/rc/struct.Rc.html
[`OnceLock`]: https://doc.rust-lang.org/std/sync/struct.OnceLock.html
[`thread::scope`]: https://doc.rust-lang.org/std/thread/fn.scope.html

<hr>

حالا سؤال‌های پایین را امتحان کنید. هر بخش آزمونی دربارهٔ یک موقعیت مشخص دارد. آزمون را تکمیل کنید و بعد حتماً توضیح پاسخ‌ها را بخوانید.<!-- These questions are both experimental and opinionated &mdash; please leave us feedback via the bug button 🐞 if you disagree with our answers. -->

کنار هر آزمون، link مربوط به crateهای رایجی را هم داریم که آن آزمون از آن‌ها الهام گرفته است.

## referenceها { #references }

*منبع الهام:* [Bevy assets]، [Petgraph node indices] و [Cargo units]

{{#quiz ../quizzes/ch17-05-design-challenge-references.toml}}


[Bevy assets]: https://docs.rs/bevy/0.11.2/bevy/asset/struct.Assets.html
[Petgraph node indices]: https://docs.rs/petgraph/0.6.4/petgraph/graph/struct.NodeIndex.html
[Cargo units]: https://docs.rs/cargo/0.73.1/cargo/core/compiler/struct.Unit.html

## درخت traitها { #trait-trees }

*منبع الهام:* [Yew components] و [Druid widgets]

{{#quiz ../quizzes/ch17-05-design-challenge-trait-trees.toml}}

[Yew components]: https://docs.rs/yew/0.20.0/yew/html/trait.Component.html
[Druid widgets]: https://docs.rs/druid/0.8.3/druid/trait.Widget.html

## dispatch { #dispatch }

*منبع الهام:* [Bevy systems]، [Diesel queries] و [Axum handlers]

{{#quiz ../quizzes/ch17-05-design-challenge-dispatch.toml}}

[Bevy systems]: https://docs.rs/bevy_ecs/0.11.2/bevy_ecs/system/trait.IntoSystem.html
[Diesel queries]: https://docs.diesel.rs/2.1.x/diesel/query_dsl/trait.BelongingToDsl.html
[Axum handlers]: https://docs.rs/axum/0.6.20/axum/handler/trait.Handler.html

## مقدارهای میانی { #intermediates }

*منبع الهام:* [Serde] و [miniserde]

{{#quiz ../quizzes/ch17-05-design-challenge-intermediates.toml}}

[Serde]: https://docs.rs/serde/1.0.188/serde/trait.Serialize.html
[miniserde]: https://docs.rs/miniserde/0.1.34/miniserde/trait.Serialize.html
