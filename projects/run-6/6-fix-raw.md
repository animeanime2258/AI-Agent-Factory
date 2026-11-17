```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>ماشین حساب ساده</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:1rem;max-width:100%;font-family:Arial,sans-serif;background:#f5f5f5}
#calc{max-width:100%;background:#fff;padding:1rem;border-radius:.5rem;box-shadow:0 0 .5rem rgba(0,0,0,.1)}
#display{width:100%;font-size:2rem;padding:.5rem;text-align:right;direction:ltr;background:#e9e9e9;border:none;border-radius:.3rem;margin-bottom:1rem}
.keys{display:grid;grid-template-columns:repeat(4,1fr);gap:.5rem}
.keys button{font-size:1.5rem;padding:.5rem;border:none;border-radius:.3rem;background:#e0e0e0;cursor:pointer}
.keys button.op{background:#ffb74d;color:#fff}
#clearAll,#clearHistory{width:calc(50% - .25rem);background:#ef5350;color:#fff;border:none;border-radius:.3rem;padding:.5rem;cursor:pointer}
#history{margin-top:1rem;max-height:12rem;overflow-y:auto;border-top:1px solid #ddd;padding-top:.5rem}
.record{padding:.3rem 0;border-bottom:1px solid #eee}
.record .expr{direction:ltr;display:inline-block;margin-left:.5rem}
.actions{margin-top:.3rem}
.actions button{font-size:.9rem;margin-right:.5rem;background:none;color:#1565c0;border:none;cursor:pointer}
</style>
</head>
<body>
<div id="calc">
  <input id="display" type="text" readonly>
  <div class="keys">
    <button onclick="addDigit('7')">۷</button>
    <button onclick="addDigit('8')">۸</button>
    <button onclick="addDigit('9')">۹</button>
    <button class="op" onclick="setOperator('÷')">÷</button>

    <button onclick="addDigit('4')">۴</button>
    <button onclick="addDigit('5')">۵</button>
    <button onclick="addDigit('6')">۶</button>
    <button class="op" onclick="setOperator('×')">×</button>

    <button onclick="addDigit('1')">۱</button>
    <button onclick="addDigit('2')">۲</button>
    <button onclick="addDigit('3')">۳</button>
    <button class="op" onclick="setOperator('-')">‑</button>

    <button onclick="addDigit('0')">۰</button>
    <button onclick="addDigit('.')">.</button>
    <button onclick="calculate()">=</button>
    <button class="op" onclick="setOperator('+')">+</button>
  </div>
  <div style="margin-top:.5rem;display:flex;gap:.5rem">
    <button id="clearAll" onclick="clearEntry()">C</button>
    <button id="clearHistory" onclick="clearHistory()">🗑️ حذف تاریخچه</button>
  </div>
  <div id="history"></div>
</div>

<script>
const persianMap={'۰':'0','۱':'1','۲':'2','۳':'3','۴':'4','۵':'5','۶':'6','۷':'7','۸':'8','۹':'9'};
const maxRecords=50;
const storageKey='calcHistory';
let prevValue=null, operator=null;

function toEnglish(s){return s.replace(/[۰-۹]/g,ch=>persianMap[ch]);}
function addDigit(d){
  const disp=document.getElementById('display');
  if(d==='.' && disp.value.includes('.')){showError('نقطه تکراری');return;}
  disp.value+=d;
}
function setOperator(op){
  const disp=document.getElementById('display');
  if(disp.value===''){showError('عدد وارد کنید');return;}
  prevValue=disp.value;
  operator=op;
  disp.value='';
}
function calculate(){
  const disp=document.getElementById('display');
  if(prevValue===null||operator===null||disp.value===''){showError('ورودی نامعتبر');return;}
  const a=parseFloat(toEnglish(prevValue));
  const b=parseFloat(toEnglish(disp.value));
  if(isNaN(a)||isNaN(b)){showError('عدد نامعتبر');return;}
  let res;
  switch(operator){
    case '+':res=a+b;break;
    case '-':res=a-b;break;
    case '×':res=a*b;break;
    case '÷':
      if(b===0){showError('تقسیم بر صفر');return;}
      res=a/b;break;
    default:showError('عملگر ناشناخته');return;
  }
  if(!isFinite(res)){showError('نتیجه نامعتبر');return;}
  const expr=`${prevValue} ${operator} ${disp.value} = ${res}`;
  saveRecord(expr);
  disp.value=res;
  prevValue=null;operator=null;
}
function clearEntry(){
  document.getElementById('display').value='';
  prevValue=null;operator=null;
}
function showError(msg){
  const disp=document.getElementById('display');
  disp.value=msg;
  setTimeout(()=>{disp.value='';},1500);
}
function saveRecord(text){
  const hist=JSON.parse(localStorage.getItem(storageKey)||'[]');
  hist.unshift(text);
  if(hist.length>maxRecords) hist.pop();
  localStorage.setItem(storageKey,JSON.stringify(hist));
  renderHistory();
}
function renderHistory(){
  const container=document.getElementById('history');
  container.textContent='';
  const hist=JSON.parse(localStorage.getItem(storageKey)||'[]');
  hist.forEach((rec,i)=>{
    const div=document.createElement('div');
    div.className='record';
    const span=document.createElement('span');
    span.className='expr';
    span.textContent=rec;
    div.appendChild(span);
    const actions=document.createElement('div');
    actions.className='actions';
    const editBtn=document.createElement('button');
    editBtn.textContent='ویرایش';
    editBtn.onclick=()=>editRecord(i);
    const delBtn=document.createElement('button');
    delBtn.textContent='حذف';
    delBtn.onclick=()=>deleteRecord(i);
    actions.appendChild(editBtn);
    actions.appendChild(delBtn);
    div.appendChild(actions);
    container.appendChild(div);
  });
}
function editRecord(index){
  const hist=JSON.parse(localStorage.getItem(storageKey)||'[]');
  const txt=hist[index];
  const parts=txt.split(' ');
  if(parts.length===5){
    document.getElementById('display').value=parts[2];
    prevValue=parts[0];
    operator=parts[1];
    hist.splice(index,1);
    localStorage.setItem(storageKey,JSON.stringify(hist));
    renderHistory();
  }else{
    showError('رکورد خراب');
  }
}
function deleteRecord(index){
  const hist=JSON.parse(localStorage.getItem(storageKey)||'[]');
  hist.splice(index,1);
  localStorage.setItem(storageKey,JSON.stringify(hist));
  renderHistory();
}
function clearHistory(){
  localStorage.removeItem(storageKey);
  renderHistory();
}
window.onload=()=>{renderHistory();};
</script>
</body>
</html>
```
