<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MOSBOT Academy Ultimate 2</title>

<style>
body{
margin:0;
font-family:Arial;
text-align:center;
color:white;
background:linear-gradient(-45deg,#001f3f,#0078d4,#00b4ff,#001f3f);
background-size:400% 400%;
animation:bg 12s ease infinite;
}

@keyframes bg{
0%{background-position:0% 50%;}
50%{background-position:100% 50%;}
100%{background-position:0% 50%;}
}

/* LOGIN GAMER */
#loginScreen{
position:fixed;
width:100%;
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
background:radial-gradient(circle,#003366,#000);
z-index:10;
}

.gameTitle{
font-size:40px;
text-shadow:0 0 20px cyan;
animation:pulse 2s infinite;
}

@keyframes pulse{
0%{transform:scale(1);}
50%{transform:scale(1.1);}
100%{transform:scale(1);}
}

input{
padding:12px;
width:250px;
border:none;
border-radius:10px;
text-align:center;
}

.startBtn{
margin-top:15px;
padding:12px 25px;
font-size:18px;
border:none;
border-radius:10px;
background:limegreen;
cursor:pointer;
}

.startBtn:hover{transform:scale(1.1);}

/* MAIN */
.container{
max-width:900px;
margin:auto;
padding:20px;
}

.card{
background:white;
color:black;
margin:20px 0;
padding:20px;
border-radius:15px;
}

.mission{
background:#f5f5f5;
color:black;
margin:10px;
padding:10px;
border-radius:10px;
}

button{
padding:8px 12px;
border:none;
border-radius:8px;
cursor:pointer;
background:#0078d4;
color:white;
}

.failBtn{
background:red;
margin-left:10px;
}

.progress{
background:#ddd;
border-radius:20px;
overflow:hidden;
}

.progress-bar{
height:25px;
width:0%;
background:linear-gradient(90deg,#00ff88,#00d4ff);
transition:1s;
}

.hidden{display:none;}

#xp{
color:gold;
font-weight:bold;
}

/* 🎓 CERTIFICADO GAMER */
.certificate{
background:linear-gradient(135deg,#0b0f2a,#111c44);
border:4px solid;
border-image:linear-gradient(45deg,#00f5ff,#ff00ff,#00ff88) 1;
border-radius:20px;
padding:30px;
margin-top:20px;
box-shadow:0 0 25px rgba(0,255,255,0.4);
position:relative;
overflow:hidden;
animation:glowCert 3s infinite;
}

@keyframes glowCert{
0%{box-shadow:0 0 10px #00f5ff;}
50%{box-shadow:0 0 25px #ff00ff;}
100%{box-shadow:0 0 10px #00f5ff;}
}

.certHeader{
font-size:22px;
font-weight:bold;
color:#00f5ff;
text-shadow:0 0 10px #00f5ff;
}

.certTitle{
font-size:28px;
color:white;
text-shadow:0 0 10px #ff00ff;
}

.certName{
font-size:32px;
color:#00ff88;
text-shadow:0 0 10px #00ff88;
}

.certText{
color:#ddd;
}

.certStats{
margin-top:10px;
padding:10px;
border-top:1px solid rgba(255,255,255,0.2);
border-bottom:1px solid rgba(255,255,255,0.2);
}

.certFooter{
margin-top:10px;
font-size:14px;
color:#aaa;
}

.certificate::before{
content:"";
position:absolute;
top:-50%;
left:-50%;
width:200%;
height:200%;
background:linear-gradient(45deg,transparent,rgba(0,255,255,0.1),transparent);
transform:rotate(25deg);
animation:shine 4s infinite;
}

@keyframes shine{
0%{transform:translateX(-100%) rotate(25deg);}
100%{transform:translateX(100%) rotate(25deg);}
}

</style>
</head>

<body>

<!-- LOGIN -->
<div id="loginScreen">
<div class="gameTitle">🎮 MOSBOT ACADEMY</div>
<input type="text" id="playerName" placeholder="Nombre del estudiante">
<button class="startBtn" onclick="startGame()">START GAME</button>
</div>

<!-- GAME -->
<div class="container hidden" id="game">

<h1>🏆 MOSBOT Academy Ultimate 2</h1>

<div class="card">
<h2 id="welcome"></h2>

<p>XP: <span id="xp">0</span></p>
<p>Rango: <span id="rank">Novato</span></p>

<div class="progress">
<div id="bar" class="progress-bar"></div>
</div>

<p>Progreso: <span id="percent">0</span>%</p>
</div>

<div class="card">
<h2>🚀 Misiones MOS</h2>
<div id="missions"></div>
</div>

<div class="card">
<h2>🏅 Ranking</h2>
<table border="1" width="100%">
<tr><th>#</th><th>Nombre</th><th>XP</th></tr>
<tbody id="ranking"></tbody>
</table>
</div>

<!-- CERTIFICADO -->
<div id="certificateSection" class="hidden">

<div class="certificate">

<div class="certHeader">🎮 MOSBOT ACADEMY</div>

<h2 class="certTitle">CERTIFICADO OFICIAL</h2>

<p class="certText">Se certifica que</p>

<h1 id="certName" class="certName"></h1>

<p class="certText">
ha completado exitosamente el programa MOS
</p>

<div class="certStats">
<p>XP Total: <span id="certXP"></span></p>
<p>Rango: <span id="certRank"></span></p>
</div>

<p id="certDate"></p>

<div class="certFooter">
🏆 Gaming Certified | MOSBOT Academy Ultimate 2
</div>

</div>

</div>

</div>

<audio id="sound">
<source src="https://www.soundjay.com/buttons/sounds/button-09.mp3">
</audio>

<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

<script>

let player="";
let xp=0;
let completed=0;
let correct=0;

/* MISIONES MOS REALES */
const missions=[
"Word: Crear tabla y formato profesional",
"Word: Estilos y temas",
"Word: Encabezado y pie de página",
"Word: Márgenes e impresión",
"Word: Índice automático",

"Excel: SUMA y PROMEDIO",
"Excel: Función SI",
"Excel: Gráficos",
"Excel: Formato condicional",
"Excel: Filtros",

"PowerPoint: Presentación",
"PowerPoint: Diseño",
"PowerPoint: Imágenes",
"PowerPoint: Animaciones",
"PowerPoint: Transiciones",

"MOS: Simulación Word",
"MOS: Simulación Excel",
"MOS: Simulación PowerPoint",
"MOS: Caso integrador",
"MOS: Examen final"
];

function startGame(){

player=document.getElementById("playerName").value;
if(player==="") return alert("Ingresa tu nombre");

document.getElementById("loginScreen").style.display="none";
document.getElementById("game").classList.remove("hidden");

document.getElementById("welcome").innerText="Bienvenido "+player;

loadMissions();
updateRanking();
}

function loadMissions(){

let box=document.getElementById("missions");
box.innerHTML="";

missions.forEach((m,i)=>{

box.innerHTML+=`
<div class="mission">
<b>Misión ${i+1}</b><br>${m}<br><br>

<button onclick="complete(${i},this)">✔ Completado</button>
<button class="failBtn" onclick="fail(${i},this)">❌ Incompleto</button>

<p id="status${i}">Estado: ⏳ Pendiente</p>
</div>`;
});
}

function complete(i,btn){

if(btn.disabled) return;

btn.disabled=true;

document.getElementById("status"+i).innerText="Estado: ✅ Completado";

xp+=100;
completed++;
correct++;

document.getElementById("sound").play();

updateUI();
updateRanking();

if(correct===20){
generateCertificate();
confetti({particleCount:300,spread:200});
}
}

function fail(i,btn){

document.getElementById("status"+i).innerText="Estado: ❌ Incompleto";

btn.disabled=true;

correct = -999;
}

function updateUI(){

document.getElementById("xp").innerText=xp;

let rank="Novato";
if(xp>=500) rank="Aprendiz MOS";
if(xp>=1000) rank="Especialista";
if(xp>=1500) rank="Experto MOS";
if(xp>=2000) rank="Maestro MOS";

document.getElementById("rank").innerText=rank;

let percent=Math.round((completed/20)*100);

document.getElementById("percent").innerText=percent;
document.getElementById("bar").style.width=percent+"%";
}

function updateRanking(){

let data=JSON.parse(localStorage.getItem("mosbot"))||[];

let i=data.findIndex(e=>e.name===player);

if(i>=0){
data[i].xp=xp;
}else{
data.push({name:player,xp:xp});
}

data.sort((a,b)=>b.xp-a.xp);

localStorage.setItem("mosbot",JSON.stringify(data));

let table=document.getElementById("ranking");
table.innerHTML="";

data.forEach((s,i)=>{
table.innerHTML+=`
<tr>
<td>${i+1}</td>
<td>${s.name}</td>
<td>${s.xp}</td>
</tr>`;
});
}

function generateCertificate(){

if(correct!==20) return;

document.getElementById("certificateSection")
.classList.remove("hidden");

document.getElementById("certName").innerText=player;
document.getElementById("certXP").innerText=xp;
document.getElementById("certRank").innerText=
document.getElementById("rank").innerText;

document.getElementById("certDate").innerText=
"Fecha: "+new Date().toLocaleDateString();
}

</script>

</body>
</html>