<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, maximum-scale=1.0, touch-action: manipulation">
  <title>✈️ Pesawat Tempur - Main di HP</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      touch-action: manipulation;
    }
    body {
      background: #0a0f1e;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      font-family: 'Segoe UI', Arial, sans-serif;
      margin: 0;
      padding: 10px;
    }
    .game-container {
      background: linear-gradient(180deg, #0b1a3a 0%, #030b1a 100%);
      border-radius: 24px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.6), 0 0 0 2px rgba(74, 144, 226, 0.3);
      padding: 10px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    canvas {
      display: block;
      width: 100%;
      height: auto;
      border-radius: 16px;
      background: radial-gradient(ellipse at center, #152542 0%, #020616 100%);
      box-shadow: inset 0 0 30px rgba(0, 0, 0, 0.8);
      touch-action: none;  /* mencegah scroll saat sentuh canvas */
    }
    .controls {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 10px;
      padding: 0 5px;
    }
    .score-board {
      background: rgba(10, 20, 40, 0.8);
      backdrop-filter: blur(10px);
      border-radius: 40px;
      padding: 10px 20px;
      color: white;
      font-weight: bold;
      font-size: 1.3rem;
      letter-spacing: 1px;
      box-shadow: 0 5px 15px rgba(0,150,255,0.3);
      border: 1px solid rgba(255,255,255,0.2);
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .score-board span {
      color: #ffd966;
      font-size: 1.6rem;
      margin-left: 5px;
    }
    .fire-btn {
      background: #e63946;
      border: none;
      border-radius: 50%;
      width: 65px;
      height: 65px;
      font-size: 1.8rem;
      font-weight: bold;
      color: white;
      box-shadow: 0 8px 0 #9d2a35, 0 12px 25px rgba(230, 57, 70, 0.6);
      transition: all 0.08s ease;
      cursor: pointer;
      display: flex;
      justify-content: center;
      align-items: center;
      line-height: 1;
      background: radial-gradient(circle at 30% 30%, #ff5e6b, #c92a3a);
      border: 2px solid #ffb3b3;
      touch-action: manipulation;
      -webkit-tap-highlight-color: transparent;
    }
    .fire-btn:active {
      transform: translateY(5px);
      box-shadow: 0 3px 0 #9d2a35, 0 8px 15px rgba(230, 57, 70, 0.7);
      background: radial-gradient(circle at 30% 30%, #ff3b4a, #b71c2c);
    }
    .restart-btn {
      background: rgba(255,255,255,0.15);
      backdrop-filter: blur(5px);
      border: 1px solid rgba(255,255,255,0.3);
      border-radius: 30px;
      padding: 12px 20px;
      color: white;
      font-weight: bold;
      font-size: 1rem;
      letter-spacing: 0.5px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.4);
      transition: 0.2s;
      touch-action: manipulation;
      cursor: pointer;
      background: #1e2b4a;
    }
    .restart-btn:active {
      background: #2c3e6b;
      transform: scale(0.96);
    }
    .hp-hint {
      color: #aac8ff;
      font-size: 0.75rem;
      margin-top: 5px;
      text-align: center;
      opacity: 0.9;
    }
  </style>
</head>
<body>
<div style="display: flex; flex-direction: column; align-items: center;">
  <div class="game-container">
    <canvas id="gameCanvas" width="380" height="600" aria-label="Game pesawat tempur"></canvas>
    <div class="controls">
      <div class="score-board">
        💥 <span id="scoreDisplay">0</span>
      </div>
      <button class="fire-btn" id="fireButton">🔥</button>
      <button class="restart-btn" id="restartButton">↺ MULAI</button>
    </div>
    <div class="hp-hint">👆 Geser jari di layar untuk gerakkan pesawat · Tombol tembak otomatis</div>
  </div>
</div>

<script>
  (function() {
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const scoreSpan = document.getElementById('scoreDisplay');

    // Dimensi tetap
    const CW = 380;
    const CH = 600;
    canvas.width = CW;
    canvas.height = CH;

    // --- GAME STATE ---
    let player = {
      x: CW / 2,
      y: CH - 80,
      width: 36,
      height: 36
    };

    let bullets = [];            // peluru pemain
    let enemies = [];
    let explosions = [];        // efek ledakan

    let score = 0;
    let gameOver = false;
    let gameStarted = false;

    // Cooldown tembak (agar tidak spam super cepat)
    let fireCooldown = 0;
    const FIRE_COOLDOWN_MAX = 14; // frame (sekitar 60fps -> ~4-5 tembakan/detik)
    let autoFireEnabled = true;   // tombol api aktif otomatis setelah mulai

    // Spawn musuh
    let enemySpawnTimer = 0;
    const SPAWN_DELAY = 35;       // frame

    // Input sentuh
    let touchActive = false;
    let touchX = 0;
    let touchY = 0;

    // --- FUNCTIONS ---
    function resetGame() {
      player.x = CW / 2;
      player.y = CH - 80;
      bullets = [];
      enemies = [];
      explosions = [];
      score = 0;
      gameOver = false;
      gameStarted = true;
      fireCooldown = 0;
      enemySpawnTimer = 0;
      autoFireEnabled = true;
      updateScoreDisplay();
    }

    function gameOverSequence() {
      gameOver = true;
      gameStarted = false;  // berhenti spawn
      autoFireEnabled = false;
    }

    function updateScoreDisplay() {
      scoreSpan.textContent = score;
    }

    // Buat peluru
    function spawnBullet() {
      bullets.push({
        x: player.x,
        y: player.y - player.height/2 - 4,
        w: 5,
        h: 14,
        speed: 8
      });
    }

    // Buat musuh
    function spawnEnemy() {
      // Ukuran acak
      let size = 28 + Math.floor(Math.random() * 18); // 28~45
      enemies.push({
        x: Math.random() * (CW - 40) + 20,
        y: -size,
        width: size,
        height: size,
        speed: 2.5 + Math.random() * 2.8,
      });
    }

    // Ledakan
    function createExplosion(x, y, sizeScale = 1.0) {
      explosions.push({
        x: x,
        y: y,
        radius: 12 * sizeScale,
        alpha: 1.0,
        maxRadius: 24 * sizeScale,
      });
    }

    // Update game logic
    function update() {
      if (!gameStarted || gameOver) return;

      // Cooldown tembak
      if (fireCooldown > 0) {
        fireCooldown--;
      }

      // Tembak otomatis jika autoFireEnabled dan cooldown siap
      if (autoFireEnabled && fireCooldown <= 0) {
        spawnBullet();
        fireCooldown = FIRE_COOLDOWN_MAX;
      }

      // Gerakkan peluru
      for (let i = bullets.length-1; i >= 0; i--) {
        bullets[i].y -= bullets[i].speed;
        if (bullets[i].y + bullets[i].h < 0) {
          bullets.splice(i,1);
        }
      }

      // Gerakkan musuh & spawn
      enemySpawnTimer--;
      if (enemySpawnTimer <= 0 && gameStarted && !gameOver) {
        spawnEnemy();
        enemySpawnTimer = SPAWN_DELAY + Math.floor(Math.random() * 15);
      }

      for (let i = enemies.length-1; i >= 0; i--) {
        enemies[i].y += enemies[i].speed;
        // Hapus jika keluar layar bawah
        if (enemies[i].y - enemies[i].height/2 > CH + 30) {
          enemies.splice(i,1);
          continue;
        }

        // Cek tabrakan dengan player (pesawat)
        if (!gameOver && rectCollide(
          player.x - player.width/2, player.y - player.height/2, player.width, player.height,
          enemies[i].x - enemies[i].width/2, enemies[i].y - enemies[i].height/2, enemies[i].width, enemies[i].height
        )) {
          // Game over langsung
          createExplosion(player.x, player.y, 1.5);
          gameOverSequence();
          break; // keluar loop musuh
        }
      }

      // Cek tabrakan peluru & musuh (hanya jika belum game over)
      if (!gameOver) {
        for (let b = bullets.length-1; b >= 0; b--) {
          let bulletHit = false;
          for (let e = enemies.length-1; e >= 0; e--) {
            if (rectCollide(
              bullets[b].x - bullets[b].w/2, bullets[b].y - bullets[b].h/2, bullets[b].w, bullets[b].h,
              enemies[e].x - enemies[e].width/2, enemies[e].y - enemies[e].height/2, enemies[e].width, enemies[e].height
            )) {
              // Musuh kena
              createExplosion(enemies[e].x, enemies[e].y, 0.9);
              enemies.splice(e,1);
              bulletHit = true;
              score += 10;
              updateScoreDisplay();
              break; // satu peluru hanya mengenai satu musuh
            }
          }
          if (bulletHit) {
            bullets.splice(b,1);
          }
        }
      }

      // Update ledakan (animasi)
      for (let i=explosions.length-1; i>=0; i--) {
        explosions[i].alpha -= 0.025;
        explosions[i].radius += 0.6;
        if (explosions[i].alpha <= 0 || explosions[i].radius > explosions[i].maxRadius) {
          explosions.splice(i,1);
        }
      }
    }

    function rectCollide(ax, ay, aw, ah, bx, by, bw, bh) {
      return ax < bx + bw && ax + aw > bx && ay < by + bh && ay + ah > by;
    }

    // --- DRAWING ---
    function drawStars() {
      // Bintang statis sederhana (seed berdasarkan posisi)
      for (let i=0; i<50; i++) {
        let sx = (i*23)%CW;
        let sy = (i*17 + Date.now()*0.03) % CH;
        ctx.fillStyle = `rgba(255,255,200,${0.5+Math.sin(i+Date.now()*0.002)*0.2})`;
        ctx.beginPath();
        ctx.arc(sx, sy, 1.2, 0, Math.PI*2);
        ctx.fill();
      }
    }

    function drawPlayer() {
      ctx.save();
      ctx.translate(player.x, player.y);
      // Badan pesawat
      ctx.fillStyle = '#7ec8ff';
      ctx.shadowColor = '#00a6ff';
      ctx.shadowBlur = 12;
      // Sayap
      ctx.beginPath();
      ctx.moveTo(0, -20);
      ctx.lineTo(-16, 8);
      ctx.lineTo(-8, 6);
      ctx.lineTo(0, 16);
      ctx.lineTo(8, 6);
      ctx.lineTo(16, 8);
      ctx.closePath();
      ctx.fillStyle = '#b3e0ff';
      ctx.fill();
      ctx.fillStyle = '#4da6ff';
      ctx.beginPath();
      ctx.ellipse(0, -6, 7, 14, 0, 0, Math.PI*2);
      ctx.fill();
      ctx.fillStyle = '#ffffff';
      ctx.beginPath();
      ctx.arc(0, -17, 4, 0, 2*Math.PI);
      ctx.fill();
      ctx.fillStyle = '#ffcc00';
      ctx.beginPath();
      ctx.arc(0, -17, 2.2, 0, 2*Math.PI);
      ctx.fill();
      ctx.restore();
    }

    function drawBullets() {
      for (let b of bullets) {
        ctx.fillStyle = '#ffea70';
        ctx.shadowColor = '#ffb800';
        ctx.shadowBlur = 8;
        ctx.fillRect(b.x - b.w/2, b.y - b.h/2, b.w, b.h);
      }
      ctx.shadowBlur = 0;
      ctx.shadowColor = 'transparent';
    }

    function drawEnemies() {
      for (let e of enemies) {
        ctx.save();
        ctx.translate(e.x, e.y);
        // Musuh berbentuk pesawat merah/hitam
        ctx.fillStyle = '#d64550';
        ctx.shadowColor = '#ff0000';
        ctx.shadowBlur = 10;
        ctx.beginPath();
        ctx.moveTo(0, e.height/2);
        ctx.lineTo(-e.width/2.2, -e.height/3);
        ctx.lineTo(-e.width/4, -e.height/4);
        ctx.lineTo(0, -e.height/2.2);
        ctx.lineTo(e.width/4, -e.height/4);
        ctx.lineTo(e.width/2.2, -e.height/3);
        ctx.closePath();
        ctx.fill();
        ctx.fillStyle = '#b0302a';
        ctx.beginPath();
        ctx.ellipse(0, -2, e.width/5, e.height/3.5, 0, 0, Math.PI*2);
        ctx.fill();
        ctx.fillStyle = '#f0d050';
        ctx.beginPath();
        ctx.arc(0, e.height/2.8, 3.5, 0, 2*Math.PI);
        ctx.fill();
        ctx.restore();
      }
    }

    function drawExplosions() {
      for (let exp of explosions) {
        ctx.globalAlpha = exp.alpha;
        ctx.fillStyle = '#ffaa33';
        ctx.shadowColor = '#ff5500';
        ctx.shadowBlur = 12;
        ctx.beginPath();
        ctx.arc(exp.x, exp.y, exp.radius, 0, 2*Math.PI);
        ctx.fill();
        ctx.fillStyle = '#ffdd55';
        ctx.beginPath();
        ctx.arc(exp.x, exp.y, exp.radius*0.6, 0, 2*Math.PI);
        ctx.fill();
      }
      ctx.globalAlpha = 1;
      ctx.shadowBlur = 0;
      ctx.shadowColor = 'transparent';
    }

    function drawUI() {
      if (!gameStarted && !gameOver) {
        ctx.fillStyle = 'rgba(0,0,0,0.7)';
        ctx.fillRect(0,0,CW,CH);
        ctx.fillStyle = '#ffffff';
        ctx.font = 'bold 22px "Segoe UI"';
        ctx.textAlign = 'center';
        ctx.fillText('🛩️ PESAWAT TEMPUR', CW/2, CH/2-30);
        ctx.font = '16px "Segoe UI"';
        ctx.fillText('Tekan tombol MULAI', CW/2, CH/2+30);
        ctx.fillText('atau sentuh layar', CW/2, CH/2+55);
      } else if (gameOver) {
        ctx.fillStyle = 'rgba(20,0,0,0.8)';
        ctx.fillRect(0,0,CW,CH);
        ctx.fillStyle = '#ffaaaa';
        ctx.font = 'bold 26px "Segoe UI"';
        ctx.textAlign = 'center';
        ctx.fillText('💥 GAME OVER', CW/2, CH/2-20);
        ctx.font = '18px "Segoe UI"';
        ctx.fillText('Skor: '+score, CW/2, CH/2+30);
      }
    }

    function drawAll() {
      ctx.clearRect(0, 0, CW, CH);
      drawStars();
      if (gameStarted || gameOver) {
        drawBullets();
        drawEnemies();
        drawPlayer();
        drawExplosions();
      }
      drawUI();
    }

    // --- GAME LOOP ---
    function gameLoop() {
      update();
      drawAll();
      requestAnimationFrame(gameLoop);
    }

    // --- HANDLING SENTUH / MOUSE (untuk HP) ---
    function handleTouchStart(e) {
      e.preventDefault();
      const rect = canvas.getBoundingClientRect();
      const scaleX = CW / rect.width;   // rasio canvas
      const scaleY = CH / rect.height;

      if (e.touches.length > 0) {
        const touch = e.touches[0];
        touchX = (touch.clientX - rect.left) * scaleX;
        touchY = (touch.clientY - rect.top) * scaleY;
        touchActive = true;

        // Jika belum mulai, sentuh otomatis mulai game (opsional)
        if (!gameStarted && !gameOver) {
          resetGame();
        }
        // Update posisi player langsung
        player.x = Math.min(Math.max(touchX, player.width/2), CW - player.width/2);
        player.y = Math.min(Math.max(touchY, player.height/2 + 30), CH - player.height/2 - 10);
      }
    }

    function handleTouchMove(e) {
      e.preventDefault();
      if (!touchActive) return;
      const rect = canvas.getBoundingClientRect();
      const scaleX = CW / rect.width;
      const scaleY = CH / rect.height;

      if (e.touches.length > 0) {
        const touch = e.touches[0];
        touchX = (touch.clientX - rect.left) * scaleX;
        touchY = (touch.clientY - rect.top) * scaleY;

        if (gameStarted && !gameOver) {
          player.x = Math.min(Math.max(touchX, player.width/2), CW - player.width/2);
          player.y = Math.min(Math.max(touchY, player.height/2 + 30), CH - player.height/2 - 10);
        }
      }
    }

    function handleTouchEnd(e) {
      e.preventDefault();
      touchActive = false;
    }

    // Dukungan mouse untuk development di laptop (optional)
    function handleMouseMove(e) {
      if (e.buttons === 1) { // tombol kiri ditekan
        const rect = canvas.getBoundingClientRect();
        const scaleX = CW / rect.width;
        const scaleY = CH / rect.height;
        let mouseX = (e.clientX - rect.left) * scaleX;
        let mouseY = (e.clientY - rect.top) * scaleY;
        if (gameStarted && !gameOver) {
          player.x = Math.min(Math.max(mouseX, player.width/2), CW - player.width/2);
          player.y = Math.min(Math.max(mouseY, player.height/2 + 30), CH - player.height/2 - 10);
        }
      }
    }

    function handleMouseDown(e) {
      e.preventDefault();
      const rect = canvas.getBoundingClientRect();
      const scaleX = CW / rect.width;
      const scaleY = CH / rect.height;
      let mouseX = (e.clientX - rect.left) * scaleX;
      let mouseY = (e.clientY - rect.top) * scaleY;
      if (!gameStarted && !gameOver) {
        resetGame();
      }
      if (gameStarted && !gameOver) {
        player.x = Math.min(Math.max(mouseX, player.width/2), CW - player.width/2);
        player.y = Math.min(Math.max(mouseY, player.height/2 + 30), CH - player.height/2 - 10);
      }
    }

    // Tombol API (manual fire tidak diperlukan karena otomatis, tapi tombol bisa sebagai pemicu tambahan)
    document.getElementById('fireButton').addEventListener('click', function(e) {
      e.preventDefault();
      if (!gameStarted || gameOver) {
        // Mulai game jika belum
        if (!gameStarted && !gameOver) {
          resetGame();
        } else if (gameOver) {
          resetGame();
        }
        return;
      }
      // Tembak manual langsung (selain otomatis)
      if (gameStarted && !gameOver) {
        spawnBullet();
      }
    });

    document.getElementById('restartButton').addEventListener('click', function(e) {
      e.preventDefault();
      resetGame();
    });

    // Event listener sentuh
    canvas.addEventListener('touchstart', handleTouchStart, {passive: false});
    canvas.addEventListener('touchmove', handleTouchMove, {passive: false});
    canvas.addEventListener('touchend', handleTouchEnd);
    canvas.addEventListener('touchcancel', handleTouchEnd);

    // Mouse fallback
    canvas.addEventListener('mousemove', handleMouseMove);
    canvas.addEventListener('mousedown', handleMouseDown);

    // Mencegah context menu pada canvas
    canvas.addEventListener('contextmenu', (e) => e.preventDefault());

    // Mulai game loop
    gameLoop();

    // Inisialisasi tampilan awal (belum mulai)
    drawAll();
  })();
</script>
</body>
</html>
