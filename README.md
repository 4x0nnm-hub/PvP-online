# PvP-online
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Рыцарский Бой — Онлайн</title>
    <script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>
    <style>
        body { margin: 0; overflow: hidden; background: #000; font-family: 'Segoe UI', sans-serif; }
        canvas { display: block; width: 100vw; height: 100vh; }

        #start-screen {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.95);
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            z-index: 10;
        }
        .card {
            background: #1e140f; padding: 30px; border-radius: 15px;
            text-align: center; border: 2px solid #8b6e4a;
            box-shadow: 0 0 30px rgba(0,0,0,0.8);
            color: #fff; max-width: 90%; width: 320px;
        }
        h1 { margin: 0 0 15px 0; font-size: 22px; color: #cba980; text-transform: uppercase; }
        p { color: #aaa; margin-bottom: 12px; font-size: 13px; }
        #nickname-input {
            width: 100%; padding: 12px; margin-bottom: 15px;
            background: #332b26; color: #fff; border: 1px solid #5c422a;
            border-radius: 6px; font-size: 16px; outline: none; box-sizing: border-box;
        }
        .start-btn {
            width: 100%; padding: 12px; background: linear-gradient(to bottom, #cba980, #8b6e4a);
            color: #1a140f; border: none; border-radius: 6px;
            font-weight: bold; cursor: pointer; text-transform: uppercase;
        }
        #net-status { font-size: 12px; margin-top: 10px; color: #8f8; }
        #save-info { font-size: 12px; margin-top: 6px; color: #ffd700; }

        #controls {
            position: absolute; bottom: 40px; left: 40px; width: 120px; height: 120px;
            background: rgba(0,0,0,0.6); border-radius: 50%;
            border: 1px solid rgba(255,255,255,0.2); display: none;
        }
        #stick-knob {
            width: 40px; height: 40px; background: #fff; border-radius: 50%;
            position: absolute; left: 40px; top: 40px;
        }
        #attack-btn {
            position: absolute; bottom: 40px; right: 40px; width: 100px; height: 100px;
            background: radial-gradient(circle, #ff4136, #cc0000); color: white;
            border-radius: 50%; border: none; font-weight: bold; font-size: 16px; display: none;
        }
        #jump-btn {
            position: absolute; bottom: 160px; right: 55px; width: 80px; height: 80px;
            background: radial-gradient(circle, #2ecc80, #1a8a4a); color: white;
            border-radius: 50%; border: none; font-weight: bold; font-size: 15px; display: none;
        }
        #stats {
            position: absolute; top: 20px; left: 20px; color: white; display: none;
            background: rgba(0,0,0,0.5); padding: 10px 15px; border-radius: 8px;
            font-weight: bold; font-size: 14px;
        }
        #players-online {
            position: absolute; top: 20px; right: 20px; color: #9f9; display: none;
            background: rgba(0,0,0,0.5); padding: 8px 12px; border-radius: 8px;
            font-size: 13px;
        }
        #loot-msg {
            position: absolute; top: 30%; left: 50%; transform: translateX(-50%);
            color: #ffd700; font-weight: bold; font-size: 20px; opacity: 0;
            transition: opacity 0.3s; pointer-events: none; text-shadow: 0 2px 4px black;
            text-align: center; z-index: 15;
        }
        #gameover, #victory {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.9); display: none;
            flex-direction: column; align-items: center; justify-content: center;
            color: #fff; text-align: center; z-index: 20;
        }
        #victory { background: rgba(30, 20, 5, 0.92); }
        #victory h1 { color: #ffd700; font-size: 26px; }
    </style>
</head>
<body>

    <div id="start-screen">
        <div class="card">
            <h1>Рыцарский Бой</h1>
            <p>Мультиплеер: все игроки в одной комнате!<br>Сундуки дают золото — деревянные<br>и редкие золотые.<br><b style="color:#ffd700">Первый, кто соберёт 1000 золота, становится Властелином!</b></p>
            <input type="text" id="nickname-input" placeholder="Имя рыцаря" maxlength="10">
            <button class="start-btn" id="start-btn">В бой!</button>
            <div id="net-status">Подключение к серверу...</div>
            <div id="save-info"></div>
        </div>
    </div>

    <canvas id="game"></canvas>

    <div id="controls"><div id="stick-knob"></div></div>
    <button id="attack-btn">Удар</button>
    <button id="jump-btn">Прыг</button>
    <div id="stats">HP: 100<br>Золото: 0</div>
    <div id="players-online">Рыцарей онлайн: 1</div>
    <div id="loot-msg"></div>

    <div id="gameover">
        <h1>Рыцарь пал...</h1>
        <p id="final-stats"></p>
        <button class="start-btn" style="width:200px" id="restart-btn">Заново</button>
    </div>

    <div id="victory">
        <h1>Властелин золота!</h1>
        <p id="victory-text" style="font-size:16px;color:#ffd700"></p>
        <button class="start-btn" style="width:200px" id="again-btn">Играть снова</button>
    </div>

<script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');

    // ---------- МИР ----------
    const WORLD_WIDTH = 4000;
    const GROUND_Y = 0.7;
    const GRAVITY = 0.85;
    const JUMP_POWER = -14.5;
    const WIN_GOLD = 1000;             // цель: собрать 1000 золота и стать Властелином
    const CHEST_RESPAWN_FRAMES = 3600; // ~60 секунд при 60 fps
    const SKELETON_CHANCE = 0.8;       // 80% спавнов — скелеты, 20% — призраки
    const CHANNEL = 'knight-boy-server-v1';

    let gameRunning = false;
    let player, enemies, spawnTimer, nickname, isAttacking, attackCooldown, touchId, moveDir, swordDir;
    let camX = 0, gold = 0, killCount = 0;
    let facingLeft = false;

    function resize() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);

    // ---------- СОХРАНЕНИЯ (localStorage) ----------
    const SAVE_KEY = 'knight_save_v2';

    function saveGame() {
        try {
            localStorage.setItem(SAVE_KEY, JSON.stringify({
                nick: nickname || 'Рыцарь',
                kills: killCount
            }));
        } catch (err) { /* приватный режим — просто не сохраняем */ }
    }

    function loadSave() {
        try {
            return JSON.parse(localStorage.getItem(SAVE_KEY)) || null;
        } catch (err) { return null; }
    }

    (function showSaveInfo() {
        const s = loadSave();
        const el = document.getElementById('save-info');
        if (s) {
            document.getElementById('nickname-input').value = s.nick || '';
            el.textContent = 'Сейв найден: ' + (s.nick || 'Рыцарь') + ', побед над мобами: ' + (s.kills || 0);
        } else {
            el.textContent = 'Прогресс сохраняется автоматически. Золото после смерти сгорает!';
        }
    })();

    setInterval(function () { if (gameRunning) saveGame(); }, 5000);
    document.addEventListener('visibilitychange', function () { if (document.hidden && gameRunning) saveGame(); });
    window.addEventListener('beforeunload', function () { if (gameRunning) saveGame(); });

    // ---------- СЕТЬ (MQTT через публичный сервер) ----------
    let mqttClient = null;
    let netReady = false;
    const MY_ID = Math.random().toString(36).slice(2, 10);
    const remotePlayers = {};

    function connectNet() {
        if (typeof mqtt === 'undefined') {
            document.getElementById('net-status').textContent = 'Сеть недоступна — играем оффлайн';
            return;
        }
        try {
            mqttClient = mqtt.connect('wss://broker.emqx.io:8084/mqtt', { clientId: 'knight_' + MY_ID });
            mqttClient.on('connect', function () {
                netReady = true;
                mqttClient.subscribe(CHANNEL);
                document.getElementById('net-status').textContent = 'Сервер подключён!';
            });
            mqttClient.on('message', function (topic, payload) {
                try {
                    const msg = JSON.parse(payload.toString());
                    if (msg.id === MY_ID) return;
                    if (msg.type === 'state') {
                        remotePlayers[msg.id] = {
                            x: msg.x, h: msg.h || 0, nick: msg.nick,
                            hp: msg.hp, attacking: msg.att,
                            facing: msg.f, lastSeen: Date.now()
                        };
                    } else if (msg.type === 'hit' && msg.target === MY_ID && gameRunning) {
                        player.hp -= msg.dmg;
                        hitFlash = 8;
                    } else if (msg.type === 'win' && gameRunning) {
                        // другой рыцарь уже стал Властелином — показываем экран
                        gameRunning = false;
                        saveGame();
                        document.getElementById('victory-text').textContent =
                            msg.nick + ' стал Властелином, собрав ' + WIN_GOLD + ' золота! Успей в следующем раунде.';
                        document.getElementById('victory').style.display = 'flex';
                    }
                } catch (err) { /* битое сообщение — игнорируем */ }
            });
            mqttClient.on('error', function () {
                document.getElementById('net-status').textContent = 'Ошибка сети — играем оффлайн';
            });
        } catch (err) {
            document.getElementById('net-status').textContent = 'Ошибка сети — играем оффлайн';
        }
    }
    connectNet();

    function netSend(obj) {
        if (netReady && mqttClient) {
            obj.id = MY_ID;
            try { mqttClient.publish(CHANNEL, JSON.stringify(obj)); } catch (err) {}
        }
    }

    setInterval(function () {
        if (gameRunning) {
            netSend({ type: 'state', x: Math.round(player.x), h: Math.round(player.flyH || 0),
                      nick: nickname, hp: Math.round(player.hp), att: isAttacking > 0, f: facingLeft });
            const now = Date.now();
            for (const id in remotePlayers) {
                if (now - remotePlayers[id].lastSeen > 5000) delete remotePlayers[id];
            }
        }
    }, 100);

    // ---------- СУНДУКИ: ДЕРЕВЯННЫЕ И ЗОЛОТЫЕ ----------
    const CHEST_TYPES = {
        wood:  { goldMin: 10,  goldMax: 40,  weight: 0.75 },
        gold:  { goldMin: 150, goldMax: 300, weight: 0.25 }
    };

    function rollChestType() {
        return Math.random() < CHEST_TYPES.gold.weight ? 'gold' : 'wood';
    }

    let chests = [];
    function spawnChest(replaceIdx) {
        const type = rollChestType();
        const t = CHEST_TYPES[type];
        const c = {
            x: 200 + Math.random() * (WORLD_WIDTH - 400),
            open: false,
            type: type,
            gold: t.goldMin + Math.floor(Math.random() * (t.goldMax - t.goldMin + 1)),
            respawnTimer: 0
        };
        if (replaceIdx !== undefined) chests[replaceIdx] = c;
        else chests.push(c);
    }

    function genChests() {
        chests = [];
        for (let i = 0; i < 6; i++) spawnChest();
    }

    function showLoot(text, long) {
        const el = document.getElementById('loot-msg');
        el.textContent = text;
        el.style.opacity = 1;
        setTimeout(function () { el.style.opacity = 0; }, long ? 3000 : 1500);
    }

    // ---------- ПЛАТФОРМЫ И ДОМИК ----------
    const HOUSE_X = 2400, HOUSE_W = 260;
    const platforms = [
        { x: HOUSE_X - 20, hAbove: 110, w: HOUSE_W + 40 },
        { x: HOUSE_X + 30, hAbove: 210, w: HOUSE_W - 60 }
    ];
    [
        [450, 160, 100], [700, 90, 120], [980, 170, 100],
        [1300, 100, 140], [1650, 200, 120], [2000, 130, 110],
        [2200, 80, 100], [2900, 100, 130], [3150, 180, 120],
        [3500, 110, 150], [3750, 200, 100], [1100, 240, 90],
        [2700, 230, 90], [3300, 250, 80]
    ].forEach(function (p) {
        platforms.push({ x: p[0], hAbove: p[1], w: p[2] });
    });

    function groundTopY() { return canvas.height * GROUND_Y; }

    // ---------- Старт ----------
    function startGame() {
        const inputEl = document.getElementById('nickname-input');
        const val = inputEl.value.trim();

        const save = loadSave();
        if (save) {
            nickname = val || save.nick || 'Рыцарь';
            killCount = save.kills || 0;
        } else {
            nickname = val || 'Рыцарь';
            killCount = 0;
        }
        if (val && save && val !== save.nick) nickname = val;
        gold = 0; // золото раунда: гонка до 1000 начинается с нуля

        resize();
        player = {
            x: 200, y: groundTopY() - 60, w: 40, h: 60,
            vy: 0, onGround: true, flyH: 0,
            hp: 100, maxHp: 100, speed: 7
        };
        enemies = [];
        genChests();
        spawnTimer = 0;
        isAttacking = 0;
        attackCooldown = 0;
        moveDir = 0;
        swordDir = 1;
        camX = 0;
        for (const k in remotePlayers) delete remotePlayers[k];
        gameRunning = true;

        document.getElementById('start-screen').style.display = 'none';
        document.getElementById('gameover').style.display = 'none';
        document.getElementById('victory').style.display = 'none';
        document.getElementById('controls').style.display = 'block';
        document.getElementById('attack-btn').style.display = 'block';
        document.getElementById('jump-btn').style.display = 'block';
        document.getElementById('stats').style.display = 'block';
        document.getElementById('players-online').style.display = 'block';

        requestAnimationFrame(gameLoop);
    }

    document.getElementById('start-btn').addEventListener('click', startGame);
    document.getElementById('restart-btn').addEventListener('click', startGame);
    document.getElementById('again-btn').addEventListener('click', startGame);

    // ---------- Джойстик ----------
    const controls = document.getElementById('controls');
    const knob = document.getElementById('stick-knob');

    function stickCenter() {
        const r = controls.getBoundingClientRect();
        return { x: r.left + r.width / 2, y: r.top + r.height / 2, radius: r.width / 2 - 10 };
    }

    function updateStick(tx, ty) {
        const c = stickCenter();
        let dx = tx - c.x, dy = ty - c.y;
        const dist = Math.sqrt(dx * dx + dy * dy);
        if (dist > c.radius) {
            dx = dx / dist * c.radius;
            dy = dy / dist * c.radius;
        }
        knob.style.left = (40 + dx) + 'px';
        knob.style.top = (40 + dy) + 'px';
        moveDir = dx / c.radius;
        if (moveDir > 0.15) facingLeft = false;
        if (moveDir < -0.15) facingLeft = true;
    }

    document.addEventListener('touchstart', function (e) {
        if (!gameRunning) return;
        for (const t of e.changedTouches) {
            if (t.target === controls || t.target === knob) {
                touchId = t.identifier;
                updateStick(t.clientX, t.clientY);
                e.preventDefault();
            }
        }
    }, { passive: false });

    document.addEventListener('touchmove', function (e) {
        if (!gameRunning) return;
        for (const t of e.changedTouches) {
            if (t.identifier === touchId) {
                updateStick(t.clientX, t.clientY);
                e.preventDefault();
            }
        }
    }, { passive: false });

    document.addEventListener('touchend', function (e) {
        for (const t of e.changedTouches) {
            if (t.identifier === touchId) {
                touchId = null;
                moveDir = 0;
                knob.style.left = '40px';
                knob.style.top = '40px';
            }
        }
    });

    controls.addEventListener('mousedown', function () { touchId = -100; });
    window.addEventListener('mousemove', function (e) {
        if (touchId === -100) updateStick(e.clientX, e.clientY);
    });
    window.addEventListener('mouseup', function () {
        if (touchId === -100) { touchId = null; moveDir = 0; knob.style.left = '40px'; knob.style.top = '40px'; }
    });

    // ---------- Клавиатура (для проверки на компьютере) ----------
    const keysDown = {};
    window.addEventListener('keydown', function (e) {
        keysDown[e.code] = true;
        if (e.code === 'Space') { e.preventDefault(); tryJump(); }
        if (e.code === 'KeyE') tryAttack();
    });
    window.addEventListener('keyup', function (e) { keysDown[e.code] = false; });
    setInterval(function () {
        if (!gameRunning) return;
        if (keysDown['ArrowLeft']) { moveDir = -1; facingLeft = true; }
        else if (keysDown['ArrowRight']) { moveDir = 1; facingLeft = false; }
        else if (touchId === null || touchId === undefined) moveDir = 0;
    }, 30);

    // ---------- Прыжок ----------
    const jumpBtn = document.getElementById('jump-btn');
    jumpBtn.addEventListener('touchstart', function (e) { e.preventDefault(); tryJump(); }, { passive: false });
    jumpBtn.addEventListener('mousedown', tryJump);

    function tryJump() {
        if (!gameRunning || !player.onGround) return;
        player.vy = JUMP_POWER;
        player.onGround = false;
    }

    // ---------- Атака ----------
    const attackBtn = document.getElementById('attack-btn');
    attackBtn.addEventListener('touchstart', function (e) { e.preventDefault(); tryAttack(); }, { passive: false });
    attackBtn.addEventListener('mousedown', tryAttack);

    let hitFlash = 0;

    function tryAttack() {
        if (attackCooldown > 0 || !gameRunning) return;
        attackCooldown = 18;
        isAttacking = 14;
        swordDir = facingLeft ? -1 : 1;

        const reach = 75;
        for (let i = enemies.length - 1; i >= 0; i--) {
            const e = enemies[i];
            const dx = (e.x + 20) - (player.x + 20);
            const sameSide = (dx * swordDir) > -10;
            const dyOk = Math.abs((e.y + 30) - (player.y + 30)) < 60;
            if (Math.abs(dx) < reach + 20 && sameSide && dyOk) {
                e.hp -= 22;
                e.hitFlash = 8;
                e.x += swordDir * 55;
                if (e.hp <= 0) {
                    enemies.splice(i, 1);
                    killCount++;
                    gold += 5; // победа над мобом тоже даёт золото
                    showLoot('+5 золота за победу!');
                    saveGame();
                }
            }
        }

        for (const id in remotePlayers) {
            const rp = remotePlayers[id];
            const dx = (rp.x + 20) - (player.x + 20);
            const dyOk = Math.abs((groundTopY() - rp.h) - player.y) < 80;
            if (Math.abs(dx) < reach && (dx * swordDir) > -10 && dyOk) {
                netSend({ type: 'hit', target: id, dmg: 15 });
            }
        }
    }

    // ---------- Декорации ----------
    let trees = [], rocks = [], torches = [];
    function genDecor() {
        trees = []; rocks = []; torches = [];
        for (let i = 0; i < 25; i++) trees.push({ x: Math.random() * WORLD_WIDTH, h: 80 + Math.random() * 60 });
        for (let i = 0; i < 15; i++) rocks.push({ x: Math.random() * WORLD_WIDTH, s: 10 + Math.random() * 25 });
        for (let i = 0; i < 10; i++) torches.push({ x: 200 + i * 400 });
    }
    genDecor();

    // ---------- Отрисовка ----------
    function drawHouse() {
        const g = groundTopY();
        const sx = HOUSE_X - camX;
        if (sx < -400 || sx > canvas.width + 400) return;

        ctx.fillStyle = '#6b5a44';
        ctx.fillRect(sx, g - 110, HOUSE_W, 110);
        ctx.fillStyle = '#7a664e';
        ctx.fillRect(sx + 50, g - 210, HOUSE_W - 100, 100);
        ctx.fillStyle = '#8b3a2a';
        ctx.fillRect(sx - 20, g - 116, HOUSE_W + 40, 10);
        ctx.fillRect(sx + 30, g - 216, HOUSE_W - 60, 10);
        ctx.fillStyle = '#2b2230';
        ctx.fillRect(sx + HOUSE_W / 2 - 22, g - 55, 44, 55);
        ctx.fillStyle = '#ffd77a';
        ctx.fillRect(sx + 25, g - 80, 26, 26);
        ctx.fillRect(sx + HOUSE_W - 55, g - 80, 26, 26);
        ctx.fillRect(sx + HOUSE_W / 2 - 22, g - 170, 30, 26);
        ctx.fillRect(sx + HOUSE_W / 2 + 5, g - 170, 30, 26);
        ctx.strokeStyle = '#4a3a28';
        ctx.lineWidth = 3;
        ctx.strokeRect(sx + 1, g - 109, HOUSE_W - 2, 108);
    }

    function drawPlatforms() {
        const g = groundTopY();
        platforms.forEach(function (p) {
            if (p.hAbove > 160) return; // крыши домика рисует drawHouse
            const sx = p.x - camX;
            if (sx < -300 || sx > canvas.width + 300) return;
            const y = g - p.hAbove;
            ctx.fillStyle = '#6a6a6a';
            ctx.fillRect(sx, y, p.w, 14);
            ctx.fillStyle = '#8a8a8a';
            ctx.fillRect(sx, y, p.w, 4);
        });
    }

    function drawBackground() {
        const H = canvas.height;
        const sky = ctx.createLinearGradient(0, 0, 0, H);
        sky.addColorStop(0, '#3a2a45');
        sky.addColorStop(0.6, '#8b5a2b');
        sky.addColorStop(1, '#c68642');
        ctx.fillStyle = sky;
        ctx.fillRect(0, 0, canvas.width, H);

        ctx.fillStyle = '#e8e0c8';
        ctx.beginPath();
        ctx.arc(canvas.width * 0.85, H * 0.18, 30, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#fff';
        for (let i = 0; i < 40; i++) {
            const sx = (i * 137) % canvas.width;
            const sy = (i * 61) % (H * 0.4);
            ctx.fillRect(sx, sy, 2, 2);
        }

        // Горы (параллакс)
        ctx.fillStyle = '#241c2e';
        ctx.beginPath();
        ctx.moveTo(0, H * GROUND_Y);
        for (let x = 0; x <= canvas.width + 100; x += 100) {
            const wx = x + camX * 0.3;
            const peak = H * (0.3 + 0.15 * Math.abs(Math.sin(wx / 400)));
            ctx.lineTo(x, peak);
        }
        ctx.lineTo(canvas.width, H * GROUND_Y);
        ctx.closePath();
        ctx.fill();

        // Замок (параллакс)
        const castleX = 1800 - camX * 0.5;
        ctx.fillStyle = '#2b2230';
        ctx.fillRect(castleX, H * 0.25, 120, H * 0.45);
        ctx.fillRect(castleX + 160, H * 0.2, 140, H * 0.5);
        ctx.fillRect(castleX - 60, H * 0.45, 420, H * 0.25);
        for (let i = 0; i < 8; i++) {
            ctx.fillRect(castleX - 60 + i * 55, H * 0.42, 14, 16);
        }

        // Земля
        ctx.fillStyle = '#4a3a2a';
        ctx.fillRect(0, H * GROUND_Y, canvas.width, H * 0.3);
        ctx.fillStyle = '#5a4a34';
        for (let i = 0; i < canvas.width / 60 + 2; i++) {
            const wx = Math.floor(camX / 60) * 60 + i * 60;
            ctx.fillRect(wx - camX, H * 0.75 + (i % 2) * 10, 40, 8);
        }

        // Факелы
        torches.forEach(t => {
            const sx = t.x - camX;
            if (sx < -40 || sx > canvas.width + 40) return;
            ctx.fillStyle = '#5c422a';
            ctx.fillRect(sx, H * GROUND_Y - 60, 6, 60);
            const glow = ctx.createRadialGradient(sx + 3, H * GROUND_Y - 70, 2, sx + 3, H * GROUND_Y - 70, 35);
            glow.addColorStop(0, 'rgba(255,180,60,0.9)');
            glow.addColorStop(1, 'rgba(255,120,30,0)');
            ctx.fillStyle = glow;
            ctx.beginPath();
            ctx.arc(sx + 3, H * GROUND_Y - 70, 35, 0, Math.PI * 2);
            ctx.fill();
        });

        // Деревья
        trees.forEach(t => {
            const sx = t.x - camX;
            if (sx < -100 || sx > canvas.width + 100) return;
            ctx.fillStyle = '#3a2a1a';
            ctx.fillRect(sx, H * GROUND_Y - t.h, 14, t.h);
            ctx.fillStyle = '#1e3320';
            ctx.beginPath();
            ctx.arc(sx + 7, H * GROUND_Y - t.h - 20, 35, 0, Math.PI * 2);
            ctx.fill();
        });

        // Камни
        rocks.forEach(r => {
            const sx = r.x - camX;
            if (sx < -60 || sx > canvas.width + 60) return;
            ctx.fillStyle = '#6a6a6a';
            ctx.beginPath();
            ctx.ellipse(sx, H * GROUND_Y - r.s / 2, r.s, r.s / 1.6, 0, 0, Math.PI * 2);
            ctx.fill();
        });

        drawHouse();
        drawPlatforms();

        // Сундуки
        chests.forEach(c => {
            const sx = c.x - camX;
            if (sx < -60 || sx > canvas.width + 60) return;
            const y = H * GROUND_Y - 30;
            const isGold = c.type === 'gold';
            const body = c.open ? '#6a4a2a' : (isGold ? '#d4a017' : '#8a5a2a');
            const lid = c.open ? '#5a3a1a' : (isGold ? '#f0c040' : '#a06a32');
            ctx.fillStyle = body;
            ctx.fillRect(sx, y, 44, 30);
            if (c.open) {
                ctx.fillStyle = '#5a3a1a';
                ctx.fillRect(sx - 2, y - 14, 48, 12);
            } else {
                ctx.fillStyle = lid;
                ctx.beginPath();
                ctx.ellipse(sx + 22, y, 22, 10, 0, Math.PI, 0);
                ctx.fill();
            }
            ctx.fillStyle = isGold ? '#fff8d0' : '#ffd700';
            ctx.fillRect(sx + 8, y + 8, 28, 5);
            if (!c.open) {
                ctx.fillStyle = '#caa';
                ctx.fillRect(sx + 19, y + 4, 6, 10);
                const gr = isGold
                    ? ctx.createRadialGradient(sx + 22, y + 10, 2, sx + 22, y + 10, 40)
                    : ctx.createRadialGradient(sx + 22, y + 10, 2, sx + 22, y + 10, 22);
                gr.addColorStop(0, isGold ? 'rgba(255,240,100,0.55)' : 'rgba(255,215,0,0.3)');
                gr.addColorStop(1, 'rgba(255,215,0,0)');
                ctx.fillStyle = gr;
                ctx.beginPath();
                ctx.arc(sx + 22, y + 10, isGold ? 40 : 22, 0, Math.PI * 2);
                ctx.fill();
                if (isGold) {
                    ctx.fillStyle = '#fffbe0';
                    const tw = Math.sin(Date.now() / 150) * 0.5 + 0.5;
                    ctx.fillRect(sx + 10, y - 18 - tw * 6, 3, 3);
                    ctx.fillRect(sx + 34, y - 14 - (1 - tw) * 6, 2, 2);
                    ctx.fillRect(sx + 22, y - 22, 2, 2);
                }
            }
        });
    }

    function drawSwordSwing(sx, y, dir, progress) {
        const cx = sx + 20, cy = y + 22;
        const baseAngle = dir > 0 ? -1.2 : Math.PI + 1.2;
        const sweep = dir > 0 ? 1.9 : -1.9;
        const angle = baseAngle + sweep * (1 - progress);

        ctx.strokeStyle = 'rgba(255,235,150,' + (0.7 * progress) + ')';
        ctx.lineWidth = 6;
        ctx.beginPath();
        ctx.arc(cx, cy, 52, angle - dir * 0.9, angle);
        ctx.stroke();

        ctx.strokeStyle = '#f0f0f0';
        ctx.lineWidth = 5;
        ctx.beginPath();
        ctx.moveTo(cx, cy);
        ctx.lineTo(cx + Math.cos(angle) * 55, cy + Math.sin(angle) * 55);
        ctx.stroke();
        const tipX = cx + Math.cos(angle) * 55;
        const tipY = cy + Math.sin(angle) * 55;
        ctx.fillStyle = 'rgba(255,215,0,' + (0.8 * progress) + ')';
        ctx.beginPath();
        ctx.arc(tipX, tipY, 12 * progress, 0, Math.PI * 2);
        ctx.fill();
    }

    function drawKnight(x, y, name, attacking, hp, facing, isRemote) {
        const sx = x - camX;
        if (sx < -100 || sx > canvas.width + 100) return;
        const dir = facing ? -1 : 1;

        ctx.fillStyle = 'rgba(0,0,0,0.4)';
        ctx.beginPath();
        ctx.ellipse(sx + 20, y + 62, 24, 6, 0, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#55504a';
        ctx.fillRect(sx + 6, y + 40, 10, 22);
        ctx.fillRect(sx + 24, y + 40, 10, 22);

        ctx.fillStyle = '#9aa0ad';
        ctx.fillRect(sx, y + 14, 40, 28);
        ctx.fillStyle = '#c5c8d0';
        ctx.fillRect(sx + 4, y + 16, 32, 8);

        ctx.fillStyle = '#b0a89a';
        ctx.beginPath();
        ctx.arc(sx + 20, y + 8, 12, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#222';
        ctx.fillRect(sx + 12 + (dir > 0 ? 2 : -2), y + 6, 16, 5);
        ctx.fillStyle = '#a02020';
        ctx.fillRect(sx + 18, y - 8, 4, 10);

        ctx.fillStyle = '#7a4a1e';
        ctx.fillRect(sx + (dir > 0 ? -8 : 38), y + 20, 10, 18);

        if (attacking > 0) {
            drawSwordSwing(sx, y, dir, attacking / 14);
        } else {
            ctx.fillStyle = '#e8e8e8';
            ctx.fillRect(sx + (dir > 0 ? 40 : -8), y + 20, 8, 28);
        }

        ctx.fillStyle = isRemote ? '#aef' : '#fff';
        ctx.font = 'bold 13px Arial';
        ctx.textAlign = 'center';
        ctx.fillText(name, sx + 20, y - 18);
        ctx.fillStyle = '#440';
        ctx.fillRect(sx, y - 12, 40, 5);
        ctx.fillStyle = isRemote ? '#40a0ff' : '#2ecc40';
        ctx.fillRect(sx, y - 12, 40 * (Math.max(0, hp) / 100), 5);
    }

    function drawEnemy(e) {
        const sx = e.x - camX;
        if (sx < -80 || sx > canvas.width + 80) return;

        if (e.type === 'spirit') return drawSpirit(e, sx);

        ctx.fillStyle = 'rgba(0,0,0,0.4)';
        ctx.beginPath();
        ctx.ellipse(sx + 20, e.y + 62, 22, 6, 0, 0, Math.PI * 2);
        ctx.fill();

        if (e.hitFlash > 0) e.hitFlash--;

        ctx.fillStyle = e.hitFlash > 0 ? '#fff' : '#d8d4c8';
        ctx.fillRect(sx, e.y + 14, 40, 28);
        ctx.beginPath();
        ctx.arc(sx + 20, e.y + 8, 12, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#111';
        ctx.fillRect(sx + 13, e.y + 6, 6, 5);
        ctx.fillRect(sx + 23, e.y + 6, 6, 5);

        ctx.fillStyle = '#400';
        ctx.fillRect(sx, e.y - 8, 40, 4);
        ctx.fillStyle = '#e04040';
        ctx.fillRect(sx, e.y - 8, 40 * (e.hp / e.maxHp), 4);
    }

    function drawSpirit(e, sx) {
        const bob = Math.sin(Date.now() / 200) * 4;
        if (e.hitFlash > 0) e.hitFlash--;
        ctx.fillStyle = e.hitFlash > 0 ? 'rgba(255,255,255,0.95)' : 'rgba(130,140,255,0.75)';
        ctx.beginPath();
        ctx.arc(sx + 20, e.y + 20 + bob, 18, Math.PI, 0);
        ctx.lineTo(sx + 38, e.y + 55 + bob);
        ctx.lineTo(sx + 30, e.y + 48 + bob);
        ctx.lineTo(sx + 20, e.y + 55 + bob);
        ctx.lineTo(sx + 10, e.y + 48 + bob);
        ctx.lineTo(sx + 2, e.y + 55 + bob);
        ctx.closePath();
        ctx.fill();
        ctx.fillStyle = '#fff';
        ctx.fillRect(sx + 12, e.y + 12 + bob, 5, 5);
        ctx.fillRect(sx + 24, e.y + 12 + bob, 5, 5);

        ctx.fillStyle = '#400';
        ctx.fillRect(sx, e.y - 8 + bob, 40, 4);
        ctx.fillStyle = '#e04040';
        ctx.fillRect(sx, e.y - 8 + bob, 40 * (e.hp / e.maxHp), 4);
    }

    // ---------- Физика прыжка ----------
    function updatePhysics() {
        const prevBottom = player.y + player.h;
        player.vy += GRAVITY;
        player.y += player.vy;

        let landed = false;
        const g = groundTopY();
        const groundY = g - player.h;
        if (player.y >= groundY) {
            player.y = groundY;
            player.vy = 0;
            landed = true;
        }

        for (const p of platforms) {
            const top = g - p.hAbove;
            const overlapX = player.x + player.w > p.x && player.x < p.x + p.w;
            if (player.vy >= 0 && overlapX && prevBottom <= top + 8 && player.y + player.h >= top) {
                player.y = top - player.h;
                player.vy = 0;
                landed = true;
            }
        }
        player.onGround = landed;
        player.flyH = Math.max(0, Math.round(groundY - player.y));
    }

    // ---------- Игровой цикл ----------
    function update() {
        if (!gameRunning) return;

        if (attackCooldown > 0) attackCooldown--;
        if (isAttacking > 0) isAttacking--;
        if (hitFlash > 0) hitFlash--;

        player.x += moveDir * player.speed;
        if (player.x < 0) player.x = 0;
        if (player.x > WORLD_WIDTH - player.w) player.x = WORLD_WIDTH - player.w;

        updatePhysics();

        const targetCam = player.x - canvas.width / 2 + player.w / 2;
        camX += (targetCam - camX) * 0.1;
        if (camX < 0) camX = 0;
        if (camX > WORLD_WIDTH - canvas.width) camX = Math.max(0, WORLD_WIDTH - canvas.width);

        // Спавн: раз в ~3 секунды, максимум 6 мобов.
        // 80% спавнов — скелеты, 20% — призраки (константа SKELETON_CHANCE)
        spawnTimer++;
        if (spawnTimer > 180 && enemies.length < 6) {
            spawnTimer = 0;
            const spawnLeft = Math.random() > 0.5;
            enemies.push({
                x: spawnLeft ? player.x - canvas.width / 2 - 60 : player.x + canvas.width / 2 + 20,
                y: groundTopY() - 60,
                w: 40,
                hp: 50, maxHp: 50,
                speed: 1 + Math.random() * 1.2,
                type: Math.random() < SKELETON_CHANCE ? 'skeleton' : 'spirit',
                hitFlash: 0
            });
        }

        enemies.forEach(function (e) {
            const dx = player.x - e.x;
            if (e.type === 'skeleton') {
                if (Math.abs(dx) > 45) e.x += Math.sign(dx) * e.speed;
                e.y += (groundTopY() - 60 - e.y) * 0.2;
                if (Math.abs(dx) <= 45 && player.flyH < 20) {
                    player.hp -= 0.15;
                }
            } else {
                if (Math.abs(dx) > 30) e.x += Math.sign(dx) * e.speed;
                const dy = player.y - e.y;
                if (Math.abs(dy) > 10) e.y += Math.sign(dy) * e.speed * 0.7;
                if (Math.abs(dx) <= 40 && Math.abs(dy) < 45) {
                    player.hp -= 0.15;
                }
            }
            if (e.x < 0) e.x = 0;
            if (e.x > WORLD_WIDTH - 40) e.x = WORLD_WIDTH - 40;
        });

        // Сундуки: подбор и возрождение раз в минуту
        chests.forEach(function (c) {
            if (c.open) {
                c.respawnTimer++;
                if (c.respawnTimer >= CHEST_RESPAWN_FRAMES) {
                    spawnChest(chests.indexOf(c));
                }
                return;
            }
            if (player.flyH < 10 && Math.abs(c.x - player.x) < 45) {
                c.open = true;
                c.respawnTimer = 0;
                gold += c.gold;
                showLoot((c.type === 'gold' ? '✦ Золотой сундук! +' : '+') + c.gold + ' золота!');
                saveGame();
            }
        });

        // Проверка победы: 1000 золота = Властелин
        if (gold >= WIN_GOLD) {
            gold = WIN_GOLD;
            gameRunning = false;
            saveGame();
            netSend({ type: 'win', nick: nickname }); // сообщаем всем в комнате
            document.getElementById('victory-text').textContent =
                nickname + ' стал Властелином, собрав ' + WIN_GOLD + ' золота!';
            document.getElementById('victory').style.display = 'flex';
        }

        if (player.hp <= 0) {
            player.hp = 0;
            gameRunning = false;
            const lost = gold;
            gold = 0; // смерть обнуляет всё золото
            saveGame();
            document.getElementById('final-stats').textContent =
                (lost > 0
                    ? 'Золото сгорело: −' + lost + ' · '
                    : 'Золота у тебя и так не было · ')
                + 'Побед над мобами: ' + killCount;
            document.getElementById('gameover').style.display = 'flex';
        }
    }

    function draw() {
        if (!gameRunning) return;
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        drawBackground();

        enemies.forEach(drawEnemy);

        for (const id in remotePlayers) {
            const rp = remotePlayers[id];
            if (Date.now() - rp.lastSeen > 5000) continue;
            const rpY = groundTopY() - 60 - (rp.h || 0);
            drawKnight(rp.x, rpY, rp.nick, rp.attacking ? 8 : 0, rp.hp, rp.facing, true);
        }

        if (!(hitFlash > 0 && hitFlash % 4 < 2)) {
            drawKnight(player.x, player.y, nickname, isAttacking, player.hp, facingLeft, false);
        }

        // Миникарта
        const mw = Math.min(300, canvas.width * 0.4);
        const mx = (canvas.width - mw) / 2;
        const my = canvas.height - 18;
        ctx.fillStyle = 'rgba(0,0,0,0.5)';
        ctx.fillRect(mx, my, mw, 8);
        ctx.fillStyle = '#2ecc40';
        ctx.fillRect(mx + (player.x / WORLD_WIDTH) * mw - 2, my - 2, 5, 12);
        ctx.fillStyle = '#e04040';
        enemies.forEach(e => {
            ctx.fillRect(mx + (e.x / WORLD_WIDTH) * mw - 1, my, 3, 8);
        });
        ctx.fillStyle = '#ffd700';
        chests.forEach(c => {
            if (!c.open) ctx.fillRect(mx + (c.x / WORLD_WIDTH) * mw, my, 2, 5);
        });
        ctx.fillStyle = '#40a0ff';
        for (const id in remotePlayers) {
            const rp = remotePlayers[id];
            ctx.fillRect(mx + (rp.x / WORLD_WIDTH) * mw, my, 2, 5);
        }

        // Полоса гонки до 1000 золота
        const pg = Math.min(1, gold / WIN_GOLD);
        ctx.fillStyle = 'rgba(0,0,0,0.5)';
        ctx.fillRect(mx, my + 12, mw, 6);
        ctx.fillStyle = '#ffd700';
        ctx.fillRect(mx, my + 12, mw * pg, 6);
        ctx.fillStyle = '#ffd700';
        ctx.font = 'bold 10px Arial';
        ctx.textAlign = 'center';
        ctx.fillText(Math.min(gold, WIN_GOLD) + ' / ' + WIN_GOLD, canvas.width / 2, my + 30);

        document.getElementById('stats').innerHTML =
            'HP: ' + Math.max(0, Math.round(player.hp)) +
            '<br>Золото: ' + Math.min(gold, WIN_GOLD) + ' / ' + WIN_GOLD +
            '<br>Побед: ' + killCount +
            '<br>Врагов: ' + enemies.length;

        document.getElementById('players-online').textContent =
            'Рыцарей онлайн: ' + (1 + Object.keys(remotePlayers).length);
    }

    function gameLoop() {
        update();
        draw();
        requestAnimationFrame(gameLoop);
    }

    resize();
</script>
</body>
</html>
