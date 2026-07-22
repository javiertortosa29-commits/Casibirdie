[index.html](https://github.com/user-attachments/files/30267839/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0"/>
  <title>Liga Match Play Casi Birdie</title>
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>⛳</text></svg>"/>
  <style>
    *{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
    :root{
      --bg:#0f2d1a;--surface:#1a4428;--card:#1e5030;--accent:#4ade80;
      --gold:#f5c518;--goldDk:#c9a800;--text:#f0faf2;--muted:#7db891;
      --border:#2d6b40;--red:#f87171;--win:#22c55e;
    }
    body{background:var(--bg);color:var(--text);font-family:'Segoe UI',system-ui,-apple-system,sans-serif;min-height:100vh;max-width:480px;margin:0 auto;padding-bottom:70px}
    #header{background:linear-gradient(135deg,var(--surface),var(--bg));padding:18px 16px 12px;border-bottom:1px solid var(--border);position:sticky;top:0;z-index:100}
    #header .row{display:flex;align-items:center;gap:10px}
    #header .title{font-size:17px;font-weight:800;color:var(--accent);letter-spacing:-.5px}
    #header .season{font-size:11px;color:var(--gold);font-weight:600}
    #progress-bar{margin-top:10px;background:var(--surface);border-radius:6px;height:6px;overflow:hidden}
    #progress-fill{height:100%;background:linear-gradient(90deg,var(--accent),var(--gold));border-radius:6px;transition:width .4s}
    #nav{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:480px;background:var(--surface);border-top:1px solid var(--border);display:flex;z-index:100}
    #nav button{flex:1;background:none;border:none;padding:10px 4px 8px;color:var(--muted);font-size:11px;font-weight:400;cursor:pointer;border-top:2px solid transparent;transition:all .2s}
    #nav button.active{color:var(--accent);font-weight:700;border-top-color:var(--accent)}
    #content{padding:12px 12px 0}
    .card{background:var(--card);border-radius:14px;padding:14px;border:1px solid var(--border);margin-bottom:8px}
    .btn{border:none;border-radius:10px;padding:10px 18px;font-weight:700;font-size:14px;cursor:pointer;transition:opacity .15s}
    .btn:active{opacity:.75}
    .btn-accent{background:var(--accent);color:var(--bg)}
    .btn-surface{background:var(--surface);color:var(--muted);border:1px solid var(--border)}
    .btn-gold{background:var(--gold);color:var(--bg)}
    .btn-red{background:var(--red);color:#fff}
    .btn-block{width:100%;display:block;margin-bottom:8px}
    .zones{display:flex;gap:6px;margin-bottom:12px;font-size:10px;font-weight:600}
    .zone{flex:1;text-align:center;border-radius:8px;padding:4px 2px}
    .zone-c{background:rgba(245,197,24,.15);color:var(--gold)}
    .zone-p{background:rgba(74,222,128,.1);color:var(--accent)}
    .zone-r{background:rgba(248,113,113,.1);color:var(--red)}
    .stand-row{border-radius:14px;padding:12px 14px;border:1px solid;margin-bottom:6px;cursor:pointer}
    .stand-inner{display:flex;align-items:center;gap:10px}
    .stand-detail{display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:6px;margin-top:10px;padding-top:10px;border-top:1px solid var(--border)}
    .stat-box{text-align:center;background:var(--surface);border-radius:8px;padding:6px 4px}
    .stat-box .val{font-size:18px;font-weight:800;color:var(--accent)}
    .stat-box .lbl{font-size:10px;color:var(--muted)}
    .jorn-sel{display:flex;align-items:center;gap:8px;margin-bottom:12px}
    .jorn-info{flex:1;text-align:center;background:var(--surface);border-radius:10px;padding:8px 0;border:1px solid var(--border)}
    .jorn-info .jname{font-weight:700;color:var(--accent)}
    .jorn-info .jsub{font-size:11px;color:var(--muted)}
    .match-header{display:flex;align-items:center;gap:8px}
    .match-p{flex:1;text-align:center;font-weight:700;font-size:14px}
    .result-row{display:flex;align-items:center;gap:8px;margin-top:8px}
    .result-side{flex:1;text-align:center;border-radius:8px;padding:4px 0;font-size:12px;font-weight:700}
    .result-mid{background:var(--surface);border-radius:8px;padding:4px 10px;font-weight:700;color:var(--accent);font-size:13px}
    .form-label{font-size:11px;color:var(--muted);margin-bottom:6px;font-weight:700}
    .winner-btns{display:flex;gap:6px;margin-bottom:12px}
    .winner-btn{flex:1;padding:8px 4px;border-radius:10px;border:none;cursor:pointer;font-weight:700;font-size:11px;background:var(--surface);color:var(--muted);transition:all .2s}
    .winner-btn.active{background:var(--accent);color:var(--bg)}
    .diff-grid{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:12px}
    .diff-btn{width:42px;height:38px;border-radius:8px;border:none;font-weight:700;font-size:14px;cursor:pointer;background:var(--surface);color:var(--muted);transition:all .2s}
    .diff-btn.active{background:var(--accent);color:var(--bg)}
    .form-actions{display:flex;gap:8px;margin-top:10px}
    .toggle-row{display:flex;gap:6px;margin-bottom:12px}
    .toggle-btn{flex:1;padding:8px 0;border-radius:10px;border:none;font-weight:700;font-size:12px;cursor:pointer;background:var(--surface);color:var(--muted);transition:all .2s}
    .toggle-btn.active{background:var(--accent);color:var(--bg)}
    select.player-sel{width:100%;background:var(--surface);color:var(--text);border:1px solid var(--border);border-radius:10px;padding:10px 12px;font-size:14px;margin-bottom:12px}
    .sec-title{font-weight:700;font-size:13px;margin-bottom:8px}
    .match-mini{display:flex;align-items:center;gap:8px;padding:8px 12px;background:var(--card);border-radius:10px;border:1px solid var(--border);margin-bottom:6px}
    .match-mini .mp{flex:1;font-size:11px;font-weight:600}
    .match-mini .mp.left{text-align:right}
    .match-mini .score{font-size:10px;color:var(--muted);min-width:52px;text-align:center}
    .j-title{font-size:11px;color:var(--muted);font-weight:700;margin-bottom:4px;padding-left:4px}
    .stats-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:12px}
    .stat-card{background:var(--card);border-radius:14px;padding:14px 8px;border:1px solid var(--border);text-align:center}
    .stat-card .big{font-size:26px;font-weight:800}
    .stat-card .lbl{font-size:11px;color:var(--muted);margin-top:2px}
    .wdl-bar{display:flex;border-radius:8px;overflow:hidden;height:28px;margin-bottom:8px}
    .wdl-seg{display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700}
    .hist-row{display:flex;align-items:center;gap:10px;background:var(--card);border-radius:12px;padding:10px 12px;border:1px solid var(--border);margin-bottom:6px}
    .out-dot{width:32px;height:32px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:800;flex-shrink:0}
    #sync{position:fixed;top:8px;right:12px;font-size:11px;color:var(--muted);z-index:200}
    #toast{position:fixed;bottom:80px;left:50%;transform:translateX(-50%) translateY(20px);background:var(--win);color:#fff;padding:10px 20px;border-radius:20px;font-weight:700;font-size:13px;opacity:0;transition:all .3s;z-index:300;white-space:nowrap}
    #toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
    #loading{position:fixed;inset:0;background:var(--bg);display:flex;flex-direction:column;align-items:center;justify-content:center;z-index:500;gap:12px}
    #loading .spin{font-size:40px;animation:spin 1.5s linear infinite}
    @keyframes spin{to{transform:rotate(360deg)}}
  </style>
</head>
<body>
<div id="loading">
  <div class="spin">⛳</div>
  <div style="color:var(--accent);font-size:18px;font-weight:700">Cargando liga...</div>
</div>
<div id="sync"></div>
<div id="toast"></div>
<div id="header">
  <div class="row">
    <span style="font-size:26px">⛳</span>
    <div>
      <div class="title">Liga Match Play Casi Birdie</div>
      <div class="season">17 Jugadores · Sep–Dic 2026</div>
    </div>
    <div style="margin-left:auto;text-align:right">
      <div style="font-size:20px;font-weight:800;color:var(--gold)" id="progress-count">0/136</div>
      <div style="font-size:10px;color:var(--muted)">partidos</div>
    </div>
  </div>
  <div id="progress-bar"><div id="progress-fill" style="width:0%"></div></div>
</div>
<div id="content"></div>
<nav id="nav">
  <button class="active" onclick="showTab('clasificacion')">🏆 Tabla</button>
  <button onclick="showTab('resultados')">⛳ Partidos</button>
  <button onclick="showTab('calendario')">📅 Calendario</button>
  <button onclick="showTab('estadisticas')">📊 Stats</button>
</nav>

<script type="module">
import{initializeApp}from"https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
import{getDatabase,ref,onValue,set}from"https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js";

// ═══ CONFIGURACIÓN FIREBASE — reemplaza con tus datos ═══════════════════════
const firebaseConfig={
  apiKey: "AIzaSyD0_KLRuIPkCBkGC_WDyRKKArIvhxoXu-8",
  authDomain: "liga-casi-birdie.firebaseapp.com",
  databaseURL: "https://liga-casi-birdie-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "liga-casi-birdie",
  storageBucket: "liga-casi-birdie.firebasestorage.app",
  messagingSenderId: "400141606913",
  appId: "1:400141606913:web:422d122b2f84eb2eae2000",
  measurementId: "G-1ZGQZN7RYV"
};
// ═══════════════════════════════════════════════════════════════════════════════

const app=initializeApp(firebaseConfig);
const db=getDatabase(app);
const rref=ref(db,"resultados_17");

window.results={};
window.currentTab="clasificacion";
window.currentJornada=0;
window.editingMatch=null;
window.editForm={winner:"p1",diff:""};
window.openStanding=null;
window.calView="jornadas";
window.calFilter="todos";
window.statsPlayer=PLAYERS[0];

onValue(rref,(snap)=>{
  window.results=snap.val()||{};
  refreshAll();
  document.getElementById("loading").style.display="none";
});

window.saveResult=async(key,p1,p2,winner,diff)=>{
  setSyncStatus("saving");
  try{
    await set(ref(db,`resultados_17/${key}`),{p1,p2,winner,diff:parseInt(diff)||0});
    setSyncStatus("saved");showToast("✓ Guardado");
    setTimeout(()=>setSyncStatus(""),2000);
  }catch(e){setSyncStatus("error");showToast("❌ Error al guardar");}
};

window.deleteResult=async(key)=>{
  setSyncStatus("saving");
  try{
    await set(ref(db,`resultados_17/${key}`),null);
    setSyncStatus("saved");showToast("🗑️ Borrado");
    setTimeout(()=>setSyncStatus(""),2000);
  }catch(e){setSyncStatus("error");}
};

function setSyncStatus(st){
  const el=document.getElementById("sync");
  el.className=st;
  el.textContent=st==="saving"?"Guardando…":st==="saved"?"✓ Guardado":st==="error"?"❌ Error":"";
  el.style.color=st==="saving"?"var(--gold)":st==="saved"?"var(--win)":st==="error"?"var(--red)":"var(--muted)";
}
</script>

<script>
const PLAYERS=["Manolo","José B.","Iñaki","Javi T.","Javier J.","Vicente B.","Fernando S.","Monty","Vicente G.","Fernando M.","Javier D.","Pedro","Vicente A.","Carlos","José M.","Pablo","Josep P."];
const BYES=["Manolo","Pablo","Carlos","Pedro","Fernando M.","Monty","Vicente B.","Javi T.","José B.","Josep P.","José M.","Vicente A.","Javier D.","Vicente G.","Fernando S.","Javier J.","Iñaki"];
const JORNADAS=[
  [["José B.","Josep P."],["Iñaki","Pablo"],["Javi T.","José M."],["Javier J.","Carlos"],["Vicente B.","Vicente A."],["Fernando S.","Pedro"],["Monty","Javier D."],["Vicente G.","Fernando M."]],
  [["Manolo","Josep P."],["José B.","José M."],["Iñaki","Carlos"],["Javi T.","Vicente A."],["Javier J.","Pedro"],["Vicente B.","Javier D."],["Fernando S.","Fernando M."],["Monty","Vicente G."]],
  [["Manolo","Pablo"],["Josep P.","José M."],["José B.","Vicente A."],["Iñaki","Pedro"],["Javi T.","Javier D."],["Javier J.","Fernando M."],["Vicente B.","Vicente G."],["Fernando S.","Monty"]],
  [["Manolo","José M."],["Pablo","Carlos"],["Josep P.","Vicente A."],["José B.","Javier D."],["Iñaki","Fernando M."],["Javi T.","Vicente G."],["Javier J.","Monty"],["Vicente B.","Fernando S."]],
  [["Manolo","Carlos"],["José M.","Vicente A."],["Pablo","Pedro"],["Josep P.","Javier D."],["José B.","Vicente G."],["Iñaki","Monty"],["Javi T.","Fernando S."],["Javier J.","Vicente B."]],
  [["Manolo","Vicente A."],["Carlos","Pedro"],["José M.","Javier D."],["Pablo","Fernando M."],["Josep P.","Vicente G."],["José B.","Fernando S."],["Iñaki","Vicente B."],["Javi T.","Javier J."]],
  [["Manolo","Pedro"],["Vicente A.","Javier D."],["Carlos","Fernando M."],["José M.","Vicente G."],["Pablo","Monty"],["Josep P.","Fernando S."],["José B.","Javier J."],["Iñaki","Javi T."]],
  [["Manolo","Javier D."],["Pedro","Fernando M."],["Vicente A.","Vicente G."],["Carlos","Monty"],["José M.","Fernando S."],["Pablo","Vicente B."],["Josep P.","Javier J."],["José B.","Iñaki"]],
  [["Manolo","Fernando M."],["Javier D.","Vicente G."],["Pedro","Monty"],["Vicente A.","Fernando S."],["Carlos","Vicente B."],["José M.","Javier J."],["Pablo","Javi T."],["Josep P.","Iñaki"]],
  [["Manolo","Vicente G."],["Fernando M.","Monty"],["Javier D.","Fernando S."],["Pedro","Vicente B."],["Vicente A.","Javier J."],["Carlos","Javi T."],["José M.","Iñaki"],["Pablo","José B."]],
  [["Manolo","Monty"],["Vicente G.","Fernando S."],["Fernando M.","Vicente B."],["Javier D.","Javier J."],["Pedro","Javi T."],["Vicente A.","Iñaki"],["Carlos","José B."],["Pablo","Josep P."]],
  [["Manolo","Fernando S."],["Monty","Vicente B."],["Vicente G.","Javier J."],["Fernando M.","Javi T."],["Javier D.","Iñaki"],["Pedro","José B."],["Carlos","Josep P."],["José M.","Pablo"]],
  [["Manolo","Vicente B."],["Fernando S.","Javier J."],["Monty","Javi T."],["Vicente G.","Iñaki"],["Fernando M.","José B."],["Pedro","Josep P."],["Vicente A.","Pablo"],["Carlos","José M."]],
  [["Manolo","Javier J."],["Vicente B.","Javi T."],["Fernando S.","Iñaki"],["Monty","José B."],["Fernando M.","Josep P."],["Javier D.","Pablo"],["Pedro","José M."],["Vicente A.","Carlos"]],
  [["Manolo","Javi T."],["Javier J.","Iñaki"],["Vicente B.","José B."],["Monty","Josep P."],["Vicente G.","Pablo"],["Fernando M.","José M."],["Javier D.","Carlos"],["Pedro","Vicente A."]],
  [["Manolo","Iñaki"],["Javi T.","José B."],["Vicente B.","Josep P."],["Fernando S.","Pablo"],["Monty","José M."],["Vicente G.","Carlos"],["Fernando M.","Vicente A."],["Javier D.","Pedro"]],
  [["Manolo","José B."],["Javi T.","Josep P."],["Javier J.","Pablo"],["Vicente B.","José M."],["Fernando S.","Carlos"],["Monty","Vicente A."],["Vicente G.","Pedro"],["Fernando M.","Javier D."]]
];
const TOTAL=JORNADAS.reduce((s,j)=>s+j.length,0);

function mKey(p1,p2,ji){return`j${ji}_${[p1,p2].sort().join("_").replace(/[^a-zA-Z0-9_]/g,"")}`;}

function standings(res){
  const s={};PLAYERS.forEach(p=>s[p]={w:0,d:0,l:0,pts:0,hoyos:0,played:0});
  Object.values(res||{}).forEach(r=>{
    if(!r||r.winner===undefined)return;
    const{p1,p2,winner,diff}=r;
    if(!s[p1]||!s[p2])return;
    s[p1].played++;s[p2].played++;s[p1].hoyos+=diff;s[p2].hoyos-=diff;
    if(winner==="p1"){s[p1].w++;s[p1].pts++;s[p2].l++;}
    else if(winner==="p2"){s[p2].w++;s[p2].pts++;s[p1].l++;}
    else{s[p1].d++;s[p2].d++;}
  });
  return Object.entries(s).map(([name,st])=>({name,...st}))
    .sort((a,b)=>b.pts-a.pts||b.hoyos-a.hoyos||a.name.localeCompare(b.name));
}

window.showTab=function(tab){
  window.currentTab=tab;
  document.querySelectorAll("#nav button").forEach((b,i)=>b.classList.toggle("active",["clasificacion","resultados","calendario","estadisticas"][i]===tab));
  render();
};
window.refreshAll=function(){render();updateHeader();};

function updateHeader(){
  const played=Object.keys(window.results||{}).length;
  document.getElementById("progress-count").textContent=`${played}/${TOTAL}`;
  document.getElementById("progress-fill").style.width=`${(played/TOTAL)*100}%`;
}

window.showToast=function(msg){
  const t=document.getElementById("toast");t.textContent=msg;t.classList.add("show");
  setTimeout(()=>t.classList.remove("show"),2000);
};

function render(){
  const t=window.currentTab;
  if(t==="clasificacion")renderClasificacion();
  else if(t==="resultados")renderResultados();
  else if(t==="calendario")renderCalendario();
  else renderEstadisticas();
}

// ── CLASIFICACIÓN ─────────────────────────────────────────────────────────────
function renderClasificacion(){
  const st=standings(window.results);
  const medals=["🥇","🥈","🥉"];
  const zStyle=pos=>{
    if(pos<=6)return"background:rgba(245,197,24,.08);border-color:rgba(245,197,24,.3)";
    if(pos<=10)return"background:rgba(74,222,128,.06);border-color:rgba(74,222,128,.2)";
    return"background:rgba(248,113,113,.05);border-color:rgba(248,113,113,.15)";
  };
  let h=`<div class="zones">
    <div class="zone zone-c">🏆 Campeones (1-6)</div>
    <div class="zone zone-p">⚡ Play-In (7-10)</div>
    <div class="zone zone-r">🎯 Cons. (11-17)</div>
  </div>`;
  st.forEach((p,i)=>{
    const pos=i+1,open=window.openStanding===p.name;
    h+=`<div class="stand-row" style="${zStyle(pos)}" onclick="toggleStand('${p.name.replace(/'/g,"\\'")}')">
      <div class="stand-inner">
        <div style="width:28px;text-align:center;font-size:${pos<=3?18:14}px;font-weight:700;color:${pos<=3?"var(--gold)":"var(--muted)"}">${pos<=3?medals[pos-1]:pos}</div>
        <div style="flex:1">
          <div style="font-weight:700;font-size:15px">${p.name}</div>
          <div style="font-size:11px;color:var(--muted);margin-top:1px">${p.played} jug · ${p.w}V ${p.d}E ${p.l}D</div>
        </div>
        <div style="text-align:right;margin-right:8px">
          <div style="font-size:22px;font-weight:800;color:var(--accent)">${p.pts}</div>
          <div style="font-size:10px;color:var(--muted)">pts</div>
        </div>
        <div style="text-align:right;min-width:40px">
          <div style="font-size:14px;font-weight:700;color:${p.hoyos>=0?"var(--win)":"var(--red)"}">${p.hoyos>0?"+":""}${p.hoyos}</div>
          <div style="font-size:10px;color:var(--muted)">hoyos</div>
        </div>
      </div>
      ${open?`<div class="stand-detail">
        ${[["Jugados",p.played],["Victorias",p.w],["Empates",p.d],["Derrotas",p.l]].map(([l,v])=>`<div class="stat-box"><div class="val">${v}</div><div class="lbl">${l}</div></div>`).join("")}
      </div>`:""}
    </div>`;
  });
  document.getElementById("content").innerHTML=h;
}
window.toggleStand=function(n){window.openStanding=window.openStanding===n?null:n;renderClasificacion();};

// ── RESULTADOS ────────────────────────────────────────────────────────────────
function renderResultados(){
  const ji=window.currentJornada;
  const jornada=JORNADAS[ji];const bye=BYES[ji];
  const done=jornada.filter(([a,b])=>window.results[mKey(a,b,ji)]).length;
  let pendJ=-1;
  for(let i=0;i<JORNADAS.length;i++){if(JORNADAS[i].some(([a,b])=>!window.results[mKey(a,b,i)])){pendJ=i;break;}}
  const ef=window.editForm;

  let h=`<div class="jorn-sel">
    <button class="btn btn-surface" style="padding:8px 14px" onclick="changeJ(${ji-1})">‹</button>
    <div class="jorn-info">
      <div class="jname">Jornada ${ji+1}</div>
      <div class="jsub">${done}/${jornada.length} · Descansa: <b style="color:var(--gold)">${bye}</b></div>
    </div>
    <button class="btn btn-surface" style="padding:8px 14px" onclick="changeJ(${ji+1})">›</button>
  </div>`;
  if(pendJ>=0&&pendJ!==ji) h+=`<button class="btn btn-gold btn-block" style="font-size:12px" onclick="changeJ(${pendJ})">Ir a jornada pendiente (${pendJ+1}) ⚡</button>`;

  jornada.forEach(([p1,p2])=>{
    const k=mKey(p1,p2,ji);const r=window.results[k];const isEd=window.editingMatch===k;
    const p1c=r?.winner==="p1"?"var(--win)":r?.winner==="draw"?"var(--gold)":"var(--text)";
    const p2c=r?.winner==="p2"?"var(--win)":r?.winner==="draw"?"var(--gold)":"var(--text)";
    const kSafe=k.replace(/'/g,"\\'");const p1S=p1.replace(/'/g,"\\'");const p2S=p2.replace(/'/g,"\\'");

    h+=`<div class="card">
      <div class="match-header">
        <div class="match-p" style="color:${p1c}">${p1}</div>
        <div style="font-size:11px;color:var(--muted)">vs</div>
        <div class="match-p" style="color:${p2c}">${p2}</div>
      </div>`;

    if(r&&!isEd){
      const p1side=r.winner==="p1"?`<span style="color:var(--win);font-weight:700">✓ Gana</span>`:r.winner==="draw"?`<span style="color:var(--gold)">½</span>`:`<span style="color:var(--muted)">—</span>`;
      const p2side=r.winner==="p2"?`<span style="color:var(--win);font-weight:700">✓ Gana</span>`:r.winner==="draw"?`<span style="color:var(--gold)">½</span>`:`<span style="color:var(--muted)">—</span>`;
      const mid=r.winner==="draw"?"Empate":`${r.diff} hoyo${r.diff!==1?"s":""}`;
      h+=`<div class="result-row">
        <div class="result-side" style="background:${r.winner==="p1"?"rgba(34,197,94,.15)":"rgba(0,0,0,.2)"}">${p1side}</div>
        <div class="result-mid">${mid}</div>
        <div class="result-side" style="background:${r.winner==="p2"?"rgba(34,197,94,.15)":"rgba(0,0,0,.2)"}">${p2side}</div>
      </div>`;
    }

    if(isEd){
      h+=`<div style="margin-top:12px">
        <div class="form-label">GANADOR</div>
        <div class="winner-btns">
          <button class="winner-btn ${ef.winner==="p1"?"active":""}" onclick="setW('${kSafe}','p1')">${p1}</button>
          <button class="winner-btn ${ef.winner==="draw"?"active":""}" onclick="setW('${kSafe}','draw')">Empate</button>
          <button class="winner-btn ${ef.winner==="p2"?"active":""}" onclick="setW('${kSafe}','p2')">${p2}</button>
        </div>
        ${ef.winner!=="draw"?`<div class="form-label">DIFERENCIA DE HOYOS</div>
        <div class="diff-grid">${[1,2,3,4,5,6,7,8,9].map(n=>`<button class="diff-btn ${ef.diff===String(n)?"active":""}" onclick="setD('${kSafe}','${n}')">${n}</button>`).join("")}</div>`:""}
        <div class="form-actions">
          <button class="btn btn-accent" style="flex:2" onclick="submitR('${kSafe}','${p1S}','${p2S}')">Guardar</button>
          ${r?`<button class="btn btn-red" style="flex:1" onclick="delR('${kSafe}')">Borrar</button>`:""}
          <button class="btn btn-surface" style="flex:1" onclick="cancelEd()">✕</button>
        </div>
      </div>`;
    }

    if(!isEd){
      h+=`<button class="btn ${r?"btn-surface":"btn-accent"} btn-block" style="margin-top:${r?8:10}px;font-size:12px" onclick="startEd('${kSafe}','${p1S}','${p2S}')">
        ${r?"✏️ Editar":"⛳ Introducir resultado"}
      </button>`;
    }
    h+=`</div>`;
  });
  document.getElementById("content").innerHTML=h;
}

window.changeJ=function(ji){if(ji<0||ji>16)return;window.currentJornada=ji;window.editingMatch=null;renderResultados();};
window.startEd=function(k,p1,p2){const r=window.results[k];window.editingMatch=k;window.editForm=r?{winner:r.winner,diff:String(r.diff)}:{winner:"p1",diff:""};renderResultados();};
window.cancelEd=function(){window.editingMatch=null;renderResultados();};
window.setW=function(k,w){window.editForm.winner=w;if(w==="draw")window.editForm.diff="0";renderResultados();};
window.setD=function(k,d){window.editForm.diff=d;renderResultados();};
window.submitR=async function(k,p1,p2){
  const{winner,diff}=window.editForm;
  if(winner!=="draw"&&(!diff||diff==="0")){showToast("⚠️ Elige diferencia de hoyos");return;}
  await window.saveResult(k,p1,p2,winner,winner==="draw"?0:diff);
  window.editingMatch=null;
};
window.delR=async function(k){await window.deleteResult(k);window.editingMatch=null;};

// ── CALENDARIO ────────────────────────────────────────────────────────────────
function renderCalendario(){
  const view=window.calView,filter=window.calFilter;
  const pending=[],played=[];
  JORNADAS.forEach((j,ji)=>j.forEach(([p1,p2])=>{
    const k=mKey(p1,p2,ji);const entry={ji,p1,p2,k,r:window.results[k]||null};
    (window.results[k]?played:pending).push(entry);
  }));
  const doF=arr=>filter==="todos"?arr:arr.filter(e=>e.p1===filter||e.p2===filter);
  const grp=arr=>{const g={};arr.forEach(e=>{if(!g[e.ji])g[e.ji]=[];g[e.ji].push(e);});return g;};
  const pF=doF(pending),dF=doF(played);
  let h=`<div class="toggle-row">
    <button class="toggle-btn ${view==="jornadas"?"active":""}" onclick="setCalView('jornadas')">Por jornada</button>
    <button class="toggle-btn ${view==="jugador"?"active":""}" onclick="setCalView('jugador')">Por jugador</button>
  </div>`;
  if(view==="jugador"){
    h+=`<select class="player-sel" onchange="setCalFilter(this.value)">
      <option value="todos">Todos los jugadores</option>
      ${[...PLAYERS].sort().map(p=>`<option value="${p}" ${filter===p?"selected":""}>${p}</option>`).join("")}
    </select>`;
  }
  h+=`<div class="sec-title" style="color:var(--gold)">⏳ Pendientes (${pF.length})</div>`;
  if(pF.length===0) h+=`<div class="card" style="text-align:center;color:var(--win)">✓ Sin partidos pendientes${filter!=="todos"?" para este jugador":""}</div>`;
  else Object.entries(grp(pF)).forEach(([ji,ms])=>{
    h+=`<div class="j-title">JORNADA ${parseInt(ji)+1} · Descansa: ${BYES[parseInt(ji)]}</div>`;
    ms.forEach(e=>{h+=`<div class="match-mini"><span class="mp left">${e.p1}</span><span class="score">vs</span><span class="mp">${e.p2}</span></div>`;});
  });
  if(dF.length>0){
    h+=`<div class="sec-title" style="color:var(--accent);margin-top:12px">✓ Jugados (${dF.length})</div>`;
    Object.entries(grp(dF)).forEach(([ji,ms])=>{
      h+=`<div class="j-title">JORNADA ${parseInt(ji)+1}</div>`;
      ms.forEach(e=>{
        const sc=e.r?.winner==="draw"?"Emp":e.r?.winner==="p1"?`+${e.r.diff}h`:`-${e.r.diff}h`;
        const p1c=e.r?.winner==="p1"?"var(--win)":e.r?.winner==="draw"?"var(--gold)":"var(--muted)";
        const p2c=e.r?.winner==="p2"?"var(--win)":e.r?.winner==="draw"?"var(--gold)":"var(--muted)";
        h+=`<div class="match-mini" style="opacity:.7"><span class="mp left" style="color:${p1c}">${e.p1}</span><span class="score">${sc}</span><span class="mp" style="color:${p2c}">${e.p2}</span></div>`;
      });
    });
  }
  document.getElementById("content").innerHTML=h;
}
window.setCalView=function(v){window.calView=v;if(v==="jornadas")window.calFilter="todos";renderCalendario();};
window.setCalFilter=function(v){window.calFilter=v;renderCalendario();};

// ── ESTADÍSTICAS ──────────────────────────────────────────────────────────────
function renderEstadisticas(){
  const st=standings(window.results);
  const sel=window.statsPlayer;
  const p=st.find(s=>s.name===sel);
  const pos=st.findIndex(s=>s.name===sel)+1;
  const pct=p?.played?Math.round((p.w/p.played)*100):0;
  const history=[];
  JORNADAS.forEach((j,ji)=>j.forEach(([p1,p2])=>{
    if(p1!==sel&&p2!==sel)return;
    const k=mKey(p1,p2,ji);const r=window.results[k];if(!r)return;
    const isP1=p1===sel;const opp=isP1?p2:p1;
    let outcome;
    if(r.winner==="draw")outcome="draw";
    else if((r.winner==="p1"&&isP1)||(r.winner==="p2"&&!isP1))outcome="win";
    else outcome="lose";
    history.push({ji,opp,outcome,hoyo:outcome==="draw"?0:outcome==="win"?r.diff:-r.diff});
  }));
  const posCol=pos<=6?"var(--gold)":pos<=10?"var(--accent)":"var(--red)";
  let h=`<select class="player-sel" onchange="setStatP(this.value)">
    ${st.map(s=>`<option value="${s.name}" ${s.name===sel?"selected":""}>${s.name} — ${s.pts}pts (#${st.findIndex(x=>x.name===s.name)+1})</option>`).join("")}
  </select>`;
  if(p){
    h+=`<div class="stats-grid">
      <div class="stat-card"><div class="big" style="color:${posCol}">#${pos}</div><div class="lbl">Posición</div></div>
      <div class="stat-card"><div class="big" style="color:var(--accent)">${p.pts}</div><div class="lbl">Puntos</div></div>
      <div class="stat-card"><div class="big" style="color:${pct>=50?"var(--win)":"var(--red)"}">${pct}%</div><div class="lbl">% Victorias</div></div>
      <div class="stat-card"><div class="big" style="color:${p.hoyos>=0?"var(--win)":"var(--red)"}">${p.hoyos>0?"+":""}${p.hoyos}</div><div class="lbl">Dif. hoyos</div></div>
    </div>
    <div class="card" style="margin-bottom:12px">
      <div class="form-label">REGISTRO</div>
      <div class="wdl-bar">
        ${p.played===0?`<div class="wdl-seg" style="flex:1;background:var(--surface);color:var(--muted)">Sin partidos</div>`:`
          ${p.w>0?`<div class="wdl-seg" style="flex:${p.w};background:var(--win);color:#fff">${p.w}V</div>`:""}
          ${p.d>0?`<div class="wdl-seg" style="flex:${p.d};background:var(--gold);color:var(--bg)">${p.d}E</div>`:""}
          ${p.l>0?`<div class="wdl-seg" style="flex:${p.l};background:var(--red);color:#fff">${p.l}D</div>`:""}`}
      </div>
      <div style="font-size:11px;color:var(--muted);text-align:center">${p.played} de 16 partidos jugados</div>
    </div>
    <div class="sec-title">Historial de partidos</div>`;
    if(history.length===0) h+=`<div class="card" style="text-align:center;color:var(--muted);font-size:13px">Sin partidos jugados aún</div>`;
    history.forEach(hh=>{
      const cls=hh.outcome==="win"?"background:rgba(34,197,94,.2);color:var(--win)":hh.outcome==="lose"?"background:rgba(239,68,68,.2);color:var(--red)":"background:rgba(245,197,24,.2);color:var(--gold)";
      const sym=hh.outcome==="win"?"✓":hh.outcome==="lose"?"✗":"=";
      const col=hh.outcome==="win"?"var(--win)":hh.outcome==="lose"?"var(--red)":"var(--gold)";
      const res=hh.outcome==="draw"?"Empate":hh.hoyo>0?`+${hh.hoyo} hoyos`:`${hh.hoyo} hoyos`;
      h+=`<div class="hist-row">
        <div class="out-dot" style="${cls}">${sym}</div>
        <div style="flex:1"><div style="font-weight:600;font-size:13px">vs ${hh.opp}</div><div style="font-size:11px;color:var(--muted)">Jornada ${hh.ji+1}</div></div>
        <div style="font-weight:700;font-size:14px;color:${col}">${res}</div>
      </div>`;
    });
  }
  document.getElementById("content").innerHTML=h;
}
window.setStatP=function(p){window.statsPlayer=p;renderEstadisticas();};
</script>
</body>
</html>
