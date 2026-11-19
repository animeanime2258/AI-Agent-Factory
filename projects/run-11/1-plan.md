**طرح ۵‑مرحله‌ای برای برنامهٔ شمارندهٔ ساده (بدون سرور، فقط فایل index.html)**  

1. **ساختار HTML**  
   - یک `<div id="display">0</div>` برای نمایش عدد.  
   - سه دکمه: `<button id="inc">+</button>`، `<button id="dec">‑</button>`، `<button id="reset">⟲</button>`.  

2. **CSS ساده**  
   - مرکز کردن محتوا با `display:flex; flex-direction:column; align-items:center; justify-content:center; height:100vh;`.  
   - استایل دکمه‌ها (پدینگ، پس‌زمینهٔ خاکستری، حاشیهٔ گرد) و فونت مناسب (system‑ui).  

3. **بارگذاری مقدار ذخیره‌شده**  
   ```javascript
   const display = document.getElementById('display');
   let count = parseInt(localStorage.getItem('counter')) || 0;
   display.textContent = count;
   ```

4. **رویدادهای دکمه‌ها**  
   ```javascript
   document.getElementById('inc').onclick = () => update(1);
   document.getElementById('dec').onclick = () => update(-1);
   document.getElementById('reset').onclick = () => update(0, true);

   function update(delta, reset = false) {
       count = reset ? 0 : count + delta;
       display.textContent = count;
       localStorage.setItem('counter', count);
   }
   ```
   - `inc` عدد را +۱، `dec` ‑۱ و `reset` به صفر می‌برد؛ هر بار مقدار جدید در `localStorage` ذخیره می‌شود.  

5. **تست روی مرورگر موبایل/WebView**  
   - فایل `index.html` را روی گوشی (کپی یا به‌عنوان asset در اپ) قرار دهید.  
   - باز کنید؛ تمام عملکردها (افزودن/کم کردن/ریست) باید حتی پس از بستن و باز کردن دوبارهٔ صفحه، مقدار قبلی را از `localStorage` بازیابی کند.  

**نتیجه**: فقط یک فایل `index.html` شامل HTML، CSS و JavaScript است؛ بدون CDN، کتابخانه یا سرویس خارجی، کاملاً رایگان و سازگار با Android WebView.
