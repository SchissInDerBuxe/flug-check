[index.html](https://github.com/user-attachments/files/29835156/index.html)
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Flug-Check · Nürnberg → Rhodos</title>
<link rel="manifest" href="manifest.webmanifest">
<link rel="apple-touch-icon" href="icon-180.png">
<link rel="icon" type="image/png" sizes="192x192" href="icon-192.png">
<meta name="theme-color" content="#2f6f8f">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="Flug-Check">
<style>
  :root{
    --bg:#f2f6f9; --card:#ffffff; --ink:#26343f; --muted:#6b7c88;
    --g0:#2e9e6b; --g1:#b8a11c; --g2:#d97706; --g3:#c2564b;
    --accent:#2f6f8f; --line:#e3ebf1;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif;
    background:var(--bg); color:var(--ink); padding:24px 16px 48px; line-height:1.45;}
  .wrap{max-width:760px; margin:0 auto;}
  h1{font-size:1.35rem; font-weight:700; letter-spacing:-.01em;}
  .sub{color:var(--muted); font-size:.9rem; margin-top:4px;}
  .card{background:var(--card); border:1px solid var(--line); border-radius:16px;
    padding:18px 20px; margin-top:16px; box-shadow:0 1px 3px rgba(30,50,70,.05);}
  .controls{display:flex; flex-wrap:wrap; gap:10px; align-items:center;}
  .controls label{font-size:.85rem; color:var(--muted); margin-right:4px;}
  select,button{font:inherit; padding:8px 12px; border-radius:10px; border:1px solid var(--line);
    background:#fff; color:var(--ink); cursor:pointer;}
  button.primary{background:var(--accent); color:#fff; border-color:var(--accent);}
  button:hover{filter:brightness(.97);}
  .ampel{display:flex; align-items:center; gap:18px;}
  .dot{width:64px; height:64px; border-radius:50%; flex:0 0 auto;
    box-shadow:inset 0 -3px 6px rgba(0,0,0,.12);}
  .ampel h2{font-size:1.25rem;}
  .ampel p{color:var(--muted); font-size:.92rem; margin-top:2px;}
  .strip{display:flex; gap:4px; margin-top:14px;}
  .seg{flex:1; height:14px; border-radius:7px; background:#dde6ec;}
  .striplabels{display:flex; justify-content:space-between; color:var(--muted);
    font-size:.75rem; margin-top:6px;}
  .grid{display:grid; grid-template-columns:1fr 1fr; gap:16px;}
  @media(max-width:560px){.grid{grid-template-columns:1fr;}}
  .apt h3{font-size:.95rem;}
  .apt .big{font-size:1.6rem; margin:6px 0 2px;}
  .apt .meta{color:var(--muted); font-size:.85rem;}
  .kv{display:flex; justify-content:space-between; font-size:.88rem; padding:3px 0;
    border-bottom:1px dashed var(--line);}
  .kv:last-child{border-bottom:none;}
  .kv span:last-child{font-weight:600;}
  .legend{display:flex; flex-wrap:wrap; gap:12px; font-size:.78rem; color:var(--muted); margin-top:10px;}
  .legend i{display:inline-block; width:10px; height:10px; border-radius:50%; margin-right:5px;}
  .note{font-size:.82rem; color:var(--muted); margin-top:10px;}
  .facts li{font-size:.88rem; margin:6px 0 6px 18px;}
  .stand{font-size:.78rem; color:var(--muted); margin-top:14px; text-align:right;}
  .err{background:#fdf3f2; border-color:#f0d4d0; color:#8a4a42;}
  a{color:var(--accent);}
  .turblibtn{display:inline-block; text-decoration:none; background:var(--accent); color:#fff;
    padding:10px 16px; border-radius:10px; font-size:.92rem; margin-top:6px;}
  .badge{display:inline-block; font-size:.72rem; background:#eef4f8; color:var(--accent);
    border-radius:999px; padding:2px 10px; margin-left:8px; vertical-align:middle;}
  .sigok{display:flex; align-items:center; gap:10px; font-size:.95rem; font-weight:600; color:var(--g0);}
  .sigwarn{border-left:4px solid var(--g2); background:#fdf8f0; border-radius:8px;
    padding:10px 12px; margin-top:10px; font-size:.88rem;}
  .sigwarn b{display:block;}
  .sigwarn .m{color:var(--muted); font-size:.8rem; margin-top:2px;}
  .sigpending{color:var(--muted); font-size:.9rem;}
</style>
</head>
<body>
<div class="wrap">
  <h1>✈️ Flug-Check <span style="color:var(--muted); font-weight:400;">Nürnberg (NUE) → Rhodos (RHO)</span></h1>
  <div class="sub">Ruhig-Flieger-Dashboard · Höhenwind &amp; Gewitterlage entlang der Route, Wetter an beiden Flughäfen</div>

  <div class="card controls">
    <label>Flugtag</label>
    <select id="day"></select>
    <label>Abflug ca.</label>
    <select id="hour"></select>
    <button class="primary" id="reload">Aktualisieren</button>
    <span class="badge" id="reliab"></span>
  </div>

  <div class="card ampel" id="ampelcard">
    <div class="dot" id="dot" style="background:#cfd9e0;"></div>
    <div>
      <h2 id="verdict">Lade Wetterdaten …</h2>
      <p id="verdicttext">Einen Moment, ich hole die aktuellen Höhenwinde.</p>
    </div>
  </div>

  <div class="card">
    <h3>Route über Alpen · Balkan · Nordgriechenland · Ägäis <span class="badge">~3 h 45 Flugzeit</span></h3>
    <div class="strip" id="strip"></div>
    <div class="striplabels"><span>NUE Start</span><span>Alpen</span><span>Balkan</span><span>Nordgriechenl.</span><span>Ägäis</span><span>RHO Landung</span></div>
    <div class="legend">
      <span><i style="background:var(--g0)"></i>ruhig</span>
      <span><i style="background:var(--g1)"></i>leicht wackelig</span>
      <span><i style="background:var(--g2)"></i>mäßig</span>
      <span><i style="background:var(--g3)"></i>kräftig (Crew umfliegt sowas meist)</span>
    </div>
    <div class="note" id="gewitter"></div>
  </div>

  <div class="card" id="sigcard">
    <h3>Offizielle Warnlage entlang der Route <span class="badge">NOAA / Aviation Weather Center</span></h3>
    <div id="sigbody" style="margin-top:10px;"><span class="sigpending">Lade amtliche SIGMET-Warnungen …</span></div>
    <div class="note">SIGMETs sind amtliche Kurzfrist-Warnungen der Flugwetterdienste (Turbulenz, Gewitter, Leewellen) – sie gelten jeweils nur ca. 4 Stunden im Voraus. Aussagekräftig also vor allem <b>am Flugtag</b>; für spätere Tage einfach dann nochmal aktualisieren. Quelle: aviationweather.gov (NOAA, gemeinfrei &amp; kostenlos).</div>
  </div>

  <div class="grid">
    <div class="card apt">
      <h3>🛫 Nürnberg — Start</h3>
      <div class="big" id="nue-emoji">…</div>
      <div class="meta" id="nue-desc"></div>
      <div style="margin-top:10px;">
        <div class="kv"><span>Wind am Boden</span><span id="nue-wind">–</span></div>
        <div class="kv"><span>Böen</span><span id="nue-gust">–</span></div>
      </div>
    </div>
    <div class="card apt">
      <h3>🛬 Rhodos — Landung <span class="badge">Ortszeit +1 h</span></h3>
      <div class="big" id="rho-emoji">…</div>
      <div class="meta" id="rho-desc"></div>
      <div style="margin-top:10px;">
        <div class="kv"><span>Wind am Boden</span><span id="rho-wind">–</span></div>
        <div class="kv"><span>Böen</span><span id="rho-gust">–</span></div>
        <div class="kv"><span>Seitenwind auf Bahn 07/25</span><span id="rho-cross">–</span></div>
      </div>
    </div>
  </div>

  <div class="card">
    <h3>Offizielle Turbulenz-Prognose (NOAA GTG-Global)</h3>
    <p class="note">Die flächige NOAA-Turbulenzvorhersage für Europa (GTG-Global/WAFS) gibt es leider nur als Binär-Rohdaten für Wetterdienste – direkt einbindbar sind hier die amtlichen SIGMET-Warnungen oben. Aufbereitet für deinen konkreten Flug zeigt sie turbli (rechnet mit genau diesen NOAA-Daten und deinem Flugzeugtyp, ab 36 h vor Abflug): einfach <b>NUE</b> und <b>RHO</b> eingeben.</p>
    <a class="turblibtn" href="https://turbli.com/" target="_blank">turbli öffnen ↗</a>
  </div>

  <div class="card">
    <h3>Für den Kopf 🧘</h3>
    <ul class="facts">
      <li>Turbulenz ist ein <b>Komfortthema, kein Sicherheitsthema</b> – Tragflächen sind für ein Vielfaches der stärksten Böen ausgelegt.</li>
      <li>Deine Crew sieht Wetterzonen lange vorher und <b>umfliegt sie routinemäßig</b> – auch deshalb ist die Prognose oft „schlimmer“ als der Flug.</li>
      <li>Wenn's wackelt: <b>4-7-8-Atmung</b> – 4 s einatmen, 7 s halten, 8 s ausatmen, 4× wiederholen. Fuß fest auf den Boden, Blick auf den Horizont-Punkt am Bildschirm.</li>
    </ul>
  </div>

  <div class="stand" id="stand"></div>
</div>

<script>
const NUE=[49.4987,11.0669], RHO=[36.4054,28.0862];
const FLIGHT_H=3.75, N=7, RWY=[65,245], DAYS=6; // heute + 5 Tage
const LVL=[
 {c:'var(--g0)', t:'Ruhig', d:'Kaum Bewegung erwartet – Kaffee bleibt in der Tasse.'},
 {c:'var(--g1)', t:'Leicht wackelig', d:'Ein bisschen Zittern wie auf Kopfsteinpflaster – völlig normal auf dieser Strecke.'},
 {c:'var(--g2)', t:'Mäßig', d:'Spürbares Rütteln möglich. Für die Crew Routine – anschnallen, Getränk festhalten, das war’s.'},
 {c:'var(--g3)', t:'Kräftig', d:'Lebhafte Höhenwinde. Piloten planen um solche Zonen herum – rechne eher mit Umweg als mit Rodeo.'}
];
const WMO={0:['☀️','klar'],1:['🌤️','überwiegend klar'],2:['⛅','teils bewölkt'],3:['☁️','bedeckt'],
 45:['🌫️','Nebel'],48:['🌫️','Reifnebel'],51:['🌦️','leichter Niesel'],53:['🌦️','Niesel'],55:['🌧️','starker Niesel'],
 61:['🌦️','leichter Regen'],63:['🌧️','Regen'],65:['🌧️','starker Regen'],66:['🌧️','gefr. Regen'],67:['🌧️','gefr. Regen'],
 71:['🌨️','leichter Schnee'],73:['🌨️','Schnee'],75:['❄️','starker Schnee'],80:['🌦️','Schauer'],81:['🌧️','Schauer'],
 82:['⛈️','kräftige Schauer'],95:['⛈️','Gewitter'],96:['⛈️','Gewitter + Hagel'],99:['⛈️','Gewitter + Hagel']};

function slerp(a,b,f){
  const r=Math.PI/180, la1=a[0]*r, lo1=a[1]*r, la2=b[0]*r, lo2=b[1]*r;
  const d=2*Math.asin(Math.sqrt(Math.sin((la2-la1)/2)**2+Math.cos(la1)*Math.cos(la2)*Math.sin((lo2-lo1)/2)**2));
  const A=Math.sin((1-f)*d)/Math.sin(d), B=Math.sin(f*d)/Math.sin(d);
  const x=A*Math.cos(la1)*Math.cos(lo1)+B*Math.cos(la2)*Math.cos(lo2);
  const y=A*Math.cos(la1)*Math.sin(lo1)+B*Math.cos(la2)*Math.sin(lo2);
  const z=A*Math.sin(la1)+B*Math.sin(la2);
  return [Math.atan2(z,Math.sqrt(x*x+y*y))/r, Math.atan2(y,x)/r];
}
const pts=Array.from({length:N},(_,i)=>slerp(NUE,RHO,i/(N-1)));
const corridor=Array.from({length:25},(_,i)=>slerp(NUE,RHO,i/24));

const NEW='wind_speed_250hPa,wind_speed_300hPa,wind_speed_500hPa,cape,wind_speed_10m,wind_gusts_10m,wind_direction_10m,weather_code';
const OLD='windspeed_250hPa,windspeed_300hPa,windspeed_500hPa,cape,windspeed_10m,windgusts_10m,winddirection_10m,weathercode';
const KEYMAP={wind_speed_250hPa:'windspeed_250hPa',wind_speed_300hPa:'windspeed_300hPa',wind_speed_500hPa:'windspeed_500hPa',cape:'cape',
 wind_speed_10m:'windspeed_10m',wind_gusts_10m:'windgusts_10m',wind_direction_10m:'winddirection_10m',weather_code:'weathercode'};

async function fetchPoint(lat,lon){
  const base=`https://api.open-meteo.com/v1/forecast?latitude=${lat.toFixed(3)}&longitude=${lon.toFixed(3)}&forecast_days=${DAYS}&timezone=Europe%2FBerlin&hourly=`;
  let r=await fetch(base+NEW); let j=await r.json();
  if(j.error){ r=await fetch(base+OLD); j=await r.json();
    if(j.error) throw new Error(j.reason||'API-Fehler');
    const h={}; for(const[nk,ok]of Object.entries(KEYMAP)) h[nk]=j.hourly[ok]; h.time=j.hourly.time; j.hourly=h;
  }
  return j.hourly;
}
function lvlOf(jet,cape,shear){
  let l = jet<90?0 : jet<140?1 : jet<200?2 : 3;
  // Vertikale Windscherung (km/h pro km Höhe) – Haupttreiber von Klarluftturbulenz
  if(shear!=null){ const s = shear<14?0 : shear<20?1 : shear<27?2 : 3; l=Math.max(l,s); }
  if(cape>1000) l=Math.min(3,l+1);
  return l;
}
function cross(dir,spd){
  const d=Math.min(...RWY.map(h=>{let x=Math.abs(dir-h)%360; return x>180?360-x:x;}));
  return Math.round(spd*Math.sin(d*Math.PI/180));
}
function fillDays(){
  const s=document.getElementById('day'), names=['Heute','Morgen','Übermorgen'];
  for(let d=0;d<DAYS;d++){
    const o=document.createElement('option'); o.value=d;
    const dt=new Date(Date.now()+d*864e5);
    const label=d<3?names[d]:dt.toLocaleDateString('de-DE',{weekday:'long'});
    o.textContent=label+' '+dt.toLocaleDateString('de-DE',{day:'numeric',month:'numeric'});
    if(d===1)o.selected=true;
    s.appendChild(o);
  }
}
function fillHours(){
  const s=document.getElementById('hour');
  for(let h=5;h<=21;h++){const o=document.createElement('option');o.value=h;o.textContent=(h<10?'0':'')+h+':00';if(h===11)o.selected=true;s.appendChild(o);}
}
function setAmpel(l,extra){
  document.getElementById('dot').style.background=LVL[l].c;
  document.getElementById('verdict').textContent=LVL[l].t;
  document.getElementById('verdicttext').textContent=LVL[l].d+(extra||'');
}

/* ---------- Offizielle NOAA-SIGMET-Warnungen (aviationweather.gov) ---------- */
const SIG_URL='https://aviationweather.gov/api/data/isigmet?format=json';
// Die NOAA-API sendet keine CORS-Header – daher Fallback über freie CORS-Proxys.
const PROXIES=[
 u=>u,
 u=>'https://api.allorigins.win/raw?url='+encodeURIComponent(u),
 u=>'https://corsproxy.io/?url='+encodeURIComponent(u),
 u=>'https://api.codetabs.com/v1/proxy?quest='+encodeURIComponent(u)
];
async function fetchSigmets(){
  let lastErr;
  for(const wrap of PROXIES){
    try{
      const r=await fetch(wrap(SIG_URL),{signal:AbortSignal.timeout(9000)});
      if(!r.ok) throw new Error('HTTP '+r.status);
      const j=await r.json();
      if(Array.isArray(j)) return j;
      throw new Error('unerwartetes Format');
    }catch(e){ lastErr=e; }
  }
  throw lastErr||new Error('nicht erreichbar');
}
function inPoly(pt,poly){ // pt=[lat,lon], poly=[{lat,lon},...] – Ray-Casting
  let inside=false;
  for(let i=0,j=poly.length-1;i<poly.length;j=i++){
    const yi=poly[i].lat, xi=poly[i].lon, yj=poly[j].lat, xj=poly[j].lon;
    if(((yi>pt[0])!==(yj>pt[0])) && (pt[1] < (xj-xi)*(pt[0]-yi)/(yj-yi)+xi)) inside=!inside;
  }
  return inside;
}
function onRoute(sig){
  if(!Array.isArray(sig.coords)||sig.coords.length<3) return false;
  return corridor.some(p=>inPoly(p,sig.coords));
}
const HAZDE={TURB:['Turbulenz','⚠️'],TS:['Gewitter','⛈️'],TSGR:['Gewitter mit Hagel','⛈️'],MTW:['Leewellen über Bergen','🏔️']};
const QUALDE={SEV:'stark',MOD:'mäßig',EMBD:'eingelagert',FRQ:'häufig',ISOL:'vereinzelt',OCNL:'gelegentlich',SQL:'Linie'};
function renderSigmets(list){
  const body=document.getElementById('sigbody');
  const now=Date.now();
  const rel=list.filter(s=>HAZDE[s.hazard] && s.validTimeTo*1000>now && onRoute(s));
  if(rel.length===0){
    body.innerHTML='<div class="sigok">✅ <span>Keine aktive amtliche Warnung (Turbulenz/Gewitter) entlang der Route</span></div>';
    return;
  }
  body.innerHTML=rel.map(s=>{
    const h=HAZDE[s.hazard], q=QUALDE[s.qualifier]||s.qualifier||'';
    const fl=(s.base!=null&&s.top!=null)?`FL${Math.round(s.base/100)}–${Math.round(s.top/100)} (${Math.round(s.base*0.3048/100)/10}–${Math.round(s.top*0.3048/100)/10} km Höhe)`:'Höhe siehe Meldung';
    const till=new Date(s.validTimeTo*1000).toLocaleTimeString('de-DE',{hour:'2-digit',minute:'2-digit'});
    return `<div class="sigwarn"><b>${h[1]} ${q?q+'e ':''}${h[0]} · ${s.firName||''}</b>
      <span>${fl}</span><div class="m">gültig bis ${till} Uhr · Reiseflughöhe liegt meist bei FL350–390 – die Crew kennt diese Meldung und plant entsprechend</div></div>`;
  }).join('');
}
async function loadSigmets(){
  const body=document.getElementById('sigbody');
  body.innerHTML='<span class="sigpending">Lade amtliche SIGMET-Warnungen …</span>';
  try{ renderSigmets(await fetchSigmets()); }
  catch(e){ body.innerHTML='<span class="sigpending">Amtliche Warnlage gerade nicht abrufbar (Dienst/Proxy nicht erreichbar) – die Prognose oben funktioniert unabhängig davon. Später „Aktualisieren“ drücken.</span>'; }
}
/* --------------------------------------------------------------------------- */

async function run(){
  const day=+document.getElementById('day').value, dep=+document.getElementById('hour').value;
  document.getElementById('reliab').textContent = day<=1 ? 'gute Prognosegüte (<36 h)'
    : day<=2 ? 'ordentliche Prognose (~3 Tage)'
    : 'Tendenz ('+day+' Tage im Voraus – Details ändern sich noch)';
  document.getElementById('verdict').textContent='Lade Wetterdaten …';
  document.getElementById('verdicttext').textContent='Einen Moment, ich hole die aktuellen Höhenwinde.';
  loadSigmets();
  try{
    const data=await Promise.all(pts.map(p=>fetchPoint(p[0],p[1])));
    const strip=document.getElementById('strip'); strip.innerHTML='';
    let maxL=0, maxCape=0;
    data.forEach((h,i)=>{
      let idx=day*24+dep+Math.round(i*FLIGHT_H/(N-1)); idx=Math.min(idx,h.time.length-1);
      const jet=Math.max(h.wind_speed_250hPa[idx]??0,h.wind_speed_300hPa[idx]??0);
      const v500=(h.wind_speed_500hPa&&h.wind_speed_500hPa[idx]!=null)?h.wind_speed_500hPa[idx]:null;
      const shear=v500!=null?Math.max(0,jet-v500)/4.6:null; // ~4,6 km zwischen 500 u. 250 hPa
      const cape=h.cape[idx]??0; maxCape=Math.max(maxCape,cape);
      const l=lvlOf(jet,cape,shear); maxL=Math.max(maxL,l);
      const seg=document.createElement('div'); seg.className='seg';
      seg.style.background=LVL[l].c;
      seg.title=`Höhenwind ~${Math.round(jet)} km/h`+(shear!=null?` · Windscherung ~${Math.round(shear)} km/h pro km`:'');
      strip.appendChild(seg);
    });
    setAmpel(maxL, day>=3?' Hinweis: Auf '+day+' Tage ist das eine Tendenz – näher am Flugtag nochmal aktualisieren.':'');
    document.getElementById('gewitter').textContent = maxCape>1500
      ? '⚡ Erhöhte Gewitterneigung entlang der Route – solche Zellen werden großräumig umflogen, ggf. etwas längere Flugzeit.'
      : maxCape>800 ? '⛅ Etwas Quellbewölkung/Schauerneigung möglich – Standard im Sommer über den Bergen.'
      : '✅ Keine nennenswerte Gewitterneigung entlang der Route.';
    // Airports
    const apt=(h,pre,idx)=>{
      const wc=WMO[h.weather_code[idx]]||['🌡️','–'];
      document.getElementById(pre+'-emoji').textContent=wc[0];
      document.getElementById(pre+'-desc').textContent=wc[1];
      document.getElementById(pre+'-wind').textContent=Math.round(h.wind_speed_10m[idx])+' km/h';
      document.getElementById(pre+'-gust').textContent=Math.round(h.wind_gusts_10m[idx])+' km/h';
      return h;
    };
    apt(data[0],'nue',Math.min(day*24+dep,data[0].time.length-1));
    const aIdx=Math.min(day*24+dep+4,data[N-1].time.length-1);
    const hR=apt(data[N-1],'rho',aIdx);
    const cw=cross(hR.wind_direction_10m[aIdx],hR.wind_speed_10m[aIdx]);
    document.getElementById('rho-cross').textContent=cw+' km/h '+(cw<25?'(entspannt)':cw<45?'(normal, Piloten-Alltag)':'(sportlich, aber weit unter Limit)');
    document.getElementById('stand').textContent='Datenstand: '+new Date().toLocaleString('de-DE')+' · Quellen: Open-Meteo (Höhenwind 250/300/500 hPa, CAPE) + NOAA Aviation Weather Center (SIGMET) · Zeiten in deutscher Zeit';
  }catch(e){
    setAmpel(0); document.getElementById('dot').style.background='#cfd9e0';
    document.getElementById('verdict').textContent='Wetterdienst gerade nicht erreichbar';
    document.getElementById('verdicttext').textContent='Später nochmal „Aktualisieren“ drücken – oder direkt bei turbli schauen (Button unten).';
  }
}
fillDays();
fillHours();
document.getElementById('reload').onclick=run;
document.getElementById('day').onchange=run;
document.getElementById('hour').onchange=run;
run();
</script>
</body>
</html>
