```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>ماشین حساب ساده</title>
<style>
*{box-sizing:border-box}
body,html{margin:0;padding:0;max-width:100%;font-family:sans-serif;background:#f9f9f9;color:#222}
.container{max-width:100%;margin:auto;padding:1rem}
h1{text-align:center;font-size:1.5rem;margin:0.5rem 0}
#display{width:100%;font-size:1.5rem;padding:0.5rem;text-align:right;border:1px solid #ccc;border-radius:4px;background:#fff}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:0.5rem;margin:1rem 0}
.grid button{font-size:1.2rem;padding:0.8rem;border:none;border-radius:4px;background:#e0e0e0;cursor:pointer}
.grid button:active{background:#d0d0d0}
.error{color:#d00;font-size:0.9rem;margin-top:0.3rem}
#history{margin-top:1rem;background:#fff;padding:0.5rem;border:1px solid #ccc;border-radius:4px;max-height:150px;overflow-y:auto}
.history-item{border-bottom:1px solid #ddd;padding:0.3rem 0;display:flex;flex-direction:column}
.history-text{direction:ltr;white-space:pre-wrap}
.history-actions{margin-top:0.3rem;display:flex;gap:0.5rem}
.history-actions button{font-size:0.9rem;padding:0.2rem 0.4rem;background:#c0c0c0;border:none;border-radius:3px;cursor:pointer}
.history-actions button:active{background:#a0a0a0}
</style>
</head>
<body>
<div class="container">
<h1>ماشین حساب</h1>
<input id="display" type="text" readonly>
<div class="grid">
<button data-val="C">C</button>
<button data-val="←">←</button>
<button data-val="√">√</button>
<button data-val="^">^</button>
<button data-val="7">7</button>
<button data-val="8">8</button>
<button data-val="9">9</button>
<button data-val="÷">÷</button>
<button data-val="4">4</button>
<button data-val="5">5</button>
<button data-val="6">6</button>
<button data-val="×">×</button>
<button data-val="1">1</button>
<button data-val="2">2</button>
<button data-val="3">3</button>
<button data-val="−">−</button>
<button data-val="0">0</button>
<button data-val=".">.</button>
<button data-val="=">=</button>
<button data-val="+">+</button>
</div>
<div id="error" class="error"></div>
<div id="history"></div>
</div>

<script>
/* صوت کلیک به صورت Base64 */
const clickSound = new Audio('data:audio/wav;base64,UklGRiQAAABXQVZFZm10IBAAAAABAAEAESsAACJWAAACABAAZGF0YQAAAAA=');
function playClick(){ clickSound.currentTime=0; clickSound.play(); }

function $(id){ return document.getElementById(id); }

let expr = '';
function updateDisplay(){ $('display').value = expr; }

function showError(msg){
    $('error').textContent = msg;
    setTimeout(()=>{ $('error').textContent=''; }, 1800);
}

/* ---------- اعتبارسنجی عددی ---------- */
function hasValidNumberFormat(str){
    // عدد صحیح یا اعشاری با یک نقطه فقط
    return /^(\d+(\.\d+)?|\.\d+)$/.test(str);
}
function isExpressionValid(exp){
    // فقط کاراکترهای مجاز
    if(!/^[0-9.\s÷×−+^√]+$/.test(exp)) return false;
    // عدم وجود دو نقطه در یک عدد
    const parts = exp.split(/[÷×−+^√\s]+/);
    return parts.every(p=> p==='' || hasValidNumberFormat(p));
}

/* ---------- محاسبه امن ---------- */
function toJS(exp){
    return exp.replace(/√/g,'Math.sqrt')
              .replace(/÷/g,'/')
              .replace(/×/g,'*')
              .replace(/−/g,'-')
              .replace(/\^/g,'**');
}
function evaluate(exp){
    try{
        const js = toJS(exp);
        // فقط اعداد و عملگرهای ریاضی باقی مانده‌اند
        if(/[^0-9.\-+*/()%\s]/.test(js)) return null;
        const result = Function('return '+js)();
        return (typeof result=== 'number' && isFinite(result)) ? result : null;
    }catch{
        return null;
    }
}

/* ---------- تاریخچه ---------- */
function loadHistory(){
    const raw = localStorage.getItem('calcHistory');
    return raw ? JSON.parse(raw) : [];
}
function saveHistory(arr){
    localStorage.setItem('calcHistory', JSON.stringify(arr));
}
function addHistoryItem(expression,result){
    const hist = loadHistory();
    hist.unshift({id: Date.now().toString(), expression, result});
    if(hist.length>20) hist.length=20;
    saveHistory(hist);
    renderHistory();
}
function deleteHistoryItem(id){
    const hist = loadHistory().filter(i=>i.id!==id);
    saveHistory(hist);
    renderHistory();
}
function editHistoryItem(id){
    const hist = loadHistory();
    const item = hist.find(i=>i.id===id);
    if(!item) return;
    expr = item.expression;
    updateDisplay();
}

/* ---------- رندر تاریخچه ---------- */
function renderHistory(){
    const container = $('history');
    // پاک‌سازی با textContent فقط
    while(container.firstChild) container.removeChild(container.firstChild);
    const hist = loadHistory();
    hist.forEach(item=>{
        const wrapper = document.createElement('div');
        wrapper.className = 'history-item';
        const txt = document.createElement('div');
        txt.className = 'history-text';
        txt.textContent = `${item.expression} = ${item.result}`;
        wrapper.appendChild(txt);

        const actions = document.createElement('div');
        actions.className = 'history-actions';

        const editBtn = document.createElement('button');
        editBtn.textContent = 'ویرایش';
        editBtn.addEventListener('click',()=>{playClick(); editHistoryItem(item.id);});
        actions.appendChild(editBtn);

        const delBtn = document.createElement('button');
        delBtn.textContent = 'حذف';
        delBtn.addEventListener('click',()=>{playClick(); deleteHistoryItem(item.id);});
        actions.appendChild(delBtn);

        wrapper.appendChild(actions);
        container.appendChild(wrapper);
    });
}

/* ---------- مدیریت کلیک دکمه‌ها ---------- */
document.querySelectorAll('.grid button').forEach(btn=>{
    btn.addEventListener('click',()=>{
        playClick();
        const val = btn.dataset.val;
        if(val==='C'){
            expr=''; updateDisplay(); return;
        }
        if(val==='←'){
            expr=expr.slice(0,-1); updateDisplay(); return;
        }
        if(val==='='){
            if(!isExpressionValid(expr)){
                showError('ورودی نامعتبر');
                return;
            }
            const res = evaluate(expr);
            if(res===null){
                showError('محاسبه ناموفق');
                return;
            }
            addHistoryItem(expr,res);
            expr = res.toString();
            updateDisplay();
            return;
        }
        if(val==='√'){
            // اضافه کردن ریشه فقط اگر قبل از آن عملگر نیست
            if(expr && !/[÷×−+^]$/.test(expr)){
                expr+='√';
            }
        }else{
            expr+=val;
        }
        updateDisplay();
    });
});

renderHistory();
</script>
</body>
</html>
```
