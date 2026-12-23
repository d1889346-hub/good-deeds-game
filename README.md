[今天的好人好事 (2).html](https://github.com/user-attachments/files/36764981/2.html)
<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#2d243b">
<title>好人好事｜公車上的道德選擇</title>
<style>
:root{
  --bg-deep:#1f1b2e;
  --bg-mid:#2c2540;
  --cream:#fff8eb;
  --paper:#fdf6e7;
  --paper-2:#f4e8d1;
  --ink:#2a2233;
  --ink-soft:#5c5068;
  --border:#3b2f4a;
  --border-light:#d8c7ab;
  --sunset:#f28f5b;
  --sunset-dark:#c96135;
  --gold:#f6c453;
  --teal:#4f8d8d;
  --teal-soft:#dceceb;
  --plum:#6a528a;
  --plum-soft:#ece5f4;
  --rose:#c85a6a;
  --rose-soft:#f9e4e7;
  --shadow:0 4px 0 rgba(31,27,46,.22);
  --shadow-btn:0 4px 0 #8d3d1e;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0;min-height:100%}
body{
  background:
    radial-gradient(circle at 20% 0%,#493659 0%,transparent 52%),
    radial-gradient(circle at 90% 100%,#3e2e4f 0%,transparent 50%),
    linear-gradient(180deg,#251f36 0%,#1d192b 100%);
  color:var(--ink);
  font-family:"Noto Sans TC","PingFang TC","Microsoft JhengHei",system-ui,sans-serif;
  line-height:1.65;
  overflow-x:hidden;
}
button{font:inherit;cursor:pointer;touch-action:manipulation}
.wrap{
  max-width:920px;
  margin:0 auto;
  padding:16px 14px 44px;
}

/* Header HUD */
.top{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:12px;
  margin-bottom:14px;
  padding:10px 14px;
  background:rgba(43,35,61,.9);
  border:2px solid #594a70;
  border-radius:14px;
  box-shadow:0 4px 0 rgba(0,0,0,.28);
  color:#fff6e8;
}
.brand-group{display:flex;align-items:center;gap:10px}
.brand-badge{
  width:38px;height:38px;border-radius:10px;
  background:linear-gradient(180deg,#f7ca62,#df8f3c);
  border:2px solid #3b2618;
  display:grid;place-items:center;
  box-shadow:0 2px 0 #3b2618;
  flex-shrink:0;
}
.sub{
  font-size:11px;
  letter-spacing:1.6px;
  color:#cbbde0;
  font-weight:700;
  text-transform:uppercase;
}
.brand{
  font-weight:900;
  font-size:clamp(18px,3.2vw,23px);
  letter-spacing:1px;
  line-height:1.2;
}
.pill{
  font-size:12px;
  font-weight:700;
  color:#2b2234;
  background:linear-gradient(180deg,#ffe9b5,#f4c76b);
  border:2px solid #5a3c19;
  padding:6px 12px;
  border-radius:999px;
  white-space:nowrap;
  box-shadow:0 2px 0 #5a3c19;
}

/* Main Panel / Game Frame */
.screen{animation:fadeSlide .35s ease both}
@keyframes fadeSlide{
  from{opacity:0;transform:translateY(10px)}
  to{opacity:1;transform:translateY(0)}
}
@keyframes busBob{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-2px)}
}
@keyframes floatCloud{
  0%,100%{transform:translateX(0)}
  50%{transform:translateX(6px)}
}
.scene-frame{
  position:relative;
  border:4px solid var(--border);
  border-radius:18px;
  overflow:hidden;
  background:#2d2540;
  box-shadow:0 6px 0 rgba(14,11,22,.45),inset 0 0 0 2px rgba(255,248,235,.18);
  margin-bottom:14px;
}
.scene-svg-wrap{
  width:100%;
  aspect-ratio:16 / 8.5;
  display:block;
  background:#261f38;
  image-rendering:pixelated;
}
.scene-svg-wrap svg{
  width:100%;
  height:100%;
  display:block;
  shape-rendering:crispEdges;
}
.scene-overlay-title{
  position:relative;
  padding:16px 18px 18px;
  background:linear-gradient(180deg,#2c233d 0%,#231b31 100%);
  border-top:3px solid #4d3f66;
  text-align:center;
  color:#fff6e8;
}
.game-title{
  font-size:clamp(30px,6vw,44px);
  font-weight:900;
  margin:4px 0 6px;
  letter-spacing:3px;
  color:#ffe9a8;
  text-shadow:0 4px 0 #8a4424,0 6px 14px rgba(0,0,0,.45);
}
.game-subtitle{
  display:inline-block;
  font-size:12px;
  letter-spacing:2.4px;
  color:#e8d8f8;
  background:rgba(255,255,255,.08);
  border:1px solid rgba(255,255,255,.2);
  padding:4px 12px;
  border-radius:999px;
}

/* Cards */
.card{
  background:var(--cream);
  border:3px solid var(--border);
  border-radius:16px;
  padding:18px 18px 20px;
  box-shadow:var(--shadow);
  margin:14px 0;
  position:relative;
}
.card::before{
  content:"";
  position:absolute;
  inset:4px;
  border:1px dashed rgba(59,47,74,.14);
  border-radius:11px;
  pointer-events:none;
}
.card-title-row{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:8px;
  flex-wrap:wrap;
  margin-bottom:8px;
}
h1{font-size:28px;margin:6px 0}
h2{font-size:clamp(20px,3.2vw,23px);margin:0 0 10px;color:var(--ink)}
p{margin:8px 0;font-size:16px;line-height:1.78}
.muted{color:var(--ink-soft)}
.small{font-size:14px}
.tiny{font-size:12px}

.tag{
  display:inline-flex;
  align-items:center;
  gap:6px;
  border-radius:8px;
  background:var(--plum);
  color:#fff8eb;
  padding:5px 11px;
  font-size:12px;
  font-weight:800;
  letter-spacing:.6px;
  border:2px solid #332447;
  box-shadow:0 2px 0 rgba(0,0,0,.18);
}
.place-pill{
  font-size:13px;
  font-weight:700;
  color:#3c314a;
  background:var(--paper-2);
  border:2px solid var(--border-light);
  padding:4px 10px;
  border-radius:999px;
}

.intro-list{
  margin:12px 0 6px;
  padding:12px 16px 12px 32px;
  background:var(--paper-2);
  border:2px solid var(--border-light);
  border-radius:12px;
  color:#463954;
  font-size:14.5px;
  line-height:1.8;
}

/* Progress HUD */
.hud-bar{
  background:rgba(43,35,61,.92);
  border:2px solid #594a70;
  border-radius:14px;
  padding:10px 14px;
  margin-bottom:12px;
  color:#fff6e8;
  box-shadow:0 3px 0 rgba(0,0,0,.22);
}
.progressrow{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:10px;
  font-size:13.5px;
  font-weight:700;
  margin-bottom:7px;
  color:#f5e9d3;
}
.track{
  height:12px;
  background:#1d1729;
  border:2px solid #63547d;
  border-radius:999px;
  overflow:hidden;
}
.track span{
  display:block;
  height:100%;
  width:0;
  background:repeating-linear-gradient(
    90deg,
    #f6c453 0px,
    #f6c453 14px,
    #f09b4a 14px,
    #f09b4a 18px
  );
  transition:width .35s cubic-bezier(.22,1,.36,1);
}

/* Buttons & Choice Cards */
.primary{
  width:100%;
  border:3px solid #4a2312;
  border-radius:14px;
  background:linear-gradient(180deg,#f7a15d 0%,#df6b3c 100%);
  color:#fffdf8;
  font-weight:900;
  font-size:18px;
  letter-spacing:.8px;
  padding:15px 18px;
  margin-top:14px;
  box-shadow:var(--shadow-btn);
  transition:transform .08s ease,box-shadow .08s ease,filter .15s ease;
}
.primary:active{
  transform:translateY(3px);
  box-shadow:0 1px 0 #8d3d1e;
}
.primary:disabled{
  opacity:.65;
  cursor:default;
}

.choice{
  display:flex;
  align-items:flex-start;
  gap:12px;
  width:100%;
  text-align:left;
  border:3px solid #cbb797;
  border-radius:14px;
  background:#fffdf8;
  padding:15px 16px;
  margin:11px 0;
  font-size:16px;
  font-weight:600;
  line-height:1.6;
  color:var(--ink);
  box-shadow:0 4px 0 #d5c3a7;
  transition:transform .08s ease,box-shadow .08s ease,border-color .12s ease,background .12s ease;
}
.choice-num{
  flex-shrink:0;
  width:30px;
  height:30px;
  border-radius:9px;
  background:var(--plum-soft);
  border:2px solid #8a73aa;
  color:#412d60;
  font-weight:900;
  font-size:15px;
  display:grid;
  place-items:center;
  margin-top:1px;
}
.choice-text{flex:1}
.choice:active:not(:disabled){
  transform:translateY(3px);
  box-shadow:0 1px 0 #cbb797;
  border-color:var(--plum);
  background:#f8f3ff;
}
.choice:focus-visible{
  outline:3px solid var(--gold);
  outline-offset:2px;
}
.choice:disabled{
  opacity:.62;
  cursor:default;
}
@media(hover:hover){
  .choice:hover:not(:disabled){
    border-color:var(--plum);
    background:#faf6ff;
    box-shadow:0 4px 0 #b8a3d1;
  }
}

/* Result Panel */
.result-card{
  border-width:3px;
}
.result-card.is-bad{
  border-color:#9e3c4b;
  background:#fff8f8;
}
.result-card.is-good{
  border-color:#3b7575;
  background:#f6fbfb;
}
.result-badge{
  display:inline-flex;
  align-items:center;
  gap:8px;
  padding:6px 13px;
  border-radius:10px;
  font-size:14px;
  font-weight:900;
  margin-bottom:10px;
  border:2px solid transparent;
}
.result-card.is-bad .result-badge{
  background:var(--rose-soft);
  color:#8a2a39;
  border-color:#d4828f;
}
.result-card.is-good .result-badge{
  background:var(--teal-soft);
  color:#255a5a;
  border-color:#74b0b0;
}
.view{
  background:#f2eadb;
  border:2px solid #d7c7ad;
  border-left:6px solid var(--plum);
  border-radius:10px;
  padding:12px 14px;
  margin-top:14px;
  font-size:15px;
}
.view-label{
  display:inline-block;
  font-size:12px;
  font-weight:900;
  color:#4c376d;
  letter-spacing:.5px;
  margin-bottom:4px;
}
.risk-note{
  display:inline-block;
  margin-top:12px;
  padding:5px 10px;
  border-radius:8px;
  background:rgba(59,47,74,.07);
  color:var(--ink-soft);
  font-size:12.5px;
  font-weight:700;
}

/* Ending Stats & Journey Log */
.summary-grid{
  display:grid;
  grid-template-columns:repeat(3,minmax(0,1fr));
  gap:10px;
  margin-top:12px;
}
.stat-box{
  background:var(--paper-2);
  border:2px solid var(--border-light);
  border-radius:12px;
  padding:12px 10px;
  text-align:center;
}
.stat-box b{
  display:block;
  font-size:24px;
  color:var(--plum);
  line-height:1.2;
}
.stat-box span{
  font-size:12.5px;
  color:var(--ink-soft);
  font-weight:700;
}
.records-list{
  display:grid;
  gap:10px;
}
.record-card{
  background:#fffdf8;
  border:2px solid #d9c8ac;
  border-left:6px solid var(--teal);
  border-radius:12px;
  padding:12px 14px;
}
.record-card.is-bad{
  border-left-color:var(--rose);
}
.record-head{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:8px;
  flex-wrap:wrap;
  margin-bottom:5px;
}
.record-title{font-weight:900;font-size:16px}
.record-status{
  font-size:12px;
  font-weight:800;
  padding:3px 9px;
  border-radius:999px;
  background:var(--teal-soft);
  color:#255a5a;
}
.record-card.is-bad .record-status{
  background:var(--rose-soft);
  color:#8a2a39;
}
.outcome{
  border:2px solid #967db8;
  border-left:6px solid var(--plum);
  padding:13px 15px;
  background:#f4eefb;
  border-radius:10px;
  margin-top:12px;
  font-size:15.5px;
  font-weight:600;
}
.quote-card{
  background:linear-gradient(135deg,#fff3d6,#f7e8ca);
  border-color:#8a6130;
}
.footer{
  text-align:center;
  font-size:12px;
  color:#b9accb;
  padding:18px 8px 6px;
  letter-spacing:.5px;
}
.hidden{display:none!important}

/* Tablet Landscape & Larger Screens */
@media(min-width:860px){
  .wrap{padding:20px 20px 48px}
  .scene-svg-wrap{aspect-ratio:16 / 7.5}
}
@media(max-width:560px){
  .wrap{padding:10px 10px 32px}
  .top{padding:8px 10px}
  .pill{font-size:11px;padding:5px 9px}
  .card{padding:14px 13px 16px}
  .choice{padding:13px 12px;font-size:15.5px}
  .summary-grid{grid-template-columns:1fr 1fr 1fr;gap:7px}
  .stat-box{padding:10px 6px}
  .stat-box b{font-size:20px}
}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <div class="brand-group">
      <div class="brand-badge" aria-hidden="true">
        <svg viewBox="0 0 24 24" width="24" height="24" shape-rendering="crispEdges">
          <rect x="3" y="4" width="18" height="14" rx="2" fill="#e65f3d"/>
          <rect x="3" y="4" width="18" height="3" fill="#ff9e66"/>
          <rect x="5" y="8" width="6" height="5" fill="#d9f3ff"/>
          <rect x="13" y="8" width="6" height="5" fill="#d9f3ff"/>
          <rect x="3" y="14" width="18" height="2" fill="#ffd166"/>
          <rect x="5" y="18" width="4" height="3" fill="#2b2234"/>
          <rect x="15" y="18" width="4" height="3" fill="#2b2234"/>
        </svg>
      </div>
      <div>
        <div class="sub">PIXEL STORY · CLASSROOM EDITION</div>
        <div class="brand">好人好事｜公車上的道德選擇</div>
      </div>
    </div>
    <span class="pill">八年級適用・約 10 分鐘</span>
  </header>

  <!-- INTRO SCREEN -->
  <section id="intro" class="screen">
    <div class="scene-frame">
      <div class="scene-svg-wrap" id="introArt"></div>
      <div class="scene-overlay-title">
        <div class="game-subtitle">GOOD DEEDS, DIFFERENT STORIES</div>
        <h1 class="game-title">好人好事</h1>
      </div>
    </div>
    <div class="card">
      <h2>今天放學，你搭上了一班塞車的公車。</h2>
      <p>車程比平常更久，車上陸續發生十件事情。你會遇到需要幫助的人、意見不同的乘客，也可能碰上意想不到的誤會。</p>
      <p><b>遊戲任務：</b>做出你的選擇，觀察事情如何發展，並試著理解不同的人為什麼會有不同看法。</p>
      <ul class="intro-list">
        <li>每個事件的意外機率會逐步提高，但各事件獨立判定。</li>
        <li>同一選擇在不同次遊玩中，可能出現不同結果。</li>
        <li>沒有「好人分數」或唯一正確結局，請留意動機、影響與他人觀點。</li>
      </ul>
      <button class="primary" id="startBtn" type="button">上車，開始旅程 →</button>
    </div>
  </section>

  <!-- GAME SCREEN -->
  <section id="game" class="screen hidden">
    <div class="hud-bar">
      <div class="progressrow">
        <span id="eventCount">事件 1 / 10</span>
        <span id="time">16:20・放學塞車中</span>
      </div>
      <div class="track"><span id="bar"></span></div>
    </div>

    <div class="scene-frame">
      <div class="scene-svg-wrap" id="sceneArt"></div>
    </div>

    <div class="card">
      <div class="card-title-row">
        <span class="tag" id="eventTag">突發事件 01</span>
        <span class="place-pill" id="place">公車前方</span>
      </div>
      <h2 id="eventTitle"></h2>
      <p id="eventDesc"></p>
    </div>

    <div class="card" id="choiceCard">
      <h2 style="font-size:18px;margin-bottom:4px">你會怎麼做？</h2>
      <p class="small muted" style="margin-top:0">選擇你認為合適的處理方式。每個選項都可能有不同影響。</p>
      <div id="choices"></div>
    </div>

    <div class="card result-card hidden" id="resultCard">
      <div class="result-badge" id="resultBadge"></div>
      <h2 id="resultHeading"></h2>
      <p id="resultBody"></p>
      <div class="view">
        <div class="view-label">另一個人的觀點</div>
        <p id="viewText" style="margin:2px 0 0"></p>
      </div>
      <div class="risk-note" id="riskNote"></div>
      <button class="primary" id="nextBtn" type="button">繼續搭車 →</button>
    </div>
  </section>

  <!-- ENDING SCREEN -->
  <section id="ending" class="screen hidden">
    <div class="scene-frame">
      <div class="scene-svg-wrap" id="endingArt"></div>
      <div class="scene-overlay-title">
        <div class="game-subtitle">JOURNEY COMPLETE · ARRIVED</div>
        <h1 class="game-title" style="font-size:clamp(26px,5vw,36px)">抵達終點站！</h1>
      </div>
    </div>

    <div class="card">
      <h2 id="endTitle">今天的旅程</h2>
      <p id="endText"></p>
      <div class="summary-grid" id="summaryStats"></div>
    </div>

    <div class="card">
      <h2>十件事件旅程紀錄</h2>
      <div class="records-list" id="records"></div>
    </div>

    <div class="card">
      <h2>下車前，想一想</h2>
      <p class="small muted">如果你認為自己做了一件好事，卻有人因此不高興，你會怎麼看待自己的行為？</p>
      <div class="reflection" id="reflection">
        <button class="choice" type="button" data-answer="a">
          <span class="choice-num">A</span>
          <span class="choice-text">我的出發點是善意的，所以我不需要再想太多。</span>
        </button>
        <button class="choice" type="button" data-answer="b">
          <span class="choice-num">B</span>
          <span class="choice-text">我應該檢查自己的做法，也理解別人為何不舒服。</span>
        </button>
        <button class="choice" type="button" data-answer="c">
          <span class="choice-num">C</span>
          <span class="choice-text">我可以保留自己的立場，但不急著把不同意我的人當成壞人。</span>
        </button>
      </div>
      <div class="outcome hidden" id="reflectionResult"></div>
    </div>

    <div class="card quote-card">
      <h2>今天帶走的一句話</h2>
      <p style="font-size:17px;font-weight:800;color:#4a3118;margin-bottom:2px">「我可以相信自己的善意，也要願意理解別人的處境。理解不同觀點，不代表必須認同所有行為。」</p>
    </div>

    <button class="primary" id="againBtn" type="button">再搭一次公車，看看不同的故事</button>
  </section>

  <div class="footer">好人好事｜公車上的道德選擇・每個人都有自己的故事</div>
</div>

<script>
(()=>{
"use strict";
const $=id=>document.getElementById(id);

/* === 精緻日系像素 SVG 場景繪製系統 (320 x 170 虛擬畫布) === */
const svgWrap=(body)=>`<svg viewBox="0 0 320 170" xmlns="http://www.w3.org/2000/svg" shape-rendering="crispEdges">${body}</svg>`;

function pxPerson(x,y,hair,skin,shirt,pants,extra=""){
  return `
  <g transform="translate(${x},${y})">
    <rect x="-1" y="24" width="12" height="3" fill="rgba(20,14,28,.22)"/>
    <rect x="2" y="0" width="6" height="2" fill="${hair}"/>
    <rect x="1" y="2" width="8" height="3" fill="${hair}"/>
    <rect x="1" y="5" width="8" height="5" fill="${skin}"/>
    <rect x="2" y="7" width="1" height="1" fill="#2a1f2d"/>
    <rect x="6" y="7" width="1" height="1" fill="#2a1f2d"/>
    <rect x="0" y="10" width="10" height="9" fill="${shirt}"/>
    <rect x="0" y="10" width="2" height="7" fill="${shirt}" opacity=".85"/>
    <rect x="8" y="10" width="2" height="7" fill="${shirt}" opacity=".85"/>
    <rect x="1" y="19" width="3" height="6" fill="${pants}"/>
    <rect x="6" y="19" width="3" height="6" fill="${pants}"/>
    <rect x="1" y="24" width="4" height="2" fill="#2b2433"/>
    <rect x="6" y="24" width="4" height="2" fill="#2b2433"/>
    ${extra}
  </g>`;
}

function busInteriorBase(windowSky="#ffd8a6",windowMid="#f5a278",isRain=false,outsideWall=false){
  const sky = isRain
    ? `<rect x="0" y="14" width="320" height="66" fill="#4f6378"/>
       <rect x="0" y="42" width="320" height="38" fill="#6b8096"/>`
    : `<rect x="0" y="14" width="320" height="34" fill="${windowSky}"/>
       <rect x="0" y="48" width="320" height="32" fill="${windowMid}"/>`;
  const buildings = outsideWall
    ? `<rect x="0" y="18" width="320" height="62" fill="#e6dcc8"/>
       <rect x="0" y="18" width="320" height="6" fill="#c7b89c"/>`
    : `<rect x="8" y="34" width="36" height="46" fill="#6b5d7a"/>
       <rect x="14" y="42" width="6" height="6" fill="#ffe19e"/>
       <rect x="26" y="42" width="6" height="6" fill="#ffe19e"/>
       <rect x="52" y="24" width="44" height="56" fill="#5b4e6b"/>
       <rect x="60" y="34" width="6" height="6" fill="#ffd98a"/>
       <rect x="74" y="34" width="6" height="6" fill="#ffd98a"/>
       <rect x="60" y="48" width="6" height="6" fill="#ffd98a"/>
       <rect x="112" y="38" width="52" height="42" fill="#706180"/>
       <rect x="180" y="28" width="40" height="52" fill="#584a69"/>
       <rect x="228" y="36" width="46" height="44" fill="#685978"/>
       <rect x="282" y="26" width="38" height="54" fill="#544763"/>`;
  const rain = isRain ? `
    <g fill="#cfe8ff" opacity=".8">
      <rect x="24" y="22" width="2" height="10"/><rect x="44" y="40" width="2" height="12"/>
      <rect x="78" y="20" width="2" height="10"/><rect x="116" y="32" width="2" height="12"/>
      <rect x="148" y="18" width="2" height="10"/><rect x="192" y="38" width="2" height="12"/>
      <rect x="234" y="24" width="2" height="10"/><rect x="278" y="36" width="2" height="12"/>
    </g>` : "";
  return `
    ${sky}
    ${buildings}
    ${rain}
    <!-- Ceiling & Handrail -->
    <rect x="0" y="0" width="320" height="16" fill="#3c314a"/>
    <rect x="0" y="16" width="320" height="4" fill="#f3c969"/>
    <rect x="0" y="20" width="320" height="2" fill="#c79b3c"/>
    <rect x="44" y="22" width="2" height="16" fill="#9ea3b0"/>
    <rect x="40" y="36" width="10" height="10" fill="none" stroke="#f3c969" stroke-width="2"/>
    <rect x="108" y="22" width="2" height="16" fill="#9ea3b0"/>
    <rect x="104" y="36" width="10" height="10" fill="none" stroke="#f3c969" stroke-width="2"/>
    <rect x="176" y="22" width="2" height="16" fill="#9ea3b0"/>
    <rect x="172" y="36" width="10" height="10" fill="none" stroke="#f3c969" stroke-width="2"/>
    <rect x="248" y="22" width="2" height="16" fill="#9ea3b0"/>
    <rect x="244" y="36" width="10" height="10" fill="none" stroke="#f3c969" stroke-width="2"/>
    <!-- Window pillars -->
    <rect x="0" y="16" width="12" height="68" fill="#463a57"/>
    <rect x="96" y="16" width="10" height="68" fill="#463a57"/>
    <rect x="206" y="16" width="10" height="68" fill="#463a57"/>
    <rect x="308" y="16" width="12" height="68" fill="#463a57"/>
    <!-- Lower wall & floor -->
    <rect x="0" y="80" width="320" height="4" fill="#e8d6b7"/>
    <rect x="0" y="84" width="320" height="28" fill="#6b5e78"/>
    <rect x="0" y="112" width="320" height="58" fill="#9c8f88"/>
    <rect x="0" y="112" width="320" height="4" fill="#7a6f6a"/>
    <!-- Floor tiles -->
    <g fill="#8c7f79">
      <rect x="20" y="128" width="24" height="2"/><rect x="84" y="140" width="28" height="2"/>
      <rect x="150" y="126" width="22" height="2"/><rect x="220" y="144" width="30" height="2"/>
      <rect x="272" y="130" width="24" height="2"/>
    </g>
    <!-- Safety Pole -->
    <rect x="158" y="16" width="4" height="114" fill="#e5b84b"/>
    <rect x="158" y="16" width="2" height="114" fill="#ffe18a"/>
  `;
}

const scenes = {
  intro: svgWrap(`
    <!-- Sunset Sky -->
    <rect width="320" height="170" fill="#2c2345"/>
    <rect y="0" width="320" height="32" fill="#4c3563"/>
    <rect y="32" width="320" height="26" fill="#8b4d6e"/>
    <rect y="58" width="320" height="24" fill="#d9735f"/>
    <rect y="82" width="320" height="22" fill="#f6a868"/>
    <!-- Setting Sun -->
    <circle cx="242" cy="76" r="22" fill="#ffe194"/>
    <circle cx="242" cy="76" r="28" fill="#ffd27d" opacity=".28"/>
    <!-- Clouds -->
    <g style="animation:floatCloud 7s ease-in-out infinite">
      <rect x="34" y="26" width="38" height="8" fill="#ffd0a1" opacity=".65"/>
      <rect x="44" y="20" width="20" height="6" fill="#ffe1bc" opacity=".65"/>
      <rect x="148" y="38" width="48" height="8" fill="#f7b296" opacity=".6"/>
      <rect x="160" y="32" width="24" height="6" fill="#ffd2b0" opacity=".6"/>
    </g>
    <!-- Distant City Skyline -->
    <rect x="0" y="64" width="32" height="44" fill="#402d4e"/>
    <rect x="28" y="48" width="36" height="60" fill="#352542"/>
    <rect x="36" y="58" width="6" height="6" fill="#ffd98a"/>
    <rect x="48" y="58" width="6" height="6" fill="#ffd98a"/>
    <rect x="36" y="72" width="6" height="6" fill="#ffd98a"/>
    <rect x="70" y="56" width="42" height="52" fill="#463254"/>
    <rect x="78" y="66" width="6" height="6" fill="#ffe4a3"/>
    <rect x="92" y="66" width="6" height="6" fill="#ffe4a3"/>
    <rect x="120" y="44" width="38" height="64" fill="#342340"/>
    <rect x="128" y="54" width="6" height="6" fill="#ffd98a"/>
    <rect x="142" y="54" width="6" height="6" fill="#ffd98a"/>
    <rect x="128" y="68" width="6" height="6" fill="#ffd98a"/>
    <rect x="170" y="60" width="34" height="48" fill="#463254"/>
    <rect x="274" y="50" width="46" height="58" fill="#342340"/>
    <rect x="284" y="60" width="6" height="6" fill="#ffd98a"/>
    <rect x="298" y="60" width="6" height="6" fill="#ffd98a"/>
    <!-- Trees & Sidewalk -->
    <rect x="0" y="102" width="320" height="10" fill="#8b7985"/>
    <rect x="0" y="108" width="320" height="4" fill="#5e505c"/>
    <rect x="14" y="80" width="22" height="20" fill="#3a6b63"/>
    <rect x="18" y="74" width="14" height="8" fill="#4d877d"/>
    <rect x="23" y="98" width="4" height="8" fill="#4a312c"/>
    <rect x="286" y="78" width="24" height="22" fill="#3a6b63"/>
    <rect x="292" y="72" width="14" height="8" fill="#4d877d"/>
    <rect x="296" y="98" width="4" height="8" fill="#4a312c"/>
    <!-- Road -->
    <rect x="0" y="112" width="320" height="58" fill="#3d3948"/>
    <rect x="0" y="138" width="320" height="4" fill="#ffd27d" opacity=".8"/>
    <rect x="0" y="142" width="320" height="28" fill="#332f3d"/>
    <!-- Lane dashes -->
    <g fill="#dfd4c5" opacity=".7">
      <rect x="14" y="154" width="24" height="3"/><rect x="66" y="154" width="24" height="3"/>
      <rect x="122" y="154" width="24" height="3"/><rect x="178" y="154" width="24" height="3"/>
      <rect x="234" y="154" width="24" height="3"/><rect x="286" y="154" width="24" height="3"/>
    </g>
    <!-- Background Cars in traffic -->
    <g transform="translate(226,118)">
      <rect x="4" y="6" width="34" height="12" fill="#4e7da1"/>
      <rect x="10" y="0" width="20" height="8" fill="#6396bd"/>
      <rect x="12" y="2" width="7" height="5" fill="#d9f0ff"/>
      <rect x="21" y="2" width="7" height="5" fill="#d9f0ff"/>
      <rect x="8" y="16" width="6" height="5" fill="#231e2a"/>
      <rect x="28" y="16" width="6" height="5" fill="#231e2a"/>
      <rect x="36" y="10" width="3" height="4" fill="#ffe17d"/>
    </g>
    <g transform="translate(18,120)">
      <rect x="0" y="6" width="32" height="11" fill="#e6b44c"/>
      <rect x="6" y="0" width="18" height="7" fill="#f5cc6e"/>
      <rect x="8" y="2" width="6" height="4" fill="#d9f0ff"/>
      <rect x="16" y="2" width="6" height="4" fill="#d9f0ff"/>
      <rect x="5" y="15" width="5" height="5" fill="#231e2a"/>
      <rect x="22" y="15" width="5" height="5" fill="#231e2a"/>
    </g>
    <!-- Hero Pixel Bus -->
    <g style="animation:busBob 2.4s ease-in-out infinite" transform="translate(66,78)">
      <rect x="4" y="54" width="142" height="6" fill="rgba(0,0,0,.35)"/>
      <rect x="0" y="6" width="148" height="46" rx="4" fill="#e66a45"/>
      <rect x="0" y="6" width="148" height="8" fill="#ff9e68"/>
      <rect x="0" y="34" width="148" height="8" fill="#f7cf6a"/>
      <rect x="0" y="42" width="148" height="10" fill="#c95031"/>
      <!-- Bus Windows -->
      <rect x="8" y="16" width="24" height="16" fill="#d8f2ff"/>
      <rect x="36" y="16" width="24" height="16" fill="#d8f2ff"/>
      <rect x="64" y="16" width="24" height="16" fill="#d8f2ff"/>
      <rect x="92" y="16" width="24" height="16" fill="#d8f2ff"/>
      <rect x="120" y="16" width="22" height="22" fill="#ffeec2"/>
      <!-- Window silhouettes -->
      <rect x="16" y="22" width="8" height="10" fill="#3e334d"/>
      <rect x="46" y="23" width="8" height="9" fill="#5e4b6b"/>
      <rect x="74" y="22" width="8" height="10" fill="#3e334d"/>
      <!-- Destination LED -->
      <rect x="116" y="9" width="26" height="6" fill="#241c2e"/>
      <rect x="118" y="11" width="14" height="2" fill="#ffbe55"/>
      <!-- Headlight & Wheels -->
      <rect x="142" y="42" width="6" height="6" fill="#fff2b2"/>
      <rect x="148" y="40" width="26" height="12" fill="#fff2b2" opacity=".18"/>
      <rect x="20" y="46" width="18" height="12" fill="#231e2b"/>
      <rect x="24" y="49" width="10" height="6" fill="#9ea3b0"/>
      <rect x="108" y="46" width="18" height="12" fill="#231e2b"/>
      <rect x="112" y="49" width="10" height="6" fill="#9ea3b0"/>
    </g>
    <!-- Bus Stop Sign -->
    <g transform="translate(274,80)">
      <rect x="4" y="10" width="3" height="26" fill="#d4d7de"/>
      <rect x="0" y="0" width="12" height="12" fill="#f6c453"/>
      <rect x="2" y="2" width="8" height="8" fill="#4f8d8d"/>
    </g>
  `),
  ending: svgWrap(`
    <!-- Evening Sky -->
    <rect width="320" height="170" fill="#1d1a33"/>
    <rect y="0" width="320" height="44" fill="#292447"/>
    <rect y="44" width="320" height="36" fill="#4d3763"/>
    <rect y="80" width="320" height="26" fill="#8f546b"/>
    <!-- Stars & Moon -->
    <g fill="#fff5cc">
      <rect x="30" y="18" width="2" height="2"/><rect x="74" y="28" width="2" height="2"/>
      <rect x="128" y="14" width="2" height="2"/><rect x="190" y="26" width="2" height="2"/>
      <rect x="240" y="16" width="2" height="2"/><rect x="288" y="34" width="2" height="2"/>
    </g>
    <circle cx="266" cy="36" r="14" fill="#ffe8a6"/>
    <circle cx="272" cy="32" r="12" fill="#292447"/>
    <!-- City buildings with warm lit windows -->
    <rect x="0" y="66" width="48" height="46" fill="#2d2642"/>
    <rect x="10" y="76" width="6" height="6" fill="#ffd98a"/>
    <rect x="24" y="76" width="6" height="6" fill="#ffd98a"/>
    <rect x="54" y="54" width="52" height="58" fill="#241e36"/>
    <rect x="64" y="64" width="6" height="6" fill="#ffd98a"/>
    <rect x="80" y="64" width="6" height="6" fill="#ffd98a"/>
    <rect x="64" y="80" width="6" height="6" fill="#ffd98a"/>
    <rect x="220" y="62" width="100" height="50" fill="#2a223b"/>
    <rect x="234" y="72" width="8" height="8" fill="#ffd98a"/>
    <rect x="254" y="72" width="8" height="8" fill="#ffd98a"/>
    <rect x="278" y="72" width="8" height="8" fill="#ffd98a"/>
    <!-- Terminal shelter -->
    <rect x="116" y="70" width="96" height="42" fill="#3c314a"/>
    <rect x="110" y="64" width="108" height="8" fill="#f29b57"/>
    <rect x="124" y="78" width="80" height="22" fill="#5e4d70"/>
    <rect x="128" y="82" width="72" height="14" fill="#ffe6b0" opacity=".25"/>
    <!-- Streetlamp -->
    <rect x="102" y="56" width="3" height="58" fill="#6b6378"/>
    <rect x="96" y="54" width="14" height="4" fill="#ffe69e"/>
    <circle cx="103" cy="60" r="18" fill="#ffe69e" opacity=".14"/>
    <!-- Road & Bus -->
    <rect x="0" y="112" width="320" height="58" fill="#312c3b"/>
    <rect x="0" y="140" width="320" height="3" fill="#ffd27d" opacity=".6"/>
    <g transform="translate(88,88)">
      <rect x="0" y="6" width="128" height="38" rx="4" fill="#e66a45"/>
      <rect x="0" y="6" width="128" height="7" fill="#ff9e68"/>
      <rect x="0" y="28" width="128" height="7" fill="#f7cf6a"/>
      <rect x="8" y="14" width="22" height="12" fill="#ffeec2"/>
      <rect x="34" y="14" width="22" height="12" fill="#ffeec2"/>
      <rect x="60" y="14" width="22" height="12" fill="#ffeec2"/>
      <rect x="86" y="14" width="34" height="18" fill="#ffeec2"/>
      <rect x="16" y="38" width="16" height="10" fill="#1e1926"/>
      <rect x="92" y="38" width="16" height="10" fill="#1e1926"/>
    </g>
    ${pxPerson(62,92,"#2f2438","#f7d3b4","#5d8b8c","#363b54")}
    ${pxPerson(236,92,"#453129","#f2c7a4","#d9735f","#2d3247")}
  `),
  /* 1. 跌倒的老爺爺 */
  ev0: svgWrap(`
    ${busInteriorBase()}
    <!-- Back door -->
    <rect x="242" y="24" width="44" height="88" fill="#50445e"/>
    <rect x="246" y="28" width="16" height="44" fill="#b8d8e8"/>
    <rect x="266" y="28" width="16" height="44" fill="#b8d8e8"/>
    <!-- Seats -->
    <rect x="28" y="88" width="32" height="24" fill="#4f8d8d"/>
    <rect x="28" y="82" width="32" height="8" fill="#68abab"/>
    <rect x="68" y="88" width="32" height="24" fill="#4f8d8d"/>
    <rect x="68" y="82" width="32" height="8" fill="#68abab"/>
    <!-- Fallen Grandpa on floor -->
    <g transform="translate(128,118)">
      <ellipse cx="14" cy="18" rx="18" ry="4" fill="rgba(0,0,0,.22)"/>
      <rect x="6" y="0" width="8" height="3" fill="#cfd3da"/>
      <rect x="5" y="3" width="10" height="6" fill="#f0c8a8"/>
      <rect x="4" y="9" width="14" height="10" fill="#7c6858"/>
      <rect x="16" y="12" width="12" height="6" fill="#424a59"/>
      <rect x="26" y="14" width="4" height="4" fill="#2b2433"/>
      <!-- Cane dropped -->
      <rect x="-10" y="14" width="18" height="2" fill="#8b5d3b"/>
    </g>
    <!-- Student looking worried -->
    ${pxPerson(88,96,"#2e2436","#f7d3b4","#f5f0e6","#344663",'<rect x="-2" y="12" width="4" height="8" fill="#6b528c"/>')}
    <!-- Other passenger watching -->
    ${pxPerson(206,94,"#4a322a","#f0c8a8","#b56a78","#383e52")}
    <!-- Alert sparkle -->
    <rect x="148" y="96" width="3" height="8" fill="#e65353"/>
    <rect x="148" y="106" width="3" height="3" fill="#e65353"/>
  `),
  /* 2. 博愛座上的乘客 */
  ev1: svgWrap(`
    ${busInteriorBase()}
    <!-- Priority Seat Sign -->
    <rect x="80" y="42" width="36" height="24" fill="#3b5e96" stroke="#fff6e8" stroke-width="2"/>
    <rect x="88" y="48" width="6" height="6" fill="#fff6e8"/>
    <rect x="96" y="50" width="12" height="10" fill="#fff6e8"/>
    <!-- Seats -->
    <rect x="56" y="88" width="34" height="28" fill="#4f74ab"/>
    <rect x="56" y="82" width="34" height="8" fill="#6b92cc"/>
    <rect x="96" y="88" width="34" height="28" fill="#4f74ab"/>
    <rect x="96" y="82" width="34" height="8" fill="#6b92cc"/>
    <!-- Young person seated with headphones & phone -->
    ${pxPerson(68,86,"#2c2438","#f7d3b4","#8f7ab5","#3b4459",'<rect x="0" y="3" width="2" height="5" fill="#222"/><rect x="8" y="3" width="2" height="5" fill="#222"/><rect x="11" y="12" width="4" height="6" fill="#333"/>')}
    <!-- Elder with crutch standing -->
    ${pxPerson(192,94,"#d2d6dc","#f0c8a8","#8c7a6b","#414654",'<rect x="11" y="10" width="2" height="16" fill="#8b5d3b"/><rect x="9" y="10" width="6" height="2" fill="#8b5d3b"/>')}
    <!-- Onlooking passenger -->
    ${pxPerson(248,96,"#3c2b28","#f5cca8","#c98f6b","#313b4f")}
  `),
  /* 3. 被拍下來的畫作 */
  ev2: svgWrap(`
    ${busInteriorBase("#ffd8a6","#f5a278",false,true)}
    <!-- Mural outside the bus window -->
    <g transform="translate(26,22)">
      <rect x="0" y="0" width="166" height="54" fill="#f2eadb" stroke="#c7b89c" stroke-width="2"/>
      <circle cx="42" cy="28" r="16" fill="#4f9b8c"/>
      <path d="M30 22 L42 18 L50 28 L38 36 Z" fill="#83bd6f"/>
      <rect x="74" y="14" width="76" height="6" fill="#e66a45"/>
      <rect x="74" y="26" width="62" height="6" fill="#3d6a80"/>
      <rect x="74" y="38" width="46" height="6" fill="#f2b84b"/>
    </g>
    <!-- Second wall section -->
    <rect x="220" y="24" width="84" height="50" fill="#d9ceb8"/>
    <rect x="234" y="36" width="56" height="26" fill="#8c8070"/>
    <!-- Student looking out with phone -->
    ${pxPerson(118,92,"#2e2436","#f7d3b4","#f5f0e6","#344663",'<rect x="11" y="10" width="4" height="7" fill="#2c3342"/>')}
    ${pxPerson(228,94,"#4a322a","#f0c8a8","#5d8b8c","#31384a")}
  `),
  /* 4. 有人正在爭吵 */
  ev3: svgWrap(`
    ${busInteriorBase("#f7b799","#d98a7c")}
    <!-- Two passengers arguing -->
    ${pxPerson(92,94,"#3b2a24","#f2c2a0","#cf5d5d","#31354a")}
    ${pxPerson(176,94,"#282336","#f7d3b4","#5a7fa8","#363b52")}
    <!-- Anger / tension comic icons -->
    <g transform="translate(114,82)">
      <rect x="0" y="0" width="6" height="2" fill="#e64545"/>
      <rect x="0" y="0" width="2" height="6" fill="#e64545"/>
      <rect x="10" y="0" width="6" height="2" fill="#e64545"/>
      <rect x="14" y="0" width="2" height="6" fill="#e64545"/>
      <rect x="0" y="10" width="2" height="6" fill="#e64545"/>
      <rect x="14" y="10" width="2" height="6" fill="#e64545"/>
    </g>
    <!-- Speech bubbles -->
    <rect x="84" y="68" width="24" height="12" fill="#fff8eb" stroke="#3b2f4a" stroke-width="2"/>
    <rect x="88" y="73" width="16" height="2" fill="#cf5d5d"/>
    <rect x="172" y="68" width="24" height="12" fill="#fff8eb" stroke="#3b2f4a" stroke-width="2"/>
    <rect x="176" y="73" width="16" height="2" fill="#5a7fa8"/>
    <!-- Student watching anxiously -->
    ${pxPerson(252,96,"#2e2436","#f7d3b4","#f5f0e6","#344663")}
  `),
  /* 5. 最後一個座位 */
  ev4: svgWrap(`
    ${busInteriorBase()}
    <!-- One open seat highlighted -->
    <rect x="134" y="88" width="38" height="26" fill="#4f8d8d"/>
    <rect x="134" y="82" width="38" height="8" fill="#68abab"/>
    <rect x="134" y="74" width="38" height="4" fill="#ffe18a" opacity=".7"/>
    <!-- Student with heavy backpack on left -->
    ${pxPerson(82,94,"#2e2436","#f7d3b4","#f5f0e6","#344663",'<rect x="-6" y="10" width="7" height="12" fill="#4a5f8a"/>')}
    <!-- Tired passenger on right -->
    ${pxPerson(210,94,"#4f342d","#f0c8a8","#8f6c8a","#323747")}
  `),
  /* 6. 遺落的手機 */
  ev5: svgWrap(`
    ${busInteriorBase()}
    <!-- Seat with glowing phone -->
    <rect x="116" y="86" width="54" height="28" fill="#4f8d8d"/>
    <rect x="116" y="80" width="54" height="8" fill="#68abab"/>
    <!-- Phone glowing on seat -->
    <rect x="136" y="96" width="12" height="18" fill="#23222e"/>
    <rect x="138" y="98" width="8" height="14" fill="#a8e6ff"/>
    <circle cx="142" cy="105" r="14" fill="#a8e6ff" opacity=".25"/>
    <!-- Student noticing -->
    ${pxPerson(68,94,"#2e2436","#f7d3b4","#f5f0e6","#344663")}
    ${pxPerson(228,94,"#3c2b28","#f5cca8","#c98f6b","#313b4f")}
  `),
  /* 7. 沒刷成功的學生 */
  ev6: svgWrap(`
    ${busInteriorBase()}
    <!-- Card reader machine -->
    <rect x="114" y="78" width="22" height="48" fill="#4a5163"/>
    <rect x="118" y="84" width="14" height="12" fill="#e65353"/>
    <rect x="122" y="88" width="6" height="4" fill="#fff6e8"/>
    <!-- Nervous student tapping card -->
    ${pxPerson(146,94,"#2e2436","#f7d3b4","#f5f0e6","#344663",'<rect x="-4" y="12" width="5" height="3" fill="#5da7d9"/>')}
    <!-- Waiting passengers behind -->
    ${pxPerson(200,94,"#4f342d","#f0c8a8","#7c6858","#323747")}
    ${pxPerson(236,94,"#38283c","#f7d3b4","#99687c","#363b52")}
    <!-- Driver side -->
    <rect x="24" y="88" width="46" height="28" fill="#3a3345"/>
    ${pxPerson(38,84,"#2c2438","#f2c7a4","#3b5e96","#2b2e3d")}
  `),
  /* 8. 窗邊的雨水 */
  ev7: svgWrap(`
    ${busInteriorBase("#4f6378","#6b8096",true)}
    <!-- Open window letting rain inside -->
    <rect x="112" y="24" width="90" height="54" fill="#89a7c2" opacity=".35"/>
    <rect x="112" y="24" width="90" height="22" fill="#4f6378"/>
    <g fill="#bfe3ff">
      <rect x="130" y="52" width="2" height="12"/>
      <rect x="148" y="62" width="2" height="14"/>
      <rect x="168" y="56" width="2" height="12"/>
      <rect x="152" y="86" width="3" height="6"/>
      <rect x="164" y="96" width="3" height="6"/>
    </g>
    <!-- Puddle on floor -->
    <ellipse cx="158" cy="132" rx="24" ry="5" fill="#7bb6db" opacity=".7"/>
    <!-- Two passengers -->
    ${pxPerson(96,94,"#3b2a24","#f2c2a0","#cf8a5d","#31354a")}
    ${pxPerson(214,94,"#2e2436","#f7d3b4","#f5f0e6","#344663")}
  `),
  /* 9. 被誤會的提醒 */
  ev8: svgWrap(`
    ${busInteriorBase()}
    <!-- Spilled juice cup & puddle -->
    <g transform="translate(132,126)">
      <ellipse cx="22" cy="8" rx="30" ry="7" fill="#f29b4b" opacity=".85"/>
      <rect x="-8" y="2" width="12" height="8" fill="#ffe1a3"/>
      <rect x="-6" y="4" width="8" height="4" fill="#e67e35"/>
    </g>
    <!-- Passenger who spilled -->
    ${pxPerson(84,94,"#453129","#f2c7a4","#6c8fa8","#2d3247")}
    <!-- Student watching -->
    ${pxPerson(208,94,"#2e2436","#f7d3b4","#f5f0e6","#344663")}
    <!-- Warning triangle -->
    <polygon points="154,96 144,114 164,114" fill="#f6c453" stroke="#3b2618" stroke-width="2"/>
    <rect x="153" y="102" width="2" height="6" fill="#3b2618"/>
    <rect x="153" y="110" width="2" height="2" fill="#3b2618"/>
  `),
  /* 10. 替別人發聲 */
  ev9: svgWrap(`
    ${busInteriorBase()}
    <!-- Group whispering/laughing -->
    ${pxPerson(80,94,"#3b2a24","#f2c2a0","#8f6c8a","#31354a")}
    ${pxPerson(108,94,"#282336","#f7d3b4","#c97b63","#363b52")}
    <!-- Chat bubble -->
    <rect x="78" y="64" width="44" height="16" fill="#fff8eb" stroke="#3b2f4a" stroke-width="2"/>
    <rect x="84" y="70" width="10" height="3" fill="#8f6c8a"/>
    <rect x="98" y="70" width="16" height="3" fill="#c97b63"/>
    <!-- Student stepping in -->
    ${pxPerson(214,94,"#2e2436","#f7d3b4","#f5f0e6","#344663")}
    <rect x="206" y="66" width="28" height="14" fill="#ece5f4" stroke="#6a528a" stroke-width="2"/>
    <rect x="212" y="72" width="16" height="2" fill="#6a528a"/>
  `)
};

/* === 十個事件資料（已移除所有選項前的分類標籤，語氣自然貼近國中八年級） === */
const events=[
  {
    title:"跌倒的老爺爺",
    place:"公車後門附近",
    art:scenes.ev0,
    desc:"公車突然煞車，一位老爺爺重心不穩，跌坐在地上。他看起來有些疼痛，周圍乘客卻只是看著。",
    choices:[
      ["你走近老爺爺，先詢問他還好嗎、需不需要幫忙。","你先詢問老爺爺的狀況，他表示腳有些痛，希望有人陪他等一下。有人覺得你很細心，也有人認為應該立刻找司機。","老爺爺：「謝謝你先問我，我想先坐著休息，不希望別人直接拉我起來。」"],
      ["你先停在原地留意他的狀況，看看旁邊有沒有人動作。","你沒有立刻靠近，而是先觀察老爺爺是否能自行起身。旁人開始協助後，有人認為你謹慎，也有人覺得你可以早點關心。","旁觀乘客：「先看清楚狀況有時比較安全，但也別讓需要幫忙的人等太久。」"],
      ["你沒有走過去，繼續待在原本的位置。","你沒有參與，老爺爺後來在其他乘客協助下坐好。不過，他可能一直不知道附近有人注意到他的不適。","乘客：「每個人都可能有不方便的理由，但如果大家都不出聲，求助的人可能更孤單。」"]
    ]
  },
  {
    title:"博愛座上的乘客",
    place:"公車中段座位",
    art:scenes.ev1,
    desc:"一位拄著拐杖的乘客上車。博愛座上坐著一名年輕人，他戴著耳機、低頭看手機。有人開始小聲抱怨。",
    choices:[
      ["你輕聲問年輕人是否方便讓座，也問長者需不需要協助。","年輕人表示自己也有不舒服的地方，長者則說還能站一會兒。你讓雙方有機會說明，但旁人仍對是否該讓座有不同看法。","年輕人：「謝謝你先問，而不是只看外表就認定我不需要座位。」"],
      ["你先看看車上會不會有人主動讓座或開口。","你沒有立刻開口，觀察了一會兒。長者最後扶著扶手站穩，但有人覺得你錯過了主動關心的機會。","長者：「我還站得住，不過如果有人先問一聲，心裡會比較踏實。」"],
      ["你繼續低頭滑手機或看窗外，沒有管座位的事。","你選擇不介入，車廂沒有因此發生爭執，但長者也沒有得到額外協助。有人認為座位安排應由當事人自己決定，也有人覺得乘客可以多一點關心。","乘客：「不隨便評斷別人有道理，但完全不關心，也可能讓需要幫助的人被忽略。」"]
    ]
  },
  {
    title:"被拍下來的畫作",
    place:"公車窗外的牆面",
    art:scenes.ev2,
    desc:"你看到一面牆上有幅呼籲關注環境污染的塗鴉。作品很有意思，但那面牆似乎是私人建築的外牆。",
    choices:[
      ["你查一下作品的資訊，想弄清楚它的理念，也考慮適不適合分享。","你先了解作品理念，也留意牆面是否屬於私人空間。有人欣賞你的好奇，也有人認為即使理念值得討論，仍應尊重場地所有人的意願。","建築所有人：「我願意談環境議題，但也希望別人先理解這面牆的使用權。」"],
      ["你只是從車窗安靜看著那幅畫，沒有急著拍照或評論。","你沒有立刻採取行動，只從車窗觀察作品。有人覺得這樣尊重了現場，也有人認為錯過了分享公共議題的機會。","路人：「先看懂作品再決定怎麼回應，也是一種態度。」"],
      ["你沒特別在意那幅畫，直接轉頭看別的地方。","你沒有參與這件事，避免了對作品或牆面使用方式表態，但也沒有進一步理解作品想傳達的訊息。","乘客：「不想介入可以理解，只是有些公共議題也值得我們停下來想一想。」"]
    ]
  },
  {
    title:"有人正在爭吵",
    place:"公車前方",
    art:scenes.ev3,
    desc:"兩名乘客因為誰先上車而發生爭執，其中一人開始提高音量，另一人看起來快哭了。周圍乘客都很不安。",
    choices:[
      ["你開口詢問雙方是否願意說說剛剛發生了什麼事。","你試著了解兩人的說法，但其中一人不願意回答，另一人則覺得終於有人願意聽。旁觀者對你介入的方式有不同看法。","旁觀者：「先聽清楚再判斷，比急著認定誰對誰錯公平。」"],
      ["你先站在旁邊留意狀況，看衝突有沒有越來越嚴重。","你沒有馬上介入，觀察到其中一人越來越激動。有人認為你避免火上加油，也有人擔心你等待太久會讓情況惡化。","乘客：「保持距離觀察是謹慎，但如果有人有危險，還是需要找司機協助。」"],
      ["你往後退到較遠的位置，避開正在吵架的兩人。","你選擇遠離衝突，避免自己也捲入爭吵。不過，感到害怕的乘客可能希望有人注意到現場狀況。","乘客：「不直接介入可以保護自己，但也可以在安全的情況下通知司機。」"]
    ]
  },
  {
    title:"最後一個座位",
    place:"公車最後排",
    art:scenes.ev4,
    desc:"一位背著沉重書包的同學上車，車上只剩下一個座位。另一名乘客似乎也很疲倦，正準備坐下。",
    choices:[
      ["你問兩位乘客，現在誰比較需要這個座位。","兩人說明自己的狀況後，仍不容易決定誰更需要座位。有人覺得你尊重當事人，也有人覺得公開說明需求讓人尷尬。","乘客：「謝謝你先問，不過有些不舒服很難當著大家說出口。」"],
      ["你先安靜看著，等他們兩個人自己協調。","你沒有立即開口，兩人短暫互看後，其中一人先坐下。有人認為當事人能自行決定最好，也有人覺得你可以提供協助。","同學：「讓我們自己說也可以，只是有時候需要一點時間。」"],
      ["你沒有出聲，繼續待在原本的位置。","你沒有參與，兩位乘客最後自行處理座位問題。這避免了替別人做決定，但也可能讓需要協助的人不好意思開口。","乘客：「不替別人決定是尊重，但有時一句關心也能讓人更容易開口。」"]
    ]
  },
  {
    title:"遺落的手機",
    place:"靠窗座位",
    art:scenes.ev5,
    desc:"你在座位縫隙發現一支手機，螢幕不斷亮起通知。附近乘客似乎都沒注意到，你不知道失主是誰。",
    choices:[
      ["你先問附近乘客，有沒有人掉了手機。","附近乘客有人認出手機可能是自己的，也有人擔心個人資料被看見。你沒有解鎖手機，先讓失主自行確認。","乘客：「謝謝你先問，也沒有擅自查看手機內容。」"],
      ["你先留意有沒有人回頭找，過一會再告訴司機。","你暫時沒有碰手機，觀察是否有人焦急尋找，之後提醒司機有遺失物。有人認為你謹慎，也有人覺得可以更早通知。","司機：「不亂動別人的物品很好，若能及早告知，也比較容易找回失主。」"],
      ["你沒有去碰那支手機，照常坐在原位。","你沒有介入，手機仍留在座位縫隙。你避免碰觸他人物品，但失主可能因此多花時間尋找。","失主：「我能理解大家不想惹麻煩，但如果有人提醒司機就好了。」"]
    ]
  },
  {
    title:"沒刷成功的學生",
    place:"公車刷卡機旁",
    art:scenes.ev6,
    desc:"一名學生上車時，悠遊卡連續刷了兩次都沒有成功。後面乘客開始不耐煩，學生看起來十分緊張。",
    choices:[
      ["你輕聲問他需不需要幫忙，或要不要直接跟司機說。","學生表示卡片可能消磁，希望自己再試一次。你給了他選擇，但後方乘客仍有人不耐煩。","學生：「謝謝你先問我，我想自己處理看看。」"],
      ["你先等他和司機確認刷卡機的狀況。","你沒有插話，學生重新刷卡後仍未成功，最後自行向司機說明。有人覺得你尊重他的處理方式，也有人認為你可以早點緩和後方乘客的情緒。","司機：「讓當事人先說明也可以，旁人不一定要急著替他回答。」"],
      ["你沒有插手，安靜排隊等大家上車。","你沒有介入，學生最後在司機指示下處理完畢，但過程中承受了不少目光。有人認為這是司機與乘客之間的事，也有人覺得一句關心可能有幫助。","後方乘客：「不插手可以理解，但也別忘了對方可能正感到緊張。」"]
    ]
  },
  {
    title:"窗邊的雨水",
    place:"公車右側窗戶",
    art:scenes.ev7,
    desc:"突然下起大雨，半開的窗戶讓雨水噴進車內，旁邊乘客的衣服被淋濕。你伸手想把窗戶關上。",
    choices:[
      ["你先問被淋濕的乘客，也確認旁邊的人還需不需要通風。","一位乘客希望關窗，另一位表示需要通風。你讓雙方說明需求，最後仍需一起找出折衷方式。","乘客：「謝謝你先問，原來大家的需要不太一樣。」"],
      ["你先看看雨勢和旁邊乘客的反應，再決定要不要提醒。","你暫時沒有調整窗戶，觀察到雨勢變大後才提醒大家留意。有人認為你沒有擅自作主，也有人覺得被淋濕的人等得太久。","乘客：「先看情況是謹慎，但如果雨一直進來，還是要有人提出來。」"],
      ["你先把自己的東西移開，不去動那扇窗戶。","你沒有參與窗戶的調整，避免捲入不同需求的爭論，但旁邊乘客仍需要自行處理雨水。","乘客：「不想介入可以理解，只是公共空間的問題有時需要大家一起協調。」"]
    ]
  },
  {
    title:"被誤會的提醒",
    place:"公車中間走道",
    art:scenes.ev8,
    desc:"一名乘客不小心打翻飲料，地板變得濕滑。你擔心有人跌倒，於是想提醒大家小心。",
    choices:[
      ["你輕聲問對方需不需要紙巾，並順便提醒附近乘客小心濕滑。","你先關心當事人，再提醒附近乘客地板濕滑。有人覺得你顧及安全與感受，也有人認為提醒範圍不夠大。","乘客：「謝謝你沒有責怪我，也提醒大家小心。」"],
      ["你先留意地板是不是會有人滑倒，再看情況要不要出聲。","你沒有立刻出聲，觀察到乘客開始繞開濕滑處才提醒大家。有人覺得你避免讓當事人難堪，也有人認為安全提醒應該更即時。","乘客：「我知道不是故意的，但如果能早點提醒，大家會更安心。」"],
      ["你直接繞開濕滑的地方，沒有特別提醒別人。","你避開了地上的飲料，沒有提醒其他乘客。你避免讓打翻飲料的人尷尬，但其他人可能不知道地板濕滑。","乘客：「不想讓人難堪可以理解，但安全問題也可能影響其他人。」"]
    ]
  },
  {
    title:"替別人發聲",
    place:"公車前門附近",
    art:scenes.ev9,
    desc:"你聽見有人談論一位不在場的同學，內容似乎帶有嘲笑。你認為這樣不公平，想替那位同學說話。",
    choices:[
      ["你開口問他們發生了什麼事，也提醒不要用嘲笑的方式說別人。","你先確認自己是否理解談話內容，再表達不希望對方用嘲笑方式談論同學。有人認為你願意了解情況，也有人覺得你介入私人談話。","乘客：「你先問清楚再提醒，至少沒有直接認定我們的動機。」"],
      ["你先聽清楚他們在聊什麼，再決定要不要回應。","你沒有立刻打斷，繼續觀察後發現談話確實讓人不舒服。有人認為你避免誤會，也有人覺得沉默可能讓嘲笑持續。","乘客：「先弄清楚很重要，但看見不公平時，也要想想何時適合出聲。」"],
      ["你裝作沒聽到，把注意力轉回自己的事。","你沒有參與，也沒有表態，避免衝突擴大。但被談論的同學可能仍受到傷害，旁人也無法知道你是否認同這些話。","同學：「我知道不是每個人都敢當場反駁，但有人願意關心或求助，也會有幫助。」"]
    ]
  }
];

const risks=[.20,.30,.35,.40,.45,.50,.55,.60,.70,.75];
let order=[],idx=0,history=[],locked=false;

$("introArt").innerHTML=scenes.intro;
$("endingArt").innerHTML=scenes.ending;

function shuffle(a){
  const x=a.slice();
  for(let i=x.length-1;i>0;i--){
    const j=Math.floor(Math.random()*(i+1));
    [x[i],x[j]]=[x[j],x[i]];
  }
  return x;
}

function start(){
  if(locked)return;
  locked=true;
  order=shuffle(events.map((_,i)=>i));
  idx=0;
  history=[];
  $("intro").classList.add("hidden");
  $("ending").classList.add("hidden");
  $("game").classList.remove("hidden");
  render();
  window.scrollTo({top:0,behavior:"smooth"});
  locked=false;
}

function render(){
  const e=events[order[idx]];
  $("eventCount").textContent=`事件 ${idx+1} / 10`;
  $("bar").style.width=`${((idx+1)/10)*100}%`;
  $("eventTag").textContent=`突發事件 ${String(idx+1).padStart(2,"0")}`;
  $("place").textContent=e.place;
  $("eventTitle").textContent=e.title;
  $("eventDesc").textContent=e.desc;
  $("sceneArt").innerHTML=e.art;
  $("time").textContent=`${16+Math.floor(idx*2/3)}:${String((idx*7)%60).padStart(2,"0")}・放學塞車中`;
  const box=$("choices");
  box.innerHTML="";
  $("choiceCard").classList.remove("hidden");
  $("resultCard").classList.add("hidden");
  $("resultCard").classList.remove("is-bad","is-good");

  e.choices.forEach((c,i)=>{
    const b=document.createElement("button");
    b.type="button";
    b.className="choice";
    const num=document.createElement("span");
    num.className="choice-num";
    num.textContent=String(i+1);
    const txt=document.createElement("span");
    txt.className="choice-text";
    txt.textContent=c[0];
    b.appendChild(num);
    b.appendChild(txt);
    b.addEventListener("click",()=>choose(i));
    box.appendChild(b);
  });
}

function choose(c){
  if(locked)return;
  locked=true;
  const e=events[order[idx]];
  const p=risks[idx];
  const bad=Math.random()<p;
  const selected=e.choices[c];
  const viewpoints=e.choices.map(x=>x[2]);
  const view=viewpoints[(c+1+Math.floor(Math.random()*2))%3];

  $("choices").querySelectorAll("button").forEach(b=>b.disabled=true);
  $("choiceCard").classList.add("hidden");

  const rc=$("resultCard");
  rc.classList.remove("hidden","is-bad","is-good");
  rc.classList.add(bad?"is-bad":"is-good");
  $("resultBadge").textContent=bad?"意外插曲":"暫時平安";
  $("resultHeading").textContent=bad?"意想不到的發展":"事情暫時平安";
  $("resultBody").textContent=bad
    ? selected[1]
    : `你選擇了：「${selected[0]}」這次沒有發生明顯衝突，事情暫時告一段落。不過，這不代表所有人都完全認同你的做法。`;
  $("viewText").textContent=view;
  $("riskNote").textContent=`本事件的意外發生機率：${Math.round(p*100)}%。本次結果由獨立隨機判定產生。`;

  history.push({title:e.title,choice:selected[0],bad,view,risk:p});
  $("nextBtn").textContent=idx===9?"抵達終點，查看旅程紀錄 →":"下一個事件 →";
  locked=false;
}

function finish(){
  $("game").classList.add("hidden");
  $("ending").classList.remove("hidden");
  const badCount=history.filter(x=>x.bad).length;
  const goodCount=history.length-badCount;
  $("endTitle").textContent=badCount===0?"今天似乎一切順利！":badCount>=7?"今天真是充滿意外！":"這趟旅程並不平靜。";
  $("endText").textContent=badCount===0
    ? "十件事情都沒有出現系統設定的意外結果。但這是否代表你的每個決定都一定正確？"
    : `十件事情中，有 ${badCount} 件出現了意料之外的結果。這些結果可能讓你委屈、困惑，也可能讓你重新思考自己的做法。但它們不能直接定義你是一個好人或壞人。`;

  $("summaryStats").innerHTML=`
    <div class="stat-box"><b>${history.length}</b><span>經歷事件</span></div>
    <div class="stat-box"><b style="color:var(--teal)">${goodCount}</b><span>暫時平安</span></div>
    <div class="stat-box"><b style="color:var(--rose)">${badCount}</b><span>出現意外</span></div>
  `;

  $("records").innerHTML=history.map((x,i)=>`
    <div class="record-card ${x.bad?"is-bad":""}">
      <div class="record-head">
        <div class="record-title">${i+1}. ${x.title}</div>
        <div class="record-status">${x.bad?"出現意外":"暫時平安"}（機率 ${Math.round(x.risk*100)}%）</div>
      </div>
      <div class="small" style="margin:4px 0"><b>你的選擇：</b>${x.choice}</div>
      <div class="small muted"><b>另一個觀點：</b>${x.view}</div>
    </div>
  `).join("");
  window.scrollTo({top:0,behavior:"smooth"});
}

$("startBtn").addEventListener("click",start);
$("nextBtn").addEventListener("click",()=>{
  if(locked)return;
  locked=true;
  idx++;
  if(idx<10){
    render();
    window.scrollTo({top:0,behavior:"smooth"});
  }else{
    finish();
  }
  locked=false;
});

$("againBtn").addEventListener("click",()=>{
  $("ending").classList.add("hidden");
  $("intro").classList.remove("hidden");
  $("reflectionResult").classList.add("hidden");
  $("reflection").querySelectorAll("button").forEach(b=>b.disabled=false);
  window.scrollTo({top:0,behavior:"smooth"});
});

$("reflection").querySelectorAll("button").forEach(btn=>{
  btn.addEventListener("click",()=>{
    const msgs={
      a:"善意很重要，但仍可以回頭檢查自己的做法是否造成了影響。",
      b:"你注意到動機與結果可能不同，也願意理解他人的感受。這是很重要的反思。",
      c:"你願意保留自己的判斷，也不急著否定別人。包容視角不是放棄立場，而是先理解差異。"
    };
    $("reflectionResult").textContent=msgs[btn.dataset.answer];
    $("reflectionResult").classList.remove("hidden");
    $("reflection").querySelectorAll("button").forEach(x=>x.disabled=true);
  });
});
})();
</script>
</body>
</html>
