## methodها { #methods }

method شبیه function است. با keyword به نام `fn` و یک نام تعریف می‌شود، می‌تواند parameter و مقدار برگشتی داشته باشد و وقتی صدایش می‌زنیم کد داخلش اجرا می‌شود. تفاوت در این است که method در محدودهٔ یک struct، enum یا trait object تعریف می‌شود. enum و trait object را به‌ترتیب در [فصل ۶][enums]<!-- ignore --> و [فصل ۱۸][trait-objects]<!-- ignore --> می‌بینید. اولین parameter یک method همیشه `self` است و همان instance را نشان می‌دهد که method روی آن صدا زده می‌شود.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-methods"></a>

### syntax مربوط به method { #method-syntax }

تا اینجا `area` یک function بود که instance از `Rectangle` را به‌عنوان parameter می‌گرفت. در Listing 5-13 آن را به method به نام `area` روی struct به نام `Rectangle` تبدیل می‌کنیم.

<Listing number="5-13" file-name="src/main.rs" caption="تعریف method به نام `area` روی struct به نام `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-13/src/main.rs}}
```

</Listing>

برای تعریف function در محدودهٔ `Rectangle`، یک block به نام `impl` برای `Rectangle` باز می‌کنیم. `impl` کوتاه‌شدهٔ implementation، یعنی پیاده‌سازی، است. هر چیزی داخل این block به type به نام `Rectangle` تعلق دارد. بعد `area` را داخل آکولادهای `impl` می‌بریم و اولین parameter، که اینجا تنها parameter هم هست، را هم در signature و هم در بدنه به `self` تغییر می‌دهیم. در `main` هم به‌جای اینکه `area` را جداگانه صدا بزنیم و `rect1` را به آن بدهیم، از _method syntax_ استفاده می‌کنیم. بعد از instance یک نقطه می‌گذاریم و نام method و پرانتزهای حاوی argumentها را می‌نویسیم.

در signature مربوط به `area` به‌جای `rectangle: &Rectangle`، از `&self` استفاده می‌کنیم. `&self` شکل کوتاه `self: &Self` است. در یک block از نوع `impl`، عبارت `Self` نام دیگر همان type است که `impl` برایش نوشته شده. اولین parameter یک method باید `self` باشد و به `Self` مربوط باشد. برای همین Rust اجازه می‌دهد در جای اولین parameter فقط نام `self` را بنویسید. مثل `rectangle: &Rectangle`، هنوز به `&` نیاز داریم تا معلوم باشد method این instance را borrow می‌کند. method می‌تواند ownership مربوط به `self` را بگیرد، آن را فقط برای خواندن borrow کند، مثل همین نمونه، یا آن را برای تغییر borrow کند. این انتخاب‌ها برای parameterهای دیگر هم وجود دارند.

به همان دلیلی `&self` را انتخاب کردیم که در نسخهٔ قبلی از `&Rectangle` استفاده کردیم. می‌خواهیم داده را بخوانیم و ownership را در جای قبلی نگه داریم. اگر بخواهیم method همان instance را تغییر دهد، اولین parameter را به‌شکل `&mut self` می‌نویسیم. methodی که فقط `self` بگیرد و ownership مربوط به instance را بردارد کمتر رایج است. معمولاً وقتی به کار می‌آید که method قرار است `self` را به چیز دیگری تبدیل کند و بعد از تبدیل نباید بتوان از instance اصلی استفاده کرد.

یک دلیل مهم برای انتخاب method به‌جای function، مرتب ماندن کد است. method syntax داریم و لازم نیست type مربوط به `self` را در هر signature تکرار کنیم. علاوه بر آن، همهٔ کارهایی که روی یک instance می‌توان انجام داد در یک block از نوع `impl` کنار هم هستند. به این ترتیب کسی که بعداً از library ما استفاده می‌کند، لازم نیست برای پیدا کردن قابلیت‌های `Rectangle` دنبال بخش‌های مختلف بگردد.

می‌توانیم به method همان نام یکی از fieldهای struct را بدهیم. برای نمونه، روی `Rectangle` یک method به نام `width` تعریف می‌کنیم.

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-06-method-field-interaction/src/main.rs:here}}
```

</Listing>

اینجا method به نام `width` وقتی مقدار field به نام `width` بزرگ‌تر از `0` باشد، `true` برمی‌گرداند و وقتی مقدار `0` باشد، `false`. پس می‌توانیم field را داخل method هم‌نامش برای هر کاری به کار ببریم. در `main` اگر بعد از `rect1.width` پرانتز بگذاریم، Rust می‌فهمد منظورمان method به نام `width` است. بدون پرانتز، منظورمان field به نام `width` است.

زیاد پیش می‌آید که یک method هم‌نام field فقط مقدار همان field را برگرداند. به چنین methodی _getter_ می‌گویند. بعضی زبان‌ها getter را خودکار می‌سازند، اما در Rust خودمان آن را می‌نویسیم. با getter می‌توان field را private و method را public گذاشت. آن‌وقت خواندن مقدار field بخشی از public API محسوب می‌شود و بیرون از type کسی نمی‌تواند مستقیم آن را تغییر دهد. در [فصل ۷][public]<!-- ignore --> دربارهٔ public و private بودن field و method صحبت می‌کنیم.

### methodهایی با parameter بیشتر { #methods-with-more-parameters }

برای تمرین، یک method دیگر روی struct به نام `Rectangle` می‌نویسیم. می‌خواهیم یک instance از `Rectangle`، یک instance دیگر را بگیرد و اگر مستطیل دوم کامل داخل `self`، یعنی مستطیل اول، جا شد `true` برگرداند. در غیر این صورت، خروجی `false` باشد. بعد از تعریف method به نام `can_hold` باید بتوانیم برنامهٔ Listing 5-14 را بنویسیم.

<Listing number="5-14" file-name="src/main.rs" caption="فراخوانی method به نام `can_hold` پیش از پیاده‌سازی آن">

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-14/src/main.rs}}
```

</Listing>

خروجی مورد انتظار به شکل زیر است، چون هر دو اندازهٔ `rect2` از اندازه‌های `rect1` کوچک‌ترند، اما `rect3` از `rect1` پهن‌تر است.

```text
Can rect1 hold rect2? true
Can rect1 hold rect3? false
```

چون قرار است method بنویسیم، آن را داخل block به نام `impl Rectangle` می‌گذاریم. نام method، `can_hold` است و parameter آن یک borrow برای خواندن یک `Rectangle` دیگر است. از شکل فراخوانی هم type را می‌فهمیم. در `rect1.can_hold(&rect2)`، عبارت `&rect2` یک immutable borrow از `rect2`، یعنی یک instance از `Rectangle`، است. فقط لازم است `rect2` را بخوانیم. با این کار ownership آن در `main` می‌ماند و بعد از فراخوانی `can_hold` هم می‌توانیم آن را به کار ببریم. نتیجهٔ `can_hold` یک Boolean است. در بدنه بررسی می‌کنیم که عرض و ارتفاع `self`، هر کدام از اندازهٔ متناظر در `Rectangle` دوم بیشتر باشد. در Listing 5-15، `can_hold` را به همان block از نوع `impl` اضافه می‌کنیم که در Listing 5-13 ساختیم.

<Listing number="5-15" file-name="src/main.rs" caption="پیاده‌سازی method به نام `can_hold` روی `Rectangle` با یک instance دیگر از `Rectangle` به‌عنوان parameter">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-15/src/main.rs:here}}
```

</Listing>

وقتی این کد را با function به نام `main` در Listing 5-14 اجرا کنیم، به خروجی دلخواه می‌رسیم. method می‌تواند چند parameter داشته باشد. آن‌ها را در signature بعد از `self` می‌نویسیم و مثل parameterهای function عمل می‌کنند.

### associated functionها { #associated-functions }

به همهٔ functionهایی که داخل block از نوع `impl` تعریف می‌شوند _associated function_ می‌گویند، چون به type نوشته‌شده بعد از `impl` تعلق دارند. می‌توانیم associated function بدون `self` هم تعریف کنیم. چنین functionی method محسوب نمی‌شود، چون برای کارش به یک instance از آن type نیاز ندارد. قبلاً از همین شکل استفاده کرده‌ایم. `String::from` روی type به نام `String` تعریف شده است.

associated functionهایی که method نیستند، اغلب نقش constructor را دارند؛ یعنی یک instance تازه از struct می‌سازند و برمی‌گردانند. نام رایج آن‌ها `new` است، اما `new` نام ویژه یا داخلی زبان نیست. مثلاً می‌توانیم associated function به نام `square` بنویسیم که فقط یک اندازه بگیرد و همان را برای عرض و ارتفاع به کار ببرد. این‌طوری یک `Rectangle` مربعی می‌سازیم، بدون اینکه یک مقدار را دوبار بدهیم.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-03-associated-functions/src/main.rs:here}}
```

در اینجا `Self`، هم در type مقدار برگشتی و هم در بدنهٔ function، نام دیگر type نوشته‌شده بعد از keyword به نام `impl` است؛ یعنی `Rectangle`.

برای فراخوانی این associated function، نام struct و علامت `::` را به کار می‌بریم. یک نمونه `let sq = Rectangle::square(3);` است. این function در namespace مربوط به struct قرار دارد. از `::` هم برای associated function و هم برای namespaceهایی که module می‌سازد استفاده می‌کنیم. دربارهٔ moduleها در [فصل ۷][modules]<!-- ignore --> صحبت می‌کنیم.

### چند block از نوع impl { #multiple-impl-blocks }

برای هر struct می‌توانیم چند block از نوع `impl` داشته باشیم. مثلاً Listing 5-16 با Listing 5-15 هم‌ارز است، هرچند در Listing 5-16 هر method در block جداگانهٔ خودش قرار دارد.

<Listing number="5-16" caption="بازنویسی Listing 5-15 با چند block از نوع `impl`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-16/src/main.rs:here}}
```

</Listing>

در این مثال نیازی به جدا کردن methodها در چند block از نوع `impl` نداریم، اما این syntax معتبر است. در فصل ۱۰، وقتی سراغ generic type و trait برویم، موردی می‌بینید که این کار به درد می‌خورد.

### فراخوانی method، شکل کوتاه فراخوانی function { #method-calls-are-syntactic-sugar-for-function-calls }

با چیزهایی که تا اینجا یاد گرفتیم، می‌شود دید که فراخوانی method یک _syntactic sugar_ است؛ یعنی شکل ساده‌تری از یک فراخوانی function. فرض کنید struct مستطیل ما دو method به نام‌های `area` و `set_width` دارد.

```rust,ignore
# struct Rectangle {
#     width: u32,
#     height: u32,
# }
# 
impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn set_width(&mut self, width: u32) {
        self.width = width;
    }
}
```

حالا فرض کنید مستطیلی به نام `r` داریم. فراخوانی‌های `r.area()` و `r.set_width(2)` با شکل زیر معادل‌اند.

```rust
# struct Rectangle {
#     width: u32,
#     height: u32,
# }
# 
# impl Rectangle {
#     fn area(&self) -> u32 {
#        self.width * self.height
#      }
# 
#     fn set_width(&mut self, width: u32) {
#         self.width = width;
#     }
# }
# 
# fn main() {
let mut r = Rectangle { 
    width: 1,
    height: 2
};
let area1 = r.area();
let area2 = Rectangle::area(&r);
assert_eq!(area1, area2);

r.set_width(2);
Rectangle::set_width(&mut r, 2);
# }
```

فراخوانی method به‌شکل `r.area()` به `Rectangle::area(&r)` تبدیل می‌شود. نام function همان associated function به نام `Rectangle::area` است. argument آن برای parameter به نام `&self` فرستاده می‌شود. Rust خودکار operator به نام `&` را وارد می‌کند.

> **نکته** اگر C یا C++ کار کرده باشید، احتمالاً دو شکل `r.area()` و `r->area()` را برای فراخوانی method می‌شناسید. Rust معادل operator پیکان، `->`، را ندارد. هنگام استفاده از operator نقطه، Rust خودکار روی method receiver عملیات reference یا dereference لازم را انجام می‌دهد.

با همین قاعده، `r.set_width(2)` به `Rectangle::set_width(&mut r, 2)` تبدیل می‌شود. این method انتظار `&mut self` دارد، پس اولین argument یک mutable borrow به‌شکل `&mut r` است. دومین argument همان عدد ۲ می‌ماند.

در بخش [«دسترسی به دادهٔ یک pointer با dereference»](ch04-02-references-and-borrowing.html#dereferencing-a-pointer-accesses-its-data) از فصل ۴ دیدیم که Rust به تعداد لازم reference و dereference اضافه می‌کند تا typeها برای parameter به نام `self` با هم جور شوند. در این مثال، `area` را به دو شکل هم‌ارز روی یک mutable reference به مستطیلی که داخل box قرار دارد صدا می‌زنیم.

```rust
# struct Rectangle {
#     width: u32,
#     height: u32,
# }
# 
# impl Rectangle {
#     fn area(&self) -> u32 {
#        self.width * self.height
#      }
# 
#     fn set_width(&mut self, width: u32) {
#         self.width = width;
#     }
# }
# fn main() {
let r = &mut Box::new(Rectangle { 
    width: 1,
    height: 2
});
let area1 = r.area();
let area2 = Rectangle::area(&**r);
assert_eq!(area1, area2);
# }
```

Rust دو dereference وارد می‌کند، یک بار برای mutable reference و یک بار برای box. بعد یک immutable borrow اضافه می‌کند، چون `area` انتظار `&Rectangle` دارد. پس اینجا هم mutable reference به shared reference تبدیل می‌شود، مثل موردی که در [بخش ۴.۲](ch04-02-references-and-borrowing.html#mutable-references-provide-unique-and-non-owning-access-to-data) دیدیم. در جهت برعکس، اجازه نداریم `set_width` را روی `&Rectangle` یا `&Box<Rectangle>` صدا بزنیم.

{{#quiz ../quizzes/ch05-03-method-syntax-sec1.toml}}

### methodها و ownership { #methods-and-ownership }

همان‌طور که در بخش [«reference و borrowing»](ch04-02-references-and-borrowing.html) از فصل ۴ دیدیم، برای صدا زدن method روی یک struct باید permissionهای لازم را داشته باشیم. در مثال‌های این بخش از سه method استفاده می‌کنیم که به‌ترتیب `&self`، `&mut self` و `self` می‌گیرند.

```rust,ignore
impl Rectangle {    
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn set_width(&mut self, width: u32) {
        self.width = width;
    }

    fn max(self, other: Rectangle) -> Rectangle {
        Rectangle { 
            width: self.width.max(other.width),
            height: self.height.max(other.height),
        }
    }
}
```

#### خواندن و تغییر دادن با &self و &mut self { #reads-and-writes-with-self-and-mut-self }

اگر با `let rect = Rectangle { ... }` مستطیلی بسازیم که ownership آن با خودمان باشد، `rect` دو permission به نام‌های @Perm{read} و @Perm{own} دارد. با این permissionها می‌توانیم methodهای `area` و `max` را صدا بزنیم.

```aquascope,permissions,boundaries,stepper
#struct Rectangle {
#    width: u32,
#    height: u32,
#}
#impl Rectangle {    
#  fn area(&self) -> u32 {
#    self.width * self.height
#  }
#
#  fn set_width(&mut self, width: u32) {
#    self.width = width;
#  }
#
#  fn max(self, other: Self) -> Self {
#    let w = self.width.max(other.width);
#    let h = self.height.max(other.height);
#    Rectangle { 
#      width: w,
#      height: h
#    }
#  }
#}
#fn main() {
let rect = Rectangle {
    width: 0,
    height: 0
};`(focus,rxpaths:^rect$)`
println!("{}", rect.area());`{}`

let other_rect = Rectangle { width: 1, height: 1 };
let max_rect = rect.max(other_rect);`{}`
#}
```

اما اگر بخواهیم `set_width` را صدا بزنیم، permission به نام @Perm{write} را نداریم.

```aquascope,permissions,boundaries,shouldFail
#struct Rectangle {
#    width: u32,
#    height: u32,
#}
#impl Rectangle {    
#  fn area(&self) -> u32 {
#    self.width * self.height
#  }
#
#  fn set_width(&mut self, width: u32) {
#    self.width = width;
#  }
#
#  fn max(self, other: Self) -> Self {
#    let w = self.width.max(other.width);
#    let h = self.height.max(other.height);
#    Rectangle { 
#      width: w,
#      height: h
#    }
#  }
#}
#fn main() {
let rect = Rectangle {
    width: 0,
    height: 0
};
rect.set_width(0);`{}`
#}
```

Rust این برنامه را رد می‌کند و خطای مربوط به آن را نشان می‌دهد.

```text
error[E0596]: cannot borrow `rect` as mutable, as it is not declared as mutable
  --> test.rs:28:1
   |
24 | let rect = Rectangle {
   |     ---- help: consider changing this to be mutable: `mut rect`
...
28 | rect.set_width(0);
   | ^^^^^^^^^^^^^^^^^ cannot borrow as mutable
```

اگر روی یک immutable reference به `Rectangle` بخواهیم `set_width` را صدا بزنیم، باز هم خطای مشابهی می‌بینیم؛ حتی اگر بتوان خود مستطیل را تغییر داد.

```aquascope,permissions,boundaries,stepper,shouldFail
#struct Rectangle {
#    width: u32,
#    height: u32,
#}
#impl Rectangle {    
#  fn area(&self) -> u32 {
#    self.width * self.height
#  }
#
#  fn set_width(&mut self, width: u32) {
#    self.width = width;
#  }
#
#  fn max(self, other: Self) -> Self {
#    let w = self.width.max(other.width);
#    let h = self.height.max(other.height);
#    Rectangle { 
#      width: w,
#      height: h
#    }
#  }
#}
#fn main() {
// Added the mut keyword to the let-binding
let mut rect = Rectangle {
    width: 0,
    height: 0
};`(focus,rxpaths:^rect$)`
rect.set_width(1);`{}`     // this is now ok

let rect_ref = &rect;`(focus,rxpaths:^\*rect_ref$)`
rect_ref.set_width(2);`{}` // but this is still not ok
#}
```

#### انتقال ownership با self { #moves-with-self }

فراخوانی methodی که `self` می‌گیرد، struct ورودی را move می‌کند، مگر اینکه struct از `Copy` پشتیبانی کند. برای مثال، بعد از فرستادن یک `Rectangle` به method به نام `max` دیگر نمی‌توانیم از آن استفاده کنیم.

```aquascope,permissions,boundaries,stepper,shouldFail
#struct Rectangle {
#    width: u32,
#    height: u32,
#}
#impl Rectangle {    
#  fn area(&self) -> u32 {
#    self.width * self.height
#  }
#
#  fn set_width(&mut self, width: u32) {
#    self.width = width;
#  }
#
#  fn max(self, other: Self) -> Self {
#    let w = self.width.max(other.width);
#    let h = self.height.max(other.height);
#    Rectangle { 
#      width: w,
#      height: h
#    }
#  }
#}
#fn main() {
let rect = Rectangle {
    width: 0,
    height: 0
};`(focus,rxpaths:^rect$)`
let other_rect = Rectangle { 
    width: 1, 
    height: 1 
};
let max_rect = rect.max(other_rect);`(focus,rxpaths:^rect$)`
println!("{}", rect.area());`{}`
#}
```

بعد از فراخوانی `rect.max(..)`، مقدار `rect` منتقل می‌شود و همهٔ permissionهایش را از دست می‌دهیم. اگر برنامه را compile کنیم، با خطای زیر روبه‌رو می‌شویم.

```text
error[E0382]: borrow of moved value: `rect`
  --> test.rs:33:16
   |
24 | let rect = Rectangle {
   |     ---- move occurs because `rect` has type `Rectangle`, which does not implement the `Copy` trait
...
32 | let max_rect = rect.max(other_rect);
   |                     --------------- `rect` moved due to this method call
33 | println!("{}", rect.area());
   |                ^^^^^^^^^^^ value borrowed here after move
```

اگر methodی با parameter به نام `self` را روی یک reference صدا بزنیم هم وضعیت مشابهی داریم. مثلاً فرض کنید بخواهیم method به نام `set_to_max` بنویسیم که نتیجهٔ `self.max(..)` را در `self` بگذارد.

```aquascope,permissions,boundaries,stepper,shouldFail
#struct Rectangle {
#    width: u32,
#    height: u32,
#}
impl Rectangle {    
#  fn area(&self) -> u32 {
#    self.width * self.height
#  }
#
#  fn set_width(&mut self, width: u32) {
#    self.width = width;
#  }
#
#  fn max(self, other: Self) -> Self {
#    let w = self.width.max(other.width);
#    let h = self.height.max(other.height);
#    Rectangle { 
#      width: w,
#      height: h
#    }
#  }
    fn set_to_max(&mut self, other: Rectangle) {`(focus,rxpaths:^\*self$)`
        *self = self.max(other);`{}`
    }
}
```

در عملیات `self.max(..)`، مقدار `self` permission لازم به نام @Perm{own} را ندارد. برای همین Rust برنامه را با خطای زیر رد می‌کند.

```text
error[E0507]: cannot move out of `*self` which is behind a mutable reference
  --> test.rs:23:17
   |
23 |         *self = self.max(other);
   |                 ^^^^^----------
   |                 |    |
   |                 |    `*self` moved due to this method call
   |                 move occurs because `*self` has type `Rectangle`, which does not implement the `Copy` trait
   |
```

این همان نوع خطایی است که در بخش [«گرفتن مقدار از collection با copy یا move»](ch04-03-fixing-ownership-errors.html#fixing-an-unsafe-program-copying-vs-moving-out-of-a-collection) از فصل ۴ دیدیم.

#### moveهای امن و ناامن { #good-moves-and-bad-moves }

شاید بپرسید چرا move کردن مقدار از `*self` مهم است. برای همین `Rectangle`، در واقع move از `*self` امن است، هرچند Rust اجازهٔ آن را نمی‌دهد. وقتی فراخوانی `set_to_max` ردشده را در یک برنامه شبیه‌سازی کنیم، می‌بینیم اتفاق ناامنی نمی‌افتد.

```aquascope,interpreter,shouldFail,horizontal
#struct Rectangle {
#    width: u32,
#    height: u32,
#}
impl Rectangle {    
#  fn max(self, other: Self) -> Self {
#    let w = self.width.max(other.width);
#    let h = self.height.max(other.height);
#    Rectangle { 
#      width: w,
#      height: h
#    }
#  }
    fn set_to_max(&mut self, other: Rectangle) {
        let max = self.max(other);`[]`
        *self = max;
    }
}

fn main() {
    let mut rect = Rectangle { width: 0, height: 1 };
    let other_rect = Rectangle { width: 1, height: 0 };`[]`
    rect.set_to_max(other_rect);`[]`
}
```

دلیل امن بودن این است که `Rectangle` ownership هیچ داده‌ای روی heap را ندارد. کافی است `#[derive(Copy, Clone)]` را به تعریف `Rectangle` اضافه کنیم تا Rust بتواند `set_to_max` را compile کند.

```aquascope,permissions,boundaries,stepper
\#[derive(Copy, Clone)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {    
#  fn max(self, other: Self) -> Self {
#    let w = self.width.max(other.width);
#    let h = self.height.max(other.height);
#    Rectangle { 
#      width: w,
#      height: h
#    }
#  }
    fn set_to_max(&mut self, other: Rectangle) {`(focus,rxpaths:^\*self$)`
        *self = self.max(other);`{}`
    }
}
```

برخلاف قبل، `self.max(other)` دیگر روی `*self` یا `other` به permission به نام @Perm{own} نیاز ندارد. شکل بازشدهٔ `self.max(other)` همان `Rectangle::max(*self, other)` است. اگر `Rectangle` قابلیت copy داشته باشد، انجام dereference با `*self` به ownership آن مقدار نیاز ندارد.

چرا Rust خودش `Copy` را برای `Rectangle` derive نمی‌کند؟ این تصمیم برای پایداری API است. فرض کنید نویسندهٔ `Rectangle` یک field به‌شکل `name: String` اضافه کند. آن وقت compiler همهٔ کدهایی را که روی `Copy` بودن `Rectangle` حساب کرده‌اند رد می‌کند. برای جلوگیری از چنین مشکلی، نویسندهٔ API باید صریحاً `#[derive(Copy)]` را اضافه کند تا معلوم باشد انتظار دارد struct همیشه `Copy` بماند.

برای فهم بهتر، یک حالت را شبیه‌سازی می‌کنیم. فرض کنید `name: String` را به `Rectangle` اضافه کردیم. اگر Rust اجازه می‌داد `set_to_max` همچنان compile شود، چه اتفاقی می‌افتاد؟

```aquascope,interpreter,shouldFail,horizontal
struct Rectangle {
    width: u32,
    height: u32,
    name: String,
}

impl Rectangle {    
#  fn max(self, other: Self) -> Self {
#    let w = self.width.max(other.width);
#    let h = self.height.max(other.height);
#    Rectangle { 
#      width: w,
#      height: h,
#      name: String::from("max")
#    }
#  }
    fn set_to_max(&mut self, other: Rectangle) {
        `[]`let max = self.max(other);`[]`
        drop(*self);`[]` // This is usually implicit,
                         // but added here for clarity.
        *self = max;
    }
}

fn main() {
    let mut r1 = Rectangle { 
        width: 9, 
        height: 9, 
        name: String::from("r1") 
    };
    let r2 = Rectangle {
        width: 16,
        height: 16,
        name: String::from("r2")
    };
    r1.set_to_max(r2);
}
```

در این برنامه، `set_to_max` را با دو مستطیل `r1` و `r2` صدا می‌زنیم. `self` یک mutable reference به `r1` است و `other` مقدار `r2` را با move گرفته است. بعد از فراخوانی `self.max(other)`، method به نام `max` ownership هر دو مستطیل را می‌گیرد. وقتی `max` برمی‌گردد، Rust هر دو string به نام‌های "r1" و "r2" را روی heap آزاد می‌کند. مشکل اینجاست که در L2 هنوز باید بتوانیم `*self` را بخوانیم و تغییر بدهیم، اما حافظهٔ `(*self).name`، یعنی همان `r1.name`، آزاد شده است.

بنابراین در `*self = max` به undefined behavior می‌رسیم. وقتی `*self` را بازنویسی کنیم، Rust دادهٔ قبلی آن را خودکار drop می‌کند. برای اینکه این رفتار روشن باشد، `drop(*self)` را اضافه کرده‌ایم. بعد از آن، Rust برای بار دوم تلاش می‌کند حافظهٔ `(*self).name` را آزاد کند. به آزاد کردن دوبارهٔ یک حافظه double-free می‌گوییم و این کار undefined behavior است.

اگر خطایی شبیه "cannot move out of `*self`" دیدید، معمولاً دارید methodی با parameter به نام `self` را روی یک reference مثل `&self` یا `&mut self` صدا می‌زنید. Rust با رد آن جلوی double-free را می‌گیرد.

## جمع‌بندی { #summary }

با struct می‌توانید typeهایی بسازید که در مسئلهٔ خودتان معنا دارند. داده‌های مرتبط کنار هم می‌مانند و با نام دادن به هر بخش، کد خواناتر می‌شود. داخل blockهای `impl` می‌توانید functionهایی تعریف کنید که به type شما تعلق دارند. method یک نوع از این functionهاست که رفتار instanceهای struct را مشخص می‌کند.

راه دیگری هم برای ساخت type دلخواه داریم. در فصل بعد با enum آشنا می‌شویم.

{{#quiz ../quizzes/ch05-03-method-syntax-sec2.toml}}

[enums]: ch06-00-enums.html
[trait-objects]: ch18-02-trait-objects.md
[public]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
