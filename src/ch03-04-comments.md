## commentها { #comments }

همهٔ برنامه‌نویس‌ها سعی می‌کنند کدشان خوانا باشد، اما گاهی لازم است توضیحی کنار کد بنویسند. برای این کار در source code از _comment_ استفاده می‌کنند. compiler متن comment را نادیده می‌گیرد، ولی این متن می‌تواند به کسی که کد را می‌خواند کمک کند.

این یک comment ساده است.

```rust
// hello, world
```

شیوهٔ رایج نوشتن comment در Rust این است که با دو slash شروع شود و تا آخر خط ادامه داشته باشد. برای commentی که چند خط است، می‌توانید ابتدای هر خط `//` بگذارید.

```rust
// So we're doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what's going on.
```

یا می‌توانید از syntax مربوط به multiline comment با `/*` و `*/` استفاده کنید.

```rust
/* So we’re doing something complicated here, long enough that we need
   multiple lines of comments to do it! Whew! Hopefully, this comment will
   explain what’s going on. */
```

می‌شود comment را در انتهای خطی که کد دارد هم نوشت.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-24-comments-end-of-line/src/main.rs}}
```

بیشتر وقت‌ها comment را در خطی جداگانه، بالای کدی که توضیح می‌دهد، می‌بینید.

<span class="filename">نام فایل: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-25-comments-above-line/src/main.rs}}
```

Rust یک نوع دیگر هم به نام documentation comment دارد. در بخش [«انتشار crate در Crates.io»][publishing]<!-- ignore --> از فصل ۱۴ با آن آشنا می‌شویم.

[publishing]: ch14-02-publishing-to-crates-io.html
