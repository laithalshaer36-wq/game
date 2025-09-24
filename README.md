# game[New Text Document.html](https://github.com/user-attachments/files/22523872/New.Text.Document.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>صياد الكنوز</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            overflow: hidden;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .game-container {
            position: relative;
            width: 400px;
            height: 600px;
            background: linear-gradient(180deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            border: 3px solid #ffd700;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .game-header {
            background: rgba(0,0,0,0.7);
            padding: 15px;
            text-align: center;
            border-bottom: 2px solid #ffd700;
        }

        .score {
            font-size: 20px;
            font-weight: bold;
            color: #ffd700;
        }

        .game-area {
            position: relative;
            width: 100%;
            height: 540px;
            overflow: hidden;
        }

        .player {
            position: absolute;
            width: 40px;
            height: 40px;
            background: #ff6b6b;
            border-radius: 50%;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            transition: left 0.1s ease;
            box-shadow: 0 0 15px #ff6b6b;
            border: 3px solid #fff;
        }

        .treasure {
            position: absolute;
            width: 25px;
            height: 25px;
            background: #ffd700;
            border-radius: 50%;
            box-shadow: 0 0 10px #ffd700;
            border: 2px solid #fff;
        }

        .obstacle {
            position: absolute;
            width: 30px;
            height: 30px;
            background: #dc143c;
            border-radius: 4px;
            box-shadow: 0 0 10px #dc143c;
            border: 2px solid #fff;
        }

        .start-screen, .game-over-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.9);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            z-index: 100;
        }

        .game-title {
            font-size: 28px;
            color: #ffd700;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .instructions {
            font-size: 16px;
            margin: 20px;
            line-height: 1.5;
            color: #ccc;
        }

        .btn {
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            color: #000;
            border: none;
            padding: 15px 30px;
            font-size: 18px;
            font-weight: bold;
            border-radius: 25px;
            cursor: pointer;
            margin: 10px;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(255,215,0,0.3);
        }

            .btn:hover {
                transform: translateY(-2px);
                box-shadow: 0 8px 20px rgba(255,215,0,0.4);
            }

        .final-score {
            font-size: 24px;
            color: #ffd700;
            margin: 20px 0;
        }

        @keyframes twinkle {
            0%, 100% {
                opacity: 1;
                transform: scale(1);
            }

            50% {
                opacity: 0.7;
                transform: scale(1.1);
            }
        }

        .treasure {
            animation: twinkle 1.5s infinite;
        }

        .controls {
            position: absolute;
            bottom: 10px;
            width: 100%;
            display: flex;
            justify-content: center;
            gap: 20px;
        }

        .control-btn {
            background: rgba(255,255,255,0.2);
            border: 2px solid #ffd700;
            color: #ffd700;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            font-size: 20px;
            font-weight: bold;
            cursor: pointer;
            touch-action: manipulation;
            user-select: none;
        }

            .control-btn:active {
                background: rgba(255,215,0,0.3);
            }
    </style>
</head>
<body>
    <div class="game-container">
        <div class="game-header">
            <div class="score">النقاط: <span id="score">0</span></div>
        </div>

        <div class="game-area" id="gameArea">
            <div class="player" id="player"></div>
        </div>

        <div class="controls">
            <button class="control-btn" id="leftBtn">←</button>
            <button class="control-btn" id="rightBtn">→</button>
        </div>

        <div class="start-screen" id="startScreen">
            <div class="game-title">🏴‍☠ صياد الكنوز 🏴‍☠</div>
            <div class="instructions">
                <p>🎯 اجمع الكنوز الذهبية واكسب النقاط</p>
                <p>⚠ تجنب العقبات الحمراء</p>
                <p>🎮 استخدم الأسهم أو الأزرار للحركة</p>
                <p>🏆 حاول تحقيق أعلى نقاط!</p>
            </div>
            <button class="btn" onclick="startGame()">ابدأ اللعب</button>
        </div>

        <div class="game-over-screen" id="gameOverScreen" style="display: none;">
            <div class="game-title">انتهت اللعبة!</div>
            <div class="final-score" id="finalScore">النقاط النهائية: 0</div>
            <button class="btn" onclick="restartGame()">العب مرة أخرى</button>
        </div>
    </div>

    <script>
        let gameState = {
            isPlaying: false,
            score: 0,
            player: { x: 200, speed: 8 },
            treasures: [],
            obstacles: [],
            gameSpeed: 2,
            spawnRate: 0.02
        };

        const gameArea = document.getElementById('gameArea');
        const player = document.getElementById('player');
        const scoreElement = document.getElementById('score');
        const startScreen = document.getElementById('startScreen');
        const gameOverScreen = document.getElementById('gameOverScreen');
        const finalScore = document.getElementById('finalScore');

        // التحكم بلوحة المفاتيح
        document.addEventListener('keydown', (e) => {
            if (!gameState.isPlaying) return;

            if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') {
                movePlayer(-1);
            } else if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
                movePlayer(1);
            }
        });

        // التحكم باللمس
        document.getElementById('leftBtn').addEventListener('touchstart', () => movePlayer(-1));
        document.getElementById('rightBtn').addEventListener('touchstart', () => movePlayer(1));
        document.getElementById('leftBtn').addEventListener('click', () => movePlayer(-1));
        document.getElementById('rightBtn').addEventListener('click', () => movePlayer(1));

        function movePlayer(direction) {
            gameState.player.x += direction * gameState.player.speed;
            gameState.player.x = Math.max(20, Math.min(360, gameState.player.x));
            player.style.left = gameState.player.x + 'px';
        }

        function createTreasure() {
            const treasure = document.createElement('div');
            treasure.className = 'treasure';
            treasure.style.left = Math.random() * 350 + 'px';
            treasure.style.top = '0px';
            gameArea.appendChild(treasure);

            gameState.treasures.push({
                element: treasure,
                x: parseInt(treasure.style.left),
                y: 0
            });
        }

        function createObstacle() {
            const obstacle = document.createElement('div');
            obstacle.className = 'obstacle';
            obstacle.style.left = Math.random() * 350 + 'px';
            obstacle.style.top = '0px';
            gameArea.appendChild(obstacle);

            gameState.obstacles.push({
                element: obstacle,
                x: parseInt(obstacle.style.left),
                y: 0
            });
        }

        function updateGame() {
            if (!gameState.isPlaying) return;

            // تحريك الكنوز
            gameState.treasures.forEach((treasure, index) => {
                treasure.y += gameState.gameSpeed;
                treasure.element.style.top = treasure.y + 'px';

                // التحقق من التصادم مع اللاعب
                if (Math.abs(treasure.x - gameState.player.x) < 30 &&
                    treasure.y > 480 && treasure.y < 520) {
                    gameState.score += 10;
                    scoreElement.textContent = gameState.score;
                    treasure.element.remove();
                    gameState.treasures.splice(index, 1);
                }

                // إزالة الكنوز التي خرجت من الشاشة
                if (treasure.y > 600) {
                    treasure.element.remove();
                    gameState.treasures.splice(index, 1);
                }
            });

            // تحريك العقبات
            gameState.obstacles.forEach((obstacle, index) => {
                obstacle.y += gameState.gameSpeed;
                obstacle.element.style.top = obstacle.y + 'px';

                // التحقق من التصادم مع اللاعب
                if (Math.abs(obstacle.x - gameState.player.x) < 35 &&
                    obstacle.y > 470 && obstacle.y < 520) {
                    gameOver();
                    return;
                }

                // إزالة العقبات التي خرجت من الشاشة
                if (obstacle.y > 600) {
                    obstacle.element.remove();
                    gameState.obstacles.splice(index, 1);
                }
            });

            // إنشاء كنوز وعقبات جديدة
            if (Math.random() < gameState.spawnRate) {
                if (Math.random() < 0.7) {
                    createTreasure();
                } else {
                    createObstacle();
                }
            }

            // زيادة سرعة اللعبة تدريجياً
            if (gameState.score > 0 && gameState.score % 100 === 0) {
                gameState.gameSpeed += 0.1;
                gameState.spawnRate += 0.001;
            }

            requestAnimationFrame(updateGame);
        }

        function startGame() {
            gameState.isPlaying = true;
            gameState.score = 0;
            gameState.player.x = 180;
            gameState.gameSpeed = 2;
            gameState.spawnRate = 0.02;
            gameState.treasures = [];
            gameState.obstacles = [];

            scoreElement.textContent = '0';
            player.style.left = '180px';
            startScreen.style.display = 'none';
            gameOverScreen.style.display = 'none';

            // تنظيف المنطقة
            document.querySelectorAll('.treasure, .obstacle').forEach(el => el.remove());

            updateGame();
        }

        function gameOver() {
            gameState.isPlaying = false;
            finalScore.textContent = النقاط النهائية: ${ gameState.score };
            gameOverScreen.style.display = 'flex';
        }

        function restartGame() {
            startGame();
        }

        // منع التمرير على الشاشات اللمسية
        document.addEventListener('touchmove', (e) => e.preventDefault(), { passive: false });
    </script>
</body>
</html>
