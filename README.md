<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>220 kV Warud – Energy Audit</title>
<style>
:root{--bg:#eef3f8;--card:#fff;--ink:#172b3d;--mut:#607386;--line:#d7e0e8;--navy:#153b60;--blue:#24618f;--pale:#eaf2f8;--imp:#e8f2fb;--exp:#e8f6ed;--bad:#b42318;--warn:#fff4d8;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0e1722;--card:#16212e;--ink:#e5edf5;--mut:#9db0c3;--line:#2f4257;--navy:#0d2338;--blue:#3b86c4;--pale:#1d2d40;--imp:#14283d;--exp:#14301f;--bad:#ff8a80;--warn:#3a3217}}
:root[data-theme=dark]{--bg:#0e1722;--card:#16212e;--ink:#e5edf5;--mut:#9db0c3;--line:#2f4257;--navy:#0d2338;--blue:#3b86c4;--pale:#1d2d40;--imp:#14283d;--exp:#14301f;--bad:#ff8a80;--warn:#3a3217}
html{scroll-padding-top:env(safe-area-inset-top,0px)}*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:14px/1.45 "Segoe UI",Arial,sans-serif}
header{background:linear-gradient(115deg,var(--navy),var(--blue));color:#fff;padding:16px}
header h1{margin:0;font-size:20px}header p{margin:3px 0 0;font-size:12px;opacity:.85}
main{max-width:1400px;margin:0 auto;padding:12px}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px;margin-bottom:12px}
.bar{display:flex;flex-wrap:wrap;gap:10px;align-items:end}.bar>*{flex:1 1 150px}
label{display:flex;flex-direction:column;gap:4px;font-size:11px;font-weight:700;color:var(--mut);text-transform:uppercase;letter-spacing:.3px}
input,select,textarea,button{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:8px;padding:9px;min-width:0}
input,select,textarea{width:100%;text-transform:none;font-weight:400;letter-spacing:0}
button{cursor:pointer;font-weight:700}button.p{background:var(--blue);border-color:var(--blue);color:#fff}button.d{color:var(--bad)}
.tabs{display:flex;gap:6px;overflow-x:auto;margin-bottom:12px}.tabs button{white-space:nowrap}.tabs button.on{background:var(--navy);color:#fff;border-color:var(--navy)}
.view{display:none}.view.on{display:block}
h2{margin:0 0 4px;font-size:17px;color:var(--navy)}.sub{margin:0 0 12px;color:var(--mut);font-size:12px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:12px}.f2{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:9px}
.side{border:1px solid var(--line);border-radius:10px;padding:12px}.side.i{background:var(--imp)}.side.e{background:var(--exp)}.side h3{margin:0 0 10px;font-size:14px}
.pv{margin-top:10px;font-size:12px;border-top:1px dashed var(--line);padding-top:8px}
.neg{color:var(--bad);font-weight:700}.mut{color:var(--mut)}
.acts{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;margin-bottom:12px}
.stat{background:var(--pale);border-radius:10px;padding:10px}.stat small{display:block;color:var(--mut)}.stat b{font-size:19px;font-variant-numeric:tabular-nums}
.tw{overflow-x:auto;border:1px solid var(--line);border-radius:8px}
table{border-collapse:collapse;width:100%;font-size:12px}th,td{border-bottom:1px solid var(--line);border-right:1px solid var(--line);padding:6px 7px;text-align:right;white-space:nowrap}
th{background:var(--pale);text-align:center}td:first-child,th:first-child,.l{text-align:left}td small{display:block;color:var(--mut);font-size:10px}
th.i{background:var(--imp)}th.e{background:var(--exp)}.rep{min-width:1380px}
.flag{background:var(--warn);border-radius:8px;padding:8px 10px;margin:6px 0;font-size:12px}
.row3{display:grid;grid-template-columns:2fr 1fr auto;gap:8px;margin-bottom:8px}
canvas{width:100%;height:320px;border:1px solid var(--line);border-radius:8px;background:var(--card)}
@media print{body.print-combined #v-report,body.print-combined #v-loss{display:block!important}body.print-combined #v-entry,body.print-combined #v-hist,body.print-combined #v-setup,body.print-combined #v-monthly{display:none!important}body.print-combined #v-report,body.print-combined #v-loss{break-inside:avoid}body.print-combined #v-loss{break-before:page}}
textarea{min-height:110px;font:12px/1.4 monospace}
@media(max-width:760px){.two,.f2{grid-template-columns:1fr}.row3{grid-template-columns:1fr}}
@media print{@page{size:A4 landscape;margin:8mm}:root{padding:0}body{background:#fff;color:#000}header{background:#fff;color:#000;border-bottom:2px solid #000}.noprint{display:none!important}.view{display:none!important}.view.on{display:block!important}.card{border:0;padding:4px}.tw{overflow:visible;border:0}.rep{min-width:0;font-size:8px}th,td{padding:3px 2px;white-space:normal}tr[data-e="0"]{display:none}}

/* ===== Warud Energy Audit: professional responsive interface ===== */
:root{--bg:#f3f6fb;--card:#ffffff;--ink:#172b45;--mut:#64748b;--line:#dce4ee;--navy:#102c4d;--blue:#1769aa;--pale:#edf4fb;--imp:#eaf3ff;--exp:#eaf8ef;--bad:#b42318;--warn:#fff5d9}
body{font-family:Inter,"Segoe UI",Arial,sans-serif;background:linear-gradient(180deg,#eaf1f8 0,#f5f7fb 230px);color:var(--ink);font-size:14px}
header{position:relative;overflow:hidden;padding:23px clamp(16px,3vw,38px);background:linear-gradient(115deg,#102b49 0%,#164c78 58%,#1976a9 100%);box-shadow:0 5px 18px #163b5c22}
header:after{content:"";position:absolute;width:250px;height:250px;border:1px solid #ffffff20;border-radius:50%;right:5%;top:-150px;box-shadow:0 0 0 25px #ffffff08,0 0 0 55px #ffffff06}
header h1{position:relative;z-index:1;font-size:clamp(19px,2.2vw,27px);font-weight:750;letter-spacing:.1px}
header p{position:relative;z-index:1;font-size:12px;letter-spacing:.35px;margin-top:6px;color:#d9e9f7}
main{max-width:1500px;padding:18px clamp(10px,2vw,24px) 34px}
.card{background:var(--card);border:1px solid #dfe7f0;border-radius:15px;padding:18px;margin-bottom:15px;box-shadow:0 4px 16px #193b5b0a}
h2{font-size:17px;font-weight:750;color:#173d61;letter-spacing:.1px;margin-bottom:5px}
h3{color:#214766}
.sub{font-size:12px;line-height:1.55;color:#718197}
/* audit context / quick details strip */
main>section.card.bar{display:grid;grid-template-columns:repeat(6,minmax(125px,1fr)) minmax(110px,auto);align-items:end;gap:11px;padding:15px 17px;border-top:3px solid #287bb5}
label{font-size:10px;font-weight:750;color:#647b91;letter-spacing:.55px;gap:6px}
input,select,textarea{border:1px solid #cfdbe8;border-radius:9px;background:#fbfdff;padding:10px 11px;min-height:39px;color:#19344e;transition:border-color .15s,box-shadow .15s}
input:focus,select:focus,textarea:focus{outline:none;border-color:#3185c2;box-shadow:0 0 0 3px #3185c21c;background:#fff}
input[readonly]{background:#f0f4f8;color:#50657a}
button{border:1px solid #cbd8e5;border-radius:9px;padding:9px 14px;background:#fff;color:#23435f;min-height:38px;transition:transform .12s,box-shadow .12s,background .12s}
button:hover{background:#f2f7fc;box-shadow:0 3px 9px #183b5b14}
button:active{transform:translateY(1px)}button.p{background:linear-gradient(135deg,#1769aa,#2583bd);border-color:#1769aa;color:#fff;box-shadow:0 3px 8px #1769aa25}button.p:hover{background:#125b95}
button.d{border-color:#f1c9c6;background:#fff8f7}
.tabs{position:sticky;top:0;z-index:20;padding:8px;margin:0 0 14px;background:#ffffffed;backdrop-filter:blur(12px);border:1px solid #dce5ee;border-radius:13px;box-shadow:0 4px 14px #183b5b0b;gap:7px}
.tabs button{border:1px solid transparent;background:transparent;color:#526b83;padding:9px 15px;border-radius:9px;font-size:12px}
.tabs button.on{background:#153f65;color:white;border-color:#153f65;box-shadow:0 3px 8px #153f6525}
.view{animation:warudFade .18s ease-out}@keyframes warudFade{from{opacity:.65;transform:translateY(3px)}to{opacity:1;transform:none}}
.two{gap:14px}.f2{gap:11px}.side{border:1px solid #dce6ef;border-radius:13px;padding:15px;box-shadow:inset 0 1px #ffffff80}.side.i{background:linear-gradient(145deg,#f0f6ff,#e8f2ff);border-color:#d4e4f6}.side.e{background:linear-gradient(145deg,#f0faf3,#e7f6ec);border-color:#d2ead9}.side h3{font-size:14px;font-weight:800;margin-bottom:13px;color:#204b70}.side.e h3{color:#236342}
.pv{border-top:1px solid #cddbe8;margin-top:12px;padding-top:10px;font-size:12px;color:#526b83;line-height:1.8}
.acts{gap:9px;margin-top:14px}.stats{grid-template-columns:repeat(auto-fit,minmax(165px,1fr));gap:12px}
.stat{border:1px solid #e0e9f2;border-radius:12px;padding:13px 14px;background:linear-gradient(145deg,#f5f9fd,#edf4fa);min-height:76px}
.stat small{font-size:10px;text-transform:uppercase;letter-spacing:.5px;font-weight:750;color:#667f96}.stat b{display:block;margin-top:5px;font-size:20px;color:#173f62;font-weight:800}
.tw{border:1px solid #dce5ee;border-radius:11px;background:#fff;overflow:auto}
table{font-size:12px}th,td{padding:9px 10px;border-color:#e5ebf1}th{background:#edf3f8;color:#36536d;font-size:10px;font-weight:800;letter-spacing:.25px;text-transform:uppercase}th.i{background:#e6f0fc;color:#22547f}th.e{background:#e6f5eb;color:#286344}tbody tr:nth-child(even){background:#fafcfe}tbody tr:hover{background:#f2f7fc}
.flag{border:1px solid #f0d99a;background:#fff8e6;color:#76520b;border-radius:10px;padding:10px 12px}
canvas{height:340px;border:1px solid #dce5ee;border-radius:12px;padding:8px}
.row3{gap:10px}.row3 input,.row3 select{min-height:40px}
textarea{font-family:ui-monospace,Consolas,monospace}
#st{font-size:11px;font-weight:700}
@media(max-width:1000px){main>section.card.bar{grid-template-columns:repeat(3,minmax(0,1fr))}}
@media(max-width:650px){header{padding:18px 15px}main{padding:10px 9px 25px}main>section.card.bar{grid-template-columns:repeat(2,minmax(0,1fr));gap:9px;padding:12px}.card{padding:13px;border-radius:12px}.tabs{top:0;overflow-x:auto;flex-wrap:nowrap;padding:6px}.tabs button{padding:9px 12px;flex:0 0 auto}.two,.f2{grid-template-columns:1fr}.stats{grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}.stat{padding:10px;min-height:68px}.stat b{font-size:17px}.acts button{flex:1 1 100%}table{font-size:11px}th,td{padding:8px 7px}canvas{height:260px}}
@media(max-width:380px){main>section.card.bar{grid-template-columns:1fr}.stats{grid-template-columns:1fr 1fr}}
@media print{body{background:#fff}header{box-shadow:none}main{max-width:none;padding:0}.card{box-shadow:none;border-radius:0} .tabs{display:none!important}}


/* Compact optional fields: keep routine meter readings prominent */
.advanced-entry{margin-top:10px;border:1px dashed #b9cadb;border-radius:10px;background:#ffffff9c;overflow:hidden}
.advanced-entry summary{list-style:none;display:flex;align-items:center;justify-content:space-between;gap:8px;padding:9px 11px;cursor:pointer;color:#315674;font-size:12px;font-weight:800}
.advanced-entry summary::-webkit-details-marker{display:none}
.advanced-entry summary:after{content:"＋";font-size:16px;color:#1769aa;margin-left:auto}
.advanced-entry[open] summary:after{content:"−"}
.advanced-entry summary small{font-size:10px;font-weight:600;color:#74879a;text-transform:none;letter-spacing:0}
.advanced-fields{padding:0 11px 11px;display:grid;grid-template-columns:1fr 1fr;gap:9px}
.advanced-fields label:last-child{grid-column:1/-1}
@media(max-width:650px){.advanced-entry summary{flex-wrap:wrap}.advanced-entry summary small{flex-basis:100%;order:2}.advanced-fields{grid-template-columns:1fr 1fr}}
@media print{.advanced-entry:not([open]) .advanced-fields{display:none}}

</style></head><body>
<header><h1>220 kV Warud (Benoda) Substation – Daily Energy Audit</h1><p>MSETCL · EHV Trans (O&amp;M) Division, Amravati</p></header>
<main>
<section class="card bar noprint">
 <label>Audit date<input id="date" type="date"></label>
 <label>Reading period – from<input id="pd" type="date"></label>
 <label>Reading period – to<input id="cd" type="date"></label>
 <label>Unit<select id="unit"><option>MWh</option><option>kWh</option><option>GWh</option></select></label>
 <label>Prepared by<input id="by" list="staff" placeholder="Employee name"></label>
 <label>Designation<input id="desig" placeholder="Designation"></label>
 <button class="p" data-act="saveAll">Save audit</button>
 <span id="st" class="mut"></span>
</section>
<datalist id="staff"></datalist>
<nav class="tabs noprint" id="tabs"></nav>

<section id="v-entry" class="view on">
 <div class="card"><h2>Bay entry</h2><p class="sub">Choose a bay, enter Import and Export readings together, then use “Save &amp; next bay”. The last reading is filled in from the previous saved audit.</p>
  <div class="bar"><label>Bay / metering point<select id="bay"></select></label><label>Type<input id="btype" readonly></label><span class="sub">The reading period selected above applies to every bay in this audit.</span></div>
  <div class="two" id="cards" style="margin-top:12px"></div>
  <div class="acts"><button class="p" data-act="saveNext">Save &amp; next bay</button><button data-act="saveBay">Save this bay</button><button data-act="clearBay">Clear form</button></div>
 </div>
 <div class="card"><h2>Saved for this date</h2><div class="tw"><table><thead><tr><th>Bay</th><th>Import total</th><th>Export total</th><th></th></tr></thead><tbody id="elist"></tbody></table></div></div>
</section>

<section id="v-report" class="view">
 <div class="card"><h2>Audit report</h2><p class="sub" id="rhead"></p><div class="stats" id="rstats"></div><div id="flags"></div>
  <div class="tw"><table class="rep"><thead><tr><th rowspan="2">Name of bay</th><th colspan="7" class="i">IMPORT</th><th colspan="7" class="e">EXPORT</th></tr>
  <tr><th class="i">Last reading<br>(date)</th><th class="i">Current reading<br>(date)</th><th class="i">Difference</th><th class="i">MF</th><th class="i">Metered</th><th class="i">Assessment</th><th class="i">Total</th>
  <th class="e">Last reading<br>(date)</th><th class="e">Current reading<br>(date)</th><th class="e">Difference</th><th class="e">MF</th><th class="e">Metered</th><th class="e">Assessment</th><th class="e">Total</th></tr></thead><tbody id="rbody"></tbody></table></div>
  <p class="sub" style="margin-top:8px">Difference = Current − Last · Metered = Difference × MF · Total = Metered + Assessment. On a meter replacement date, the old-meter and new-meter intervals are calculated separately.</p>
  <div class="card" id="dailyReplacementCard" style="margin-top:14px"><h3>Meter replacement readings for this audit date</h3><p class="sub">Both meter readings are shown separately for the replacement date.</p><div class="tw"><table><thead><tr><th>Bay / Line</th><th>Replacement date &amp; time</th><th>Meter</th><th>Serial number</th><th>Import reading</th><th>Export reading</th><th>Import MF</th><th>Export MF</th><th>Calculated energy (Import / Export)</th></tr></thead><tbody id="dailyReplacementBody"></tbody></table></div></div>
  <div class="acts noprint"><button class="p" data-act="printComplete">Print / Save Complete Audit + Loss Report</button><button data-act="excelComplete">Export Complete Report to Excel</button></div>
 </div>
</section>

<section id="v-loss" class="view"><div class="card"><h2>Bus &amp; transformer loss</h2><p class="sub">Loss % = (Incoming − Outgoing) ÷ Incoming × 100. Check each meter’s direction against the SLD before relying on these figures.</p><div class="tw"><table><thead><tr><th>Element</th><th>Incoming</th><th>Outgoing</th><th>Difference</th><th>Loss %</th></tr></thead><tbody id="lbody"></tbody></table></div></div></section>

<section id="v-monthly" class="view">
 <div class="card noprint"><h2>Monthly audit &amp; daily trend analysis</h2><p class="sub">Monthly opening is taken from the previous meter reading recorded in the first saved audit of the selected month. Closing is taken from the current reading in the last saved audit. Assessed energy is added across saved audit dates. Daily import/export totals are plotted date-wise. Missing opening or closing readings are not treated as zero consumption.</p><div class="bar"><label>Select month<input id="auditMonth" type="month"></label><button class="p" data-act="monthlyGenerate">Generate monthly audit</button><button data-act="monthlyPrint">Print / Save monthly report</button><button data-act="monthlyExcel">Export monthly Excel</button></div></div>
 <div class="card"><h2 id="monthlyHeading">Monthly energy audit</h2><div class="stats" id="monthlyStats"></div><div class="tw"><table><thead><tr><th>Bay / Meter</th><th>First audit date</th><th>Last audit date</th><th>Import opening</th><th>Import closing</th><th>Import MF</th><th>Import metered</th><th>Import assessed</th><th>Import total</th><th>Export opening</th><th>Export closing</th><th>Export MF</th><th>Export metered</th><th>Export assessed</th><th>Export total</th><th>Net import-export</th></tr></thead><tbody id="monthlyBody"></tbody></table></div></div>
 <div class="card"><h2>Meter replacement details</h2><div class="tw"><table><thead><tr><th>Bay / Meter</th><th>Replacement date &amp; time</th><th>Old meter serial</th><th>New meter serial</th><th>Old Import closing</th><th>New Import initial</th><th>Old Export closing</th><th>New Export initial</th><th>Old Import MF</th><th>New Import MF</th><th>Old Export MF</th><th>New Export MF</th></tr></thead><tbody id="monthlyMeterChanges"></tbody></table></div></div>
 <div class="card"><h2>Monthly bus &amp; transformer losses</h2><div class="tw"><table><thead><tr><th>Element</th><th>Incoming</th><th>Outgoing</th><th>Difference</th><th>Loss %</th></tr></thead><tbody id="monthlyLossBody"></tbody></table></div></div>
 <div class="card"><h2>Day-wise Import &amp; Export line graph</h2><p class="sub">Each point represents the total daily energy for all bays saved on that date.</p><canvas id="trendCanvas" width="1200" height="340"></canvas><div class="sub">— Import &nbsp;&nbsp; — Export</div></div>
</section>

<section id="v-hist" class="view"><div class="card"><h2>Saved audits</h2><div class="tw"><table><thead><tr><th>Audit date</th><th>Bays</th><th>Import</th><th>Export</th><th></th></tr></thead><tbody id="hbody"></tbody></table></div></div></section>

<section id="v-setup" class="view">
 <div class="card"><h2>Bays &amp; default MF</h2><p class="sub">The MF set here is filled in automatically for new entries.</p>
  <div class="row3"><input id="nname" placeholder="New bay name"><select id="ntype"></select><button class="p" data-act="addBay">Add bay</button></div>
  <div class="tw"><table><thead><tr><th>Bay</th><th>Type</th><th>Default MF</th><th></th></tr></thead><tbody id="sbody"></tbody></table></div>
 </div>
 <div class="card"><h2>Meter replacement history</h2>
  <p class="sub">Record each meter replacement here. Enter the old meter closing and new meter initial readings for Import and Export, along with both meter MFs. The monthly audit will calculate the two meter periods separately and add them.</p>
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
  <div class="tw"><table><thead><tr><th>Bay</th><th>Replacement date &amp; time</th><th>Old meter</th><th>New meter</th><th>Action</th></tr></thead><tbody id="meterChangeBody"></tbody></table></div>
 </div>
 <div class="card"><h2>Employee name management</h2>
  <p class="sub">Add or delete employee names used in the “Prepared by” field. Designation is filled automatically. Once connected, the master list is stored in Google Sheets and shared across computers. Entries remain until you explicitly delete them.</p>
  <div class="row3"><input id="employeeName" placeholder="Employee name"><input id="employeeDesignation" placeholder="Designation"><button class="p" data-act="addEmployee">Add employee</button></div>
  <div class="tw"><table><thead><tr><th class="l">Employee name</th><th class="l">Designation</th><th>Action</th></tr></thead><tbody id="employeeBody"></tbody></table></div>
 </div>

 <div class="card"><h2>Google Sheets Cloud Database</h2>
  <p class="sub">Connect this software to a Google Apps Script Web App. Daily audits, bay master and employee master are stored centrally in Google Sheets. Connect once on each computer; the master lists will then synchronise automatically. Entries remain until explicitly deleted.</p>
  <div class="f2">
   <label>Google Apps Script Web App URL<input id="cloudUrl" type="url" placeholder="https://script.google.com/macros/s/.../exec" autocomplete="off"></label>
   <label>Shared access key<input id="cloudKey" type="password" placeholder="Enter the same key configured in Apps Script"></label>
  </div>
  <div class="acts"><button class="p" data-act="cloudConnect">Connect &amp; Sync All Data</button><button data-act="cloudSettings">Save Bay &amp; Employee Master to Cloud</button></div>
  <div class="flag" id="cloudStatus">Not connected. Configure the Web App URL and access key after deploying the Google Apps Script.</div><p class="sub" id="cloudLockNote">The Web App URL will be locked on this browser after the first successful connection. It will not be editable accidentally.</p>
 </div>
 <div class="card"><h2>Backup</h2><p class="sub">Show backup, copy the text and keep it safe. To restore (or move data from your old file), paste the backup text and tap Restore.</p>
  <textarea id="bk" placeholder="Backup text"></textarea><div class="acts"><button data-act="backup">Show backup</button><button class="p" data-act="restore">Restore from text</button></div></div>
</section>
</main>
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
var TABS=[["entry","Entry"],["report","Audit report"],["loss","Loss"],["monthly","Monthly & Trends"],["hist","Saved audits"],["setup","Setup"]];
var FIELDS=["ip","ic","imf","ida","iar","ep","ec","emf","eda","ear","pd","cd"];
function status(t){$("st").textContent=t}
function mfOf(b){var d=b.meterDetails||{};return String((d.common||d.import||d.export||{}).mf||"")}
function cur(){var d=D();if(!rec[d])rec[d]=(ST("warudEA_"+d,{}).readings)||{};return rec[d]}
function bay(){return bays.filter(function(b){return b.id===$("bay").value})[0]}
function side(r,p){var diff=N(r[p+"c"])-N(r[p+"p"]),mf=N(r[p+"mf"]),met=diff*mf,ass=N(r[p+"da"]);return{diff:diff,mf:mf,met:met,ass:ass,tot:met+ass}}
function savedDates(){var o=[];try{for(var i=0;i<localStorage.length;i++){var k=localStorage.key(i);if(/^warudEA_\d{4}-\d{2}-\d{2}$/.test(k))o.push(k.slice(8))}}catch(e){}return o.sort()}
function prevAudit(id,date){var ds=savedDates().filter(function(d){return d<date}).reverse();for(var i=0;i<ds.length;i++){var r=(ST("warudEA_"+ds[i],{}).readings||{})[id];if(r)return{date:ds[i],rec:r}}return null}
function card(p,t){var f=function(k,l,x){return'<label>'+l+'<input id="'+p+k+'" type="number" step="any" inputmode="decimal"'+(x||"")+'></label>'};
 return'<div class="side '+p+'"><h3>'+t+'</h3><div class="f2">'+f("p","Last reading")+f("c","Current reading")+'</div><details class="advanced-entry"><summary><span>Additional adjustments</span><small>MF · Assessed energy · Reason</small></summary><div class="advanced-fields">'+f("mf","MF")+f("da","Assessed energy")+'<label>Assessment reason<input id="'+p+'ar" placeholder="Outage / meter fault / reference"></label></div></details><div class="pv" id="'+p+'v"></div></div>'}
function read(){var r={};FIELDS.forEach(function(k){r[k]=$(k).value});return r}
function preview(){var r=read();["i","e"].forEach(function(p){var s=side(r,p);$(p+"v").innerHTML='Difference <b class="'+(s.diff<0?"neg":"")+'">'+F(s.diff)+'</b> · Metered <b>'+F(s.met)+'</b> · Total <b>'+F(s.tot)+'</b>'+(s.diff<0?'<br><span class="neg">Current is lower than last – check for rollover or a typing error.</span>':"")})}
function loadBay(){var b=bay();if(!b)return;$("btype").value=b.type;var pv=prevAudit(b.id,D()),saved=cur()[b.id]||{},ch=meterChangeForDate(b,D());
 var r={ip:pv?pv.rec.ic:"",ep:pv?pv.rec.ec:"",pd:pv?pv.date:"",imf:mfOf(b)||(pv?pv.rec.imf||"":""),emf:mfOf(b)||(pv?pv.rec.emf||"":""),ida:"0",eda:"0",iar:"",ear:"",ic:"",ec:"",cd:D()};
 Object.keys(saved).forEach(function(k){if(saved[k]!==""&&saved[k]!=null)r[k]=saved[k]});
 // Replacement date: Last reading fields display the old meter's final reading.
 // The calculation separately uses previous audit -> old closing and new initial -> current.
 if(ch){r.ip=ch.newI;r.ep=ch.newE;r.imf=ch.newIMF;r.emf=ch.newEMF;}
 r.pd=$("pd").value||r.pd; r.cd=$("cd").value||r.cd;
 FIELDS.forEach(function(k){$(k).value=r[k]==null?"":r[k]});preview()}
function persist(){var d=D(),snap={date:d,periodStart:$("pd").value,periodEnd:$("cd").value,unit:$("unit").value,prepared:$("by").value,designation:$("desig").value,meters:bays,employees:staff,readings:cur(),saved:new Date().toISOString()};SV("warudEA_"+d,snap);return snap}
function saveBay(next){var b=bay(),r=read();if(!b)return;if(r.ic===""&&r.ec===""){status("Enter at least one current reading first.");return}
 cur()[b.id]=r;var snap=persist();var i=bays.indexOf(b);renderAll();status("Saved locally: "+b.name);if(cloudReady())cloudSaveDaily(snap,false,b.id);
 if(next&&i<bays.length-1){$("bay").value=bays[i+1].id;loadBay()}else{$("bay").value=b.id}}
function bayOptions(){var old=$("bay").value,c=cur();$("bay").innerHTML=bays.map(function(b){return'<option value="'+E(b.id)+'">'+(c[b.id]?"✓ ":"")+E(b.name)+'</option>'}).join("");if(bays.some(function(b){return b.id===old}))$("bay").value=old}
function renderEntry(){var c=cur();$("elist").innerHTML=bays.filter(function(b){return c[b.id]}).map(function(b){var i=sideForBay(c[b.id],b,"i",D()),e=sideForBay(c[b.id],b,"e",D());return'<tr><td>'+E(b.name)+'</td><td>'+F(i.tot)+'</td><td>'+F(e.tot)+'</td><td><button data-act="edit" data-id="'+E(b.id)+'">Edit</button></td></tr>'}).join("")||'<tr><td colspan="4" class="l mut">No bays saved for this date yet.</td></tr>'}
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

function renderMonthly(){var month=$("auditMonth").value||D().slice(0,7),m=monthlyData(month),u=$("unit").value;$("auditMonth").value=month;$("monthlyHeading").textContent="Monthly Energy Audit – "+month;
 $("monthlyStats").innerHTML=[["First audit date",m.audits.length?dmy(m.audits[0].date):"—"],["Last audit date",m.audits.length?dmy(m.audits[m.audits.length-1].date):"—"],["Audit days",m.audits.length],["Monthly Import",F(m.totals.i)+" "+u],["Monthly Export",F(m.totals.e)+" "+u],["Net Import − Export",F(m.totals.i-m.totals.e)+" "+u]].map(function(x){return'<div class="stat"><small>'+x[0]+'</small><b>'+x[1]+'</b></div>'}).join("");
 $("monthlyBody").innerHTML=m.rows.map(function(r){return'<tr><td class="l">'+E(r.bay.name)+'</td><td>'+dmy(r.first)+'</td><td>'+dmy(r.last)+'</td><td>'+F(r.i.opening)+'</td><td>'+F(r.i.closing)+'</td><td>'+F(r.i.mf)+'</td><td>'+F(r.i.metered)+'</td><td>'+F(r.i.assessed)+'</td><td><b>'+F(r.i.total)+'</b></td><td>'+F(r.e.opening)+'</td><td>'+F(r.e.closing)+'</td><td>'+F(r.e.mf)+'</td><td>'+F(r.e.metered)+'</td><td>'+F(r.e.assessed)+'</td><td><b>'+F(r.e.total)+'</b></td><td>'+F(r.i.total-r.e.total)+'</td></tr>'}).join("")||'<tr><td colspan="16" class="l">No saved audits for this month.</td></tr>';
 var replacements=[];m.rows.forEach(function(r){(r.replacements||[]).forEach(function(x){replacements.push([r.bay.name,x.when,x.oldSerial,x.newSerial,x.oldI,x.newI,x.oldE,x.newE,x.oldIMF,x.newIMF,x.oldEMF,x.newEMF])})});
 $("monthlyMeterChanges").innerHTML=replacements.map(function(x){return '<tr>'+x.map(function(v){return '<td>'+E(v)+'</td>'}).join('')+'</tr>'}).join('')||'<tr><td colspan="12" class="l mut">No meter replacement recorded for this month.</td></tr>';
 var c={};m.rows.forEach(function(r){var i=r.i,e=r.e;c[r.bay.id]={ip:0,ic:i.total,imf:1,ida:0,ep:0,ec:e.total,emf:1,eda:0}});$("monthlyLossBody").innerHTML=lossRowsFor(c).map(function(r){var d=r[1]-r[2];return'<tr><td class="l">'+r[0]+'</td><td>'+F(r[1])+'</td><td>'+F(r[2])+'</td><td>'+F(d)+'</td><td>'+(r[1]?F(d/r[1]*100)+"%":"—")+'</td></tr>'}).join("");drawTrend(month,m.audits);}
function drawTrend(month,audits){var cv=$("trendCanvas");if(!cv)return;var ctx=cv.getContext("2d"),w=cv.width,h=cv.height;ctx.clearRect(0,0,w,h);ctx.font="13px Arial";if(!audits.length){ctx.fillText("No saved daily audits for this month",20,35);return}var vals=audits.map(function(a){var im=0,ex=0;Object.keys(a.readings||{}).forEach(function(k){var bb=bays.filter(function(x){return x.id===k})[0],rr=a.readings[k];im+=(bb?sideForBay(rr,bb,"i",a.date).tot:side(rr,"i").tot);ex+=(bb?sideForBay(rr,bb,"e",a.date).tot:side(rr,"e").tot)});return{d:a.date.slice(8),i:im,e:ex}}),max=Math.max(1,...vals.map(function(v){return Math.max(v.i,v.e)})),L=65,R=25,T=25,B=48,pw=w-L-R,ph=h-T-B;ctx.strokeStyle="#9aa9b7";ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(L,T);ctx.lineTo(L,T+ph);ctx.lineTo(w-R,T+ph);ctx.stroke();for(var j=0;j<=4;j++){var y=T+ph-j*ph/4;ctx.fillStyle="#607386";ctx.fillText(F(max*j/4),4,y+4);ctx.strokeStyle="#e1e7ed";ctx.beginPath();ctx.moveTo(L,y);ctx.lineTo(w-R,y);ctx.stroke()}function line(key,color){ctx.strokeStyle=color;ctx.lineWidth=3;ctx.beginPath();vals.forEach(function(v,i){var x=L+(vals.length===1?pw/2:i*pw/(vals.length-1)),y=T+ph-v[key]/max*ph;if(i===0)ctx.moveTo(x,y);else ctx.lineTo(x,y)});ctx.stroke();ctx.fillStyle=color;vals.forEach(function(v,i){var x=L+(vals.length===1?pw/2:i*pw/(vals.length-1)),y=T+ph-v[key]/max*ph;ctx.beginPath();ctx.arc(x,y,4,0,Math.PI*2);ctx.fill()})}line("i","#24618f");line("e","#23834d");ctx.fillStyle="#607386";vals.forEach(function(v,i){var x=L+(vals.length===1?pw/2:i*pw/(vals.length-1));ctx.fillText(v.d,x-8,h-18)});ctx.fillStyle="#24618f";ctx.fillText("Import",w-150,18);ctx.fillStyle="#23834d";ctx.fillText("Export",w-80,18)}
function printComplete(){show("report");document.body.classList.add("print-combined");renderAll();window.print();setTimeout(function(){document.body.classList.remove("print-combined")},700)}
function exportExcel(tables,filename,title){var html='<html><head><meta charset="UTF-8"></head><body><h2>'+E(title)+'</h2>'+tables.map(function(x){return'<h3>'+E(x[0])+'</h3>'+x[1].outerHTML}).join("")+'</body></html>',blob=new Blob([html],{type:"application/vnd.ms-excel;charset=utf-8;"}),url=URL.createObjectURL(blob),a=document.createElement("a");a.href=url;a.download=filename;a.click();setTimeout(function(){URL.revokeObjectURL(url)},1000)}
function excelComplete(){renderAll();exportExcel([["Audit report",document.querySelector("#v-report table.rep")],["Meter replacement readings",document.querySelector("#v-report #dailyReplacementCard table")],["Loss calculation",document.querySelector("#v-loss table")]],"Warud_Complete_Audit_Report_"+D()+".xls","220 kV Warud – Complete Daily Energy Audit & Loss Report")}
function monthlyExcel(){renderMonthly();exportExcel([["Monthly energy statement",document.querySelector("#v-monthly #monthlyBody").parentNode.parentNode],["Meter replacement details",document.querySelector("#v-monthly #monthlyMeterChanges").parentNode.parentNode],["Monthly loss",document.querySelector("#v-monthly #monthlyLossBody").parentNode.parentNode]],"Warud_Monthly_Audit_"+$("auditMonth").value+".xls","220 kV Warud – Monthly Energy Audit")}

/* Google Sheets cloud sync */
function cloudReady(){return !!(ST("warudEA_cloudUrl","")&&ST("warudEA_cloudKey",""))}
function cloudUrlLocked(){return !!ST("warudEA_cloudUrlLocked",false)&&!!ST("warudEA_cloudUrl","")}
function applyCloudUrlLock(){var input=$("cloudUrl"),note=$("cloudLockNote");if(!input)return;var locked=cloudUrlLocked();input.readOnly=locked;input.setAttribute("aria-readonly",locked?"true":"false");input.style.background=locked?"#eef2f7":"";input.title=locked?"This Google Apps Script URL is locked on this browser.":"URL will lock after successful connection.";if(note)note.textContent=locked?"<LOCKED> Google Sheets URL is saved on this browser and cannot be edited here. Use the same browser profile to retain this connection.":"The Web App URL will be locked on this browser after the first successful connection. It will not be editable accidentally."}
function lockCloudUrl(url){if(url){SV("warudEA_cloudUrl",url);SV("warudEA_cloudUrlLocked",true)}applyCloudUrlLock()}
function cloudSetStatus(t,isBad){var el=$("cloudStatus");if(el){el.textContent=t;el.style.color=isBad?"var(--bad)":""}}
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
function renderAll(){bayOptions();renderEntry();renderReport();renderLoss();renderHist();renderSetup();if($("auditMonth"))renderMonthly()}
function show(id){TABS.forEach(function(t){$("v-"+t[0]).classList.toggle("on",t[0]===id)});Array.prototype.forEach.call($("tabs").children,function(b){b.classList.toggle("on",b.dataset.id===id)});if(id!=="entry")renderAll();if(id==="monthly")renderMonthly()}
function setDate(d){$("date").value=d;var s=ST("warudEA_"+d,null);if(s){$("unit").value=s.unit||"MWh";$("by").value=s.prepared||$("by").value;$("desig").value=s.designation||$("desig").value;$("pd").value=s.periodStart||"";$("cd").value=s.periodEnd||d}else{$("pd").value="";$("cd").value=d}renderAll();loadBay()}
var ACT={
 saveAll:function(){if(!D()){status("Choose an audit date.");return}var snap=persist();renderAll();status("Audit saved locally for "+dmy(D()));if(cloudReady())cloudSaveDaily(snap,false,null)},
 saveBay:function(){saveBay(false)},saveNext:function(){saveBay(true)},clearBay:function(){var b=bay();if(b){delete cur()[b.id];persist()}loadBay();renderAll()},
 edit:function(id){$("bay").value=id;loadBay();window.scrollTo(0,0)},
 tab:function(id){show(id)},
 printComplete:function(){printComplete()},excelComplete:function(){excelComplete()},monthlyGenerate:function(){renderMonthly();status("Monthly report generated.")},monthlyPrint:function(){renderMonthly();show("monthly");window.print()},monthlyExcel:function(){monthlyExcel()},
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
document.addEventListener("input",function(ev){var t=ev.target;if(FIELDS.indexOf(t.id)>-1)preview();if(t.id==="by"){var m=staff.filter(function(x){return x[0]===t.value})[0];if(m)$("desig").value=m[1]||""}});
document.addEventListener("change",function(ev){var t=ev.target;if(t.dataset&&t.dataset.mf){var b=bays.filter(function(x){return x.id===t.dataset.mf})[0];if(b){b.meterDetails={common:{mf:t.value}};SV("warudEA_meters",bays);if(cloudReady())cloudSaveSettings()}}
 if(t.id==="bay")loadBay();if(t.id==="date")setDate(t.value);if(t.id==="unit")renderAll();if(t.id==="mrBay"||t.id==="mrWhen")fillOldMeterDefaults()});
$("tabs").innerHTML=TABS.map(function(t){return'<button data-act="tab" data-id="'+t[0]+'">'+t[1]+'</button>'}).join("");
$("cards").innerHTML=card("i","IMPORT – incoming energy")+card("e","EXPORT – outgoing energy");
refreshStaff();
$("ntype").innerHTML=TYPES.map(function(t){return"<option>"+t+"</option>"}).join("");
$("auditMonth").value=new Date().toISOString().slice(0,7);$("cloudUrl").value=ST("warudEA_cloudUrl","");$("cloudKey").value=ST("warudEA_cloudKey","");applyCloudUrlLock();setDate(new Date().toISOString().slice(0,10));show("entry");if(cloudReady()){cloudConnect()}
})();
</script></body></html>
