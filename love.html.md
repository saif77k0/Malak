<!DOCTYPE html>  
<html lang="ar">  
<head>  
<meta charset="UTF-8">  
<title>💖 **لملاك**</title>  
  
<link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Reem+Kufi:wght@400;700&display=swap" rel="stylesheet">  
  
<style>  
body{  
  margin:0;  
  font-family:'Reem Kufi',sans-serif;  
  text-align:center;  
  overflow:hidden;  
  background:#ffd1dc;  
}  
  
.page{  
  display:none;  
  height:100vh;  
  padding:30px;  
  color:#fff;  
  opacity:0;  
  transition:opacity 0.8s ease;  
}  
  
.page.active{  
  display:block;  
  opacity:1;  
}  
  
/* **خلفيات** Hello Kitty **ستايل** */  
.bg1{background:linear-gradient(135deg,#ffd1dc,#fff0f5)}  
.bg2{background:linear-gradient(135deg,#ffe4e1,#ffb6c1)}  
.bg3{background:linear-gradient(135deg,#ffc0cb,#ffdee9)}  
.bg4{background:linear-gradient(135deg,#ffafcc,#ffc8dd)}  
.bg5{background:linear-gradient(135deg,#ff5fa2,#ffb3d9)}  
  
.pattern{  
  position:fixed;  
  inset:0;  
  font-size:42px;  
  opacity:0.18;  
  z-index:0;  
  pointer-events:none;  
  line-height:1.8;  
}  
  
/* **صندوق** **النص** */  
.box{  
  position:relative;  
  z-index:1;  
  background:rgba(0,0,0,0.45);  
  padding:30px;  
  border-radius:30px;  
  margin-top:20vh;  
}  
  
/* **اسم** **ملاك** */  
.name{  
  color:#ff2f92;  
  font-family:'Pacifico',cursive;  
  font-size:1.7em;  
  animation:glow 2s infinite alternate;  
}  
  
@keyframes glow{  
  from{text-shadow:0 0 6px #ff69b4}  
  to{text-shadow:0 0 20px #fff}  
}  
  
h1,p{line-height:2}  
  
button{  
  margin-top:25px;  
  padding:12px 35px;  
  font-size:18px;  
  border:none;  
  border-radius:35px;  
  background:linear-gradient(45deg,#ff9acb,#ffc1dc);  
  cursor:pointer;  
}  
  
.signature{  
  margin-top:20px;  
  font-family:'Pacifico',cursive;  
  color:#ffe1ec;  
  font-size:22px;  
}  
  
/* **قلوب** */  
.heart{  
  position:fixed;  
  font-size:26px;  
  animation:float 6s linear infinite;  
}  
  
@keyframes float{  
  0%{bottom:-10px;opacity:1}  
  100%{bottom:100vh;opacity:0}  
}  
</style>  
</head>  
  
<body>  
  
<!-- **نقشة** Hello Kitty -->  
<div class="pattern">  
  🐱🎀💖 🐱🎀💖 🐱🎀💖 🐱🎀💖 <br>  
  🎀🐱💖 🎀🐱💖 🎀🐱💖 🎀🐱💖  
</div>  
  
<!-- **الصفحة** 1 -->  
<div class="page active bg1">  
  <div class="box">  
    <h1>**شكراً** **إنك** **بحياتي** <span class="name">**ملاك**</span> 💖</h1>  
    <button onclick="nextPage()">**التالي**</button>  
  </div>  
</div>  
  
<!-- **الصفحة** 2 -->  
<div class="page bg2">  
  <div class="box">  
    <h1>**انتي** **أحلا** **فراشة** **نورت** **حياتي** **يا** <span class="name">**ملاك**</span> 🦋</h1>  
    <button onclick="nextPage()">**التالي**</button>  
  </div>  
</div>  
  
<!-- **الصفحة** 3 -->  
<div class="page bg3">  
  <div class="box">  
    <h1>**الله** **يكتبنا** **لبعض** **ويوفقنا** **ونكون** **أحسن** **ثنين** **لبعض** **يا** <span class="name">**ملاك**</span> 💍</h1>  
    <button onclick="nextPage()">**التالي**</button>  
  </div>  
</div>  
  
<!-- **الصفحة** 4 -->  
<div class="page bg4">  
  <div class="box">  
    <p>  
      **أنا** **جدًا** **بحبك** **يا** <span class="name">**ملاك**</span> 💘    
      **مبسوط** **معك،** **عايش** **حياة** **حلوة** **معك**    
      **بحبك** **كثير** **يا** **سعادتي** **من** **الدنيا** **كلها**    
      **يا** **ست** **البنات** **ويا** **نور** **عيني**    
      **يخليلي** **ياكي** **وما** **أشوف** **بيكي** **شر**    
      **يا** **أحلا** **دلوعه** **وأميره** **وأموره** **بالدنيا**    
      **بحبك** **يا** **ملوكتي** **القمر** 💘💘💘💘💘  
    </p>  
    <div class="signature">— **سيف** 💖</div>  
    <button onclick="nextPage()">**الأغنية** 🎶</button>  
  </div>  
</div>  
  
<!-- **الصفحة** **الأخيرة** -->  
<div class="page bg5">  
  <div class="box">  
    <h1>**بيني** **وبينك**… 💖</h1>  
  
    <iframe id="yt"  
      width="100%"  
      height="315"  
      src="https://www.youtube.com/embed/XEHb2D4mNzg?autoplay=1&mute=1&playsinline=1"  
      frameborder="0"  
      allow="autoplay; encrypted-media"  
      allowfullscreen>  
    </iframe>  
  
    <br><br>  
    <button onclick="unmute()">**شغّلي** **الصوت** 🎵</button>  
  </div>  
</div>  
  
<script>  
let pages=document.querySelectorAll('.page');  
let index=0;  
  
function nextPage(){  
  pages[index].classList.remove('active');  
  index++;  
  pages[index].classList.add('active');  
}  
  
function unmute(){  
  let iframe=document.getElementById("yt");  
  iframe.src="https://www.youtube.com/embed/XEHb2D4mNzg?autoplay=1&playsinline=1";  
}  
  
/* **قلوب** **متحركة** */  
setInterval(()=>{  
  let h=document.createElement('div');  
  h.className='heart';  
  h.innerHTML=['💖','💘','💗'][Math.floor(Math.random()*3)];  
  h.style.left=Math.random()*100+'vw';  
  h.style.color='#ff69b4';  
  document.body.appendChild(h);  
  setTimeout(()=>h.remove(),6000);  
},300);  
</script>  
  
</body>  
</html>  
  
