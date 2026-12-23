[今天的好人好事.html](https://github.com/user-attachments/files/36763386/default.html)
# good-deeds-game<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>好人好事｜公車上的道德選擇</title>
<style>
:root{--ink:#263448;--muted:#66758a;--paper:#fffdf8;--line:#d9e0e8;--purple:#765ca5;--purple2:#eee9f6;--blue:#dcebf5;--green:#e5f1e8;--amber:#fff1d7}
*{box-sizing:border-box}body{margin:0;background:#eef1f5;color:var(--ink);font-family:"Noto Sans TC","Microsoft JhengHei",sans-serif}
button{font:inherit;cursor:pointer}.wrap{max-width:850px;margin:0 auto;padding:20px 14px 40px}
.top{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:14px}.brand{font-weight:900;font-size:clamp(19px,4vw,26px)}.sub{font-size:11px;letter-spacing:1.5px;color:var(--muted)}
.pill{font-size:12px;border:1px solid var(--line);background:white;padding:6px 10px;border-radius:30px}
.card{background:var(--paper);border:1px solid var(--line);border-radius:16px;padding:17px;box-shadow:0 5px 18px #27364a0b;margin:12px 0}
.hero{background:linear-gradient(145deg,#dcebf5,#eee8f5);border-radius:15px;color:#33475d;text-align:center;padding:16px 8px;overflow:hidden}
.pixel{font-family:monospace;white-space:pre;line-height:1.3;font-size:clamp(12px,3vw,18px);padding:8px 0}
h1{font-size:28px;margin:8px 0 3px}h2{font-size:20px;margin:0 0 9px}p{line-height:1.75;margin:7px 0}.muted{color:var(--muted)}.small{font-size:13px}.tiny{font-size:11px}
.primary{width:100%;border:0;border-radius:11px;background:var(--purple);color:white;font-weight:800;padding:13px 16px;margin-top:10px}
.secondary{border:1px solid var(--line);background:white;border-radius:10px;padding:9px 13px}
.progressrow{display:flex;justify-content:space-between;font-size:12px;color:var(--muted);margin:8px 1px}
.track{height:8px;background:#dfe4eb;border-radius:10px;overflow:hidden}.track span{display:block;height:100%;background:var(--purple);width:0;transition:width .25s}
.choice{display:block;width:100%;text-align:left;border:1px solid var(--line);border-radius:11px;background:white;padding:12px;margin:9px 0;line-height:1.55;color:var(--ink)}
.choice:hover{border-color:var(--purple);background:#faf8fd}.choice:disabled{opacity:.6;cursor:default}
.tag{display:inline-block;border-radius:6px;background:var(--purple2);color:#59477d;padding:4px 8px;font-size:11px;font-weight:700}
.outcome{border-left:4px solid var(--purple);padding:10px 12px;background:#f6f3fa;border-radius:7px;margin-top:12px}
.view{background:#f0f4f7;border-radius:8px;padding:10px;margin-top:9px;font-size:13px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}.stat{background:#f4f5f7;border-radius:10px;padding:10px}.stat b{font-size:20px;display:block}
.hidden{display:none!important}.record{border-bottom:1px solid var(--line);padding:10px 0}.record:last-child{border:0}
.reflection button{text-align:left}.footer{text-align:center;font-size:11px;color:var(--muted);padding:16px}
@media(max-width:520px){.wrap{padding:13px 10px 30px}.card{padding:14px}.grid{grid-template-columns:1fr 1fr}}
</style>
</head>
<body>
<div class="wrap">
 <header class="top"><div><div class="sub">PIXEL STORY · CLASSROOM EDITION</div><div class="brand">🚌 好人好事</div></div><span class="pill">八年級適用・約 10 分鐘</span></header>

 <section id="intro">
  <div class="hero">
   <div class="pixel">☁️　🏢　🏬　🏫　☁️
🚗　🚕　🚙　🚗　🚕
┌──────────────────┐
│　🚌　放學塞車中　　│
└──────────────────┘
　🚶　🚲　🚶　🚶</div>
   <h1>好人好事</h1><div class="sub">GOOD DEEDS, DIFFERENT STORIES</div>
  </div>
  <div class="card">
   <h2>今天放學，你搭上了一班塞車的公車。</h2>
   <p>車程比平常更久，車上陸續發生十件事情。你會遇到需要幫助的人、意見不同的乘客，也可能碰上意想不到的誤會。</p>
   <p><b>遊戲任務：</b>做出你的選擇，觀察事情如何發展，並試著理解不同的人為什麼會有不同看法。</p>
   <ul class="small muted" style="line-height:1.8;padding-left:20px">
    <li>每個事件的意外機率會逐步提高，但各事件獨立判定。</li>
    <li>同一選擇在不同次遊玩中，可能出現不同結果。</li>
    <li>沒有「好人分數」或唯一正確結局，請留意動機、影響與他人觀點。</li>
   </ul>
   <button class="primary" id="startBtn">🚌 上車，開始旅程</button>
  </div>
 </section>

 <section id="game" class="hidden">
  <div class="progressrow"><span id="eventCount">事件 1 / 10</span><span id="time">16:20・放學時間</span></div>
  <div class="track"><span id="bar"></span></div>
  <div class="hero" style="margin-top:12px"><div class="pixel" id="sceneArt">🏢　🏬　🚦<br>🚗🚕🚙🚗🚕<br>┌──────────────────┐<br>│ 🚌　塞車中　　　　│<br>└──────────────────┘</div></div>
  <div class="card">
   <div style="display:flex;justify-content:space-between;gap:8px;align-items:center"><span class="tag" id="eventTag">突發事件 01</span><span class="tiny muted" id="place">公車前方</span></div>
   <h2 style="margin-top:10px" id="eventTitle"></h2><p id="eventDesc"></p>
  </div>
  <div class="card" id="choiceCard">
   <b>你會怎麼做？</b><p class="tiny muted">選擇你認為合適的處理方式。每個選項都可能有不同影響。</p>
   <div id="choices"></div>
  </div>
  <div class="card hidden" id="resultCard">
   <h2 id="resultHeading"></h2><p id="resultBody"></p>
   <div class="view"><b>另一個人的觀點</b><p id="viewText"></p></div>
   <p class="tiny muted" id="riskNote"></p>
   <button class="primary" id="nextBtn">繼續搭車 →</button>
  </div>
 </section>

 <section id="ending" class="hidden">
  <div class="hero"><div class="pixel">🌆　🏢　　🌇　🏠<br>🚗　🚕　🚙　🚗<br>┌──────────────────┐<br>│　🚌　終於抵達了　│<br>└──────────────────┘</div><h1>抵達終點站！</h1></div>
  <div class="card"><h2 id="endTitle">今天的旅程</h2><p id="endText"></p></div>
  <div class="card"><h2>十件事件紀錄</h2><div id="records"></div></div>
  <div class="card">
   <h2>下車前，想一想</h2>
   <p class="small muted">如果你認為自己做了一件好事，卻有人因此不高興，你會怎麼看待自己的行為？</p>
   <div class="reflection" id="reflection">
    <button class="choice" data-answer="a">A. 我的出發點是善意的，所以我不需要再想太多。</button>
    <button class="choice" data-answer="b">B. 我應該檢查自己的做法，也理解別人為何不舒服。</button>
    <button class="choice" data-answer="c">C. 我可以保留自己的立場，但不急著把不同意我的人當成壞人。</button>
   </div>
   <div class="outcome hidden" id="reflectionResult"></div>
  </div>
  <div class="card"><h2>🌱 今天帶走的一句話</h2><p><b>「我可以相信自己的善意，也要願意理解別人的處境。理解不同觀點，不代表必須認同所有行為。」</b></p></div>
  <button class="primary" id="againBtn">再搭一次公車，看看不同的故事</button>
 </section>
 <div class="footer">好人好事・每個人都有自己的故事</div>
</div>
<script>
(()=>{
const $=id=>document.getElementById(id);
const events=[
{title:"跌倒的老爺爺",place:"公車後門附近",art:"🚏　🏢　🏢<br>┌──────────────────┐<br>│ 👴　😮　🧑‍🎓　🚌 │<br>│ 👜　🪑　　🚪　　 │<br>└──────────────────┘",desc:"公車突然煞車，一位老爺爺重心不穩，跌坐在地上。他看起來有些疼痛，周圍乘客卻只是看著。",choices:[["立刻上前攙扶老爺爺","你主動伸出手，但趕來的家人誤以為是你害他跌倒。","老爺爺的家人：「你為什麼碰我爺爺？剛剛是不是你推的？」"],["先詢問老爺爺是否需要幫助","你蹲下詢問，老爺爺表示想先休息。有人稱讚你細心，也有人覺得你反應太慢。","老爺爺：「謝謝你先問我，不過我想自己慢慢站起來。」"],["請司機或其他乘客協助","你請其他人幫忙，避免貿然移動傷者。有人認為你很謹慎，也有人覺得你不夠熱心。","乘客：「先確認狀況再幫忙，這樣也很好。」"]]},
{title:"博愛座上的乘客",place:"公車中段座位",art:"┌──────────────────┐<br>│ 👩　🧑‍🎧　👴　　│<br>│ 🪑　🪑　🦯　　│<br>└──────────────────┘",desc:"一位拄著拐杖的乘客上車。博愛座上坐著一名年輕人，他戴著耳機、低頭看手機。有人開始小聲抱怨。",choices:[["直接請年輕人讓座","你替需要座位的人發聲，但年輕人其實也有不易被看見的身體狀況。","年輕人：「你怎麼知道我沒有需要座位的理由？」"],["先詢問年輕人是否方便讓座","你選擇禮貌詢問，對方說明自己也不舒服，氣氛變得尷尬。","長者：「也許每個人都有我們看不見的難處。」"],["詢問其他乘客是否能提供座位","你找到願意讓座的人，但有人認為你不該把責任推給其他乘客。","乘客：「幫忙很好，但不該先替別人貼標籤。」"]]},
{title:"被拍下來的畫作",place:"公車窗外的牆面",art:"🏢　🌳　🎨<br>┌──────────────────┐<br>│　🌎　SAVE　　　 │<br>│　OUR PLANET　　 │<br>└──────────────────┘<br>　🚌　🚗　🚙",desc:"你看到一面牆上有幅呼籲關注環境污染的塗鴉。作品很有意思，但那面牆似乎是私人建築的外牆。",choices:[["拍下畫作並分享","作品受到很多人轉發，但有人指出拍攝可能暴露畫作者身分，也可能侵犯隱私。","建築所有人：「這不是公共畫布，我有權決定牆面如何使用。」"],["稱讚理念，但不公開照片","你表達對理念的支持，有人認同，也有人認為不公開就無法讓更多人看見。","藝術支持者：「作品讓人思考，但表達方式也值得討論。」"],["提醒大家不能未經同意塗鴉","有人感謝你重視公共秩序，也有人覺得你忽略了作品想傳達的議題。","路人：「議題值得關注，法律和表達方式也都值得討論。」"]]},
{title:"有人正在爭吵",place:"公車前方",art:"┌──────────────────┐<br>│ 😠　💢　😢　　 │<br>│ 🧑‍🎓　😟　🚌　 │<br>└──────────────────┘",desc:"兩名乘客因為誰先上車而發生爭執，其中一人開始提高音量，另一人看起來快哭了。周圍乘客都很不安。",choices:[["站出來制止大聲爭吵的人","你讓車廂暫時安靜下來，但被制止的人認為你只聽信另一方說法。","爭吵者：「你根本不知道事情的前因後果！」"],["先詢問雙方各自發生什麼事","你試著了解事情經過，但有人認為你多管閒事。","旁觀者：「願意先聽雙方說明，至少比較公平。」"],["請司機或站務人員處理","你避免直接介入衝突，有人認為這是安全的做法，也有人覺得你缺乏同理心。","乘客：「遇到衝突先確保安全，也是負責任的做法。」"]]},
{title:"最後一個座位",place:"公車最後排",art:"┌──────────────────┐<br>│ 🧑‍🎓　🎒　👩　 │<br>│　　 🪑　　　　 │<br>│ 🧓　　　🚌　　 │<br>└──────────────────┘",desc:"一位背著沉重書包的同學上車，車上只剩下一個座位。另一名乘客似乎也很疲倦，正準備坐下。",choices:[["把座位讓給剛上車的同學","同學很感謝你，但原本也想坐下的乘客覺得你只關心年輕人。","乘客：「你怎麼知道誰比較累？我也站了一整天。」"],["詢問兩人是否有人更需要座位","你試著讓雙方表達需求，但有人覺得這種詢問讓自己難以啟齒。","同學：「謝謝你願意先問，而不是直接替我們決定。」"],["讓出自己的位置，自己站著","你主動犧牲舒適，但有人覺得你不必勉強自己，也有人因此受到鼓舞。","乘客：「你很熱心，但也要記得照顧自己。」"]]},
{title:"遺落的手機",place:"靠窗座位",art:"┌──────────────────┐<br>│ 🪟　📱　🧑‍🎓　│<br>│ 👜　　🚌　　　│<br>└──────────────────┘",desc:"你在座位縫隙發現一支手機，螢幕不斷亮起通知。附近乘客似乎都沒注意到，你不知道失主是誰。",choices:[["拿起手機，交給司機","你想讓手機回到失主手中，但有人看見你拿手機，以為你想占為己有。","乘客：「我剛剛看到你拿走手機了，你要帶去哪裡？」"],["先詢問附近乘客是不是有人掉手機","你讓附近的人一起確認，但有人擔心自己的個資或手機內容被別人看見。","乘客：「謝謝你，不過不要隨便打開別人的手機。」"],["不碰手機，提醒司機有遺失物","你避免碰觸他人物品，但失主一時找不到手機，覺得大家都不願意幫忙。","失主：「我只是希望有人能幫忙留意一下。」"]]},
{title:"沒刷成功的學生",place:"公車刷卡機旁",art:"┌──────────────────┐<br>│ 🧑　💳　❌　🚌 │<br>│　😳　🧑‍🎓　　│<br>└──────────────────┘",desc:"一名學生上車時，悠遊卡連續刷了兩次都沒有成功。後面乘客開始不耐煩，學生看起來十分緊張。",choices:[["主動幫他付車資","你想替他解圍，但學生覺得被當眾幫忙很丟臉，也有人質疑你為何替陌生人付錢。","學生：「我有帶錢，只是卡片出問題，不用幫我付。」"],["請後方乘客稍等，讓他重新確認","你替學生爭取時間，但後方乘客覺得你耽誤大家行程。","後方乘客：「大家都趕時間，為什麼要等？」"],["提醒他向司機說明狀況","你提供一個可行方法，但學生覺得你只是在指揮他，沒有真正幫忙。","學生：「我知道了，我自己跟司機說就好。」"]]},
{title:"窗邊的雨水",place:"公車右側窗戶",art:"🌧️　🌧️　🌧️<br>┌──────────────────┐<br>│ 🪟💧　👩　🧑　│<br>│　🧥　　🚌　　 │<br>└──────────────────┘",desc:"突然下起大雨，半開的窗戶讓雨水噴進車內，旁邊乘客的衣服被淋濕。你伸手想把窗戶關上。",choices:[["直接把窗戶關起來","雨水不再噴進來，但另一位乘客表示自己需要通風，覺得你沒有先詢問。","乘客：「我會暈車，窗戶關起來讓我很不舒服。」"],["先詢問旁邊乘客，再調整窗戶","你試著協調，但兩位乘客對通風需求不同，仍然無法達成共識。","乘客：「謝謝你先問，只是我們真的需要不一樣。」"],["提醒大家移動到不會淋濕的位置","你避免直接改變窗戶狀態，但有人覺得你沒有解決問題。","乘客：「移動東西也不容易，還是得想辦法處理窗戶。」"]]},
{title:"被誤會的提醒",place:"公車中間走道",art:"┌──────────────────┐<br>│ 🧃　💦　👟　　│<br>│ 🧑‍🎓　😟　🧍　│<br>└──────────────────┘",desc:"一名乘客不小心打翻飲料，地板變得濕滑。你擔心有人跌倒，於是想提醒大家小心。",choices:[["大聲提醒所有人注意地板","大家避開了濕滑處，但打翻飲料的人覺得你故意讓他難堪。","乘客：「我已經很不好意思了，你不用讓全車都知道吧？」"],["輕聲提醒附近的人，並詢問是否需要紙巾","你試著減少尷尬，但有人認為你只幫了附近的人，沒有提醒整車乘客。","乘客：「謝謝你小聲提醒，我真的不是故意的。」"],["請司機協助處理濕滑地板","你讓司機知道有安全問題，但有人認為你把小事弄得太嚴重。","乘客：「安全很重要，不過也可以先看看狀況。」"]]},
{title:"替別人發聲",place:"公車前門附近",art:"┌──────────────────┐<br>│ 📢　🧑‍🎓　👥　│<br>│ 🚌　　💬　　　│<br>└──────────────────┘",desc:"你聽見有人談論一位不在場的同學，內容似乎帶有嘲笑。你認為這樣不公平，想替那位同學說話。",choices:[["直接指出這樣說別人很不公平","你制止了嘲笑，但對方認為你不了解事情經過，還把私人談話公開化。","乘客：「你只聽到幾句話，就認定我們在欺負人？」"],["提醒對方換個方式談論，不要人身攻擊","你試著降低衝突，但有人認為你沒有明確站出來替同學辯護。","乘客：「至少你提醒我們注意說話方式。」"],["下車後私下關心被談論的同學","你選擇不在車上對質，但有人認為你當下沒有阻止不友善的言論。","同學：「謝謝你關心我，但我也希望當下有人能說句話。」"]]}
];
const risks=[.20,.30,.35,.40,.45,.50,.55,.60,.70,.75];
let order=[],idx=0,history=[];
function shuffle(a){let x=a.slice();for(let i=x.length-1;i>0;i--){let j=Math.floor(Math.random()*(i+1));[x[i],x[j]]=[x[j],x[i]]}return x}
function start(){order=shuffle(events.map((_,i)=>i));idx=0;history=[];$('intro').classList.add('hidden');$('ending').classList.add('hidden');$('game').classList.remove('hidden');render()}
function render(){let e=events[order[idx]];$('eventCount').textContent=`事件 ${idx+1} / 10`;$('bar').style.width=(idx*10)+'%';$('eventTag').textContent='突發事件 '+String(idx+1).padStart(2,'0');$('place').textContent=e.place;$('eventTitle').textContent=e.title;$('eventDesc').textContent=e.desc;$('sceneArt').innerHTML=e.art;$('time').textContent=`${16+Math.floor(idx*2/3)}:${String((idx*7)%60).padStart(2,'0')}・放學塞車中`;$('choices').innerHTML='';$('choiceCard').classList.remove('hidden');$('resultCard').classList.add('hidden');
e.choices.forEach((c,i)=>{let b=document.createElement('button');b.className='choice';b.innerHTML=`<b>${i+1}. ${c[0]}</b>`;b.onclick=()=>choose(i);$('choices').appendChild(b)})}
function choose(c){let e=events[order[idx]],p=risks[idx],bad=Math.random()<p;let selected=e.choices[c];let viewpoints=e.choices.map((x,i)=>x[2]);let view=viewpoints[(c+1+Math.floor(Math.random()*2))%3];$('choices').querySelectorAll('button').forEach(b=>b.disabled=true);
$('choiceCard').classList.add('hidden');$('resultCard').classList.remove('hidden');
$('resultHeading').textContent=bad?'⚡ 意想不到的發展':'✨ 事情暫時平安';
$('resultBody').textContent=bad?selected[1]:`你採取了「${selected[0]}」。這次沒有發生明顯衝突，事情暫時告一段落。不過，這不代表所有人都完全認同你的做法。`;
$('viewText').textContent=view;
$('riskNote').textContent=`本事件的意外發生機率：${Math.round(p*100)}%。本次結果由獨立隨機判定產生。`;
history.push({title:e.title,choice:selected[0],bad,view,risk:p});
$('nextBtn').textContent=idx===9?'抵達終點，查看旅程紀錄 →':'下一個事件 →'}
function finish(){ $('game').classList.add('hidden');$('ending').classList.remove('hidden');let n=history.filter(x=>x.bad).length;$('endTitle').textContent=n===0?'今天似乎一切順利！':n>=7?'今天真是充滿意外！':'這趟旅程並不平靜。';$('endText').textContent=n===0?'十件事情都沒有出現系統設定的意外結果。但這是否代表你的每個決定都一定正確？':`十件事情中，有 ${n} 件出現了意料之外的結果。這些結果可能讓你委屈、困惑，也可能讓你重新思考自己的做法。但它們不能直接定義你是一個好人或壞人。`;$('records').innerHTML=history.map((x,i)=>`<div class="record"><b>${i+1}. ${x.title}</b><div class="small muted">你的選擇：${x.choice}</div><div class="small">${x.bad?'⚠️ 出現意外':'✓ 暫時平安'}（本事件機率 ${Math.round(x.risk*100)}%）</div><div class="small muted">另一個觀點：${x.view}</div></div>`).join('')}
$('startBtn').onclick=start;$('nextBtn').onclick=()=>{idx++;if(idx<10)render();else finish()};$('againBtn').onclick=()=>{$('ending').classList.add('hidden');$('intro').classList.remove('hidden');$('reflectionResult').classList.add('hidden');$('reflection').querySelectorAll('button').forEach(b=>b.disabled=false)};
$('reflection').querySelectorAll('button').forEach(b=>b.onclick=()=>{let msgs={a:'善意很重要，但仍可以回頭檢查自己的做法是否造成了影響。',b:'你注意到動機與結果可能不同，也願意理解他人的感受。這是很重要的反思。',c:'你願意保留自己的判斷，也不急著否定別人。包容視角不是放棄立場，而是先理解差異。'};$('reflectionResult').textContent=msgs[b.dataset.answer];$('reflectionResult').classList.remove('hidden');$('reflection').querySelectorAll('button').forEach(x=>x.disabled=true)});
})();
</script>
</body>
</html>
