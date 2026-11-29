## مرور ownership { #ownership-recap }

در این فصل چند مفهوم تازه دیدیم، از جمله ownership، borrowing و slice. اگر قبلاً با systems programming آشنا نبودید، با تخصیص حافظه، تفاوت stack و heap، pointer و undefined behavior هم آشنا شدید. قبل از اینکه سراغ بقیهٔ Rust برویم، مفاهیم اصلی این فصل را مرور می‌کنیم.

### تفاوت ownership و garbage collection { #ownership-versus-garbage-collection }

برای اینکه جایگاه ownership روشن‌تر شود، اول ببینیم **garbage collection** چیست. زبان‌هایی مثل Python، JavaScript، Java و Go برای مدیریت حافظه از garbage collector استفاده می‌کنند. نوع tracing از garbage collector همراه برنامه در runtime کار می‌کند. حافظه را می‌گردد تا معلوم شود کدام داده دیگر از هیچ variable محلی در یک function قابل‌دسترسی نیست. بعد حافظهٔ آن داده را آزاد می‌کند تا بتوان دوباره از آن استفاده کرد.

مزیت اصلی garbage collector این است که جلوی نوعی از undefined behavior، مثل استفاده از حافظهٔ آزادشده در C یا C++، را می‌گیرد. با این روش نیازی به type system پیچیده‌ای مثل Rust برای بررسی همین خطاها نیست. یکی از هزینه‌های garbage collection، سربار اجرای آن است. در reference counting، مثل Python و Swift، سربار کم اما مکرر است. در روش tracing، سربار بزرگ‌تر است و کمتر تکرار می‌شود.

مشکل دیگری هم هست: **زمان و اثر garbage collection همیشه قابل‌پیش‌بینی نیست.** برای دیدن این نکته، فرض کنید type به نام `Document` را پیاده‌سازی می‌کنیم که یک فهرست قابل‌تغییر از کلمه‌ها را نشان می‌دهد. در زبانی با garbage collection مثل Python، می‌توانیم `Document` را این‌طور بسازیم.

```python
class Document:     
    def __init__(self, words: List[str]):
        """Create a new document"""
        self.words = words

    def add_word(self, word: str):
        """Add a word to the document"""
        self.words.append(word)
        
    def get_words(self) -> List[str]:  
        """Get a list of all the words in the document"""
        return self.words
```

در نمونهٔ زیر با class به نام `Document`، سند `d` را می‌سازیم، از آن سند تازهٔ `d2` را می‌سازیم و بعد `d2` را تغییر می‌دهیم.

```python
words = ["Hello"]
d = Document(words)

d2 = Document(d.get_words())
d2.add_word("world")
```

دو سؤال مهم دربارهٔ این نمونه داریم.

1. **حافظهٔ array مربوط به کلمه‌ها چه زمانی آزاد می‌شود؟**
   برنامه سه pointer به یک array ساخته است. `words`، `d` و `d2` همگی pointer به همان array روی heap را دارند. پس Python در این مثال فقط وقتی حافظهٔ array را آزاد می‌کند که هر سه variable از scope بیرون رفته باشند. در عمل، معمولاً نمی‌شود فقط با خواندن source code گفت garbage collector دقیقاً کجا داده را آزاد می‌کند.

2. **محتوای سند `d` چیست؟**
   `d2` و `d` به همان array کلمه‌ها اشاره دارند. پس `d2.add_word("world")`، سند `d` را هم تغییر می‌دهد و کلمه‌های `d` می‌شوند `["Hello", "world"]`. دلیلش این است که `d.get_words()` یک mutable reference به array داخل `d` برمی‌گرداند. وقتی ساختارهای داده می‌توانند از داخل خود به‌طور ضمنی mutable reference بدهند، پیدا کردن bugهایی با رفتار غیرمنتظره آسان نیست.[^ownership-originally] احتمالاً قصد ما این نبوده که تغییر `d2` باعث تغییر `d` هم شود.

این مسئله فقط در Python نیست. در C#، Java، JavaScript و زبان‌های دیگر هم می‌توان رفتاری مشابه دید. بیشتر زبان‌ها نوعی pointer دارند. تفاوت این است که چطور این مفهوم را در اختیار برنامه‌نویس می‌گذارند. با garbage collection همیشه پیدا نیست کدام variable به چه داده‌ای اشاره می‌کند. مثلاً از ظاهر `d.get_words()` معلوم نبود که یک pointer به دادهٔ داخل `d` می‌دهد.

در مدل ownership زبان Rust، این pointerها در خود کد مشخص‌ترند. برای دیدن این تفاوت، type به نام `Document` را با یک ساختار دادهٔ Rust پیاده می‌کنیم. معمولاً از `struct` استفاده می‌کنیم. چون هنوز آن را ندیده‌ایم، فعلاً یک type alias به کار می‌بریم.

```rust
type Document = Vec<String>;

fn new_document(words: Vec<String>) -> Document {
    words
}

fn add_word(this: &mut Document, word: String) {
    this.push(word);
}

fn get_words(this: &Document) -> &[String] {
    this.as_slice()
}
```

این API در Rust چند تفاوت مهم با نسخهٔ Python دارد.

* function به نام `new_document`، ownership مربوط به vector ورودی `words` را می‌گیرد. پس `Document` خودش _owner_ آن vector است. وقتی `Document` از scope بیرون برود، حافظهٔ vector هم آزاد می‌شود و زمان این اتفاق از کد پیداست.

* برای تغییر سند، `add_word` به یک mutable reference از type به نام `&mut Document` نیاز دارد. این function، ownership مربوط به ورودی `word` را هم می‌گیرد. در نتیجه کسی از بیرون نمی‌تواند جداگانه کلمه‌های سند را تغییر دهد.

* function به نام `get_words` به‌صراحت یک immutable reference به stringهای داخل سند برمی‌گرداند. برای ساختن یک سند مستقل از همین vector، باید از محتوای آن deep copy بگیریم.

```rust,ignore
fn main() {
    let words = vec!["hello".to_string()];
    let d = new_document(words);

    // .to_vec() converts &[String] to Vec<String> by cloning each string
    let words_copy = get_words(&d).to_vec();
    let mut d2 = new_document(words_copy);
    add_word(&mut d2, "world".to_string());

    // The modification to `d2` does not affect `d`
    assert!(!get_words(&d).contains(&"world".into()));
}
```

اگر Rust اولین زبان شما نیست، قبلاً هم با حافظه و pointer کار کرده‌اید. در Rust این رابطه‌ها از کد روشن‌ترند. برنامه برای garbage collection سربار runtime ندارد و احتمال تغییر غیرمنتظره بر اثر دسترسی به دادهٔ داخلی کمتر می‌شود.

### مفاهیم اصلی ownership { #the-concepts-of-ownership }

در ادامه مفاهیم ownership را کوتاه مرور می‌کنیم. اگر یکی از نکته‌ها را یادتان رفته یا می‌خواهید دوباره مثالش را ببینید، لینک بخش مربوط را پیدا می‌کنید.

#### ownership در runtime { #ownership-at-runtime }

اول ببینیم Rust در runtime چطور از حافظه استفاده می‌کند.
⏎ * Rust variableهای محلی را در stack frame می‌گذارد. با فراخوانی یک function، frame ایجاد می‌شود و در پایان فراخوانی آزاد می‌شود.
* variable محلی می‌تواند داده‌ای مثل عدد، Boolean یا tuple نگه دارد، یا یک pointer داشته باشد.
* Box، pointerی است که ownership یک داده روی heap را دارد. reference، نوع دیگری از pointer است که ownership داده را نمی‌گیرد.

این نمودار نشان می‌دهد در runtime هر کدام به چه شکل دیده می‌شوند.

```aquascope,interpreter,horizontal
fn main() {
  let mut a_num = 0;
  inner(&mut a_num);`[]`
}

fn inner(x: &mut i32) {
  let another_num = 1;
  let a_stack_ref = &another_num;

  let a_box = Box::new(2);  
  let a_box_stack_ref = &a_box;
  let a_box_heap_ref = &*a_box;`[]`

  *x += 5;
}
```

نمودار را بررسی کنید و ببینید می‌توانید به این سؤال‌ها جواب دهید.
⏎ * چرا `a_box_stack_ref` به stack اشاره می‌کند، ولی `a_box_heap_ref` به heap؟
* چرا مقدار `2` در L2 دیگر روی heap نیست؟
* چرا `a_num` در L2 مقدار `5` را دارد؟

برای مرور Box به [بخش ۴.۱][ch04-01] و برای مرور reference به [بخش ۴.۲][ch04-02] برگردید. در [بخش ۴.۳][ch04-03] هم نمونه‌های بیشتری با Box و reference هست.

slice نوع خاصی از reference است که به چند عضو پشت‌سرهم در حافظه اشاره می‌کند. در نمودار زیر می‌بینید یک slice چطور به قسمتی از یک string اشاره می‌کند.

```aquascope,interpreter
fn main() {
  let s = String::from("abcdefg");
  let s_slice = &s[2..5];`[]`
}
```

برای مرور slice به [بخش ۴.۴][ch04-04] برگردید.

#### ownership در compile time { #ownership-at-compile-time }

Rust روی هر variable permissionهای @Perm{read} برای خواندن، @Perm{write} برای نوشتن و @Perm{own} برای ownership را دنبال می‌کند. هر عمل باید permission لازم را داشته باشد. مثلاً اگر variable با `let mut` تعریف نشده باشد، @Perm{write} ندارد و مقدارش را نمی‌شود تغییر داد.

```aquascope,permissions,stepper,boundaries,shouldFail
fn main() {
  let n = 0;
  n += 1;
}
```

با **move** یا **borrowing**، permissionهای یک variable عوض می‌شوند. برای move یک variable از type بدون `Copy`، مثل `Box<T>` یا `String`، به permissionهای @Perm{read}@Perm{own} نیاز داریم. بعد از move، همهٔ permissionهای آن variable برداشته می‌شوند. بنابراین دیگر نمی‌شود از variable قبلی استفاده کرد.

```aquascope,permissions,stepper,boundaries,shouldFail
fn main() {
  let s = String::from("Hello world");
  consume_a_string(s);
  println!("{s}"); // can't read `s` after moving it
}

fn consume_a_string(_s: String) {
  // om nom nom
}
```

برای مرور move به [بخش ۴.۱][ch04-01] برگردید.

borrowing یعنی ساختن یک reference. این کار بعضی permissionهای variable را موقتاً می‌گیرد. immutable borrow یک immutable reference می‌سازد. تا وقتی این reference در استفاده است، نمی‌توان دادهٔ آن را تغییر داد یا روی آن move انجام داد. مثلاً چاپ کردن یک immutable reference مجاز است.

```aquascope,permissions,stepper,boundaries
#fn main() {
let mut s = String::from("Hello");
let s_ref = &s;
println!("{s_ref}");
println!("{s}");
#}
```

تغییر داده از راه immutable reference مجاز نیست.

```aquascope,permissions,stepper,boundaries,shouldFail
#fn main() {
let mut s = String::from("Hello");
let s_ref = &s;`(focus,paths:*s_ref)`
s_ref.push_str(" world");
println!("{s}");
#}
```

تغییر مستقیم داده‌ای که برای immutable borrow در استفاده است هم مجاز نیست.

```aquascope,permissions,stepper,boundaries,shouldFail
#fn main() {
let mut s = String::from("Hello");`(focus)`
let s_ref = &s;`(focus,rxpaths:s$)`
s.push_str(" world");
println!("{s_ref}");
#}
```

از راه reference هم نمی‌شود روی داده move انجام داد.

```aquascope,permissions,stepper,boundaries,shouldFail
#fn main() {
let mut s = String::from("Hello");
let s_ref = &s;`(focus,paths:*s_ref)`
let s2 = *s_ref;
println!("{s}");
#}
```

mutable borrow یک mutable reference می‌سازد. تا وقتی از آن استفاده می‌شود، خواندن، نوشتن یا move مستقیم روی دادهٔ borrowed مجاز نیست. در عوض تغییر داده از راه همان mutable reference مجاز است.

```aquascope,permissions,stepper,boundaries
#fn main() {
let mut s = String::from("Hello");
let s_ref = &mut s;
s_ref.push_str(" world");
println!("{s}");
#}
```

دسترسی مستقیم به داده در زمان استفاده از mutable reference مجاز نیست.

```aquascope,permissions,stepper,boundaries,shouldFail
#fn main() {
let mut s = String::from("Hello");
let s_ref = &mut s;`(focus,rxpaths:s$)`
println!("{s}");
s_ref.push_str(" world");
#}
```

برای مرور permission و reference به [بخش ۴.۲][ch04-02] برگردید.

#### رابطهٔ ownership در compile time و runtime { #connecting-ownership-between-compile-time-and-runtime }

permissionهای Rust برای جلوگیری از undefined behavior طراحی شده‌اند. یک نمونه **use-after-free** است، یعنی خواندن از حافظه یا نوشتن در آن بعد از آزاد شدنش. immutable borrow، permission مربوط به @Perm{write} را موقتاً برمی‌دارد تا چنین خطایی رخ ندهد. نمونهٔ زیر این وضعیت را نشان می‌دهد.

```aquascope,interpreter,shouldFail,horizontal
#fn main() {
let mut v = vec![1, 2, 3];
let n = &v[0];`[]`
v.push(4);`[]`
println!("{n}");`[]`
#}
```

نمونهٔ دیگری از undefined behavior، **double-free** یا آزاد شدن دوبارهٔ همان حافظه است. وقتی از راه reference به دادهٔ بدون `Copy` دسترسی می‌گیریم، place حاصل از dereference اجازهٔ @Perm{own} ندارد. این محدودیت جلوی double-free را می‌گیرد.

```aquascope,interpreter,shouldFail,horizontal
#fn main() {
let v = vec![1, 2, 3];
let v_ref: &Vec<i32> = &v;
let v2 = *v_ref;`[]`
drop(v2);`[]`
drop(v);`[]`
#}
```

برای مرور undefined behavior، دوباره [بخش ۴.۱][ch04-01] و [بخش ۴.۳][ch04-03] را بخوانید.

### ادامهٔ بحث ownership { #the-rest-of-ownership }

در فصل‌های بعد با struct، enum و trait آشنا می‌شویم و می‌بینیم هر کدام چه رابطه‌ای با ownership دارند. حافظه، pointer، undefined behavior و permissionهایی که در این فصل دیدید، پایهٔ فهم آن بخش‌های Rust هستند.

برای اینکه ببینید چقدر مطلب را یاد گرفته‌اید، quizهای این فصل را امتحان کنید.

{{#quiz ../quizzes/ch04-05-ownership-recap.toml}}

[^ownership-originally]: انگیزهٔ اولیهٔ ownership type، memory safety نبود. هدف این بود که در زبان‌های شبیه Java، mutable reference به داده‌های داخلی ساختارها به بیرون راه پیدا نکند. دربارهٔ تاریخچهٔ این ایده می‌توانید مقالهٔ [«Ownership Types for Flexible Alias Protection»](https://dl.acm.org/doi/abs/10.1145/286936.286947) نوشتهٔ Clarke و همکاران (۱۹۹۸) را بخوانید.

[ch04-01]: ch04-01-what-is-ownership.html
[ch04-02]: ch04-02-references-and-borrowing.html
[ch04-03]: ch04-03-fixing-ownership-errors.html
[ch04-04]: ch04-04-slices.html
