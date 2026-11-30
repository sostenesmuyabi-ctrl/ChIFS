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
✅ Quizzes & Tests<br>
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
</div>

<div class="card" id="materials">
<h2>📚 ChIFS Materials</h2>
<p style="text-align:center">New materials coming soon. Register to get them first!</p>
<p><b>Physics</b><br>• Form 1 Notes - Coming Soon<br>• NECTA Past Papers - Coming Soon</p>
<p><b>Chemistry</b><br>• Form 1 Notes - Coming Soon<br>• NECTA Past Papers - Coming Soon</p>
<p><b>Biology</b><br>• Form 1 Notes - Coming Soon</p>
<p><b>Mathematics</b><br>• Form 1 Notes - Coming Soon</p>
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
<select id="curriculum">
<option>NECTA</option>
<option>Cambridge</option>
</select>

<label>Form / Level</label>
<select id="form">
<option>Form 1</option>
<option>Form 2</option>
<option>Form 3</option>
<option>Form 4</option>
<option>Checkpoint</option>
<option>IGCSE</option>
<option>A-Level</option>
</select>

<label>Subjects</label>
<select id="subjects">
<option>All 4 - Physics, Chemistry, Biology, Maths</option>
<option>Physics Only</option>
<option>Chemistry Only</option>
<option>Biology Only</option>
<option>Mathematics Only</option>
</select>

<button onclick="register()" style="width:100%;background:#25D366;color:white;padding:15px;border:none;border-radius:10px;font-size:18px;font-weight:bold;margin-top:10px">REGISTER ON WHATSAPP →</button>

<p style="text-align:center;font-size:14px;margin-top:10px">After registering, pay 300 TSH NECTA / 500 TSH Cambridge<br><b>M-Pesa:</b> 0762 168 461<br><b>Equity:</b> MUYABI MKANJABI SOSTENES</p>
</div>

<a class="btn" href="https://wa.me/255762168461?text=Hello%20ChIFS!%20I%20want%20to%20join.">💬 Chat On WhatsApp - 0762 168 461</a>

<div class="footer">
<b>ChIFS - Learn Smarter</b><br>
Website: https://sostenesmuyabi-ctrl.github.io/chifs/<br>
WhatsApp: 0762 168 461<br>
M-Pesa / Equity: MUYABI MKANJABI SOSTENES<br>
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
</script>

</body>
</html>
