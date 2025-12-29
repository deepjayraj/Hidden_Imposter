<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Imposter Party Game</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap" rel="stylesheet">

<style>
/* ================= THEME VARIABLES ================= */
:root{
  --bg:#0b0b0f;
  --card:rgba(255,255,255,0.08);
  --accent:#ff7a00;
  --text:#ffffff;
  --danger:#ff2e2e;
}

/* LIGHT THEME */
[data-theme="light"]{
  --bg:#f4f4f4;
  --card:#ffffff;
  --accent:#0066ff;
  --text:#000000;
}

/* COLORFUL THEME */
[data-theme="colorful"]{
  --bg:#12002b;
  --card:rgba(255,255,255,0.12);
  --accent:#ff2fd0;
  --text:#ffffff;
}

/* RAINBOW THEME */
[data-theme="rainbow"]{
  --bg:#050505;
  --card:rgba(255,255,255,0.1);
  --text:#ffffff;
}

/* RAINBOW ANIMATION */
@keyframes rainbow {
  0%{--accent:#ff004c}
  25%{--accent:#ffae00}
  50%{--accent:#00ff9c}
  75%{--accent:#0066ff}
  100%{--accent:#ff004c}
}
[data-theme="rainbow"]{
  animation:rainbow 6s linear infinite;
}

/* ================= BASE STYLES ================= */
*{box-sizing:border-box}
body{
  margin:0;
  font-family:'Inter',system-ui,sans-serif;
  background:var(--bg);
  color:var(--text);
  transition:.3s;
}

#app{max-width:900px;margin:auto;padding:20px}

.screen{display:none}
.screen.active{display:block}

h1,h2{
  text-align:center;
  font-weight:900;
  color:var(--accent);
  text-shadow:0 0 25px color-mix(in srgb, var(--accent), transparent 60%);
}

.card{
  background:var(--card);
  border-radius:18px;
  padding:20px;
  margin-bottom:20px;
}

input,select,button{
  width:100%;
  padding:14px;
  border-radius:12px;
  border:none;
  background:#1a1a22;
  color:white;
}

[data-theme="light"] input,
[data-theme="light"] select{
  background:#eee;
  color:black;
}

button.primary{
  background:linear-gradient(45deg,var(--accent),color-mix(in srgb,var(--accent),white 40%));
  color:black;
  font-weight:900;
}

.player-row{display:flex;gap:10px;margin-bottom:10px}
.remove-btn{background:#500;color:#faa}

.word-box{
  text-align:center;
  font-size:4rem;
  font-weight:900;
  letter-spacing:.25em;
  margin:40px 0;
}

.imposter-text{
  text-align:center;
  font-size:3rem;
  font-weight:900;
  color:var(--danger);
}

#timer{text-align:center;font-size:3rem;color:var(--accent)}

.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(130px,1fr));
  gap:16px;
}

.vote{
  border:2px solid var(--accent);
  background:#111;
}
.vote.selected{
  background:var(--accent);
  color:black;
}

.hidden{display:none}
small{text-align:center;display:block;opacity:.6}
</style>
</head>

<body data-theme="dark">
<div id="app">

<!-- LOBBY -->
<section id="lobby" class="screen active">
<h1>🔥 IMPOSTER</h1>

<div class="card">
<h3>Players</h3>
<div id="playerInputs"></div>
<button onclick="addPlayer()">➕ Add Player</button>
</div>

<div class="card">
<h3>Settings</h3>

<label>Theme</label>
<select id="themeSelect">
<option value="dark">🌙 Dark</option>
<option value="light">☀️ Light</option>
<option value="colorful">🎨 Colorful</option>
<option value="rainbow">🌈 Rainbow</option>
</select>

<label>Topic</label>
<select id="topicSelect">
<option value="random">Random</option>
<option value="animals">Animals</option>
<option value="food">Food</option>
<option value="movies">Movies</option>
</select>

<label>Difficulty</label>
<select id="difficultySelect">
<option value="easy">Easy</option>
<option value="medium">Medium</option>
<option value="hard">Hard</option>
</select>

<label>Hints</label>
<select id="hintSelect">
<option value="on">On</option>
<option value="off">Off</option>
</select>

<label>Timer</label>
<select id="timerSelect">
<option value="30">30s</option>
<option value="60" selected>60s</option>
<option value="90">90s</option>
</select>

<p id="imposterInfo" style="text-align:center"></p>
</div>

<button class="primary" onclick="startGame()">START GAME</button>
<small>Pass the device • No cheating 👀</small>
</section>

<!-- REVEAL -->
<section id="reveal" class="screen">
<h2 id="revealName"></h2>
<div class="card">
<button class="primary" onclick="showRole()">REVEAL</button>
<div id="roleText"></div>
</div>
<button id="nextReveal" class="hidden" onclick="nextPlayer()">NEXT PLAYER</button>
</section>

<!-- DISCUSS -->
<section id="discuss" class="screen">
<h2>DISCUSS</h2>
<div id="timer"></div>
<button class="primary" onclick="goVote()">VOTE</button>
</section>

<!-- VOTE -->
<section id="vote" class="screen">
<h2 id="voteTitle"></h2>
<div id="voteGrid" class="grid"></div>
<button class="primary" onclick="showResults()">REVEAL RESULTS</button>
</section>

<!-- RESULTS -->
<section id="results" class="screen">
<h2 id="resultText"></h2>
<button class="primary" onclick="resetGame()">PLAY AGAIN</button>
</section>

</div>

<script>
/* ========== GAME LOGIC (UNCHANGED) ========== */
const WORDS={
animals:{easy:["cow","dog"],medium:["tiger"],hard:["platypus"]},
food:{easy:["pizza"],medium:["sushi"],hard:["ratatouille"]},
movies:{easy:["Titanic"],medium:["Inception"],hard:["Interstellar"]}
};

let players=[],imposters=[],word="",current=0,votes=[];
let timeLeft=60,timerInterval,hintOn=true;

function show(id){
document.querySelectorAll(".screen").forEach(s=>s.classList.toggle("active",s.id===id));
}

const playerInputs=document.getElementById("playerInputs");
function addPlayer(){
if(playerInputs.children.length>=10)return;
const r=document.createElement("div");
r.className="player-row";
const i=document.createElement("input"); i.placeholder="Player name";
const b=document.createElement("button"); b.textContent="✖"; b.className="remove-btn";
b.onclick=()=>playerInputs.children.length>3&&r.remove();
r.append(i,b); playerInputs.appendChild(r);
updateImposterInfo();
}
for(let i=0;i<3;i++)addPlayer();

function getImposterCount(c){
if(c<=4)return 1;
if(c<=6)return 2;
return 3;
}
function updateImposterInfo(){
imposterInfo.textContent=`Imposters: ${getImposterCount(playerInputs.children.length)}`;
}

function pickWord(){
const t=topicSelect.value==="random"
?Object.keys(WORDS)[Math.floor(Math.random()*3)]
:topicSelect.value;
const d=difficultySelect.value;
word=WORDS[t][d][Math.floor(Math.random()*WORDS[t][d].length)];
}

themeSelect.onchange=e=>{
document.body.setAttribute("data-theme",e.target.value);
};

function startGame(){
players=[...playerInputs.children].map(r=>r.querySelector("input").value.trim()).filter(Boolean);
if(players.length<3)return alert("Need at least 3 players");
pickWord();
hintOn=hintSelect.value==="on";
timeLeft=+timerSelect.value;
imposters=[...players].sort(()=>Math.random()-0.5).slice(0,getImposterCount(players.length));
current=0; votes=[];
show("reveal");
revealName.textContent=players[current];
roleText.innerHTML="";
nextReveal.classList.add("hidden");
}

function showRole(){
const p=players[current];
roleText.innerHTML=imposters.includes(p)
?`<div class="imposter-text">IMPOSTER</div>`
:`<div class="word-box">${word.toUpperCase()}</div>`;
nextReveal.classList.remove("hidden");
}

function nextPlayer(){
current++;
roleText.innerHTML="";
nextReveal.classList.add("hidden");
if(current>=players.length)return startDiscussion();
revealName.textContent=players[current];
}

function startDiscussion(){
show("discuss");
timer.textContent=timeLeft;
timerInterval=setInterval(()=>{
timer.textContent=--timeLeft;
if(timeLeft<=0)goVote();
},1000);
}

function goVote(){
clearInterval(timerInterval);
show("vote");
voteTitle.textContent=`Vote ${imposters.length} Imposter(s)`;
voteGrid.innerHTML="";
votes=[];
players.forEach(p=>{
const b=document.createElement("button");
b.textContent=p; b.className="vote";
b.onclick=()=>{
if(votes.includes(p)){
votes=votes.filter(x=>x!==p); b.classList.remove("selected");
}else{
if(votes.length>=imposters.length)return;
votes.push(p); b.classList.add("selected");
}
};
voteGrid.appendChild(b);
});
}

function showResults(){
if(votes.length!==imposters.length)return alert("Select all imposters");
show("results");
resultText.innerHTML=votes.every(v=>imposters.includes(v))
?`✅ CREW WINS<br>${imposters.join(", ")}`
:`❌ IMPOSTERS WIN<br>${imposters.join(", ")}`;
}

function resetGame(){
clearInterval(timerInterval);
show("lobby");
updateImposterInfo();
}
</script>
</body>
</html>
