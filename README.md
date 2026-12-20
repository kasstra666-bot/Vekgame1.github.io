<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#10111b">
<title>Антиспам — мини-игра</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
:root{color-scheme:dark;--bg:#10111b;--panel:#1a1d2e;--text:#f7f7ff;--muted:#b9bdd6;--cyan:#78f2d0;--red:#ff91a8;font-family:system-ui,sans-serif}
*{box-sizing:border-box}body{margin:0;min-height:100dvh;background:radial-gradient(ellipse at 50% 0,#252755,transparent 56%),var(--bg);color:var(--text);display:grid;place-items:center;padding:calc(18px + env(safe-area-inset-top)) 16px calc(18px + env(safe-area-inset-bottom))}main{width:min(100%,420px)}header{margin:0 0 16px}.tag{color:var(--cyan);font-weight:800;letter-spacing:.14em;font-size:.72rem}h1{font-size:clamp(2rem,9vw,3.1rem);margin:2px 0 6px;line-height:1}p{margin:0;color:var(--muted);line-height:1.4}.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin:14px 0 8px}.stat{background:var(--panel);padding:7px;text-align:center;border-radius:12px}.stat small{display:block;color:var(--muted);font-size:.72rem}.stat strong{font-size:1.25rem;font-variant-numeric:tabular-nums}.bar{height:5px;background:#303450;border-radius:9px;overflow:hidden;margin:0 0 9px}.bar span{height:100%;display:block;transform-origin:left;background:var(--cyan)}.stage{position:relative}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:7px}button{font:inherit;color:inherit;cursor:pointer;touch-action:manipulation;-webkit-tap-highlight-color:transparent}button:focus-visible{outline:3px solid white;outline-offset:2px}.tile{border:1px solid #38405d;border-radius:14px;background:var(--panel);min-height:clamp(59px,14dvh,86px);display:grid;place-content:center;gap:3px;justify-items:center;padding:4px;user-select:none}.tile.good{border-color:#51d7b9;background:#163b39}.tile .emoji{font-size:1.45rem;line-height:1}.tile small{color:var(--muted);font-size:.72rem;white-space:nowrap}.tile.good small{color:var(--cyan);font-weight:750}.tile:active:not(:disabled){transform:scale(.96)}.overlay{position:absolute;inset:0;display:grid;place-content:center;text-align:center;justify-items:center;gap:9px;padding:12px;background:#171a2cf5;border:1px solid #41476b;border-radius:16px}.overlay[hidden],button[hidden]{display:none}.overlay h2{margin:0;font-size:1.45rem}.action{border:0;border-radius:11px;background:var(--cyan);color:#102725;font-weight:800;padding:9px 16px;min-height:44px}.secondary{background:#303654;color:var(--text)}.status{min-height:1.5em;margin:8px 0 0;text-align:center;font-size:.86rem}.status.bad{color:var(--red)}.status.good{color:var(--cyan)}.note{font-size:.72rem;text-align:center;margin-top:5px}
</style>
</head>
<body>
<main>
<header><div class="tag">20 СЕКУНД НА РАУНД</div><h1>Антиспам</h1><p>Лови сообщения от друзей. Розыгрыши, фейковые призы и «заработок» пропускай.</p></header>
<div class="stats"><div class="stat"><small>Секунды</small><strong id="time">20</strong></div><div class="stat"><small>Очки</small><strong id="score">0</strong></div><div class="stat"><small>Рекорд</small><strong id="best">0</strong></div></div>
<div class="bar" aria-hidden="true"><span id="progress"></span></div>
<div class="stage">
<div class="grid" id="grid" role="group" aria-label="Игровое поле"></div>
<section class="overlay" id="overlay" aria-labelledby="title">
<h2 id="title">Разгребём личку?</h2>
<p id="summary">Жми плитку «Друг». Три попадания подряд — бонус. Спам: −2 очка и сброс серии.</p>
<button type="button" class="action" id="play">Играть</button>
<button type="button" class="action secondary" id="share" hidden>Поделиться результатом</button>
</section>
</div>
<p class="status" id="status" role="status"></p>
<p class="note">Рекорд хранится на этом устройстве.</p>
</main>
<script>
'use strict';
// После настройки Mini App укажи её ссылку, например https://t.me/my_bot/antispam
const APP_LINK = 'https://kasstra666-bot.github.io/Vekgame1.github.io/';
const tg = window.Telegram?.WebApp;
const insideTelegram = Boolean(tg?.initData);
if (insideTelegram) { tg.ready(); tg.expand(); }
const $ = id => document.getElementById(id);
const DURATION = 20000;
const junk = [['🎁','Ты выиграл'],['🤖','Спам-бот'],['💸','Лёгкие деньги'],['📢','Рассылка'],['🔗','Жми сюда'],['👑','VIP-доступ'],['🪙','Раздача'],['🚨','Срочно!']];
const friends = ['💬','👋','🫶','🙌'];
const tiles = [];
let playing = false, target = -1, score = 0, best = 0, streak = 0, end = 0, frame = 0;
try { best = Math.max(0, Number(localStorage.getItem('antispam-best-v1')) || 0); } catch {}
$('best').textContent = best;
function label(tile, emoji, text, good) {
  tile.firstChild.textContent = emoji;
  tile.lastChild.textContent = text;
  tile.classList.toggle('good', good);
}
for (let i=0;i<9;i++) {
  const tile = document.createElement('button');
  tile.type='button'; tile.className='tile'; tile.disabled=true;
  const emoji = document.createElement('span'); emoji.className='emoji'; emoji.setAttribute('aria-hidden','true');
  tile.append(emoji,document.createElement('small'));
  label(tile,'·','—',false);
  tile.addEventListener('click',()=>hit(i));
  $('grid').append(tile); tiles.push(tile);
}
function tell(text, kind='') { $('status').className='status '+kind; $('status').textContent=text; }
function board() {
  const last=target;
  target=Math.floor(Math.random()*(last<0?9:8));
  if(last>=0 && target>=last) target++;
  const pool=[...junk];
  tiles.forEach((tile,i)=>{
    if (i===target) label(tile,friends[Math.floor(Math.random()*friends.length)],'Друг',true);
    else { const [[icon,text]]=pool.splice(Math.floor(Math.random()*pool.length),1); label(tile,icon,text,false); }
  });
}
function hit(i) {
  if (!playing) return;
  if (performance.now()>=end) { finish(); return; }
  if (i===target) {
    streak++;
    const bonus=streak%3===0;
    score+=bonus?3:1;
    tell(bonus?'Комбо! +3 очка':`+1 · серия ${streak}`,'good');
    if (insideTelegram) tg.HapticFeedback?.impactOccurred('light');
  } else {
    const lost=Math.min(2,score); score-=lost; streak=0;
    tell(lost?`Спам! −${lost} · серия сброшена`:'Спам! Серия сброшена','bad');
  }
  $('score').textContent=score;
  board();
}
function tick(now) {
  if(!playing) return;
  const left=Math.max(0,end-now);
  $('time').textContent=Math.ceil(left/1000);
  $('progress').style.transform=`scaleX(${left/DURATION})`;
  if(left===0) finish(); else frame=requestAnimationFrame(tick);
}
function start() {
  if(playing) return;
  playing=true; score=0; streak=0; target=-1;
  $('score').textContent=0; $('time').textContent=20;
  $('progress').style.transform='scaleX(1)';
  $('overlay').hidden=true; tiles.forEach(t=>t.disabled=false);
  board(); tell('Лови плитку «Друг»!');
  end=performance.now()+DURATION;
  frame=requestAnimationFrame(tick);
  tiles[0].focus({preventScroll:true});
}
function finish() {
  if(!playing) return;
  playing=false; cancelAnimationFrame(frame);
  $('time').textContent=0; $('progress').style.transform='scaleX(0)';
  const record=score>best;
  if(record) {
    best=score; $('best').textContent=best;
    try { localStorage.setItem('antispam-best-v1',String(best)); } catch {}
  }
  tiles.forEach(t=>t.disabled=true);
  $('title').textContent=record?'Новый рекорд!':'Раунд окончен';
  $('summary').textContent=`Твой счёт: ${score}. Рекорд: ${best}.`;
  $('play').textContent='Ещё раунд'; $('share').hidden=false;
  $('overlay').hidden=false; tell(''); $('play').focus({preventScroll:true});
}
$('play').addEventListener('click',start);
$('share').addEventListener('click',async()=>{
  const link=APP_LINK || (location.protocol==='https:' ? location.origin+location.pathname : '');
  const text=`Я набрал ${score} оч. за 20 секунд в «Антиспаме». Побьёшь мой счёт?`;
  if(insideTelegram && link) {
    tg.openTelegramLink('https://t.me/share/url?'+new URLSearchParams({url:link,text}));
    return;
  }
  try {
    if(navigator.share) { await navigator.share({text,...(link?{url:link}:{})}); return; }
    await navigator.clipboard.writeText(text+(link?'\n'+link:''));
    tell('Результат скопирован.','good');
  } catch(err) {
    if(err?.name!=='AbortError') tell(text);
  }
});
</script>
</body>
</html>
