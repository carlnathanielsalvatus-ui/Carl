DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Compiled: My CS Journey, Year 1 to OJT</title>
<link rel="preconnect" href="https://carlnathanielsalvatus.com">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=Literata:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#eef2f7;--grid:#d9e1ec;--ink:#14213d;--muted:#52607a;--card:#fbfcfe;--line:#c5d0e0;
  --blue:#2f5bff;--mark:#ffd84d;--on-blue:#fff;
  box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){
  --bg:#0f1626;--grid:#18233a;--ink:#e8eefc;--muted:#9aa8c7;--card:#16203a;--line:#2b3a5c;--blue:#7b9bff;--mark:#ffd84d;--on-blue:#0f1626}}
:root[data-theme="dark"]{--bg:#0f1626;--grid:#18233a;--ink:#e8eefc;--muted:#9aa8c7;--card:#16203a;--line:#2b3a5c;--blue:#7b9bff;--mark:#ffd84d;--on-blue:#0f1626}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background-color:var(--bg);color:var(--ink);font:400 1.08rem/1.7 "Literata",Georgia,serif;
  background-image:linear-gradient(var(--grid) 1px,transparent 1px),linear-gradient(90deg,var(--grid) 1px,transparent 1px);background-size:28px 28px}
.wrap{max-width:860px;margin:0 auto;padding:0 20px}
h1,h2,h3,.ui{font-family:"Bricolage Grotesque","Helvetica Neue",Arial,sans-serif}
header.top{display:flex;justify-content:space-between;align-items:center;padding:22px 0}
.logo{font:800 1.15rem "Bricolage Grotesque",sans-serif;letter-spacing:-.01em}
.logo span{background:var(--mark);color:#14213d;padding:0 6px;border-radius:3px}
#theme{font:500 .9rem "Bricolage Grotesque",sans-serif;background:none;border:1.5px solid var(--line);color:var(--ink);padding:6px 14px;border-radius:99px;cursor:pointer}
#theme:hover{border-color:var(--blue)}
:focus-visible{outline:3px solid var(--blue);outline-offset:3px}
.hero{padding:44px 0 28px}
h1{font-weight:800;font-size:clamp(2.4rem,8vw,4.6rem);line-height:1;letter-spacing:-.035em;margin:0 0 18px;max-width:14ch}
.lede{max-width:56ch;color:var(--muted);margin:0 0 36px}
/* the path: the memorable element */
.path{position:relative;display:flex;justify-content:space-between;margin:10px 0 8px;padding:0 6px}
.path::before{content:"";position:absolute;left:6px;right:6px;top:19px;border-top:3px dashed var(--line)}
.path .fill{position:absolute;left:6px;top:19px;height:3px;background:var(--blue);width:0;transition:width .5s ease}
.node{position:relative;z-index:1;background:none;border:0;cursor:pointer;display:flex;flex-direction:column;align-items:center;gap:8px;color:var(--muted);font:500 .85rem "Bricolage Grotesque",sans-serif;padding:0 2px}
.node i{width:40px;height:40px;border-radius:50%;background:var(--card);border:3px solid var(--line);display:grid;place-items:center;font:700 .95rem "Bricolage Grotesque",sans-serif;font-style:normal;transition:.25s}
.node[aria-pressed="true"]{color:var(--ink)}
.node[aria-pressed="true"] i,.node.done i{background:var(--blue);border-color:var(--blue);color:var(--on-blue)}
.hint{font-size:.9rem;color:var(--muted);margin:14px 0 0}
main{padding:26px 0 60px}
.count{font:500 .95rem "Bricolage Grotesque",sans-serif;color:var(--muted);margin:0 0 14px}
.post{background:var(--card);border:1.5px solid var(--line);border-radius:8px;margin:0 0 16px}
.post>button{all:unset;box-sizing:border-box;display:block;width:100%;padding:20px 22px;cursor:pointer}
.post>button:focus-visible{outline:3px solid var(--blue);outline-offset:-3px;border-radius:8px}
.tag{display:inline-block;font:700 .78rem "Bricolage Grotesque",sans-serif;background:var(--mark);color:#14213d;padding:2px 9px;border-radius:3px;margin-right:8px}
.date{font:500 .85rem "Bricolage Grotesque",sans-serif;color:var(--muted)}
.post h2{font-weight:700;font-size:1.45rem;line-height:1.2;letter-spacing:-.015em;margin:10px 0 6px}
.post .ex{margin:0;color:var(--muted)}
.body{display:none;padding:0 22px 22px;border-top:1.5px dashed var(--line);margin:0 22px;padding:16px 0 4px}
.post.open .body{display:block}
.post.open h2{color:var(--blue)}
.body p{margin:0 0 14px;max-width:62ch}
.body .lesson{border-left:4px solid var(--mark);padding:2px 0 2px 14px;font-style:italic}
.empty{padding:30px;border:1.5px dashed var(--line);border-radius:8px;text-align:center;color:var(--muted)}
footer{border-top:1.5px solid var(--line);padding:26px 0 40px;color:var(--muted);font-size:.95rem}
@media (max-width:560px){.node span{display:none}.node i{width:36px;height:36px}.path::before,.path .fill{top:17px}}
@media (prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <div class="logo">cnds<span>.</span></div>
    <button id="theme" type="button" aria-label="Toggle dark mode">Dark mode</button>
  </header>
 
  <section class="hero">
    <h1>hellow to my journey.</h1>
    <p class="lede">I’m a Computer Science student writing down what actually happened between first year and OJT</p>
    <div class="path" id="path" role="group" aria-label="Filter stories by stage"></div>
    <p class="hint"></p>
  </section>
 
  <main>
    <p class="count" id="count"></p>
    <div id="list"></div>
  </main>
 
  <footer>
    <p>
</div>
 
<script>
var STAGES=[{k:"all",l:"All",n:"★"},{k:"y1",l:"1st year",n:"1"},{k:"y2",l:"2nd year",n:"2"},{k:"y3",l:"3rd year",n:"3"},{k:"y4",l:"4th year",n:"4"},{k:"ojt",l:"OJT",n:"✓"}];
var POSTS=[
{s:"y1",t:"Hello world",d:"2023-2024",
 x:"how semi colon important",
 b:["Discrete Math felt like a different planet from coding. Proofs by induction made no sense until I started writing them out like recursive functions.","Study groups saved me. Explaining a proof to someone else showed me exactly where my understanding had holes."],
 l:"If you can’t explain it simply, you haven’t learned it yet."},
{s:"y2",t:"Data structures",d:"2024-2025",
 x:"organizing and storing data .",
 b:["For weeks I treated pointers as a mystery. What changed everything was drawing every node and arrow by hand before writing a single line.","Once I could trace a linked list and a binary tree on paper, the code almost wrote itself."],
 l:"Draw first, code second."},
{s:"y3",t:"building a website",d:"2025-2026",
 x:"A simple restaurant website.",
 b:["I built a web app with a database, a login system, and a basic API. Half of it was copied from tutorials, and then I broke it on purpose to see how it worked.","Deploying it for a real user, my own professor, was the moment programming stopped feeling like homework."],

 l:"Ship something small to a real person as early as you can."},
{s:"y4",t:"Thesis topic",d:"2026",
 x:"we build a application of online booking of work.",
 b:["I wasted a month chasing ideas that sounded impressive. Then I looked at problems around me: slow queues at our campus clinic, paper forms, repeated manual work.","A boring, real problem turned out to be a much better thesis than a flashy one."],

 l:"Start with a real problem, not a cool technology."},
{s:"ojt",t:"training on work industry",d:"2026",
 x:"on how to proper communicate other.",
 b:["My first task was to read code, not write it. The project had years of history, odd naming, and tests that sometimes failed for no reason.","I asked questions, took notes, and by Friday I fixed my first small bug. My mentor’s only comment was “nice, next one.” I was thrilled."],
  l:"Asking a good question early saves hours of silent struggle."},
];
var cur="all",listEl=document.getElementById("list"),pathEl=document.getElementById("path"),countEl=document.getElementById("count");
 
function renderPath(){
  var idx=STAGES.findIndex(function(s){return s.k===cur});
  var pct=idx<=0?0:(idx/(STAGES.length-1))*100;
  pathEl.innerHTML='<div class="fill" style="width:calc('+pct+'% - 12px)"></div>';
  STAGES.forEach(function(s,i){
    var b=document.createElement("button");
    b.type="button";b.className="node"+(i<idx?" done":"");
    b.setAttribute("aria-pressed",s.k===cur);
    b.innerHTML="<i>"+s.n+"</i><span>"+s.l+"</span>";
    b.setAttribute("aria-label",s.l);
    b.onclick=function(){cur=s.k;renderPath();renderPosts()};
    pathEl.appendChild(b);
  });
}
function renderPosts(){
  var items=POSTS.filter(function(p){return cur==="all"||p.s===cur});
  var label=STAGES.find(function(s){return s.k===cur}).l;
  countEl.textContent=items.length+(items.length===1?" story":" stories")+(cur==="all"?"":" from "+label);
  listEl.innerHTML="";
  if(!items.length){listEl.innerHTML='<div class="empty">No stories here yet. Check back soon.</div>';return}
  items.forEach(function(p,i){
    var st=STAGES.find(function(s){return s.k===p.s}).l;
    var a=document.createElement("article");a.className="post";
    a.innerHTML='<button type="button" aria-expanded="false"><span class="tag">'+st+'</span><span class="date">'+p.d+'</span><h2>'+p.t+'</h2><p class="ex">'+p.x+'</p></button>'+
      '<div class="body">'+p.b.map(function(t){return"<p>"+t+"</p>"}).join("")+'<p class="lesson">'+p.l+'</p></div>';
    var btn=a.querySelector("button");
    btn.onclick=function(){var o=a.classList.toggle("open");btn.setAttribute("aria-expanded",o)};
    listEl.appendChild(a);
  });
}
var themeBtn=document.getElementById("theme");
function applyTheme(t){document.documentElement.setAttribute("data-theme",t);themeBtn.textContent=t==="dark"?"Light mode":"Dark mode"}
var dark=window.matchMedia&&window.matchMedia("(prefers-color-scheme: dark)").matches;
applyTheme(dark?"dark":"light");
themeBtn.onclick=function(){applyTheme(document.documentElement.getAttribute("data-theme")==="dark"?"light":"dark")};
renderPath();renderPosts();
</script>
</body>
</html>
