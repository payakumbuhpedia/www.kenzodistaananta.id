<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Cyber Security Researcher & Ethical Hacker Portfolio">
<title>Kenzodistaananta | Cyber Security Researcher</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
:root{
--bg:#0b0f19;
--card:rgba(255,255,255,0.05);
--text:#ffffff;
--muted:#94a3b8;
--accent:#4f8cff;
--border:rgba(255,255,255,0.08);
}

.light{
--bg:#f4f6fa;
--card:#ffffff;
--text:#111827;
--muted:#4b5563;
--accent:#2563eb;
--border:#e5e7eb;
}

*{margin:0;padding:0;box-sizing:border-box;}

body{
font-family:'Inter',sans-serif;
background:var(--bg);
color:var(--text);
transition:0.3s ease;
scroll-behavior:smooth;
}

/* Animated Background */
body::before{
content:'';
position:fixed;
top:-50%;
left:-50%;
width:200%;
height:200%;
background:radial-gradient(circle at 20% 20%,rgba(79,140,255,0.15),transparent 40%),
radial-gradient(circle at 80% 80%,rgba(124,77,255,0.15),transparent 40%);
animation:moveBg 20s linear infinite;
z-index:-1;
}

@keyframes moveBg{
0%{transform:rotate(0deg);}
100%{transform:rotate(360deg);}
}

/* NAVBAR */
header{
position:fixed;
top:0;
width:100%;
backdrop-filter:blur(10px);
background:var(--card);
border-bottom:1px solid var(--border);
z-index:999;
}

.nav{
display:flex;
justify-content:space-between;
align-items:center;
padding:15px 20px;
max-width:1200px;
margin:auto;
}

.logo{
font-weight:700;
}

.logo span{color:var(--accent);}

.menu{
display:flex;
gap:25px;
}

.menu a{
color:var(--muted);
font-size:.9rem;
text-decoration:none;
}

.menu a:hover{color:var(--accent);}

.toggle{
cursor:pointer;
font-size:1rem;
}

.hamburger{display:none;font-size:1.3rem;}

@media(max-width:768px){
.menu{
position:absolute;
top:60px;
left:0;
width:100%;
flex-direction:column;
background:var(--card);
display:none;
padding:20px 0;
text-align:center;
}
.menu.active{display:flex;}
.hamburger{display:block;}
}

/* HERO */
.hero{
padding-top:120px;
text-align:center;
padding-bottom:120px;
max-width:800px;
margin:auto;
}

.hero h1{
font-size:2.8rem;
}

.hero span{color:var(--accent);}

.typing{
margin-top:15px;
color:var(--muted);
height:24px;
}

.btn{
display:inline-block;
margin-top:30px;
padding:12px 25px;
border-radius:8px;
background:var(--accent);
color:white;
text-decoration:none;
font-size:.9rem;
}

/* SECTION */
.section{
padding:80px 20px;
max-width:1200px;
margin:auto;
}

.section h2{
margin-bottom:40px;
border-left:4px solid var(--accent);
padding-left:10px;
}

/* GRID */
.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:30px;
}

.card{
background:var(--card);
padding:25px;
border-radius:15px;
border:1px solid var(--border);
transition:.3s;
cursor:pointer;
}

.card:hover{
transform:translateY(-10px);
}

/* MODAL */
.modal{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.7);
display:none;
justify-content:center;
align-items:center;
}

.modal-content{
background:var(--card);
padding:30px;
border-radius:12px;
max-width:500px;
}

footer{
padding:40px;
text-align:center;
font-size:.8rem;
color:var(--muted);
border-top:1px solid var(--border);
}

@media(max-width:480px){
.hero h1{font-size:1.9rem;}
}
</style>
</head>

<body>

<header>
<div class="nav">
<div class="logo">KENZODISTA<span>ANANTA</span></div>

<div>
<span class="toggle" onclick="toggleMode()"><i class="fas fa-moon"></i></span>
<span class="hamburger" onclick="toggleMenu()"><i class="fas fa-bars"></i></span>
</div>

<div class="menu" id="menu">
<a href="#blog">Blog</a>
<a href="#projects">Projects</a>
<a href="#contact">Contact</a>
</div>
</div>
</header>

<section class="hero">
<h1>Cyber Security <span>Researcher</span></h1>
<div class="typing" id="typing"></div>
<a href="#blog" class="btn">Explore Articles</a>
</section>

<section id="blog" class="section">
<h2>Latest Research</h2>
<div class="grid">
<div class="card" onclick="openModal('Advanced Web Security Analysis based on global OWASP standard.')">
<h3>Advanced Web Security</h3>
<p>Modern vulnerability research & defensive security techniques.</p>
</div>

<div class="card" onclick="openModal('Red team methodology simulation for enterprise defense.')">
<h3>Red Team Simulation</h3>
<p>Penetration testing framework and threat modeling.</p>
</div>
</div>
</section>

<section id="contact" class="section">
<h2>Contact</h2>
<p>Email: payakumbuhpediastoreid@gmail.com</p>
</section>

<footer>
© 2026 Kenzodistaananta. All Rights Reserved. Intellectual Property Protected.
</footer>

<div class="modal" id="modal">
<div class="modal-content">
<p id="modalText"></p>
<br>
<button onclick="closeModal()">Close</button>
</div>
</div>

<script>

function toggleMenu(){
document.getElementById("menu").classList.toggle("active");
}

function toggleMode(){
document.body.classList.toggle("light");
}

function openModal(text){
document.getElementById("modal").style.display="flex";
document.getElementById("modalText").textContent=text;
}

function closeModal(){
document.getElementById("modal").style.display="none";
}

/* Typing */
const textArr=["Ethical Hacking","Penetration Testing","Cyber Defense Specialist"];
let i=0,j=0,current="",isDeleting=false;
function type(){
current=textArr[i];
if(!isDeleting){
document.getElementById("typing").textContent=current.slice(0,++j);
if(j===current.length){isDeleting=true;setTimeout(type,1000);return;}
}else{
document.getElementById("typing").textContent=current.slice(0,--j);
if(j===0){isDeleting=false;i=(i+1)%textArr.length;}
}
setTimeout(type,isDeleting?50:80);
}
type();

</script>

</body>
</html>
