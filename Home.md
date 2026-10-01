Welcome to the FisioSis wiki!
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Potencial de acción de cardiomiocito ventricular</title>
<style>
:root{--bg:#fff;--fg:#1d1d1f;--mut:#6b6b70;--card:#f5f5f7;--line:#d6d6db;--ap:#c0392b;--tr:#2471a3;--ac:#c0392b}
@media(prefers-color-scheme:dark){:root{--bg:#161618;--fg:#ececf0;--mut:#9a9aa2;--card:#222226;--line:#3a3a40;--ap:#ff7b6b;--tr:#6cb4e8;--ac:#ff7b6b}}
*{box-sizing:border-box}
body{margin:0;padding:16px;background:var(--bg);color:var(--fg);font:15px/1.5 system-ui,-apple-system,Segoe UI,sans-serif;max-width:980px;margin-inline:auto}
h1{font-size:1.3rem;margin:0 0 4px}
p.s{color:var(--mut);margin:0 0 14px;font-size:.9rem}
canvas{width:100%;height:230px;display:block;background:var(--card);border-radius:10px}
.lbl{display:flex;justify-content:space-between;align-items:center;margin:12px 0 6px;font-size:.85rem;color:var(--mut)}
select,button{font:inherit;padding:5px 10px;border-radius:8px;border:1px solid var(--line);background:var(--card);color:var(--fg);cursor:pointer}
.ro{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:8px;margin:12px 0}
.ro div{background:var(--card);border-radius:10px;padding:8px 10px;font-size:.78rem;color:var(--mut)}
.ro b{display:block;font-size:1.15rem;color:var(--fg);font-variant-numeric:tabular-nums}
.ctl{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:4px 24px;margin-top:6px}
.ctl label{display:block;font-size:.85rem}
.ctl label span{float:right;font-variant-numeric:tabular-nums;color:var(--mut)}
input[type=range]{width:100%;accent-color:var(--ac)}
.row{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
details{margin-top:16px;background:var(--card);border-radius:10px;padding:10px 14px;font-size:.88rem}
summary{cursor:pointer;font-weight:600}
</style>
</head>
<body>
<h1>Potencial de acción de un cardiomiocito ventricular</h1>
<p class="s">Modelo de célula única Luo-Rudy 1991 (cobaya). Modifica las conductancias y observa cómo cambian la forma y la duración del potencial.</p>

<canvas id="cv"></canvas>
<div class="lbl"><span>Traza adicional:
  <select id="sel">
    <option value="INa">I_Na (corriente rápida de Na⁺)</option>
    <option value="ICaL" selected>I_si / I_CaL (corriente lenta de Ca²⁺)</option>
    <option value="IK">I_K (rectificador retardado)</option>
    <option value="IK1">I_K1 (rectificador entrante)</option>
    <option value="Ca">[Ca²⁺]i (mM)</option>
  </select></span><span id="unit"></span></div>
<canvas id="cv2"></canvas>

<div class="ro">
  <div>V<sub>m</sub> (mV)<b id="rV">–</b></div>
  <div>Pico (mV)<b id="rP">–</b></div>
  <div>V reposo (mV)<b id="rR">–</b></div>
  <div>APD90 (ms)<b id="rA">–</b></div>
</div>

<div class="row">
  <button id="bp">Pausar</button>
  <button id="br">Reiniciar</button>
  <button id="bz">Restablecer parámetros</button>
</div>

<div class="ctl" id="ctl"></div>

<details>
<summary>Qué ver en cada fase</summary>
<p><b>Fase 0:</b> I<sub>Na</sub> despolariza la célula en menos de 1 ms. <b>Fase 1:</b> inactivación de I<sub>Na</sub> (este modelo no incluye I<sub>to</sub>, por eso casi no hay muesca). <b>Fase 2 (meseta):</b> I<sub>CaL</sub> entrante se equilibra con I<sub>K</sub> saliente. <b>Fase 3:</b> I<sub>K</sub> (y luego I<sub>K1</sub>) repolarizan. <b>Fase 4:</b> I<sub>K1</sub> mantiene el potencial de reposo cerca de E<sub>K</sub>.</p>
<p><b>Experimentos sugeridos:</b> bloquear I<sub>K</sub> al 30 % (alargamiento del APD, como en el síndrome de QT largo); reducir I<sub>CaL</sub> (meseta más corta); bloquear I<sub>Na</sub> (upstroke más lento); subir [K⁺]<sub>o</sub> (despolariza el reposo); acortar el ciclo de estimulación (restitución del APD).</p>
<p><b>Limitaciones:</b> modelo de cobaya, sin dinámica completa de Ca²⁺ ni de Na⁺, sin I<sub>to</sub> ni diferencias endo/epi/M. Es una herramienta didáctica, no cuantitativa para humano.</p>
</details>

<script>
"use strict";
const DEF={gNa:1,gCaL:1,gK:1,gK1:1,Ko:5.4,bcl:1000,spd:1};
let P={...DEF};
const init=()=>({V:-84.5,m:.0017,h:.98,j:.99,d:.003,f:1,X:.0057,Ca:2e-4,t:0});
let S=init(), run=true;
const R=26.64, Nao=140, Nai=18, Ki=145, PR=0.01833;

const defs=[
 ["gNa","Conductancia I_Na",0,2,.05,v=>Math.round(v*100)+" %"],
 ["gCaL","Conductancia I_CaL",0,2,.05,v=>Math.round(v*100)+" %"],
 ["gK","Conductancia I_K",0,2,.05,v=>Math.round(v*100)+" %"],
 ["gK1","Conductancia I_K1",0,2,.05,v=>Math.round(v*100)+" %"],
 ["Ko","[K⁺] extracelular",2,10,.1,v=>v.toFixed(1)+" mM"],
 ["bcl","Ciclo de estimulación",250,3000,50,v=>v+" ms"],
 ["spd","Velocidad de simulación",.1,3,.1,v=>"×"+v.toFixed(1)]
];
const ctl=document.getElementById("ctl"), outs={};
defs.forEach(([k,n,mn,mx,st,fmt])=>{
  const l=document.createElement("label");
  l.innerHTML=n+'<span></span><input type="range" min="'+mn+'" max="'+mx+'" step="'+st+'">';
  const i=l.querySelector("input"), s=l.querySelector("span");
  const upd=()=>{s.textContent=fmt(P[k]);};
  i.value=P[k]; upd();
  i.oninput=()=>{P[k]=+i.value;upd();if(k==="bcl")clearBuf();};
  outs[k]=()=>{i.value=P[k];upd();};
  ctl.appendChild(l);
});

function rl(x,a,b,dt){const s=a+b;if(s<1e-12)return x;const xi=a/s;return xi+(x-xi)*Math.exp(-s*dt);}
const sg=(x,y)=>Math.abs(x)<1e-6?y:x;

function currents(s){
  const V=s.V, sq=Math.sqrt(P.Ko/5.4);
  const ENa=R*Math.log(Nao/Nai);
  const EK=R*Math.log((P.Ko+PR*Nao)/(Ki+PR*Nai));
  const EK1=R*Math.log(P.Ko/Ki);
  const INa=23*P.gNa*s.m**3*s.h*s.j*(V-ENa);
  const Esi=7.7-13.0287*Math.log(s.Ca);
  const ICaL=0.09*P.gCaL*s.d*s.f*(V-Esi);
  let Xi=1;
  if(V>-100){const u=V+77;Xi=Math.abs(u)<1e-6?2.837*0.04/Math.exp(0.04*(V+35)):2.837*(Math.exp(0.04*u)-1)/(u*Math.exp(0.04*(V+35)));}
  const IK=0.282*sq*P.gK*s.X*Xi*(V-EK);
  const aK=1.02/(1+Math.exp(0.2385*(V-EK1-59.215)));
  const bK=(0.49124*Math.exp(0.08032*(V-EK1+5.476))+Math.exp(0.06175*(V-EK1-594.31)))/(1+Math.exp(-0.5143*(V-EK1+4.753)));
  const IK1=0.6047*sq*P.gK1*aK/(aK+bK)*(V-EK1);
  const Kp=1/(1+Math.exp((7.488-V)/5.98));
  const IKp=0.0183*Kp*(V-EK1);
  const Ib=0.03921*(V+59.87);
  return {INa,ICaL,IK,IK1,IKp,Ib,Esi};
}

function step(dt){
  const s=S, V=s.V;
  // compuertas (Rush-Larsen)
  const am=0.32*sg(V+47.13,1e-6)/(1-Math.exp(-0.1*(V+47.13)));
  const amv=Math.abs(V+47.13)<1e-6?3.2:am;
  const bm=0.08*Math.exp(-V/11);
  let ah,bh,aj,bj;
  if(V>=-40){ah=0;bh=1/(0.13*(1+Math.exp((V+10.66)/-11.1)));aj=0;bj=0.3*Math.exp(-2.535e-7*V)/(1+Math.exp(-0.1*(V+32)));}
  else{ah=0.135*Math.exp((80+V)/-6.8);bh=3.56*Math.exp(0.079*V)+3.1e5*Math.exp(0.35*V);
    aj=(-1.2714e5*Math.exp(0.2444*V)-3.474e-5*Math.exp(-0.04391*V))*(V+37.78)/(1+Math.exp(0.311*(V+79.23)));
    bj=0.1212*Math.exp(-0.01052*V)/(1+Math.exp(-0.1378*(V+40.14)));}
  const ad=0.095*Math.exp(-0.01*(V-5))/(1+Math.exp(-0.072*(V-5)));
  const bd=0.07*Math.exp(-0.017*(V+44))/(1+Math.exp(0.05*(V+44)));
  const af=0.012*Math.exp(-0.008*(V+28))/(1+Math.exp(0.15*(V+28)));
  const bf=0.0065*Math.exp(-0.02*(V+30))/(1+Math.exp(-0.2*(V+30)));
  const aX=0.0005*Math.exp(0.083*(V+50))/(1+Math.exp(0.057*(V+50)));
  const bX=0.0013*Math.exp(-0.06*(V+20))/(1+Math.exp(-0.04*(V+20)));
  const c=currents(s);
  const ph=s.t%P.bcl;
  if(ph<dt) rest=V;
  const Ist=ph<0.5?-80:0;
  s.m=rl(s.m,amv,bm,dt);s.h=rl(s.h,ah,bh,dt);s.j=rl(s.j,aj,bj,dt);
  s.d=rl(s.d,ad,bd,dt);s.f=rl(s.f,af,bf,dt);s.X=rl(s.X,aX,bX,dt);
  s.Ca+=dt*(-1e-4*c.ICaL+0.07*(1e-4-s.Ca));
  if(s.Ca<1e-7)s.Ca=1e-7;
  s.V+=dt*(-(c.INa+c.ICaL+c.IK+c.IK1+c.IKp+c.Ib)+(-Ist));
  s.t+=dt;
  return c;
}

// medidas
let rest=-84.5,inAP=false,vpk=-90,tUp=0,apd=NaN,peakShown=NaN,restShown=NaN,pv=-84.5;
function measure(){
  const V=S.V;
  if(!inAP&&V>-30&&pv<=-30){inAP=true;vpk=V;tUp=S.t;}
  if(inAP){
    if(V>vpk)vpk=V;
    const lvl=rest+0.1*(vpk-rest);
    if(V<lvl&&S.t-tUp>5){apd=S.t-tUp;peakShown=vpk;restShown=rest;inAP=false;}
  }
  pv=V;
}

// buffers
const SDT=0.1; let buf={t:[],V:[],INa:[],ICaL:[],IK:[],IK1:[],Ca:[]};
function clearBuf(){for(const k in buf)buf[k]=[];}
function winMs(){return Math.min(Math.max(P.bcl*2,600),3000);}

function reset(){S=init();rest=-84.5;inAP=false;apd=NaN;peakShown=NaN;restShown=NaN;pv=-84.5;clearBuf();}

let acc=0,nextS=0;
function advance(simMs){
  const dt=0.01;let n=Math.round(simMs/dt);
  while(n-->0){
    const c=step(dt);measure();
    if(S.t>=nextS){
      nextS=S.t+SDT;
      buf.t.push(S.t);buf.V.push(S.V);buf.INa.push(c.INa);buf.ICaL.push(c.ICaL);buf.IK.push(c.IK);buf.IK1.push(c.IK1);buf.Ca.push(S.Ca);
    }
  }
  const N=Math.round(winMs()/SDT),ex=buf.t.length-N;
  if(ex>0)for(const k in buf)buf[k].splice(0,ex);
}

// dibujo
const cv=document.getElementById("cv"),cx=cv.getContext("2d"),cv2=document.getElementById("cv2"),cx2=cv2.getContext("2d");
const sel=document.getElementById("sel"),unit=document.getElementById("unit");
const units={INa:"µA/cm²",ICaL:"µA/cm²",IK:"µA/cm²",IK1:"µA/cm²",Ca:"mM"};
sel.onchange=()=>{unit.textContent=units[sel.value];};sel.onchange();
const css=n=>getComputedStyle(document.documentElement).getPropertyValue(n).trim();

function fit(c){const r=c.getBoundingClientRect(),d=window.devicePixelRatio||1;
  if(c.width!==Math.round(r.width*d)){c.width=Math.round(r.width*d);c.height=Math.round(r.height*d);}return d;}

function plot(c,x,arr,ymin,ymax,col,ticks,fmt){
  const d=fit(c),W=c.width,H=c.height,pl=46*d,pr=8*d,pt=8*d,pb=20*d;
  x.clearRect(0,0,W,H);x.font=(11*d)+"px system-ui";x.fillStyle=css("--mut");x.strokeStyle=css("--line");x.lineWidth=d;
  ticks.forEach(t=>{const y=pt+(1-(t-ymin)/(ymax-ymin))*(H-pt-pb);x.beginPath();x.moveTo(pl,y);x.lineTo(W-pr,y);x.stroke();x.textAlign="right";x.fillText(fmt(t),pl-4*d,y+4*d);});
  const T=buf.t;if(T.length<2)return;
  const t1=T[T.length-1],w=winMs(),t0=t1-w;
  x.textAlign="center";
  const step=w>1500?500:w>700?200:100;
  for(let tt=Math.ceil(t0/step)*step;tt<=t1;tt+=step){const xx=pl+(tt-t0)/w*(W-pl-pr);x.fillText(Math.round(tt)+" ms",xx,H-5*d);}
  x.strokeStyle=col;x.lineWidth=2*d;x.beginPath();
  for(let i=0;i<T.length;i++){
    const xx=pl+(T[i]-t0)/w*(W-pl-pr),yy=pt+(1-(arr[i]-ymin)/(ymax-ymin))*(H-pt-pb);
    i?x.lineTo(xx,yy):x.moveTo(xx,yy);
  }
  x.stroke();
}

function draw(){
  plot(cv,cx,buf.V,-100,60,css("--ap"),[-80,-40,0,40],v=>v+" mV");
  const k=sel.value,a=buf[k];let mn=Infinity,mx=-Infinity;
  for(const v of a){if(v<mn)mn=v;if(v>mx)mx=v;}
  if(!isFinite(mn)){mn=-1;mx=1;}
  const pad=(mx-mn)*.1||1e-6;mn-=pad;mx+=pad;
  const ticks=[mn+(mx-mn)*.2,mn+(mx-mn)*.5,mn+(mx-mn)*.8];
  const fm=k==="Ca"?v=>v.toExponential(1):v=>v.toFixed(Math.abs(mx-mn)<5?2:0);
  plot(cv2,cx2,a,mn,mx,css("--tr"),ticks,fm);
  document.getElementById("rV").textContent=S.V.toFixed(1);
  document.getElementById("rP").textContent=isNaN(peakShown)?"–":peakShown.toFixed(1);
  document.getElementById("rR").textContent=isNaN(restShown)?"–":restShown.toFixed(1);
  document.getElementById("rA").textContent=isNaN(apd)?"–":apd.toFixed(0);
}

let last=performance.now();
function loop(now){
  const dtw=Math.min(now-last,50);last=now;
  if(run)advance(dtw*P.spd);
  draw();requestAnimationFrame(loop);
}
document.getElementById("bp").onclick=e=>{run=!run;e.target.textContent=run?"Pausar":"Continuar";};
document.getElementById("br").onclick=reset;
document.getElementById("bz").onclick=()=>{P={...DEF};for(const k in outs)outs[k]();reset();};
requestAnimationFrame(t=>{last=t;loop(t);});
</script>
</body>
</html>