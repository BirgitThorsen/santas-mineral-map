# santas-mineral-map
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Santa's Mineral Exploration Map</title>
<style>
*{box-sizing:border-box}
body{margin:0;font:14px system-ui,sans-serif;background:#eef6f2;color:#173c36}
header{background:#153e38;color:white;padding:20px}
header h1{font-size:22px;margin:0}
header p{color:#c9e4da;margin:6px 0 0}
.layout{display:grid;grid-template-columns:200px minmax(0,1fr)}
aside{background:white;padding:20px}
aside h2{font-size:16px}
label{display:flex;gap:9px;align-items:center;margin:20px 0;cursor:pointer}
input{accent-color:#b33242}
button{cursor:pointer}
button:focus-visible,input:focus-visible{outline:3px solid #e5ac38;outline-offset:3px}
.map{
 position:relative;height:520px;overflow:hidden;
 background:radial-gradient(ellipse at 50% 0%,#a7e7d0,transparent 60%),
 linear-gradient(145deg,#cce8ed,#e9f3eb 65%,#bcd8cc)
}
.terrain{
 position:absolute;inset:-30%;
 background:repeating-radial-gradient(ellipse at 60% 60%,
 transparent 0 24px,#488e8048 25px 26px,transparent 27px 46px);
 transform:rotate(-17deg);pointer-events:none
}
.snow{
 position:absolute;inset:0;pointer-events:none;
 background-image:radial-gradient(white 2px,transparent 2.5px);
 background-size:27px 34px;
 animation:snowfall 12s linear infinite
}
.aurora{
 position:absolute;top:0;left:12%;width:78%;height:42%;
 background:linear-gradient(105deg,transparent,#32cba788,#b0ffb877,#56c4e566,transparent);
 filter:blur(17px);
 animation:aurora 5s ease-in-out infinite alternate;
 pointer-events:none
}
.herd{position:absolute;inset:0;pointer-events:none}
.deer{
 position:absolute;font-size:25px;line-height:1;
 animation:wander var(--duration) ease-in-out var(--delay) infinite alternate
}
.rudolph{font-size:34px;filter:drop-shadow(0 0 5px red)}
.nose{
 position:absolute;top:49%;left:17%;width:9px;height:9px;
 background:#ff2626;border:2px solid #ffb5a8;border-radius:50%;
 box-shadow:0 0 9px 4px #ff3939;
 animation:blink 1.2s infinite alternate
}
.pin{
 position:absolute;transform:translate(-50%,-50%);
 display:flex;flex-direction:column;align-items:center;
 min-width:76px;min-height:82px;border:0;background:transparent;
 padding:0;color:#21473d
}
.present{font-size:42px;filter:drop-shadow(0 3px 3px #1a524b55)}
.pin:hover .present{transform:scale(1.12)}
.opened .present{font-size:22px}
.elf{
 display:none;position:relative;width:76px;height:105px;
 animation:pop .7s cubic-bezier(.2,1.7,.3,1) both
}
.opened .elf{display:block}
.ears{
 position:absolute;top:43px;left:4px;width:68px;height:20px;
 background:#edb28f;
 clip-path:polygon(0 5%,25% 50%,75% 50%,100% 5%,90% 100%,10% 100%)
}
.hair{
 position:absolute;top:25px;left:14px;width:48px;height:34px;
 background:var(--hair);border-radius:50% 50% 20% 20%
}
.face{
 position:absolute;top:38px;left:15px;width:46px;height:44px;
 background:#f3c49e;border:2px solid #d49c79;
 border-radius:44%;text-align:center
}
.eyes{position:absolute;top:12px;left:10px;font-size:14px;letter-spacing:7px}
.smile{position:absolute;top:26px;left:17px;color:#a74648;font-size:15px}
.glasses{
 position:absolute;top:9px;left:3px;font-size:25px;
 line-height:15px;letter-spacing:-3px;color:#263c40
}
.hat{
 position:absolute;top:0;left:13px;width:52px;height:42px;
 background:#b3313f;
 clip-path:polygon(5% 100%,64% 0,100% 100%);z-index:3
}
.brim{
 position:absolute;top:34px;left:14px;width:51px;height:10px;
 border-radius:8px;background:white;z-index:4
}
.pom{
 position:absolute;top:0;left:42px;width:12px;height:12px;
 border-radius:50%;background:white;z-index:4
}
.coat{
 position:absolute;top:79px;left:14px;width:49px;height:26px;
 background:var(--coat);border-radius:16px 16px 6px 6px
}
.tool{position:absolute;right:-7px;top:72px;font-size:24px}
.alf .hair{display:none}
.kine .hair{
 height:54px;width:64px;left:6px;top:25px;
 background:#f5d66d;border-radius:24px 24px 14px 14px;
 box-shadow:inset 7px 0 #e8b948,inset -7px 0 #ffe69b;
 z-index:0
}
.kine .face{z-index:1}
.kine .hat,.kine .brim,.kine .pom{z-index:3}
.marius .hair{height:22px}
.emily .hair{height:58px;left:9px;width:58px}
.birgit .hair{height:44px;left:9px;width:58px;border-radius:16px}
.name{
 background:white;border-radius:20px;padding:3px 10px;
 font-size:12px;font-weight:800;box-shadow:0 2px 8px #274b4433
}
.legend{
 position:absolute;bottom:8px;left:9px;
 background:#ffffffd9;border-radius:7px;padding:7px 10px;font-size:11px
}
.status{background:#153e38;color:white;text-align:center;padding:14px}
.finale{
 position:absolute;inset:0;z-index:20;background:#103e38ef;
 color:white;display:flex;flex-direction:column;
 align-items:center;justify-content:center;text-align:center;padding:20px;
 animation:pop .65s both
}
.finale h2{font-size:clamp(24px,4.5vw,38px);color:#ffe3a5;max-width:520px}
.finale button,.reset{
 border:0;background:#ffe3a5;color:#174038;
 border-radius:20px;padding:10px 17px;font-weight:750
}
.reset{background:#edf6f1;border:1px solid #b4cec4;margin-top:10px}
[hidden]{display:none!important}
@keyframes pop{
 0%{opacity:0;transform:translateY(35px) scale(.5)}
 70%{opacity:1;transform:translateY(-10px) scale(1.07)}
 100%{opacity:1;transform:translateY(0) scale(1)}
}
@keyframes snowfall{to{background-position:0 170px}}
@keyframes aurora{to{transform:skew(8deg) translateX(28px)}}
@keyframes blink{to{box-shadow:0 0 17px 9px #ff3939}}
@keyframes wander{
 0%{transform:translate(0,0) rotate(-8deg)}
 25%{transform:translate(calc(var(--dx)*.3),calc(var(--dy)*-.5)) rotate(8deg)}
 55%{transform:translate(var(--dx),var(--dy)) rotate(-6deg)}
 80%{transform:translate(calc(var(--dx)*-.3),calc(var(--dy)*.6)) rotate(9deg)}
 100%{transform:translate(calc(var(--dx)*-.7),calc(var(--dy)*-.5)) rotate(-4deg)}
}
@media(max-width:570px){
 .layout{grid-template-columns:1fr}
 aside{display:flex;flex-wrap:wrap;gap:0 14px;padding:10px}
 aside h2{width:100%;margin:0}
 label{margin:8px 0}
 .map{height:440px}
}
@media(prefers-reduced-motion:reduce){
 *,*::before,*::after{animation:none!important;transition:none!important}
}
</style>
</head>
<body>

<header>
<h1>🎄 Santa's Mineral Exploration Map</h1>
<p>Five mysterious Christmas deposits. Discover the elves and explore the layers!</p>
</header>

<div class="layout">
<aside>
<h2>Christmas layers</h2>
<label><input id="snow-toggle" type="checkbox" checked> ❄ Snowfall</label>
<label><input id="aurora-toggle" type="checkbox"> ✨ Northern lights</label>
<label><input id="deer-toggle" type="checkbox"> 🦌 Reindeer husbandry</label>
<p>Open all five presents to reveal the Christmas message.</p>
<button class="reset" id="reset">↻ Reset exploration</button>
</aside>

<section class="map" aria-label="Interactive Christmas map">
<div class="terrain"></div>
<div class="aurora" id="aurora" hidden></div>
<div class="snow" id="snow"></div>
<div class="herd" id="herd" hidden></div>
<div id="pins"></div>

<div class="legend">
✦ Geological Survey of Christmas<br>
Scale 1 : Ho Ho Ho
</div>

<div class="finale" id="finale" hidden>
<div style="font-size:35px">🎄 ✨ 🦌 ✨ 🎄</div>
<small>EXPLORATION COMPLETE · 5/5</small>
<h2>Merry Mine-mas to Our Rock-Solid Team!</h2>
<p>Our greatest discovery is the people we work with. Merry Christmas!</p>
<button id="again">Explore again ↻</button>
</div>
</section>
</div>

<div class="status" id="status" aria-live="polite">
0 of 5 Christmas deposits discovered
</div>

<script>
const people=[
 {n:"Marius",t:"marius",hair:"#342a26",coat:"#28785d",tool:"💻",x:19,y:28},
 {n:"Alf",t:"alf",hair:"#ddd",coat:"#a53742",tool:"⚒️",x:78,y:27},
 {n:"Kine",t:"kine",hair:"#f5d66d",coat:"#317f75",tool:"🖌️",x:49,y:45},
 {n:"Emily",t:"emily",hair:"#302321",coat:"#a64a58",tool:"✨",x:23,y:77},
 {n:"Birgit",t:"birgit",hair:"#8b6046",coat:"#386d9a",tool:"🗺️",x:78,y:76}
];

const pins=document.getElementById("pins");
const status=document.getElementById("status");
const finale=document.getElementById("finale");
let opened=new Set();
let timer;

function draw(){
 pins.replaceChildren();

 people.forEach((p,i)=>{
  const b=document.createElement("button");
  b.type="button";
  b.className="pin "+(opened.has(i)?"opened":"");
  b.style.left=p.x+"%";
  b.style.top=p.y+"%";
  b.style.setProperty("--hair",p.hair);
  b.style.setProperty("--coat",p.coat);
  b.setAttribute("aria-label",opened.has(i)?p.n+" discovered":"Open mystery gift "+(i+1));

  b.innerHTML=`
  <span class="elf ${p.t}">
   <span class="ears"></span>
   <span class="hair"></span>
   <span class="face">
    <span class="eyes">••</span>
    <span class="smile">⌣</span>
    <span class="glasses">${["alf","kine"].includes(p.t)?"◎◎":""}</span>
   </span>
   <span class="hat"></span>
   <span class="pom"></span>
   <span class="brim"></span>
   <span class="coat"></span>
   <span class="tool">${p.tool}</span>
  </span>
  <span class="present">${opened.has(i)?"🎀":"🎁"}</span>
  ${opened.has(i)?`<span class="name">${p.n}!</span>`:""}
  `;

  b.addEventListener("click",()=>{
   if(opened.has(i))return;
   opened.add(i);
   draw();
   status.textContent=p.n+" discovered! "+opened.size+" of 5";
   if(opened.size===5){
    timer=setTimeout(()=>{
     finale.hidden=false;
     status.textContent="All five Christmas elves discovered!";
    },1500);
   }
  });

  pins.appendChild(b);
 });
}

function reset(){
 clearTimeout(timer);
 opened.clear();
 finale.hidden=true;
 status.textContent="0 of 5 Christmas deposits discovered";
 draw();
}

document.getElementById("reset").addEventListener("click",reset);
document.getElementById("again").addEventListener("click",reset);

[
 ["snow-toggle","snow"],
 ["aurora-toggle","aurora"],
 ["deer-toggle","herd"]
].forEach(([toggle,layer])=>{
 document.getElementById(toggle).addEventListener("change",e=>{
  document.getElementById(layer).hidden=!e.target.checked;
 });
});

const herd=document.getElementById("herd");

[
 [9,17],[38,20],[60,14],[88,18],[12,50],
 [36,63],[64,59],[90,52],[9,87],[43,87],
 [61,83],[90,88],[28,12],[72,42],[50,72]
].forEach(([x,y],i)=>{
 const d=document.createElement("span");
 d.className="deer"+(i===7?" rudolph":"");
 d.textContent="🦌";

 if(i===7){
  const nose=document.createElement("span");
  nose.className="nose";
  d.appendChild(nose);
 }

 d.style.left=x+"%";
 d.style.top=y+"%";
 d.style.setProperty("--duration",(5+i%6*1.3)+"s");
 d.style.setProperty("--delay",(-i*.8)+"s");
 d.style.setProperty("--dx",((i%2?1:-1)*(15+i%4*7))+"px");
 d.style.setProperty("--dy",((i%3-1)*19)+"px");

 herd.appendChild(d);
});

draw();
</script>
</body>
</html>
