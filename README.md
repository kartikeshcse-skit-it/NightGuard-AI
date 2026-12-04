# NightGuard-AI
AI-based Driver Drowsiness Detection System
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>SIXBIT IDT</title>
<style>
:root{--bg:#0a0e14;--panel:#121923;--line:#1f2a38;--tx:#e6edf5;--mut:#7d8ca0;--ok:#2ee59d;--warn:#ffc83d;--crit:#ff3b4e;--acc:#38bdf8;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background-image:radial-gradient(900px 400px at 80% -10%,#10243a 0,transparent 70%)}
.wrap{max-width:1100px;margin:0 auto;padding:14px}
header{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-bottom:12px}
h1{font-size:20px;margin:0;letter-spacing:.14em;font-weight:700}h1 span{color:var(--ok)}
.sub{color:var(--mut);font-size:12px;letter-spacing:.06em}
.grid{display:grid;grid-template-columns:1.35fr 1fr;gap:12px}
@media(max-width:820px){.grid{grid-template-columns:1fr}}
.card{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:14px;margin-bottom:12px}
.card h2{font-size:11px;letter-spacing:.16em;color:var(--mut);margin:0 0 10px;font-weight:600;text-transform:uppercase}
.btns{display:flex;gap:8px;flex-wrap:wrap}
button{background:#18222f;color:var(--tx);border:1px solid #2a384a;border-radius:9px;padding:8px 12px;font:inherit;font-size:13px;cursor:pointer}
button:hover{border-color:var(--acc)}button.on{background:#0e3b2c;border-color:var(--ok);color:var(--ok)}
.stage{position:relative;aspect-ratio:4/3;background:#05080c;border-radius:12px;overflow:hidden;border:1px solid var(--line)}
.stage .mir{position:absolute;inset:0;transform:scaleX(-1)}
.stage video,.stage canvas{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.night video{filter:brightness(1.9) contrast(1.5) grayscale(1) sepia(1) hue-rotate(65deg) saturate(4)}
.night:after{content:"";position:absolute;inset:0;background:repeating-linear-gradient(0deg,rgba(0,255,120,.05) 0 2px,transparent 2px 4px);pointer-events:none}
.banner{position:absolute;left:0;right:0;top:0;padding:10px 12px;font-weight:700;text-align:center;font-size:14px;z-index:3}
.b1{background:var(--warn);color:#2a1d00}.b2{background:var(--crit);color:#fff;animation:blink .4s infinite alternate}
@keyframes blink{to{opacity:.55}}
.flash{position:fixed;inset:0;background:rgba(255,0,20,.55);pointer-events:none;z-index:50;animation:fl .35s infinite alternate}
@keyframes fl{from{opacity:.1}to{opacity:1}}
.hud{position:absolute;left:8px;bottom:8px;font-size:11px;color:var(--ok);background:rgba(0,0,0,.55);padding:3px 7px;border-radius:6px;z-index:3}
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:8px}
.stat{background:#0d141d;border:1px solid var(--line);border-radius:10px;padding:10px}
.stat b{display:block;font-size:26px;font-variant-numeric:tabular-nums}.stat small{color:var(--mut);font-size:11px;letter-spacing:.1em}
.status{grid-column:1/-1;text-align:center;font-weight:800;letter-spacing:.08em;padding:12px;border-radius:10px;font-size:16px}
.s0{background:#0b2a1f;color:var(--ok)}.s1{background:#3a2c00;color:var(--warn)}.s2{background:#4a0b14;color:#ff8591;animation:blink .4s infinite alternate}
input[type=range]{width:100%;accent-color:var(--acc)}
.row{margin:10px 0}.row label{display:flex;justify-content:space-between;font-size:12px;color:var(--mut);margin-bottom:4px}
.score{display:flex;align-items:center;gap:14px}
.ring{width:96px;height:96px;border-radius:50%;display:grid;place-items:center;flex:none}
.ring div{width:74px;height:74px;border-radius:50%;background:var(--panel);display:grid;place-items:center;font-size:26px;font-weight:800}
.log{max-height:190px;overflow:auto;font-size:13px}
.log div{display:flex;gap:10px;padding:6px 0;border-bottom:1px solid var(--line)}
.log time{color:var(--mut);font-variant-numeric:tabular-nums;flex:none}
.dot{width:8px;height:8px;border-radius:50%;margin-top:5px;flex:none}
.rest a{display:inline-block;margin-top:8px;background:var(--acc);color:#04202e;font-weight:700;text-decoration:none;padding:8px 12px;border-radius:9px;font-size:13px}
.rest.urgent{border-color:var(--crit);box-shadow:0 0 0 1px var(--crit),0 0 24px rgba(255,59,78,.35)}
.note{color:var(--mut);font-size:12px;line-height:1.4}
body{font-family:Inter,system-ui,-apple-system,"Segoe UI",sans-serif;background:#05070d;background-image:radial-gradient(700px 420px at 10% -8%,rgba(139,92,246,.3),transparent 70%),radial-gradient(700px 420px at 95% 0,rgba(56,189,248,.22),transparent 70%);background-attachment:fixed}
:root{--acc:#6ee7ff;--vio:#8b5cf6;--line:rgba(120,160,255,.16)}
.card{backdrop-filter:blur(14px);background:linear-gradient(180deg,rgba(24,34,52,.72),rgba(12,18,30,.72));border-radius:20px;box-shadow:0 10px 40px rgba(0,0,0,.35),inset 0 1px 0 rgba(255,255,255,.05)}
.card h2{display:flex;align-items:center;gap:8px;color:#9fb3cf}
.card h2:before{content:"";width:6px;height:6px;border-radius:50%;background:var(--acc);box-shadow:0 0 10px var(--acc)}
.brand{display:flex;align-items:center;gap:12px}
.logo{width:44px;height:44px;border-radius:13px;display:grid;place-items:center;background:linear-gradient(135deg,#6ee7ff,#8b5cf6);box-shadow:0 0 26px rgba(110,231,255,.45)}
h1 span{background:linear-gradient(90deg,#6ee7ff,#a78bfa);-webkit-background-clip:text;background-clip:text;color:transparent}
.chip{margin-left:auto;font:700 10px "JetBrains Mono",monospace;padding:3px 9px;border-radius:99px;background:rgba(46,229,157,.12);color:var(--ok);border:1px solid rgba(46,229,157,.4);letter-spacing:.1em}
button{border-radius:12px;background:rgba(255,255,255,.04);border:1px solid var(--line);transition:.2s}
button:hover{transform:translateY(-1px);box-shadow:0 0 18px rgba(110,231,255,.25)}
.stat{background:rgba(255,255,255,.03);border-radius:14px}.stat b,.status{font-family:"JetBrains Mono",ui-monospace,monospace}
.status{border-radius:14px;font-size:15px}
.stage{border-radius:18px;border:1px solid rgba(110,231,255,.3);box-shadow:0 0 40px rgba(110,231,255,.12)}
.stage:before{content:"";position:absolute;left:0;right:0;top:0;height:2px;background:linear-gradient(90deg,transparent,#6ee7ff,transparent);box-shadow:0 0 18px #6ee7ff;z-index:2;animation:sweep 3.2s linear infinite;opacity:.7;pointer-events:none}
@keyframes sweep{to{top:100%}}
.brackets{position:absolute;inset:14px;z-index:2;pointer-events:none;background:linear-gradient(var(--acc),var(--acc)) top left/22px 2px,linear-gradient(var(--acc),var(--acc)) top left/2px 22px,linear-gradient(var(--acc),var(--acc)) top right/22px 2px,linear-gradient(var(--acc),var(--acc)) top right/2px 22px,linear-gradient(var(--acc),var(--acc)) bottom left/22px 2px,linear-gradient(var(--acc),var(--acc)) bottom left/2px 22px,linear-gradient(var(--acc),var(--acc)) bottom right/22px 2px,linear-gradient(var(--acc),var(--acc)) bottom right/2px 22px;background-repeat:no-repeat}
.hud{font-family:"JetBrains Mono",monospace;letter-spacing:.08em;bottom:22px;left:22px}
.ring{box-shadow:0 0 26px rgba(110,231,255,.22)}.ring div{background:#0b1220;font-family:"JetBrains Mono",monospace}
.spark{width:100%;height:64px;display:block;margin-bottom:8px;background:rgba(255,255,255,.02);border-radius:12px}
.insight{display:flex;gap:12px;align-items:center;background:rgba(139,92,246,.12);border:1px solid rgba(139,92,246,.4);border-radius:14px;padding:10px 12px;margin-bottom:10px;font-size:13px;line-height:1.35}
.fi{font:800 22px "JetBrains Mono",monospace;min-width:56px}
.rest a{background:linear-gradient(90deg,#6ee7ff,#8b5cf6);color:#04101c}
input[type=range]{accent-color:#8b5cf6}
</style>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
</head>
<body>
<div id="root"></div>
<script src="https://cdn.jsdelivr.net/npm/react@18.3.1/umd/react.production.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/react-dom@18.3.1/umd/react-dom.production.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/htm@3.1.1/dist/htm.umd.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh@0.4.1633559619/face_mesh.js" crossorigin="anonymous"></script>
<script>
const {useState,useEffect,useRef}=React;
const html=htm.bind(React.createElement);
const TH=0.21, TILT=25, DOWN=18;
const LE=[33,160,158,133,153,144], RE=[362,385,387,263,373,380];
const dist=(a,b)=>Math.hypot(a.x-b.x,a.y-b.y);
const earOf=(p,i)=>(dist(p[i[1]],p[i[5]])+dist(p[i[2]],p[i[4]]))/(2*dist(p[i[0]],p[i[3]]));
const COL=['#2ee59d','#ffc83d','#ff3b4e'];
const NAME=['ALERT','DROWSY WARNING','CRITICAL MICROSLEEP'];

function beep(ctx,f,t0,dur,vol){const o=ctx.createOscillator(),g=ctx.createGain();o.type='sine';o.frequency.value=f;
 const t=ctx.currentTime+t0;g.gain.setValueAtTime(0.0001,t);g.gain.exponentialRampToValueAtTime(vol,t+0.05);g.gain.exponentialRampToValueAtTime(0.0001,t+dur);
 o.connect(g);g.connect(ctx.destination);o.start(t);o.stop(t+dur+0.05);}

function App(){
 const [manual,setManual]=useState(false);
 const [sim,setSim]=useState({ear:0.32,tilt:0,pitch:0});
 const [night,setNight]=useState(false);
 const [cam,setCam]=useState('off');
 const [msg,setMsg]=useState('');
 const [sound,setSound]=useState(false);
 const [r,setR]=useState({ear:null,tilt:0,pitch:0,lost:false,blinks:0,sec:0,level:0});
 const cal=useRef({list:[],base:null,seen:false});
 const [log,setLog]=useState([]);
 const [hist,setHist]=useState([]);
 const vid=useRef(),cv=useRef(),camRef=useRef({ear:null,tilt:0}),eng=useRef({cs:null,hs:null,b:0,lvl:0}),mRef=useRef({}),ctxRef=useRef(),stream=useRef(),run=useRef(false);
 mRef.current={manual,sim};

 const ensureAudio=()=>{try{if(!ctxRef.current){const C=window.AudioContext||window.webkitAudioContext;ctxRef.current=new C();}ctxRef.current.resume();setSound(true);}catch(e){}};

 // detection engine: runs 10x/sec on camera OR simulator input
 useEffect(()=>{
  const iv=setInterval(()=>{
   const m=mRef.current,e=eng.current;
   const src=m.manual?m.sim:camRef.current;
   const now=performance.now();
   if(src.ear==null&&!src.lost){e.cs=null;e.hs=null;e.lvl=0;setR(x=>({...x,ear:null,pitch:0,lost:false,sec:0,level:0}));return;}
   const down=!src.lost&&src.pitch>DOWN;
   if(src.lost||down){e.cs=null;}
   else if(src.ear<TH){if(e.cs==null)e.cs=now;}
   else if(e.cs!=null){const du=now-e.cs;if(du>80&&du<1000)e.b++;e.cs=null;}
   if(src.lost||down||Math.abs(src.tilt)>TILT){if(e.hs==null)e.hs=now;}else e.hs=null;
   const sec=e.cs?(now-e.cs)/1000:0,hsec=e.hs?(now-e.hs)/1000:0;
   const level=(sec>=2.5||hsec>=2.5)?2:(sec>=1.5||hsec>=1.5)?1:0;
   if(level>e.lvl){
    const cause=sec>=1.5?'eyes closed':src.lost?'face not visible':down?'head down':'head tilt '+Math.round(src.tilt)+'°';
    const why=(level===2?'Critical: ':'Drowsy warning: ')+cause+(level===2?' for 2.5s+':' for 1.5s+');
    setLog(l=>[{t:new Date().toLocaleTimeString(),why,level},...l].slice(0,50));
   }
   e.lvl=level;
   setR({ear:src.ear,tilt:src.tilt,pitch:src.pitch||0,lost:!!src.lost,blinks:e.b,sec,level});if(src.ear!=null)setHist(h=>[...h.slice(-59),src.ear]);
  },100);
  return()=>clearInterval(iv);
 },[]);

 // audio: chime at warning, continuous siren at critical
 useEffect(()=>{
  const ctx=ctxRef.current;if(!ctx||!sound)return;
  if(r.level===1){beep(ctx,660,0,0.4,0.12);beep(ctx,880,0.35,0.5,0.12);}
  if(r.level===2){
   const o=ctx.createOscillator(),g=ctx.createGain();o.type='square';g.gain.value=0.3;o.connect(g);g.connect(ctx.destination);o.start();
   let f=false;const iv=setInterval(()=>{o.frequency.setValueAtTime(f?700:1150,ctx.currentTime);f=!f;},220);
   return()=>{clearInterval(iv);try{o.stop();}catch(e){}};
  }
 },[r.level,sound]);

 const onRes=(res)=>{
  const v=vid.current,c=cv.current;if(!v||!c||!run.current)return;
  c.width=v.videoWidth;c.height=v.videoHeight;const g=c.getContext('2d');g.clearRect(0,0,c.width,c.height);
  const lm=res.multiFaceLandmarks&&res.multiFaceLandmarks[0];
  if(!lm){camRef.current={ear:null,tilt:0,pitch:0,lost:cal.current.seen};setCam('tracking');return;}
  const p=lm.map(q=>({x:q.x*c.width,y:q.y*c.height}));
  const ear=(earOf(p,LE)+earOf(p,RE))/2;
  const tilt=Math.atan2(p[263].y-p[33].y,p[263].x-p[33].x)*180/Math.PI;
  // head-down angle: chin moves away from camera relative to forehead
  const raw=Math.atan2((lm[152].z-lm[10].z)*c.width,p[152].y-p[10].y)*180/Math.PI;
  const k=cal.current;k.seen=true;
  if(k.base==null){k.list.push(raw);if(k.list.length>=20)k.base=[...k.list].sort((x,y)=>x-y)[10];}
  const pitch=k.base==null?0:raw-k.base;
  camRef.current={ear,tilt,pitch,lost:false};
  g.fillStyle='rgba(110,231,255,.7)';
  p.forEach(q=>g.fillRect(q.x-1,q.y-1,2,2));
  g.fillStyle=ear<TH?'#ff3b4e':'#2ee59d';
  [...LE,...RE].forEach(i=>{g.beginPath();g.arc(p[i].x,p[i].y,3,0,7);g.fill();});
  setCam('tracking');
 };

 const startCam=async()=>{
  ensureAudio();setCam('loading');setMsg('');setManual(false);cal.current={list:[],base:null,seen:false};
  try{
   stream.current=await navigator.mediaDevices.getUserMedia({video:{facingMode:'user',width:640,height:480},audio:false});
   vid.current.srcObject=stream.current;await vid.current.play();
  }catch(e){setCam('error');setMsg('Camera unavailable or blocked. Switched to Manual Test Mode.');setManual(true);return;}
  try{
   if(!window.FaceMesh)throw new Error('no facemesh');
   const fm=new FaceMesh({locateFile:f=>'https://cdn.jsdelivr.net/npm/@mediapipe/face_mesh@0.4.1633559619/'+f});
   fm.setOptions({maxNumFaces:1,refineLandmarks:true,minDetectionConfidence:0.5,minTrackingConfidence:0.5});
   fm.onResults(onRes);run.current=true;
   const loop=async()=>{if(!run.current)return;if(vid.current&&vid.current.readyState>=2){try{await fm.send({image:vid.current});}catch(e){}}requestAnimationFrame(loop);};
   loop();
  }catch(e){setMsg('Face Mesh could not load here. Use Manual Test Mode to demo.');setManual(true);}
 };
 const stopCam=()=>{run.current=false;if(stream.current)stream.current.getTracks().forEach(t=>t.stop());stream.current=null;if(vid.current)vid.current.srcObject=null;camRef.current={ear:null,tilt:0};cal.current={list:[],base:null,seen:false};setCam('off');};
 useEffect(()=>()=>{run.current=false;},[]);

 const warns=log.filter(x=>x.level===1).length,crits=log.filter(x=>x.level===2).length;
 const score=Math.max(0,100-warns*4-crits*12);
 const sc=score>=80?COL[0]:score>=50?COL[1]:COL[2];
 const camOn=cam==='loading'||cam==='tracking';
 const lvl=r.level;
 const pts=hist.map((v,i)=>(i*200/59).toFixed(1)+','+(60-Math.min(0.4,v)/0.4*56).toFixed(1)).join(' ');
 const fi=Math.min(100,Math.round(r.sec/2.5*70+Math.min(1,Math.abs(r.tilt)/45)*30));
 const insight=lvl===2?'Microsleep detected. Siren active: the driver must stop now.':lvl===1?'Fatigue pattern rising. Recommend a rest break soon.':r.lost?'Face not visible. Look at the camera.':r.ear==null?'Waiting for a face or simulator input.':'Driver attentive. Eye and head signals look normal.';
 const earV=r.ear==null?0.3:r.ear;

 return html`<div class="wrap">
  ${lvl===2&&html`<div class="flash"></div>`}
  <header>
   <div class="brand"><div class="logo"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#04101c" stroke-width="2" stroke-linecap="round"><path d="M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12z"/><circle cx="12" cy="12" r="3" fill="#04101c"/></svg></div><div><h1>SIX<span>BIT</span> IDT</h1><div class="sub">NEURAL DROWSINESS DETECTION. FACE MESH </div></div></div>
   <div class="btns">
    <button class=${sound?'on':''} onClick=${()=>sound?setSound(false):ensureAudio()}>${sound?'🔊 Sound on':'🔇 Enable sound'}</button>
   </div>
  </header>
  <div class="grid">
   <div>
    <div class="card">
     <h2>AI vision · cabin camera <span class="chip">${cam==='tracking'||manual?'MODEL ONLINE':'STANDBY'}</span></h2>
     <div class=${'stage '+(night?'night':'')}>
      ${lvl===1&&html`<div class="banner b1">⚠ DROWSY WARNING: stay focused, consider a break</div>`}
      ${lvl===2&&html`<div class="banner b2">🚨 CRITICAL: WAKE UP!</div>`}
      <div class="mir"><video ref=${vid} playsinline muted style=${{display:camOn?'block':'none'}}></video><canvas ref=${cv} style=${{display:camOn?'block':'none'}}></canvas></div>
      ${!camOn&&html`<svg viewBox="0 0 200 150" style=${{position:'absolute',inset:0,width:'100%',height:'100%',filter:night?'hue-rotate(0deg)':'none'}}>
        <g transform=${'rotate('+(manual?sim.tilt:0)+' 100 75)'}>
         <ellipse cx="100" cy="75" rx="62" ry=${Math.max(2,(manual?sim.ear:0.3)*110)} fill="none" stroke=${lvl?COL[lvl]:'#2ee59d'} stroke-width="3"/>
         <circle cx="100" cy="75" r=${Math.min(18,Math.max(0,(manual?sim.ear:0.3)*80))} fill=${lvl?COL[lvl]:'#2ee59d'} opacity=".8"/>
        </g>
        <text x="100" y="140" text-anchor="middle" fill="#7d8ca0" font-size="8">${manual?'SIMULATED DRIVER EYE':'Camera off · press Start camera or use Manual Test Mode'}</text>
       </svg>`}
      <div class="brackets"></div><div class="hud">${manual?'MANUAL TEST':cam==='tracking'?'FACE MESH TRACKING':cam==='loading'?'LOADING MODEL…':'STANDBY'}${night?' · NIGHT-VISION':''}</div>
     </div>
     <div class="btns" style=${{marginTop:10}}>
      ${camOn?html`<button onClick=${stopCam}>■ Stop camera</button>`:html`<button onClick=${startCam}>▶ Start camera</button>`}
      <button class=${night?'on':''} onClick=${()=>setNight(!night)}>🌙 Night-Vision Mode</button>
     </div>
     ${msg&&html`<p class="note" style=${{color:'var(--warn)'}}>${msg}</p>`}
    </div>

    <div class="card">
     <h2>Manual test mode (class demo)</h2>
     <div class="btns"><button class=${manual?'on':''} onClick=${()=>{ensureAudio();setManual(!manual);}}>${manual?'Manual mode ON':'Turn on manual mode'}</button>
      <button onClick=${()=>setSim(s=>({...s,ear:0.32}))}>👁 Open eyes</button>
      <button onClick=${()=>setSim(s=>({...s,ear:0.08}))}>😴 Close eyes</button></div>
     <div class="row"><label><span>Eye openness (EAR)</span><span>${sim.ear.toFixed(2)} · closed below ${TH}</span></label>
      <input type="range" min="0.05" max="0.40" step="0.01" value=${sim.ear} onInput=${e=>setSim(s=>({...s,ear:+e.target.value}))}/></div>
     <div class="row"><label><span>Head tilt</span><span>${sim.tilt}°</span></label>
      <input type="range" min="-45" max="45" step="1" value=${sim.tilt} onInput=${e=>setSim(s=>({...s,tilt:+e.target.value}))}/></div>
     <div class="row"><label><span>Head down</span><span>${sim.pitch}°</span></label>
      <input type="range" min="0" max="45" step="1" value=${sim.pitch} onInput=${e=>setSim(s=>({...s,pitch:+e.target.value}))}/></div>
     <p class="note">Head down past ${DOWN}° follows the same timing. Hold EAR under ${TH}: 1.5 s triggers the yellow warning and chime, 2.5 s triggers the red flash and siren. Head tilt past ${TILT}° follows the same timing. Raise EAR or level the head to stop the alarm.</p>
    </div>
   </div>

   <div>
    <div class="card">
     <h2>Neural analysis <span class="chip">LIVE</span></h2>
     <svg class="spark" viewBox="0 0 200 64" preserveAspectRatio="none"><line x1="0" x2="200" y1="30.6" y2="30.6" stroke="#ff3b4e" stroke-dasharray="3 3" opacity=".6"/><polyline fill="none" stroke=${COL[lvl]} stroke-width="1.8" points=${pts}/></svg>
     <div class="insight"><span class="fi" style=${{color:COL[lvl]}}>${fi}%</span><span><b>Fatigue index</b><br/>${insight}</span></div>
     <div class="stats">
      <div class=${'status s'+lvl}>${lvl?NAME[lvl]:r.lost?'FACE NOT VISIBLE':r.ear==null?'NO FACE / STANDBY':NAME[0]}</div>
      <div class="stat"><small>EAR</small><b style=${{color:r.ear!=null&&r.ear<TH?COL[2]:'var(--tx)'}}>${r.ear==null?'--':r.ear.toFixed(2)}</b></div>
      <div class="stat"><small>BLINKS</small><b>${r.blinks}</b></div>
      <div class="stat"><small>ALERT TIMER (EYES)</small><b