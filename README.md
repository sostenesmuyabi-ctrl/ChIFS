<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ChIFS - Learn Smarter | Protected</title>
<style>
body{-webkit-user-select:none;user-select:none;-webkit-touch-callout:none}
img{pointer-events:none;-webkit-user-drag:none}
input,select,textarea{-webkit-user-select:text;user-select:text}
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

<div class="header">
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
<a class="btn" style="background:#25D366;margin:10px auto;max-width:300px" href="https://forms.gle/MByHLyVHRKSiY4bC6" target="_blank">📝 REGISTER NOW - Tap To Open Form</a>
</div>

<script>
let c=document.getElementById('sim');let x=c.getContext('2d');let bx=50,by=50,vx=2,vy=2,angle=0;
function drawSim(){x.clearRect(0,0,c.width,c.height);x.fillStyle='#facc15';x.beginPath();x.arc(bx,by,12,0,Math.PI*2);x.fill();bx+=vx;by+=vy;if(bx>300||bx<15)vx=-vx;if(by>105||by<15)vy=-vy;x.fillStyle='white';x.font='11px Arial';x.fillText('Physics Ball',bx-25,by+28);angle+=0.05;let px=160+Math.sin(angle)*35;let py=25+Math.cos(angle)*35;x.strokeStyle='white';x.lineWidth=2;x.beginPath();x.moveTo(160,25);x.lineTo(px,py);x.stroke();x.fillStyle='#ef4444';x.beginPath();x.arc(px,py,10,0,Math.PI*2);x.fill();x.fillStyle='white';x.fillText('Pendulum',135,105);let ax=265,ay=60;x.strokeStyle='white';x.beginPath();x.arc(ax,ay,25,0,Math.PI*2);x.stroke();x.fillStyle='#22c55e';x.beginPath();x.arc(ax,ay,6,0,Math.PI*2);x.fill();let ex=ax+Math.cos(angle*2)*25;let ey=ay+Math.sin(angle*2)*25;x.fillStyle='#60a5fa';x.beginPath();x.arc(ex,ey,5,0,Math.PI*2);x.fill();x.fillStyle='white';x.fillText('Atom',ax-12,ay+40);requestAnimationFrame(drawSim);}drawSim();
let c2=document.getElementById('sim2');let y2=c2.getContext('2d');let t=0;
function drawSim2(){y2.clearRect(0,0,c2.width,c2.height);y2.strokeStyle='white';y2.lineWidth=1;y2.beginPath();y2.moveTo(10,110);y2.lineTo(10,10);y2.moveTo(10,110);y2.lineTo(150,110);y2.stroke();y2.strokeStyle='#facc15';y2.lineWidth=3;y2.beginPath();for(let i=0;i<=t;i++){let gx=10+i;let gy=110-(i*0.6);y2.lineTo(gx,gy);}y2.stroke();y2.fillStyle='white';y2.font='11px Arial';y2.fillText('Maths: y=2x+1',15,125);t+=0.8;if(t>120)t=0;y2.fillStyle='#60a5fa';y2.beginPath();y2.arc(210,70,10,0,Math.PI*2);y2.fill();y2.fillStyle='white';y2.fillText('H2',202,73);y2.fillStyle='#ef4444';y2.beginPath();y2.arc(250,70,10,0,Math.PI*2);y2.fill();y2.fillStyle='white';y2.fillText('O2',242,73);let bubY=70-(t%40);y2.fillStyle='rgba(255,255,255,0.8)';y2.beginPath();y2.arc(230,bubY,4,0,Math.PI*2);y2.fill();y2.fillStyle='#22c55e';y2.font='bold 12px Arial';y2.fillText('→ H2O',220,115);requestAnimationFrame(drawSim2);}drawSim2();
</script>

<div class="card"><h2>📚 What We Offer</h2><p>✅ Notes + Past Papers + Answers<br>✅ NECTA & Cambridge Past Papers<br>✅ Interactive Boards + Live Simulations + Quizzes<br>✅ Automatic Registration + WhatsApp Support</p></div>

<div class="card"><h2>💰 Prices</h2><div class="price-box"><div class="price"><h3>NECTA</h3><p>300 TSH</p><span>Form 1-4</span></div><div class="price"><h3>Cambridge</h3><p>500 TSH</p><span>Checkpoint - A-Level</span></div></div><p style="text-align:center"><b>Joining = FREE</b><br>Pay only for materials</p><a class="btn btn-blue" href="https://forms.gle/MByHLyVHRKSiY4bC6" target="_blank">📝 REGISTER NOW - Tap To Open Form</a><a class="btn" style="background:#f59e0b" href="#payment">💳 PAY NOW - See Payment Methods</a><a class="btn" style="background:#7c3aed" href="#board">✏️ GO TO INTERACTIVE BOARD</a></div>

<div class="card" id="payment" style="border:3px solid #facc15">
<h2>💳 HOW TO PAY - Choose Your Method</h2>
<p style="text-align:center">Step 1: Pay &nbsp; Step 2: Send Screenshot on WhatsApp &nbsp; Step 3: Get Materials</p>
<div style="background:#fefce8;padding:15px;border-radius:10px;margin:10px 0"><h3 style="margin:0;color:#dc2626">📱 1. M-PESA (Vodacom)</h3><p><b>Number:</b> 0762 168 461<br><b>Name:</b> MUYABI MKANJABI SOSTENES<br><b>Amount:</b> 300 TSH NECTA / 500 TSH Cambridge</p><p><b>How:</b> M-Pesa > Send Money > Enter Number > Enter Amount > Send</p></div>
<div style="background:#eef2ff;padding:15px;border-radius:10px;margin:10px 0"><h3 style="margin:0;color:#1e3a8a">🏦 2. EQUITY BANK</h3><p><b>Account Number:</b> 3012111342900<br><b>Name:</b> MUYABI MKANJABI SOSTENES<br><b>Amount:</b> 300 TSH NECTA / 500 TSH Cambridge</p><p><b>How:</b> Equity App > Send to Account > Enter 3012111342900</p></div>
<div style="background:#ecfdf5;padding:15px;border-radius:10px;margin:10px 0"><h3 style="margin:0;color:#047857">🏦 3. CRDB BANK</h3><p><b>Account Number:</b> 10298829555<br><b>Name:</b> MUYABI MKANJABI SOSTENES<br><b>Amount:</b> 300 TSH NECTA / 500 TSH Cambridge</p><p><b>How:</b> CRDB App / SimBanking > Transfer > Enter 10298829555</p></div>
<label>Which Method Did You Use?</label><select id="paymethod"><option>M-Pesa - 0762 168 461</option><option>Equity Bank - 3012111342900</option><option>CRDB Bank - 10298829555</option></select>
<label>Amount You Paid (TSH)</label><select id="payamount"><option>300 TSH - NECTA</option><option>500 TSH - Cambridge</option></select>
<button onclick="paid()" style="width:100%;background:#16a34a;color:white;padding:15px;border:none;border-radius:10px;font-size:18px;font-weight:bold;margin-top:10px">✅ I HAVE PAID - SEND SCREENSHOT ON WHATSAPP →</button>
</div>

<div class="card" id="materials"><h2>📚 ChIFS Materials</h2><p style="text-align:center">Register to get materials! Full notes are sent on WhatsApp after payment.</p><p><b>Physics</b><br>• Form 1 Notes - On WhatsApp After Payment<br>• NECTA Past Papers - On WhatsApp After Payment</p><p><b>Chemistry</b><br>• Form 1 Notes - On WhatsApp After Payment</p><p><b>Biology</b><br>• Form 1 Notes - On WhatsApp After Payment</p><p><b>Mathematics</b><br>• Form 1 Notes - On WhatsApp After Payment</p></div>

<div class="card" id="board" style="border:3px solid #7c3aed">
<h2>✏️ Interactive Online Board - Draw Here!</h2>
<p style="text-align:center">Draw Physics diagrams, Maths graphs, Chemistry structures. Use finger or mouse.</p>
<div style="text-align:center">
<button class="toolbtn" style="background:black" onclick="setColor('black')">⚫ Black</button>
<button class="toolbtn" style="background:#dc2626" onclick="setColor('red')">🔴 Red</button>
<button class="toolbtn" style="background:#2563eb" onclick="setColor('blue')">🔵 Blue</button>
<button class="toolbtn" style="background:#16a34a" onclick="setColor('green')">🟢 Green</button>
<button class="toolbtn" style="background:#f59e0b" onclick="setColor('#f59e0b')">🟡 Yellow</button>
<button class="toolbtn" style="background:white;color:#111;border:1px solid #ccc" onclick="setColor('white')">🧽 Eraser</button><br>
<button class="toolbtn" style="background:#111" onclick="setSize(2)">Thin</button>
<button class="toolbtn" style="background:#111" onclick="setSize(5)">Medium</button>
<button class="toolbtn" style="background:#111" onclick="setSize(9)">Thick</button>
<button class="toolbtn" style="background:#ef4444" onclick="clearBoard()">🧹 Clear All</button>
</div>
<canvas id="myBoard" width="700" height="400" style="border:2px solid #2563eb;border-radius:10px;background:white;width:100%;touch-action:none;margin-top:10px"></canvas>
<div style="text-align:center;margin-top:10px"><button class="toolbtn" style="background:#2563eb" onclick="saveBoard()">💾 Download My Drawing</button><a class="btn" style="background:#25D366;margin:10px 0" href="https://wa.me/255762168461?text=Hello%20ChIFS!%20I%20drew%20on%20the%20board.%20I%20will%20send%20screenshot.">📤 Send Drawing To Teacher</a></div>
</div>

<div class="card" id="liveboard"><h2>👩‍🏫 Live Class Board - For Lessons</h2><p>Teacher starts a live board, students join with link.</p><a class="btn btn-blue" href="https://excalidraw.com" target="_blank">🎨 Open Excalidraw - Live Board</a><a class="btn" style="background:#0ea5e9" href="https://whiteboard.fi" target="_blank">📋 Open Whiteboard.fi - Class Board</a></div>

<div class="card" id="quiz" style="border:3px solid #16a34a">
<h2>🧠 Quiz Board - Try Now!</h2>
<p><b>Q1. Physics:</b> Draw a ray diagram for a concave mirror.</p>
<p><b>Q2. Maths:</b> Draw graph of y = 2x + 1</p>
<p><b>Q3. Chemistry:</b> Draw structure of Water H2O</p>
<p><b>Quick Quiz:</b> What is H2O?</p>
<button class="toolbtn" style="background:#2563eb" onclick="checkQuiz('a')">A) Water</button>
<button class="toolbtn" style="background:#2563eb" onclick="checkQuiz('b')">B) Salt</button>
<button class="toolbtn" style="background:#2563eb" onclick="checkQuiz('c')">C) Oxygen</button>
<p id="quizResult" style="font-weight:bold;text-align:center"></p>
</div>

<div class="card" id="register" style="border:3px solid #16a34a">
<h2>📝 REGISTER NOW - Automatic</h2>
<p style="text-align:center">Tap the green button below. Form will open. Fill it. You will be saved automatically. Then come back and pay.</p>
<a class="btn" style="background:#16a34a;margin:10px 0;font-size:20px;padding:18px" href="https://forms.gle/MByHLyVHRKSiY4bC6" target="_blank">✅ OPEN REGISTRATION FORM →</a>
<iframe src="https://docs.google.com/forms/d/e/1FAIpQLSdqc_iAdh8ppmbJDpDlz2dOPwu3DysjvFZIRa0rN-VyeKVuag/viewform?embedded=true" width="100%" height="800" style="border:2px solid #16a34a;border-radius:10px;background:white">Loading... If form doesn't show, tap OPEN REGISTRATION FORM above.</iframe>
<p style="text-align:center">After submitting, come back here:</p>
<a class="btn" style="background:#f59e0b;margin:5px 0" href="#payment">💳 GO TO PAYMENT →</a>
</div>

<a class="btn" href="https://wa.me/255762168461?text=Hello%20ChIFS!%20I%20want%20to%20join.">💬 Chat On WhatsApp - 0762 168 461</a>

<div class="footer"><b>ChIFS - Learn Smarter</b><br>Website: https://sostenesmuyabi-ctrl.github.io/ChIFS/<br>WhatsApp: 0762 168 461<br>M-Pesa: 0762 168 461 | Equity: 3012111342900 | CRDB: 10298829555<br>Name: MUYABI MKANJABI SOSTENES<br>© 2026 ChIFS - All Rights Reserved. Copying Prohibited.</div>

<script>
function paid(){let m=document.getElementById('paymethod').value;let a=document.getElementById('payamount').value;let msg="Hello ChIFS! I HAVE PAID.\nMethod: "+m+"\nAmount: "+a+"\nI will send screenshot now. Please send me materials.";window.open("https://wa.me/255762168461?text="+encodeURIComponent(msg));}
function checkQuiz(ans){let r=document.getElementById('quizResult');if(ans==='a'){r.innerHTML='✅ Correct! H2O = Water. Well done!';r.style.color='green';}else{r.innerHTML='❌ Try again! Hint: We drink it every day.';r.style.color='red';}}
let canvas=document.getElementById('myBoard');let ctx=canvas.getContext('2d');let drawing=false;let color='black';let size=3;
function setColor(c){color=c;}function setSize(s){size=s;}function clearBoard(){ctx.clearRect(0,0,canvas.width,canvas.height);}
function saveBoard(){let a=document.createElement('a');a.download='chifs-drawing.png';a.href=canvas.toDataURL();a.click();}
function getPos(e){let r=canvas.getBoundingClientRect();let x=(e.touches?e.touches[0].clientX:e.clientX)-r.left;let y=(e.touches?e.touches[0].clientY:e.clientY)-r.top;return {x:x*canvas.width/r.width,y:y*canvas.height/r.height};}
canvas.addEventListener('mousedown',e=>{drawing=true;let p=getPos(e);ctx.beginPath();ctx.moveTo(p.x,p.y);});
canvas.addEventListener('mousemove',e=>{if(!drawing)return;let p=getPos(e);ctx.strokeStyle=color;ctx.lineWidth=size;ctx.lineCap='round';ctx.lineTo(p.x,p.y);ctx.stroke();});
canvas.addEventListener('mouseup',()=>drawing=false);canvas.addEventListener('mouseleave',()=>drawing=false);
canvas.addEventListener('touchstart',e=>{drawing=true;let p=getPos(e);ctx.beginPath();ctx.moveTo(p.x,p.y);},{passive:true});
canvas.addEventListener('touchmove',e=>{if(!drawing)return;let p=getPos(e);ctx.strokeStyle=color;ctx.lineWidth=size;ctx.lineCap='round';ctx.lineTo(p.x,p.y);ctx.stroke();},{passive:true});
canvas.addEventListener('touchend',()=>drawing=false);
</script>
<script>
document.addEventListener('contextmenu', e=>{ e.preventDefault(); alert('© ChIFS - Copying is disabled. Please Register to get materials.'); });
document.addEventListener('copy', e=>{ e.preventDefault(); alert('© ChIFS - Copying is disabled.'); });
document.addEventListener('cut', e=>{ e.preventDefault(); });
document.addEventListener('dragstart', e=>{ e.preventDefault(); });
document.addEventListener('keydown', e=>{ if((e.ctrlKey||e.metaKey) && ['c','x','s','p','u','a'].includes(e.key.toLowerCase())){ if(e.target.tagName==='INPUT' || e.target.tagName==='SELECT' || e.target.tagName==='TEXTAREA') return; e.preventDefault(); alert('© ChIFS - This action is blocked.'); } if(e.key==='F12' || (e.ctrlKey && e.shiftKey && ['I','J','C'].includes(e.key.toUpperCase()))){ e.preventDefault(); alert('© ChIFS - Protected'); }});
</script>
<div style="position:fixed;bottom:5px;right:5px;background:rgba(0,0,0,0.6);color:white;padding:4px 8px;border-radius:10px;font-size:11px;z-index:9999">© ChIFS - MUYABI MKANJABI SOSTENES</div>
</body>
<!DOCTYPE html>
<html><head><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Teachers - ChIFS</title>
<style>body{font-family:Arial;padding:15px;background:#f0f9ff;text-align:center}
.card{background:white;padding:15px;border-radius:12px;margin:12px 0;box-shadow:0 2px 8px #ddd}
button{background:#1e3a8a;color:white;padding:14px;border:none;border-radius:8px;width:100%;font-size:16px;margin:5px 0}
iframe{width:100%;height:850px;border:none;border-radius:10px;background:#fff}
.tab{background:#e0e7ff;padding:12px;border-radius:8px;font-weight:bold;margin-bottom:10px}</style>
</head><body>
<h1>👩🏾‍🏫 ChIFS For Teachers</h1>
<p>Join, Add Materials, Teach Online & Earn</p>

<div class="card">
<div class="tab">1. REGISTER AS TEACHER</div>
<p>Fill below. You will get your Teacher Code on WhatsApp within 24h.</p>
<iframe src="https://docs.google.com/forms/d/e/1FAIpQLSeF5Ax4IDKTTSJlneLhY3kU9m9j4xWZGj4gWNXwTZcXFVU3QQ/viewform?embedded=true">Loading…</iframe>
</div>

<div class="card">
<div class="tab" style="background:#dcfce7">2. ADD MATERIAL / RESOURCE</div>
<p>For Approved Teachers Only. Upload PDF, Notes, Quiz, Past Paper.</p>
<iframe src="https://docs.google.com/forms/d/e/1FAIpQLSc6TVs6vQIJDDUJPUGaUo2bTM5a6YChGXZHGhc65D3kPjn3xw/viewform?embedded=true">Loading…</iframe>
</div>

<div class="card">
<div class="tab" style="background:#fee2e2">3. TEACH ONLINE LIVE</div>
<p>Start a live class. Share link with your students.</p>
<a href="https://meet.jit.si/ChIFS-Class" target="_blank"><button style="background:#dc2626">🎥 Start Live Class (Free - Jitsi)</button></a>
<p>Class Link: <b>meet.jit.si/ChIFS-Class</b><br>Or use your own WhatsApp / Google Meet link.</p>
</div>

<div class="card">
<div class="tab">✅ ALREADY REGISTERED?</div>
<input id="tcode" placeholder="e.g. TEACHER-001" style="width:90%;padding:12px;border:1px solid #ccc;border-radius:8px">
<button onclick="checkT()">Login As Teacher</button>
<p id="tmsg"></p>
</div>

<script>
function checkT(){
  let c=document.getElementById('tcode').value.trim().toUpperCase();
  if(c.startsWith("TEACHER-")){
    document.getElementById('tmsg').innerHTML="✅ Welcome Teacher "+c+"! Scroll up to Section 2 to Upload Material.";
  } else {
    document.getElementById('tmsg').innerHTML="❌ Wrong code. Register in Section 1 first.";
  }
}
</script>
</body></html>
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#1e3a8a">
