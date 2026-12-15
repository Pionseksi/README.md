# README.md
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Spin Nama - Roda Keberuntungan</title>
<style>
  *{box-sizing:border-box;font-family:'Segoe UI',sans-serif}
  body{margin:0;min-height:100vh;background:linear-gradient(135deg,#6a11cb,#2575fc);display:flex;justify-content:center;padding:20px;color:#333}
  .container{background:#fff;width:100%;max-width:900px;border-radius:20px;padding:25px;box-shadow:0 20px 40px rgba(0,0,0,.25)}
  h1{text-align:center;margin:0 0 5px;color:#6a11cb}
  p.subtitle{text-align:center;color:#777;margin:0 0 20px}
  .main{display:flex;gap:25px;flex-wrap:wrap;justify-content:center}
  .wheel-wrap{position:relative;width:360px;height:360px;flex-shrink:0}
  canvas{width:100%;height:100%;border-radius:50%;box-shadow:0 0 0 8px #fff,0 0 0 12px #6a11cb,0 10px 30px rgba(0,0,0,.3);transition:transform 5s cubic-bezier(.15,.9,.25,1)}
  .pointer{position:absolute;top:-8px;left:50%;transform:translateX(-50%);width:0;height:0;border-left:18px solid transparent;border-right:18px solid transparent;border-top:35px solid #ff4757;z-index:10;filter:drop-shadow(0 3px 3px rgba(0,0,0,.3))}
  .center-btn{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:90px;height:90px;border-radius:50%;background:#fff;border:5px solid #6a11cb;color:#6a11cb;font-weight:900;font-size:18px;cursor:pointer;z-index:10;box-shadow:0 5px 15px rgba(0,0,0,.3)}
  .center-btn:disabled{opacity:.6;cursor:not-allowed}
  .panel{flex:1;min-width:280px}
  .input-row{display:flex;gap:8px}
  input{flex:1;padding:12px;border:2px solid #ddd;border-radius:10px;font-size:15px;outline:none}
  input:focus{border-color:#6a11cb}
  button.add{background:#6a11cb;color:#fff;border:none;padding:12px 18px;border-radius:10px;font-weight:700;cursor:pointer}
  .list{margin-top:15px;max-height:220px;overflow-y:auto;display:flex;flex-wrap:wrap;gap:8px}
  .tag{background:#f1eaff;padding:7px 10px;border-radius:20px;display:flex;align-items:center;gap:8px;font-size:14px;font-weight:600}
  .tag button{border:none;background:#ff4757;color:#fff;width:20px;height:20px;border-radius:50%;cursor:pointer;line-height:1}
  .actions{display:flex;gap:10px;margin-top:15px}
  .actions button{flex:1;padding:11px;border:none;border-radius:10px;font-weight:700;cursor:pointer}
  .btn-clear{background:#ffe6e6;color:#e84118}
  .btn-sample{background:#e6f7ff;color:#2575fc}
  #result{text-align:center;margin-top:20px;padding:18px;border-radius:15px;background:#fff3cd;display:none}
  #result h2{margin:0;color:#e84118;font-size:28px}
  #result p{margin:5px 0 0}
  @media(max-width:600px){.wheel-wrap{width:300px;height:300px}}
</style>
</head>
<body>
<div class="container">
  <h1>🎡 SPIN NAMA</h1>
  <p class="subtitle">Masukkan nama, putar rodanya, lihat siapa yang menang!</p>

  <div class="main">
    <div class="wheel-wrap">
      <div class="pointer"></div>
      <canvas id="wheel" width="360" height="360"></canvas>
      <button class="center-btn" id="spinBtn" onclick="spin()">SPIN!</button>
    </div>

    <div class="panel">
      <div class="input-row">
        <input id="nameInput" placeholder="Tulis nama... lalu Enter" onkeydown="if(event.key==='Enter') addName()">
        <button class="add" onclick="addName()">+ Tambah</button>
      </div>
      <div class="list" id="nameList"></div>
      <div class="actions">
        <button class="btn-sample" onclick="loadSample()">Contoh Nama</button>
        <button class="btn-clear" onclick="clearAll()">Hapus Semua</button>
      </div>
      <p style="font-size:13px;color:#888;margin-top:12px">Tips: Minimal 2 nama untuk bisa spin. Nama yang menang bisa dihapus otomatis kalau kamu mau.</p>
      <label style="font-size:14px;display:flex;gap:8px;align-items:center;margin-top:5px">
        <input type="checkbox" id="removeWinner" checked style="flex:none;width:18px"> Hapus pemenang setelah spin
      </label>
    </div>
  </div>

  <div id="result">
    <p>🎉 SELAMAT KEPADA 🎉</p>
    <h2 id="winnerName"></h2>
    <p id="winnerText"></p>
  </div>
</div>

<script>
let names = ["Andi","Budi","Citra","Dewi","Eka","Fajar"];
let rotation = 0;
let spinning = false;
const colors = ["#FF6B6B","#FFA502","#2ED573","#1E90FF","#ECCC68","#FF6B81","#7ED6DF","#A55EEA","#26DE81","#FD79A8","#F19066","#778BEB"];
const canvas = document.getElementById('wheel');
const ctx = canvas.getContext('2d');

function drawWheel(){
  const total = names.length;
  ctx.clearRect(0,0,360,360);
  if(total===0){
    ctx.fillStyle="#eee"; ctx.beginPath(); ctx.arc(180,180,180,0,Math.PI*2); ctx.fill();
    ctx.fillStyle="#999"; ctx.font="bold 18px Segoe UI"; ctx.textAlign="center";
    ctx.fillText("Tambah Nama Dulu",180,185); return;
  }
  const angle = (Math.PI*2)/total;
  for(let i=0;i<total;i++){
    const start = i*angle;
    ctx.beginPath(); ctx.moveTo(180,180);
    ctx.arc(180,180,180,start,start+angle); ctx.closePath();
    ctx.fillStyle = colors[i % colors.length]; ctx.fill();
    ctx.strokeStyle="#fff"; ctx.lineWidth=2; ctx.stroke();
    ctx.save(); ctx.translate(180,180); ctx.rotate(start+angle/2);
    ctx.textAlign="right"; ctx.fillStyle="#fff";
    ctx.font="bold 16px Segoe UI";
    ctx.fillText(names[i].slice(0,14), 165, 6);
    ctx.restore();
  }
}

function renderList(){
  const list = document.getElementById('nameList');
  list.innerHTML = names.map((n,i)=>`<div class="tag">${n} <button onclick="removeName(${i})">×</button></div>`).join('');
  drawWheel();
}

function addName(){
  const inp = document.getElementById('nameInput');
  const val = inp.value.trim();
  if(!val) return;
  val.split(',').forEach(v=>{
    const name = v.trim();
    if(name) names.push(name);
  });
  inp.value=""; inp.focus(); renderList();
}
function removeName(i){ names.splice(i,1); renderList(); }
function clearAll(){ names=[]; renderList(); document.getElementById('result').style.display='none'; }
function loadSample(){ names=["Andi","Budi","Citra","Dewi","Eka","Fajar","Gita","Hadi"]; renderList(); }

function spin(){
  if(spinning) return;
  if(names.length < 2){ alert("Minimal 2 nama dulu ya!"); return; }
  spinning = true;
  document.getElementById('spinBtn').disabled = true;
  document.getElementById('result').style.display='none';

  const winnerIndex = Math.floor(Math.random()*names.length);
  const segment = 360 / names.length;

  // === PERBAIKAN UTAMA DI SINI ===
  // Pointer ada di ATAS = 270 derajat, bukan 0/360 derajat.
  // Tengah segmen pemenang (sebelum diputar):
  // center = winnerIndex * segment + segment / 2
  // Setelah diputar sebesar R, posisi tengah = center + R
  // Kita mau center + R = 270 (mod 360)
  // Jadi R_target = 270 - center

  // Jitter acak supaya tidak selalu pas di tengah segmen,
  // tapi tetap aman di dalam segmen pemenang (+/- 30% dari segmen)
  const jitter = (Math.random() - 0.5) * segment * 0.6;
  const center = winnerIndex * segment + segment / 2 + jitter;
  const targetMod = (270 - center + 360 * 10) % 360;

  const currentMod = ((rotation % 360) + 360) % 360;
  const extraSpins = 360 * 6; // 6 putaran penuh
  const toRotate = extraSpins + (targetMod - currentMod + 360) % 360;
  rotation += toRotate;

  canvas.style.transform = `rotate(${rotation}deg)`;

  setTimeout(()=>{
    const winner = names[winnerIndex];
    document.getElementById('winnerName').textContent = winner;
    document.getElementById('winnerText').textContent = `Kamu terpilih dari ${names.length} nama!`;
    document.getElementById('result').style.display='block';
    spinning = false;
    document.getElementById('spinBtn').disabled = false;
    for(let i=0;i<80;i++){ createConfetti(); }
    if(document.getElementById('removeWinner').checked){
      setTimeout(()=>{ names.splice(winnerIndex,1); renderList(); }, 1200);
    }
  }, 5100);
}

function createConfetti(){
  const c = document.createElement('div');
  c.style.position='fixed'; c.style.top='-10px';
  c.style.left = Math.random()*100+'vw';
  c.style.width='10px'; c.style.height='10px';
  c.style.background = colors[Math.floor(Math.random()*colors.length)];
  c.style.zIndex='999'; c.style.borderRadius='50%';
  c.style.transition='all 2s ease-in';
  document.body.appendChild(c);
  setTimeout(()=>{ c.style.top='100vh'; c.style.transform=`rotate(${Math.random()*720}deg)`; },10);
  setTimeout(()=>c.remove(),2100);
}

renderList();
</script>
</body>
</html>
