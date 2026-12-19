<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>ImmunoPrep</title>
<meta name="claude:search" content="Interactive medical exam-prep quiz on cell biology, vaccination and immunology. Sixty questions in eight formats with practice and exam modes, per-option explanations, results by topic and difficulty, retake of missed questions, and a spoken cheerleader with confetti and badges. Similar to a question-bank study app.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&family=Noto+Sans+Arabic:wght@500;700&family=Sora:wght@500;600;700&display=swap">
<style>
:root{color-scheme:light}
[hidden]{display:none!important}
img{max-width:100%}
/* Layout concept: calm clinical dashboard. Left column = lecture + setup, right = coverage.
   Quiz = question card with a sticky question map. Celebration lives in a single "cheer card". */
:root{
  --font-d:'Sora','Noto Sans Arabic',system-ui,-apple-system,'Segoe UI',sans-serif;
  --font-b:'Manrope','Noto Sans Arabic',system-ui,-apple-system,'Segoe UI',sans-serif;
  --bg:#EEF3F7; --surface:#FFFFFF; --surface-2:#F5F8FB; --ink:#0E2238; --muted:#56697E; --line:#D9E3EC;
  --primary:#12305A; --on-primary:#FFFFFF; --primary-hover:#0C2447;
  --teal:#0B8E9B; --teal-soft:#DDF2F4; --teal-ink:#066770;
  --ok:#17794E; --ok-soft:#E0F3E9; --ok-line:#9AD3B5;
  --bad:#B53030; --bad-soft:#FBE5E5; --bad-line:#E9A9A9;
  --warn:#8F5A06; --warn-soft:#FFF0D2; --warn-line:#EBC77E;
  --gold:#E3A72F; --shadow:0 1px 2px rgba(14,34,56,.05),0 10px 28px rgba(14,34,56,.07);
  --r:18px;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0A1522; --surface:#112136; --surface-2:#16294353; --ink:#E6EEF6; --muted:#9AAFC4; --line:#223853;
    --primary:#2DB4C1; --on-primary:#04222A; --primary-hover:#4CC7D3;
    --teal:#39C2CE; --teal-soft:#10394A; --teal-ink:#86E3EC;
    --ok:#52C78E; --ok-soft:#0F3828; --ok-line:#276B50;
    --bad:#F28585; --bad-soft:#3E1A1F; --bad-line:#7A3640;
    --warn:#F2B55F; --warn-soft:#3A2B10; --warn-line:#7A5A22;
    --gold:#F0BC4A; --shadow:0 1px 2px rgba(0,0,0,.3),0 10px 28px rgba(0,0,0,.35);
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#0A1522; --surface:#112136; --surface-2:#16294353; --ink:#E6EEF6; --muted:#9AAFC4; --line:#223853;
  --primary:#2DB4C1; --on-primary:#04222A; --primary-hover:#4CC7D3;
  --teal:#39C2CE; --teal-soft:#10394A; --teal-ink:#86E3EC;
  --ok:#52C78E; --ok-soft:#0F3828; --ok-line:#276B50;
  --bad:#F28585; --bad-soft:#3E1A1F; --bad-line:#7A3640;
  --warn:#F2B55F; --warn-soft:#3A2B10; --warn-line:#7A5A22;
  --gold:#F0BC4A; --shadow:0 1px 2px rgba(0,0,0,.3),0 10px 28px rgba(0,0,0,.35);
  color-scheme:dark;
}
*{box-sizing:border-box}
html,body{margin:0}
body{background:var(--bg);color:var(--ink);font-family:var(--font-b);font-size:16px;line-height:1.55;
  padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));
  padding-block:0 40px;-webkit-text-size-adjust:100%}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:60}
button{font:inherit;color:inherit;cursor:pointer}
h1,h2,h3{font-family:var(--font-d);margin:0;line-height:1.2;text-wrap:balance}
p{margin:0}
.wrap{max-width:1120px;margin:0 auto}
:focus-visible{outline:3px solid var(--teal);outline-offset:2px;border-radius:8px}
[dir="rtl"],[dir="auto"]{unicode-bidi:plaintext}

/* header */
.top{max-width:1120px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;gap:12px;padding:18px 0 10px;position:relative}
.brand{display:flex;align-items:center;gap:12px;font-family:var(--font-d);font-weight:700;font-size:1.15rem;letter-spacing:-.01em}
.brand .mark{width:40px;height:40px;border-radius:12px;background:var(--primary);display:grid;place-items:center;flex:none}
.brand small{display:block;font-family:var(--font-b);font-weight:500;font-size:.74rem;color:var(--muted);letter-spacing:.04em;text-transform:uppercase}
.tbtn{display:inline-flex;align-items:center;gap:8px;border:1px solid var(--line);background:var(--surface);border-radius:999px;padding:9px 14px;font-weight:600;font-size:.9rem;min-height:42px}
.tbtn[aria-expanded="true"]{border-color:var(--teal);background:var(--teal-soft);color:var(--teal-ink)}
.dot{width:8px;height:8px;border-radius:50%;background:var(--muted)}
.dot.on{background:var(--ok)}

/* generic */
.card{background:var(--surface);border:1px solid var(--line);border-radius:var(--r);box-shadow:var(--shadow);padding:22px}
.eyebrow{font-size:.75rem;font-weight:700;letter-spacing:.09em;text-transform:uppercase;color:var(--teal-ink)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;border:1px solid var(--line);background:var(--surface);border-radius:14px;padding:12px 18px;font-weight:700;min-height:46px;transition:transform .12s,background .15s,border-color .15s}
.btn:hover{border-color:var(--teal)}
.btn:active{transform:translateY(1px)}
.btn.primary{background:var(--primary);color:var(--on-primary);border-color:transparent}
.btn.primary:hover{background:var(--primary-hover)}
.btn.teal{background:var(--teal-soft);color:var(--teal-ink);border-color:transparent}
.btn.ghost{background:transparent}
.btn[disabled]{opacity:.45;cursor:not-allowed;transform:none}
.btn.sm{min-height:38px;padding:8px 13px;border-radius:12px;font-size:.9rem}
.pill{display:inline-flex;align-items:center;gap:6px;border-radius:999px;padding:3px 11px;font-size:.78rem;font-weight:700;border:1px solid var(--line);background:var(--surface-2);white-space:nowrap}
.pill.easy{background:var(--ok-soft);color:var(--ok);border-color:var(--ok-line)}
.pill.medium{background:var(--warn-soft);color:var(--warn);border-color:var(--warn-line)}
.pill.hard{background:var(--bad-soft);color:var(--bad);border-color:var(--bad-line)}
.pill.topic{background:var(--teal-soft);color:var(--teal-ink);border-color:transparent}

/* cheer card */
.cheer{display:flex;align-items:center;gap:14px;border-radius:var(--r);padding:16px 18px;border:1px solid var(--teal);background:linear-gradient(100deg,var(--teal-soft),var(--surface));animation:pop .35s ease both}
.cheer.miss{border-color:var(--warn-line);background:linear-gradient(100deg,var(--warn-soft),var(--surface))}
.cheer.big{border-color:var(--gold);background:linear-gradient(100deg,var(--warn-soft),var(--teal-soft))}
.cheer .ci{flex:none;width:44px;height:44px;border-radius:14px;display:grid;place-items:center;background:var(--primary);color:var(--on-primary)}
.cheer.miss .ci{background:var(--warn);color:#fff}
.cheer .ct{flex:1;min-width:0;font-family:var(--font-d);font-weight:600;font-size:1.12rem;line-height:1.35;overflow-wrap:anywhere}
.cheer .ct[lang="ar"]{font-family:var(--font-b);font-size:1.2rem;font-weight:700}
.iconbtn{flex:none;width:44px;height:44px;border-radius:14px;border:1px solid var(--line);background:var(--surface);display:grid;place-items:center}
.iconbtn:hover{border-color:var(--teal)}
@keyframes pop{from{opacity:0;transform:translateY(8px) scale(.98)}to{opacity:1;transform:none}}

/* home */
.home{display:grid;gap:18px;margin-top:6px}
.homegrid{display:grid;grid-template-columns:minmax(0,1.05fr) minmax(0,.95fr);gap:18px;align-items:start}
.hero h1{font-size:clamp(1.7rem,4.2vw,2.5rem);letter-spacing:-.02em;margin:8px 0 10px}
.hero .lead{color:var(--muted);max-width:56ch}
.facts{display:flex;flex-wrap:wrap;gap:10px;margin-top:18px}
.fact{background:var(--surface-2);border:1px solid var(--line);border-radius:14px;padding:10px 16px;min-width:108px}
.fact b{display:block;font-family:var(--font-d);font-size:1.5rem;font-variant-numeric:tabular-nums}
.fact span{font-size:.8rem;color:var(--muted)}
.setup h2,.coverage h2{font-size:1.1rem;margin-bottom:14px}
.fld{margin-top:18px}
.fld>label,.fld>.lbl{display:block;font-size:.8rem;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--muted);margin-bottom:8px}
.seg{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.segb{border:1.5px solid var(--line);background:var(--surface);border-radius:14px;padding:12px 14px;text-align:left;min-height:64px}
.segb b{display:block;font-family:var(--font-d);font-size:.98rem}
.segb span{font-size:.8rem;color:var(--muted);line-height:1.35;display:block;margin-top:2px}
.segb[aria-pressed="true"]{border-color:var(--teal);background:var(--teal-soft)}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{border:1.5px solid var(--line);background:var(--surface);border-radius:999px;padding:8px 14px;font-weight:700;font-size:.9rem;min-height:40px}
.chip[aria-pressed="true"]{border-color:var(--teal);background:var(--teal-soft);color:var(--teal-ink)}
.sw{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:10px 0;border-top:1px solid var(--line)}
.sw:first-of-type{border-top:0}
.sw .sl{font-weight:600}
.sw .sl small{display:block;font-weight:500;color:var(--muted);font-size:.8rem}
.tog{position:relative;width:48px;height:28px;border-radius:999px;border:0;background:var(--line);flex:none;padding:0}
.tog::after{content:"";position:absolute;top:3px;left:3px;width:22px;height:22px;border-radius:50%;background:#fff;transition:transform .15s;box-shadow:0 1px 3px rgba(0,0,0,.25)}
.tog[aria-checked="true"]{background:var(--teal)}
.tog[aria-checked="true"]::after{transform:translateX(20px)}
.startrow{display:flex;gap:12px;align-items:center;margin-top:20px;flex-wrap:wrap}
.startrow .btn.primary{flex:1;min-width:200px;min-height:52px;font-size:1.02rem}
.hint{font-size:.82rem;color:var(--muted)}
.trow{display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:12px;align-items:center;padding:11px 0;border-top:1px solid var(--line);width:100%;background:none;border-left:0;border-right:0;border-bottom:0;text-align:left}
.trow:first-of-type{border-top:0}
.cbx{width:22px;height:22px;border-radius:7px;border:2px solid var(--line);display:grid;place-items:center;background:var(--surface)}
.trow[aria-pressed="true"] .cbx{background:var(--teal);border-color:var(--teal)}
.trow .tn{font-weight:600;font-size:.95rem}
.trow .tbar{height:6px;border-radius:99px;background:var(--line);margin-top:6px;overflow:hidden}
.trow .tbar i{display:block;height:100%;background:var(--teal);border-radius:99px}
.trow .tc{font-variant-numeric:tabular-nums;font-weight:700;color:var(--muted);font-size:.9rem}

/* quiz */
.qbar{position:sticky;top:env(safe-area-inset-top,0px);z-index:50;background:var(--bg);padding:10px 0 12px;display:flex;align-items:center;gap:12px}
.qprog{flex:1;min-width:0}
.qprog .row{display:flex;justify-content:space-between;font-size:.85rem;font-weight:700;margin-bottom:6px;gap:8px}
.bar{height:9px;background:var(--line);border-radius:99px;overflow:hidden}
.bar i{display:block;height:100%;background:linear-gradient(90deg,var(--teal),var(--primary));border-radius:99px;transition:width .3s}
.qtools{display:flex;gap:8px;align-items:center}
.timer{font-variant-numeric:tabular-nums;font-weight:700;min-width:64px;justify-content:center}
.qgrid{display:grid;grid-template-columns:minmax(0,1fr) 290px;gap:18px;align-items:start}
.qcard{padding:24px}
.qmeta{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-bottom:14px}
.qnum{font-family:var(--font-d);font-weight:700;color:var(--muted);font-size:.9rem;margin-right:4px}
.stem{font-family:var(--font-d);font-weight:600;font-size:clamp(1.05rem,2.4vw,1.28rem);line-height:1.45;margin-bottom:6px}
.sel-hint{font-size:.85rem;color:var(--muted);margin-bottom:14px}
.opts{display:grid;gap:10px}
.opt{display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:14px;align-items:center;text-align:left;border:1.5px solid var(--line);background:var(--surface);border-radius:16px;padding:14px 16px;min-height:60px;transition:border-color .15s,background .15s,transform .1s}
.opt:hover:not([disabled]){border-color:var(--teal)}
.opt .mk{width:34px;height:34px;border-radius:50%;border:2px solid var(--line);display:grid;place-items:center;font-weight:800;font-size:.88rem;color:var(--muted)}
.opt.msq .mk{border-radius:10px}
.opt .ot{overflow-wrap:anywhere}
.opt[aria-pressed="true"]{border-color:var(--teal);background:var(--teal-soft)}
.opt[aria-pressed="true"] .mk{background:var(--teal);border-color:var(--teal);color:#fff}
.opt.correct{border-color:var(--ok);background:var(--ok-soft)}
.opt.correct .mk{background:var(--ok);border-color:var(--ok);color:#fff}
.opt.wrong{border-color:var(--bad);background:var(--bad-soft)}
.opt.wrong .mk{background:var(--bad);border-color:var(--bad);color:#fff}
.opt[disabled]{cursor:default}
.opt .ic{width:24px;height:24px}
.actions{display:flex;flex-wrap:wrap;gap:10px;margin-top:20px;align-items:center}
.actions .grow{flex:1}
.fb{margin-top:20px;display:grid;gap:14px}
.verdict{display:flex;gap:10px;align-items:center;border-radius:14px;padding:12px 16px;font-weight:800}
.verdict.ok{background:var(--ok-soft);color:var(--ok);border:1px solid var(--ok-line)}
.verdict.bad{background:var(--bad-soft);color:var(--bad);border:1px solid var(--bad-line)}
.fbsec{background:var(--surface-2);border:1px solid var(--line);border-radius:14px;padding:14px 16px}
.fbsec h3{font-size:.78rem;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);margin-bottom:6px;font-family:var(--font-b);font-weight:800}
.why{list-style:none;margin:0;padding:0;display:grid;gap:8px}
.why li{display:grid;grid-template-columns:22px minmax(0,1fr);gap:10px;font-size:.93rem}
.why li b{display:block;font-weight:700}
.why .y{color:var(--ok)}.why .n{color:var(--bad)}
.why svg{margin-top:2px}

.qnav{padding:18px}
.qnav h2{font-size:1rem;margin-bottom:12px}
.ngrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(42px,1fr));gap:8px}
.nb{position:relative;height:42px;border-radius:12px;border:1.5px solid var(--line);background:var(--surface);font-weight:700;font-variant-numeric:tabular-nums}
.nb.ans{background:var(--teal-soft);border-color:var(--teal);color:var(--teal-ink)}
.nb.ok{background:var(--ok-soft);border-color:var(--ok);color:var(--ok)}
.nb.bad{background:var(--bad-soft);border-color:var(--bad);color:var(--bad)}
.nb.cur{box-shadow:0 0 0 3px var(--primary)}
.nb.flag::after{content:"";position:absolute;top:-4px;right:-4px;width:12px;height:12px;border-radius:50%;background:var(--gold);border:2px solid var(--surface)}
.legend{display:flex;flex-wrap:wrap;gap:6px 12px;margin-top:14px;font-size:.78rem;color:var(--muted)}
.legend span{display:inline-flex;align-items:center;gap:6px}
.legend i{width:12px;height:12px;border-radius:4px;border:1.5px solid var(--line);display:inline-block}
.navstat{display:flex;justify-content:space-between;margin-top:14px;font-size:.88rem;font-weight:700}
.navbtn{display:none}
.backdrop{display:none}

/* results */
.res{display:grid;gap:18px;margin-top:8px}
.scorecard{display:grid;grid-template-columns:auto minmax(0,1fr);gap:26px;align-items:center}
.ring{position:relative;width:156px;height:156px}
.ring svg{transform:rotate(-90deg)}
.ring .rv{position:absolute;inset:0;display:grid;place-items:center;text-align:center}
.ring b{font-family:var(--font-d);font-size:2rem;font-variant-numeric:tabular-nums;display:block;line-height:1}
.ring span{font-size:.8rem;color:var(--muted)}
.stats{display:flex;flex-wrap:wrap;gap:10px;margin-top:14px}
.stat{border-radius:14px;padding:10px 16px;border:1px solid var(--line);background:var(--surface-2);min-width:100px}
.stat b{display:block;font-family:var(--font-d);font-size:1.35rem;font-variant-numeric:tabular-nums}
.stat span{font-size:.78rem;color:var(--muted)}
.stat.ok b{color:var(--ok)}.stat.bad b{color:var(--bad)}
.cols{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.brow{display:grid;grid-template-columns:minmax(0,1.1fr) minmax(0,1.4fr) auto;gap:12px;align-items:center;padding:9px 0}
.brow .bl{font-weight:600;font-size:.92rem;overflow-wrap:anywhere}
.btrack{height:10px;background:var(--line);border-radius:99px;overflow:hidden}
.btrack i{display:block;height:100%;border-radius:99px}
.lv-ok{background:var(--ok)}.lv-mid{background:var(--gold)}.lv-low{background:var(--bad)}
.bv{font-variant-numeric:tabular-nums;font-size:.85rem;font-weight:700;color:var(--muted);white-space:nowrap}
.badges{display:flex;flex-wrap:wrap;gap:10px}
.badge{display:flex;align-items:center;gap:10px;border:1px solid var(--gold);background:var(--warn-soft);border-radius:14px;padding:8px 14px;font-weight:700;font-size:.9rem}
.badge svg{color:var(--warn)}
.revlist{list-style:none;margin:0;padding:0;display:grid;gap:8px}
.revlist button{width:100%;text-align:left;display:grid;grid-template-columns:auto minmax(0,1fr);gap:12px;align-items:center;border:1px solid var(--line);background:var(--surface);border-radius:14px;padding:10px 14px}
.revlist button:hover{border-color:var(--teal)}
.revlist .rs{overflow:hidden;text-overflow:ellipsis;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;font-size:.92rem}
details.ex{border:1px solid var(--line);border-radius:16px;background:var(--surface);overflow:hidden}
details.ex+details.ex{margin-top:10px}
details.ex summary{list-style:none;cursor:pointer;padding:14px 16px;display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:12px;align-items:center}
details.ex summary::-webkit-details-marker{display:none}
details.ex .exb{padding:0 16px 16px;display:grid;gap:12px}
.status{width:28px;height:28px;border-radius:50%;display:grid;place-items:center}
.status.ok{background:var(--ok-soft);color:var(--ok)}.status.bad{background:var(--bad-soft);color:var(--bad)}.status.blank{background:var(--warn-soft);color:var(--warn)}
.resact{display:flex;flex-wrap:wrap;gap:10px}
.mini{font-size:.86rem;color:var(--muted)}

/* overlays */
.modal,.sheet{position:fixed;inset:0;z-index:100;display:grid;place-items:center;background:rgba(6,18,32,.55);padding:16px}
.modal[hidden],.sheet[hidden]{display:none}
.mbox{background:var(--surface);border-radius:20px;padding:24px;max-width:440px;width:100%;box-shadow:var(--shadow)}
.mbox h2{font-size:1.2rem;margin-bottom:8px}
.mbox p{color:var(--muted)}
.mact{display:flex;gap:10px;justify-content:flex-end;margin-top:20px;flex-wrap:wrap}
.sheet{align-items:start;overflow:auto;padding-top:max(16px,env(safe-area-inset-top,0px))}
.sbox{background:var(--bg);border-radius:22px;padding:16px;max-width:720px;width:100%;margin:0 auto}
.sbox .qcard{box-shadow:none}
#vpanel{position:absolute;right:0;top:calc(100% + 4px);width:min(380px,calc(100vw - 32px));z-index:90;padding:18px}
#vpanel[hidden]{display:none}
#vpanel h2{font-size:1.02rem;margin-bottom:4px}
.rng{display:grid;grid-template-columns:78px 1fr 44px;gap:10px;align-items:center;margin-top:10px;font-size:.88rem;font-weight:600}
.rng output{font-variant-numeric:tabular-nums;color:var(--muted);text-align:right}
input[type=range]{width:100%;accent-color:var(--teal)}
select{width:100%;font:inherit;padding:9px 10px;border-radius:10px;border:1px solid var(--line);background:var(--surface);color:var(--ink);min-height:42px}
.vrow{margin-top:10px;font-size:.85rem;font-weight:600}
.vrow select{margin-top:4px;font-weight:500}
.vstat{font-size:.8rem;color:var(--muted);margin-top:10px;line-height:1.4}
#toasts{position:fixed;left:0;right:0;bottom:max(16px,env(safe-area-inset-bottom,0px));display:grid;justify-items:center;gap:8px;z-index:120;pointer-events:none;padding:0 16px}
.toast{background:var(--primary);color:var(--on-primary);border-radius:16px;padding:12px 18px;font-weight:700;display:flex;gap:10px;align-items:center;box-shadow:var(--shadow);animation:pop .3s ease both;max-width:100%}
#confetti{position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:110}
.err{padding:30px;text-align:center}

@media (max-width:960px){
  .homegrid,.cols{grid-template-columns:1fr}
  .qgrid{grid-template-columns:1fr}
  .qnav{position:fixed;left:0;right:0;bottom:0;z-index:95;border-radius:22px 22px 0 0;transform:translateY(105%);transition:transform .25s;max-height:70vh;overflow:auto;padding-bottom:max(18px,env(safe-area-inset-bottom,0px))}
  .qnav.open{transform:none}
  .backdrop.open{display:block;position:fixed;inset:0;background:rgba(6,18,32,.5);z-index:90}
  .navbtn{display:inline-flex}
}
@media (max-width:560px){
  .scorecard{grid-template-columns:1fr;justify-items:center;text-align:center}
  .stats{justify-content:center}
  .seg{grid-template-columns:1fr}
  .qcard{padding:18px}
  .brow{grid-template-columns:1fr auto}
  .brow .btrack{grid-column:1/-1;order:3}
  .cheer .ct{font-size:1rem}
}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>


<header class="top">
  <div class="brand">
    <span class="mark" aria-hidden="true">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#7FE0EA" stroke-width="2.2" stroke-linecap="round"><path d="M12 21v-8M12 13 5.5 5M12 13l6.5-8"/><circle cx="5" cy="4.5" r="1.6" fill="#7FE0EA"/><circle cx="19" cy="4.5" r="1.6" fill="#7FE0EA"/></svg>
    </span>
    <span>ImmunoPrep<small>Medical exam practice</small></span>
  </div>
  <button class="tbtn" id="vbtn" data-act="vp-toggle" aria-expanded="false" aria-controls="vpanel">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M11 5 6 9H3v6h3l5 4z"/><path d="M15.5 8.5a5 5 0 0 1 0 7M18.5 5.5a9 9 0 0 1 0 13"/></svg>
    Voice &amp; cheers <span class="dot" id="vdot"></span>
  </button>
  <div id="vpanel" class="card" hidden role="dialog" aria-label="Voice and celebration settings"></div>
</header>

<main id="app" class="wrap" aria-live="polite"><div class="card err">Loading questions…</div></main>

<div class="modal" id="modal" hidden role="dialog" aria-modal="true" aria-labelledby="mtitle">
  <div class="mbox">
    <h2 id="mtitle"></h2><p id="mmsg"></p>
    <div class="mact"><button class="btn" data-act="m-no">Keep going</button><button class="btn primary" id="myes" data-act="m-yes">OK</button></div>
  </div>
</div>
<div class="sheet" id="bonus" hidden role="dialog" aria-modal="true" aria-label="Similar practice question"></div>
<div class="backdrop" id="backdrop" data-act="nav-close"></div>
<div id="toasts" role="status" aria-live="polite"></div>
<canvas id="confetti" aria-hidden="true"></canvas>

<script>window.__QDATA={"lecture":{"title":"Cell Biology, Vaccination, and Immunology","subtitle":"Comprehensive study guide question bank","source":"Question content is derived only from the lecture study guide provided by the student."},"topics":[{"id":"T1","name":"Vaccination vs. immunization and history","short":"Vaccination & history"},{"id":"T2","name":"Types of immunity (active vs. passive)","short":"Types of immunity"},{"id":"T3","name":"Immunological memory, boosters and incubation period","short":"Memory & boosters"},{"id":"T4","name":"Herd immunity","short":"Herd immunity"},{"id":"T5","name":"Vaccine platforms","short":"Vaccine platforms"},{"id":"T6","name":"Vaccine safety and Saudi / Hajj policy","short":"Safety & Hajj policy"},{"id":"T7","name":"Antigens, haptens and binding (affinity / avidity)","short":"Antigens & binding"},{"id":"T8","name":"Immunoglobulin structure and isotypes","short":"Antibody structure"}],"questions":[{"id":"q1","topic":"T1","difficulty":"easy","type":"mcq","stem":"Which statement best defines vaccination?","options":[{"text":"The deliberate administration of a vaccine (antigenic material or genetic instructions) to stimulate a protective immune response against a specific pathogen","correct":true,"why":"This is the lecture definition: vaccination is the act of giving the vaccine."},{"text":"The broader process by which an individual acquires protection against a disease","correct":false,"why":"This defines immunization, which is the outcome and can be reached actively or passively."},{"text":"The transfer of preformed antibodies to give immediate protection","correct":false,"why":"This is passive immunization, one route to immunization. It does not involve a vaccine."},{"text":"Recovery from a natural infection followed by lasting protection","correct":false,"why":"This is natural active immunity, which occurs without any vaccination."}],"explanation":"Vaccination is the act of administering a vaccine. Immunization is the broader process of acquiring protection, and vaccination is only one way to achieve it."},{"id":"q2","topic":"T1","difficulty":"easy","type":"mcq","stem":"In which year did Edward Jenner develop the smallpox vaccine using cowpox material?","options":[{"text":"1796","correct":true,"why":"Jenner developed the smallpox vaccine from cowpox material in 1796."},{"text":"1721","correct":false,"why":"This is when variolation was introduced to Europe, before Jenner."},{"text":"1885","correct":false,"why":"This is when Louis Pasteur developed the rabies vaccine."},{"text":"1980","correct":false,"why":"This is when global smallpox eradication was formally declared."}],"explanation":"Timeline: 1721 variolation reaches Europe, 1796 Jenner (smallpox vaccine), 1885 Pasteur (rabies vaccine), 1980 smallpox eradication declared, 2023 Nobel Prize for mRNA vaccine discoveries."},{"id":"q3","topic":"T1","difficulty":"easy","type":"tf","stem":"A person can become immunized against a disease without ever receiving a vaccine.","options":[{"text":"True","correct":true,"why":"Natural infection and transplacental transfer of maternal antibodies both confer immunization without vaccination."},{"text":"False","correct":false,"why":"Immunization is broader than vaccination: it includes natural infection and maternal antibody transfer."}],"explanation":"Immunization is the process of acquiring protection. Vaccination is only one method of achieving it."},{"id":"q4","topic":"T1","difficulty":"medium","type":"incorrect","stem":"Which of the following statements about the history of immunization is INCORRECT?","options":[{"text":"Variolation was introduced to Europe in 1721.","correct":false,"why":"This is correct."},{"text":"Louis Pasteur developed the rabies vaccine in 1885.","correct":false,"why":"This is correct."},{"text":"Louis Pasteur developed the smallpox vaccine from cowpox material in 1796.","correct":true,"why":"Incorrect statement. Edward Jenner developed the smallpox vaccine from cowpox in 1796. Pasteur is credited with the rabies vaccine."},{"text":"Global smallpox eradication was formally declared in 1980.","correct":false,"why":"This is correct."}],"explanation":"Jenner (1796, smallpox) and Pasteur (1885, rabies) are commonly confused. The attribution in the incorrect option is swapped."},{"id":"q5","topic":"T1","difficulty":"medium","type":"msq","stem":"Which of the following are ways in which an individual can acquire immunization? (Select all that apply)","options":[{"text":"Administration of a vaccine","correct":true,"why":"Vaccination is one method of achieving active immunization."},{"text":"Transplacental transfer of maternal antibodies","correct":true,"why":"This is natural passive immunization of the fetus."},{"text":"Injection of preformed immunoglobulins such as HBIG","correct":true,"why":"This is artificial passive immunization."},{"text":"Indirect protection from herd immunity","correct":false,"why":"Herd immunity shields susceptible people indirectly. They are protected but have not themselves acquired immunity."},{"text":"Administration of an adjuvant alone, with no antigen","correct":false,"why":"An adjuvant only enhances the response to an antigen. It does not supply a specific antigen to respond to."}],"explanation":"Immunization can be active (infection, vaccination) or passive (maternal antibodies, injected immunoglobulins)."},{"id":"q6","topic":"T2","difficulty":"easy","type":"mcq","stem":"Which of the following is an example of natural passive immunity?","options":[{"text":"Maternal IgG crossing the placenta to the fetus","correct":true,"why":"This is transplacental antibody transfer: immediate and temporary, with no memory."},{"text":"Recovery from natural measles infection","correct":false,"why":"This is natural active immunity."},{"text":"Hepatitis B vaccination","correct":false,"why":"This is artificial active immunity."},{"text":"Post-exposure HBIG","correct":false,"why":"This is artificial passive immunity, because preformed immunoglobulins are injected."}],"explanation":"Natural passive: maternal IgG across the placenta. Artificial passive: injected immunoglobulins (HBIG, rabies IG). Natural active: infection. Artificial active: vaccine."},{"id":"q7","topic":"T2","difficulty":"easy","type":"tf","stem":"Passive immunity establishes memory B and T cells.","options":[{"text":"True","correct":false,"why":"Passive immunity does not activate the host immune system, so no memory is formed."},{"text":"False","correct":true,"why":"Correct. The host immune system is not activated, so no memory B or T cells are established."}],"explanation":"Passive immunity gives immediate but temporary protection (weeks to months) and creates no immunological memory."},{"id":"q8","topic":"T2","difficulty":"medium","type":"compare","stem":"Which statement correctly contrasts natural active immunity with artificial passive immunity?","options":[{"text":"Natural active: delayed onset, long-lasting, memory B and T cells. Artificial passive: immediate onset, temporary (weeks to months), no memory.","correct":true,"why":"This matches the lecture table."},{"text":"Natural active: immediate onset. Artificial passive: delayed onset.","correct":false,"why":"The onsets are reversed. Active immunity is delayed, passive immunity is immediate."},{"text":"Both establish memory B and T cells, but passive protection lasts longer.","correct":false,"why":"Passive immunity creates no memory and is temporary."},{"text":"Both provide protection lasting only weeks to months.","correct":false,"why":"Natural active immunity is generally long-lasting."}],"explanation":"Active immunity: delayed onset, long duration, memory. Passive immunity: immediate onset, short duration, no memory."},{"id":"q9","topic":"T2","difficulty":"medium","type":"mcq","stem":"Hepatitis B vaccination is best classified as which type of immunity?","options":[{"text":"Artificial active: delayed onset, long-lasting (may need boosters), with memory B and T cells","correct":true,"why":"The host responds to vaccine exposure, so it is active and artificial."},{"text":"Artificial passive: immediate but temporary, without memory","correct":false,"why":"Passive immunity involves injecting preformed immunoglobulins, such as HBIG, not a vaccine."},{"text":"Natural active: host response to clinical infection","correct":false,"why":"A vaccine is not a clinical infection."},{"text":"Natural passive: transplacental antibody transfer","correct":false,"why":"This describes maternal IgG crossing the placenta."}],"explanation":"Artificial active immunity results from the host responding to vaccine exposure."},{"id":"q10","topic":"T2","difficulty":"medium","type":"application","stem":"A newborn has protective antibody levels against a disease to which the mother was immune. The protection fades within weeks to months and no lasting immunity remains. Which explanation fits best?","options":[{"text":"Natural passive immunity: maternal IgG crossed the placenta, and the infant's own immune system was never activated, so no memory formed","correct":true,"why":"IgG is the only isotype that crosses the placenta. Passive protection is temporary and has no memory."},{"text":"Natural active immunity: the infant recovered from a clinical infection","correct":false,"why":"Active immunity would give delayed onset, long-lasting protection and memory."},{"text":"Artificial active immunity: the infant responded to a vaccine","correct":false,"why":"No vaccine was given in this scenario."},{"text":"Artificial passive immunity: preformed immunoglobulins were injected","correct":false,"why":"The transfer was via the placenta, which is natural, not an injection."}],"explanation":"Immediate, temporary protection with no memory is the signature of passive immunity. Placental transfer makes it natural."},{"id":"q11","topic":"T2","difficulty":"hard","type":"scenario","stem":"An unvaccinated nurse sustains a needlestick injury from an HBsAg-positive patient. What is the most appropriate immediate management, and why?","options":[{"text":"Give both HBIG and the hepatitis B vaccine: HBIG gives immediate passive protection, the vaccine gives lasting active immunity with memory","correct":true,"why":"The two are complementary. One covers the early window, the other builds long-term protection."},{"text":"Give the hepatitis B vaccine alone, because it protects immediately","correct":false,"why":"Active antibody production takes time, which leaves an unsafe window of vulnerability."},{"text":"Give HBIG alone, because it provides lifelong protection","correct":false,"why":"Passive protection lasts only weeks to months and creates no memory."},{"text":"Give neither and monitor for symptoms","correct":false,"why":"She is unvaccinated and has had a high-risk exposure. Immediate prophylaxis is required."}],"explanation":"HBIG neutralizes circulating virus right away (artificial passive). The vaccine stimulates her own immune system (artificial active) and establishes memory. Relying on the vaccine alone leaves a gap."},{"id":"q12","topic":"T2","difficulty":"hard","type":"msq","stem":"Select ALL correct statements about the four types of immunity.","options":[{"text":"Natural passive and artificial passive immunity both provide immediate but temporary protection without memory","correct":true,"why":"Both rely on preformed antibodies and do not activate the host immune system."},{"text":"Natural active and artificial active immunity both have delayed onset and involve memory B and T cells","correct":true,"why":"In both, the host immune system responds to antigen exposure."},{"text":"Artificial active immunity is acquired through maternal antibody transfer","correct":false,"why":"Maternal transfer is natural passive immunity."},{"text":"HBIG given after exposure is an example of natural passive immunity","correct":false,"why":"HBIG is injected, so it is artificial passive immunity."},{"text":"Artificial active immunity typically lasts only weeks to months","correct":false,"why":"It is long-lasting (may need boosters). Weeks to months describes passive immunity."}],"explanation":"Active = delayed, long-lasting, memory. Passive = immediate, temporary, no memory. Natural vs. artificial describes the source."},{"id":"q13","topic":"T3","difficulty":"easy","type":"mcq","stem":"After serum antibody levels wane following an initial antigen exposure, which cells persist in lymphoid tissues and allow a faster response on re-exposure?","options":[{"text":"Antigen-specific memory B cells and memory T cells","correct":true,"why":"These persist and drive the secondary immune response."},{"text":"Mast cells and basophils bearing IgE","correct":false,"why":"They mediate type I hypersensitivity and parasite defense. They are not the memory cells."},{"text":"Naive B lymphocytes carrying IgD","correct":false,"why":"Naive cells have not yet met their antigen, so they carry no memory."},{"text":"Circulating IgM pentamers","correct":false,"why":"These are antibodies, and circulating antibody levels are what wane."}],"explanation":"Serum antibody falls over time, but memory B and T cells remain in lymphoid tissues."},{"id":"q14","topic":"T3","difficulty":"easy","type":"tf","stem":"A decline in circulating antibody levels over time means an individual has completely lost immunity.","options":[{"text":"True","correct":false,"why":"Memory cell lineages remain intact when antibody levels fall."},{"text":"False","correct":true,"why":"Correct. A fall in circulating antibody does not indicate complete loss of immunity, because memory cells remain."}],"explanation":"Antibody titers wane, but antigen-specific memory B and T cells persist and can mount a secondary response."},{"id":"q15","topic":"T3","difficulty":"medium","type":"mcq","stem":"How does a secondary immune response compare with the primary response?","options":[{"text":"Significantly faster, higher and more sustained antibody output","correct":true,"why":"Memory cells make the recall response quicker and stronger."},{"text":"Slower onset but a higher peak","correct":false,"why":"The secondary response is faster, not slower."},{"text":"Similar speed and magnitude, since it is the same antigen","correct":false,"why":"Memory makes the response different from the first exposure."},{"text":"Faster, but lower and short-lived","correct":false,"why":"It is higher and more sustained, not lower."}],"explanation":"Re-exposure triggers a secondary response that is faster, higher and more sustained than the primary response."},{"id":"q16","topic":"T3","difficulty":"medium","type":"mechanism","stem":"A vaccinated person with waned antibody levels is re-exposed to hepatitis B virus (long incubation period). Which sequence correctly describes the protective recall response?","options":[{"text":"Memory B cells proliferate, then differentiate into plasma cells, then serum antibody titers rise above the protective threshold before disease develops","correct":true,"why":"The long incubation window gives memory B cells time to complete the response."},{"text":"Clinical disease develops, then memory B cells begin responding, then titers rise","correct":false,"why":"With a long incubation period the response completes before clinical disease."},{"text":"Plasma cells are recruited first, then memory B cells are generated, then titers rise","correct":false,"why":"Memory B cells already exist. They proliferate and differentiate into plasma cells."},{"text":"Titers rise immediately from persisting circulating antibody, and memory B cells play no role","correct":false,"why":"Circulating antibody has waned. The recall response by memory B cells is the key."}],"explanation":"Order: memory B cells proliferate, differentiate into plasma cells, antibody titers climb above the protective threshold, all inside the incubation window."},{"id":"q17","topic":"T3","difficulty":"medium","type":"application","stem":"According to the lecture, which vaccine induces lifelong protective serum antibody levels after a primary series, without subsequent boosters?","options":[{"text":"Yellow fever","correct":true,"why":"The lecture names yellow fever as inducing lifelong protective antibody levels after a primary series."},{"text":"Haemophilus influenzae type B (Hib)","correct":false,"why":"Hib has a short incubation period, so protection relies on maintained antibody through the primary series and boosters."},{"text":"Hepatitis B","correct":false,"why":"Hepatitis B has a long incubation period, so protection can rely on the memory B-cell recall response."},{"text":"Inactivated vaccines as a class","correct":false,"why":"Inactivated vaccines typically require adjuvants and multiple booster doses."}],"explanation":"Yellow fever is the lecture's example of lifelong serum protection. Hib relies on boosters. Hepatitis B can rely on memory recall."},{"id":"q18","topic":"T3","difficulty":"hard","type":"compare","stem":"Why does maintaining circulating antibody through booster doses matter more for Haemophilus influenzae type B (short incubation) than for hepatitis B virus (long incubation)?","options":[{"text":"Hib causes disease so quickly that memory B cells cannot respond in time, so protection depends on baseline antibody. HBV's long incubation lets the recall response finish first.","correct":true,"why":"Incubation length determines whether memory recall can beat the disease."},{"text":"Hib vaccination does not generate memory B cells, whereas HBV vaccination does","correct":false,"why":"Memory cells are formed in both cases. The issue is timing, not their absence."},{"text":"HBV has a shorter incubation period than Hib, so memory is irrelevant for HBV","correct":false,"why":"The incubation periods are the other way around."},{"text":"Antibody never wanes after HBV vaccination but always wanes after Hib vaccination","correct":false,"why":"The lecture does not say this. HBV protection is explained by recall, not by permanent antibody."}],"explanation":"Long incubation gives memory B cells time to proliferate, become plasma cells and raise titers. Short incubation does not, so boosters keep antibody high."},{"id":"q19","topic":"T3","difficulty":"hard","type":"scenario","stem":"Two vaccinated adults both have undetectable antibody titers years later, but their memory cells are intact. One is exposed to a long-incubation pathogen (like HBV), the other to a short-incubation pathogen (like Hib). Which statement is most accurate?","options":[{"text":"The first is likely protected, since the recall response can finish before disease. The second may become ill before the recall response catches up.","correct":true,"why":"Incubation length determines whether memory alone is enough."},{"text":"Both are equally unprotected because no circulating antibody is present","correct":false,"why":"This ignores memory B and T cells, which allow a recall response."},{"text":"Both are equally protected because memory B cells always respond fast enough","correct":false,"why":"For short-incubation pathogens, disease can occur before the recall response succeeds."},{"text":"The second is better protected because short-incubation pathogens are cleared by memory T cells alone","correct":false,"why":"The lecture says short incubation leaves insufficient time for memory cells to mount an effective response."}],"explanation":"Memory protects best when the pathogen gives it time to work. Short-incubation pathogens need antibody already in circulation."},{"id":"q20","topic":"T4","difficulty":"easy","type":"mcq","stem":"Herd immunity (community protection) occurs when:","options":[{"text":"A sufficiently high proportion of a population is immune, creating an indirect shield for susceptible individuals","correct":true,"why":"This is the definition."},{"text":"Every individual in the population has received the vaccine","correct":false,"why":"Universal vaccination is not required. A critical threshold is enough."},{"text":"Preformed antibodies are transferred from mother to fetus","correct":false,"why":"This is natural passive immunity in an individual."},{"text":"An individual's memory cells respond faster on re-exposure","correct":false,"why":"This is the secondary immune response, an individual-level phenomenon."}],"explanation":"Herd immunity is population-level, indirect protection once immunity passes a critical threshold."},{"id":"q21","topic":"T4","difficulty":"medium","type":"msq","stem":"Which individuals benefit from herd immunity against a contagious, person-to-person disease? (Select all that apply)","options":[{"text":"Infants too young for a specific vaccine","correct":true,"why":"They are susceptible and are shielded when transmission is blocked."},{"text":"Severely immunocompromised patients","correct":true,"why":"They cannot safely or effectively be immunized, so they rely on community protection."},{"text":"Non-responders who fail to generate adequate titers","correct":true,"why":"Their vaccination did not work, so they rely on others' immunity."},{"text":"An unvaccinated person with a soil-contaminated wound, regarding tetanus","correct":false,"why":"Clostridium tetani is not transmitted person-to-person, so herd immunity does not protect them."}],"explanation":"Herd immunity protects those who cannot be directly immunized, but only for contagious, person-to-person diseases."},{"id":"q22","topic":"T4","difficulty":"medium","type":"tf","stem":"High community vaccination coverage against tetanus protects an unvaccinated individual who sustains a soil-contaminated wound.","options":[{"text":"True","correct":false,"why":"Herd immunity applies only to contagious, person-to-person diseases."},{"text":"False","correct":true,"why":"Correct. Clostridium tetani is a non-communicable pathogen in this sense, so community coverage cannot protect the individual."}],"explanation":"Herd immunity applies strictly to communicable diseases such as measles, not to tetanus."},{"id":"q23","topic":"T4","difficulty":"medium","type":"scenario","stem":"Vaccine coverage for a contagious disease in a town drops below the level needed for herd immunity. What is the expected outcome?","options":[{"text":"The pathogen can circulate and reach susceptible individuals, including infants and immunocompromised people","correct":true,"why":"Below the threshold, transmission chains are no longer blocked."},{"text":"Transmission chains remain blocked as before","correct":false,"why":"This happens only above the threshold."},{"text":"Only vaccinated individuals are at risk","correct":false,"why":"Susceptible people are the ones at risk."},{"text":"Herd immunity strengthens because more people are exposed","correct":false,"why":"Exposure of susceptible people leads to disease risk, not protection."}],"explanation":"Sub-threshold coverage lets the pathogen circulate to susceptible targets. Above-threshold coverage blocks transmission chains and protects the vulnerable."},{"id":"q24","topic":"T4","difficulty":"hard","type":"application","stem":"Why can high community coverage eliminate measles transmission but not protect against tetanus?","options":[{"text":"Measles spreads person-to-person, so immunity interrupts transmission chains. C. tetani is not spread that way, so a susceptible person is protected only by their own immunity.","correct":true,"why":"Herd immunity needs a transmission chain to interrupt."},{"text":"The tetanus toxoid vaccine does not generate neutralizing antibodies","correct":false,"why":"Toxoids do stimulate neutralizing antibodies against the toxin."},{"text":"The measles vaccine is live attenuated, and only live vaccines produce herd immunity","correct":false,"why":"Herd immunity depends on how the pathogen spreads, not on the vaccine platform."},{"text":"C. tetani has a shorter incubation period than measles","correct":false,"why":"Incubation period is not the reason herd immunity fails for tetanus."}],"explanation":"Herd immunity applies strictly to contagious, person-to-person diseases. Soil-acquired tetanus has no chain to break."},{"id":"q25","topic":"T5","difficulty":"easy","type":"mcq","stem":"Which of the following is a live attenuated vaccine?","options":[{"text":"Oral polio vaccine (OPV)","correct":true,"why":"OPV is a licensed live attenuated example in the lecture."},{"text":"Inactivated polio vaccine (IPV)","correct":false,"why":"IPV contains fully inactivated pathogens."},{"text":"Hepatitis A vaccine","correct":false,"why":"Hepatitis A is an inactivated vaccine."},{"text":"Diphtheria toxoid","correct":false,"why":"A toxoid is an inactivated bacterial toxin, not a live organism."}],"explanation":"Live attenuated: MMR, BCG, OPV, rotavirus, varicella. Inactivated: IPV, hepatitis A, rabies, whole-cell pertussis."},{"id":"q26","topic":"T5","difficulty":"easy","type":"mcq","stem":"The tetanus vaccine is based on which platform?","options":[{"text":"Toxoid: an inactivated bacterial toxin that stimulates neutralizing antibodies against the toxin","correct":true,"why":"Tetanus and diphtheria toxoids are the lecture examples."},{"text":"Virus-like particle","correct":false,"why":"VLPs resemble viral structures. HPV is an example."},{"text":"Live attenuated organism","correct":false,"why":"The vaccine targets the toxin, not a replicating organism."},{"text":"mRNA in lipid nanoparticles","correct":false,"why":"This is a genetic-instruction platform, for example SARS-CoV-2 mRNA vaccines."}],"explanation":"Toxoids stimulate antibodies against the toxin rather than the bacterium."},{"id":"q27","topic":"T5","difficulty":"medium","type":"mcq","stem":"The human papillomavirus (HPV) vaccine uses which platform?","options":[{"text":"Virus-like particles (VLPs)","correct":true,"why":"VLPs self-assemble into viral-like structures without a genome and give repetitive antigenic patterns."},{"text":"Outer membrane vesicles (OMVs)","correct":false,"why":"OMVs are bacterial-derived, for example Meningococcal group B."},{"text":"Protein-polysaccharide conjugate","correct":false,"why":"Conjugates are used for encapsulated bacteria such as Hib and pneumococcus."},{"text":"Viral vector","correct":false,"why":"Viral vectors use modified viruses such as adenovirus, for example the Oxford-AstraZeneca vaccine."}],"explanation":"VLPs (HPV, hepatitis B) resemble viral architecture but lack nucleic acid genomes."},{"id":"q28","topic":"T5","difficulty":"easy","type":"tf","stem":"The Oxford-AstraZeneca COVID-19 vaccine is a viral vector vaccine that uses an adenovirus.","options":[{"text":"True","correct":true,"why":"A modified, non-pathogenic adenovirus carries the genetic sequence for the target antigen."},{"text":"False","correct":false,"why":"It is a viral vector vaccine."}],"explanation":"Viral vectors deliver antigen-coding sequences. Pre-existing immunity to the vector can reduce efficacy."},{"id":"q29","topic":"T5","difficulty":"medium","type":"mcq","stem":"How is mRNA delivered by vaccines such as the Pfizer-BioNTech SARS-CoV-2 vaccine?","options":[{"text":"Synthetic mRNA encapsulated in lipid nanoparticles","correct":true,"why":"Host cells then read the mRNA to make the antigen in vivo."},{"text":"Capsular polysaccharide chemically linked to a protein carrier","correct":false,"why":"This describes conjugate vaccines."},{"text":"A weakened virus capable of limited replication","correct":false,"why":"This describes live attenuated vaccines."},{"text":"Vesicles derived from the bacterial outer membrane","correct":false,"why":"This describes OMV vaccines."}],"explanation":"mRNA/DNA vaccines are genetic instructions. Cells produce the antigen, eliciting both antibody and T-cell responses."},{"id":"q30","topic":"T5","difficulty":"medium","type":"msq","stem":"Which of the following are live attenuated vaccines? (Select all that apply)","options":[{"text":"BCG","correct":true,"why":"BCG (tuberculosis) is a licensed live attenuated vaccine."},{"text":"Oral polio vaccine (OPV)","correct":true,"why":"OPV is live attenuated."},{"text":"Varicella vaccine","correct":true,"why":"Varicella is live attenuated."},{"text":"Inactivated polio vaccine (IPV)","correct":false,"why":"IPV is inactivated and cannot replicate."},{"text":"Hepatitis A vaccine","correct":false,"why":"Hepatitis A is inactivated."}],"explanation":"Live attenuated: MMR, BCG, OPV, rotavirus, varicella."},{"id":"q31","topic":"T5","difficulty":"medium","type":"compare","stem":"Which statement correctly differentiates live attenuated from inactivated vaccines?","options":[{"text":"Live attenuated: limited replication mimics natural infection, giving potent, long-lasting antibody and T-cell responses. Inactivated: cannot replicate, mainly antibody responses, usually need adjuvants and boosters.","correct":true,"why":"This matches the lecture."},{"text":"Inactivated vaccines replicate in the host and give the strongest T-cell responses","correct":false,"why":"Inactivated pathogens cannot replicate."},{"text":"Both replicate in the host, but inactivated vaccines only replicate in immunocompromised people","correct":false,"why":"Inactivated vaccines are incapable of replication in anyone."},{"text":"Both elicit predominantly cell-mediated responses and need no boosters","correct":false,"why":"Inactivated vaccines mainly elicit antibodies and typically need boosters."}],"explanation":"Replication capacity explains both the stronger immune response of live vaccines and their contraindications in pregnancy and severe immunodeficiency."},{"id":"q32","topic":"T5","difficulty":"hard","type":"mechanism","stem":"Which sequence best explains why a protein-polysaccharide conjugate vaccine produces durable memory when a pure polysaccharide vaccine does not?","options":[{"text":"Polysaccharide linked to a protein carrier, then antigen-presenting cells display peptide fragments to helper T cells, then T-cell dependent activation drives class-switching and memory","correct":true,"why":"Helper T-cell involvement is the key difference."},{"text":"Polysaccharide stimulates mature B cells directly, then memory B cells form, then class-switching occurs","correct":false,"why":"This is the T-cell independent route, which does not recruit helper T cells or produce memory."},{"text":"Polysaccharide replicates briefly in the host, then cell-mediated immunity develops, then memory forms","correct":false,"why":"Conjugate vaccines are not live and do not replicate."},{"text":"Carrier protein is removed in vivo, then the polysaccharide acts alone as a T-dependent antigen, then memory forms","correct":false,"why":"The linked protein is what makes the antigen T-dependent."}],"explanation":"Pure polysaccharides give weak T-independent responses without memory. Conjugation recruits helper T cells, giving class-switching and durable memory (Hib, pneumococcal, meningococcal conjugates)."},{"id":"q33","topic":"T5","difficulty":"medium","type":"incorrect","stem":"Which of the following statements about vaccine platforms is INCORRECT?","options":[{"text":"Outer membrane vesicles deliver surface antigens while stimulating innate immunity.","correct":false,"why":"This is correct (e.g., Meningococcal group B)."},{"text":"Virus-like particles lack nucleic acid genomes.","correct":false,"why":"This is correct."},{"text":"Pure bacterial polysaccharide vaccines induce strong T-cell dependent responses with memory.","correct":true,"why":"Incorrect statement. Pure polysaccharides give weak, T-cell independent responses that lack memory."},{"text":"Toxoids stimulate neutralizing antibodies against the toxin.","correct":false,"why":"This is correct."}],"explanation":"Only protein-conjugated polysaccharides become T-dependent antigens."},{"id":"q34","topic":"T5","difficulty":"medium","type":"compare","stem":"Which pairing correctly classifies the two pertussis vaccines?","options":[{"text":"Whole-cell pertussis: inactivated whole organism. Acellular pertussis: isolated component (recombinant subunit / protein).","correct":true,"why":"Both appear in the lecture under these platforms."},{"text":"Whole-cell pertussis: toxoid. Acellular pertussis: live attenuated.","correct":false,"why":"Neither classification is correct."},{"text":"Both are live attenuated vaccines.","correct":false,"why":"Whole-cell pertussis is inactivated, and acellular contains isolated antigens."},{"text":"Whole-cell pertussis: subunit. Acellular pertussis: inactivated whole organism.","correct":false,"why":"The classifications are reversed."}],"explanation":"Whole organism: whole-cell pertussis (inactivated). Selected component: acellular pertussis (recombinant subunit)."},{"id":"q35","topic":"T5","difficulty":"medium","type":"scenario","stem":"Which of the following vaccines is generally contraindicated in pregnancy because it contains weakened organisms that can replicate?","options":[{"text":"MMR","correct":true,"why":"MMR is live attenuated. In pregnancy there is a risk of uncontrolled replication causing disease or fetal damage."},{"text":"Inactivated polio vaccine (IPV)","correct":false,"why":"IPV is inactivated, so the replication risk does not apply."},{"text":"Tetanus toxoid","correct":false,"why":"A toxoid is an inactivated toxin and cannot replicate."},{"text":"Hepatitis B surface antigen vaccine","correct":false,"why":"A recombinant subunit vaccine contains an isolated antigen, not a living organism."}],"explanation":"Live attenuated vaccines are generally contraindicated in pregnancy and in severely immunocompromised individuals."},{"id":"q36","topic":"T5","difficulty":"medium","type":"application","stem":"In a population with high pre-existing immunity to adenovirus, which vaccine platform is most likely to have reduced efficacy?","options":[{"text":"Viral vector vaccine","correct":true,"why":"Pre-existing immunity to the vector itself can reduce efficacy."},{"text":"mRNA vaccine in lipid nanoparticles","correct":false,"why":"It delivers synthetic mRNA and does not use a viral vector."},{"text":"Protein-polysaccharide conjugate vaccine","correct":false,"why":"It uses a protein carrier, not a viral vector."},{"text":"Toxoid vaccine","correct":false,"why":"It uses an inactivated toxin, not a viral vector."}],"explanation":"The lecture notes pre-existing immunity to the vector as a limitation of viral vector platforms."},{"id":"q37","topic":"T5","difficulty":"hard","type":"compare","stem":"Which option correctly assigns each vaccine to its platform category (whole organism, selected component, or genetic instruction)?","options":[{"text":"Hib conjugate: selected component. MenB OMV: selected component. HPV VLP: selected component. Pfizer mRNA: genetic instruction.","correct":true,"why":"Conjugates, OMVs and VLPs are selected components. mRNA is a genetic instruction platform."},{"text":"Hib conjugate: whole organism. MenB OMV: selected component. HPV VLP: selected component. Pfizer mRNA: genetic instruction.","correct":false,"why":"Hib conjugate uses capsular polysaccharide linked to protein, not a whole organism."},{"text":"Hib conjugate: selected component. MenB OMV: genetic instruction. HPV VLP: whole organism. Pfizer mRNA: genetic instruction.","correct":false,"why":"OMVs and VLPs are selected components."},{"text":"Hib conjugate: selected component. MenB OMV: selected component. HPV VLP: genetic instruction. Pfizer mRNA: selected component.","correct":false,"why":"VLPs lack genetic material, and mRNA is the genetic instruction platform."}],"explanation":"Three categories: whole organism (live, inactivated), selected component (toxoid, subunit, VLP, OMV, conjugate), genetic instruction (viral vector, mRNA/DNA)."},{"id":"q38","topic":"T5","difficulty":"hard","type":"incorrect","stem":"Which of the following statements is INCORRECT?","options":[{"text":"mRNA vaccines make host cells synthesize the antigen, eliciting both humoral and cell-mediated responses.","correct":false,"why":"This is correct."},{"text":"Inactivated vaccines usually require adjuvants and multiple booster doses.","correct":false,"why":"This is correct."},{"text":"Outer membrane vesicles stimulate innate immunity while delivering surface antigens.","correct":false,"why":"This is correct."},{"text":"Virus-like particles contain a small viral genome that allows limited replication.","correct":true,"why":"Incorrect statement. VLPs lack nucleic acid genomes and cannot replicate."}],"explanation":"VLPs mimic viral architecture, giving repetitive antigenic patterns, without any viral genome."},{"id":"q39","topic":"T5","difficulty":"hard","type":"scenario","stem":"A capsular polysaccharide vaccine gives weak antibody responses and no immunological memory. Which modification best addresses this, and why?","options":[{"text":"Chemically link it to a protein carrier, converting it to a T-cell dependent antigen that recruits helper T cells and produces memory","correct":true,"why":"This is how conjugate vaccines work."},{"text":"Give repeated doses of the same pure polysaccharide","correct":false,"why":"A T-independent antigen does not generate memory just because it is repeated."},{"text":"Convert it into a live attenuated vaccine","correct":false,"why":"A polysaccharide is not an organism, so it cannot be attenuated."},{"text":"Replace it with preformed immunoglobulins","correct":false,"why":"Passive immunity is temporary and creates no memory."}],"explanation":"Protein carriers turn the T-independent polysaccharide response into a T-dependent one, as in the Hib, pneumococcal and meningococcal conjugate vaccines."},{"id":"q40","topic":"T6","difficulty":"easy","type":"mcq","stem":"Which post-vaccination event is rare, life-threatening and requires immediate treatment such as epinephrine?","options":[{"text":"Anaphylaxis","correct":true,"why":"A severe allergic reaction needing immediate medical intervention."},{"text":"Local injection-site pain","correct":false,"why":"This is an expected, mild reaction."},{"text":"Transient mild fever","correct":false,"why":"This is an expected reaction."},{"text":"Fatigue or headache","correct":false,"why":"These are expected, mild reactions."}],"explanation":"Expected reactions: local pain, transient mild fever, fatigue, headache. Anaphylaxis is a rare severe event."},{"id":"q41","topic":"T6","difficulty":"easy","type":"tf","stem":"If a person feels no side effects after vaccination, the vaccine has failed.","options":[{"text":"True","correct":false,"why":"Absence of side effects does not indicate vaccine failure."},{"text":"False","correct":true,"why":"Correct. The absence of noticeable side effects does not mean the vaccine did not work."}],"explanation":"Reactogenicity varies between individuals. It is not a measure of protection."},{"id":"q42","topic":"T6","difficulty":"medium","type":"scenario","stem":"A child with a mild runny nose and a low-grade cold, and no other signs, arrives for a scheduled vaccine. What is the best approach?","options":[{"text":"Proceed with vaccination, since mild acute illness is not a contraindication","correct":true,"why":"The lecture states that mild illness should not delay vaccination."},{"text":"Postpone until fully recovered","correct":false,"why":"Postponement applies to moderate or severe acute illness."},{"text":"Cancel the vaccine permanently","correct":false,"why":"A mild cold is no reason to withhold it."},{"text":"Give preformed immunoglobulins instead","correct":false,"why":"Passive immunity is temporary and creates no memory. It does not replace vaccination."}],"explanation":"Moderate or severe acute illness: postpone until recovery. Mild illness: vaccinate."},{"id":"q43","topic":"T6","difficulty":"medium","type":"mcq","stem":"According to the Saudi Ministry of Health regulations discussed for the 1447H / 2026 Hajj season, which vaccination must pilgrims show proof of?","options":[{"text":"Quadrivalent meningococcal vaccine (ACWY)","correct":true,"why":"Proof of ACWY vaccination is mandatory."},{"text":"Seasonal influenza vaccine","correct":false,"why":"This is strongly recommended, not mandatory."},{"text":"COVID-19 vaccine","correct":false,"why":"This is strongly recommended, not mandatory."},{"text":"Oral polio vaccine (OPV)","correct":false,"why":"OPV is part of the childhood schedule and not listed as a Hajj requirement."}],"explanation":"Mandatory: proof of quadrivalent meningococcal (ACWY). Strongly recommended: seasonal influenza and COVID-19."},{"id":"q44","topic":"T6","difficulty":"medium","type":"msq","stem":"Which vaccines does the lecture identify as strongly recommended, rather than mandatory, for the 1447H / 2026 Hajj season? (Select all that apply)","options":[{"text":"Seasonal influenza","correct":true,"why":"Strongly recommended under updated MOH directives."},{"text":"COVID-19","correct":true,"why":"Strongly recommended under updated MOH directives."},{"text":"Quadrivalent meningococcal (ACWY)","correct":false,"why":"This is mandatory, not merely recommended."},{"text":"Varicella","correct":false,"why":"It is part of the national childhood schedule and not listed for Hajj."}],"explanation":"Mass gatherings increase pathogen transmission risk, which is why meningococcal proof is required and influenza and COVID-19 vaccination is recommended."},{"id":"q45","topic":"T6","difficulty":"hard","type":"scenario","stem":"A pilgrim presents valid proof of seasonal influenza and COVID-19 vaccination but no meningococcal vaccination. Under the 1447H / 2026 MOH regulations in the lecture, what is the correct assessment?","options":[{"text":"The mandatory requirement is not met: ACWY proof is required, and influenza and COVID-19 vaccination, though strongly recommended, do not substitute","correct":true,"why":"The requirement is specific to quadrivalent meningococcal vaccination."},{"text":"The requirement is met, because influenza and COVID-19 vaccination together replace ACWY","correct":false,"why":"Recommended vaccines do not replace the mandatory one."},{"text":"The requirement is met, because it applies only to domestic pilgrims","correct":false,"why":"It applies to both domestic and international pilgrims."},{"text":"The requirement is not met, but it affects only international pilgrims","correct":false,"why":"Both domestic and international pilgrims must present proof."}],"explanation":"ACWY proof is mandatory for domestic and international pilgrims. Influenza and COVID-19 vaccination are strongly recommended in addition."},{"id":"q46","topic":"T7","difficulty":"easy","type":"mcq","stem":"What is an epitope?","options":[{"text":"The specific localized micro-region of an antigen that interacts directly with an antibody (antigenic determinant)","correct":true,"why":"This is the definition. A single antigen typically has multiple epitopes."},{"text":"The antigen-binding pocket at the tip of the antibody Fab arm","correct":false,"why":"This is the paratope."},{"text":"A low molecular weight, incomplete antigen","correct":false,"why":"This is a hapten."},{"text":"The stem of the antibody that binds Fc receptors","correct":false,"why":"This is the Fc region."}],"explanation":"Epitope = on the antigen. Paratope = on the antibody. They fit together like lock and key."},{"id":"q47","topic":"T7","difficulty":"easy","type":"mcq","stem":"Where is the paratope located?","options":[{"text":"At the hypervariable tip of the antibody Fab arm","correct":true,"why":"The paratope is the antigen-binding pocket shaped by the variable regions."},{"text":"In the Fc stem","correct":false,"why":"The Fc stem mediates effector functions and determines the isotype."},{"text":"In the hinge region","correct":false,"why":"The hinge gives flexibility to the Fab arms."},{"text":"On the J chain","correct":false,"why":"The J chain joins monomers in IgA and IgM."}],"explanation":"Variable regions at the tips of the Y arms shape the paratope."},{"id":"q48","topic":"T7","difficulty":"medium","type":"tf","stem":"A hapten alone is immunogenic.","options":[{"text":"True","correct":false,"why":"Haptens are small and need a carrier protein to be immunogenic."},{"text":"False","correct":true,"why":"Correct. A hapten is non-immunogenic alone and becomes immunogenic only when bound to a large carrier protein."}],"explanation":"Haptens have epitopes but are too small to provoke a response by themselves."},{"id":"q49","topic":"T7","difficulty":"medium","type":"compare","stem":"Which statement correctly distinguishes affinity from avidity?","options":[{"text":"Affinity is the binding strength between one paratope and one epitope. Avidity is the total combined binding strength of the whole antibody across all its binding sites.","correct":true,"why":"This matches the lecture definitions."},{"text":"Affinity is the total strength across all binding sites. Avidity is the strength of a single site.","correct":false,"why":"The definitions are reversed."},{"text":"Both describe the strength of a single paratope-epitope interaction","correct":false,"why":"Avidity accounts for multivalency."},{"text":"Avidity is always weaker than the affinity of any single site","correct":false,"why":"Avidity is significantly greater than any single-site affinity."}],"explanation":"Affinity is one site. Avidity is the whole molecule, and it accounts for multivalency."},{"id":"q50","topic":"T7","difficulty":"medium","type":"scenario","stem":"A patient develops a severe allergic reaction after penicillin, although penicillin on its own is non-immunogenic. Which mechanism best explains this?","options":[{"text":"Penicillin acts as a hapten: it binds host serum proteins, forming a hapten-carrier complex that is immunogenic and triggers anti-penicillin antibodies","correct":true,"why":"This is the lecture's clinical example."},{"text":"Penicillin is a large complete antigen that activates B cells directly","correct":false,"why":"Penicillin is a small molecule, which is why it is a hapten."},{"text":"Penicillin binds the antibody Fc region and activates complement by itself","correct":false,"why":"The response depends on the hapten-carrier complex and antibody production against it."},{"text":"Penicillin acts as a toxoid and stimulates neutralizing antibodies against toxins","correct":false,"why":"Toxoids are inactivated bacterial toxins used in vaccines."}],"explanation":"A small molecule becomes immunogenic once bound to a large carrier protein, leading to antibodies against the hapten."},{"id":"q51","topic":"T7","difficulty":"medium","type":"msq","stem":"Which statements about haptens are correct? (Select all that apply)","options":[{"text":"They have low molecular weight","correct":true,"why":"Their small size is why they are not immunogenic alone."},{"text":"They possess epitopes","correct":true,"why":"They contain antigenic epitopes but cannot provoke a response alone."},{"text":"They become immunogenic when bound to a large carrier protein","correct":true,"why":"The hapten-carrier complex stimulates antibody production."},{"text":"They are strongly immunogenic on their own","correct":false,"why":"They are non-immunogenic alone."}],"explanation":"Hapten = incomplete antigen. Hapten + carrier = immunogenic complex."},{"id":"q52","topic":"T7","difficulty":"hard","type":"application","stem":"An IgM antibody binds each epitope with relatively low affinity, yet agglutinates antigen very effectively. What is the best explanation?","options":[{"text":"Its ten antigen-binding arms give extremely high avidity through multivalency","correct":true,"why":"IgM is a decavalent pentamer. Combined binding is far stronger than any single site."},{"text":"Its Fc region has a higher affinity for antigen than its Fab arms","correct":false,"why":"Antigen binding is the function of the Fab arms (paratopes), not the Fc."},{"text":"It has only one paratope, which binds more tightly than IgG","correct":false,"why":"IgM has ten binding arms, not one."},{"text":"Its pentameric structure lets it cross the placenta","correct":false,"why":"IgG, not IgM, is the isotype that crosses the placenta."}],"explanation":"High avidity compensates for low single-site affinity, enabling powerful agglutination and complement fixation."},{"id":"q53","topic":"T8","difficulty":"easy","type":"mcq","stem":"Which description of the basic immunoglobulin monomer is correct?","options":[{"text":"A Y-shaped glycoprotein made of two identical heavy chains and two identical light chains linked by disulfide bonds","correct":true,"why":"This is the basic antibody structure."},{"text":"A single linear polypeptide with one antigen-binding site","correct":false,"why":"Antibodies have two Fab arms and four chains."},{"text":"Two different heavy chains and two different light chains","correct":false,"why":"The two heavy chains are identical, and so are the two light chains."},{"text":"Four identical light chains arranged in a ring","correct":false,"why":"Antibodies have two heavy and two light chains."}],"explanation":"Each monomer has two heavy and two light chains joined by disulfide bonds, forming two Fab arms and an Fc stem."},{"id":"q54","topic":"T8","difficulty":"easy","type":"mcq","stem":"Which immunoglobulin isotype is the only one that can cross the human placenta?","options":[{"text":"IgG","correct":true,"why":"IgG confers natural passive immunity to the fetus."},{"text":"IgA","correct":false,"why":"IgA dominates mucosal secretions."},{"text":"IgM","correct":false,"why":"IgM is a large pentamer and the first antibody produced in a primary response."},{"text":"IgE","correct":false,"why":"IgE binds mast cells and basophils and mediates allergic reactions."}],"explanation":"IgG is the most abundant serum immunoglobulin and the only isotype that crosses the placenta."},{"id":"q55","topic":"T8","difficulty":"easy","type":"mcq","stem":"Which isotype dominates mucosal secretions such as saliva, tears and colostrum?","options":[{"text":"IgA","correct":true,"why":"Dimeric IgA (joined by a J chain) prevents pathogen adherence at mucosal surfaces."},{"text":"IgG","correct":false,"why":"IgG is the main serum immunoglobulin."},{"text":"IgD","correct":false,"why":"IgD is a membrane-bound receptor on naive B lymphocytes."},{"text":"IgM","correct":false,"why":"IgM is the primary antibody of initial exposure."}],"explanation":"IgA: monomer in serum, J chain-linked dimer in secretions."},{"id":"q56","topic":"T8","difficulty":"medium","type":"mcq","stem":"Which isotype binds high-affinity Fc receptors on mast cells and basophils and mediates type I hypersensitivity and defense against parasites?","options":[{"text":"IgE","correct":true,"why":"IgE is the monomeric isotype of allergic reactions and parasite defense."},{"text":"IgG","correct":false,"why":"IgG neutralizes toxins, opsonizes and activates complement."},{"text":"IgA","correct":false,"why":"IgA protects mucosal surfaces."},{"text":"IgM","correct":false,"why":"IgM is the first antibody in a primary response, with high avidity."}],"explanation":"IgE links Fc receptors on mast cells and basophils to allergic responses."},{"id":"q57","topic":"T8","difficulty":"medium","type":"compare","stem":"Which statement correctly contrasts the Fab and Fc fragments?","options":[{"text":"Fab (arm tips) contains the paratope and binds antigen. Fc (stem) determines the isotype, binds Fc receptors and activates complement.","correct":true,"why":"This matches the lecture."},{"text":"Fab determines the isotype, and Fc binds antigen","correct":false,"why":"The roles are reversed."},{"text":"Both bind antigen, but only Fab activates complement","correct":false,"why":"Antigen binding is the role of Fab. Complement activation is a function of Fc."},{"text":"Fc contains the variable regions that shape the paratope","correct":false,"why":"Variable regions sit at the arm tips, in the Fab."}],"explanation":"Fab = antigen binding (two arms per monomer). Fc = effector functions and isotype."},{"id":"q58","topic":"T8","difficulty":"medium","type":"msq","stem":"Which statements about IgM are correct? (Select all that apply)","options":[{"text":"It is a pentamer of five monomeric units","correct":true,"why":"This is its structure."},{"text":"Its units are joined by a J chain","correct":true,"why":"The J chain joins the pentamer."},{"text":"It has 10 Fab binding arms","correct":true,"why":"It is decavalent."},{"text":"It is the first antibody produced in a primary response","correct":true,"why":"IgM is the primary antibody of initial exposure."},{"text":"It is the only isotype that crosses the placenta","correct":false,"why":"That is IgG."}],"explanation":"IgM: pentamer, J chain, ten arms, very high avidity, first responder."},{"id":"q59","topic":"T8","difficulty":"medium","type":"mechanism","stem":"What is the functional role of the hinge region?","options":[{"text":"It is a flexible stretch that lets the two Fab arms swing and flex to bind epitopes spaced at different distances","correct":true,"why":"This is the hinge's role."},{"text":"It forms the paratope that binds the epitope","correct":false,"why":"The paratope is at the variable tip of each Fab arm."},{"text":"It determines the isotype through its constant heavy-chain sequence","correct":false,"why":"The Fc region determines the isotype."},{"text":"It joins monomers into dimers and pentamers","correct":false,"why":"The J chain does that in IgA and IgM."}],"explanation":"Flexibility lets the antibody bind two epitopes at varying spacing."},{"id":"q60","topic":"T8","difficulty":"hard","type":"incorrect","stem":"Which of the following statements about immunoglobulin structure and function is INCORRECT?","options":[{"text":"Serum IgA is a monomer, whereas secretory IgA is a J chain-linked dimer.","correct":false,"why":"This is correct."},{"text":"IgD functions as a membrane-bound antigen receptor on naive B lymphocytes.","correct":false,"why":"This is correct."},{"text":"Monomeric IgG has two Fab binding arms.","correct":false,"why":"This is correct."},{"text":"The Fc region determines antigen specificity.","correct":true,"why":"Incorrect statement. Variable regions at the Fab tips shape the paratope and determine specificity. The Fc determines the isotype and effector functions."}],"explanation":"Variable region sequence variation drives antigen specificity. The constant heavy chain governs isotype and downstream effector functions."}]};</script>
<script>
(function(){
'use strict';
/* ───────────── helpers ───────────── */
const $=(s,r=document)=>r.querySelector(s);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const LET='ABCDEFGH';
const TYPE={mcq:'Single best answer',msq:'Multiple select',tf:'True / False',scenario:'Clinical scenario',application:'Application',compare:'Compare & differentiate',mechanism:'Mechanism & sequence',incorrect:'Identify the incorrect statement'};
const DIFF={easy:'Easy',medium:'Medium',hard:'Hard'};
const rnd=n=>Math.floor(Math.random()*n);
function shuffle(a){for(let i=a.length-1;i>0;i--){const j=rnd(i+1);[a[i],a[j]]=[a[j],a[i]]}return a}
function lsGet(k,d){try{const v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return d}}
function lsSet(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}
const fmt=ms=>{const s=Math.max(0,Math.floor(ms/1000));const h=Math.floor(s/3600),m=Math.floor(s%3600/60),x=s%60;return(h?h+':'+String(m).padStart(2,'0'):m)+':'+String(x).padStart(2,'0')};
const reduceMotion=()=>window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches;
const IC={
 check:'<svg class="ic" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><path d="m5 12.5 4.5 4.5L19 7.5"/></svg>',
 x:'<svg class="ic" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"><path d="m6 6 12 12M18 6 6 18"/></svg>',
 flag:'<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 21V4M5 4h11l-2 4 2 4H5"/></svg>',
 spk:'<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 5 6 9H3v6h3l5 4z"/><path d="M15.5 8.5a5 5 0 0 1 0 7M18.5 5.5a9 9 0 0 1 0 13"/></svg>',
 spark:'<svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2l2.2 6.3L21 10l-6.8 1.7L12 18l-2.2-6.3L3 10l6.8-1.7zM19 15l.9 2.1L22 18l-2.1.9L19 21l-.9-2.1L16 18l2.1-.9z"/></svg>',
 heart:'<svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M12 21s-8-5.2-8-11a4.5 4.5 0 0 1 8-2.8A4.5 4.5 0 0 1 20 10c0 5.8-8 11-8 11z"/></svg>',
 star:'<svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="m12 2 2.9 6.3 6.9.8-5.1 4.7 1.4 6.8L12 17.3 5.9 20.6l1.4-6.8L2.2 9.1l6.9-.8z"/></svg>',
 flame:'<svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c1 4-3 5.5-3 9.5a3 3 0 0 0 6 0c0-1-.5-1.8-1-2.5 3 1.5 5 4.5 5 7.5a7 7 0 0 1-14 0C5 10 12 8 12 2z"/></svg>',
 trophy:'<svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M7 3h10v4a5 5 0 0 1-10 0zM4 4h3v3a3 3 0 0 1-3-3zm16 0h-3v3a3 3 0 0 0 3-3zM11 13h2v4h3v3H8v-3h3z"/></svg>',
 flagc:'<svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M5 3h2v18H5zM8 4h11l-2.5 4L19 12H8z"/></svg>'
};

/* ───────────── state ───────────── */
let DATA=null,view='home',quiz=null,bonus=null,timerId=null,greetId=null,lastCheer=null,pendingYes=null;
const cfg={mode:'practice',diffs:new Set(['easy','medium','hard']),topics:new Set(),timer:true,shuffleQ:true,shuffleO:true};
const vp=Object.assign({on:true,vol:1,rate:1,sfx:true,miss:true,en:'',ar:''},lsGet('immuno.voice',{}));
const collection=new Set(lsGet('immuno.badges',[]));
const app=$('#app');

/* ───────────── personal cheer content ───────────── */
const NAMES=['Future Doctor Aryam','Dr. Ary','Future Oncologist','Research Scientist Aryam','Future Professor','Scientist Ari'];
const pickName=()=>NAMES[rnd(NAMES.length)];
const CORRECT=[
 {t:"THAT'S MY GIRL!! YOU GOT IT!",l:'en'},{t:'يا شطورة يا دكتورة المستقبل!',l:'ar'},{t:'Look at you, future oncologist!',l:'en'},
 {t:'EXCUSE ME?! THAT WAS PERFECT!',l:'en'},{t:"You're literally becoming the doctor you dream of!",l:'en'},{t:'يا عالمة، مين قدك؟!',l:'ar'},
 {t:'BRILLIANT, ARY! Your brain is working beautifully!',l:'en'},{t:'Future Professor Aryam, I see you!',l:'en'},
 {t:"That's my researcher! Precision matters, and you nailed it!",l:'en'},{t:'YOU ARE THE GREATEST DOCTOR IN THE MAKING!',l:'en'},
 {t:"Hey, researcher scientist oncologist Ari, what's up?!",l:'en'},{t:"Another correct answer? GIRL, YOU'RE ON FIRE!",l:'en'},
 {t:'فخورة فيك، كمّلي يا بطلة!',l:'ar'},
 {t:'Precision like that is how breakthroughs begin, Dr. Ary!',l:'en'},{t:'ما شاء الله عليكِ، إجابة ممتازة يا دكتورة!',l:'ar'}
];
const MISS=[
 {t:"It's okay, future doctor. That's how we learn!",l:'en'},{t:"Not this time, but we'll get it next time!",l:'en'},
 {t:'ولا يهمك يا دكتورة، الغلط هنا أحسن من الغلط في الاختبار!',l:'ar'},{t:"Come on, scientist! Let's understand WHY.",l:'en'},
 {t:"One mistake doesn't define your intelligence.",l:'en'},{t:'You are learning, not failing.',l:'en'},
 {t:'كل خطأ خطوة أقرب للإتقان، كمّلي يا بطلة!',l:'ar'}
];
const MS={
 first:{t:"FIRST WIN! Let's go!",l:'en',badge:'first'},
 five:{t:'FIVE IN A ROW?! FUTURE DOCTOR ENERGY!',l:'en',badge:'five'},
 ten:{t:"TEN?! ARYAM, YOU'RE UNSTOPPABLE!",l:'en',badge:'ten'},
 perfect:{t:"PERFECT SCORE! THAT'S MY FUTURE ONCOLOGIST!",l:'en',badge:'perfect'},
 done:{t:'You showed up, you learned, and you conquered it!',l:'en',badge:'done'}
};
const BADGES={first:['First Win','star'],five:['5 in a Row','flame'],ten:['10 in a Row','flame'],perfect:['Perfect Score','trophy'],done:['Quiz Complete','flagc']};
function makeBag(arr){let bag=[],last=-1;return()=>{if(!bag.length){bag=shuffle(arr.map((_,i)=>i));if(bag.length>1&&bag[bag.length-1]===last){[bag[0],bag[bag.length-1]]=[bag[bag.length-1],bag[0]]}}const i=bag.pop();last=i;return arr[i]}}
const nextCorrect=makeBag(CORRECT),nextMiss=makeBag(MISS);
function tod(){const h=new Date().getHours();return h<12?'morning':h<18?'afternoon':'evening'}
function greetings(){return[
 {t:'Hey, future oncologist! Ready to make your brain stronger today?',l:'en'},
 {t:`Good ${tod()}, Dr. Ary! Your future patients are counting on the knowledge you're building today.`,l:'en'},
 {t:"Welcome back, researcher! Let's turn today's lecture into tomorrow's expertise.",l:'en'},
 {t:'أهلاً يا دكتورة المستقبل! جاهزة نتعلّم شيئاً جديداً اليوم؟',l:'ar'},
 {t:'Scientist Ari is in the building. Immunology, you have been warned!',l:'en'}
]}
let greetList=greetings(),greetIdx=rnd(greetList.length);

/* ───────────── speech ───────────── */
const SYN=('speechSynthesis' in window)&&('SpeechSynthesisUtterance' in window);
let VOICES=[];
function loadVoices(){if(!SYN)return;try{VOICES=speechSynthesis.getVoices()||[]}catch(e){VOICES=[]}}
loadVoices();
(function poll(n){if(!SYN||VOICES.length||n>24)return;setTimeout(()=>{loadVoices();if(!VOICES.length)poll(n+1);else{const p=$('#vpanel');if(p&&!p.hidden)renderVP()}},500)})(0);
const FRAMED=(function(){try{return window.top!==window.self}catch(e){return true}})();
if(SYN&&speechSynthesis.addEventListener){speechSynthesis.addEventListener('voiceschanged',()=>{loadVoices();if(!$('#vpanel').hidden)renderVP()})}
const FEM=/\b(female|woman|samantha|karen|moira|tessa|serena|allison|ava|susan|zira|aria|jenny|libby|sonia|hazel|victoria|fiona|kate|joanna|salli|ivy|kendra|kimberly|emma|amy|laila|mariam|zariyah|hoda|salma|amira|noura)\b/i;
const MALE=/\b(male|daniel|alex|fred|david|mark|george|tarik|majed|maged|ahmed|guy|ryan|eric|thomas|oliver)\b/i;
function langVoices(l){return VOICES.filter(v=>(v.lang||'').toLowerCase().replace('_','-').startsWith(l))}
function pickVoice(l){
  const list=langVoices(l);if(!list.length)return null;
  const chosen=l==='ar'?vp.ar:vp.en;
  if(chosen){const f=list.find(v=>v.name===chosen);if(f)return f}
  let best=null,bs=-99;
  list.forEach(v=>{let s=0;const n=v.name||'',lg=(v.lang||'').toLowerCase().replace('_','-');
    if(l==='en'){if(lg==='en-us')s+=3;else if(lg==='en-gb')s+=2;else if(lg==='en-au'||lg==='en-ca')s+=1}
    if(FEM.test(n))s+=6;if(MALE.test(n)&&!/\bfemale\b/i.test(n))s-=6;
    if(/enhanced|premium|natural|neural|google/i.test(n))s+=2;if(v.localService)s+=1;
    if(s>bs){bs=s;best=v}});
  return best;
}
function spoken(t){return t.replace(/[A-Z]{2,}/g,w=>w[0]+w.slice(1).toLowerCase()).replace(/\bAry\b/g,'Ari')}
function canSpeak(l){return SYN&&vp.on&&(l!=='ar'||!!pickVoice('ar'))}
function stopSpeech(){if(SYN){try{speechSynthesis.cancel()}catch(e){}}}
function speak(text,l,force){
  if(!SYN||(!vp.on&&!force))return false;
  const v=pickVoice(l);if(l==='ar'&&!v)return false;
  const go=()=>{try{
    const u=new SpeechSynthesisUtterance(spoken(text));
    if(v){u.voice=v;u.lang=v.lang}else u.lang=l==='ar'?'ar-SA':'en-US';
    u.volume=vp.vol;u.rate=vp.rate;u.pitch=l==='ar'?1.05:1.15;
    let started=false;
    u.onstart=()=>{started=true;SPEECH.ok=true;SPEECH.err=''};
    u.onerror=ev=>{const er=(ev&&ev.error)||'unknown';if(er==='canceled'||er==='interrupted')return;SPEECH.err=er;speechWarn('The browser blocked the voice ('+er+'). Tap “Start audio / test voice” in Voice & cheers.')};
    window.__immunoUtter=u; /* keep a reference so the browser does not discard it mid-speech */
    try{speechSynthesis.resume()}catch(e){}
    speechSynthesis.speak(u);
    setTimeout(()=>{if(!started&&!SPEECH.err){SPEECH.err='silent';speechWarn('No sound came out. Check the device volume and silent switch, then tap “Start audio / test voice”. If it stays silent, open this page in its own browser tab.')}},2800);
  }catch(e){SPEECH.err=String(e&&e.name||e);speechWarn('Voice could not start ('+SPEECH.err+').')}};
  try{if(speechSynthesis.speaking||speechSynthesis.pending){speechSynthesis.cancel();setTimeout(go,60)}else go()}catch(e){}
  return true;
}
const SPEECH={ok:false,err:'',last:0};
function speechWarn(msg){const now=Date.now();if(now-SPEECH.last<8000)return;SPEECH.last=now;toast('<span>'+esc(msg)+'</span>');if(!$('#vpanel').hidden)renderVP()}
/* ───────────── sound effects ───────────── */
let AC=null;
function ac(){if(!AC){try{AC=new(window.AudioContext||window.webkitAudioContext)()}catch(e){AC=null}}if(AC&&AC.state==='suspended')AC.resume();return AC}
function tone(f,t0,d,type,g){const c=ac();if(!c)return;const o=c.createOscillator(),n=c.createGain();o.type=type||'sine';o.frequency.value=f;
  const vol=(g||.12)*Math.max(.15,vp.vol);n.gain.setValueAtTime(0.0001,c.currentTime+t0);n.gain.exponentialRampToValueAtTime(vol,c.currentTime+t0+.02);n.gain.exponentialRampToValueAtTime(0.0001,c.currentTime+t0+d);
  o.connect(n);n.connect(c.destination);o.start(c.currentTime+t0);o.stop(c.currentTime+t0+d+.05)}
function sfx(k){if(!vp.sfx)return;
  if(k==='ok'){tone(659,0,.14,'sine');tone(880,.1,.22,'sine')}
  else if(k==='miss'){tone(392,0,.22,'triangle',.07);tone(349,.16,.3,'triangle',.06)}
  else if(k==='win'){[523,659,784,1046].forEach((f,i)=>tone(f,i*.11,.28,'sine',.12))}
  else if(k==='badge'){tone(784,0,.12,'triangle');tone(988,.1,.12,'triangle');tone(1319,.2,.3,'triangle')}}
/* ───────────── confetti ───────────── */
let parts=[],raf=0;
function confetti(n){
  if(reduceMotion())return;const cv=$('#confetti'),cx=cv.getContext('2d');if(!cx)return;
  const dpr=window.devicePixelRatio||1;cv.width=innerWidth*dpr;cv.height=innerHeight*dpr;cx.setTransform(dpr,0,0,dpr,0,0);
  const cols=['#0B8E9B','#2DB4C1','#E3A72F','#F26B8A','#7B61FF','#52C78E','#12305A'];
  for(let i=0;i<n;i++)parts.push({x:innerWidth/2+(Math.random()-.5)*innerWidth*.5,y:innerHeight*.35,vx:(Math.random()-.5)*11,vy:-Math.random()*11-3,g:.28+Math.random()*.12,s:5+Math.random()*7,r:Math.random()*6,vr:(Math.random()-.5)*.35,c:cols[rnd(cols.length)],l:1});
  if(!raf)raf=requestAnimationFrame(frame);
  function frame(){cx.clearRect(0,0,innerWidth,innerHeight);parts=parts.filter(p=>p.y<innerHeight+30&&p.l>0);
    parts.forEach(p=>{p.vy+=p.g;p.x+=p.vx;p.y+=p.vy;p.vx*=.992;p.r+=p.vr;p.l-=.0035;cx.save();cx.globalAlpha=Math.max(0,Math.min(1,p.l*1.6));cx.translate(p.x,p.y);cx.rotate(p.r);cx.fillStyle=p.c;cx.fillRect(-p.s/2,-p.s/3,p.s,p.s*.6);cx.restore()});
    if(parts.length)raf=requestAnimationFrame(frame);else{raf=0;cx.clearRect(0,0,innerWidth,innerHeight)}}
}
function toast(html){const w=document.createElement('div');w.className='toast';w.innerHTML=html;$('#toasts').appendChild(w);setTimeout(()=>{w.style.opacity='0';w.style.transition='opacity .3s';setTimeout(()=>w.remove(),320)},3600)}
function award(id,quiet){
  if(!quiz||quiz.badges.has(id))return;quiz.badges.add(id);collection.add(id);lsSet('immuno.badges',[...collection]);
  toast(IC[BADGES[id][1]]+'<span>Badge unlocked: '+esc(BADGES[id][0])+'</span>');if(!quiet)sfx('badge');
}
function cheerCard(c,kind){
  const icon=kind==='miss'?IC.heart:IC.spark;
  return `<div class="cheer ${kind||''}" role="status"><span class="ci" aria-hidden="true">${icon}</span>
  <p class="ct" lang="${c.l}" ${c.l==='ar'?'dir="rtl"':''}>${esc(c.t)}</p>
  <button class="iconbtn" data-act="replay" aria-label="Replay voice message" title="Replay voice">${IC.spk}</button></div>`;
}
function say(c,kind){lastCheer=c;return speak(c.t,c.l)}

/* ───────────── pool / quiz ───────────── */
const getPool=()=>DATA.questions.filter(q=>cfg.diffs.has(q.difficulty)&&cfg.topics.has(q.topic));
const topicName=id=>DATA.topics.find(t=>t.id===id).name;
const topicShort=id=>DATA.topics.find(t=>t.id===id).short;
const correctIdx=q=>q.options.map((o,i)=>o.correct?i:-1).filter(i=>i>=0);
function startQuiz(qs){
  stopSpeech();
  const list=cfg.shuffleQ?shuffle(qs.slice()):qs.slice();
  quiz={base:qs.slice(),qs:list,idx:0,answers:{},submitted:{},flags:{},order:{},cheers:{},mode:cfg.mode,t0:Date.now(),end:null,
    streak:0,maxStreak:0,firstWin:false,badges:new Set(),done:false,resFilter:'wrong',finalCheer:null,navOpen:false,timerHidden:!cfg.timer};
  list.forEach(q=>{const idx=q.options.map((_,i)=>i);quiz.order[q.id]=(q.type==='tf'||!cfg.shuffleO)?idx:shuffle(idx)});
  view='quiz';render();window.scrollTo(0,0);startTimer();
}
const cur=()=>quiz.qs[quiz.idx];
const selOf=q=>quiz.answers[q.id]||[];
function grade(q){const s=selOf(q);if(!s.length)return'blank';const c=correctIdx(q);return(s.length===c.length&&c.every(i=>s.includes(i)))?'correct':'wrong'}
function startTimer(){clearInterval(timerId);timerId=setInterval(()=>{const el=$('#timer');if(el&&quiz&&!quiz.done&&!quiz.timerHidden)el.textContent=fmt(Date.now()-quiz.t0)},1000)}

/* ───────────── render dispatcher ───────────── */
function render(){
  clearInterval(greetId);
  if(!DATA)return;
  if(view==='home')renderHome();else if(view==='quiz')renderQuizShell();else renderResults();
  refreshVoiceDot();
}

/* ───────────── HOME ───────────── */
function renderHome(){
  const qs=DATA.questions,pool=getPool();
  const topicRows=DATA.topics.map(t=>{const n=qs.filter(q=>q.topic===t.id).length,on=cfg.topics.has(t.id);
    return `<button class="trow" data-act="topic" data-id="${t.id}" aria-pressed="${on}"><span class="cbx" aria-hidden="true">${on?'<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="m5 12.5 4.5 4.5L19 7.5"/></svg>':''}</span>
    <span><span class="tn">${esc(t.name)}</span><span class="tbar" style="display:block"><i style="display:block;width:${Math.round(n/qs.length*100*3)}%;max-width:100%"></i></span></span><span class="tc">${n} Qs</span></button>`}).join('');
  const dcount=d=>qs.filter(q=>q.difficulty===d&&cfg.topics.has(q.topic)).length;
  const g=greetList[greetIdx];
  app.innerHTML=`<div class="home">
  <section aria-label="Welcome">
    <div class="cheer" id="greetcard"><span class="ci" aria-hidden="true">${IC.spark}</span>
      <p class="ct" id="greet" lang="${g.l}" ${g.l==='ar'?'dir="rtl"':''}>${esc(g.t)}</p>
      <button class="iconbtn" data-act="greet-hear" aria-label="Hear the greeting aloud" title="Hear it">${IC.spk}</button></div>
    <div class="hint" style="margin-top:8px;display:flex;gap:10px;flex-wrap:wrap;align-items:center">
      ${SYN?`<button class="btn teal sm" data-act="voice-enable">${vp.on?'Voice is on. Tap to test':'Enable voice'}</button>${FRAMED?'<span>Tip: if you hear nothing, open this page in its own browser tab.</span>':''}`:'<span>Voice is not supported in this browser or frame, so cheers will appear as text. Try opening the page in its own Safari or Chrome tab.</span>'}
      <button class="btn ghost sm" data-act="greet-next">Another greeting</button>
    </div>
  </section>
  <div class="homegrid">
    <div style="display:grid;gap:18px">
      <section class="card hero">
        <p class="eyebrow">Lecture question bank</p>
        <h1>${esc(DATA.lecture.title)}</h1>
        <p class="lead">Exam-style practice built only from your lecture study guide: definitions, mechanisms, comparisons and clinical reasoning, with a reason given for every answer option.</p>
        <div class="facts">
          <div class="fact"><b>${qs.length}</b><span>questions</span></div>
          <div class="fact"><b>${DATA.topics.length}</b><span>lecture topics</span></div>
          <div class="fact"><b>8</b><span>question formats</span></div>
        </div>
      </section>
      <section class="card coverage"><h2>Topic coverage</h2>
        <div role="group" aria-label="Topics to include">${topicRows}</div>
        <div class="startrow" style="margin-top:12px"><button class="btn sm" data-act="topics-all">Select all topics</button><span class="hint">Tap a topic to include or exclude it.</span></div>
      </section>
    </div>
    <section class="card setup"><h2>Set up your session</h2>
      <div class="fld"><span class="lbl">Mode</span>
        <div class="seg">
          <button class="segb" data-act="mode" data-v="practice" aria-pressed="${cfg.mode==='practice'}"><b>Practice</b><span>Check each answer and see the explanation straight away.</span></button>
          <button class="segb" data-act="mode" data-v="exam" aria-pressed="${cfg.mode==='exam'}"><b>Exam</b><span>No answers shown until you submit. Full review at the end.</span></button>
        </div></div>
      <div class="fld"><span class="lbl">Difficulty</span>
        <div class="chips">${['easy','medium','hard'].map(d=>`<button class="chip" data-act="diff" data-v="${d}" aria-pressed="${cfg.diffs.has(d)}">${DIFF[d]} · ${dcount(d)}</button>`).join('')}</div></div>
      <div class="fld" style="margin-top:12px">
        <div class="sw"><span class="sl">Show timer<small>Turn off for a relaxed session</small></span><button class="tog" role="switch" aria-checked="${cfg.timer}" aria-label="Show timer" data-act="cfg" data-v="timer"></button></div>
        <div class="sw"><span class="sl">Shuffle questions</span><button class="tog" role="switch" aria-checked="${cfg.shuffleQ}" aria-label="Shuffle questions" data-act="cfg" data-v="shuffleQ"></button></div>
        <div class="sw"><span class="sl">Shuffle answer options</span><button class="tog" role="switch" aria-checked="${cfg.shuffleO}" aria-label="Shuffle answer options" data-act="cfg" data-v="shuffleO"></button></div>
      </div>
      <div class="startrow"><button class="btn primary" data-act="start" ${pool.length?'':'disabled'}>Start quiz · ${pool.length} question${pool.length===1?'':'s'}</button></div>
      ${pool.length?'':'<p class="hint" style="margin-top:8px">Choose at least one topic and one difficulty.</p>'}
      <p class="hint" style="margin-top:12px">Multiple-select questions are scored all-or-nothing.</p>
    </section>
  </div></div>`;
  greetId=setInterval(()=>{if(view!=='home')return;greetIdx=(greetIdx+1)%greetList.length;const el=$('#greet');if(el){const g2=greetList[greetIdx];el.textContent=g2.t;el.lang=g2.l;el.dir=g2.l==='ar'?'rtl':'auto'}},14000);
}

/* ───────────── QUIZ ───────────── */
function renderQuizShell(){
  app.innerHTML=`<div class="qbar">
    <button class="btn sm" data-act="quit" aria-label="Exit quiz">Exit</button>
    <div class="qprog"><div class="row"><span id="pcount"></span><span id="pans" class="mini"></span></div><div class="bar" role="progressbar" aria-label="Answered"><i id="pbar" style="width:0"></i></div></div>
    <div class="qtools"><span class="pill" id="modepill"></span>
      <button class="tbtn timer" id="timerbtn" data-act="timer-toggle" aria-label="Show or hide timer"><span id="timer">${quiz.timerHidden?'Show timer':fmt(Date.now()-quiz.t0)}</span></button>
      <button class="btn sm navbtn" data-act="nav-open">Questions</button></div></div>
    <div class="qgrid"><section id="qcard" class="card qcard"></section><aside id="qnav" class="card qnav" aria-label="Question navigation"></aside></div>`;
  updateQuiz(false);
}
function optsHTML(q,st,pre,fb){
  const multi=q.type==='msq';
  return `<div class="opts" role="${multi?'group':'radiogroup'}" aria-label="Answer options">`+st.order.map((oi,pos)=>{
    const o=q.options[oi],picked=st.sel.includes(oi);let cls='opt'+(multi?' msq':''),ic='';
    if(fb){if(o.correct){cls+=' correct';ic=IC.check}else if(picked){cls+=' wrong';ic=IC.x}}
    return `<button class="${cls}" data-act="${pre}opt" data-oi="${oi}" aria-pressed="${picked}" ${fb||st.locked?'disabled':''}>
    <span class="mk">${LET[pos]}</span><span class="ot">${esc(o.text)}</span><span>${ic}</span></button>`}).join('')+'</div>';
}
function fbHTML(q,st){
  const ok=st.result==='correct',cs=correctIdx(q);
  const ans=st.order.filter(i=>cs.includes(i)).map(i=>`<b>${LET[st.order.indexOf(i)]}.</b> ${esc(q.options[i].text)}`).join('<br>');
  const why=st.order.map(oi=>{const o=q.options[oi],p=st.sel.includes(oi);
    return `<li><span class="${o.correct?'y':'n'}">${o.correct?IC.check.replace('width="24" height="24"','width="20" height="20"'):IC.x.replace('width="24" height="24"','width="20" height="20"')}</span><span><b>${LET[st.order.indexOf(oi)]}. ${o.correct?'Correct':'Incorrect'}${p?' (your choice)':''}</b>${esc(o.why)}</span></li>`}).join('');
  return `<div class="verdict ${ok?'ok':'bad'}">${ok?IC.check.replace('width="24" height="24"','width="22" height="22"'):IC.x.replace('width="24" height="24"','width="22" height="22"')}<span>${ok?'Correct':st.result==='blank'?'Not answered':'Incorrect'}${q.type==='msq'&&st.result==='wrong'?'. All correct options must be selected and no others.':''}</span></div>
  <div class="fbsec"><h3>${cs.length>1?'Correct answers':'Correct answer'}</h3><div>${ans}</div></div>
  <div class="fbsec"><h3>Explanation</h3><div>${esc(q.explanation)}</div></div>
  <div class="fbsec"><h3>Why each option is right or wrong</h3><ul class="why">${why}</ul></div>
  <div class="fbsec"><h3>Lecture topic</h3><div>${esc(topicName(q.topic))}</div></div>`;
}
function stOf(q){const sel=selOf(q);const done=!!quiz.submitted[q.id];return{order:quiz.order[q.id],sel,locked:quiz.mode==='practice'&&done,result:grade(q)}}
function cardHTML(){
  const q=cur(),st=stOf(q),fb=quiz.mode==='practice'&&quiz.submitted[q.id];
  const flagged=!!quiz.flags[q.id],last=quiz.idx===quiz.qs.length-1;
  const ch=quiz.cheers[q.id];
  const needSel=q.type==='msq'?'Select all that apply':'Select one answer';
  return `<div class="qmeta"><span class="qnum">Question ${quiz.idx+1} of ${quiz.qs.length}</span><span class="pill ${q.difficulty}">${DIFF[q.difficulty]}</span><span class="pill">${TYPE[q.type]}</span><span class="pill topic">${esc(topicShort(q.topic))}</span></div>
  <h2 class="stem">${esc(q.stem)}</h2><p class="sel-hint">${needSel}</p>
  ${optsHTML(q,st,'',fb)}
  <div class="actions">
    <button class="btn" data-act="prev" ${quiz.idx===0?'disabled':''}>Previous</button>
    <button class="btn" data-act="flag" aria-pressed="${flagged}" style="${flagged?'border-color:var(--gold);background:var(--warn-soft)':''}">${IC.flag}<span>${flagged?'Flagged':'Flag for review'}</span></button>
    <span class="grow"></span>
    ${quiz.mode==='practice'&&!fb?`<button class="btn primary" data-act="submit" ${st.sel.length?'':'disabled'}>Submit answer</button>`:''}
    ${last?`<button class="btn ${fb||quiz.mode==='exam'?'primary':''}" data-act="finish">${quiz.mode==='exam'?'Review &amp; submit exam':'Finish quiz'}</button>`:`<button class="btn ${fb||quiz.mode==='exam'?'primary':''}" data-act="next">Next</button>`}
  </div>
  ${fb?`<div class="fb">${ch?cheerCard(ch.c,ch.kind):''}${fbHTML(q,st)}${st.result!=='correct'?`<div><button class="btn teal" data-act="similar">Try a similar question</button> <span class="hint">Not scored.</span></div>`:''}</div>`:''}`;
}
function navHTML(){
  const n=quiz.qs.length,ans=quiz.qs.filter(q=>selOf(q).length).length,fl=Object.values(quiz.flags).filter(Boolean).length;
  const btns=quiz.qs.map((q,i)=>{let c='nb';const has=selOf(q).length>0;
    if(quiz.mode==='practice'&&quiz.submitted[q.id])c+=grade(q)==='correct'?' ok':' bad';else if(has)c+=' ans';
    if(i===quiz.idx)c+=' cur';if(quiz.flags[q.id])c+=' flag';
    return `<button class="${c}" data-act="goto" data-i="${i}" aria-label="Question ${i+1}${has?', answered':''}${quiz.flags[q.id]?', flagged':''}" ${i===quiz.idx?'aria-current="true"':''}>${i+1}</button>`}).join('');
  return `<h2>Question map</h2><div class="ngrid">${btns}</div>
  <div class="legend"><span><i style="background:var(--teal-soft);border-color:var(--teal)"></i>Answered</span>${quiz.mode==='practice'?'<span><i style="background:var(--ok-soft);border-color:var(--ok)"></i>Correct</span><span><i style="background:var(--bad-soft);border-color:var(--bad)"></i>Incorrect</span>':''}<span><i style="background:var(--gold);border-color:var(--gold);border-radius:50%"></i>Flagged</span></div>
  <div class="navstat"><span>${ans}/${n} answered</span><span>${fl} flagged</span></div>
  <div style="margin-top:14px;display:grid;gap:8px"><button class="btn primary" data-act="finish">${quiz.mode==='exam'?'Submit exam':'Finish quiz'}</button><button class="btn sm navbtn" data-act="nav-close">Close</button></div>`;
}
function updateQuiz(scroll){
  if(view!=='quiz')return;
  $('#qcard').innerHTML=cardHTML();
  const nav=$('#qnav');nav.innerHTML=navHTML();nav.classList.toggle('open',quiz.navOpen);$('#backdrop').classList.toggle('open',quiz.navOpen);
  const n=quiz.qs.length,ans=quiz.qs.filter(q=>selOf(q).length).length;
  $('#pcount').textContent='Question '+(quiz.idx+1)+' of '+n;$('#pans').textContent=ans+' answered';
  $('#pbar').style.width=(ans/n*100)+'%';
  $('#modepill').textContent=quiz.mode==='exam'?'Exam mode':'Practice mode';
  if(scroll)window.scrollTo({top:0,behavior:reduceMotion()?'auto':'smooth'});
}
function goto(i){if(i<0||i>=quiz.qs.length)return;stopSpeech();quiz.idx=i;quiz.navOpen=false;updateQuiz(true)}

/* correct / miss handling in practice mode */
function onSubmit(){
  const q=cur();if(!selOf(q).length||quiz.submitted[q.id])return;
  quiz.submitted[q.id]=true;const r=grade(q);let c,kind;
  if(r==='correct'){
    quiz.streak++;quiz.maxStreak=Math.max(quiz.maxStreak,quiz.streak);let ms=null;
    if(quiz.streak===10)ms=MS.ten;else if(quiz.streak===5)ms=MS.five;else if(!quiz.firstWin)ms=MS.first;
    quiz.firstWin=true;
    if(ms){c=ms;kind='big';award(ms.badge);confetti(ms===MS.first?90:170);sfx('win')}
    else{c=nextCorrect();kind='';sfx('ok');confetti(26)}
  }else{quiz.streak=0;c=nextMiss();kind='miss';sfx('miss')}
  quiz.cheers[q.id]={c,kind};
  updateQuiz(false);
  if(r==='correct')say(c);else if(vp.miss)say(c);else lastCheer=c;
}

/* similar-question bonus round */
function pickSimilar(q){
  bonusUsed.add(q.id);const inQuiz=new Set(quiz.qs.map(x=>x.id));
  let pool=DATA.questions.filter(x=>x.topic===q.topic&&x.id!==q.id&&!bonusUsed.has(x.id));
  if(!pool.length){bonusUsed.clear();bonusUsed.add(q.id);pool=DATA.questions.filter(x=>x.topic===q.topic&&x.id!==q.id)}
  const fresh=pool.filter(x=>!inQuiz.has(x.id));const base=fresh.length?fresh:pool;
  const same=base.filter(x=>x.type===q.type);const arr=same.length?same:base;return arr[rnd(arr.length)];
}
const bonusUsed=new Set();
function openBonus(){
  const q=pickSimilar(cur());const idx=q.options.map((_,i)=>i);
  bonus={q,order:(q.type==='tf')?idx:shuffle(idx),sel:[],done:false,result:null,cheer:null};
  renderBonus();$('#bonus').hidden=false;
}
function renderBonus(){
  const b=bonus,q=b.q,st={order:b.order,sel:b.sel,locked:b.done,result:b.result};
  $('#bonus').innerHTML=`<div class="sbox"><div class="card qcard"><div class="qmeta"><span class="pill topic">Similar question · not scored</span><span class="pill ${q.difficulty}">${DIFF[q.difficulty]}</span><span class="pill">${TYPE[q.type]}</span></div>
  <h2 class="stem">${esc(q.stem)}</h2><p class="sel-hint">${q.type==='msq'?'Select all that apply':'Select one answer'}</p>
  ${optsHTML(q,st,'b-',b.done)}
  <div class="actions"><button class="btn" data-act="b-close">Back to my quiz</button><span class="grow"></span>
   ${b.done?'<button class="btn primary" data-act="b-again">Another similar question</button>':`<button class="btn primary" data-act="b-submit" ${b.sel.length?'':'disabled'}>Submit answer</button>`}</div>
  ${b.done?`<div class="fb">${cheerCard(b.cheer.c,b.cheer.kind)}${fbHTML(q,st)}</div>`:''}</div></div>`;
}
function bonusSubmit(){
  const b=bonus;if(!b.sel.length||b.done)return;b.done=true;
  const cs=correctIdx(b.q);b.result=(b.sel.length===cs.length&&cs.every(i=>b.sel.includes(i)))?'correct':'wrong';
  if(b.result==='correct'){b.cheer={c:nextCorrect(),kind:''};sfx('ok');confetti(24);renderBonus();say(b.cheer.c)}
  else{b.cheer={c:nextMiss(),kind:'miss'};sfx('miss');renderBonus();if(vp.miss)say(b.cheer.c);else lastCheer=b.cheer.c}
}

/* finishing */
function confirmBox(title,msg,yes,fn){$('#mtitle').textContent=title;$('#mmsg').textContent=msg;$('#myes').textContent=yes;pendingYes=fn;$('#modal').hidden=false;$('#myes').focus()}
function closeModal(){$('#modal').hidden=true;pendingYes=null}
function requestFinish(){
  const un=quiz.qs.filter(q=>!selOf(q).length).length;
  const msg=(un?un+' question'+(un>1?'s are':' is')+' unanswered and will count as incorrect. ':'All questions are answered. ')+'You will see every explanation on the results page.';
  confirmBox(quiz.mode==='exam'?'Submit exam?':'Finish quiz?',msg,quiz.mode==='exam'?'Submit exam':'Finish',doFinish);
}
function doFinish(){
  stopSpeech();quiz.end=Date.now();quiz.done=true;clearInterval(timerId);
  const gr=quiz.qs.map(grade);const correct=gr.filter(x=>x==='correct').length,n=gr.length;
  /* streaks in question order (covers exam mode where nothing is revealed live) */
  let s=0,m=0;gr.forEach(x=>{if(x==='correct'){s++;m=Math.max(m,s)}else s=0});quiz.maxStreak=Math.max(quiz.maxStreak,m);
  if(correct>0)award('first',true);if(quiz.maxStreak>=5)award('five',true);if(quiz.maxStreak>=10)award('ten',true);
  const perfect=correct===n&&n>0;if(perfect)award('perfect',true);award('done',true);
  quiz.finalCheer=perfect?MS.perfect:MS.done;
  view='results';render();window.scrollTo(0,0);
  confetti(perfect?260:110);sfx('win');say(quiz.finalCheer);
}

/* ───────────── RESULTS ───────────── */
function renderResults(){
  const qs=quiz.qs,n=qs.length,gr=qs.map(grade);
  const correct=gr.filter(x=>x==='correct').length,wrong=gr.filter(x=>x==='wrong').length,blank=gr.filter(x=>x==='blank').length;
  const pct=Math.round(correct/n*100),flagged=qs.filter(q=>quiz.flags[q.id]);
  const by=(key,list,label)=>list.map(k=>{const sub=qs.filter(q=>q[key]===k.id);if(!sub.length)return'';
    const c=sub.filter(q=>grade(q)==='correct').length,p=Math.round(c/sub.length*100),lv=p>=80?'ok':p>=60?'mid':'low';
    return `<div class="brow"><span class="bl">${esc(label(k))}</span><div class="btrack"><i class="lv-${lv}" style="width:${p}%"></i></div><span class="bv">${c}/${sub.length} · ${p}%</span></div>`}).join('');
  const topicBars=by('topic',DATA.topics,t=>t.name);
  const diffBars=by('difficulty',['easy','medium','hard'].map(d=>({id:d})),d=>DIFF[d.id]);
  const weak=DATA.topics.filter(t=>{const sub=qs.filter(q=>q.topic===t.id);return sub.length&&sub.filter(q=>grade(q)==='correct').length/sub.length<.7});
  const revise=qs.filter(q=>grade(q)!=='correct'||quiz.flags[q.id]);
  const C=2*Math.PI*66,off=C*(1-pct/100);
  const msg=pct===100?'Perfect score':pct>=85?'Outstanding work':pct>=70?'Solid progress':pct>=50?'Good foundation to build on':'Great start: now the explanations will help most';
  const fc=quiz.finalCheer;
  const list=quiz.resFilter==='all'?qs:qs.filter(q=>grade(q)!=='correct');
  const ex=list.map(q=>{const g=grade(q),st={order:quiz.order[q.id],sel:selOf(q),result:g};
    return `<details class="ex" id="ex-${q.id}"><summary><span class="status ${g==='correct'?'ok':g==='wrong'?'bad':'blank'}">${g==='correct'?IC.check.replace('width="24" height="24"','width="16" height="16"'):g==='wrong'?IC.x.replace('width="24" height="24"','width="16" height="16"'):'<b>–</b>'}</span><span>${esc(q.stem)}</span><span class="pill topic">${esc(topicShort(q.topic))}</span></summary>
    <div class="exb"><div class="qmeta"><span class="pill ${q.difficulty}">${DIFF[q.difficulty]}</span><span class="pill">${TYPE[q.type]}</span>${g==='blank'?'<span class="pill">Not answered</span>':''}</div>${optsHTML(q,{...st,locked:true},'x-',true)}${fbHTML(q,st)}</div></details>`}).join('');
  const earned=[...quiz.badges].map(id=>`<span class="badge">${IC[BADGES[id][1]]}${esc(BADGES[id][0])}</span>`).join('');
  app.innerHTML=`<div class="res">
  <div class="cheer ${pct===100?'big':''}" role="status"><span class="ci" aria-hidden="true">${IC.spark}</span><p class="ct" lang="en">${esc(fc.t)}</p><button class="iconbtn" data-act="replay" aria-label="Replay voice message">${IC.spk}</button></div>
  <section class="card scorecard"><div class="ring"><svg width="156" height="156" viewBox="0 0 156 156" aria-hidden="true"><circle cx="78" cy="78" r="66" fill="none" stroke="var(--line)" stroke-width="12"/><circle cx="78" cy="78" r="66" fill="none" stroke="${pct>=70?'var(--ok)':pct>=50?'var(--gold)':'var(--bad)'}" stroke-width="12" stroke-linecap="round" stroke-dasharray="${C.toFixed(1)}" stroke-dashoffset="${off.toFixed(1)}"/></svg><div class="rv"><div><b>${pct}%</b><span>${correct} of ${n}</span></div></div></div>
   <div><p class="eyebrow">${quiz.mode==='exam'?'Exam':'Practice'} results</p><h1 style="font-size:1.6rem;margin:6px 0 2px">${esc(msg)}, ${esc(pickName())}</h1><p class="mini">${esc(DATA.lecture.title)}</p>
   <div class="stats"><div class="stat ok"><b>${correct}</b><span>Correct</span></div><div class="stat bad"><b>${wrong}</b><span>Incorrect</span></div><div class="stat"><b>${blank}</b><span>Unanswered</span></div><div class="stat"><b>${quiz.maxStreak}</b><span>Best streak</span></div>${cfg.timer?`<div class="stat"><b>${fmt(quiz.end-quiz.t0)}</b><span>Time</span></div>`:''}</div></div></section>
  <section class="card"><h2 style="font-size:1.05rem;margin-bottom:12px">Badges earned</h2><div class="badges">${earned||'<span class="mini">Complete a quiz to earn badges.</span>'}</div><p class="mini" style="margin-top:10px">${collection.size} of ${Object.keys(BADGES).length} badges in your collection.</p></section>
  <div class="cols"><section class="card"><h2 style="font-size:1.05rem;margin-bottom:6px">Performance by topic</h2>${topicBars}</section>
   <section class="card"><h2 style="font-size:1.05rem;margin-bottom:6px">Performance by difficulty</h2>${diffBars}
   ${weak.length?`<p class="eyebrow" style="margin-top:18px">Topics to revisit (below 70%)</p><div class="chips" style="margin-top:8px">${weak.map(t=>`<span class="pill hard">${esc(t.short)}</span>`).join('')}</div>`:'<p class="mini" style="margin-top:18px">No topic is below 70%. Strong coverage across the lecture.</p>'}</section></div>
  <section class="card"><h2 style="font-size:1.05rem;margin-bottom:12px">Questions that need revision (${revise.length})</h2>
   ${revise.length?`<ul class="revlist">${revise.map(q=>{const g=grade(q);return `<li><button data-act="jump" data-id="${q.id}"><span class="status ${g==='correct'?'ok':g==='wrong'?'bad':'blank'}">${g==='correct'?IC.flag:g==='wrong'?IC.x.replace('width="24" height="24"','width="16" height="16"'):'<b>–</b>'}</span><span class="rs">${esc(q.stem)}</span></button></li>`}).join('')}</ul>`:'<p class="mini">Nothing to revise. Every question was answered correctly and none are flagged.</p>'}</section>
  <section class="card"><div style="display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;align-items:center;margin-bottom:14px"><h2 style="font-size:1.05rem">Explanations</h2>
   <div class="chips"><button class="chip" data-act="resfilter" data-v="wrong" aria-pressed="${quiz.resFilter==='wrong'}">Incorrect &amp; unanswered</button><button class="chip" data-act="resfilter" data-v="all" aria-pressed="${quiz.resFilter==='all'}">All questions</button></div></div>
   ${ex||'<p class="mini">All answers were correct. Switch to “All questions” to review the explanations.</p>'}</section>
  <section class="card"><div class="resact"><button class="btn primary" data-act="retake" ${wrong+blank?'':'disabled'}>Retake incorrect questions (${wrong+blank})</button><button class="btn" data-act="restart">Restart quiz</button><button class="btn ghost" data-act="home">Back to dashboard</button></div></section></div>`;
}

/* ───────────── voice panel ───────────── */
function renderVP(){
  const en=langVoices('en'),ar=langVoices('ar');
  const opt=(list,sel)=>'<option value="">Auto (best available)</option>'+list.map(v=>`<option value="${esc(v.name)}" ${v.name===sel?'selected':''}>${esc(v.name)} (${esc(v.lang)})</option>`).join('');
  $('#vpanel').innerHTML=`<h2>Voice &amp; cheers</h2><p class="hint">Your cheerleader speaks short phrases only, never the full explanation.</p>
  <div class="sw" style="margin-top:8px"><span class="sl">Voice cheers<small>${SYN?'Spoken after answers, milestones and results':'Not supported in this browser'}</small></span><button class="tog" role="switch" aria-checked="${vp.on&&SYN}" aria-label="Voice cheers" data-act="vp-on" ${SYN?'':'disabled'}></button></div>
  <div style="display:flex;gap:8px;flex-wrap:wrap;margin:6px 0"><button class="btn teal sm" data-act="voice-enable" ${SYN?'':'disabled'}>Start audio / test voice</button><button class="btn sm" data-act="replay" ${SYN?'':'disabled'}>${IC.spk} Replay last cheer</button></div>
  <div class="rng"><label for="vvol">Volume</label><input id="vvol" type="range" min="0" max="1" step="0.05" value="${vp.vol}" data-range="vol"><output id="vvolo">${Math.round(vp.vol*100)}%</output></div>
  <div class="rng"><label for="vrate">Speed</label><input id="vrate" type="range" min="0.7" max="1.3" step="0.05" value="${vp.rate}" data-range="rate"><output id="vrateo">${vp.rate.toFixed(2)}×</output></div>
  <div class="vrow"><label for="ven">English voice</label><select id="ven" data-sel="en" ${en.length?'':'disabled'}>${opt(en,vp.en)}</select></div>
  <div class="vrow"><label for="var">Arabic voice</label><select id="var" data-sel="ar" ${ar.length?'':'disabled'}>${opt(ar,vp.ar)}</select></div>
  <div class="sw"><span class="sl">Also speak after a miss<small>Gentle encouragement</small></span><button class="tog" role="switch" aria-checked="${vp.miss}" aria-label="Speak after a miss" data-act="vp-miss"></button></div>
  <div class="sw"><span class="sl">Sound effects<small>Soft chimes and celebration sounds</small></span><button class="tog" role="switch" aria-checked="${vp.sfx}" aria-label="Sound effects" data-act="vp-sfx"></button></div>
  <p class="vstat"><b>Status:</b> ${!SYN?'speech is not available in this browser, so messages appear on screen only.':`speech engine found · ${en.length} English and ${ar.length} Arabic voices · ${SPEECH.ok?'audio confirmed working':SPEECH.err?'last attempt failed ('+esc(SPEECH.err)+')':'not tested yet'}.`}
  ${SYN&&!ar.length?'<br>No Arabic voice on this device, so Arabic phrases will show as text only. You can add one in your device speech settings.':''}${SYN&&!en.length?'<br>No English voice listed yet. The device may still be loading it, or the browser may not expose voices inside this page.':''}${FRAMED?'<br>This page is running inside a frame (for example inside the Claude app). Many browsers block speech there. Open the page in its own Safari or Chrome tab, or use the single-file version on your own hosting.':''}<br>Sound effects: ${AC?(AC.state==='running'?'working':'audio '+AC.state):'not started yet (tap the test button)'}.</p>`;
}
function refreshVoiceDot(){const d=$('#vdot');if(d)d.classList.toggle('on',SYN&&vp.on)}
function saveVP(){lsSet('immuno.voice',vp);refreshVoiceDot()}

/* ───────────── events ───────────── */
document.addEventListener('click',e=>{
  const vpEl=$('#vpanel');
  if(!vpEl.hidden&&!e.target.closest('#vpanel')&&!e.target.closest('#vbtn')){vpEl.hidden=true;$('#vbtn').setAttribute('aria-expanded','false')}
  const el=e.target.closest('[data-act]');if(!el||el.disabled)return;
  const a=el.dataset.act;
  switch(a){
   case 'vp-toggle':{const open=vpEl.hidden;if(open)renderVP();vpEl.hidden=!open;el.setAttribute('aria-expanded',String(open));break}
   case 'vp-on':vp.on=!vp.on;if(!vp.on)stopSpeech();saveVP();renderVP();if(view==='home')render();break;
   case 'vp-miss':vp.miss=!vp.miss;saveVP();renderVP();break;
   case 'vp-sfx':vp.sfx=!vp.sfx;saveVP();renderVP();if(vp.sfx){ac();sfx('ok')}break;
   case 'voice-enable':{vp.on=true;saveVP();ac();sfx('ok');SPEECH.err='';
     if(SYN){loadVoices();if(!speak('Hi, Dr. Ari! Your voice is on and ready to cheer you on.','en',true))toast('Could not start the voice.');else setTimeout(()=>{if(SPEECH.ok)toast('<span>Voice is working</span>')},900)}
     else toast('Speech is not supported in this browser.');
     if(!$('#vpanel').hidden)renderVP();if(view==='home')render();break}
   case 'replay':if(lastCheer){if(!SYN||!speak(lastCheer.t,lastCheer.l,true))toast(SYN?'Arabic voice is not available on this device.':'Voice is not supported in this browser.')}else if(SYN)speak('Answer a question and I will cheer for you!','en',true);break;
   case 'greet-hear':{const g=greetList[greetIdx];lastCheer=g;ac();if(!SYN)toast('Voice is not supported in this browser.');else if(!speak(g.t,g.l,true))toast('Arabic voice is not available on this device.');break}
   case 'greet-next':{greetList=greetings();greetIdx=(greetIdx+1)%greetList.length;const g=greetList[greetIdx],h=$('#greet');if(h){h.textContent=g.t;h.lang=g.l;h.dir=g.l==='ar'?'rtl':'auto'}break}
   case 'mode':cfg.mode=el.dataset.v;renderHome();break;
   case 'diff':{const d=el.dataset.v;cfg.diffs.has(d)?cfg.diffs.delete(d):cfg.diffs.add(d);renderHome();break}
   case 'topic':{const id=el.dataset.id;cfg.topics.has(id)?cfg.topics.delete(id):cfg.topics.add(id);renderHome();break}
   case 'topics-all':DATA.topics.forEach(t=>cfg.topics.add(t.id));renderHome();break;
   case 'cfg':cfg[el.dataset.v]=!cfg[el.dataset.v];renderHome();break;
   case 'start':{ac();startQuiz(getPool());break}
   case 'timer-toggle':{quiz.timerHidden=!quiz.timerHidden;$('#timer').textContent=quiz.timerHidden?'Show timer':fmt(Date.now()-quiz.t0);break}
   case 'quit':confirmBox('Exit this quiz?','Your answers in this session will be lost.','Exit',()=>{stopSpeech();clearInterval(timerId);quiz=null;view='home';render()});break;
   case 'opt':{const q=cur();if(quiz.mode==='practice'&&quiz.submitted[q.id])break;const oi=+el.dataset.oi;let s=selOf(q).slice();
     if(q.type==='msq')s=s.includes(oi)?s.filter(x=>x!==oi):s.concat(oi);else s=[oi];quiz.answers[q.id]=s;updateQuiz(false);break}
   case 'submit':onSubmit();break;
   case 'next':goto(quiz.idx+1);break;
   case 'prev':goto(quiz.idx-1);break;
   case 'goto':goto(+el.dataset.i);break;
   case 'flag':{const q=cur();quiz.flags[q.id]=!quiz.flags[q.id];updateQuiz(false);break}
   case 'nav-open':quiz.navOpen=true;updateQuiz(false);break;
   case 'nav-close':if(quiz){quiz.navOpen=false;if(view==='quiz')updateQuiz(false)}break;
   case 'finish':quiz.navOpen=false;updateQuiz(false);requestFinish();break;
   case 'similar':openBonus();break;
   case 'b-opt':{if(bonus.done)break;const oi=+el.dataset.oi;if(bonus.q.type==='msq')bonus.sel=bonus.sel.includes(oi)?bonus.sel.filter(x=>x!==oi):bonus.sel.concat(oi);else bonus.sel=[oi];renderBonus();break}
   case 'b-submit':bonusSubmit();break;
   case 'b-again':{const q=pickSimilar(bonus.q);const idx=q.options.map((_,i)=>i);bonus={q,order:q.type==='tf'?idx:shuffle(idx),sel:[],done:false,result:null,cheer:null};renderBonus();$('#bonus').scrollTop=0;break}
   case 'b-close':stopSpeech();$('#bonus').hidden=true;bonus=null;break;
   case 'm-yes':{const f=pendingYes;closeModal();if(f)f();break}
   case 'm-no':closeModal();break;
   case 'jump':{quiz.resFilter=quiz.resFilter==='all'?'all':'wrong';const q=quiz.qs.find(x=>x.id===el.dataset.id);if(grade(q)==='correct'&&quiz.resFilter!=='all'){quiz.resFilter='all';renderResults()}const d=$('#ex-'+el.dataset.id);if(d){d.open=true;d.scrollIntoView({behavior:reduceMotion()?'auto':'smooth',block:'start'})}break}
   case 'resfilter':quiz.resFilter=el.dataset.v;renderResults();break;
   case 'retake':{const ids=new Set(quiz.qs.filter(q=>grade(q)!=='correct').map(q=>q.id));startQuiz(quiz.base.filter(q=>ids.has(q.id)));break}
   case 'restart':startQuiz(quiz.base);break;
   case 'home':stopSpeech();quiz=null;view='home';render();window.scrollTo(0,0);break;
  }
});
document.addEventListener('input',e=>{
  const r=e.target.dataset&&e.target.dataset.range;
  if(r==='vol'){vp.vol=+e.target.value;$('#vvolo').textContent=Math.round(vp.vol*100)+'%';saveVP()}
  if(r==='rate'){vp.rate=+e.target.value;$('#vrateo').textContent=vp.rate.toFixed(2)+'×';saveVP()}
});
document.addEventListener('change',e=>{const s=e.target.dataset&&e.target.dataset.sel;if(s){vp[s]=e.target.value;saveVP();speak(s==='ar'?'أحسنتِ يا دكتورة!':'Nice to meet you, Dr. Ary!',s,true)}});
document.addEventListener('keydown',e=>{
  if(e.key==='Escape'){if(!$('#modal').hidden){closeModal();return}if(!$('#vpanel').hidden){$('#vpanel').hidden=true;$('#vbtn').setAttribute('aria-expanded','false')}return}
  if(!$('#modal').hidden||e.target.closest('input,select,textarea'))return;
  if(bonus&&!$('#bonus').hidden){const k=e.key.toUpperCase(),pos=LET.indexOf(k);
    if(k.length===1&&pos>=0&&pos<bonus.order.length&&!bonus.done){const oi=bonus.order[pos];if(bonus.q.type==='msq')bonus.sel=bonus.sel.includes(oi)?bonus.sel.filter(x=>x!==oi):bonus.sel.concat(oi);else bonus.sel=[oi];renderBonus()}
    else if(e.key==='Enter'&&!e.target.closest('button')){bonus.done?$('[data-act=b-again]').click():bonusSubmit()}return}
  if(view!=='quiz'||!quiz)return;const q=cur();
  const pos=LET.indexOf(e.key.toUpperCase());
  if(e.key.length===1&&pos>=0&&pos<quiz.order[q.id].length&&!(quiz.mode==='practice'&&quiz.submitted[q.id])){
    const oi=quiz.order[q.id][pos];let s=selOf(q).slice();if(q.type==='msq')s=s.includes(oi)?s.filter(x=>x!==oi):s.concat(oi);else s=[oi];quiz.answers[q.id]=s;updateQuiz(false)}
  else if(e.key==='ArrowRight')goto(quiz.idx+1);else if(e.key==='ArrowLeft')goto(quiz.idx-1);
  else if(e.key==='Enter'&&!e.target.closest('button')){if(quiz.mode==='practice'&&!quiz.submitted[q.id])onSubmit();else if(quiz.idx<quiz.qs.length-1)goto(quiz.idx+1)}
});
/* handle bonus x- clicks (results options are display-only) */

/* ───────────── boot ───────────── */
refreshVoiceDot();
Promise.resolve(window.__QDATA).then(d=>{if(!d)throw new Error('no data');
  DATA=d;d.topics.forEach(t=>cfg.topics.add(t.id));render();
}).catch(err=>{
  app.innerHTML='<div class="card err"><h2>Could not load the questions</h2><p class="mini" style="margin-top:8px">The file questions.json must sit next to index.html. If you opened index.html straight from a folder, serve the folder instead (for example: python3 -m http.server) and open the local address.</p></div>';
});
})();
</script>

</body>
</html>
