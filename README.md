<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Nexus Systems — Nexus Labs</title>
<link href="https://fonts.googleapis.com/css2?family=Anton&family=Inter:wght@300;400;600&family=JetBrains+Mono:wght@400;700&family=Orbitron:wght@700&display=swap" rel="stylesheet">
<style>
:root{--bg:#060608;--lime:#D4FF00;--bone:#ECECE6;--mut:#888890}
*{box-sizing:border-box}
html,body{margin:0;background:var(--bg);color:var(--bone);font-family:Inter,sans-serif;overflow-x:hidden;min-height:100%}
body{min-height:100vh;background-image:linear-gradient(90deg,rgba(255,255,255,.025) 1px,transparent 1px),linear-gradient(rgba(255,255,255,.025) 1px,transparent 1px);background-size:96px 96px}
body:before{content:"";position:fixed;inset:10px;border:1px solid rgba(255,255,255,.07);pointer-events:none;z-index:5}
#bg{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none}
.mono{font-family:'JetBrains Mono',monospace;text-transform:uppercase;letter-spacing:.14em}
button{font:inherit;color:inherit;cursor:pointer;background:none;border:0}
.glass{background:rgba(255,255,255,.05);backdrop-filter:blur(20px) saturate(160%);-webkit-backdrop-filter:blur(20px) saturate(160%);border:1px solid rgba(255,255,255,.14);box-shadow:inset 0 1px 0 rgba(255,255,255,.14)}
/* header */
header{position:fixed;top:0;left:0;right:0;z-index:20;display:flex;align-items:center;justify-content:space-between;gap:14px;padding:26px 270px 26px 36px;flex-wrap:wrap;pointer-events:none}header>*{pointer-events:auto}
.brand{font-family:Orbitron,sans-serif;font-weight:700;letter-spacing:.14em;font-size:18px;color:var(--bone);text-decoration:none}
.mod{font-size:10px;color:var(--mut);line-height:1.4}
.tabs{display:flex;padding:4px;border-radius:99px}
.tabs button{padding:7px 14px;border-radius:99px;font-size:11px;color:rgba(255,255,255,.55);display:flex;gap:8px;align-items:center}
.tabs button.on{color:#F4EAD8;background:rgba(255,224,178,.07);border:1px solid rgba(242,198,140,.55);box-shadow:0 0 16px rgba(242,198,140,.18)}
.tabs i{width:6px;height:6px;border-radius:50%;background:transparent}.tabs .on i{background:var(--lime);box-shadow:0 0 8px var(--lime)}
.search{display:flex;align-items:center;gap:10px;padding:9px 16px;border-radius:99px;width:min(380px,100%)}
.search input{flex:1;min-width:0;background:none;border:0;outline:0;color:#fff;font:13px Inter,sans-serif}
.search input::placeholder{color:rgba(255,255,255,.45)}
.right{position:fixed;top:22px;right:34px;z-index:30;display:flex;align-items:center;gap:14px}
.menu{color:var(--lime);font-size:12px;padding:11px 18px;border-radius:99px;border:1px solid rgba(212,255,0,.55);background:rgba(212,255,0,.06);box-shadow:0 0 18px rgba(212,255,0,.12)}.menu:hover{background:var(--lime);color:#000}
.avatar{width:44px;height:44px;border-radius:50%;display:grid;place-items:center;position:relative}
.avatar b{position:absolute;top:1px;right:1px;width:9px;height:9px;border-radius:50%;background:var(--lime);border:1px solid #000}
/* views */
.view{position:relative;z-index:10;min-height:100vh;padding:120px 36px 40px;display:none;flex-direction:column;justify-content:space-between}
body:not(.auth) #home{display:flex}body.auth #authv{display:flex}
h1.big{font-family:Anton,sans-serif;font-weight:400;text-transform:uppercase;line-height:.88;letter-spacing:-.015em;font-size:clamp(4.2rem,10.5vw,9.2rem);margin:0}
h1.big i{display:inline-block;width:.17em;height:.17em;border-radius:50%;background:var(--lime);margin-left:8px;box-shadow:0 0 24px rgba(212,255,0,.65)}
.tag{font-size:12px;color:rgba(255,255,255,.65);line-height:1.7;margin-top:22px;max-width:340px}
.callout{position:absolute;right:48%;top:34%;font-size:10px;line-height:1.5;color:rgba(255,255,255,.75)}
.callout u{display:block;width:140px;height:1px;background:rgba(255,255,255,.3);margin-top:8px;text-decoration:none}
.ruler{position:fixed;right:24px;top:50%;transform:translateY(-50%);z-index:20;text-align:right;font-size:10px;color:#fff;pointer-events:none}
.ruler i{display:block;width:9px;height:1px;background:rgba(255,255,255,.25);margin:9px 0 9px auto}
.ruler span:after{content:"";display:inline-block;width:14px;height:2px;background:var(--lime);vertical-align:middle;margin-left:8px;box-shadow:0 0 8px var(--lime)}
/* footer widgets */
.foot{display:flex;flex-wrap:wrap;align-items:flex-end;justify-content:space-between;gap:24px}
.wid{display:flex;flex-wrap:wrap;align-items:flex-end;gap:26px}
.lab{font-size:10px;color:var(--lime);display:flex;gap:6px;align-items:center}.lab:before{content:"";width:6px;height:6px;border-radius:50%;background:var(--lime)}
.log{width:190px;font-size:11px;line-height:1.45;letter-spacing:.06em}
.log a{color:var(--lime);font-size:10px;cursor:pointer}
.wave{margin-top:12px;height:40px;border:1px solid rgba(255,255,255,.15);background:repeating-linear-gradient(-38deg,#16161a 0 6px,#8c8c96 12px,#e4e4ec 15px,#3b3b42 20px,#121215 28px)}
#radar{width:122px;height:122px;background:var(--lime);display:block;cursor:pointer;box-shadow:0 0 30px rgba(212,255,0,.16)}
.stat{min-width:170px}.stat small{font-size:10px;color:rgba(255,255,255,.6);display:block;margin-top:6px}
.stat strong{font-weight:400;font-size:34px;display:block;margin:2px 0 6px}
#wf{width:175px;height:28px;display:block}
.copy{font-size:10px;color:rgba(255,255,255,.45);line-height:1.5}
#obs{color:var(--lime);font-size:13px;padding:6px 12px;border:1px solid transparent}#obs:hover,#obs.on{background:var(--lime);color:#000}
/* archive */
#archive{position:relative;z-index:10;padding:60px 36px;border-top:1px solid rgba(255,255,255,.08);max-width:1280px;margin:0 auto}
body.auth #archive{display:none}
#archive h2{font-family:Anton,sans-serif;font-weight:400;font-size:46px;text-transform:uppercase;margin:6px 0 24px}
#cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:18px}
.card{border:1px solid rgba(255,255,255,.1);background:rgba(255,255,255,.03);border-radius:12px;padding:18px;font-size:12px;color:rgba(255,255,255,.6);line-height:1.5}
.card:hover{border-color:rgba(212,255,0,.6)}.card h3{font:700 12px 'JetBrains Mono',monospace;color:var(--bone);letter-spacing:.06em;margin:10px 0 8px;text-transform:uppercase}
.card .m{display:flex;justify-content:space-between;font:10px 'JetBrains Mono',monospace;color:var(--lime)}
.none{color:var(--mut);font-size:13px}
/* auth */
#authv{justify-content:center}
.panel{width:min(420px,100%);padding:30px 28px;border-radius:22px}
.panel h1{margin-bottom:10px}
.panel p{color:var(--mut);font-size:14px;margin:0 0 6px}
label{display:block;font-size:11px;color:var(--mut);margin:16px 0 6px}
.panel input{width:100%;padding:13px 16px;border-radius:99px;border:1px solid rgba(255,255,255,.16);background:rgba(255,255,255,.04);color:#fff;font:16px Inter,sans-serif}
.panel input:focus{outline:2px solid var(--lime);outline-offset:1px}
.go{width:100%;margin-top:24px;padding:14px;border-radius:99px;background:var(--lime);color:#000;font-size:12px;font-weight:700}
.go:disabled{opacity:.5}
#err{min-height:20px;margin-top:14px;font-size:14px;color:#ff6b6b}
.alt{margin-top:14px;font-size:14px;color:var(--mut);text-align:center}.alt a{color:var(--lime);cursor:pointer}
/* drawer + toast */
#drawer{position:fixed;inset:0;z-index:40;display:none;justify-content:flex-end;background:rgba(4,4,6,.78);backdrop-filter:blur(14px)}
#drawer.open{display:flex}
#drawer div{width:min(400px,100%);height:100%;background:#09090D;border-left:1px solid rgba(255,255,255,.12);padding:34px;display:flex;flex-direction:column;gap:20px}
#drawer a,#drawer button.item{font-family:Anton,sans-serif;font-size:30px;color:var(--bone);text-decoration:none;text-align:left;border-bottom:1px solid rgba(255,255,255,.06);padding-bottom:10px;cursor:pointer}
#drawer a:hover,#drawer .item:hover{color:var(--lime)}
#toast{position:fixed;bottom:26px;left:50%;transform:translate(-50%,12px);opacity:0;transition:.3s;z-index:50;padding:9px 18px;border-radius:99px;font-size:11px;pointer-events:none}
#toast.show{opacity:1;transform:translate(-50%,0)}
@media(max-width:900px){header{position:absolute;padding:18px;justify-content:space-between;flex-wrap:wrap;gap:12px}.brand{flex:0 0 100%;margin-top:10px;font-size:16px}.tabs{margin-top:10px;flex:0 0 auto}.tabs button{padding:6px 11px;font-size:10px}.search{margin-top:10px!important;flex:1 1 0;min-width:0;width:auto;padding:8px 14px}.search .mono{display:none}.right{top:14px;right:14px;gap:10px}.view{padding:160px 18px 30px}.mod,.ruler,.callout{display:none}#archive{padding:50px 18px}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style></head>
<body>
<canvas id="bg"></canvas>
<header>
  <a class="brand" href="#">NEXUS LABS</a>
  <div class="mod mono">Research module<br><span id="mod">002</span></div>
  <div class="tabs glass mono">
    <button id="t-latest" class="on" onclick="feed('latest')"><i></i>Latest</button>
    <button id="t-popular" onclick="feed('popular')"><i></i>Popular</button>
  </div>
  <label class="search glass" style="margin:0">
    <svg width="15" height="15" fill="none" stroke="#aaa" stroke-width="2" viewBox="0 0 24 24"><circle cx="11" cy="11" r="7.5"/><path d="M20 20l-3.8-3.8"/></svg>
    <input id="q" type="search" placeholder="Search anomalies, modules or logs..." aria-label="Search logs">
    <span class="mono" style="font-size:10px;color:#777">⌘K</span>
  </label>
  <div class="right">
    <button class="menu mono" onclick="drawer(true)">Menu +</button>
    <button class="avatar glass" onclick="profile()" aria-label="Account"><svg width="17" height="17" fill="none" stroke="#ddd" stroke-width="1.75" viewBox="0 0 24 24"><circle cx="12" cy="8.5" r="3.5"/><path d="M5.5 19.5c1.4-3.2 4-4.5 6.5-4.5s5.1 1.3 6.5 4.5"/></svg><b></b></button>
  </div>
</header>

<section id="home" class="view">
  <div>
    <h1 class="big">Nexus<br>Systems<i></i></h1>
    <p class="tag mono">Exploring the unseen forces<br>shaping our universe.</p>
  </div>
  <div class="callout mono"><span id="c1">Object: NX-01 //</span><br><span id="c2" style="color:rgba(255,255,255,.6)">Cognitive anomaly</span><u></u></div>
  <div class="foot">
    <div class="wid">
      <div class="log"><div class="lab mono" id="badge">Latest log</div>
        <p class="mono" id="head" style="margin:8px 0 6px;font-size:11px">Quantum signature detected near IC 1101</p>
        <a class="mono" onclick="scrollTo({top:innerHeight,behavior:'smooth'})">View log ↗</a><div class="wave"></div></div>
      <canvas id="radar" onclick="burst=1" title="Ping radar"></canvas>
      <div class="stat"><div class="lab mono">Current status</div><small class="mono">Cosmic sync strength</small><strong id="sync">94%</strong><canvas id="wf"></canvas></div>
    </div>
    <div style="display:flex;gap:34px;align-items:flex-end"><div class="copy mono">© 2026 Nexus Labs<br>All rights reserved</div><button id="obs" class="mono" onclick="observe()">[Observe]</button></div>
  </div>
</section>

<section id="authv" class="view">
  <form id="f" class="panel glass" novalidate>
    <h1 class="big" id="at" style="font-size:clamp(3.4rem,9vw,5rem)">Sign in<i></i></h1>
    <p id="as">Access your research module.</p>
    <div id="nw" hidden><label for="n" class="mono">Name</label><input id="n" autocomplete="name"></div>
    <label for="e" class="mono">Email</label><input id="e" type="email" autocomplete="email">
    <label for="p" class="mono">Password</label><input id="p" type="password" autocomplete="current-password">
    <div id="err" role="alert"></div>
    <button class="go mono" id="sb" type="submit">Sign in</button>
    <p class="alt" id="alt"></p>
  </form>
</section>

<section id="archive">
  <div class="lab mono" id="alabel">Telemetry archive // latest transmissions</div>
  <h2>Active anomaly logs</h2>
  <div id="cards"></div>
</section>

<div class="ruler mono"><i></i><i></i><i></i><span id="rul">001</span><i></i><i></i><i></i></div>
<div id="drawer" onclick="drawer(false)"><div onclick="event.stopPropagation()">
  <button class="mono" style="color:var(--lime);align-self:flex-end;font-size:12px" onclick="drawer(false)">[Close ×]</button>
  <p class="mono" id="who" style="font-size:11px;color:var(--mut);margin:0"></p>
  <a href="#" onclick="drawer(false)">Observatory</a>
  <a href="#archive-top" onclick="drawer(false);scrollTo({top:innerHeight,behavior:'smooth'});return false">Anomaly archive</a>
  <a href="#login" id="m-in" onclick="drawer(false)">Sign in</a>
  <a href="#signup" id="m-up" onclick="drawer(false)">Sign up</a>
  <button class="item" id="m-out" onclick="NX.logout()">Sign out</button>
</div></div>
<div id="toast" class="glass mono"></div>

<script>
/* ---------- data ---------- */
const DATA={latest:{mod:'002',badge:'Latest log',head:'Quantum signature detected near IC 1101',sync:'94%',c1:'Object: NX-01 //',c2:'Cognitive anomaly',rul:'001',label:'latest',logs:[
['NX-01','04M AGO','Quantum signature detected near IC 1101','94%','Prismatic plasma trail measured at 14.2 TeV coherence with zero gravitational drag.'],
['NX-02','19M AGO','Chromatic flame dispersion in vacuum chamber','89%','Multi-wavelength photonic cascade streaming from the dark-matter core.'],
['NX-03','42M AGO','Sub-harmonic phase shift in orbital ring 04','91%','Laser interferometry detected micro-lensing across the containment perimeter.'],
['NX-04','01H AGO','Dark silhouette telemetry synchronization','96%','Luminous droplets suspended along the boundary layer of subject NX-01.']]},
popular:{mod:'004',badge:'Popular log',head:'Prismatic ascension event in sector 09',sync:'99%',c1:'Object: NX-07 //',c2:'Singularity wake',rul:'007',label:'popular',logs:[
['NX-07','14.8K VIEWS','Prismatic ascension event in sector 09','99%','Peak resonance across all seven chromatic emission bands at once.'],
['NX-09','11.2K VIEWS','Zero-point photon drip phenomenon','97%','High-speed capture of luminous beads cascading down the silhouette.'],
['NX-12','9.4K VIEWS','IC 1101 halo gravitational echo','92%','Echo pulse returned 0.004 seconds before transmission.'],
['NX-15','8.1K VIEWS','Neural interface resonance benchmark','95%','Direct cognitive telemetry bridge established with module 002.']]}};
let mode='latest',obsOn=false,burst=0;
const $=id=>document.getElementById(id);
function toast(t){const e=$('toast');e.textContent=t;e.classList.add('show');clearTimeout(toast.t);toast.t=setTimeout(()=>e.classList.remove('show'),2200)}
function esc(s){return s.replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]))}
function feed(m){mode=m;const d=DATA[m];
 ['latest','popular'].forEach(k=>$('t-'+k).classList.toggle('on',k===m));
 $('mod').textContent=d.mod;$('badge').textContent=d.badge;$('head').textContent=d.head;$('sync').textContent=d.sync;
 $('c1').textContent=d.c1;$('c2').textContent=d.c2;$('rul').textContent=d.rul;
 $('alabel').textContent='Telemetry archive // '+d.label+' transmissions';
 cards();burst=1;toast('Switched to '+d.label+' feed')}
function cards(){const q=$('q').value.trim().toLowerCase();
 const all=[...DATA[mode].logs];
 const list=q?[...DATA.latest.logs,...DATA.popular.logs].filter(l=>l.join(' ').toLowerCase().includes(q)):all;
 $('cards').innerHTML=list.length?list.map(l=>`<article class="card"><div class="m"><span>${l[1]}</span><span style="color:#777">${l[0]}</span></div><h3>${esc(l[2])}</h3><p style="margin:0">${esc(l[4])}</p><div class="m" style="margin-top:14px;padding-top:10px;border-top:1px solid rgba(255,255,255,.07)"><span style="color:#777">NODE ${l[0]}</span><span>SYNC ${l[3]}</span></div></article>`).join(''):'<p class="none">No logs match your search. Try NX-01 or IC 1101.</p>'}
$('q').addEventListener('input',()=>{cards();if($('q').value)scrollTo({top:innerHeight,behavior:'smooth'})});
addEventListener('keydown',e=>{if((e.metaKey||e.ctrlKey)&&e.key.toLowerCase()==='k'){e.preventDefault();$('q').focus()}if(e.key==='Escape')drawer(false)});
function observe(){obsOn=!obsOn;$('obs').classList.toggle('on',obsOn);$('obs').textContent=obsOn?'[Observing ●]':'[Observe]';burst=1.2;toast(obsOn?'Deep observation mode on':'Standard telemetry')}
function drawer(o){$('drawer').classList.toggle('open',o)}

/* ---------- auth (demo: accounts stay in this browser) ---------- */
const NX=(()=>{const U='nx_users',S='nx_session';
 const rd=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d}catch{return d}};
 const wr=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch{}};
 async function hash(t){if(!(window.crypto&&crypto.subtle))return btoa(unescape(encodeURIComponent(t)));
  const b=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(t));return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')}
 return{user:()=>rd(S,null),
  async signup(n,e,p){e=e.trim().toLowerCase();if(!n.trim())throw Error('Enter your name.');
   if(!/^\S+@\S+\.\S+$/.test(e))throw Error('Enter a valid email address.');
   if(p.length<8)throw Error('Password must be at least 8 characters.');
   const u=rd(U,{});if(u[e])throw Error('That email already has an account. Sign in instead.');
   u[e]={name:n.trim(),pass:await hash(p)};wr(U,u);wr(S,{name:u[e].name,email:e})},
  async login(e,p){e=e.trim().toLowerCase();const u=rd(U,{})[e];
   if(!u||u.pass!==await hash(p))throw Error('Email or password is incorrect.');wr(S,{name:u.name,email:e})},
  logout(){try{localStorage.removeItem(S)}catch{}drawer(false);toast('Signed out');location.hash='#login';ui()}}})();

let authMode='login';
function ui(){const u=NX.user();
 $('who').textContent=u?'Signed in as '+u.name:'Not signed in';
 $('m-in').style.display=$('m-up').style.display=u?'none':'';$('m-out').style.display=u?'':'none'}
function profile(){NX.user()?drawer(true):location.hash='#login'}
function route(){const h=location.hash,u=NX.user();
 if(u&&(h==='#login'||h==='#signup')){location.hash='';return}
 const a=h==='#login'||h==='#signup';document.body.classList.toggle('auth',a);
 if(a){authMode=h.slice(1);const s=authMode==='signup';
  $('at').innerHTML=(s?'Sign up':'Sign in')+'<i></i>';
  $('as').textContent=s?'Create an account to join the research module.':'Access your research module.';
  $('nw').hidden=!s;$('sb').textContent=s?'Create account':'Sign in';
  $('p').autocomplete=s?'new-password':'current-password';
  $('alt').innerHTML=s?'Already registered? <a href="#login">Sign in</a>':'New here? <a href="#signup">Create an account</a>';
  $('err').textContent='';burst=1;scrollTo(0,0)}
 ui()}
$('f').addEventListener('submit',async ev=>{ev.preventDefault();$('err').textContent='';$('sb').disabled=true;
 try{authMode==='signup'?await NX.signup($('n').value,$('e').value,$('p').value):await NX.login($('e').value,$('p').value);
  $('f').reset();toast('Welcome, '+NX.user().name);location.hash=''}
 catch(x){$('err').textContent=x.message}$('sb').disabled=false});
addEventListener('hashchange',route);

/* ---------- main canvas: prismatic figure, rings, laser ---------- */
const cv=$('bg'),c=cv.getContext('2d');let W,H,dpr;
const hues=[185,275,325,42,145,210,15,295];
const strands=Array.from({length:60},(_,i)=>({x:(Math.random()-.5)*150,w:4+Math.random()*14,sp:.8+Math.random()*1.4,ph:Math.random()*6.3,am:4+Math.random()*10,h:hues[i%8],a:.14+Math.random()*.22}));
const drips=Array.from({length:130},()=>({x:(Math.random()-.5)*145,y:-60+Math.random()*340,v:.35+Math.random()*.95,s:.8+Math.random()*1.9,h:hues[Math.random()*8|0],t:Math.random()*6.3}));
const mouse={x:.5,y:.5,tx:.5,ty:.5};
addEventListener('mousemove',e=>{mouse.tx=e.clientX/innerWidth;mouse.ty=e.clientY/innerHeight});
function size(){dpr=Math.min(devicePixelRatio||1,2);W=cv.clientWidth;H=cv.clientHeight;cv.width=W*dpr;cv.height=H*dpr;c.setTransform(dpr,0,0,dpr,0,0)}
addEventListener('resize',size);
function body(x,y,s){c.beginPath();c.arc(x,y-155*s,22*s,Math.PI,0);c.lineTo(x+24*s,y-128*s);c.quadraticCurveTo(x+62*s,y-120*s,x+68*s,y-75*s);
 c.lineTo(x+76*s,y+12*s);c.quadraticCurveTo(x+72*s,y+28*s,x+60*s,y+22*s);c.lineTo(x+46*s,y-45*s);c.lineTo(x+40*s,y+35*s);
 c.lineTo(x+34*s,y+175*s);c.quadraticCurveTo(x+22*s,y+190*s,x+10*s,y+182*s);c.lineTo(x+4*s,y+62*s);c.lineTo(x-5*s,y+62*s);
 c.lineTo(x-12*s,y+188*s);c.quadraticCurveTo(x-25*s,y+195*s,x-34*s,y+178*s);c.lineTo(x-40*s,y+35*s);c.lineTo(x-46*s,y-45*s);
 c.lineTo(x-60*s,y+20*s);c.quadraticCurveTo(x-72*s,y+25*s,x-75*s,y+8*s);c.lineTo(x-66*s,y-75*s);c.quadraticCurveTo(x-60*s,y-120*s,x-24*s,y-128*s);c.closePath()}
function scene(ms){const t=ms*.001;mouse.x+=(mouse.tx-mouse.x)*.06;mouse.y+=(mouse.ty-mouse.y)*.06;burst*=.96;
 c.clearRect(0,0,W,H);const desk=W>=900;
 const ax=(desk?W*.7:W*.5)+(mouse.x-.5)*26,ay=(desk?H*.52:H*.6)+(mouse.y-.5)*18,s=desk?Math.min(W/1380,1.12)*1.1:.7;
 c.globalAlpha=desk?1:.55;
 const g=c.createRadialGradient(ax,ay-50*s,10,ax,ay,340*s);g.addColorStop(0,`rgba(195,140,255,${.12+burst*.12})`);g.addColorStop(.45,'rgba(65,210,220,.04)');g.addColorStop(1,'rgba(6,6,8,0)');
 c.fillStyle=g;c.fillRect(0,0,W,H);
 c.save();c.translate(ax,ay-10*s);c.save();c.rotate(t*.05);c.setLineDash([2,4]);c.beginPath();c.arc(0,0,215*s,0,6.283);c.strokeStyle='rgba(212,255,0,.24)';c.stroke();c.restore();
 c.beginPath();c.arc(0,0,162*s,0,6.283);c.strokeStyle='rgba(255,255,255,.08)';c.stroke();
 c.beginPath();c.moveTo(-360*s,0);c.lineTo(270*s,0);c.moveTo(-185*s,-180*s);c.lineTo(-185*s,195*s);c.strokeStyle='rgba(255,255,255,.06)';c.stroke();
 c.beginPath();c.arc(215*s,0,3.2,0,6.283);c.fillStyle='#fff';c.fill();c.restore();
 c.save();c.globalCompositeOperation='screen';const boost=obsOn?1.35:1+burst*.5;
 strands.forEach(o=>{const sx=ax+o.x*s,by=ay+Math.abs(o.x)*.35*s,ty=ay-(Math.abs(o.x)<35?210:135)*s-H*.34,hs=(o.h+t*28)%360;
  const gr=c.createLinearGradient(sx,by,sx,ty);gr.addColorStop(0,`hsla(${hs},95%,65%,0)`);gr.addColorStop(.28,`hsla(${hs},95%,68%,${o.a*boost})`);
  gr.addColorStop(.55,`hsla(${(hs+55)%360},92%,62%,${o.a*1.15*boost})`);gr.addColorStop(.85,`hsla(${(hs+120)%360},85%,55%,${o.a*.55})`);gr.addColorStop(1,'rgba(0,0,0,0)');
  c.beginPath();c.moveTo(sx-o.w*s,by);
  for(let k=0;k<=10;k++){const p=k/10,y=by+(ty-by)*p,w=Math.sin(p*5-t*o.sp*2.5+o.ph)*o.am*s*(.4+p*.8);c.lineTo(sx+w-o.w*s*(1-p*.25),y)}
  for(let k=10;k>=0;k--){const p=k/10,y=by+(ty-by)*p,w=Math.sin(p*5-t*o.sp*2.5+o.ph)*o.am*s*(.4+p*.8);c.lineTo(sx+w+o.w*s*(1-p*.25),y)}
  c.closePath();c.fillStyle=gr;c.fill()});
 const cg=c.createRadialGradient(ax,ay-150*s,4*s,ax,ay-150*s,88*s);cg.addColorStop(0,'rgba(255,250,220,.9)');cg.addColorStop(.35,'rgba(255,215,110,.45)');cg.addColorStop(.7,'rgba(220,90,255,.2)');cg.addColorStop(1,'rgba(0,0,0,0)');
 c.fillStyle=cg;c.beginPath();c.arc(ax,ay-150*s,88*s,0,6.283);c.fill();c.restore();
 c.save();body(ax,ay,s);c.fillStyle='#050507';c.fill();const rg=c.createLinearGradient(ax-70*s,ay-170*s,ax+70*s,ay+180*s);
 rg.addColorStop(0,'rgba(110,245,255,.85)');rg.addColorStop(.35,'rgba(255,235,150,.9)');rg.addColorStop(.7,'rgba(240,95,220,.75)');rg.addColorStop(1,'rgba(212,255,0,.65)');
 c.strokeStyle=rg;c.lineWidth=1.6*s;c.stroke();c.restore();
 c.save();c.globalCompositeOperation='screen';drips.forEach(p=>{p.y+=p.v*(obsOn?1.5:1);if(p.y>210)p.y=-125+Math.random()*60;
  const x=ax+p.x*s,y=ay+p.y*s,a=.35+.55*Math.sin(t*4+p.t);c.beginPath();c.moveTo(x,y-14*s);c.lineTo(x,y);c.strokeStyle=`hsla(${p.h},90%,72%,${a*.45})`;c.lineWidth=.8;c.stroke();
  c.beginPath();c.arc(x,y,p.s*s,0,6.283);c.fillStyle=`hsla(${p.h},95%,82%,${a})`;c.fill()});c.restore();
 c.save();const lg=c.createLinearGradient(ax-220*s,ay+235*s,ax+230*s,ay-225*s);lg.addColorStop(0,'rgba(212,255,0,0)');lg.addColorStop(.35,'rgba(245,255,160,.55)');
 lg.addColorStop(.52,'rgba(255,255,235,.95)');lg.addColorStop(.7,'rgba(212,255,0,.45)');lg.addColorStop(1,'rgba(212,255,0,0)');
 c.beginPath();c.moveTo(ax-220*s,ay+235*s);c.lineTo(ax+230*s,ay-225*s);c.strokeStyle=lg;c.lineWidth=2.2;c.shadowColor='#D4FF00';c.shadowBlur=14;c.stroke();c.restore();
 c.globalAlpha=1;requestAnimationFrame(scene)}

/* ---------- radar + waveform ---------- */
const rc=$('radar'),r=rc.getContext('2d');rc.width=rc.height=244;
function radar(ms){const t=ms*.0012;r.setTransform(2,0,0,2,0,0);r.clearRect(0,0,122,122);r.strokeStyle='rgba(10,12,5,.42)';r.lineWidth=.85;
 for(let n=1;n<=11;n++){const b=n*4.8+((t*4)%4.8);if(b>55)continue;r.beginPath();
  for(let i=0;i<=48;i++){const a=i/48*6.283,rad=b+Math.sin(a*3+t+n*.5)*2.2+Math.cos(a*5-t*.8)*1.3;r[i?'lineTo':'moveTo'](61+Math.cos(a)*rad,61+Math.sin(a)*rad)}r.closePath();r.stroke()}
 r.strokeStyle='#000';r.lineWidth=1.5;r.beginPath();r.moveTo(55,61);r.lineTo(67,61);r.moveTo(61,55);r.lineTo(61,67);r.stroke();requestAnimationFrame(radar)}
const wc=$('wf'),w=wc.getContext('2d');wc.width=350;wc.height=56;
function wave(ms){const t=ms*.004;w.setTransform(2,0,0,2,0,0);w.clearRect(0,0,175,28);w.beginPath();w.strokeStyle='#D4FF00';w.lineWidth=1.25;
 const am=obsOn?1.45:1+burst*.7;for(let x=0;x<=175;x+=2){const e=Math.sin(x/175*Math.PI),y=14+(Math.sin(x*.16+t*2.2)*5+Math.sin(x*.37-t*3.1)*3.5+Math.cos(x*.09+t)*2.5)*e*am;w[x?'lineTo':'moveTo'](x,y)}
 w.stroke();requestAnimationFrame(wave)}

/* ---------- live tick: sync % drifts a little ---------- */
setInterval(()=>{if(document.body.classList.contains('auth'))return;const base=parseInt(DATA[mode].sync);$('sync').textContent=Math.min(99,base+(Math.random()*2-1|0))+'%'},2500);

size();feed('latest');route();requestAnimationFrame(scene);requestAnimationFrame(radar);requestAnimationFrame(wave);
</script></body></html>
