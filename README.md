
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nadia & Anes | Our Little World</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;
 background:radial-gradient(ellipse at top,#401820,#160d12 55%,#080808);
 color:#f7eee7;font-family:Georgia,serif;
 text-align:center;padding:25px 15px;
}
.container{
 max-width:520px;margin:35px auto;
 background:rgba(15,12,14,.88);
 border:1px solid #98704d;
 border-radius:22px;padding:28px 22px;
 box-shadow:0 0 35px #000;
}
h1{color:#d8b77c;font-size:29px}
h2{color:#e3c99e}
p{line-height:1.7;color:#e8d9d0}
.subtitle{color:#c59b8b;font-style:italic}
button,.option{
 width:100%;padding:14px;margin:8px 0;
 border-radius:12px;border:1px solid #856047;
 background:#29171c;color:#f7eee7;
 font-size:16px;cursor:pointer;
 transition:.2s;
}
button:hover,.option:hover{
 background:#593039;border-color:#d8b77c;
}
.option:disabled{cursor:default;opacity:1}
.correct{background:#244331!important;border-color:#8ec69a}
.wrong{background:#54242b!important;border-color:#dc8585}
.gold{color:#d8b77c}
.hidden{display:none}
#progress{
 height:6px;background:#3a2929;border-radius:10px;
 margin:20px 0;overflow:hidden
}
#bar{height:100%;width:0;background:#c5a16c;transition:.3s}
#feedback{font-size:18px;margin:15px}
.note{
 border:1px solid #a98762;padding:22px;
 border-radius:15px;background:#211419;
 margin-top:20px;line-height:1.9;
}
.heart{color:#c68b7d;font-size:24px}
</style>
</head>
<body>
<div class="container">

<div id="start">
 <div class="heart">♥</div>
 <h1>Nadia & Anes</h1>
 <p class="subtitle">A little challenge for two special people.</p>
 <p>10 questions. A little chaos, some memories, and a lot of love.</p>
 <button onclick="startQuiz()">Start our little game ♥</button>
</div>

<div id="quiz" class="hidden">
 <p class="gold" id="number"></p>
 <div id="progress"><div id="bar"></div></div>
 <h2 id="question"></h2>
 <div id="options"></div>
 <p id="feedback"></p>
 <button id="next" class="hidden" onclick="nextQuestion()">Next ♥</button>
</div>

<div id="result" class="hidden">
 <div class="heart">♥</div>
 <h1>You made it!</h1>
 <h2 id="score"></h2>
 <p>Every question was a little piece of our story.</p>
 <button onclick="showNote()">One last thing...</button>
</div>

<div id="loveNote" class="hidden">
 <div class="heart">♥</div>
 <h1>Hey mama...</h1>
 <div class="note">
 Hey mama, I just wanted to say how much I love you.
 You're the best girl I've ever met. You're so pretty,
 gorgeous, and honestly, I can't handle how amazing you are. 🤤💗
 <br><br>
 Nice smile btw 😋💗 I mean lips.
 <br><br>
 <span class="gold">Forever your biggest fan. — Anes</span>
 </div>
 <p class="subtitle">Made with love, just for you. ♥</p>
</div>

</div>

<script>
const questions=[
{
q:"Imagine we get lost in a city together. What happens?",
a:["Google Maps saves us","We explore anyway","We blame each other 😂","Ask a stranger"],
c:3
},
{
q:"Who laughs first during a serious argument?",
a:["Both","Neither","Anes 😂","Nadia 😂"],
c:1
},
{
q:"We get a free trip anywhere. Where are we going?",
a:["Maldives","Italy","Japan","Paris"],
c:1
},
{
q:"What happens when one of us steals the other's food?",
a:["Order more","Steal theirs back","Share everything","Give them a look 👀"],
c:2
},
{
q:"Who sends 20 messages when the other doesn't reply?",
a:["Anes","Neither","Nadia","Both"],
c:3
},
{
q:"A whole day together, no phones. What do we do?",
a:["Go on an adventure","Have cozy talks","Cook together","Play games"],
c:1
},
{
q:"Zombie apocalypse! Who survives?",
a:["Nadia","Anes","We work together","We're doomed 😭"],
c:3
},
{
q:"What fixes a bad day?",
a:["A long hug","A cute message","Food together","Making each other laugh"],
c:1
},
{
q:"What's our duo superpower?",
a:["Stop time","Read minds","Teleport anywhere","Become invisible"],
c:2
},
{
q:"Describe our duo in one word.",
a:["Adorable 💗","Chaotic 😂","Unstoppable ✨","Unforgettable"],
c:3
}
];

let current=0,score=0,answered=false;

function startQuiz(){
 document.getElementById("start").classList.add("hidden");
 document.getElementById("quiz").classList.remove("hidden");
 showQuestion();
}

function showQuestion(){
 answered=false;
 let q=questions[current];
 document.getElementById("number").textContent=
 "QUESTION "+(current+1)+" / 10";
 document.getElementById("bar").style.width=
 (current*10)+"%";
 document.getElementById("question").textContent=q.q;
 document.getElementById("feedback").textContent="";
 document.getElementById("next").classList.add("hidden");

 let box=document.getElementById("options");
 box.innerHTML="";
 q.a.forEach((answer,i)=>{
  let b=document.createElement("button");
  b.className="option";
  b.textContent=answer;
  b.onclick=()=>choose(i,b);
  box.appendChild(b);
 });
}

function choose(i,button){
 if(answered)return;
 answered=true;
 let q=questions[current];
 let buttons=document.querySelectorAll(".option");
 buttons.forEach((b,index)=>{
  b.disabled=true;
  if(index===q.c)b.classList.add("correct");
 });
 if(i===q.c){
  score++;
  document.getElementById("feedback").textContent="✓ Correct! You know us well ♥";
 }else{
  button.classList.add("wrong");
  document.getElementById("feedback").textContent="✗ Not quite! The right answer is highlighted ♥";
 }
 document.getElementById("next").textContent=
 current===9?"See your results ♥":"Next question →";
 document.getElementById("next").classList.remove("hidden");
}

function nextQuestion(){
 current++;
 if(current<10){
  showQuestion();
 }else{
  document.getElementById("quiz").classList.add("hidden");
  document.getElementById("result").classList.remove("hidden");
  document.getElementById("bar").style.width="100%";
  document.getElementById("score").textContent=
  score+" / 10 correct ♥";
 }
}

function showNote(){
 document.getElementById("result").classList.add("hidden");
 document.getElementById("loveNote").classList.remove("hidden");
}
</script>
</body>
</html>
