<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Mob Control Prototype</title>
    <style>
        body { margin: 0; overflow: hidden; background: #1a1a2e; touch-action: none; }
        canvas { display: block; }
        #ui {
            position: absolute; top: 10px; left: 10px;
            color: white; font-family: sans-serif; font-size: 18px;
            pointer-events: none; user-select: none;
        }
    </style>
</head>
<body>
    <div id="ui">
        Моб: <span id="mobCount">0</span> · HP: <span id="baseHp">100</span>
    </div>
    <canvas id="gameCanvas"></canvas>
    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const mobCountSpan = document.getElementById('mobCount');
        const baseHpSpan = document.getElementById('baseHp');

        // --- Адаптация под экран ---
        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            reposition();
        }
        window.addEventListener('resize', resize);

        // --- Состояние игры ---
        const state = {
            cannonX: null,   // null → при первом reposition() встанет в центр
            cannonY: 0,
            units: [],
            particles: [],
            gates: [],
            enemyBase: { x: 0, y: 0, hp: 100, maxHp: 100 },
            shotInterval: 80,
            shotAccumulator: 0,
            isFiring: false,
            time: 0
        };

        function reposition() {
            if (state.cannonX === null) {
                state.cannonX = canvas.width / 2;
            } else {
                state.cannonX = Math.min(Math.max(state.cannonX, 30), canvas.width - 30);
            }
            state.cannonY = canvas.height - 60;
            state.enemyBase.x = canvas.width / 2;
            state.enemyBase.y = 100;
            state.gates = [
                { x: canvas.width * 0.30, y: canvas.height * 0.45, width: 80, height: 20, multiplier: 2,  color: '#4CAF50' },
                { x: canvas.width * 0.70, y: canvas.height * 0.45, width: 80, height: 20, multiplier: 3,  color: '#2196F3' },
                { x: canvas.width * 0.50, y: canvas.height * 0.65, width: 80, height: 20, multiplier: -1, color: '#F44336' }
            ];
        }
        resize();

        // --- Управление (мышь) ---
        canvas.addEventListener('mousedown', (e) => {
            state.isFiring = true;
            state.cannonX = e.clientX;
            state.shotAccumulator = state.shotInterval;
        });
        canvas.addEventListener('mousemove', (e) => {
            if (state.isFiring) state.cannonX = e.clientX;
        });
        canvas.addEventListener('mouseup', () => state.isFiring = false);
        canvas.addEventListener('mouseleave', () => state.isFiring = false);

        // --- Управление (тач) ---
        canvas.addEventListener('touchstart', (e) => {
            e.preventDefault();
            state.isFiring = true;
            state.cannonX = e.touches[0].clientX;
            state.shotAccumulator = state.shotInterval;
        }, { passive: false });
        canvas.addEventListener('touchmove', (e) => {
            e.preventDefault();
            if (state.isFiring) state.cannonX = e.touches[0].clientX;
        }, { passive: false });
        canvas.addEventListener('touchend', (e) => {
            e.preventDefault();
            state.isFiring = false;
        }, { passive: false });
        canvas.addEventListener('touchcancel', () => state.isFiring = false);

        // --- Стрельба ---
        function shoot() {
            state.cannonX = Math.max(30, Math.min(canvas.width - 30, state.cannonX));
            state.units.push({
                x: state.cannonX,
                y: state.cannonY,
                vx: 0,
                vy: -8,
                radius: 8,
                color: '#64B5F6',
                alive: true
            });
        }

        // --- Эффект ворот ---
        function applyGateEffect(gate, unit) {
            const topEdge = gate.y - gate.height / 2;
            if (gate.multiplier > 1) {
                for (let k = 0; k < gate.multiplier - 1; k++) {
                    state.units.push({
                        x: unit.x + (Math.random() - 0.5) * 40,
                        y: topEdge - 5 - Math.random() * 10,
                        vx: (Math.random() - 0.5) * 2,
                        vy: -8 - Math.random() * 2,
                        radius: 6,
                        color: '#64B5F6',
                        alive: true
                    });
                }
                unit.y = topEdge - 1;
                createParticles(unit.x, topEdge, gate.color);
            } else if (gate.multiplier < 0) {
                unit.alive = false;
                createParticles(unit.x, gate.y, gate.color);
            }
        }

        // --- Обновление ---
        function update(dt) {
            const dtNorm = dt / 16.6667;
            state.time += dt;

            const base = state.enemyBase;

            // Движение босса по синусоиде — чем меньше HP, тем быстрее и шире
            if (base.hp > 0) {
                const rage = 1 + (1 - base.hp / base.maxHp) * 1.5; // 1.0 → 2.5
                const swing = Math.sin(state.time * 0.001 * rage);
                const amplitude = (canvas.width / 2 - 60) * (0.6 + 0.08 * rage);
                base.x = canvas.width / 2 + swing * amplitude;
            }

            // Стрельба через аккумулятор
            if (state.isFiring) {
                state.shotAccumulator += dt;
                while (state.shotAccumulator >= state.shotInterval) {
                    state.shotAccumulator -= state.shotInterval;
                    shoot();
                }
            } else {
                state.shotAccumulator = 0;
            }

            // Юниты
            for (let i = 0; i < state.units.length; i++) {
                const u = state.units[i];
                if (!u.alive) continue;

                let prevY = u.y;
                u.x += u.vx * dtNorm;
                u.y += u.vy * dtNorm;

                // Ворота
                for (const gate of state.gates) {
                    if (!u.alive) break;
                    const topEdge = gate.y - gate.height / 2;
                    const inX = u.x > gate.x - gate.width / 2
                             && u.x < gate.x + gate.width / 2;
                    if (!inX) continue;
                    if (prevY >= topEdge && u.y < topEdge) {
                        applyGateEffect(gate, u);
                        prevY = u.y;
                    }
                }

                // База — только для живых
                if (u.alive
                    && u.x > base.x - 30 && u.x < base.x + 30
                    && u.y > base.y - 30 && u.y < base.y + 30) {
                    base.hp = Math.max(0, base.hp - 1);
                    u.alive = false;
                    createParticles(u.x, u.y, 'yellow');
                }

                if (u.y < -20) u.alive = false;
            }

            // Отложенная очистка
            for (let i = state.units.length - 1; i >= 0; i--) {
                if (!state.units[i].alive) state.units.splice(i, 1);
            }

            // Частицы
            for (let i = state.particles.length - 1; i >= 0; i--) {
                const p = state.particles[i];
                p.x += p.vx * dtNorm;
                p.y += p.vy * dtNorm;
                p.life -= 0.05 * dtNorm;
                if (p.life <= 0) state.particles.splice(i, 1);
            }

            // UI
            mobCountSpan.textContent = state.units.length;
            baseHpSpan.textContent = base.hp;
        }

        // --- Отрисовка ---
        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Фон
            ctx.fillStyle = '#2d2d44';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = '#3a3a5a';
            for (let i = 0; i < canvas.height; i += 40) {
                ctx.fillRect(canvas.width / 2 - 2, i, 4, 20);
            }

            // База (босс)
            const base = state.enemyBase;
            const hpRatio = base.hp / base.maxHp;
            const rage = 1 + (1 - hpRatio); // 1 → 2

            // Цвет — чем меньше HP, тем краснее
            const r = 200 + Math.floor(55 * (rage - 1));
            ctx.fillStyle = `rgb(${r}, 60, 60)`;
            ctx.fillRect(base.x - 30, base.y - 30, 60, 60);

            // Полоска здоровья
            ctx.fillStyle = '#555';
            ctx.fillRect(base.x - 40, base.y - 45, 80, 8);
            ctx.fillStyle = '#FFEB3B';
            ctx.fillRect(base.x - 40, base.y - 45, 80 * hpRatio, 8);

            // Глаза — смотрят в сторону движения (cos = производная sin)
            if (base.hp > 0) {
                const eyeSpeed = 1 + (1 - hpRatio) * 1.5;
                const eyeOffset = Math.cos(state.time * 0.001 * eyeSpeed) * 8;
                ctx.fillStyle = 'white';
                ctx.fillRect(base.x - 20 + eyeOffset, base.y - 15, 8, 8);
                ctx.fillRect(base.x + 12 + eyeOffset, base.y - 15, 8, 8);
            }

            // Ворота
            for (const gate of state.gates) {
                ctx.fillStyle = gate.color;
                ctx.fillRect(gate.x - gate.width / 2, gate.y - gate.height / 2,
                             gate.width, gate.height);
                ctx.fillStyle = 'white';
                ctx.font = 'bold 16px Arial';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                const text = gate.multiplier > 0 ? `x${gate.multiplier}` : `${gate.multiplier}`;
                ctx.fillText(text, gate.x, gate.y);
            }

            // Пушка
            ctx.fillStyle = '#90CAF9';
            ctx.beginPath();
            ctx.arc(state.cannonX, state.cannonY, 20, 0, Math.PI * 2);
            ctx.fill();
            ctx.fillStyle = '#64B5F6';
            ctx.fillRect(state.cannonX - 5, state.cannonY - 35, 10, 20);

            // Юниты
            for (const u of state.units) {
                ctx.fillStyle = u.color;
                ctx.beginPath();
                ctx.arc(u.x, u.y, u.radius, 0, Math.PI * 2);
                ctx.fill();
            }

            // Частицы
            for (const p of state.particles) {
                ctx.globalAlpha = p.life;
                ctx.fillStyle = p.color;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
                ctx.fill();
            }
            ctx.globalAlpha = 1;
        }

        function createParticles(x, y, color) {
            for (let i = 0; i < 8; i++) {
                state.particles.push({
                    x, y,
                    vx: (Math.random() - 0.5) * 4,
                    vy: (Math.random() - 0.5) * 4,
                    radius: Math.random() * 3 + 1,
                    color,
                    life: 1.0
                });
            }
        }

        // --- Игровой цикл с dt ---
        let lastTime = 0;
        function gameLoop(timestamp) {
            if (!lastTime) lastTime = timestamp;
            const dt = Math.min(timestamp - lastTime, 50);
            lastTime = timestamp;

            update(dt);
            draw();
            requestAnimationFrame(gameLoop);
        }
        requestAnimationFrame(gameLoop);
    </script>
</body>
</html>