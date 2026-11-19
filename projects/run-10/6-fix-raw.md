```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <title>لیست خرید</title>
    <style>
        *{box-sizing:border-box}
        body{margin:0;padding:0;max-width:100%;font-family:Tahoma,Arial,sans-serif;direction:rtl;background:#f9f9f9}
        header,section,footer{padding:1rem;max-width:100%}
        header{background:#4caf50;color:#fff;text-align:center;font-size:1.5rem}
        #form{display:flex;gap:.5rem;flex-wrap:wrap}
        #itemInput{flex:1;padding:.5rem;font-size:1rem;border:1px solid #ccc;border-radius:4px;max-width:100%}
        #addBtn{padding:.5rem 1rem;background:#4caf50;color:#fff;border:none;border-radius:4px;cursor:pointer}
        .error{color:#d32f2f;font-size:.9rem;margin-top:.5rem}
        #list{list-style:none;margin:0;padding:0}
        #list li{background:#fff;margin:.5rem 0;padding:.5rem;border:1px solid #ddd;border-radius:4px;display:flex;flex-direction:column}
        .item-text{margin-bottom:.5rem}
        .actions{display:flex;gap:.5rem}
        .actions button{padding:.3rem .6rem;background:#e91e63;color:#fff;border:none;border-radius:4px;cursor:pointer;font-size:.9rem}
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
        const STORAGE_KEY = 'shoppingList';

        function getItems(){
            const data = localStorage.getItem(STORAGE_KEY);
            return data ? JSON.parse(data) : [];
        }
        function saveItems(arr){
            localStorage.setItem(STORAGE_KEY, JSON.stringify(arr));
        }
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
                editBtn.onclick = () => startEdit(item.id, txt, editBtn);
                actions.appendChild(editBtn);

                const delBtn = document.createElement('button');
                delBtn.textContent = '✖ حذف';
                delBtn.onclick = () => deleteItem(item.id);
                actions.appendChild(delBtn);

                li.appendChild(actions);
                listEl.appendChild(li);
            });
        }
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
            items.push({id: Date.now().toString(), name});
            saveItems(items);
            input.value = '';
            render();
        }
        function deleteItem(id){
            const items = getItems().filter(it => it.id !== id);
            saveItems(items);
            render();
        }
        function startEdit(id, textDiv, editBtn){
            const items = getItems();
            const item = items.find(it => it.id === id);
            const err = document.getElementById('errorMsg');
            err.textContent = '';

            // replace text with input
            const input = document.createElement('input');
            input.type = 'text';
            input.value = item.name;
            input.style.flex = '1';
            input.style.padding = '.4rem';
            input.style.fontSize = '1rem';
            input.style.border = '1px solid #ccc';
            input.style.borderRadius = '4px';

            const saveBtn = document.createElement('button');
            saveBtn.textContent = 'ذخیره';
            saveBtn.style.background = '#4caf50';
            saveBtn.onclick = () => {
                const newName = input.value.trim();
                if(!newName){
                    err.textContent = 'نام جدید معتبر نیست';
                    return;
                }
                item.name = newName;
                saveItems(items);
                render();
            };

            const cancelBtn = document.createElement('button');
            cancelBtn.textContent = 'لغو';
            cancelBtn.style.background = '#777';
            cancelBtn.onclick = render;

            // clear and append
            const parent = textDiv.parentNode;
            parent.replaceChild(input, textDiv);
            editBtn.parentNode.appendChild(saveBtn);
            editBtn.parentNode.appendChild(cancelBtn);
            editBtn.remove();
        }
        document.getElementById('addBtn').addEventListener('click', addItem);
        window.addEventListener('load', render);
    </script>
</body>
</html>
```
