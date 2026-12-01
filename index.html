<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TEBAK HEWAN & TUMBUHAN</title>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}
body{margin:0;background:#0f172a;color:white;text-align:center;padding:20px}
.card{width:100%;max-width:480px;margin:auto;background:#1e293b;padding:20px;border-radius:20px}
h1{margin:5px 0;color:#4ade80;font-size:24px}
p{color:#cbd5e1}
.top{display:flex;justify-content:space-between}
#timer{font-size:32px;font-weight:bold;color:#facc15}
#emoji{font-size:90px;margin:10px 0}
#hint{background:#334155;padding:12px;border-radius:10px;margin:10px 0}
input{width:100%;padding:14px;border-radius:10px;border:none;font-size:18px;text-align:center}
button{width:100%;padding:14px;margin-top:10px;border:none;border-radius:10px;font-size:18px;font-weight:bold;cursor:pointer}
.btn-tebak{background:#22c55e;color:white}
.btn-next{background:#3b82f6;color:white}
.btn-hint{background:#f59e0b;color:black}
#hasil{font-size:20px;font-weight:bold;margin-top:15px;min-height:30px}
</style>
</head>
<body>
<div class="card">
<h1>🌿 TEBAK HEWAN & TUMBUHAN 🐾</h1>
<p>Karya barudak MPKL - Tebak, Menang, Gaskan!</p>
<div class="top"><span>SKOR: <b id="skor">0</b></span><span>SOAL: <b id="soalKe">1</b>/10</span></div>
<div id="timer">30</div>
<div id="emoji">❓</div>
<div id="hint">Klik MULAI untuk main!</div>
<input id="jawaban" placeholder="Ketik jawaban lu di sini...">
<button id="btnTebak" class="btn-tebak">TEBAK!</button>
<button id="btnHint" class="btn-hint">💡 MINTA PETUNJUK (-5 Poin)</button>
<button id="btnMulai" class="btn-next">▶️ MULAI / SOAL BARU</button>
<div id="hasil"></div>
</div>
<script>
let data=[
{emoji:"🐘",jawab:"gajah",hint:"Hewan gede, ada belalainya"},
{emoji:"🐅",jawab:"harimau",hint:"Kucing gede, belang-belang"},
{emoji:"🐒",jawab:"monyet",hint:"Suka makan pisang, suka manjat"},
{emoji:"🐢",jawab:"kura kura",hint:"Jalannya lambat, bawa rumah"},
{emoji:"🦁",jawab:"singa",hint:"Raja hutan, rambutnya gondrong"},
{emoji:"🌵",jawab:"kaktus",hint:"Tumbuhan berduri, hidup di gurun"},
{emoji:"🌹",jawab:"mawar",hint:"Bunga merah, simbol cinta"},
{emoji:"🍌",jawab:"pisang",hint:"Buah kuning, makanan monyet"},
{emoji:"🐊",jawab:"buaya",hint:"Hewan di sungai, mulutnya gede"},
{emoji:"🦒",jawab:"jerapah",hint:"Lehernya paling panjang"}
];
let idx=0,skor=0,sisa=30,interval=null,ke=1;
function mulai(){
if(interval) clearInterval(interval);
idx=Math.floor(Math.random()*data.length);
document.getElementById("emoji").innerText=data[idx].emoji;
document.getElementById("hint").innerText="Petunjuk: ??? (Klik tombol petunjuk)";
document.getElementById("hasil").innerText="";
document.getElementById("jawaban").value="";
document.getElementById("soalKe").innerText=ke;
sisa=30;document.getElementById("timer").innerText=sisa;
interval=setInterval(()=>{
sisa--;document.getElementById("timer").innerText=sisa;
if(sisa<=0){clearInterval(interval);document.getElementById("hasil").innerText="WAKTU HABIS! Jawabannya: "+data[idx].jawab;document.getElementById("hasil").style.color="#f87171";}
},1000);
}
function cek(){
let j=document.getElementById("jawaban").value.toLowerCase().trim().replace("-"," ");
if(j==data[idx].jawab){
skor+=20;document.getElementById("skor").innerText=skor;
document.getElementById("hasil").innerText="BETUL! +20 POIN! GASKAN!";
document.getElementById("hasil").style.color="#4ade80";
clearInterval(interval);
}else{
document.getElementById("hasil").innerText="SALAH! Coba lagi!";
document.getElementById("hasil").style.color="#f87171";
}
}
function kasihHint(){
skor-=5;document.getElementById("skor").innerText=skor;
document.getElementById("hint").innerText="Petunjuk: "+data[idx].hint;
}
document.getElementById("btnMulai").addEventListener("click", function(){ke++; mulai();});
document.getElementById("btnTebak").addEventListener("click", cek);
document.getElementById("btnHint").addEventListener("click", kasihHint);
mulai();
</script>
</body>
</html>
