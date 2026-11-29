# Collectionهای رایج { #common-collections }

در standard library زبان Rust چند data structure کاربردی به نام _collection_ داریم. بیشتر data typeها یک مقدار مشخص را نمایش می‌دهند، ولی collection می‌تواند چند مقدار را نگه دارد. برخلاف typeهای داخلی array و tuple، داده‌ای که این collectionها به آن اشاره می‌کنند روی heap ذخیره می‌شود. پس لازم نیست اندازهٔ داده در compile time مشخص باشد. مقدار داده می‌تواند هنگام اجرای برنامه کم یا زیاد شود. هر collection قابلیت‌ها و هزینهٔ خودش را دارد. با تمرین می‌توانید تشخیص بدهید کدام گزینه برای کارتان مناسب است. در این فصل سه collection پرکاربرد در Rust را بررسی می‌کنیم:

- در _vector_ می‌توانید تعداد متغیری از مقدارها را کنار هم نگه دارید.
- _String_ یک collection از characterهاست. قبلاً نام type به شکل `String` را دیده‌ایم، اما در این فصل دقیق‌تر سراغش می‌رویم.
- با _hash map_ می‌توانید مقداری را به یک key مشخص وصل کنید. hash map یکی از روش‌های پیاده‌سازی data structure عمومی‌تری به نام _map_ است.

برای آشنایی با collectionهای دیگرِ standard library، [مستندات][collections] را ببینید.

می‌بینیم چطور vector، string و hash map بسازیم، چطور آن‌ها را به‌روز کنیم و هر کدام برای چه کاری مناسب‌اند.

[collections]: https://doc.rust-lang.org/std/collections/index.html
