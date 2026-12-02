```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>ماشین حساب مهندسی</title>
<style>
*{box-sizing:border-box}
body,html{margin:0;padding:0;max-width:100%;font-family:sans-serif;background:#f0f0f0;color:#222}
.container{max-width:100%;margin:auto;padding:1rem}
h1{text-align:center;font-size:1.5rem;margin:0.5rem 0}
#display{width:100%;font-size:1.5rem;padding:0.5rem;text-align:right;border:1px solid #ccc;border-radius:4px;background:#fff}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:0.5rem;margin:1rem 0}
.grid button{font-size:1.2rem;padding:0.8rem;border:none;border-radius:4px;background:#e0e0e0;cursor:pointer}
.grid button:active{background:#d0d0d0}
#history{margin-top:1rem;background:#fff;padding:0.5rem;border:1px solid #ccc;border-radius:4px;max-height:150px;overflow-y:auto}
.history-item{border-bottom:1px solid #ddd;padding:0.3rem 0}
.history-item:last-child{border:none}
.ltr{direction:ltr;display:inline-block}
.error{color:#d00;font-size:0.9rem;margin-top:0.3rem}
</style>
</head>
<body>
<div class="container">
<h1>ماشین حساب مهندسی</h1>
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
const clickSound = new Audio('data:audio/wav;base64,UklGRiQAAABXQVZFZm10IBAAAAABAAEAESsAACJWAAACABAAZGF0YQAAAAA=');
function play(){clickSound.currentTime=0;clickSound.play();}
function $(id){return document.getElementById(id);}
let expr='';
function updateDisplay(){$('display').value=expr;}
function showError(msg){$('error').textContent=msg;setTimeout(()=>{$('error').textContent='';},2000);}
function addHistory(e,r){
  const hist=JSON.parse(localStorage.getItem('calcHistory')||'[]');
  hist.unshift({expression:e,result:r});
  localStorage.setItem('calcHistory',JSON.stringify(hist.slice(0,20)));
  renderHistory();
}
function renderHistory(){
  const hist=JSON.parse(localStorage.getItem('calcHistory')||'[]');
  const container=$('history');
  container.innerHTML='';
  hist.forEach(item=>{
    const div=document.createElement('div');
    div.className='history-item';
    div.textContent=`${item.expression} = ${item.result}`;
    container.appendChild(div);
  });
}
function isValidNumber(ch){return /[0-9.]/.test(ch);}
function evaluate(exp){
  try{
    const safe=exp.replace(/√/g,'Math.sqrt')
                  .replace(/÷/g,'/')
                  .replace(/×/g,'*')
                  .replace(/−/g,'-')
                  .replace(/\^/g,'**');
    if(/[^0-9.+\-*\/()%\s]/.test(safe))return null;
    const result=Function('return '+safe)();
    if(!isFinite(result))return null;
    return result;
  }catch{return null;}
}
document.querySelectorAll('.grid button').forEach(btn=>{
  btn.addEventListener('click',()=>{play();const val=btn.dataset.val;
    if(val==='C'){expr='';updateDisplay();return;}
    if(val==='←'){expr=expr.slice(0,-1);updateDisplay();return;}
    if(val==='='){
      if(!/^[0-9.÷×−+^√\s]+$/.test(expr)){showError('ورودی نامعتبر');return;}
      const res=evaluate(expr);
      if(res===null){showError('محاسبه ناموفق');return;}
      addHistory(expr,res);
      expr=res;updateDisplay();return;
    }
    if(val==='√'){
      if(expr && !/[÷×−+^]$/.test(expr)) expr+='√';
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
