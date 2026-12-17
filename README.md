
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>13 Months of Us ❤️</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;
 display:grid;place-items:center;
 background:linear-gradient(135deg,#ffcadb,#ff719e,#ffb4c8);
 font-family:Georgia,serif;color:#a12450;
 overflow:hidden;
}
#hearts{position:fixed;inset:0;pointer-events:none}
.heart{
 position:absolute;bottom:-30px;
 animation:float 8s linear infinite;
}
@keyframes float{
 to{transform:translateY(-110vh) rotate(360deg);opacity:0}
}
.card{
 position:relative;z-index:2;
 width:min(92%,430px);padding:35px 25px;
 border-radius:28px;text-align:center;
 background:#fffdf2ed;
 box-shadow:0 15px 50px #9d174440;
}
h1{color:#e33170;font-size:32px}
p{font-size:17px;line-height:1.8}
.emoji{font-size:65px}
button{
 padding:14px 27px;border:0;border-radius:30px;
 background:#ed3977;color:white;font-size:17px;
 cursor:pointer;margin:8px;
}
#letter,#final{display:none}
.small{font-size:13px;color:#c15b7d}
</style>
</head>
<body>
<div id="hearts"></div>

<div class="card" id="home">
 <div class="emoji">💌</div>
 <p class="small">A SPECIAL SURPRISE FOR MY LOVE</p>
 <h1>Happy 13th Month Anniversary, Aidha! ❤️</h1>
 <p>
  13 months of love, laughter, memories and endless happiness.
  And still, you're my favourite person. 🥹
 </p>
 <p>Vansh has something to tell you...</p>
 <button onclick="openLetter()">Open Your Surprise 💗</button>
</div>

<div class="card" id="letter">
 <div class="emoji">🧸💕</div>
 <h1>To My Beautiful Aidha</h1>
 <p>
  Happy 13th Month Anniversary, my love! ❤️
  <br><br>
  Aidha, these 13 months with you have been
  one of the most beautiful parts of my life.
  Thank you for every smile, every little moment,
  every laugh and every memory.
  <br><br>
  I may not be perfect, but one thing I promise:
  I'll always try to make you smile and make you
  feel loved.
  <br><br>
  I don't just want 13 months with you.
  I want countless more months, years and
  beautiful memories together.
  <br><br>
  You're my favourite notification,
  my happiest thought and my sweetest person. 🥹
  <br><br>
  I LOVE YOU SO MUCH, AIDHA! 💋❤️
 </p>
 <h2>Forever Yours, Vansh ❤️</h2>
 <button onclick="celebrate()">One More Surprise 🎁</button>
</div>

<div class="card" id="final">
 <div class="emoji">💑</div>
 <h1>13 Months Down...</h1>
 <h2>Forever To Go! ♾️</h2>
 <p>
  Vansh ❤️ Aidha
  <br><br>
  Our story is my favourite story.
  And I hope it never ends. 💗
 </p>
 <div class="emoji">😘💍🌹</div>
 <h2>Happy Anniversary, Baby!</h2>
</div>

<script>
function openLetter(){
 home.style.display='none';
 letter.style.display='block';
}
function celebrate(){
 letter.style.display='none';
 final.style.display='block';
 for(let i=0;i<100;i++){
  let h=document.createElement('span');
  h.textContent=['❤️','💖','💕','💗','✨','🌹'][Math.floor(Math.random()*6)];
  h.style.cssText=`position:fixed;left:${Math.random()*100}vw;top:${Math.random()*100}vh;font-size:${20+Math.random()*25}px;z-index:5;animation:float 5s linear`;
  document.body.appendChild(h);
  setTimeout(()=>h.remove(),5000);
 }
}
for(let i=0;i<35;i++){
 let h=document.createElement('span');
 h.className='heart';
 h.textContent='❤️';
 h.style.left=Math.random()*100+'%';
 h.style.animationDelay=Math.random()*8+'s';
 h.style.animationDuration=(5+Math.random()*7)+'s';
 document.getElementById('hearts').appendChild(h);
}
</script>
</body>
</html>
