```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>ماشین‌حساب ساده</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:0;max-width:100%;font-family:Arial,Helvetica,sans-serif;direction:rtl;background:#fff}
#display{font-size:2rem;background:#f0f0f0;padding:1rem;text-align:right;overflow-x:auto;max-width:100%}
#buttons{display:grid;grid-template-columns:repeat(4,1fr);gap:0.4rem;padding:0.5rem}
button{font-size:1.5rem;padding:0.8rem;background:#e0e0e0;border:none;border-radius:4px;cursor:pointer}
button:active{background:#d0d0d0}
#history{padding:0.5rem;background:#fafafa;max-width:100%}
#history h2{margin:0 0 .5rem;font-size:1.2rem}
#historyList{list-style:none;margin:0;padding:0;max-width:100%}
#historyList li{display:flex;align-items:center;justify-content:space-between;margin-bottom:.3rem}
.record{flex-grow:1;margin:0 .5rem;direction:ltr;text-align:left}
.editBtn,.delBtn{font-size:.9rem;background:#c0c0ff;border:none;border-radius:3px;padding:.2rem .4rem;margin-left:.3rem;cursor:pointer}
.msg{position:fixed;bottom:1rem;left:50%;transform:translateX(-50%);
     background:#ffdddd;border:1px solid #ff0000;padding:.5rem 1rem;z-index:10}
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
    const persianDigits=/[\u06F0-\u06F9]/g;
    const persianMap={'۰':0,'۱':1,'۲':2,'۳':3,'۴':4,'۵':5,'۶':6,'۷':7,'۸':8,'۹':9};
    const STORAGE_KEY='calcHistory';
    let current='', operand1=null, operator=null;

    function show(v){display.textContent=v;}
    function toLatin(str){return str.replace(persianDigits,d=>persianMap[d]);}
    function appendDigit(d){
        if(d==='0' && current==='0') return;
        current = (current==='0')?d:current+d;
        show(current);
    }
    function setOperator(op){
        if(current==='') return;
        operand1 = parseFloat(toLatin(current));
        operator = op;
        current = '';
        show('0');
    }
    function calculate(){
        if(operator===null || current==='') return;
        const b = parseFloat(toLatin(current));
        let res;
        switch(operator){
            case '+': res=operand1+b; break;
            case '-': res=operand1-b; break;
            case '×': res=operand1*b; break;
            case '÷':
                if(b===0){ showMsg('تقسیم بر صفر مجاز نیست'); return; }
                res=operand1/b; break;
        }
        if(!isFinite(res)){
            showMsg('خطای محاسبه'); return;
        }
        res=+res.toFixed(10);
        const record=`${operand1} ${operator} ${b} = ${res}`;
        addRecord(record);
        operand1=res; operator=null; current=''+res;
        show(current);
    }
    function clearAll(){ current=''; operand1=null; operator=null; show('0'); }
    function showMsg(msg){
        const div=document.createElement('div');
        div.className='msg';
        div.textContent=msg;
        document.body.appendChild(div);
        setTimeout(()=>div.remove(),2000);
    }

    /* ---------- History ---------- */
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
        edit.onclick=()=>startEdit(span);

        const del=document.createElement('button');
        del.className='delBtn';
        del.textContent='حذف';
        del.onclick=()=>{ li.remove(); saveHistory(); };

        li.appendChild(span);
        li.appendChild(edit);
        li.appendChild(del);
        document.getElementById('historyList').appendChild(li);
        saveHistory();
    }

    function startEdit(span){
        const original=span.textContent;
        const input=document.createElement('input');
        input.type='text';
        input.value=original;
        input.style.width='100%';
        input.onkeydown=e=>{
            if(e.key==='Enter'){
                if(input.value.trim()==='') return;
                span.textContent=input.value.trim();
                span.parentNode.replaceChild(span,input);
                saveHistory();
            }else if(e.key==='Escape'){
                span.parentNode.replaceChild(span,input);
            }
        };
        span.parentNode.replaceChild(input,span);
        input.focus();
    }

    function saveHistory(){
        const arr=[];
        document.querySelectorAll('#historyList .record')
                .forEach(s=>arr.push(s.textContent));
        localStorage.setItem(STORAGE_KEY,JSON.stringify(arr));
    }

    function loadHistory(){
        const data=localStorage.getItem(STORAGE_KEY);
        if(!data) return;
        try{
            const arr=JSON.parse(data);
            arr.forEach(txt=>addRecord(txt));
        }catch(e){}
    }

    /* ---------- Buttons ---------- */
    document.getElementById('buttons').addEventListener('click',e=>{
        if(e.target.tagName!=='BUTTON') return;
        const val=e.target.dataset.val;
        if('0123456789'.includes(val)){
            appendDigit(val);
        }else if(val==='C'){
            clearAll();
        }else if(val==='='){
            calculate();
        }else{
            setOperator(val);
        }
    });

    loadHistory();
})();
</script>
</body>
</html>
```
