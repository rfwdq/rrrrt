<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#000000">
    <title>BookReader</title>
    <style>
        *{margin:0;padding:0;box-sizing:border-box}
        body{font-family:Arial, sans-serif;background:#000;color:#fff;height:100vh;overflow:hidden}
        .app{display:flex;flex-direction:column;height:100%}
        .header{height:50px;background:#111;display:flex;align-items:center;justify-content:space-between;padding:0 15px}
        .title{font-size:18px;font-weight:bold}
        .btn{width:35px;height:35px;background:#222;border:none;color:#fff;border-radius:50%;cursor:pointer}
        .content{flex:1;overflow-y:auto;padding:15px}
        .book-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:15px}
        .book-card{background:#111;padding:15px;border-radius:10px;cursor:pointer}
        .book-title{font-size:14px;margin-bottom:5px}
        .book-author{font-size:12px;color:#888}
        .reader{position:fixed;top:0;left:0;right:0;bottom:0;background:#000;display:none;flex-direction:column}
        .reader-header{background:#111;height:50px;display:flex;align-items:center;justify-content:space-between;padding:0 15px}
        .reader-text{flex:1;padding:20px;font-size:18px;line-height:1.6;overflow-y:auto}
        .controls{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#222;padding:10px;border-radius:25px;display:flex;gap:10px}
        .fab{position:fixed;bottom:70px;right:20px;width:50px;height:50px;background:#4CAF50;border:none;border-radius:50%;color:#fff;font-size:24px;cursor:pointer}
        .nav{position:fixed;bottom:0;left:0;right:0;height:60px;background:#111;display:flex;justify-content:space-around;align-items:center}
        .nav-item{background:none;border:none;color:#888;font-size:12px;cursor:pointer;padding:5px}
        .nav-item.active{color:#4CAF50}
        input[type="file"]{display:none}
        .modal{position:fixed;top:0;left:0;right:0;bottom:0;background:#000;display:none;align-items:center;justify-content:center}
        .modal-content{background:#111;padding:30px;border-radius:15px;text-align:center}
    </style>
</head>
<body>
    <div class="app" id="app">
        <div class="header">
            <div class="title">BookReader</div>
            <button class="btn" onclick="showAdd()">+</button>
        </div>
        <div class="content">
            <div class="book-grid" id="books"></div>
        </div>
    </div>

    <div class="reader" id="reader">
        <div class="reader-header">
            <button class="btn" onclick="closeReader()">←</button>
            <div id="bookTitle">Книга</div>
            <button class="btn" onclick="toggleControls()">⚙</button>
        </div>
        <div class="reader-text" id="readerText">
            <h1>Глава 1</h1>
            <p>Это демонстрационный текст. В реальной версии здесь будет содержимое вашей книги.</p>
            <p>Используйте свайпы влево/вправо для листания страниц.</p>
            <p>Тап по центру экрана показывает/скрывает меню.</p>
        </div>
        <div class="controls" id="controls">
            <button class="btn" onclick="changeFont(-1)">A-</button>
            <button class="btn" onclick="changeTheme()">☀</button>
            <button class="btn" onclick="changeFont(1)">A+</button>
        </div>
    </div>

    <div class="nav">
        <button class="nav-item active" onclick="filterBooks('all')">📚 Все</button>
        <button class="nav-item" onclick="filterBooks('reading')">👁 Читаю</button>
        <button class="nav-item" onclick="filterBooks('done')">✓ Прочитано</button>
        <button class="nav-item" onclick="showSettings()">⚙ Настройки</button>
    </div>

    <input type="file" id="fileInput" accept=".txt,.pdf,.epub" onchange="addBook(event)">

    <div class="modal" id="addModal">
        <div class="modal-content">
            <h3>Добавить книгу</h3>
            <p>Выберите файл книги</p>
            <button class="btn" onclick="document.getElementById('fileInput').click()">Выбрать файл</button>
            <button class="btn" onclick="closeAdd()">Отмена</button>
        </div>
    </div>

    <script>
        // Data
        let books = [
            {id: 1, title: "1984", author: "Оруэлл", progress: 75, status: "reading"},
            {id: 2, title: "Мастер и Маргарита", author: "Булгаков", progress: 100, status: "done"},
            {id: 3, title: "Преступление и наказание", author: "Достоевский", progress: 30, status: "reading"}
        ];
        let currentFont = 18;
        let isDark = true;

        // Render books
        function renderBooks() {
            const container = document.getElementById('books');
            container.innerHTML = books.map(book => `
                <div class="book-card" onclick="openReader('${book.title}', '${book.author}')">
                    <div class="book-title">${book.title}</div>
                    <div class="book-author">${book.author}</div>
                    <div style="margin-top:10px;font-size:12px">Прогресс: ${book.progress}%</div>
                </div>
            `).join('');
        }

        // Reader functions
        function openReader(title, author) {
            document.getElementById('bookTitle').textContent = title;
            document.getElementById('reader').style.display = 'flex';
            document.getElementById('app').style.display = 'none';
        }

        function closeReader() {
            document.getElementById('reader').style.display = 'none';
            document.getElementById('app').style.display = 'flex';
        }

        function changeFont(delta) {
            currentFont = Math.max(14, Math.min(24, currentFont + delta));
            document.getElementById('readerText').style.fontSize = currentFont + 'px';
        }

        function changeTheme() {
            isDark = !isDark;
            document.body.style.background = isDark ? '#000' : '#fff';
            document.body.style.color = isDark ? '#fff' : '#000';
        }

        function toggleControls() {
            const controls = document.getElementById('controls');
            controls.style.display = controls.style.display === 'none' ? 'flex' : 'none';
        }

        // Book management
        function showAdd() {
            document.getElementById('addModal').style.display = 'flex';
        }

        function closeAdd() {
            document.getElementById('addModal').style.display = 'none';
        }

        function addBook(event) {
            const file = event.target.files[0];
            if (file) {
                const newBook = {
                    id: Date.now(),
                    title: file.name.replace(/\.[^/.]+$/, ""),
                    author: "Неизвестный автор",
                    progress: 0,
                    status: "reading"
                };
                books.unshift(newBook);
                renderBooks();
                closeAdd();
                alert('Книга добавлена!');
            }
        }

        function filterBooks(status) {
            document.querySelectorAll('.nav-item').forEach(item => item.classList.remove('active'));
            event.target.classList.add('active');
            
            const filtered = status === 'all' ? books : books.filter(book => 
                status === 'reading' ? book.status === 'reading' : book.status === 'done'
            );
            
            const container = document.getElementById('books');
            container.innerHTML = filtered.map(book => `
                <div class="book-card" onclick="openReader('${book.title}', '${book.author}')">
                    <div class="book-title">${book.title}</div>
                    <div class="book-author">${book.author}</div>
                    <div style="margin-top:10px;font-size:12px">Прогресс: ${book.progress}%</div>
                </div>
            `).join('');
        }

        function showSettings() {
            alert('Настройки: тема, шрифт, и т.д. - можно добавить позже');
        }

        // Swipe gestures
        let touchStartX = 0;
        document.addEventListener('touchstart', e => {
            touchStartX = e.touches[0].clientX;
        });

        document.addEventListener('touchend', e => {
            const touchEndX = e.changedTouches[0].clientX;
            const diff = touchStartX - touchEndX;
            
            if (Math.abs(diff) > 50) {
                if (diff > 0) {
                    // Swipe left - next page
                    console.log('Next page');
                } else {
                    // Swipe right - prev page
                    console.log('Prev page');
                }
            }
        });

        // Initialize
        renderBooks();
    </script>
</body>
</html>
