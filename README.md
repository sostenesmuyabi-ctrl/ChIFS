<!DOCTYPE html>
<html><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>ChIFS - Cambridge & NECTA Science</title>
<style>
body{margin:0;font-family:Arial;background:#f0f9ff;color:#111}
header{background:#0f2a5a;color:white;padding:12px;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:100}
.box{background:white;margin:12px;padding:16px;border-radius:12px;box-shadow:0 2px 8px #ddd}
.btn{display:block;background:#0f2a5a;color:white;text-align:center;padding:14px;border-radius:10px;margin:8px 0;font-weight:bold;border:none;width:100%;font-size:16px;cursor:pointer;text-decoration:none}
.btnY{background:#facc15;color:#111}.btnG{background:#16a34a}.btnR{background:#e60000}
input,select{width:100%;padding:12px;margin:6px 0;border:1px solid #ccc;border-radius:8px;box-sizing:border-box}
#drawer{position:fixed;top:0;right:-100%;width:85%;max-width:340px;height:100%;background:white;z-index:1000;overflow-y:auto;padding:15px}
#overlay{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,.5);display:none;z-index:999}
.mitem{padding:14px;border-bottom:1px solid #eee;font-weight:bold;cursor:pointer}
.level{background:#e0e7ff;padding:10px;border-radius:8px;margin:6px 0;font-weight:bold;cursor:pointer}
.subject{background:white;padding:9px;border:1px solid #ddd;border-radius:6px;margin:4px 0;cursor:pointer}
.server{background:#e0f2fe;padding:10px;border-radius:8px;text-align:center;font-weight:bold}
.qbox{background:#f8fafc;padding:12px;border-radius:8px;margin:8px 0}
.opt{padding:10px;background:white;border:1px solid #ddd;border-radius:8px;margin:5px 0;cursor:pointer}
.opt.sel{background:#dbeafe;border-color:#0f2a5a;font-weight:bold}
canvas{border:2px solid #0f2a5a;border-radius:10px;background:white;width:100%;touch-action:none}
.toolBtn{padding:8px 10px;border:none;border-radius:6px;background:#e0e7ff;font-weight:bold;margin:2px;cursor:pointer}
</style></head><body>

<header><div><b style="font-size:22px">ChIFS</b><br><small>Cambridge • NECTA • Science</small></div><button style="background:#facc15;border:none;padding:12px 16px;border-radius:8px;font-weight:bold;font-size:18px" onclick="openMenu()">☰ MENU</button></header>

<!-- HOME -->
<div id="p-home">
<div class="box" style="text-align:center"><h1>Welcome to ChIFS! 👋</h1><p><b>Cambridge & NECTA Interactive Learning for Science</b></p><p>Physics • Chemistry • Biology • Mathematics</p><div class="server" id="serverStatus">🌐 Server: Checking...</div><button class="btn btnY" onclick="openMenu()">☰ Open Menu → See All</button></div>
<div class="box"><button class="btn" onclick="showPage('p-about')">ℹ️ About Us</button><button class="btn" onclick="showPage('p-reg')">📝 Registration FREE</button><button class="btn" onclick="showPage('p-login')">🔑 Login Daily</button><button class="btn" onclick="showPage('p-res')">📚 Resources</button><button class="btn" onclick="showPage('p-past')">📄 Past Papers</button><button class="btn" onclick="showPage('p-materials')">📖 Materials</button><button class="btn" onclick="showPage('p-quiz')">🧠 Quiz</button><button class="btn" onclick="showPage('p-calc')">🧮 Calculator</button><button class="btn" onclick="showPage('p-boards')">🎨 Boards & Live Class</button><button class="btn" onclick="showPage('p-pay')">💳 Payment</button><button class="btn" onclick="showPage('p-faq')">❓ FAQ</button></div>
<div class="box"><h2>Why ChIFS?</h2><p>✅ Register Once FREE - Login from ANY phone via Server<br>✅ Cambridge + NECTA in one place<br>✅ All Science Subjects<br>✅ Live Classes + Interactive Boards<br>✅ Past Papers + Quiz + Calculator<br>✅ Materials: Preview FREE, Download = PAID</p></div>
</div>

<!-- ABOUT -->
<div id="p-about" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>ℹ️ About Us</h2><p>ChIFS helps Cambridge and NECTA students master Physics, Chemistry, Biology and Mathematics through interactive boards, live classes, resources, past papers, quiz and calculator.</p><p><b>Mission:</b> Make science simple, interactive and fun.</p><p><b>Registration:</b> FREE. Saved on Server. Login from any phone.</p><p><b>Materials:</b> Preview FREE, Download PAID to protect teachers.</p></div></div>

<!-- REG -->
<div id="p-reg" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>📝 Registration - FREE</h2><p>✅ Register Once, Login Daily from ANY phone</p><button class="btn" onclick="showPage('p-regS')">🎓 Student - FREE</button><button class="btn btnG" onclick="showPage('p-regT')">👩🏾‍🏫 Teacher - FREE</button><button class="btn btnY" onclick="showPage('p-login')">🔑 Already Registered? Login</button></div></div>

<div id="p-regS" style="display:none"><div class="box"><button onclick="showPage('p-reg')">← Back</button><h2>🎓 Student - FREE + Server</h2>
<input id="s-name" placeholder="Full Name *"><input id="s-phone" placeholder="Phone *">
<select id="s-level"><option>Select Level</option><option>Cambridge Early Years</option><option>Cambridge Primary</option><option>Cambridge Lower Secondary</option><option>Cambridge Upper Secondary - IGCSE / O Level</option><option>Cambridge Advanced</option><option>NECTA Primary</option><option>NECTA O Level</option><option>NECTA A Level</option></select>
<select id="s-sub"><option>Select Subject</option><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>All Science</option></select>
<p><b>Q1 Why join?</b></p><select id="s-q1"><option>To pass exams</option><option>To understand science</option><option>For live classes</option><option>For past papers</option></select>
<p><b>Q2 How learn best?</b></p><select id="s-q2"><option>Live class</option><option>Reading notes</option><option>Quiz</option><option>All</option></select>
<p><b>Q3 Hours per week?</b></p><select id="s-q3"><option>1-2 hours</option><option>3-5 hours</option><option>6+ hours</option></select>
<input id="s-pass" type="password" placeholder="Create Password *">
<button class="btn" onclick="regS()">✅ Register FREE to Server</button><p id="s-msg"></p></div></div>

<div id="p-regT" style="display:none"><div class="box"><button onclick="showPage('p-reg')">← Back</button><h2>👩🏾‍🏫 Teacher - FREE + Server</h2>
<input id="t-name" placeholder="Full Name *"><input id="t-phone" placeholder="Phone *">
<select id="t-sub"><option>Select Subject</option><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>All Science</option></select>
<p><b>Q1 What teach best?</b></p><select id="t-q1"><option>Theory</option><option>Practical</option><option>Past Papers</option><option>All</option></select>
<p><b>Q2 Can teach Live?</b></p><select id="t-q2"><option>Yes Live</option><option>Only recorded</option><option>Notes only</option></select>
<p><b>Q3 Have materials?</b></p><select id="t-q3"><option>Yes</option><option>Some</option><option>No</option></select>
<input id="t-pass" type="password" placeholder="Create Password *">
<button class="btn btnG" onclick="regT()">✅ Register FREE to Server</button><p id="t-msg"></p></div></div>

<!-- LOGIN -->
<div id="p-login" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>🔑 Login Daily - From ANY Phone</h2>
<input id="l-phone" placeholder="Phone"><input id="l-pass" type="password" placeholder="Password">
<button class="btn" onclick="doLogin()">🔑 Login via Server</button><p id="l-msg"></p>
<div id="l-welcome" style="display:none;background:#dcfce7;padding:12px;border-radius:8px"></div>
<button class="btn btnR" id="logoutBtn" style="display:none" onclick="doLogout()">Logout</button>
<p>Not registered? <b onclick="showPage('p-reg')">Register FREE</b></p></div></div>

<!-- RESOURCES -->
<div id="p-res" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>📚 Resources - Cambridge & NECTA</h2>
<b>🔵 CAMBRIDGE</b>
<div class="level">Early Years</div><div class="subject" onclick="showPage('p-materials')">⚛️ Physics</div><div class="subject" onclick="showPage('p-materials')">🧪 Chemistry</div><div class="subject" onclick="showPage('p-materials')">🧬 Biology</div><div class="subject" onclick="showPage('p-materials')">➗ Mathematics</div>
<div class="level">Cambridge Primary</div><div class="subject" onclick="showPage('p-materials')">⚛️ Physics</div><div class="subject" onclick="showPage('p-materials')">🧪 Chemistry</div><div class="subject" onclick="showPage('p-materials')">🧬 Biology</div><div class="subject" onclick="showPage('p-materials')">➗ Mathematics</div>
<div class="level">Cambridge Lower Secondary</div><div class="subject" onclick="showPage('p-materials')">⚛️ Physics</div><div class="subject" onclick="showPage('p-materials')">🧪 Chemistry</div><div class="subject" onclick="showPage('p-materials')">🧬 Biology</div><div class="subject" onclick="showPage('p-materials')">➗ Mathematics</div>
<div class="level">Cambridge Upper Secondary - IGCSE / O Level</div><div class="subject" onclick="showPage('p-materials')">⚛️ Physics 0625</div><div class="subject" onclick="showPage('p-materials')">🧪 Chemistry 0620</div><div class="subject" onclick="showPage('p-materials')">🧬 Biology 0610</div><div class="subject" onclick="showPage('p-materials')">➗ Mathematics 0580</div>
<div class="level">Cambridge Advanced</div><div class="subject" onclick="showPage('p-materials')">⚛️ Physics 9702</div><div class="subject" onclick="showPage('p-materials')">🧪 Chemistry 9701</div><div class="subject" onclick="showPage('p-materials')">🧬 Biology 9700</div><div class="subject" onclick="showPage('p-materials')">➗ Mathematics 9709</div>
<br><b>🟢 NECTA</b>
<div class="level">NECTA Primary</div><div class="subject" onclick="showPage('p-materials')">⚛️ Physics / Science</div><div class="subject" onclick="showPage('p-materials')">🧪 Chemistry / Science</div><div class="subject" onclick="showPage('p-materials')">🧬 Biology / Science</div><div class="subject" onclick="showPage('p-materials')">➗ Mathematics</div>
<div class="level">NECTA O Level</div><div class="subject" onclick="showPage('p-materials')">⚛️ Physics</div><div class="subject" onclick="showPage('p-materials')">🧪 Chemistry</div><div class="subject" onclick="showPage('p-materials')">🧬 Biology</div><div class="subject" onclick="showPage('p-materials')">➗ Mathematics</div>
<div class="level">NECTA A Level</div><div class="subject" onclick="showPage('p-materials')">⚛️ Physics</div><div class="subject" onclick="showPage('p-materials')">🧪 Chemistry</div><div class="subject" onclick="showPage('p-materials')">🧬 Biology</div><div class="subject" onclick="showPage('p-materials')">➗ Mathematics</div>
</div></div>

<!-- PAST PAPERS -->
<div id="p-past" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>📄 Past Papers</h2><p>Preview FREE. Download = PAID. Copy disabled.</p></div>
<div class="box"><h3>🔵 Cambridge Physics IGCSE 0625 - 2023 Paper 2</h3><p>Preview: Q1... Q2... Full paper locked.</p><button class="btn btnR" onclick="payNow('Cambridge Physics Paper')">💳 Pay to Download</button></div>
<div class="box"><h3>🟢 NECTA Physics O Level - 2023</h3><p>Preview: Q1... Q2... Full paper locked.</p><button class="btn btnR" onclick="payNow('NECTA Physics Paper')">💳 Pay to Download</button></div>
<div class="box"><h3>🔵 Cambridge Maths 0580 - 2023 Paper 2</h3><p>Preview... Locked.</p><button class="btn btnR" onclick="payNow('Cambridge Maths Paper')">💳 Pay to Download</button></div>
<div class="box"><h3>🟢 NECTA Chemistry O Level - 2023</h3><p>Preview... Locked.</p><button class="btn btnR" onclick="payNow('NECTA Chemistry Paper')">💳 Pay to Download</button></div></div>

<!-- MATERIALS -->
<div id="p-materials" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>📖 Materials</h2><p>🔒 Preview FREE - Download = PAID - Copy Disabled ⛔</p></div>
<div class="box"><h3>⚛️ Physics - IGCSE - Forces</h3><p>Force = Mass x Acceleration. Example: 2kg x 3m/s² = 6N. Preview only...</p><button class="btn btnR" onclick="showPay()">💳 Pay to Download This Material</button><div id="paybox" style="display:none;border:2px solid #e60000;padding:12px;border-radius:10px;background:#fff1f2"><b>M-PESA:</b> 0762168461<br>Name: MUYABI MKANJABI SOSTENES<br><b>CRDB:</b> 10298829555<br><b>EQUITY:</b> 3012111342900<br><br><button class="btn" onclick="paidWhatsApp('Physics Forces')">✅ I Have Paid - Send Receipt</button></div></div>
<div class="box"><h3>🧪 Chemistry - NECTA O Level - Acids</h3><p>Acid produces H+ ions in water. Example: HCl, H2SO4. Preview only...</p><button class="btn btnR" onclick="payNow('Chemistry Acids')">💳 Pay to Download</button></div>
<div class="box"><h3>🧬 Biology - Cells</h3><p>Cell is basic unit of life. Animal
