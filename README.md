
  <!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>For Priyanshu 💘</title>
<style>
body{
  margin:0;
  padding:0;
  text-align:center;
  font-family:Arial;
  background:linear-gradient(135deg,#ff9ec4,#ff4f8b);
  color:white;
  overflow:hidden;
}

h1{
  font-size:40px;
  margin-top:80px;
}

p{
  font-size:22px;
  padding:0 20px;
}

button{
  padding:15px 30px;
  font-size:20px;
  border:none;
  border-radius:25px;
  margin:15px;
  cursor:pointer;
}

#yesBtn{
  background:white;
  color:#ff2e75;
}

#noBtn{
  background:#ff2e75;
  color:white;
}

.heart{
  position:absolute;
  font-size:20px;
  animation:float 5s linear infinite;
}

@keyframes float{
  0%{transform:translateY(100vh);}
  100%{transform:translateY(-10vh);}
}
</style>
</head>

<body>

<h1>Priyanshu 😴💘</h1>

<p>
You say “hmko neend nahi aa rha h”<br>
and then sleep mid conversation 😂<br><br>
Will you be my Valentine?
</p>

<button id="yesBtn" onclick="sayYes()">YES 💕</button>
<button id="noBtn" onclick="sayNo()">NO 🙄</button>

<script>

function sayYes(){
  alert("YAYYY 💘 Happy Valentine’s Day sleepy baby 😴💕");
}

function sayNo(){
  alert("Are you sure? 🤨");
}

function createHeart(){
  const heart=document.createElement("div");
  heart.classList.add("heart");
  heart.innerHTML="💖";
  heart.style.left=Math.random()*100+"vw";
  document.body.appendChild(heart);
  setTimeout(()=>heart.remove(),5000);
}

setInterval(createHeart,500);

</script>

</body>
</html>
