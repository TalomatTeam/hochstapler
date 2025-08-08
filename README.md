<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Hochstapler — Version 3 (Sound + Toleranz + Bodenfix)</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body { height: 100%; }
    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      overflow: hidden;
      background: #000;
      color: #fff;
    }
    #gameCanvas { display: block; width: 100vw; height: 100vh; }
    #uiTop {
      left: 50%;
      transform: translateX(-50%);
      z-index: 30;
      display: flex;
      gap: 2vw;
      align-items: center;
      pointer-events: none;
      position: absolute;
    }
    .scoreBox {
      background: rgba(0,0,0,0.35);
      padding: 0.6vh 1.2vh;
      border-radius: 8px;
      font-weight: 700;
      font-size: 2.4vh;
      text-shadow: 0 1px 0 rgba(0,0,0,0.6);
      pointer-events: none;
    }
    #highscore {
      position: absolute; left: 2vw; top: 1.5vh;
      background: rgba(0,0,0,0.35); padding: 0.6vh 1vh; border-radius: 8px; font-size: 2vh; z-index: 30;
      pointer-events: none;
    }
    #gameOverScreen { position: absolute; inset: 0; display: none; z-index: 40;
      background: rgba(0,0,0,0.65); align-items: center; justify-content: center; flex-direction: column; gap: 2vh;
      color: #fff; font-size: 3vh;
    }
    #restartButton { padding: 1vh 2vh; font-size: 2.5vh; border-radius: 8px; border: none; cursor: pointer; background: #fff; color: #000; }
    #hint { position: absolute; bottom: 2vh; left: 50%; transform: translateX(-50%); font-size: 1.6vh; color: rgba(255,255,255,0.8); z-index: 30; pointer-events: none; }
    @media (prefers-reduced-motion: reduce) { * { transition: none !important; animation: none !important; } }
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>
  <div id="uiTop"><div id="score" class="scoreBox">0</div></div>
  <div id="highscore">Best: 0</div>
  <div id="gameOverScreen"><div id="finalScore">Game Over</div><button id="restartButton">Neustart</button></div>

<script>
(function () {
  const canvas = document.getElementById('gameCanvas');
  const ctx = canvas.getContext('2d');
  const scoreEl = document.getElementById('score');
  const uiTop = document.getElementById('uiTop');
  const highscoreEl = document.getElementById('highscore');
  const gameOverScreen = document.getElementById('gameOverScreen');
  const finalScore = document.getElementById('finalScore');
  const restartButton = document.getElementById('restartButton');

  // --- State & Config ---
  let stack = [], currentBlock = null;
  let blockHeight = 0;
  let playArea = { x: 0, width: 0 };
  const MAX_BLOCK_WIDTH_PX = 300;
  const PLAY_AREA_MAX_WIDTH = 900;

  // Speed system (keine permanente Beschleunigung durch Score)
  let baseCrossTime = 1.5; // langsamer Start
  let currentSpeedMultiplier = 1;
  let perfectStreak = 0;
  const perStreakIncrement = 0.06;
  const maxSpeedMultiplier = 1.2;

  // Perfekt-Toleranz: jetzt **dynamisch** (anteilig zur Blockbreite)
  const PERFECT_TOLERANCE_RATIO = 0.14; // 14% der Blockbreite (mind. 8px)
  const PERFECT_TOLERANCE_MIN = 8;

  let cameraOffset = 0;
  let score = 0;
  let gameOver = false;
  let allowInput = true;
  let cheatMode = false;

  let particles = [], planes = [], stars = [], clouds = [], mountains = [];
  let lastTime = 0, planeSpawnTimer = 0;
  let highscore = Number(localStorage.getItem('hochstapler_highscore') || 0);

  // --- Audio (WebAudio Synth) ---
  let audioCtx = null;
  let audioAvailable = false;
  function initAudio() {
    if (audioAvailable) return;
    try {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      audioAvailable = true;
    } catch (e) {
      audioAvailable = false;
      console.warn('Audio nicht verfügbar:', e);
    }
  }
  function resumeAudio() {
    if (!audioAvailable) return Promise.resolve();
    if (audioCtx.state === 'suspended') return audioCtx.resume().catch(()=>{});
    return Promise.resolve();
  }
  function playPlaceSound() {
    if (!audioAvailable) return;
    resumeAudio().then(()=>{
      const now = audioCtx.currentTime;
      const o = audioCtx.createOscillator();
      const g = audioCtx.createGain();
      o.type = 'square';
      o.frequency.setValueAtTime(260, now);
      g.gain.setValueAtTime(0.0001, now);
      g.gain.exponentialRampToValueAtTime(0.08, now + 0.01);
      g.gain.exponentialRampToValueAtTime(0.0001, now + 0.12);
      o.connect(g); g.connect(audioCtx.destination);
      o.start(now); o.stop(now + 0.12);
    }).catch(()=>{});
  }
  function playPerfectSound() {
    if (!audioAvailable) return;
    resumeAudio().then(()=>{
      const now = audioCtx.currentTime;
      // zwei harmonische Oszillatoren für netten Chime
      const o1 = audioCtx.createOscillator(), g1 = audioCtx.createGain();
      const o2 = audioCtx.createOscillator(), g2 = audioCtx.createGain();
      o1.type = 'sine'; o2.type = 'sine';
      o1.frequency.setValueAtTime(880, now); o2.frequency.setValueAtTime(660, now);
      g1.gain.setValueAtTime(0.0001, now); g2.gain.setValueAtTime(0.0001, now);
      g1.gain.exponentialRampToValueAtTime(0.12, now + 0.01); g2.gain.exponentialRampToValueAtTime(0.08, now + 0.01);
      o1.frequency.exponentialRampToValueAtTime(660, now + 0.18);
      o2.frequency.exponentialRampToValueAtTime(520, now + 0.18);
      o1.connect(g1); o2.connect(g2); g1.connect(audioCtx.destination); g2.connect(audioCtx.destination);
      o1.start(now); o2.start(now); o1.stop(now + 0.28); o2.stop(now + 0.28);
    }).catch(()=>{});
  }

  // Sonne startet weiter rechts (initialDayPhase)
  const initialDayPhase = Math.PI / 2;

  // --- Resize & init world ---
  function resize() {
    const dpr = Math.max(1, window.devicePixelRatio || 1);
    canvas.width = Math.round(window.innerWidth * dpr);
    canvas.height = Math.round(window.innerHeight * dpr);
    canvas.style.width = window.innerWidth + 'px';
    canvas.style.height = window.innerHeight + 'px';
    ctx.setTransform(dpr,0,0,dpr,0,0);

    blockHeight = Math.max(18, Math.round(window.innerHeight * 0.045));
    const desiredPlayWidth = Math.min(window.innerWidth * 0.75, PLAY_AREA_MAX_WIDTH);
    playArea.width = Math.max(240, desiredPlayWidth);
    playArea.x = (window.innerWidth - playArea.width) / 2;

    // Score-Position ~ 1/3 Höhe
    uiTop.style.top = Math.round(window.innerHeight * 0.33) + 'px';

    generateBackground();
    resetGame(true);
  }
  window.addEventListener('resize', resize);

  function generateBackground() {
    clouds = [];
    const cloudCount = Math.max(3, Math.round(window.innerWidth / 500));
    for (let i=0;i<cloudCount;i++) clouds.push({ x: Math.random()*window.innerWidth, y: Math.random()*window.innerHeight*0.25 + 20, speed: 20 + Math.random()*60 });
    mountains = [];
    const mCount = 6;
    for (let i=0;i<mCount;i++){
      mountains.push({ x: (i)*(window.innerWidth/(mCount-1)), width: window.innerWidth*(0.6 + Math.random()*0.6), height: 160 + Math.random()*160, offset: Math.random()*60 });
    }
    stars = [];
    const starCount = Math.round(window.innerWidth / 50);
    for (let i=0;i<starCount;i++) stars.push({ x: Math.random()*window.innerWidth, y: Math.random()*window.innerHeight*0.45, size: Math.random()*1.6+0.6, alpha: 0.5 + Math.random()*0.5 });
  }

  function createBlock(y, width, fromLeft = true) {
    width = Math.min(width, MAX_BLOCK_WIDTH_PX, playArea.width * 0.8);
    return { x: fromLeft ? (playArea.x - width) : (playArea.x + playArea.width), y, width, height: blockHeight, fromLeft, hue: Math.random()*360, glow: 0 };
  }

  function resetGame(keep=false) {
    gameOver = false; allowInput = false; setTimeout(()=>allowInput = true, 220);
    stack = [];
    const initialWidth = Math.min(playArea.width * 0.45, MAX_BLOCK_WIDTH_PX);
    const startY = window.innerHeight - blockHeight - 40;
    stack.push({ x: playArea.x + (playArea.width - initialWidth)/2, y: startY, width: initialWidth, height: blockHeight, hue: Math.random()*360, glow: 0 });
    score = 0; cameraOffset = 0;
    currentBlock = createBlock(stack[0].y - blockHeight, stack[0].width, Math.random() < 0.5);
    updateUI();
    particles = []; planes = []; planeSpawnTimer = 1.2 + Math.random()*3;
    gameOverScreen.style.display = 'none';
    currentSpeedMultiplier = 1; perfectStreak = 0;
    lastTime = performance.now();
  }

  function updateUI() { scoreEl.innerText = score; highscoreEl.innerText = 'Best: ' + highscore; }

  function computeBaseSpeed() {
    const pxPerSecond = playArea.width / baseCrossTime;
    return pxPerSecond * currentSpeedMultiplier;
  }

  function update(dt) {
    if (gameOver) return;
    const speed = computeBaseSpeed();
    if (currentBlock.fromLeft) {
      currentBlock.x += speed * dt;
      if (currentBlock.x > (playArea.x + playArea.width - currentBlock.width)) { currentBlock.fromLeft = false; currentBlock.x = playArea.x + playArea.width - currentBlock.width; }
    } else {
      currentBlock.x -= speed * dt;
      if (currentBlock.x < playArea.x) { currentBlock.fromLeft = true; currentBlock.x = playArea.x; }
    }

    clouds.forEach(c=>{ c.x += c.speed * dt; if (c.x > window.innerWidth + 100) c.x = -120; });

    planeSpawnTimer -= dt;
    if (planeSpawnTimer <= 0) { spawnPlane(); planeSpawnTimer = 3 + Math.random()*6; }
    planes.forEach(p => p.x += p.vx * dt);
    planes = planes.filter(p => (p.vx > 0 && p.x < window.innerWidth + 300) || (p.vx < 0 && p.x > -300));

    for (let p of particles) { p.x += p.vx * dt; p.y += p.vy * dt; p.life -= dt * 1000; }
    particles = particles.filter(p => p.life > 0);

    for (let b of stack) if (b.glow > 0) b.glow -= dt * 1000;
    if (currentBlock && currentBlock.glow > 0) currentBlock.glow -= dt * 1000;

    // Kamera: startet erst wenn Turm die Hälfte des Bildschirms hoch ist
    const topBlock = stack[stack.length - 1];
    const topScreenY = topBlock.y - cameraOffset;
    const threshold = window.innerHeight / 2;
    let targetCam = cameraOffset;
    if (topScreenY < threshold) targetCam = topBlock.y - threshold;
    cameraOffset += (targetCam - cameraOffset) * Math.min(1, dt * 6);
  }

  function draw() {
    // Tageszyklus: am Anfang länger
    const baseCycleBlocks = 12;
    const extra = Math.max(0, 40 - score);
    const cycleBlocks = baseCycleBlocks + extra;
    const t = ((score % cycleBlocks) / cycleBlocks) * Math.PI * 2 + initialDayPhase;
    const dayFactor = (Math.sin(t - Math.PI/2) + 1) / 2;

    const topColor = lerpColor({h:210,s:85,l:62}, {h:260,s:30,l:10}, 1 - dayFactor);
    const bottomColor = lerpColor({h:200,s:90,l:85},{h:265,s:40,l:7}, 1 - dayFactor);

    const g = ctx.createLinearGradient(0,0,0,window.innerHeight);
    g.addColorStop(0, topColor); g.addColorStop(1, bottomColor);
    ctx.fillStyle = g; ctx.fillRect(0,0,window.innerWidth,window.innerHeight);

    // Sonne/Mond
    const arcRadiusX = window.innerWidth * 0.45;
    const arcRadiusY = window.innerHeight * 0.28;
    const centerX = window.innerWidth * 0.5;
    const centerY = window.innerHeight * 0.08 + arcRadiusY*0.2;
    const sunX = centerX + Math.cos(t - Math.PI/2) * arcRadiusX;
    const sunY = centerY + Math.sin(t - Math.PI/2) * arcRadiusY;
    const isDay = Math.sin(t) > -0.05;
    if (isDay) {
      const sunRad = 36 + 12 * dayFactor;
      const grad = ctx.createRadialGradient(sunX, sunY, 0, sunX, sunY, sunRad*1.8);
      grad.addColorStop(0, 'rgba(255, 240, 160, 1)');
      grad.addColorStop(0.4, 'rgba(255,200,70,0.5)');
      grad.addColorStop(1, 'rgba(255,200,70,0)');
      ctx.fillStyle = grad; ctx.beginPath(); ctx.arc(sunX, sunY, sunRad*1.6, 0, Math.PI*2); ctx.fill();
      ctx.fillStyle = 'rgba(255, 230, 120, 1)'; ctx.beginPath(); ctx.arc(sunX, sunY, 18, 0, Math.PI*2); ctx.fill();
    } else {
      const moonRad = 20; ctx.fillStyle = 'rgba(235,240,255,0.95)'; ctx.beginPath(); ctx.arc(sunX, sunY, moonRad, 0, Math.PI*2); ctx.fill();
      ctx.fillStyle = 'rgba(200,205,220,0.85)'; ctx.beginPath(); ctx.arc(sunX+6, sunY-4, 5, 0, Math.PI*2); ctx.fill();
      ctx.fillStyle = 'white';
      for (let s of stars) { ctx.globalAlpha = s.alpha * (0.6 + 0.4*Math.random()); ctx.fillRect(s.x, s.y, s.size, s.size); }
      ctx.globalAlpha = 1;
    }

    // planes
    for (let p of planes) drawPlane(p);

    // mountains: peaks point up; parallax; fill width
    ctx.save();
    for (let i=0;i<mountains.length;i++){
      const m = mountains[i];
      const par = 0.15 + i*0.05;
      const mx = m.x;
      const baseY = window.innerHeight - 60 - cameraOffset * par;
      ctx.fillStyle = `rgba(40,60,35,${0.9 - i*0.08})`;
      ctx.beginPath();
      ctx.moveTo(mx - m.width/2, baseY);
      ctx.lineTo(mx, baseY - m.height);
      ctx.lineTo(mx + m.width/2, baseY);
      ctx.closePath(); ctx.fill();
    }
    ctx.restore();

    // clouds (in front)
    ctx.save(); ctx.globalAlpha = 0.95;
    for (let c of clouds) { const cy = c.y - cameraOffset * 0.05; drawCloud(c.x, cy); }
    ctx.restore();

    // --- Boden-Fix: ground top folgt der größten Mountain-par, so dass keine Lücke entsteht ---
    const maxPar = 0.15 + (mountains.length - 1) * 0.05;
    const groundTop = window.innerHeight - 60 - cameraOffset * maxPar;
    ctx.fillStyle = '#2c6b2c';
    ctx.fillRect(0, groundTop, window.innerWidth, window.innerHeight - groundTop);

    // play area outline
    ctx.save(); ctx.strokeStyle = 'rgba(255,255,255,0.06)'; ctx.lineWidth = 2;
    roundRect(ctx, playArea.x+2, 60, playArea.width-4, window.innerHeight - 120, 8); ctx.stroke(); ctx.restore();

    // draw stacked blocks + moving block
    for (let b of stack) drawBlock(b, cameraOffset);
    if (currentBlock) drawBlock(currentBlock, cameraOffset);

    // particles on top
    for (let p of particles) { ctx.fillStyle = p.color; ctx.beginPath(); ctx.arc(p.x, p.y - cameraOffset, p.size, 0, Math.PI*2); ctx.fill(); }
  }

  function drawBlock(b, cameraOffsetLocal) {
    const x = b.x, y = b.y - cameraOffsetLocal;
    if (b.glow > 0) {
      ctx.save();
      ctx.shadowColor = 'rgba(255,220,140,0.95)';
      ctx.shadowBlur = 24;
      ctx.fillStyle = `hsl(${b.hue},72%,${b.glow>200 ? 60 : 48}%)`;
      roundRectFill(ctx, x, y, b.width, b.height, 3);
      ctx.restore();
    } else {
      ctx.fillStyle = `hsl(${b.hue},72%,46%)`;
      roundRectFill(ctx, x, y, b.width, b.height, 3);
    }
    ctx.fillStyle = 'rgba(255,255,255,0.04)'; ctx.fillRect(x+4, y+2, Math.max(0, b.width-8), Math.min(4, b.height/2));
  }

  function spawnPlane() {
    const fromLeft = Math.random() < 0.5;
    const y = 40 + Math.random() * (window.innerHeight * 0.25);
    const vx = (120 + Math.random()*200) * (fromLeft ? 1 : -1);
    const x = fromLeft ? -80 : window.innerWidth + 80;
    planes.push({ x, y, vx, hue: Math.random()*360, wobble: Math.random()*40 });
  }
  function drawPlane(p) {
    ctx.save(); ctx.translate(p.x, p.y);
    const dir = p.vx > 0 ? 1 : -1; ctx.scale(dir,1);
    ctx.fillStyle = 'rgba(220,220,220,0.95)'; ctx.beginPath(); ctx.moveTo(-18,0); ctx.lineTo(18,0); ctx.lineTo(10,-6); ctx.lineTo(6,0); ctx.lineTo(10,6); ctx.closePath(); ctx.fill();
    ctx.fillStyle = 'rgba(180,180,180,0.9)'; ctx.fillRect(-22,-2,6,4); ctx.restore();
  }

  // Platzieren (Benutzeraktion)
  function placeBlock() {
    if (!allowInput || gameOver) return;
    // AudioContext initialisieren beim ersten Nutzerklick
    initAudio();

    const last = stack[stack.length-1];
    const startX = Math.max(currentBlock.x, last.x);
    const endX = Math.min(currentBlock.x + currentBlock.width, last.x + last.width);
    let overlap = endX - startX;

    if (overlap <= 0 && !cheatMode) {
      gameOver = true; finalScore.innerText = 'Game Over — Punkte: ' + score; gameOverScreen.style.display = 'flex';
      if (score > highscore) { highscore = score; localStorage.setItem('hochstapler_highscore', highscore); highscoreEl.innerText = 'Best: ' + highscore; }
      return;
    }

    // dynamische Toleranz (leichter perfekt)
    const tolerancePx = Math.max(PERFECT_TOLERANCE_MIN, Math.round(currentBlock.width * PERFECT_TOLERANCE_RATIO));
    const misalignment = Math.abs(currentBlock.x - last.x);
    let isPerfect = false;

    if (cheatMode || misalignment <= tolerancePx) {
      // Perfekt: snap
      currentBlock.x = last.x;
      currentBlock.width = last.width;
      currentBlock.hue = last.hue;
      overlap = last.width;
      isPerfect = true;
      currentBlock.glow = 600;
      spawnParticles(currentBlock.x + currentBlock.width/2, currentBlock.y + currentBlock.height/2, `hsl(${currentBlock.hue},72%,60%)`);
      playPerfectSound();

      // Geschwindigkeit nur bei Perfekt erhöhen (stackable, mit Obergrenze)
      perfectStreak++;
      const added = Math.min(maxSpeedMultiplier - 1, perStreakIncrement * perfectStreak);
      currentSpeedMultiplier = 1 + added;

    } else {
      // normaler Cut
      currentBlock.width = overlap;
      currentBlock.x = startX;
      playPlaceSound();

      // Reset der Perfekt-Geschwindigkeit wenn Fehler
      perfectStreak = 0;
      currentSpeedMultiplier = 1;
    }

    stack.push(currentBlock);
    score++; updateUI();

    // nächste Ebene
    currentBlock = createBlock(currentBlock.y - blockHeight, currentBlock.width, Math.random() < 0.5);
  }

  function spawnParticles(x, y, color) {
    for (let i=0;i<18;i++){
      const ang = Math.random()*Math.PI*2;
      const speed = 40 + Math.random()*160;
      particles.push({ x: x + (Math.random()-0.5)*12, y: y + (Math.random()-0.5)*12, vx: Math.cos(ang)*speed, vy: Math.sin(ang)*speed - 40, size: 1 + Math.random()*3, color, life: 600 + Math.random()*800 });
    }
  }

  // Input
  window.addEventListener('click', (e) => { placeBlock(); });
  window.addEventListener('touchstart', (e) => { placeBlock(); e.preventDefault(); }, {passive:false});
  window.addEventListener('keydown', (e) => { if (e.code === 'Space') { e.preventDefault(); placeBlock(); } if (e.key.toLowerCase() === 'e') { cheatMode = !cheatMode; console.log('Cheat:', cheatMode); } });
  restartButton.addEventListener('click', () => { resetGame(); });

  function loop(ts) {
    const dt = Math.min(40, ts - lastTime) / 1000;
    lastTime = ts;
    update(dt);
    draw();
    requestAnimationFrame(loop);
  }

  // helpers
  function roundRectFill(ctx, x, y, w, h, r) { ctx.beginPath(); ctx.moveTo(x+r,y); ctx.arcTo(x+w,y,x+w,y+h,r); ctx.arcTo(x+w,y+h,x,y+h,r); ctx.arcTo(x,y+h,x,y,r); ctx.arcTo(x,y,x+w,y,r); ctx.closePath(); ctx.fill(); }
  function roundRect(ctx, x, y, w, h, r) { ctx.beginPath(); ctx.moveTo(x+r,y); ctx.arcTo(x+w,y,x+w,y+h,r); ctx.arcTo(x+w,y+h,x,y+h,r); ctx.arcTo(x,y+h,x,y,r); ctx.arcTo(x,y,x+w,y,r); ctx.closePath(); }
  function drawCloud(x,y) { ctx.save(); ctx.fillStyle='rgba(255,255,255,0.95)'; ctx.beginPath(); ctx.ellipse(x,y,50,26,0,0,Math.PI*2); ctx.ellipse(x+34,y+6,32,18,0,0,Math.PI*2); ctx.ellipse(x-32,y+4,28,16,0,0,Math.PI*2); ctx.fill(); ctx.restore(); }
  function lerp(a,b,t){ return a + (b-a)*t; }
  function hslToString(h,s,l) { return `hsl(${Math.round(h)}, ${Math.round(s)}%, ${Math.round(l)}%)`; }
  function lerpColor(a,b,t){ return hslToString( lerp(a.h,b.h,t), lerp(a.s,b.s,t), lerp(a.l,b.l,t) ); }

  // init
  resize();
  lastTime = performance.now();
  requestAnimationFrame(loop);

})();
</script>
</body>
</html>
