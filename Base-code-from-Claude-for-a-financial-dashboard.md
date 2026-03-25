<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Geek CCv1</title>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@300;400;500;600&family=Bebas+Neue&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<style>
:root{
  --bg:#0e0c09;--ink:#f0ece3;--surface:#151209;--surface2:#1e1b14;
  --border:#2d2820;--border2:#3e3830;
  --red:#e05040;--red-dim:#3a1510;--red-mid:#6a2518;--red-bg:rgba(224,80,64,.07);
  --green:#3db870;--green-dim:#0d2818;--green-mid:#1a5030;--green-bg:rgba(61,184,112,.07);
  --amber:#e09030;--amber-dim:#2a1a05;--amber-mid:#5a3510;--amber-bg:rgba(224,144,48,.07);
  --blue:#4a90e0;--muted:#6a6358;--muted2:#4a4338;
}
body.light{
  --bg:#f5f2eb;--ink:#1a1610;--surface:#fff;--surface2:#eceae2;
  --border:#d8d3c8;--border2:#c4bfb2;
  --red:#b83028;--red-dim:#fdf0ee;--red-mid:#e5bfbc;--red-bg:rgba(184,48,40,.06);
  --green:#1c6b3a;--green-dim:#edf7f1;--green-mid:#b5d9c4;--green-bg:rgba(28,107,58,.06);
  --amber:#a85800;--amber-dim:#fdf5ec;--amber-mid:#edcfa0;--amber-bg:rgba(168,88,0,.06);
  --blue:#1a3a6b;--muted:#7a7368;--muted2:#b0a898;
}
body.light header,body.light .page-nav{background:#1a1610;}
body.light .nut-bar{background:#211d17;}
body.light .hol-bar{background:#edf7f1;border-bottom-color:#b5d9c4;}
body.light .hol-title{color:#1c6b3a;}
body.light .hg-lbl{color:#1a1610;}
body.light .hg-save{color:#1c6b3a;}
body.light .hol-total-val{color:#1c6b3a;}

*{margin:0;padding:0;box-sizing:border-box;}
body{background:var(–bg);color:var(–ink);font-family:‘IBM Plex Mono’,monospace;font-size:12px;min-height:100vh;}

/* FLOATING TOOLTIP */
#tt{position:fixed;background:#1a1610;color:#f0ece3;padding:8px 11px;border-radius:4px;font-family:‘IBM Plex Mono’;font-size:10px;line-height:1.55;max-width:230px;z-index:9999;pointer-events:none;opacity:0;transition:opacity .12s;box-shadow:0 4px 16px rgba(0,0,0,.5);border:1px solid #3e3830;}
#tt.show{opacity:1;}
[data-tip]{cursor:help;}

/* HEADER */
header{background:#080604;border-bottom:1px solid var(–border);padding:0 24px;display:flex;align-items:center;justify-content:space-between;height:50px;position:sticky;top:0;z-index:200;}
.logo{font-family:‘Bebas Neue’;font-size:20px;letter-spacing:2px;color:var(–amber);}
.logo span{color:var(–ink);}
.hdr-right{display:flex;align-items:center;gap:12px;}
.hdr-bal-lbl{font-size:9px;color:var(–muted);letter-spacing:1.5px;text-transform:uppercase;}
.hdr-bal-val{font-family:‘Bebas Neue’;font-size:20px;color:var(–red);letter-spacing:1px;line-height:1;}
.hdr-bal-input{background:var(–surface2);border:1px solid var(–border2);color:var(–amber);padding:4px 7px;border-radius:3px;font-family:‘Bebas Neue’;font-size:16px;letter-spacing:1px;width:96px;text-align:right;outline:none;}
.hdr-bal-input:focus{border-color:var(–amber);}
.theme-btn{background:transparent;border:1px solid var(–border2);color:var(–muted);padding:5px 10px;border-radius:3px;cursor:pointer;font-family:‘IBM Plex Mono’;font-size:10px;letter-spacing:1px;text-transform:uppercase;transition:all .15s;display:flex;align-items:center;gap:5px;white-space:nowrap;}
.theme-btn:hover{border-color:var(–amber);color:var(–amber);}

/* CRISIS */
.crisis{padding:8px 24px;display:flex;align-items:center;gap:10px;font-size:11px;line-height:1.5;}
.crisis-dot{width:7px;height:7px;background:#fff;border-radius:50%;flex-shrink:0;animation:pulse 1.2s infinite;}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.3;transform:scale(1.5)}}

/* NUT BAR */
.nut-bar{background:#0a0805;border-bottom:1px solid var(–border);padding:10px 24px;display:flex;align-items:center;}
.nut-label{font-family:‘Bebas Neue’;font-size:12px;letter-spacing:2px;color:var(–muted);margin-right:16px;white-space:nowrap;}
.nut-segs{flex:1;display:flex;gap:2px;height:28px;}
.nut-seg{height:100%;display:flex;align-items:center;justify-content:center;font-size:9px;color:rgba(255,255,255,.8);border-radius:2px;padding:0 5px;white-space:nowrap;overflow:hidden;cursor:help;}
.nut-result{margin-left:16px;display:flex;flex-direction:column;align-items:flex-end;}
.nut-res-lbl{font-size:9px;color:var(–muted);letter-spacing:1px;text-transform:uppercase;}
.nut-res-val{font-family:‘Bebas Neue’;font-size:20px;letter-spacing:1px;}
.nut-res-val.neg{color:var(–red);}
.nut-res-val.pos{color:var(–green);}

/* HOL BAR */
.hol-bar{background:var(–green-dim);border-bottom:1px solid var(–green-mid);padding:9px 24px;display:flex;align-items:center;gap:18px;flex-wrap:wrap;}
.hol-title{font-family:‘Bebas Neue’;font-size:12px;letter-spacing:2px;color:var(–green);white-space:nowrap;}
.hg{display:flex;align-items:center;gap:7px;}
.hg-lbl{font-size:11px;}
.hg-lbl small{color:var(–muted);font-size:9px;}
.hg-red{display:flex;align-items:center;gap:4px;font-size:9px;color:var(–muted);}
.hg-red input{background:var(–surface2);border:1px solid var(–border2);color:var(–green);padding:3px 5px;border-radius:3px;font-family:‘IBM Plex Mono’;font-size:11px;width:62px;outline:none;text-align:right;}
.hg-save{font-family:‘Bebas Neue’;font-size:13px;color:var(–green);letter-spacing:1px;min-width:75px;}
.hol-total{margin-left:auto;text-align:right;}
.hol-total-lbl{font-size:9px;color:var(–muted);letter-spacing:1px;text-transform:uppercase;}
.hol-total-val{font-family:‘Bebas Neue’;font-size:18px;color:var(–green);letter-spacing:1px;}
.toggle{position:relative;display:inline-block;width:35px;height:18px;}
.toggle input{opacity:0;width:0;height:0;}
.tsl{position:absolute;cursor:pointer;top:0;left:0;right:0;bottom:0;background:var(–border2);border-radius:18px;transition:.2s;}
.tsl:before{position:absolute;content:””;height:12px;width:12px;left:3px;bottom:3px;background:var(–muted);border-radius:50%;transition:.2s;}
input:checked+.tsl{background:var(–green-mid);}
input:checked+.tsl:before{transform:translateX(17px);background:var(–green);}

/* PAGE NAV */
.page-nav{background:#080604;border-bottom:1px solid var(–border);display:flex;padding:0 24px;position:sticky;top:50px;z-index:190;}
.pnav-btn{background:transparent;border:none;border-bottom:2px solid transparent;color:var(–muted);padding:11px 18px;cursor:pointer;font-family:‘IBM Plex Mono’;font-size:10px;letter-spacing:1.5px;text-transform:uppercase;transition:all .15s;white-space:nowrap;}
.pnav-btn:hover{color:var(–ink);}
.pnav-btn.on{color:var(–amber);border-bottom-color:var(–amber);}

/* PAGES */
.page{display:none;padding:18px 24px;flex-direction:column;gap:14px;}
.page.active{display:flex;}

/* SHARED */
.sec-hdr{display:flex;align-items:baseline;gap:8px;margin-bottom:10px;}
.sec-num{font-family:‘Bebas Neue’;font-size:24px;color:var(–muted2);line-height:1;letter-spacing:1px;}
.sec-title{font-family:‘Bebas Neue’;font-size:15px;letter-spacing:2px;}
.sec-sub{font-size:9px;color:var(–muted);letter-spacing:1px;text-transform:uppercase;margin-left:4px;}

.card{background:var(–surface);border:1px solid var(–border);border-radius:4px;padding:14px;}
.card-lbl{font-size:9px;color:var(–muted);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:4px;}
.card-val{font-family:‘Bebas Neue’;font-size:22px;letter-spacing:1px;line-height:1;margin-bottom:3px;}
.card-sub{font-size:9px;color:var(–muted);}
.tr{border-top:2px solid var(–red);}
.tg{border-top:2px solid var(–green);}
.ta{border-top:2px solid var(–amber);}
.tb{border-top:2px solid var(–blue);}
.tn{border-top:2px solid var(–border2);}
.cr{color:var(–red)!important;}
.cg{color:var(–green)!important;}
.ca{color:var(–amber)!important;}
.cb{color:var(–blue)!important;}
.pos{color:var(–green)!important;}
.neg{color:var(–red)!important;}
.warn{color:var(–amber)!important;}

.g2{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
.g3{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;}
.g4{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;}
.g5{display:grid;grid-template-columns:repeat(5,1fr);gap:10px;}

.ei{background:var(–surface2);border:1px solid var(–border2);color:var(–ink);padding:4px 7px;border-radius:3px;font-family:‘IBM Plex Mono’;font-size:11px;width:100%;outline:none;transition:border-color .15s;margin-top:4px;}
.ei:focus{border-color:var(–amber);}
.ei-lbl{font-size:9px;color:var(–muted);letter-spacing:.5px;text-transform:uppercase;display:block;margin-bottom:2px;}

input[type=range]{-webkit-appearance:none;width:100%;height:3px;background:var(–border2);border-radius:2px;outline:none;cursor:pointer;margin-top:3px;}
input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:13px;height:13px;background:var(–amber);border-radius:50%;cursor:pointer;}

.stat-box{background:var(–surface2);border-radius:3px;padding:9px;text-align:center;}
.stat-val{font-family:‘Bebas Neue’;font-size:17px;letter-spacing:1px;margin-bottom:2px;}
.stat-val.g{color:var(–green);}
.stat-val.r{color:var(–red);}
.stat-val.a{color:var(–amber);}
.stat-lbl{font-size:9px;color:var(–muted);letter-spacing:.5px;text-transform:uppercase;}

/* WATERFALL */
.wf-row{display:flex;align-items:center;gap:8px;padding:6px 9px;border-radius:3px;margin-bottom:2px;}
.wf-lbl{flex:1;font-size:10px;}
.wf-bw{width:130px;height:5px;background:var(–surface2);border-radius:2px;overflow:hidden;}
.wf-b{height:100%;border-radius:2px;transition:width .4s;}
.wf-amt{width:76px;text-align:right;font-size:10px;font-weight:500;}
.wf-slbl{font-size:8px;color:var(–muted2);letter-spacing:2px;text-transform:uppercase;padding:6px 9px 1px;display:block;}
.wf-hdr{background:var(–surface2);font-weight:600;}
.wf-gp{background:var(–green-bg);border:1px solid var(–green-mid);}
.wf-net-pos{background:var(–green-bg);border:1.5px solid var(–green-mid);}
.wf-net-neg{background:var(–red-bg);border:1.5px solid var(–red-mid);}
.wf-cogs{background:rgba(224,80,64,.05);}
.wf-fixed{background:rgba(224,144,48,.05);}
.wf-debt{background:rgba(74,144,224,.05);}

/* MIX BAR */
.mix-stack{height:9px;background:var(–surface2);border-radius:4px;overflow:hidden;display:flex;margin:5px 0;}
.mix-lfe{background:var(–green);transition:width .4s;}
.mix-bday{background:var(–amber);transition:width .4s;}

/* LOAN ROWS */
.loan-row{display:flex;justify-content:space-between;align-items:center;padding:8px 11px;background:var(–surface);border:1px solid var(–border);border-radius:3px;margin-bottom:5px;}
.loan-name{font-size:11px;}
.loan-meta{font-size:9px;color:var(–muted);}
.loan-bal input{background:transparent;border:none;border-bottom:1px solid var(–border2);color:var(–red);font-family:‘Bebas Neue’;font-size:16px;letter-spacing:1px;width:100px;text-align:right;outline:none;}
.lr-red{border-left:3px solid var(–red);}
.lr-amber{border-left:3px solid var(–amber);}
.lr-blue{border-left:3px solid var(–blue);}

/* HISTORY TABLE */
.hist-table{width:100%;border-collapse:collapse;}
.hist-table th{font-size:9px;color:var(–muted);letter-spacing:1px;text-transform:uppercase;text-align:right;padding:5px 8px;border-bottom:1px solid var(–border);}
.hist-table th:first-child{text-align:left;}
.hist-table td{padding:6px 8px;text-align:right;border-bottom:1px solid rgba(46,40,32,.6);font-size:11px;color:var(–muted);}
.hist-table td:first-child{text-align:left;color:var(–ink);}
.hist-table tr:hover td{color:var(–ink);background:rgba(255,255,255,.02);}

/* MONTH COLS */
.month-col{background:var(–surface);border:1px solid var(–border);border-radius:4px;overflow:hidden;}
.month-hdr{background:var(–surface2);border-bottom:1px solid var(–border);padding:8px 11px;display:flex;justify-content:space-between;align-items:center;}
.month-name{font-family:‘Bebas Neue’;font-size:13px;letter-spacing:2px;}
.month-net{font-family:‘Bebas Neue’;font-size:14px;letter-spacing:1px;}
.month-net.pos{color:var(–green);}
.month-net.neg{color:var(–red);}
.month-body{padding:9px 11px;}
.lr{display:flex;justify-content:space-between;align-items:center;padding:3px 0;border-bottom:1px solid rgba(62,56,48,.4);font-size:10px;}
.lr:last-child{border-bottom:none;}
.lr .ll{color:var(–muted);flex:1;}
.lr .lv{font-weight:500;}
.lsec{font-size:8px;color:var(–muted2);letter-spacing:2px;text-transform:uppercase;padding:5px 0 2px;display:block;}
.lr.total{border-top:2px solid var(–border2);margin-top:4px;padding-top:6px;}
.lr.total .ll{font-family:‘Bebas Neue’;font-size:11px;letter-spacing:1px;color:var(–ink);}
.lr.total .lv{font-family:‘Bebas Neue’;font-size:12px;letter-spacing:1px;}
.badge{border-radius:3px;padding:4px 7px;margin-top:5px;font-size:9px;}
.badge.bad{background:var(–red-dim);border:1px solid var(–red-mid);color:var(–red);}
.badge.ok{background:var(–green-dim);border:1px solid var(–green-mid);color:var(–green);}

/* BE */
.be-display{padding:14px;background:var(–surface2);border-radius:4px;border:1px solid var(–border2);}
.be-big{font-family:‘Bebas Neue’;font-size:42px;letter-spacing:2px;color:var(–amber);line-height:1;}
.be-progress-bg{height:8px;background:var(–surface);border-radius:4px;overflow:hidden;margin:8px 0;}
.be-progress-fill{height:100%;border-radius:4px;background:linear-gradient(90deg,var(–red),var(–amber),var(–green));transition:width .4s;}
.be-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:10px;}

/* RUNWAY */
.sum-box{background:var(–amber-dim);border:1px solid var(–amber-mid);border-radius:4px;padding:14px;}
.sum-big{font-family:‘Bebas Neue’;font-size:44px;letter-spacing:2px;color:var(–amber);line-height:1;}
.sum-sub{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:10px;padding-top:10px;border-top:1px solid var(–amber-mid);}
.ss{display:flex;flex-direction:column;gap:2px;}
.ss-lbl{font-size:9px;color:var(–muted);letter-spacing:1px;text-transform:uppercase;}
.ss-val{font-family:‘Bebas Neue’;font-size:16px;letter-spacing:1px;}
.rw-bar{background:var(–surface2);border:1px solid var(–border);border-radius:4px;padding:11px 14px;display:flex;align-items:center;gap:12px;flex-wrap:wrap;}
.rw-lbl{font-size:9px;color:var(–muted);letter-spacing:1.5px;text-transform:uppercase;white-space:nowrap;}
.rw-btns{display:flex;gap:4px;}
.rw-btn{background:var(–surface);border:1px solid var(–border2);color:var(–muted);padding:5px 14px;border-radius:3px;cursor:pointer;font-family:‘IBM Plex Mono’;font-size:10px;letter-spacing:1px;text-transform:uppercase;transition:all .15s;}
.rw-btn:hover{border-color:var(–amber);color:var(–amber);}
.rw-btn.on{background:var(–amber);color:#080604;border-color:var(–amber);font-weight:600;}
.rw-result{margin-left:auto;display:flex;gap:18px;}
.rwr{display:flex;flex-direction:column;align-items:flex-end;}
.rwr-lbl{font-size:9px;color:var(–muted);letter-spacing:1px;text-transform:uppercase;}
.rwr-val{font-family:‘Bebas Neue’;font-size:20px;letter-spacing:1px;line-height:1.1;}

/* BILLS */
.bills-section{background:var(–surface);border:1px solid var(–border);border-radius:4px;padding:13px;}
.bill-row{display:flex;flex-direction:column;gap:2px;}
.bill-row label{display:flex;justify-content:space-between;font-size:11px;}
.bsv{font-weight:600;}
.bill-sub{font-size:9px;color:var(–muted2);}
.bills-footer{margin-top:9px;padding:8px 11px;background:var(–surface2);border-radius:3px;display:flex;justify-content:space-between;align-items:center;border:1px solid var(–border2);}

/* CHART */
.chart-card{background:var(–surface);border:1px solid var(–border);border-radius:4px;padding:13px;}
.chart-title{font-size:9px;color:var(–muted);letter-spacing:2px;text-transform:uppercase;margin-bottom:9px;}

/* TABS */
.tabs{display:flex;gap:4px;margin-bottom:10px;}
.tab{background:transparent;border:1px solid var(–border);color:var(–muted);padding:4px 11px;border-radius:3px;cursor:pointer;font-family:‘IBM Plex Mono’;font-size:10px;letter-spacing:.5px;text-transform:uppercase;transition:all .15s;}
.tab.on{background:var(–surface2);border-color:var(–amber);color:var(–amber);}

::-webkit-scrollbar{width:3px;height:3px;}
::-webkit-scrollbar-track{background:var(–bg);}
::-webkit-scrollbar-thumb{background:var(–border2);border-radius:2px;}
hr{border:none;border-top:1px solid var(–border);margin:8px 0;}
</style>

</head>
<body>

<!-- FLOATING TOOLTIP -->

<div id="tt"></div>

<header>
  <div>
    <div class="logo">GEEK <span>CCv1</span></div>
    <div style="font-size:9px;color:#6b6358;letter-spacing:1px;margin-top:1px;">GameTruck LA · March 24, 2026</div>
  </div>
  <div class="hdr-right">
    <button class="theme-btn" id="theme-btn" onclick="toggleTheme()">
      <span id="theme-icon">☀</span><span id="theme-label">Light Mode</span>
    </button>
    <div style="text-align:right;">
      <div class="hdr-bal-lbl">Bank Balance</div>
      <div class="hdr-bal-val" id="hdr-bal">$1,802</div>
    </div>
    <div>
      <div style="font-size:9px;color:#6b6358;margin-bottom:2px;">Edit</div>
      <input class="hdr-bal-input" id="in-bank" type="number" value="1802" oninput="onBankChange()">
    </div>
  </div>
</header>

<div class="crisis" id="crisis-strip">
  <div class="crisis-dot"></div>
  <span id="crisis-text">Loading...</span>
</div>

<div class="nut-bar">
  <div class="nut-label"
    data-tip="Each colored segment shows one fixed cost as a share of your total monthly nut. Hover any segment for its dollar amount. Does not include variable costs like payroll.">MONTHLY NUT</div>
  <div class="nut-segs" id="nut-segs"></div>
  <div class="nut-result">
    <div class="nut-res-lbl"
      data-tip="Estimated monthly net income based on your event mix inputs. Gross Profit minus Fixed Nut minus Franchise, Marketing, Maintenance, and Owner Draw. This is hypothetical — uses what you type, not actual bookings.">Est. Net / Mo</div>
    <div class="nut-res-val" id="nut-net">—</div>
  </div>
</div>

<div class="hol-bar">
  <div class="hol-title" data-tip="Toggle these on if your lender agrees to reduce or pause payments. The savings flow through every calculation — runway, waterfall, break-even — instantly.">Payment Holidays</div>
  <div class="hg">
    <label class="toggle"><input type="checkbox" id="tog-b59" onchange="updateAll()"><span class="tsl"></span></label>
    <div class="hg-lbl">Bank Five Nine <small>($4,500/mo)</small></div>
    <div class="hg-red">reduce to $<input type="number" id="b59-hpmt" value="0" oninput="updateAll()"></div>
    <div class="hg-save" id="b59-hsave"></div>
  </div>
  <div style="width:1px;height:20px;background:var(--green-mid);"></div>
  <div class="hg">
    <label class="toggle"><input type="checkbox" id="tog-kin" onchange="updateAll()"><span class="tsl"></span></label>
    <div class="hg-lbl">Kinecta <small>($1,500/mo)</small></div>
    <div class="hg-red">reduce to $<input type="number" id="kin-hpmt" value="0" oninput="updateAll()"></div>
    <div class="hg-save" id="kin-hsave"></div>
  </div>
  <div class="hol-total">
    <div class="hol-total-lbl">Holiday savings / mo</div>
    <div class="hol-total-val" id="hol-total">$0</div>
  </div>
</div>

<nav class="page-nav">
  <button class="pnav-btn on" onclick="showPage('overview',this)">Overview</button>
  <button class="pnav-btn" onclick="showPage('breakeven',this)">Break-Even</button>
  <button class="pnav-btn" onclick="showPage('runway',this)">Cash Runway</button>
  <button class="pnav-btn" onclick="showPage('waterfall',this)">Money Waterfall</button>
  <button class="pnav-btn" onclick="showPage('debt',this)">Debt Tracker</button>
  <button class="pnav-btn" onclick="showPage('history',this)">History</button>
</nav>

<!-- ══ PAGE 1: OVERVIEW ══ -->

<div class="page active" id="page-overview">
  <div class="g5">
    <div class="card tr"><div class="card-lbl" data-tip="Your actual cash in the bank today. Update the field in the top-right header. Every calculation recalculates instantly.">Cash Today</div><div class="card-val cr" id="ov-cash">$1,802</div><div class="card-sub">Mar 24, 2026</div></div>
    <div class="card ta"><div class="card-lbl" data-tip="Total fixed bills per month BEFORE a single event runs. Loan payments + insurance + storage + OpEx. Does NOT include payroll, franchise fees, or marketing. Edit the cards below.">Monthly Fixed Nut</div><div class="card-val ca" id="ov-nut">—</div><div class="card-sub">Before any events run</div></div>
    <div class="card tr"><div class="card-lbl" data-tip="B59 $290K · Kinecta $75K · Joel $46K · Credit Cards/Amex $69K. Update balances on the Debt Tracker page as you pay down.">Total Debt</div><div class="card-val cr" id="ov-debt">$415K+</div><div class="card-sub">B59+Kin+Joel+CC</div></div>
    <div class="card tb"><div class="card-lbl" data-tip="Total cash receipts in 2025 from your GTLA tracking sheet — a 35% drop from 2024's $627K. Hardcoded from your files, does not update from sliders.">2025 Revenue</div><div class="card-val cb">$406K</div><div class="card-sub">−35% vs 2024</div></div>
    <div class="card tg"><div class="card-lbl" data-tip="Revenue from confirmed 2026 events in your portal at the time of the data pull. Jan $27,465 · Feb $16,568 · Mar $20,670. Does not include bookings added since then.">2026 Booked</div><div class="card-val cg">$65,437</div><div class="card-sub">122 confirmed events</div></div>
  </div>

  <div>
    <div class="sec-hdr"><div class="sec-num">01</div><div class="sec-title">THE FIXED NUT</div><div class="sec-sub">Edit each line · auto-updates everywhere</div></div>
    <div class="g4" style="margin-bottom:10px;">
      <div class="card tr"><div class="card-lbl">Loan Payments</div><div class="card-val cr" id="d-debt">$6,000</div><div class="card-sub">B59 $4,500 · Kin $1,500</div><input class="ei" type="number" id="in-debt" value="6000" oninput="updateAll()"></div>
      <div class="card tr"><div class="card-lbl">Insurance</div><div class="card-val cr" id="d-insure">$3,377</div><div class="card-sub">BA $3,000 · GL $377</div><input class="ei" type="number" id="in-insure" value="3377" oninput="updateAll()"></div>
      <div class="card ta"><div class="card-lbl">Storage</div><div class="card-val ca" id="d-storage">$2,095</div><div class="card-sub">5 units — RV40/41/42+others</div><input class="ei" type="number" id="in-storage" value="2095" oninput="updateAll()"></div>
      <div class="card tn"><div class="card-lbl">OpEx / Software</div><div class="card-val" id="d-opex">$777</div><div class="card-sub">TMobile · HubSpot · tools</div><input class="ei" type="number" id="in-opex" value="777" oninput="updateAll()"></div>
    </div>
    <div style="background:var(--surface);border:1px solid var(--border);border-radius:4px;padding:11px 16px;display:flex;justify-content:space-between;align-items:center;">
      <div>
        <div style="font-size:9px;color:var(--muted);letter-spacing:2px;text-transform:uppercase;">Total Fixed Monthly Nut</div>
        <div style="font-family:'Bebas Neue';font-size:28px;letter-spacing:1px;color:var(--ink);" id="total-nut">$12,249 / mo</div>
      </div>
      <div style="text-align:right;">
        <div style="font-size:9px;color:var(--muted);letter-spacing:1px;text-transform:uppercase;margin-bottom:3px;">Holiday savings active</div>
        <div style="font-family:'Bebas Neue';font-size:20px;color:var(--green);" id="ov-hol-save">$0 / mo</div>
      </div>
    </div>
  </div>

  <div class="g5">
    <div class="stat-box" data-tip="(Revenue − COGS) ÷ Revenue. How much you keep after direct event costs — staff, fuel, card fees. 2024 actual: 62.2%. Goes green above 55%."><div class="stat-val a" id="ov-gm">—</div><div class="stat-lbl">Gross Margin</div></div>
    <div class="stat-box" data-tip="Net Income ÷ Revenue. Profit after everything. 2024 actual was just 0.9% — nearly zero. Any positive is green. Target: consistently above 10%."><div class="stat-val" id="ov-nm">—</div><div class="stat-lbl">Net Margin</div></div>
    <div class="stat-box" data-tip="LFE Revenue ÷ Total Revenue. Goes green above 40%. 2024 actual ~45%. Your most important strategic number — every LFE replaces roughly 5 birthday parties in gross profit."><div class="stat-val" id="ov-lfe-pct">—</div><div class="stat-lbl">LFE % of Rev</div></div>
    <div class="stat-box" data-tip="Total Revenue ÷ Total Event Count. Blended average ticket. 2024: $833 · 2025 YTD: $1,117. Higher means the LFE mix is improving."><div class="stat-val a" id="ov-rpe">—</div><div class="stat-lbl">Rev / Event</div></div>
    <div class="stat-box" data-tip="Gross Profit ÷ Fixed Nut. How many times your gross profit covers your fixed bills. Below 1.0x = gross profit alone can't pay the nut. Goes green above 1.5x."><div class="stat-val" id="ov-nut-cov">—</div><div class="stat-lbl">Nut Coverage</div></div>
  </div>
</div>

<!-- ══ PAGE 2: BREAK-EVEN ══ -->

<div class="page" id="page-breakeven">
  <div class="sec-hdr"><div class="sec-num">BE</div><div class="sec-title">BREAK-EVEN CALCULATOR</div><div class="sec-sub">Uses event mix inputs below — not historical averages</div></div>

  <div class="g3">
    <div class="card">
      <div class="card-lbl" style="color:var(--green);">Large Format Events (LFE)</div>
      <div style="font-size:10px;color:var(--muted);margin-bottom:9px;" data-tip="Corp, school, org events. Avg ticket $2,615 in 2024. COGS default 30% — you keep 70 cents of every LFE dollar after event costs.">Corp/school/org. Avg $2,615 · ~64% margin</div>
      <div class="g2" style="gap:8px;">
        <div><label class="ei-lbl" data-tip="How many LFEs you plan to run this month. Change this to see how it affects break-even and net income.">Events / Mo</label><input class="ei" type="number" id="lfe-ct" value="9" oninput="updateAll()"></div>
        <div><label class="ei-lbl" data-tip="Average revenue per LFE. 2024 actual was $2,615. 2025 YTD average jumped to $2,800+. Update as your pricing changes.">Avg Ticket ($)</label><input class="ei" type="number" id="lfe-tk" value="2615" oninput="updateAll()"></div>
        <div><label class="ei-lbl" data-tip="LFE cost of goods as a % of revenue. Includes event staff wages, payroll taxes, fuel. Default 30% — lower than parties because LFEs are more efficient per dollar.">COGS %</label><input class="ei" type="number" id="lfe-cg" value="30" oninput="updateAll()"></div>
        <div style="display:flex;flex-direction:column;justify-content:flex-end;">
          <div style="font-size:9px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;margin-bottom:2px;" data-tip="LFE Count × Avg Ticket × (1 − COGS%). This is the gross profit from LFEs before any overhead.">Monthly GP</div>
          <div style="font-family:'Bebas Neue';font-size:22px;color:var(--green);" id="lfe-gp">$0</div>
        </div>
      </div>
    </div>

```
<div class="card">
  <div class="card-lbl" style="color:var(--amber);">Birthday / Standard Parties</div>
  <div style="font-size:10px;color:var(--muted);margin-bottom:9px;" data-tip="High-volume, lower ticket events. 2024 avg $492. COGS default 42% — higher labor ratio per dollar vs LFEs.">High vol, lower ticket. Avg $492 · ~58% margin</div>
  <div class="g2" style="gap:8px;">
    <div><label class="ei-lbl" data-tip="How many birthday/standard parties you plan to run this month.">Events / Mo</label><input class="ei" type="number" id="bday-ct" value="46" oninput="updateAll()"></div>
    <div><label class="ei-lbl" data-tip="Average revenue per party. 2024 actual was $492 for a 2hr Bonanza. Update if your pricing changes.">Avg Ticket ($)</label><input class="ei" type="number" id="bday-tk" value="492" oninput="updateAll()"></div>
    <div><label class="ei-lbl" data-tip="Party COGS as % of revenue. Includes staff, fuel, CC fees. Higher than LFEs because shorter events have less revenue to spread fixed per-event costs over.">COGS %</label><input class="ei" type="number" id="bday-cg" value="42" oninput="updateAll()"></div>
    <div style="display:flex;flex-direction:column;justify-content:flex-end;">
      <div style="font-size:9px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;margin-bottom:2px;" data-tip="Party Count × Avg Ticket × (1 − COGS%). Gross profit from parties before overhead.">Monthly GP</div>
      <div style="font-family:'Bebas Neue';font-size:22px;color:var(--amber);" id="bday-gp">$0</div>
    </div>
  </div>
</div>

<div class="card" style="background:var(--surface2);">
  <div class="card-lbl">Variable Overhead (adjust here or on Waterfall)</div>
  <div class="g2" style="gap:8px;margin-bottom:8px;">
    <div><label class="ei-lbl" data-tip="Franchise royalties (6.25% of revenue) + tech fee + global ad fund + operational services. Scales with revenue — more events = higher royalties.">Franchise Fees</label><input class="ei" type="number" id="sl-ff-v" value="3200" oninput="updateAll()"></div>
    <div><label class="ei-lbl" data-tip="Ad spend only. 2024 avg was $3,973/mo. Default set lower at $1,500 — adjust upward as you ramp bookings.">Marketing</label><input class="ei" type="number" id="sl-mkt-v" value="1500" oninput="updateAll()"></div>
    <div><label class="ei-lbl" data-tip="Budget for repairs — planned and emergency. 2024 actual was $4,807/mo. Set lower here to reflect fewer assets in 2026.">Maintenance</label><input class="ei" type="number" id="sl-maint-v" value="2000" oninput="updateAll()"></div>
    <div><label class="ei-lbl" data-tip="Owner salary or draw. Currently $0 — add a number here if you start paying yourself.">Owner Draw</label><input class="ei" type="number" id="sl-owner-v" value="0" oninput="updateAll()"></div>
  </div>
</div>
```

  </div>

  <div class="g2">
    <div class="be-display">
      <div style="font-size:9px;color:var(--muted);text-transform:uppercase;letter-spacing:1.5px;margin-bottom:4px;"
        data-tip="Formula: (Fixed Nut + Variable Overhead) ÷ Gross Margin %. The minimum monthly revenue needed so gross profit covers all costs. This is your survival threshold.">Break-Even Revenue Needed / Mo</div>
      <div class="be-big" id="be-result">$0</div>
      <div style="font-size:10px;color:var(--muted);margin-top:4px;" id="be-desc">—</div>
      <div class="be-progress-bg"><div class="be-progress-fill" id="be-bar" style="width:0%"></div></div>
      <div style="display:flex;justify-content:space-between;font-size:9px;color:var(--muted2);margin-bottom:8px;">
        <span>$0</span><span id="be-curr-lbl">Current rev</span><span id="be-max-lbl">Max</span>
      </div>
      <div class="be-grid">
        <div class="stat-box" data-tip="Minimum LFEs needed to break even, holding party count constant. Formula: (Total fixed need − Party GP) ÷ GP per LFE. Usually a small number — which is why LFEs are so valuable."><div class="stat-val a" id="be-lfe">—</div><div class="stat-lbl">LFEs to BE</div></div>
        <div class="stat-box" data-tip="Minimum parties needed to break even, holding LFE count constant. Usually a much larger number than LFEs — this illustrates why shifting to LFEs matters so much."><div class="stat-val a" id="be-bday">—</div><div class="stat-lbl">Parties to BE</div></div>
        <div class="stat-box" data-tip="Estimated monthly net income at this event mix. Formula: Gross Profit − Fixed Nut − Franchise − Marketing − Maintenance − Owner Draw. Hypothetical — uses your inputs, not actual bookings."><div class="stat-val" id="be-net">—</div><div class="stat-lbl">Est. Net / Mo</div></div>
      </div>
    </div>

```
<div class="chart-card">
  <div class="chart-title" data-tip="Revenue line = straight diagonal from $0 up. Cost line = fixed costs plus COGS that scales with revenue. Where the lines cross = break-even. Everything to the right of the crossing is profit.">Cost vs Revenue Curve</div>
  <canvas id="chart-be" height="200"></canvas>
</div>
```

  </div>

  <div class="card" style="background:var(--surface2);">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px;">
      <div style="font-family:'Bebas Neue';font-size:18px;letter-spacing:1px;" id="mix-rev">$0 total revenue</div>
      <div style="font-size:10px;color:var(--muted);">LFE <span id="mix-lfe-pct" style="color:var(--green);font-weight:600;">—</span> &nbsp; Party <span id="mix-bday-pct" style="color:var(--amber);font-weight:600;">—</span></div>
    </div>
    <div class="mix-stack"><div class="mix-lfe" id="mix-bar-lfe" style="width:30%"></div><div class="mix-bday" id="mix-bar-bday" style="width:70%"></div></div>
    <div style="display:flex;gap:20px;font-size:11px;margin-top:6px;">
      <span style="color:var(--muted)">Gross Profit: <strong id="mix-gp" class="cg">—</strong></span>
      <span style="color:var(--muted)">Fixed Nut: <strong id="mix-nut" class="cr">—</strong></span>
      <span style="color:var(--muted)">Variable: <strong id="mix-var" class="ca">—</strong></span>
      <span style="color:var(--muted)">Net: <strong id="mix-net">—</strong></span>
    </div>
  </div>
</div>

<!-- ══ PAGE 3: CASH RUNWAY ══ -->

<div class="page" id="page-runway">
  <div class="rw-bar">
    <div class="rw-lbl" data-tip="How many months do you need to survive? Select 2, 3, or 4 and the cash needed updates instantly. April and May are the hardest months — thin bookings, full fixed bills.">Survive for:</div>
    <div class="rw-btns">
      <button class="rw-btn on" onclick="setRunway(2,this)">2 Months</button>
      <button class="rw-btn" onclick="setRunway(3,this)">3 Months</button>
      <button class="rw-btn" onclick="setRunway(4,this)">4 Months</button>
    </div>
    <div class="rw-result">
      <div class="rwr"><div class="rwr-lbl" data-tip="Total outflows (fixed bills × months + variable costs × months) plus safety buffer ($3K), minus future booked revenue, minus current bank balance. Worst-case injection needed.">Gross needed</div><div class="rwr-val ca" id="rw-gross">—</div></div>
      <div class="rwr"><div class="rwr-lbl" data-tip="Gross needed minus your $1,500 in outstanding invoices. Update the bank balance if you collect some of this.">After collections</div><div class="rwr-val cr" id="rw-coll">—</div></div>
      <div class="rwr"><div class="rwr-lbl" data-tip="What you still need after your future booked event revenue pays out. 'Covered ✓' in green means booked events close the gap — you just need to survive until they pay.">After booked rev</div><div class="rwr-val" id="rw-rev">—</div></div>
      <div class="rwr"><div class="rwr-lbl" data-tip="What's left if B59 and/or Kinecta grant a payment holiday for the full period. Use the toggles above to configure the reduced amount.">With holidays</div><div class="rwr-val cg" id="rw-hol">—</div></div>
    </div>
  </div>

  <div class="card">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:9px;">
      <div style="font-size:9px;color:var(--muted);letter-spacing:2px;text-transform:uppercase;"
        data-tip="Events already booked in your system that have NOT yet happened and have NOT yet paid. Update these as new bookings come in or deposits are collected. The dashboard never guesses — it uses only what you enter here.">Future Booked Revenue — Not Yet Happened / Not Yet Paid</div>
      <div style="font-family:'Bebas Neue';font-size:15px;color:var(--green);" id="frev-total">Total: $37,254</div>
    </div>
    <div class="g5">
      <div><label class="ei-lbl">March (rest)</label><input class="ei" style="color:var(--green);" type="number" id="fv-0" value="3522" oninput="updateAll()"><div style="font-size:9px;color:var(--muted2);margin-top:2px;">Booked, not yet paid</div></div>
      <div><label class="ei-lbl">April</label><input class="ei" style="color:var(--green);" type="number" id="fv-1" value="6174" oninput="updateAll()"><div style="font-size:9px;color:var(--muted2);margin-top:2px;">Booked, not yet paid</div></div>
      <div><label class="ei-lbl">May</label><input class="ei" style="color:var(--green);" type="number" id="fv-2" value="2157" oninput="updateAll()"><div style="font-size:9px;color:var(--muted2);margin-top:2px;">Thin month</div></div>
      <div><label class="ei-lbl">June</label><input class="ei" style="color:var(--green);" type="number" id="fv-3" value="12245.75" oninput="updateAll()"><div style="font-size:9px;color:var(--muted2);margin-top:2px;">LFEs + camps</div></div>
      <div><label class="ei-lbl">July</label><input class="ei" style="color:var(--green);" type="number" id="fv-4" value="13937.5" oninput="updateAll()"><div style="font-size:9px;color:var(--muted2);margin-top:2px;">Strongest month</div></div>
    </div>
  </div>

  <div class="bills-section">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
      <div style="font-size:9px;color:var(--muted);letter-spacing:2px;text-transform:uppercase;"
        data-tip="Drag any slider to adjust a bill. Changes instantly flow through month columns, the cash needed calculation, and the balance chart. Holiday toggles above also reduce B59 and Kinecta.">Fixed Bills — Drag to Adjust</div>
      <div style="font-family:'Bebas Neue';font-size:15px;color:var(--red);" id="bills-running">$0</div>
    </div>
    <div class="g3" style="gap:10px;">
      <div class="bill-row"><label>BA Insurance <span class="bsv cr" id="sv-ba">$3,000</span></label><input type="range" id="sl-ba" min="0" max="6000" step="50" value="3000" oninput="slv('ba',this.value)"><div class="bill-sub">New policy — reduced from $4,334</div></div>
      <div class="bill-row"><label>GL Insurance <span class="bsv" id="sv-gl">$377</span></label><input type="range" id="sl-gl" min="0" max="1000" step="10" value="377" oninput="slv('gl',this.value)"><div class="bill-sub">New GL only — SAM cancelled</div></div>
      <div class="bill-row"><label>Bank Five Nine <span class="bsv cr" id="sv-b59">$4,500</span></label><input type="range" id="sl-b59" min="0" max="5000" step="100" value="4500" oninput="slv('b59',this.value)"><div class="bill-sub">Holiday toggle above</div></div>
      <div class="bill-row"><label>Kinecta SBA <span class="bsv cr" id="sv-kin">$1,500</span></label><input type="range" id="sl-kin" min="0" max="2000" step="50" value="1500" oninput="slv('kin',this.value)"><div class="bill-sub">Holiday toggle above</div></div>
      <div class="bill-row"><label>Storage (all units) <span class="bsv ca" id="sv-stor">$2,095</span></label><input type="range" id="sl-stor" min="0" max="4000" step="50" value="2095" oninput="slv('stor',this.value)"><div class="bill-sub">RV40/41/42 + R010 + J028</div></div>
      <div class="bill-row"><label>OpEx / Software <span class="bsv" id="sv-opex">$777</span></label><input type="range" id="sl-opex" min="0" max="2000" step="25" value="777" oninput="slv('opex',this.value)"><div class="bill-sub">TMobile $270 · HubSpot $180</div></div>
    </div>
    <div class="bills-footer">
      <div>
        <div style="font-size:9px;color:var(--muted);letter-spacing:1.5px;text-transform:uppercase;">Total Fixed Bills (after holidays)</div>
        <div style="font-size:9px;color:var(--green);margin-top:2px;" id="bills-hol-note"></div>
      </div>
      <div style="font-family:'Bebas Neue';font-size:18px;" id="bills-total-val">$0</div>
    </div>
  </div>

  <div>
    <div style="font-size:9px;color:var(--muted);letter-spacing:2px;text-transform:uppercase;margin-bottom:7px;"
      data-tip="Each column shows one month: revenue in (booked events) minus fixed bills minus variable costs. End balance = running total. Red badge = fell below the $3,000 safety floor.">Month-by-Month Breakdown</div>
    <div style="display:grid;gap:10px;" id="months-grid"></div>
  </div>

  <div class="g2">
    <div class="chart-card">
      <div class="chart-title" data-tip="Red line = what happens with no new cash injection. Green line = what happens if you inject the 'Gross needed' amount today. Both lines use your actual booked revenue and bill amounts.">Projected Cash Balance — No Injection vs With Injection</div>
      <canvas id="chart-runway" height="190"></canvas>
    </div>
    <div>
      <div class="sum-box" style="margin-bottom:10px;">
        <div style="font-size:9px;color:var(--amber);letter-spacing:2px;text-transform:uppercase;margin-bottom:3px;">You need — <span id="sum-months">2 months</span></div>
        <div class="sum-big" id="sum-big">—</div>
        <div style="font-size:9px;color:var(--amber);margin-top:2px;">gross cash injection needed</div>
        <div class="sum-sub">
          <div class="ss"><div class="ss-lbl" data-tip="Gross needed minus the $1,500 in outstanding invoices you can collect today.">After $1.5K collected</div><div class="ss-val cr" id="sum-coll">—</div></div>
          <div class="ss"><div class="ss-lbl" data-tip="What you still need after your future booked event revenue pays out. 'Covered ✓' means booked events alone close the gap.">After booked rev</div><div class="ss-val" id="sum-rev">—</div></div>
          <div class="ss"><div class="ss-lbl" data-tip="What's left if both loan holidays are active for the full runway period. Combines holiday savings × number of months.">With holidays</div><div class="ss-val cg" id="sum-hol">—</div></div>
        </div>
      </div>
      <div class="card" style="border-color:var(--red-mid);">
        <div style="font-family:'Bebas Neue';font-size:13px;letter-spacing:2px;color:var(--red);margin-bottom:7px;"
          data-tip="These bills were already overdue as of your data pull. They are NOT included in the runway calculation above — they need to be negotiated separately as part of any capital raise.">Already Overdue Bills</div>
        <div style="display:flex;justify-content:space-between;font-size:10px;padding:3px 0;border-bottom:1px solid var(--border);"><span style="color:var(--muted);">Auto Insurance</span><span class="cr">$3,780</span></div>
        <div style="display:flex;justify-content:space-between;font-size:10px;padding:3px 0;border-bottom:1px solid var(--border);"><span style="color:var(--muted);">SAM Insurance</span><span class="cr">$1,157</span></div>
        <div style="display:flex;justify-content:space-between;font-size:10px;padding:3px 0;border-bottom:1px solid var(--border);"><span style="color:var(--muted);">GTL Royalties</span><span class="cr">$5,912</span></div>
        <div style="display:flex;justify-content:space-between;font-size:10px;padding:3px 0;"><span style="color:var(--muted);">GL Insurance</span><span class="cr">$4,000</span></div>
        <div style="font-family:'Bebas Neue';font-size:18px;color:var(--red);margin-top:8px;text-align:right;">Total: $14,849</div>
      </div>
    </div>
  </div>
</div>

<!-- ══ PAGE 4: WATERFALL ══ -->

<div class="page" id="page-waterfall">
  <div class="sec-hdr"><div class="sec-num">04</div><div class="sec-title">WHERE THE MONEY GOES</div><div class="sec-sub">Every dollar from revenue to net — live as you adjust</div></div>
  <div class="g2">
    <div class="card" id="wf-container"></div>
    <div class="card">
      <div style="font-size:9px;color:var(--muted);letter-spacing:2px;text-transform:uppercase;margin-bottom:12px;"
        data-tip="These sliders control variable costs that scale with your operations. Adjust them to match your actual spend — the waterfall and break-even page both update instantly.">Adjust Variable Costs</div>
      <div style="display:flex;flex-direction:column;gap:12px;">
        <div><label style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:3px;" data-tip="Franchise royalties (6.25% of revenue) + tech fee + global ad fund + operational services. Syncs with Break-Even page.">Franchise Fees <span style="font-weight:600;color:var(--amber);" id="sl-ff-lbl">$3,200</span></label><input type="range" id="sl-ff" min="0" max="8000" step="100" value="3200" oninput="sliderSync('ff',this.value)"><div style="font-size:9px;color:var(--muted2);margin-top:2px;">Royalties 6.25% + tech + global ad</div></div>
        <div><label style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:3px;" data-tip="Ad spend. 2024 avg was $3,973/mo. Lower now to reflect reduced fleet and activity.">Marketing <span style="font-weight:600;color:var(--amber);" id="sl-mkt-lbl">$1,500</span></label><input type="range" id="sl-mkt" min="0" max="6000" step="100" value="1500" oninput="sliderSync('mkt',this.value)"><div style="font-size:9px;color:var(--muted2);margin-top:2px;">Ad spend</div></div>
        <div><label style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:3px;" data-tip="Budget for planned and emergency repairs. 2024 actual was $4,807/mo — emergency repairs alone hit $35,824 that year. Set conservatively and adjust when repairs are known.">Maintenance <span style="font-weight:600;color:var(--amber);" id="sl-maint-lbl">$2,000</span></label><input type="range" id="sl-maint" min="0" max="10000" step="250" value="2000" oninput="sliderSync('maint',this.value)"><div style="font-size:9px;color:var(--muted2);margin-top:2px;">2024 avg was $4,807/mo</div></div>
        <div><label style="display:flex;justify-content:space-between;font-size:11px;margin-bottom:3px;" data-tip="Owner salary or draw. Currently $0. Add a number here when you start paying yourself — it should only happen after the nut is fully covered.">Owner Draw <span style="font-weight:600;color:var(--amber);" id="sl-owner-lbl">$0</span></label><input type="range" id="sl-owner" min="0" max="8000" step="250" value="0" oninput="sliderSync('owner',this.value)"></div>
      </div>
      <hr>
      <div style="display:flex;flex-direction:column;gap:5px;margin-top:8px;">
        <div style="font-size:9px;color:var(--muted);letter-spacing:2px;text-transform:uppercase;margin-bottom:4px;">Key Ratios</div>
        <div style="display:flex;justify-content:space-between;font-size:11px;"><span style="color:var(--muted)" data-tip="(Revenue − COGS) ÷ Revenue. Goes green above 55%.">Gross Margin</span><span id="r-gm" style="font-weight:600;">—</span></div>
        <div style="display:flex;justify-content:space-between;font-size:11px;"><span style="color:var(--muted)" data-tip="Net Income ÷ Revenue. Green = any positive. Target 10%+.">Net Margin</span><span id="r-nm" style="font-weight:600;">—</span></div>
        <div style="display:flex;justify-content:space-between;font-size:11px;"><span style="color:var(--muted)" data-tip="LFE Revenue ÷ Total Revenue. Goes green above 40%.">LFE % of Rev</span><span id="r-lfe" style="font-weight:600;">—</span></div>
        <div style="display:flex;justify-content:space-between;font-size:11px;"><span style="color:var(--muted)" data-tip="Total Revenue ÷ Total Events. Blended avg ticket. 2024: $833 · 2025 YTD: $1,117.">Rev / Event</span><span id="r-rpe" style="font-weight:600;">—</span></div>
        <div style="display:flex;justify-content:space-between;font-size:11px;"><span style="color:var(--muted)" data-tip="Gross Profit ÷ Fixed Nut. Below 1.0x = danger. Goes green above 1.5x.">Nut Coverage</span><span id="r-nut" style="font-weight:600;">—</span></div>
      </div>
    </div>
  </div>
</div>

<!-- ══ PAGE 5: DEBT TRACKER ══ -->

<div class="page" id="page-debt">
  <div class="sec-hdr"><div class="sec-num">05</div><div class="sec-title">DEBT TRACKER</div><div class="sec-sub">Update balances as you pay down — payoff recalculates automatically</div></div>
  <div class="g2">
    <div>
      <div class="loan-row lr-red"><div><div class="loan-name" data-tip="10.75% interest rate. At $4,500/mo, ~$2,596 goes to interest and only $1,904 reduces principal. The most expensive loan — pay this down first.">Bank Five Nine (SBA)</div><div class="loan-meta">10.75% · $4,500/mo</div></div><div class="loan-bal"><input type="number" id="l-b59" value="290000" oninput="updateDebt()"></div></div>
      <div class="loan-row lr-amber"><div><div class="loan-name" data-tip="9.5% interest rate. $1,500/mo payment, ~$594 is interest, $906 reduces principal. SBA loan — may have more favorable restructuring options.">Kinecta SBA</div><div class="loan-meta">9.5% · $1,500/mo</div></div><div class="loan-bal"><input type="number" id="l-kin" value="75000" oninput="updateDebt()"></div></div>
      <div class="loan-row lr-amber"><div><div class="loan-name" data-tip="Private note from Joel/JGC. Rate unknown — not included in blended interest calculation. Update balance as payments are made.">Joel / JGC</div><div class="loan-meta">Private note</div></div><div class="loan-bal"><input type="number" id="l-joel" value="45903" oninput="updateDebt()"></div></div>
      <div class="loan-row lr-blue"><div><div class="loan-name" data-tip="Combined credit card and Amex LoC balance. Likely 20%+ effective rate. Minimum payments $2,130/mo combined. High-cost debt — prioritize after B59.">Credit Cards + Amex</div><div class="loan-meta">Chase $860/mo · Amex $1,270/mo</div></div><div class="loan-bal"><input type="number" id="l-cc" value="68744" oninput="updateDebt()"></div></div>
      <div style="padding:9px 11px;background:var(--surface);border:1px solid var(--border);border-radius:3px;display:flex;justify-content:space-between;align-items:center;margin-top:2px;">
        <div style="font-size:9px;color:var(--muted);letter-spacing:1.5px;text-transform:uppercase;">Total Debt</div>
        <div style="font-family:'Bebas Neue';font-size:20px;color:var(--red);" id="debt-total">$479,647</div>
      </div>
    </div>
    <div class="card">
      <div class="card-lbl" style="margin-bottom:10px;" data-tip="Uses a blended rate across all loans — not loan-by-loan. For precise amortization per loan, use the separate Amortization dashboard.">Payoff Calculator</div>
      <div class="g2" style="gap:8px;margin-bottom:10px;">
        <div><label class="ei-lbl" data-tip="Approximate average interest rate across all loans weighted by balance. Adjust to reflect your actual blended cost.">Blended Rate (%)</label><input class="ei" type="number" id="d-rate" value="8.5" step=".25" oninput="updateDebt()"></div>
        <div><label class="ei-lbl" data-tip="Total monthly debt payments combined. Default is B59 $4,500 + Kinecta $1,500 = $6,000. Add credit card minimums if you want a more complete picture.">Monthly Payment ($)</label><input class="ei" type="number" id="d-pmt" value="6000" oninput="updateDebt()"></div>
      </div>
      <div class="g3" style="gap:8px;margin-bottom:10px;">
        <div class="stat-box" data-tip="Months until total debt hits zero at current payment and blended rate. A blended approximation — actual payoff depends on paying higher-rate debt first."><div class="stat-val a" id="d-mo">—</div><div class="stat-lbl">Months Out</div></div>
        <div class="stat-box" data-tip="Total interest you'll pay over the full payoff period. This is the real cost of carrying the debt. Even an extra $500/month now can save tens of thousands in total interest."><div class="stat-val r" id="d-int">—</div><div class="stat-lbl">Total Interest</div></div>
        <div class="stat-box" data-tip="Calendar year you'll be debt-free at current payments. Paying extra principal — especially on B59 at 10.75% — moves this date forward significantly."><div class="stat-val g" id="d-yr">—</div><div class="stat-lbl">Paid Off By</div></div>
      </div>
      <canvas id="chart-debt" height="140"></canvas>
    </div>
  </div>
</div>

<!-- ══ PAGE 6: HISTORY ══ -->

<div class="page" id="page-history">
  <div class="sec-hdr"><div class="sec-num">06</div><div class="sec-title">HISTORICAL P&L</div><div class="sec-sub">QBO actuals 2021–2025 · hardcoded · does not feed forward projections</div></div>
  <div class="tabs">
    <button class="tab on" onclick="setHistView('annual',event)">Annual 2021–2025</button>
    <button class="tab" onclick="setHistView('m2025',event)">Monthly 2025</button>
    <button class="tab" onclick="setHistView('m2024',event)">Monthly 2024</button>
  </div>
  <div class="card" style="overflow-x:auto;"><div id="hist-container"></div></div>
</div>

<script>
// ══════════════════════════════════════════════════════
// TOOLTIP ENGINE — JS-driven, works in all browsers
// ══════════════════════════════════════════════════════
const tt = document.getElementById('tt');
let ttTimeout;

document.addEventListener('mouseover', e => {
  const el = e.target.closest('[data-tip]');
  if(!el) return;
  clearTimeout(ttTimeout);
  tt.textContent = el.getAttribute('data-tip');
  tt.classList.add('show');
  positionTip(e);
});

document.addEventListener('mousemove', e => {
  if(!tt.classList.contains('show')) return;
  positionTip(e);
});

document.addEventListener('mouseout', e => {
  const el = e.target.closest('[data-tip]');
  if(!el) return;
  ttTimeout = setTimeout(() => tt.classList.remove('show'), 100);
});

function positionTip(e) {
  const pad = 14, w = 230;
  let x = e.clientX + pad;
  let y = e.clientY - 40;
  if(x + w > window.innerWidth) x = e.clientX - w - pad;
  if(y < 0) y = e.clientY + pad;
  tt.style.left = x + 'px';
  tt.style.top  = y + 'px';
}

// ══════════════════════════════════════════════════════
// SHARED STATE
// ══════════════════════════════════════════════════════
const BILLS = { ba:3000, gl:377, b59:4500, kin:1500, stor:2095, opex:777 };
let SL = { ff:3200, mkt:1500, maint:2000, owner:0 };
let runwayMonths = 2;
let histView = 'annual';
let debtChart, runwayChart, beChart;

const MONTH_META = [
  {name:'MARCH 2026', short:'Mar', note:'Mar 24–31', pf:0.25},
  {name:'APRIL 2026', short:'Apr', note:'Full month', pf:1},
  {name:'MAY 2026',   short:'May', note:'Thin',       pf:1},
  {name:'JUNE 2026',  short:'Jun', note:'LFEs in',    pf:1},
  {name:'JULY 2026',  short:'Jul', note:'Strongest',  pf:1},
];

const ANNUAL=[
  {y:'2021',rev:189998,cogs:52443,opex:129245,int:0,    net:-8546, debt:36303 },
  {y:'2022',rev:361366,cogs:196900,opex:220059,int:3278,net:-66836,debt:213258},
  {y:'2023',rev:475476,cogs:180339,opex:241487,int:25382,net:11346,debt:225433},
  {y:'2024',rev:626603,cogs:236694,opex:401479,int:35254,net:5732, debt:486923},
  {y:'2025',rev:406068,cogs:null,  opex:null,  int:null, net:null, debt:415000},
];
const M2024=[
  {m:'Jan',rev:47898, cogs:9921, opex:21751,int:1101,net:15622 },
  {m:'Feb',rev:35085, cogs:12283,opex:18360,int:1267,net:3531  },
  {m:'Mar',rev:38218, cogs:16578,opex:30123,int:2100,net:-9147 },
  {m:'Apr',rev:36494, cogs:17064,opex:37210,int:3353,net:-18489},
  {m:'May',rev:91837, cogs:19741,opex:46452,int:2831,net:22857 },
  {m:'Jun',rev:75975, cogs:32685,opex:42559,int:4676,net:-531  },
  {m:'Jul',rev:58404, cogs:20703,opex:37709,int:2881,net:-731  },
  {m:'Aug',rev:50555, cogs:25524,opex:42412,int:3003,net:-14405},
  {m:'Sep',rev:52769, cogs:25266,opex:35179,int:3198,net:-2943 },
  {m:'Oct',rev:41902, cogs:13450,opex:27663,int:3298,net:3218  },
  {m:'Nov',rev:59517, cogs:23382,opex:23157,int:3413,net:23376 },
  {m:'Dec',rev:37949, cogs:20097,opex:38904,int:4134,net:-16626},
];
const M2025=[
  {m:'Jan',rev:25497,note:'Slow start'},{m:'Feb',rev:29782,note:''},{m:'Mar',rev:26449,note:''},
  {m:'Apr',rev:15083,note:'Very slow'},{m:'May',rev:19608,note:''},{m:'Jun',rev:59690,note:'Strong'},
  {m:'Jul',rev:69638,note:'Best'},{m:'Aug',rev:54933,note:'Good'},{m:'Sep',rev:24225,note:'Slow'},
  {m:'Oct',rev:33882,note:''},{m:'Nov',rev:31210,note:''},{m:'Dec',rev:16072,note:'Weakest'},
];

const fmt  = n => '$'+Math.abs(Math.round(n)).toLocaleString();
const fmtS = n => (n<0?'-$':'+$')+Math.abs(Math.round(n)).toLocaleString();
const pct  = n => (n*100).toFixed(1)+'%';
const gi   = id => parseFloat(document.getElementById(id).value)||0;

// ══════════════
// PAGE NAV
// ══════════════
function showPage(id, btn) {
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.pnav-btn').forEach(b=>b.classList.remove('on'));
  document.getElementById('page-'+id).classList.add('active');
  btn.classList.add('on');
  if(id==='debt')      updateDebt();
  if(id==='breakeven') updateBEChart();
  if(id==='runway')    updateRunwayChart();
  if(id==='waterfall') renderWaterfall(getState());
  if(id==='history')   renderHistTable();
}

// ══════════════
// THEME
// ══════════════
function toggleTheme() {
  const isLight = document.body.classList.toggle('light');
  document.getElementById('theme-icon').textContent  = isLight ? '🌙' : '☀';
  document.getElementById('theme-label').textContent = isLight ? 'Dark Mode' : 'Light Mode';
  if(debtChart)   { debtChart.destroy();   debtChart   = null; }
  if(runwayChart) { runwayChart.destroy(); runwayChart = null; }
  if(beChart)     { beChart.destroy();     beChart     = null; }
  buildCharts();
  updateAll();
  updateDebt();
}

// ══════════════
// CORE STATE
// ══════════════
function getHoliday() {
  const b59On = document.getElementById('tog-b59').checked;
  const kinOn = document.getElementById('tog-kin').checked;
  const b59Save = b59On ? Math.max(0, BILLS.b59 - gi('b59-hpmt')) : 0;
  const kinSave = kinOn ? Math.max(0, BILLS.kin - gi('kin-hpmt'))  : 0;
  return {b59Save, kinSave, total: b59Save+kinSave};
}

function getFixedNut() {
  const hol = getHoliday();
  return gi('in-debt') + gi('in-insure') + gi('in-storage') + gi('in-opex') - hol.total;
}

function getState() {
  const nut = getFixedNut();
  const lfeCount=gi('lfe-ct'), lfeTk=gi('lfe-tk'), lfeCg=gi('lfe-cg')/100;
  const bdayCount=gi('bday-ct'), bdayTk=gi('bday-tk'), bdayCg=gi('bday-cg')/100;
  const ff=gi('sl-ff-v')||SL.ff, mkt=gi('sl-mkt-v')||SL.mkt;
  const maint=gi('sl-maint-v')||SL.maint, owner=gi('sl-owner-v')||SL.owner;
  const lfeRev=lfeCount*lfeTk, bdayRev=bdayCount*bdayTk;
  const totalRev=lfeRev+bdayRev;
  const lfeGP=lfeRev*(1-lfeCg), bdayGP=bdayRev*(1-bdayCg);
  const totalGP=lfeGP+bdayGP, totalCogs=totalRev-totalGP;
  const varCosts=ff+mkt+maint+owner;
  const net=totalGP-nut-varCosts;
  const lfeGPe=lfeTk*(1-lfeCg), bdayGPe=bdayTk*(1-bdayCg);
  const needTotal=nut+ff+mkt+maint;
  const lfeNeeded=Math.max(0,Math.ceil((needTotal-bdayCount*bdayGPe)/lfeGPe));
  const bdayNeeded=Math.max(0,Math.ceil((needTotal-lfeCount*lfeGPe)/bdayGPe));
  return {nut,lfeRev,bdayRev,totalRev,lfeGP,bdayGP,totalGP,totalCogs,
    ff,mkt,maint,owner,varCosts,net,
    lfeShare:totalRev>0?lfeRev/totalRev:0,
    gm:totalRev>0?totalGP/totalRev:0,
    nm:totalRev>0?net/totalRev:0,
    rpe:(lfeCount+bdayCount)>0?totalRev/(lfeCount+bdayCount):0,
    nutCov:nut>0?totalGP/nut:0,
    lfeNeeded,bdayNeeded,lfeGPe,bdayGPe};
}

function onBankChange() {
  document.getElementById('hdr-bal').textContent='$'+Math.round(gi('in-bank')).toLocaleString();
  updateAll();
}

// ══════════════
// SLIDERS
// ══════════════
function slv(key, val) {
  BILLS[key]=parseFloat(val);
  document.getElementById('sv-'+key).textContent='$'+Math.round(parseFloat(val)).toLocaleString();
  if(key==='b59'||key==='kin') document.getElementById('in-debt').value=BILLS.b59+BILLS.kin;
  updateAll();
}

function sliderSync(key, val) {
  SL[key]=parseFloat(val);
  document.getElementById('sl-'+key+'-lbl').textContent='$'+Math.round(parseFloat(val)).toLocaleString();
  if(document.getElementById('sl-'+key+'-v')) document.getElementById('sl-'+key+'-v').value=val;
  updateAll();
}

function setRunway(n, btn) {
  runwayMonths=n;
  document.querySelectorAll('.rw-btn').forEach(b=>b.classList.remove('on'));
  btn.classList.add('on');
  updateAll();
}

// ══════════════
// MAIN UPDATE
// ══════════════
function updateAll() {
  const s=getState(), hol=getHoliday(), todayBal=gi('in-bank');

  // Holiday bar
  document.getElementById('b59-hsave').textContent=hol.b59Save>0?'−$'+hol.b59Save.toLocaleString()+'/mo':'';
  document.getElementById('kin-hsave').textContent=hol.kinSave>0?'−$'+hol.kinSave.toLocaleString()+'/mo':'';
  document.getElementById('hol-total').textContent='$'+hol.total.toLocaleString();

  // Nut bar
  renderNutBar(s,hol);

  // Crisis strip
  if(s.net<0){
    document.getElementById('crisis-text').innerHTML=
      `<strong>Net loss: ${fmt(s.net)}/mo</strong> at current event mix. Fixed nut: ${fmt(s.nut)}/mo. Bank: <strong>$${Math.round(todayBal).toLocaleString()}</strong>`;
    document.getElementById('crisis-strip').style.cssText='background:var(--red);padding:8px 24px;display:flex;align-items:center;gap:10px;font-size:11px;line-height:1.5;';
  } else {
    document.getElementById('crisis-text').innerHTML=
      `Scenario profitable: <strong>+${fmt(s.net)}/mo</strong> net. Gross margin ${pct(s.gm)}. Keep pushing LFE mix.`;
    document.getElementById('crisis-strip').style.cssText='background:#1a5030;padding:8px 24px;display:flex;align-items:center;gap:10px;font-size:11px;line-height:1.5;';
  }

  // Overview
  document.getElementById('ov-cash').textContent='$'+Math.round(todayBal).toLocaleString();
  document.getElementById('ov-nut').textContent=fmt(s.nut);
  document.getElementById('ov-hol-save').textContent='$'+hol.total.toLocaleString()+' / mo';
  document.getElementById('d-debt').textContent=fmt(gi('in-debt'));
  document.getElementById('d-insure').textContent=fmt(gi('in-insure'));
  document.getElementById('d-storage').textContent=fmt(gi('in-storage'));
  document.getElementById('d-opex').textContent=fmt(gi('in-opex'));
  document.getElementById('total-nut').textContent=fmt(s.nut+hol.total)+' / mo ('+fmt(s.nut)+' after holiday)';

  const setR=(id,val,good)=>{const e=document.getElementById(id);if(e){e.style.color=good?'var(--green)':'var(--red)';}};
  document.getElementById('ov-gm').textContent=pct(s.gm);    setR('ov-gm',s.gm,s.gm>.55);
  document.getElementById('ov-nm').textContent=pct(s.nm);    setR('ov-nm',s.nm,s.nm>=0);
  document.getElementById('ov-lfe-pct').textContent=pct(s.lfeShare); setR('ov-lfe-pct',s.lfeShare,s.lfeShare>=.4);
  document.getElementById('ov-rpe').textContent=fmt(s.rpe);
  document.getElementById('ov-nut-cov').textContent=pct(s.nutCov); setR('ov-nut-cov',s.nutCov,s.nutCov>=1.5);

  // Breakeven
  document.getElementById('lfe-gp').textContent=fmt(s.lfeGP);
  document.getElementById('bday-gp').textContent=fmt(s.bdayGP);
  const be=(s.nut+s.varCosts)/(s.gm||.01);
  document.getElementById('be-result').textContent=fmt(be);
  const beRatio=s.totalRev/be;
  document.getElementById('be-desc').textContent=`Need ${fmt(be)}/mo. Current rev is ${(beRatio*100).toFixed(0)}% of break-even.`;
  document.getElementById('be-bar').style.width=Math.min(beRatio*100,100)+'%';
  document.getElementById('be-curr-lbl').textContent='Current: '+fmt(s.totalRev);
  document.getElementById('be-max-lbl').textContent=fmt(Math.max(be,s.totalRev)*1.3);
  document.getElementById('be-lfe').textContent=s.lfeNeeded;
  document.getElementById('be-bday').textContent=s.bdayNeeded;
  document.getElementById('be-net').textContent=fmtS(s.net);
  document.getElementById('be-net').style.color=s.net>=0?'var(--green)':'var(--red)';
  document.getElementById('mix-rev').textContent=fmt(s.totalRev)+' total revenue';
  document.getElementById('mix-lfe-pct').textContent=pct(s.lfeShare);
  document.getElementById('mix-bday-pct').textContent=pct(1-s.lfeShare);
  document.getElementById('mix-bar-lfe').style.width=pct(s.lfeShare);
  document.getElementById('mix-bar-bday').style.width=pct(1-s.lfeShare);
  document.getElementById('mix-gp').textContent=fmt(s.totalGP);
  document.getElementById('mix-nut').textContent='-'+fmt(s.nut);
  document.getElementById('mix-var').textContent='-'+fmt(s.varCosts);
  document.getElementById('mix-net').textContent=fmtS(s.net);
  document.getElementById('mix-net').style.color=s.net>=0?'var(--green)':'var(--red)';
  updateBEChart();

  // Waterfall
  renderWaterfall(s);
  document.getElementById('r-gm').textContent=pct(s.gm);   setR('r-gm',s.gm,s.gm>.55);
  document.getElementById('r-nm').textContent=pct(s.nm);   setR('r-nm',s.nm,s.nm>=0);
  document.getElementById('r-lfe').textContent=pct(s.lfeShare); setR('r-lfe',s.lfeShare,s.lfeShare>=.4);
  document.getElementById('r-rpe').textContent=fmt(s.rpe);
  document.getElementById('r-nut').textContent=pct(s.nutCov); setR('r-nut',s.nutCov,s.nutCov>=1.5);

  // Runway
  const rawBills=Object.values(BILLS).reduce((a,b)=>a+b,0);
  const netBills=rawBills-hol.total;
  document.getElementById('bills-running').textContent='Total: '+fmt(rawBills);
  document.getElementById('bills-total-val').textContent=fmt(netBills);
  document.getElementById('bills-hol-note').textContent=hol.total>0?'Holiday saving $'+hol.total.toLocaleString()+'/mo':'';
  const fvVals=[0,1,2,3,4].map(i=>gi('fv-'+i));
  document.getElementById('frev-total').textContent='Total: $'+Math.round(fvVals.reduce((a,b)=>a+b,0)).toLocaleString();
  renderRunway(todayBal,netBills,fvVals,hol);
}

// ══════════════
// NUT BAR
// ══════════════
function renderNutBar(s,hol) {
  const segs=[
    {lbl:'Loans',    val:gi('in-debt')-hol.total, color:'#8b1a1a', tip:'Loan payments after holiday savings'},
    {lbl:'Insurance',val:gi('in-insure'),    color:'#b83030', tip:'BA $3,000 + GL $377'},
    {lbl:'Storage',  val:gi('in-storage'),   color:'#7a4a00', tip:'All storage units combined'},
    {lbl:'Franchise',val:s.ff,               color:'#a85800', tip:'Royalties + tech + global ad + ops'},
    {lbl:'Marketing',val:s.mkt,              color:'#555',    tip:'Ad spend'},
    {lbl:'Maint',    val:s.maint,            color:'#1a3a6b', tip:'Maintenance budget'},
    {lbl:'OpEx',     val:gi('in-opex'),      color:'#3a3530', tip:'Software + tools'},
  ];
  const total=segs.reduce((a,b)=>a+b.val,0);
  document.getElementById('nut-segs').innerHTML=segs.map(sg=>{
    const w=total>0?(sg.val/total*100).toFixed(1):0;
    return `<div class="nut-seg" style="width:${w}%;background:${sg.color};" data-tip="${sg.lbl}: ${fmt(sg.val)} — ${sg.tip}">${sg.lbl}</div>`;
  }).join('');
  const el=document.getElementById('nut-net');
  el.textContent=fmtS(s.net);
  el.className='nut-res-val '+(s.net>=0?'pos':'neg');
}

// ══════════════
// WATERFALL
// ══════════════
function renderWaterfall(s) {
  const max=s.totalRev||1;
  const bar=(val,color)=>`<div class="wf-bw"><div class="wf-b" style="width:${Math.min(Math.abs(val)/max*100,100)}%;background:${color};"></div></div>`;
  const row=(lbl,val,cls,color,vc,tip)=>
    `<div class="wf-row ${cls}" ${tip?'data-tip="'+tip+'"':''}><span class="wf-lbl">${lbl}</span>${bar(val,color)}<span class="wf-amt" style="color:${vc||'inherit'}">${val>=0?fmt(val):'-'+fmt(val)}</span></div>`;
  document.getElementById('wf-container').innerHTML=`
    <div class="wf-row wf-hdr" data-tip="Total revenue from all events this month. From Break-Even page event mix inputs — not actual bookings."><span class="wf-lbl" style="font-weight:600">Revenue</span><div class="wf-bw"><div class="wf-b" style="width:100%;background:var(--green);"></div></div><span class="wf-amt cg" style="font-weight:600">${fmt(s.totalRev)}</span></div>
    <div class="wf-slbl">COST OF EVENTS (COGS)</div>
    ${row('Event Labor, Fuel, CC Fees',s.totalCogs,'wf-cogs','var(--red)','var(--red)','Direct cost of running events: staff wages + payroll taxes + fuel + credit card processing fees. Calculated as Revenue × COGS%.')}
    <div class="wf-row wf-gp" data-tip="Revenue minus COGS. This is what you have left to pay all your overhead. 2024 actual gross margin was 62.2%."><span class="wf-lbl" style="font-weight:600">Gross Profit</span>${bar(s.totalGP,'var(--green)')}<span class="wf-amt cg" style="font-weight:600">${fmt(s.totalGP)}</span></div>
    <div class="wf-slbl">FIXED NUT — HITS BEFORE A SINGLE EVENT RUNS</div>
    ${row('Loan Payments (after holiday)',gi('in-debt')-getHoliday().total,'wf-fixed','#8b1a1a','var(--red)','B59 + Kinecta combined, reduced by any active holiday savings.')}
    ${row('Insurance (BA + GL)',gi('in-insure'),'wf-fixed','#b83030','var(--red)','BA Insurance $3,000 + GL Insurance $377 = $3,377/mo. Reduced from $5,779 after dropping SAM and renegotiating BA.')}
    ${row('Storage',gi('in-storage'),'wf-fixed','#7a4a00','var(--amber)','All storage units. 5 units at various Life Storage locations totaling $2,095/mo.')}
    ${row('OpEx / Software',gi('in-opex'),'wf-fixed','#3a3530','','TMobile $270, HubSpot $180, Google Workspace $34, Discord $30, misc tools.')}
    <div class="wf-slbl">VARIABLE OVERHEAD</div>
    ${row('Franchise Fees',s.ff,'wf-debt','#a85800','var(--amber)','Royalties 6.25% of revenue + tech fee $500 + global ad fund + operational services. Scales with revenue.')}
    ${row('Marketing',s.mkt,'wf-debt','#555','','Ad spend. 2024 avg was $3,973/mo.')}
    ${row('Maintenance',s.maint,'wf-debt','#1a3a6b','var(--blue)','Budget for planned and emergency repairs. 2024 actual was $4,807/mo including $35,824 in emergency repairs.')}
    ${s.owner>0?row('Owner Draw',s.owner,'wf-debt','#888','','Owner salary/draw.'):''}
    <div class="wf-row ${s.net>=0?'wf-net-pos':'wf-net-neg'}" style="margin-top:6px;" data-tip="What's left after all costs. Green = profitable. Red = burning cash. Formula: Gross Profit − Fixed Nut − Franchise − Marketing − Maintenance − Owner Draw.">
      <span class="wf-lbl" style="font-weight:600">NET INCOME</span>
      ${bar(Math.abs(s.net),s.net>=0?'var(--green)':'var(--red)')}
      <span class="wf-amt" style="color:${s.net>=0?'var(--green)':'var(--red)'};font-weight:600">${fmtS(s.net)}</span>
    </div>`;
}

// ══════════════
// RUNWAY
// ══════════════
function renderRunway(todayBal, netBills, fvVals, hol) {
  const varCost=3700, buffer=3000, coll=1500;
  const months=MONTH_META.slice(0,runwayMonths);
  let bal=todayBal;
  const noInjBals=[todayBal], labels=['Today'];
  let totalOut=0, totalIn=0;

  const mResults=months.map((md,i)=>{
    const fvIn=fvVals[i]||0;
    const fixedOut=netBills*md.pf, varOut=varCost*md.pf;
    const net=fvIn-fixedOut-varOut;
    bal+=net; totalOut+=fixedOut+varOut; totalIn+=fvIn;
    noInjBals.push(Math.round(bal));
    labels.push(md.short);
    return {...md,fvIn,fixedOut,varOut,net,endBal:bal};
  });

  const worst=Math.min(...noInjBals);
  const grossNeed=Math.max(0,buffer-worst+(todayBal<buffer?buffer-todayBal:0));
  const simpleNeed=Math.max(0,totalOut+buffer-totalIn-todayBal);
  const totalNeed=Math.max(grossNeed,simpleNeed);
  const afterColl=Math.max(0,totalNeed-coll);
  const afterRev=Math.max(0,afterColl-totalIn);
  const withHol=Math.max(0,afterRev-hol.total*runwayMonths);

  document.getElementById('rw-gross').textContent=fmt(totalNeed);
  document.getElementById('rw-coll').textContent=fmt(afterColl);
  document.getElementById('rw-rev').textContent=afterRev<=0?'Covered ✓':fmt(afterRev);
  document.getElementById('rw-rev').style.color=afterRev<=0?'var(--green)':'var(--red)';
  document.getElementById('rw-hol').textContent=withHol<=0?'Covered ✓':fmt(withHol);
  document.getElementById('rw-hol').style.color=withHol<=0?'var(--green)':'var(--amber)';

  document.getElementById('sum-months').textContent=runwayMonths+' month'+(runwayMonths>1?'s':'');
  document.getElementById('sum-big').textContent=fmt(totalNeed);
  document.getElementById('sum-coll').textContent=fmt(afterColl);
  document.getElementById('sum-rev').textContent=afterRev<=0?'Covered ✓':fmt(afterRev);
  document.getElementById('sum-rev').style.color=afterRev<=0?'var(--green)':'var(--red)';
  document.getElementById('sum-hol').textContent=withHol<=0?'Covered ✓':fmt(withHol);

  const grid=document.getElementById('months-grid');
  grid.style.gridTemplateColumns=`repeat(${months.length},1fr)`;
  grid.innerHTML=mResults.map(m=>{
    const deficit=m.endBal<buffer;
    return `<div class="month-col">
      <div class="month-hdr">
        <div><div class="month-name">${m.name}</div><div style="font-size:9px;color:var(--muted)">${m.note}</div></div>
        <div style="text-align:right">
          <div class="month-net ${m.net>=0?'pos':'neg'}">${fmtS(m.net)}</div>
          <div style="font-size:9px;color:${m.endBal<buffer?'var(--red)':'var(--muted)'}">End: ${fmt(m.endBal)}</div>
        </div>
      </div>
      <div class="month-body">
        <span class="lsec">REVENUE IN (booked)</span>
        <div class="lr"><span class="ll">Future event payments</span><span class="lv cg">+${fmt(m.fvIn)}</span></div>
        <span class="lsec">FIXED (after holiday adj)</span>
        <div class="lr"><span class="ll">All fixed bills</span><span class="lv cr">-${fmt(m.fixedOut)}</span></div>
        <span class="lsec">VARIABLE</span>
        <div class="lr"><span class="ll">Payroll + royalties + fuel</span><span class="lv ca">-${fmt(m.varOut)}</span></div>
        <div class="lr total"><span class="ll">NET</span><span class="lv" style="color:${m.net>=0?'var(--green)':'var(--red)'}">${fmtS(m.net)}</span></div>
        <div class="lr"><span class="ll" style="font-size:9px">Ending balance</span><span style="font-family:'Bebas Neue';font-size:12px;color:${m.endBal<buffer?'var(--red)':m.endBal<buffer*2?'var(--amber)':'var(--green)'}">${fmt(m.endBal)}</span></div>
        ${deficit?`<div class="badge bad">⚠ Below $${(buffer/1000).toFixed(0)}K floor · gap: ${fmt(buffer-m.endBal)}</div>`:''}
      </div>
    </div>`;
  }).join('');

  let injBal=todayBal+totalNeed;
  const injBals=[Math.round(injBal)];
  mResults.forEach(m=>{injBal+=m.net;injBals.push(Math.round(injBal));});
  updateRunwayChart(labels,noInjBals,injBals);
}

// ══════════════
// CHARTS
// ══════════════
function chartOpts(yCb) {
  return {
    responsive:true,maintainAspectRatio:true,
    plugins:{legend:{labels:{color:'var(--muted)',font:{family:'IBM Plex Mono',size:10},boxWidth:10,padding:10}}},
    scales:{
      x:{ticks:{color:'var(--muted2)',font:{family:'IBM Plex Mono',size:9}},grid:{color:'var(--border)'}},
      y:{ticks:{color:'var(--muted2)',font:{family:'IBM Plex Mono',size:9},callback:yCb},grid:{color:'var(--border)'}}
    }
  };
}

function buildCharts() {
  const kCB = v=>'$'+(v/1000).toFixed(0)+'K';
  debtChart = new Chart(document.getElementById('chart-debt').getContext('2d'),{
    type:'line',data:{labels:[],datasets:[{label:'Balance',data:[],borderColor:'var(--red)',backgroundColor:'rgba(224,80,64,.08)',tension:.3,pointRadius:0,fill:true}]},
    options:chartOpts(kCB)
  });
  beChart = new Chart(document.getElementById('chart-be').getContext('2d'),{
    type:'line',data:{labels:[],datasets:[
      {label:'Revenue',data:[],borderColor:'var(--green)',tension:0,pointRadius:0},
      {label:'Total Cost',data:[],borderColor:'var(--red)',tension:0,pointRadius:0},
    ]},options:chartOpts(kCB)
  });
  runwayChart = new Chart(document.getElementById('chart-runway').getContext('2d'),{
    type:'line',data:{labels:[],datasets:[
      {label:'No Injection',data:[],borderColor:'var(--red)',backgroundColor:'rgba(224,80,64,.08)',tension:.35,pointRadius:3,fill:true},
      {label:'With Injection',data:[],borderColor:'var(--green)',backgroundColor:'rgba(61,184,112,.08)',tension:.35,pointRadius:3,fill:true},
    ]},options:chartOpts(kCB)
  });
}

function updateBEChart() {
  const s=getState();
  const maxR=Math.max((s.nut+s.varCosts)/(s.gm||.01),s.totalRev)*1.5;
  const steps=10, labels=[], revD=[], costD=[];
  for(let i=0;i<=steps;i++){
    const r=(maxR/steps)*i;
    labels.push(fmt(r)); revD.push(r); costD.push(s.nut+s.varCosts+(r*(1-s.gm)));
  }
  beChart.data.labels=labels;
  beChart.data.datasets[0].data=revD;
  beChart.data.datasets[1].data=costD;
  beChart.update('none');
}

function updateRunwayChart(labels, noInj, withInj) {
  if(!labels||!runwayChart) return;
  runwayChart.data.labels=labels;
  runwayChart.data.datasets[0].data=noInj;
  runwayChart.data.datasets[1].data=withInj;
  runwayChart.update('none');
}

function updateDebt() {
  const bal=gi('l-b59')+gi('l-kin')+gi('l-joel')+gi('l-cc');
  document.getElementById('debt-total').textContent=fmt(bal);
  const rate=gi('d-rate')/100/12, pmt=gi('d-pmt');
  if(pmt<=bal*rate||bal<=0){
    ['d-mo','d-int','d-yr'].forEach(id=>document.getElementById(id).textContent='∞');
    return;
  }
  let b=bal, totInt=0, sched=[Math.round(b)], m=0;
  while(b>0.01&&m<600){const ic=b*rate;totInt+=ic;b=Math.max(0,b+ic-pmt);sched.push(Math.round(b));m++;}
  const yr=new Date();yr.setMonth(yr.getMonth()+m);
  document.getElementById('d-mo').textContent=m+' mo';
  document.getElementById('d-int').textContent=fmt(totInt);
  document.getElementById('d-yr').textContent=yr.getFullYear();
  const labels=sched.map((_,i)=>i%12===0?'Yr '+(i/12).toFixed(0):'');
  if(debtChart){debtChart.data.labels=labels;debtChart.data.datasets[0].data=sched;debtChart.update('none');}
}

// ══════════════
// HISTORY TABLE
// ══════════════
function setHistView(v,ev){
  histView=v;
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('on'));
  ev.target.classList.add('on');
  renderHistTable();
}

function renderHistTable() {
  const el=document.getElementById('hist-container');
  if(histView==='annual'){
    el.innerHTML=`<table class="hist-table"><thead><tr><th>Year</th><th>Revenue</th><th>COGS</th><th>Gross Profit</th><th>GP%</th><th>OpEx+Int</th><th>Net Income</th><th>Net%</th><th>Debt</th></tr></thead><tbody>
    ${ANNUAL.map(r=>{const gp=r.cogs!=null?r.rev-r.cogs:null,gpP=gp!=null?gp/r.rev:null,nP=r.net!=null?r.net/r.rev:null;
      return`<tr><td>${r.y}${r.y==='2025'?'<span style="font-size:9px;color:var(--muted)"> (cash only)</span>':''}</td>
      <td class="pos">${fmt(r.rev)}</td><td class="${r.cogs!=null?'warn':''}">${r.cogs!=null?fmt(r.cogs):'—'}</td>
      <td class="${gp!=null?(gp>=0?'pos':'neg'):''}"> ${gp!=null?fmt(gp):'—'}</td>
      <td class="${gpP!=null?(gpP>=.5?'pos':'warn'):''}"> ${gpP!=null?pct(gpP):'—'}</td>
      <td class="warn">${r.opex!=null?fmt(r.opex):'—'}</td>
      <td class="${r.net!=null?(r.net>=0?'pos':'neg'):''}"> ${r.net!=null?fmtS(r.net):'—'}</td>
      <td class="${nP!=null?(nP>=0?'pos':'neg'):''}"> ${nP!=null?pct(nP):'—'}</td>
      <td class="neg">${fmt(r.debt)}</td></tr>`}).join('')}</tbody></table>`;
  } else if(histView==='m2025'){
    const total=M2025.reduce((a,b)=>a+b.rev,0);
    el.innerHTML=`<div style="font-size:10px;color:var(--muted);margin-bottom:7px;">Cash receipts only — no P&L breakdown available for 2025. Revenue dropped 35% vs 2024.</div>
    <table class="hist-table"><thead><tr><th>Month</th><th>Cash Receipts</th><th>vs 2024</th><th>Note</th></tr></thead><tbody>
    ${M2025.map((r,i)=>{const vs=M2024[i]?((r.rev-M2024[i].rev)/M2024[i].rev):null;
      return`<tr><td>${r.m} 2025</td><td class="${r.rev>40000?'pos':r.rev>25000?'warn':'neg'}">${fmt(r.rev)}</td>
      <td class="${vs!=null?(vs>=0?'pos':'neg'):''}"> ${vs!=null?pct(vs):'—'}</td>
      <td style="color:var(--muted);font-size:10px;">${r.note}</td></tr>`}).join('')}
    <tr style="font-weight:600"><td>2025 Total</td><td class="pos">${fmt(total)}</td><td class="neg">${pct((total-626603)/626603)}</td><td style="color:var(--red);font-size:10px;">vs 2024</td></tr>
    </tbody></table>`;
  } else {
    el.innerHTML=`<table class="hist-table"><thead><tr><th>Month</th><th>Revenue</th><th>COGS</th><th>GP</th><th>GP%</th><th>OpEx</th><th>Interest</th><th>Net</th><th>Net%</th></tr></thead><tbody>
    ${M2024.map(r=>{const gp=r.rev-r.cogs,gpP=gp/r.rev,nP=r.net/r.rev;
      return`<tr><td>${r.m} 2024</td><td class="pos">${fmt(r.rev)}</td><td class="warn">${fmt(r.cogs)}</td>
      <td class="${gp>=0?'pos':'neg'}">${fmt(gp)}</td><td class="${gpP>=.5?'pos':'warn'}">${pct(gpP)}</td>
      <td class="warn">${fmt(r.opex-r.int)}</td><td class="neg">${fmt(r.int)}</td>
      <td class="${r.net>=0?'pos':'neg'}">${fmtS(r.net)}</td><td class="${nP>=0?'pos':'neg'}">${pct(nP)}</td></tr>`}).join('')}
    </tbody></table>`;
  }
}

// ══════════════
// INIT
// ══════════════
window.addEventListener('load',()=>{
  buildCharts();
  updateAll();
  renderHistTable();
  updateDebt();
});
</script>

</body>
</html>