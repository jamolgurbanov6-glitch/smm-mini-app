# smm-mini-app
3D SMM Telegram Mini App

<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<meta name="theme-color" content="#10091e">
<title>3D MARKET | Premium SMM</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
:root{--bg:#10091e;--panel:#211437;--gold:#f5cb70;--purple:#9b59ff;--muted:#b6a8ca}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse at top,#38204f 0%,#10091e 55%);color:white;font-family:Arial,sans-serif;padding:18px 16px 100px}
.app{max-width:500px;margin:auto}
header{display:flex;justify-content:space-between;align-items:center}
.logo{font-size:22px;font-weight:900;letter-spacing:1px}
.logo span{color:var(--gold)}
.wallet{background:linear-gradient(135deg,#503174,#241437);border:1px solid #a77c49;border-radius:15px;padding:11px;color:var(--gold);font-size:12px}
.wallet b{font-size:14px}
.hero{margin-top:24px;padding:25px 20px;border-radius:25px;background:linear-gradient(125deg,#7844ad,#311c50 65%,#b18a42);box-shadow:0 15px 40px #0007;position:relative;overflow:hidden}
.hero:after{content:"✦";position:absolute;right:20px;top:10px;font-size:95px;color:#ffffff35}
.hero h1{font-size:29px;line-height:1.15;margin:0 0 10px}
.hero h1 span{color:#ffdc91}
.hero p{font-size:13px;color:#f0e3ff;line-height:1.5;max-width:75%}
.goldbtn{border:0;border-radius:12px;padding:13px 19px;background:linear-gradient(110deg,#f9df9d,#c18c37);color:#281638;font-weight:900}
.title{font-size:19px;margin:27px 0 14px}
.search{width:100%;padding:15px;border:1px solid #57406d;border-radius:14px;background:#211632;color:white;font-size:14px;outline:none}
.categories{display:flex;gap:9px;overflow:auto;padding-bottom:5px}
.cat{white-space:nowrap;padding:12px 16px;background:#281b39;border:1px solid #513965;border-radius:13px;color:#e5d7f2}
.cat.active{background:linear-gradient(120deg,#8d4ce0,#bc8a40);border-color:var(--gold);color:white}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.card{background:linear-gradient(145deg,#302047,#191126);border:1px solid #59406b;border-radius:20px;padding:16px;box-shadow:0 9px 24px #0005}
.picture{height:85px;border-radius:15px;display:flex;align-items:center;justify-content:center;font-size:45px;background:linear-gradient(135deg,#563179,#a06d42)}
.card h3{font-size:14px;margin:13px 0 6px}
.card p{font-size:11px;color:var(--muted);min-height:28px;line-height:1.4}
.price{font-size:13px;color:var(--gold);font-weight:bold}
.card button{width:100%;margin-top:12px;padding:12px;border:0;border-radius:11px;background:linear-gradient(110deg,#a66be7,#d0a14e);color:#170d23;font-weight:bold}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.stat{background:#291b3b;border:1px solid #49345e;border-radius:15px;padding:13px 5px;text-align:center}
.stat b{display:block;color:var(--gold);font-size:18px}
.stat small{color:#c7b8d7;font-size:10px}
.nav{position:fixed;bottom:0;left:0;right:0;background:#190f27f5;border-top:1px solid #604878;display:flex;justify-content:space-around;padding:12px 3px;z-index:5}
.nav button{background:none;border:0;color:#cbbbdc;font-size:10px}
.nav span{display:block;font-size:21px;margin-bottom:5px}
.modal{display:none;position:fixed;inset:0;background:#000b;z-index:10;align-items:center;justify-content:center;padding:18px}
.box{background:#281a39;border:1px solid var(--gold);border-radius:22px;padding:22px;width:100%;max-width:400px}
.box input{width:100%;padding:14px;margin:9px 0;border:1px solid #654b7c;background:#160e23;border-radius:11px;color:white}
.box button.submit{width:100%;padding:14px;border:0;border-radius:12px;background:linear-gradient(110deg,#e5bc68,#a66be7);font-weight:bold}
.close{float:right;background:none;border:0;color:white;font-size:25px}
#msg{font-size:12px;color:var(--gold);margin-top:12px}
footer{text-align:center;color:#8e7d9e;font-size:10px;margin-top:30px}
</style>
</head>
<body>
<div class="app">
<header>
 <div class="logo">3D <span>MARKET</span> ✦</div>
 <div class="wallet">💎 BALANS<br><b>0 so'm</b></div>
</header>

<section class="hero">
 <h1>PREMIUM <span>SMM</span><br>MARKET ✨</h1>
 <p>Ijtimoiy tarmoqlar uchun zamonaviy marketing xizmatlari bir joyda.</p>
 <button class="goldbtn" onclick="document.getElementById('services').scrollIntoView({behavior:'smooth'})">Xizmatlarni ko‘rish →</button>
</section>

<h2 class="title">📊 Bizning imkoniyatlar</h2>
<div class="stats">
 <div class="stat"><b>24/7</b><small>Online xizmat</small></div>
 <div class="stat"><b>3D</b><small>Premium dizayn</small></div>
 <div class="stat"><b>100%</b><small>Qulay interfeys</small></div>
</div>

<h2 class="title" id="services">✦ Xizmatlar katalogi</h2>
<input class="search" id="search" placeholder="🔎 Xizmat qidirish..." oninput="render()">
<div class="categories" style="margin:14px 0">
 <button class="cat active" data-cat="all">Barchasi</button>
 <button class="cat" data-cat="Instagram">📸 Instagram</button>
 <button class="cat" data-cat="Telegram">✈️ Telegram</button>
 <button class="cat" data-cat="TikTok">🎵 TikTok</button>
 <button class="cat" data-cat="YouTube">▶️ YouTube</button>
</div>
<div class="grid" id="grid"></div>

<h2 class="title">👑 3D MARKET afzalliklari</h2>
<div class="card">
 <p>💜 Premium interfeys</p>
 <p>✨ Qulay buyurtma jarayoni</p>
 <p>🛡️ Xavfsiz to‘lov integratsiyasi uchun tayyor tuzilma</p>
 <p>📱 Telegram Mini App bilan mos</p>
</div>
<footer>3D MARKET © 2026 • PREMIUM SMM PLATFORM</footer>
</div>

<div class="modal" id="modal">
 <div class="box">
  <button class="close" onclick="closeModal()">×</button>
  <h2 id="modalName">Buyurtma</h2>
  <p style="color:#c4b3d5;font-size:12px">Buyurtma ma'lumotlarini kiriting</p>
  <input id="link" placeholder="Profil yoki post havolasi">
  <input id="qty" type="number" min="1" placeholder="Miqdor">
  <button class="submit" onclick="sendOrder()">Buyurtma berish</button>
  <div id="msg"></div>
 </div>
</div>

<nav class="nav">
 <button onclick="window.scrollTo({top:0,behavior:'smooth'})"><span>🏠</span>Bosh sahifa</button>
 <button onclick="document.getElementById('services').scrollIntoView({behavior:'smooth'})"><span>🛍️</span>Xizmatlar</button>
 <button onclick="alert('Buyurtmalar tarixi backend ulangach ishlaydi.')"><span>📦</span>Buyurtmalar</button>
 <button onclick="alert('Profil va balans backend ulangach ishlaydi.')"><span>👤</span>Profil</button>
</nav>

<script>
const tg=window.Telegram?.WebApp;
if(tg){tg.ready();tg.expand();}

const data=[
 {cat:"Instagram",icon:"📸",name:"Instagram reklama",desc:"Instagram kontentini targ‘ib qilish",price:"Narx kelishiladi"},
 {cat:"Instagram",icon:"❤️",name:"Post targ‘iboti",desc:"Post va kontent marketingi",price:"Narx kelishiladi"},
 {cat:"Telegram",icon:"✈️",name:"Telegram reklama",desc:"Kanal va guruh reklamalari",price:"Narx kelishiladi"},
 {cat:"Telegram",icon:"📢",name:"Kanal rivojlantirish",desc:"Kanal auditoriyasini rivojlantirish",price:"Narx kelishiladi"},
 {cat:"TikTok",icon:"🎵",name:"TikTok reklama",desc:"Video kontent targ‘iboti",price:"Narx kelishiladi"},
 {cat:"TikTok",icon:"🎬",name:"Video marketing",desc:"TikTok marketing xizmati",price:"Narx kelishiladi"},
 {cat:"YouTube",icon:"▶️",name:"YouTube reklama",desc:"Video targ‘iboti",price:"Narx kelishiladi"},
 {cat:"YouTube",icon:"🌟",name:"Kanal marketingi",desc:"YouTube kanalini rivojlantirish",price:"Narx kelishiladi"}
];
let category="all",selected=null;

function render(){
 const q=document.getElementById("search").value.toLowerCase();
 const grid=document.getElementById("grid");
 grid.innerHTML="";
 const filtered=data.filter(x=>(category==="all"||x.cat===category)&&(x.name+" "+x.desc).toLowerCase().includes(q));
 filtered.forEach(x=>{
  const card=document.createElement("div");
  card.className="card";
  card.innerHTML=`<div class="picture">${x.icon}</div><h3>${x.name}</h3><p>${x.desc}</p><div class="price">${x.price}</div><button>Tanlash →</button>`;
  card.querySelector("button").onclick=()=>openOrder(x);
  grid.appendChild(card);
 });
 if(!filtered.length)grid.innerHTML="<p>Xizmat topilmadi.</p>";
}
document.querySelectorAll(".cat").forEach(btn=>{
 btn.onclick=()=>{
  document.querySelectorAll(".cat").forEach(x=>x.classList.remove("active"));
  btn.classList.add("active");
  category=btn.dataset.cat;render();
 };
});
function openOrder(x){
 selected=x;
 document.getElementById("modalName").textContent=x.name;
 document.getElementById("modal").style.display="flex";
 document.getElementById("msg").textContent="";
}
function closeModal(){document.getElementById("modal").style.display="none";}
function sendOrder(){
 const link=document.getElementById("link").value.trim();
 const qty=Number(document.getElementById("qty").value);
 if(!link||!Number.isInteger(qty)||qty<1){
  document.getElementById("msg").textContent="Havola va to‘g‘ri miqdorni kiriting.";
  return;
 }
 document.getElementById("msg").textContent="Demo versiya: buyurtma serverga yuborilmagan. Backend ulanishi kerak.";
}
render();
</script>
</body>
</html>
