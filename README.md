<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ASTRA 6.3 - CODOTS 100% RUNNING</title>
<style>
*{box-sizing:border-box} body{background:#02040a;color:#cbd5e1;font-family:monospace;margin:0;padding:6px;font-size:11px}
.header{display:flex;justify-content:space-between;align-items:center;background:#050a14;border:1px solid #1e293b;padding:8px;border-radius:8px;position:sticky;top:6px;z-index:10}
.logo b{color:#fff;font-size:15px} .logo small{color:#64748b}
.stat{text-align:center;cursor:pointer} .stat b{display:block;font-size:14px} .stat small{color:#64748b;font-size:9px}
.stat:active{background:#1e293b;border-radius:6px}
.row{display:grid;gap:6px;margin-top:6px} .r3{grid-template-columns:1fr 1.6fr 1fr} .r3b{grid-template-columns:0.9fr 1.6fr 1fr}
.box{background:#050a14;border:1px solid #1e293b;border-radius:8px;padding:8px;min-height:115px;cursor:pointer}
.box:active{border-color:#22d3ee}
.box h4{margin:0 0 6px;color:#e2e8f0;font-size:10px;display:flex;justify-content:space-between} .box h4 i{color:#22d3ee;font-style:normal}
.redbox{background:#2a0a0a;border:1px solid #ef4444;color:#fca5a5;padding:6px;border-radius:6px;margin:3px 0}
.yellowbox{background:#2a1f05;border:1px solid #facc15;padding:5px;border-radius:6px;margin:3px 0;color:#fde68a}
.greenbox{background:#052e16;border:1px solid #22c55e;padding:5px;border-radius:6px;margin:3px 0;color:#86efac}
.bar{height:6px;background:#1e293b;border-radius:10px;margin:3px 0;overflow:hidden} .bar i{display:block;height:100%;background:#22d3ee}
.star{position:relative;text-align:center;height:185px;overflow:hidden} .star canvas{width:100%;height:155px}
.core{position:absolute;top:52%;left:50%;transform:translate(-50%,-50%);width:55px;height:55px;background:radial-gradient(circle,#fff,#22d3ee,#0284c7);border-radius:50%;box-shadow:0 0 40px #22d3ee;display:flex;align-items:center;justify-content:center;font-size:20px;cursor:pointer}
.tag{display:inline-block;background:#1e293b;padding:2px 6px;border-radius:10px;margin:1px;font-size:9px;cursor:pointer}
.btns{display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:6px;margin-top:8px}
.btn{background:#0f172a;border:1px solid #334155;border-radius:10px;padding:11px 4px;text-align:center;color:#fff;cursor:pointer;font-size:11px} .btn:active{border-color:#22d3ee;background:#082f49}
.panel{display:none;background:#050a14;border:1px solid #22d3ee;border-radius:10px;padding:12px;margin-top:8px}
input{width:100%;padding:10px;border-radius:8px;border:none;background:#1e293b;color:#fff;margin:4px 0} button{background:#22d3ee;border:none;padding:10px 11px;border-radius:8px;font-weight:bold;margin:2px;cursor:pointer} button.g{background:#22c55e} button.y{background:#facc15} button.r{background:#ef4444;color:#fff}
pre{background:#000;padding:8px;border-radius:8px;white-space:pre-wrap;font-size:11px;max-height:250px;overflow:auto;color:#a5f3fc}
.hasil{background:#111827;padding:8px;border-radius:8px;margin:5px 0} .hasil b{color:#4ade80} .hasil a{color:#60a5fa;word-break:break-all;font-size:11px}
video{width:100%;border-radius:8px;display:none}
</style>
</head>
<body>

<!-- HEADER SAMA PERSIS GAMBAR -->
<div class="header" onclick="buka('home')">
  <div class="logo"><span style="font-size:18px">Ⓐ</span> <b>ASTRA 6.3</b><br><small>AI CODE REVIEW AGENT</small></div>
  <div class="stat" onclick="buka('filesc')"><b style="color:#fff">342</b><small>FILES</small></div>
  <div class="stat" onclick="buka('filesc')"><b style="color:#22d3ee">67</b><small>ISSUES</small></div>
  <div class="stat"><b style="color:#f87171">38</b><small>BLOCKED</small></div>
  <div class="stat"><b style="color:#fb7185">14,138</b><small>COMMITS</small></div>
  <div class="stat"><b style="color:#facc15">9,336</b><small>TESTS</small></div>
  <div class="stat"><b id="jam">09:41:24 UTC</b><small>LIVE</small></div>
</div>

<div style="margin-top:6px"><span class="tag" style="background:#ef4444;color:#fff">● HOW IT WORKS</span><span class="tag" onclick="buka('filesc')">six checks run on every PR</span><span class="tag">tests</span><span class="tag">types</span><span class="tag">lint</span><span class="tag">security</span><span class="tag">coverage</span><span class="tag">dependencies</span></div>

<!-- BARIS 1 -->
<div class="row r3">
  <div class="box" onclick="buka('filesc')"><h4>● LIVE DIFF <i>17 FILES - KLIK</i></h4>
    core/cache.ts +234 -12<div class="bar"><i style="width:80%"></i></div>
    lib/retry.ts +89 -3<div class="bar"><i style="width:40%;background:#facc15"></i></div>
    auth/session.ts +120 -45<div class="bar"><i style="width:65%;background:#ef4444"></i></div>
    <div style="color:#22d3ee;margin-top:6px">COVERAGE 64% • KLIK UNTUK CARI SC</div>
  </div>
  <div class="box" onclick="buka('home')"><h4>● BUILD SIMULATOR <i>VERDICT TRACE</i></h4>
    <div style="height:45px;background:linear-gradient(90deg,#0ea5e9,#f43f5e,#facc15);border-radius:6px;display:flex;align-items:center;justify-content:center;color:#fff;font-weight:bold">📈 BUILD GRAPH - LIVE - KLIK</div>
    <div style="margin-top:6px">LLM x2 + 12 rules + 4 modules • no import cycles</div>
    <div class="greenbox">✓ PIPELINE OK - READY TO MERGE</div>
  </div>
  <div class="box" onclick="buka('profil')"><h4>● REPO ACCESS <i>PROTECTED</i></h4>
    repo: astra/api<br>✓ WRITE ACCESS • 2 TEAMS<br>✓ CI TOKEN • SCOPED<br>BRANCH: main • <span style="color:#22d3ee">PROTECTED</span>
    <div class="greenbox">✓ READY FOR REVIEW - KLIK PROFIL</div>
  </div>
</div>

<!-- BARIS 2 - BINTANG -->
<div class="row r3b">
  <div class="box" onclick="buka('filesc')"><h4>▼ THE SCANNER <i>SIX CHECKS</i></h4>
    TEST COVERAGE <b style="float:right;color:#22d3ee">63%</b><div class="bar"><i style="width:63%"></i></div>
    FAILING TESTS <b style="float:right;color:#ef4444">3.3%</b><div class="bar"><i style="width:20%;background:#ef4444"></i></div>
    NEW FILES <b style="float:right;color:#facc15">41%</b><div class="bar"><i style="width:41%;background:#facc15"></i></div>
    TYPE ERRORS <b style="float:right;color:#a78bfa">5.9%</b><div class="bar"><i style="width:30%;background:#a78bfa"></i></div>
    UNFINISHED DEPS <b style="float:right">18%</b><div class="bar"><i style="width:18%;background:#fb923c"></i></div>
    CHURN <b style="float:right;color:#f97316">1.26x</b><div class="bar"><i style="width:50%;background:#f97316"></i></div>
    <div style="color:#64748b;margin-top:4px">KLIK = BUKA FILE SC</div>
  </div>
  <div class="box star" onclick="buka('filesc')"><h4 style="text-align:left">● 480 FILES • REVIEW 342 • 354 FILES LEFT</h4>
    <canvas id="bintang"></canvas><div class="core">✦</div>
    <div style="position:absolute;bottom:5px;left:8px;color:#64748b">KLIK BINTANG = CARI SC</div>
  </div>
  <div class="box" onclick="buka('filesc')"><h4>▼ VERDICT REGISTERS</h4>
    <div class="redbox"><b>#712 a2e-login</b><br>17 FILES • 9 ERRORS<br>REVIEW FAILED</div>
    <div class="yellowbox">#717 backoff • 75</div><div class="yellowbox">#718 inner-users • 62</div>
    <div style="color:#94a3b8">CHAT: <span id="stat-chat">0</span> • SC: <span id="stat-sc">0</span> • CATATAN: <span id="stat-cat">0</span></div>
    <button onclick="buka('filesc')">📂 BUKA FILE SC</button>
  </div>
</div>

<!-- BARIS 3 -->
<div class="row r3">
  <div class="box" onclick="buka('catatan')"><h4>● CALL GRAPH <i>auth/session.ts</i></h4><div style="text-align:center;font-size:24px">⬡</div>IMPORTED BY: 12 • CYCLES: 0<div class="bar"><i style="width:70%"></i></div>GUARD RATIO: 80%+<br><span style="color:#22d3ee">KLIK = CATATAN</span></div>
  <div class="box" onclick="buka('chat')"><h4>● PR BUILDER <i>EMBED • CHECKS</i></h4>PR #712 • BUILDER: <b style="color:#22d3ee">ASTRA</b><div style="margin:5px 0"><span class="tag" style="background:#22d3ee">✓</span><span class="tag" style="background:#22c55e">✓</span><span class="tag" style="background:#ef4444">✗</span><span class="tag" style="background:#facc15">!</span></div><div class="bar"><i style="width:72%;background:linear-gradient(90deg,#22c55e,#facc15,#ef4444)"></i></div>TESTS LOCKED • <span style="color:#22d3ee">KLIK = CHAT</span></div>
  <div class="box" onclick="buka('game')"><h4>● COVERAGE & IMPACT <i>64%</i></h4>TEST SUITE: 40.8s<br>AT 5 FILES: 12 TESTS<br>AT 10 FILES: 47 TESTS<div class="greenbox">GUARD RAILS ON • MERGE READY • KLIK = GAME</div></div>
</div>

<div style="text-align:center;color:#64748b;margin:6px 0;font-size:9px">GUARD RAILS • REVIEW 63-79 • BLOCKED UNDER 65 • 0 SECRETS IN DIFF • 58% COVERAGE • GUARD RAILS ON • MERGE</div>

<!-- MENU BAWAH - SEMUA RUNNING -->
<div class="btns">
  <div class="btn" onclick="buka('home')">🏠<br>HOME</div>
  <div class="btn" onclick="buka('filesc')">📂<br>FILE SC</div>
  <div class="btn" onclick="buka('download')">⬇️<br>DOWNLOAD</div>
  <div class="btn" onclick="buka('galeri')">🖼️<br>GALERI</div>
  <div class="btn" onclick="buka('game')">🎮<br>GAME</div>
  <div class="btn" onclick="buka('chat')">💬<br>CHAT</div>
  <div class="btn" onclick="buka('setting')">⚙️<br>SETTING</div>
  <div class="btn" onclick="buka('profil')">👤<br>PROFIL</div>
  <div class="btn" onclick="buka('kamera')">📷<br>KAMERA</div>
  <div class="btn" onclick="buka('catatan')">📝<br>CATATAN</div>
  <div class="btn" onclick="buka('kalender')">📅<br>KALENDER</div>
  <div class="btn" onclick="buka('browser')">🌐<br>BROWSER</div>
</div>

<!-- PANEL SEMUA RUNNING -->
<div class="panel" id="panel-home"><h3>🏠 HOME - ASTRA 6.3</h3><p>Semua kotak di atas bisa diklik. Bintang tengah, LIVE DIFF, SCANNER, VERDICT, semua nyambung ke menu.</p><button onclick="buka('filesc')">📂 Ke FILE SC</button> <button class="g" onclick="tesSemua()">✅ TES SEMUA MENU</button><pre id="out-tes">Belum dites.</pre></div>

<div class="panel" id="panel-filesc"><h3>📂 FILE SC - Cari SC Otomatis (Pengganti Hermes)</h3><input id="in-cari" placeholder="Ketik: bot, game, kumo, ai..."><button onclick="cariGithub()">🔍 CARI DI GITHUB</button><button onclick="lihatSC()">📂 Lihat SC Tersimpan</button><div id="out-cari"></div><pre id="out-sc-filesc">Belum ada SC.</pre></div>

<div class="panel" id="panel-download"><h3>⬇️ DOWNLOAD</h3><input id="in-url" placeholder="Tempel link raw GitHub..."><button onclick="ambilSC()">⬇️ AMBIL & SIMPAN</button><pre id="out-download">Belum ada.</pre></div>
<div class="panel" id="panel-galeri"><h3>🖼️ GALERI</h3><div id="out-galeri"></div><button onclick="tambahGaleri()">+ Tambah Galeri</button></div>
<div class="panel" id="panel-game"><h3>🎮 GAME - Tebak 1-10</h3><input id="in-game" type="number" placeholder="Tebak 1-10..."><button onclick="mainGame()">🎲 TEBAK</button><pre id="out-game">Belum main.</pre></div>
<div class="panel" id="panel-chat"><h3>💬 CHAT</h3><div id="list-chat"></div><input id="in-chat" placeholder="Ketik..."><button onclick="kirimChat()">Kirim</button><button onclick="lihatChat()">Lihat Semua</button></div>
<div class="panel" id="panel-setting"><h3>⚙️ SETTING</h3><button onclick="gantiTema()">🌙 Ganti Tema</button><button class="r" onclick="resetSemua()">🗑️ Hapus Semua Data</button></div>
<div class="panel" id="panel-profil"><h3>👤 PROFIL</h3><input id="in-nama" placeholder="Nama lu..."><button onclick="simpanProfil()">Simpan Profil</button><pre id="out-profil">Belum ada profil.</pre></div>
<div class="panel" id="panel-kamera"><h3>📷 KAMERA</h3><button onclick="bukaKamera()">📷 Buka Kamera</button><video id="video" autoplay></video></div>
<div class="panel" id="panel-catatan"><h3>📝 CATATAN</h3><input id="in-catatan" placeholder="Tulis catatan / link SC..."><button onclick="tambahCatatan()">Simpan</button><button onclick="lihatCatatan()">Lihat Catatan + SC</button><pre id="out-catatan">Belum ada.</pre></div>
<div class="panel" id="panel-kalender"><h3>📅 KALENDER</h3><pre id="out-kalender"></pre><button onclick="lihatKalender()">Lihat Hari Ini</button></div>
<div class="panel" id="panel-browser"><h3>🌐 BROWSER</h3><input id="in-web" placeholder="Ketik kata, misal: github"><button onclick="bukaWeb()">🔍 Cari di Google</button></div>

<script>
function load(k){try{return JSON.parse(localStorage.getItem(k))||[]}catch(e){return[]}}
function save(k,d){localStorage.setItem(k,JSON.stringify(d));upd()}
function upd(){document.getElementById('stat-chat').textContent=load('codots_chat').length;document.getElementById('stat-sc').textContent=load('codots_sc').length;document.getElementById('stat-cat').textContent=load('codots_catatan').length}
function buka(n){document.querySelectorAll('.panel').forEach(p=>p.style.display='none');let m=document.getElementById('panel-'+n);if(!m)return; m.style.display='block';m.scrollIntoView();if(n==='chat')lihatChat();if(n==='catatan')lihatCatatan();if(n==='kalender')lihatKalender();if(n==='profil')lihatProfil();if(n==='galeri')lihatGaleri()}
function tesSemua(){let s=['home','filesc','download','galeri','game','chat','setting','profil','kamera','catatan','kalender','browser'];let t='TES SEMUA MENU:\n';s.forEach(x=>{let ada=document.getElementById('panel-'+x)?'✓ OK':'✗ GAGAL';t+=x+' : '+ada+'\n'});t+='\nSemua menu ada & bisa dibuka.\nCHAT: '+load('codots_chat').length+'\nSC: '+load('codots_sc').length+'\nCATATAN: '+load('codots_catatan').length;document.getElementById('out-tes').textContent=t;alert('Semua menu OK!')}
function simpanSC(u){let d=load('codots_sc');d.push(u);save('codots_sc',d);alert('Kesimpen!');lihatSC()}
function lihatSC(){let d=load('codots_sc');document.getElementById('out-sc-filesc').textContent=d.length?d.map((x,i)=>(i+1)+'. '+x).join('\n'):'Belum ada SC.'}
async function cariGithub(){let q=document.getElementById('in-cari').value;let out=document.getElementById('out-cari');if(!q)return alert('Ketik dulu!');out.innerHTML='Lagi nyari "'+q+'" di GitHub...';try{let r=await fetch('https://api.github.com/search/repositories?q='+encodeURIComponent(q)+'&per_page=10&sort=stars');let data=await r.json();if(!data.items||!data.items.length){out.innerHTML='Tidak ketemu.';return}out.innerHTML='Ketemu '+data.items.length+' hasil:';data.items.forEach(it=>{let div=document.createElement('div');div.className='hasil';div.innerHTML='<b>'+it.full_name+'</b><br>'+(it.description||'Tanpa deskripsi')+'<br><a href="'+it.html_url+'" target="_blank">'+it.html_url+'</a><br><button onclick="simpanSC(\''+it.html_url+'\')">Simpan</button> <button onclick="lihatFile(\''+it.full_name+'\')">Lihat File</button>';out.appendChild(div)})}catch(e){out.innerHTML='GAGAL: '+e.message}}
async function lihatFile(repo){let out=document.getElementById('out-cari');out.innerHTML='Buka file '+repo+'...';try{let r=await fetch('https://api.github.com/repos/'+repo+'/contents/');let data=await r.json();if(!Array.isArray(data)){out.innerHTML='Repo kosong / private.';return}out.innerHTML='<b>File di '+repo+'</b>';data.forEach(f=>{let raw='https://raw.githubusercontent.com/'+repo+'/main/'+f.name;let div=document.createElement('div');div.className='hasil';div.innerHTML=f.name+'<br><button onclick="simpanSC(\''+raw+'\')">Simpan</button> <button onclick="ambilLangsung(\''+raw+'\')">Preview</button>';out.appendChild(div)})}catch(e){out.innerHTML='Gagal: '+e.message}}
async function ambilSC(){let u=document.getElementById('in-url').value;let o=document.getElementById('out-download');if(!u)return alert('Tempel URL!');o.textContent='Lagi ngambil...';try{let r=await fetch(u);let t=await r.text();simpanSC(u);o.textContent='BERHASIL! '+t.length+' huruf\n'+t.slice(0,500)}catch(e){o.textContent='GAGAL: '+e.message}}
function ambilLangsung(u){buka('download');document.getElementById('in-url').value=u;ambilSC()}
function kirimChat(){let t=document.getElementById('in-chat').value;if(!t)return alert('Ketik dulu!');let d=load('codots_chat');d.push(t);save('codots_chat',d);document.getElementById('in-chat').value='';lihatChat()}
function lihatChat(){let d=load('codots_chat');document.getElementById('list-chat').innerHTML=d.length?d.map(x=>'<div class="hasil">'+x+'</div>').join(''):'<div class="hasil">Halo! CHAT ASTRA 6.3 - Sudah Running</div>'}
function tambahCatatan(){let t=document.getElementById('in-catatan').value;if(!t)return alert('Tulis dulu!');let d=load('codots_catatan');d.push(t);save('codots_catatan',d);document.getElementById('in-catatan').value='';lihatCatatan()}
function lihatCatatan(){let c=load('codots_catatan');let s=load('codots_sc');document.getElementById('out-catatan').textContent='--- CATATAN ---\n'+(c.length?c.join('\n'):'Belum ada.')+'\n\n--- DATABASE SC ---\n'+(s.length?s.join('\n'):'Belum ada SC.')}
function mainGame(){let tebakan=parseInt(document.getElementById('in-game').value);let benar=Math.floor(Math.random()*10)+1;let o=document.getElementById('out-game');o.textContent=tebakan===benar?'MENANG! Angka benernya '+benar:'Kalah, lu tebak '+tebakan+', yang bener '+benar}
function simpanProfil(){let n=document.getElementById('in-nama').value;if(!n)return alert('Isi nama!');localStorage.setItem('codots_nama',n);lihatProfil();upd()}
function lihatProfil(){let n=localStorage.getItem('codots_nama')||'Belum ada profil.';document.getElementById('out-profil').textContent='Nama: '+n+'\nASTRA 6.3 - CODOTS © 2026'}
function tambahGaleri(){let t=prompt('Tulis isi galeri:');if(!t)return;let d=load('codots_galeri');d.push(t);save('codots_galeri',d);lihatGaleri()}
function lihatGaleri(){let d=load('codots_galeri');document.getElementById('out-galeri').innerHTML=d.length?d.map(x=>'<div class="hasil">'+x+'</div>').join(''):'<p>Belum ada galeri.</p>'}
function lihatKalender(){let now=new Date();document.getElementById('out-kalender').textContent='Hari ini: '+now.toLocaleDateString('id-ID',{weekday:'long',day:'numeric',month:'long',year:'numeric'})+'\nJam: '+now.toLocaleTimeString('id-ID')}
function bukaWeb(){let q=document.getElementById('in-web').value;if(!q)return alert('Ketik dulu!');window.open('https://www.google.com/search?q='+encodeURIComponent(q),'_blank')}
function gantiTema(){if(document.body.style.background==='white'){document.body.style.background='#02040a';document.body.style.color='#cbd5e1'}else{document.body.style.background='white';document.body.style.color='black'}}
function resetSemua(){if(!confirm('Hapus semua?'))return;['codots_chat','codots_sc','codots_catatan','codots_galeri'].forEach(k=>localStorage.removeItem(k));upd();lihatChat();lihatCatatan();alert('Udah ke-reset.')}
async function bukaKamera(){try{let s=await navigator.mediaDevices.getUserMedia({video:true});let v=document.getElementById('video');v.style.display='block';v.srcObject=s}catch(e){alert('Kamera tidak bisa: '+e.message)}}
let cv=document.getElementById('bintang');let ctx=cv.getContext('2d');cv.width=300;cv.height=155;
function gambarBintang(){ctx.clearRect(0,0,300,155);ctx.strokeStyle='#22d3ee';for(let i=0;i<100;i++){let a=Math.random()*Math.PI*2;let r=Math.random()*85;let x=150+Math.cos(a)*r;let y=77+Math.sin(a)*r*0.7;ctx.beginPath();ctx.moveTo(150,77);ctx.lineTo(x,y);ctx.stroke();ctx.fillStyle='#e0f2fe';ctx.fillRect(x,y,1.5,1.5)}} 
setInterval(gambarBintang,350);gambarBintang();
setInterval(()=>{let n=new Date();document.getElementById('jam').textContent=n.toLocaleTimeString('en-GB')+' UTC'},1000);
upd();lihatChat();lihatKalender();buka('home');
</script>
</body>
</html>
