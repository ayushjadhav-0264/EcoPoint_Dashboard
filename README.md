# EcoPoint_Dashboard
Ecopint : Smart Recycling Reward Machine

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EcoPoint | Smart Recycling</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f3f8f4;color:#183b2b}
header{background:#123d2b;color:white;padding:20px 7%;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px}
header h2{color:#8ee6a2}
nav a{color:white;text-decoration:none;margin-left:18px;font-size:14px}
button{border:0;border-radius:9px;padding:11px 17px;background:#16864a;color:white;font-weight:bold;cursor:pointer}
button:hover{background:#106638}
.hero{padding:55px 7%;display:grid;grid-template-columns:1fr 1fr;align-items:center;gap:35px;background:#e2f3e6}
.hero h1{font-size:42px;margin-bottom:15px}
.hero p{line-height:1.7;margin-bottom:20px;color:#456252}
.machine{width:100%;max-height:350px;object-fit:contain;border-radius:15px}
section{padding:45px 7%}
h2{margin-bottom:20px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:18px}
.card{background:white;padding:23px;border-radius:15px;box-shadow:0 3px 12px #0000000c}
.card h3{margin-bottom:10px;color:#17683d}
.number{font-size:30px;font-weight:bold;color:#16864a}
.muted{color:#65766b;font-size:14px;line-height:1.6}
.panel{background:white;padding:25px;border-radius:15px;max-width:520px;margin:auto;box-shadow:0 3px 15px #0000000c}
input{width:100%;padding:12px;margin:8px 0 15px;border:1px solid #cbd9ce;border-radius:8px}
label{font-size:14px;font-weight:bold}
.hidden{display:none!important}
.reward{border:1px solid #e0e9e1}
footer{text-align:center;background:#123d2b;color:white;padding:25px}
#message{margin:12px 0;color:#16864a;font-size:14px}
.qr{width:160px;height:160px;object-fit:contain;margin:15px 0}
table{width:100%;border-collapse:collapse;margin-top:12px}
td,th{text-align:left;padding:12px;border-bottom:1px solid #e6eee7;font-size:14px}
@media(max-width:700px){
 .hero{grid-template-columns:1fr;padding:35px 6%}
 .hero h1{font-size:32px}
 nav{width:100%}
 nav a{margin:0 12px 0 0}
 section{padding:35px 6%}
}
</style>
</head>
<body>

<header>
<h2>♻ EcoPoint</h2>
<nav>
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#dashboard">Dashboard</a>
<a href="#rewards">Rewards</a>
<a href="#login">Login</a>
</nav>
</header>

<div class="hero" id="home">
<div>
<h1>Recycle Today.<br>Earn Tomorrow.</h1>
<p>EcoPoint is a smart recycling initiative that encourages students to recycle plastic bottles and metal cans while earning reward points.</p>
<a href="#login"><button>Get Started</button></a>
</div>
<div>
<img class="machine" src="assets/ecopoint-machine.png" alt="EcoPoint recycling machine">
</div>
</div>

<section id="about">
<h2>How EcoPoint Works</h2>
<div class="cards">
<div class="card"><h3>01. Register</h3><p class="muted">Create your student account.</p></div>
<div class="card"><h3>02. Recycle</h3><p class="muted">Bring an empty plastic bottle or metal can.</p></div>
<div class="card"><h3>03. Earn Points</h3><p class="muted">Earn 2 demo points for every accepted item.</p></div>
<div class="card"><h3>04. Redeem</h3><p class="muted">Use accumulated points to claim rewards.</p></div>
</div>
</section>

<section>
<h2>Accepted Materials</h2>
<div class="cards">
<div class="card"><h3>🥤 Plastic Bottles</h3><p class="muted">Empty plastic beverage bottles.</p></div>
<div class="card"><h3>🥫 Metal Cans</h3><p class="muted">Empty aluminium or metal beverage cans.</p></div>
</div>
</section>

<section id="login">
<h2>Student Account</h2>
<div class="panel" id="auth">
<h3>Create Account / Login</h3>
<p class="muted">Use the same account on this browser to access your demo dashboard.</p>
<label>Student Name</label>
<input id="name" placeholder="Enter your name">
<label>Student Email</label>
<input id="email" type="email" placeholder="Enter your email">
<label>Password</label>
<input id="password" type="password" placeholder="Enter password">
<button onclick="signup()">Create Account</button>
<button onclick="login()" style="background:#315d45">Login</button>
<p id="message"></p>
</div>
</section>

<section id="dashboard" class="hidden">
<h2>Student Dashboard</h2>
<div class="panel">
<h3 id="welcome">Welcome!</h3>
<p class="muted">Your recycling activity</p><br>
<div class="cards">
<div class="card"><p class="muted">Available Points</p><div class="number" id="points">0</div></div>
<div class="card"><p class="muted">Items Recycled</p><div class="number" id="items">0</div></div>
</div><br>
<h3>Deposit an Item (Demo)</h3>
<p class="muted">Choose the material you recycled. This simulates a machine deposit.</p><br>
<button onclick="deposit('Plastic Bottle')">+ Plastic Bottle</button>
<button onclick="deposit('Metal Can')">+ Metal Can</button>
<br><br>
<button onclick="logout()" style="background:#a33">Logout</button>
</div>
</section>

<section id="history" class="hidden">
<h2>Recycling History</h2>
<div class="panel">
<table>
<thead><tr><th>Material</th><th>Points</th></tr></thead>
<tbody id="historyRows"></tbody>
</table>
</div>
</section>

<section id="rewards">
<h2>Rewards Store</h2>
<div class="cards">
<div class="card reward"><h3>🎁 Basic Reward</h3><p class="muted">Redeem for 20 points.</p><br><button onclick="redeem(20,'Basic Reward')">Redeem</button></div>
<div class="card reward"><h3>📒 Stationery Kit</h3><p class="muted">Redeem for 50 points.</p><br><button onclick="redeem(50,'Stationery Kit')">Redeem</button></div>
<div class="card reward"><h3>🌱 Eco Champion</h3><p class="muted">Redeem for 100 points.</p><br><button onclick="redeem(100,'Eco Champion')">Redeem</button></div>
</div>
</section>

<section>
<h2>Share EcoPoint</h2>
<div class="panel" style="text-align:center">
<p class="muted">Scan this QR code to open the EcoPoint website after publishing it online.</p>
<img id="qr" class="qr" alt="Website QR code">
<p class="muted" id="qrText">Publish the website to generate its QR code.</p>
<button onclick="shareSite()">Share Website</button>
</div>
</section>

<footer>
<h3>♻ EcoPoint</h3>
<p>Small Actions. Greener Future.</p>
<p style="margin-top:10px;font-size:12px">A student DTI project prototype.</p>
</footer>

<script>
let currentUser = null;

function getUsers(){
 return JSON.parse(localStorage.getItem("ecoUsers") || "{}");
}
function saveUsers(users){
 localStorage.setItem("ecoUsers",JSON.stringify(users));
}
function signup(){
 let name=document.getElementById("name").value.trim();
 let email=document.getElementById("email").value.trim().toLowerCase();
 let password=document.getElementById("password").value;
 let users=getUsers();

 if(!name||!email||!password){
  message("Please fill all fields.");
  return;
 }
 if(users[email]){
  message("Account already exists. Please login.");
  return;
 }
 users[email]={name,password,points:0,items:0,history:[]};
 saveUsers(users);
 currentUser=email;
 showDashboard();
}
function login(){
 let email=document.getElementById("email").value.trim().toLowerCase();
 let password=document.getElementById("password").value;
 let users=getUsers();

 if(users[email] && users[email].password===password){
  currentUser=email;
  showDashboard();
 }else{
  message("Incorrect email or password.");
 }
}
function message(text){
 document.getElementById("message").textContent=text;
}
function showDashboard(){
 document.getElementById("auth").classList.add("hidden");
 document.getElementById("dashboard").classList.remove("hidden");
 document.getElementById("history").classList.remove("hidden");
 updateDashboard();
}
function updateDashboard(){
 let user=getUsers()[currentUser];
 if(!user)return;
 document.getElementById("welcome").textContent="Welcome, "+user.name+"!";
 document.getElementById("points").textContent=user.points;
 document.getElementById("items").textContent=user.items;
 document.getElementById("historyRows").innerHTML=
 user.history.map(item=>`<tr><td>${item.name}</td><td>${item.points}</td></tr>`).join("");
}
function deposit(type){
 let users=getUsers();
 let user=users[currentUser];
 if(!user)return;
 user.points+=2;
 user.items++;
 user.history.unshift({name:type,points:2});
 saveUsers(users);
 updateDashboard();
 alert("Successfully added 2 demo points!");
}
function redeem(cost,reward){
 let users=getUsers();
 let user=users[currentUser];
 if(!user){
  alert("Please login first.");
  return;
 }
 if(user.points<cost){
  alert("Not enough points!");
  return;
 }
 user.points-=cost;
 user.history.unshift({name:"Redeemed: "+reward,points:"-"+cost});
 saveUsers(users);
 updateDashboard();
 alert("Reward redeemed successfully!");
}
function logout(){
 currentUser=null;
 document.getElementById("auth").classList.remove("hidden");
 document.getElementById("dashboard").classList.add("hidden");
 document.getElementById("history").classList.add("hidden");
}
function shareSite(){
 if(!location.href.startsWith("http")){
  alert("Publish your website first to create a shareable QR code.");
  return;
 }
 if(navigator.share){
  navigator.share({title:"EcoPoint",url:location.href});
 }else{
  navigator.clipboard.writeText(location.href);
  alert("Website link copied!");
 }
}
if(location.protocol.startsWith("http")){
 document.getElementById("qr").src=
 "https://api.qrserver.com/v1/create-qr-code/?size=180x180&data="+encodeURIComponent(location.href);
 document.getElementById("qrText").textContent=location.href;
}else{
 document.getElementById("qr").classList.add("hidden");
}
</script>
</body>
</html>
