**فایل نهایی**  
- `index.html` (شامل HTML + CSS + JavaScript)

---

### بخش‌های صفحه (در ترتیب نمایش)

1. **هدر** – عنوان بازی «Stack», نوار امتیاز (Current / Best)  
2. **منطقهٔ کنترل** – دکمه **Start**, دکمه **Mute/Unmute**  
3. **بخش بازی** – `<canvas id="gameCanvas">` (پاسخگو به عرض صفحه)  
4. **صفحهٔ پایان** – پیام «Game Over», امتیاز نهایی، دکمه **Restart** (پنهان تا زمان پایان)

---

### کلید localStorage  

- **`stackBestScore`** – عدد صحیح بزرگ‌ترین امتیاز تا کنون (در صورت عدم وجود مقدار، مقدار `0` ذخیره می‌شود)

---

### توابع JavaScript (همه در `<script>` داخل `index.html`)

| تابع | توضیح یک‌خطی |
|------|--------------|
| `init()` | راه‌اندازی اولیهٔ بازی، بارگذاری bestScore و تنظیمات صفحه |
| `startGame()` | شروع یا ریست کردن متغیرهای بازی و نمایش canvas |
| `gameLoop(timestamp)` | حلقهٔ `requestAnimationFrame` برای حرکت بلوک جاری |
| `updateBlock(dt)` | محاسبهٔ موقعیت جدید بلوک بر اساس سرعت و زمان Δt |
| `draw()` | پاک‌سازی canvas و رسم تمام بلوک‌های ثابت + بلوک جاری |
| `handleTap(event)` | پردازش لمس/کلیک؛ مقایسهٔ موقعیت، تشخیص «عالی» یا شکست، برش بلوک |
| `cutBlock(overlap)` | محاسبهٔ عرض جدید بلوک بر اساس همپوشانی، به‌روزرسانی رنگ/سرعت |
| `endGame()` | نمایش صفحهٔ پایان، ذخیرهٔ bestScore در localStorage |
| `toggleMute()` | فعال/غیرفعال کردن AudioContext برای همهٔ صداها |
| `playSound(type)` | پخش صداهای `drop`, `perfect`, `fail` با Web Audio API |
| `resizeCanvas()` | تنظیم اندازهٔ canvas متناسب با عرض صفحهٔ موبایل (≤ 100 vw) |
| `loadBestScore()` | خواندن مقدار `stackBestScore` از localStorage (یا مقدار پیش‌فرض) |
| `saveBestScore(score)` | ذخیرهٔ امتیاز جدید در localStorage اگر بالاتر از best باشد |
| `formatScore(num)` | تبدیل عدد به رشتهٔ نمایشی (مثلاً با افزودن صفر پیش‌ساز) |

*تمامی توابع بدون استفاده از `prompt` یا `confirm`، تمام ویرایش/حذف داده‌ها داخل صفحه انجام می‌شود.*
