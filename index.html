<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>JOY 4 EVER – Luxury Anime Store</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap');
body, html{margin:0;padding:0;overflow-x:hidden;font-family:'Montserrat',sans-serif;background:linear-gradient(180deg,#020617,#013220);color:#fff;}

/* Header */
header{position:fixed;top:0;left:0;width:100%;background:rgba(0,0,0,0.95);padding:10px 20px;z-index:1000;display:flex;flex-direction:column;gap:10px;border-bottom: 2px solid #0f0;}
.header-top{display:flex;justify-content:space-between;align-items:center;}
header h1{margin:0;font-size:24px;color: #0f0; text-shadow: 0 0 10px #0f0;}
#adminBox{display: flex; gap: 8px;}
#adminBox input{padding:8px;border:1px solid #0f0;background:rgba(0,0,0,0.5);color:#fff; border-radius: 4px;}
#adminBox button{padding:8px 15px;border:none;background:#0f0;color:#000;cursor:pointer;font-weight: bold; border-radius: 4px;}

/* Data Box */
#dataBox { display: none; position: fixed; top: 130px; right: 30px; width: 400px; max-height: 500px; background: #000; border: 2px solid #0f0; border-radius: 15px; padding: 20px; overflow-y: auto; z-index: 2000; box-shadow: 0 0 30px rgba(0,255,0,0.2); }
.order-item { border-bottom: 1px solid #222; padding: 10px 0; font-size: 13px; color: #ccc; }
.order-item b { color: #0f0; }

/* Social Edit Panel */
#socialEditInputs { display: none; flex-wrap: wrap; gap: 15px; justify-content: center; padding: 10px; }
.input-group { display: flex; flex-direction: column; }
.input-group label { font-size: 10px; color: #0f0; font-weight: bold; margin-bottom: 3px; }
.input-group input { padding: 6px; border: 1px solid #0f0; background: #000; color: #fff; border-radius: 4px; width: 140px; }

/* Sidebar Social */
#contactPanel { position: fixed; top: 250px; left: 20px; display: flex; flex-direction: column; gap: 20px; z-index: 2000; }
#contactPanel a { 
    width: 50px; height: 50px; background: #000; color: #0f0; 
    display: flex; justify-content: center; align-items: center; 
    border-radius: 50%; text-decoration: none; font-size: 22px; 
    border: 1px solid #0f0; transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
#contactPanel a:hover { transform: scale(1.2) translateX(8px); background: #0f0; color: #000; box-shadow: 0 0 25px 8px rgba(0, 255, 0, 0.4); }

/* Main Section */
main{padding-top:200px;max-width:1600px;margin:auto; padding-bottom: 100px;}
.section{margin-bottom:80px;padding:30px; position:relative;}
.section h2{font-size:30px; color:#0f0; margin-bottom:20px; outline: none; text-transform: uppercase;}

/* Gallery & Cards with Outside Glow */
.gallery-container { position: relative; display: flex; align-items: center; }
.gallery { display: flex; gap: 50px; overflow-x: auto; padding: 60px 40px; scroll-behavior: smooth; scrollbar-width: none; scroll-snap-type: x mandatory; }
.gallery::-webkit-scrollbar { display: none; }

.card { flex: 0 0 420px; scroll-snap-align: center; background: transparent; text-align: center; position: relative; transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); }
.card img { width: 100%; height: 580px; object-fit: cover; border-radius: 15px; border: 1px solid rgba(0, 255, 0, 0.1); transition: all 0.4s ease; }

.card:hover { transform: scale(1.05) translateY(-10px); }
.card:hover img { box-shadow: 0 0 45px 15px rgba(0, 255, 0, 0.35); border-color: #0f0; }

.card.selected img { box-shadow: 0 0 55px 20px rgba(0, 255, 0, 0.5); border: 2px solid #0f0; filter: brightness(0.6); }

.select-overlay { position: absolute; top: 25px; right: 25px; background: #0f0; color: #000; width: 45px; height: 45px; border-radius: 50%; display: none; justify-content: center; align-items: center; font-size: 22px; z-index: 10; }
.card.selected .select-overlay { display: flex; }

.img-desc { margin-top: 20px; color: #ccc; font-size: 15px; outline: none; }
.price { color: #0f0; font-weight: bold; margin-top: 5px; font-size: 18px; }

/* Controls */
.arrow { position: absolute; width: 60px; height: 60px; background: #0f0; color: #000; display: flex; justify-content: center; align-items: center; border-radius: 50%; cursor: pointer; z-index: 10; border: none; font-size: 26px; box-shadow: 0 0 15px #0f0; }
.arrow.left { left: -30px; } .arrow.right { right: -30px; }

#orderModal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.95); z-index: 3000; justify-content: center; align-items: center; }
.modal-content { background: #013220; padding: 40px; border: 2px solid #0f0; border-radius: 25px; width: 400px; text-align: center; }
.modal-content input { width: 90%; padding: 14px; margin: 10px 0; border: 1px solid #0f0; background: #000; color: #fff; border-radius: 8px; }

.btn-group { margin-top: 30px; display: flex; gap: 15px; }
.btn-pro { padding: 14px 28px; border: none; border-radius: 10px; font-weight: bold; cursor: pointer; transition: 0.3s; }
.btn-select { background: #111; color: #0f0; border: 1px solid #0f0; }
.btn-order { background: #0f0; color: #000; display: none; box-shadow: 0 0 10px #0f0; }

canvas#stars{position:fixed;top:0;left:0;width:100%;height:100%;z-index:-1;}
</style>
</head>
<body>

<canvas id="stars"></canvas>

<header>
  <div class="header-top">
    <h1>JOY 4 EVER</h1>
    <div id="adminBox">
      <input type="password" id="adminPass" placeholder="Pass">
      <button onclick="login()">LOGIN</button>
      <button id="logoutBtn" style="display:none" onclick="logout()">LOGOUT</button>
      <button id="dataBtn" style="display:none" onclick="toggleData()">DATA</button>
      <button id="saveBtn" style="display:none" onclick="saveAll()">SAVE ALL</button>
    </div>
  </div>
  <div id="socialEditInputs">
    <div class="input-group"><label>WhatsApp</label><input type="text" id="wsLink"></div>
    <div class="input-group"><label>Instagram</label><input type="text" id="igLink"></div>
    <div class="input-group"><label>TikTok</label><input type="text" id="tkLink"></div>
    <div class="input-group"><label>YouTube</label><input type="text" id="ytLink"></div>
    <div class="input-group"><label>Email</label><input type="text" id="emLink"></div>
  </div>
</header>

<div id="contactPanel">
  <a href="#" id="link_ws" target="_blank"><i class="fab fa-whatsapp"></i></a>
  <a href="#" id="link_ig" target="_blank"><i class="fab fa-instagram"></i></a>
  <a href="#" id="link_tk" target="_blank"><i class="fab fa-tiktok"></i></a>
  <a href="#" id="link_yt" target="_blank"><i class="fab fa-youtube"></i></a>
  <a href="#" id="link_em" target="_blank"><i class="fas fa-envelope"></i></a>
</div>

<div id="dataBox">
  <h2 style="color:#0f0; margin:0 0 15px 0; font-size:18px;">History</h2>
  <div id="orderList"></div>
  <button onclick="toggleData()" style="margin-top:15px; width:100%; background:#f00; color:#fff; border:none; padding:8px; cursor:pointer; border-radius:5px;">CLOSE</button>
</div>

<main id="content"></main>

<div id="orderModal">
  <div class="modal-content">
    <h2 style="color:#0f0;">Complete Order</h2>
    <input type="text" id="userName" placeholder="Full Name">
    <input type="text" id="userPhone" placeholder="WhatsApp Number">
    <button class="btn-pro" style="background:#0f0; color:#000; width:100%;" onclick="sendOrder()">SEND ORDER</button>
    <button onclick="closeModal()" style="background:none; border:none; color:#ccc; margin-top:15px; cursor:pointer;">Cancel</button>
  </div>
</div>

<script>
const PASSWORD = "youssef4sells";
let admin = localStorage.getItem("adminLogged") === "true";
let rows = JSON.parse(localStorage.getItem("siteRows")) || [
 {code:"A01",title:"PREMIUM ANIME",price:"50 DH"},
 {code:"M02",title:"MANGA SPECIAL",price:"40 DH"}
];
let savedImages = JSON.parse(localStorage.getItem("savedImages")) || {};
let imageDescs = JSON.parse(localStorage.getItem("imageDescs")) || {};
let socialLinks = JSON.parse(localStorage.getItem("socialLinks")) || { ws: "#", ig: "#", tk: "#", yt: "#", em: "#" };
let reservations = JSON.parse(localStorage.getItem("reservations")) || [];

function render(){
  let html = "";
  rows.forEach((r, i) => {
    html += `
    <div class="section" data-selection-active="false" id="sec-${i}">
      <h2 contenteditable="${admin}" class="editable-title">${r.title}</h2>
      <div class="gallery-container">
        <button class="arrow left" onclick="scrollGal(${i}, -1)">&#10094;</button>
        <div class="gallery" id="gal-${i}">
          ${Array.from({length:8}).map((_, j) => {
            const id = `img-${i}-${j}`;
            const src = savedImages[id] || "https://via.placeholder.com/400x580";
            const desc = imageDescs[id] || "Description...";
            return `
            <div class="card" onclick="toggleCardSelection(this)">
              <div class="select-overlay"><i class="fas fa-check"></i></div>
              <img src="${src}" id="${id}">
              <div class="img-desc" contenteditable="${admin}" id="desc-${id}">${desc}</div>
              <div class="price" contenteditable="${admin}">${r.price}</div>
              <div class="admin-file-input" style="display:${admin?'block':'none'}; margin-top:10px;">
                 <input type="file" onchange="processImage(this, '${id}')">
              </div>
            </div>`;
          }).join("")}
        </div>
        <button class="arrow right" onclick="scrollGal(${i}, 1)">&#10095;</button>
      </div>
      <div class="btn-group">
        <button class="btn-pro btn-select" onclick="activateSelection(${i}, this)">Select Items</button>
        <button class="btn-pro btn-order" id="order-btn-${i}" onclick="openOrderModal(${i})">Confirm Order</button>
      </div>
    </div>`;
  });
  document.getElementById("content").innerHTML = html;
  updateAdminUI();
}

function scrollGal(idx, dir) { document.getElementById(`gal-${idx}`).scrollBy({ left: dir * 470, behavior: 'smooth' }); }
function toggleCardSelection(card) { if (card.closest('.section').dataset.selectionActive === "true") card.classList.toggle('selected'); }
function activateSelection(idx, btn) {
    const sec = document.getElementById(`sec-${idx}`);
    const isActive = sec.dataset.selectionActive === "true";
    sec.dataset.selectionActive = isActive ? "false" : "true";
    sec.querySelector('.btn-order').style.display = isActive ? 'none' : 'inline-block';
    btn.innerText = isActive ? "Select Items" : "Mode: ON";
}
function openOrderModal(idx) {
    if(document.querySelectorAll(`#sec-${idx} .card.selected`).length === 0) return alert("Select at least one!");
    document.getElementById('orderModal').style.display = 'flex';
    currentOrderSection = idx;
}
function sendOrder() {
    const n = document.getElementById('userName').value, p = document.getElementById('userPhone').value;
    if(!n || !p) return alert("Fill Name and Phone!");
    reservations.push({ date: new Date().toLocaleString(), name: n, phone: p, cat: rows[currentOrderSection].title, count: document.querySelectorAll('.card.selected').length });
    localStorage.setItem("reservations", JSON.stringify(reservations));
    alert("Order Sent!");
    document.getElementById('orderModal').style.display = 'none';
    document.querySelectorAll('.card.selected').forEach(c => c.classList.remove('selected'));
    render();
}
function toggleData() {
    const box = document.getElementById('dataBox');
    box.style.display = box.style.display === 'block' ? 'none' : 'block';
    document.getElementById('orderList').innerHTML = reservations.map(res => `
        <div class="order-item"><b>${res.date}</b><br>${res.name} (${res.phone})<br>${res.count} items - ${res.cat}</div>
    `).reverse().join('');
}
function saveAll(){
  document.querySelectorAll('.section').forEach((sec, i) => {
    rows[i].title = sec.querySelector('.editable-title').innerText;
    rows[i].price = sec.querySelector('.price').innerText;
  });
  document.querySelectorAll('.img-desc').forEach(d => imageDescs[d.id.replace('desc-', '')] = d.innerText);
  socialLinks.ws = document.getElementById("wsLink").value;
  socialLinks.ig = document.getElementById("igLink").value;
  socialLinks.tk = document.getElementById("tkLink").value;
  socialLinks.yt = document.getElementById("ytLink").value;
  socialLinks.em = document.getElementById("emLink").value;
  localStorage.setItem("siteRows", JSON.stringify(rows));
  localStorage.setItem("imageDescs", JSON.stringify(imageDescs));
  localStorage.setItem("savedImages", JSON.stringify(savedImages));
  localStorage.setItem("socialLinks", JSON.stringify(socialLinks));
  alert("Saved Successfully!");
  render();
}
function processImage(input, id) {
  const file = input.files[0];
  if (file) {
    const reader = new FileReader();
    reader.onload = (e) => { document.getElementById(id).src = e.target.result; savedImages[id] = e.target.result; };
    reader.readAsDataURL(file);
  }
}
function login(){ if(document.getElementById("adminPass").value === PASSWORD){ admin = true; localStorage.setItem("adminLogged", "true"); render(); } }
function logout(){ admin = false; localStorage.setItem("adminLogged", "false"); render(); }
function closeModal() { document.getElementById('orderModal').style.display = 'none'; }

function updateAdminUI() {
  document.getElementById("logoutBtn").style.display = admin ? "inline-block" : "none";
  document.getElementById("saveBtn").style.display = admin ? "inline-block" : "none";
  document.getElementById("dataBtn").style.display = admin ? "inline-block" : "none";
  document.getElementById("socialEditInputs").style.display = admin ? "flex" : "none";
  document.getElementById("link_ws").href = socialLinks.ws;
  document.getElementById("link_ig").href = socialLinks.ig;
  document.getElementById("link_tk").href = socialLinks.tk;
  document.getElementById("link_yt").href = socialLinks.yt;
  document.getElementById("link_em").href = socialLinks.em;
}
render();
</script>
</body>
</html>
