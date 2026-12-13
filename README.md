# camelot-academy-nukus
 Camelot Academy Online Testd

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Camelot Academy</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Georgia,serif;background:#fff;color:#32151a}
header{padding:22px 7%;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #eadde0}
.logo{font-size:25px;color:#941d35;font-weight:bold}
nav a{margin-left:18px;text-decoration:none;color:#49232a}
button{cursor:pointer;padding:10px 17px;border:0;border-radius:5px;background:#941d35;color:white}
.hero{text-align:center;padding:100px 20px;background:#fffaf8}
.hero h1{font-size:clamp(35px,7vw,60px);color:#941d35;margin-bottom:20px}
.hero p{font-size:18px;margin-bottom:28px}
section{padding:65px 8%;text-align:center}
h2{color:#941d35;margin-bottom:20px}
.cards{display:flex;justify-content:center;gap:20px;flex-wrap:wrap;margin-top:30px}
.card{border:1px solid #eadde0;border-radius:12px;padding:28px;width:260px}
footer{background:#32151a;color:white;text-align:center;padding:25px}
#lang{background:#b18a43;margin-left:12px}
</style>
</head>
<body>

<header>
<div class="logo">Camelot Academy</div>
<nav>
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#tests">Tests</a>
<a href="#contact">Contact</a>
<button id="lang" onclick="toggleLang()">Qq / EN</button>
</nav>
</header>

<main>
<div class="hero" id="home">
<h1 id="welcome">Welcome to Camelot Academy</h1>
<p id="subtitle">Discover your potential. Build your future.</p>
<button onclick="document.getElementById('tests').scrollIntoView({behavior:'smooth'})" id="start">Explore Tests</button>
</div>

<section id="about">
<h2 id="aboutTitle">About Us</h2>
<p id="aboutText">Camelot Academy is a place where knowledge, confidence and ambition grow.</p>
</section>

<section id="tests">
<h2 id="testsTitle">Online Tests</h2>
<div class="cards">
<div class="card">
<h3>English Test</h3>
<p>Test your English knowledge.</p>
<br>
<button onclick="alert('Tests will be available soon!')">Start Test</button>
</div>
<div class="card">
<h3>Grammar Test</h3>
<p>Improve your grammar skills.</p>
<br>
<button onclick="alert('Tests will be available soon!')">Start Test</button>
</div>
<div class="card">
<h3>Vocabulary Test</h3>
<p>Build your vocabulary.</p>
<br>
<button onclick="alert('Tests will be available soon!')">Start Test</button>
</div>
</div>
</section>

<section id="contact">
<h2>Contact</h2>
<p>Camelot Academy</p>
</section>
</main>

<footer>© 2026 Camelot Academy. All rights reserved.</footer>

<script>
let qq=false;
function toggleLang(){
qq=!qq;
document.getElementById('welcome').textContent=qq?'Camelot Academy — Bilim orayı':'Welcome to Camelot Academy';
document.getElementById('subtitle').textContent=qq?'Bilim al, keleshigińdi qur!':'Discover your potential. Build your future.';
document.getElementById('aboutTitle').textContent=qq?'Biz haqqımızda':'About Us';
document.getElementById('aboutText').textContent=qq?'Camelot Academy — bilim hám rawajlanıw orayı.':'Camelot Academy is a place where knowledge, confidence and ambition grow.';
document.getElementById('testsTitle').textContent=qq?'Testler':'Online Tests';
document.getElementById('start').textContent=qq?'Testlerdi kóriw':'Explore Tests';
}
</script>

</body>
</html>
