<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ChIFS - Learn Smarter | Protected</title>
<style>
/* ANTI-COPY PROTECTION */
body{-webkit-user-select:none;user-select:none;-webkit-touch-callout:none}
img{pointer-events:none;-webkit-user-drag:none}
input,select,textarea{-webkit-user-select:text;user-select:text}
</style>
<style>
body{font-family:Arial,sans-serif;margin:0;background:#f0f4ff;color:#222;text-align:center}
.header{background:linear-gradient(135deg,#1e3a8a,#2563eb);color:white;padding:30px 15px}
.header h1{font-size:36px;margin:10px 0;animation:pulse 2s infinite}
.header p{font-size:18px}
.logo{font-size:60px}
.badge{background:#facc15;color:#111;padding:6px 14px;border-radius:20px;font-weight:bold;display:inline-block;margin:10px 0}
.card{background:white;margin:15px;padding:20px;border-radius:15px;box-shadow:0 2px 10px rgba(0,0,0,0.08);text-align:left}
.card h2{text-align:center;color:#1e3a8a}
.price-box{display:flex;gap:10px;flex-wrap:wrap;justify-content:center}
.price{background:#eef2ff;border:2px solid #2563eb;border-radius:12px;padding:15px;width:45%;min-width:140px;text-align:center}
.price h3{margin:5px 0;color:#1e3a8a}
.price p{font-size:22px;font-weight:bold;margin:5px 0}
.btn{display:block;background:#25D366;color:white;text-decoration:none;padding:15px;border-radius:10px;font-weight:bold;font-size:18px;margin:15px;text-align:center}
.btn-blue{background:#2563eb}
input,select{width:100%;padding:12px;margin:8px 0;border-radius:8px;border:1px solid #ccc;box-sizing:border-box}
label{font-weight:bold}
.footer{background:#111;color:white;padding:20px;font-size:14px}
.toolbtn{padding:9px 12px;border-radius:8px;border:none;color:white;font-weight:bold;margin:3px}
@keyframes float{0%{transform:translateY(0)}50%{transform:translateY(-10px)}100%{transform:translateY(0)}}
@keyframes pulse{0%{transform:scale(1)}50%{transform:scale(1.05)}100%{transform:scale(1)}}
</style>
</head>
<body>

<!-- ANIMATED OPENING - ALL SIMULATIONS -->
<div class="header" style="position:relative;overflow:hidden">
<div style="font-size:30px;animation:float 3s infinite">⚛️ 🧪 📐 🔬 🧲 🧬</div>
<div class="logo">🎓</div>
<div class="badge">15</div>
<h1>ChIFS - Learn Smarter!</h1>
<p>Physics • Chemistry • Biology • Mathematics</p>
<p>NECTA Form 1-4 & Cambridge Checkpoint to A-Level</p>
<p style="font-size:13px;background:rgba(0,0,0,0.3);display:inline-block;padding:5px 10px;border-radius:10px">🔒 Protected Content © MUYABI MKANJABI SOSTENES</p><br>

<canvas id="sim" width="320" height="130" style="background:rgba(255,255,255,0.2);border-radius:15px;width:100%;max-width:420px"></canvas>
<p style="font-size:13px">👆 Live: Bouncing Ball + Pendulum + Orbiting Atom</p>

<canvas id="sim2" width="320" height="130" style="background:rgba(0,0,0,0.25);border-radius:15px;width:100%;max-width:420px"></canvas>
<p style="font-size:13px">👆 Live: Maths Graph y=2x+1 Drawing Itself + H2 + O2 Bubbling → H2O</p>

<a class="btn" style="background:#facc15;color:#111;margin:10px auto;max-width:300px" href="#board">✏️ Try Interactive Board ↓</a>
<a class="btn" style="background:#25D366;margin:10px auto;max-width:300px" href="#register">📝 REGISTER NOW - Join Free</a>
</div>

<script>
let c=document.getElementById('sim');
let x=c.getContext('2d');
let bx=50, by=50, vx=2, vy=2, angle=0;
function drawSim(){
x.clearRect(0,0,c.width,c.height);
x.fillStyle='#facc15'; x.beginPath(); x.arc(bx,by,12,0,Math.PI*2); x.fill();
bx+=vx; by+=vy;
if(bx>300||bx<15) vx=-vx;
if(by>105||by<15) vy=-vy;
x.fillStyle='white'; x.font='11px Arial'; x.fillText('Physics Ball', bx-25, by+28);
angle+=0.05;
let px=160 + Math.sin(angle)*35;
let py=25 + Math.cos(angle)*35;
x.strokeStyle='white'; x.lineWidth=2; x.beginPath(); x.moveTo(160,25); x.lineTo(px,py); x.stroke();
x.fillStyle='#ef4444'; x.beginPath(); x.arc(px,py,10,0,Math.PI*2); x.fill();
x.fillStyle='white'; x.fillText('Pendulum', 135, 105);
let ax=265, ay=60;
x.strokeStyle='white'; x.beginPath(); x.arc(ax,ay,25,0,Math.PI*2); x.stroke();
x.fillStyle='#22c55e'; x.beginPath(); x.arc(ax,ay,6,0,Math.PI*2); x.fill();
let ex=ax+Math.cos(angle*2)*25;
let ey=ay+Math.sin(angle*2)*25;
x.fillStyle='#60a5fa'; x.beginPath(); x.arc(ex,ey,5,0,Math.PI*2); x.fill();
x.fillStyle='white'; x.fillText('Atom', ax-12, ay+40);
requestAnimationFrame(drawSim);
}
drawSim();
let c2=document.getElementById('sim2');
let y2=c2.getContext('2d');
let t=0;
function drawSim2(){
y2.clearRect(0,0,c2.width,c2.height);
y2.strokeStyle='white'; y2.lineWidth=1;
y2.beginPath(); y2.moveTo(10,110); y2.lineTo(10,10); y2.moveTo(10,110); y2.lineTo(150,110); y2.stroke();
y2.strokeStyle='#facc15'; y2.lineWidth=3; y2.beginPath();
for(let i=0;i<=t;i++){ let gx=10+i; let gy=110-(i*0.6); y2.lineTo(gx,gy); }
y2.stroke();
y2.fillStyle='white'; y2.font='11px Arial'; y2.fillText('Maths: y=2x+1', 15, 125);
t+=0.8; if(t>120) t=0;
y2.fillStyle='#60a5fa'; y2.beginPath(); y2.arc(210,70,10,0,Math.PI*2); y2.fill();
y2.fillStyle='white'; y2.fillText('H2', 202, 73);
y2.fillStyle='#ef4444'; y2.beginPath(); y2.arc(250,70,10,0,Math.PI*2); y2.fill();
y2.fillStyle='white'; y2.fillText('O2', 242, 73);
let bubY = 70 - (t%40);
y2.fillStyle='rgba(255,255,255,0.8)'; y2.beginPath(); y2.arc(230,bubY,4,0,Math.PI*2); y2.fill();
y2.fillStyle='#
