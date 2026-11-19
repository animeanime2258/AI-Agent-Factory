**برنامه لیست خرید (HTML + CSS + JS) – ۵ مرحله**

1. **ساختار HTML**  
   - یک `input` برای نوشتن نام کالا و یک دکمه «اضافه کنید».  
   - یک `<ul id="list">` برای نمایش آیتم‌ها.  
   - در پایین هر `<li>` یک دکمه «حذف» (✖) قرار می‌دهیم.  
   - اسکریپت و استایل را در همان فایل `<script>` و `<style>` بنویسید.

2. **CSS ساده**  
   - با Flexbox یا Grid ظاهر لیست را مرتب کنید (فاصله، رنگ پس‌زمینه، hover برای دکمه حذف).  
   - فونت پیش‌فرض مرورگر استفاده شود؛ هیچ CDN یا فونت خارجی نیازی نیست.

3. **تابع افزودن آیتم**  
   ```js
   function addItem(name){
       if(!name) return;
       const items = getItems();
       items.push(name);
       saveItems(items);
       render();
   }
   ```
   - مقدار `input` را خوانده، به آرایه‌ای که از `localStorage` می‌آید اضافه می‌کند، سپس ذخیره و رندر می‌کند.

4. **ذخیره/خواندن از localStorage**  
   ```js
   const KEY = 'shoppingList';
   function getItems(){ return JSON.parse(localStorage.getItem(KEY) || '[]'); }
   function saveItems(arr){ localStorage.setItem(KEY, JSON.stringify(arr)); }
   ```
   - این توابع تمام داده‌ها را به صورت JSON در `localStorage` نگه می‌دارند؛ بنابراین حتی بعد از بسته شدن مرورگر یا خروج از WebView باز می‌گردد.

5. **رندر لیست و حذف آیتم**  
   ```js
   function render(){
       const list = document.getElementById('list');
       list.innerHTML = '';
       getItems().forEach((item,i)=>{
           const li = document.createElement('li');
           li.textContent = item;
           const btn = document.createElement('button');
           btn.textContent = '✖';
           btn.onclick = ()=>removeItem(i);
           li.appendChild(btn);
           list.appendChild(li);
       });
   }

   function removeItem(index){
       const items = getItems();
       items.splice(index,1);
       saveItems(items);
       render();
   }
   ```
   - هر بار که لیست تغییر می‌کند (`addItem` یا `removeItem`) تابع `render()` اجرا می‌شود.  
   - در پایان `window.onload = render;` را اضافه کنید تا هنگام بارگذاری صفحه لیست قبلی نمایش داده شود.

**نتیجه**: یک فایل `index.html` شامل HTML، CSS و JavaScript که بدون کتابخانه، سرور یا سرویس خارجی کار می‌کند؛ تمام داده‌ها در `localStorage` ذخیره می‌شود و در مرورگرهای اندروید و WebView به‌درستی عمل می‌کند.
