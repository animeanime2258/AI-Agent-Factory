**فایل‌ها**  
1️⃣ `index.html` – تنها فایل مورد نیاز (حاوی HTML، CSS داخلی و JavaScript)

---

**بخش‌های صفحه (در داخل `<body>`)**  
- `<header>` : عنوان برنامه «لیست کارهای روزانه»  
- `<section class="input-area">`  
  - `<input id="newTask" placeholder="کار جدید…" autocomplete="off">`  
  - `<button id="addBtn">افزودن</button>`  
- `<ul id="taskList"></ul>` – محل نمایش تمام آیتم‌ها  
- `<footer>` (اختیاری) : متن حقوقی یا لینک به سورس‌کد

---

**کلید localStorage**  
- `dailyTodoList` – ذخیره‌سازی آرایه‌ای از اشیاء `{text:string, done:boolean}` به‌صورت JSON

---

**توابع Java‑Script (هر کدام با یک خط توضیح)**  

| تابع | توضیح |
|------|-------|
| `loadTasks()` | در هنگام `DOMContentLoaded` داده‌های `dailyTodoList` را می‌خواند و تمام آیتم‌ها را رندر می‌کند. |
| `saveTasks()` | آرایهٔ داخلی `tasks` را به JSON تبدیل و در `localStorage` تحت کلید `dailyTodoList` می‌نویسد. |
| `renderTask(task, index)` | یک `<li>` شامل متن کار، دکمه حذف (✖) و کلاس وضعیت (`done`) می‌سازد و به `#taskList` اضافه می‌کند. |
| `addTask(text)` | شی `{text, done:false}` را به آرایه `tasks` اضافه، ذخیره و رندر می‌کند؛ ورودی خالی را نادیده می‌گیرد. |
| `toggleTask(index)` | مقدار `done` آیتم با `index` داده شده را معکوس می‌کند، استایل را به‌روز می‌سازد و ذخیره می‌کند. |
| `removeTask(index)` | آیتم با `index` را از آرایه حذف، رندر لیست را دوباره می‌سازد و تغییرات را ذخیره می‌کند. |
| `handleAddClick()` | فراخوانی `addTask` با مقدار `<input>` هنگام کلیک روی دکمه «افزودن». |
| `handleEnterKey(event)` | اگر کلید فشرده `Enter` باشد، از `handleAddClick()` استفاده می‌کند (بدون `prompt`). |
| `attachEventListeners()` | به‌صورت یکجا کلیک روی دکمه افزودن، کلید Enter، کلیک بر متن و دکمه حذف را به توابع مربوط وصل می‌کند. |

---

**نکات پیاده‌سازی**  
- همهٔ عملیات (افزودن، علامت‌زدن، حذف) داخل صفحه انجام می‌شوند؛ نیازی به `prompt` یا `confirm` نیست.  
- استایل `li.done` شامل `text‑decoration: line-through; color:#888;`.  
- دکمه حذف یک عنصر `<button class="del">✖</button>` با رنگ قرمز و اندازه کوچک است.  
- کد فقط با HTML5، CSS3 و JavaScript خالص نوشته شده؛ بدون CDN، فریم‌ورک یا کتابخانه.  
- مناسب برای مرورگرهای موبایل اندروید و WebView زیرا تمام منطق در یک فایل ایستای `index.html` قرار دارد.
