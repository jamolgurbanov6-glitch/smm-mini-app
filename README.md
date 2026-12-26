
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#10091e">
<title>3D MARKET | Premium SMM</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
:root {
 --bg:#10091e;--panel:#211432;--gold:#f5cb70;
 --purple:#a66be7;--muted:#b9a9cc;
}
*{box-sizing:border-box}
body{
 margin:0;background:radial-gradient(ellipse at top,#42245b,#10091e 65%);
 color:white;font-family:Arial,sans-serif;
 padding:18px 15px 100px;
}
.app{max-width:520px;margin:auto}
header{display:flex;align-items:center;justify-content:space-between}
.logo{font-size:23px;font-weight:900}
.logo span{color:var(--gold)}
.balance{
 background:#302044;border:1px solid #8e693f;
 border-radius:13px;padding:10px;color:var(--gold);
 font-size:12px;
}
.hero{
 margin-top:25px;padding:25px 20px;border-radius:24px;
 background:linear-gradient(130deg,#8149b8,#321b4c 65%,#b18a42);
 box-shadow:0 12px 35px #0008;
}
.hero h1{font-size:29px;margin:0 0 10px}
.hero h1 span{color:#ffdc91}
.hero p{font-size:13px;line-height:1.6;color:#eee0ff}
.btn{
 border:0;border-radius:12px;padding:13px 17px;
 background:linear-gradient(110deg,#f9df9d,#c18c37);
 color:#24142e;font-weight:bold;cursor:pointer;
}
.section-title{font-size:19px;margin:26px 0 13px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.stat{
 background:#291b3b;border:1px solid #49345e;
 border-radius:14px;padding:13px 5px;text-align:center;
}
.stat b{display:block;color:var(--gold);font-size:18px}
.stat small{font-size:10px;color:#c7b8d7}
.search{
 width:100%;padding:15px;border-radius:13px;
 background:#211632;border:1px solid #57406d;
 color:white;outline:none;font-size:14px;
}
.categories{
 display:flex;gap:8px;overflow-x:auto;
 padding:13px 0;
}
.cat{
 white-space:nowrap;padding:11px 14px;
 background:#281b39;border:1px solid #513965;
 border-radius:12px;color:white;
}
.cat.active{
 background:linear-gradient(120deg,#8d4ce0,#bc8a40);
 border-color:var(--gold);
}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.card{
 background:linear-gradient(145deg,#302047,#191126);
 border:1px solid #59406b;border-radius:18px;
 padding:13px;min-width:0;
}
.picture{
 height:83px;border-radius:13px;
 display:flex;align-items:center;justify-content:center;
 font-size:40px;background:linear-gradient(135deg,#563179,#a06d42);
}
.card h3{font-size:14px;margin:12px 0 6px}
.card p{font-size:11px;color:var(--muted);line-height:1.5;min-height:32px}
.price{font-size:12px;color:var(--gold);font-weight:bold}
.card button{
 width:100%;margin-top:12px;padding:11px;
 border:0;border-radius:10px;
 background:linear-gradient(110deg,#a66be7,#d0a14e);
 color:#170d23;font-weight:bold;
}
.cart{
 background:#281a39;border:1px solid #70518a;
 border-radius:18px;padding:15px;
}
.cart-row{
 display:flex;justify-content:space-between;
 gap:10px;align-items:center;padding:10px 0;
 border-bottom:1px solid #49345e;font-size:12px;
}
.remove{background:none;border:0;color:#ff9d9d;font-size:17px}
.cart-total{display:flex;justify-content:space-between;padding-top:13px}
.modal{
 display:none;position:fixed;inset:0;background:#000c;
 z-index:10;align-items:center;justify-content:center;padding:15px;
}
.modal-box{
 background:#281a39;border:1px solid var(--gold);
 border-radius:20px;padding:20px;width:100%;max-width:400px;
 max-height:90vh;overflow:auto;
}
.modal-box input,.modal-box textarea{
 width:100%;padding:13px;margin:7px 0;
 border:1px solid #654b7c;background:#160e23;
 border-radius:10px;color:white;
}
.modal-box button{width:100%;margin-top:10px}
.close{float:right;background:none;border:0;color:white;font-size:25px}
#message{font-size:12px;color:var(--gold);line-height:1.5;white-space:pre-wrap}
.nav{
 position:fixed;bottom:0;left:0;right:0;
 background:#190f27f5;border-top:1px solid #604878;
 display:flex;justify-content:space-around;padding:12px 3px;
 z-index:5;
}
.nav button{background:none;border:0;color:#d3c4e2;font-size:10px}
.nav span{display:block;font-size:21px;margin-bottom:4px}
footer{text-align:center;color:#93819f;font-size:10px;margin-top:30px}
@media(max-width:350px){
 .grid{grid-template-columns:1fr}
 .hero h1{font-size:25px}
}
</style>
</head>
<body>
<div class="app">

<header>
 <div class="logo">3D <span>MARKET</span> ✦</div>
 <div class="balance">💎 PREMIUM<br><b>SMM MARKET</b></div>
</header>

<section class="hero">
 <h1>PREMIUM <span>SMM</span><br>MARKET ✨</h1>
 <p>Instagram, Telegram, TikTok va YouTube uchun
 professional marketing xizmatlari.</p>
 <button class="btn" onclick="goServices()">Xizmatlarni ko‘rish →</button>
</section>

<h2 class="section-title">📊 Platforma imkoniyatlari</h2>
<div class="stats">
 <div class="stat"><b>24/7</b><small>Buyurtma so‘rovi</small></div>
 <div class="stat"><b>4+</b><small>Xizmat kategoriyasi</small></div>
 <div class="stat"><b>3D</b><small>Premium dizayn</small></div>
</div>

<h2 class="section-title" id="services">✦ Xizmatlar katalogi</h2>
<input class="search" id="search" placeholder="🔎 Xizmat qidirish...">
<div class="categories" id="categories">
 <button class="cat active" data-cat="all">Barchasi</button>
 <button class="cat" data-cat="Instagram">📸 Instagram</button>
 <button class="cat" data-cat="Telegram">✈️ Telegram</button>
 <button class="cat" data-cat="TikTok">🎵 TikTok</button>
 <button class="cat" data-cat="YouTube">▶️ YouTube</button>
</div>
<div class="grid" id="grid"></div>

<h2 class="section-title" id="cart">🛒 Savatcham</h2>
<div class="cart">
 <div id="cartItems">Savatcha hozircha bo‘sh.</div>
 <div class="cart-total">
  <b>Tanlangan xizmatlar:</b><b id="cartCount">0</b>
 </div>
 <button class="btn" style="width:100%;margin-top:14px"
 onclick="checkout()">Buyurtmani rasmiylashtirish →</button>
</div>

<h2 class="section-title">👑 Nega 3D MARKET?</h2>
<div class="card">
 <p>💜 Premium interfeys</p>
 <p>✨ Qulay xizmatlar katalogi</p>
 <p>📱 Mobil telefonlarga mos</p>
 <p>🛡️ Buyurtma jarayonini keyinchalik serverga ulash mumkin</p>
</div>

<footer>3D MARKET © 2026 • PREMIUM SMM PLATFORM</footer>
</div>

<div class="modal" id="modal">
 <div class="modal-box">
  <button class="close" onclick="closeModal()">×</button>
  <h2>Buyurtma ma'lumotlari</h2>
  <p style="font-size:12px;color:#c4b3d5">
   Aloqa va buyurtma ma'lumotlarini kiriting.
  </p>
  <input id="customer" placeholder="Ismingiz">
  <input id="phone" type="tel" placeholder="Telefon raqamingiz">
  <textarea id="details" rows="3" placeholder="Qo‘shimcha ma'lumot"></textarea>
  <button class="btn" onclick="submitOrder()">So‘rovni tayyorlash</button>
  <div id="message"></div>
 </div>
</div>

<nav class="nav">
 <button onclick="window.scrollTo({top:0,behavior:'smooth'})"><span>🏠</span>Bosh sahifa</button>
 <button onclick="goServices()"><span>🛍️</span>Xizmatlar</button>
 <button onclick="document.getElementById('cart').scrollIntoView({behavior:'smooth'})"><span>🛒</span>Savatcha</button>
 <button onclick="checkout()"><span>👤</span>Buyurtma</button>
</nav>

<script>
const tg=window.Telegram?.WebApp;
if(tg){tg.ready();tg.expand();}

const services=[
 {id:1,cat:"Instagram",icon:"📸",name:"Instagram reklama",desc:"Reklama kampaniyasini rejalashtirish"},
 {id:2,cat:"Instagram",icon:"🎨",name:"Post dizayni",desc:"Professional ijtimoiy tarmoq dizayni"},
 {id:3,cat:"Instagram",icon:"📅",name:"Kontent reja",desc:"Oylik kontent strategiyasi"},
 {id:4,cat:"Telegram",icon:"✈️",name:"Telegram reklama",desc:"Kanal uchun reklama kampaniyasi"},
 {id:5,cat:"Telegram",icon:"📝",name:"Kanal dizayni",desc:"Kanal ko‘rinishi va post shablonlari"},
 {id:6,cat:"TikTok",icon:"🎵",name:"TikTok marketing",desc:"Video marketing strategiyasi"},
 {id:7,cat:"TikTok",icon:"🎬",name:"Video montaj",desc:"Qisqa video kontent tayyorlash"},
 {id:8,cat:"YouTube",icon:"▶️",name:"YouTube dizayn",desc:"Thumbnail va kanal grafikasi"},
 {id:9,cat:"YouTube",icon:"🌟",name:"YouTube strategiya",desc:"Kanal kontent rejalashtirish"}
];

let category="all";
let cart=[];

const grid=document.getElementById("grid");
const search=document.getElementById("search");

function render(){
 const q=search.value.toLowerCase();
 grid.replaceChildren();

 const filtered=services.filter(s=>
  (category==="all"||s.cat===category)&&
  (s.name+" "+s.desc).toLowerCase().includes(q)
 );

 filtered.forEach(s=>{
  const card=document.createElement("div");
  card.className="card";

  const picture=document.createElement("div");
  picture.className="picture";
  picture.textContent=s.icon;

  const name=document.createElement("h3");
  name.textContent=s.name;

  const desc=document.createElement("p");
  desc.textContent=s.desc;

  const price=document.createElement("div");
  price.className="price";
  price.textContent="Narx kelishiladi";

  const btn=document.createElement("button");
  btn.textContent=cart.some(x=>x.id===s.id)?"✓ Tanlangan":"Savatchaga qo‘shish";
  btn.onclick=()=>addToCart(s);

  card.append(picture,name,desc,price,btn);
  grid.appendChild(card);
 });

 if(!filtered.length){
  grid.textContent="Xizmat topilmadi.";
 }
}

function addToCart(s){
 if(!cart.some(x=>x.id===s.id)){
  cart.push(s);
 }
 render();
 renderCart();
}

function removeItem(id){
 cart=cart.filter(x=>x.id!==id);
 render();
 renderCart();
}

function renderCart(){
 const area=document.getElementById("cartItems");
 area.replaceChildren();

 document.getElementById("cartCount").textContent=cart.length;

 if(!cart.length){
  area.textContent="Savatcha hozircha bo‘sh.";
  return;
 }

 cart.forEach(s=>{
  const row=document.createElement("div");
  row.className="cart-row";

  const label=document.createElement("span");
  label.textContent=s.icon+" "+s.name;

  const remove=document.createElement("button");
  remove.className="remove";
  remove.textContent="×";
  remove.onclick=()=>removeItem(s.id);

  row.append(label,remove);
  area.appendChild(row);
 });
}

function goServices(){
 document.getElementById("services").scrollIntoView({behavior:"smooth"});
}

function checkout(){
 if(!cart.length){
  alert("Avval savatchaga xizmat qo‘shing.");
  return;
 }
 document.getElementById("modal").style.display="flex";
 document.getElementById("message").textContent="";
}

function closeModal(){
 document.getElementById("modal").style.display="none";
}

function submitOrder(){
 const name=document.getElementById("customer").value.trim();
 const phone=document.getElementById("phone").value.trim();
 const details=document.getElementById("details").value.trim();

 if(!name||!phone){
  document.getElementById("message").textContent=
   "Ism va telefon raqamingizni kiriting.";
  return;
 }

 const order={
  name,phone,details,
  services:cart.map(s=>s.name),
  date:new Date().toISOString()
 };

 const orderText=
  "3D MARKET BUYURTMA SO‘ROVI\n"+
  "Ism: "+name+"\n"+
  "Telefon: "+phone+"\n"+
  "Xizmatlar: "+order.services.join(", ")+
  "\nIzoh: "+details;

 try{
  const old=JSON.parse(localStorage.getItem("3dmarket_drafts")||"[]");
  old.push(order);
  localStorage.setItem("3dmarket_drafts",JSON.stringify(old));
 }catch(e){}

 if(tg&&tg.initData){
  tg.sendData(JSON.stringify(order));
  document.getElementById("message").textContent=
   "So‘rov Telegram ilovasiga yuborildi. Bot serveri uni qabul qilishi kerak.";
 }else{
  document.getElementById("message").textContent=
   "Demo so‘rov tayyorlandi. Hozircha serverga yuborilmadi.\n\n"+
   orderText;
 }

}

search.addEventListener("input",render);

document.querySelectorAll(".cat").forEach(btn=>{
 btn.addEventListener("click",()=>{
  document.querySelectorAll(".cat").forEach(x=>x.classList.remove("active"));
  btn.classList.add("active");
  category=btn.dataset.cat;
  render();
 });
});

render();
renderCart();
</script>
</body>
</html>
