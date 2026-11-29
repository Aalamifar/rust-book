# امکانات functional: iterator و closure { #functional-language-features-iterators-and-closures }

Rust در طراحی خود از زبان‌ها و روش‌های زیادی الهام گرفته است. یکی از مهم‌ترین آن‌ها _functional programming_ است. در این روش اغلب با function مثل یک مقدار رفتار می‌کنیم. مثلاً آن را به‌عنوان argument می‌فرستیم، از یک function دیگر برمی‌گردانیم یا در یک variable می‌گذاریم تا بعداً اجرا شود.

اینجا قرار نیست دربارهٔ تعریف functional programming بحث کنیم. سراغ امکاناتی در Rust می‌رویم که نمونهٔ مشابهشان را در زبان‌های معروف به functional می‌بینیم.

در این فصل با این موضوع‌ها آشنا می‌شوید:

- _closure_، ساختاری شبیه function که می‌توان آن را در یک variable نگه داشت
- _iterator_، راهی برای پردازش عنصرهای یک دنباله
- بهبود پروژهٔ I/O فصل ۱۲ با closure و iterator
- عملکرد closure و iterator، که احتمالاً سریع‌تر از چیزی است که انتظار دارید

پیش از این هم با امکاناتی مثل pattern matching و enum آشنا شدیم که از سبک functional تأثیر گرفته‌اند. کار با closure و iterator بخش مهمی از نوشتن کد سریع به شیوهٔ رایج Rust است. برای همین این فصل را به آن‌ها اختصاص داده‌ایم.
