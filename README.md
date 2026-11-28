# My-personal-app
Study-space
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Imtihon va Oʻrganish</title>
<meta name="theme-color" content="#5b4bff"><meta name="mobile-web-app-capable" content="yes"><meta name="apple-mobile-web-app-capable" content="yes">
<style>
:root{--bg:#f4f3ff;--card:#fff;--tx:#1b1a2e;--mut:#6b6a85;--pri:#5b4bff;--pri2:#9a5cff;--ok:#12a36b;--bad:#e5484d;--bd:#e4e2f5;--warn:#f5a524;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f0e1a;--card:#1a1930;--tx:#ecebff;--mut:#9d9bbd;--bd:#2c2a4a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f0e1a;--card:#1a1930;--tx:#ecebff;--mut:#9d9bbd;--bd:#2c2a4a;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.wrap{max-width:900px;margin:0 auto;padding:12px}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;border:0}
input,select,textarea{background:var(--bg);border:1px solid var(--bd);border-radius:10px;padding:7px 10px;width:100%}
textarea{resize:vertical}
.nav{display:flex;gap:6px;align-items:center;flex-wrap:wrap;padding-bottom:10px}
.nav .t{padding:6px 12px;border-radius:99px;background:var(--card);border:1px solid var(--bd);font-size:13px;font-weight:600;white-space:nowrap}
.nav .t.on{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff;border-color:transparent}
.b{padding:6px 12px;border-radius:10px;font-size:13px;font-weight:600}
.p{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff}
.g{background:var(--card);border:1px solid var(--bd)}
.g.fl{border-color:var(--warn);color:var(--warn)}.dn{color:var(--bad)}
button:disabled{opacity:.4;cursor:default}
.hero{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff;border-radius:20px;padding:20px;margin-bottom:12px}
.hero h1{margin:0 0 4px;font-size:clamp(20px,5vw,28px)}.hero p{margin:0;opacity:.9;font-size:14px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:14px;margin-bottom:12px}
.card h3{margin:0 0 8px;font-size:16px}
.mut{color:var(--mut)}small{color:var(--mut)}
.chips{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px}
.chip{padding:5px 11px;border-radius:99px;background:var(--bg);border:1px solid var(--bd);font-size:13px}
.chip.on{border-color:var(--pri);background:rgba(91,75,255,.15)}
.r2{display:flex;gap:8px;flex-wrap:wrap;align-items:end;margin-top:8px}
.r2 label{flex:1;min-width:90px;font-size:12px;color:var(--mut)}
.top{display:flex;justify-content:space-between;align-items:center;margin-bottom:6px}
.tm{font-variant-numeric:tabular-nums;font-weight:800;background:var(--card);border:1px solid var(--bd);padding:4px 12px;border-radius:10px}
.tm.low{color:var(--bad);border-color:var(--bad)}
.bar{height:5px;background:var(--bd);border-radius:9px;overflow:hidden;margin-bottom:10px}
.bar i{display:block;height:100%;background:linear-gradient(90deg,var(--pri),var(--pri2));transition:.3s}
.lay{display:grid;grid-template-columns:1fr 210px;gap:12px;align-items:start}
@media(max-width:720px){.lay{grid-template-columns:1fr}}
.q{font-size:17px;font-weight:600;margin:0 0 12px}
.opt{display:flex;gap:10px;align-items:center;width:100%;text-align:left;background:var(--bg);border:2px solid var(--bd);padding:9px 11px;border-radius:12px;margin-bottom:8px}
.opt span{min-width:26px;height:26px;border-radius:8px;background:var(--card);border:1px solid var(--bd);display:grid;place-items:center;font-weight:700;font-size:13px}
.opt.sel{border-color:var(--pri);background:rgba(91,75,255,.12)}
.opt.ok{border-color:var(--ok);background:rgba(18,163,107,.13)}
.opt.no{border-color:var(--bad);background:rgba(229,72,77,.12)}
.row{display:flex;gap:8px;flex-wrap:wrap;justify-content:space-between;margin-top:8px}
.grid{display:grid;grid-template-columns:repeat(6,1fr);gap:5px}
.n{aspect-ratio:1;border-radius:8px;background:var(--bg);border:1px solid var(--bd);font-size:12px}
.n.done{background:rgba(91,75,255,.18);border-color:var(--pri)}.n.fl{outline:2px solid var(--warn)}.n.cur{background:var(--pri);color:#fff}
.ex{margin:8px 0;padding:9px 11px;border-radius:10px;background:var(--bg);color:var(--mut);font-size:14px;white-space:pre-wrap}
.ring{width:120px;height:120px;border-radius:50%;margin:0 auto 8px;display:grid;place-items:center;font-size:26px;font-weight:800}
.ring b{width:92px;height:92px;border-radius:50%;background:var(--card);display:grid;place-items:center}
.hl{display:flex;justify-content:space-between;gap:8px;padding:7px 0;border-bottom:1px solid var(--bd);font-size:14px}
.tag{font-size:11px;font-weight:700;padding:1px 8px;border-radius:99px;background:var(--bg);border:1px solid var(--bd)}
.chat{min-height:200px}
.bub{padding:8px 11px;border-radius:14px;margin:6px 0;max-width:92%;white-space:pre-wrap;font-size:14px}
.bub.u{background:var(--pri);color:#fff;margin-left:auto}.bub.a{background:var(--card);border:1px solid var(--bd)}
pre{background:var(--bg);padding:8px;border-radius:8px;overflow-x:auto;white-space:pre;margin:6px 0;color:var(--tx)}
.toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--tx);color:var(--bg);padding:8px 16px;border-radius:99px;font-size:14px;z-index:9}
.modal{position:fixed;inset:0;background:rgba(0,0,0,.5);display:grid;place-items:center;padding:20px;z-index:5}
.modal .card{max-width:340px;width:100%;margin:0}
.es{min-height:260px;margin:8px 0}
.seg{display:flex;gap:4px;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:4px;margin-bottom:12px}.seg button{flex:1;padding:7px 4px;border-radius:9px;background:transparent;font-size:13px;font-weight:600}.seg .on{background:linear-gradient(135deg,var(--pri),var(--pri2));color:#fff}
.bar2{position:sticky;bottom:calc(8px + env(safe-area-inset-bottom,0px));display:flex;justify-content:space-between;align-items:center;background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:8px 12px;box-shadow:0 6px 20px rgba(0,0,0,.15);z-index:3}.qn{font-weight:800;color:var(--pri)}.vr{display:flex;gap:8px;align-items:center;margin-top:6px}.vr input[type=radio]{width:22px;height:22px;flex:none;accent-color:var(--ok)}.sw{display:flex;gap:6px;flex-wrap:wrap}
body{background:radial-gradient(1100px 480px at 8% -8%,rgba(91,75,255,.2),transparent),radial-gradient(800px 380px at 100% 0,rgba(154,92,255,.16),transparent),var(--bg);background-attachment:fixed}
.wrap{padding:0 14px 40px}
.nav{position:sticky;top:0;z-index:20;flex-wrap:nowrap;overflow-x:auto;scrollbar-width:none;margin:0 -14px 10px;padding:10px 14px;background:color-mix(in srgb,var(--bg) 78%,transparent);-webkit-backdrop-filter:blur(14px);backdrop-filter:blur(14px)}
.nav::-webkit-scrollbar{display:none}.nav .t{flex:none;padding:7px 14px}
.card{border-radius:20px;box-shadow:0 4px 18px rgba(60,50,140,.07)}
.hero{border-radius:26px;box-shadow:0 14px 34px rgba(91,75,255,.3);position:relative;overflow:hidden}.hero:after{content:"";position:absolute;right:-40px;top:-50px;width:170px;height:170px;border-radius:50%;background:rgba(255,255,255,.14)}
.b,.chip,.opt,.tile{transition:transform .12s,box-shadow .15s}.b:active,.chip:active,.opt:active,.tile:active{transform:scale(.97)}
.kp{display:flex;gap:10px;margin-top:14px;position:relative;z-index:1}.kp div{flex:1;background:rgba(255,255,255,.18);border-radius:14px;padding:8px 10px}.kp b{display:block;font-size:20px}.kp span{font-size:11px;opacity:.92}
.tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:10px;margin-bottom:12px}
.tile{background:var(--card);border:1px solid var(--bd);border-radius:18px;padding:14px;text-align:left;box-shadow:0 4px 14px rgba(60,50,140,.07)}.tile:hover{transform:translateY(-2px)}.tile i{font-style:normal;font-size:26px;display:block}.tile b{display:block;margin-top:4px}.tile small{display:block}
.sg{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-bottom:12px}.sc{background:var(--card);border:1px solid var(--bd);border-radius:18px;padding:14px;box-shadow:0 4px 14px rgba(60,50,140,.07)}.sc b{font-size:26px;display:block;background:linear-gradient(135deg,var(--pri),var(--pri2));-webkit-background-clip:text;background-clip:text;color:transparent}.sc span{font-size:12px;color:var(--mut)}
.cols{display:flex;align-items:flex-end;gap:4px;height:100px}.cols div{flex:1;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;gap:3px;height:100%;font-size:10px;color:var(--mut)}.cols i{width:100%;border-radius:6px 6px 2px 2px;background:linear-gradient(180deg,var(--pri2),var(--pri));min-height:3px}
.hb{margin:10px 0}.hl2{display:flex;justify-content:space-between;font-size:14px}.hb .tk{height:8px;background:var(--bd);border-radius:9px;overflow:hidden;margin-top:4px}.hb .tk i{display:block;height:100%;border-radius:9px}
.pill{font-weight:700;padding:2px 10px;border-radius:99px;font-size:12px;color:#fff;white-space:nowrap}
@keyframes up{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}#app>*{animation:up .3s both}
.chip{transition:.15s}.chip.on{box-shadow:0 2px 10px rgba(91,75,255,.25);font-weight:700}.sub-l{font-size:12px;font-weight:700;color:var(--mut);text-transform:uppercase;letter-spacing:.04em;margin:4px 0 6px;display:block}
.wk{display:flex;gap:6px}.wk div{flex:1;text-align:center;display:flex;flex-direction:column;align-items:center;gap:4px;font-size:11px;color:var(--mut)}.wk i{width:34px;height:34px;border-radius:50%;background:conic-gradient(var(--ok) calc(var(--p)*1%),var(--bd) 0);position:relative}.wk i:after{content:"";position:absolute;inset:5px;background:var(--card);border-radius:50%}.wk .td span{color:var(--pri);font-weight:800}
.tk2{display:flex;align-items:center;gap:10px;padding:10px 10px 10px 12px;margin-top:8px;border-radius:14px;background:var(--bg);border-left:5px solid var(--c)}.ck{width:30px;height:30px;border-radius:50%;border:2px solid var(--c);background:transparent;flex:none;color:#fff;font-weight:800}.ck.on{background:var(--c)}.tb{flex:1;min-width:0;cursor:pointer}.tb b{display:block}.dn2{text-decoration:line-through;opacity:.55}
.wt{display:flex;gap:8px;align-items:center;background:linear-gradient(135deg,#2b579a,#1e3f7a);color:#fff;border-radius:16px 16px 0 0;padding:8px 10px}.wt input{background:rgba(255,255,255,.16);border:0;color:#fff;font-weight:700;flex:1;min-width:0}.wt input::placeholder{color:#dbe6ff}.wt .mut{color:#dbe6ff;font-size:12px;white-space:nowrap}.wt .b{background:rgba(255,255,255,.18);border:0;color:#fff}
.rb{position:sticky;top:54px;z-index:10;display:flex;flex-wrap:wrap;gap:4px 8px;background:var(--card);border:1px solid var(--bd);border-top:0;padding:6px 8px;box-shadow:0 4px 12px rgba(0,0,0,.08)}
.g1{display:flex;gap:3px;align-items:center;padding-right:8px;border-right:1px solid var(--bd)}.g1:last-child{border:0}.g1 select{width:auto;padding:4px 6px;font-size:13px}
.tb2{min-width:32px;height:32px;padding:0 7px;border-radius:8px;background:transparent;font-size:14px;display:inline-flex;align-items:center;justify-content:center;position:relative}.tb2:hover{background:var(--bg)}.tb2:active{background:var(--bd)}
.clr input{position:absolute;inset:0;opacity:0;width:100%;height:100%;padding:0;border:0;cursor:pointer}
.desk{background:var(--bd);padding:18px 8px}
.paper{background:#fff;color:#1b1a2e;max-width:794px;min-height:900px;margin:0 auto;padding:44px 52px;box-shadow:0 2px 14px rgba(0,0,0,.18);outline:none;font:16px/1.6 Calibri,"Segoe UI",system-ui,sans-serif;border-radius:2px;word-wrap:break-word}
.paper h1{font-size:28px;color:#2b579a;margin:.4em 0}.paper h2{font-size:22px;color:#2b579a;margin:.5em 0}.paper h3{font-size:18px;color:#1e3f7a}.paper hr{border:0;border-top:1px solid #ccc}
@media(max-width:600px){.paper{padding:22px 18px;min-height:600px}}
.sb{position:sticky;bottom:0;display:flex;justify-content:space-between;align-items:center;background:#2b579a;color:#fff;font-size:12px;padding:5px 12px;border-radius:0 0 14px 14px}.sb .tb2{color:#fff;min-width:24px;height:24px}
.ng{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:12px}
.nc{background:var(--card);border:1px solid var(--bd);border-radius:16px;overflow:hidden;cursor:pointer;box-shadow:0 4px 14px rgba(60,50,140,.07);display:flex;flex-direction:column;transition:transform .15s}.nc:hover{transform:translateY(-2px)}
.np{padding:14px;border-top:5px solid #2b579a;flex:1}.np b{display:block}.np span{font-size:13px;color:var(--mut);display:block;margin-top:6px;max-height:60px;overflow:hidden}
.nf{display:flex;justify-content:space-between;align-items:center;padding:8px 12px;border-top:1px solid var(--bd)}
</style>
</head>
<body>
<div class="wrap"><div class="nav" id="nav"></div><div id="aw" class="card" style="display:none"><b id="at"></b><audio id="au" controls onerror="$('#at').textContent='⚠️ Audio ochilmadi — mp3 yoki m4a formatini sinab koʻring'" style="width:100%;margin-top:6px"></audio></div><div id="app"></div></div>
<script>
/* ===== API KALITLAR (ixtiyoriy): kalitni shu yerda qoʻshtirnoq ichiga qoʻyishingiz mumkin ===== */
const CODE_KEYS={gemini:"",anthropic:""};
const SEED={
ona:{n:"Ona tili",i:"📖",qs:[
{q:"Quyidagi soʻzlardan qaysi biri ot turkumiga kiradi?",o:["yugurmoq","kitob","tez","goʻzal"],a:1,e:"Kitob — narsa nomi, “nima?” soʻrogʻiga javob beradi."},
{q:"Hozirgi oʻzbek lotin alifbosida nechta harf bor?",o:["26","28","29","31"],a:2,e:"Alifboda 29 ta harf bor."},
{q:"“Kim?”, “nima?” soʻroqlariga javob boʻluvchi gap boʻlagi qaysi?",o:["Kesim","Ega","Hol","Aniqlovchi"],a:1,e:"Ega — gapning bosh boʻlagi."}]},
adab:{n:"Adabiyot",i:"📚",qs:[
{q:"“Oʻtkan kunlar” romani muallifi kim?",o:["Choʻlpon","Abdulla Qodiriy","Oybek","Hamza"],a:1,e:"Roman Abdulla Qodiriy qalamiga mansub."},
{q:"“Xamsa” asarini kim yaratgan?",o:["Alisher Navoiy","Bobur","Lutfiy","Furqat"],a:0,e:"Xamsa — Navoiyning besh dostoni."}]},
math:{n:"Matematika",i:"➗",qs:[
{q:"12 · 8 = ?",o:["86","96","106","88"],a:1,e:"12·8 = 96."},
{q:"x + 7 = 15 boʻlsa, x nechaga teng?",o:["6","7","8","9"],a:2,e:"x = 15 − 7 = 8."}]},
info:{n:"Kompyuter",i:"💻",qs:[
{q:"RAM nima?",o:["Doimiy xotira","Operativ xotira","Protsessor","Video karta"],a:1,e:"RAM — vaqtinchalik, operativ xotira."},
{q:"1 bayt necha bitga teng?",o:["4","8","16","32"],a:1,e:"1 bayt = 8 bit."}]},
code:{n:"Dasturlash",i:"⌨️",qs:[
{q:"Pythonʼda matn chiqaruvchi funksiya qaysi?",o:["input()","print()","len()","range()"],a:1,e:"print() ekranga chiqaradi."},
{q:"HTML nima?",o:["Dasturlash tili","Belgilash tili","Maʼlumotlar bazasi","Operatsion tizim"],a:1,e:"HTML — veb-sahifa belgilash tili."}]}
};
const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const ld=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))||d}catch(e){return d}};
const sv=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const L="ABCD";
let ST=ld("uz2_set",{click:true,fb:true,lang:"uz"}),AC,SYSX="",D=null,CE,micOn=false,reg=false;
const isPr=()=>S.mode==="prac"||S.mode==="mis";
function beep(f,d,ty,v,w){try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();const o=AC.createOscillator(),g=AC.createGain(),t=AC.currentTime+(w||0);o.type=ty||"sine";o.frequency.value=f;g.gain.setValueAtTime(v||.15,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g);g.connect(AC.destination);o.start(t);o.stop(t+d)}catch(e){}}
const SFX={click:()=>ST.click&&beep(700,.05,"triangle",.07),ok:()=>{if(!ST.fb)return;beep(660,.12,"sine",.16);beep(880,.12,"sine",.16,.1);beep(1175,.22,"sine",.16,.2)},no:()=>{if(!ST.fb)return;beep(240,.18,"sawtooth",.1);beep(170,.3,"sawtooth",.1,.16)},done:()=>{if(!ST.fb)return;[523,659,784,1047].forEach((f,i)=>beep(f,.18,"sine",.15,i*.12))}};
document.addEventListener("click",e=>{if(e.target.closest("button"))SFX.click()},true);
const TR=[["Imtihonni boshlash","Start exam"],["Mashq (izohli, vaqtsiz)","Practice (explained, untimed)"],["Real imtihon va oʻrganish","Real exam & learning"],["Istalgan fandan test tuzing, AI bilan oʻrganing, xatolar ustida ishlang.","Build tests in any subject, learn with AI, fix your mistakes."],["Imtihon sozlamalari","Exam settings"],["Savollar soni","Questions"],["Daqiqa","Minutes"],["Esse qoʻshish","Add essay"],["Esse mavzusi (ixtiyoriy)","Essay topic (optional)"],["boʻsh qolsa tasodifiy","random if empty"],["Daraja aniqlash","Level test"],["Boshlash","Start"],["Fan tanlang yoki yangisini yarating","Pick or create a subject"],["Oxirgi natijalar","Recent results"],["Tugallanmagan imtihon","Unfinished exam"],["Qolgan:","Left:"],["Davom","Continue"],["Oldingi","Previous"],["Keyingi","Next"],["Yakunlash","Finish"],["Yakunlaysizmi?","Finish now?"],["Qaytish","Back"],["Chiqish","Exit"],["Javob:","Answered:"],["toʻgʻri","correct"],["Bosh sahifa","Home"],["Xatolar ustida ishlash","Work on mistakes"],["Xatolar daftari","Mistakes notebook"],["Tozalash","Clear"],["Mashq","Practice"],["AI tushuntir","AI explain"],["Tinglash","Listen"],["marta qoldi","left"],["Imtihon","Exam"],["Oʻrgan","Learn"],["Xatolar","Mistakes"],["Savollar","Questions"],["Sozlamalar","Settings"],["Tugma ovozi","Button sound"],["Toʻgʻri/xato ovozi","Correct/wrong sound"],["Sinov","Sound test"],["Daraja","Level"],["Mavzu","Topic"],["Yuborish","Send"],["Tugatish","End"],["Test yarat","Make quiz"],["Orqaga","Back"],["soʻz","words"],["Baholash","Grade"],["Esse","Essay"],["Qoʻshish","Add"],["Yaratish","Generate"],["Savol matni","Question text"],["Toʻgʻri javob","Correct answer"],["Izoh (ixtiyoriy)","Explanation (optional)"],["Yangi fan nomi","New subject name"],["Fanni oʻchirish","Delete subject"],["Hali savol yoʻq.","No questions yet."],["AI ustoz bilan oʻrganing","Learn with an AI tutor"],["Yoki oʻzingiz yozing","Or type your own"],["Javob berilmagan.","Not answered."],["Bu yerga yozing…","Write here…"],["Fan","Subject"]].sort((a,b)=>b[0].length-a[0].length);
function tr(r){if(ST.lang!=="en")return;const w=document.createTreeWalker(r,NodeFilter.SHOW_TEXT),a=[];let n;while(n=w.nextNode())a.push(n);const f=s=>{TR.forEach(([u,e])=>{if(s.includes(u))s=s.split(u).join(e)});return s};a.forEach(n=>n.nodeValue=f(n.nodeValue));r.querySelectorAll("[placeholder]").forEach(i=>i.placeholder=f(i.placeholder))}
try{claude.use("dictation").then(x=>{D=x}).catch(()=>{})}catch(e){}
function speak(t,l,r){try{const s=window.speechSynthesis;if(!s||!window.SpeechSynthesisUtterance)throw 0;if(s.speaking||s.pending)s.cancel();const v=s.getVoices().find(x=>x.lang.replace("_","-").slice(0,2)===(l||"en-GB").slice(0,2));const ps=t.match(/[^.!?]+[.!?]*/g)||[t];setTimeout(()=>ps.forEach(p=>{const u=new SpeechSynthesisUtterance(p.trim());u.lang=l||"en-GB";if(v)u.voice=v;u.rate=r||.95;s.speak(u)}),200);return true}catch(e){toast("Bu qurilmada ovoz yoʻq — “Matn” tugmasi bilan oʻqing");return false}}
async function mic(){if(!D)return;if(!reg){reg=true;D.onFinal(({text})=>{const m=$("#mi");if(m)m.value+=(m.value?" ":"")+text});D.onState(({state})=>{micOn=state==="listening";const b=$("#mic");if(b)b.textContent=micOn?"⏹":"🎤"})}try{micOn?await D.stop():await D.start()}catch(e){toast("Mikrofon ruxsati yoʻq")}}
let B=ld("uz2_bank",SEED),MIS=ld("uz2_mis",[]),HIST=ld("uz2_hist",[]),S=ld("uz2_st",null);
let T=null,tab="home",AI=null,QR=[],CH=[],CT="",CUR=Object.keys(B)[0];
let SET={subs:Object.keys(B).slice(0,2),n:45,m:180};
try{claude.use("sample").then(x=>{SAMP=x;if(!(ST.key||ST.gk))AI=x;if(tab==="learn"||tab==="bank")show(tab)}).catch(()=>{})}catch(e){}

const view=h=>{QR=[];if(!h.includes('class="lay"')){const w=$("#aw");if(w){w.style.display="none";$("#au").pause()}}$("#app").innerHTML=h;tr($("#app"));window.scrollTo(0,0)};
function toast(t){const d=document.createElement("div");d.cl
