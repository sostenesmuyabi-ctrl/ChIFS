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
.welcome{background:#dcfce7;padding:12px;border-radius:8px;text-align:center;font-weight:bold}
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
<div class="card" onclick="go('login')"><span>🔑</span><br><b>Login Daily</b></div>
<div class="card" onclick="go('res')"><span>📚</span><br><b>Resources</b></div>
<div class="card" onclick="go('past')"><span>📄</span><br><b>Past Papers</b></div>
<div class="card" onclick="go('materials')"><span>📖</span><br><b>Materials</b></div>
<div class="card" onclick="go('boards')"><span>🎨</span><br><b>Interactive Boards</b></div>
<div class="card" onclick="go('pay')"><span>💳</span><br><b>Payment</b></div>
</div>
<div class="box"><h2>Why ChIFS?</h2><p>✅ Registration FREE - Register Once, Login Daily<br>✅ Cambridge + NECTA in one place<br>✅ All Science Subjects<br>✅ Live Classes + Interactive Boards<br>✅ Past Papers with Answers<br>✅ Materials: Preview FREE, Download = PAID</p></div>
</div>

<!-- ABOUT -->
<div id="page-about" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>ℹ️ About Us</h2><p>ChIFS is an interactive learning platform for Cambridge and NECTA students in Tanzania and beyond. We help students master Physics, Chemistry, Biology and Mathematics through interactive boards, live classes, resources and past papers.</p><p><b>Our Mission:</b> Make science simple, interactive and fun.</p><p><b>Registration:</b> FREE for Students & Teachers. Register once, then login daily.</p><p><b>Materials Download:</b> PAID - to protect teachers' work.</p></div></div>

<!-- REGISTRATION -->
<div id="page-reg" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>📝 Registration - FREE</h2><div class="free">✅ FREE - Register Once, Login Daily</div><button class="btn" onclick="go('reg-student')">🎓 Register as Student - FREE →</button><button class="btn btn-green" onclick="go('reg-teacher')">👩🏾‍🏫 Register as Teacher - FREE →</button><button class="btn btn-yellow" onclick="go('login')">🔑 Already Registered? Login Here →</button></div></div>

<div id="page-reg-student" class="page"><div class="box"><span class="back" onclick="go('reg')">← Back</span><h2>🎓 Student Registration</h2><div class="free">✅ FREE - Answer 3 Questions</div>
<input id="s-name" placeholder="Full Name *"><input id="s-phone" placeholder="Phone / WhatsApp *">
<select id="s-level"><option>Select Level *</option><option>Cambridge Early Years</option><option>Cambridge Primary</option><option>Cambridge Lower Secondary</option><option>Cambridge Upper Secondary - IGCSE / O Level</option><option>Cambridge Advanced</option><option>NECTA Primary</option><option>NECTA O Level</option><option>NECTA A Level</option></select>
<select id="s-sub"><option>Select Subject *</option><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>All Science Subjects</option></select>
<input id="s-school" placeholder="School Name">
<div class="q"><b>Q1: Why join ChIFS?</b><select id="s-q1"><option>To pass exams</option><option>To understand science better</option><option>For live classes</option><option>For past papers</option></select></div>
<div class="q"><b>Q2: How do you learn best?</b><select id="s-q2"><option>Live class</option><option>Reading notes</option><option>Quiz / Questions</option><option>All of them</option></select></div>
<div class="q"><b>Q3: Hours per week?</b><select id="s-q3"><option>1-2 hours</option><option>3-5 hours</option><option>6+ hours</option></select></div>
<input id="s-pass" type="password" placeholder="Create Password *">
<button class="btn" onclick="regStudent()">✅ Register FREE →</button><p id="s-msg"></p><p>Already registered? <b style="color:#0f2a5a;cursor:pointer" onclick="go('login')">Login here</b></p></div></div>

<div id="page-reg-teacher" class="page"><div class="box"><span class="back" onclick="go('reg')">← Back</span><h2>👩🏾‍🏫 Teacher Registration</h2><div class="free">✅ FREE - Answer 3 Questions</div>
<input id="t-name" placeholder="Full Name *"><input id="t-phone" placeholder="Phone / WhatsApp *"><input id="t-email" placeholder="Email *">
<select id="t-sub"><option>Select Subject *</option><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>All Science</option></select>
<select id="t-level"><option>Select Levels *</option><option>Cambridge Only</option><option>NECTA Only</option><option>Cambridge + NECTA</option></select>
<input id="t-exp" placeholder="Years Experience">
<div class="q"><b>Q1: What can you teach best?</b><select id="t-q1"><option>Theory + Notes</option><option>Practical</option><option>Past Papers + Exam Tricks</option><option>All</option></select></div>
<div class="q"><b>Q2: Can you teach Live?</b><select id="t-q2"><option>Yes, Live</option><option>Only recorded</option><option>Notes only</option></select></div>
<div class="q"><b>Q3: Do you have materials?</b><select id="t-q3"><option>Yes, I have notes</option><option>Some</option><option>No, need ChIFS materials</option></select></div>
<input id="t-pass" type="password" placeholder="Create Password *">
<button class="btn btn-green" onclick="regTeacher()">✅ Register FREE as Teacher →</button><p id="t-msg"></p><p>Already registered? <b style="color:#0f2a5a;cursor:pointer" onclick="go('login')">Login here</b></p></div></div>

<!-- LOGIN -->
<div id="page-login" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>🔑 Login Daily</h2>
<p>Login with Phone + Password you used when you registered. Register once, login every day.</p>
<input id="l-phone" placeholder="Phone e.g. 076...">
<input id="l-pass" type="password" placeholder="Password">
<button class="btn" onclick="doLogin()">🔑 Login →</button>
<p id="l-msg"></p>
<div id="l-welcome" style="display:none" class="welcome"></div>
<p>Not registered? <b style="color:#0f2a5a;cursor:pointer" onclick="go('reg')">Register FREE here</b></p>
<button class="btn btn-red" id="logoutBtn" style="display:none" onclick="doLogout()">🚪 Logout</button>
</div></div>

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
<div id="paybox" style="display:none;border:2px solid #e60000;padding:12px;border-radius:10px;background:#fff1f2"><b>M-PESA:</b> 0762168461<br>Name: MUYABI MKANJABI SOSTENES<br><b>CRDB:</b> 10298829555<br><b>EQUITY:</b> 3012111342900<br><br><button class="btn" onclick="paidWhatsApp('Physics Forces Material')">✅ I Have Paid - Send Receipt →</button></div></div>
<div class="box nocopy"><h3>🧪 Chemistry - NECTA O Level - Acids</h3><p>Acid produces H+ ions in water. Example: HCl, H2SO4... Preview only...</p><button class="btn btn-red" onclick="payAlert('Chemistry Acids')">💳 Pay to Download</button></div>
<div class="box nocopy"><h3>➗ Mathematics - Area & Perimeter</h3><p>Area Rectangle = Length x Width. Perimeter = 2(L+W)... Preview only...</p><button class="btn btn-red" onclick="payAlert('Maths Area')">💳 Pay to Download</button></div>
</div>

<!-- BOARDS -->
<div id="page-boards" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>🎨 Interactive Boards & Live Class</h2><p>Draw, write, solve live with teacher.</p><button class="btn" onclick="alert('Live Class: Join via WhatsApp 0762168461 - Teacher will send link')">📹 Join Live Class →</button><button class="btn btn-yellow" onclick="alert('Interactive Board: Coming - Use Live Class for now')">🎨 Open Interactive Board</button>
<div style="border:2px dashed #0f2a5a;height:200px;border-radius:10px;display:flex;align-items:center;justify-content:center;text-align:center;margin-top:10px">✏️ Whiteboard Preview<br>Tap Join Live Class to draw together</div></div></div>

<!-- PAYMENT -->
<div id="page-pay" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>💳 Payment Methods</h2><p>Pay for Materials Download / Live Class. After paying, send screenshot on WhatsApp: <b>0762168461</b></p>
<div class="pay-box" style="border-left-color:#e60000"><b>📱 M-PESA</b><br>Number: <b>0762168461</b><br>Name: MUYABI MKANJABI SOSTENES<br><button class="copyBtn" onclick="copyText('0762168461')">📋 Copy M-Pesa</button></div>
<div class="pay-box"><b>🏦 CRDB BANK</b><br>Account: <b>10298829555</b><br>Name: MUYABI MKANJABI SOSTENES<br><button class="copyBtn" onclick="copyText('10298829555')">📋 Copy CRDB</button></div>
<div class="pay-box" style="border-left-color:#7c3aed"><b>🏦 EQUITY BANK</b><br>Account: <b>3012111342900</b><br>Name: MUYABI MKANJABI SOSTENES<br><button class="copyBtn" onclick="copyText('3012111342900')">📋 Copy Equity</button></div>
</div></div>

<!-- FAQ -->
<div id="page-faq" class="page"><div class="box"><span class="back" onclick="go('home')">← Back</span><h2>❓ FAQ</h2>
<div class="faq-q" onclick="toggleSub('faq1')">Is registration free? ▼</div><div id="faq1" class="faq-a">Yes! FREE for Students and Teachers. Register once, login daily. Just answer 3 questions.</div>
<div class="faq-q" onclick="toggleSub('faq2')">How do I login daily? ▼</div><div id="faq2" class="faq-a">Tap Menu → Login → Enter Phone + Password you used at registration.</div>
<div class="faq-q" onclick="toggleSub('faq3')">How do I pay for materials? ▼</div><div id="faq3" class="faq-a">M-Pesa 0762168461 or CRDB 10298829555 or Equity 3012111342900. Name: MUYABI MKANJABI SOSTENES. Then send receipt on WhatsApp.</div>
<div class="faq-q" onclick="toggleSub('faq4')">Can I copy materials? ▼</div><div id="faq4" class="faq-a">No. Copy/Paste is disabled to protect teachers' work. Preview is FREE, Download is PAID.</div>
<div class="faq-q" onclick="toggleSub('faq5')">Do you have past papers? ▼</div><div id="faq5" class="faq-a">Yes, Cambridge + NECTA, with marking schemes. Preview FREE, Download PAID.</div>
</div></div>

<!-- DRAWER MENU -->
<div id="overlay" onclick="toggleMenu()"></div>
<div id="drawer">
<button class="close" style="float:right;background:#eee;border:none;padding:6px 10px;border-radius:6px" onclick="toggleMenu()">✕ Close</button>
<h2 style="color:#0f2a5a">☰ ChIFS Menu</h2>
<div class="menu-item" onclick="menuGo('about')">ℹ️ About Us <span>›</span></div>
<div class="menu-item" onclick="menuGo('reg')">📝 Registration - FREE <span>›</span></div>
<div class="menu-item" onclick="menuGo('login')">🔑 Login <span>›</span></div>
<div class="menu-item" onclick="menuGo('res')">📚 Resources - Cambridge & NECTA <span>›</span></div>
<div class="menu-item" onclick="menuGo('past')">📄 Past Papers <span>›</span></div>
<div class="menu-item" onclick="menuGo('materials')">📖 Materials - Preview FREE <span>›</span></div>
<div class="menu-item" onclick="menuGo('boards')">🎨 Interactive Boards & Live Class <span>›</span></div>
<div class="menu-item" onclick="menuGo('pay')">💳 Payment Methods <span>›</span></div>
<div class="menu-item" onclick="menuGo('faq')">❓ FAQ <span>›</span></div>
</div>

<script>
function toggleMenu(){document.getElementById(
