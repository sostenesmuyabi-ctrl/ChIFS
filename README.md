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
<div id="m-about" class="sub"><p>ChIFS is an interactive learning platform for Cambridge and NECTA students in Tanzania and beyond.
