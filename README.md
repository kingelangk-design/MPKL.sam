<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TEBAK HEWAN & TUMBUHAN - Karya bang sam</title>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}
body{margin:0;background:#0f172a;color:white;min-height:100vh;display:flex;justify-content:center;padding:15px}
.card{width:100%;max-width:480px;background:#1e293b;border-radius:20px;padding:20px;text-align:center;border:2px solid #22c55e}
h1{margin:5px 0;color:#4ade80;font-size:26px}
p{color:#cbd5e1}
.top{display:flex;justify-content:space-between;background:#0f172a;padding:12px;border-radius:12px;font-weight:bold}
.top span{font-size:14px}
#timer{font-size:32px;font-weight:900;color:#facc15;margin:10px 0}
#emoji{font-size:90px;margin:10px 0}
#clue{background:#334155;padding:12px;border-radius:12px;margin:10px 0;font-size:15px;line-height:1.5}
input{width:100%;padding:14px;border-radius:12px;border:none;font-size:18px;text-align:center;text-transform:uppercase;font-weight:bold;outline:none}
button{width:100%;padding:14px;margin-top:10px;border:none;border-radius:12px;font-size:17px;font-weight:900;cursor:pointer}
.btn-tebak{background:#22c55e;color:#0f172a}
.btn-skip{background:#f59e0b;color:black}
.btn-again{background:#38bdf8;color:black;display:none}
#msg{font-weight:bold;min-height:24px;margin-top:10px;font-size:17px}
.hint{font-size:12px;color:#94a3b8;margin-top:10px}
</style>
</head>
<body>
<div class="card">
<h1>🦁 TEBAK HEWAN & TUMBUHAN 🌿</h1>
<p>Karya Leo13 - Anak Sebujit</p>
<div class="top">
<span>⭐ SKOR: <b id="score">0</b></span>
<span>❤️ NYAWA: <b id="lives">3</b></span>
<span>🔥 STREAK: <b id="streak">0</b></span>
</div>
<div id="timer">⏰ 30</div>
<div id="emoji">🦁</div>
<div id="clue">Loading...</div>
<input id="jawab" placeholder="KETIK JAWABAN LU..." autocomplete="off">
<button class="btn-tebak" onclick="cek()">🎯 TEBAK!</button>
<button class="btn-skip" onclick="lewat()">⏭️ LEWAT (-1 NYAWA)</button>
<div id="msg"></div>
<button id="again" class="btn-again" onclick="mulai()">🔄 MAIN LAGI</button>
<div class="hint">Ketik tanpa spasi, contoh: SINGA, KUCING, PADI<br>Jawaban salah = Nyawa -1. Waktu habis = Nyawa -1.<br>Streak 3x = Bonus +50!</div>
</div>
<script>
const soal=[
{emoji:"🦁",clue:"Raja hutan, rambutnya gondrong, suaranya GRRR!",jawab:"SINGA"},
{emoji:"🐘",clue:"Hewan paling gede di darat, punya belalai panjang!",jawab:"GAJAH"},
{emoji:"🐒",clue:"Suka makan pisang, tinggal di hutan, suka lompat-lompat!",jawab:"MONYET"},
{emoji:"🌾",clue:"Tumbuhan ini jadi nasi, ditanam di sawah, warna kuning kalau matang!",jawab:"PADI"},
{emoji:"🌵",clue:"Tumbuhan berduri, hidup di gurun, jarang disiram!",jawab:"KAKTUS"},
{emoji:"🐍",clue:"Hewan melata, gak punya kaki, lidahnya bercabang!",jawab:"ULAR"},
{emoji:"🦋",clue:"Dulu ulat, sekarang bisa terbang, sayapnya cantik!",jawab:"KUPUKUPU"},
{emoji:"🍌",clue:"Buah kuning, monyet suka banget, kulitnya dibuang!",jawab:"PISANG"},
{emoji:"🐊",clue:"Hewan di sungai, giginya banyak, kulitnya tebal, bahaya!",jawab:"BUAYA"},
{emoji:"🌻",clue:"Bunga kuning gede, selalu ngikutin matahari!",jawab:"BUNGA MATAHARI"},
{emoji:"🐸",clue:"Hewan hijau, suka lompat, bunyinya 'krook krook' di sawah!",jawab:"KATAK"},
{emoji:"🥥",clue:"Buah dari pohon tinggi di pantai, airnya seger!",jawab:"KELAPA"},
{emoji:"🐔",clue:"Hewan peliharaan, tiap pagi bunyi 'kukuruyuk'!",jawab:"AYAM"},
{emoji:"🌶️",clue:"Kecil tapi pedas banget, bikin sambal makin mantap!",jawab:"CABE"},
{emoji:"🐢",clue:"Jalannya lambat banget, punya rumah di punggungnya!",jawab:"KURA KURA"},
{emoji:"🎋",clue:"Bambu muda, panda suka makan ini!",jawab:"REBUNG"},
{emoji:"🦜",clue:"Burung warna-warni, bisa niruin omongan orang!",jawab:"BURUNG BEO"},
{emoji:"🍓",clue:"Buah merah kecil, manis asem, bijinya di luar!",jawab:"STRAWBERRY"},
{emoji:"🐝",clue:"Hewan kecil bisa terbang, bikin madu, sengatannya sakit!",jawab:"LEBAH"},
{emoji:"🌳",clue:"Pohon gede, buahnya durian? Bukan! Daunnya rimbun buat berteduh!",jawab:"POHON BERINGIN"}
];
let idx=0,score=0,lives=3,streak=0,waktu=30,timer;
function acak(){soal.sort(()=>Math.random()-0.5)}
function mulai(){acak();idx=0;score=0;lives=3;streak=0;document.getElementById("again").style.display="none";document.getElementById("jawab").disabled=false;tampil();update()}
function update(){document.getElementById("score").innerText=score;document.getElementById("lives").innerText=lives;document.getElementById("streak").innerText=streak}
function tampil(){if(idx>=soal.length){idx=0;acak()}let s=soal[idx];document.getElementById("emoji").innerText=s.emoji;document.getElementById("clue").innerText="CLUE: "+s.clue;document.getElementById("jawab").value="";document.getElementById("msg").innerText="Soal ke "+(idx+1)+" - Ayo tebak!";waktu=30;document.getElementById("timer").innerText="⏰ "+waktu;clearInterval(timer);timer=setInterval(()=>{waktu--;document.getElementById("timer").innerText="⏰ "+waktu;if(waktu<=5)document.getElementById("timer").style.color="red";else document.getElementById("timer").style.color="#facc15";if(waktu<=0){clearInterval(timer);salah("WAKTU HABIS! Jawabannya: "+soal[idx].jawab)}},1000)}
function cek(){let j=document.getElementById("jawab").value.trim().toUpperCase().replace(/\s+/g," ");let b=soal[idx].jawab;let b2=b.replace(/\s+/g," ");let j2=j.replace(/\s+/g," ");if(!j){document.getElementById("msg").innerText="⚠️ Ketik dulu jawabannya, bro!";return}if(j2===b2||j===b){clearInterval(timer);score+=10+streak*5;streak++;if(streak%3===0){score+=50;document.getElementById("msg").innerText="🔥🔥 STREAK 3x! BONUS +50! BENAR! Itu "+b+"!";}else{document.getElementById("msg").innerText="✅ BENAR! Itu "+b+"! +"+(10+(streak-1)*5)+" poin!";}update();idx++;setTimeout(tampil,1500)}else{salah("❌ SALAH! Coba lagi!")}}
function salah(pesan){clearInterval(timer);lives--;streak=0;update();document.getElementById("msg").innerText=pesan+" | Nyawa sisa: "+lives;if(lives<=0){gameover()}else{setTimeout(()=>{idx++;tampil()},1800)}}
function lewat(){clearInterval(timer);lives--;streak=0;update();document.getElementById("msg").innerText="⏭️ Dilewatin! Jawabannya: "+soal[idx].jawab;if(lives<=0){gameover()}else{setTimeout(()=>{idx++;tampil()},1500)}}
function gameover(){clearInterval(timer);document.getElementById("msg").innerHTML="💀 GAME OVER, BRO!<br>Skor akhir lu: <b>"+score+"</b><br>"+(score>=100?"🏆 GILA! LU RAJA HEWAN!":score>=50?"👍 Lumayan! Coba lagi biar 100!":"😅 Ayo belajar lagi tentang hewan!");document.getElementById("jawab").disabled=true;document.getElementById("again").style.display="block"}
document.getElementById("jawab").addEventListener("keydown",e=>{if(e.key==="Enter")cek()});
mulai();
</script>
</body>
</html>
