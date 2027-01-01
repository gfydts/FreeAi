<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Free AI на P106-100</title>
    <style>
        body {
            background-color: #0d1117;
            color: #c9d1d9;
            font-family: system-ui, -apple-system, sans-serif;
            max-width: 800px;
            margin: 40px auto;
            padding: 20px;
            line-height: 1.6;
        }
        .card {
            background: #161b22;
            border: 1px solid #30363d;
            border-radius: 12px;
            padding: 24px;
            white-space: pre-wrap;
        }
        h1 { color: #58a6ff; }
        .status { font-size: 13px; color: #8b949e; margin-bottom: 12px; }
    </style>
</head>
<body>
    <h1>🤖 Бесплатная нейросеть (NVIDIA P106-100)</h1>
    <div class="status">Страница автоматически проверяет новые ответы каждые 5 секунд...</div>
    <div class="card" id="output">Загрузка ответа от сервера...</div>

    <script>
        async function loadAIResponse() {
            try {
                // Читаем файл с ответом напрямую из репозитория (с защитой от кэша)
                const res = await fetch('https://githubusercontent.com' + Date.now());
                if (res.ok) {
                    const text = await res.text();
                    document.getElementById('output').textContent = text;
                } else {
                    document.getElementById('output').textContent = 'Пока нет ответов от нейросети.';
                }
            } catch (e) {
                document.getElementById('output').textContent = 'Ошибка загрузки данных.';
            }
        }
        loadAIResponse();
        setInterval(loadAIResponse, 5000); // Обновление каждые 5 секунд
    </script>
</body>
</html>
