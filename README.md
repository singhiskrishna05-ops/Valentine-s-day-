<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>For Priyanshu 💘</title>

<link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">

<style>
body{
  margin:0;
  padding:0;
  text-align:center;
  font-family:'Poppins', sans-serif;
  background:linear-gradient(135deg,#ff9ec4,#ff4f8b);
  overflow:hidden;
  color:white;
}

h1{
  font-size:44px;
  margin-top:70px;
}

p{
  font-size:22px;
  padding:0 25px;
}

button{
  padding:15px 32px;
  font-size:22px;
  border:none;
  border-radius:30px;
  cursor:pointer;
  margin:15px;
  transition:0.3s;
}

#yesBtn{
  background:white;
  color:#ff2e75;
  font-weight:600;
}

#noBtn{
  background:#ff2e75;
  color:white;
}

button:hover{
  transform:scale(1.1);
}

#sleepBox{
  width:70%;
  background:white;
  border-radius:20px;
  margin:25px auto;
  height:20px;
}

#sleepBar{
  height:100%;
  width:80%;
  background:#ff2e75;
  border-radius:20px;
  animation:sleep 3s infinite alternate;
}

@keyframes sleep{
  from{width:40%;}
  to{width:90%;}
}

.heart{
  position:absolute;
  font-size:22px;
  animation:float 6s linear infinite;
  opacity:0.8;
}

@keyframes float{
  0%{transform:translateY(100vh);}
  100%{transform:translateY(-10vh);}
}

canvas{
  position:fixed;
  top:0;
  left:0;
  pointer-events:none;
}
</style>
</head>

<body>

<h1>Priyanshuuu 😴💘</h1>

<p>
You saying “hmko neend nahi aa rha h”<br>
and then sleeping mid-conversation anyway 😂<br><br>

You never deciding what to eat… ever 😭<br><br>

But still… you are my favourite human.
</p>

<div id="sleepBox">
  <div id="sleepBar"></div>
</div>

<p>Sleep level: Extremely dangerous 🚨</p>

<h1 style="font-family:'Pacifico', cursive;">
Will you be my Valentine? 💖
</h1>

<button id="yesBtn" onclick="sayYes()">YES 💕</button>
<button id="noBtn" onclick="sayNo()">No 🙄</button>

<br><br>

<button onclick="playMusic()">🎵 Play Our Song</button>

<!-- Hidden YouTube Player -->
<iframe id="ytplayer"
width="0"
height="0"
src="https://www.youtube.com/embed/8SYPKQMW_2Q?enablejsapi=1&loop=1&playlist=8SYPKQMW_2Q"
frameborder="0"
allow="autoplay">
</iframe>

<canvas id="confetti"></canvas>

<script>

/* MUSIC */
function playMusic(){
  const iframe = document.getElementById("ytplayer");
  iframe.src += "&autoplay=1";
}

/* NO BUTTON */
let noClicks=0;
function sayNo(){
  noClicks++;
  if(noClicks==1) alert("Are you sure? 🤨");
  else if(noClicks==2) alert("Think properly Mr. Can't-Decide 😒");
  else if(noClicks==3) alert("Oye don’t act smart 😑");
  else alert("Bas karo ab 😤 Click YES.");
}

/* YES BUTTON */
function sayYes(){
  startConfetti();

  document.body.innerHTML += `
  <h1 style="margin-top:90px;font-size:46px;">YAYYYYY 💘</h1>
  <p style="font-size:26px;">
  11 months with you…<br><br>

  From our first time at Pirates of Grill 🍽️✨<br>
  To our countless Burger King dates 🍔❤️<br><br>

  From “hmko neend nahi aa rha h”<br>
  To you sleeping mid-convo anyway 😴😂<br><br>

  I’d choose you every single time.<br><br>

  Happy Valentine’s Day, my sleepy baby 💖
  </p>
  `;
}

/* FLOATING HEARTS */
function createHeart(){
  const heart=document.createElement("div");
  heart.classList.add("heart");
  heart.innerHTML="💖";
  heart.style.left=Math.random()*100+"vw";
  heart.style.animationDuration=(3+Math.random()*3)+"s";
  document.body.appendChild(heart);
  setTimeout(()=>heart.remove(),6000);
}
setInterval(createHeart,500);

/* CONFETTI */
const canvas=document.getElementById("confetti");
const ctx=canvas.getContext("2d");
canvas.width=window.innerWidth;
canvas.height=window.innerHeight;
let pieces=[];

function startConfetti(){
  for(let i=0;i<150;i++){
    pieces.push({
      x:Math.random()*canvas.width,
      y:Math.random()*canvas.height-canvas.height,
      r:Math.random()*6+4
    });
  }
  animateConfetti();
}

function animateConfetti(){
  ctx.clearRect(0,0,canvas.width,canvas.height);
  ctx.fillStyle="white";
  pieces.forEach(p=>{
    ctx.beginPath();
    ctx.arc(p.x,p.y,p.r,0,Math.PI*2,true);
    ctx.fill();
  });
  pieces.forEach(p=>{
    p.y+=2;
    if(p.y>canvas.height){p.y=-10;}
  });
  requestAnimationFrame(animateConfetti);
}

</script>

</body>
</html>
