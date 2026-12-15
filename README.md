<!DOCTYPE html>
<html lang="ja"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#2f7d5b"><title>家計簿</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/tesseract.js/5.1.1/tesseract.min.js"></script>
<style>
:root{--g:#2f7d5b;--gl:#e8f3ed;--t:#1f2a24;--m:#6b7a72;--b:#dfe7e2;--r:#c0504d}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:#fff;color:var(--t);font:16px/1.5 -apple-system,"Hiragino Sans","Noto Sans JP",sans-serif;padding-bottom:calc(76px + env(safe-area-inset-bottom))}
header{padding:calc(14px + env(safe-area-inset-top)) 18px 10px;font-weight:700;font-size:20px;color:var(--g)}
main{padding:0 16px 16px;max-width:640px;margin:auto}
h2{font-size:17px;margin:22px 0 10px}
.card{border:1px solid var(--b);border-radius:14px;padding:14px;margin-bottom:12px}
.big{font-size:34px;font-weight:700;letter-spacing:.5px}.sub{color:var(--m);font-size:14px}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px}
.bar{height:12px;background:var(--gl);border-radius:6px;overflow:hidden;margin:10px 0 4px}.bar i{display:block;height:100%;background:var(--g)}
.over i{background:var(--r)}.over .pct{color:var(--r)}
button,.btn{font:inherit;min-height:48px;padding:0 16px;border-radius:12px;border:1px solid var(--g);background:#fff;color:var(--g);font-weight:600;cursor:pointer;display:inline-flex;align-items:center;justify-content:center}
.pri{background:var(--g);color:#fff}.dng{color:var(--r);border-color:var(--r)}.sm{min-height:40px;padding:0 12px;font-size:14px}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
input,select{font:inherit;font-size:16px;min-height:48px;width:100%;border:1px solid var(--b);border-radius:10px;padding:0 12px;background:#fff;color:var(--t)}
label{display:block;font-size:13px;color:var(--m);margin:10px 0 4px}
nav{position:fixed;bottom:0;left:0;right:0;display:flex;background:#fff;border-top:1px solid var(--b);padding-bottom:env(safe-area-inset-bottom)}
nav button{flex:1;border:0;border-radius:0;min-height:60px;color:var(--m);font-size:13px;background:#fff}nav .on{color:var(--g);box-shadow:inset 0 3px var(--g)}
.ex{border:1px solid var(--b);border-radius:14px;margin-bottom:10px;overflow:hidden}
.ex>.row{padding:12px 14px;cursor:pointer}.ex b{font-size:17px}
.det{background:#f7faf8;padding:4px 14px 12px;border-top:1px solid var(--b)}
.det .row{padding:6px 0;font-size:15px}
.tag{font-size:12px;background:var(--gl);color:var(--g);border-radius:8px;padding:1px 8px;white-space:nowrap}
.empty{color:var(--m);text-align:center;padding:24px 0}
#modal{position:fixed;inset:0;background:rgba(0,0,0,.4);display:none;z-index:9}
#modal.on{display:block}
#sheet{position:absolute;bottom:0;left:0;right:0;max-height:92%;overflow:auto;background:#fff;border-radius:18px 18px 0 0;padding:16px 16px calc(20px + env(safe-area-inset-bottom));max-width:640px;margin:auto}
.it{border:1px solid var(--b);border-radius:12px;padding:10px;margin-bottom:8px}
.it .grid2{margin-top:6px}
.donut{width:170px;height:170px;border-radius:50%;margin:8px auto;position:relative}
.donut:after{content:"";position:absolute;inset:34px;background:#fff;border-radius:50%}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:6px}
.mb{display:flex;align-items:flex-end;gap:8px;height:150px;margin-top:8px}
.mb div{flex:1;text-align:center;font-size:11px;color:var(--m);display:flex;flex-direction:column;justify-content:flex-end;height:100%}
.mb i{display:block;background:var(--g);border-radius:6px 6px 0 0;min-height:2px}
.mb .cur i{background:#1d5a40}
.msw{display:flex;align-items:center;justify-content:space-between;margin:12px 0}.msw button{width:48px;padding:0}
.warn{background:#fff6e5;border:1px solid #f0d9a8;border-radius:10px;padding:8px 10px;font-size:13px;margin:8px 0}
details{font-size:12px;color:var(--m);margin:8px 0}pre{white-space:pre-wrap;word-break:break-all}
</style></head><body>
<header>家計簿</header><main id="v"></main>
<nav id="nav"></nav><div id="modal"><div id="sheet"></div></div>
<input type="file" id="fcam" accept="image/*" capture="environment" hidden>
<input type="file" id="fpick" accept="image/*" hidden>
<script>
const CATS=["食費","日用品","交通費","医療","衣服","娯楽","通信費","住居","保険","その他"];
const COL=["#2f7d5b","#6fae8e","#d9a441","#c0504d","#7a8fc7","#b07cc6","#4aa3b5","#8c7b6b","#e08e5a","#9aa5a0"];
const K="kakeibo.v1",D=()=>({exp:[],fix:[],budget:0,income:0});
let S;try{S=Object.assign(D(),JSON.parse(localStorage.getItem(K)))}catch(e){S=D()}
const save=()=>{try{localStorage.setItem(K,JSON.stringify(S))}catch(e){alert("保存できませんでした（ブラウザの保存領域を確認してください）")}};
const $=s=>document.querySelector(s),esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const yen=n=>"¥"+Math.round(n).toLocaleString("ja-JP");
const today=()=>new Date(Date.now()-new Date().getTimezoneOffset()*6e4).toISOString().slice(0,10);
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,6);
const opts=c=>CATS.map(x=>`<option${x===c?" selected":""}>${x}</option>`).join("");
let tab="home",vm=today().slice(0,7),open=new Set(),E=null,FE=null;
const shift=(m,d)=>{let[y,n]=m.split("-").map(Number);n+=d;y+=Math.floor((n-1)/12);n=(n-1)%12+1;return y+"-"+String(n).padStart(2,"0")};
const mlabel=m=>m.replace("-","年")+"月";
const fixTotal=()=>S.fix.reduce((a,f)=>a+f.amt,0);
function agg(m){const c={};CATS.forEach(k=>c[k]=0);let t=0;
 S.exp.filter(e=>e.date.startsWith(m)).forEach(e=>e.items.forEach(i=>{c[i.cat]=(c[i.cat]||0)+i.amt;t+=i.amt}));
 S.fix.forEach(f=>{c[f.cat]=(c[f.cat]||0)+f.amt;t+=f.amt});return{c,t}}
const sorted=()=>[...S.exp].sort((a,b)=>b.date.localeCompare(a.date)||b.id.localeCompare(a.id));
const total=e=>e.items.reduce((a,i)=>a+i.amt,0);

function exCard(e,act){const o=open.has(e.id),n=e.items.length;
 return`<div class="ex"><div class="row" data-a="tog" data-id="${e.id}"><div><b>${esc(e.store)}</b><div class="sub">${e.date}　${n}品</div></div><b>${yen(total(e))}</b></div>
 ${o?`<div class="det">${e.items.map(i=>`<div class="row"><span>${esc(i.name)}${i.qty>1?" ×"+i.qty:""} <span class="tag">${i.cat}</span></span><span>${yen(i.amt)}</span></div>`).join("")}
 ${act?`<div class="grid2" style="margin-top:8px"><button class="sm" data-a="edit" data-id="${e.id}">編集</button><button class="sm dng" data-a="del" data-id="${e.id}">削除</button></div>`:""}</div>`:""}</div>`}

function vHome(){const m=today().slice(0,7),{t}=agg(m),b=S.budget,rem=b-t,p=b>0?Math.round(t/b*100):0;
 return`<div class="card ${p>100?"over":""}"><div class="sub">${mlabel(m)}の支出（固定費含む）</div><div class="big">${yen(t)}</div>
 <div class="bar"><i style="width:${Math.min(p,100)}%"></i></div>
 <div class="row sub"><span>予算 ${b?yen(b):"未設定"}</span><span class="pct">${b?"消化率 "+p+"%":""}</span></div>
 <div class="row" style="margin-top:8px"><span>予算の残り</span><b style="color:${rem<0?"var(--r)":"inherit"}">${b?yen(rem):"—"}</b></div></div>
 <div class="grid2"><button class="pri" data-a="cam">レシートを撮影</button><button data-a="pick">画像を選択</button></div>
 <button style="width:100%;margin-top:10px" data-a="man">手動で支出を入力</button>
 <h2>最近の支出</h2>${sorted().slice(0,5).map(e=>exCard(e,false)).join("")||'<div class="empty">まだ支出がありません</div>'}`}

function vLedger(){const l=sorted();return`<h2 style="margin-top:6px">支出履歴</h2>${l.map(e=>exCard(e,true)).join("")||'<div class="empty">レシートを読み取るか、手動で支出を入力してください</div>'}
 <div class="grid2"><button class="pri" data-a="cam">レシート撮影</button><button data-a="man">手動入力</button></div>`}

function vGoal(){const f=FE||{};return`<h2 style="margin-top:6px">目標</h2><div class="card">
 <label>毎月の支出予算（円）</label><input id="bud" type="number" inputmode="numeric" value="${S.budget||""}" placeholder="例：150000">
 <label>毎月の収入目標（円）</label><input id="inc" type="number" inputmode="numeric" value="${S.income||""}" placeholder="例：300000">
 <button class="pri" style="width:100%;margin-top:12px" data-a="goal">目標を保存</button>
 ${S.income&&S.budget?`<div class="sub" style="margin-top:8px">収入目標 − 予算 = 貯蓄目安 ${yen(S.income-S.budget)}</div>`:""}</div>
 <h2>固定費（月額合計 ${yen(fixTotal())}）</h2>
 ${S.fix.map(x=>`<div class="ex"><div class="row" style="cursor:default"><div><b>${esc(x.name)}</b> <span class="tag">${x.cat}</span><div class="sub">${yen(x.amt)} / 月</div></div>
 <div style="display:flex;gap:6px"><button class="sm" data-a="fedit" data-id="${x.id}">編集</button><button class="sm dng" data-a="fdel" data-id="${x.id}">削除</button></div></div></div>`).join("")||'<div class="empty">固定費は未登録です</div>'}
 <div class="card"><b>${f.id?"固定費を編集":"固定費を追加"}</b>
 <label>名称</label><input id="fn" value="${esc(f.name)}" placeholder="例：家賃">
 <label>月額（円）</label><input id="fa" type="number" inputmode="numeric" value="${f.amt||""}">
 <label>カテゴリー</label><select id="fc">${opts(f.cat||"住居")}</select>
 <div class="grid2" style="margin-top:12px"><button class="pri" data-a="fsave">${f.id?"更新":"追加"}</button>${f.id?'<button data-a="fcancel">キャンセル</button>':""}</div></div>`}

function vStat(){const{c,t}=agg(vm);let a=0;const parts=CATS.map((k,i)=>{const s=a;a+=t?c[k]/t*100:0;return c[k]?`${COL[i]} ${s}% ${a}%`:null}).filter(Boolean);
 const ms=[];for(let i=5;i>=0;i--){const m=shift(vm,-i);ms.push([m,agg(m).t])}const mx=Math.max(1,...ms.map(x=>x[1]));
 return`<div class="msw"><button data-a="mp">‹</button><b>${mlabel(vm)}</b><button data-a="mn">›</button></div>
 <div class="card"><div class="sub">カテゴリー別（固定費含む）</div>
 ${t?`<div class="donut" style="background:conic-gradient(${parts.join(",")})"></div>`:'<div class="empty">この月のデータはありません</div>'}
 ${CATS.map((k,i)=>c[k]?`<div class="row" style="padding:5px 0"><span><i class="dot" style="background:${COL[i]}"></i>${k}</span><span>${yen(c[k])}　<span class="sub">${Math.round(c[k]/t*100)}%</span></span></div>`:"").join("")}
 ${t?`<div class="row" style="border-top:1px solid var(--b);margin-top:6px;padding-top:8px"><b>合計</b><b>${yen(t)}</b></div>`:""}</div>
 <div class="card"><div class="sub">月別の支出（直近6か月）</div><div class="mb">${ms.map(([m,v])=>`<div class="${m===vm?"cur":""}"><span>${v?Math.round(v/1000)+"k":""}</span><i style="height:${v/mx*100}px"></i>${+m.slice(5)}月</div>`).join("")}</div></div>`}

function render(){$("#v").innerHTML={home:vHome,ledger:vLedger,goal:vGoal,stat:vStat}[tab]();
 $("#nav").innerHTML=[["home","ホーム"],["ledger","家計簿"],["goal","固定費・目標"],["stat","分析"]].map(([k,l])=>`<button class="${k===tab?"on":""}" data-a="tab" data-id="${k}">${l}</button>`).join("")}

/* ---- editor modal ---- */
function showSheet(h){$("#sheet").innerHTML=h;$("#modal").classList.add("on")}
const hide=()=>{$("#modal").classList.remove("on");E=null};
function editor(){const m=E.manual;
 showSheet(`<h2 style="margin-top:0">${E.src==="ocr"?"読み取り結果の確認":E.id?"支出を編集":"支出を入力"}</h2>
 ${E.src==="ocr"?'<div class="warn">OCRは読み間違えることがあります。内容を確認・修正してから登録してください。</div>':""}
 <label>${m?"支出内容":"店舗名"}</label><input id="es" value="${esc(E.store)}">
 <label>日付</label><input id="ed" type="date" value="${E.date}">
 ${m?`<label>金額（円）</label><input id="em" type="number" inputmode="numeric" value="${E.items[0].amt||""}"><label>カテゴリー</label><select id="ec">${opts(E.items[0].cat)}</select>`
 :`<h2>明細</h2>${E.items.map((i,x)=>`<div class="it"><input data-i="${x}" data-f="name" value="${esc(i.name)}" placeholder="商品名">
 <div class="grid2"><div><label>数量</label><input data-i="${x}" data-f="qty" type="number" inputmode="numeric" value="${i.qty}"></div><div><label>金額（円）</label><input data-i="${x}" data-f="amt" type="number" inputmode="numeric" value="${i.amt||""}"></div></div>
 <div class="row" style="margin-top:6px"><select data-i="${x}" data-f="cat">${opts(i.cat)}</select><button class="sm dng" data-a="delrow" data-id="${x}">削除</button></div></div>`).join("")}
 <button class="sm" style="width:100%" data-a="addrow">＋ 商品を追加</button>
 <div class="row" style="margin:12px 0"><span>明細の合計</span><b id="et">${yen(total(E))}</b></div>
 ${E.rec?`<div class="warn">レシート記載の合計：${yen(E.rec)}（明細合計と違う場合は商品の読み取り漏れがあります）</div>`:""}
 ${E.raw?`<details><summary>OCRの生テキスト</summary><pre>${esc(E.raw)}</pre></details>`:""}`}
 <div class="grid2" style="margin-top:14px"><button class="pri" data-a="esave">登録する</button><button data-a="ecancel">キャンセル</button></div>`)}

function eSave(){E.store=$("#es").value.trim();E.date=$("#ed").value;
 if(!E.date)return alert("日付を入力してください");
 if(E.manual){const a=Math.round(+$("#em").value);if(!E.store)return alert("支出内容を入力してください");if(!(a>0))return alert("金額を入力してください");
  E.items=[{name:E.store,qty:1,amt:a,cat:$("#ec").value}]}
 else{E.items=E.items.filter(i=>i.name.trim()||i.amt);if(!E.items.length)return alert("商品を1つ以上入力してください");
  if(E.items.some(i=>!i.name.trim()||!(i.amt>0)))return alert("商品名と金額が未入力の行があります");if(!E.store)E.store="店舗名なし"}
 const r={id:E.id||uid(),store:E.store,date:E.date,manual:!!E.manual,items:E.items.map(i=>({name:i.name.trim(),qty:i.qty||1,amt:Math.round(i.amt),cat:i.cat}))};
 const x=S.exp.findIndex(z=>z.id===r.id);x>=0?S.exp[x]=r:S.exp.push(r);save();hide();render()}

/* ---- OCR ---- */
const RULES=[["食費",/牛乳|パン|卵|玉子|肉|魚|米|野菜|弁当|おにぎり|飲料|茶|水|ジュース|菓子|チョコ|豆腐|納豆|麺|ヨーグルト|チーズ|ハム|サラダ|惣菜|コーヒー|ビール|酒|バナナ|りんご|トマト|ネギ|キャベツ|ご飯/],["日用品",/洗剤|シャンプー|ティッシュ|トイレ|歯|石鹸|ソープ|スポンジ|ゴミ袋|電池|柔軟|マスク|電球|ラップ/],["医療",/薬|ビタミン|絆創膏|目薬/],["交通費",/切符|チャージ|駐車|ガソリン|タクシー/],["衣服",/シャツ|靴下|下着|衣/],["娯楽",/本|雑誌|ゲーム|映画/]];
const guess=n=>(RULES.find(r=>r[1].test(n))||[,,])[0]||"その他";
function parse(text){
 const L=text.split("\n").map(l=>l.replace(/\s+/g,"")).filter(Boolean),all=L.join("\n"),items=[];
 const dm=all.match(/(20\d{2})[\/\-.年](\d{1,2})[\/\-.月](\d{1,2})/),
  date=dm?`${dm[1]}-${dm[2].padStart(2,"0")}-${dm[3].padStart(2,"0")}`:today();
 const store=L.find(l=>/[ぁ-んァ-ン一-龥A-Za-z]{2,}/.test(l)&&!/領収|レシート|TEL|電話/.test(l))||"";
 const tm=all.match(/合計[¥￥\\]?(\d{1,3}(?:,\d{3})+|\d+)/),rec=tm?+tm[1].replace(/,/g,""):0;
 const SKIP=/合計|小計|税|お預|預り|釣|現金|カード|ポイント|TEL|電話|領収|様|登録番号|対象|点数|割引|お買上/;
 text.split("\n").map(l=>l.replace(/\s+/g," ").trim()).filter(Boolean).forEach(l=>{if(SKIP.test(l.replace(/ /g,"")))return;
  const m=l.match(/^(.*?) ?[¥￥\\]?(\d{1,3}(?:,\d{3})+|\d{2,6}) ?[円\-]?[*※]?$/);if(!m)return;
  let name=m[1].replace(/[¥￥\\*※ ]+$/,""),amt=+m[2].replace(/,/g,""),qty=1;
  const q=name.match(/ ?(?:[x×*](\d+)|(\d+)[点個コ])$/);if(q){qty=+(q[1]||q[2]);name=name.slice(0,q.index)}name=name.replace(/ /g,"");
  if(!/[^\d.,\-:\/]/.test(name)||!amt)return;items.push({name,qty,amt,cat:guess(name)})});
 return{store,date,items:items.length?items:[{name:"",qty:1,amt:0,cat:"食費"}],rec}}

function prep(file){return new Promise((ok,ng)=>{const u=URL.createObjectURL(file),im=new Image();
 im.onload=()=>{const s=Math.min(1,1800/Math.max(im.width,im.height)),c=document.createElement("canvas");c.width=im.width*s;c.height=im.height*s;
  const x=c.getContext("2d");x.fillStyle="#fff";x.fillRect(0,0,c.width,c.height);x.drawImage(im,0,0,c.width,c.height);URL.revokeObjectURL(u);c.toBlob(b=>b?ok(b):ng(),"image/jpeg",.92)};
 im.onerror=()=>ng(new Error("画像を読み込めませんでした"));im.src=u})}

async function runOCR(file){
 if(!file)return;
 if(typeof Tesseract==="undefined")return alert("OCRライブラリを読み込めませんでした。インターネットに接続して再読み込みしてください。");
 showSheet(`<h2 style="margin-top:0">レシートを読み取り中…</h2><div class="bar"><i id="pg" style="width:3%"></i></div><div class="sub" id="pt">画像を準備しています（初回は日本語データの取得に時間がかかります）</div>`);
 try{const img=await prep(file);
  const r=await Tesseract.recognize(img,"jpn",{logger:m=>{if(m.progress!=null&&$("#pg")){$("#pg").style.width=Math.max(3,m.progress*100)+"%";$("#pt").textContent=m.status+" "+Math.round(m.progress*100)+"%"}}});
  const p=parse(r.data.text);E={src:"ocr",store:p.store,date:p.date,items:p.items,rec:p.rec,raw:r.data.text};editor()
 }catch(err){hide();alert("読み取りに失敗しました："+(err&&err.message||"通信状況を確認してください")+"\n手動入力もご利用ください。")}}
["fcam","fpick"].forEach(id=>$("#"+id).addEventListener("change",e=>{const f=e.target.files[0];e.target.value="";runOCR(f)}));

/* ---- events ---- */
document.addEventListener("input",e=>{const t=e.target,i=t.dataset.i;if(i==null||!E)return;const f=t.dataset.f;
 E.items[i][f]=f==="amt"||f==="qty"?Math.max(0,+t.value||0):t.value;if($("#et"))$("#et").textContent=yen(total(E))});
document.addEventListener("click",e=>{const t=e.target.closest("[data-a]");if(!t)return;const a=t.dataset.a,id=t.dataset.id;
 const find=()=>S.exp.find(x=>x.id===id);
 switch(a){
 case"tab":tab=id;FE=null;render();scrollTo(0,0);break;
 case"tog":open.has(id)?open.delete(id):open.add(id);render();break;
 case"cam":$("#fcam").click();break;case"pick":$("#fpick").click();break;
 case"man":E={manual:true,store:"",date:today(),items:[{name:"",qty:1,amt:0,cat:"食費"}]};editor();break;
 case"edit":{const x=find();E=JSON.parse(JSON.stringify(x));editor();break}
 case"del":if(confirm("この支出を削除しますか？")){S.exp=S.exp.filter(x=>x.id!==id);save();render()}break;
 case"addrow":E.items.push({name:"",qty:1,amt:0,cat:"食費"});editor();break;
 case"delrow":E.items.splice(+id,1);if(!E.items.length)E.items.push({name:"",qty:1,amt:0,cat:"食費"});editor();break;
 case"esave":eSave();break;case"ecancel":hide();break;
 case"goal":S.budget=Math.max(0,Math.round(+$("#bud").value)||0);S.income=Math.max(0,Math.round(+$("#inc").value)||0);save();render();alert("保存しました");break;
 case"fsave":{const n=$("#fn").value.trim(),m=Math.round(+$("#fa").value);if(!n||!(m>0))return alert("名称と月額を入力してください");
  const o={id:FE?FE.id:uid(),name:n,amt:m,cat:$("#fc").value},x=S.fix.findIndex(z=>z.id===o.id);x>=0?S.fix[x]=o:S.fix.push(o);FE=null;save();render();break}
 case"fedit":FE=S.fix.find(x=>x.id===id);render();scrollTo(0,document.body.scrollHeight);break;
 case"fcancel":FE=null;render();break;
 case"fdel":if(confirm("この固定費を削除しますか？")){S.fix=S.fix.filter(x=>x.id!==id);FE=null;save();render()}break;
 case"mp":vm=shift(vm,-1);render();break;case"mn":vm=shift(vm,1);render();break}});
render();
</script></body></html>

