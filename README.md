<!DOCTYPE html>
<html><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>ChIFS</title>
<style>
body{margin:0;font-family:Arial;background:#f0f9ff}
header{background:#0f2a5a;color:white;padding:12px;display:flex;justify-content:space-between;align-items:center}
#menuBtn{background:#facc15;border:none;padding:12px 16px;border-radius:8px;font-weight:bold;font-size:18px}
.box{background:white;margin:12px;padding:16px;border-radius:12px}
.btn{display:block;background:#0f2a5a;color:white;text-align:center;padding:14px;border-radius:10px;margin:8px 0;font-weight:bold;border:none;width:100%;font-size:16px}
.btnY{background:#facc15;color:black}.btnG{background:#16a34a}.btnR{background:#e60000}
input,select{width:100%;padding:12px;margin:6px 0;border:1px solid #ccc;border-radius:8px;box-sizing:border-box}
#drawer{position:fixed;top:0;right:-100%;width:85%;max-width:340px;height:100%;background:white;z-index:1000;overflow-y:auto;padding:15px}
#overlay{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,.5);display:none;z-index:999}
.mitem{padding:14px;border-bottom:1px solid #eee;font-weight:bold}
.level{background:#e0e7ff;padding:10px;border-radius:8px;margin:6px 0;font-weight:bold}
.subject{background:white;padding:9px;border:1px solid #ddd;border-radius:6px;margin:4px 0}
</style></head><body>

<header><div><b style="font-size:20px">ChIFS</b><br><small>Cambridge • NECTA • Science</small></div><button id="menuBtn" onclick="openMenu()">☰ MENU</button></header>

<!-- HOME -->
<div id="p-home">
<div class="box" style="text-align:center"><h1>Welcome to ChIFS! 👋</h1><p><b>Cambridge & NECTA Interactive Learning for Science</b></p><p>Physics, Chemistry, Biology & Mathematics</p><button class="btn btnY" onclick="openMenu()">☰ Open Menu → See All</button></div>
<div class="box"><button class="btn" onclick="showPage('p-about')">ℹ️ About Us</button><button class="btn" onclick="showPage('p-reg')">📝 Registration FREE</button><button class="btn" onclick="showPage('p-login')">🔑 Login Daily</button><button class="btn" onclick="showPage('p-res')">📚 Resources</button><button class="btn" onclick="showPage('p-past')">📄 Past Papers</button><button class="btn" onclick="showPage('p-materials')">📖 Materials</button><button class="btn" onclick="showPage('p-pay')">💳 Payment</button><button class="btn" onclick="showPage('p-faq')">❓ FAQ</button></div>
</div>

<!-- ABOUT -->
<div id="p-about" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>ℹ️ About Us</h2><p>ChIFS helps Cambridge and NECTA students master Physics, Chemistry, Biology and Mathematics through interactive boards, live classes, resources and past papers.</p><p>Registration: FREE. Materials Download: PAID.</p></div></div>

<!-- REG -->
<div id="p-reg" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>📝 Registration - FREE</h2><button class="btn" onclick="showPage('p-regS')">🎓 Student - FREE</button><button class="btn btnG" onclick="showPage('p-regT')">👩🏾‍🏫 Teacher - FREE</button><button class="btn btnY" onclick="showPage('p-login')">🔑 Already Registered? Login</button></div></div>

<div id="p-regS" style="display:none"><div class="box"><button onclick="showPage('p-reg')">← Back</button><h2>🎓 Student - FREE</h2>
<input id="s-name" placeholder="Full Name *"><input id="s-phone" placeholder="Phone *">
<select id="s-level"><option>Select Level</option><option>Cambridge Early Years</option><option>Cambridge Primary</option><option>Cambridge Lower Secondary</option><option>Cambridge Upper Secondary - IGCSE / O Level</option><option>Cambridge Advanced</option><option>NECTA Primary</option><option>NECTA O Level</option><option>NECTA A Level</option></select>
<select id="s-sub"><option>Select Subject</option><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>All Science</option></select>
<p><b>Q1 Why join?</b></p><select id="s-q1"><option>To pass exams</option><option>To understand science</option><option>For live classes</option><option>For past papers</option></select>
<p><b>Q2 How learn best?</b></p><select id="s-q2"><option>Live class</option><option>Reading notes</option><option>Quiz</option><option>All</option></select>
<p><b>Q3 Hours per week?</b></p><select id="s-q3"><option>1-2 hours</option><option>3-5 hours</option><option>6+ hours</option></select>
<input id="s-pass" type="password" placeholder="Create Password *">
<button class="btn" onclick="regS()">✅ Register FREE</button><p id="s-msg"></p></div></div>

<div id="p-regT" style="display:none"><div class="box"><button onclick="showPage('p-reg')">← Back</button><h2>👩🏾‍🏫 Teacher - FREE</h2>
<input id="t-name" placeholder="Full Name *"><input id="t-phone" placeholder="Phone *">
<select id="t-sub"><option>Select Subject</option><option>Physics</option><option>Chemistry</option><option>Biology</option><option>Mathematics</option><option>All Science</option></select>
<p><b>Q1 What teach best?</b></p><select id="t-q1"><option>Theory</option><option>Practical</option><option>Past Papers</option><option>All</option></select>
<p><b>Q2 Can teach Live?</b></p><select id="t-q2"><option>Yes Live</option><option>Only recorded</option><option>Notes only</option></select>
<p><b>Q3 Have materials?</b></p><select id="t-q3"><option>Yes</option><option>Some</option><option>No</option></select>
<input id="t-pass" type="password" placeholder="Create Password *">
<button class="btn btnG" onclick="regT()">✅ Register FREE</button><p id="t-msg"></p></div></div>

<!-- LOGIN -->
<div id="p-login" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>🔑 Login Daily</h2>
<input id="l-phone" placeholder="Phone"><input id="l-pass" type="password" placeholder="Password">
<button class="btn" onclick="doLogin()">🔑 Login</button><p id="l-msg"></p>
<div id="l-welcome" style="display:none;background:#dcfce7;padding:12px;border-radius:8px"></div>
<button class="btn btnR" id="logoutBtn" style="display:none" onclick="doLogout()">Logout</button>
<p>Not registered? <b onclick="showPage('p-reg')">Register FREE</b></p></div></div>

<!-- RESOURCES -->
<div id="p-res" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>📚 Resources</h2>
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

<!-- PAST -->
<div id="p-past" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>📄 Past Papers</h2><p>Preview FREE. Download = PAID.</p></div>
<div class="box"><h3>🔵 Cambridge Physics 0625 - 2023</h3><p>Preview Q1... Q2... Locked.</p><button class="btn btnR" onclick="payNow('Cambridge Physics')">💳 Pay to Download</button></div>
<div class="box"><h3>🟢 NECTA Physics O Level - 2023</h3><p>Preview Q1... Q2... Locked.</p><button class="btn btnR" onclick="payNow('NECTA Physics')">💳 Pay to Download</button></div></div>

<!-- MATERIALS -->
<div id="p-materials" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>📖 Materials</h2><p>🔒 Preview FREE - Download = PAID - Copy Disabled</p></div>
<div class="box"><h3>⚛️ Physics - Forces</h3><p>Force = Mass x Acceleration. Example: 2kg x 3 = 6N. Preview only...</p><button class="btn btnR" onclick="payNow('Physics Forces')">💳 Pay to Download</button></div>
<div class="box"><h3>🧪 Chemistry - Acids</h3><p>Acid produces H+ ions. Example HCl, H2SO4. Preview only...</p><button class="btn btnR" onclick="payNow('Chemistry Acids')">💳 Pay to Download</button></div>
<div class="box"><h3>➗ Maths - Area & Perimeter</h3><p>Area = L x W. Perimeter = 2(L+W). Preview only...</p><button class="btn btnR" onclick="payNow('Maths Area')">💳 Pay to Download</button></div></div>

<!-- PAY -->
<div id="p-pay" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>💳 Payment</h2>
<p><b>M-PESA:</b> 0762168461<br>Name: MUYABI MKANJABI SOSTENES</p>
<p><b>CRDB:</b> 10298829555<br>Name: MUYABI MKANJABI SOSTENES</p>
<p><b>EQUITY:</b> 3012111342900<br>Name: MUYABI MKANJABI SOSTENES</p>
<p>After paying, send receipt on WhatsApp 0762168461</p></div></div>

<!-- FAQ -->
<div id="p-faq" style="display:none"><div class="box"><button onclick="showPage('p-home')">← Back</button><h2>❓ FAQ</h2><p><b>Is registration free?</b><br>Yes, FREE for Students & Teachers.</p><p><b>How to login daily?</b><br>Menu → Login → Phone + Password.</p><p><b>How to pay?</b><br>M-Pesa 0762168461 / CRDB 10298829555 / Equity 3012111342900. Name: MUYABI MKANJABI SOSTENES</p></div></div>

<!-- MENU -->
<div id="overlay" onclick="closeMenu()"></div>
<div id="drawer">
<button style="float:right;padding:8px 12px" onclick="closeMenu()">✕ Close</button>
<h2>☰ ChIFS Menu</h2>
<div class="mitem" onclick="goMenu('p-about')">ℹ️ About Us ›</div>
<div class="mitem" onclick="goMenu('p-reg')">📝 Registration - FREE ›</div>
<div class="mitem" onclick="goMenu('p-login')">🔑 Login ›</div>
<div class="mitem" onclick="goMenu('p-res')">📚 Resources ›</div>
<div class="mitem" onclick="goMenu('p-past')">📄 Past Papers ›</div>
<div class="mitem" onclick="goMenu('p-materials')">📖 Materials ›</div>
<div class="mitem" onclick="goMenu('p-pay')">💳 Payment ›</div>
<div class="mitem" onclick="goMenu('p-faq')">❓ FAQ ›</div>
</div>

<script>
function hideAll(){var ids=['p-home','p-about','p-reg','p-regS','p-regT','p-login','p-res','p-past','p-materials','p-pay','p-faq'];for(var i=0;i<ids.length;i++){var el=document.getElementById(ids[i]);if(el)el.style.display='none';}}
function showPage(id){hideAll();var el=document.getElementById(id);if(el)el.style.display='block';window.scrollTo(0,0);}
function openMenu(){document.getElementById('drawer').style.right='0';document.getElementById('overlay').style.display='block';}
function closeMenu(){document.getElementById('drawer').style.right='-100%';document.getElementById('overlay').style.display='none';}
function goMenu(id){closeMenu();showPage(id);}
function payNow(item){alert('Pay for '+item+'\nM-Pesa: 0762168461\nCRDB: 10298829555\nEquity: 3012111342900\nName: MUYABI MKANJABI SOSTENES');window.open('https://wa.me/255762168461?text='+encodeURIComponent('Hello ChIFS, I paid for '+item));}
function saveUser(phone,pass,name,type){try{var users=JSON.parse(localStorage.getItem('chifs_users')||'[]');users=users.filter(function(u){return u.phone!==phone});users.push({phone:phone,pass:pass,name:name,type:type});localStorage.setItem('chifs_users',JSON.stringify(users));localStorage.setItem('chifs_current',JSON.stringify({phone:phone,name:name,type:type}));}catch(e){}}
function regS(){var n=document.getElementById('s-name').value;var p=document.getElementById('s-phone').value;var pw=document.getElementById('s-pass').value;if(!n||!p||!pw){document.getElementById('s-msg').innerHTML='Fill Name, Phone, Password';return;}saveUser(p,pw,n,'Student');window.open('https://wa.me/255762168461?text='+encodeURIComponent('NEW STUDENT FREE Name:'+n+' Phone:'+p));document.getElementById('s-msg').innerHTML='✅ Registered! Now Login daily.';}
function regT(){var n=document.getElementById('t-name').value;var p=document.getElementById('t-phone').value;var pw=document.getElementById('t-pass').value;if(!n||!p||!pw){document.getElementById('t-msg').innerHTML='Fill Name, Phone, Password';return;}saveUser(p,pw,n,'Teacher');window.open('https://wa.me/255762168461?text='+encodeURIComponent('NEW TEACHER FREE Name:'+n+' Phone:'+p));document.getElementById('t-msg').innerHTML='✅ Registered! Now Login daily.';}
function doLogin(){var p=document.getElementById('l-phone').value;var pw=document.getElementById('l-pass').value;var users=[];try{users=JSON.parse(localStorage.getItem('chifs_users')||'[]');}catch(e){}var found=null;for(var i=0;i<users.length;i++){if(users[i].phone===p && users[i].pass===pw){found=users[i];}}if(found){localStorage.setItem('chifs_current',JSON.stringify(found));document.getElementById('l-msg').innerHTML='✅ Welcome back '+found.name;document.getElementById('l-welcome').style.display='block';document.getElementById('l-welcome').innerHTML='👋 Hello '+found.name+' ('+found.type+') You are logged in.';document.getElementById('logoutBtn').style.display='block';}else{document.getElementById('l-msg').innerHTML='❌ Wrong Phone or Password';}}
function doLogout(){localStorage.removeItem('chifs_current');document.getElementById('l-welcome').style.display='none';document.getElementById('logoutBtn').style.display='none';document.getElementById('l-msg').innerHTML='Logged out';}
</script>
</body></html>
