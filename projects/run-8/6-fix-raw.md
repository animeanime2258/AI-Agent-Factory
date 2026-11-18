```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>ماشین‌حساب ساده</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:0;max-width:100%;font-family:system-ui,sans-serif;display:flex;flex-direction:column;align-items:center;background:#f0f0f0}
#display{width:100%;max-width:400px;padding:0.5rem;margin:0.5rem 0;font-size:2rem;text-align:right;direction:ltr;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:0.4rem;width:100%;max-width:400px}
.grid button{font-size:1.5rem;padding:0.6rem;background:#fff;border:1px solid #ccc;border-radius:4px;cursor:pointer}
.grid button.operator{background:#ffd966}
.grid button.equal{grid-column:span 2;background:#9bbb59;color:#fff}
.grid button.clear{grid-column:span 4;background:#e06666;color:#fff}
.error{color:red;font-size:0.9rem;margin-top:0.3rem;direction:rtl}
.history{width:100%;max-width:400px;margin-top:1rem;padding:0 0.5rem;list-style:none}
.history li{font-size:1rem;background:#fff;margin-bottom:0.3rem;padding:0.3rem;border-radius:4px;direction:ltr;display:flex;justify-content:space-between;align-items:center}
.history button{font-size:0.9rem;padding:0.2rem 0.4rem;margin-left:0.4rem;background:#e0e0e0;border:none;border-radius:3px;cursor:pointer}
</style>
</head>
<body>
<input id="display" type="text" readonly>
<div class="grid">
<button onclick="addToDisplay('7')">۷</button>
<button onclick="addToDisplay('8')">۸</button>
<button onclick="addToDisplay('9')">۹</button>
<button class="operator" onclick="addOperator('÷')">÷</button>

<button onclick="addToDisplay('4')">۴</button>
<button onclick="addToDisplay('5')">۵</button>
<button onclick="addToDisplay('6')">۶</button>
<button class="operator" onclick="addOperator('×')">×</button>

<button onclick="addToDisplay('1')">۱</button>
<button onclick="addToDisplay('2')">۲</button>
<button onclick="addToDisplay('3')">۳</button>
<button class="operator" onclick="addOperator('-')">-</button>

<button onclick="addToDisplay('0')">۰</button>
<button onclick="addDecimal()">.</button>
<button class="equal" onclick="calculate()">=</button>
<button class="operator" onclick="addOperator('+')">+</button>

<button class="clear" onclick="clearAll()">C</button>
</div>
<div class="error" id="errorMsg"></div>
<ul class="history" id="history"></ul>

<script>
const display = document.getElementById('display');
const errorMsg = document.getElementById('errorMsg');
const historyEl = document.getElementById('history');
const STORAGE_KEY = 'calc_history';
let expression = '';

function showError(msg){
  errorMsg.textContent = msg;
  setTimeout(()=>{ errorMsg.textContent = ''; }, 1500);
}

function addToDisplay(ch){
  if(ch === '.' && (display.value.includes('.') || display.value === '')) return;
  if(display.value.length >= 12) return; // prevent overflow
  display.value += ch;
}

function addDecimal(){
  if(display.value === '' || display.value.includes('.')) return;
  display.value += '.';
}

function addOperator(op){
  if(display.value === '' && expression === '') return;
  // اگر مقدار قبلی خالی است اما expression دارد، آخرین عملگر را جایگزین می‌کنیم
  if(display.value === '' && expression){
    expression = expression.slice(0, -1) + op;
    renderExpression();
    return;
  }
  expression += display.value + op;
  display.value = '';
  renderExpression();
}

function renderExpression(){
  // فقط برای دیباگ در console (نمایش داخل input نیست)
  console.log('Expression:', expression);
}

function clearAll(){
  display.value = '';
  expression = '';
  errorMsg.textContent = '';
}

function calculate(){
  if(display.value === '' && expression === '') return;
  expression += display.value;
  const safeExp = expression.replace(/×/g,'*').replace(/÷/g,'/');
  try{
    const result = Function('return ' + safeExp)(); // avoid eval
    if(!isFinite(result)){
      showError('خطا: نتیجه نامحدود');
      expression = '';
      return;
    }
    const resStr = Number(result.toFixed(10)).toString(); // limit precision
    display.value = resStr;
    saveHistory(expression + '=' + resStr);
    expression = '';
  }catch{
    showError('عبارت نامعتبر');
    expression = '';
  }
}

function saveHistory(item){
  let hist = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
  hist.unshift(item);
  if(hist.length > 10) hist.pop();
  localStorage.setItem(STORAGE_KEY, JSON.stringify(hist));
  renderHistory();
}

function renderHistory(){
  const hist = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
  historyEl.innerHTML = '';
  hist.forEach((entry, idx)=>{
    const li = document.createElement('li');
    li.textContent = entry;
    // دکمه ویرایش
    const editBtn = document.createElement('button');
    editBtn.textContent = 'ویرایش';
    editBtn.onclick = ()=>editRecord(idx);
    // دکمه حذف
    const delBtn = document.createElement('button');
    delBtn.textContent = 'حذف';
    delBtn.onclick = ()=>deleteRecord(idx);
    li.appendChild(editBtn);
    li.appendChild(delBtn);
    historyEl.appendChild(li);
  });
}

function editRecord(index){
  const hist = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
  const item = hist[index];
  if(!item) return;
  const expr = item.split('=')[0];
  // قرار دادن عبارت در نمایشگر برای ویرایش
  display.value = expr.replace(/[+\-×÷]$/,'');
  // بازسازی expression تا ادامه محاسبه امکان‌پذیر باشد
  expression = expr.endsWith('+')||expr.endsWith('-')||expr.endsWith('×')||expr.endsWith('÷') ? expr : '';
  // حذف از تاریخچه تا بعد از محاسبه دوباره افزوده شود
  deleteRecord(index,false);
}

function deleteRecord(index, render=true){
  let hist = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
  hist.splice(index,1);
  localStorage.setItem(STORAGE_KEY, JSON.stringify(hist));
  if(render) renderHistory();
}

// بارگذاری تاریخچه در شروع
document.addEventListener('DOMContentLoaded', renderHistory);
</script>
</body>
</html>
```
