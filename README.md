<!DOCTYPE html><html lang="en" data-theme="light"><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>220 kV Warud – Energy Audit</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&amp;family=JetBrains+Mono:wght@500;600;700&amp;display=swap" rel="stylesheet">
<style data-stitch-css-vh="4c986b6aad255cd1===
:root{
  --bg:#f1f5f9;
  --bg-accent:#e2ecf7;
  --surface:#ffffff;
  --surface-2:#f8fafc;
  --surface-3:#eef3f9;
  --ink:#0b1f38;
  --mut:#52677f;
  --line:#dbe4ef;
  --line-strong:#bfcee0;
  --navy:#07172b;
  --navy-2:#10325b;
  --blue:#125496;
  --blue-hover:#0e437a;
  --teal:#0d9488;
  --teal-hover:#0f766e;
  --teal-soft:#e6f7f5;
  --teal-ink:#0b6158;
  --imp:#edf5ff;
  --imp-border:#c4dcf7;
  --imp-ink:#11487e;
  --exp:#e8f8f3;
  --exp-border:#b9e8d8;
  --exp-ink:#0b644e;
  --bad:#c62828;
  --bad-bg:#fdecec;
  --warn:#fff9e6;
  --warn-border:#eed080;
  --warn-ink:#754f06;
  --readonly-bg:#edf2f7;
  --shadow-xs:0 1px 2px rgba(7,23,43,.04);
  --shadow-sm:0 2px 8px rgba(7,23,43,.05),0 1px 2px rgba(7,23,43,.03);
  --shadow-md:0 10px 28px rgba(7,23,43,.08),0 2px 6px rgba(7,23,43,.04);
  --sidebar-w:268px;
  --radius:14px;
  --radius-sm:10px;
  --chart-grid:#e1e9f2;
  --chart-axis:#8fa3b8;
  --chart-imp:#125496;
  --chart-exp:#0d9488;
  --font-sans:&#34;Inter&#34;,&#34;Segoe UI&#34;,system-ui,-apple-system,Arial,sans-serif;
  --font-mono:&#34;JetBrains Mono&#34;,ui-monospace,Consolas,monospace;
  box-sizing:border-box;
}
:root[data-theme=&#34;dark&#34;]{
  --bg:#07111e;
  --bg-accent:#0c1c31;
  --surface:#0e1b2e;
  --surface-2:#13243b;
  --surface-3:#192e4b;
  --ink:#ebf2fa;
  --mut:#93abc6;
  --line:#1f3450;
  --line-strong:#2f4a6e;
  --navy:#050e1a;
  --navy-2:#103057;
  --blue:#3894e6;
  --blue-hover:#54a5ee;
  --teal:#14b8a6;
  --teal-hover:#2dd4bf;
  --teal-soft:#0e3336;
  --teal-ink:#5eead4;
  --imp:#10253f;
  --imp-border:#234874;
  --imp-ink:#7cc2ff;
  --exp:#0d2c29;
  --exp-border:#1d544c;
  --exp-ink:#6ee7cf;
  --bad:#ff8080;
  --bad-bg:#38161b;
  --warn:#2c230c;
  --warn-border:#6b5218;
  --warn-ink:#ffd97d;
  --readonly-bg:#162840;
  --shadow-xs:0 1px 2px rgba(0,0,0,.22);
  --shadow-sm:0 2px 10px rgba(0,0,0,.3);
  --shadow-md:0 12px 32px rgba(0,0,0,.44);
  --chart-grid:#1b304a;
  --chart-axis:#6b85a1;
  --chart-imp:#4ba3f2;
  --chart-exp:#2dd4bf;
}
*{box-sizing:border-box}
html{
  scroll-padding-top:env(safe-area-inset-top,0px);
  -webkit-text-size-adjust:100%;
  max-width:100%;
  overflow-x:clip;
}
body{
  margin:0;
  width:100%;
  max-width:100%;
  overflow-x:clip;
  background:
    radial-gradient(1100px 420px at 78% -8%,var(--bg-accent),transparent 65%),
    var(--bg);
  color:var(--ink);
  font:14px/1.55 var(--font-sans);
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
  transition:background .2s ease,color .2s ease;
  -webkit-font-smoothing:antialiased;
}
/* App Shell */
.app-shell{
  display:flex;
  min-height:100vh;
  width:100%;
  max-width:100%;
}
/* Desktop SCADA Sidebar */
.sidebar{
  width:var(--sidebar-w);
  flex:0 0 var(--sidebar-w);
  background:
    radial-gradient(280px 220px at 20% 0%,rgba(20,184,166,.12),transparent 70%),
    linear-gradient(180deg,#061426 0%,#0b223f 55%,#081b33 100%);
  color:#e8f1fa;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  position:sticky;
  top:0;
  height:100vh;
  border-right:1px solid rgba(255,255,255,.08);
  box-shadow:4px 0 28px rgba(4,13,26,.22);
  z-index:40;
}
.brand{
  padding:20px 18px 16px;
  border-bottom:1px solid rgba(255,255,255,.09);
}
.brand-top{
  display:flex;
  align-items:center;
  gap:12px;
}
.brand-badge{
  width:42px;
  height:42px;
  border-radius:12px;
  background:linear-gradient(135deg,#0d9488 0%,#125496 100%);
  display:grid;
  place-items:center;
  color:#fff;
  flex:0 0 42px;
  box-shadow:0 4px 14px rgba(13,148,136,.35),inset 0 1px 0 rgba(255,255,255,.25);
}
.brand h1{
  margin:0;
  padding:0;
  border:0;
  font-size:15.5px;
  font-weight:750;
  line-height:1.2;
  color:#fff;
  letter-spacing:-.01em;
}
.brand p{
  margin:3px 0 0;
  font-size:11px;
  color:#9bb7d6;
  line-height:1.35;
}
.scada-pill{
  margin-top:13px;
  display:inline-flex;
  align-items:center;
  gap:8px;
  padding:5px 11px;
  border-radius:999px;
  background:rgba(255,255,255,.06);
  border:1px solid rgba(255,255,255,.12);
  font-size:11px;
  font-weight:600;
  color:#d3e5f8;
  letter-spacing:.01em;
}
.pulse-dot{
  width:8px;
  height:8px;
  border-radius:50%;
  background:#14b8a6;
  box-shadow:0 0 0 3px rgba(20,184,166,.26);
  flex:0 0 8px;
  animation:scadaPulse 2.4s infinite;
}
.pulse-dot.offline{
  background:#f59e0b;
  box-shadow:0 0 0 3px rgba(245,158,11,.24);
  animation:none;
}
@keyframes scadaPulse{
  0%,100%{box-shadow:0 0 0 3px rgba(20,184,166,.26)}
  50%{box-shadow:0 0 0 6px rgba(20,184,166,.08)}
}
/* Navigation Tabs */
.tabs{
  display:flex;
  flex-direction:column;
  gap:5px;
  padding:14px 12px;
  flex:1 1 auto;
  overflow-y:auto;
}
.tabs button{
  display:flex;
  align-items:center;
  gap:11px;
  width:100%;
  text-align:left;
  padding:10px 13px;
  border-radius:10px;
  border:1px solid transparent;
  background:transparent;
  color:#b6cce4;
  font-size:13px;
  font-weight:600;
  cursor:pointer;
  transition:background .15s,color .15s,border-color .15s,transform .12s;
  min-height:43px;
  box-shadow:none;
}
.tabs button svg{
  width:18px;
  height:18px;
  flex:0 0 18px;
  opacity:.82;
  transition:opacity .15s,color .15s;
}
.tabs button:hover{
  background:rgba(255,255,255,.08);
  color:#fff;
  border-color:rgba(255,255,255,.06);
  box-shadow:none;
}
.tabs button.on{
  background:linear-gradient(90deg,rgba(13,148,136,.26),rgba(18,84,150,.32));
  color:#fff;
  border-color:rgba(94,234,212,.35);
  box-shadow:inset 3px 0 0 #14b8a6,0 2px 8px rgba(0,0,0,.15);
}
.tabs button.on svg{
  opacity:1;
  color:#5eead4;
}
.sidebar-foot{
  padding:14px 16px;
  border-top:1px solid rgba(255,255,255,.09);
  display:flex;
  flex-direction:column;
  gap:10px;
}
.theme-btn{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:8px;
  width:100%;
  padding:9px 12px;
  border-radius:9px;
  background:rgba(255,255,255,.08);
  border:1px solid rgba(255,255,255,.15);
  color:#e9f2fb;
  font-size:12px;
  font-weight:650;
  cursor:pointer;
}
.theme-btn:hover{
  background:rgba(255,255,255,.15);
  border-color:rgba(255,255,255,.25);
}
.dev-credit{
  font-size:11px;
  color:#8da9c7;
  text-align:center;
  line-height:1.4;
}
.dev-credit b{color:#e2eefb;font-weight:650}
/* Workspace Column */
.workspace{
  flex:1 1 0%;
  min-width:0;
  width:100%;
  max-width:100%;
  display:flex;
  flex-direction:column;
}
/* Top Utility Header */
header.topbar{
  background:var(--surface);
  border-bottom:1px solid var(--line);
  padding:13px clamp(14px,2.4vw,28px);
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:14px;
  position:sticky;
  top:0;
  z-index:30;
  width:100%;
  max-width:100%;
  box-shadow:var(--shadow-xs);
  backdrop-filter:blur(8px);
}
.topbar-title{min-width:0}
.topbar-title h1{
  margin:0;
  padding:0;
  border:0;
  font-size:clamp(14.5px,1.7vw,19.5px);
  font-weight:750;
  color:var(--ink);
  letter-spacing:-.015em;
  line-height:1.25;
}
.topbar-title p{
  margin:2px 0 0;
  font-size:11.5px;
  color:var(--mut);
  display:flex;
  align-items:center;
  gap:8px;
  flex-wrap:wrap;
}
.topbar-actions{
  display:flex;
  align-items:center;
  gap:9px;
  flex-shrink:0;
}
.status-chip{
  display:inline-flex;
  align-items:center;
  gap:6px;
  padding:6px 12px;
  border-radius:999px;
  background:var(--teal-soft);
  color:var(--teal-ink);
  border:1px solid rgba(13,148,136,.28);
  font-size:11.5px;
  font-weight:700;
  white-space:nowrap;
}
.status-chip::before{
  content:&#34;&#34;;
  width:7px;
  height:7px;
  border-radius:50%;
  background:var(--teal);
}
.status-chip.local{
  background:var(--surface-2);
  color:var(--mut);
  border-color:var(--line-strong);
}
.status-chip.local::before{
  background:#f59e0b;
}
.mobile-theme-btn{
  display:none;
  align-items:center;
  justify-content:center;
  width:40px;
  height:40px;
  padding:0;
  border-radius:10px;
}
main{
  max-width:1460px;
  width:100%;
  min-width:0;
  margin:0 auto;
  padding:16px clamp(12px,2.2vw,28px) 36px;
}
/* KPI Summary Strip */
.kpi-grid{
  display:grid;
  grid-template-columns:repeat(4,minmax(0,1fr));
  gap:13px;
  margin-bottom:15px;
  width:100%;
}
.kpi-grid.hidden{display:none}
.kpi-card{
  background:var(--surface);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:14px 16px;
  box-shadow:var(--shadow-sm);
  position:relative;
  overflow:hidden;
  min-width:0;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  gap:7px;
  transition:transform .15s ease,box-shadow .15s ease;
}
.kpi-card:hover{
  transform:translateY(-1px);
  box-shadow:var(--shadow-md);
}
.kpi-card::before{
  content:&#34;&#34;;
  position:absolute;
  top:0;left:0;right:0;
  height:3px;
  background:linear-gradient(90deg,var(--blue),#2563eb);
}
.kpi-card.exp::before{background:linear-gradient(90deg,var(--teal),#10b981)}
.kpi-card.loss::before{background:linear-gradient(90deg,#d97706,#f59e0b)}
.kpi-card.loss.alert::before{background:linear-gradient(90deg,var(--bad),#ef4444)}
.kpi-card.month::before{background:linear-gradient(90deg,#125496,var(--teal))}
.kpi-head{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:8px;
}
.kpi-label{
  font-size:10.5px;
  font-weight:750;
  text-transform:uppercase;
  letter-spacing:.55px;
  color:var(--mut);
}
.kpi-ico{
  width:30px;
  height:30px;
  border-radius:9px;
  flex:0 0 30px;
  display:grid;
  place-items:center;
  background:var(--imp);
  color:var(--imp-ink);
  border:1px solid var(--imp-border);
}
.kpi-card.exp .kpi-ico{background:var(--exp);color:var(--exp-ink);border-color:var(--exp-border)}
.kpi-card.loss .kpi-ico{background:var(--warn);color:var(--warn-ink);border-color:var(--warn-border)}
.kpi-card.loss.alert .kpi-ico{background:var(--bad-bg);color:var(--bad);border-color:rgba(198,40,40,.3)}
.kpi-card.month .kpi-ico{background:var(--teal-soft);color:var(--teal-ink);border-color:rgba(13,148,136,.25)}
.kpi-val{
  font-size:clamp(17px,1.8vw,22px);
  font-weight:800;
  color:var(--ink);
  font-family:var(--font-mono);
  font-variant-numeric:tabular-nums;
  line-height:1.2;
  word-break:break-word;
  letter-spacing:-.02em;
}
.kpi-sub{
  font-size:11.5px;
  color:var(--mut);
  font-weight:500;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:6px;
}
.kpi-progress{
  width:100%;
  height:6px;
  border-radius:999px;
  background:var(--surface-3);
  overflow:hidden;
  margin-top:2px;
}
.kpi-progress &gt; span{
  display:block;
  height:100%;
  background:linear-gradient(90deg,var(--blue),var(--teal));
  border-radius:999px;
  transition:width .35s cubic-bezier(.4,0,.2,1);
}
/* Cards &amp; Controls */
.card{
  background:var(--surface);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:18px;
  margin-bottom:15px;
  box-shadow:var(--shadow-sm);
  width:100%;
  max-width:100%;
  min-width:0;
}
.card-head{
  display:flex;
  align-items:flex-start;
  justify-content:space-between;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:12px;
}
h2{
  margin:0 0 4px;
  padding:0;
  border:0;
  font-size:16.5px;
  font-weight:750;
  color:var(--ink);
  letter-spacing:-.01em;
  display:flex;
  align-items:center;
  gap:8px;
}
h3{margin:0 0 10px;padding:0;border:0;font-size:14.5px;font-weight:750;color:var(--ink)}
.sub{margin:0 0 12px;color:var(--mut);font-size:12.5px;line-height:1.55}
/* Audit Context Bar */
section.card.bar.context-bar{
  display:grid;
  grid-template-columns:minmax(140px,1fr) repeat(5,minmax(120px,1fr)) auto;
  align-items:end;
  gap:12px;
  padding:14px 18px;
  border-top:3px solid var(--teal);
}
section.card.bar.context-bar.hidden{display:none}
.context-primary{display:contents}
.context-extra{display:contents}
.context-primary &gt; label{order:1}
.context-extra &gt; label{order:2}
.context-primary &gt; button[data-act=&#34;saveAll&#34;]{order:3}
#st{order:4}
.context-toggle-btn{display:none}
.context-summary{display:none}
.bar{display:flex;flex-wrap:wrap;gap:11px;align-items:end;min-width:0}
.bar&gt;*{flex:1 1 155px;min-width:0}
label{
  display:flex;
  flex-direction:column;
  gap:5px;
  font-size:10.5px;
  font-weight:750;
  color:var(--mut);
  text-transform:uppercase;
  letter-spacing:.5px;
  min-width:0;
}
input,select,textarea,button{
  font:inherit;
  color:var(--ink);
  background:var(--surface-2);
  border:1px solid var(--line-strong);
  border-radius:var(--radius-sm);
  padding:8px 11px;
  min-width:0;
  max-width:100%;
}
input,select,textarea{
  width:100%;
  text-transform:none;
  font-weight:500;
  letter-spacing:0;
  min-height:42px;
  transition:border-color .15s,box-shadow .15s,background .15s;
}
input[type=&#34;number&#34;]{
  font-family:var(--font-mono);
  font-variant-numeric:tabular-nums;
  font-weight:600;
  font-size:13.5px;
}
input:focus,select:focus,textarea:focus{
  outline:none;
  border-color:var(--teal);
  box-shadow:0 0 0 3px rgba(13,148,136,.18);
  background:var(--surface);
}
input[readonly]{
  background:var(--readonly-bg)!important;
  color:var(--mut)!important;
  cursor:default;
}
button{
  cursor:pointer;
  font-weight:650;
  min-height:42px;
  padding:8px 15px;
  background:var(--surface);
  transition:transform .1s,box-shadow .15s,background .15s,border-color .15s,filter .15s;
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:7px;
  box-shadow:var(--shadow-xs);
}
button:hover{background:var(--surface-2);border-color:var(--blue);box-shadow:var(--shadow-sm)}
button:active{transform:translateY(1px)}
button.p{
  background:linear-gradient(135deg,var(--navy-2),var(--blue));
  border-color:var(--blue);
  color:#fff;
  box-shadow:0 3px 10px rgba(18,84,150,.24);
}
button.p:hover{filter:brightness(1.07);border-color:var(--blue)}
button.teal{
  background:linear-gradient(135deg,#0f766e,var(--teal));
  border-color:var(--teal);
  color:#fff;
  box-shadow:0 3px 10px rgba(13,148,136,.24);
}
button.teal:hover{filter:brightness(1.07)}
button.d{
  color:var(--bad);
  border-color:rgba(198,40,40,.35);
  background:var(--bad-bg);
}
button.d:hover{filter:brightness(.96);border-color:var(--bad)}
#st{
  grid-column:1/-1;
  font-size:12px;
  font-weight:650;
  color:var(--teal-ink);
  padding:6px 10px;
  border-radius:8px;
  background:var(--teal-soft);
  border:1px solid rgba(13,148,136,.22);
}
#st:empty{display:none}
/* Views */
.view{display:none;min-width:0;max-width:100%;animation:fadeSlide .18s ease-out}
.view.on{display:block}
@keyframes fadeSlide{from{opacity:.55;transform:translateY(4px)}to{opacity:1;transform:none}}
/* Entry Bay Cards */
.two{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:15px;width:100%}
.two &gt; *{min-width:0}
.f2{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:11px;margin-bottom:10px;width:100%}
.f2 &gt; *{min-width:0}
.side{
  border:1px solid var(--line);
  border-radius:13px;
  padding:16px;
  min-width:0;
  box-shadow:var(--shadow-xs);
}
.side.i{
  background:linear-gradient(165deg,var(--imp) 0%,var(--surface) 65%);
  border-color:var(--imp-border);
  border-top:3px solid var(--blue);
}
.side.e{
  background:linear-gradient(165deg,var(--exp) 0%,var(--surface) 65%);
  border-color:var(--exp-border);
  border-top:3px solid var(--teal);
}
.side h3{
  margin:0 0 13px;
  font-size:14px;
  display:flex;
  align-items:center;
  gap:8px;
  flex-wrap:wrap;
}
.side.i h3{color:var(--imp-ink)}
.side.e h3{color:var(--exp-ink)}
.side-tag{
  font-size:10px;
  font-weight:800;
  padding:3px 9px;
  border-radius:999px;
  text-transform:uppercase;
  letter-spacing:.55px;
  margin-left:auto;
}
.side.i .side-tag{background:var(--imp-border);color:var(--imp-ink)}
.side.e .side-tag{background:var(--exp-border);color:var(--exp-ink)}
.pv{
  margin-top:12px;
  font-size:12.5px;
  border-top:1px dashed var(--line-strong);
  padding-top:10px;
  color:var(--mut);
  line-height:1.7;
  font-variant-numeric:tabular-nums;
}
.pv b{
  color:var(--ink);
  font-family:var(--font-mono);
  font-weight:700;
}
.neg{color:var(--bad)!important;font-weight:750}
.mut{color:var(--mut)}
.advanced-entry{
  margin-top:10px;
  border:1px dashed var(--line-strong);
  border-radius:10px;
  background:var(--surface);
  overflow:hidden;
}
.advanced-entry summary{
  list-style:none;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:8px;
  padding:10px 12px;
  cursor:pointer;
  color:var(--ink);
  font-size:12px;
  font-weight:700;
  transition:background .15s;
}
.advanced-entry summary:hover{background:var(--surface-2)}
.advanced-entry summary::-webkit-details-marker{display:none}
.advanced-entry summary::after{content:&#34;＋&#34;;font-size:15px;color:var(--teal);margin-left:auto}
.advanced-entry[open] summary::after{content:&#34;−&#34;}
.advanced-entry summary small{font-size:10.5px;font-weight:550;color:var(--mut)}
.advanced-fields{
  padding:4px 12px 12px;
  display:grid;
  grid-template-columns:minmax(0,1fr) minmax(0,1fr);
  gap:10px;
}
.advanced-fields label:last-child{grid-column:1/-1}
.bay-badge{
  display:inline-flex;
  align-items:center;
  gap:6px;
  padding:5px 12px;
  border-radius:999px;
  font-size:11px;
  font-weight:700;
  background:var(--surface-2);
  border:1px solid var(--line-strong);
  color:var(--mut);
}
.bay-badge.saved{background:var(--teal-soft);border-color:rgba(13,148,136,.32);color:var(--teal-ink)}
.bay-badge.replaced{background:var(--warn);border-color:var(--warn-border);color:var(--warn-ink)}
.acts{display:flex;flex-wrap:wrap;gap:9px;margin-top:14px}
/* Stat grids inside Report &amp; Monthly */
.stats{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(155px,1fr));
  gap:11px;
  margin-bottom:14px;
}
.stat{
  background:var(--surface-2);
  border:1px solid var(--line);
  border-radius:11px;
  padding:12px 14px;
  min-width:0;
}
.stat small{
  display:block;
  font-size:10px;
  font-weight:750;
  text-transform:uppercase;
  letter-spacing:.5px;
  color:var(--mut);
}
.stat b{
  display:block;
  margin-top:5px;
  font-size:16.5px;
  font-weight:800;
  color:var(--ink);
  font-family:var(--font-mono);
  font-variant-numeric:tabular-nums;
}
/* Tables */
.tw{
  width:100%;
  max-width:100%;
  min-width:0;
  overflow-x:auto;
  -webkit-overflow-scrolling:touch;
  border:1px solid var(--line);
  border-radius:12px;
  background:var(--surface);
  box-shadow:var(--shadow-xs);
}
table{
  display:table;
  border-collapse:collapse;
  width:100%;
  margin:0;
  font-size:12.5px;
  font-variant-numeric:tabular-nums;
}
th,td{
  border:0;
  border-bottom:1px solid var(--line);
  border-right:1px solid var(--line);
  padding:9px 11px;
  text-align:right;
  white-space:nowrap;
}
th:last-child,td:last-child{border-right:0}
tr:last-child td{border-bottom:0}
th{
  background:var(--surface-3);
  color:var(--ink);
  text-align:center;
  font-size:10.5px;
  font-weight:750;
  text-transform:uppercase;
  letter-spacing:.4px;
}
td:first-child,th:first-child,.l{text-align:left;font-weight:550}
td small{display:block;color:var(--mut);font-size:10.5px;font-weight:500}
th.i{background:var(--imp);color:var(--imp-ink)}
th.e{background:var(--exp);color:var(--exp-ink)}
tbody tr:nth-child(even){background:var(--surface-2)}
tbody tr:hover{background:rgba(13,148,136,.07)}
.rep{min-width:1360px}
.flag{
  background:var(--warn);
  border:1px solid var(--warn-border);
  color:var(--warn-ink);
  border-radius:10px;
  padding:10px 14px;
  margin:8px 0;
  font-size:12.5px;
  font-weight:550;
  display:flex;
  align-items:flex-start;
  gap:8px;
}
.row3{display:grid;grid-template-columns:minmax(0,2fr) minmax(0,1fr) auto;gap:10px;margin-bottom:11px;align-items:end}
textarea{min-height:115px;font:12px/1.5 var(--font-mono)}
canvas#trendCanvas{
  width:100% !important;
  max-width:100%;
  min-width:0;
  height:320px;
  border:1px solid var(--line);
  border-radius:12px;
  background:var(--surface-2);
  display:block;
}
.chart-legend{
  display:flex;
  align-items:center;
  gap:20px;
  margin-top:11px;
  font-size:12px;
  font-weight:650;
  color:var(--mut);
}
.legend-item{display:inline-flex;align-items:center;gap:8px}
.legend-swatch{width:16px;height:4px;border-radius:99px}
.app-footer{
  text-align:center;
  padding:18px 12px 26px;
  font-size:12px;
  color:var(--mut);
}
.app-footer b{color:var(--ink)}
/* Responsive Breakpoints */
@media(max-width:1180px){
  .kpi-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
  section.card.bar.context-bar{grid-template-columns:repeat(3,minmax(0,1fr))}
}
@media(max-width:900px){
  .app-shell{flex-direction:column;padding-bottom:76px}
  .sidebar{display:contents}
  .brand,.sidebar-foot{display:none}
  .mobile-theme-btn{display:inline-flex}
  /* Compact Bottom Navigation */
  .tabs{
    position:fixed;
    left:0;right:0;bottom:0;
    z-index:80;
    flex-direction:row;
    justify-content:space-around;
    align-items:stretch;
    gap:3px;
    padding:6px 6px calc(6px + env(safe-area-inset-bottom,0px));
    background:var(--navy);
    border-top:1px solid rgba(255,255,255,.14);
    box-shadow:0 -8px 26px rgba(0,0,0,.26);
    overflow-x:hidden;
  }
  .tabs button{
    flex:1 1 0;
    min-width:0;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    gap:3px;
    padding:6px 3px;
    min-height:52px;
    font-size:10px;
    text-align:center;
    border-radius:9px;
  }
  .tabs button span{
    display:block;
    max-width:100%;
    overflow:hidden;
    text-overflow:ellipsis;
    white-space:nowrap;
  }
  .tabs button.on{
    box-shadow:none;
    background:rgba(20,184,166,.24);
    border-color:rgba(94,234,212,.38);
  }
  .tabs button svg{width:18px;height:18px;flex:0 0 18px}
  /* Compact collapsible context bar on mobile */
  section.card.bar.context-bar{
    display:block;
    padding:12px 13px;
    margin-bottom:12px;
  }
  .context-primary{
    display:grid;
    grid-template-columns:minmax(0,1fr) auto auto;
    gap:8px;
    align-items:end;
  }
  .context-primary &gt; label{order:0}
  .context-primary &gt; button[data-act=&#34;saveAll&#34;]{order:0;padding:8px 13px;white-space:nowrap}
  .context-toggle-btn{
    display:inline-flex;
    padding:8px 11px;
    font-size:12px;
    white-space:nowrap;
    background:var(--surface-2);
  }
  .context-summary{
    display:block;
    margin-top:8px;
    font-size:11.5px;
    color:var(--mut);
    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
  }
  .context-extra{
    display:none;
    grid-template-columns:repeat(2,minmax(0,1fr));
    gap:9px;
    margin-top:10px;
    padding-top:10px;
    border-top:1px dashed var(--line);
  }
  .context-extra &gt; label{order:0}
  section.card.bar.context-bar.open .context-extra{display:grid}
  section.card.bar.context-bar.open .context-summary{display:none}
  .context-extra &gt; label:nth-child(4){grid-column:1/-1}
  #st{display:block;margin-top:8px}
}
@media(max-width:720px){
  header.topbar{padding:11px 13px}
  .topbar-title p{font-size:11px}
  main{padding:11px 11px 26px}
  .two,.f2,.row3,.advanced-fields{grid-template-columns:minmax(0,1fr)}
  .stats{grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
  .card{padding:14px;border-radius:12px;margin-bottom:12px}
  .acts button{flex:1 1 100%}
  .kpi-grid{gap:9px;margin-bottom:12px}
  .kpi-card{padding:11px 12px;gap:5px}
  .kpi-ico{width:26px;height:26px;flex:0 0 26px}
  .kpi-ico svg{width:14px;height:14px}
  .kpi-val{font-size:16px}
  .kpi-sub{font-size:10.5px}
  canvas#trendCanvas{height:230px}
}
@media(max-width:420px){
  .status-chip{display:none}
  .context-primary{grid-template-columns:minmax(0,1fr) auto auto;gap:6px}
  .context-primary &gt; button[data-act=&#34;saveAll&#34;]{padding:8px 10px;font-size:12px}
  .context-toggle-btn{padding:8px 9px;font-size:11.5px}
}
/* Print Rules */
@media print{
  @page{size:A4 landscape;margin:8mm}
  body{background:#fff!important;color:#000!important;padding:0!important}
  .sidebar,.noprint,.kpi-grid,.app-footer,.mobile-theme-btn,.topbar-actions{display:none!important}
  .app-shell{display:block;padding:0}
  header.topbar{position:static;border:0;border-bottom:2px solid #000;box-shadow:none;padding:6px 0 10px;margin-bottom:10px;background:#fff}
  main{max-width:none;padding:0}
  .view{display:none!important}
  .view.on{display:block!important}
  body.print-combined #v-report,body.print-combined #v-loss{display:block!important}
  body.print-combined #v-entry,body.print-combined #v-hist,body.print-combined #v-setup,body.print-combined #v-monthly{display:none!important}
  body.print-combined #v-report,body.print-combined #v-loss{break-inside:avoid}
  body.print-combined #v-loss{break-before:page}
  .card{border:0;box-shadow:none;padding:4px 0;background:#fff}
  .tw{overflow:visible;border:1px solid #999;border-radius:0}
  .rep{min-width:0;font-size:8px}
  th,td{padding:3px 3px;white-space:normal;border-color:#999}
  tr[data-e=&#34;0&#34;]{display:none}
  .advanced-entry:not([open]) .advanced-fields{display:none}
}
">
:root{
  --bg:#f1f5f9;
  --bg-accent:#e2ecf7;
  --surface:#ffffff;
  --surface-2:#f8fafc;
  --surface-3:#eef3f9;
  --ink:#0b1f38;
  --mut:#52677f;
  --line:#dbe4ef;
  --line-strong:#bfcee0;
  --navy:#07172b;
  --navy-2:#10325b;
  --blue:#125496;
  --blue-hover:#0e437a;
  --teal:#0d9488;
  --teal-hover:#0f766e;
  --teal-soft:#e6f7f5;
  --teal-ink:#0b6158;
  --imp:#edf5ff;
  --imp-border:#c4dcf7;
  --imp-ink:#11487e;
  --exp:#e8f8f3;
  --exp-border:#b9e8d8;
  --exp-ink:#0b644e;
  --bad:#c62828;
  --bad-bg:#fdecec;
  --warn:#fff9e6;
  --warn-border:#eed080;
  --warn-ink:#754f06;
  --readonly-bg:#edf2f7;
  --shadow-xs:0 1px 2px rgba(7,23,43,.04);
  --shadow-sm:0 2px 8px rgba(7,23,43,.05),0 1px 2px rgba(7,23,43,.03);
  --shadow-md:0 10px 28px rgba(7,23,43,.08),0 2px 6px rgba(7,23,43,.04);
  --sidebar-w:268px;
  --radius:14px;
  --radius-sm:10px;
  --chart-grid:#e1e9f2;
  --chart-axis:#8fa3b8;
  --chart-imp:#125496;
  --chart-exp:#0d9488;
  --font-sans:"Inter","Segoe UI",system-ui,-apple-system,Arial,sans-serif;
  --font-mono:"JetBrains Mono",ui-monospace,Consolas,monospace;
  box-sizing:border-box;
}
:root[data-theme="dark"]{
  --bg:#07111e;
  --bg-accent:#0c1c31;
  --surface:#0e1b2e;
  --surface-2:#13243b;
  --surface-3:#192e4b;
  --ink:#ebf2fa;
  --mut:#93abc6;
  --line:#1f3450;
  --line-strong:#2f4a6e;
  --navy:#050e1a;
  --navy-2:#103057;
  --blue:#3894e6;
  --blue-hover:#54a5ee;
  --teal:#14b8a6;
  --teal-hover:#2dd4bf;
  --teal-soft:#0e3336;
  --teal-ink:#5eead4;
  --imp:#10253f;
  --imp-border:#234874;
  --imp-ink:#7cc2ff;
  --exp:#0d2c29;
  --exp-border:#1d544c;
  --exp-ink:#6ee7cf;
  --bad:#ff8080;
  --bad-bg:#38161b;
  --warn:#2c230c;
  --warn-border:#6b5218;
  --warn-ink:#ffd97d;
  --readonly-bg:#162840;
  --shadow-xs:0 1px 2px rgba(0,0,0,.22);
  --shadow-sm:0 2px 10px rgba(0,0,0,.3);
  --shadow-md:0 12px 32px rgba(0,0,0,.44);
  --chart-grid:#1b304a;
  --chart-axis:#6b85a1;
  --chart-imp:#4ba3f2;
  --chart-exp:#2dd4bf;
}
*{box-sizing:border-box}
html{
  scroll-padding-top:env(safe-area-inset-top,0px);
  -webkit-text-size-adjust:100%;
  max-width:100%;
  overflow-x:clip;
}
body{
  margin:0;
  width:100%;
  max-width:100%;
  overflow-x:clip;
  background:
    radial-gradient(1100px 420px at 78% -8%,var(--bg-accent),transparent 65%),
    var(--bg);
  color:var(--ink);
  font:14px/1.55 var(--font-sans);
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
  transition:background .2s ease,color .2s ease;
  -webkit-font-smoothing:antialiased;
}
/* App Shell */
.app-shell{
  display:flex;
  min-height:1024px;
  width:100%;
  max-width:100%;
}
/* Desktop SCADA Sidebar */
.sidebar{
  width:var(--sidebar-w);
  flex:0 0 var(--sidebar-w);
  background:
    radial-gradient(280px 220px at 20% 0%,rgba(20,184,166,.12),transparent 70%),
    linear-gradient(180deg,#061426 0%,#0b223f 55%,#081b33 100%);
  color:#e8f1fa;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  position:sticky;
  top:0;
  height:1024px;
  border-right:1px solid rgba(255,255,255,.08);
  box-shadow:4px 0 28px rgba(4,13,26,.22);
  z-index:40;
}
.brand{
  padding:20px 18px 16px;
  border-bottom:1px solid rgba(255,255,255,.09);
}
.brand-top{
  display:flex;
  align-items:center;
  gap:12px;
}
.brand-badge{
  width:42px;
  height:42px;
  border-radius:12px;
  background:linear-gradient(135deg,#0d9488 0%,#125496 100%);
  display:grid;
  place-items:center;
  color:#fff;
  flex:0 0 42px;
  box-shadow:0 4px 14px rgba(13,148,136,.35),inset 0 1px 0 rgba(255,255,255,.25);
}
.brand h1{
  margin:0;
  padding:0;
  border:0;
  font-size:15.5px;
  font-weight:750;
  line-height:1.2;
  color:#fff;
  letter-spacing:-.01em;
}
.brand p{
  margin:3px 0 0;
  font-size:11px;
  color:#9bb7d6;
  line-height:1.35;
}
.scada-pill{
  margin-top:13px;
  display:inline-flex;
  align-items:center;
  gap:8px;
  padding:5px 11px;
  border-radius:999px;
  background:rgba(255,255,255,.06);
  border:1px solid rgba(255,255,255,.12);
  font-size:11px;
  font-weight:600;
  color:#d3e5f8;
  letter-spacing:.01em;
}
.pulse-dot{
  width:8px;
  height:8px;
  border-radius:50%;
  background:#14b8a6;
  box-shadow:0 0 0 3px rgba(20,184,166,.26);
  flex:0 0 8px;
  animation:scadaPulse 2.4s infinite;
}
.pulse-dot.offline{
  background:#f59e0b;
  box-shadow:0 0 0 3px rgba(245,158,11,.24);
  animation:none;
}
@keyframes scadaPulse{
  0%,100%{box-shadow:0 0 0 3px rgba(20,184,166,.26)}
  50%{box-shadow:0 0 0 6px rgba(20,184,166,.08)}
}
/* Navigation Tabs */
.tabs{
  display:flex;
  flex-direction:column;
  gap:5px;
  padding:14px 12px;
  flex:1 1 auto;
  overflow-y:auto;
}
.tabs button{
  display:flex;
  align-items:center;
  gap:11px;
  width:100%;
  text-align:left;
  padding:10px 13px;
  border-radius:10px;
  border:1px solid transparent;
  background:transparent;
  color:#b6cce4;
  font-size:13px;
  font-weight:600;
  cursor:pointer;
  transition:background .15s,color .15s,border-color .15s,transform .12s;
  min-height:43px;
  box-shadow:none;
}
.tabs button svg{
  width:18px;
  height:18px;
  flex:0 0 18px;
  opacity:.82;
  transition:opacity .15s,color .15s;
}
.tabs button:hover{
  background:rgba(255,255,255,.08);
  color:#fff;
  border-color:rgba(255,255,255,.06);
  box-shadow:none;
}
.tabs button.on{
  background:linear-gradient(90deg,rgba(13,148,136,.26),rgba(18,84,150,.32));
  color:#fff;
  border-color:rgba(94,234,212,.35);
  box-shadow:inset 3px 0 0 #14b8a6,0 2px 8px rgba(0,0,0,.15);
}
.tabs button.on svg{
  opacity:1;
  color:#5eead4;
}
.sidebar-foot{
  padding:14px 16px;
  border-top:1px solid rgba(255,255,255,.09);
  display:flex;
  flex-direction:column;
  gap:10px;
}
.theme-btn{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:8px;
  width:100%;
  padding:9px 12px;
  border-radius:9px;
  background:rgba(255,255,255,.08);
  border:1px solid rgba(255,255,255,.15);
  color:#e9f2fb;
  font-size:12px;
  font-weight:650;
  cursor:pointer;
}
.theme-btn:hover{
  background:rgba(255,255,255,.15);
  border-color:rgba(255,255,255,.25);
}
.dev-credit{
  font-size:11px;
  color:#8da9c7;
  text-align:center;
  line-height:1.4;
}
.dev-credit b{color:#e2eefb;font-weight:650}
/* Workspace Column */
.workspace{
  flex:1 1 0%;
  min-width:0;
  width:100%;
  max-width:100%;
  display:flex;
  flex-direction:column;
}
/* Top Utility Header */
header.topbar{
  background:var(--surface);
  border-bottom:1px solid var(--line);
  padding:13px clamp(14px,2.4vw,28px);
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:14px;
  position:sticky;
  top:0;
  z-index:30;
  width:100%;
  max-width:100%;
  box-shadow:var(--shadow-xs);
  backdrop-filter:blur(8px);
}
.topbar-title{min-width:0}
.topbar-title h1{
  margin:0;
  padding:0;
  border:0;
  font-size:clamp(14.5px,1.7vw,19.5px);
  font-weight:750;
  color:var(--ink);
  letter-spacing:-.015em;
  line-height:1.25;
}
.topbar-title p{
  margin:2px 0 0;
  font-size:11.5px;
  color:var(--mut);
  display:flex;
  align-items:center;
  gap:8px;
  flex-wrap:wrap;
}
.topbar-actions{
  display:flex;
  align-items:center;
  gap:9px;
  flex-shrink:0;
}
.status-chip{
  display:inline-flex;
  align-items:center;
  gap:6px;
  padding:6px 12px;
  border-radius:999px;
  background:var(--teal-soft);
  color:var(--teal-ink);
  border:1px solid rgba(13,148,136,.28);
  font-size:11.5px;
  font-weight:700;
  white-space:nowrap;
}
.status-chip::before{
  content:"";
  width:7px;
  height:7px;
  border-radius:50%;
  background:var(--teal);
}
.status-chip.local{
  background:var(--surface-2);
  color:var(--mut);
  border-color:var(--line-strong);
}
.status-chip.local::before{
  background:#f59e0b;
}
.mobile-theme-btn{
  display:none;
  align-items:center;
  justify-content:center;
  width:40px;
  height:40px;
  padding:0;
  border-radius:10px;
}
main{
  max-width:1460px;
  width:100%;
  min-width:0;
  margin:0 auto;
  padding:16px clamp(12px,2.2vw,28px) 36px;
}
/* KPI Summary Strip */
.kpi-grid{
  display:grid;
  grid-template-columns:repeat(4,minmax(0,1fr));
  gap:13px;
  margin-bottom:15px;
  width:100%;
}
.kpi-grid.hidden{display:none}
.kpi-card{
  background:var(--surface);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:14px 16px;
  box-shadow:var(--shadow-sm);
  position:relative;
  overflow:hidden;
  min-width:0;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  gap:7px;
  transition:transform .15s ease,box-shadow .15s ease;
}
.kpi-card:hover{
  transform:translateY(-1px);
  box-shadow:var(--shadow-md);
}
.kpi-card::before{
  content:"";
  position:absolute;
  top:0;left:0;right:0;
  height:3px;
  background:linear-gradient(90deg,var(--blue),#2563eb);
}
.kpi-card.exp::before{background:linear-gradient(90deg,var(--teal),#10b981)}
.kpi-card.loss::before{background:linear-gradient(90deg,#d97706,#f59e0b)}
.kpi-card.loss.alert::before{background:linear-gradient(90deg,var(--bad),#ef4444)}
.kpi-card.month::before{background:linear-gradient(90deg,#125496,var(--teal))}
.kpi-head{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:8px;
}
.kpi-label{
  font-size:10.5px;
  font-weight:750;
  text-transform:uppercase;
  letter-spacing:.55px;
  color:var(--mut);
}
.kpi-ico{
  width:30px;
  height:30px;
  border-radius:9px;
  flex:0 0 30px;
  display:grid;
  place-items:center;
  background:var(--imp);
  color:var(--imp-ink);
  border:1px solid var(--imp-border);
}
.kpi-card.exp .kpi-ico{background:var(--exp);color:var(--exp-ink);border-color:var(--exp-border)}
.kpi-card.loss .kpi-ico{background:var(--warn);color:var(--warn-ink);border-color:var(--warn-border)}
.kpi-card.loss.alert .kpi-ico{background:var(--bad-bg);color:var(--bad);border-color:rgba(198,40,40,.3)}
.kpi-card.month .kpi-ico{background:var(--teal-soft);color:var(--teal-ink);border-color:rgba(13,148,136,.25)}
.kpi-val{
  font-size:clamp(17px,1.8vw,22px);
  font-weight:800;
  color:var(--ink);
  font-family:var(--font-mono);
  font-variant-numeric:tabular-nums;
  line-height:1.2;
  word-break:break-word;
  letter-spacing:-.02em;
}
.kpi-sub{
  font-size:11.5px;
  color:var(--mut);
  font-weight:500;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:6px;
}
.kpi-progress{
  width:100%;
  height:6px;
  border-radius:999px;
  background:var(--surface-3);
  overflow:hidden;
  margin-top:2px;
}
.kpi-progress > span{
  display:block;
  height:100%;
  background:linear-gradient(90deg,var(--blue),var(--teal));
  border-radius:999px;
  transition:width .35s cubic-bezier(.4,0,.2,1);
}
/* Cards & Controls */
.card{
  background:var(--surface);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:18px;
  margin-bottom:15px;
  box-shadow:var(--shadow-sm);
  width:100%;
  max-width:100%;
  min-width:0;
}
.card-head{
  display:flex;
  align-items:flex-start;
  justify-content:space-between;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:12px;
}
h2{
  margin:0 0 4px;
  padding:0;
  border:0;
  font-size:16.5px;
  font-weight:750;
  color:var(--ink);
  letter-spacing:-.01em;
  display:flex;
  align-items:center;
  gap:8px;
}
h3{margin:0 0 10px;padding:0;border:0;font-size:14.5px;font-weight:750;color:var(--ink)}
.sub{margin:0 0 12px;color:var(--mut);font-size:12.5px;line-height:1.55}
/* Audit Context Bar */
section.card.bar.context-bar{
  display:grid;
  grid-template-columns:minmax(140px,1fr) repeat(5,minmax(120px,1fr)) auto;
  align-items:end;
  gap:12px;
  padding:14px 18px;
  border-top:3px solid var(--teal);
}
section.card.bar.context-bar.hidden{display:none}
.context-primary{display:contents}
.context-extra{display:contents}
.context-primary > label{order:1}
.context-extra > label{order:2}
.context-primary > button[data-act="saveAll"]{order:3}
#st{order:4}
.context-toggle-btn{display:none}
.context-summary{display:none}
.bar{display:flex;flex-wrap:wrap;gap:11px;align-items:end;min-width:0}
.bar>*{flex:1 1 155px;min-width:0}
label{
  display:flex;
  flex-direction:column;
  gap:5px;
  font-size:10.5px;
  font-weight:750;
  color:var(--mut);
  text-transform:uppercase;
  letter-spacing:.5px;
  min-width:0;
}
input,select,textarea,button{
  font:inherit;
  color:var(--ink);
  background:var(--surface-2);
  border:1px solid var(--line-strong);
  border-radius:var(--radius-sm);
  padding:8px 11px;
  min-width:0;
  max-width:100%;
}
input,select,textarea{
  width:100%;
  text-transform:none;
  font-weight:500;
  letter-spacing:0;
  min-height:42px;
  transition:border-color .15s,box-shadow .15s,background .15s;
}
input[type="number"]{
  font-family:var(--font-mono);
  font-variant-numeric:tabular-nums;
  font-weight:600;
  font-size:13.5px;
}
input:focus,select:focus,textarea:focus{
  outline:none;
  border-color:var(--teal);
  box-shadow:0 0 0 3px rgba(13,148,136,.18);
  background:var(--surface);
}
input[readonly]{
  background:var(--readonly-bg)!important;
  color:var(--mut)!important;
  cursor:default;
}
button{
  cursor:pointer;
  font-weight:650;
  min-height:42px;
  padding:8px 15px;
  background:var(--surface);
  transition:transform .1s,box-shadow .15s,background .15s,border-color .15s,filter .15s;
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:7px;
  box-shadow:var(--shadow-xs);
}
button:hover{background:var(--surface-2);border-color:var(--blue);box-shadow:var(--shadow-sm)}
button:active{transform:translateY(1px)}
button.p{
  background:linear-gradient(135deg,var(--navy-2),var(--blue));
  border-color:var(--blue);
  color:#fff;
  box-shadow:0 3px 10px rgba(18,84,150,.24);
}
button.p:hover{filter:brightness(1.07);border-color:var(--blue)}
button.teal{
  background:linear-gradient(135deg,#0f766e,var(--teal));
  border-color:var(--teal);
  color:#fff;
  box-shadow:0 3px 10px rgba(13,148,136,.24);
}
button.teal:hover{filter:brightness(1.07)}
button.d{
  color:var(--bad);
  border-color:rgba(198,40,40,.35);
  background:var(--bad-bg);
}
button.d:hover{filter:brightness(.96);border-color:var(--bad)}
#st{
  grid-column:1/-1;
  font-size:12px;
  font-weight:650;
  color:var(--teal-ink);
  padding:6px 10px;
  border-radius:8px;
  background:var(--teal-soft);
  border:1px solid rgba(13,148,136,.22);
}
#st:empty{display:none}
/* Views */
.view{display:none;min-width:0;max-width:100%;animation:fadeSlide .18s ease-out}
.view.on{display:block}
@keyframes fadeSlide{from{opacity:.55;transform:translateY(4px)}to{opacity:1;transform:none}}
/* Entry Bay Cards */
.two{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:15px;width:100%}
.two > *{min-width:0}
.f2{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:11px;margin-bottom:10px;width:100%}
.f2 > *{min-width:0}
.side{
  border:1px solid var(--line);
  border-radius:13px;
  padding:16px;
  min-width:0;
  box-shadow:var(--shadow-xs);
}
.side.i{
  background:linear-gradient(165deg,var(--imp) 0%,var(--surface) 65%);
  border-color:var(--imp-border);
  border-top:3px solid var(--blue);
}
.side.e{
  background:linear-gradient(165deg,var(--exp) 0%,var(--surface) 65%);
  border-color:var(--exp-border);
  border-top:3px solid var(--teal);
}
.side h3{
  margin:0 0 13px;
  font-size:14px;
  display:flex;
  align-items:center;
  gap:8px;
  flex-wrap:wrap;
}
.side.i h3{color:var(--imp-ink)}
.side.e h3{color:var(--exp-ink)}
.side-tag{
  font-size:10px;
  font-weight:800;
  padding:3px 9px;
  border-radius:999px;
  text-transform:uppercase;
  letter-spacing:.55px;
  margin-left:auto;
}
.side.i .side-tag{background:var(--imp-border);color:var(--imp-ink)}
.side.e .side-tag{background:var(--exp-border);color:var(--exp-ink)}
.pv{
  margin-top:12px;
  font-size:12.5px;
  border-top:1px dashed var(--line-strong);
  padding-top:10px;
  color:var(--mut);
  line-height:1.7;
  font-variant-numeric:tabular-nums;
}
.pv b{
  color:var(--ink);
  font-family:var(--font-mono);
  font-weight:700;
}
.neg{color:var(--bad)!important;font-weight:750}
.mut{color:var(--mut)}
.advanced-entry{
  margin-top:10px;
  border:1px dashed var(--line-strong);
  border-radius:10px;
  background:var(--surface);
  overflow:hidden;
}
.advanced-entry summary{
  list-style:none;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:8px;
  padding:10px 12px;
  cursor:pointer;
  color:var(--ink);
  font-size:12px;
  font-weight:700;
  transition:background .15s;
}
.advanced-entry summary:hover{background:var(--surface-2)}
.advanced-entry summary::-webkit-details-marker{display:none}
.advanced-entry summary::after{content:"＋";font-size:15px;color:var(--teal);margin-left:auto}
.advanced-entry[open] summary::after{content:"−"}
.advanced-entry summary small{font-size:10.5px;font-weight:550;color:var(--mut)}
.advanced-fields{
  padding:4px 12px 12px;
  display:grid;
  grid-template-columns:minmax(0,1fr) minmax(0,1fr);
  gap:10px;
}
.advanced-fields label:last-child{grid-column:1/-1}
.bay-badge{
  display:inline-flex;
  align-items:center;
  gap:6px;
  padding:5px 12px;
  border-radius:999px;
  font-size:11px;
  font-weight:700;
  background:var(--surface-2);
  border:1px solid var(--line-strong);
  color:var(--mut);
}
.bay-badge.saved{background:var(--teal-soft);border-color:rgba(13,148,136,.32);color:var(--teal-ink)}
.bay-badge.replaced{background:var(--warn);border-color:var(--warn-border);color:var(--warn-ink)}
.acts{display:flex;flex-wrap:wrap;gap:9px;margin-top:14px}
/* Stat grids inside Report & Monthly */
.stats{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(155px,1fr));
  gap:11px;
  margin-bottom:14px;
}
.stat{
  background:var(--surface-2);
  border:1px solid var(--line);
  border-radius:11px;
  padding:12px 14px;
  min-width:0;
}
.stat small{
  display:block;
  font-size:10px;
  font-weight:750;
  text-transform:uppercase;
  letter-spacing:.5px;
  color:var(--mut);
}
.stat b{
  display:block;
  margin-top:5px;
  font-size:16.5px;
  font-weight:800;
  color:var(--ink);
  font-family:var(--font-mono);
  font-variant-numeric:tabular-nums;
}
/* Tables */
.tw{
  width:100%;
  max-width:100%;
  min-width:0;
  overflow-x:auto;
  -webkit-overflow-scrolling:touch;
  border:1px solid var(--line);
  border-radius:12px;
  background:var(--surface);
  box-shadow:var(--shadow-xs);
}
table{
  display:table;
  border-collapse:collapse;
  width:100%;
  margin:0;
  font-size:12.5px;
  font-variant-numeric:tabular-nums;
}
th,td{
  border:0;
  border-bottom:1px solid var(--line);
  border-right:1px solid var(--line);
  padding:9px 11px;
  text-align:right;
  white-space:nowrap;
}
th:last-child,td:last-child{border-right:0}
tr:last-child td{border-bottom:0}
th{
  background:var(--surface-3);
  color:var(--ink);
  text-align:center;
  font-size:10.5px;
  font-weight:750;
  text-transform:uppercase;
  letter-spacing:.4px;
}
td:first-child,th:first-child,.l{text-align:left;font-weight:550}
td small{display:block;color:var(--mut);font-size:10.5px;font-weight:500}
th.i{background:var(--imp);color:var(--imp-ink)}
th.e{background:var(--exp);color:var(--exp-ink)}
tbody tr:nth-child(even){background:var(--surface-2)}
tbody tr:hover{background:rgba(13,148,136,.07)}
.rep{min-width:1360px}
.flag{
  background:var(--warn);
  border:1px solid var(--warn-border);
  color:var(--warn-ink);
  border-radius:10px;
  padding:10px 14px;
  margin:8px 0;
  font-size:12.5px;
  font-weight:550;
  display:flex;
  align-items:flex-start;
  gap:8px;
}
.row3{display:grid;grid-template-columns:minmax(0,2fr) minmax(0,1fr) auto;gap:10px;margin-bottom:11px;align-items:end}
textarea{min-height:115px;font:12px/1.5 var(--font-mono)}
canvas#trendCanvas{
  width:100% !important;
  max-width:100%;
  min-width:0;
  height:320px;
  border:1px solid var(--line);
  border-radius:12px;
  background:var(--surface-2);
  display:block;
}
.chart-legend{
  display:flex;
  align-items:center;
  gap:20px;
  margin-top:11px;
  font-size:12px;
  font-weight:650;
  color:var(--mut);
}
.legend-item{display:inline-flex;align-items:center;gap:8px}
.legend-swatch{width:16px;height:4px;border-radius:99px}
.app-footer{
  text-align:center;
  padding:18px 12px 26px;
  font-size:12px;
  color:var(--mut);
}
.app-footer b{color:var(--ink)}
/* Responsive Breakpoints */
@media(max-width:1180px){
  .kpi-grid{grid-template-columns:repeat(2,minmax(0,1fr))}
  section.card.bar.context-bar{grid-template-columns:repeat(3,minmax(0,1fr))}
}
@media(max-width:900px){
  .app-shell{flex-direction:column;padding-bottom:76px}
  .sidebar{display:contents}
  .brand,.sidebar-foot{display:none}
  .mobile-theme-btn{display:inline-flex}
  /* Compact Bottom Navigation */
  .tabs{
    position:fixed;
    left:0;right:0;bottom:0;
    z-index:80;
    flex-direction:row;
    justify-content:space-around;
    align-items:stretch;
    gap:3px;
    padding:6px 6px calc(6px + env(safe-area-inset-bottom,0px));
    background:var(--navy);
    border-top:1px solid rgba(255,255,255,.14);
    box-shadow:0 -8px 26px rgba(0,0,0,.26);
    overflow-x:hidden;
  }
  .tabs button{
    flex:1 1 0;
    min-width:0;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    gap:3px;
    padding:6px 3px;
    min-height:52px;
    font-size:10px;
    text-align:center;
    border-radius:9px;
  }
  .tabs button span{
    display:block;
    max-width:100%;
    overflow:hidden;
    text-overflow:ellipsis;
    white-space:nowrap;
  }
  .tabs button.on{
    box-shadow:none;
    background:rgba(20,184,166,.24);
    border-color:rgba(94,234,212,.38);
  }
  .tabs button svg{width:18px;height:18px;flex:0 0 18px}
  /* Compact collapsible context bar on mobile */
  section.card.bar.context-bar{
    display:block;
    padding:12px 13px;
    margin-bottom:12px;
  }
  .context-primary{
    display:grid;
    grid-template-columns:minmax(0,1fr) auto auto;
    gap:8px;
    align-items:end;
  }
  .context-primary > label{order:0}
  .context-primary > button[data-act="saveAll"]{order:0;padding:8px 13px;white-space:nowrap}
  .context-toggle-btn{
    display:inline-flex;
    padding:8px 11px;
    font-size:12px;
    white-space:nowrap;
    background:var(--surface-2);
  }
  .context-summary{
    display:block;
    margin-top:8px;
    font-size:11.5px;
    color:var(--mut);
    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
  }
  .context-extra{
    display:none;
    grid-template-columns:repeat(2,minmax(0,1fr));
    gap:9px;
    margin-top:10px;
    padding-top:10px;
    border-top:1px dashed var(--line);
  }
  .context-extra > label{order:0}
  section.card.bar.context-bar.open .context-extra{display:grid}
  section.card.bar.context-bar.open .context-summary{display:none}
  .context-extra > label:nth-child(4){grid-column:1/-1}
  #st{display:block;margin-top:8px}
}
@media(max-width:720px){
  header.topbar{padding:11px 13px}
  .topbar-title p{font-size:11px}
  main{padding:11px 11px 26px}
  .two,.f2,.row3,.advanced-fields{grid-template-columns:minmax(0,1fr)}
  .stats{grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
  .card{padding:14px;border-radius:12px;margin-bottom:12px}
  .acts button{flex:1 1 100%}
  .kpi-grid{gap:9px;margin-bottom:12px}
  .kpi-card{padding:11px 12px;gap:5px}
  .kpi-ico{width:26px;height:26px;flex:0 0 26px}
  .kpi-ico svg{width:14px;height:14px}
  .kpi-val{font-size:16px}
  .kpi-sub{font-size:10.5px}
  canvas#trendCanvas{height:230px}
}
@media(max-width:420px){
  .status-chip{display:none}
  .context-primary{grid-template-columns:minmax(0,1fr) auto auto;gap:6px}
  .context-primary > button[data-act="saveAll"]{padding:8px 10px;font-size:12px}
  .context-toggle-btn{padding:8px 9px;font-size:11.5px}
}
/* Print Rules */
@media print{
  @page{size:A4 landscape;margin:8mm}
  body{background:#fff!important;color:#000!important;padding:0!important}
  .sidebar,.noprint,.kpi-grid,.app-footer,.mobile-theme-btn,.topbar-actions{display:none!important}
  .app-shell{display:block;padding:0}
  header.topbar{position:static;border:0;border-bottom:2px solid #000;box-shadow:none;padding:6px 0 10px;margin-bottom:10px;background:#fff}
  main{max-width:none;padding:0}
  .view{display:none!important}
  .view.on{display:block!important}
  body.print-combined #v-report,body.print-combined #v-loss{display:block!important}
  body.print-combined #v-entry,body.print-combined #v-hist,body.print-combined #v-setup,body.print-combined #v-monthly{display:none!important}
  body.print-combined #v-report,body.print-combined #v-loss{break-inside:avoid}
  body.print-combined #v-loss{break-before:page}
  .card{border:0;box-shadow:none;padding:4px 0;background:#fff}
  .tw{overflow:visible;border:1px solid #999;border-radius:0}
  .rep{min-width:0;font-size:8px}
  th,td{padding:3px 3px;white-space:normal;border-color:#999}
  tr[data-e="0"]{display:none}
  .advanced-entry:not([open]) .advanced-fields{display:none}
}
</style>
</head>
<body>
<div class="app-shell">
  <!-- SCADA Sidebar (Desktop) & Bottom Navigation Host (Mobile) -->
  <aside class="sidebar noprint" aria-label="Primary navigation">
    <div>
      <div class="brand">
        <div class="brand-top">
          <div class="brand-badge" aria-hidden="true">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon></svg>
          </div>
          <div>
            <h1>220 kV Warud</h1>
            <p>Benoda Substation · SCADA Energy Audit</p>
          </div>
        </div>
        <div class="scada-pill" id="sidebarCloudPill">
          <span class="pulse-dot offline" id="sidebarCloudDot"></span>
          <span id="sidebarCloudText">Local Mode</span>
        </div>
      </div>
      <nav class="tabs noprint" id="tabs"></nav>
    </div>
    <div class="sidebar-foot">
      <button class="theme-btn" type="button" data-act="toggleTheme" id="themeToggle">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="4"></circle><path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"></path></svg>
        <span id="themeToggleLabel">Dark theme</span>
      </button>
      <div class="dev-credit">Developed by <b>Prashant D. Patil.</b></div>
    </div>
  </aside>
  <!-- Main Workspace -->
  <div class="workspace">
    <header class="topbar">
      <div class="topbar-title">
        <h1>220 kV Warud (Benoda) Substation – Daily Energy Audit</h1>
        <p>MSETCL · EHV Trans (O&amp;M) Division, Amravati · Energy Management Console</p>
      </div>
      <div class="topbar-actions noprint">
        <span class="status-chip local" id="headerCloudBadge">Local storage</span>
        <button type="button" class="mobile-theme-btn" data-act="toggleTheme" aria-label="Toggle theme" title="Switch light / dark theme">
          <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path></svg>
        </button>
      </div>
    </header>
    <main>
      <!-- Audit Context Bar (Shown on Entry, Report, Loss; compact & collapsible on Mobile) -->
      <section class="card bar context-bar noprint" id="contextBar">
        <div class="context-primary">
          <label>Audit date<input id="date" type="date"></label>
          <button class="p" data-act="saveAll">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"></path><polyline points="17 21 17 13 7 13 7 21"></polyline><polyline points="7 3 7 8 15 8"></polyline></svg>
            Save audit
          </button>
          <button type="button" class="context-toggle-btn" data-act="toggleContext" id="contextToggleBtn">Details ▾</button>
        </div>
        <div class="context-summary" id="contextSummary"></div>
        <div class="context-extra" id="contextExtra">
          <label>Reading period – from<input id="pd" type="date"></label>
          <label>Reading period – to<input id="cd" type="date"></label>
          <label>Unit<select id="unit"><option>MWh</option><option>kWh</option><option>GWh</option></select></label>
          <label>Prepared by<input id="by" list="staff" placeholder="Employee name"></label>
          <label>Designation<input id="desig" placeholder="Designation"></label>
        </div>
        <span id="st" class="mut"></span>
      </section>
      <datalist id="staff"></datalist>
      <!-- Executive KPI Summary Strip (Shown on Entry dashboard) -->
      <section class="kpi-grid noprint" id="kpi-strip" aria-label="Daily and monthly summary">
        <div class="kpi-card">
          <div class="kpi-head">
            <span class="kpi-label">Daily Import</span>
            <span class="kpi-ico" aria-hidden="true"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 3v12m0 0l-4-4m4 4l4-4"></path><path d="M4 17v2a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-2"></path></svg></span>
          </div>
          <div class="kpi-val" id="kpiImport">0.000 MWh</div>
          <div class="kpi-sub"><span id="kpiImportSub">0 / 0 bays entered</span></div>
        </div>
        <div class="kpi-card exp">
          <div class="kpi-head">
            <span class="kpi-label">Daily Export</span>
            <span class="kpi-ico" aria-hidden="true"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 15V3m0 0l-4 4m4-4l4 4"></path><path d="M4 17v2a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-2"></path></svg></span>
          </div>
          <div class="kpi-val" id="kpiExport">0.000 MWh</div>
          <div class="kpi-sub"><span id="kpiExportSub">Net: 0.000 MWh</span></div>
        </div>
        <div class="kpi-card loss" id="kpiLossCard">
          <div class="kpi-head">
            <span class="kpi-label">Energy Loss</span>
            <span class="kpi-ico" aria-hidden="true"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M22 12h-4l-3 9L9 3l-3 9H2"></path></svg></span>
          </div>
          <div class="kpi-val" id="kpiLoss">—</div>
          <div class="kpi-sub"><span id="kpiLossSub">Diff: 0.000 MWh</span></div>
        </div>
        <div class="kpi-card month">
          <div class="kpi-head">
            <span class="kpi-label">Monthly Progress</span>
            <span class="kpi-ico" aria-hidden="true"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><rect x="3" y="4" width="18" height="18" rx="2"></rect><path d="M16 2v4M8 2v4M3 10h18"></path></svg></span>
          </div>
          <div class="kpi-val" id="kpiMonth">0 Days</div>
          <div class="kpi-sub"><span id="kpiMonthSub">0.000 MWh import</span></div>
          <div class="kpi-progress"><span id="kpiMonthBar" style="width:0%"></span></div>
        </div>
      </section>
      <!-- VIEW 1: BAY ENTRY -->
      <section id="v-entry" class="view on">
        <div class="card">
          <div class="card-head">
            <div>
              <h2>Bay meter reading entry</h2>
              <p class="sub" style="margin-bottom:0">Choose a bay, enter Import and Export readings together, then tap “Save &amp; next bay”.</p>
            </div>
            <div style="display:flex;gap:8px;flex-wrap:wrap">
              <span class="bay-badge" id="bayStatusBadge">Pending entry</span>
              <span class="bay-badge replaced" id="bayReplaceBadge" style="display:none">Meter replaced on this date</span>
            </div>
          </div>
          <div class="bar" style="margin-top:12px">
            <label>Bay / metering point<select id="bay"></select></label>
            <label>Type<input id="btype" readonly></label>
          </div>
          <div class="two" id="cards" style="margin-top:12px"></div>
          <div class="acts">
            <button class="teal" data-act="saveNext">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><polyline points="9 18 15 12 9 6"></polyline></svg>
              Save &amp; next bay
            </button>
            <button class="p" data-act="saveBay">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><polyline points="20 6 9 17 4 12"></polyline></svg>
              Save this bay
            </button>
            <button data-act="clearBay">Clear form</button>
          </div>
        </div>
        <div class="card">
          <h2>Saved bays for this date</h2>
          <p class="sub">Click Edit to inspect or update readings for any bay recorded on the selected audit date.</p>
          <div class="tw">
            <table>
              <thead><tr><th>Bay</th><th>Import total</th><th>Export total</th><th>Action</th></tr></thead>
              <tbody id="elist"></tbody>
            </table>
          </div>
        </div>
      </section>
      <!-- VIEW 2: AUDIT REPORT -->
      <section id="v-report" class="view">
        <div class="card">
          <div class="card-head">
            <div>
              <h2>Daily energy audit report</h2>
              <p class="sub" id="rhead" style="margin-bottom:0"></p>
            </div>
            <div class="acts noprint" style="margin-top:0">
              <button class="p" data-act="printComplete">Print / Save Complete Audit + Loss Report</button>
              <button class="teal" data-act="excelComplete">Export Complete Report to Excel</button>
            </div>
          </div>
          <div class="stats" id="rstats"></div>
          <div id="flags"></div>
          <div class="tw">
            <table class="rep">
              <thead>
                <tr>
                  <th rowspan="2">Name of bay</th>
                  <th colspan="7" class="i">IMPORT</th>
                  <th colspan="7" class="e">EXPORT</th>
                </tr>
                <tr>
                  <th class="i">Last reading<br>(date)</th><th class="i">Current reading<br>(date)</th><th class="i">Difference</th><th class="i">MF</th><th class="i">Metered</th><th class="i">Assessment</th><th class="i">Total</th>
                  <th class="e">Last reading<br>(date)</th><th class="e">Current reading<br>(date)</th><th class="e">Difference</th><th class="e">MF</th><th class="e">Metered</th><th class="e">Assessment</th><th class="e">Total</th>
                </tr>
              </thead>
              <tbody id="rbody"></tbody>
            </table>
          </div>
          <p class="sub" style="margin-top:10px;margin-bottom:0">Difference = Current − Last · Metered = Difference × MF · Total = Metered + Assessment. On a meter replacement date, the old-meter and new-meter intervals are calculated separately.</p>
          <div class="card" id="dailyReplacementCard" style="margin-top:14px;margin-bottom:0">
            <h3>Meter replacement readings for this audit date</h3>
            <p class="sub">Both meter readings are shown separately for the replacement date.</p>
            <div class="tw">
              <table>
                <thead><tr><th>Bay / Line</th><th>Replacement date &amp; time</th><th>Meter</th><th>Serial number</th><th>Import reading</th><th>Export reading</th><th>Import MF</th><th>Export MF</th><th>Calculated energy (Import / Export)</th></tr></thead>
                <tbody id="dailyReplacementBody"></tbody>
              </table>
            </div>
          </div>
        </div>
      </section>
      <!-- VIEW 3: LOSS -->
      <section id="v-loss" class="view">
        <div class="card">
          <h2>Bus &amp; transformer loss statement</h2>
          <p class="sub">Loss % = (Incoming − Outgoing) ÷ Incoming × 100. Verify each meter’s direction against the SLD before relying on these figures.</p>
          <div class="tw">
            <table>
              <thead><tr><th>Element</th><th>Incoming</th><th>Outgoing</th><th>Difference</th><th>Loss %</th></tr></thead>
              <tbody id="lbody"></tbody>
            </table>
          </div>
        </div>
      </section>
      <!-- VIEW 4: MONTHLY & TRENDS -->
      <section id="v-monthly" class="view">
        <div class="card noprint">
          <div class="card-head">
            <div>
              <h2>Monthly audit &amp; daily trend analysis</h2>
              <p class="sub" style="margin-bottom:0">Opening is taken from the previous reading in the first saved audit of the month; closing from the last saved audit. Assessed energy is summed across saved dates.</p>
            </div>
            <span class="bay-badge" id="monthlySaveBadge">Select month to generate</span>
          </div>
          <div class="bar" style="margin-top:12px">
            <label>Select month<input id="auditMonth" type="month"></label>
            <button class="p" data-act="monthlyGenerate">Generate monthly audit</button>
            <button class="teal" data-act="saveMonthly">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"></path><polyline points="17 21 17 13 7 13 7 21"></polyline><polyline points="7 3 7 8 15 8"></polyline></svg>
              Save Monthly Audit
            </button>
            <button data-act="monthlyPrint">Print / Save monthly report</button>
            <button data-act="monthlyExcel">Export monthly Excel</button>
          </div>
        </div>
        <div class="card">
          <h2 id="monthlyHeading">Monthly energy audit</h2>
          <div class="stats" id="monthlyStats"></div>
          <div class="tw">
            <table>
              <thead>
                <tr>
                  <th>Bay / Meter</th><th>First audit date</th><th>Last audit date</th>
                  <th class="i">Import opening</th><th class="i">Import closing</th><th class="i">Import MF</th><th class="i">Import metered</th><th class="i">Import assessed</th><th class="i">Import total</th>
                  <th class="e">Export opening</th><th class="e">Export closing</th><th class="e">Export MF</th><th class="e">Export metered</th><th class="e">Export assessed</th><th class="e">Export total</th>
                  <th>Net import-export</th>
                </tr>
              </thead>
              <tbody id="monthlyBody"></tbody>
            </table>
          </div>
        </div>
        <div class="card">
          <h2>Day-wise Import &amp; Export trend chart</h2>
          <p class="sub">Each data point shows the total daily substation energy across all bays saved on that date.</p>
          <canvas id="trendCanvas" width="1200" height="340"></canvas>
          <div class="chart-legend">
            <span class="legend-item"><span class="legend-swatch" style="background:var(--chart-imp)"></span> Import Energy</span>
            <span class="legend-item"><span class="legend-swatch" style="background:var(--chart-exp)"></span> Export Energy</span>
          </div>
        </div>
        <div class="card">
          <h2>Monthly bus &amp; transformer losses</h2>
          <div class="tw">
            <table>
              <thead><tr><th>Element</th><th>Incoming</th><th>Outgoing</th><th>Difference</th><th>Loss %</th></tr></thead>
              <tbody id="monthlyLossBody"></tbody>
            </table>
          </div>
        </div>
        <div class="card">
          <h2>Meter replacement details</h2>
          <div class="tw">
            <table>
              <thead><tr><th>Bay / Meter</th><th>Replacement date &amp; time</th><th>Old meter serial</th><th>New meter serial</th><th>Old Import closing</th><th>New Import initial</th><th>Old Export closing</th><th>New Export initial</th><th>Old Import MF</th><th>New Import MF</th><th>Old Export MF</th><th>New Export MF</th></tr></thead>
              <tbody id="monthlyMeterChanges"></tbody>
            </table>
          </div>
        </div>
      </section>
      <!-- VIEW 5: SAVED AUDITS -->
      <section id="v-hist" class="view">
        <div class="card">
          <h2>Saved daily audits</h2>
          <p class="sub">Open any saved date to review or edit readings, or delete local browser records (tap twice to confirm deletion).</p>
          <div class="tw">
            <table>
              <thead><tr><th>Audit date</th><th>Bays</th><th>Import</th><th>Export</th><th>Actions</th></tr></thead>
              <tbody id="hbody"></tbody>
            </table>
          </div>
        </div>
      </section>
      <!-- VIEW 6: SETUP -->
      <section id="v-setup" class="view">
        <div class="card">
          <h2>Bays &amp; default MF</h2>
          <p class="sub">The multiplying factor (MF) configured here is filled in automatically for new entries.</p>
          <div class="row3">
            <input id="nname" placeholder="New bay name">
            <select id="ntype"></select>
            <button class="p" data-act="addBay">Add bay</button>
          </div>
          <div class="tw">
            <table>
              <thead><tr><th>Bay</th><th>Type</th><th>Default MF</th><th>Action</th></tr></thead>
              <tbody id="sbody"></tbody>
            </table>
          </div>
        </div>
        <div class="card">
          <h2>Meter replacement history</h2>
          <p class="sub">Record each meter replacement here. Enter the old meter closing and new meter initial readings for Import and Export, along with both meter MFs. Daily and monthly audits calculate the two meter periods separately and add them.</p>
          <div class="f2">
            <label>Bay / metering point<select id="mrBay"></select></label>
            <label>Replacement date &amp; time<input id="mrWhen" type="datetime-local"></label>
            <label>Old meter serial number<input id="mrOldSerial" placeholder="Old meter serial number"></label>
            <label>New meter serial number<input id="mrNewSerial" placeholder="New meter serial number"></label>
            <label>Old meter closing – Import<input id="mrOldI" type="number" step="any"></label>
            <label>New meter initial – Import<input id="mrNewI" type="number" step="any"></label>
            <label>Old meter closing – Export<input id="mrOldE" type="number" step="any"></label>
            <label>New meter initial – Export<input id="mrNewE" type="number" step="any"></label>
            <label>Old meter MF – Import<input id="mrOldIMF" type="number" step="any"></label>
            <label>New meter MF – Import<input id="mrNewIMF" type="number" step="any"></label>
            <label>Old meter MF – Export<input id="mrOldEMF" type="number" step="any"></label>
            <label>New meter MF – Export<input id="mrNewEMF" type="number" step="any"></label>
          </div>
          <div class="acts"><button class="p" data-act="addMeterChange">Save meter replacement</button></div>
          <div class="tw" style="margin-top:12px">
            <table>
              <thead><tr><th>Bay</th><th>Replacement date &amp; time</th><th>Old meter</th><th>New meter</th><th>Action</th></tr></thead>
              <tbody id="meterChangeBody"></tbody>
            </table>
          </div>
        </div>
        <div class="card">
          <h2>Employee name management</h2>
          <p class="sub">Add or delete employee names used in the “Prepared by” field. Designation is filled automatically. Once connected, the master list is stored in Google Sheets and shared across computers.</p>
          <div class="row3">
            <input id="employeeName" placeholder="Employee name">
            <input id="employeeDesignation" placeholder="Designation">
            <button class="p" data-act="addEmployee">Add employee</button>
          </div>
          <div class="tw">
            <table>
              <thead><tr><th class="l">Employee name</th><th class="l">Designation</th><th>Action</th></tr></thead>
              <tbody id="employeeBody"></tbody>
            </table>
          </div>
        </div>
        <div class="card">
          <h2>Google Sheets Cloud Database</h2>
          <p class="sub">Connect this software to a Google Apps Script Web App. Daily audits, monthly statements, bay master and employee master are stored centrally in Google Sheets.</p>
          <div class="f2">
            <label>Google Apps Script Web App URL<input id="cloudUrl" type="url" placeholder="https://script.google.com/macros/s/.../exec" autocomplete="off"></label>
            <label>Shared access key<input id="cloudKey" type="password" placeholder="Enter the same key configured in Apps Script"></label>
          </div>
          <div class="acts">
            <button class="p" data-act="cloudConnect">Connect &amp; Sync All Data</button>
            <button class="teal" data-act="cloudSettings">Save Bay &amp; Employee Master to Cloud</button>
          </div>
          <div class="flag" id="cloudStatus" style="margin-top:12px">Not connected. Configure the Web App URL and access key after deploying the Google Apps Script.</div>
          <p class="sub" id="cloudLockNote" style="margin-bottom:0">The Web App URL will be locked on this browser after the first successful connection. It will not be editable accidentally.</p>
        </div>
        <div class="card">
          <h2>Local Backup &amp; Restore</h2>
          <p class="sub">Show backup, copy the text and keep it safe. To restore or move data from another file, paste the backup text and tap Restore.</p>
          <textarea id="bk" placeholder="Backup JSON text"></textarea>
          <div class="acts">
            <button data-act="backup">Show backup</button>
            <button class="p" data-act="restore">Restore from text</button>
          </div>
        </div>
      </section>
      <footer class="app-footer">
        220 kV Warud (Benoda) Substation Energy Audit System · <b>Developed by Prashant D. Patil.</b>
      </footer>
    </main>
  </div>
</div>
<script>
(function(){"use strict";
var $=function(i){return document.getElementById(i)},E=function(s){return String(s==null?"":s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})};
var N=function(v){var x=Number(v);return isFinite(x)?x:0},F=function(x){return N(x).toLocaleString("en-IN",{minimumFractionDigits:3,maximumFractionDigits:3})};
var dmy=function(d){return d?d.split("-").reverse().join("-"):"—"};
var TYPES=["220kV Line","132kV Line","220/132kV ICT – HV","220/132kV ICT – LV","Power Transformer – HV","Power Transformer – LV","33kV Incoming","33kV Outgoing Feeder","Other"];
var DEF=[["k1","220 KV KALMESHWAR LINE 1",0],["k2","220 KV KALMESHWAR LINE 2 (New Meter)",0],["wold","132 KV WARUD (OLD) LINE",1],["morshi","132 KV MORSHI LINE",1],["tss","132 KV WARUD TSS LINE 1",1],["i1h","220/132 KV 100 MVA ICT 1 – HV",2],["i1l","220/132 KV 100 MVA ICT 1 – LV",3],["i2h","220/132 KV 100 MVA ICT 2 – HV",2],["i2l","220/132 KV 100 MVA ICT 2 – LV",3],["33in","33kV Bus Incoming / Transformer Incomer",6],["33f1","33kV Feeder 1",7],["33f2","33kV Feeder 2",7]].map(function(x){return{id:x[0],name:x[1],type:TYPES[x[2]]}});
var STAFF=[["Mrs. N. N. KHAN","Addl. EE."],["Mr. P. D. PATIL","Dy. EE."],["Mrs. S. S. Tarare","C. T."],["Mr. N. R. Dugane","Dy. C.T."],["Mr. A. K. Bamnote","Dy. C.T."],["Mrs. A. A. Deshmukh","Dy. C.T."],["Mrs. A. A. Deotare","Dy. C.T."],["Mr. D. M. Virkhare","Sr. Tech."],["Mr. K. V. Akotkar","Sr. Tech."],["Mr. J. S. Patil","Sr. Tech."],["Mr. A. S. Shende","Sr. Tech."],["Mr. A. J. Korde","Tech.- I"],["Mr. Y. R. Sakhare","Tech.- II"],["Mr. P. T. Khan","Tech.- II"],["Mr. P. N. Ladole","Asst. Tech."],["Mr. S. R. Kumre","Asst. Tech."],["Mr. A. S. Shirbhate","Asst. Tech."]];
function ST(k,d){try{var v=JSON.parse(localStorage.getItem(k));return v==null?d:v}catch(e){return d}}
function SV(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}
var staff=ST("warudEA_staff",null)||STAFF.map(function(x){return x.slice()}),bays=ST("warudEA_meters",null)||DEF.map(function(x){return Object.assign({},x)}),rec={};
var D=function(){return $("date").value};
var TABS=[
  ["entry","Entry",'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h9"/><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"/></svg>'],
  ["report","Report",'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>'],
  ["loss","Loss",'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>'],
  ["monthly","Monthly",'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>'],
  ["hist","Audits",'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>'],
  ["setup","Setup",'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>']
];
var FIELDS=["ip","ic","imf","ida","iar","ep","ec","emf","eda","ear","pd","cd"];
function status(t){$("st").textContent=t}
function updateContextSummary(){
 var sum=$("contextSummary");if(!sum)return;
 var p1=$("pd").value?dmy($("pd").value):"—",p2=$("cd").value?dmy($("cd").value):"—",u=$("unit").value,by=$("by").value.trim();
 sum.textContent="Period: "+p1+" to "+p2+" · "+u+(by?" · "+by:"");
}
function mfOf(b){var d=b.meterDetails||{};return String((d.common||d.import||d.export||{}).mf||"")}
function cur(){var d=D();if(!rec[d])rec[d]=(ST("warudEA_"+d,{}).readings)||{};return rec[d]}
function bay(){return bays.filter(function(b){return b.id===$("bay").value})[0]}
function side(r,p){var diff=N(r[p+"c"])-N(r[p+"p"]),mf=N(r[p+"mf"]),met=diff*mf,ass=N(r[p+"da"]);return{diff:diff,mf:mf,met:met,ass:ass,tot:met+ass}}
function savedDates(){var o=[];try{for(var i=0;i<localStorage.length;i++){var k=localStorage.key(i);if(/^warudEA_\d{4}-\d{2}-\d{2}$/.test(k))o.push(k.slice(8))}}catch(e){}return o.sort()}
function prevAudit(id,date){var ds=savedDates().filter(function(d){return d<date}).reverse();for(var i=0;i<ds.length;i++){var r=(ST("warudEA_"+ds[i],{}).readings||{})[id];if(r)return{date:ds[i],rec:r}}return null}
function card(p,t){var f=function(k,l,x){return'<label>'+l+'<input id="'+p+k+'" type="number" step="any" inputmode="decimal"'+(x||"")+'></label>'};
 var tag=p==="i"?"Incoming":"Outgoing";
 var ico=p==="i"
  ?'<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 3v12m0 0l-4-4m4 4l4-4"/><path d="M4 17v2a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-2"/></svg>'
  :'<svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 15V3m0 0l-4 4m4-4l4 4"/><path d="M4 17v2a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-2"/></svg>';
 return'<div class="side '+p+'"><h3>'+ico+t+' <span class="side-tag">'+tag+'</span></h3><div class="f2">'+f("p","Last reading")+f("c","Current reading")+'</div><details class="advanced-entry"><summary><span>Additional adjustments</span><small>MF · Assessed energy · Reason</small></summary><div class="advanced-fields">'+f("mf","MF")+f("da","Assessed energy")+'<label>Assessment reason<input id="'+p+'ar" placeholder="Outage / meter fault / reference"></label></div></details><div class="pv" id="'+p+'v"></div></div>'}
function read(){var r={};FIELDS.forEach(function(k){r[k]=$(k).value});return r}
function preview(){var r=read();["i","e"].forEach(function(p){var s=side(r,p);$(p+"v").innerHTML='Difference <b class="'+(s.diff<0?"neg":"")+'">'+F(s.diff)+'</b> · Metered <b>'+F(s.met)+'</b> · Total <b>'+F(s.tot)+'</b>'+(s.diff<0?'<br><span class="neg">Current is lower than last – check for rollover or a typing error.</span>':"")})}
function updateBayBadges(b){
 var badge=$("bayStatusBadge"),repBadge=$("bayReplaceBadge");
 if(!b||!badge)return;
 var isSaved=!!cur()[b.id];
 badge.textContent=isSaved?"Saved for this date":"Pending entry";
 badge.classList.toggle("saved",isSaved);
 if(repBadge){
  var ch=meterChangeForDate(b,D());
  repBadge.style.display=ch?"inline-flex":"none";
 }
}
function loadBay(){var b=bay();if(!b)return;$("btype").value=b.type;var pv=prevAudit(b.id,D()),saved=cur()[b.id]||{},ch=meterChangeForDate(b,D());
 var r={ip:pv?pv.rec.ic:"",ep:pv?pv.rec.ec:"",pd:pv?pv.date:"",imf:mfOf(b)||(pv?pv.rec.imf||"":""),emf:mfOf(b)||(pv?pv.rec.emf||"":""),ida:"0",eda:"0",iar:"",ear:"",ic:"",ec:"",cd:D()};
 Object.keys(saved).forEach(function(k){if(saved[k]!==""&&saved[k]!=null)r[k]=saved[k]});
 if(ch){r.ip=ch.newI;r.ep=ch.newE;r.imf=ch.newIMF;r.emf=ch.newEMF;}
 r.pd=$("pd").value||r.pd; r.cd=$("cd").value||r.cd;
 FIELDS.forEach(function(k){$(k).value=r[k]==null?"":r[k]});updateBayBadges(b);preview()}
function persist(){var d=D(),snap={date:d,periodStart:$("pd").value,periodEnd:$("cd").value,unit:$("unit").value,prepared:$("by").value,designation:$("desig").value,meters:bays,employees:staff,readings:cur(),saved:new Date().toISOString()};SV("warudEA_"+d,snap);return snap}
function saveBay(next){var b=bay(),r=read();if(!b)return;if(r.ic===""&&r.ec===""){status("Enter at least one current reading first.");return}
 cur()[b.id]=r;var snap=persist();var i=bays.indexOf(b);renderAll();status("Saved locally: "+b.name);if(cloudReady())cloudSaveDaily(snap,false,b.id);
 if(next&&i<bays.length-1){$("bay").value=bays[i+1].id;loadBay()}else{$("bay").value=b.id;updateBayBadges(b)}}
function bayOptions(){var old=$("bay").value,c=cur();$("bay").innerHTML=bays.map(function(b){return'<option value="'+E(b.id)+'">'+(c[b.id]?"✓ ":"")+E(b.name)+'</option>'}).join("");if(bays.some(function(b){return b.id===old}))$("bay").value=old}
function renderEntry(){var c=cur();$("elist").innerHTML=bays.filter(function(b){return c[b.id]}).map(function(b){var i=sideForBay(c[b.id],b,"i",D()),e=sideForBay(c[b.id],b,"e",D());return'<tr><td>'+E(b.name)+'</td><td>'+F(i.tot)+'</td><td>'+F(e.tot)+'</td><td><button data-act="edit" data-id="'+E(b.id)+'">Edit</button></td></tr>'}).join("")||'<tr><td colspan="4" class="l mut">No bays saved for this date yet.</td></tr>';updateBayBadges(bay())}
function meterChangeForDate(b,date){return (b.meterChanges||[]).filter(function(x){return String(x.when||"").slice(0,10)===date}).sort(function(a,z){return String(a.when).localeCompare(String(z.when))})[0]||null}
function sideForBay(r,b,p,date){var ch=meterChangeForDate(b,date||D());return ch?replacementSide(r,b,ch,p):side(r,p)}
function replacementSide(r,b,ch,p){var prev=prevAudit(b.id,D()),priorRaw=prev&&prev.rec?prev.rec[p+"c"]:r[p+"p"],prior=N(priorRaw),oldRaw=ch["old"+p.toUpperCase()],newRaw=ch["new"+p.toUpperCase()],curRaw=r[p+"c"],oldClose=N(oldRaw),newOpen=N(newRaw),oldMF=N(ch["old"+p.toUpperCase()+"MF"]||r[p+"mf"]||mfOf(b)),newMF=N(ch["new"+p.toUpperCase()+"MF"]),oldEnergy=(oldClose-prior)*oldMF,newEnergy=(N(curRaw)-newOpen)*newMF,ass=N(r[p+"da"]);return{diff:(oldClose-prior)+(N(curRaw)-newOpen),mf:"Multiple",met:oldEnergy+newEnergy,ass:ass,tot:oldEnergy+newEnergy+ass,prior:prior,oldClose:oldClose,newOpen:newOpen,current:N(curRaw),oldMF:oldMF,newMF:newMF,oldEnergy:oldEnergy,newEnergy:newEnergy,prevDate:prev?prev.date:"",valid:priorRaw!==""&&priorRaw!=null&&oldRaw!==""&&newRaw!==""&&curRaw!==""&&oldMF>0&&newMF>0}}
function renderDailyReplacements(){var body=$("dailyReplacementBody"),card=$("dailyReplacementCard"),items=[];bays.forEach(function(b){var ch=meterChangeForDate(b,D());if(ch){var r=cur()[b.id]||{},zi=replacementSide(r,b,ch,"i"),ze=replacementSide(r,b,ch,"e");items.push({bay:b,ch:ch,zi:zi,ze:ze})}});if(!items.length){card.style.display="none";body.innerHTML="";return}card.style.display="block";body.innerHTML=items.map(function(o){var x=o.ch,zi=o.zi,ze=o.ze;return '<tr><td rowspan="2">'+E(o.bay.name)+'</td><td rowspan="2">'+E(String(x.when||"").replace("T"," "))+'</td><td>Old meter</td><td>'+E(x.oldSerial)+'</td><td>'+F(x.oldI)+'</td><td>'+F(x.oldE)+'</td><td>'+F(x.oldIMF)+'</td><td>'+F(x.oldEMF)+'</td><td>'+F(zi.oldEnergy)+' / '+F(ze.oldEnergy)+'</td></tr><tr><td>New meter</td><td>'+E(x.newSerial)+'</td><td>'+F(x.newI)+'</td><td>'+F(x.newE)+'</td><td>'+F(x.newIMF)+'</td><td>'+F(x.newEMF)+'</td><td>'+F(zi.newEnergy)+' / '+F(ze.newEnergy)+'</td></tr>'}).join("")}
function renderReport(){var c=cur(),ent=bays.filter(function(b){return c[b.id]}),ti=0,te=0,ta=0,flags=[];
 var rows=bays.map(function(b){var r=c[b.id];if(!r)return'<tr data-e="0"><td>'+E(b.name)+'<small>'+E(b.type)+'</small></td><td colspan="14" class="l mut">Not entered</td></tr>';
  var h='<tr data-e="1"><td>'+E(b.name)+'<small>'+E(b.type)+'</small></td>';
  [["i","ip","ic"],["e","ep","ec"]].forEach(function(x){var ch=meterChangeForDate(b,D()),s=ch?replacementSide(r,b,ch,x[0]):side(r,x[0]);if(x[0]==="i")ti+=s.tot;else te+=s.tot;ta+=s.ass;var nm=x[0]==="i"?"Import":"Export";
   if(ch&&!s.valid)flags.push(b.name+" – "+nm+": replacement readings/MF incomplete; verify old closing, new initial, current reading and both MFs.");if(s.diff<0)flags.push(b.name+" – "+nm+": negative difference ("+F(s.diff)+"). Check rollover or meter reset.");if(!s.mf)flags.push(b.name+" – "+nm+": MF is missing.");if(s.ass)flags.push(b.name+" – "+nm+": assessed energy "+F(s.ass)+(r[x[0]+"ar"]?" ("+r[x[0]+"ar"]+")":" (no reason given)")+".");
   h+='<td>'+(ch?('Old: '+F(s.prior)+' → '+F(s.oldClose)+'<small>'+dmy(s.prevDate)+'</small>'):F(r[x[1]]))+'<small>'+dmy(r.pd)+'</small></td><td>'+(ch?('New: '+F(s.newOpen)+' → '+F(s.current)):F(r[x[2]]))+'<small>'+dmy(r.cd||D())+'</small></td><td class="'+(s.diff<0?"neg":"")+'">'+F(s.diff)+'</td><td>'+F(s.mf)+'</td><td>'+(ch?('Old '+F(s.oldEnergy)+' + New '+F(s.newEnergy)):F(s.met))+'</td><td>'+F(s.ass)+'</td><td><b>'+F(s.tot)+'</b></td>'});
  return h+'</tr>'}).join("");
 $("rbody").innerHTML=rows;var u=$("unit").value;
 $("rhead").textContent="Audit date "+dmy(D())+" · Unit "+u+" · Prepared by "+([$("by").value,$("desig").value].filter(Boolean).join(", ")||"—");
 $("rstats").innerHTML=[["Total import",F(ti)+" "+u],["Total export",F(te)+" "+u],["Assessed energy",F(ta)+" "+u],["Net (import − export)",F(ti-te)+" "+u],["Bays entered",ent.length+" / "+bays.length]].map(function(x){return'<div class="stat"><small>'+x[0]+'</small><b>'+x[1]+'</b></div>'}).join("");
 if(ent.length<bays.length)flags.unshift((bays.length-ent.length)+" bay(s) not entered yet.");
 $("flags").innerHTML=flags.map(function(f){return'<div class="flag">⚠ '+E(f)+'</div>'}).join("");renderDailyReplacements()}
function renderLoss(){var c=cur(),T=function(t){return bays.filter(function(b){return b.type===t})},S=function(l,p){return l.reduce(function(a,b){return a+(c[b.id]?sideForBay(c[b.id],b,p,D()).tot:0)},0)};
 var L220=T(TYPES[0]),L132=T(TYPES[1]),IH=T(TYPES[2]),IL=T(TYPES[3]),PH=T(TYPES[4]),PL=T(TYPES[5]),I33=T(TYPES[6]),F33=T(TYPES[7]),rows=[];
 if(L220.length)rows.push(["220kV bus",S(L220,"i"),S(L220,"e")+S(IH,"i")]);
 [1,2].forEach(function(n){var re=new RegExp("ICT\\s*"+n+"\\b","i"),h=IH.filter(function(b){return re.test(b.name)}),l=IL.filter(function(b){return re.test(b.name)});if(h.length&&l.length)rows.push(["ICT "+n,S(h,"i"),S(l,"e")])});
 if(L132.length||IL.length)rows.push(["132kV bus",S(L132,"i")+S(IL,"e"),S(L132,"e")+S(PH,"i")]);
 if(F33.length&&(PL.length||I33.length))rows.push(["33kV bus",S(PL,"e")+S(I33,"i"),S(F33,"e")]);
 rows.push(["Whole substation",S(L220,"i")+S(L132,"i"),S(L220,"e")+S(L132,"e")+S(F33,"e")]);
 $("lbody").innerHTML=rows.map(function(r){var d=r[1]-r[2];return'<tr><td>'+r[0]+'</td><td>'+F(r[1])+'</td><td>'+F(r[2])+'</td><td>'+F(d)+'</td><td class="'+(r[1]>0&&d<0?"neg":"")+'"><b>'+(r[1]>0?F(d/r[1]*100)+"%":"—")+'</b></td></tr>'}).join("")}
function monthAudits(month){return savedDates().filter(function(d){return d.slice(0,7)===month}).map(function(d){return ST("warudEA_"+d,{})}).filter(function(x){return x&&x.date}).sort(function(a,b){return a.date.localeCompare(b.date)})}
function monthlyData(month){var audits=monthAudits(month),out={rows:[],totals:{i:0,e:0,ia:0,ea:0},audits:audits};if(!audits.length)return out;
 bays.forEach(function(b){var entries=audits.filter(function(a){return a.readings&&a.readings[b.id]});if(!entries.length)return;var first=entries[0],last=entries[entries.length-1],fr=first.readings[b.id],lr=last.readings[b.id],row={bay:b,first:first.date,last:last.date,replacements:[]};
 var changes=(b.meterChanges||[]).filter(function(x){return String(x.when||'').slice(0,7)===month}).sort(function(a,z){return a.when.localeCompare(z.when)});
 ["i","e"].forEach(function(p){var firstChange=changes.filter(function(x){return String(x.when||"").slice(0,10)===first.date})[0],priorFirst=firstChange?prevAudit(b.id,first.date):null,op=(firstChange&&priorFirst&&priorFirst.rec)?priorFirst.rec[p+"c"]:fr[p+"p"],cl=lr[p+"c"],baseMF=N(fr[p+"mf"]||lr[p+"mf"]),ass=entries.reduce(function(a,x){return a+N((x.readings[b.id]||{})[p+"da"]);},0),valid=op!==""&&op!=null&&cl!==""&&cl!=null,metered=0,segmentStart=N(op),segmentMF=baseMF,segments=[];
  changes.forEach(function(ch){var oldClose=N(ch['old'+p.toUpperCase()]),newOpen=N(ch['new'+p.toUpperCase()]),oldMF=N(ch['old'+p.toUpperCase()+'MF']||segmentMF),newMF=N(ch['new'+p.toUpperCase()+'MF']);if(valid){var energy=(oldClose-segmentStart)*oldMF;metered+=energy;segments.push({from:segmentStart,to:oldClose,mf:oldMF,energy:energy,oldSerial:ch.oldSerial,newSerial:ch.newSerial,when:ch.when});}segmentStart=newOpen;segmentMF=newMF;});
  if(valid){var finalEnergy=(N(cl)-segmentStart)*segmentMF;metered+=finalEnergy;segments.push({from:segmentStart,to:N(cl),mf:segmentMF,energy:finalEnergy});}
  var total=metered+ass;row[p]={opening:op,closing:cl,mf:changes.length?"Multiple":(N(lr[p+"mf"]||fr[p+"mf"])),metered:metered,assessed:ass,total:total,valid:valid,segments:segments};out.totals[p]+=total;out.totals[p+"a"]+=ass;
 });
 row.replacements=changes;out.rows.push(row);
 });return out}
function lossRowsFor(c){var T=function(t){return bays.filter(function(b){return b.type===t})},S=function(l,p){return l.reduce(function(a,b){return a+(c[b.id]?side(c[b.id],p).tot:0)},0)};var L220=T(TYPES[0]),L132=T(TYPES[1]),IH=T(TYPES[2]),IL=T(TYPES[3]),PH=T(TYPES[4]),PL=T(TYPES[5]),I33=T(TYPES[6]),F33=T(TYPES[7]),rows=[];
 if(L220.length)rows.push(["220kV bus",S(L220,"i"),S(L220,"e")+S(IH,"i")]);[1,2].forEach(function(n){var re=new RegExp("ICT\\s*"+n+"\\b","i"),h=IH.filter(function(b){return re.test(b.name)}),l=IL.filter(function(b){return re.test(b.name)});if(h.length&&l.length)rows.push(["ICT "+n,S(h,"i"),S(l,"e")])});if(L132.length||IL.length)rows.push(["132kV bus",S(L132,"i")+S(IL,"e"),S(L132,"e")+S(PH,"i")]);if(F33.length&&(PL.length||I33.length))rows.push(["33kV bus",S(PL,"e")+S(I33,"i"),S(F33,"e")]);rows.push(["Whole substation",S(L220,"i")+S(L132,"i"),S(L220,"e")+S(L132,"e")+S(F33,"e")]);return rows}
function monthlyCloudPayload(snap){
 var month=(snap.periodStart||snap.date||"").slice(0,7),m=monthlyData(month),rows=m.rows.map(function(r){return [r.bay.name,r.first,r.last,r.i.opening,r.i.closing,r.i.mf,r.i.metered,r.i.assessed,r.i.total,r.e.opening,r.e.closing,r.e.mf,r.e.metered,r.e.assessed,r.e.total,r.i.total-r.e.total]});
 var loss=lossRowsFor((function(){var c={};m.rows.forEach(function(r){c[r.bay.id]={ip:0,ic:r.i.total,imf:1,ida:0,ep:0,ec:r.e.total,emf:1,eda:0}});return c})()).map(function(x){var d=x[1]-x[2];return[x[0],x[1],x[2],d,x[1]?(d/x[1]):""];});
 return {month:month,periodStart:snap.periodStart||"",periodEnd:snap.periodEnd||snap.date||"",unit:snap.unit||"MWh",prepared:snap.prepared||"",designation:snap.designation||"",auditDate:snap.date||"",rows:rows,losses:loss,meterChanges:bays.flatMap(function(b){return (b.meterChanges||[]).filter(function(x){return String(x.when||"").slice(0,7)===month}).map(function(x){return [b.name,x.when,x.oldSerial,x.newSerial,x.oldI,x.newI,x.oldE,x.newE,x.oldIMF,x.newIMF,x.oldEMF,x.newEMF]})}),totalBays:bays.length,enteredBays:rows.length};
}
function updateKPIs(){
 var c=cur(),u=$("unit").value,ent=bays.filter(function(b){return c[b.id]}),ti=0,te=0;
 ent.forEach(function(b){ti+=sideForBay(c[b.id],b,"i",D()).tot;te+=sideForBay(c[b.id],b,"e",D()).tot});
 $("kpiImport").textContent=F(ti)+" "+u;
 $("kpiImportSub").textContent=ent.length+" / "+bays.length+" bays entered";
 $("kpiExport").textContent=F(te)+" "+u;
 $("kpiExportSub").textContent="Net: "+F(ti-te)+" "+u;
 var T=function(t){return bays.filter(function(b){return b.type===t})},S=function(l,p){return l.reduce(function(a,b){return a+(c[b.id]?sideForBay(c[b.id],b,p,D()).tot:0)},0)};
 var L220=T(TYPES[0]),L132=T(TYPES[1]),F33=T(TYPES[7]);
 var inc=S(L220,"i")+S(L132,"i"),out=S(L220,"e")+S(L132,"e")+S(F33,"e"),diff=inc-out;
 var lossCard=$("kpiLossCard");
 $("kpiLoss").textContent=inc>0?F(diff/inc*100)+"%":"—";
 $("kpiLossSub").textContent="Diff: "+F(diff)+" "+u;
 if(lossCard)lossCard.classList.toggle("alert",inc>0&&diff<0);
 var month=($("auditMonth")&&$("auditMonth").value)||D().slice(0,7);
 var m=monthlyData(month);
 var parts=month.split("-"),daysInMonth=(parts.length===2)?new Date(Number(parts[0]),Number(parts[1]),0).getDate():30;
 var pct=Math.min(100,Math.round((m.audits.length/Math.max(1,daysInMonth))*100));
 $("kpiMonth").textContent=m.audits.length+" / "+daysInMonth+" Days";
 $("kpiMonthSub").textContent=month+" · "+F(m.totals.i)+" "+u;
 if($("kpiMonthBar"))$("kpiMonthBar").style.width=pct+"%";
}
function updateMonthlyBadge(month){
 var badge=$("monthlySaveBadge");if(!badge)return;
 var saved=ST("warudEA_monthly_"+month,null);
 if(saved&&saved.savedAt){badge.textContent="Saved "+saved.savedAt.slice(0,10);badge.classList.add("saved")}
 else{badge.textContent="Monthly audit: "+month;badge.classList.remove("saved")}
}
function renderMonthly(){var month=$("auditMonth").value||D().slice(0,7),m=monthlyData(month),u=$("unit").value;$("auditMonth").value=month;$("monthlyHeading").textContent="Monthly Energy Audit – "+month;
 $("monthlyStats").innerHTML=[["First audit date",m.audits.length?dmy(m.audits[0].date):"—"],["Last audit date",m.audits.length?dmy(m.audits[m.audits.length-1].date):"—"],["Audit days",m.audits.length],["Monthly Import",F(m.totals.i)+" "+u],["Monthly Export",F(m.totals.e)+" "+u],["Net Import − Export",F(m.totals.i-m.totals.e)+" "+u]].map(function(x){return'<div class="stat"><small>'+x[0]+'</small><b>'+x[1]+'</b></div>'}).join("");
 $("monthlyBody").innerHTML=m.rows.map(function(r){return'<tr><td class="l">'+E(r.bay.name)+'</td><td>'+dmy(r.first)+'</td><td>'+dmy(r.last)+'</td><td>'+F(r.i.opening)+'</td><td>'+F(r.i.closing)+'</td><td>'+F(r.i.mf)+'</td><td>'+F(r.i.metered)+'</td><td>'+F(r.i.assessed)+'</td><td><b>'+F(r.i.total)+'</b></td><td>'+F(r.e.opening)+'</td><td>'+F(r.e.closing)+'</td><td>'+F(r.e.mf)+'</td><td>'+F(r.e.metered)+'</td><td>'+F(r.e.assessed)+'</td><td><b>'+F(r.e.total)+'</b></td><td>'+F(r.i.total-r.e.total)+'</td></tr>'}).join("")||'<tr><td colspan="16" class="l">No saved audits for this month.</td></tr>';
 var replacements=[];m.rows.forEach(function(r){(r.replacements||[]).forEach(function(x){replacements.push([r.bay.name,x.when,x.oldSerial,x.newSerial,x.oldI,x.newI,x.oldE,x.newE,x.oldIMF,x.newIMF,x.oldEMF,x.newEMF])})});
 $("monthlyMeterChanges").innerHTML=replacements.map(function(x){return '<tr>'+x.map(function(v){return '<td>'+E(v)+'</td>'}).join('')+'</tr>'}).join('')||'<tr><td colspan="12" class="l mut">No meter replacement recorded for this month.</td></tr>';
 var c={};m.rows.forEach(function(r){var i=r.i,e=r.e;c[r.bay.id]={ip:0,ic:i.total,imf:1,ida:0,ep:0,ec:e.total,emf:1,eda:0}});$("monthlyLossBody").innerHTML=lossRowsFor(c).map(function(r){var d=r[1]-r[2];return'<tr><td class="l">'+r[0]+'</td><td>'+F(r[1])+'</td><td>'+F(r[2])+'</td><td>'+F(d)+'</td><td class="'+(r[1]>0&&d<0?"neg":"")+'">'+(r[1]?F(d/r[1]*100)+"%":"—")+'</td></tr>'}).join("");updateMonthlyBadge(month);drawTrend(month,m.audits);}
function drawTrend(month,audits){
 var cv=$("trendCanvas");if(!cv)return;
 var cs=getComputedStyle(document.documentElement);
 var gridCol=cs.getPropertyValue("--chart-grid").trim()||"#e1e9f2";
 var axisCol=cs.getPropertyValue("--chart-axis").trim()||"#8fa3b8";
 var mutCol=cs.getPropertyValue("--mut").trim()||"#5a7088";
 var surfCol=cs.getPropertyValue("--surface").trim()||"#ffffff";
 var impCol=cs.getPropertyValue("--chart-imp").trim()||"#125496";
 var expCol=cs.getPropertyValue("--chart-exp").trim()||"#0d9488";
 var ctx=cv.getContext("2d"),w=cv.width,h=cv.height;
 ctx.clearRect(0,0,w,h);
 ctx.font="600 13px Inter,Segoe UI,Arial,sans-serif";
 if(!audits.length){
  ctx.fillStyle=mutCol;
  ctx.fillText("No saved daily audits for "+month+" yet.",28,42);
  return;
 }
 var vals=audits.map(function(a){var im=0,ex=0;Object.keys(a.readings||{}).forEach(function(k){var bb=bays.filter(function(x){return x.id===k})[0],rr=a.readings[k];im+=(bb?sideForBay(rr,bb,"i",a.date).tot:side(rr,"i").tot);ex+=(bb?sideForBay(rr,bb,"e",a.date).tot:side(rr,"e").tot)});return{d:a.date.slice(8),i:im,e:ex}});
 var max=Math.max(1,...vals.map(function(v){return Math.max(v.i,v.e)})),L=78,R=28,T=28,B=46,pw=w-L-R,ph=h-T-B;
 ctx.save();
 ctx.setLineDash([4,4]);
 for(var j=0;j<=4;j++){
  var y=T+ph-j*ph/4;
  ctx.strokeStyle=gridCol;ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(L,y);ctx.lineTo(w-R,y);ctx.stroke();
  ctx.fillStyle=mutCol;ctx.textAlign="right";ctx.fillText(F(max*j/4),L-10,y+4);
 }
 ctx.restore();
 ctx.textAlign="left";
 ctx.strokeStyle=axisCol;ctx.lineWidth=1.5;ctx.beginPath();ctx.moveTo(L,T);ctx.lineTo(L,T+ph);ctx.lineTo(w-R,T+ph);ctx.stroke();
 function line(key,color,alphaFill){
  var pts=vals.map(function(v,i){return{x:L+(vals.length===1?pw/2:i*pw/(vals.length-1)),y:T+ph-v[key]/max*ph}});
  if(pts.length>1){
   var grad=ctx.createLinearGradient(0,T,0,T+ph);
   grad.addColorStop(0,alphaFill);grad.addColorStop(1,"rgba(0,0,0,0)");
   ctx.fillStyle=grad;ctx.beginPath();ctx.moveTo(pts[0].x,T+ph);
   pts.forEach(function(pt){ctx.lineTo(pt.x,pt.y)});
   ctx.lineTo(pts[pts.length-1].x,T+ph);ctx.closePath();ctx.fill();
  }
  ctx.strokeStyle=color;ctx.lineWidth=3;ctx.lineJoin="round";ctx.beginPath();
  pts.forEach(function(pt,i){if(i===0)ctx.moveTo(pt.x,pt.y);else ctx.lineTo(pt.x,pt.y)});
  ctx.stroke();
  pts.forEach(function(pt){
   ctx.fillStyle=surfCol;ctx.beginPath();ctx.arc(pt.x,pt.y,5.5,0,Math.PI*2);ctx.fill();
   ctx.fillStyle=color;ctx.beginPath();ctx.arc(pt.x,pt.y,3.8,0,Math.PI*2);ctx.fill();
  });
 }
 line("i",impCol,"rgba(18,84,150,0.16)");
 line("e",expCol,"rgba(13,148,136,0.16)");
 ctx.fillStyle=mutCol;ctx.textAlign="center";
 vals.forEach(function(v,i){var x=L+(vals.length===1?pw/2:i*pw/(vals.length-1));ctx.fillText(v.d,x,h-16)});
 ctx.textAlign="left";
}
function printComplete(){show("report");document.body.classList.add("print-combined");renderAll();window.print();setTimeout(function(){document.body.classList.remove("print-combined")},700)}
function exportExcel(tables,filename,title){var html='<html><head><meta charset="UTF-8"></head><body><h2>'+E(title)+'</h2>'+tables.map(function(x){return'<h3>'+E(x[0])+'</h3>'+x[1].outerHTML}).join("")+'</body></html>',blob=new Blob([html],{type:"application/vnd.ms-excel;charset=utf-8;"}),url=URL.createObjectURL(blob),a=document.createElement("a");a.href=url;a.download=filename;a.click();setTimeout(function(){URL.revokeObjectURL(url)},1000)}
function excelComplete(){renderAll();exportExcel([["Audit report",document.querySelector("#v-report table.rep")],["Meter replacement readings",document.querySelector("#v-report #dailyReplacementCard table")],["Loss calculation",document.querySelector("#v-loss table")]],"Warud_Complete_Audit_Report_"+D()+".xls","220 kV Warud – Complete Daily Energy Audit & Loss Report")}
function monthlyExcel(){renderMonthly();exportExcel([["Monthly energy statement",document.querySelector("#v-monthly #monthlyBody").parentNode.parentNode],["Meter replacement details",document.querySelector("#v-monthly #monthlyMeterChanges").parentNode.parentNode],["Monthly loss",document.querySelector("#v-monthly #monthlyLossBody").parentNode.parentNode]],"Warud_Monthly_Audit_"+$("auditMonth").value+".xls","220 kV Warud – Monthly Energy Audit")}
/* Cloud connection indicators */
function syncCloudIndicators(){
 var connected=cloudReady();
 var dot=$("sidebarCloudDot"),txt=$("sidebarCloudText"),hdr=$("headerCloudBadge");
 if(dot)dot.classList.toggle("offline",!connected);
 if(txt)txt.textContent=connected?"Cloud Connected":"Local Mode";
 if(hdr){
  hdr.textContent=connected?"Google Sheets Synced":"Local storage";
  hdr.classList.toggle("local",!connected);
 }
}
/* Google Sheets cloud sync */
function cloudReady(){return !!(ST("warudEA_cloudUrl","")&&ST("warudEA_cloudKey",""))}
function cloudUrlLocked(){return !!ST("warudEA_cloudUrlLocked",false)&&!!ST("warudEA_cloudUrl","")}
function applyCloudUrlLock(){var input=$("cloudUrl"),note=$("cloudLockNote");if(!input)return;var locked=cloudUrlLocked();input.readOnly=locked;input.setAttribute("aria-readonly",locked?"true":"false");input.style.background=locked?"var(--readonly-bg)":"";input.title=locked?"This Google Apps Script URL is locked on this browser.":"URL will lock after successful connection.";if(note)note.textContent=locked?"<LOCKED> Google Sheets URL is saved on this browser and cannot be edited here. Use the same browser profile to retain this connection.":"The Web App URL will be locked on this browser after the first successful connection. It will not be editable accidentally.";syncCloudIndicators()}
function lockCloudUrl(url){if(url){SV("warudEA_cloudUrl",url);SV("warudEA_cloudUrlLocked",true)}applyCloudUrlLock()}
function cloudSetStatus(t,isBad){var el=$("cloudStatus");if(el){el.textContent=t;el.style.color=isBad?"var(--bad)":""}syncCloudIndicators()}
function cloudConfig(){var url=cloudUrlLocked()?ST("warudEA_cloudUrl",""):($("cloudUrl")?$("cloudUrl").value.trim():ST("warudEA_cloudUrl","")),key=$("cloudKey")?$("cloudKey").value.trim():ST("warudEA_cloudKey","");return{url:url,key:key}}
function cloudJsonp(action){
 var c=cloudConfig();if(!c.url||!c.key)return Promise.reject(new Error("Enter the Web App URL and shared access key in Setup."));
 return new Promise(function(resolve,reject){
  var cb="warudCloudCb"+Date.now()+Math.floor(Math.random()*10000),script=document.createElement("script"),done=false,timer=setTimeout(function(){finish(new Error("Google Sheets did not respond. Check the Web App deployment and access permissions."))},20000);
  function finish(err,data){if(done)return;done=true;clearTimeout(timer);try{delete window[cb]}catch(e){window[cb]=undefined}if(script.parentNode)script.parentNode.removeChild(script);err?reject(err):resolve(data)}
  window[cb]=function(data){finish(null,data)};
  script.onerror=function(){finish(new Error("Could not contact Google Apps Script. Check the URL and deployment."))};
  script.src=c.url+(c.url.indexOf("?")>-1?"&":"?")+"action="+encodeURIComponent(action)+"&token="+encodeURIComponent(c.key)+"&callback="+encodeURIComponent(cb)+"&_="+Date.now();
  document.head.appendChild(script);
 });
}
function cloudPost(payload){
 var c=cloudConfig();if(!c.url||!c.key)return Promise.reject(new Error("Enter the Web App URL and shared access key in Setup."));
 payload.token=c.key;
 return new Promise(function(resolve,reject){
  var frame=document.createElement("iframe"),form=document.createElement("form"),name="warudCloudFrame"+Date.now();
  frame.name=name;frame.style.display="none";form.style.display="none";form.method="POST";form.action=c.url;form.target=name;
  var inp=document.createElement("input");inp.type="hidden";inp.name="payload";inp.value=JSON.stringify(payload);form.appendChild(inp);
  var finished=false,timer=setTimeout(function(){finish(new Error("Save was submitted, but no confirmation was received. Check the Google Sheet before retrying."))},25000);
  function finish(err,data){if(finished)return;finished=true;clearTimeout(timer);window.removeEventListener("message",onMsg);form.remove();frame.remove();err?reject(err):resolve(data)}
  function onMsg(ev){var d=ev.data;if(d&&d.type==="WARUD_EA_CLOUD"){if(d.ok)finish(null,d);else finish(new Error(d.error||"Google Sheets rejected the save."))}}
  window.addEventListener("message",onMsg);document.body.appendChild(frame);document.body.appendChild(form);form.submit();
 });
}
function cloudSaveDaily(snap,silent,eventBayId){
 if(!cloudReady())return Promise.resolve();
 if(!silent)cloudSetStatus("Saving daily audit, monthly statement and entry log to Google Sheets…");
 var eventBay=bays.filter(function(b){return b.id===eventBayId})[0];
 return cloudPost({action:"saveDaily",audit:snap,monthly:monthlyCloudPayload(snap),eventBay:eventBay?eventBay.name:"All bays / audit save",settings:{meters:bays,employees:staff}}).then(function(){if(!silent)cloudSetStatus("Daily audit, monthly statement and entry log saved to Google Sheets successfully.")}).catch(function(e){cloudSetStatus("Cloud save issue: "+e.message,true);status("Saved on this browser. Cloud save needs attention.");throw e});
}
function cloudSaveSettings(){
 var c=cloudConfig();if(!c.url||!c.key){cloudSetStatus("Enter both Web App URL and shared access key.",true);return}
 if(!cloudUrlLocked())SV("warudEA_cloudUrl",c.url);SV("warudEA_cloudKey",c.key);
 cloudSetStatus("Saving bay and employee master to Google Sheets…");
 cloudPost({action:"saveSettings",settings:{meters:bays,employees:staff}}).then(function(){lockCloudUrl(c.url);cloudSetStatus("Bay and employee master saved to Google Sheets. Web App URL is now locked on this browser.")}).catch(function(e){cloudSetStatus(e.message,true)});
}
function cloudConnect(){
 var c=cloudConfig();if(!c.url||!c.key){cloudSetStatus("Enter both Web App URL and shared access key.",true);return}
 if(!cloudUrlLocked())SV("warudEA_cloudUrl",c.url);SV("warudEA_cloudKey",c.key);
 cloudSetStatus("Connecting… comparing this browser's saved audits with Google Sheets.");
 cloudJsonp("list").then(function(data){
  if(!data||!data.ok)throw new Error(data&&data.error||"Unable to read cloud data.");
  var cloudMap={};(data.audits||[]).forEach(function(a){if(a&&a.date)cloudMap[a.date]=a});
  var localDates=savedDates(),upload=[],download=0;
  localDates.forEach(function(d){
   var local=ST("warudEA_"+d,null),remote=cloudMap[d];
   if(!remote){upload.push(local);return}
   var lt=Date.parse(local&&local.saved||"")||0,rt=Date.parse(remote.saved||"")||0;
   if(lt>rt)upload.push(local);
   else {SV("warudEA_"+d,remote);download++}
  });
  (data.audits||[]).forEach(function(a){if(a&&a.date&&localDates.indexOf(a.date)<0){SV("warudEA_"+a.date,a);download++}});
  var settings=data.settings||{},hasRemoteMeters=!!settings.hasMeters,hasRemoteStaff=!!settings.hasEmployees;
  if(hasRemoteMeters&&Array.isArray(settings.meters)){bays=settings.meters;SV("warudEA_meters",bays)}
  if(hasRemoteStaff&&Array.isArray(settings.employees)){staff=settings.employees;SV("warudEA_staff",staff);refreshStaff()}
  rec={};renderAll();setDate(D());
  var jobs=upload.map(function(a){return cloudSaveDaily(a,true)});
  if(!hasRemoteMeters||!hasRemoteStaff)jobs.push(cloudPost({action:"saveSettings",settings:{meters:bays,employees:staff}}));
  return Promise.all(jobs).then(function(){
   lockCloudUrl(c.url);cloudSetStatus("Connected and synchronised. "+download+" record(s) downloaded; "+upload.length+" local record(s) uploaded. Google Sheets URL is now locked on this browser.");
  });
 }).catch(function(e){cloudSetStatus("Connection / synchronisation failed: "+e.message,true)});
}
function renderHist(){$("hbody").innerHTML=savedDates().reverse().map(function(d){var s=ST("warudEA_"+d,{}),v=Object.keys(s.readings||{}),im=0,ex=0;v.forEach(function(k){var b=bays.filter(function(x){return x.id===k})[0];if(b){im+=sideForBay(s.readings[k],b,"i",d).tot;ex+=sideForBay(s.readings[k],b,"e",d).tot}});
  return'<tr><td>'+dmy(d)+'</td><td>'+v.length+'</td><td>'+F(im)+'</td><td>'+F(ex)+'</td><td><button data-act="open" data-id="'+d+'">Open</button> <button class="d" data-act="delDate" data-id="'+d+'" data-two="1">Delete</button></td></tr>'}).join("")||'<tr><td colspan="5" class="l mut">No saved audits yet.</td></tr>'}
function fillOldMeterDefaults(){var id=$("mrBay").value,b=bays.filter(function(x){return x.id===id})[0],when=$("mrWhen").value;if(!b||!when)return;var day=when.slice(0,10),pv=prevAudit(b.id,day);if(pv&&pv.rec){if($("mrOldI").value==="")$("mrOldI").value=pv.rec.ic||"";if($("mrOldE").value==="")$("mrOldE").value=pv.rec.ec||"";if($("mrOldIMF").value==="")$("mrOldIMF").value=pv.rec.imf||mfOf(b)||"";if($("mrOldEMF").value==="")$("mrOldEMF").value=pv.rec.emf||mfOf(b)||"";status("Old meter closing readings prefilled from the last saved daily audit ("+dmy(pv.date)+"). Verify against the actual replacement record.")}}
function renderSetup(){
 $("mrBay").innerHTML=bays.map(function(b){return '<option value="'+E(b.id)+'">'+E(b.name)+'</option>'}).join("");
 var allChanges=[];bays.forEach(function(b){(b.meterChanges||[]).forEach(function(x,i){allChanges.push({b:b,x:x,i:i})})});
 $("meterChangeBody").innerHTML=allChanges.sort(function(a,z){return String(z.x.when).localeCompare(String(a.x.when))}).map(function(o){return '<tr><td>'+E(o.b.name)+'</td><td>'+E(String(o.x.when||'').replace('T',' '))+'</td><td>'+E(o.x.oldSerial)+'</td><td>'+E(o.x.newSerial)+'</td><td><button class="d" data-act="removeMeterChange" data-id="'+E(o.b.id)+'|'+o.i+'" data-two="1">Delete</button></td></tr>'}).join("")||'<tr><td colspan="5" class="l mut">No meter replacements recorded.</td></tr>';
 $("sbody").innerHTML=bays.map(function(b){return'<tr><td>'+E(b.name)+'</td><td>'+E(b.type)+'</td><td><input data-mf="'+E(b.id)+'" type="number" step="any" value="'+E(mfOf(b))+'"></td><td><button class="d" data-act="rmBay" data-id="'+E(b.id)+'" data-two="1">Remove</button></td></tr>'}).join("");
 $("employeeBody").innerHTML=staff.map(function(x,i){return'<tr><td class="l">'+E(x[0])+'</td><td class="l">'+E(x[1]||"—")+'</td><td><button class="d" data-act="removeEmployee" data-id="'+i+'" data-two="1">Delete</button></td></tr>'}).join("")||'<tr><td colspan="3" class="l mut">No employee names added.</td></tr>';
}
function renderAll(){bayOptions();renderEntry();renderReport();renderLoss();renderHist();renderSetup();if($("auditMonth"))renderMonthly();updateKPIs();updateContextSummary()}
function show(id){
 TABS.forEach(function(t){$("v-"+t[0]).classList.toggle("on",t[0]===id)});
 Array.prototype.forEach.call($("tabs").children,function(b){b.classList.toggle("on",b.dataset.id===id)});
 var ctx=$("contextBar"),kpi=$("kpi-strip");
 if(ctx)ctx.classList.toggle("hidden",id==="monthly"||id==="hist"||id==="setup");
 if(kpi)kpi.classList.toggle("hidden",id!=="entry");
 if(id!=="entry")renderAll();
 if(id==="monthly")renderMonthly();
 window.scrollTo(0,0);
}
function setDate(d){$("date").value=d;var s=ST("warudEA_"+d,null);if(s){$("unit").value=s.unit||"MWh";$("by").value=s.prepared||$("by").value;$("desig").value=s.designation||$("desig").value;$("pd").value=s.periodStart||"";$("cd").value=s.periodEnd||d}else{$("pd").value="";$("cd").value=d}renderAll();loadBay()}
/* Theme Management */
function applyTheme(t){
 var theme=(t==="dark")?"dark":"light";
 document.documentElement.setAttribute("data-theme",theme);
 SV("warudEA_theme",theme);
 var lbl=$("themeToggleLabel");
 if(lbl)lbl.textContent=(theme==="dark")?"Light theme":"Dark theme";
 if($("auditMonth"))renderMonthly();
}
function initTheme(){
 var saved=ST("warudEA_theme","");
 if(!saved)saved=(window.matchMedia&&window.matchMedia("(prefers-color-scheme: dark)").matches)?"dark":"light";
 applyTheme(saved);
}
var ACT={
 toggleTheme:function(){
  var curTheme=document.documentElement.getAttribute("data-theme")==="dark"?"dark":"light";
  applyTheme(curTheme==="dark"?"light":"dark");
 },
 toggleContext:function(){
  var ctx=$("contextBar"),btn=$("contextToggleBtn");
  if(!ctx)return;
  var isOpen=ctx.classList.toggle("open");
  if(btn)btn.textContent=isOpen?"Hide ▴":"Details ▾";
 },
 saveAll:function(){if(!D()){status("Choose an audit date.");return}var snap=persist();renderAll();status("Audit saved locally for "+dmy(D()));if(cloudReady())cloudSaveDaily(snap,false,null)},
 saveBay:function(){saveBay(false)},saveNext:function(){saveBay(true)},clearBay:function(){var b=bay();if(b){delete cur()[b.id];persist()}loadBay();renderAll()},
 edit:function(id){$("bay").value=id;loadBay();window.scrollTo(0,0)},
 tab:function(id){show(id)},
 printComplete:function(){printComplete()},excelComplete:function(){excelComplete()},
 monthlyGenerate:function(){renderMonthly();updateKPIs();status("Monthly report generated.")},
 saveMonthly:function(){
  var month=$("auditMonth").value||D().slice(0,7);
  $("auditMonth").value=month;
  renderMonthly();
  var audits=monthAudits(month);
  if(!audits.length){
   status("No saved daily audits found for "+month+" to save.");
   return;
  }
  var snap=audits[audits.length-1];
  var payload=monthlyCloudPayload(snap);
  payload.savedAt=new Date().toISOString();
  SV("warudEA_monthly_"+month,payload);
  updateMonthlyBadge(month);
  updateKPIs();
  status("Monthly audit saved locally for "+month+".");
  if(cloudReady()){
   cloudSaveDaily(snap,false,null).then(function(){
    status("Monthly audit for "+month+" saved and synced to Google Sheets.");
   }).catch(function(){});
  }
 },
 monthlyPrint:function(){renderMonthly();show("monthly");window.print()},monthlyExcel:function(){monthlyExcel()},
 open:function(d){setDate(d);show("entry")},
 delDate:function(d){try{localStorage.removeItem("warudEA_"+d)}catch(e){}delete rec[d];renderAll();status("Deleted audit "+dmy(d))},
 addMeterChange:function(){
  var id=$("mrBay").value,b=bays.filter(function(x){return x.id===id})[0],when=$("mrWhen").value;
  var vals={oldI:$('mrOldI').value,newI:$('mrNewI').value,oldE:$('mrOldE').value,newE:$('mrNewE').value,oldIMF:$('mrOldIMF').value,newIMF:$('mrNewIMF').value,oldEMF:$('mrOldEMF').value,newEMF:$('mrNewEMF').value};
  if(!b||!when||!$('mrOldSerial').value.trim()||!$('mrNewSerial').value.trim()){status('Select bay, replacement date/time and both meter serial numbers.');return}
  if(Object.keys(vals).some(function(k){return vals[k]===''})){status('Enter all old/new Import, Export readings and MFs.');return}
  b.meterChanges=b.meterChanges||[];b.meterChanges.push({when:when,oldSerial:$('mrOldSerial').value.trim(),newSerial:$('mrNewSerial').value.trim(),oldI:vals.oldI,newI:vals.newI,oldE:vals.oldE,newE:vals.newE,oldIMF:vals.oldIMF,newIMF:vals.newIMF,oldEMF:vals.oldEMF,newEMF:vals.newEMF});
  SV('warudEA_meters',bays);['mrWhen','mrOldSerial','mrNewSerial','mrOldI','mrNewI','mrOldE','mrNewE','mrOldIMF','mrNewIMF','mrOldEMF','mrNewEMF'].forEach(function(k){$(k).value=''});renderAll();status('Meter replacement saved. Monthly audit will split the meter periods.');if(cloudReady())cloudSaveSettings();
 },
 removeMeterChange:function(key){var a=String(key).split('|'),b=bays.filter(function(x){return x.id===a[0]})[0];if(b&&b.meterChanges){b.meterChanges.splice(Number(a[1]),1);SV('warudEA_meters',bays);renderAll();if(cloudReady())cloudSaveSettings()}},
 addBay:function(){var n=$("nname").value.trim();if(!n){status("Enter a bay name.");return}bays.push({id:"x"+Date.now(),name:n,type:$("ntype").value});SV("warudEA_meters",bays);$("nname").value="";renderAll();if(cloudReady())cloudSaveSettings()},
 rmBay:function(id){bays=bays.filter(function(b){return b.id!==id});SV("warudEA_meters",bays);renderAll();loadBay();if(cloudReady())cloudSaveSettings()},
 addEmployee:function(){
  var n=$("employeeName").value.trim(),d=$("employeeDesignation").value.trim();
  if(!n){status("Enter employee name.");return}
  if(staff.some(function(x){return x[0].toLowerCase()===n.toLowerCase()})){status("This employee name already exists.");return}
  staff.push([n,d]);SV("warudEA_staff",staff);$("employeeName").value="";$("employeeDesignation").value="";renderAll();refreshStaff();status("Employee added: "+n);if(cloudReady())cloudSaveSettings();
 },
 removeEmployee:function(id){
  var index=Number(id);if(!isFinite(index)||index<0||index>=staff.length)return;
  var removed=staff.splice(index,1)[0];SV("warudEA_staff",staff);renderAll();refreshStaff();status("Employee deleted: "+removed[0]);if(cloudReady())cloudSaveSettings();
 },
 cloudConnect:function(){cloudConnect()},cloudSettings:function(){cloudSaveSettings()},backup:function(){var all={meters:bays,employees:staff,dates:{}};savedDates().forEach(function(d){all.dates["warudEA_"+d]=ST("warudEA_"+d,{})});$("bk").value=JSON.stringify(all)},
 restore:function(){try{var x=JSON.parse($("bk").value);if(Array.isArray(x.meters)){bays=x.meters;SV("warudEA_meters",bays)}if(Array.isArray(x.employees)){staff=x.employees;SV("warudEA_staff",staff);refreshStaff()}Object.keys(x.dates||{}).forEach(function(k){if(/^warudEA_\d{4}-\d{2}-\d{2}$/.test(k))SV(k,x.dates[k])});rec={};renderAll();loadBay();status("Backup restored.")}catch(e){status("That backup text is not valid.")}}
};
document.addEventListener("click",function(ev){var b=ev.target.closest("[data-act]");if(!b)return;
 if(b.dataset.two&&!b.dataset.armed){b.dataset.armed="1";var t=b.textContent;b.textContent="Tap again to confirm";setTimeout(function(){delete b.dataset.armed;b.textContent=t},3000);return}
 if(ACT[b.dataset.act])ACT[b.dataset.act](b.dataset.id)});
function refreshStaff(){$("staff").innerHTML=staff.map(function(x){return '<option value="'+E(x[0])+'">'}).join("")}
document.addEventListener("input",function(ev){var t=ev.target;if(FIELDS.indexOf(t.id)>-1)preview();if(t.id==="by"){var m=staff.filter(function(x){return x[0]===t.value})[0];if(m)$("desig").value=m[1]||"";updateContextSummary()}if(t.id==="desig")updateContextSummary()});
document.addEventListener("change",function(ev){var t=ev.target;if(t.dataset&&t.dataset.mf){var b=bays.filter(function(x){return x.id===t.dataset.mf})[0];if(b){b.meterDetails={common:{mf:t.value}};SV("warudEA_meters",bays);if(cloudReady())cloudSaveSettings()}}
 if(t.id==="bay")loadBay();if(t.id==="date")setDate(t.value);if(t.id==="pd"||t.id==="cd")updateContextSummary();if(t.id==="unit")renderAll();if(t.id==="auditMonth"){renderMonthly();updateKPIs()}if(t.id==="mrBay"||t.id==="mrWhen")fillOldMeterDefaults()});
$("tabs").innerHTML=TABS.map(function(t){return'<button data-act="tab" data-id="'+t[0]+'">'+t[2]+'<span>'+t[1]+'</span></button>'}).join("");
$("cards").innerHTML=card("i","IMPORT – incoming energy")+card("e","EXPORT – outgoing energy");
refreshStaff();
$("ntype").innerHTML=TYPES.map(function(t){return"<option>"+t+"</option>"}).join("");
$("auditMonth").value=new Date().toISOString().slice(0,7);$("cloudUrl").value=ST("warudEA_cloudUrl","");$("cloudKey").value=ST("warudEA_cloudKey","");
initTheme();applyCloudUrlLock();setDate(new Date().toISOString().slice(0,10));show("entry");if(cloudReady()){cloudConnect()}
})();
</script>


</body></html>
