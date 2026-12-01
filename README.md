<!DOCTYPE html>
<html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>ChIFS - Home</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial;background:#f0f9ff;color:#111}
header{background:#0f2a5a;color:white;padding:12px 15px;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:100}
.logo{display:flex;align-items:center;gap:10px}.logo-circle{width:48px;height:48px;background:#facc15;color:#0f2a5a;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:900;font-size:22px}
.logo b{font-size:20px;line-height:1}.logo small{font-size:11px;opacity:.9}
#menuBtn{background:#facc15;border:none;padding:10px 14px;border-radius:8px;font-size:20px;cursor:pointer;font-weight:bold}
.hero{background:white;margin:15px;padding:20px;border-radius:14px;text-align:center;box-shadow:0 2px 10px #ddd}
.hero h1{margin:5px 0;color:#0f2a5a}.hero p{color:#444}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;padding:0 15px}
.card{background:white;padding:16px;border-radius:12px;text-align:center;box-shadow:0 2px 8px #ddd;cursor:pointer}
.card span{font-size:28px}
#drawer{position:fixed;top:0;right:-100%;width:88%;max-width:360px;height:100%;background:white;box-shadow:-5px 0 20px rgba(0,0,0,.3);transition:.3s;z-index:200;overflow-y:auto;padding:15px}
#drawer.open{right:0}#overlay{position:fixed;inset:0;background:rgba(0,0,0,.5);display:none;z-index:150}#overlay.show{display:block}
.menu-item{padding:13px;border-bottom:1px solid #eee;font-weight:bold;cursor:pointer;display:flex;justify-content:space-between}
.sub{display:none;padding:8px 10px;background:#f8fafc;border-radius:8px;margin:5px 0}
.sub.open{display:block}.sub a{display:block;padding:10px;text-decoration:none;color:#0f2a5a;border-bottom:1px solid #e5e7eb}
.sub-sub{display:none;padding-left:12px}.sub-sub.open{display:block}
.level{background:#e0e7ff;padding:10px;border-radius:8px;margin:6px 0;font-weight:bold;cursor:pointer}
.subject{background:white;padding:9px;border-radius:6px;margin:4px 0;border:1px solid #ddd}
.faq-q{background:#fff7ed;padding:12px;border-radius:8px;margin:6px 0;font-weight:bold;cursor:pointer}
.faq-a{display:none;padding:8px;color:#444}.faq-a.open{display:block}
.btn{display:block;background:#0f2a5a;color:white;text-align:center;padding:13px;border-radius:10px;text-decoration:none;margin:8px 0;font-weight:bold}
.btn-yellow{background:#facc15;color:#111}.close{float:right;background:#eee;border:none;padding:6px 10px;border-radius:6px}
.pay-box{background:white;padding:12px;border-radius:10px;margin:8px 0;border-left:5px solid #0f2a5a}
.copyBtn{background:#facc15;border:none;padding:8px 12px;border-radius:7px;font-weight:bold;cursor:pointer;margin-top:5px}
</style></head><body>

<header>
<div class="logo"><div class="logo-circle">C</div><div><b>ChIFS</b><br><small>Cambridge • NECTA • Science</small></div></div>
<button id="menuBtn" onclick="toggleMenu()">☰ MENU</button>
</header>

<div class="hero">
<h1>Welcome to ChIFS! 👋</h1>
<p><b>ChIFS - Cambridge & NECTA Interactive Learning for Science</b></p>
<p>Learn Physics, Chemistry, Biology & Mathematics with interactive boards, live classes, past papers and resources.</p>
<a class="btn btn-yellow" onclick="toggleMenu()">☰ Open Menu → See All Sections</a>
</div>

<div class="grid">
<div class="card" onclick="openMenuTo('about')"><span>ℹ️</span><br><b>About Us</b></div>
<div class="card" onclick="openMenuTo('reg')"><span>📝</span><br><b>Registration</b></div>
<div class="card" onclick="openMenuTo('res')"><span>📚</span><br><b>Resources</b></div>
<div class="card" onclick="openMenuTo('past')"><span>📄</span><br><b>Past Papers</b></div>
<div class="card" onclick="openMenuTo('boards')"><span>🎨</span><br><b>Interactive Boards</b></div>
<div class="card" onclick="openMenuTo('pay')"><span>💳</span><br><b>Payment</b></div>
</div>

<div style="padding:15px">
<div class="hero" style="text-align:left"><h2>Why ChIFS?</h2><p>✅ Cambridge + NECTA in one place<br>✅ All Science Subjects<br>✅ Live Classes + Interactive Boards<br>✅ Past Papers with Answers</p></div>
</div>

<div id="overlay" onclick="toggleMenu()"></div>
<div id="drawer">
<button class="close" onclick="toggleMenu()">✕ Close</button>
<h2 style="color:#0f2a5a">☰ ChIFS Menu</h2>

<div class="menu-item" onclick="toggleSub('m-about')">ℹ️ About Us <span>▼</span></div>
<div id="m-about" class="sub"><p>ChIFS is an interactive learning platform for Cambridge and NECTA students in Tanzania and beyond. We help students master Physics, Chemistry, Biology and Mathematics through interactive boards, live classes, resources and past papers.</p><p><b>Our Mission:</b> Make science simple, interactive and fun.</p></div>

<div class="menu-item" onclick="toggleSub('m-reg')">📝 Registration <span>▼</span></div>
<div id="m-reg" class="sub">
<a href="register-student.html">🎓 Register as Student</a>
<a href="register-teacher.html">👩🏾‍🏫 Register as Teacher</a>
<a href="login.html">🔑 Login</a>
</div>

<div class="menu-item" onclick="toggleSub('m-res')">📚 Resources - Cambridge & NECTA <span>▼</span></div>
<div id="m-res" class="sub">
<b>🔵 CAMBRIDGE</b>
<div class="level" onclick="toggleSub('cam-early')">Early Years ▼</div>
<div id="cam-early" class="sub-sub"><div class="subject">⚛️ Physics</div><div class="subject">🧪 Chemistry</div><div class="subject">🧬 Biology</div><div class="subject">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('cam-primary')">Cambridge Primary ▼</div>
<div id="cam-primary" class="sub-sub"><div class="subject">⚛️ Physics</div><div class="subject">🧪 Chemistry</div><div class="subject">🧬 Biology</div><div class="subject">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('cam-lower')">Cambridge Lower Secondary ▼</div>
<div id="cam-lower" class="sub-sub"><div class="subject">⚛️ Physics</div><div class="subject">🧪 Chemistry</div><div class="subject">🧬 Biology</div><div class="subject">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('cam-igcse')">Cambridge Upper Secondary - IGCSE / O Level ▼</div>
<div id="cam-igcse" class="sub-sub"><div class="subject">⚛️ Physics - 0625</div><div class="subject">🧪 Chemistry - 0620</div><div class="subject">🧬 Biology - 0610</div><div class="subject">➗ Mathematics - 0580</div></div>
<div class="level" onclick="toggleSub('cam-adv')">Cambridge Advanced ▼</div>
<div id="cam-adv" class="sub-sub"><div class="subject">⚛️ Physics - 9702</div><div class="subject">🧪 Chemistry - 9701</div><div class="subject">🧬 Biology - 9700</div><div class="subject">➗ Mathematics - 9709</div></div>
<br><b>🟢 NECTA</b>
<div class="level" onclick="toggleSub('necta-prim')">NECTA Primary ▼</div>
<div id="necta-prim" class="sub-sub"><div class="subject">⚛️ Physics / Science</div><div class="subject">🧪 Chemistry / Science</div><div class="subject">🧬 Biology / Science</div><div class="subject">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('necta-o')">NECTA O Level ▼</div>
<div id="necta-o" class="sub-sub"><div class="subject">⚛️ Physics</div><div class="subject">🧪 Chemistry</div><div class="subject">🧬 Biology</div><div class="subject">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('necta-a')">NECTA A Level ▼</div>
<div id="necta-a" class="sub-sub"><div class="subject">⚛️ Physics</div><div class="subject">🧪 Chemistry</div><div class="subject">🧬 Biology</div><div class="subject">➗ Mathematics</div></div>
</div>

<div class="menu-item" onclick="toggleSub('m-past')">📄 Past Papers <span>▼</span></div>
<div id="m-past" class="sub">
<a href="past-cambridge.html">🔵 Past Papers - Cambridge</a>
<a href="past-necta.html">🟢 Past Papers - NECTA</a>
<p style="font-size:13px;color:#555">Select Year, Subject, Paper 1 / 2 / 3 / 4 with Marking Scheme</p>
</div>

<div class="menu-item" onclick="toggleSub('m-boards')">🎨 Interactive Boards & Live Class <span>▼</span></div>
<div id="m-boards" class="sub">
<a href="interactive-board.html">🎨 Interactive Boards</a>
<a href="live-class.html">📹 Live Class Boards</a>
<a href="calculator.html">🧮 Area / Perimeter Calculator</a>
</div>

<div class="menu-item" onclick="toggleSub('m-pay')">💳 Payment Methods <span>▼</span></div>
<div id="m-pay" class="sub">
<p>Pay for Registration / Monthly / Live Class. After paying, send screenshot on WhatsApp: <b>0762168461</b></p>
<div class="pay-box" style="border-left-color:#e60000"><b>📱 M-PESA</b><br>Number: <b>0762168461</b><br>Name: MUYABI MKANJABI SOSTENES<br><button class="copyBtn" onclick="copyText('0762168461')">📋 Copy M-Pesa Number</button></div>
<div class="pay-box"><b>🏦 CRDB BANK</b><br>Account: <b>10298829555</b><br>Name: MUYABI MKANJABI SOSTENES<br><button class="copyBtn" onclick="copyText('10298829555')">📋 Copy CRDB Account</button></div>
<div class="pay-box" style="border-left-color:#7c3aed"><b>🏦 EQUITY BANK</b><br>Account: <b>3012111342900</b><br>Name: MUYABI MKANJABI SOSTENES<br><button class="copyBtn" onclick="copyText('3012111342900')">📋 Copy Equity Account</button></div>
</div>

<div class="menu-item" onclick="toggleSub('m-faq')">❓ FAQ <span>▼</span></div>
<div id="m-faq" class="sub">
<div class="faq-q" onclick="toggleSub('faq1')">How do I register? ▼</div><div id="faq1" class="faq-a">Tap Menu → Registration → Student or Teacher, fill form.</div>
<div class="faq-q" onclick="toggleSub('faq2')">How do I pay? ▼</div><div id="faq2" class="faq-a">Use M-Pesa 0762168461 or CRDB 10298829555 or Equity 3012111342900. Name: MUYABI MKANJABI SOSTENES.</div>
<div class="faq-q" onclick="toggleSub('faq3')">Can I join live class? ▼</div><div id="faq3" class="faq-a">Yes, tap Menu → Live Class Boards after registration.</div>
<div class="faq-q" onclick="toggleSub('faq4')">Do you have past papers? ▼</div><div id="faq4" class="faq-a">Yes, for both Cambridge and NECTA, with marking schemes.</div>
</div>

</div>

<script>
function toggleMenu(){document.getElementById('drawer').classList.toggle('open');document.getElementById('overlay').classList.toggle('show')}
function toggleSub(id){document.getElementById(id).classList.toggle('open')}
function openMenuTo(id){toggleMenu(); setTimeout(()=>{toggleSub('m-'+id)},400)}
function copyText(t){navigator.clipboard.writeText(t);alert('Copied: '+t)}
</script>
</body></html>
