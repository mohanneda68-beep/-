# -<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>لعبة الثعبان</title>
<meta name="claude:search" content="لعبة الثعبان الكلاسيكية (Snake) بواجهة عربية. يتحكم اللاعب في ثعبان يأكل الطعام ويكبر دون أن يصطدم بالجدران أو بنفسه. تعمل بالسحب على الشاشة أو بأزرار الاتجاه أو بالأسهم، وتحفظ أعلى نتيجة. تشبه لعبة Snake القديمة على الهواتف.">
<style>
:root{
  --bg:#f4f6f1; --card:#ffffff; --text:#1d2a1f; --muted:#6a7a6c;
  --board:#e6ece1; --grid:#dbe3d5; --snake:#2e7d32; --head:#1b5e20; --food:#e53935; --accent:#2e7d32; --accent-text:#ffffff;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#111712; --card:#1a231b; --text:#e8f0e8; --muted:#93a595;
    --board:#0f1610; --grid:#182118; --snake:#66bb6a; --head:#a5d6a7; --food:#ff6b6b; --accent:#66bb6a; --accent-text:#0d1a0e;
  }
}
:root[data-theme="dark"]{
  --bg:#111712; --card:#1a231b; --text:#e8f0e8; --muted:#93a595;
  --board:#0f1610; --grid:#182118; --snake:#66bb6a; --head:#a5d6a7; --food:#ff6b6b; --accent:#66bb6a; --accent-text:#0d1a0e;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Tahoma,sans-serif}
body{min-height:100vh;display:flex;justify-content:center;padding:16px}
.app{width:100%;max-width:440px;display:flex;flex-direction:column;gap:12px}
h1{margin:0;font-size:22px;text-align:center}
.scores{display:flex;gap:10px}
.box{flex:1;background:var(--card);border-radius:14px;padding:10px 14px;text-align:center}
.box small{display:block;color:var(--muted);font-size:12px}
.box b{font-size:22px}
.wrap{position:relative;background:var(--card);border-radius:16px;padding:8px}
canvas{display:block;width:100%;height:auto;aspect-ratio:1/1;border-radius:10px;background:var(--board);touch-action:none}
.overlay{position:absolute;inset:8px;border-radius:10px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;background:rgba(0,0,0,.45);color:#fff;text-align:center;padding:16px}
.overlay.hidden{display:none}
.overlay h2{margin:0;font-size:24px}
.overlay p{margin:0;font-size:14px;opacity:.9}
button{font:inherit;border:0;cursor:pointer}
.btn{background:var(--accent);color:var(--accent-text);padding:12px 28px;border-radius:12px;font-weight:700;font-size:16px}
.pad{display:grid;grid-template-columns:repeat(3,64px);grid-template-rows:repeat(2,56px);gap:8px;justify-content:center;direction:ltr}
.pad button{background:var(--card);color:var(--text);border-radius:12px;font-size:22px}
.pad button:active{background:var(--accent);color:var(--accent-text)}
.pad .up{grid-column:2;grid-row:1}
.pad .left{grid-column:1;grid-row:2}
.pad .down{grid-column:2;grid-row:2}
.pad .right{grid-column:3;grid-row:2}
.tools{display:flex;justify-content:center;gap:10px}
.tools button{background:var(--card);color:var(--text);padding:8px 16px;border-radius:10px;font-size:14px}
</style>
</head>
<body>
<div class="app">
  <h1>🐍 لعبة الثعبان</h1>
  <div class="scores">
    <div class="box"><small>النقاط</small><b id="score">0</b></div>
    <div class="box"><small>أعلى نتيجة</small><b id="best">0</b></div>
  </div>
  <div class="wrap">
    <canvas id="c" width="400" height="400"></canvas>
    <div class="overlay" id="ov">
      <h2 id="ovTitle">جاهز؟</h2>
      <p id="ovText">اسحب على اللوحة أو استخدم الأزرار أو الأسهم للتحكم</p>
      <button class="btn" id="startBtn">ابدأ اللعب</button>
    </div>
  </div>
  <div class="pad">
    <button class="up" data-d="up" aria-label="أعلى">▲</button>
    <button class="left" data-d="left" aria-label="يسار">◀</button>
    <button class="down" data-d="down" aria-label="أسفل">▼</button>
    <button class="right" data-d="right" aria-label="يمين">▶</button>
  </div>
  <div class="tools"><button id="pauseBtn">⏸ إيقاف مؤقت</button></div>
</div>
<script>
(function(){
  var N = 20, canvas = document.getElementById('c'), ctx = canvas.getContext('2d');
  var CS = canvas.width / N;
  var scoreEl = document.getElementById('score'), bestEl = document.getElementById('best');
  var ov = document.getElementById('ov'), ovTitle = document.getElementById('ovTitle'), ovText = document.getElementById('ovText');
  var startBtn = document.getElementById('startBtn'), pauseBtn = document.getElementById('pauseBtn');
  var snake, dir, nextDir, food, score, best = 0, timer = null, running = false, paused = false;
  var DIRS = {up:{x:0,y:-1}, down:{x:0,y:1}, left:{x:-1,y:0}, right:{x:1,y:0}};

  try { best = parseInt(localStorage.getItem('snake-best') || '0', 10) || 0; } catch (e) { best = 0; }
  bestEl.textContent = best;

  function css(n){ return getComputedStyle(document.documentElement).getPropertyValue(n).trim(); }

  function reset(){
    snake = [{x:10,y:10},{x:9,y:10},{x:8,y:10}];
    dir = DIRS.right; nextDir = dir; score = 0;
    scoreEl.textContent = 0;
    placeFood(); draw();
  }

  function placeFood(){
    var free = [];
    for (var x = 0; x < N; x++) for (var y = 0; y < N; y++) {
      if (!snake.some(function(s){ return s.x === x && s.y === y; })) free.push({x:x,y:y});
    }
    food = free.length ? free[Math.floor(Math.random() * free.length)] : null;
  }

  function speed(){ return Math.max(60, 140 - Math.floor(score / 5) * 8); }

  function loop(){
    if (!running || paused) return;
    dir = nextDir;
    var h = {x: snake[0].x + dir.x, y: snake[0].y + dir.y};
    var hitWall = h.x < 0 || h.y < 0 || h.x >= N || h.y >= N;
    var willGrow = food && h.x === food.x && h.y === food.y;
    var body = willGrow ? snake : snake.slice(0, -1);
    var hitSelf = body.some(function(s){ return s.x === h.x && s.y === h.y; });
    if (hitWall || hitSelf) return gameOver();
    snake.unshift(h);
    if (willGrow) {
      score++; scoreEl.textContent = score;
      placeFood();
      clearInterval(timer); timer = setInterval(loop, speed());
      if (!food) return gameOver(true);
    } else snake.pop();
    draw();
  }

  function draw(){
    ctx.fillStyle = css('--board'); ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.strokeStyle = css('--grid'); ctx.lineWidth = 1;
    for (var i = 1; i < N; i++) {
      ctx.beginPath(); ctx.moveTo(i * CS, 0); ctx.lineTo(i * CS, canvas.height); ctx.stroke();
      ctx.beginPath(); ctx.moveTo(0, i * CS); ctx.lineTo(canvas.width, i * CS); ctx.stroke();
    }
    if (food) {
      ctx.fillStyle = css('--food');
      ctx.beginPath(); ctx.arc(food.x * CS + CS / 2, food.y * CS + CS / 2, CS * 0.36, 0, Math.PI * 2); ctx.fill();
    }
    snake.forEach(function(s, i){
      ctx.fillStyle = i === 0 ? css('--head') : css('--snake');
      var p = 1.5;
      ctx.beginPath();
      if (ctx.roundRect) ctx.roundRect(s.x * CS + p, s.y * CS + p, CS - 2 * p, CS - 2 * p, 6); else ctx.rect(s.x * CS + p, s.y * CS + p, CS - 2 * p, CS - 2 * p);
      ctx.fill();
    });
    var hd = snake[0];
    ctx.fillStyle = '#fff';
    var ex = dir.x * 3, ey = dir.y * 3;
    [[-4, -4], [4, -4]].forEach(function(o){
      var ox = dir.x !== 0 ? 0 : o[0], oy = dir.x !== 0 ? o[0] : 0;
      ctx.beginPath(); ctx.arc(hd.x * CS + CS / 2 + ox + ex, hd.y * CS + CS / 2 + oy + ey, 2.2, 0, Math.PI * 2); ctx.fill();
    });
  }

  function start(){
    reset(); running = true; paused = false;
    ov.classList.add('hidden'); pauseBtn.textContent = '⏸ إيقاف مؤقت';
    clearInterval(timer); timer = setInterval(loop, speed());
  }

  function gameOver(won){
    running = false; clearInterval(timer);
    if (score > best) {
      best = score; bestEl.textContent = best;
      try { localStorage.setItem('snake-best', String(best)); } catch (e) {}
    }
    ovTitle.textContent = won ? '🎉 فزت!' : 'انتهت اللعبة';
    ovText.textContent = 'نقاطك: ' + score + ' · أعلى نتيجة: ' + best;
    startBtn.textContent = 'العب مجددًا';
    ov.classList.remove('hidden');
  }

  function togglePause(){
    if (!running) return;
    paused = !paused;
    pauseBtn.textContent = paused ? '▶ متابعة' : '⏸ إيقاف مؤقت';
  }

  function turn(name){
    var d = DIRS[name];
    if (!running || paused || !d) return;
    if (d.x === -dir.x && d.y === -dir.y) return;
    nextDir = d;
  }

  startBtn.addEventListener('click', start);
  pauseBtn.addEventListener('click', togglePause);
  document.querySelectorAll('.pad button').forEach(function(b){
    b.addEventListener('pointerdown', function(e){ e.preventDefault(); turn(b.dataset.d); });
  });

  var keyMap = {ArrowUp:'up', ArrowDown:'down', ArrowLeft:'left', ArrowRight:'right', w:'up', s:'down', a:'left', d:'right'};
  document.addEventListener('keydown', function(e){
    if (e.key === ' ') { e.preventDefault(); if (!running) start(); else togglePause(); return; }
    var n = keyMap[e.key];
    if (n) { e.preventDefault(); turn(n); }
  });

  var sx = 0, sy = 0, touching = false;
  canvas.addEventListener('pointerdown', function(e){ sx = e.clientX; sy = e.clientY; touching = true; });
  canvas.addEventListener('pointermove', function(e){
    if (!touching) return;
    var dx = e.clientX - sx, dy = e.clientY - sy;
    if (Math.abs(dx) < 18 && Math.abs(dy) < 18) return;
    if (Math.abs(dx) > Math.abs(dy)) turn(dx > 0 ? 'right' : 'left'); else turn(dy > 0 ? 'down' : 'up');
    sx = e.clientX; sy = e.clientY;
  });
  window.addEventListener('pointerup', function(){ touching = false; });
  window.addEventListener('pointercancel', function(){ touching = false; });

  reset();
})();
</script>
</body>
</html>