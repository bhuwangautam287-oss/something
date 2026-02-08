<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Propose Day 💍</title>

<style>

/* ===== Animated Pink Background ===== */
body {
  margin: 0;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Segoe UI', sans-serif;
  overflow: hidden;
  color: white;
  background: linear-gradient(-45deg, #ff9ecb, #ff5fa2, #ffc1e3, #ff6fb5);
  background-size: 400% 400%;
  animation: gradientBG 12s ease infinite;
}

@keyframes gradientBG {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* Floating Hearts */
.heart {
  position: absolute;
  font-size: 20px;
  animation: float 6s linear infinite;
  opacity: 0.9;
}

@keyframes float {
  0% { transform: translateY(100vh) scale(1); }
  100% { transform: translateY(-10vh) scale(1.8); opacity: 0; }
}

/* Firework Particles */
.firework {
  position: absolute;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  animation: explode 1s ease-out forwards;
}

@keyframes explode {
  from { transform: translate(0,0); opacity: 1; }
  to { transform: translate(var(--x), var(--y)); opacity: 0; }
}

/* Card */
.card {
  background: rgba(255,255,255,0.18);
  padding: 40px;
  border-radius: 25px;
  box-shadow: 0 10px 50px rgba(0,0,0,0.4);
  max-width: 420px;
  text-align: center;
  backdrop-filter: blur(15px);
  animation: fadeIn 1.5s ease;
  position: relative;
  z-index: 10;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}

h1 {
  font-size: 2.3em;
  margin-bottom: 10px;
  text-shadow: 0 0 15px rgba(255,255,255,0.9);
}

.nameGlow {
  font-size: 1.4em;
  color: #fff0f6;
  animation: glow 2s ease-in-out infinite alternate;
}

@keyframes glow {
  from { text-shadow: 0 0 10px #fff; }
  to { text-shadow: 0 0 25px #ffb3d9, 0 0 35px #ff80bf; }
}

/* Photo Frame (Your Uploaded Photo) */
.photo {
  width: 150px;
  height: 150px;
  border-radius: 50%;
  border: 5px solid white;
  margin: 15px auto;
  background: url('aayusha.jpeg') center/cover no-repeat;
  box-shadow: 0 0 30px rgba(255,255,255,0.9);
  animation: photoPulse 2s infinite;
}

@keyframes photoPulse {
  0%,100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

.typing {
  font-size: 1.25em;
  min-height: 60px;
  margin-top: 15px;
}

.ring {
  font-size: 55px;
  margin: 15px 0;
  animation: pulse 1.2s infinite;
}

@keyframes pulse {
  0%,100% { transform: scale(1); }
  50% { transform: scale(1.35); }
}

.buttons {
  margin-top: 25px;
  position: relative;
  height: 60px;
}

button {
  padding: 12px 26px;
  font-size: 1em;
  border: none;
  border-radius: 30px;
  cursor: pointer;
  font-weight: bold;
}

.yes {
  background: white;
  color: #ff4d9d;
  margin-right: 20px;
  transition: 0.3s;
}

.yes:hover {
  transform: scale(1.2);
  box-shadow: 0 0 20px white;
}

.no {
  background: #ff4d9d;
  color: white;
  position: absolute;
}

.message {
  margin-top: 25px;
  font-size: 1.2em;
  opacity: 0;
}

.show {
  animation: pop 1s forwards;
}

@keyframes pop {
  from { opacity: 0; transform: scale(0.5); }
  to { opacity: 1; transform: scale(1); }
}

footer {
  margin-top: 25px;
  font-size: 0.9em;
}

</style>
</head>

<body>
     

<!-- Romantic Music -->
<audio autoplay loop>
  <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mp3">
</audio>

<div class="card">
  <h1>Happy Propose Day 💍</h1>

  <div class="photo"></div>

  <div class="nameGlow">My Love, Aayusha ❤️</div>

  <div class="ring">💖</div>

  <div class="typing" id="typingText"></div>

  <div class="buttons">
    <button class="yes" onclick="yesClicked()">YES 💕</button>
    <button class="no" id="noBtn" onmouseover="moveNo()">NO 😜</button>
  </div>

  <div id="msg" class="message">
    You just made my heart smile 💖<br>
    I promise to love you more every single day 🥰<br>
    I will never give up on us ❤️<br>
    Happy Propose Day, My Love 💍
  </div>

  <footer>— Forever Yours, Bhuwan 🌹</footer>
</div>

<script>

/* Typing Effect */
const text = "I love you so much, Aayusha ❤️ Will you be mine forever? 💌";
let i = 0;
function typing(){
  if(i < text.length){
    document.getElementById("typingText").innerHTML += text.charAt(i);
    i++;
    setTimeout(typing, 50);
  }
}
typing();

/* YES CLICK → FIREWORKS */
function yesClicked() {
  document.getElementById("msg").classList.add("show");
  startFireworks();
}

function startFireworks(){
  for(let i=0;i<12;i++){
    createFirework();
  }
}

function createFirework(){
  const x = Math.random() * window.innerWidth;
  const y = Math.random() * window.innerHeight / 2;

  for(let i=0;i<30;i++){
    const particle = document.createElement("div");
    particle.className = "firework";
    particle.style.left = x + "px";
    particle.style.top = y + "px";
    particle.style.background = `hsl(${Math.random()*360},100%,60%)`;
    particle.style.setProperty('--x', (Math.random()*200-100)+"px");
    particle.style.setProperty('--y', (Math.random()*200-100)+"px");
    document.body.appendChild(particle);
    setTimeout(()=>particle.remove(),1000);
  }
}

/* TELEPORT NO BUTTON FAR */
function moveNo() {
  const btn = document.getElementById("noBtn");
  const x = Math.random() * window.innerWidth - window.innerWidth/2;
  const y = Math.random() * window.innerHeight - window.innerHeight/2;
  btn.style.transform = `translate(${x}px, ${y}px)`;
}

/* Floating Hearts */
setInterval(() => {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = "❤️";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = Math.random() * 20 + 15 + "px";
  heart.style.animationDuration = Math.random() * 3 + 4 + "s";
  document.body.appendChild(heart);
  setTimeout(() => heart.remove(), 6000);
}, 300);

</script>

</body>
</html>
