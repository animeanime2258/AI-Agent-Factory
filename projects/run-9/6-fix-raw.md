```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>لیست کارهای روزانه</title>
<style>
*{box-sizing:border-box}
body{font-family:Arial,Helvetica,sans-serif;max-width:100%;margin:0;padding:1rem;background:#f5f5f5;direction:rtl}
header{font-size:1.5rem;margin-bottom:1rem;text-align:center}
.input-area{display:flex;gap:.5rem;margin-bottom:1rem}
.input-area input{flex:1;padding:.5rem;font-size:1rem}
.input-area button{padding:.5rem 1rem;font-size:1rem;cursor:pointer}
ul{list-style:none;padding:0;margin:0}
li{background:#fff;margin-bottom:.5rem;padding:.5rem;display:flex;flex-direction:column;gap:.3rem;border-radius:4px;max-width:100%}
li .text{cursor:pointer;user-select:none}
li.done .text{text-decoration:line-through;color:#888}
li .actions{display:flex;gap:.5rem}
li button{background:none;border:none;color:#d00;font-size:1rem;cursor:pointer}
.message{color:#d00;font-size:.9rem;margin-top:.5rem}
.ltr{direction:ltr;display:inline-block}
.edit-form{display:flex;gap:.5rem;margin-top:.5rem}
.edit-form input{flex:1;padding:.3rem;font-size:1rem}
.edit-form button{padding:.3rem .6rem;font-size:1rem;cursor:pointer}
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
function showMsg(text){
    const m=document.getElementById('msg');
    m.textContent=text;
    setTimeout(()=>{m.textContent='';},1500);
}

/* ذخیره‌سازی */
function saveTasks(){
    localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks));
}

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
    editBtn.onclick=()=>showEditForm(id);
    act.appendChild(editBtn);

    const delBtn=document.createElement('button');
    delBtn.textContent='✖';
    delBtn.title='حذف';
    delBtn.onclick=()=>deleteTask(id);
    act.appendChild(delBtn);

    li.appendChild(act);
    document.getElementById('taskList').appendChild(li);
}

/* فرم ویرایش داخل آیتم */
function showEditForm(id){
    const li=document.querySelector(`li[data-id="${id}"]`);
    if(li.querySelector('.edit-form')) return; // already open

    const form=document.createElement('div');
    form.className='edit-form';

    const input=document.createElement('input');
    input.type='text';
    input.value=tasks[parseInt(id)].text;
    form.appendChild(input);

    const saveBtn=document.createElement('button');
    saveBtn.textContent='ذخیره';
    saveBtn.onclick=()=>saveEdit(id,input.value);
    form.appendChild(saveBtn);

    const cancelBtn=document.createElement('button');
    cancelBtn.textContent='لغو';
    cancelBtn.onclick=()=>form.remove();
    form.appendChild(cancelBtn);

    li.appendChild(form);
    input.focus();
}

/* ذخیره ویرایش */
function saveEdit(id, newText){
    const txt=newText.trim();
    if(!txt){showMsg('متن خالی است');return;}
    const idx=parseInt(id);
    tasks[idx].text=txt;
    saveTasks();
    const li=document.querySelector(`li[data-id="${id}"]`);
    li.querySelector('.text').textContent=txt;
    li.querySelector('.edit-form').remove();
}

/* بارگذاری اولیه */
function loadTasks(){
    const data=localStorage.getItem(STORAGE_KEY);
    if(data){
        try{
            tasks=JSON.parse(data);
        }catch(e){
            tasks=[];
            showMsg('داده‌ها خرابند');
        }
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
    // بازسازی کل لیست برای به‌روزرسانی شناسه‌ها
    const ul=document.getElementById('taskList');
    ul.innerHTML='';
    tasks.forEach((t,i)=>renderTask(t,i.toString()));
}

/* رویدادها */
document.getElementById('addBtn').onclick=addTask;
document.getElementById('newTask').addEventListener('keydown',e=>{if(e.key==='Enter')addTask();});
document.addEventListener('DOMContentLoaded',loadTasks);
</script>
</body>
</html>
```
