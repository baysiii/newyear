
<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Шинэ жилийн захиа ❤️</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@400;500;600;700&family=Playfair+Display:wght@500;600&display=swap" rel="stylesheet">

<style>
*{
 box-sizing:border-box;
}

body{
 margin:0;
 min-height:100vh;
 background:
 radial-gradient(ellipse at top,#34425f 0%,#151e33 48%,#070c18 100%);
 display:flex;
 justify-content:center;
 align-items:center;
 padding:35px 0;
 color:white;
 font-family:Georgia,serif;
 overflow-x:hidden;
}

/* ЦАС */

.snow{
 position:fixed;
 top:-20px;
 color:#fff;
 opacity:.8;
 pointer-events:none;
 z-index:0;
 animation:fall linear infinite;
}

@keyframes fall{
 to{
  transform:translateY(110vh) rotate(360deg);
 }
}

/* ҮНДСЭН */

.container{
 position:relative;
 z-index:2;
 width:90%;
 max-width:430px;
 text-align:center;
}

.year{
 color:#e6c77e;
 font-size:12px;
 letter-spacing:5px;
}

h1{
 font-family:'Playfair Display',serif;
 font-size:28px;
 line-height:1.5;
 margin:22px 0 10px;
}

.subtitle{
 color:#c6cedd;
 font-size:13px;
 letter-spacing:1px;
}

/* ДУГТУЙ */

.envelope-area{
 height:245px;
 display:flex;
 align-items:center;
 justify-content:center;
 perspective:1000px;
}

.envelope{
 width:260px;
 height:165px;
 background:#941b32;
 position:relative;
 border-radius:5px;
 cursor:pointer;
 box-shadow:0 18px 45px #0009;
 transition:opacity .8s,transform .8s;
}

.envelope:before{
 content:"";
 position:absolute;
 top:0;
 left:0;
 border-left:130px solid transparent;
 border-right:130px solid transparent;
 border-top:100px solid #c3344b;
 transform-origin:top;
 transition:transform .7s;
 z-index:3;
}

.envelope.open:before{
 transform:rotateX(180deg);
}

.envelope:after{
 content:"";
 position:absolute;
 bottom:0;
 left:0;
 border-left:130px solid transparent;
 border-right:130px solid transparent;
 border-bottom:90px solid #ae263d;
 z-index:2;
}

.seal{
 position:absolute;
 width:55px;
 height:55px;
 top:55px;
 left:102px;
 border-radius:50%;
 background:radial-gradient(circle,#ffe6a7,#bd913e);
 color:#8e1b30;
 display:grid;
 place-items:center;
 font-size:25px;
 z-index:4;
 box-shadow:0 3px 12px #0005;
}

.envelope.gone{
 opacity:0;
 transform:scale(.3) translateY(100px);
 pointer-events:none;
}

.hint{
 color:#e9cf91;
 font-size:14px;
 margin-top:-8px;
 animation:pulse 1.7s infinite;
}

@keyframes pulse{
 50%{opacity:.45;}
}

/* ЗАХИАНЫ ЦААС */

.paper{
 display:none;
 position:relative;
 width:100%;
 background:
 linear-gradient(90deg,#f1e6cd,#fff9eb 12%,#fff9eb 90%,#f1e6cd);
 color:#45352d;
 padding:32px 25px;
 border-radius:3px;
 text-align:left;
 box-shadow:0 15px 50px #0009;
 transform:translateY(100px) scale(.85);
 opacity:0;
 font-family:'Caveat',cursive;
 font-size:23px;
 line-height:1.65;
}

.paper.show{
 display:block;
 animation:paperOpen 1.3s ease forwards;
}

@keyframes paperOpen{
 0%{
  opacity:0;
  transform:translateY(100px) scale(.85);
 }
 100%{
  opacity:1;
  transform:translateY(0) scale(1);
 }
}

.paper:before{
 content:"";
 position:absolute;
 inset:9px;
 border:1px solid #d9c9a8;
 pointer-events:none;
}

.paper h2{
 font-family:'Caveat',cursive;
 color:#a1253b;
 text-align:center;
 font-size:34px;
 font-weight:600;
 margin:0 0 22px;
}

.paper p{
 margin:17px 0;
 font-size:23px;
 font-weight:500;
}

.signature{
 text-align:right;
 color:#9e263c;
 margin-top:25px;
 font-size:25px;
}

/* FOOTER */

footer{
 margin-top:30px;
 color:#aebbd0;
 font-size:11px;
 letter-spacing:2px;
}

@media(max-width:380px){
 .paper{
  padding:27px 20px;
 }
 .paper p{
  font-size:21px;
 }
}
</style>
</head>

<body>

<div class="container">

<div class="year">✦ 2027 • NEW YEAR ✦</div>

<h1>Танд зориулсан<br>нэгэн захиа</h1>

<p class="subtitle">Шинэ жилийн баярын мэнд хүргэе ❤️</p>

<div class="envelope-area" id="envelopeArea">

 <div class="envelope" id="env" onclick="openLetter()">
  <div class="seal">✦</div>
 </div>

</div>

<div class="hint" id="hint">
✉ Дугтуйг нээхийн тулд дараарай
</div>

<div class="paper" id="paper">

<h2>Шинэ жилийн мэнд!</h2>

<p>
Сайн байна уу?
</p>

<p>
Энэхүү захиа очих өдрийн мэнд хүргэе.
</p>

<p>
Ахин нэг шинэ он, шинэ жил нэмэх нэг нас хөгширч ч байна даа гэж.
</p>

<p>
Ардaa үлдээсэн биелүүлж чадаагүй орхисон зүйлсээ энэ шинэ ондоо бүтээж амжилт ерөөл дүүрэн аз жаргалдаа умбасан ашиг орлого арвин байхыг хүсье.
</p>

<p>
Ахин олон жил нэг нэгнийхээ царайг харж нэгэнтээ олон жилийг хамт байхыг хүсэж байна.
</p>

<div class="signature">
❤️ Шинэ жилийн мэнд хүргэе!
</div>

</div>

<footer>
✦ Шинэ он • Шинэ дурсамж • Шинэ эхлэл ✦
</footer>

</div>

<script>

/* ДУГТУЙ НЭЭХ */

function openLetter(){

 const env=document.getElementById("env");
 const hint=document.getElementById("hint");
 const paper=document.getElementById("paper");

 if(env.classList.contains("gone")) return;

 env.classList.add("open");
 hint.style.display="none";

 setTimeout(()=>{
  env.classList.add("gone");

  setTimeout(()=>{
   document.getElementById("envelopeArea").style.display="none";
   paper.classList.add("show");
  },650);

 },650);

}

/* ЦАС */

for(let i=0;i<50;i++){

 let snow=document.createElement("div");

 snow.className="snow";
 snow.textContent="❄";

 snow.style.left=Math.random()*100+"vw";
 snow.style.fontSize=(8+Math.random()*15)+"px";
 snow.style.animationDuration=(6+Math.random()*10)+"s";
 snow.style.animationDelay=(-Math.random()*12)+"s";

 document.body.appendChild(snow);

}

</script>

</body>
</html>
