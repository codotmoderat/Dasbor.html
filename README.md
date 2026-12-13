<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CODOTS V3 - ASTRA 6.3</title>
<style>
  *{box-sizing:border-box}
  body{background:#020617;color:#e0f2fe;font-family:sans-serif;margin:0;padding:10px}
  .top{text-align:center;border:1px solid #00aaff;border-radius:15px;padding:12px;background:linear-gradient(180deg,#0a1a2f,#020617);box-shadow:0 0 20px #00aaff55}
  .top h1{margin:0;color:#00e5ff;font-size:26px;letter-spacing:2px;text-shadow:0 0 10px #00e5ff}
  .top p{margin:5px 0 0;color:#7dd3fc;font-size:11px}
  .live{display:flex;justify-content:space-between;margin:10px 0;font-size:11px;font-weight:bold}
  .live span{background:#082f49;padding:6px 10px;border-radius:20px;border:1px solid #00aaff}
  .live b{color:#00ff88}
  .grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px}
  .card{background:#0b1220;border:1px solid #1e3a5f;border-radius:15px;padding:12px}
  .card h3{margin:0 0 6px;font-size:13px;color:#38bdf8}
  .card b{font-size:22px;color:white}
  .card small{color:#94a3b8}
  .big{grid-column:span 3;text-align:center;position:relative;overflow:hidden}
  .core{width:130px;height:130px;border-radius:50%;margin:10px auto;border:3px solid #00e5ff;box-shadow:0 0 30px #00e5ff, inset 0 0 20px #00e5ff;display:flex;align-items:center;justify-content:center;font-size:32px;animation:putar 4s linear infinite}
  @keyframes putar{0%{transform:rotate(0)}100%{transform:rotate(360deg)}}
  .bar{height:10px;background:#1e293b;border-radius:10px;margin:6px 0;overflow:hidden}
  .bar i{display:block;height:100%;background:linear-gradient(90deg,#00e5ff,#00ff88)}
  .menu{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-top:10px}
  .btn{background:#0f172a;border:1px solid #334155;border-radius:15px;padding:13px 5px;text-align:center;cursor:pointer}
  .btn:active{border-color:#00e5ff;background:#082f49}
  .btn span{font-size:22px;display:block}
  .btn b{font-size:11px}
  .panel{display:none;background:#0b1220;border:1px solid #38bdf8;border-radius:15px;padding:12px;margin-top:12px}
  input{width:100%;padding:10px;border-radius:10px;border:none;margin:5px 0;background:#1e293b;color:white}
  button{background:#00e5ff;border:none;padding:10px 12px;border-radius:10px;margin:3px;font-weight:bold}
  button.green{background:#00ff88} button.blue{background:#00aaff;color:white} button.red{background:#ff4444;color:white}
  pre{background:black;padding:10px;border-radius:10px;white-space:pre-wrap;font-size:12px;max-height:250px;overflow:auto;color:#a5f3fc}
  .hasil{background:#111827;padding:10px;border-radius:10px;margin:6px 0}
  .hasil b{color:#00ff88} .hasil a{color:#4da3ff;word-break:break-all;font-size:12px}
  canvas{width:100%;height:80px;background:#020617;border-radius:10px}
</style>
</head>
<body>

<div class="top">
  <h1>✦ ASTRA 6.3 ✦</h1>
  <p>CODOTS V3 • BUILD SIMULATOR • ONLINE</p>
</div>

<div class="live">
  <span>🔴 LIVE • <b id="jam">00:00:00</b></span>
  <span>BUILD SIMULATOR</span>
  <span>⚡ <b id="stat-sc">0</b> SC</span>
</div>

<div class="grid">
  <div class="card"><h3>PROSESOR</h3><b id="cpu">42%</b><br><small>ASTRA CORE</small><div class="bar"><i id="bar-cpu" style="width:42%"></i></div></div>
  <div class="card"><h3>MEMORI</h3><b id="mem">68%</b><br><small>RAM 6.3 TB</small><div class="bar"><i id="bar-mem" style="width:68%"></i></div></div>
  <div class="card"><h3>JARINGAN</h3><b id="net">128 Mb/s</b><br><small>STABIL</small><div class="bar"><i style="width:85%"></i></div></div>

  <div class="card big">
    <h3>⚡ ASTRA CORE - AKTIF</h3>
    <div class="core">◉</div>
    <p style="font-size:12px;color:#7dd3fc">SISTEM CODOTS SEDANG BERJALAN<br>Status: <b style="color:#00ff88">OPTIMAL</b> • Kunjungan ke-<b id="kunj">1</b></p>
    <canvas id="grafik"></canvas>
    <button class="green" onclick="buka('filesc')">📂 BUKA FILE SC</button>
    <button class="blue" onclick="buka('chat')">💬 CHAT</button>
  </div>

  <div class="card"><h3>CHAT</h3><b id="stat-chat">0</b><br><small>PESAN TERSIMPAN</small></div>
  <div class="card"><h3>CATATAN</h3><b id="stat-cat">0</b><br><small>FILE TERSIMPAN</small></div>
  <div class="card"><h3>USER</h3><b id="nama-user">GUEST</b><br><small>CODOTS © 2026</small></div>
</div>

<div class="menu">
  <div class="btn" onclick="buka('home')"><span>🏠</span><b>1 HOME</b></div>
  <div class="btn" onclick="buka('filesc')"><span>📂</span><b>2 FILE SC</b></div>
  <div class="btn" onclick="buka('download')"><span>⬇️</span><b>3 DOWNLOAD</b></div>
  <div class="btn" onclick="buka('galeri')"><span>🖼️</span><b>4 GALERI</b></div>
  <div class="btn" onclick="buka('game')"><span>🎮</span><b>5 GAME</b></div>
  <div class="btn" onclick="buka('chat')"><span>💬</span><b>6 CHAT</b></div>
  <div class="btn" onclick="buka('setting')"><span>⚙️</span><b>7 SETTING</b></div>
  <div class="btn" onclick="buka('profil')"><span>👤</span><b>8 PROFIL</b></div>
  <div class="btn" onclick="buka('kamera')"><span>📷</span><b>9 KAMERA</b></div>
  <div class="btn" onclick="buka('catatan')"><span>📝</span><b>10 CATATAN</b></div>
  <div class="btn" onclick="buka('kalender')"><span>📅</span><b>11 KALENDER</b></div>
  <div class="btn" onclick="buka('browser')"><span>🌐</span><b>12 BROWSER</b></div>
</div>

<div class="panel" id="panel-home">
  <h3>🏠 HOME - ASTRA 6.3</h3>
  <p>Ini CODOTS V3 lu, tampilannya udah kayak di Reels Altair AI tadi. Semua menu di bawah udah jalan.</p>
  <button onclick="buka('filesc')">📂 Ke FILE SC</button>
</div>

<div class="panel" id="panel-filesc">
  <h3>📂 FILE SC - Cari SC Otomatis</h3>
  <p>Pengganti HERMES. Ketik kata, cari di GitHub.</p>
  <input id="in-cari" placeholder="Ketik: bot, game, kumo, ai...">
  <button onclick="cariGithub()">🔍 CARI DI GITHUB</button>
  <button class="blue" onclick="lihatSC()">📂 Lihat SC Tersimpan</button>
  <div id="out-cari"></div>
  <pre id="out-sc-filesc">Belum ada SC.</pre>
</div>

<div class="panel" id="panel-download">
  <h3>⬇️ DOWNLOAD</h3>
  <input id="in-url" placeholder="Tempel link raw GitHub...">
  <button onclick="ambilSC()">⬇️ AMBIL & SIMPAN</button>
  <pre id="out-download">Belum ada.</pre>
</div>

<div class="panel" id="panel-galeri">
  <h3>🖼️ GALERI</h3><div id="out-galeri"></div><button onclick="tambahGaleri()">+ Tambah Galeri</button>
</div>

<div class="panel" id="panel-game">
  <h3>🎮 GAME - TEBAK ANGKA</h3>
  <input id="in-game" type="number" placeholder="Tebak 1-10...">
  <button onclick="mainGame()">🎲 TEBAK</button><pre id="out-game">Belum main.</pre>
</div>

<div class="panel" id="panel-chat">
  <h3>💬 CHAT</h3><div id="list-chat"></div><input id="in-chat" placeholder="Ketik..."><button onclick="kirimChat()">Kirim</button><button class="blue" onclick="lihatChat()">Lihat Semua</button>
</div>

<div class="panel" id="panel-setting">
  <h3>⚙️ SETTING</h3><button onclick="gantiTema()">🌙 Ganti Tema</button><button class="red" onclick="resetSemua()">🗑️ Hapus Semua Data</button>
</div>

<div class="panel" id="panel-profil">
  <h3>👤 PROFIL</h3><input id="in-nama" placeholder="Nama lu..."><button onclick="simpanProfil()">Simpan Profil</button><pre id="out-profil">Belum ada profil.</pre>
</div>

<div class="panel" id="panel-kamera">
  <h3>📷 KAMERA</h3><button onclick="bukaKamera()">📷 Buka Kamera</button><video id="video" width="100%" style="display:none;border-radius:10px" autoplay></video>
</div>

<div class="panel" id="panel-catatan">
  <h3>📝 CATATAN</h3><input id="in-catatan" placeholder="Tulis catatan / link SC..."><button onclick="tambahCatatan()">Simpan</button><button class="blue" onclick="lihatCatatan()">Lihat Catatan + SC</button><pre id="out-catatan">Belum ada.</pre>
</div>

<div class="panel" id="panel-kalender">
  <h3>📅 KALENDER</h3><pre id="out-kalender"></pre><button onclick="lihatKalender()">Lihat Hari Ini</button>
</div>

<div class="panel" id="panel-browser">
  <h3>🌐 BROWSER</h3><input id="in-web" placeholder="Ketik kata, misal: github"><button onclick="bukaWeb()">🔍 Cari di Google</button>
</div>

<script>
function load(k){try{return JSON.parse(localStorage.getItem(k))||[]}catch(e){return[]}}
function save(k,d){localStorage.setItem(k,JSON.stringify(d));updateStat()}
function updateStat(){
  document.getElementById('stat-chat').textContent=load('codots_chat').length;
  document.getElementById('stat-sc').textContent=load('codots_sc').length;
  document.getElementById('stat-cat').textContent=load('codots_catatan').length;
  let n=localStorage.getItem('codots_nama')||'GUEST'; document.getElementById('nama-user').textContent=n.toUpperCase();
}
function buka(n){
  document.querySelectorAll('.panel').forEach(p=>p.style.display='none');
  let m=document.getElementById('panel-'+n); m.style.display='block'; m.scrollIntoView();
  if(n==='chat') lihatChat(); if(n==='catatan') lihatCatatan(); if(n==='kalender') lihatKalender(); if(n==='profil') lihatProfil(); if(n==='galeri') lihatGaleri();
}
function simpanSC(u){let d=load('codots_sc');d.push(u);save('codots_sc',d);alert('Kesimpen!');lihatSC()}
function lihatSC(){let d=load('codots_sc');document.getElementById('out-sc-filesc').textContent=d.length?d.map((x,i)=>(i+1)+'. '+x).join('\n'):'Belum ada SC.'}
async function cariGithub(){
  let q=document.getElementById('in-cari').value; let out=document.getElementById('out-cari');
  if(!q) return alert('Ketik dulu!'); out.innerHTML='Lagi nyari "'+q+'" di GitHub...';
  try{
    let r=await fetch('https://api.github.com/search/repositories?q='+encodeURIComponent(q)+'&per_page=10&sort=stars'); let data=await r.json();
    if(!data.items||!data.items.length){out.innerHTML='Tidak ketemu.';return}
    out.innerHTML='Ketemu '+data.items.length+' hasil:';
    data.items.forEach(it=>{let div=document.createElement('div');div.className='hasil';div.innerHTML='<b>'+it.full_name+'</b><br>'+(it.description||'Tanpa deskripsi')+'<br><a href="'+it.html_url+'" target="_blank">'+it.html_url+'</a><br><button onclick="simpanSC(\''+it.html_url+'\')">Simpan</button> <button class="blue" onclick="lihatFile(\''+it.full_name+'\')">Lihat File</button>';out.appendChild(div)})
  }catch(e){out.innerHTML='GAGAL: '+e.message}
}
async function lihatFile(repo){
  let out=document.getElementById('out-cari'); out.innerHTML='Lagi buka file di '+repo+'...';
  try{
    let r=await fetch('https://api.github.com/repos/'+repo+'/contents/'); let data=await r.json();
    if(!Array.isArray(data)){out.innerHTML='Repo kosong / private.';return}
    out.innerHTML='<b>File di '+repo+'</b>';
    data.forEach(f=>{let raw='https://raw.githubusercontent.com/'+repo+'/main/'+f.name;let div=document.createElement('div');div.className='hasil';div.innerHTML=f.name+'<br><button onclick="simpanSC(\''+raw+'\')">Simpan</button> <button class="blue" onclick="ambilLangsung(\''+raw+'\')">Preview</button>';out.appendChild(div)})
  }catch(e){out.innerHTML='Gagal: '+e.message}
}
async function ambilSC(){let u=document.getElementById('in-url').value;let o=document.getElementById('out-download');if(!u) return alert('Tempel URL!');o.textContent='Lagi ngambil...';try{let r=await fetch(u);let t=await r.text();simpanSC(u);o.textContent='BERHASIL! '+t.length+' huruf\n'+t.slice(0,500)}catch(e){o.textContent='GAGAL: '+e.message}}
function ambilLangsung(u){buka('download');document.getElementById('in-url').value=u;ambilSC()}
function kirimChat(){let t=document.getElementById('in-chat').value;if(!t) return alert('Ketik dulu!');let d=load('codots_chat');d.push(t);save('codots_chat',d);document.getElementById('in-chat').value='';lihatChat()}
function lihatChat(){let d=load('codots_chat');let box=document.getElementById('list-chat');box.innerHTML=d.length?d.map(x=>'<div class="hasil">'+x+'</div>').join(''):'<div class="hasil">Halo! CHAT CODOTS V3 - ASTRA 6.3</div>'}
function tambahCatatan(){let t=document.getElementById('in-catatan').value;if(!t) return alert('Tulis dulu!');let d=load('codots_catatan');d.push(t);save('codots_catatan',d);document.getElementById('in-catatan').value='';lihatCatatan()}
function lihatCatatan(){let c=load('codots_catatan');let s=load('codots_sc');document.getElementById('out-catatan').textContent='--- CATATAN ---\n'+(c.length?c.join('\n'):'Belum ada.')+'\n\n--- DATABASE SC ---\n'+(s.length?s.join('\n'):'Belum ada SC.')}
function mainGame(){let tebakan=parseInt(document.getElementById('in-game').value);let benar=Math.floor(Math.random()*10)+1;let o=document.getElementById('out-game');o.textContent=tebakan===benar?'MENANG! Angka benernya '+benar:'Kalah, lu tebak '+tebakan+', yang bener '+benar}
function simpanProfil(){let n=document.getElementById('in-nama').value;if(!n) return alert('Isi nama!');localStorage.setItem('codots_nama',n);updateStat();lihatProfil()}
function lihatProfil(){let n=localStorage.getItem('codots_nama')||'Belum ada profil.';document.getElementById('out-profil').textContent='Nama: '+n+'\nCODOTS V3 - ASTRA 6.3 © 2026'}
function tambahGaleri(){let t=prompt('Tulis isi galeri:');if(!t) return;let d=load('codots_galeri');d.push(t);save('codots_galeri',d);lihatGaleri()}
function lihatGaleri(){let d=load('codots_galeri');document.getElementById('out-galeri').innerHTML=d.length?d.map(x=>'<div class="hasil">'+x+'</div>').join(''):'<p>Belum ada galeri.</p>'}
function lihatKalender(){let now=new Date();document.getElementById('out-kalender').textContent='Hari ini: '+now.toLocaleDateString('id-ID',{weekday:'long',day:'numeric',month:'long',year:'numeric'})+'\nJam: '+now.toLocaleTimeString('id-ID')}
function bukaWeb(){let q=document.getElementById('in-web').value;if(!q) return alert('Ketik dulu!');window.open('https://www.google.com/search?q='+encodeURIComponent(q),'_blank')}
function gantiTema(){if(document.body.style.background==='white'){document.body.style.background='#020617';document.body.style.color='#e0f2fe'}else{document.body.style.background='white';document.body.style.color='black'}}
function resetSemua(){if(!confirm('Hapus semua?')) return;['codots_chat','codots_sc','codots_catatan','codots_galeri'].forEach(k=>localStorage.removeItem(k));updateStat();lihatChat();lihatCatatan();alert('Udah ke-reset.')}
async function bukaKamera(){try{let s=await navigator.mediaDevices.getUserMedia({video:true});let v=document.getElementById('video');v.style.display='block';v.srcObject=s}catch(e){alert('Kamera tidak bisa: '+e.message)}}
// GRAFIK ASTRA
let ctx=document.getElementById('grafik').getContext('2d'); let dataG=[]; for(let i=0;i<40;i++) dataG.push(Math.random()*60+10);
function gambarGrafik(){
  dataG.push(Math.random()*60+10); dataG.shift();
  ctx.clearRect(0,0,300,80); ctx.strokeStyle='#00e5ff'; ctx.lineWidth=2; ctx.beginPath();
  dataG.forEach((v,i)=>{let x=i*7.5; let y=80-v; if(i===0) ctx.moveTo(x,y); else ctx.lineTo(x,y)}); ctx.stroke();
  ctx.strokeStyle='#00ff8855'; ctx.beginPath(); ctx.moveTo(0,40); ctx.lineTo(300,40); ctx.stroke();
}
setInterval(gambarGrafik, 300);
// JAM + CPU PALSU BIAR HIDUP
setInterval(()=>{
  let now=new Date(); document.getElementById('jam').textContent=now.toLocaleTimeString('id-ID');
  let cpu=Math.floor(Math.random()*40+30); let mem=Math.floor(Math.random()*30+50); let net=Math.floor(Math.random()*100+80);
  document.getElementById('cpu').textContent=cpu+'%'; document.getElementById('bar-cpu').style.width=cpu+'%';
  document.getElementById('mem').textContent=mem+'%'; document.getElementById('bar-mem').style.width=mem+'%';
  document.getElementById('net').textContent=net+' Mb/s';
}, 1000);
let kunj=parseInt(localStorage.getItem('codots_kunjungan')||'0')+1; localStorage.setItem('codots_kunjungan',kunj); document.getElementById('kunj').textContent=kunj;
updateStat(); lihatChat(); lihatKalender(); gambarGrafik(); buka('home');
</script>
</body>
</html>
