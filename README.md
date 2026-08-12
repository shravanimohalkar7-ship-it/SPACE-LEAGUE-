# SPACE-LEAGUE-
It is an amazing and interesting game which triggers yourself to build better 
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Flappy Spaceship</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-user-select: none;
            touch-action: manipulation;
        }

        body {
            background-color: #05050d;
            color: #ffffff;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow: hidden;
        }

        #game-container {
            position: relative;
            width: 100vw;
            height: 100vh;
            max-width: 480px;
            max-height: 850px;
            box-shadow: 0 0 30px rgba(0, 240, 255, 0.2);
            border-radius: 12px;
            overflow: hidden;
            background: #090a16;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        .ui-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: rgba(9, 10, 22, 0.85);
            backdrop-filter: blur(6px);
            z-index: 10;
            opacity: 1;
            transition: opacity 0.3s ease;
        }

        .hidden {
            display: none !important;
        }

        h1 {
            font-size: 2.5rem;
            color: #00f0ff;
            text-shadow: 0 0 15px #00f0ff, 0 0 30px #ff007f;
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 2px;
            text-align: center;
        }

        .score-board {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(0, 240, 255, 0.3);
            border-radius: 12px;
            padding: 20px 30px;
            margin: 20px 0;
            text-align: center;
            min-width: 220px;
            box-shadow: inset 0 0 15px rgba(0, 240, 255, 0.1);
        }

        .score-item {
            margin: 10px 0;
            font-size: 1.2rem;
            color: #b8c0e0;
        }

        .score-value {
            font-size: 1.8rem;
            font-weight: bold;
            color: #ff007f;
            text-shadow: 0 0 10px #ff007f;
        }

        .btn {
            background: linear-gradient(135deg, #ff007f, #7928ca);
            color: #ffffff;
            border: none;
            padding: 14px 32px;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(255, 0, 127, 0.5);
            transition: transform 0.1s ease, box-shadow 0.2s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
            outline: none;
        }

        .btn:active {
            transform: scale(0.95);
            box-shadow: 0 0 5px rgba(255, 0, 127, 0.5);
        }

        .instruction {
            color: #7b88a8;
            font-size: 0.9rem;
            margin-top: 25px;
            text-align: center;
            animation: pulse 1.5s infinite alternate;
        }

        @keyframes pulse {
            0% { opacity: 0.5; }
            100% { opacity: 1; }
        }
    </style>
</head>
<body>

    <div id="game-container">
        <canvas id="gameCanvas"></canvas>

        <!-- Start Screen -->
        <div id="start-screen" class="ui-overlay">
            <h1>Flappy<br>Spaceship</h1>
            <div class="score-board">
                <div class="score-item">Best Score</div>
                <div id="start-high-score" class="score-value">0</div>
            </div>
            <button id="start-btn" class="btn">Launch Game</button>
            <div class="instruction">Tap screen or press Space to Boost</div>
        </div>

        <!-- Game Over Screen -->
        <div id="game-over-screen" class="ui-overlay hidden">
            <h1>Game Over</h1>
            <div class="score-board">
                <div class="score-item">Score: <span id="final-score" class="score-value">0</span></div>
                <div class="score-item" style="margin-top: 15px;">Best Score: <span id="final-high-score" class="score-value">0</span></div>
            </div>
            <button id="restart-btn" class="btn">Re-Launch</button>
        </div>
    </div>

    <script>
        // --- Canvas & Core Initialization ---
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const container = document.getElementById('game-container');

        const startScreen = document.getElementById('start-screen');
        const gameOverScreen = document.getElementById('game-over-screen');
        const startBtn = document.getElementById('start-btn');
        const restartBtn = document.getElementById('restart-btn');

        const startHighScoreDisplay = document.getElementById('start-high-score');
        const finalScoreDisplay = document.getElementById('final-score');
        const finalHighScoreDisplay = document.getElementById('final-high-score');

        // Responsive Resizing Logic
        let width = 0;
        let height = 0;

        function resize() {
            width = container.clientWidth;
            height = container.clientHeight;
            canvas.width = width;
            canvas.height = height;
        }
        window.addEventListener('resize', resize);
        resize();

        // --- Game Variables & Tuning ---
        let gameState = 'START'; // 'START', 'PLAYING', 'GAMEOVER'
        let frameCount = 0;
        let score = 0;
        let highScore = parseInt(localStorage.getItem('flappy_ship_highscore') || '0', 10);

        // Base Speeds
        const BASE_PIPE_SPEED = 2.8;
        let currentPipeSpeed = BASE_PIPE_SPEED;
        const PIPE_SPAWN_INTERVAL = 110; // Frames between pipe spawns
        const PIPE_GAP = 180; // Vertical space between obstacles

        // --- Game Entities ---
        const ship = {
            x: 70,
            y: 0,
            width: 38,
            height: 24,
            velocity: 0,
            gravity: 0.38,
            boostForce: -6.8,
            rotation: 0,
            particles: [],

            reset() {
                this.y = height / 2;
                this.velocity = 0;
                this.rotation = 0;
                this.particles = [];
            },

            boost() {
                this.velocity = this.boostForce;
                // Add boost flame particles
                for (let i = 0; i < 6; i++) {
                    this.particles.push({
                        x: this.x - 10,
                        y: this.y + (Math.random() * 10 - 5),
                        vx: -(Math.random() * 4 + 2),
                        vy: Math.random() * 2 - 1,
                        size: Math.random() * 5 + 3,
                        color: Math.random() > 0.5 ? '#00f0ff' : '#ff007f',
                        life: 1
                    });
                }
            },

            update() {
                this.velocity += this.gravity;
                this.y += this.velocity;

                // Rotation calculation based on vertical speed
                this.rotation = Math.min(Math.PI / 4, Math.max(-Math.PI / 6, this.velocity * 0.08));

                // Bounds checking
                if (this.y - this.height / 2 < 0) {
                    this.y = this.height / 2;
                    this.velocity = 0;
                }

                // Particle update
                for (let i = this.particles.length - 1; i >= 0; i--) {
                    let p = this.particles[i];
                    p.x += p.vx;
                    p.y += p.vy;
                    p.life -= 0.05;
                    if (p.life <= 0) this.particles.splice(i, 1);
                }
            },

            draw() {
                // Draw particles first
                this.particles.forEach(p => {
                    ctx.save();
                    ctx.globalAlpha = p.life;
                    ctx.fillStyle = p.color;
                    ctx.shadowBlur = 10;
                    ctx.shadowColor = p.color;
                    ctx.beginPath();
                    ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.restore();
                });

                ctx.save();
                ctx.translate(this.x, this.y);
                ctx.rotate(this.rotation);

                // Spaceship Body (Vector Art Cyberpunk Ship)
                // Main Hull
                ctx.fillStyle = '#1e1f38';
                ctx.strokeStyle = '#00f0ff';
                ctx.lineWidth = 2;

                ctx.beginPath();
                ctx.moveTo(18, 0);
                ctx.lineTo(-12, -12);
                ctx.lineTo(-18, -6);
                ctx.lineTo(-12, 0);
                ctx.lineTo(-18, 6);
                ctx.lineTo(-12, 12);
                ctx.closePath();
                ctx.fill();
                ctx.stroke();

                // Cockpit Glass
                ctx.fillStyle = '#ff007f';
                ctx.shadowBlur = 8;
                ctx.shadowColor = '#ff007f';
                ctx.beginPath();
                ctx.ellipse(2, -2, 6, 4, Math.PI / 6, 0, Math.PI * 2);
                ctx.fill();

                // Thruster Glow
                ctx.fillStyle = '#00f0ff';
                ctx.shadowBlur = 10;
                ctx.shadowColor = '#00f0ff';
                ctx.beginPath();
                ctx.rect(-18, -4, 4, 8);
                ctx.fill();

                ctx.restore();
            }
        };

        // Starfield Background
        let stars = [];
        function initStars() {
            stars = [];
            for (let i = 0; i < 60; i++) {
                stars.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    size: Math.random() * 2 + 0.5,
                    speed: Math.random() * 0.8 + 0.2,
                    alpha: Math.random()
                });
            }
        }

        function updateAndDrawStars() {
            ctx.fillStyle = '#ffffff';
            stars.forEach(star => {
                star.x -= star.speed;
                if (star.x < 0) star.x = width;

                ctx.save();
                ctx.globalAlpha = star.alpha;
                ctx.beginPath();
                ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            });
        }

        // Obstacles (Sci-Fi Laser Pillars)
        let pipes = [];

        function spawnPipe() {
            const minHeight = 60;
            const maxHeight = height - PIPE_GAP - minHeight;
            const topHeight = Math.floor(Math.random() * (maxHeight - minHeight + 1)) + minHeight;

            pipes.push({
                x: width,
                topHeight: topHeight,
                bottomY: topHeight + PIPE_GAP,
                width: 52,
                passed: false
            });
        }

        function updateAndDrawPipes() {
            for (let i = pipes.length - 1; i >= 0; i--) {
                let p = pipes[i];
                p.x -= currentPipeSpeed;

                // Draw Top Pillar
                drawPillar(p.x, 0, p.width, p.topHeight, true);
                // Draw Bottom Pillar
                drawPillar(p.x, p.bottomY, p.width, height - p.bottomY, false);

                // Check scoring
                if (!p.passed && p.x + p.width < ship.x) {
                    p.passed = true;
                    score++;
                    calculateSpeed();
                }

                // Remove offscreen
                if (p.x + p.width < 0) {
                    pipes.splice(i, 1);
                }
            }
        }

        function drawPillar(x, y, w, h, isTop) {
            ctx.save();
            // Mechanical Pillar Body
            let grad = ctx.createLinearGradient(x, 0, x + w, 0);
            grad.addColorStop(0, '#101428');
            grad.addColorStop(0.5, '#22294a');
            grad.addColorStop(1, '#101428');

            ctx.fillStyle = grad;
            ctx.fillRect(x, y, w, h);

            // Neon Borders
            ctx.strokeStyle = '#00f0ff';
            ctx.lineWidth = 2;
            ctx.shadowBlur = 8;
            ctx.shadowColor = '#00f0ff';
            ctx.strokeRect(x, y, w, h);

            // Pillar Cap / Emitter
            const capHeight = 16;
            const capY = isTop ? y + h - capHeight : y;
            ctx.fillStyle = '#ff007f';
            ctx.shadowColor = '#ff007f';
            ctx.fillRect(x - 3, capY, w + 6, capHeight);

            // Internal Energy Line
            ctx.strokeStyle = '#ff007f';
            ctx.lineWidth = 1;
            ctx.beginPath();
            ctx.moveTo(x + w / 2, y);
            ctx.lineTo(x + w / 2, y + h);
            ctx.stroke();

            ctx.restore();
        }

        // Speed Progression (Increase speed by 5% every 10 points)
        function calculateSpeed() {
            const tiers = Math.floor(score / 10);
            currentPipeSpeed = BASE_PIPE_SPEED * Math.pow(1.05, tiers);
        }

        // --- Collision Detection ---
        function checkCollisions() {
            // Floor / Ceiling check
            if (ship.y + ship.height / 2 >= height) {
                triggerGameOver();
                return;
            }

            // Pillar Check
            for (let p of pipes) {
                // AABB Collision with dynamic margin for player fairness
                const pad = 5;
                const shipLeft = ship.x - ship.width / 2 + pad;
                const shipRight = ship.x + ship.width / 2 - pad;
                const shipTop = ship.y - ship.height / 2 + pad;
                const shipBottom = ship.y + ship.height / 2 - pad;

                if (shipRight > p.x && shipLeft < p.x + p.width) {
                    if (shipTop < p.topHeight || shipBottom > p.bottomY) {
                        triggerGameOver();
                        return;
                    }
                }
            }
        }

        // Score Counter UI on Canvas
        function drawHUD() {
            if (gameState === 'PLAYING') {
                ctx.save();
                ctx.fillStyle = '#ffffff';
                ctx.font = '700 32px "Segoe UI", sans-serif';
                ctx.textAlign = 'center';
                ctx.shadowBlur = 12;
                ctx.shadowColor = '#00f0ff';
                ctx.fillText(score, width / 2, 60);
                ctx.restore();
            }
        }

        // --- Game Control Handlers ---
        function handleInput(e) {
            if (e.type === 'keydown' && e.code !== 'Space' && e.code !== 'ArrowUp') return;
            if (e.type === 'touchstart') e.preventDefault();

            if (gameState === 'PLAYING') {
                ship.boost();
            }
        }

        function startGame() {
            gameState = 'PLAYING';
            score = 0;
            currentPipeSpeed = BASE_PIPE_SPEED;
            pipes = [];
            frameCount = 0;
            ship.reset();

            startScreen.classList.add('hidden');
            gameOverScreen.classList.add('hidden');
        }

        function triggerGameOver() {
            gameState = 'GAMEOVER';

            // High Score Check
            if (score > highScore) {
                highScore = score;
                localStorage.setItem('flappy_ship_highscore', highScore);
            }

            finalScoreDisplay.textContent = score;
            finalHighScoreDisplay.textContent = highScore;
            gameOverScreen.classList.remove('hidden');
        }

        function updateUI() {
            startHighScoreDisplay.textContent = highScore;
        }

        // --- Event Listeners ---
        window.addEventListener('keydown', handleInput);
        canvas.addEventListener('touchstart', handleInput, { passive: false });
        canvas.addEventListener('mousedown', (e) => {
            if (e.button === 0) handleInput(e);
        });

        startBtn.addEventListener('click', startGame);
        restartBtn.addEventListener('click', startGame);

        // --- Main Game Loop ---
        function loop() {
            ctx.clearRect(0, 0, width, height);

            // Always render background
            updateAndDrawStars();

            if (gameState === 'PLAYING') {
                frameCount++;

                if (frameCount % PIPE_SPAWN_INTERVAL === 0) {
                    spawnPipe();
                }

                ship.update();
                updateAndDrawPipes();
                checkCollisions();
                ship.draw();
                drawHUD();
            } else if (gameState === 'START' || gameState === 'GAMEOVER') {
                // Floating effect on ship for main menu
                ship.y = height / 2 + Math.sin(Date.now() * 0.003) * 12;
                ship.draw();
            }

            requestAnimationFrame(loop);
        }

        // Boot
        initStars();
        ship.reset();
        updateUI();
        loop();
    </script>
</body>
</html>

```
