<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ChIFS - Learn Smarter</title>
<style>
body{font-family:Arial,sans-serif;margin:0;background:#f0f4ff;color:#222;text-align:center}
.header{background:linear-gradient(135deg,#1e3a8a,#2563eb);color:white;padding:30px 15px}
.header h1{font-size:36px;margin:10px 0}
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
</style>
</head>
<body>

<div class="header">
<div class="logo">🎓</div>
<div class="badge">15</div>
<h1>ChIFS - Learn Smarter!</h1>
<p>Physics • Chemistry • Biology • Mathematics</p>
<p>NECTA Form 1-4 & Cambridge Checkpoint to A-Level</p>
</div>

<div class="card">
<h2>📚 What We Offer</h2>
<p>✅ Notes + Past Papers + Answers<br>
✅ NECTA & Cambridge Past Papers<br>
✅ Interactive Boards + Quizzes<br>
✅ WhatsApp Study Groups</p>
</div>

<div class="card">
<h2>💰 Prices</h2>
<div class="price-box">
<div class="price"><h3>NECTA</h3><p>300 TSH</p><span>Form 1-4</span></div>
<div class="price"><h3>Cambridge</h3><p>500 TSH</p><span>Checkpoint - A-Level</span></div>
</div>
<p style="text-align:center"><b>Joining = FREE</b><br>Pay only for materials</p>
<a class="btn btn-blue" href="#register">📝 REGISTER NOW - Join Free</a>
<a class="btn" style="background:#f59e0b" href="#payment">💳 PAY NOW - See Payment Methods</a>
<a class="btn" style="background:#7c3aed" href="#board">✏️ GO TO INTERACTIVE BOARD</a>
</div>

<!-- PAYMENT SECTION -->
<div class="card" id="payment" style="border:3px solid #facc15">
<h2>💳 HOW TO PAY - Choose Your Method</h2>
<p style="text-align:center">Step 1: Pay &nbsp; Step 2: Send Screenshot on WhatsApp &nbsp; Step 3: Get Materials</p>

<div style="background:#fefce8;padding:15px;border-radius:10px;margin:10px 0">
<h3 style="margin:0;color:#dc2626">📱 1. M-PESA (Vodacom)</h3>
<p><b>Number:</b> 0762 168 461<br><b>Name:</b> MUYABI MKANJABI SOSTENES<br><b>Amount:</b> 300 TSH NECTA / 500 TSH Cambridge</p>
<p><b>How:</b> M-Pesa > Send Money > Enter Number > Enter Amount > Send</p>
</div>

<div style="background:#eef2ff;padding:15px;border-radius:10px;margin:10px 0">
<h3 style="margin:0;color:#1e3a8a">🏦 2. EQUITY BANK</h3>
<p><b>Account Number:</b> 3012111342900<br><b>Name:</b> MUYABI MKANJABI SOSTENES<br><b>Amount:</b> 300 TSH NECTA / 500 TSH Cambridge</p>
<p><b>How:</b> Equity App > Send to Account > Enter 3012111342900</p>
</div>

<div style="background:#ecfdf5;padding:15px;border-radius:10px;margin:10px 0">
<h3 style="margin:0;color:#047857">🏦 3. CRDB BANK</h3>
<p><b>Account Number:</b> 10298829555<br><b>Name:</b> MUYABI MKANJABI SOSTENES<br><b>Amount:</b> 300 TSH NECTA / 500 TSH Cambridge</p>
<p><b>How:</b> CRDB App / SimBanking > Transfer > Enter 10298829555</p>
</div>

<label>Which Method Did You Use?</label>
<select id="paymethod">
<option>M-Pesa - 0762 168 461</option>
<option>Equity Bank - 3012111342900</option>
<option>CRDB Bank - 10298829555</option>
</select>
<label>Amount You Paid (TSH)</label>
<select id="payamount">
<option>300 TSH - NECTA</option>
<option>500 TSH - Cambridge</option>
</select>
<button onclick="paid()" style="width:100%;background:#16a34a;color:white;padding:15px;border:none;border-radius:10px;font-size:18px;font-weight:bold;margin-top:10px">✅ I HAVE PAID - SEND SCREENSHOT ON WHATSAPP →</button>
<p style="text-align:center;font-size:13px">After clicking, WhatsApp will open. Attach your payment screenshot there.</p>
</div>

<div class="card" id="materials">
<h2>📚 ChIFS Materials</h2>
<p style="text-align:center">Register to get materials first!</p>
<p><b>Physics</b><br>• Form 1 Notes - Coming Soon<br>• NECTA Past Papers - Coming Soon</p>
<p><b>Chemistry</b><br>• Form 1 Notes - Coming Soon<br>• NECTA Past Papers - Coming Soon</p>
<p><b>Biology</b><br>• Form 1 Notes - Coming Soon</p>
<p><b>Mathematics</b><br>• Form 1 Notes - Coming Soon</p>
</div>

<!-- INTERACTIVE BOARD -->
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
<div style="text-align:center;margin-top:10px">
<button class="toolbtn" style="background:#2563eb" onclick="saveBoard()">💾 Download My Drawing</button>
<a class="btn" style="background:#25D366;margin:10px 0" href="https://wa.me/255762168461?text=Hello%20ChIFS!%20I%20drew%20on%20the%20board.%20I%20will%20send%20screenshot.">📤 Send Drawing To Teacher</a>
</div>
<p style="text-align:center;font-size:13px">Tip: Draw your answer, take screenshot, send on WhatsApp for marking.</p>
</div>

<!-- LIVE CLASS BOARD -->
<div class="card" id="liveboard">
<h2>👩‍🏫 Live Class Board - For Lessons</h2>
<p>Teacher starts a live board, students join with link. Best for live Physics / Maths lessons.</p>
<a class="btn btn-blue" href="https://excalidraw.com" target="_blank">🎨 Open Excalidraw - Live Board</a>
<a class="btn" style="background:#0ea5e9" href="https://whiteboard.fi" target="_blank">📋 Open Whiteboard.fi - Class Board</a>
<p style="text-align:center;font-size:13px">Teacher: Open link > Share screen in WhatsApp / Zoom > Teach live</p>
</div>

<!-- QUIZ BOARD -->
<div class="card" id="quiz" style="border:3px solid #16a34a">
<h2>🧠 Quiz Board - Try Now!</h2>
<p><b>Q1. Physics:</b> Draw a ray diagram for a concave mirror.</p>
<p><b>Q2. Maths:</b> Draw graph of y = 2x + 1</p>
<p><b>Q3. Chemistry:</b> Draw structure of Water H2O</p>
<p>Use the board above to draw your answer, then send screenshot to teacher.</p>
<p><b>Quick Quiz - Click Answer:</b></p>
<p>What is H2O?</p>
<button class="toolbtn" style="background:#2563eb" onclick="checkQuiz('a')">A) Water</button>
<button class="toolbtn" style="background:#2563eb" onclick="checkQuiz('b')">B) Salt</button>
<button class="toolbtn" style="background:#2563eb" onclick="checkQuiz('c')">C) Oxygen</button>
<p id="quizResult" style="font-weight:bold;text-align:center"></p>
</div>

<!-- REGISTRATION FORM -->
<div class="card" id="register">
<h2>📝 REGISTER NOW - Join ChIFS</h2>
<p style="text-align:center">Fill this form, then click Register. It will open WhatsApp to us.</p>
<label>Full Name</label>
<input id="name" type="text" placeholder="e.g. Amina Juma">
<label>WhatsApp Number</label>
<input id="phone" type="tel" placeholder="e.g. 0762 123 456">
<label>Curriculum</label>
<select id="curriculum"><option>NECTA</option><option>Cambridge</option></select>
<label>Form / Level</label>
<select id="form"><option>Form 1</option><option>Form 2</option><option>Form 3</option><option>Form 4</option><option>Checkpoint</option><option>IGCSE</option><option>A-Level</option></select>
<label>Subjects</label>
<select id="subjects"><option>All 4 - Physics, Chemistry, Biology, Maths</option><option>Physics Only</option><option>Chemistry Only</option><option>Biology Only</option><option>Mathematics Only</option></select>
<button onclick="register()" style="width:100%;background:#25D366;color:white;padding:15px;border:none;border-radius:10px;font-size:18px;font-weight:bold;margin-top:10px">REGISTER ON WHATSAPP →</button>
<p style="text-align:center;font-size:14px;margin-top:10px">After registering, pay 300 TSH NECTA / 500 TSH Cambridge<br><b>M-Pesa:</b> 0762 168 461<br><b>Equity:</b> 3012111342900<br><b>CRDB:</b> 10298829555<br><b>Name:</b> MUYABI MKANJABI SOSTENES</p>
</div>

<a class="btn" href="https://wa.me/255762168461?text=Hello%20ChIFS!%20I%20want%20to%20join.">💬 Chat On WhatsApp - 0762 168 461</a>

<div class="footer">
<b>ChIFS - Learn Smarter</b><br>
Website: https://sostenesmuyabi-ctrl.github.io/chifs/<br>
WhatsApp: 0762 168 461<br>
M-Pesa: 0762 168 461 | Equity: 3012111342900 | CRDB: 10298829555<br>
Name: MUYABI MKANJABI SOSTENES<br>
© 2026 ChIFS
</div>

<script>
function register(){
let n=document.getElementById('name').value;
let p=document.getElementById('phone').value;
let c=document.getElementById('curriculum').value;
let f=document.getElementById('form').value;
let s=document.getElementById('subjects').value;
if(!n || !p){alert('Please fill Name and WhatsApp Number');return;}
let msg="Hello ChIFS! I want to register.\nName: "+n+"\nMy Number: "+p+"\nCurriculum: "+c+"\nForm: "+f+"\nSubjects: "+s+"\nPlease add me.";
window.open("https://wa.me/255762168461?text="+encodeURIComponent(msg));
}
function paid(){
let m=document.getElementById('paymethod').value;
let a=document.getElementById('payamount').value;
let msg="Hello ChIFS! I HAVE PAID.\nMethod: "+m+"\nAmount: "+a+"\nI will send screenshot now. Please send me materials.";
window.open("https://wa.me/255762168461?text="+encodeURIComponent(msg));
}
function checkQuiz(ans){
let r=document.getElementById('quizResult');
if(ans==='a'){r.innerHTML='✅ Correct! H2O = Water. Well done!';r.style.color='green';}
else{r.innerHTML='❌ Try again! Hint: We drink it every day.';r.style.color='red';}
}
// BOARD
let canvas=document.getElementById('myBoard');
let ctx=canvas.getContext('2d');
let drawing=false; let color='black'; let size=3;
function setColor(c){color=c;}
function setSize(s){size=s;}
function clearBoard(){ctx.clearRect(0,0,canvas.width,canvas.height);}
function saveBoard(){let a=document.createElement('a');a.download='chifs-drawing.png';a.href=canvas.toDataURL();a.click();}
function getPos(e){
let r=canvas.getBoundingClientRect();
let x=(e.touches?e.touches[0].clientX:e.clientX)-r.left;
let y=(e.touches?e.touches[0].clientY:e.clientY)-r.top;
return {x:x*canvas.width/r.width, y:y*canvas.height/r.height};
}
canvas.addEventListener('mousedown',e=>{drawing=true;let p=getPos(e);ctx.beginPath();ctx.moveTo(p.x,p.y);});
canvas.addEventListener('mousemove',e=>{if(!drawing)return;let p=getPos(e);ctx.strokeStyle=color;ctx.lineWidth=size;ctx.lineCap='round';ctx.lineTo(p.x,p.y);ctx.stroke();});
canvas.addEventListener('mouseup',()=>drawing=false);
canvas.addEventListener('mouseleave',()=>drawing=false);
canvas.addEventListener('touchstart',e=>{e.preventDefault();drawing=true;let p=getPos(e);ctx.beginPath();ctx.moveTo(p.x,p.y);},{passive:false});
canvas.addEventListener('touchmove',e=>{e.preventDefault();if(!drawing)return;let p=getPos(e);ctx.strokeStyle=color;ctx.lineWidth=size;ctx.lineCap='round';ctx.lineTo(p.x,p.y);ctx.stroke();},{passive:false});
canvas.addEventListener('touchend',()=>drawing=false);
</script>

</body>
</html>
