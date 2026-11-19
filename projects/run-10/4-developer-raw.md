```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>لیست خرید</title>
    <style>
        *{box-sizing:border-box}
        body{font-family:Tahoma,Arial,sans-serif;margin:0;padding:0;max-width:100%;direction:rtl;background:#f9f9f9}
        header,section,footer{padding:1rem;max-width:100%}
        header{background:#4caf50;color:#fff;text-align:center;font-size:1.5rem}
        #form{display:flex;gap:.5rem;flex-wrap:wrap}
        #itemInput{flex:1;padding:.5rem;font-size:1rem;border:1px solid #ccc;border-radius:4px;max-width:100%}
        #addBtn{padding:.5rem 1rem;background:#4caf50;color:#fff;border:none;border-radius:4px;cursor:pointer}
        #list{list-style:none;margin:0;padding:0}
        #list li{background:#fff;margin:.5rem 0;padding:.5rem;border:1px solid #ddd;border-radius:4px;display:flex;flex-direction:column}
        .item-text{margin-bottom:.5rem}
        .actions{display:flex;gap:.5rem}
        .actions button{padding:.3rem .6rem;background:#e91e63;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:.9rem}
        .error{color:#d32f2f;font-size:.9rem;margin-top:.5rem}
        .math{direction:ltr}
        footer{font-size:.8rem;color:#666;text-align:center}
    </style>
</head>
<body>
    <header>لیست خرید</header>
    <section id="form">
        <input id="itemInput" type="text" placeholder="نام کالا">
        <button id="addBtn">اضافه کنید</button>
    </section>
    <div class="error" id="errorMsg"></div>
    <ul id="list"></ul>
    <footer>© 2026 برنامه‌نویس</footer>

    <script>
        // دریافت لیست از localStorage
        function getItems(){ 
            const data = localStorage.getItem('shoppingList');
            return data ? JSON.parse(data) : [];
        }
        // ذخیره لیست در localStorage
        function saveItems(arr){ 
            localStorage.setItem('shoppingList', JSON.stringify(arr));
        }
        // رندر لیست
        function render(){
            const listEl = document.getElementById('list');
            listEl.textContent = '';
            const items = getItems();
            items.forEach(item => {
                const li = document.createElement('li');

                const txt = document.createElement('div');
                txt.className = 'item-text';
                txt.textContent = item.name;
                li.appendChild(txt);

                const actions = document.createElement('div');
                actions.className = 'actions';

                const editBtn = document.createElement('button');
                editBtn.textContent = 'ویرایش';
                editBtn.onclick = () => editItem(item.id);
                actions.appendChild(editBtn);

                const delBtn = document.createElement('button');
                delBtn.textContent = '✖ حذف';
                delBtn.onclick = () => deleteItem(item.id);
                actions.appendChild(delBtn);

                li.appendChild(actions);
                listEl.appendChild(li);
            });
        }
        // افزودن آیتم
        function addItem(){
            const input = document.getElementById('itemInput');
            const name = input.value.trim();
            const err = document.getElementById('errorMsg');
            err.textContent = '';
            if(!name){
                err.textContent = 'نام کالا نمی‌تواند خالی باشد';
                return;
            }
            const items = getItems();
            const id = Date.now().toString();
            items.push({id, name});
            saveItems(items);
            input.value = '';
            render();
        }
        // حذف آیتم
        function deleteItem(id){
            const items = getItems().filter(it => it.id !== id);
            saveItems(items);
            render();
        }
        // ویرایش آیتم
        function editItem(id){
            const items = getItems();
            const item = items.find(it => it.id === id);
            const newName = prompt('نام جدید را وارد کنید', item.name);
            const err = document.getElementById('errorMsg');
            err.textContent = '';
            if(newName === null) return; // لغو
            if(!newName.trim()){
                err.textContent = 'نام جدید معتبر نیست';
                return;
            }
            item.name = newName.trim();
            saveItems(items);
            render();
        }
        // رویداد افزودن
        document.getElementById('addBtn').addEventListener('click', addItem);
        // بارگذاری اولیه
        window.addEventListener('load', render);
    </script>
</body>
</html>
```
