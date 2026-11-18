```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>ماشین حساب ساده</title>
<style>
*{box-sizing:border-box}
body{font-family:Arial,Helvetica,sans-serif;margin:0;padding:0;max-width:100%;direction:rtl}
#display{font-size:2rem;background:#f0f0f0;padding:1rem;text-align:right;overflow-x:auto;max-width:100%}
#buttons{display:grid;grid-template-columns:repeat(4,1fr);gap:0.5rem;padding:0.5rem}
button{font-size:1.5rem;padding:0.8rem;cursor:pointer;background:#e0e0e0;border:none;border-radius:4px}
button:active{background:#d0d0d0}
#history{padding:0.5rem;background:#fafafa;max-width:100%}
#history h2{margin:0 0 0.5rem;font-size:1.2rem}
#historyList{list-style:none;padding:0;margin:0;max-width:100%}
#historyList li{margin-bottom:0.3rem;display:flex;justify-content:space-between;align-items:center}
.record{text-align:left;direction:ltr;flex-grow:1;margin-left:0.5rem}
.editBtn,.delBtn{font-size:0.9rem;background:#c0c0ff;border-radius:3px;padding:0.2rem 0.4rem;margin-left:0.3rem}
</style>
</head>
<body>
<header>
<div id="display">0</div>
</header>

<section id="buttons">
<button data-val="7">۷</button>
<button data-val="8">۸</button>
<button data-val="9">۹</button>
<button data-val="÷">÷</button>
<button data-val="4">۴</button>
<button data-val="5">۵</button>
<button data-val="6">۶</button>
<button data-val="×">×</button>
<button data-val="1">۱</button>
<button data-val="2">۲</button>
<button data-val="3">۳</button>
<button data-val="-">‑</button>
<button data-val="0">۰</button>
<button data-val="C">C</button>
<button data-val="=">=</button>
<button data-val="+">+</button>
</section>

<section id="history">
<h2>تاریخچه</h2>
<ul id="historyList"></ul>
</section>

<script>
(function(){
const display=document.getElementById('display');
let current=''; let operand1=null; let operator=null;
function refresh(v){display.textContent=v;}
function appendDigit(d){
 if(d==='0'&&current==='0')return;
 current=current==='0'?d:current+d;
 refresh(current);
}
function setOperator(op){
 if(current==='')return;
 operand1=parseFloat(current);
 operator=op;
 current='';
 refresh('0');
}
function calculate(){
 if(operator===null||current==='')return;
 const b=parseFloat(current);
 let res;
 switch(operator){
  case '+': res=operand1+b; break;
  case '-': res=operand1-b; break;
  case '×': res=operand1*b; break;
  case '÷':
   if(b===0){ alertMsg('تقسیم بر صفر مجاز نیست'); return; }
   res=operand1/b; break;
 }
 if(!isFinite(res)){ alertMsg('خطای محاسبه'); return; }
 res=+res.toFixed(10);
 const record=`${operand1} ${operator} ${b} = ${res}`;
 addRecord(record);
 operand1=res; operator=null; current=''+res;
 refresh(current);
}
function clearAll(){
 current=''; operand1=null; operator=null; refresh('0');
}
function alertMsg(msg){
 const tmp=document.createElement('div');
 tmp.textContent=msg;
 tmp.style.position='fixed';
 tmp.style.bottom='1rem';
 tmp.style.left='50%';
 tmp.style.transform='translateX(-50%)';
 tmp.style.background='#ffdddd';
 tmp.style.padding='0.5rem 1rem';
 tmp.style.border='1px solid #ff0000';
 document.body.appendChild(tmp);
 setTimeout(()=>tmp.remove(),2000);
}
function addRecord(txt){
 const id=Date.now().toString();
 const li=document.createElement('li');
 const span=document.createElement('span');
 span.className='record';
 span.textContent=txt;
 span.dataset.id=id;
 const edit=document.createElement('button');
 edit.className='editBtn';
 edit.textContent='ویرایش';
 const del=document.createElement('button');
 del.className='delBtn';
 del.textContent='حذف';
 li.appendChild(edit);
 li.appendChild(del);
 li.appendChild(span);
 document.getElementById('historyList').appendChild(li);
 saveHistory();
 edit.onclick=()=>editRecord(span);
 del.onclick=()=>deleteRecord(li);
}
function editRecord(span){
 const newVal=prompt('مقدار جدید:', span.textContent);
 if(newVal===null||newVal.trim()==='')return;
 span.textContent=newVal.trim();
 saveHistory();
}
function deleteRecord(li){
 li.remove();
 saveHistory();
}
function saveHistory(){
 const arr=[];
 document.querySelectorAll('#historyList .record').forEach(s=>arr.push(s.textContent));
 localStorage.setItem('calcHistory',JSON.stringify(arr));
}
function loadHistory(){
 const data=localStorage.getItem('calcHistory');
 if(!data)return;
 try{
  const arr=JSON.parse(data);
  arr.forEach(txt=>addRecord(txt));
 }catch(e){}
}
document.getElementById('buttons').addEventListener('click',e=>{
 if(e.target.tagName!=='BUTTON')return;
 const val=e.target.dataset.val;
 if('0123456789'.includes(val))appendDigit(val);
 else if(['+','-','×','÷'].includes(val))setOperator(val);
 else if(val==='C')clearAll();
 else if(val==='=')calculate();
});
loadHistory();
})();
</script>
</body>
</html>
```
