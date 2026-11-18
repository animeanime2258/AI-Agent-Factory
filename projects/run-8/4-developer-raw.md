```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>ماشین حساب ساده</title>
<style>
*{box-sizing:border-box}
body{font-family:system-ui,sans-serif;max-width:100%;margin:0;padding:0;display:flex;flex-direction:column;align-items:center;background:#f0f0f0}
#display{width:100%;max-width:400px;font-size:2rem;text-align:right;padding:0.5rem;margin:0.5rem 0;direction:ltr}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:0.5rem;width:100%;max-width:400px}
.grid button{font-size:1.5rem;padding:0.8rem;background:#fff;border:1px solid #ccc;border-radius:4px;cursor:pointer}
.grid button.operator{background:#ffd966}
.grid button.equal{grid-column:span 2;background:#9bbb59;color:#fff}
.history{width:100%;max-width:400px;margin-top:1rem;padding:0 0.5rem}
.history li{font-size:1rem;background:#fff;margin-bottom:0.3rem;padding:0.3rem;border-radius:4px;direction:ltr}
.error{color:red;font-size:0.9rem;margin-top:0.3rem}
</style>
</head>
<body>
<input id="display" type="text" readonly>
<div class="grid">
<button onclick="addToDisplay('7')">7</button>
<button onclick="addToDisplay('8')">8</button>
<button onclick="addToDisplay('9')">9</button>
<button class="operator" onclick="addOperator('÷')">÷</button>

<button onclick="addToDisplay('4')">4</button>
<button onclick="addToDisplay('5')">5</button>
<button onclick="addToDisplay('6')">6</button>
<button class="operator" onclick="addOperator('×')">×</button>

<button onclick="addToDisplay('1')">1</button>
<button onclick="addToDisplay('2')">2</button>
<button onclick="addToDisplay('3')">3</button>
<button class="operator" onclick="addOperator('-')">-</button>

<button onclick="addToDisplay('0')">0</button>
<button onclick="addDecimal()">.</button>
<button class="equal" onclick="calculate()">=</button>
<button class="operator" onclick="addOperator('+')">+</button>

<button class="operator" style="grid-column:span 4;background:#e06666;color:#fff" onclick="clearAll()">C</button>
</div>
<div class="error" id="errorMsg"></div>
<ul class="history" id="history"></ul>

<script>
const display=document.getElementById('display');
const errorMsg=document.getElementById('errorMsg');
const historyEl=document.getElementById('history');
const STORAGE_KEY='calc_history';
let expression='';

function showError(msg){
  errorMsg.textContent=msg;
  setTimeout(()=>errorMsg.textContent='',1500);
}
function addToDisplay(ch){
  if(ch=='.' && display.value.includes('.')) return;
  display.value+=ch;
}
function addDecimal(){
  if(!display.value.includes('.')) display.value+='.';
}
function addOperator(op){
  if(display.value==='') return;
  expression+=display.value+op;
  display.value='';
}
function clearAll(){
  display.value='';expression='';errorMsg.textContent='';
}
function calculate(){
  if(display.value==='') return;
  expression+=display.value;
  const exp=expression.replace(/×/g,'*').replace(/÷/g,'/');
  try{
    const result=eval(exp);
    if(!isFinite(result)){
      showError('خطای محاسبه');
      return;
    }
    const resStr=result.toString();
    display.value=resStr;
    saveHistory(expression+'='+resStr);
    expression='';
  }catch(e){
    showError('عبارت نامعتبر');
  }
}
function saveHistory(item){
  let hist=JSON.parse(localStorage.getItem(STORAGE_KEY)||'[]');
  hist.unshift(item);
  if(hist.length>10) hist.pop();
  localStorage.setItem(STORAGE_KEY,JSON.stringify(hist));
  renderHistory();
}
function renderHistory(){
  const hist=JSON.parse(localStorage.getItem(STORAGE_KEY)||'[]');
  historyEl.innerHTML='';
  hist.forEach((h,i)=>{
    const li=document.createElement('li');
    li.textContent=h;
    li.direction='ltr';
    historyEl.appendChild(li);
  });
}
document.addEventListener('DOMContentLoaded',renderHistory);
</script>
</body>
</html>
```
