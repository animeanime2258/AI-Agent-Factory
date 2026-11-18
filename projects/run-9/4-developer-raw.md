```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>لیست کارهای روزانه</title>
<style>
*{box-sizing:border-box}
body{font-family:Arial,Helvetica,sans-serif;max-width:100%;margin:0;padding:1rem;background:#f5f5f5}
header{font-size:1.5rem;margin-bottom:1rem;text-align:center}
.input-area{display:flex;gap:.5rem;margin-bottom:1rem}
.input-area input{flex:1;padding:.5rem;font-size:1rem}
.input-area button{padding:.5rem 1rem;font-size:1rem;cursor:pointer}
ul{list-style:none;padding:0;margin:0}
li{background:#fff;margin-bottom:.5rem;padding:.5rem;display:flex;flex-direction:column;gap:.3rem;border-radius:4px}
li .text{cursor:pointer;user-select:none}
li.done .text{text-decoration:line-through;color:#888}
li .actions{display:flex;gap:.5rem}
li button{background:none;border:none;color:#d00;font-size:1rem;cursor:pointer}
.message{color:#d00;font-size:.9rem;margin-top:.5rem}
.ltr{direction:ltr;display:inline-block}
</style>
</head>
<body>
<header>لیست کارهای روزانه</header>
<section class="input-area">
    <input id="newTask" placeholder="کار جدید…" autocomplete="off">
    <button id="addBtn">افزودن</button>
</section>
<div class="message" id="msg"></div>
<ul id="taskList"></ul>

<script>
const STORAGE_KEY = 'dailyTodoList';
let tasks = [];

/* نمایش پیام کوتاه */
function showMsg(text){const m=document.getElementById('msg');m.textContent=text;setTimeout(()=>m.textContent='',1500);}

/* ذخیره‌سازی */
function saveTasks(){localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks));}

/* رندر یک آیتم */
function renderTask(task, id){
    const li=document.createElement('li');
    li.dataset.id=id;
    if(task.done) li.classList.add('done');

    const span=document.createElement('span');
    span.className='text';
    span.textContent=task.text;
    span.onclick=()=>toggleDone(id);
    li.appendChild(span);

    const act=document.createElement('div');
    act.className='actions';

    const editBtn=document.createElement('button');
    editBtn.textContent='✎';
    editBtn.title='ویرایش';
    editBtn.onclick=()=>editTask(id);
    act.appendChild(editBtn);

    const delBtn=document.createElement('button');
    delBtn.textContent='✖';
    delBtn.title='حذف';
    delBtn.onclick=()=>deleteTask(id);
    act.appendChild(delBtn);

    li.appendChild(act);
    document.getElementById('taskList').appendChild(li);
}

/* بارگذاری اولیه */
function loadTasks(){
    const data=localStorage.getItem(STORAGE_KEY);
    if(data){
        try{tasks=JSON.parse(data);}catch(e){tasks=[];showMsg('داده‌ها خرابند');}
    }
    tasks.forEach((t,i)=>renderTask(t,i.toString()));
}

/* افزودن کار */
function addTask(){
    const input=document.getElementById('newTask');
    const txt=input.value.trim();
    if(!txt){showMsg('متن خالی است');return;}
    const task={text:txt,done:false};
    const id=tasks.length.toString();
    tasks.push(task);
    saveTasks();
    renderTask(task,id);
    input.value='';
}

/* تغییر وضعیت انجام */
function toggleDone(id){
    const idx=parseInt(id);
    if(isNaN(idx)||!tasks[idx]){showMsg('آیتم نامعتبر');return;}
    tasks[idx].done=!tasks[idx].done;
    saveTasks();
    const li=document.querySelector(`li[data-id="${id}"]`);
    li.classList.toggle('done');
}

/* حذف کار */
function deleteTask(id){
    const idx=parseInt(id);
    if(isNaN(idx)||!tasks[idx]){showMsg('آیتم نامعتبر');return;}
    tasks.splice(idx,1);
    saveTasks();
    document.querySelector(`li[data-id="${id}"]`).remove();
    // بازسازی داده‑های جدید با شناسه‌های جدید
    document.getElementById('taskList').innerHTML='';
    tasks.forEach((t,i)=>renderTask(t,i.toString()));
}

/* ویرایش کار */
function editTask(id){
    const idx=parseInt(id);
    if(isNaN(idx)||!tasks[idx]){showMsg('آیتم نامعتبر');return;}
    const newText=prompt('متن جدید را وارد کنید:',tasks[idx].text);
    if(newText===null) return;
    const txt=newText.trim();
    if(!txt){showMsg('متن خالی است');return;}
    tasks[idx].text=txt;
    saveTasks();
    const li=document.querySelector(`li[data-id="${id}"]`);
    li.querySelector('.text').textContent=txt;
}

/* رویدادها */
document.getElementById('addBtn').onclick=addTask;
document.getElementById('newTask').addEventListener('keydown',e=>{if(e.key==='Enter')addTask();});
document.addEventListener('DOMContentLoaded',loadTasks);
</script>
</body>
</html>
```
