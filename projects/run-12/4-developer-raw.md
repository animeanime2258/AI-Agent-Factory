```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>بازی Stack</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,Helvetica,sans-serif;max-width:100%;overflow-x:hidden;background:#111;color:#eee;text-align:center}
#header{padding:0.5rem;background:#222}
#score{font-size:1.2rem;margin:0.3rem 0}
#controls button{margin:0.3rem;padding:0.5rem 1rem;font-size:1rem;border:none;border-radius:4px;background:#444;color:#fff;cursor:pointer}
#controls button:active{background:#555}
canvas{display:block;margin:auto;background:#000;width:100%;max-width:100%;height:auto}
#gameOver{position:absolute;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.8);display:flex;flex-direction:column;justify-content:center;align-items:center;color:#fff;visibility:hidden}
#gameOver button{margin-top:1rem;padding:0.5rem 1rem;font-size:1rem;background:#28a745;color:#fff;border:none;border-radius:4px;cursor:pointer}
#gameOver button:active{background:#218838}
.ltr{direction:ltr}
</style>
</head>
<body>

<div id="header">
    <h1>Stack</h1>
    <div id="score">امتیاز: <span id="curScore">0</span> / بهترین: <span id="bestScore">0</span></div>
</div>

<div id="controls">
    <button id="startBtn">شروع</button>
    <button id="muteBtn">صدا خاموش</button>
</div>

<canvas id="gameCanvas"></canvas>

<div id="gameOver">
    <div style="font-size:1.5rem;margin-bottom:0.5rem;">بازی تمام شد</div>
    <div>امتیاز شما: <span id="finalScore">0</span></div>
    <button id="restartBtn">شروع مجدد</button>
</div>

<script>
(() => {
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const startBtn = document.getElementById('startBtn');
    const muteBtn = document.getElementById('muteBtn');
    const restartBtn = document.getElementById('restartBtn');
    const gameOverDiv = document.getElementById('gameOver');
    const curScoreSpan = document.getElementById('curScore');
    const bestScoreSpan = document.getElementById('bestScore');
    const finalScoreSpan = document.getElementById('finalScore');

    let width, height;
    let blockHeight = 30;
    let speed = 200; // px/s
    let direction = 1;
    let movingX = 0;
    let tower = [];
    let currentBlock = null;
    let animationId = null;
    let lastTime = 0;
    let score = 0;
    let bestScore = parseInt(localStorage.getItem('stackBestScore'))||0;
    let audioCtx, beepGain;
    let muted = false;

    const resize = () => {
        width = Math.min(window.innerWidth, 600);
        height = window.innerHeight * 0.7;
        canvas.width = width;
        canvas.height = height;
    };
    resize();
    window.addEventListener('resize', resize);

    const playBeep = (freq, dur) => {
        if (muted) return;
        if (!audioCtx) {
            audioCtx = new (window.AudioContext||window.webkitAudioContext)();
            beepGain = audioCtx.createGain();
            beepGain.connect(audioCtx.destination);
            beepGain.gain.value = 0.2;
        }
        const osc = audioCtx.createOscillator();
        osc.frequency.value = freq;
        osc.connect(beepGain);
        osc.start();
        osc.stop(audioCtx.currentTime + dur/1000);
    };

    const resetGame = () => {
        tower = [];
        movingX = 0;
        direction = 1;
        speed = 200;
        score = 0;
        curScoreSpan.textContent = score;
        currentBlock = {x:0, y:height-blockHeight, w:width*0.6, h:blockHeight, hue:0};
        tower.push({...currentBlock});
    };

    const startGame = () => {
        resetGame();
        gameOverDiv.style.visibility = 'hidden';
        lastTime = 0;
        animationId = requestAnimationFrame(gameLoop);
    };

    const endGame = () => {
        cancelAnimationFrame(animationId);
        finalScoreSpan.textContent = score;
        gameOverDiv.style.visibility = 'visible';
        if (score > bestScore) {
            bestScore = score;
            localStorage.setItem('stackBestScore', bestScore);
            bestScoreSpan.textContent = bestScore;
        }
    };

    const gameLoop = (timestamp) => {
        if (!lastTime) lastTime = timestamp;
        const delta = (timestamp - lastTime) / 1000;
        lastTime = timestamp;

        // move current block
        movingX += direction * speed * delta;
        if (movingX + currentBlock.w > width) { direction = -1; movingX = width - currentBlock.w; }
        if (movingX < 0) { direction = 1; movingX = 0; }

        // clear
        ctx.clearRect(0,0,width,height);

        // draw tower
        for (let i=0;i<tower.length;i++){
            const b = tower[i];
            ctx.fillStyle = `hsl(${b.hue},80%,50%)`;
            ctx.fillRect(b.x,b.y,b.w,b.h);
        }

        // draw moving block
        ctx.fillStyle = `hsl(${currentBlock.hue},80%,50%)`;
        ctx.fillRect(movingX,currentBlock.y,currentBlock.w,currentBlock.h);

        requestAnimationFrame(gameLoop);
    };

    const placeBlock = () => {
        const prev = tower[tower.length-1];
        const diff = Math.abs(movingX - prev.x);
        if (diff <= 4) {
            // perfect
            playBeep(800,150);
        } else {
            playBeep(200,200);
        }
        // calculate overlap
        const newX = Math.max(movingX, prev.x);
        const newW = Math.min(movingX+currentBlock.w, prev.x+prev.w) - newX;
        if (newW <= 0) { endGame(); return; }

        // cut block
        currentBlock = {
            x:newX,
            y:prev.y - blockHeight,
            w:newW,
            h:blockHeight,
            hue:(prev.hue+30)%360
        };
        tower.push({...currentBlock});
        movingX = 0;
        direction = 1;
        speed *= 1.03; // increase speed
        score++;
        curScoreSpan.textContent = score;
        playBeep(400,100);
    };

    canvas.addEventListener('touchstart', (e)=>{ e.preventDefault(); placeBlock(); });
    canvas.addEventListener('mousedown', (e)=>{ e.preventDefault(); placeBlock(); });

    startBtn.addEventListener('click', startGame);
    restartBtn.addEventListener('click', startGame);
    muteBtn.addEventListener('click', ()=>{ muted=!muted; muteBtn.textContent=muted?'صدا روشن':'صدا خاموش'; });

    // init display
    bestScoreSpan.textContent = bestScore;
})();
</script>

</body>
</html>
```
