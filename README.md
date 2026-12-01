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
.page{display:none;padding-bottom:20px}.page.active{display:block}
.hero{background:white;margin:15px;padding:20px;border-radius:14px;text-align:center;box-shadow:0 2px 10px #ddd}
.hero h1{margin:5px 0;color:#0f2a5a}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;padding:0 15px}
.card{background:white;padding:16px;border-radius:12px;text-align:center;box-shadow:0 2px 8px #ddd;cursor:pointer}
.card span{font-size:28px}
.box{background:white;margin:15px;padding:18px;border-radius:12px;box-shadow:0 2px 8px #ddd}
input,select{width:100%;padding:12px;margin:6px 0;border:1px solid #ccc;border-radius:8px;box-sizing:border-box}
.btn{display:block;background:#0f2a5a;color:white;text-align:center;padding:13px;border-radius:10px;text-decoration:none;margin:8px 0;font-weight:bold;border:none;width:100%;cursor:pointer;font-size:16px}
.btn-yellow{background:#facc15;color:#111}.btn-green{background:#16a34a}.btn-red{background:#e60000}
.free{background:#dcfce7;color:#166534;padding:10px;border-radius:8px;text-align:center;font-weight:bold}
.lock{background:#fef3c7;padding:12px;border-radius:8px;text-align:center;font-weight:bold}
.q{background:#f8fafc;padding:12px;border-radius:8px;margin:8px 0}
#drawer{position:fixed;top:0;right:-100%;width:88%;max-width:360px;height:100%;background:white;box-shadow:-5px 0 20px rgba(0,0,0,.3);transition:.3s;z-index:200;overflow-y:auto;padding:15px}
#drawer.open{right:0}#overlay{position:fixed;inset:0;background:rgba(0,0,0,.5);display:none;z-index:150}#overlay.show{display:block}
.menu-item{padding:13px;border-bottom:1px solid #eee;font-weight:bold;cursor:pointer;display:flex;justify-content:space-between}
.sub{display:none;padding:8px 10px;background:#f8fafc;border-radius:8px;margin:5px 0}
.sub.open{display:block}.sub a{display:block;padding:10px;text-decoration:none;color:#0f2a5a;border-bottom:1px solid #e5e7eb;cursor:pointer}
.sub-sub{display:none;padding-left:12px}.sub-sub.open{display:block}
.level{background:#e0e7ff;padding:10px;border-radius:8px;margin:6px 0;font-weight:bold;cursor:pointer}
.subject{background:white;padding:9px;border-radius:6px;margin:4px 0;border:1px solid #ddd;cursor:pointer}
.faq-q{background:#fff7ed;padding:12px;border-radius:8px;margin:6px 0;font-weight:bold;cursor:pointer}
.faq-a{display:none;padding:8px;color:#444}.faq-a.open{display:block}
.pay-box{background:white;padding:12px;border-radius:10px;margin:8px 0;border-left:5px solid #0f2a5a}
.copyBtn{background:#facc15;border:none;padding:8px 12px;border-radius:7px;font-weight:bold;cursor:pointer;margin-top:5px}
.nocopy{-webkit-user-select:none;user-select:none}
.back{color:#0f2a5a;font-weight:bold;cursor:pointer}
</style></head><body>

<header>
<div class="logo"><div class="logo-circle">C</div><div><b>ChIFS</b><br><small>Cambridge • NECTA • Science</small></div></div>
<button id="menuBtn" onclick="toggleMenu()">☰ MENU</button>
</header>

<!-- HOME -->
<div id="page-home" class="page active">
<div class="hero"><h1>Welcome to ChIFS! 👋</h1><p><b>ChIFS - Cambridge & NECTA Interactive Learning for Science</b></p><p>Learn Physics, Chemistry, Biology & Mathematics with interactive boards, live classes, past papers and resources.</p><a class="btn btn-yellow" onclick="toggleMenu()">☰ Open Menu → See All Sections</a></div>
<div class="grid">
<div class="card" onclick="go('about')"><span>ℹ️</span><br><b>About Us</b></div>
<div class="card" onclick="go('reg')"><span>📝</span><br><b>Registration FREE</b></div>
<div class="card" onclick="go('res')"><span>📚</span><br><b>Resources</b></div>
<div class="card" onclick="go('past')"><span>📄</span><br><b>Past Papers</b></div>
<div class="card" onclick="go('materials')"><span>📖</span><br><b>Materials</b></div>
<div class="card" onclick="go('boards')"><span>🎨</span><br><b>Interactive Boards</b></div>
<div class="card" onclick="go('pay')"><span>💳</span><br><b>Payment</b></div>
<div class="card" onclick="go('faq')"><span>❓</span><br><b>FAQ</b></div>
</div>
<div class="box"><h2>Why ChIFS?</h2><p>✅ Registration FREE<br>✅ Cambridge + NECTA in one place<br>✅ All Science Subjects<br>✅ Live Classes + Interactive Boards<br>✅ Past Papers with Answers<br>✅ Materials: Preview FREE, Download = PAID</p></div>
</div>

<!-- ABOUT -->
<div id="page-about" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>ℹ️ About Us</h2><p>ChIFS is an interactive learning platform for Cambridge and NECTA students in Tanzania and beyond. We help students master Physics, Chemistry, Biology and Mathematics through interactive boards, live classes, resources and past papers.</p><p><b>Our Mission:</b> Make science simple, interactive and fun.</p><p><b>Registration:</b> FREE for Students & Teachers.</p><p><b>Materials Download:</b> PAID - to protect teachers' work.</p></div></div>

<!-- REGISTRATION -->
<div id="page-reg" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>📝 Registration - FREE</h2><div class="free">✅ FREE - Choose Student or Teacher</div><button class="btn" onclick="go('reg-student')">🎓 Register as Student - FREE →</button><button class="btn btn-green" onclick="go('reg-teacher')">👩🏾‍🏫 Register as Teacher - FREE →</button></div></div>

<div id="page-reg-student" class="page"><div class="box"><span class="back" onclick="go('reg')">← Back</span><h2>🎓 Student Registration</h2><div class="free">✅ FREE - Answer 3 Questions</div>
<input id="s-name" placeholder="Full Name *"><input id="s-phone" placeholder="Phone / WhatsApp *">
<select id="s-level"><option>Select Level *</option><option>Cambridge Early Years</option><option>Cambridge Primary</option><option>Cambridge Lower Secondary</option><option>Cambridge Upper Secondary - IGCSE / O Level</option><option>Cambridge Advanced</option><option>NECTA Primary</option><option>NECTA O Level</option><option>NECTA A Level</option></select>
<select id="s-sub"><option>Select Subject *</option><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>All Science Subjects</option></select>
<input id="s-school" placeholder="School Name">
<div class="q"><b>Q1: Why join ChIFS?</b><select id="s-q1"><option>To pass exams</option><option>To understand science better</option><option>For live classes</option><option>For past papers</option></select></div>
<div class="q"><b>Q2: How do you learn best?</b><select id="s-q2"><option>Live class</option><option>Reading notes</option><option>Quiz / Questions</option><option>All of them</option></select></div>
<div class="q"><b>Q3: Hours per week?</b><select id="s-q3"><option>1-2 hours</option><option>3-5 hours</option><option>6+ hours</option></select></div>
<input id="s-pass" type="password" placeholder="Create Password *">
<button class="btn" onclick="regStudent()">✅ Register FREE →</button><p id="s-msg"></p></div></div>

<div id="page-reg-teacher" class="page"><div class="box"><span class="back" onclick="go('reg')">← Back</span><h2>👩🏾‍🏫 Teacher Registration</h2><div class="free">✅ FREE - Answer 3 Questions</div>
<input id="t-name" placeholder="Full Name *"><input id="t-phone" placeholder="Phone / WhatsApp *"><input id="t-email" placeholder="Email *">
<select id="t-sub"><option>Select Subject *</option><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>All Science</option></select>
<select id="t-level"><option>Select Levels *</option><option>Cambridge Only</option><option>NECTA Only</option><option>Cambridge + NECTA</option></select>
<input id="t-exp" placeholder="Years Experience">
<div class="q"><b>Q1: What can you teach best?</b><select id="t-q1"><option>Theory + Notes</option><option>Practical</option><option>Past Papers + Exam Tricks</option><option>All</option></select></div>
<div class="q"><b>Q2: Can you teach Live?</b><select id="t-q2"><option>Yes, Live</option><option>Only recorded</option><option>Notes only</option></select></div>
<div class="q"><b>Q3: Do you have materials?</b><select id="t-q3"><option>Yes, I have notes</option><option>Some</option><option>No, need ChIFS materials</option></select></div>
<input id="t-pass" type="password" placeholder="Create Password *">
<button class="btn btn-green" onclick="regTeacher()">✅ Register FREE as Teacher →</button><p id="t-msg"></p></div></div>

<!-- RESOURCES -->
<div id="page-res" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>📚 Resources - Cambridge & NECTA</h2>
<b>🔵 CAMBRIDGE</b>
<div class="level" onclick="toggleSub('cam-early')">Early Years ▼</div><div id="cam-early" class="sub-sub"><div class="subject" onclick="go('materials')">⚛️ Physics</div><div class="subject" onclick="go('materials')">🧪 Chemistry</div><div class="subject" onclick="go('materials')">🧬 Biology</div><div class="subject" onclick="go('materials')">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('cam-primary')">Cambridge Primary ▼</div><div id="cam-primary" class="sub-sub"><div class="subject" onclick="go('materials')">⚛️ Physics</div><div class="subject" onclick="go('materials')">🧪 Chemistry</div><div class="subject" onclick="go('materials')">🧬 Biology</div><div class="subject" onclick="go('materials')">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('cam-lower')">Cambridge Lower Secondary ▼</div><div id="cam-lower" class="sub-sub"><div class="subject" onclick="go('materials')">⚛️ Physics</div><div class="subject" onclick="go('materials')">🧪 Chemistry</div><div class="subject" onclick="go('materials')">🧬 Biology</div><div class="subject" onclick="go('materials')">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('cam-igcse')">Cambridge Upper Secondary - IGCSE / O Level ▼</div><div id="cam-igcse" class="sub-sub"><div class="subject" onclick="go('materials')">⚛️ Physics - 0625</div><div class="subject" onclick="go('materials')">🧪 Chemistry - 0620</div><div class="subject" onclick="go('materials')">🧬 Biology - 0610</div><div class="subject" onclick="go('materials')">➗ Mathematics - 0580</div></div>
<div class="level" onclick="toggleSub('cam-adv')">Cambridge Advanced ▼</div><div id="cam-adv" class="sub-sub"><div class="subject" onclick="go('materials')">⚛️ Physics - 9702</div><div class="subject" onclick="go('materials')">🧪 Chemistry - 9701</div><div class="subject" onclick="go('materials')">🧬 Biology - 9700</div><div class="subject" onclick="go('materials')">➗ Mathematics - 9709</div></div>
<br><b>🟢 NECTA</b>
<div class="level" onclick="toggleSub('necta-prim')">NECTA Primary ▼</div><div id="necta-prim" class="sub-sub"><div class="subject" onclick="go('materials')">⚛️ Physics / Science</div><div class="subject" onclick="go('materials')">🧪 Chemistry / Science</div><div class="subject" onclick="go('materials')">🧬 Biology / Science</div><div class="subject" onclick="go('materials')">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('necta-o')">NECTA O Level ▼</div><div id="necta-o" class="sub-sub"><div class="subject" onclick="go('materials')">⚛️ Physics</div><div class="subject" onclick="go('materials')">🧪 Chemistry</div><div class="subject" onclick="go('materials')">🧬 Biology</div><div class="subject" onclick="go('materials')">➗ Mathematics</div></div>
<div class="level" onclick="toggleSub('necta-a')">NECTA A Level ▼</div><div id="necta-a" class="sub-sub"><div class="subject" onclick="go('materials')">⚛️ Physics</div><div class="subject" onclick="go('materials')">🧪 Chemistry</div><div class="subject" onclick="go('materials')">🧬 Biology</div><div class="subject" onclick="go('materials')">➗ Mathematics</div></div>
</div></div>

<!-- PAST PAPERS -->
<div id="page-past" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>📄 Past Papers</h2><p>Preview FREE. Download = PAID. Copy disabled.</p>
<div class="box nocopy"><h3>🔵 Cambridge - Physics IGCSE 0625 - 2023 Paper 2</h3><p>Preview: Q1... Q2... Full paper locked.</p><button class="btn btn-red" onclick="payAlert('Cambridge Physics Paper')">💳 Pay to Download</button></div>
<div class="box nocopy"><h3>🟢 NECTA - Physics O Level - 2023</h3><p>Preview: Q1... Q2... Full paper locked.</p><button class="btn btn-red" onclick="payAlert('NECTA Physics Paper')">💳 Pay to Download</button></div>
<div class="box nocopy"><h3>🔵 Cambridge - Mathematics 0580 - 2023 Paper 2</h3><p>Preview... Full paper locked.</p><button class="btn btn-red" onclick="payAlert('Cambridge Maths Paper')">💳 Pay to Download</button></div>
</div></div>

<!-- MATERIALS -->
<div id="page-materials" class="page"><div class="box nocopy"><span class="back" onclick="go('home')">← Back</span><h2>📖 Materials</h2><div class="lock">🔒 Preview FREE - Download = PAID - Copy/Paste Disabled ⛔</div>
<p>You can READ preview FREE. To DOWNLOAD PDF, pay first.</p></div>
<div class="box nocopy"><h3>⚛️ Physics - IGCSE - Forces</h3><p>Force = Mass x Acceleration. Example: mass 2kg, acceleration 3m/s², Force = 6N. Preview only...</p><p style="color:#888">...Preview ends. Pay to download full notes...</p><button class="btn btn-red" onclick="showPay()">💳 Pay to Download This Material</button>
<div id="paybox" style="display:none;border
