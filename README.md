<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>くらし家計簿</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<style>
:root{--bg:#f4f6f8;--card:#fff;--ink:#24313b;--muted:#75818b;--line:#e6ebef;--main:#477b70;--main2:#e7f1ee;--accent:#e9a65b;--danger:#c85d5d}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
header{background:var(--main);color:white;padding:22px max(18px,calc((100% - 1000px)/2));}
header h1{font-size:22px;margin:0 0 5px}header p{margin:0;font-size:13px;opacity:.9}
main{max-width:1000px;margin:22px auto;padding:0 16px 40px}
.tabs{display:flex;gap:8px;overflow:auto;margin-bottom:18px}.tab{border:0;background:#e5e9eb;color:#52616b;padding:11px 16px;border-radius:12px;font-weight:700;white-space:nowrap;cursor:pointer}.tab.active{background:var(--main);color:#fff}
.panel{display:none}.panel.active{display:block}.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:18px;margin-bottom:14px;box-shadow:0 3px 12px #24313b08}
.summary{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}.metric small{color:var(--muted);display:block;margin-bottom:8px}.metric strong{font-size:clamp(19px,3vw,27px)}.progress{height:9px;background:#edf0f1;border-radius:20px;overflow:hidden;margin-top:12px}.progress span{display:block;height:100%;background:var(--main);width:0}
h2{font-size:18px;margin:0 0 15px}h3{font-size:15px;margin:0 0 12px}label{display:block;font-size:13px;color:#59656d;margin:10px 0 5px}
input,select,button{font:inherit}input,select{width:100%;padding:11px 12px;border:1px solid #dce2e5;border-radius:10px;background:white;color:var(--ink)}input:focus,select:focus{outline:2px solid #b7d2ca;border-color:var(--main)}
button.primary{background:var(--main);color:white;border:0;border-radius:10px;padding:11px 16px;font-weight:700;cursor:pointer;margin-top:12px}button.secondary{background:var(--main2);color:var(--main);border:0;border-radius:10px;padding:9px 12px;cursor:pointer;font-weight:650}button.delete{background:#fff0f0;color:var(--danger);border:0;border-radius:8px;padding:7px 10px;cursor:pointer}
.formgrid{display:grid;grid-template-columns:repeat(2,1fr);gap:0 12px}.wide{grid-column:1/-1}
table{width:100%;border-collapse:collapse;font-size:14px}th,td{text-align:left;padding:11px 8px;border-bottom:1px solid var(--line)}th{font-size:12px;color:var(--muted);font-weight:600}td.amount{text-align:right;font-weight:700;white-space:nowrap}
.rowhead{display:flex;justify-content:space-between;align-items:center;gap:10px}.muted{color:var(--muted);font-size:13px}.tag{display:inline-block;background:var(--main2);color:var(--main);padding:4px 8px;border-radius:20px;font-size:11px}
.chartbox{max-width:500px;margin:0 auto}.empty{text-align:center;color:var(--muted);padding:24px 8px;font-size:14px}
#receiptPreview{max-width:100%;max-height:220px;display:none;margin-top:12px;border-radius:10px}
.notice{background:#fff8e9;color:#755a2e;border-radius:10px;padding:11px 13px;font-size:12px;line-height:1.6;margin-top:12px}
@media(max-width:650px){main{margin-top:14px}.summary{grid-template-columns:1fr 1fr}.summary .metric:last-child{grid-column:1/-1}.formgrid{grid-template-columns:1fr}.wide{grid-column:auto}.card{padding:15px}table{font-size:12px}th,td{padding:9px 5px}}
</style>
</head>
<body>
<header><h1>くらし家計簿</h1><p>毎日の支出を記録して，お金の使い方を見える化</p></header>
<main>
<nav class="tabs">
<button class="tab active" data-tab="home">ホーム</button>
<button class="tab" data-tab="add">支出を記録</button>
<button class="tab" data-tab="receipt">レシート読取</button>
<button class="tab" data-tab="fixed">固定費</button>
<button class="tab" data-tab="analysis">分析・目標</button>
</nav>

<section id="home" class="panel active">
<div class="card">
<div class="rowhead"><h2>今月の家計</h2><span class="tag" id="monthLabel"></span></div>
<div class="summary">
<div class="metric"><small>今月の支出</small><strong id="total">¥0</strong></div>
<div class="metric"><small>予算残り</small><strong id="remaining">¥0</strong></div>
<div class="metric"><small>今月の予算</small><strong id="budgetLabel">¥0</strong></div>
</div>
<div class="progress"><span id="budgetBar"></span></div>
<p class="muted" id="budgetMessage">予算を設定すると進捗が表示されます．</p>
</div>
<div class="card"><div class="rowhead"><h2>最近の支出</h2><button class="secondary" onclick="showTab('add')">＋ 記録する</button></div><div id="recent"></div></div>
<div class="card"><h2>今月の支出内訳</h2><div class="chartbox"><canvas id="homeChart"></canvas></div><div id="homeChartEmpty" class="empty">支出を登録すると内訳が表示されます．</div></div>
</section>

<section id="add" class="panel">
<div class="card"><h2>支出を手動で記録</h2>
<form id="expenseForm" class="formgrid">
<div><label for="date">日付</label><input id="date" type="date" required></div>
<div><label for="amount">金額（円）</label><input id="amount" type="number" min="1" placeholder="例：1280" required></div>
<div><label for="category">カテゴリー</label><select id="category"><option>食費</option><option>日用品</option><option>交通費</option><option>趣味・娯楽</option><option>交際費</option><option>固定費</option><option>医療費</option><option>その他</option></select></div>
<div><label for="store">店名・内容</label><input id="store" placeholder="例：スーパー，昼食"></div>
<div class="wide"><button class="primary" type="submit">支出を登録する</button></div>
</form></div>
<div class="card"><h2>支出一覧</h2><div id="expenseList"></div></div>
</section>

<section id="receipt" class="panel">
<div class="card"><h2>レシートを読み取る</h2>
<p class="muted">レシート画像を選択すると文字を読み取ります．読み取り結果を確認してから家計簿に登録できます．</p>
<label for="receiptFile">レシート画像</label><input id="receiptFile" type="file" accept="image/*" capture="environment">
<img id="receiptPreview" alt="選択したレシート">
<button class="primary" id="ocrButton" type="button">画像から文字を読み取る</button>
<p class="muted" id="ocrStatus" aria-live="polite"></p>
<label for="ocrText">読み取り結果（必要に応じて修正）</label><textarea id="ocrText" rows="7" style="width:100%;padding:12px;border:1px solid #dce2e5;border-radius:10px;resize:vertical" placeholder="読み取った文字がここに表示されます"></textarea>
<div class="formgrid">
<div><label for="receiptAmount">支出金額（円）</label><input id="receiptAmount" type="number" min="1" placeholder="合計金額を入力"></div>
<div><label for="receiptStore">店名・内容</label><input id="receiptStore" placeholder="店名"></div>
</div>
<button class="primary" id="receiptSave" type="button">家計簿に登録する</button>
<div class="notice">読み取り精度は画像の明るさや印字状態によって変わります．金額は自動入力されない場合があるため，登録前に必ず確認してください．初回の文字認識には通信環境が必要です．</div>
</div>
</section>

<section id="fixed" class="panel">
<div class="card"><h2>毎月の固定費を登録</h2>
<form id="fixedForm" class="formgrid">
<div><label for="fixedName">項目</label><input id="fixedName" placeholder="例：家賃，動画配信サービス" required></div>
<div><label for="fixedAmount">月額（円）</label><input id="fixedAmount" type="number" min="1" placeholder="例：55000" required></div>
<div class="wide"><button class="primary" type="submit">固定費を追加する</button></div>
</form></div>
<div class="card"><h2>登録済みの固定費</h2><div id="fixedList"></div><p class="muted">固定費は毎月の支出見込みとして管理します．月の支出合計には，二重計上を防ぐため自動登録しません．</p></div>
</section>

<section id="analysis" class="panel">
<div class="card"><h2>予算・目標設定</h2>
<form id="budgetForm" class="formgrid">
<div><label for="budgetInput">毎月の支出予算（円）</label><input id="budgetInput" type="number" min="0" placeholder="例：130000"></div>
<div><label for="incomeInput">毎月の目標収入（円）</label><input id="incomeInput" type="number" min="0" placeholder="例：200000"></div>
<div class="wide"><button class="primary" type="submit">目標を保存する</button></div>
</form></div>
<div class="card"><h2>カテゴリー別の支出</h2><div class="chartbox"><canvas id="analysisChart"></canvas></div><div id="analysisEmpty" class="empty">支出データがありません．</div></div>
<div class="card"><h2>今月の状況</h2><div id="analysisSummary" class="muted"></div></div>
</section>
</main>
<script>
const KEY='kurashiKakeibo_v1';
let data=JSON.parse(localStorage.getItem(KEY)||'{"expenses":[],"fixed":[],"budget":0,"income":0}');
let homeChart=null,analysisChart=null;
const yen=n=>'¥'+Number(n||0).toLocaleString('ja-JP');
const monthKey=d=>d.slice(0,7);
const today=new Date();
document.getElementById('date').value=today.toISOString().slice(0,10);
document.getElementById('monthLabel').textContent=`${today.getFullYear()}年${today.getMonth()+1}月`;
function save(){localStorage.setItem(KEY,JSON.stringify(data));render()}
function thisMonth(){return data.expenses.filter(e=>monthKey(e.date)===today.toISOString().slice(0,7))}
function total(){return thisMonth().reduce((s,e)=>s+Number(e.amount),0)}
function showTab(id){document.querySelectorAll('.tab').forEach(b=>b.classList.toggle('active',b.dataset.tab===id));document.querySelectorAll('.panel').forEach(p=>p.classList.toggle('active',p.id===id));if(id==='analysis')drawChart('analysisChart');if(id==='home')drawChart('homeChart')}
document.querySelectorAll('.tab').forEach(b=>b.addEventListener('click',()=>showTab(b.dataset.tab)));
function render(){
 const m=thisMonth(),sum=total(),budget=Number(data.budget||0),remain=budget-sum;
 document.getElementById('total').textContent=yen(sum);document.getElementById('remaining').textContent=yen(remain);document.getElementById('budgetLabel').textContent=yen(budget);
 document.getElementById('remaining').style.color=remain<0?'var(--danger)':'var(--ink)';
 document.getElementById('budgetBar').style.width=budget?Math.min(100,sum/budget*100)+'%':'0%';
 document.getElementById('budgetMessage').textContent=budget?`予算の${Math.round(sum/budget*100)}%を使用しています．${remain<0?'予算を超過しています．':'無理のないペースで管理しましょう．'}`:'分析・目標から月の予算を設定できます．';
 const sorted=[...data.expenses].sort((a,b)=>b.date.localeCompare(a.date));
 const rows=arr=>arr.length?`<table><thead><tr><th>日付</th><th>内容</th><th>分類</th><th style="text-align:right">金額</th><th></th></tr></thead><tbody>${arr.map(e=>`<tr><td>${e.date}</td><td>${esc(e.store||'支出')}</td><td>${esc(e.category)}</td><td class="amount">${yen(e.amount)}</td><td><button class="delete" onclick="removeExpense('${e.id}')">削除</button></td></tr>`).join('')}</tbody></table>`:'<div class="empty">まだ支出が登録されていません．</div>';
 document.getElementById('recent').innerHTML=rows(sorted.slice(0,5));document.getElementById('expenseList').innerHTML=rows(sorted);
 document.getElementById('fixedList').innerHTML=data.fixed.length?`<table><thead><tr><th>項目</th><th style="text-align:right">月額</th><th></th></tr></thead><tbody>${data.fixed.map(f=>`<tr><td>${esc(f.name)}</td><td class="amount">${yen(f.amount)}</td><td><button class="delete" onclick="removeFixed('${f.id}')">削除</button></td></tr>`).join('')}</tbody></table><p><b>固定費合計：${yen(data.fixed.reduce((s,f)=>s+Number(f.amount),0))}/月</b></p>`:'<div class="empty">固定費はまだ登録されていません．</div>';
 document.getElementById('budgetInput').value=data.budget||'';document.getElementById('incomeInput').value=data.income||'';
 document.getElementById('analysisSummary').innerHTML=`今月の支出：<b>${yen(sum)}</b><br>固定費の登録額：<b>${yen(data.fixed.reduce((s,f)=>s+Number(f.amount),0))}</b><br>目標収入：<b>${yen(data.income)}</b><br>収入目標から支出を引いた金額：<b>${yen(Number(data.income||0)-sum)}</b>`;
 drawChart('homeChart');drawChart('analysisChart');
}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function removeExpense(id){data.expenses=data.expenses.filter(e=>e.id!==id);save()}
function removeFixed(id){data.fixed=data.fixed.filter(f=>f.id!==id);save()}
function drawChart(id){
 const groups={};thisMonth().forEach(e=>groups[e.category]=(groups[e.category]||0)+Number(e.amount));
 const labels=Object.keys(groups),values=Object.values(groups),emptyId=id==='homeChart'?'homeChartEmpty':'analysisEmpty';
 document.getElementById(emptyId).style.display=labels.length?'none':'block';
 const canvas=document.getElementById(id);if(!canvas)return;
 let old=id==='homeChart'?homeChart:analysisChart;if(old)old.destroy();
 if(!labels.length)return;
 const chart=new Chart(canvas,{type:'doughnut',data:{labels,datasets:[{data:values,backgroundColor:['#477b70','#e9a65b','#7e9db0','#c77d83','#a69ac4','#91ad79','#d2bc83','#8a9a9f'],borderWidth:2,borderColor:'#fff'}]},options:{responsive:true,plugins:{legend:{position:'bottom'},tooltip:{callbacks:{label:c=>`${c.label}：${yen(c.raw)}`}}}}});
 if(id==='homeChart')homeChart=chart;else analysisChart=chart;
}
document.getElementById('expenseForm').addEventListener('submit',e=>{e.preventDefault();data.expenses.push({id:crypto.randomUUID(),date:date.value,amount:Number(amount.value),category:category.value,store:store.value});e.target.reset();date.value=today.toISOString().slice(0,10);save()});
document.getElementById('fixedForm').addEventListener('submit',e=>{e.preventDefault();data.fixed.push({id:crypto.randomUUID(),name:fixedName.value,amount:Number(fixedAmount.value)});e.target.reset();save()});
document.getElementById('budgetForm').addEventListener('submit',e=>{e.preventDefault();data.budget=Number(budgetInput.value||0);data.income=Number(incomeInput.value||0);save();alert('目標を保存しました．')});
let receiptImage=null;
document.getElementById('receiptFile').addEventListener('change',e=>{const f=e.target.files[0];if(!f)return;receiptImage=f;const img=document.getElementById('receiptPreview');img.src=URL.createObjectURL(f);img.style.display='block';document.getElementById('ocrStatus').textContent='画像を選択しました．'});
document.getElementById('ocrButton').addEventListener('click',async()=>{if(!receiptImage){alert('先にレシート画像を選択してください．');return}const status=document.getElementById('ocrStatus');status.textContent='文字を読み取っています．画像によっては少し時間がかかります．';try{const result=await Tesseract.recognize(receiptImage,'jpn+eng',{logger:m=>{if(m.status==='recognizing text')status.textContent=`文字を読み取り中：${Math.round(m.progress*100)}%`}});document.getElementById('ocrText').value=result.data.text;const lines=result.data.text.split(/\n/).map(x=>x.trim()).filter(Boolean);document.getElementById('receiptStore').value=lines[0]||'';const nums=[...result.data.text.matchAll(/(?:合計|総計|TOTAL)[^\d]{0,8}([0-9,]{3,})/ig)];if(nums.length)document.getElementById('receiptAmount').value=nums[nums.length-1][1].replace(/,/g,'');status.textContent='読み取りが完了しました．金額と店名を確認してください．'}catch(err){status.textContent='読み取りに失敗しました．画像を変えて再度お試しください．';console.error(err)}});
document.getElementById('receiptSave').addEventListener('click',()=>{const a=Number(document.getElementById('receiptAmount').value);if(!a||a<1){alert('支出金額を確認してください．');return}data.expenses.push({id:crypto.randomUUID(),date:today.toISOString().slice(0,10),amount:a,category:'食費',store:document.getElementById('receiptStore').value||'レシート'});save();document.getElementById('receiptAmount').value='';document.getElementById('receiptStore').value='';document.getElementById('ocrText').value='';document.getElementById('ocrStatus').textContent='家計簿に登録しました．';showTab('home')});
render();
</script>
</body>
</html>
