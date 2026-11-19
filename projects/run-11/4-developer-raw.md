```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>شمارنده ساده</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;padding:0;max-width:100%;font-family:system-ui,sans-serif;background:#f5f5f5;color:#333}
header,footer{padding:1rem;text-align:center;background:#fff}
.container{padding:1rem;text-align:center}
#display{
    font-size:2.5rem;
    margin:1rem 0;
    direction:ltr;
}
.buttons button{
    font-size:1.5rem;
    padding:0.5rem 1rem;
    margin:0.3rem;
    min-width:60px;
    cursor:pointer;
}
footer{font-size:0.8rem;color:#666}
@media (max-width:480px){
    .container{max-width:100%}
}
</style>
</head>
<body>
<header>شمارنده ساده</header>
<main class="container">
    <div id="display">0</div>
    <div class="buttons">
        <button id="inc">+</button>
        <button id="dec">‑</button>
        <button id="reset">⟲</button>
    </div>
</main>
<footer>قابلیت ذخیره‌سازی در مرورگر</footer>

<script>
let count = 0;
const display = document.getElementById('display');
function render(){
    display.textContent = count;
    localStorage.setItem('counter', String(count));
}
function init(){
    const stored = localStorage.getItem('counter');
    if(stored!==null && !isNaN(stored)){
        count = parseInt(stored,10);
    }
    render();
}
function update(delta, reset=false){
    if(reset){
        count = 0;
    }else{
        count += delta;
    }
    render();
}
document.getElementById('inc').addEventListener('click',()=>update(1));
document.getElementById('dec').addEventListener('click',()=>update(-1));
document.getElementById('reset').addEventListener('click',()=>update(0,true));
init();
</script>
</body>
</html>
```
