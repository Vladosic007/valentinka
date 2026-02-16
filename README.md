<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>С 14 Февраля, Юлия Владимировна!</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(145deg, #3b0a0a 0%, #7f1c1c 100%);
            font-family: 'Segoe UI', Roboto, system-ui, sans-serif;
            padding: 16px;
            position: relative;
            overflow-x: hidden;
        }

        /* Падающие сердечки (очень просто и красиво) */
        .floating-hearts {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .heart-emoji {
            position: absolute;
            font-size: 1.4rem;
            opacity: 0.6;
            user-select: none;
            animation: fall linear infinite;
            color: #ffb3b3;
            text-shadow: 0 0 5px rgba(255, 80, 80, 0.5);
        }

        @keyframes fall {
            0% { transform: translateY(-10vh) rotate(0deg); opacity: 0.8; }
            100% { transform: translateY(110vh) rotate(360deg); opacity: 0.2; }
        }

        /* Главная открытка */
        .card {
            background: rgba(255, 245, 240, 0.95);
            backdrop-filter: blur(5px);
            max-width: 560px;
            width: 100%;
            padding: 40px 30px 50px;
            border-radius: 60px 20px 60px 20px;
            box-shadow: 0 30px 50px rgba(0, 0, 0, 0.6), 0 0 0 4px #f9d9d9 inset, 0 0 0 8px #d64933 inset;
            text-align: center;
            position: relative;
            z-index: 10;
            transition: transform 0.3s ease;
            border: 2px solid #fff3e6;
        }

        .card:hover {
            transform: scale(1.01);
        }

        /* Декоративный конвертик */
        .card::before {
            content: "❤️";
            position: absolute;
            top: -25px;
            left: 30px;
            font-size: 48px;
            filter: drop-shadow(0 8px 8px #420c0c);
        }

        .card::after {
            content: "";
            position: absolute;
            bottom: 20px;
            right: 20px;
            width: 70px;
            height: 70px;
            background: radial-gradient(circle, #ffc5c5 0%, transparent 70%);
            border-radius: 50%;
            z-index: -1;
            opacity: 0.6;
        }

        h1 {
            font-size: 2.4rem;
            font-weight: 800;
            color: #a61c1c;
            text-shadow: 3px 3px 0 #ffc5c5;
            letter-spacing: 1px;
            margin-bottom: 8px;
            word-break: break-word;
        }

        .sub {
            font-size: 1.6rem;
            color: #c94b4b;
            margin-bottom: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 18px;
            background: #ffdbdb;
            padding: 8px 20px;
            border-radius: 60px;
            box-shadow: 0 6px 0 #a11f1f;
            color: #2c0a0a;
            font-weight: 600;
            border: 2px solid white;
        }

        .name {
            font-size: 3rem;
            font-weight: 900;
            background: linear-gradient(135deg, #b31e1e, #ec7e7e);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 4px 4px 0 #ffe2e2;
            margin: 10px 0 15px;
            line-height: 1.2;
        }

        .message-box {
            background: #fff0ed;
            padding: 30px 20px;
            border-radius: 100px 30px 100px 30px;
            margin: 25px 0;
            border: 3px dashed #e66969;
            box-shadow: 0 10px 0 #a14242;
        }

        .message-box p {
            font-size: 1.5rem;
            color: #3f1313;
            font-style: italic;
            font-weight: 500;
        }

        .message-box p:first-child {
            font-size: 2rem;
            margin-bottom: 10px;
        }

        .heart-row {
            font-size: 2.8rem;
            letter-spacing: 14px;
            margin: 20px 0 10px;
            filter: drop-shadow(0 6px 3px #d67272);
        }

        .footer-note {
            font-size: 1.5rem;
            background: #fed9d9;
            padding: 12px 18px;
            border-radius: 50px;
            display: inline-block;
            margin-top: 16px;
            border: 2px solid white;
            font-weight: 600;
            color: #810f0f;
            box-shadow: 0 5px 0 #ac2c2c;
        }

        .footer-note span {
            font-size: 2rem;
            margin-right: 8px;
        }

        .small-hearts {
            margin-top: 30px;
            color: #c54848;
            font-size: 2.2rem;
        }

        /* Адаптация под экраны */
        @media (max-width: 450px) {
            h1 { font-size: 2rem; }
            .name { font-size: 2.4rem; }
            .sub { font-size: 1.3rem; }
            .message-box p { font-size: 1.2rem; }
        }
    </style>
</head>
<body>

<!-- Небо из анимированных эмодзи-сердечек -->
<div class="floating-hearts" id="heartsContainer"></div>

<!-- Главная открытка -->
<div class="card">
    <h1>❤️ С Днём влюблённых! ❤️</h1>
    <div class="sub">
        <span>💌</span> Для самой прекрасной <span>💌</span>
    </div>

    <!-- Имя выделено крупно -->
    <div class="name">
        Юлия Владимировна
    </div>

    <!-- Красивое послание -->
    <div class="message-box">
        <p>💖 С 14 Февраля! 💖</p>
        <p>Вы — вдохновение и тепло.<br>Пусть сердце всегда поёт от счастья!</p>
    </div>

    <div class="heart-row">
        ❤️ 🤍 ❤️ 🤍 ❤️
    </div>

    <!-- Милая подпись -->
    <div class="footer-note">
        <span>🌸</span> С любовью и уважением <span>🌸</span>
    </div>

    <div class="small-hearts">
        ✨  💕  ✨  💞  ✨  💓  ✨
    </div>
</div>

<script>
    (function() {
        // Создадим падающие сердечки (просто эмодзи)
        const container = document.getElementById('heartsContainer');
        const heartSymbols = ['❤️', '🧡', '💛', '💚', '💙', '💜', '🤎', '🖤', '🤍', '💔', '❤️‍🔥', '💖', '💗', '💘', '💝', '💞', '💕', '💓'];
        const numberOfHearts = 45; // не слишком много, но атмосферно

        for (let i = 0; i < numberOfHearts; i++) {
            const heart = document.createElement('div');
            heart.className = 'heart-emoji';
            // Случайный символ из набора
            heart.textContent = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
            
            // Случайные координаты слева (0..100%)
            const left = Math.random() * 100;
            // Случайная длительность падения от 8 до 22 секунд (чтобы не быстро)
            const duration = 8 + Math.random() * 14;
            // Задержка начала анимации (чтобы не все сразу)
            const delay = Math.random() * 15;
            // Размер (немного варьируем)
            const size = 1 + Math.random() * 1.2;
            
            heart.style.left = left + '%';
            heart.style.animationDuration = duration + 's';
            heart.style.animationDelay = delay + 's';
            heart.style.fontSize = (0.9 + Math.random() * 1.6) + 'rem';
            heart.style.opacity = 0.3 + Math.random() * 0.5;
            
            container.appendChild(heart);
        }

        // Небольшой дополнительный штрих — изменяем положение сердечек при ресайзе (необязательно, но пусть)
        // Можно ничего не делать, оставляем как есть
    })();
</script>

<!-- Совсем маленький бонус: дополнительный ван-лав в консоль (никто не увидит, но приятно) -->
<script>
    console.log('%c❤️ Юлия Владимировна, с праздником! ❤️', 'color: #d44; font-size: 16px; font-weight: bold; background: #ffebee; padding: 6px; border-radius: 20px;');
</script>

</body>
</html>
