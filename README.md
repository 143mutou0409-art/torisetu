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
.low{border-color:#e0a030;background:#fffaf0}.rw{font-size:12px;color:var(--m);margin:2px 0 4px;word-break:break-all}
</style></head><body>
<header>家計簿</header><main id="v"></main>
<nav id="nav"></nav><div id="modal"><div id="sheet"></div></div>
<input type="file" id="fcam" accept="image/*" capture="environment" hidden>
<input type="file" id="fpick" accept="image/*" hidden>
<script>
const CATS=["食費","日用品","交通費","医療","衣服","娯楽","通信費","住居","保険","その他"];
const COL=["#2f7d5b","#6fae8e","#d9a441","#c0504d","#7a8fc7","#b07cc6","#4aa3b5","#8c7b6b","#e08e5a","#9aa5a0"];
const K="kakeibo.v1",D=()=>({exp:[],fix:[],budget:0,income:0,dict:{}});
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
 ${o?`<div class="det">${e.items.map(i=>`<div class="row"><span>${esc(i.name)}${i.qty>1?" ×"+i.qty:""} <span class="tag">${i.cat}</span>${i.raw&&i.raw!==i.name?`<div class="rw">元：${esc(i.raw)}</div>`:""}</span><span>${yen(i.amt)}</span></div>`).join("")}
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
 :`<h2>明細</h2>${E.items.map((i,x)=>`<div class="it${i.low&&i.low.length?" low":""}">${i.low&&i.low.length?`<div class="rw" style="color:#b06a00">要確認：${esc(i.low.join("／"))}${i.alt?` <button class="sm" data-a="alt" data-id="${x}">${yen(i.alt)}に修正</button>`:""}</div>`:""}<input data-i="${x}" data-f="name" value="${esc(i.name)}" placeholder="商品名（要約）">${i.raw&&i.raw!==i.name?`<div class="rw">元の商品名：${esc(i.raw)}</div>`:""}
 <div class="grid2"><div><label>数量</label><input data-i="${x}" data-f="qty" type="number" inputmode="numeric" value="${i.qty}"></div><div><label>金額（円）</label><input data-i="${x}" data-f="amt" type="number" inputmode="numeric" value="${i.amt||""}"></div></div>
 <div class="row" style="margin-top:6px"><select data-i="${x}" data-f="cat">${opts(i.cat)}</select><button class="sm dng" data-a="delrow" data-id="${x}">削除</button></div></div>`).join("")}
 <button class="sm" style="width:100%" data-a="addrow">＋ 商品を追加</button>
 <div class="row" style="margin:12px 0"><span>明細の合計</span><b id="et">${yen(total(E))}</b></div>
 <div id="ew">${warnHtml()}</div>
 ${E.raw?`<details><summary>OCRの生テキスト</summary><pre>${esc(E.raw)}</pre></details>`:""}`}
 <div class="grid2" style="margin-top:14px"><button class="pri" data-a="esave">登録する</button><button data-a="ecancel">キャンセル</button></div>`)}

function eSave(){E.store=$("#es").value.trim();E.date=$("#ed").value;
 if(!E.date)return alert("日付を入力してください");
 if(E.manual){const a=Math.round(+$("#em").value);if(!E.store)return alert("支出内容を入力してください");if(!(a>0))return alert("金額を入力してください");
  E.items=[{name:E.store,qty:1,amt:a,cat:$("#ec").value}]}
 else{E.items=E.items.filter(i=>i.name.trim()||i.amt);if(!E.items.length)return alert("商品を1つ以上入力してください");
  if(E.items.some(i=>!i.name.trim()||!(i.amt>0)))return alert("商品名と金額が未入力の行があります");if(!E.store)E.store="店舗名なし"}
 if(!E.manual)E.items.forEach(i=>{if(i.raw&&i.name.trim())S.dict[nk(i.raw)]={name:i.name.trim(),cat:i.cat}});
 const r={id:E.id||uid(),store:E.store,date:E.date,manual:!!E.manual,items:E.items.map(i=>({name:i.name.trim(),raw:i.raw||"",qty:i.qty||1,amt:Math.round(i.amt),cat:i.cat}))};
 const x=S.exp.findIndex(z=>z.id===r.id);x>=0?S.exp[x]=r:S.exp.push(r);save();hide();render()}

/* ---- OCR ---- */
const RULES=[["食費",/牛乳|パン|卵|玉子|肉|魚|米|野菜|弁当|おにぎり|飲料|茶|水|ジュース|菓子|チョコ|豆腐|納豆|麺|ヨーグルト|チーズ|ハム|サラダ|惣菜|コーヒー|ビール|酒|バナナ|りんご|トマト|ネギ|キャベツ|ご飯/],["日用品",/洗剤|シャンプー|ティッシュ|トイレ|歯|石鹸|ソープ|スポンジ|ゴミ袋|電池|柔軟|マスク|電球|ラップ/],["医療",/薬|ビタミン|絆創膏|目薬/],["交通費",/切符|チャージ|駐車|ガソリン|タクシー/],["衣服",/シャツ|靴下|下着|衣/],["娯楽",/本|雑誌|ゲーム|映画/]];
const guess=n=>(RULES.find(r=>r[1].test(n))||[,,])[0]||"その他";
const nk=s=>s.replace(/\s+/g,"").toLowerCase();
const MAKER=/P&G|明治|山崎製パン|山崎|花王|ライオン|味の素|キッコーマン|サントリー|キリン|アサヒ|サッポロ|カゴメ|日清|森永|雪印メグミルク|雪印|メグミルク|ネスレ|ユニリーバ|エステー|大王製紙|ネピア|日本ハム|伊藤ハム|丸大|ハウス|エスビー|ミツカン|ヤマキ|ニチレイ|東洋水産/g;
const DICT=[[/キュキュット|食器用洗剤|ジョイ|チャーミー/,"食器用洗剤","日用品"],[/アリエール|アタック|ボールド|ジェルボール|洗濯/,"洗濯洗剤","日用品"],[/柔軟|ソフラン|レノア|フレア/,"柔軟剤","日用品"],[/牛乳|おいしい牛乳/,"牛乳","食費"],[/ロイヤルブレッド|食パン|ブレッド/,"食パン","食費"],[/卵|玉子|たまご/,"卵","食費"],[/ヨーグルト/,"ヨーグルト","食費"],[/納豆/,"納豆","食費"],[/豆腐/,"豆腐","食費"],[/おにぎり|オニギリ/,"おにぎり","食費"],[/弁当/,"弁当","食費"],[/ビール|発泡酒|チューハイ|ハイボール/,"お酒","食費"],[/茶/,"お茶","食費"],[/天然水|ミネラル/,"水","食費"],[/コーヒー|珈琲/,"コーヒー","食費"],[/バナナ/,"バナナ","食費"],[/鶏|チキン/,"鶏肉","食費"],[/豚|ポーク/,"豚肉","食費"],[/ひき肉|挽/,"ひき肉","食費"],[/サラダ油|食用油/,"食用油","食費"],[/醤油|しょうゆ/,"醤油","食費"],[/パスタ|スパゲ/,"パスタ","食費"],[/ティッシュ/,"ティッシュ","日用品"],[/トイレット|トイレペ/,"トイレットペーパー","日用品"],[/シャンプー/,"シャンプー","日用品"],[/歯ブラシ/,"歯ブラシ","日用品"],[/ゴミ袋|ごみ袋/,"ゴミ袋","日用品"],[/マスク/,"マスク","日用品"]];
function summarize(raw){const k=nk(raw);if(S.dict&&S.dict[k])return{...S.dict[k],hit:1};
 const h=DICT.find(d=>d[0].test(raw));if(h)return{name:h[1],cat:h[2],hit:1};
 let n=raw.replace(MAKER,"").replace(/\d+(?:\.\d+)?\s*(?:ml|g|kg|l|個入り|個入|枚切|枚|個|本|袋|入り|入|切|cm|パック)/ig,"").replace(/(?:メガ|ジャンボ|ミニ|レギュラー|ビッグ|お徳用|徳用|大容量|詰替用?|詰め替え|サイズ)/g,"").replace(/[\s\u3000*※★☆#＃()（）\[\]【】・,，]+/g," ").trim();
 if(n.length<2)n=raw;if(n.length>14)n=n.slice(0,14)+"…";return{name:n,cat:guess(raw),hit:0}}
function splitW(ws){const o=[];ws.forEach(w=>{const m=w.t.match(/^(.*[^\d¥\\,.\-▲△%x×@])([-▲△]?[¥\\]?\d[\d,]*)(円|%)?$/);
 if(m&&/\D/.test(m[1])){const mx=w.x0+(w.x1-w.x0)*m[1].length/w.t.length;o.push({...w,t:m[1],x1:mx},{...w,t:m[2]+(m[3]||""),x0:mx})}else o.push(w)});return o}
function rowsOf(words){
 const W=words.map(w=>({t:w.text.normalize("NFKC").trim(),x0:w.bbox.x0,x1:w.bbox.x1,y0:w.bbox.y0,y1:w.bbox.y1,c:w.confidence})).filter(w=>w.t);
 const hs=W.map(w=>w.y1-w.y0).sort((a,b)=>a-b),mh=hs[hs.length>>1]||20;
 W.sort((a,b)=>a.y0+a.y1-b.y0-b.y1);const rows=[];
 W.forEach(w=>{const cy=(w.y0+w.y1)/2;let r=rows.slice(-3).find(r=>Math.abs(r.cy-cy)<mh*.55);
  if(!r){r={w:[],cy,n:0};rows.push(r)}r.w.push(w);r.cy=(r.cy*r.n+cy)/(r.n+1);r.n++});
 rows.forEach(r=>{r.w.sort((a,b)=>a.x0-b.x0);r.w=splitW(r.w);r.x0=r.w[0].x0;r.x1=Math.max(...r.w.map(w=>w.x1));
  r.c=r.w.reduce((a,w)=>a+w.c,0)/r.w.length;r.txt=r.w.map(w=>w.t).join(" ");r.cp=r.txt.replace(/\s/g,"")});
 return rows}
function cands(r,minX,span){const out=[],ws=r.w;
 ws.forEach((w,i)=>{const t=w.t,p=ws[i-1],m=t.match(/^[-▲△−]?[¥\\]?(\d{1,3}(?:,\d{3})+|\d+)(円|%|点|個|コ)?[*※)]*$/);if(!m)return;
  const u=m[2]||"",v=+m[1].replace(/,/g,"");if(u==="%"||(ws[i+1]&&/^%/.test(ws[i+1].t))||u==="点"||u==="個"||u==="コ")return;
  let sym=/^[-▲△−]?[¥\\]/.test(t)||u==="円"||(p&&(/^[¥\\Yy半羊]$/.test(p.t)||p.t==="3"));
  if(p&&!sym&&(/^(?:x|×|\*|@|No\.?|#|T)$/i.test(p.t)||/[単@]$/.test(p.t)))return;
  const neg=/^[-▲△−]/.test(t)||(p&&/^[-▲△−]$/.test(p.t)),L=m[1].replace(/,/g,"").length;let s=sym?3:0;
  if(L>=7)s-=4;else if(L>=2)s+=1;if(m[1].includes(","))s+=1;if(i===ws.length-1)s+=2;
  s+=w.x1>=minX+span*.75?2:w.x1<minX+span*.5?-2:0;if(v<10&&!sym)s-=2;if(!v)s-=5;
  const o={i,v:neg?-v:v,s,sym,x:w.x1,neg};if(!sym&&/^3\d{2,5}$/.test(m[1]))o.alt=+m[1].slice(1);out.push(o)});
 return out.sort((a,b)=>b.s-a.s||b.x-a.x)}
function reconcile(items,recs){const A=items.map((x,i)=>x.alt?i:-1).filter(i=>i>=0).slice(0,10),base=items.reduce((a,x)=>a+x.amt,0);let best=null;
 for(let m=0;m<1<<A.length;m++){let s=base,c=0;A.forEach((i,k)=>{if(m>>k&1){s+=items[i].alt-items[i].amt;c++}});recs.forEach(r=>{if(s===r&&(!best||c<best.c))best={m,c,r}})}
 if(best){A.forEach((i,k)=>{const it=items[i];if(best.m>>k&1){it.amt=it.alt;it.low=["「￥」が「3」と誤認識されていたため補正（合計と一致）"]}else it.low=it.low.filter(x=>!/￥/.test(x));delete it.alt});return best.r}
 return recs[0]||0}
function parse(d){
 const words=d.words||(d.blocks||[]).flatMap(b=>b.paragraphs.flatMap(p=>p.lines.flatMap(l=>l.words))),rows=rowsOf(words);
 if(!rows.length)return{store:"",date:today(),items:[{name:"",raw:"",qty:1,amt:0,cat:"食費",low:[]}],rec:0,raw:""};
 const minX=Math.min(...rows.map(r=>r.x0)),span=Math.max(...rows.map(r=>r.x1))-minX||1,ds=rows.slice(1).map((r,i)=>r.cy-rows[i].cy).sort((a,b)=>a-b),sp=ds[ds.length>>1]||30;
 const all=rows.map(r=>r.cp).join("\n"),dm=all.match(/(20\d{2}|\d{2})[\/\-.年](\d{1,2})[\/\-.月](\d{1,2})/);
 const date=dm?`${dm[1].length==2?"20"+dm[1]:dm[1]}-${dm[2].padStart(2,"0")}-${dm[3].padStart(2,"0")}`:today();
 let he=-1;rows.slice(0,14).forEach((r,i)=>{if(/TEL|電話|〒|レジ|担当|登録番号|領収|20\d{2}[\/\-.年]/.test(r.cp))he=i});
 const st=he>=0?he+1:1,store=(rows.slice(0,Math.max(st,1)).find(r=>/[ぁ-んァ-ン一-龥A-Za-z]{2,}/.test(r.cp)&&!/領収|レシート|TEL|電話/.test(r.cp))||{txt:""}).txt.replace(/\s/g,"");
 const SKIP=/税|お預|預り|預かり|釣|お買上|点数|対象|クレジット|カード|現金|ポイント|PAY|ペイ|レジ|担当|TEL|電話|領収|登録番号/i;
 const items=[];let pend=null;
 for(let i=st;i<rows.length;i++){const r=rows[i],cp=r.cp;if(/小計|合計|総計/.test(cp))break;if(SKIP.test(cp)){pend=null;continue}
  const cs=cands(r,minX,span),b=cs[0]&&cs[0].s>=3?cs[0]:null;
  if(/割引|値引|クーポン|ネビキ/.test(cp)||(b&&b.neg)){if(items.length&&b)items[items.length-1].amt-=Math.abs(b.v);pend=null;continue}
  const nm=r.w.filter(w=>!/^[-▲△−]?[¥\\]?[\d,]+(円|%)?$/.test(w.t)&&!/^[x×@*]\d*$/i.test(w.t)&&!/^[¥\\Y半羊]$/.test(w.t)).map(w=>w.t).join(" "),has=/[ぁ-んァ-ン一-龥A-Za-z]{2,}/.test(nm);
  const near=pend&&r.cy-pend.y<=sp*2.2;
  if(b){const names=(near?pend.names:[]).concat(has?[nm]:[]);pend=null;if(!names.length)continue;
   const raw=names.join(" ").replace(/\d{6,}/g,"").replace(/^[*※★軽\s]+|[*※軽\s]+$/g,"").replace(/\s+/g," ").trim(),q=r.txt.match(/(?:^|\s)(?:[x×*]\s?(\d+)|(\d+)\s?[点コ])(?:\s|$)|(\d+)\s?個(?!入)/),low=[];
   if(r.c<70)low.push("文字認識の信頼度が低い");if(b.s<5)low.push("金額の判定に自信がない");
   const it={raw,qty:q?+(q[1]||q[2]||q[3]):1,amt:b.v,...summarize(raw),low};if(b.alt){it.alt=b.alt;low.push("「￥」が「3」と誤認識された可能性（正しければ"+yen(b.alt)+"）")}items.push(it)}
  else if(has){if(near)pend.names.push(nm);else pend={names:[nm],y:r.cy};if(pend.names.length>3)pend=null}}
 const tr=rows.find(r=>/合計|総計|お買上/.test(r.cp)&&!/小計/.test(r.cp)),tc=tr?cands(tr,minX,span)[0]:null;
 const rec=reconcile(items,tc?[tc.v,tc.alt].filter(Boolean):[]);
 return{store,date,items:items.length?items:[{name:"",raw:"",qty:1,amt:0,cat:"食費",low:[]}],rec,raw:rows.map(r=>r.txt).join("\n")}}
const warnHtml=()=>{if(!E||!E.rec)return"";const d=total(E)-E.rec;return d?`<div class="warn">レシート記載の合計 ${yen(E.rec)} と明細合計が ${yen(Math.abs(d))} ${d>0?"多い":"少ない"}です。読み取り漏れや金額の誤認識がないか確認してください。</div>`:`<div class="warn" style="background:var(--gl);border-color:var(--g)">✓ レシート記載の合計と一致しました</div>`};
function prep(file){return new Promise((ok,ng)=>{const u=URL.createObjectURL(file),im=new Image(),G=d=>{const o=new Float32Array(d.length/4);for(let i=0;i<o.length;i++)o[i]=.299*d[i*4]+.587*d[i*4+1]+.114*d[i*4+2];return o};
 im.onload=()=>{const s=Math.min(2,2200/Math.max(im.width,im.height)),w=Math.round(im.width*s),h=Math.round(im.height*s),c=document.createElement("canvas");c.width=w;c.height=h;const x=c.getContext("2d");x.fillStyle="#fff";x.fillRect(0,0,w,h);x.drawImage(im,0,0,w,h);
  const t=document.createElement("canvas");t.width=Math.max(8,w>>5);t.height=Math.max(8,h>>5);t.getContext("2d").drawImage(c,0,0,t.width,t.height);
  const b=document.createElement("canvas");b.width=w;b.height=h;const bx=b.getContext("2d");bx.imageSmoothingEnabled=true;bx.drawImage(t,0,0,w,h);
  const I=x.getImageData(0,0,w,h),P=G(I.data),B=G(bx.getImageData(0,0,w,h).data),H=new Uint32Array(256),N=P.length;
  for(let i=0;i<N;i++){const v=Math.min(255,P[i]/Math.max(B[i],40)*235);P[i]=v;H[v|0]++}
  let n=0,lo=0,hi=255;for(let k=0;k<256;k++){n+=H[k];if(n>N*.02){lo=k;break}}n=0;for(let k=255;k>=0;k--){n+=H[k];if(n>N*.02){hi=k;break}}
  const R=Math.max(hi-lo,30);for(let i=0;i<N;i++)I.data[i*4]=I.data[i*4+1]=I.data[i*4+2]=Math.max(0,Math.min(255,(P[i]-lo)/R*255));
  x.putImageData(I,0,0);URL.revokeObjectURL(u);c.toBlob(bl=>bl?ok(bl):ng(),"image/jpeg",.92)};
 im.onerror=()=>ng(new Error("画像を読み込めませんでした"));im.src=u})}
async function runOCR(file){
 if(!file)return;
 if(typeof Tesseract==="undefined")return alert("OCRライブラリを読み込めませんでした。インターネットに接続して再読み込みしてください。");
 showSheet(`<h2 style="margin-top:0">レシートを読み取り中…</h2><div class="bar"><i id="pg" style="width:3%"></i></div><div class="sub" id="pt">画像を補正しています（初回は日本語データの取得に時間がかかります）</div>`);
 try{const img=await prep(file),w=await Tesseract.createWorker("jpn",1,{logger:m=>{if(m.progress!=null&&$("#pg")){$("#pg").style.width=Math.max(3,m.progress*100)+"%";$("#pt").textContent=m.status+" "+Math.round(m.progress*100)+"%"}}});
  await w.setParameters({tessedit_pageseg_mode:"4",preserve_interword_spaces:"1"});const r=await w.recognize(img);await w.terminate();
  E={src:"ocr",...parse(r.data)};editor()
 }catch(err){hide();alert("読み取りに失敗しました："+(err&&err.message||"通信状況を確認してください")+"\n手動入力もご利用ください。")}}
["fcam","fpick"].forEach(id=>$("#"+id).addEventListener("change",e=>{const f=e.target.files[0];e.target.value="";runOCR(f)}));

/* ---- events ---- */
document.addEventListener("input",e=>{const t=e.target,i=t.dataset.i;if(i==null||!E)return;const f=t.dataset.f;
 E.items[i][f]=f==="amt"||f==="qty"?Math.max(0,+t.value||0):t.value;if($("#et"))$("#et").textContent=yen(total(E));if($("#ew"))$("#ew").innerHTML=warnHtml()});
document.addEventListener("click",e=>{const t=e.target.closest("[data-a]");if(!t)return;const a=t.dataset.a,id=t.dataset.id;
 const find=()=>S.exp.find(x=>x.id===id);
 switch(a){
 case"tab":tab=id;FE=null;render();scrollTo(0,0);break;
 case"tog":open.has(id)?open.delete(id):open.add(id);render();break;
 case"cam":$("#fcam").click();break;case"pick":$("#fpick").click();break;
 case"man":E={manual:true,store:"",date:today(),items:[{name:"",qty:1,amt:0,cat:"食費"}]};editor();break;
 case"edit":{const x=find();E=JSON.parse(JSON.stringify(x));editor();break}
 case"del":if(confirm("この支出を削除しますか？")){S.exp=S.exp.filter(x=>x.id!==id);save();render()}break;
 case"alt":{const it=E.items[+id];it.amt=it.alt;delete it.alt;it.low=[];editor();break}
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
