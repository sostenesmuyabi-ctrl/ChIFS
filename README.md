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
.sub.open
