<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Majestic Case Simulator</title>
    <!-- Подключение скрипта Telegram Mini App -->
    <script src="https://telegram.org"></script>
    <style>
        body {
            background-color: #121215;
            color: #ffffff;
            font-family: Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 0;
            padding: 20px;
            user-select: none;
        }
        .header {
            display: flex;
            justify-content: space-between;
            width: 100%;
            max-width: 600px;
            margin-bottom: 20px;
            background: #1c1c22;
            padding: 15px 20px;
            border-radius: 12px;
            box-sizing: border-box;
        }
        .balance { color: #e5194b; font-weight: bold; font-size: 18px; }
        
        /* Окно рулетки */
        .roulette-wrapper {
            position: relative;
            width: 100%;
            max-width: 600px;
            height: 140px;
            background: #1c1c22;
            border: 2px solid #2c2c35;
            border-radius: 12px;
            overflow: hidden;
            margin-bottom: 20px;
        }
        /* Красная линия по центру */
        .pointer {
            position: absolute;
            top: 0;
            left: 50%;
            width: 3px;
            height: 100%;
            background: #e5194b;
            transform: translateX(-50%);
            z-index: 10;
            box-shadow: 0 0 10px #e5194b;
        }
        .roulette-track {
            display: flex;
            height: 100%;
            align-items: center;
            transition: transform 5s cubic-bezier(0.15, 0.85, 0.25, 1);
        }
        .item-card {
            min-width: 120px;
            height: 110px;
            margin: 0 5px;
            background: #25252d;
            border-radius: 8px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 5px;
            box-sizing: border-box;
            border-bottom: 4px solid gray;
            font-size: 13px;
        }
        /* Цвета редкости */
        .common { border-color: #8e8e93; }
        .rare { border-color: #0a84ff; }
        .epic { border-color: #bf5af2; }
        .legendary { border-color: #ffd60a; background: #2f2a18; }

        button {
            background: #e5194b;
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 10px;
            cursor: pointer;
            transition: 0.2s;
        }
        button:disabled { background: #555; cursor: not-allowed; }
        button:hover:not(:disabled) { background: #ff2259; }

        .inventory {
            width: 100%;
            max-width: 600px;
            margin-top: 30px;
        }
        .inv-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(110px, 1fr));
            gap: 10px;
            margin-top: 10px;
        }
        .inv-item {
            background: #1c1c22;
            padding: 10px;
            border-radius: 8px;
            text-align: center;
            font-size: 12px;
            border-bottom: 3px solid gray;
        }
        .sell-btn {
            margin-top: 8px;
            padding: 4px 8px;
            font-size: 11px;
            background: #32d74b;
            color: #000;
        }
    </style>
</head>
<body>

    <div class="header">
        <div id="username">Игрок</div>
        <div class="balance"><span id="mc-count">1000</span> MC</div>
    </div>

    <div class="roulette-wrapper">
        <div class="pointer"></div>
        <div class="roulette-track" id="track"></div>
    </div>

    <button id="spin-btn" onclick="spin()">Открыть кейс (200 MC)</button>

    <div class="inventory">
        <h3>Ваш инвентарь:</h3>
        <div class="inv-grid" id="inv-grid"></div>
    </div>

    <script>
        // Инициализация Telegram Web App
        const tg = window.Telegram.WebApp;
        tg.expand();
        if (tg.initDataUnsafe && tg.initDataUnsafe.user) {
            document.getElementById('username').innerText = tg.initDataUnsafe.user.first_name;
        }

        // Настройка призов (Название, редкость, цена продажи, шанс в %)
        const items = [
            { name: "50 MC", rarity: "common", price: 50, chance: 45 },
            { name: "VIP Статус (7 дн.)", rarity: "rare", price: 150, chance: 25 },
            { name: "Одежда Gucci", rarity: "rare", price: 200, chance: 15 },
            { name: "BMW M5 F90", rarity: "epic", price: 800, chance: 10 },
            { name: "Bugatti Chiron", rarity: "legendary", price: 3000, chance: 5 }
        ];

        // Загрузка сохранения из памяти устройства
        let balance = parseInt(localStorage.getItem('mc_balance')) || 1000;
        let inventory = JSON.parse(localStorage.getItem('mc_inv')) || [];

        const track = document.getElementById('track');
        const spinBtn = document.getElementById('spin-btn');
        const CARD_WIDTH = 130; // 120px ширина + 10px отступы
        const WIN_INDEX = 35;   // На какой по счету карточке остановится рулетка

        function updateUI() {
            document.getElementById('mc-count').innerText = balance;
            localStorage.setItem('mc_balance', balance);
            localStorage.setItem('mc_inv', JSON.stringify(inventory));

            const grid = document.getElementById('inv-grid');
            grid.innerHTML = '';
            inventory.forEach((item, index) => {
                grid.innerHTML += `
                    <div class="inv-item ${item.rarity}">
                        <div>${item.name}</div>
                        <button class="sell-btn" onclick="sellItem(${index})">Продать (${item.price} MC)</button>
                    </div>
                `;
            });
        }

        // Выбор случайного предмета по шансам
        function getRandomItem() {
            const rand = Math.random() * 100;
            let sum = 0;
            for (let item of items) {
                sum += item.chance;
                if (rand <= sum) return item;
            }
            return items[0];
        }

        function spin() {
            if (balance < 200) {
                alert("Недостаточно Majestic Coins! Продайте предметы из инвентаря.");
                return;
            }

            balance -= 200;
            updateUI();
            spinBtn.disabled = true;

            // Сброс позиции ленты без анимации
            track.style.transition = 'none';
            track.style.transform = 'translateX(0px)';
            track.innerHTML = '';

            const winItem = getRandomItem();

            // Генерация 45 карточек для прокрутки
            for (let i = 0; i < 45; i++) {
                const currentItem = (i === WIN_INDEX) ? winItem : getRandomItem();
                track.innerHTML += `<div class="item-card ${currentItem.rarity}">${currentItem.name}</div>`;
            }

            // Расчет сдвига так, чтобы выигрышная карточка встала ровно по центру
            const wrapperWidth = document.querySelector('.roulette-wrapper').offsetWidth;
            const randomOffset = Math.floor(Math.random() * 60) - 30; // Небольшой случайный сдвиг внутри карточки
            const targetX = (WIN_INDEX * CARD_WIDTH) - (wrapperWidth / 2) + (CARD_WIDTH / 2) + randomOffset;

            // Запуск плавной анимации через 50 мс
            setTimeout(() => {
                track.style.transition = 'transform 5s cubic-bezier(0.15, 0.85, 0.25, 1)';
                track.style.transform = `translateX(-${targetX}px)`;
            }, 50);

            // Действие после остановки (через 5.1 сек)
            setTimeout(() => {
                inventory.push(winItem);
                updateUI();
                spinBtn.disabled = false;
            }, 5100);
        }

        function sellItem(index) {
            balance += inventory[index].price;
            inventory.splice(index, 1);
            updateUI();
        }

        // Начальная отрисовка
        updateUI();
    </script>
</body>
</html>
