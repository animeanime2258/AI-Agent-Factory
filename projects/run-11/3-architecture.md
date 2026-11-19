**فهرست فایل‌ها**  
- `index.html` (شامل تمام HTML / CSS / JS)

**بخش‌های صفحه (در داخل `<body>`):**  
1. `<header>` – عنوان کوتاه «شمارنده ساده».  
2. `<main class="container">` –  
   • `<div id="display">0</div>` – نمایش عدد فعلی.  
   • `<div class="buttons">` شامل سه دکمه:  
     – `<button id="inc">+</button>`  
     – `<button id="dec">‑</button>`  
     – `<button id="reset">⟲</button>`  
3. `<footer>` – متن کوچک «قابلیت ذخیره‌سازی در مرورگر».  

**نام کلید localStorage**  
- `counter`

**فهرست توابع JavaScript (همه در `<script>` داخل `index.html`)**  

| تابع | توضیح یک‌خطی |
|------|--------------|
| `init()` | مقدار ذخیره‌شده را از `localStorage` می‌خواند، در متغیر `count` می‌گذارد و `display` را به‌روز می‌کند. |
| `update(delta, reset = false)` | اگر `reset` true باشد مقدار را صفر می‌کند؛ در غیر این‌صورت `count += delta`، سپس نمایش و `localStorage` را به‌روزرسانی می‌کند. |
| `handleInc()` | فراخوانی `update(1)`. |
| `handleDec()` | فراخوانی `update(-1)`. |
| `handleReset()` | فراخوانی `update(0, true)`. |
| `attachEvents()` | رویدادهای `click` دکمه‌های `inc`، `dec` و `reset` را به توابع بالا متصل می‌کند. |
| `preventErrors()` *(اختیاری)* | با استفاده از `try…catch` در `init` از بروز خطاهای دسترسی به `localStorage` جلوگیری می‌کند. |

**نکات مهم برای پذیرش**  
- تمام کدها در یک فایل `index.html` قرار دارند؛ هیچ CDN یا کتابخانه‌ای استفاده نمی‌شود.  
- عرض صفحه با `max-width: 480px; min-width: 320px; margin:auto;` محدود شده تا در گوشی‌های اندروید مناسب باشد.  
- استایل با CSS داخلی (`<style>`) به‌صورت ساده و واکنش‌گرا تعریف شده.  
- هیچ `prompt` یا `confirm` استفاده نمی‌شود؛ همه عملیات داخل صفحه انجام می‌شود.  
- تمام توابع به‌صورت **pure** هستند و پس از هر عمل مقدار جدید در `localStorage` ذخیره می‌شود، بنابراین معیارهای ۱‑۷ به‌دقت پوشش داده می‌شوند.  
