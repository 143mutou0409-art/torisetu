<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>トリセツサーチ</title>
<meta name="claude:search" content="家電や電子機器の取扱説明書・保証書・レシートの写真と購入情報、メモをまとめて管理する製品カルテアプリ。保証期限を自動計算して期限が近い製品を知らせ、ひらがな・カタカナ・漢字の表記ゆれや1文字の打ち間違いがあっても製品を検索できる。登録年数・書類の種類・保証状態で一覧を絞り込める。白と落ち着いた青のスマートフォン向け書類管理ツール。">
<meta name="theme-color" content="#ffffff">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="トリセツサーチ">
<meta name="format-detection" content="telephone=no">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light dark;--bg:light-dark(#ffffff,#13171c);--soft:light-dark(#f3f6f9,#1a2027);--card:light-dark(#ffffff,#1a2027);--ink:light-dark(#1c2733,#e6ebf0);--sub:light-dark(#5b6876,#9ba8b5);--line:light-dark(#e2e7ed,#2b333c);--blue:light-dark(#2d5d8c,#86b4e2);--blueInk:light-dark(#ffffff,#0f1a26);--blueSoft:light-dark(#e8f0f8,#1c2b3a);--warn:light-dark(#a8540a,#f2a65a);--warnSoft:light-dark(#fff3e2,#3a2a16);--bad:light-dark(#b42318,#f28b7d);--badSoft:light-dark(#fdeceb,#3b1d1b);--shadow:light-dark(0 1px 3px rgba(20,40,70,.08),0 1px 3px rgba(0,0,0,.4))}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
html{overflow-x:hidden;-webkit-text-size-adjust:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 "Noto Sans JP","Hiragino Sans","Hiragino Kaku Gothic ProN","Yu Gothic UI",Meiryo,sans-serif;overflow-x:hidden;-webkit-tap-highlight-color:transparent;padding-left:env(safe-area-inset-left);padding-right:env(safe-area-inset-right)}
h1,h2,h3{margin:0;line-height:1.3}
button,input,select,textarea{font:inherit;color:inherit}
button,label,select{cursor:pointer;touch-action:manipulation}
:focus-visible{outline:3px solid var(--blue);outline-offset:2px}
img{display:block}
.hidden{display:none!important}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<style>
.top{position:sticky;top:0;z-index:20;background:var(--bg);border-bottom:1px solid var(--line);padding-top:env(safe-area-inset-top)}
.top .in{max-width:1080px;margin:0 auto;padding:10px 16px 10px}
.brand{display:flex;align-items:center;gap:10px;margin-bottom:8px;min-height:44px}
.brand svg{flex:none}
.brand h1{font-size:22px;font-weight:700;letter-spacing:.02em}
.brand .cnt{margin-left:auto;font-size:13px;color:var(--sub);white-space:nowrap}
.menu{width:44px;height:44px;border:0;border-radius:12px;background:transparent;color:var(--sub);display:grid;place-items:center;flex:none}
.menu:hover{background:var(--soft)}
.srow{display:flex;gap:8px}
.search{position:relative;flex:1}
.search svg{position:absolute;left:14px;top:50%;transform:translateY(-50%);color:var(--sub);pointer-events:none}
.search input{width:100%;height:52px;border:1.5px solid var(--line);border-radius:14px;background:var(--soft);padding:0 46px 0 44px;font-size:16px;outline:none;-webkit-appearance:none;appearance:none}
.search input:focus{border-color:var(--blue);background:var(--bg)}
.search input:placeholder-shown{padding-right:10px}
.search input::placeholder{font-size:15px;color:var(--sub)}
.search input::-webkit-search-cancel-button{display:none}
.search .x{position:absolute;right:4px;top:50%;transform:translateY(-50%);width:44px;height:44px;border:0;border-radius:10px;background:transparent;color:var(--sub);font-size:24px;line-height:1}
.fbtn{flex:none;height:52px;min-width:60px;padding:0 10px;border-radius:14px;border:1.5px solid var(--line);background:var(--bg);color:var(--blue);font-weight:700;font-size:14px;display:flex;align-items:center;gap:6px;position:relative}
@media(max-width:560px){.fbtn{flex-direction:column;justify-content:center;gap:0;font-size:11.5px;padding:0 8px}}
.fbtn[data-on=true]{background:var(--blue);border-color:var(--blue);color:var(--blueInk)}
.fbtn .n{position:absolute;top:-6px;right:-6px;min-width:22px;height:22px;border-radius:11px;background:var(--warn);color:#fff;font-size:12px;display:grid;place-items:center;padding:0 5px;border:2px solid var(--bg)}
.active{display:flex;gap:6px;align-items:center;margin:8px -16px 0;padding:0 16px 2px;overflow-x:auto;scrollbar-width:none;overscroll-behavior-x:contain}
.active::-webkit-scrollbar{display:none}
.achip,.aclear{flex:none}
.achip{height:36px;padding:0 6px 0 12px;border-radius:18px;border:0;background:var(--blueSoft);color:var(--blue);font-size:13.5px;font-weight:500;display:inline-flex;align-items:center;gap:2px;max-width:100%}
.achip span{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.achip b{font-size:18px;width:26px;text-align:center;font-weight:400}
.aclear{height:36px;border:0;background:transparent;color:var(--sub);font-size:13.5px;text-decoration:underline;padding:0 6px}
.bar2{position:sticky;top:0;z-index:20;background:var(--bg);border-bottom:1px solid var(--line);padding-top:env(safe-area-inset-top)}
.bar2 .in{max-width:1080px;margin:0 auto;padding:8px 10px;display:flex;align-items:center;gap:6px;min-height:60px}
.bar2 h2{font-size:17px;flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;text-align:center}
.ib{height:44px;min-width:44px;padding:0 12px;border:0;border-radius:12px;background:transparent;color:var(--blue);font-weight:500;display:inline-flex;align-items:center;gap:4px;font-size:16px;white-space:nowrap}
.ib:hover{background:var(--blueSoft)}
</style>
<header class="top" id="homeTop">
  <div class="in">
    <div class="brand">
      <svg width="30" height="30" viewBox="0 0 32 32" aria-hidden="true"><rect x="5" y="3" width="22" height="26" rx="4" fill="#2d5d8c"/><rect x="11" y="1" width="10" height="5" rx="2" fill="#9bb7d4"/><path d="M10 13h12M10 18h12M10 23h7" stroke="#fff" stroke-width="2.2" stroke-linecap="round"/></svg>
      <h1>トリセツサーチ</h1>
      <span class="cnt" id="count"></span>
      <button class="menu" id="menuBtn" aria-label="メニュー（デモデータの管理）"><svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><circle cx="5" cy="12" r="2"/><circle cx="12" cy="12" r="2"/><circle cx="19" cy="12" r="2"/></svg></button>
    </div>
    <div class="srow">
      <div class="search">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>
        <input id="q" type="search" inputmode="search" enterkeyhint="search" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" placeholder="製品名・メーカー・保管場所などで検索" aria-label="製品名・メーカー・保管場所などで検索">
        <button class="x hidden" id="qx" aria-label="検索をクリア">×</button>
      </div>
      <button class="fbtn" id="filterBtn" aria-label="絞り込み"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M4 6h16M7 12h10M10 18h4"/></svg><span class="t">絞り込み</span></button>
    </div>
    <div class="active hidden" id="active"></div>
  </div>
</header>

<style>
main{max-width:1080px;margin:0 auto;padding:14px 16px calc(120px + env(safe-area-inset-bottom))}
.notice{background:var(--warnSoft);color:var(--warn);border-radius:12px;padding:10px 14px;font-size:14px;margin-bottom:14px}
.alert{border:1.5px solid var(--warn);background:var(--warnSoft);border-radius:16px;padding:14px;margin-bottom:16px}
.alert h3{font-size:16px;color:var(--warn);display:flex;align-items:center;gap:8px;margin-bottom:8px}
.alert ul{list-style:none;margin:0;padding:0;display:grid;gap:8px}
.arow{display:flex;align-items:center;gap:12px;width:100%;border:0;background:var(--card);border-radius:12px;padding:8px;text-align:left;box-shadow:var(--shadow);min-height:64px}
.arow .th{width:48px;height:48px;border-radius:10px;flex:none;overflow:hidden}
.arow .th img{width:100%;height:100%;object-fit:cover}
.arow .th .ph-empty span{font-size:18px}
.arow .nm{flex:1;font-weight:500;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.arow .nm small{display:block;font-weight:400;color:var(--sub);font-size:13px}
.okline{font-size:14px;color:var(--sub);background:var(--soft);border-radius:12px;padding:10px 14px;margin-bottom:16px}
.rhead{display:flex;align-items:center;gap:10px;margin-bottom:12px;flex-wrap:wrap}
.rinfo{font-size:14px;color:var(--sub);flex:1 1 160px}
.rinfo b{color:var(--ink);font-size:16px}
.sort{height:44px;border:1.5px solid var(--line);border-radius:12px;background:var(--bg);padding:0 8px;font-size:14px;color:var(--sub);max-width:100%}
.fuzzy{font-size:13px;color:var(--sub);background:var(--soft);border-radius:10px;padding:8px 12px;margin:-4px 0 12px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
@media(min-width:620px){.grid{grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:16px}}
.card{border:1px solid var(--line);border-radius:16px;background:var(--card);overflow:hidden;text-align:left;padding:0;display:flex;flex-direction:column;box-shadow:var(--shadow);transition:transform .12s}
.card:active{transform:scale(.98)}
.card .ph{aspect-ratio:4/3;background:var(--soft);position:relative}
.card .ph img{width:100%;height:100%;object-fit:cover}
.card .bd{padding:10px 12px 12px;display:grid;gap:2px}
.card .nm{font-weight:700;font-size:15px;line-height:1.4;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;overflow-wrap:anywhere}
.card .mt{font-size:13px;color:var(--sub);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.card .hit{font-size:12px;color:var(--blue);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.card .bdg{position:absolute;left:8px;top:8px}
.card .demo{position:absolute;right:8px;bottom:8px;font-size:11px;font-weight:700;background:rgba(255,255,255,.92);color:#5b6876;border-radius:6px;padding:1px 6px}
.ph-empty{width:100%;height:100%;display:grid;place-items:center;color:var(--sub);background:var(--soft)}
.ph-empty span{font-size:28px;font-weight:700;color:var(--blue);opacity:.55}
.badge{display:inline-flex;align-items:center;height:26px;padding:0 10px;border-radius:13px;font-size:12.5px;font-weight:700;white-space:nowrap}
.b-soon{background:var(--warn);color:#fff}
.b-expired{background:var(--bad);color:#fff}
.b-ok{background:var(--blueSoft);color:var(--blue)}
.b-none{background:var(--soft);color:var(--sub)}
:root[data-theme=dark] .b-soon,:root[data-theme=dark] .b-expired{color:#16120e}
@media (prefers-color-scheme:dark){:root:not([data-theme=light]) .b-soon,:root:not([data-theme=light]) .b-expired{color:#16120e}}
.empty{text-align:center;padding:40px 12px;color:var(--sub)}
.empty h3{color:var(--ink);font-size:19px;margin:14px 0 6px}
.empty p{margin:0 0 18px}
.empty .btns{display:flex;gap:10px;justify-content:center;flex-wrap:wrap}
.steps{list-style:none;padding:0;margin:0 auto 22px;max-width:340px;text-align:left;display:grid;gap:8px}
.steps li{display:flex;gap:10px;align-items:center;background:var(--soft);border-radius:12px;padding:10px 12px;color:var(--ink);font-size:14.5px}
.steps li i{font-style:normal;flex:none;width:26px;height:26px;border-radius:13px;background:var(--blue);color:var(--blueInk);display:grid;place-items:center;font-size:13px;font-weight:700}
.btn{min-height:50px;padding:0 20px;border-radius:14px;border:1.5px solid var(--line);background:var(--bg);font-weight:500;display:inline-flex;align-items:center;justify-content:center;gap:8px;font-size:16px;text-align:center}
.btn.pri{background:var(--blue);border-color:var(--blue);color:var(--blueInk)}
.btn.dng{color:var(--bad)}
.btn.sm{min-height:46px;font-size:15px;padding:0 14px}
.btn:disabled{opacity:.45;cursor:default}
.fab{position:fixed;right:max(16px,calc(50% - 524px));bottom:calc(20px + env(safe-area-inset-bottom));z-index:30;height:58px;padding:0 22px 0 18px;border-radius:29px;border:0;background:var(--blue);color:var(--blueInk);font-weight:700;font-size:16px;display:flex;align-items:center;gap:8px;box-shadow:0 6px 18px rgba(30,60,100,.3)}
</style>
<main id="view" aria-live="polite"></main>
<button class="fab" id="fab"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg>製品を登録</button>

<style>
.hero{border-radius:18px;overflow:hidden;background:var(--soft);aspect-ratio:4/3;max-height:420px;width:100%;border:0;padding:0;display:block}
.hero img{width:100%;height:100%;object-fit:contain;background:var(--soft)}
.dlay{display:grid;gap:18px}
@media(min-width:820px){.dlay{grid-template-columns:minmax(0,5fr) minmax(0,6fr);align-items:start}.dlay > div:first-child{position:sticky;top:76px}}
.dname{font-size:26px;font-weight:700;margin:4px 0 2px;overflow-wrap:anywhere}
.dsub{color:var(--sub);font-size:15px;overflow-wrap:anywhere}
.wbox{border-radius:16px;padding:14px 16px;margin:14px 0;display:flex;align-items:center;gap:14px;flex-wrap:wrap}
.wbox.soon{background:var(--warnSoft)}.wbox.expired{background:var(--badSoft)}.wbox.ok{background:var(--blueSoft)}.wbox.none{background:var(--soft)}
.wbox .lb{font-size:13px;color:var(--sub)}
.wbox .v{font-size:20px;font-weight:700}
.wbox .days{margin-left:auto;text-align:right}
.wbox .days b{font-size:28px;line-height:1}
.soon .days{color:var(--warn)}.expired .days{color:var(--bad)}.ok .days{color:var(--blue)}
.info{margin:0;border-top:1px solid var(--line)}
.info div{display:grid;grid-template-columns:6.5em minmax(0,1fr);gap:8px;padding:12px 2px;border-bottom:1px solid var(--line)}
.info dt{color:var(--sub);font-size:14px}
.info dd{margin:0;overflow-wrap:anywhere}
.info .none{color:var(--sub)}
.loc{display:flex;gap:12px;align-items:center;background:var(--blueSoft);border-radius:16px;padding:14px 16px;margin:16px 0}
.loc svg{flex:none;color:var(--blue)}
.loc .lb{font-size:13px;color:var(--sub)}
.loc .v{font-weight:700;font-size:17px;overflow-wrap:anywhere}
.sec{margin-top:26px}
.sec h3{font-size:17px;margin-bottom:10px;display:flex;align-items:center;gap:8px}
.sec h3 small{font-weight:400;color:var(--sub);font-size:13px}
.docs{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px}
@media(min-width:620px){.docs{grid-template-columns:repeat(auto-fill,minmax(120px,1fr))}}
.doc{border:1px solid var(--line);border-radius:12px;overflow:hidden;background:var(--card);padding:0;text-align:left}
.doc .im{aspect-ratio:3/4;background:var(--soft)}
.doc .im img{width:100%;height:100%;object-fit:cover}
.doc .k{font-size:12.5px;padding:6px 8px 0;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.doc .n{font-size:11.5px;padding:0 8px 6px;color:var(--sub);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;min-height:6px}
.acts{display:flex;gap:10px;margin-top:28px;flex-wrap:wrap}
.acts .btn{flex:1 1 140px}
</style>

<style>
.memos{display:grid;gap:10px}
.mi{background:var(--soft);border-radius:14px;padding:12px 14px}
.mi .mh{display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin-bottom:4px}
.tag{font-size:12px;font-weight:700;border-radius:6px;padding:1px 8px;background:var(--blueSoft);color:var(--blue)}
.tag.t-不具合,.tag.t-使用上の注意{background:var(--warnSoft);color:var(--warn)}
.mi .dt{font-size:12px;color:var(--sub)}
.mi .tx{white-space:pre-wrap;overflow-wrap:anywhere}
.mi .ma{display:flex;gap:4px;justify-content:flex-end;margin:4px -8px -6px 0}
.mi .ma button{height:40px;border:0;background:transparent;color:var(--blue);font-size:14px;padding:0 10px;border-radius:10px}
.mi .ma button.del{color:var(--bad)}
.med{border:1.5px solid var(--blue);border-radius:14px;padding:12px;display:grid;gap:10px;background:var(--bg)}
.med .row{display:flex;gap:8px}
.med .row .btn{flex:1}
.addmemo{width:100%;margin-top:10px;border-style:dashed;color:var(--blue)}
.mempty{color:var(--sub);font-size:14.5px;background:var(--soft);border-radius:12px;padding:12px 14px}
</style>

<style>
.form{max-width:640px;margin:0 auto;display:grid;gap:16px}
.fs{border:1px solid var(--line);border-radius:18px;padding:16px;background:var(--card);display:grid;gap:14px}
.fs > h3{font-size:15px;color:var(--blue)}
.fld{display:grid;gap:6px}
.fld > label,.fld > .lab{font-size:14.5px;font-weight:500}
.req{font-size:11.5px;background:var(--blue);color:var(--blueInk);border-radius:6px;padding:1px 6px;margin-left:6px;font-weight:500;vertical-align:1px}
.opt{font-size:12px;color:var(--sub);font-weight:400;margin-left:6px}
.inp{width:100%;height:52px;border:1.5px solid var(--line);border-radius:12px;background:var(--bg);padding:0 14px;font-size:16px;outline:none;-webkit-appearance:none;appearance:none}
select.inp{padding-right:28px;background-image:linear-gradient(45deg,transparent 50%,var(--sub) 50%),linear-gradient(135deg,var(--sub) 50%,transparent 50%);background-position:calc(100% - 16px) 50%,calc(100% - 11px) 50%;background-size:5px 5px;background-repeat:no-repeat}
input[type=date].inp{display:flex;align-items:center;min-height:52px;line-height:52px}
textarea.inp{height:auto;min-height:110px;padding:12px 14px;resize:vertical;line-height:1.6}
.inp:focus{border-color:var(--blue)}
.inp.err{border-color:var(--bad)}
.hint{font-size:13px;color:var(--sub)}
.errmsg{font-size:13px;color:var(--bad)}
.rowi{display:flex;gap:8px}
.rowi .inp{flex:1}
.seg{display:flex;flex-wrap:wrap;gap:6px}
.seg button{min-height:44px;padding:0 14px;border-radius:22px;border:1.5px solid var(--line);background:var(--bg);font-size:14.5px}
.seg button[aria-pressed=true]{background:var(--blue);border-color:var(--blue);color:var(--blueInk);font-weight:500}
.calc{background:var(--blueSoft);border-radius:12px;padding:10px 14px;font-size:14.5px}
.calc b{font-size:16px}
.pp{display:flex;gap:14px;align-items:center}
.pp .pv{width:112px;height:112px;border-radius:16px;overflow:hidden;flex:none;background:var(--soft);display:grid;place-items:center;color:var(--sub);position:relative}
.pp .pv img{width:100%;height:100%;object-fit:cover}
.pbtns{display:grid;gap:8px;flex:1}
.pbtns .btn{width:100%}
.filebtn{position:relative;overflow:hidden}
.filebtn input{position:absolute;inset:0;opacity:0;cursor:pointer;font-size:0;width:100%}
.rm{position:absolute;right:4px;top:4px;width:36px;height:36px;border-radius:18px;border:0;background:rgba(0,0,0,.62);color:#fff;font-size:20px;line-height:1;display:grid;place-items:center}
.dlist{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
@media(min-width:520px){.dlist{grid-template-columns:repeat(3,minmax(0,1fr))}}
.ditem{border:1px solid var(--line);border-radius:12px;overflow:hidden;position:relative;background:var(--bg)}
.ditem .im{aspect-ratio:3/4;background:var(--soft)}
.ditem .im img{width:100%;height:100%;object-fit:cover}
.ditem select{width:100%;border:0;border-top:1px solid var(--line);height:44px;background:var(--bg);font-size:14px;padding:0 8px}
.sugg{display:flex;flex-wrap:wrap;gap:6px}
.sugg button{min-height:40px;padding:0 12px;border-radius:20px;border:1px dashed var(--line);background:var(--soft);font-size:13.5px;color:var(--sub)}
.save{position:sticky;bottom:0;z-index:15;background:var(--bg);border-top:1px solid var(--line);padding:12px 16px calc(12px + env(safe-area-inset-bottom));margin:0 -16px calc(-120px - env(safe-area-inset-bottom));display:flex;gap:10px;justify-content:center}
.save .btn{flex:1;max-width:300px}
.busy{position:fixed;inset:0;z-index:90;background:rgba(10,20,30,.35);display:grid;place-items:center;color:#fff;font-weight:500}
.busy div{background:rgba(20,30,45,.92);padding:16px 22px;border-radius:14px}
</style>

<style>
.sh-ov{position:fixed;inset:0;z-index:60;background:rgba(10,20,30,.45);display:flex;align-items:flex-end;justify-content:center;animation:fade .15s}
.sh{background:var(--bg);width:100%;max-width:560px;max-height:90vh;max-height:90dvh;border-radius:20px 20px 0 0;display:flex;flex-direction:column;animation:up .2s ease-out}
@media(min-width:700px){.sh-ov{align-items:center;padding:20px}.sh{border-radius:20px}}
@keyframes up{from{transform:translateY(40px);opacity:.6}}
@keyframes fade{from{opacity:0}}
.sh-h{padding:14px 10px 6px 18px;display:flex;align-items:center;gap:8px}
.sh-h h3{flex:1;font-size:18px}
.sh-x{width:44px;height:44px;border:0;border-radius:12px;background:transparent;font-size:26px;color:var(--sub);line-height:1}
.sh-b{overflow:auto;padding:4px 18px 16px;overscroll-behavior:contain;-webkit-overflow-scrolling:touch}
.sh-f{padding:12px 18px calc(12px + env(safe-area-inset-bottom));border-top:1px solid var(--line);display:flex;gap:10px}
.sh-f .btn{flex:1}
.fg{margin-bottom:18px}
.fg h4{margin:0 0 2px;font-size:15px}
.fg p{margin:0 0 8px;font-size:12.5px;color:var(--sub)}
.pvimg{width:100%;max-height:52vh;object-fit:contain;border-radius:14px;background:var(--soft)}
.pvgrid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;margin-bottom:16px}
.pvgrid img{width:100%;aspect-ratio:3/4;object-fit:cover;border-radius:10px;background:var(--soft)}
.pvgrid.one{grid-template-columns:minmax(0,1fr)}
.pvgrid.one img{aspect-ratio:auto;max-height:40vh;object-fit:contain}
.kinds{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px}
.kinds button{min-height:64px;border-radius:14px;border:1.5px solid var(--line);background:var(--bg);font-size:14.5px;font-weight:500;padding:6px 4px;line-height:1.3}
.kinds button small{display:block;font-size:11px;color:var(--sub);font-weight:400}
.kinds button[aria-pressed=true]{background:var(--blue);border-color:var(--blue);color:var(--blueInk)}
.kinds button[aria-pressed=true] small{color:inherit;opacity:.85}
.mlist{display:grid;gap:8px}
.mlist .btn{width:100%;justify-content:flex-start;text-align:left}
.mlist .btn small{margin-left:auto;font-size:12.5px;color:var(--sub);font-weight:400}
.stat{background:var(--soft);border-radius:12px;padding:10px 14px;font-size:14px;margin-bottom:14px}
</style>

<style>
.lb-ov{position:fixed;inset:0;z-index:70;background:#0b0f14;display:flex;flex-direction:column;color:#fff}
.lb-top{display:flex;align-items:center;gap:8px;padding:10px;padding-top:max(10px,env(safe-area-inset-top))}
.lb-top .t{flex:1;font-weight:500;text-align:center;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.lb-top button,.lb-nav button{height:44px;min-width:44px;border:0;border-radius:12px;background:rgba(255,255,255,.14);color:#fff;font-size:16px;padding:0 14px}
.lb-img{flex:1;overflow:auto;display:flex;align-items:center;justify-content:center;touch-action:pan-x pan-y pinch-zoom}
.lb-img img{max-width:100%;max-height:100%;object-fit:contain;cursor:zoom-in}
.lb-img.zoom{display:block}
.lb-img.zoom img{max-width:none;max-height:none;width:220%;cursor:zoom-out}
.lb-nav{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 12px calc(12px + env(safe-area-inset-bottom))}
.lb-nav span{font-size:13px;opacity:.75;text-align:center;flex:1}
.modal{position:fixed;inset:0;z-index:80;background:rgba(10,20,30,.45);display:grid;place-items:center;padding:20px}
.modal .box{background:var(--bg);border-radius:18px;padding:22px;max-width:380px;width:100%;box-shadow:0 10px 40px rgba(0,0,0,.25)}
.modal h3{font-size:18px;margin-bottom:8px}
.modal p{margin:0 0 18px;color:var(--sub);font-size:15px}
.modal .row{display:flex;gap:10px}
.modal .row .btn{flex:1}
.toast{position:fixed;left:50%;bottom:calc(92px + env(safe-area-inset-bottom));transform:translateX(-50%);z-index:95;background:#1f2b38;color:#fff;padding:12px 18px;border-radius:12px;font-size:15px;box-shadow:0 6px 20px rgba(0,0,0,.25);width:max-content;max-width:calc(100vw - 32px)}
</style>

<script>
{
const $ = s => document.querySelector(s);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 8);
const view = $('#view');

/* ================= 保存（IndexedDB） ================= */
let db = null, items = [];
const mem = new Map();
function openDB() {
  return new Promise(res => {
    try {
      const r = indexedDB.open('monokarte', 1);
      r.onupgradeneeded = () => { r.result.createObjectStore('products', { keyPath: 'id' }); };
      r.onsuccess = () => res(r.result);
      r.onerror = () => res(null);
      r.onblocked = () => res(null);
    } catch (e) { res(null); }
  });
}
function tx(mode, fn) {
  return new Promise((res, rej) => {
    const t = db.transaction('products', mode);
    const req = fn(t.objectStore('products'));
    t.oncomplete = () => res(req && req.result);
    t.onerror = () => rej(t.error);
    t.onabort = () => rej(t.error);
  });
}
const dbAll = async () => db ? tx('readonly', s => s.getAll()) : [...mem.values()];
const dbPut = async p => { if (db) await tx('readwrite', s => s.put(p)); else mem.set(p.id, p); };
const dbDel = async id => { if (db) await tx('readwrite', s => s.delete(id)); else mem.delete(id); };
async function saveItem(p) {
  await dbPut(p);
  const i = items.findIndex(x => x.id === p.id);
  if (i >= 0) items[i] = p; else items.push(p);
}

/* ================= 日付・保証 ================= */
const pad = n => String(n).padStart(2, '0');
const ymd = d => `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
const todayStr = () => ymd(new Date());
const parseD = s => { const [y, m, d] = s.split('-').map(Number); return new Date(y, m - 1, d); };
const jp = d => `${d.getFullYear()}年${d.getMonth() + 1}月${d.getDate()}日`;
const wLabel = m => m % 12 === 0 ? `${m / 12}年` : `${m}ヶ月`;
function expiry(p) {
  if (!p.purchaseDate || !p.warrantyMonths) return null;
  const b = parseD(p.purchaseDate);
  const t = new Date(b.getFullYear(), b.getMonth() + p.warrantyMonths, 1);
  const last = new Date(t.getFullYear(), t.getMonth() + 1, 0).getDate();
  t.setDate(Math.min(b.getDate(), last));
  t.setDate(t.getDate() - 1); // 購入日を1日目として数えた最終日
  return t;
}
function status(p) {
  const e = expiry(p);
  if (!e) return { k: 'none' };
  const days = Math.round((e - parseD(todayStr())) / 864e5);
  return { k: days < 0 ? 'expired' : days <= 30 ? 'soon' : 'ok', days, e };
}
function badge(st) {
  if (st.k === 'expired') return '<span class="badge b-expired">保証期限切れ</span>';
  if (st.k === 'soon') return `<span class="badge b-soon">${st.days === 0 ? '本日まで' : `残り${st.days}日`}</span>`;
  if (st.k === 'ok') return `<span class="badge b-ok">保証中 あと${st.days}日</span>`;
  return '<span class="badge b-none">保証期間未登録</span>';
}
const baseDate = p => p.purchaseDate ? parseD(p.purchaseDate) : (d => new Date(d.getFullYear(), d.getMonth(), d.getDate()))(new Date(p.createdAt || Date.now()));
const yearsAgo = n => { const t = parseD(todayStr()); t.setFullYear(t.getFullYear() - n); return t; };

/* ================= 読みがな辞書（漢字→ひらがな） =================
   登録時の入力を増やさず、登録済みの漢字を内部で読みに変換して検索に使う。
   W: 単語単位の読み（優先）、K: 漢字1字の代表的な読み（辞書にない熟語の推定用） */
const W = new Map(`洗濯機:せんたくき,洗濯:せんたく,乾燥機:かんそうき,衣類乾燥機:いるいかんそうき,洗濯乾燥機:せんたくかんそうき,冷蔵庫:れいぞうこ,冷凍庫:れいとうこ,冷凍冷蔵庫:れいとうれいぞうこ,電子:でんし,掃除機:そうじき,掃除:そうじ,炊飯器:すいはんき,食洗機:しょくせんき,食器洗い乾燥機:しょっきあらいかんそうき,食器洗い:しょっきあらい,食器:しょっき,扇風機:せんぷうき,加湿器:かしつき,除湿機:じょしつき,空気清浄機:くうきせいじょうき,換気扇:かんきせん,照明:しょうめい,給湯器:きゅうとうき,温水洗浄便座:おんすいせんじょうべんざ,湯沸かし:ゆわかし,時計:とけい,腕時計:うでどけい,自転車:じてんしゃ,携帯電話:けいたいでんわ,携帯:けいたい,電話:でんわ,冷暖房:れいだんぼう,暖房:だんぼう,冷房:れいぼう,床暖房:ゆかだんぼう,電気毛布:でんきもうふ,毛布:もうふ,布団乾燥機:ふとんかんそうき,布団:ふとん,炬燵:こたつ,浄水器:じょうすいき,家電:かでん,電池:でんち,充電器:じゅうでんき,体重計:たいじゅうけい,体組成計:たいそせいけい,血圧計:けつあつけい,体温計:たいおんけい,歯:は,歯ブラシ:はぶらし,髭剃り:ひげそり,眼鏡:めがね,机:つくえ,椅子:いす,棚:たな,本棚:ほんだな,戸棚:とだな,箱:はこ,元箱:もとばこ,外箱:そとばこ,引き出し:ひきだし,引出し:ひきだし,引出:ひきだし,押し入れ:おしいれ,押入れ:おしいれ,押入:おしいれ,物置:ものおき,書類:しょるい,居間:いま,台所:だいどころ,寝室:しんしつ,玄関:げんかん,洗面所:せんめんじょ,浴室:よくしつ,風呂:ふろ,子供部屋:こどもべや,部屋:へや,書斎:しょさい,和室:わしつ,二階:にかい,一階:いっかい,上段:じょうだん,中段:ちゅうだん,下段:げだん,上:うえ,下:した,横:よこ,奥:おく,右:みぎ,左:ひだり,前:まえ,後ろ:うしろ,中:なか,隣:となり,裏:うら,窓:まど,壁:かべ,袋:ふくろ,封筒:ふうとう,台:だい,保証書:ほしょうしょ,保証:ほしょう,取扱説明書:とりあつかいせつめいしょ,取り扱い説明書:とりあつかいせつめいしょ,取扱い説明書:とりあつかいせつめいしょ,取扱:とりあつかい,取り扱い:とりあつかい,取扱い:とりあつかい,説明書:せつめいしょ,領収書:りょうしゅうしょ,納品書:のうひんしょ,購入証明書:こうにゅうしょうめいしょ,証明書:しょうめいしょ,延長保証:えんちょうほしょう,修理:しゅうり,故障:こしょう,不具合:ふぐあい,点検:てんけん,交換:こうかん,部品:ぶひん,消耗品:しょうもうひん,注意:ちゅうい,購入:こうにゅう,購入店:こうにゅうてん,設置:せっち,工事:こうじ,業者:ぎょうしゃ,連絡先:れんらくさき,異音:いおん,水漏れ:みずもれ,水:みず,音:おと,色:いろ,白:しろ,黒:くろ,赤:あか,青:あお,室外機:しつがいき,室内機:しつないき,手入れ:ていれ,型番:かたばん,型:がた,品番:ひんばん,本体:ほんたい,付属品:ふぞくひん,鍵:かぎ,家:いえ,車:くるま,傘:かさ,靴:くつ,鞄:かばん,鍋:なべ,包丁:ほうちょう,子供:こども,冬:ふゆ,夏:なつ,古い:ふるい,新しい:あたらしい,使い方:つかいかた,動かない:うごかない,止まる:とまる,壊れ:こわれ,割れ:われ,汚れ:よごれ,匂い:におい,臭い:におい,冷え:ひえ,映らない:うつらない,電源:でんげん,画面:がめん,日立:ひたち,東芝:とうしば,三菱:みつびし,三菱電機:みつびしでんき,象印:ぞうじるし,富士通:ふじつう,任天堂:にんてんどう,松下:まつした,山善:やまぜん,無印良品:むじるしりょうひん,無印:むじるし,三洋:さんよう,船井:ふない,京:きょう,大金:だいきん,長府:ちょうふ,日本:にほん,株式会社:かぶしきがいしゃ,電機:でんき,電器:でんき,工業:こうぎょう,製作所:せいさくしょ,年:ねん,日:にち,店:みせ,駅前:えきまえ,量販店:りょうはんてん,電気屋:でんきや,屋:や,物:もの,者:しゃ,方:ほう,所:しょ,人:ひと,手:て,口:くち,目:め,足:あし,肩:かた,頭:あたま,外:そと,内:うち,声:こえ,金:きん,小:しょう,大:だい,新:しん,旧:きゅう`.split(',').map(x => x.split(':')));
const K = new Map();
`亜あ愛あい悪あく圧あつ安あん案あん暗あん以い衣い位い囲い医い委い意い移い胃い違い異い維い域いき育いく一いち引いん印いん員いん因いん院いん飲いん右う宇う羽う雨う運うん雲うん営えい映えい英えい栄えい永えい泳えい衛えい液えき益えき駅えき円えん園えん遠えん塩えん演えん延えん沿えん煙えん王おう央おう応おう往おう横おう黄おう屋おく億おく音おん温おん恩おん下か化か火か加か可か仮か価か何か花か科か夏か家か荷か過か歌か課か貨か画が芽が賀が介かい会かい回かい快かい改かい海かい界かい械かい開かい階かい解かい灰かい外がい害がい街がい各かく角かく拡かく革かく格かく確かく覚かく閣かく学がく楽がく額がく割かつ活かつ括かつ株かぶ刊かん完かん官かん巻かん看かん寒かん間かん幹かん感かん漢かん管かん関かん館かん観かん換かん乾かん缶かん簡かん丸がん岸がん岩がん顔がん眼がん願がん企き危き机き気き汽き季き紀き記き起き帰き基き寄き規き期き器き機き旗き貴き揮き技ぎ義ぎ議ぎ客きゃく逆ぎゃく九きゅう久きゅう休きゅう吸きゅう求きゅう究きゅう急きゅう級きゅう給きゅう球きゅう旧きゅう牛ぎゅう去きょ居きょ許きょ魚ぎょ漁ぎょ京きょう共きょう協きょう供きょう胸きょう強きょう教きょう境きょう橋きょう鏡きょう競きょう業ぎょう曲きょく局きょく極きょく玉ぎょく均きん近きん金きん筋きん勤きん禁きん銀ぎん区く苦く具ぐ空くう君くん訓くん軍ぐん群ぐん兄けい形けい系けい型けい計けい係けい径けい経けい敬けい景けい軽けい警けい携けい芸げい劇げき欠けつ血けつ決けつ結けつ潔けつ月げつ件けん見けん券けん建けん研けん県けん健けん険けん検けん権けん憲けん験けん犬けん元げん言げん限げん原げん現げん源げん減げん個こ古こ戸こ呼こ固こ故こ庫こ湖こ五ご午ご後ご語ご誤ご護ご互ご口こう工こう公こう広こう功こう好こう交こう光こう向こう考こう行こう孝こう効こう幸こう厚こう校こう耕こう航こう降こう高こう康こう港こう鉱こう構こう講こう購こう稿こう号ごう合ごう告こく谷こく国こく黒こく穀こく骨こつ今こん困こん根こん混こん左さ差さ査さ砂さ座ざ再さい才さい災さい妻さい採さい済さい祭さい細さい菜さい最さい裁さい際さい在ざい材ざい財ざい罪ざい剤ざい作さく昨さく策さく冊さつ札さつ刷さつ察さつ雑ざつ三さん山さん参さん産さん散さん算さん酸さん賛さん残ざん士し子し支し止し氏し仕し史し司し四し市し矢し死し糸し至し私し使し始し姉し枝し姿し思し指し師し紙し視し詞し歯し試し詩し資し飼し誌し示じ字じ寺じ次じ耳じ自じ似じ児じ事じ治じ持じ時じ除じょ式しき識しき七しち失しつ室しつ質しつ湿しつ実じつ写しゃ社しゃ車しゃ舎しゃ者しゃ射しゃ謝しゃ尺しゃく借しゃく若じゃく弱じゃく手しゅ主しゅ守しゅ取しゅ首しゅ種しゅ酒しゅ受じゅ授じゅ樹じゅ収しゅう州しゅう舟しゅう秀しゅう周しゅう宗しゅう拾しゅう秋しゅう修しゅう終しゅう習しゅう週しゅう集しゅう衆しゅう十じゅう住じゅう重じゅう従じゅう縦じゅう充じゅう柔じゅう汁じゅう宿しゅく祝しゅく縮しゅく熟じゅく出しゅつ述じゅつ術じゅつ春しゅん純じゅん順じゅん準じゅん処しょ初しょ所しょ書しょ暑しょ署しょ諸しょ女じょ助じょ序じょ小しょう少しょう正しょう生しょう床しょう招しょう承しょう昭しょう消しょう将しょう笑しょう唱しょう商しょう章しょう勝しょう焼しょう証しょう象しょう傷しょう照しょう障しょう賞しょう省しょう松しょう称しょう紹しょう詳しょう粧しょう晶しょう上じょう条じょう状じょう乗じょう城じょう常じょう情じょう場じょう蒸じょう浄じょう錠じょう植しょく織しょく職しょく色しょく食しょく触しょく飾しょく心しん申しん臣しん身しん信しん神しん真しん針しん深しん進しん森しん新しん親しん寝しん振しん浸しん人じん仁じん図ず水すい垂すい推すい炊すい吹すい数すう寸すん世せ成せい西せい声せい制せい性せい青せい政せい星せい清せい晴せい勢せい聖せい誠せい精せい製せい静せい整せい税ぜい夕せき石せき赤せき昔せき席せき責せき積せき績せき切せつ折せつ接せつ設せつ雪せつ節せつ説せつ絶ぜつ千せん川せん先せん宣せん専せん泉せん浅せん洗せん染せん船せん戦せん線せん選せん銭せん扇せん栓せん全ぜん前ぜん善ぜん然ぜん祖そ素そ組そ早そう争そう走そう送そう相そう草そう倉そう層そう想そう総そう操そう窓そう創そう装そう掃そう燥そう双そう造ぞう像ぞう増ぞう蔵ぞう臓ぞう則そく束そく足そく息そく速そく測そく側そく族ぞく続ぞく属ぞく卒そつ存そん村そん孫そん損そん尊そん他た多た太た打だ体たい対たい待たい退たい帯たい貸たい隊たい態たい台だい大だい代だい第だい題だい宅たく濯たく卓たく託たく達たつ単たん炭たん担たん探たん短たん誕たん団だん男だん段だん断だん暖だん談だん弾だん地ち池ち知ち値ち置ち竹ちく築ちく茶ちゃ着ちゃく中ちゅう仲ちゅう虫ちゅう宙ちゅう忠ちゅう注ちゅう昼ちゅう柱ちゅう駐ちゅう丁ちょう庁ちょう兆ちょう町ちょう長ちょう帳ちょう張ちょう頂ちょう鳥ちょう朝ちょう腸ちょう潮ちょう調ちょう超ちょう直ちょく賃ちん通つう低てい定てい底てい庭てい停てい提てい程てい弟てい敵てき適てき的てき笛てき鉄てつ典てん店てん点てん展てん転てん天てん添てん田でん伝でん電でん殿でん土ど度ど努ど刀とう冬とう当とう投とう豆とう東とう灯とう島とう討とう湯とう登とう答とう等とう統とう糖とう頭とう凍とう透とう同どう動どう堂どう童どう道どう働どう銅どう導どう胴どう特とく得とく徳とく読どく独どく毒どく内ない南なん難なん二に肉にく日にち入にゅう乳にゅう任にん認にん熱ねつ年ねん念ねん燃ねん能のう脳のう農のう納のう波は派は破は馬ば拝はい背はい肺はい配はい敗はい俳はい排はい売ばい倍ばい買ばい梅ばい白はく博はく薄はく麦ばく八はち発はつ髪はつ半はん犯はん判はん坂はん板はん版はん班はん飯はん販はん搬はん範はん番ばん晩ばん盤ばん比ひ皮ひ否ひ批ひ肥ひ非ひ飛ひ費ひ悲ひ被ひ避ひ美び備び鼻び必ひつ筆ひつ百ひゃく氷ひょう表ひょう票ひょう評ひょう標ひょう病びょう秒びょう品ひん貧ひん不ふ夫ふ父ふ付ふ布ふ府ふ負ふ婦ふ富ふ普ふ部ぶ武ぶ舞ぶ風ふう封ふう副ふく復ふく服ふく福ふく複ふく腹ふく物ぶつ仏ぶつ分ぶん文ぶん聞ぶん粉ふん噴ふん兵へい平へい並へい閉へい米べい別べつ片へん辺へん返へん変へん編へん便べん勉べん弁べん保ほ補ほ歩ほ母ぼ墓ぼ方ほう包ほう宝ほう放ほう法ほう報ほう豊ほう訪ほう防ぼう望ぼう貿ぼう暴ぼう棒ぼう房ぼう北ほく牧ぼく木もく本ほん毎まい妹まい枚まい末まつ満まん万まん未み味み密みつ民みん眠みん務む無む夢む名めい命めい明めい迷めい鳴めい面めん綿めん免めん毛もう目もく問もん門もん夜や野や役やく約やく薬やく訳やく油ゆ輸ゆ由ゆ友ゆう有ゆう勇ゆう郵ゆう遊ゆう雄ゆう優ゆう予よ余よ預よ用よう羊よう洋よう要よう容よう葉よう陽よう様よう養よう曜よう浴よく欲よく翌よく来らい落らく絡らく乱らん卵らん覧らん利り里り理り裏り陸りく立りつ律りつ率りつ略りゃく流りゅう留りゅう粒りゅう旅りょ両りょう良りょう料りょう量りょう領りょう療りょう力りょく緑りょく林りん輪りん臨りん類るい令れい礼れい冷れい例れい励れい歴れき列れつ練れん連れん炉ろ路ろ録ろく六ろく労ろう老ろう朗ろう和わ話わ湾わん腕わん汎はん芝しば菱りょう狭きょう域いき拭しょく剃てい`.replace(/(\p{Script=Han})(\p{Script=Hiragana}+)/gu, (_, k, r) => { if (!K.has(k)) K.set(k, r); return ''; });
const WMAX = Math.max(...[...W.keys()].map(k => k.length));
const isHan = c => /\p{Script=Han}/u.test(c);
function toReading(s) {
  s = String(s || '').normalize('NFKC');
  let out = '', prev = '';
  for (let i = 0; i < s.length;) {
    const c = s[i];
    if (c === '々') { out += prev; i++; continue; }
    if (isHan(c)) {
      let hit = false;
      for (let L = Math.min(WMAX, s.length - i); L >= 1; L--) {
        const w = s.substr(i, L);
        // 1字の訓読み（上→うえ等）は単独で使われているときだけ。熟語の一部なら音読みを優先
        if (L === 1 && K.has(c) && (isHan(s[i - 1] || '') || isHan(s[i + 1] || ''))) continue;
        if (W.has(w)) { out += W.get(w); prev = W.get(w); i += L; hit = true; break; }
      }
      if (hit) continue;
      if (K.has(c)) { out += K.get(c); prev = K.get(c); i++; continue; }
    }
    out += c; prev = c; i++;
  }
  return out;
}

/* ================= 正規化・あいまい検索 ================= */
const SMALL = { 'ぁ':'あ','ぃ':'い','ぅ':'う','ぇ':'え','ぉ':'お','っ':'つ','ゃ':'や','ゅ':'ゆ','ょ':'よ','ゎ':'わ','ゕ':'か','ゖ':'け' };
// 長音「ー」は直前の母音に置き換える（ソニー→そにい、コード→こうど）。漢字の読み（こう・せい）と揃えるため、お段は「う」、え段は「い」
const VOW = {};
[['あかさたなはまやらわがざだばぱ', 'あ'], ['いきしちにひみりぎじぢびぴ', 'い'], ['うくすつぬふむゆるぐずづぶぷゔ', 'う'], ['えけせてねへめれげぜでべぺ', 'い'], ['おこそとのほもよろをごぞどぼぽ', 'う']].forEach(([cs, v]) => [...cs].forEach(c => VOW[c] = v));
const norm = s => String(s || '').normalize('NFKC').toLowerCase()
  .replace(/[ァ-ヶ]/g, c => String.fromCharCode(c.charCodeAt(0) - 0x60))
  .replace(/[ぁぃぅぇぉっゃゅょゎゕゖ]/g, c => SMALL[c])
  .replace(/([ぁ-ゖ])[ー〜～]+/g, (_, c) => c + (VOW[c] || ''))
  .replace(/[\n\r,，、。:：;；()（）「」『』【】\[\]!！?？]+/g, '|')   // 文の区切り（あいまい一致が文をまたがないように）
  .replace(/[\s\-‐－ー〜~～_・.\/'"＃#]/g, '');
// p（検索語）と t の任意の部分文字列との最小編集距離（Sellersのアルゴリズム）
function subDist(p, t) {
  const m = p.length;
  let prev = Array.from({ length: m + 1 }, (_, i) => i), best = m;
  for (let j = 1; j <= t.length; j++) {
    const cur = [0];
    for (let i = 1; i <= m; i++) cur[i] = Math.min(prev[i] + 1, cur[i - 1] + 1, prev[i - 1] + (p[i - 1] === t[j - 1] ? 0 : 1));
    if (cur[m] < best) best = cur[m];
    if (best === 0) return 0;
    prev = cur;
  }
  return best;
}
// 同じ長さの区間で、置き換わった文字数の最小値（4〜5文字の語用：脱字・余計な字は数えない）
function subHam(p, t) {
  let best = p.length;
  for (let i = 0; i + p.length <= t.length; i++) {
    let d = 0;
    for (let j = 0; j < p.length && d < best; j++) if (p[j] !== t[i + j]) d++;
    if (d < best) best = d;
    if (!best) break;
  }
  return best;
}
// 誤検索を防ぐための許容量：3文字以下は完全一致のみ／4〜5文字は1文字の置き換えのみ／6文字以上は1文字の置き換え・脱字・余計な字／9文字以上は2文字まで。数字を含む語は対象外。
const allowedDist = t => (t.length < 4 || /\d/.test(t)) ? 0 : t.length >= 9 ? 2 : 1;
const fuzzyDist = (p, t) => p.length < 6 ? subHam(p, t) : subDist(p, t);
const DOC_LABEL = { '保証書': '保証書', '取扱説明書': '取扱説明書', 'その他': 'その他' };
const idxCache = new Map();
function indexOf(p) {
  const key = `${p.updatedAt}|${todayStr()}`;
  const c = idxCache.get(p.id);
  if (c && c.key === key) return c.f;
  const st = status(p);
  const extra = [];
  if (p.purchaseDate) { const [y, m, d] = p.purchaseDate.split('-'); extra.push(p.purchaseDate, `${y}/${+m}/${+d}`, `${y}年${+m}月${+d}日`, `${y}年${+m}月`); }
  if (p.warrantyMonths) extra.push('保証' + wLabel(p.warrantyMonths));
  if (st.k === 'expired') extra.push('保証期限切れ');
  if (st.k === 'soon') extra.push('保証期限間近');
  const raw = [
    ['製品名', p.name], ['メーカー', p.maker], ['型番', p.model], ['保管場所', p.location],
    ['メモ', (p.memos || []).map(m => `${m.tag || ''} ${m.text}`).join('\n')],
    ['書類', (p.docs || []).map(d => `${d.kind} ${d.name || ''}`).join('\n')],
    ['その他', extra.join('\n')]
  ];
  const f = raw.filter(([, v]) => v).map(([label, v]) => { const r = norm(toReading(v)); return { label, o: norm(v), r, segs: r.split('|').filter(Boolean) }; });
  idxCache.set(p.id, { key, f });
  return f;
}
function termScore(fields, t) {
  let best = { s: 0 };
  for (const f of fields) {
    let s = 0, fz = false;
    if (t.o && f.o.includes(t.o)) s = 3;
    else if (t.r && f.r.includes(t.r)) s = 2.6;
    else if (t.max && f.label !== 'その他') { const d = Math.min(...f.segs.map(g => fuzzyDist(t.r, g))); if (d <= t.max) { s = 1.5 - .3 * d; fz = true; } }
    if (f.label === '製品名' && s) s += .5;
    if (s > best.s) best = { s, label: f.label, fz };
  }
  return best;
}
function search(list, q) {
  const terms = q.split(/[\s　,、]+/).filter(Boolean).map(w => { const o = norm(w).replace(/\|/g, ''), r = norm(toReading(w)).replace(/\|/g, ''); return { o, r, max: allowedDist(r) }; }).filter(t => t.o);
  if (!terms.length) return null;
  const sc = list.map(p => {
    const f = indexOf(p);
    const res = terms.map(t => termScore(f, t));
    const hit = res.filter(x => x.s > 0);
    return { p, hit: hit.length, score: hit.reduce((a, b) => a + b.s, 0), fuzzy: hit.some(x => x.fz), labels: [...new Set(hit.map(x => x.label).filter(l => l !== '製品名'))] };
  });
  const and = sc.filter(x => x.hit === terms.length).sort((a, b) => b.score - a.score);
  if (and.length) return { res: and, mode: 'and' };
  const or = sc.filter(x => x.hit > 0).sort((a, b) => b.hit - a.hit || b.score - a.score);
  return { res: or, mode: or.length ? 'or' : 'none' };
}

/* ================= 絞り込み ================= */
const FG = [
  { key: 'age', title: '登録年数', note: '購入日から数えます（購入日が未入力の製品は登録日）', single: true,
    opts: [['thisYear', '今年'], ['1y', '1年以内'], ['3y', '3年以内'], ['5y', '5年以内'], ['older', 'それ以前（5年超）']] },
  { key: 'docs', title: '書類の種類', note: '選んだ書類が登録されている製品',
    opts: [['保証書', '保証書'], ['取扱説明書', '取扱説明書'], ['その他', 'その他（レシートなど）']] },
  { key: 'warr', title: '保証状態', note: '',
    opts: [['in', '保証期間内'], ['soon', '期限が近い（30日以内）'], ['expired', '保証期限切れ'], ['none', '保証期間未登録']] }
];
let filters = { age: [], docs: [], warr: [] };
const nFilters = f => f.age.length + f.docs.length + f.warr.length;
function passAge(p, v) {
  const d = baseDate(p);
  if (v === 'thisYear') return d.getFullYear() === new Date().getFullYear();
  if (v === '1y') return d >= yearsAgo(1);
  if (v === '3y') return d >= yearsAgo(3);
  if (v === '5y') return d >= yearsAgo(5);
  return d < yearsAgo(5);
}
function passFilters(p, f = filters) {
  if (f.age.length && !f.age.some(v => passAge(p, v))) return false;
  if (f.docs.length && !f.docs.some(k => (p.docs || []).some(d => d.kind === k))) return false;
  if (f.warr.length) {
    const k = status(p).k;
    if (!f.warr.some(v => v === 'in' ? (k === 'ok' || k === 'soon') : v === k)) return false;
  }
  return true;
}
const optLabel = (g, v) => FG.find(x => x.key === g).opts.find(o => o[0] === v)[1];

/* ================= 画像 ================= */
function shrink(file, max, q) {
  return new Promise(res => {
    try {
      const u = URL.createObjectURL(file);
      const i = new Image();
      i.onload = () => {
        try {
          const s = Math.min(1, max / Math.max(i.naturalWidth, i.naturalHeight));
          const c = document.createElement('canvas');
          c.width = Math.max(1, Math.round(i.naturalWidth * s));
          c.height = Math.max(1, Math.round(i.naturalHeight * s));
          c.getContext('2d').drawImage(i, 0, 0, c.width, c.height);
          URL.revokeObjectURL(u);
          c.toBlob(b => res(b || file), 'image/jpeg', q);
        } catch (e) { URL.revokeObjectURL(u); res(file); }
      };
      i.onerror = () => { URL.revokeObjectURL(u); res(null); };
      i.src = u;
    } catch (e) { res(file); }
  });
}
async function prepImage(file, max) {
  const full = await shrink(file, max, 0.86);
  if (!full) return null;
  const thumb = await shrink(full, 480, 0.8);
  return { blob: full, thumb: thumb || full };
}
let urls = [];
function url(blob) { if (!blob) return ''; const u = URL.createObjectURL(blob); urls.push(u); return u; }
function freeUrls() { urls.forEach(u => URL.revokeObjectURL(u)); urls = []; }
function thumbHTML(p) {
  if (p.photoThumb || p.photo) return `<img src="${url(p.photoThumb || p.photo)}" alt="" loading="lazy">`;
  return `<div class="ph-empty"><span>${esc((p.name || '?').trim().charAt(0))}</span></div>`;
}
// カメラの連番などの意味のないファイル名は書類名にしない
const docNameFromFile = f => { const n = (f.name || '').replace(/\.[a-z0-9]+$/i, '').trim(); return /^(img|image|dsc|pxl|photo|screenshot|スクリーンショット|写真|\d)[\s_\-\d]*/i.test(n) || !n ? '' : n.slice(0, 40); };

/* ================= 共通UI ================= */
function toast(msg) {
  document.querySelectorAll('.toast').forEach(t => t.remove());
  const t = document.createElement('div');
  t.className = 'toast'; t.textContent = msg; t.setAttribute('role', 'status');
  document.body.appendChild(t);
  setTimeout(() => t.remove(), 2600);
}
function confirmBox(title, text, okLabel) {
  return new Promise(res => {
    const m = document.createElement('div');
    m.className = 'modal';
    m.innerHTML = `<div class="box" role="dialog" aria-modal="true"><h3></h3><p></p><div class="row"><button class="btn" data-a="0">キャンセル</button><button class="btn" data-a="1" style="background:var(--bad);border-color:var(--bad);color:#fff"></button></div></div>`;
    m.querySelector('h3').textContent = title;
    m.querySelector('p').textContent = text;
    m.querySelector('[data-a="1"]').textContent = okLabel;
    m.addEventListener('click', e => {
      const a = e.target.closest('[data-a]');
      if (a || e.target === m) { m.remove(); res(a ? a.dataset.a === '1' : false); }
    });
    document.body.appendChild(m);
    m.querySelector('[data-a="0"]').focus();
  });
}
function busy(on, text) {
  let b = $('#busy');
  if (on && !b) { b = document.createElement('div'); b.id = 'busy'; b.className = 'busy'; b.innerHTML = '<div></div>'; document.body.appendChild(b); }
  if (on) b.firstChild.textContent = text || '処理中…';
  else if (b) b.remove();
}
let sheetCount = 0;
function openSheet(title, body, foot) {
  const ov = document.createElement('div');
  ov.className = 'sh-ov';
  ov.innerHTML = `<div class="sh" role="dialog" aria-modal="true"><div class="sh-h"><h3></h3><button class="sh-x" aria-label="閉じる">×</button></div><div class="sh-b">${body}</div>${foot ? `<div class="sh-f">${foot}</div>` : ''}</div>`;
  ov.querySelector('h3').textContent = title;
  const s = { el: ov, onClose: null, close() { if (!ov.isConnected) return; ov.remove(); document.removeEventListener('keydown', key); if (--sheetCount === 0) document.body.style.overflow = ''; s.onClose && s.onClose(); } };
  const key = e => { if (e.key === 'Escape') s.close(); };
  ov.addEventListener('click', e => { if (e.target === ov) s.close(); });
  ov.querySelector('.sh-x').onclick = () => s.close();
  document.addEventListener('keydown', key);
  document.body.appendChild(ov);
  sheetCount++; document.body.style.overflow = 'hidden';
  return s;
}
const ICON = {
  cam: '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"><path d="M4 8h3l2-3h6l2 3h3v11H4z"/><circle cx="12" cy="13" r="3.5"/></svg>',
  pic: '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"><rect x="3" y="4" width="18" height="16" rx="2"/><path d="m3 16 5-5 4 4 3-3 6 6"/></svg>'
};

/* ================= 画面遷移 ================= */
let state = { v: 'home' };
let sortBy = localGet('mk-sort') || 'new';
function localGet(k) { try { return localStorage.getItem(k); } catch (e) { return null; } }
function localSet(k, v) { try { localStorage.setItem(k, v); } catch (e) {} }
let homeScroll = 0;
function go(v, id, mode) {
  if (state.v === 'home') homeScroll = window.scrollY;
  state = { v, id };
  try {
    if (mode === 'replace') history.replaceState(state, '');
    else if (mode !== 'pop') history.pushState(state, '');
  } catch (e) {}
  render();
  window.scrollTo(0, v === 'home' ? homeScroll : 0);
}
window.addEventListener('popstate', e => {
  closeLightbox();
  document.querySelectorAll('.sh-ov,.modal').forEach(x => x.remove()); sheetCount = 0; document.body.style.overflow = '';
  const prev = state.v;
  if (prev === 'home') homeScroll = window.scrollY;
  state = e.state && e.state.v ? e.state : { v: 'home' };
  render();
  window.scrollTo(0, state.v === 'home' ? homeScroll : 0);
});
function back() {
  if (history.state && history.state.v && history.state.v !== 'home' && history.length > 1) { try { history.back(); return; } catch (e) {} }
  go('home', null, 'replace');
}
function render() {
  freeUrls();
  const home = state.v === 'home';
  $('#homeTop').classList.toggle('hidden', !home);
  $('#fab').classList.toggle('hidden', !home);
  const old = document.querySelector('.bar2'); if (old) old.remove();
  if (home) renderHome();
  else if (state.v === 'detail') renderDetail(state.id);
  else if (state.v === 'form') renderForm(state.id);
}
function topBar(title, right) {
  const h = document.createElement('header');
  h.className = 'bar2';
  h.innerHTML = `<div class="in"><button class="ib" data-back><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="m15 18-6-6 6-6"/></svg>戻る</button><h2></h2>${right || '<span style="width:76px"></span>'}</div>`;
  h.querySelector('h2').textContent = title;
  h.querySelector('[data-back]').onclick = back;
  view.before(h);
  return h;
}

/* ================= ホーム ================= */
const qEl = $('#q'), qx = $('#qx');
qEl.addEventListener('input', () => { qx.classList.toggle('hidden', !qEl.value); renderHomeBody(); });
qEl.addEventListener('keydown', e => { if (e.key === 'Enter') qEl.blur(); });
qx.onclick = () => { qEl.value = ''; qx.classList.add('hidden'); renderHomeBody(); qEl.focus(); };
$('#fab').onclick = () => go('form', null);
$('#filterBtn').onclick = openFilterSheet;
$('#menuBtn').onclick = openMenu;

function sortList(list) {
  const a = [...list];
  if (sortBy === 'name') a.sort((x, y) => (x.name || '').localeCompare(y.name || '', 'ja'));
  else if (sortBy === 'exp') a.sort((x, y) => { const ex = expiry(x), ey = expiry(y); return (ex ? ex.getTime() : Infinity) - (ey ? ey.getTime() : Infinity); });
  else if (sortBy === 'buy') a.sort((x, y) => (y.purchaseDate || '').localeCompare(x.purchaseDate || ''));
  else a.sort((x, y) => (y.createdAt || 0) - (x.createdAt || 0));
  return a;
}
function renderActive() {
  const a = $('#active'), n = nFilters(filters);
  const fb = $('#filterBtn');
  fb.dataset.on = n > 0;
  fb.querySelector('.n')?.remove();
  if (n) fb.insertAdjacentHTML('beforeend', `<span class="n">${n}</span>`);
  fb.setAttribute('aria-label', n ? `絞り込み（${n}件の条件を適用中）` : '絞り込み');
  if (!n) { a.classList.add('hidden'); a.innerHTML = ''; return; }
  const short = { age: '登録', docs: '書類', warr: '保証' };
  a.innerHTML = FG.flatMap(g => filters[g.key].map(v => `<button class="achip" data-g="${g.key}" data-v="${esc(v)}" aria-label="${short[g.key]}：${esc(optLabel(g.key, v))} の条件を解除"><span>${short[g.key]}：${esc(optLabel(g.key, v))}</span><b aria-hidden="true">×</b></button>`)).join('') + `<button class="aclear" id="aclear">すべて解除</button>`;
  a.classList.remove('hidden');
  a.querySelectorAll('.achip').forEach(b => b.onclick = () => { filters[b.dataset.g] = filters[b.dataset.g].filter(x => x !== b.dataset.v); renderHomeBody(); });
  $('#aclear').onclick = () => { filters = { age: [], docs: [], warr: [] }; renderHomeBody(); };
}
function renderHome() {
  $('#count').textContent = items.length ? `${items.length}件` : '';
  renderActive();
  if (!items.length) {
    view.innerHTML = (db ? '' : '<div class="notice">このブラウザでは保存領域が使えないため、ページを閉じると登録内容が消えます。</div>') + `<div class="empty">
      <svg width="72" height="72" viewBox="0 0 32 32" aria-hidden="true"><rect x="5" y="3" width="22" height="26" rx="4" fill="var(--blueSoft)"/><rect x="11" y="1" width="10" height="5" rx="2" fill="var(--blue)" opacity=".6"/><path d="M10 13h12M10 18h12M10 23h7" stroke="var(--blue)" stroke-width="2" stroke-linecap="round"/></svg>
      <h3>製品を登録してみましょう</h3>
      <p>製品名だけで登録できます。写真や書類はあとから追加できます。</p>
      <ol class="steps"><li><i>1</i>「製品を登録」で製品名を入力</li><li><i>2</i>保証書や取扱説明書を撮影</li><li><i>3</i>検索窓からいつでもすぐに確認</li></ol>
      <div class="btns"><button class="btn pri" id="firstAdd">最初の製品を登録する</button><button class="btn" id="sample">デモデータで試す</button></div></div>`;
    $('#firstAdd').onclick = () => go('form', null);
    $('#sample').onclick = () => addDemo();
    return;
  }
  view.innerHTML = `${db ? '' : '<div class="notice">このブラウザでは保存領域が使えないため、ページを閉じると登録内容が消えます。</div>'}<div id="alertBox"></div>
    <div class="rhead"><div class="rinfo" id="rinfo"></div>
    <select class="sort" id="sort" aria-label="並び順"><option value="new">登録が新しい順</option><option value="exp">保証期限が近い順</option><option value="buy">購入日が新しい順</option><option value="name">名前順</option></select></div>
    <div id="fz"></div><div class="grid" id="grid"></div>`;
  $('#sort').value = sortBy;
  $('#sort').onchange = e => { sortBy = e.target.value; localSet('mk-sort', sortBy); renderHomeBody(); };
  renderHomeBody();
}
let listUrls = [];
function renderHomeBody() {
  if (state.v !== 'home') return;
  renderActive();
  const grid = $('#grid'); if (!grid) return;
  listUrls.forEach(u => URL.revokeObjectURL(u));
  const before = urls.length;
  const q = qEl.value.trim();
  const nf = nFilters(filters);
  // 期限が近い製品（検索・絞り込み中は結果を優先して非表示）
  const ab = $('#alertBox');
  if (!q && !nf) {
    const soon = items.map(p => ({ p, st: status(p) })).filter(x => x.st.k === 'soon').sort((a, b) => a.st.days - b.st.days);
    const expiredN = items.filter(p => status(p).k === 'expired').length;
    ab.innerHTML = soon.length
      ? `<section class="alert" aria-label="保証期限が近い製品"><h3><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M12 3 2 20h20L12 3Z"/><path d="M12 10v4M12 17.5v.01"/></svg>保証期限が近い製品（${soon.length}件）</h3><ul>` +
        soon.map(({ p, st }) => `<li><button class="arow" data-id="${esc(p.id)}"><div class="th">${thumbHTML(p)}</div><div class="nm">${esc(p.name)}<small>期限 ${jp(st.e)}</small></div>${badge(st)}</button></li>`).join('') + '</ul></section>'
      : `<div class="okline">保証期限が30日以内に迫っている製品はありません。${expiredN ? `（保証期限切れ ${expiredN}件）` : ''}</div>`;
    ab.querySelectorAll('.arow').forEach(b => b.onclick = () => go('detail', b.dataset.id));
  } else ab.innerHTML = '';

  const base = items.filter(p => passFilters(p));
  const r = q ? search(base, q) : null;
  const res = r ? r.res : sortList(base).map(p => ({ p }));
  const info = $('#rinfo');
  info.innerHTML = (q || nf) ? `<b>${res.length}件</b>${nf || q ? ` ／ 全${items.length}件` : ''}${q ? `　「${esc(q)}」` : ''}` : `<b>${items.length}件</b>の製品`;
  $('#fz').innerHTML = r && r.mode === 'or' ? '<div class="fuzzy">すべての言葉に一致する製品がないため、一部に一致する製品を表示しています。</div>'
    : r && res.some(x => x.fuzzy) ? '<div class="fuzzy">表記ゆれ・打ち間違いを補正した結果も含めて表示しています。</div>' : '';
  if (!res.length) {
    const what = q && nf ? '検索キーワードと絞り込み条件' : q ? '検索キーワード' : '絞り込み条件';
    grid.innerHTML = `<div class="empty" style="grid-column:1/-1;padding:28px 8px"><svg width="56" height="56" viewBox="0 0 24 24" fill="none" stroke="var(--sub)" stroke-width="1.6" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5M8.5 8.5l5 5M13.5 8.5l-5 5"/></svg>
      <h3>該当する製品がありません</h3><p>${what}に一致する製品は見つかりませんでした。${q ? '<br>別の言葉や、短い言葉で試してみてください。' : ''}</p>
      <div class="btns">${q ? '<button class="btn sm" id="zq">検索をクリア</button>' : ''}${nf ? '<button class="btn sm" id="zf">絞り込みを解除</button>' : ''}</div></div>`;
    const zq = $('#zq'); if (zq) zq.onclick = () => qx.click();
    const zf = $('#zf'); if (zf) zf.onclick = () => { filters = { age: [], docs: [], warr: [] }; renderHomeBody(); };
  } else {
    grid.innerHTML = res.map(({ p, fuzzy, labels }) => {
      const st = status(p);
      const hint = labels && labels.length ? `一致：${labels.join('・')}${fuzzy ? '（あいまい）' : ''}` : fuzzy ? 'あいまい一致' : '';
      return `<button class="card" data-id="${esc(p.id)}"><div class="ph">${thumbHTML(p)}${st.k === 'soon' || st.k === 'expired' ? `<span class="bdg">${badge(st)}</span>` : ''}${p.demo ? '<span class="demo">デモ</span>' : ''}</div>
        <div class="bd"><div class="nm">${esc(p.name)}</div><div class="mt">${esc(p.maker || 'メーカー未登録')}</div>
        ${hint ? `<div class="hit">${esc(hint)}</div>` : st.k === 'ok' ? `<div class="mt" style="color:var(--blue)">保証中 あと${st.days}日</div>` : st.k === 'none' ? '<div class="mt">保証期間未登録</div>' : ''}</div></button>`;
    }).join('');
    grid.querySelectorAll('.card').forEach(b => b.onclick = () => go('detail', b.dataset.id));
  }
  listUrls = urls.splice(before);
}

/* ================= 絞り込みシート ================= */
function openFilterSheet() {
  let draft = { age: [...filters.age], docs: [...filters.docs], warr: [...filters.warr] };
  const body = FG.map(g => `<div class="fg"><h4>${g.title}</h4>${g.note ? `<p>${g.note}</p>` : '<p></p>'}<div class="seg" data-g="${g.key}">${g.opts.map(([v, l]) => `<button type="button" data-v="${esc(v)}">${esc(l)}</button>`).join('')}</div></div>`).join('')
    + '<p class="hint" style="margin:0">同じ項目の中はいずれかに当てはまる製品、項目どうしはすべてに当てはまる製品を表示します。</p>';
  const s = openSheet('絞り込み', body, '<button class="btn" id="fReset">すべて解除</button><button class="btn pri" id="fApply"></button>');
  const el = s.el;
  const draw = () => {
    el.querySelectorAll('.seg').forEach(seg => seg.querySelectorAll('button').forEach(b => b.setAttribute('aria-pressed', draft[seg.dataset.g].includes(b.dataset.v))));
    const n = items.filter(p => passFilters(p, draft)).length;
    el.querySelector('#fApply').textContent = `${n}件を表示`;
  };
  el.querySelectorAll('.seg').forEach(seg => seg.onclick = e => {
    const b = e.target.closest('button'); if (!b) return;
    const g = seg.dataset.g, v = b.dataset.v, single = FG.find(x => x.key === g).single;
    if (draft[g].includes(v)) draft[g] = draft[g].filter(x => x !== v);
    else draft[g] = single ? [v] : [...draft[g], v];
    draw();
  });
  el.querySelector('#fReset').onclick = () => { draft = { age: [], docs: [], warr: [] }; draw(); };
  el.querySelector('#fApply').onclick = () => { filters = draft; s.close(); renderHomeBody(); window.scrollTo(0, 0); };
  draw();
}

/* ================= メニュー（デモデータ） ================= */
function openMenu() {
  const demoN = items.filter(p => p.demo).length, realN = items.length - demoN;
  const body = `<div class="stat">登録中：あなたのデータ <b>${realN}件</b>／デモデータ <b>${demoN}件</b></div>
    <div class="fg"><h4>発表用のデモデータ</h4><p>洗濯機・冷蔵庫・テレビ・電子レンジなど${DEMO.length}件を、保証書・取扱説明書・その他の書類とメモ付きで登録します。デモデータには「デモ」と表示され、あなたのデータには影響しません。</p></div>
    <div class="mlist">
      <button class="btn" id="mAdd">${demoN ? 'デモデータを入れ直す' : 'デモデータを登録する'}<small>${demoN ? '初期状態に戻す' : `${DEMO.length}件`}</small></button>
      <button class="btn dng" id="mDel" ${demoN ? '' : 'disabled'}>デモデータをすべて削除<small>${demoN}件</small></button>
    </div>
    <p class="hint" style="margin-top:16px">データはこの端末のブラウザ内に保存されます。ページを閉じたり再読み込みしても消えません。</p>`;
  const s = openSheet('メニュー', body);
  s.el.querySelector('#mAdd').onclick = async () => { s.close(); await addDemo(true); };
  s.el.querySelector('#mDel').onclick = async () => {
    if (!await confirmBox('デモデータを削除しますか？', `「デモ」と表示されている${demoN}件を削除します。あなたが登録した製品は削除されません。`, '削除する')) return;
    s.close(); await removeDemo(); toast('デモデータを削除しました'); render();
  };
}

/* ================= 詳細 ================= */
const MEMO_TAGS = ['使用上の注意', '購入時の情報', '不具合', '修理', 'その他'];
function renderDetail(id) {
  const p = items.find(x => x.id === id);
  if (!p) { go('home', null, 'replace'); return; }
  const bar = topBar(p.name, `<button class="ib" id="editTop">編集</button>`);
  bar.querySelector('#editTop').onclick = () => go('form', p.id);
  const st = status(p);
  const row = (k, v) => `<div><dt>${k}</dt><dd>${v ? esc(v) : '<span class="none">未登録</span>'}</dd></div>`;
  const docs = p.docs || [];
  const hasPhoto = !!(p.photo || p.photoThumb);
  view.innerHTML = `<div class="dlay"><div>
    ${hasPhoto ? `<button class="hero" id="hero" aria-label="製品の写真を拡大"><img src="${url(p.photo || p.photoThumb)}" alt="${esc(p.name)}の写真"></button>` : `<div class="hero">${thumbHTML(p)}</div>`}
    </div><div>
    <h2 class="dname">${esc(p.name)}</h2>
    <div class="dsub">${esc([p.maker, p.model].filter(Boolean).join('　'))}${p.demo ? '　<span class="tag">デモデータ</span>' : ''}</div>
    <div class="wbox ${st.k}">
      ${st.k === 'none' ? `<div><div class="lb">保証期限</div><div class="v" style="font-size:16px">${!p.warrantyMonths ? '保証期間が未登録です' : '購入日が未登録のため計算できません'}</div></div>`
        : `<div><div class="lb">保証期限</div><div class="v">${jp(st.e)}</div></div>
           <div class="days">${st.k === 'expired' ? `<b style="font-size:20px">保証期限切れ</b><div class="lb">${-st.days}日前に終了</div>` : st.days === 0 ? '<b style="font-size:22px">本日まで</b>' : `<div class="lb">${st.k === 'soon' ? 'まもなく終了' : '保証中'}</div><b>${st.days}</b> 日`}</div>`}
    </div>
    <div class="loc"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"><path d="M3 7h6l2 2h10v10a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V7Z"/><path d="M3 7V5a1 1 0 0 1 1-1h5l2 2"/></svg><div><div class="lb">原本の保管場所</div><div class="v">${p.location ? esc(p.location) : '<span style="font-weight:400;color:var(--sub)">未登録</span>'}</div></div></div>
    <dl class="info">
      ${row('購入日', p.purchaseDate ? jp(parseD(p.purchaseDate)) : '')}
      ${row('保証期間', p.warrantyMonths ? wLabel(p.warrantyMonths) : '')}
      ${row('保証期限', st.e ? jp(st.e) : '')}
      ${row('メーカー', p.maker)}
      ${row('型番', p.model)}
    </dl>
    <section class="sec"><h3>書類の写真 <small>${docs.length ? `${docs.length}枚・タップで拡大` : ''}</small></h3>
      ${docs.length ? `<div class="docs">${docs.map((d, i) => `<button class="doc" data-i="${i}" aria-label="${esc(d.kind)}を拡大"><div class="im"><img src="${url(d.thumb || d.blob)}" alt="" loading="lazy"></div><div class="k">${esc(d.kind)}</div><div class="n">${esc(d.name || '')}</div></button>`).join('')}</div>`
        : `<div class="mempty">書類の写真はまだありません。<button class="ib" id="addDoc" style="height:40px;padding:0 6px">編集して追加する</button></div>`}
    </section>
    <section class="sec"><h3>メモ <small id="memoN"></small></h3><div id="memoArea"></div></section>
    <div class="acts"><button class="btn pri" id="edit">製品情報を編集</button><button class="btn dng" id="del">製品を削除</button></div>
    <p class="hint" style="margin-top:14px">登録日 ${jp(new Date(p.createdAt))}${p.updatedAt && p.updatedAt !== p.createdAt ? `　更新日 ${jp(new Date(p.updatedAt))}` : ''}</p>
    </div></div>`;
  $('#edit').onclick = () => go('form', p.id);
  const ad = $('#addDoc'); if (ad) ad.onclick = () => go('form', p.id);
  const hero = $('#hero');
  if (hero) hero.onclick = () => openLightbox([{ blob: p.photo || p.photoThumb, kind: '製品の写真' }], 0, p.name);
  view.querySelectorAll('.doc').forEach(b => b.onclick = () => openLightbox(docs, +b.dataset.i, p.name));
  $('#del').onclick = async () => {
    if (!await confirmBox('この製品を削除しますか？', `「${p.name}」と登録した写真・書類・メモがすべて削除されます。元に戻せません。`, '削除する')) return;
    try { await dbDel(p.id); items = items.filter(x => x.id !== p.id); toast('削除しました'); go('home', null, 'replace'); }
    catch (e) { toast('削除に失敗しました'); }
  };
  drawMemos(p.id);
}
function drawMemos(id, editing) {
  const p = items.find(x => x.id === id); if (!p) return;
  const area = $('#memoArea'); if (!area) return;
  const memos = [...(p.memos || [])].sort((a, b) => (b.at || 0) - (a.at || 0));
  $('#memoN').textContent = memos.length ? `${memos.length}件` : '';
  const editor = (m) => `<div class="med" id="med">
      <div class="seg" id="mtags" role="group" aria-label="メモの種類（任意）">${MEMO_TAGS.map(t => `<button type="button" data-t="${t}" aria-pressed="${m && m.tag === t}">${t}</button>`).join('')}</div>
      <textarea class="inp" id="mtext" placeholder="使用上の注意、購入時の情報、過去の不具合、修理内容などを自由に書けます" aria-label="メモの内容"></textarea>
      <div class="row"><button class="btn sm" id="mcancel">キャンセル</button><button class="btn sm pri" id="msave">保存</button></div></div>`;
  let h = '';
  if (editing === 'new') h += editor(null);
  if (!memos.length && editing !== 'new') h += '<div class="mempty">まだメモはありません。使用上の注意や修理の記録などを残しておけます。メモの内容も検索できます。</div>';
  h += '<div class="memos">' + memos.map(m => m.id === editing ? editor(m) : `<div class="mi"><div class="mh">${m.tag ? `<span class="tag t-${esc(m.tag)}">${esc(m.tag)}</span>` : ''}<span class="dt">${m.at ? jp(new Date(m.at)) : ''}</span></div><div class="tx">${esc(m.text)}</div>
    <div class="ma"><button data-e="${esc(m.id)}">編集</button><button class="del" data-d="${esc(m.id)}">削除</button></div></div>`).join('') + '</div>';
  if (!editing) h += `<button class="btn addmemo" id="addMemo"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg>メモを追加</button>`;
  area.innerHTML = h;
  const am = $('#addMemo'); if (am) am.onclick = () => drawMemos(id, 'new');
  area.querySelectorAll('[data-e]').forEach(b => b.onclick = () => drawMemos(id, b.dataset.e));
  area.querySelectorAll('[data-d]').forEach(b => b.onclick = async () => {
    if (!await confirmBox('このメモを削除しますか？', '削除したメモは元に戻せません。', '削除する')) return;
    const q = items.find(x => x.id === id);
    await saveItem({ ...q, memos: (q.memos || []).filter(m => m.id !== b.dataset.d), updatedAt: Date.now() });
    toast('メモを削除しました'); drawMemos(id);
  });
  const med = $('#med');
  if (med) {
    const cur = editing === 'new' ? null : memos.find(m => m.id === editing);
    let tag = cur ? cur.tag || '' : '';
    const ta = $('#mtext'); ta.value = cur ? cur.text : '';
    const sv = $('#msave');
    const upd = () => { sv.disabled = !ta.value.trim(); };
    ta.oninput = upd; upd();
    $('#mtags').onclick = e => { const b = e.target.closest('button'); if (!b) return; tag = tag === b.dataset.t ? '' : b.dataset.t; $('#mtags').querySelectorAll('button').forEach(x => x.setAttribute('aria-pressed', x.dataset.t === tag)); };
    $('#mcancel').onclick = () => drawMemos(id);
    sv.onclick = async () => {
      const text = ta.value.trim(); if (!text) return;
      const q = items.find(x => x.id === id), now = Date.now();
      const list = [...(q.memos || [])];
      if (cur) { const i = list.findIndex(m => m.id === cur.id); list[i] = { ...list[i], text, tag, at: now }; }
      else list.push({ id: uid(), text, tag, at: now });
      try { await saveItem({ ...q, memos: list, updatedAt: now }); toast('メモを保存しました'); drawMemos(id); }
      catch (e) { toast('保存できませんでした'); }
    };
    setTimeout(() => { ta.focus({ preventScroll: true }); med.scrollIntoView({ block: 'center', behavior: 'smooth' }); }, 30);
  }
}

/* ================= 拡大表示 ================= */
let lb = null;
function openLightbox(list, idx, title) {
  closeLightbox();
  const ov = document.createElement('div');
  ov.className = 'lb-ov';
  ov.setAttribute('role', 'dialog'); ov.setAttribute('aria-modal', 'true');
  ov.innerHTML = `<div class="lb-top"><span style="width:44px"></span><div class="t"></div><button data-c aria-label="閉じる">閉じる</button></div>
    <div class="lb-img"><img alt=""></div>
    <div class="lb-nav"><button data-p aria-label="前へ">‹ 前</button><span></span><button data-n aria-label="次へ">次 ›</button></div>`;
  const lu = list.map(d => URL.createObjectURL(d.blob || d.thumb));
  let i = idx;
  const box = ov.querySelector('.lb-img'), img = box.querySelector('img');
  const show = () => {
    img.src = lu[i]; box.classList.remove('zoom');
    ov.querySelector('.t').textContent = `${title}｜${list[i].kind}${list[i].name ? '（' + list[i].name + '）' : ''}`;
    ov.querySelector('.lb-nav span').textContent = list.length > 1 ? `${i + 1} / ${list.length}　タップで拡大` : 'タップで拡大';
    ov.querySelector('[data-p]').style.visibility = list.length > 1 ? '' : 'hidden';
    ov.querySelector('[data-n]').style.visibility = list.length > 1 ? '' : 'hidden';
  };
  const step = d => { i = (i + d + list.length) % list.length; show(); };
  img.onclick = e => {
    const zoomed = box.classList.toggle('zoom');
    if (zoomed) { const r = img.getBoundingClientRect(); requestAnimationFrame(() => { box.scrollLeft = (box.scrollWidth - box.clientWidth) * ((e.clientX - r.left) / r.width || .5); box.scrollTop = (box.scrollHeight - box.clientHeight) * ((e.clientY - r.top) / r.height || .5); }); }
  };
  ov.querySelector('[data-c]').onclick = closeLightbox;
  ov.querySelector('[data-p]').onclick = () => step(-1);
  ov.querySelector('[data-n]').onclick = () => step(1);
  let sx = null;
  box.addEventListener('touchstart', e => { sx = !box.classList.contains('zoom') && e.touches.length === 1 ? e.touches[0].clientX : null; }, { passive: true });
  box.addEventListener('touchend', e => { if (sx === null || list.length < 2) return; const dx = e.changedTouches[0].clientX - sx; if (Math.abs(dx) > 60) step(dx < 0 ? 1 : -1); sx = null; });
  const key = e => { if (e.key === 'Escape') closeLightbox(); else if (e.key === 'ArrowLeft') step(-1); else if (e.key === 'ArrowRight') step(1); };
  document.addEventListener('keydown', key);
  lb = { ov, lu, key };
  document.body.appendChild(ov);
  document.body.style.overflow = 'hidden';
  show();
  ov.querySelector('[data-c]').focus();
}
function closeLightbox() {
  if (!lb) return;
  lb.ov.remove(); lb.lu.forEach(u => URL.revokeObjectURL(u));
  document.removeEventListener('keydown', lb.key);
  if (!sheetCount) document.body.style.overflow = '';
  lb = null;
}

/* ================= 登録・編集 ================= */
const KINDS = ['保証書', '取扱説明書', 'その他'];
const KIND_SUB = { '保証書': '保証期間の証明', '取扱説明書': '使い方・お手入れ', 'その他': 'レシート・購入証明など' };
const WOPTS = [[0, '未設定'], [6, '6ヶ月'], [12, '1年'], [24, '2年'], [36, '3年'], [60, '5年'], [120, '10年'], [-1, 'その他']];
const LOC_DEFAULT = ['リビングの引き出し', '書類ケース', '説明書ファイル', '本棚', 'キッチンの棚'];
function renderForm(id) {
  const src = id ? items.find(x => x.id === id) : null;
  if (id && !src) { go('home', null, 'replace'); return; }
  const d = src ? { ...src, docs: [...(src.docs || [])] } : { id: uid(), name: '', maker: '', model: '', purchaseDate: '', warrantyMonths: null, location: '', memos: [], photo: null, photoThumb: null, docs: [] };
  topBar(src ? '製品を編集' : '製品を登録');
  const makers = [...new Set(items.map(x => x.maker).filter(Boolean))];
  const locs = [...new Set([...items.map(x => x.location).filter(Boolean), ...LOC_DEFAULT])].slice(0, 8);
  const preset = WOPTS.some(([m]) => m === (d.warrantyMonths || 0));
  view.innerHTML = `<form class="form" id="f" novalidate>
    <div class="fs"><h3>基本情報</h3>
      <div class="fld"><label for="f-name">製品名<span class="req">必須</span></label><input class="inp" id="f-name" autocomplete="off" enterkeyhint="next" placeholder="例：ドラム式洗濯機" maxlength="100"><div class="errmsg hidden" id="nameErr">製品名を入力してください</div><div class="hint">入力するのは製品名だけでも登録できます。</div></div>
      <div class="fld"><span class="lab">製品の写真<span class="opt">任意</span></span>
        <div class="pp"><div class="pv" id="pv"></div><div class="pbtns">
          <label class="btn filebtn sm">${ICON.cam}撮影する<input type="file" accept="image/*" capture="environment" id="photoCam"></label>
          <label class="btn filebtn sm">${ICON.pic}写真から選ぶ<input type="file" accept="image/*" id="photoPick"></label>
        </div></div></div>
      <div class="fld"><label for="f-maker">メーカー<span class="opt">任意</span></label><input class="inp" id="f-maker" list="dl-maker" autocomplete="off" enterkeyhint="next" placeholder="例：パナソニック"><datalist id="dl-maker">${makers.map(m => `<option value="${esc(m)}">`).join('')}</datalist></div>
      <div class="fld"><label for="f-model">型番<span class="opt">任意</span></label><input class="inp" id="f-model" autocomplete="off" autocapitalize="characters" enterkeyhint="next" placeholder="例：NA-LX129A"></div>
    </div>
    <div class="fs"><h3>購入と保証</h3>
      <div class="fld"><label for="f-date">購入日<span class="opt">任意</span></label><div class="rowi"><input class="inp" type="date" id="f-date" max="9999-12-31"><button type="button" class="btn sm" id="today">今日</button></div></div>
      <div class="fld"><span class="lab">保証期間<span class="opt">分からなければ「未設定」のままでOK</span></span>
        <div class="seg" id="wseg">${WOPTS.map(([m, l]) => `<button type="button" data-m="${m}">${l}</button>`).join('')}</div>
        <div class="rowi hidden" id="wcustom"><input class="inp" type="number" min="1" max="600" inputmode="numeric" id="wnum" placeholder="数字"><select class="inp" id="wunit" style="flex:0 0 110px"><option value="12">年</option><option value="1">ヶ月</option></select></div>
      </div>
      <div class="calc" id="calc"></div>
    </div>
    <div class="fs"><h3>原本の保管場所</h3>
      <div class="fld"><label for="f-loc">保証書や説明書の原本はどこにありますか？<span class="opt">任意</span></label><input class="inp" id="f-loc" autocomplete="off" placeholder="例：リビングの引き出し（上から2段目）">
        <div class="sugg" id="locs">${locs.map(l => `<button type="button">${esc(l)}</button>`).join('')}</div></div>
    </div>
    <div class="fs"><h3>書類の写真</h3>
      <div class="pbtns" style="grid-template-columns:1fr 1fr">
        <label class="btn filebtn sm">${ICON.cam}撮影する<input type="file" accept="image/*" capture="environment" id="docCam"></label>
        <label class="btn filebtn sm">${ICON.pic}写真から選ぶ<input type="file" accept="image/*" multiple id="docPick"></label>
      </div>
      <div class="hint">保証書・取扱説明書・レシートなどを何枚でも追加できます。追加するときに種類を選びます。</div>
      <div class="dlist" id="dlist"></div>
    </div>
    ${src ? `<div class="fs"><h3>メモ</h3><div class="hint">メモは製品の詳細画面で追加・編集・削除できます（現在 ${(src.memos || []).length}件）。</div></div>`
      : `<div class="fs"><h3>メモ</h3><div class="fld"><label for="f-memo">使用上の注意・購入時の情報など<span class="opt">任意・あとから追加できます</span></label><textarea class="inp" id="f-memo" placeholder="例：購入店 ○○電機、延長保証あり など"></textarea></div></div>`}
    <div class="save"><button type="button" class="btn" id="cancel">キャンセル</button><button type="submit" class="btn pri" id="saveBtn">${src ? '変更を保存' : '登録する'}</button></div>
  </form>`;
  const F = s => view.querySelector(s);
  F('#f-name').value = d.name; F('#f-maker').value = d.maker || ''; F('#f-model').value = d.model || '';
  F('#f-date').value = d.purchaseDate || ''; F('#f-loc').value = d.location || '';
  const fu = b => url(b);

  // 製品写真：選択 → プレビュー確認 → 反映
  const drawPhoto = () => {
    const pv = F('#pv');
    if (d.photoThumb || d.photo) {
      pv.innerHTML = `<img src="${fu(d.photoThumb || d.photo)}" alt="製品の写真"><button type="button" class="rm" aria-label="写真を外す">×</button>`;
      pv.querySelector('.rm').onclick = () => { d.photo = d.photoThumb = null; drawPhoto(); };
    } else pv.innerHTML = '<svg width="36" height="36" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"><rect x="3" y="4" width="18" height="16" rx="2"/><circle cx="9" cy="10" r="2"/><path d="m3 17 5-4 4 3 3-2 6 4"/></svg>';
  };
  const onPhoto = async e => {
    const input = e.target, f = input.files[0]; input.value = '';
    if (!f) return;
    busy(true, '写真を読み込んでいます…');
    const r = await prepImage(f, 1600);
    busy(false);
    if (!r) { toast('この画像は読み込めませんでした。JPEGやPNGで試してください'); return; }
    const pu = URL.createObjectURL(r.blob);
    const s = openSheet('この写真を登録しますか？', `<img class="pvimg" src="${pu}" alt="選んだ写真のプレビュー">`,
      `<button class="btn" id="pvRetry">${input.id === 'photoCam' ? '撮り直す' : '選び直す'}</button><button class="btn pri" id="pvOk">この写真を使う</button>`);
    s.onClose = () => URL.revokeObjectURL(pu);
    s.el.querySelector('#pvOk').onclick = () => { d.photo = r.blob; d.photoThumb = r.thumb; drawPhoto(); s.close(); };
    s.el.querySelector('#pvRetry').onclick = () => { s.close(); input.click(); };
  };
  F('#photoCam').onchange = onPhoto; F('#photoPick').onchange = onPhoto;
  drawPhoto();

  // 保証期間
  let custom = !preset;
  const wseg = F('#wseg'), wc = F('#wcustom'), wnum = F('#wnum'), wunit = F('#wunit');
  if (custom && d.warrantyMonths) { if (d.warrantyMonths % 12 === 0) { wnum.value = d.warrantyMonths / 12; wunit.value = '12'; } else { wnum.value = d.warrantyMonths; wunit.value = '1'; } }
  const drawW = () => {
    wseg.querySelectorAll('button').forEach(b => b.setAttribute('aria-pressed', custom ? b.dataset.m === '-1' : +b.dataset.m === (d.warrantyMonths || 0)));
    wc.classList.toggle('hidden', !custom);
    const c = F('#calc');
    d.purchaseDate = F('#f-date').value;
    const st = status(d);
    if (!d.warrantyMonths) c.innerHTML = '保証期間が未設定のため、保証期限の通知対象になりません。';
    else if (!d.purchaseDate) c.innerHTML = '購入日を入れると保証期限を自動で計算します。';
    else c.innerHTML = `保証期限：<b>${jp(st.e)}</b>　${badge(st)}`;
  };
  wseg.onclick = e => {
    const b = e.target.closest('button'); if (!b) return;
    const m = +b.dataset.m;
    if (m === -1) { custom = true; d.warrantyMonths = wnum.value ? Math.round(+wnum.value * +wunit.value) || null : null; drawW(); wnum.focus(); return; }
    custom = false; d.warrantyMonths = m || null; drawW();
  };
  const onCustom = () => { const n = +wnum.value; d.warrantyMonths = n > 0 ? Math.round(n * +wunit.value) : null; drawW(); };
  wnum.oninput = onCustom; wunit.onchange = onCustom;
  F('#f-date').addEventListener('input', drawW);
  F('#f-date').addEventListener('change', drawW);
  F('#today').onclick = () => { F('#f-date').value = todayStr(); drawW(); };
  drawW();
  F('#locs').onclick = e => { const b = e.target.closest('button'); if (b) F('#f-loc').value = b.textContent; };

  // 書類：選択 → プレビューで種類を選ぶ → 追加
  const drawDocs = () => {
    F('#dlist').innerHTML = d.docs.map((x, i) => `<div class="ditem"><div class="im"><img src="${fu(x.thumb || x.blob)}" alt=""></div><button type="button" class="rm" data-rm="${i}" aria-label="この書類を外す">×</button>
      <select data-k="${i}" aria-label="書類の種類">${KINDS.map(k => `<option${k === x.kind ? ' selected' : ''}>${k}</option>`).join('')}</select></div>`).join('');
  };
  F('#dlist').onclick = e => { const b = e.target.closest('[data-rm]'); if (b) { d.docs.splice(+b.dataset.rm, 1); drawDocs(); } };
  F('#dlist').onchange = e => { const s = e.target.closest('select[data-k]'); if (s) d.docs[+s.dataset.k].kind = s.value; };
  const onDocs = async e => {
    const input = e.target, fs = [...input.files]; input.value = '';
    if (!fs.length) return;
    const got = [];
    for (let n = 0; n < fs.length; n++) {
      busy(true, `写真を読み込んでいます… ${n + 1}/${fs.length}`);
      const r = await prepImage(fs[n], 2200);
      if (r) got.push({ ...r, name: docNameFromFile(fs[n]) });
    }
    busy(false);
    if (!got.length) { toast('画像を読み込めませんでした'); return; }
    if (got.length < fs.length) toast(`${fs.length - got.length}枚の画像を読み込めませんでした`);
    const has = k => d.docs.some(x => x.kind === k);
    let kind = !has('保証書') ? '保証書' : !has('取扱説明書') ? '取扱説明書' : 'その他';
    const pus = got.map(g => URL.createObjectURL(g.thumb));
    const s = openSheet(`書類の写真を追加（${got.length}枚）`,
      `<div class="pvgrid${got.length === 1 ? ' one' : ''}">${pus.map(u => `<img src="${u}" alt="選んだ書類のプレビュー">`).join('')}</div>
       <div class="fg" style="margin:0"><h4>書類の種類</h4><p>タップして選んでください（あとから変更できます）</p>
       <div class="kinds" id="kinds">${KINDS.map(k => `<button type="button" data-k="${k}">${k}<small>${KIND_SUB[k]}</small></button>`).join('')}</div></div>`,
      `<button class="btn" id="dvRetry">${input.id === 'docCam' ? '撮り直す' : '選び直す'}</button><button class="btn pri" id="dvOk">追加する</button>`);
    s.onClose = () => pus.forEach(u => URL.revokeObjectURL(u));
    const kd = () => s.el.querySelectorAll('#kinds button').forEach(b => b.setAttribute('aria-pressed', b.dataset.k === kind));
    s.el.querySelector('#kinds').onclick = ev => { const b = ev.target.closest('button'); if (b) { kind = b.dataset.k; kd(); } };
    kd();
    s.el.querySelector('#dvOk').onclick = () => { got.forEach(g => d.docs.push({ id: uid(), kind, name: g.name, blob: g.blob, thumb: g.thumb })); drawDocs(); s.close(); toast(`${kind}を${got.length}枚追加しました`); };
    s.el.querySelector('#dvRetry').onclick = () => { s.close(); input.click(); };
  };
  F('#docCam').onchange = onDocs; F('#docPick').onchange = onDocs;
  drawDocs();

  F('#cancel').onclick = back;
  F('#f-name').addEventListener('input', () => { F('#f-name').classList.remove('err'); F('#nameErr').classList.add('hidden'); });
  F('#f').onsubmit = async e => {
    e.preventDefault();
    const name = F('#f-name').value.trim();
    if (!name) { F('#f-name').classList.add('err'); F('#nameErr').classList.remove('hidden'); F('#f-name').focus(); F('#f-name').scrollIntoView({ block: 'center' }); return; }
    const now = Date.now();
    let memos = src ? (items.find(x => x.id === src.id)?.memos || []) : [];
    const mt = F('#f-memo'); if (mt && mt.value.trim()) memos = [{ id: uid(), text: mt.value.trim(), tag: '', at: now }];
    const rec = {
      id: d.id, name, maker: F('#f-maker').value.trim(), model: F('#f-model').value.trim(),
      purchaseDate: F('#f-date').value || '', warrantyMonths: d.warrantyMonths || null,
      location: F('#f-loc').value.trim(), memos,
      photo: d.photo || null, photoThumb: d.photoThumb || null,
      docs: d.docs.map(x => ({ id: x.id, kind: x.kind, name: x.name || '', blob: x.blob, thumb: x.thumb })),
      demo: src ? !!src.demo : false,
      createdAt: src ? src.createdAt : now, updatedAt: now
    };
    busy(true, '保存しています…');
    try {
      await saveItem(rec);
      busy(false);
      toast(src ? '変更を保存しました' : '登録しました');
      if (src) back(); else go('detail', rec.id, 'replace');
    } catch (err) {
      busy(false);
      toast('保存できませんでした。画像の枚数を減らすか、空き容量を確認してください');
    }
  };
  if (!src) setTimeout(() => F('#f-name').focus({ preventScroll: true }), 50);
}

/* ================= デモデータ ================= */
function canvasBlob(w, h, draw) {
  return new Promise(res => { const c = document.createElement('canvas'); c.width = w; c.height = h; draw(c.getContext('2d'), w, h); c.toBlob(b => res(b), 'image/jpeg', 0.85); });
}
function prodImg(bg, fg, shape) {
  return canvasBlob(640, 480, (g, w, h) => {
    g.fillStyle = bg; g.fillRect(0, 0, w, h);
    g.fillStyle = fg; g.strokeStyle = fg; g.lineWidth = 10;
    const circ = (x, y, r, fill) => { g.beginPath(); g.arc(x, y, r, 0, Math.PI * 2); fill ? g.fill() : g.stroke(); };
    if (shape === 'washer') { g.fillRect(200, 70, 240, 330); g.fillStyle = bg; circ(320, 260, 80, 1); circ(320, 260, 50); g.fillRect(220, 95, 70, 20); }
    if (shape === 'tv') { g.fillRect(110, 90, 420, 250); g.fillStyle = bg; g.fillRect(126, 106, 388, 218); g.fillStyle = fg; g.fillRect(300, 340, 40, 40); g.fillRect(230, 380, 180, 14); }
    if (shape === 'micro') { g.fillRect(140, 130, 360, 220); g.fillStyle = bg; g.fillRect(160, 150, 240, 180); circ(450, 190, 14, 1); circ(450, 240, 14, 1); }
    if (shape === 'fridge') { g.fillRect(230, 40, 180, 400); g.fillStyle = bg; g.fillRect(230, 170, 180, 8); g.fillRect(380, 80, 10, 60); g.fillRect(380, 200, 10, 90); }
    if (shape === 'aircon') { g.beginPath(); g.roundRect ? g.roundRect(90, 150, 460, 150, 28) : g.rect(90, 150, 460, 150); g.fill(); g.fillStyle = bg; g.fillRect(120, 250, 400, 10); g.fillRect(140, 272, 360, 8); circ(510, 185, 8, 1); }
    if (shape === 'vacuum') { circ(320, 250, 150, 1); g.fillStyle = bg; circ(320, 250, 120, 1); g.fillStyle = fg; circ(320, 210, 20, 1); }
    if (shape === 'camera') { g.fillRect(150, 160, 340, 210); g.fillRect(200, 130, 90, 40); g.fillStyle = bg; circ(320, 265, 72, 1); g.fillStyle = fg; circ(320, 265, 50, 1); }
  });
}
function docImg(title, sub, accent) {
  return canvasBlob(600, 800, (g, w) => {
    g.fillStyle = '#fbfbf8'; g.fillRect(0, 0, w, 800);
    g.fillStyle = accent; g.fillRect(0, 0, w, 16);
    g.fillStyle = '#1c2733'; g.font = 'bold 46px sans-serif'; g.textAlign = 'center'; g.fillText(title, w / 2, 112);
    g.font = '26px sans-serif'; g.fillStyle = '#5b6876'; g.fillText(sub, w / 2, 160);
    g.fillStyle = '#c9d2dc'; for (let y = 220; y < 720; y += 42) g.fillRect(60, y, 480 - ((y * 7) % 160), 14);
    g.strokeStyle = accent; g.lineWidth = 4; g.beginPath(); g.arc(470, 680, 50, 0, Math.PI * 2); g.stroke();
  });
}
const relDate = days => { const d = new Date(); d.setDate(d.getDate() + days); return ymd(d); };
const DOCC = { '保証書': '#2d5d8c', '取扱説明書': '#3b4754', 'その他': '#a8540a' };
const DEMO = [
  { name: 'ドラム式洗濯機', maker: 'パナソニック', model: 'NA-LX129A', purchaseDate: '2025-04-12', warrantyMonths: 12, location: 'リビングの引き出し（上段）', img: ['#e8f0f8', '#2d5d8c', 'washer'],
    docs: [['保証書', 'メーカー保証書'], ['取扱説明書', '洗濯乾燥機 取扱説明書'], ['その他', 'レシート']],
    memos: [['修理', '2025年11月、排水エラー（U11）で修理。排水フィルターの詰まりが原因。保証期間内のため無償。'], ['使用上の注意', '乾燥フィルターは毎回掃除すること。洗剤は自動投入タンクに入れる。']] },
  { name: '冷蔵庫', maker: '日立', model: 'R-HW54S', purchaseDate: '2024-06-20', warrantyMonths: 60, location: '説明書ファイル', img: ['#eaf2f4', '#2d6470', 'fridge'],
    docs: [['保証書', '冷蔵庫 保証書'], ['取扱説明書', '冷蔵庫 取扱説明書'], ['その他', '購入証明書']],
    memos: [['購入時の情報', '駅前の家電量販店で購入。リサイクル料金込み。冷却器は5年保証。']] },
  { name: '液晶テレビ 55型', maker: 'ソニー', model: 'KJ-55X80L', purchaseDate: '2023-10-08', warrantyMonths: 36, location: 'テレビ台の引き出し', img: ['#eef0f3', '#3b4754', 'tv'],
    docs: [['保証書', '延長保証書'], ['取扱説明書', 'テレビ 取扱説明書'], ['その他', 'レシート']],
    memos: [['不具合', '電源を入れても画面が映らないことがある。コンセントを抜いて1分待つと直る。']] },
  { name: '電子レンジ', maker: 'シャープ', model: 'RE-F18A', purchaseDate: '2022-08-25', warrantyMonths: 12, location: 'キッチンの棚', img: ['#f4f1ec', '#5b6876', 'micro'],
    docs: [['保証書', 'メーカー保証書'], ['取扱説明書', 'オーブンレンジ 取扱説明書'], ['その他', 'レシート']],
    memos: [['使用上の注意', '金属の容器やアルミホイルは使わない。オーブン使用後は本体が熱くなる。']] },
  { name: 'エアコン（寝室）', maker: 'ダイキン', model: 'AN22ZES', purchaseDate: relDate(-365 + 20), warrantyMonths: 12, location: '寝室のクローゼット', img: ['#eef3f7', '#2d5d8c', 'aircon'],
    docs: [['保証書', 'エアコン 保証書'], ['取扱説明書', 'リモコン 取扱説明書']],
    memos: [['購入時の情報', '設置工事は購入店に依頼。室外機はベランダ。']] },
  { name: 'ロボット掃除機', maker: 'アイロボット', model: '', purchaseDate: relDate(-40), warrantyMonths: null, location: '', img: ['#f1f3f6', '#4a5562', 'vacuum'],
    docs: [['取扱説明書', 'クイックスタートガイド']], memos: [] },
  { name: 'デジタルカメラ', maker: 'キヤノン', model: 'EOS Kiss M2', purchaseDate: '2019-11-03', warrantyMonths: 12, location: '本棚の箱', img: ['#f2f2f0', '#33393f', 'camera'],
    docs: [['保証書', 'カメラ 保証書'], ['その他', '購入証明書']], memos: [] }
];
async function removeDemo() {
  for (const p of items.filter(x => x.demo)) await dbDel(p.id);
  items = items.filter(x => !x.demo);
}
async function addDemo(reset) {
  busy(true, 'デモデータを準備しています…');
  try {
    if (reset) await removeDemo();
    const now = Date.now();
    for (let n = 0; n < DEMO.length; n++) {
      const s = DEMO[n];
      const photo = await prodImg(...s.img);
      const docs = [];
      for (const [k, nm] of s.docs) { const b = await docImg(k, nm, DOCC[k]); docs.push({ id: uid(), kind: k, name: nm, blob: b, thumb: await shrink(b, 480, .8) || b }); }
      const t = now - n * 1000;
      await saveItem({ id: uid(), name: s.name, maker: s.maker, model: s.model, purchaseDate: s.purchaseDate, warrantyMonths: s.warrantyMonths, location: s.location,
        memos: s.memos.map(([tag, text], i) => ({ id: uid(), tag, text, at: t - i * 86400000 })),
        photo, photoThumb: await shrink(photo, 480, .8) || photo, docs, demo: true, createdAt: t, updatedAt: t });
    }
    toast(`デモデータを${DEMO.length}件登録しました`);
  } catch (e) { toast('デモデータを作成できませんでした'); }
  busy(false);
  filters = { age: [], docs: [], warr: [] };
  if (state.v !== 'home') go('home', null, 'replace'); else { render(); window.scrollTo(0, 0); }
}

/* ================= 以前のデータの変換 ================= */
async function migrate() {
  for (const p of items) {
    let ch = false;
    if (!Array.isArray(p.memos)) {
      let t = typeof p.memo === 'string' ? p.memo : '';
      if (t.includes('（サンプルデータ）')) { p.demo = true; t = t.replace(/\n?（サンプルデータ）/, '').trim(); }
      p.memos = t ? [{ id: uid(), text: t, tag: '', at: p.updatedAt || p.createdAt || Date.now() }] : [];
      delete p.memo; ch = true;
    }
    for (const d of p.docs || []) {
      if (!KINDS.includes(d.kind)) { d.name = d.name || d.kind; d.kind = 'その他'; ch = true; }
    }
    if (ch) { try { await dbPut(p); } catch (e) {} }
  }
}

/* ================= 起動 ================= */
const setPh = () => { qEl.placeholder = innerWidth < 480 ? '製品名・メーカー・保管場所など' : '製品名・メーカー・保管場所などで検索'; };
setPh(); addEventListener('resize', setPh);
(async () => {
  view.innerHTML = '<p class="hint" style="text-align:center;padding:40px 0">読み込み中…</p>';
  db = await openDB();
  try { items = await dbAll(); } catch (e) { items = []; }
  await migrate();
  try { navigator.storage && navigator.storage.persist && navigator.storage.persist(); } catch (e) {}
  try { history.replaceState({ v: 'home' }, ''); } catch (e) {}
  render();
  window.__mk = { search, toReading, norm, subDist, expiry, status, items: () => items, passFilters };
})();
}
</script>
</body>
</html>
