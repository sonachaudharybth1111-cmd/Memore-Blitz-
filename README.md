<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>झटपट याददाश्त</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;700;800&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<style>
:root{--bg:#2b1646;--card:#3d2463;--ink:#fff7e6;--gold:#ffb703;--c0:#ff595e;--c1:#2ec4b6;--c2:#4cc9f0;--c3:#ffca3a;--ok:#5be37d}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;height:100%;background:var(--bg);color:var(--ink);font-family:"Baloo 2","Noto Sans Devanagari",system-ui,sans-serif}
body{padding:env(safe-area-inset-top) 0 env(safe-area-inset-bottom)}
#app{max-width:480px;margin:0 auto;min-height:100%;padding:18px;display:flex;flex-direction:column;gap:14px}
h1{font-size:2.6rem;line-height:1.1;margin:18px 0 0;font-weight:800;color:var(--gold)}
h2{margin:0;font-size:1.4rem}
p{margin:0;opacity:.85}
.screen{display:none;flex-direction:column;gap:14px;flex:1}
.screen.on{display:flex}
button{font:inherit;font-weight:700;font-size:1.25rem;color:var(--ink);background:var(--card);border:2px solid #5a3a8c;border-radius:16px;padding:14px;cursor:pointer}
button:active{transform:scale(.97)}
button.main{background:var(--gold);color:#2b1646;border-color:var(--gold)}
button:focus-visible,input:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
input{font:inherit;font-size:1.5rem;text-align:center;letter-spacing:.2em;padding:12px;border-radius:14px;border:2px solid #5a3a8c;background:#1f1036;color:var(--ink);width:100%;text-transform:uppercase}
.row{display:flex;gap:10px}.row>*{flex:1}
.bar{display:flex;justify-content:space-between;font-size:1.15rem;font-weight:700}
#stage{background:var(--card);border-radius:22px;min-height:150px;display:flex;align-items:center;justify-content:center;gap:10px;flex-wrap:wrap;padding:16px;font-size:3.2rem;font-weight:800;letter-spacing:.12em}
.tile{width:56px;height:56px;border-radius:14px}
#msg{text-align:center;font-size:1.3rem;min-height:2em;font-weight:700}
#entry{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;min-height:50px;font-size:2rem;font-weight:800}
#entry .tile{width:38px;height:38px;border-radius:10px}
#pad{display:grid;gap:10px}
#pad.num{grid-template-columns:repeat(5,1fr)}
#pad.col{grid-template-columns:repeat(2,1fr)}
#pad button{padding:16px 0;font-size:1.7rem}
#pad.col button{height:84px;border:none}
.code{font-size:2.6rem;font-weight:800;text-align:center;letter-spacing:.25em;color:var(--gold);background:var(--card);border-radius:18px;padding:14px}
.back{background:none;border:none;opacity:.8;font-size:1.05rem;align-self:flex-start;padding:4px 0}
.seg button{opacity:.55}.seg button.sel{opacity:1;border-color:var(--gold)}
@media (prefers-reduced-motion:no-preference){#stage.pop{animation:pop .25s}@keyframes pop{from{transform:scale(.94)}}}
</style>
</head>
<body>
<div id="app">

<section class="screen on" id="s-menu">
  <h1>झटपट<br>याददाश्त</h1>
  <p>कुछ पल दिखेगा, फिर गायब। जो याद रखेगा, वही जीतेगा!</p>
  <h2>क्या दिखाएँ?</h2>
  <div class="row seg" id="modeSeg"><button data-m="num" class="sel">नंबर</button><button data-m="col">रंग</button></div>
  <button class="main" id="bSolo">अकेले खेलो</button>
  <button id="bFriend">दोस्त के साथ खेलो</button>
</section>

<section class="screen" id="s-friend">
  <button class="back" data-go="menu">← वापस</button>
  <h2>दोस्त के साथ</h2>
  <button class="main" id="bHost">नया कमरा बनाओ</button>
  <p>या दोस्त का कोड डालो:</p>
  <input id="joinCode" maxlength="4" placeholder="ABCD" autocomplete="off">
  <button id="bJoin">जुड़ो</button>
  <p id="fMsg"></p>
</section>

<section class="screen" id="s-wait">
  <button class="back" id="bCancel">← वापस</button>
  <h2>ये कोड दोस्त को भेजो</h2>
  <div class="code" id="roomCode">----</div>
  <p>दोस्त के जुड़ते ही खेल शुरू हो जाएगा।</p>
</section>

<section class="screen" id="s-game">
  <div class="bar"><span id="hud1"></span><span id="hud2"></span></div>
  <div id="stage"></div>
  <div id="msg"></div>
  <div id="entry"></div>
  <div id="pad"></div>
  <div class="row"><button id="bDel">मिटाओ</button><button class="main" id="bOk">जवाब दो</button></div>
</section>

<section class="screen" id="s-over">
  <h1 id="overT">खेल खत्म</h1>
  <p id="overS" style="font-size:1.4rem"></p>
  <button class="main" id="bAgain">फिर से खेलो</button>
  <button id="bMenu">मेन्यू</button>
</section>

</div>
<script>
const $=s=>document.querySelector(s);
const COLS=['var(--c0)','var(--c1)','var(--c2)','var(--c3)'];
const S={mode:'num',net:null,host:false,conn:null,round:0,score:0,opp:0,lives:3,seq:[],ans:[],canAnswer:false,locked:false,over:false,timer:null};

function go(n){document.querySelectorAll('.screen').forEach(e=>e.classList.toggle('on',e.id==='s-'+n))}
document.querySelectorAll('[data-go]').forEach(b=>b.onclick=()=>go(b.dataset.go));
document.querySelectorAll('#modeSeg button').forEach(b=>b.onclick=()=>{S.mode=b.dataset.m;document.querySelectorAll('#modeSeg button').forEach(x=>x.classList.toggle('sel',x===b))});

function makeSeq(round){
  const len=3+Math.floor(round/2),a=[];
  for(let i=0;i<len;i++)a.push(S.mode==='num'?Math.floor(Math.random()*10):Math.floor(Math.random()*4));
  return a;
}
const showMs=r=>Math.max(700,2600-r*180);

function buildPad(){
  const p=$('#pad');p.innerHTML='';p.className=S.mode==='num'?'num':'col';
  const n=S.mode==='num'?10:4;
  for(let i=0;i<n;i++){const b=document.createElement('button');
    if(S.mode==='col'){b.style.background=COLS[i];b.setAttribute('aria-label','रंग '+(i+1))}else b.textContent=i;
    b.onclick=()=>tap(i);p.appendChild(b)}
}
function renderTokens(el,arr){
  el.innerHTML='';
  if(S.mode==='num'){el.textContent=arr.join(' ');return}
  arr.forEach(v=>{const d=document.createElement('div');d.className='tile';d.style.background=COLS[v];el.appendChild(d)});
}
function hud(){
  if(S.net){$('#hud1').textContent='तुम: '+S.score;$('#hud2').textContent='दोस्त: '+S.opp}
  else{$('#hud1').textContent='स्कोर: '+S.score;$('#hud2').textContent='जान: '+'❤'.repeat(S.lives)}
}
function msg(t){$('#msg').textContent=t}

function startRound(seq,round){
  clearTimeout(S.timer);
  S.round=round;S.seq=seq;S.ans=[];S.canAnswer=false;S.locked=false;
  renderTokens($('#entry'),[]);buildPad();hud();msg('ध्यान से देखो!');
  const st=$('#stage');renderTokens(st,seq);st.classList.remove('pop');void st.offsetWidth;st.classList.add('pop');
  S.timer=setTimeout(()=>{st.textContent='?';msg('अब याद करके डालो');S.canAnswer=true},showMs(round));
}
function tap(i){if(!S.canAnswer||S.locked)return;S.ans.push(i);renderTokens($('#entry'),S.ans)}
$('#bDel').onclick=()=>{if(!S.canAnswer||S.locked)return;S.ans.pop();renderTokens($('#entry'),S.ans)};
$('#bOk').onclick=submit;

function submit(){
  if(!S.canAnswer||S.locked)return;
  const ok=S.ans.length===S.seq.length&&S.ans.every((v,i)=>v===S.seq[i]);
  S.locked=true;
  renderTokens($('#stage'),S.seq);
  if(!S.net){
    if(ok){S.score++;msg('सही! 🎉')}else{S.lives--;msg('गलत! सही ऊपर देखो')}
    hud();
    if(S.lives<=0)return setTimeout(()=>finish(),1400);
    S.timer=setTimeout(()=>startRound(makeSeq(S.round+1),S.round+1),1400);
  }else{
    msg(ok?'सही! दोस्त का इंतज़ार...':'गलत! दोस्त का इंतज़ार...');
    if(S.host)hostResult('host',ok);else send({t:'res',ok});
  }
}

/* ---------- ऑनलाइन ---------- */
let H={won:false,done:{host:false,guest:false}};
function send(o){if(S.conn&&S.conn.open)S.conn.send(o)}
function hostNext(){
  H={won:false,done:{host:false,guest:false}};
  const r=S.round+1,seq=makeSeq(r);
  send({t:'round',seq,r,mode:S.mode});startRound(seq,r);
}
function hostResult(who,ok){
  H.done[who]=true;
  if(ok&&!H.won){H.won=true;if(who==='host')S.score++;else S.opp++;send({t:'score',h:S.score,g:S.opp,w:who});hud();msg(who==='host'?'पॉइंट तुम्हें मिला! 🎉':'पॉइंट दोस्त को गया')}
  if(H.won||(H.done.host&&H.done.guest)){
    if(!H.won)msg('दोनों गलत!');
    H.done={host:true,guest:true};
    if(S.score>=5||S.opp>=5){setTimeout(()=>{send({t:'end',h:S.score,g:S.opp});finish()},1500)}
    else setTimeout(hostNext,1800);
  }
}
function wire(c){
  S.conn=c;
  c.on('data',d=>{
    if(d.t==='round'){S.mode=d.mode;S.net=true;go('game');startRound(d.seq,d.r)}
    else if(d.t==='res'&&S.host)hostResult('guest',d.ok);
    else if(d.t==='score'){S.score=d.g;S.opp=d.h;hud();msg(d.w==='guest'?'पॉइंट तुम्हें मिला! 🎉':'पॉइंट दोस्त को गया');S.locked=true}
    else if(d.t==='end'){S.score=d.g;S.opp=d.h;finish()}
  });
  c.on('close',()=>{if(!S.over){S.over=true;alert('दोस्त का कनेक्शन टूट गया');location.reload()}});
}
function resetNet(){if(S.net&&S.peer)S.peer.destroy();S.peer=null;S.conn=null}
const ALPHA='ABCDEFGHJKLMNPQRSTUVWXYZ';
const rcode=()=>Array.from({length:4},()=>ALPHA[Math.floor(Math.random()*ALPHA.length)]).join('');
const PFX='jhatpat-yaad-';

$('#bFriend').onclick=()=>{$('#fMsg').textContent='';go('friend')};
$('#bHost').onclick=()=>{
  if(typeof Peer==='undefined'){$('#fMsg').textContent='इंटरनेट चेक करो और दोबारा कोशिश करो';return}
  const code=rcode();S.host=true;
  const p=S.peer=new Peer(PFX+code);
  p.on('open',()=>{$('#roomCode').textContent=code;go('wait')});
  p.on('error',e=>{$('#fMsg').textContent='कमरा नहीं बना, दोबारा कोशिश करो';go('friend')});
  p.on('connection',c=>{c.on('open',()=>{wire(c);S.net=true;S.score=0;S.opp=0;S.round=0;S.over=false;go('game');hostNext()})});
};
$('#bJoin').onclick=()=>{
  const code=$('#joinCode').value.trim().toUpperCase();
  if(code.length!==4){$('#fMsg').textContent='4 अक्षर का कोड डालो';return}
  if(typeof Peer==='undefined'){$('#fMsg').textContent='इंटरनेट चेक करो और दोबारा कोशिश करो';return}
  S.host=false;$('#fMsg').textContent='जुड़ रहे हैं...';
  const p=S.peer=new Peer();
  p.on('open',()=>{const c=p.connect(PFX+code,{reliable:true});
    c.on('open',()=>{wire(c);S.net=true;S.score=0;S.opp=0;S.over=false;$('#fMsg').textContent=''});
    setTimeout(()=>{if(!S.conn||!S.conn.open)$('#fMsg').textContent='कोड गलत है या दोस्त तैयार नहीं'},6000)});
  p.on('error',()=>{$('#fMsg').textContent='कोड गलत है या दोस्त तैयार नहीं'});
};
$('#bCancel').onclick=()=>{resetNet();go('friend')};

/* ---------- शुरू / खत्म ---------- */
$('#bSolo').onclick=()=>{
  S.net=false;S.score=0;S.lives=3;S.over=false;go('game');startRound(makeSeq(0),0);
};
function finish(){
  clearTimeout(S.timer);S.over=true;go('over');
  if(S.net){
    const w=S.score>S.opp;
    $('#overT').textContent=w?'तुम जीत गए! 🏆':'दोस्त जीत गया!';
    $('#overS').textContent='तुम '+S.score+' - दोस्त '+S.opp;
    $('#bAgain').style.display='none';
  }else{
    $('#overT').textContent='खेल खत्म';
    $('#overS').textContent='तुम्हारा स्कोर: '+S.score;
    $('#bAgain').style.display='';
  }
}
$('#bAgain').onclick=()=>$('#bSolo').click();
$('#bMenu').onclick=()=>{resetNet();location.reload()};
</script>
</body>
</html>
