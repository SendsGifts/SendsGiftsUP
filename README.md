<script>
const $=id=>document.getElementById(id);
const GIFTS=[['💝','Сердце',15],['🧸','Мишка',15],['🎁','Подарок',25],['🌹','Роза',25],['🎂','Торт',50],['💐','Букет',50],['🚀','Ракета',50],['🍾','Шампанское',50],['🏆','Кубок',100],['💍','Кольцо',100],['💎','Алмаз',100],['🍭','Lol Pop',300],['🕯️','B-Day Candle',400],['🗓️','Desk Calendar',500],['🔮','Crystal Ball',1000],['💀','Electric Skull',2500],['🧸','Toy Bear',3000],['🐸','Kissed Frog',5000],['🍑','Precious Peach',20000],['🧢','Durov’s Cap',50000],['🐸','Plush Pepe',100000]];
const SETS={g:GIFTS},invs={g:[]};
GIFTS.push(['⭐','10 Star',10,'star'],['🍄','Spy Agaric',20],['📟','Tama Gadget',30],['🃏','Jester Hat',40],['🍷','Spiced Wine',75],['📔','Star Notepad',150],['🌀','Hypno Lollipop',200],['🗡️','Light Sword',250],['🧪','Magic Potion',750],...[350,600,700,800,900].map(n=>['⭐',n+' Star',n,'star']));
const ART=[["Сердце",15],["Мишка",15],["Подарок",25],["Роза",25],["Торт",50],["Букет",50],["Ракета",50],["Кубок",100],["Кольцо",100],["Алмаз",100],["Шампанское",50],["Шапка Санты",587],["Какао",519],["Бенгальский огонь",451],["Новогодняя трость",411],["Носок с подарками",401],["Пряничный человечек",541],["Колокольчики",677],["Пряничное сердце",474],["Венок",492],["Снежный шар",668],["Варежки",609],["Бубенчик",1035],["Звёздочка",812],["Факел",316],["Пломбир",383],["Статуя Свободы",473],["Лапша",397],["Хоккейная маска",722],["Lol Pop",316],["Рюкзак",316],["Змейка 2025",316],["Весельчак",394],["Кекс 8 марта",395],["Злой пакетик",492],["Носки",406],["Золотой клевер",449],["Новогодний подарок",401],["Змейка в колпаке",405],["Торт с вишней",447],["Jester Hat",405],["Happy B-day",401],["Light Sword",623],["Пасхальный зайчик",495],["Денежный букет",442],["Сигара",1309],["Кнопка с сердцем",519],["Ракета-старт",421],["Обезьянка",652],["Волшебная книга",429],["Цифры 2025",399],["Кулон-луна",587],["Spiced Wine",406],["Банка сердец",451],["Spy Agaric",541],["Пионы",539],["Яйцо с бабочкой",395],["Желейный кролик",767],["Горшок с золотом",415],["Букет Love",765],["Star Notepad",406],["Шкатулка с клоуном",401],["Hypno Lollipop",405],["Глаз",719],["Сакура",812],["Котёл",447],["Шляпа ведьмы",447],["Сёрфборд",541],["Бабочка-галстук",486],["Кекс-зайка",812],["Клубника в шоколаде",794],["Конфеты в сердце",903],["Цилиндр",903],["Crystal Ball",1126],["Сердце в паутине",1444],["Розовый мишка",2346],["Кулон-сердце",1709],["Любовное зелье",1263],["Проигрыватель",1038],["Роза под куполом",2256],["Кольцо в коробке",2797],["Туфли",2105],["Фен",1203],["Цветок с черепом",993],["Тыква",947],["Метла",902],["Хрустальный орёл",2120],["Кукла вуду",4467],["Перстень",2617],["Золотая соска",1849],["Золотые часы",3564],["Череп-призрак",2346],["Самоцветы",5008],["Губы вампира",3700],["Двойные кольца",3159],["Кольцо с топазом",4422],["Kissed Frog",3519],["Плюшевый жнец",31539],["Золотая статуэтка",5865],["Духи",5415],["Чёрный кот",16198],["Кристалл",8573],["Кирпич",5505],["Оранжевая сумка",10017],["Лампа джинна",2707],["Кольцо-гвоздь",8347],["Флакон с ядом",4512],["Очки",11505],["Золотая рука",9927],["Золотой бицепс",10571],["Шлем гладиатора",11731],["Durov’s Cap",31584],["Precious Peach",18003],["Хрустальный кубок",100257]];ART.forEach(([n,p],k)=>{const i=GIFTS.find(x=>x[1]===n);if(i){i[2]=p;i.pic=k}});
let bal=5,mode='g',ITEMS=GIFTS,inv=invs.g,hist=[],sel=[],tar=2,rot=180,busy=false;
try{const s=JSON.parse(localStorage.getItem('upnova5'));if(s&&s.bal>=0&&Array.isArray(s.inv)){bal=s.bal;invs.g=inv=s.inv;hist=s.hist||[]}}catch(e){}
function save(b=bal,i=invs.g){window.snap={bal:b,inv:[...i],hist};try{localStorage.setItem('upnova5',JSON.stringify(window.snap))}catch(e){}window.sync?.()}
const extra=()=>Math.min(+$('add').value||0,bal),stake=()=>sel.reduce((a,n)=>a+ITEMS[inv[n]][2],0)+extra();
const odds=p=>{const c=stake()/p;return c>0&&c<=.85?c:0}; // максимум 85 %
const pc=c=>(c*100).toLocaleString('ru-RU',{maximumFractionDigits:2})+' %';
const rar=p=>`color-mix(in srgb,var(--a) ${p<50?45:p<300?70:p<1500?100:p<10000?70:40}%,${p<300?'#3a3f66':'#fff'})`;
const card=(i,t)=>i?`<span class="ic art${i.pic>=0?' pic g'+i.pic:i.cs?' cs k-'+i.cs:''}" style="--r:${rar(i[2])}">${i.img?`<img src="${i.img}" alt="" loading="lazy" referrerpolicy="no-referrer" onload="this.parentNode.classList.add('ok')" onerror="if(this.dataset.r)this.remove();else{this.dataset.r=1;this.src=this.src.replace('/256fx192f','')}">`:i.pic>=0||i.cs?'':i[0]}</span><br>${i[1]}<br><small>★ ${i[2]}</small>`:`<small>${t}</small>`;
function tile(box,i,on,note,fn){const b=document.createElement('button');b.className='tile';b.innerHTML=(note||'<span class="top">&nbsp;</span>')+card(ITEMS[i]);b.setAttribute('aria-pressed',on);b.disabled=busy;b.onclick=()=>{fn();draw()};$(box).append(b)}
function draw(){
  window.vipFill?.();
  $('wheel').classList.toggle('spin',busy);$('add').max=bal;$('add').value=extra();$('addv').textContent=extra();if(document.activeElement!==$('addn'))$('addn').value=extra();document.querySelectorAll('#addbox button,#addn').forEach(e=>e.disabled=busy);
  $('bal').textContent=$('bal2').textContent=bal;
  const c=odds(ITEMS[tar][2]);
  $('from').innerHTML=(sel.length>1?`<span class="mix">${sel.map(n=>ITEMS[inv[n]][0]).join(' ')}</span><br>${sel.length} ${sel.length<5?'подарка':'подарков'}<br><small>★ ${stake()-extra()}</small>`:card(sel.length?ITEMS[inv[sel[0]]]:null,extra()?'Ставка только Star':'Ваш предмет'));
  $('to').innerHTML=card(ITEMS[tar]);
  $('ch').textContent=pc(c);document.querySelectorAll('#quick button').forEach(b=>{const v=+b.dataset.v;b.disabled=busy||v>bal;b.setAttribute('aria-pressed',extra()===v)});
  $('wheel').style.background=`conic-gradient(var(--a) ${c*360}deg,var(--line) 0)`;
  $('go').disabled=busy||!c;
  $('go').textContent=!stake()?'Выберите ставку':!c?'Выберите цель дороже':'Улучшить';
  $('inv').textContent=inv.length?'':'Пока пусто';
  inv.forEach((id,n)=>tile('inv',id,sel.includes(n),'',()=>{sel=sel.includes(n)?sel.filter(x=>x!==n):sel.length<8?[...sel,n]:sel}));
  $('shop').textContent='';
  [...ITEMS.keys()].filter(i=>{const it=ITEMS[i],r=window.range||[0,Infinity];return !(it.only||!it[1].toLowerCase().includes($('q').value.trim().toLowerCase()))&&it[2]>=r[0]&&it[2]<=r[1]}).sort((a,b)=>(desc?-1:1)*(ITEMS[a][2]-ITEMS[b][2])).forEach(i=>{const it=ITEMS[i];const o=odds(it[2]);tile('shop',i,i===tar,o?`<span class="top"><b>${pc(o)}</b><span>×${(it[2]/stake()).toLocaleString('ru-RU',{maximumFractionDigits:2})}</span></span>`:'',()=>{tar=i})});
  $('sell').hidden=!sel.length;$('sell').textContent='Продать за '+(stake()-extra())+' Star';
  $('log').innerHTML=hist.length?hist.map(h=>`<li><span>${h[0]}</span><b>${h[1]}</b></li>`).join(''):'<li class="m">Пока пусто</li>';
  document.querySelectorAll('#presets button').forEach(b=>b.disabled=busy||!stake());
  $('add').disabled=$('sell').disabled=busy;$('reset').disabled=busy||bal>=1||inv.length>0;
}
[['×2',.5],['×4',.25],['×8',.125],['35 %',.35],['55 %',.55],['75 %',.75]].forEach(([l,p])=>{const b=document.createElement('button');b.textContent=l;b.onclick=()=>{const st=stake(),want=st/p;let best=-1;ITEMS.forEach((it,i)=>{if(!it.only&&odds(it[2])&&(best<0||Math.abs(st/it[2]-p)<Math.abs(st/ITEMS[best][2]-p)))best=i});
  const max=Math.max(...ITEMS.filter(i=>!i.only).map(i=>i[2])),v=Math.round(want);
  if((best<0||Math.abs(st/ITEMS[best][2]-p)>.01)&&v>=st&&v<=max){const x=ITEMS.findIndex(i=>i.only&&i[3]&&i[1].endsWith('Star')&&i===ITEMS[ITEMS.length-1]);if(x>=0){ITEMS[x][1]=v+' Star';ITEMS[x][2]=v;best=x}}
  if(best>=0)tar=best;draw()};$('presets').append(b)});
$('add').oninput=$('q').oninput=draw;
const setAdd=v=>{$('msg').textContent='';$('add').max=bal;$('add').value=Math.max(0,Math.min(bal,Math.floor(v)||0));draw()};
$('addn').oninput=()=>setAdd(+$('addn').value);$('addn').onblur=()=>{$('addn').value=extra()};
document.querySelectorAll('#addbox button').forEach(b=>b.onclick=()=>{if(busy)return;
  if(b.dataset.d)return setAdd(extra()+ +b.dataset.d);
  const items=stake()-extra(),need=Math.floor(ITEMS[tar][2]*b.dataset.p/100+1e-9)-items;setAdd(need);
  if(need<0)$('msg').textContent='Подарки уже дают больший шанс';else if(need>bal)$('msg').textContent='Не хватает Star для этого шанса';else if(!stake())$('msg').textContent='Цель слишком дешёвая для этого шанса'});
[10,50,100,500,1000,3000,5000,10000].forEach(v=>{const b=document.createElement('button');b.textContent=v;b.dataset.v=v;b.onclick=()=>{$('add').max=bal;$('add').value=v;draw()};$('quick').append(b)});
$('sell').onclick=()=>{if(busy||!sel.length)return;bal+=stake()-extra();[...sel].sort((a,b)=>b-a).forEach(n=>inv.splice(n,1));sel=[];save();draw()};
let mute=false,fast=false,desc=false,ac,master,loud=1;
// уровни ползунка громкости: [название, во сколько раз усилить]
const VOL=[['Без звука',0],['Тихо',1],['Средне',3],['Громко',6],['Суперрргромко',10]];
const SFX=(()=>{let ac,out,wet,noiseBuf,runs=[];
  const ok=()=>{if(mute)return false;try{if(!ac){ac=new(window.AudioContext||window.webkitAudioContext)();
    const comp=ac.createDynamicsCompressor();master=ac.createGain();master.gain.value=loud;const lim=ac.createDynamicsCompressor();lim.threshold.value=-3;lim.knee.value=0;lim.ratio.value=20;lim.attack.value=.002;master.connect(lim);lim.connect(ac.destination);comp.connect(master);out=ac.createGain();out.gain.value=.8;out.connect(comp);
    const rv=ac.createConvolver(),n=ac.sampleRate*1.4|0,ir=ac.createBuffer(2,n,ac.sampleRate);
    for(let c=0;c<2;c++){const d=ir.getChannelData(c);for(let i=0;i<n;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/n,3)}
    rv.buffer=ir;wet=ac.createGain();wet.gain.value=.35;wet.connect(rv);rv.connect(out);
    noiseBuf=ac.createBuffer(1,ac.sampleRate,ac.sampleRate);const d=noiseBuf.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1}
    if(ac.state!=='running')ac.resume();return true}catch(e){return false}};
  function chain(src,at,len,vol,rev){const g=ac.createGain(),t=ac.currentTime+at;g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(vol,t+.006);g.gain.exponentialRampToValueAtTime(.0001,t+len);src.connect(g);g.connect(out);if(rev)g.connect(wet);src.start(t);src.stop(t+len+.02)}
  function tone(f,at,len,vol=.1,type='sine',to,rev){if(!ok())return;const o=ac.createOscillator(),t=ac.currentTime+at;o.type=type;o.frequency.setValueAtTime(f,t);if(to)o.frequency.exponentialRampToValueAtTime(to,t+len);chain(o,at,len,vol,rev)}
  function noise(at,len,vol,f,to,type='bandpass'){if(!ok())return;const n=ac.createBufferSource(),q=ac.createBiquadFilter(),t=ac.currentTime+at;n.buffer=noiseBuf;n.loop=true;q.type=type;q.Q.value=1.2;q.frequency.setValueAtTime(f,t);if(to)q.frequency.exponentialRampToValueAtTime(to,t+len);n.connect(q);const g=ac.createGain();g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(vol,t+Math.min(.05,len/3));g.gain.exponentialRampToValueAtTime(.0001,t+len);q.connect(g);g.connect(out);g.connect(wet);n.start(t);n.stop(t+len+.02)}
  const bell=(f,at,len,vol)=>{tone(f,at,len,vol,'sine',0,true);tone(f*2.76,at,len*.4,vol*.3,'sine',0,true);tone(f*1.003,at,len,vol*.4,'triangle')};
  // моменты, когда стрелка или лента пересекают деление (по той же кривой, что и анимация)
  function times(ms,dist,step,[x1,y1,x2,y2]){const bz=(a,b,u)=>3*a*u*(1-u)**2+3*b*u*u*(1-u)+u**3,res=[];let next=step,last=-1;
    for(let i=1;i<=1200;i++){const u=i/1200,t=bz(x1,x2,u)*ms/1000;if(bz(y1,y2,u)*dist>=next){while(bz(y1,y2,u)*dist>=next)next+=step;if(t-last>.035){res.push(t);last=t}}}return res}
  // спин: очень быстрое «ту-ту-ту»; выигрыш: «фьюить» вверх; проигрыш: короткий свист вниз
  let next=0,stp=0,timer;
  const beatTick=()=>{if(busy||document.hidden||!ok()||ac.state!=='running'){next=0;return}
    if(next<ac.currentTime)next=ac.currentTime+.05;
    while(next<ac.currentTime+.12){const at=next-ac.currentTime,i=stp++%16;
      if(i%4===0)tone(260,at,.16,.35,'triangle',80);                 // бочка
      if(i%8===4)noise(at,.09,.09,1800);                        // хлопок
      if(i%2===1)noise(at,.025,.035,7000,0,'highpass');         // хэт
      if([0,3,6,10,12].includes(i))tone([220,220,262,196,294][[0,3,6,10,12].indexOf(i)],at,.18,.16,'square'); // бас
      next+=.136}};
  return {
    beat(){ok();timer??=setInterval(beatTick,30)},
    spin(ms){if(!ms||!ok())return;for(let t=0;t<ms/1000-.05;t+=.055)tone(520,t,.04,.14,'triangle',390)},
    win(){tone(500,0,.18,.16,'sine',1800);tone(900,.2,.3,.16,'sine',2600);burst(70)},
    lose(){loseFx()},
    free(){[523,659,784,1047,1319].forEach((f,i)=>tone(f,i*.07,.18,.08,'triangle'))},
    coins(){},pop(){},tap(){},swoosh(){},open(){},close(){},error(){}
  }})();

// бит запускается после первого касания (так требует браузер)
for(const ev of ['pointerup','keydown'])document.addEventListener(ev,()=>SFX.beat());
// вспышка и искры при выигрыше
const calm=()=>pr.fx===false||pr.gfx==='low'||matchMedia('(prefers-reduced-motion:reduce)').matches;
function spark(x,y,n,pow){const host=document.querySelector('dialog[open]')||document.body;
  for(let i=0;i<n;i++){const e=document.createElement('i'),a=Math.random()*6.283,d=pow*(.35+Math.random()*.65),z=3+Math.random()*6;e.className='spark';e.style.cssText=`left:${x}px;top:${y}px;width:${z}px;height:${z}px;background:${i%3?'var(--hi)':'var(--a)'}`;host.append(e);
    e.animate([{transform:'translate(0,0) scale(1)',opacity:1},{transform:`translate(${Math.cos(a)*d}px,${Math.sin(a)*d+pow*.25}px) scale(0)`,opacity:0}],{duration:500+Math.random()*600,easing:'cubic-bezier(.1,.7,.3,1)',fill:'forwards'});setTimeout(()=>e.remove(),1200)}}
const spin0=SFX.spin;SFX.spin=(...a)=>{SFX.free();return spin0.apply(SFX,a)};
function loseFx(){if(calm())return;sadFx();const v=document.createElement('div');v.className='veil';document.body.append(v);setTimeout(()=>v.remove(),1000);
  const r=$('wheel').getBoundingClientRect(),x=r.left+r.width/2,y=r.top+r.height/2;
  for(let i=0;i<28;i++){const e=document.createElement('i'),a=i/28*6.283,d=r.width/2,z=3+Math.random()*5;e.className='spark';e.style.cssText=`left:${x+Math.cos(a)*d}px;top:${y+Math.sin(a)*d}px;width:${z}px;height:${z}px;background:#ff6b81;box-shadow:0 0 8px #ff6b81`;document.body.append(e);
    e.animate([{transform:'translate(0,0)',opacity:0},{opacity:.9,offset:.2},{transform:`translate(${Math.cos(a)*18}px,${40+Math.random()*60}px) scale(.2)`,opacity:0}],{duration:1000,easing:'cubic-bezier(.3,0,.6,1)',fill:'forwards'});setTimeout(()=>e.remove(),1000)}}
function sadFx(){
  for(let i=0;i<30;i++){const d=document.createElement('i');d.className='rain';d.style.cssText=`left:${Math.random()*100}vw;animation-delay:${Math.random()*.4}s`;document.body.append(d);setTimeout(()=>d.remove(),1000)}
}
function burst(n){if(calm())return;setTimeout(()=>{const f=document.createElement('div');f.className='flash';(document.querySelector('dialog[open]')||document.body).append(f);setTimeout(()=>f.remove(),600);
  spark(innerWidth/2,innerHeight*.42,n,Math.min(innerWidth,420)*.6)},60)}
document.addEventListener('click',e=>{const b=e.target.closest('button,.btn,.toy,summary');if(!b||b.disabled)return;
  if(e.clientX||e.clientY){if(!calm())spark(e.clientX,e.clientY,6,45)}
  if(b.closest('nav')||b.id==='nb')SFX.swoosh();
  else if(b.matches('#sell,#cash,[data-a=sell]'))SFX.coins();
  else if(b.matches('.case,#setopen,#me,#me2,#edit,#curbtn'))SFX.open();
  else if(b.matches('.x,#close,#setclose,#curx,[data-a=x],[data-a=next]'))SFX.close();
  else if(b.matches('.tile'))SFX.pop(.8+Math.random()*.5);
  else if(b.id==='go')SFX.pop(.6);
  else if(b.id==='use')setTimeout(()=>$('pm').textContent.startsWith('+')?SFX.coins():SFX.error(),30);
  else SFX.tap()},true);
let lastSlide=0;document.addEventListener('input',e=>{if(e.target.type==='range'&&Date.now()-lastSlide>60){lastSlide=Date.now();SFX.pop(.7+e.target.value/(+e.target.max||1))}});
function popup(it,again){
  const d=document.createElement('dialog');d.className='prize';d.style.setProperty('--r',rar(it[2]));
  const i=ITEMS.indexOf(it),own=!it[3]&&inv.includes(i);
  d.innerHTML=`<div class="rays"></div><h3>Ваш дроп!</h3>${card(it)}<div class="acts">${own?`<button data-a="sell" class="sell">💰 Продать<br>${it[2]} ★</button><button data-a="up" class="up">⬆️ Улучшить</button>`:''}${again?'<button data-a="again" class="again">🔁 Ещё раз</button>':''}<button data-a="next" class="cta">${own?'🎒 В инвентарь':'Далее →'}</button></div>`;
  d.onclick=e=>{const a=e.target.closest('button')?.dataset.a;if(!a)return;
    const p=inv.lastIndexOf(i);
    if(a==='sell'&&p>=0&&!busy){inv.splice(p,1);bal+=it[2];sel=[];save();draw();show()}
    if(a==='up'&&p>=0&&!busy){sel=[p];let t=-1;ITEMS.forEach((x,k)=>{if(!x.only&&x[2]>=it[2]*2&&(t<0||x[2]<ITEMS[t][2]))t=k});if(t>=0)tar=t;go('game');draw()}
    d.close();if(a==='again')again()};
  d.onclose=()=>d.remove();document.body.append(d);d.showModal();
}
const sndText=()=>$('snd').textContent=mute?'🔇 Без звука':'🔊 Звук';
$('snd').onclick=()=>{pr.sound=!pr.sound;keep();apply()};
$('fast').onclick=()=>{fast=!fast;$('fast').setAttribute('aria-pressed',fast)};
$('sort').onclick=()=>{desc=!desc;$('sort').textContent=desc?'↕ Дешёвые':'↕ Дорогие';draw()};
function fx(win,it){pr.spins=(pr.spins||0)+1;if(win)pr.wins=(pr.wins||0)+1;keep();show();if(win){SFX.win(it[2]);popup(it)}else SFX.lose();
  const w=$('wheel'),c=win?'win':'lose';w.classList.add(c);setTimeout(()=>w.classList.remove(c),win?1600:1000);if(pr.vib!==false)navigator.vibrate?.(win?[60,40,120]:120);
  if(!win||pr.fx===false||matchMedia('(prefers-reduced-motion:reduce)').matches)return;
  for(let n=0;n<40;n++){const p=document.createElement('i');p.className='bit';p.textContent=['✦','✧','◆','●'][n%4];p.style.color=n%2?'var(--hi)':'var(--a)';p.style.left=Math.random()*96+'vw';p.style.animationDelay=Math.random()*.6+'s';document.body.append(p);setTimeout(()=>p.remove(),2800)}}
$('go').onclick=()=>{
  const it=ITEMS[tar],c=odds(it[2]),total=stake(),add=extra();
  if(busy||!c)return;
  const id=tar,roll=Math.random()*(window.isVip?.()?c:1),win=roll<c;
  window.treeStart?.();busy=true;bal-=add;[...sel].sort((a,b)=>b-a).forEach(n=>inv.splice(n,1));sel=[];$('add').value=0;
  save(bal+(win&&it[3]?it[2]:0),win&&!it[3]?[...inv,id]:inv);
  draw();$('ch').textContent=pc(c);$('wheel').style.background=`conic-gradient(var(--a) ${c*360}deg,var(--line) 0)`;
  $('msg').textContent='Крутим…';$('wheel').scrollIntoView({block:'center'});
  const rot0=rot;rot+=1800+((roll*360-rot)%360+360)%360;
  const ms=matchMedia('(prefers-reduced-motion:reduce)').matches?0:fast?1500:6000;SFX.spin(ms,rot-rot0,30,[.33,0,.1,1]);
  $('arm').style.transition=`transform ${ms}ms cubic-bezier(.33,0,.1,1)`;
  $('arm').style.transform=`rotate(${rot}deg)`;
  setTimeout(()=>{
    busy=false;window.treeHit?.({up:true,c,total,win});
    if(win){if(it[3])bal+=it[2];else inv.push(id)}
    if(win&&it[2]>pr.best)pr.best=it[2];
    week();pr.spent=(pr.spent||0)+add;rec(total,win?it[2]:0,win,it);if(!win)pr.lost=(pr.lost||0)+total;
    keep();cash();show();
    hist=[[it[0]+' '+it[1],win?'получено':'мимо'],...hist].slice(0,5);
    fx(win,it);$('msg').textContent=win?`Ура! ${it[0]} ${it[1]} теперь ваш ✨`:'В этот раз мимо. Ставка сгорела.';
    save();draw();
  },ms);
};
$('reset').onclick=()=>{bal=5;invs.g=[];inv=invs[mode];hist=[];sel=[];pr.lost=0;delete pr.pl;keep();save();draw()};
draw();

// ВПИШИТЕ СВОЁ: ссылка на вашего бота и аккаунт поддержки
const GAME_LINK='https://t.me/SendsGiftsbot', SUPPORT_LINK='https://t.me/SendsGiftsHelpbot';
const CODES={NEWYEAR2027:10000,STONSGIFT:325,SGEZEX5Y:1000,SGVK3V49:1000,SGMTEEQF:1000};
let pr={ava:'🙂',best:0,used:[]};
try{Object.assign(pr,JSON.parse(localStorage.getItem('sg_profile'))||{})}catch(e){}
const startT=pr.t||0;
const keep=()=>{try{localStorage.setItem('sg_profile',JSON.stringify(pr))}catch(e){}window.sync?.()};
// игровой ID: в Telegram получается из ID аккаунта (всегда один и тот же и не повторяется)
function gameId(){
  const u=window.Telegram?.WebApp?.initDataUnsafe?.user||JSON.parse(localStorage.getItem('sg_user')||'null');
  if(u?.id)return (u.id*7919+104729).toString(36).toUpperCase().padStart(9,'0');
  if(pr.idv!==2){pr.idv=2;delete pr.gid}
  if(!pr.gid){pr.gid=Array.from(crypto.getRandomValues(new Uint8Array(7)),n=>'0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'[n%36]).join('');keep()}
  return pr.gid;
}
function show(){
  $('gid').textContent='ID: '+gameId()+' 📋';$('gid2').textContent=gameId();
  $('nick').value=pr.nick||'';$('name').textContent=pr.nick||'Игрок';
  const img=pr.ava.startsWith('data:image/');
  document.querySelectorAll('#emo button').forEach(b=>b.setAttribute('aria-pressed',b.textContent===pr.ava));
  for(const id of ['me','me2','ava']){$(id).textContent=img?'':pr.ava;$(id).style.backgroundImage=img?`url(${pr.ava})`:''}
  
  const sp=pr.spins||0,w=pr.wins||0,cs=pr.cases||0,xp=sp+cs,best=pr.best||0;
  window.ranks?.();
  renderStats();
}
['🙂','😎','🐱','🦊','🚀'].forEach(a=>{const b=document.createElement('button');b.textContent=a;b.onclick=()=>{pr.ava=a;keep();show()};$('emo').append(b)});
$('file').onchange=e=>{const f=e.target.files[0];if(!f)return;const i=new Image();i.onload=()=>{const c=document.createElement('canvas');c.width=c.height=96;const m=Math.min(i.width,i.height);c.getContext('2d').drawImage(i,(i.width-m)/2,(i.height-m)/2,m,m,0,0,96,96);pr.ava=c.toDataURL('image/jpeg',.8);keep();show();URL.revokeObjectURL(i.src)};i.src=URL.createObjectURL(f)};
$('me').onclick=()=>{$('pm').textContent='';show();$('prof').showModal()};
$('close').onclick=$('done').onclick=()=>$('prof').close();
$('use').onclick=()=>{const k=$('code').value.trim().toUpperCase();
  if(busy)$('pm').textContent='Дождитесь конца крутки';
  else if(k.replace(/\s+/g,'')==='FREECASE'){ // один раз: бесплатный кейс без таймера и подписки
    if(pr.used.includes('FREECASE'))$('pm').textContent='Этот промокод уже использован';
    else{pr.used.push('FREECASE');pr.freeTicket=1;keep();freeMark();$('code').value='';$('pm').textContent='';$('prof').close();go('cases');document.querySelector('.case').click()}}
  else if(k==='CELITY'){ // 2 бесплатных кейса
    if(pr.used.includes(k))$('pm').textContent='Этот промокод уже использован';
    else{pr.used.push(k);pr.freeTicket=(pr.freeTicket||0)+2;keep();freeMark();$('code').value='';go('cases');document.querySelector('.case').click()}}
  else if(!Object.hasOwn(CODES,k))$('pm').textContent='Такого промокода нет';
  else if(pr.used.includes(k))$('pm').textContent='Этот промокод уже использован';
  else{pr.used.push(k);bal+=CODES[k];keep();save();draw();$('pm').textContent='+'+CODES[k]+' Star'}};
$('invite').href='https://t.me/share/url?url='+encodeURIComponent(GAME_LINK)+'&text='+encodeURIComponent('Заходи играть в SendsGifts!');
$('help').href=SUPPORT_LINK;
const tabs=[['home','👤\nПрофиль'],['game','🎯\nИгра'],['cases','📦\nКейсы'],['bonus','👑\nБонусы']];
function go(id){tabs.forEach(([t])=>{$(t).hidden=t!==id;$('nav-'+t).setAttribute('aria-pressed',t===id)});if(id==='bonus')cash();$('support').hidden=id!=='support';if(id==='support')$('nav-home').setAttribute('aria-pressed',true);document.querySelector('h2').hidden=false;scrollTo(0,0)}
tabs.forEach(([t,l])=>{const b=document.createElement('button');b.id='nav-'+t;b.textContent=l;b.onclick=()=>go(t);document.querySelector('nav').append(b)});
// субботний кэшбэк (с 9:00 по времени устройства) и рейкбек
const level=()=>Math.floor(((pr.spins||0)+(pr.cases||0))/10)+1;
let cbRate=()=>5;
// 30 дней: 20×1, 5×7, 4×Мишка, в конце 50 (вместе с мишками по 15 это 165 Star)
const GIFT_DAY=[...Array(20).fill(1),...Array(5).fill(7),...Array(4).fill('🧸'),50];
const dgName=v=>v==='🧸'?'Мишка':v+' Star';
const dayNo=()=>{const d=new Date();return Date.UTC(d.getFullYear(),d.getMonth(),d.getDate())/864e5};
// сколько дней серии уже забрано (после 30-го круг начинается заново)
function series(){const gap=dayNo()-(pr.dgDay??-9),n=pr.dgN||0;if(gap===0)return{done:n,taken:true};return{done:gap===1&&n<30?n:0,taken:false}}
const lastSat=()=>{const d=new Date();d.setHours(9,0,0,0);d.setDate(d.getDate()-(d.getDay()+1)%7);if(d>new Date())d.setDate(d.getDate()-7);return d.getTime()};
function week(){const w=lastSat();if(pr.wk===w)return;if(pr.wk){pr.due=(pr.due||0)+(pr.lost||0)*cbRate()/100;pr.lost=0}pr.wk=w;keep()}
const cbReady=()=>{week();return Math.floor(pr.due||0)};
const num=n=>n.toLocaleString('ru-RU',{maximumFractionDigits:2});
function cash(){
  const b=cbReady(),{done,taken}=series(),next=new Date(pr.wk);next.setDate(next.getDate()+7);
  const t=Math.max(0,next-Date.now()),left=`${Math.floor(t/864e5)}д ${Math.floor(t/36e5)%24}ч ${Math.floor(t/6e4)%60}м`;
  $('cbpct').textContent=cbRate()+' %';
  $('cash').disabled=!b||busy;$('cash').textContent=b?'Забрать '+b+' Star':'⏳ До субботы '+left;
  $('cbinfo').textContent='За эту неделю копится: ≈ '+num((pr.lost||0)*cbRate()/100)+' Star';
  const g=GIFT_DAY[taken?done-1:done];
  $('dgpct').textContent=dgName(g);
  $('dgdays').innerHTML=GIFT_DAY.map((v,i)=>`<i class="${i<done?'on':i===done&&!taken?'now':''}"><small>${i+1}</small>${v}</i>`).join('');
  $('dginfo').textContent='Дней подряд: '+done;
  $('daily').disabled=taken||busy;$('daily').textContent=taken?'Возвращайтесь завтра':'Забрать '+dgName(g);
  $('frinfo').textContent='Доход с друзей сейчас: 0 Star';
}
$('cash').onclick=()=>{const b=cbReady();if(!b||busy)return;pr.due-=b;bal+=b;keep();save();draw();cash()};
$('dgopen').onclick=()=>{cash();$('dgd').showModal();$('dgd').scrollTop=0};
$('dgd').querySelectorAll('.x,.dgclose').forEach(b=>b.onclick=()=>$('dgd').close());
$('daily').onclick=()=>{const {done,taken}=series();if(taken||busy)return;const v=GIFT_DAY[done];
  if(v==='🧸')inv.push(ITEMS.findIndex(x=>x[1]==='Мишка'));else bal+=v;
  pr.dgN=done+1;pr.dgDay=dayNo();keep();save();draw();cash()};
setInterval(()=>{if(!$('bonus').hidden)cash()},1000);
$('setopen').onclick=()=>{$('setd').showModal();$('setd').scrollTop=0};$('setclose').onclick=()=>$('setd').close();
$('me2').onclick=$('edit').onclick=$('me').onclick;
$('gid').onclick=()=>navigator.clipboard?.writeText(gameId()).then(()=>{$('gid').textContent='Скопировано ✓';setTimeout(show,1200)}).catch(()=>{});
$('sup').onclick=()=>go('support');$('back').onclick=()=>go('home');
$('nick').onchange=()=>{pr.nick=$('nick').value.trim();keep();show()};
const tg=window.Telegram?.WebApp;tg?.ready();tg?.expand();
const user=tg?.initDataUnsafe?.user;
$('frinv').href='https://t.me/share/url?url='+encodeURIComponent(GAME_LINK+(user?'?start=ref_'+user.id:''))+'&text='+encodeURIComponent('Заходи играть в SendsGifts!');
$('uid').textContent=user?user.id+(user.username?' (@'+user.username+')':''):'откройте игру через Telegram';
if(user&&!pr.nick)pr.nick=(user.first_name||'').slice(0,14);
function many(list,again){
  const d=document.createElement('dialog');d.className='prize multi';d.style.setProperty('--r','#8b6cff');
  const ids=list.filter(i=>!i[3]).map(i=>GIFTS.indexOf(i)),sum=list.reduce((a,i)=>a+(i[3]?0:i[2]),0);
  d.innerHTML=`<h3>Ваш дроп!</h3><div class="drops">${list.map(i=>`<div style="--r:${rar(i[2])}">${card(i)}</div>`).join('')}</div><div class="acts">${ids.length?`<button data-a="sell" class="sell">💰 Продать всё<br>${sum} ★</button>`:''}<button data-a="again" class="again">🔁 Ещё раз</button>${ids.length?'<button data-a="wheel" class="up">⬆️ Улучшить</button>':''}<button data-a="next" class="cta">🎒 В инвентарь</button></div>`;
  d.onclick=e=>{const a=e.target.closest('button')?.dataset.a;if(!a)return;
    if(a==='sell'&&!busy){ids.forEach(id=>{const p=inv.lastIndexOf(id);if(p>=0){inv.splice(p,1);bal+=GIFTS[id][2]}});sel=[];save();draw();show()}
    if(a==='wheel'&&!busy){sel=[];[...ids].sort((x,y)=>GIFTS[y][2]-GIFTS[x][2]).slice(0,8).forEach(id=>{const p=inv.findIndex((v,n)=>v===id&&!sel.includes(n));if(p>=0)sel.push(p)});const need=sel.reduce((t,n)=>t+GIFTS[inv[n]][2],0)*2;let t=-1;ITEMS.forEach((x,k)=>{if(!x.only&&x[2]>=need&&(t<0||x[2]<ITEMS[t][2]))t=k});if(t>=0)tar=t;go('game');draw()}
    d.close();if(a==='again')again()};
  d.onclose=()=>d.remove();document.body.append(d);d.showModal();
}
const CASES=[['🎁','Стартовый',10,50,'#3f7bff'],['🍭','Сладкий',20,100,'#ff5fb0'],['🎄','Новогодний',25,300,'#22b85a'],['🏆','Золотой',100,1000,'#ffb020'],['👑','Королевский',300,5000,'#9b4dff'],['💎','Легенда',1000,100000,'#ff3b4f']];
const star=n=>['⭐',n+' Star',n,'star'],gift=n=>GIFTS.find(i=>i[1]===n);
// бесплатный кейс: [приз, шанс в %]
const FREE=[[star(1),80],[star(2),12],[star(3),5],[star(5),2],[star(20),.7],[star(30),.3]]; // максимум 30
const MINI=[[star(1),45],[star(2),23],[star(3),18],[gift('Мишка'),9],[gift('Роза'),4],[gift('Торт'),1]]; // за 5 Star
CASES.unshift(['📦','Мини',0,50,'var(--hi)',MINI]);
CASES.unshift(['🆓','Бесплатный',0,30,'var(--hi)',FREE]); // раз в 24 часа
const five=['⭐','5 Star',5,'star'],BASE=GIFTS.concat([five]);
// НОВЫЕ КЕЙСЫ: [значок, название, уровень цен, цвет, 5 призов от дешёвого к дорогому]
// новые кейсы добавляйте только в конец списка, иначе у игроков перепутается инвентарь
const TIERS=[[10,20,40,100,300],[25,50,150,500,2000],[100,250,750,3000,15000],[500,1500,5000,20000,100000]];
const THEMES=[
['🍀','Удача',0,'#22b85a','🪙 Монетка,🎲 Кубики,🐞 Божья коровка,🧲 Подкова,🍀 Клевер'],
['🎅','Санта',1,'#ff3b4f','🧦 Носок,🍪 Печенье Санты,🔔 Колокольчик,🛷 Сани,🎅 Санта'],
['⛄','Снеговик',0,'#57c7ff','❄️ Снежинка,🥕 Морковка,🧣 Шарф,🧤 Варежки,⛄ Снеговик'],
['🎄','Ёлочный',1,'#22b85a','🌲 Веточка,🎀 Бантик,🔴 Ёлочный шар,🌟 Звезда на ёлку,🎄 Золотая ёлка'],
['🛍️','Мешок подарков',2,'#ff5fb0','🍬 Конфета,🧩 Пазл,🎮 Приставка,📱 Смартфон,🛍️ Мешок Санты'],
['🍊','Мандариновый',0,'#ff8c2e','🍊 Мандарин,🥜 Орешки,🍫 Шоколадка,🥧 Пирог,🍹 Праздничный пунш'],
['🌨️','Снежная ночь',1,'#3f7bff','🕯️ Свеча,☕ Какао,🛌 Тёплый плед,🏔️ Горный домик,🌌 Северное сияние'],
['🎆','Фейерверк',2,'#9b4dff','✨ Бенгальский огонь,🎉 Хлопушка,🧨 Петарда,🎇 Салют,🎆 Грандиозный салют'],
['🕛','Полночь 2027',3,'var(--hi)','🥂 Бокалы,🕰️ Куранты,📜 Желание,🏰 Ледяной замок,🕛 Золотая полночь'],
['🚓','GTA IV',2,'#ff8c2e','🌭 Хот-дог,📞 Телефон,🚕 Такси,🚁 Вертолёт,💼 Чемодан денег'],
['🏎️','Гонки',1,'#ff3b4f','🛞 Колесо,⛽ Канистра,🏁 Флаг,🏍️ Мотоцикл,🏎️ Болид'],
['🎯','Шутер',1,'#7f93b8','🩹 Аптечка,🧭 Компас,🦺 Бронежилет,🔭 Прицел,🎖️ Медаль героя'],
['🐉','Фэнтези',2,'#9b4dff','🏹 Лук,🛡️ Щит,🧙 Маг,🦄 Единорог,🐉 Дракон'],
['🪐','Космос',2,'#3f7bff','☄️ Комета,🛰️ Спутник,👽 Пришелец,🛸 НЛО,🪐 Своя планета'],
['🏴‍☠️','Пираты',1,'#b8864b','🐚 Ракушка,🦜 Попугай,⚓ Якорь,🗺️ Карта сокровищ,🏴‍☠️ Корабль'],
['👾','Аркада',0,'#ff3f9e','🕹️ Джойстик,👾 Пиксель,📼 Кассета,💾 Дискета,🤖 Робот'],
['🥷','Ниндзя',1,'#8b6cff','🍙 Онигири,🎋 Бамбук,🪭 Веер,⚔️ Катаны,🥷 Мастер-ниндзя'],
['🐾','Питомцы',0,'#ff5fb0','🐹 Хомяк,🐰 Кролик,🐱 Котёнок,🐶 Щенок,🐼 Панда'],
['🦁','Дикий мир',1,'#ffb020','🦔 Ёж,🦊 Лиса,🐺 Волк,🐯 Тигр,🦁 Лев'],
['🌊','Океан',1,'#22c3c3','🐠 Рыбка,🐙 Осьминог,🐬 Дельфин,🦈 Акула,🐋 Кит'],
['🍕','Фастфуд',0,'#ff8c2e','🍟 Картошка фри,🌮 Тако,🍔 Бургер,🍕 Пицца,🍱 Большой сет'],
['🍩','Десерты',0,'#ff5fb0','🍪 Печенька,🍩 Пончик,🧁 Капкейк,🍨 Мороженое,🎂 Мега-торт'],
['🍓','Фрукты',0,'#ff3b4f','🍌 Банан,🍎 Яблоко,🍓 Клубника,🍉 Арбуз,🍍 Золотой ананас'],
['🌸','Цветы',1,'#ff8fc8','🌼 Ромашка,🌷 Тюльпан,🌻 Подсолнух,🌸 Сакура,🌺 Редкая орхидея'],
['⚽','Спорт',1,'#22b85a','🏓 Ракетка,🏀 Мяч,🥊 Перчатки,🥇 Золотая медаль,🏟️ Стадион'],
['🎸','Музыка',1,'#9b4dff','🎵 Нота,🎧 Наушники,🎤 Микрофон,🎸 Гитара,🎹 Рояль'],
['✈️','Путешествия',2,'#57c7ff','🎒 Рюкзак,📷 Камера,🏖️ Отпуск,🛳️ Лайнер,✈️ Личный самолёт'],
['💻','Техника',2,'#3f7bff','🔋 Батарейка,⌚ Умные часы,🎥 Видеокамера,💻 Ноутбук,🖥️ Игровой ПК'],
['🚘','Автосалон',3,'#ff3b4f','🛴 Самокат,🛵 Скутер,🚗 Седан,🚙 Внедорожник,🚘 Суперкар'],
['💰','Богач',3,'var(--hi)','💵 Пачка денег,💳 Золотая карта,🪙 Слиток,💰 Мешок золота,🏦 Свой банк'],
['🏝️','Роскошь',3,'#22c3c3','🕶️ Очки,👜 Сумка,🛥️ Яхта,🏡 Вилла,🏝️ Остров'],
['💠','Драгоценности',3,'#57c7ff','📿 Бусы,🪬 Амулет,🔷 Сапфир,👑 Корона,💠 Мега-бриллиант'],
['🔥','Ультра',3,'#ff3b4f','🧿 Талисман,⚡ Молния,☀️ Солнце,🌠 Звездопад,🔥 Феникс'],
['🐸','NFT Пепе',2,'#3ddc84','🍀 NFT Листок,🎩 NFT Цилиндр,🐸 NFT Лягушонок,💚 NFT Изумруд,👑 NFT Король Пепе'],
['🧢','NFT Коллекция',3,'#57c7ff','🖼️ NFT Картина,🗿 NFT Статуя,🦋 NFT Бабочка,🐲 NFT Дракон,🧢 NFT Кепка легенды']];
const SECTIONS={'NFT Пепе':'💠 NFT-подарки','Бесплатный':'⭐ Классика','Санта':'🎄 Новогодний пак','GTA IV':'🎮 Игровые','Питомцы':'🌿 Природа и еда','Спорт':'💎 Увлечения и роскошь'};
// шестой приз тематических кейсов; в GIFTS добавляется в самый конец, чтобы не сбить инвентарь
const EXTRA=Object.fromEntries('Удача:🌱 Росток;Санта:🍭 Леденец;Снеговик:🧊 Льдинка;Ёлочный:🌰 Шишка;Мешок подарков:🎈 Шарик;Мандариновый:🍋 Долька;Снежная ночь:🌙 Месяц;Фейерверк:🎊 Конфетти;Полночь 2027:🍾 Пробка;GTA IV:🪙 Мелочь;Гонки:🔩 Гайка;Шутер:🔦 Фонарик;Фэнтези:🧪 Зелье;Космос:🌑 Лунный камень;Пираты:🪝 Крюк;Аркада:🎟️ Жетон;Ниндзя:⭐ Сюрикен;Питомцы:🦴 Косточка;Дикий мир:🐿️ Белка;Океан:🫧 Пузырьки;Фастфуд:🥤 Газировка;Десерты:🍬 Карамелька;Фрукты:🍒 Вишенка;Цветы:🌿 Листик;Спорт:🎽 Майка;Музыка:🥁 Барабан;Путешествия:🧭 Карта;Техника:🔌 Кабель;Автосалон:🔑 Брелок;Богач:👛 Кошелёк;Роскошь:🧴 Пробник;Драгоценности:💍 Колечко;Ультра:✨ Искра;NFT Пепе:🪷 NFT Кувшинка;NFT Коллекция:🔖 NFT Стикер'.split(';').map(x=>x.split(':'))),extras=[];
THEMES.forEach(([ic,name,t,col,list])=>{const items=list.split(',').map((x,k)=>{const p=x.indexOf(' ');return [x.slice(0,p),x.slice(p+1),TIERS[t][k]]});
  const price=Math.ceil((95/3*(items[0][2]+items[1][2]+items[2][2])+2.5*(items[3][2]+items[4][2]))/100*1.053);
  GIFTS.push(...items);const [e,...n]=EXTRA[name].split(' ');const six=[e,n.join(' '),0];items.unshift(six);extras.push(six);
  items.forEach((i,k)=>{i[2]=Math.floor(price*[.5,.75,1,1.5,2,3][k]);i.price=price;i.only=true});CASES.push([ic,name,TIERS[t][0],TIERS[t][4],col,null,items])});
ART.forEach(([n,p],k)=>{if(!GIFTS.some(x=>x.pic===k)){const i=['🎁',n,p];i.pic=k;GIFTS.push(i)}});
GIFTS.push(five);GIFTS.push(...extras);
GIFTS.find(i=>i[1]==='Plush Pepe').only=true;
{const p=[...new Set(GIFTS.filter(i=>!i.only).map(i=>i[2]))].sort((a,b)=>a-b);
for(let k=1;k<p.length;k++){const n=Math.ceil(Math.log(p[k]/p[k-1])/Math.log(1.15));for(let j=1;j<n;j++){let v=p[k-1]*(p[k]/p[k-1])**(j/n);v=v<100?Math.round(v):v<1000?Math.round(v/5)*5:Math.round(v/50)*50;if(v>p[k-1]&&v<p[k]&&!GIFTS.some(x=>x[1]===v+' Star'))GIFTS.push(['⭐',v+' Star',v,'star'])}}}
// скрытая цель под кнопки шансов: цена подбирается точно (выигрыш зачисляется на баланс)
const EXACT=['⭐','Star',1,'star'];EXACT.only=true;GIFTS.push(EXACT);
invs.g=inv=invs.g.filter(i=>GIFTS[i]);
// таймер бесплатного кейса: 24 часа с момента открытия
const DAY=864e5;
const freeLeft=()=>Math.min(DAY,Math.max(0,(pr.freeAt||0)+DAY-Date.now()));
const freeUsed=()=>!pr.freeTicket&&freeLeft()>0;
const clock=ms=>{const t=Math.ceil(ms/1000),z=n=>String(n).padStart(2,'0');return `${z(Math.floor(t/3600))}ч ${z(Math.floor(t/60)%60)}м ${z(t%60)}с`};
// каналы для бесплатного кейса; новый (рекламный) добавьте строкой сюда и в пункт 4.3 правил
const CHANNELS=['https://t.me/SendsGifts_original','https://t.me/SendsGiftsGG'];
// адрес сервера проверки подписки (worker.js). Пока пусто, ✅ ставится за переход по ссылке
const CHECK_URL='';
let subOk=false,subState={},seen={};
const subbed=()=>subOk;
function subWindow(){
  const d=document.createElement('dialog');d.id='subd';d.className='sheet';
  d.innerHTML=`<div class="phead"><button class="x" aria-label="Назад">←</button><b>Бесплатный кейс</b><span></span></div>
  <div class="sgift"><i></i><span>🎁</span></div>
  <h3>Подарок ждёт тебя</h3><p class="m">Подпишись на каналы и открой кейс бесплатно</p>
  <div class="sbar"><i></i></div><p class="m scount"></p>
  <div class="list"></div><button class="cta check">Проверить подписку</button><p class="m subres" role="status"></p>`;
  const go=u=>{seen[u]=1;if(tg?.initData)tg.openTelegramLink(u);else window.open(u,'_blank','noopener');paint()};
  const paint=()=>{const L=d.querySelector('.list');L.textContent='';CHANNELS.forEach((u,k)=>{const b=document.createElement('button'),ok=subState[u],name=u.split('/').pop();
    b.className='sch'+(ok===true?' ok':ok===false?' no':'');
    b.innerHTML=`<span class="sav">📢</span><span class="sname"><b>Канал ${k+1}</b><small>@${name}</small></span><span class="spill">${ok===true?'✅':ok===false?'❌':seen[u]?'Открыт':'Подписаться'}</span>`;
    b.onclick=()=>go(u);L.append(b)});
    const n=CHANNELS.filter(u=>subState[u]).length;d.querySelector('.sbar i').style.width=100*n/CHANNELS.length+'%';d.querySelector('.scount').textContent=`Подтверждено: ${n} из ${CHANNELS.length}`};
  const check=d.querySelector('.check'),res=d.querySelector('.subres');
  check.onclick=async()=>{
    check.disabled=true;check.textContent='Проверяем…';res.textContent='';
    try{
      if(CHECK_URL){
        const r=await fetch(CHECK_URL,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({initData:tg?.initData||''})});
        if(!r.ok)throw 0;const j=await r.json();CHANNELS.forEach(u=>subState[u]=j[u.split('/').pop()]===true);
      }else CHANNELS.forEach(u=>subState[u]=!!seen[u]);
      subOk=CHANNELS.every(u=>subState[u]);paint();freeMark();
      res.textContent=subOk?'Готово! Кейс разблокирован 🎉':'Подпишись на все каналы и проверь ещё раз';
      d.classList.toggle('done',subOk);
      if(subOk)setTimeout(()=>d.close(),1400);
    }catch(e){res.textContent='Не получилось проверить. Открой игру через бота и попробуй ещё раз'}
    check.disabled=false;check.textContent='Проверить подписку'};
  d.querySelector('.x').onclick=()=>d.close();d.onclose=()=>d.remove();
  paint();document.body.append(d);d.showModal();d.scrollTop=0;
}
function freeMark(){if(!$('freeprice'))return;const u=freeUsed(),t=u?'⏳ '+clock(freeLeft()):'';
  $('freeprice').textContent=u?t:'Бесплатно';$('nav-cases')?.classList.toggle('dot',!u);
  const o=$('freeopen');if(o){o.disabled=u||busy;o.textContent=u?t:subbed()||pr.freeTicket?'Открыть бесплатно':'Получить'}}
setInterval(freeMark,1000);
$('reeld').oncancel=e=>e.preventDefault();
const PICS={"Бесплатный": "data:image/webp;base64,…", "Мини": "data:image/webp;base64,…", "Стартовый": "data:image/webp;base64,…", "Сладкий": "data:image/webp;base64,…", "Новогодний": "data:image/webp;base64,…", "Золотой": "data:image/webp;base64,…", "Королевский": "data:image/webp;base64,…", "Легенда": "data:image/webp;base64,…", "Удача": "data:image/webp;base64,…", "Санта": "data:image/webp;base64,…", "Снеговик": "data:image/webp;base64,…", "Ёлочный": "data:image/webp;base64,…", "Мешок подарков": "data:image/webp;base64,…", "Мандариновый": "data:image/webp;base64,…", "Снежная ночь": "data:image/webp;base64,…", "Фейерверк": "data:image/webp;base64,…", "Полночь 2027": "data:image/webp;base64,…", "GTA IV": "data:image/webp;base64,…", "Гонки": "data:image/webp;base64,…", "Шутер": "data:image/webp;base64,…", "Фэнтези": "data:image/webp;base64,…", "Космос": "data:image/webp;base64,…", "Пираты": "data:image/webp;base64,…", "Аркада": "data:image/webp;base64,…", "Ниндзя": "data:image/webp;base64,…", "Питомцы": "data:image/webp;base64,…", "Дикий мир": "data:image/webp;base64,…", "Океан": "data:image/webp;base64,…", "Фастфуд": "data:image/webp;base64,…", "Десерты": "data:image/webp;base64,…", "Фрукты": "data:image/webp;base64,…", "Цветы": "data:image/webp;base64,…", "Спорт": "data:image/webp;base64,…", "Музыка": "data:image/webp;base64,…", "Путешествия": "data:image/webp;base64,…", "Техника": "data:image/webp;base64,…", "Автосалон": "data:image/webp;base64,…", "Богач": "data:image/webp;base64,…", "Роскошь": "data:image/webp;base64,…", "Драгоценности": "data:image/webp;base64,…", "Ультра": "data:image/webp;base64,…", "NFT Пепе": "data:image/webp;base64,…", "NFT Коллекция": "data:image/webp;base64,…"};
const crate=(ic,n)=>PICS[n]?`<img class="crate pic" src="${PICS[n]}" alt="${n}">`:`<span class="crate">${ic}</span>`;
CASES.forEach(([ic,name,min,max,col,drops,items])=>{
  col=rar(max/5);
  const pool=drops?drops.map(d=>d[0]):items||BASE.filter(i=>i[2]>=min&&i[2]<=max).sort((a,b)=>a[2]-b[2]);
  const big=Math.max(1,Math.floor(pool.length*.4)),weight=i=>{if(drops)return drops[pool.indexOf(i)][1];const k=pool.indexOf(i);return k>=pool.length-big?5/big:95/(pool.length-big)},oldSum=drops?0:pool.reduce((a,i)=>a+weight(i),0),oldEV=drops?0:pool.reduce((a,i)=>a+i[2]*weight(i),0)/oldSum,price=drops?(name==='Бесплатный'?0:5):name==='Легенда'?2988:items?items[0].price:Math.ceil(oldEV*1.053);
  // нерф 30%: цена прежняя, средний возврат 66.5 % цены; призы не дороже x3; максимальный приз 0.9 %
  let chance=drops?drops.map(d=>d[1]):null;
  if(items)chance=[60,30,5,3,1.5,.5];
  if(!drops&&!items){
    for(let k=pool.length-1;k>=0;k--)if(pool[k][2]>price*3)pool.splice(k,1);
    if(name==='Легенда')pool.splice(4);
    const top=pool[pool.length-1][2],target=price*.95*.7,low=pool[0][2];
    const m0=pool.filter(i=>i[2]===top).length;const calc=l=>{const rest=pool.slice(0,-m0).map(i=>Math.exp(-l*(i[2]-low)/price)),t=rest.reduce((a,b)=>a+b,0);return rest.map(w=>.2+(99.1-.2*rest.length)*w/t).concat(Array(m0).fill(.9/m0))};
    let a=-50,b=50;for(let n=0;n<100;n++){const m=(a+b)/2,ev=calc(m).reduce((s,w,k)=>s+w*pool[k][2],0)/100;if(ev>target)a=m;else b=m}
    chance=name==='Легенда'?[45,35,19.1,.9]:calc(b);max=top;
  }
  const weight2=i=>chance[pool.indexOf(i)],sum=chance.reduce((a,b)=>a+b,0);
  const roll=()=>{let r=Math.random()*sum;const k=pool.findIndex(i=>(r-=weight2(i))<0);return pool[k<0?0:k]};
  const open=n=>{
    if(busy||!price&&freeUsed())return;
    if(!price&&!pr.freeTicket&&!subbed()){subWindow();return}
    if(!price){n=1;if(pr.freeTicket)pr.freeTicket--;else pr.freeAt=Date.now();freeMark()}
    if(bal<price*n){if(!$('cv').open)view();$('cv').querySelector('p').textContent='Не хватает Star. Продайте предмет или введите промокод.';return}
    const top=pool.reduce((a,i)=>i[2]>a[2]?i:a);
    const got=Array.from({length:n},window.isVip?.()?()=>top:roll);
    busy=true;bal-=price*n;pr.spent=(pr.spent||0)+price*n;pr.cases=(pr.cases||0)+n;
    got.forEach(it=>{if(it[3])bal+=it[2];else inv.push(GIFTS.indexOf(it));if(it[2]>pr.best)pr.best=it[2];rec(price,it[2],it[2]>price,it);window.treeHit?.({price,prize:it[2],name})});keep();save();
    $('cv').close();const d=$('reeld');d.style.setProperty('--r',col);d.classList.toggle('many',n>1);$('rname').textContent=name+' кейс'+(n>1?' ×'+n:'');$('rbox').innerHTML=crate(ic,name);$('rbox').hidden=n>1;$('rbox').classList.add('shk');
    $('reels').innerHTML=got.map(it=>`<div class="reel"><div class="strip">${Array.from({length:34},(_,k)=>{const x=k===28?it:roll();return `<div style="--r:${rar(x[2])}">${card(x)}</div>`}).join('')}</div></div>`).join('');
    d.showModal();d.scrollTop=0;
    const ms=fast?1200:5000,strips=[...d.querySelectorAll('.strip')];
    strips.forEach((st,k)=>{st.offsetWidth;const x=28*96+45-st.parentNode.clientWidth/2;st.style.transition=`transform ${ms-k*120}ms cubic-bezier(.08,.7,.1,1)`;st.style.transform=`translateX(${-x}px)`});SFX.spin(ms,28*96,96,[.08,.7,.1,1]);
    setTimeout(()=>{strips.forEach(st=>st.children[28].classList.add('hit'));setTimeout(()=>{busy=false;d.close();$('rbox').classList.remove('shk');draw();show();SFX.win(Math.max(...got.map(i=>i[2])),price*n);
      if(n===1)popup(got[0],price?()=>open(1):null);else many(got,()=>open(n))},700)},ms);
  };
  const view=()=>{const d=$('cv');let n=1;d.style.setProperty('--r',col);
    d.innerHTML=`<div class="phead"><button class="x" aria-label="Назад">←</button><b>${name} кейс</b><span></span></div><div class="bigbox">${crate(ic,name)}</div><div class="qty">${[1,2,3,4,5].map(k=>`<button aria-pressed="${k===1}">×${k}</button>`).join('')}</div><button class="cta open">Открыть за ${price} ★</button><p class="m" role="status"></p><div class="drops">${pool.map(i=>`<div style="--r:${rar(i[2])}">${card(i)}</div>`).join('')}</div><details class="odds"><summary>ⓘ Шансы</summary>${pool.map(i=>`<p>${i[1]} <b>${(100*weight2(i)/sum).toFixed(1)} %</b></p>`).join('')}</details>`;
    d.querySelectorAll('.qty button').forEach((b,k,all)=>b.onclick=()=>{n=k+1;all.forEach(x=>x.setAttribute('aria-pressed',x===b));d.querySelector('.open').textContent=`Открыть ${n>1?n+' шт. ':''}за ${price*n} ★`});
    if(!price){d.querySelector('.qty').style.display='none';d.querySelector('.open').id='freeopen';d.querySelector('p').textContent='Один раз в 24 часа';freeMark()}
    d.querySelector('.x').onclick=()=>d.close();d.querySelector('.open').onclick=()=>open(n);d.showModal();d.scrollTop=0};
  const t=document.createElement('button');t.className='case';t.style.setProperty('--r',col);
  t.innerHTML=`<span class="bigbox">${crate(ic,name)}</span><b>${name}</b><small>${pool.length} дропов · до ${max.toLocaleString('ru-RU')} ★</small><span class="price"${price?'':' id="freeprice"'}>${price} ★</span>${price?'':'<em class="freetag">FREE</em>'}`;
  t.onclick=()=>{if(!busy)view()};
  if(SECTIONS[name]){const h=document.createElement('h3');h.className='sth';h.textContent=SECTIONS[name];$('caselist').append(h)}
  $('caselist').append(t);
});
freeMark();
for(let n=0;n<24;n++){const f=document.createElement('i'),r=Math.random;f.className='snow';f.textContent=n%3?'•':'❄';f.style.cssText=`left:${r()*98}vw;font-size:${8+r()*14}px;opacity:${.3+r()*.6};animation-duration:${7+r()*9}s;animation-delay:${-r()*16}s`;document.body.append(f)}
const OPTS=[['sound','🔊 Звук',(()=>{try{return localStorage.getItem('sg_mute')!=='1'}catch(e){return true}})()],['vib','📳 Вибрация',true],['fx','🎉 Конфетти',true],['anim','✨ Анимации',true],['live','🔴 Лента LIVE',true],['snow','❄️ Снег',true],['fast','⚡ Быстрая крутка',false],['note','🔔 Уведомления о бонусах',true]];
let had=false;
const THEMES_UI=[['violet','Фиолетовая','#8b6cff'],['blue','Синяя','#2f9bff'],['green','Зелёная','#22b85a'],['red','Красная','#ff4d6d']];
function theme(){document.body.dataset.theme=pr.theme||'violet';document.querySelectorAll('#themes button').forEach(b=>b.setAttribute('aria-pressed',b.dataset.t===(pr.theme||'violet')))}
function notify(){const has=pr.note&&cbReady()>0;$('nav-bonus').classList.toggle('dot',has||!!(pr.note&&window.evReady?.()));
  if(has&&!had){const t=document.createElement('div');t.className='toast';t.textContent='👑 Доступен кэшбэк! Заберите в «Бонусах»';t.setAttribute('role','status');document.body.append(t);setTimeout(()=>t.remove(),3500)}had=has}
function apply(){const c=document.body.classList;c.toggle('nosnow',!pr.snow);c.toggle('noanim',!pr.anim);c.toggle('nolive',!pr.live);mute=!pr.sound;if(pr.sound&&!pr.vol)pr.vol=2;loud=VOL[pr.vol??2][1];if(master)master.gain.value=loud;if($('vol')){$('vol').value=pr.sound?pr.vol??2:0;$('voltext').textContent=VOL[$('vol').value][0]}sndText();theme();fast=pr.fast;$('fast').setAttribute('aria-pressed',fast);
  OPTS.forEach(([k,l])=>{const b=$('opt-'+k);b.textContent=l+': '+(pr[k]?'вкл':'выкл');b.setAttribute('aria-pressed',pr[k])});notify()}
// звук включён (один раз включается и у тех, кто уже играл)
if(pr.quiet!==3){pr.quiet=3;pr.sound=true;pr.vol=3;keep()}
OPTS.forEach(([k,l,def])=>{pr[k]??=def;const b=document.createElement('button');b.id='opt-'+k;b.style.cssText='width:100%;margin-top:6px';b.onclick=()=>{pr[k]=!pr[k];keep();apply()};$('opts').append(b)});
$('opts').insertAdjacentHTML('beforeend','<p class="m">🎨 Цвет оформления</p><div id="themes"></div>');
THEMES_UI.forEach(([k,l,col])=>{const b=document.createElement('button');b.dataset.t=k;b.title=l;b.setAttribute('aria-label',l);b.style.background=col;b.onclick=()=>{pr.theme=k;keep();theme()};$('themes').append(b)});
$('fast').onclick=()=>{pr.fast=!pr.fast;keep();apply()};
const cash0=cash;cash=()=>{cash0();notify()};
let period=3;
function rec(stake,prize,win,it){(pr.log=pr.log||[]).push([Date.now(),stake,prize,win?1:0,it[0],it[1]]);pr.log=pr.log.slice(-2000);keep()}
function renderStats(){
  const drops=(pr.log||[]).filter(r=>r[2]>0).slice(-12).reverse();
  $('live').innerHTML='<b><i></i>LIVE</b>'+(drops.length?drops.map(r=>`<span style="--r:${rar(r[2])}">${r[4]} ${r[5]} <em>${r[2]} ★</em></span>`).join(''):'<small>Здесь появится то, что вам выпадет</small>');
  const days=[1,7,30,0][period],l=(pr.log||[]).filter(r=>!days||Date.now()-r[0]<days*864e5),n=l.length,w=l.filter(r=>r[3]);
  const best=w.reduce((a,r)=>!a||r[2]>a[2]?r:a,null),sum=l.reduce((a,r)=>a+r[1],0),num=v=>v.toLocaleString('ru-RU');
  $('stats').innerHTML=`<div class="card win1">${best?`<span class="ic art" style="--r:${rar(best[2])}">${best[4]}</span><div><small>Лучший выигрыш</small><b>${num(best[2])} ★</b><em>${best[1]?'×'+(best[2]/best[1]).toLocaleString('ru-RU',{maximumFractionDigits:2}):'бесплатно'}</em> <small>${best[5]}</small></div>`:'<div><small>Лучший выигрыш</small><b>—</b><small>За это время выигрышей нет</small></div>'}</div>
  <div class="tiles"><div class="card"><small>Оборот</small><b>${num(sum)} ★</b></div><div class="card"><small>Игр сыграно</small><b>${num(n)}</b></div><div class="card"><small>Выигрышей</small><b>${num(w.length)}</b><small>${n?Math.round(w.length/n*100):0} % раундов</small></div></div>`;
}
['День','Неделя','Месяц','Всё время'].forEach((t,i)=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>{period=i;[...$('period').children].forEach((x,k)=>x.setAttribute('aria-pressed',k===i));renderStats()};b.setAttribute('aria-pressed',i===period);$('period').append(b)});
let cur='home',back=[];const go0=go;
go=(id,isBack)=>{if(!isBack&&id!==cur)back.push(cur);cur=id;go0(id);$('nb').hidden=id==='home'};
$('nb').onclick=()=>go(back.pop()||'home',true);
const logo=document.querySelector('h2');logo.onclick=()=>go('game');logo.onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();go('game')}};
$('inv').closest('.lists').before($('snd').parentNode);
if(pr.wipe!==5){pr.wipe=5;pr.lost=0;keep()}
let cust=-1;
$('want').oninput=()=>{const n=Math.round(+$('want').value*(CUR[pr.cur]||1));if(busy||!(n>0)||n>1000000)return;if(cust<0)cust=GIFTS.length;GIFTS[cust]=['⭐',n+' Star',n,'star'];tar=cust;draw()};
// тестовые аккаунты: всегда выигрывают и имеют не меньше 1 000 000 Star
const VIP=[];
window.isVip=()=>VIP.includes(gameId());
window.vipFill=()=>{if(window.isVip()&&bal<1000000){bal=1000000;save()}};
draw();show();go('home');apply();

// ЁЛКА: 30 дней, один шар на гирлянде = один день. Старт с Нового года
const T_START=new Date(2027,0,1).getTime(),T_PRIZE=5000;
// задание каждого дня: [что считаем, сколько]. 'case:Название' = открыть этот кейс
const T_DAYS=[['case:Техника',1],['up',15],['win',5],['cases',5],['case:Космос',2],['risk',2],['spent',1000],['row',3],['case:Санта',5],['win',10],
 ['up',30],['case:Фэнтези',3],['risk',4],['big',2],['cases',20],['ultra',1],['spent',3000],['case:Гонки',10],['row',4],['win',15],
 ['case:Полночь 2027',2],['up',50],['risk',7],['big',5],['ultra',2],['spent',8000],['case:Автосалон',3],['row',5],['ultra',3],['case:Ультра',5]];
const T_NAMES={up:'Сыграть апгрейды (ставка от 10 ★)',win:'Победы с шансом до 50 %',risk:'Победы с шансом до 25 %',ultra:'Победы с шансом до 10 %',row:'Победы подряд',cases:'Открыть платные кейсы',spent:'Потратить Star на кейсы',big:'Дропы от 500 ★ из платных кейсов'};
const taskName=k=>k.startsWith('case:')?`Открыть кейс «${k.slice(5)}»`:T_NAMES[k];
function tree(){if(pr.tree?.id!=='tree30')pr.tree={id:'tree30',d:T_DAYS.map(()=>0),got:false,run:0};return pr.tree}
const dayNow=()=>Math.floor((Date.now()-T_START)/864e5);
const dayDone=i=>tree().d[i]>=T_DAYS[i][1];
const allDone=()=>T_DAYS.every((_,i)=>dayDone(i));
window.treeReady=window.evReady=()=>allDone()&&!tree().got;
let held=0;
window.treeStart=()=>{held=tree().run;tree().run=0;keep()};
window.treeHit=h=>{const t=tree();
  if(h.up)t.run=h.win&&h.c<=.5?held+1:0;
  T_DAYS.forEach(([k],i)=>{if(!window.isVip()&&i!==dayNow())return;
    let n=0;
    if(h.up){const ok=h.total>=10&&h.win;
      if(k==='up'&&h.total>=10||k==='win'&&ok&&h.c<=.5||k==='risk'&&ok&&h.c<=.25||k==='ultra'&&ok&&h.c<=.1)n=1;
      if(k==='row'&&h.total>=10)t.d[i]=Math.max(t.d[i],t.run)}
    else if(k==='case:'+h.name)n=1;
    else if(h.price>0){if(k==='cases')n=1;if(k==='spent')n=h.price;if(k==='big'&&h.prize>=500)n=1}
    t.d[i]+=n});
  keep();treeDraw()};

// ёлка по контуру из наброска, гирлянда идёт снизу вверх
const Y=v=>Math.round(v*1.3);
const ROWS=[[1610,[1090,930,770,610,450]],[1495,[330,490,650,810,970]],[1375,[870,730,590]],[1170,[460,640,820,1000]],[1040,[1010,850,690,530]],[890,[630,790]],[750,[900,720,540]],[620,[650,820]],[500,[690]],[370,[690]]];
const SPOTS=ROWS.flatMap(([y,xs])=>xs.map((x,i)=>[x,Y(y)+(i%2?14:-14)]));
const wire=SPOTS.map(([x,y],i)=>i?`Q${(x+SPOTS[i-1][0])/2} ${(y+SPOTS[i-1][1])/2+45} ${x} ${y}`:`M${x} ${y}`).join('');
const P=(x,y)=>x+' '+Y(y);
let seed=11;const rnd=()=>(seed=seed*16807%2147483647)/2147483647;
function firPhoto(){
  const c=document.createElement('canvas');c.width=750;c.height=1250;const g=c.getContext('2d');g.scale(.5,.5);g.lineCap='round';
  const CX=712,TOP=215,BASE=2170,half=y=>690*Math.pow((y-TOP)/(BASE-TOP),.92);
  const line=(x1,y1,x2,y2,col,w)=>{g.strokeStyle=col;g.lineWidth=w;g.beginPath();g.moveTo(x1,y1);g.lineTo(x2,y2);g.stroke()};
  const shade=g.createRadialGradient(CX,2250,40,CX,2250,640);shade.addColorStop(0,'#000c');shade.addColorStop(1,'#0000');
  g.fillStyle=shade;g.save();g.translate(0,2250*.82);g.scale(1,.18);g.fillRect(0,1700,1500,1100);g.restore();
  const bark=g.createLinearGradient(CX-55,0,CX+55,0);bark.addColorStop(0,'#1d1009');bark.addColorStop(.45,'#5b3a22');bark.addColorStop(1,'#170c06');
  g.fillStyle=bark;g.fillRect(CX-48,1900,96,360);
  for(let i=0;i<500;i++){const x=CX-46+rnd()*92,y=1900+rnd()*350;line(x,y,x+rnd()*4-2,y+10+rnd()*34,rnd()<.5?'#120904aa':'#8a654488',2+rnd()*3)}
  // веточка с иголками
  const sprig=(x,y,ang,len,light,needle)=>{
    const ex=x+Math.cos(ang)*len,ey=y+Math.sin(ang)*len,mx=(x+ex)/2,my=(y+ey)/2-len*.08;
    line(x,y,ex,ey,`hsl(28 35% ${8+light*10}%)`,3);
    for(let t=0;t<1;t+=4.2/len){const u=1-t,px=u*u*x+2*u*t*mx+t*t*ex,py=u*u*y+2*u*t*my+t*t*ey;
      for(const side of [-1,1]){const a=ang+side*(.55+rnd()*.55),l=needle*(.6+rnd()*.6)*(1-t*.35);
        line(px,py,px+Math.cos(a)*l,py+Math.sin(a)*l+rnd()*7,`hsl(${138+rnd()*30} ${28+rnd()*24}% ${5+light*24+rnd()*11}%)`,1.7+rnd()*1.3)}}};
  // плотная тёмная сердцевина, чтобы не было дыр
  for(let i=0;i<1500;i++){const y=TOP+90+Math.sqrt(rnd())*(BASE-TOP-170),x=CX+(rnd()*2-1)*half(y)*.72;sprig(x,y,(x<CX?Math.PI:0)+(rnd()-.5)*1.8+(x<CX?-.4:.4),45+rnd()*70,.04+rnd()*.12,30)}
  // ветки ярусами: задние темнее, передние светлее
  const branches=[];
  for(let y=TOP+60;y<BASE;y+=29)for(let k=0,n=4+Math.round(half(y)/55);k<n;k++){const a=(k+rnd())/n*Math.PI*2;branches.push({y:y+rnd()*34-17,a,z:Math.cos(a)})}
  branches.sort((p,q)=>p.z-q.z);
  for(const b of branches){
    const h=half(b.y)*(.82+rnd()*.28),side=Math.sin(b.a),light=Math.max(0,.3+b.z*.42-side*.22+rnd()*.2),
      ex=CX+side*h,ey=b.y+38+b.z*26,sx=CX+side*h*.12,sy=b.y-45,n=Math.max(3,Math.round(h/62));
    for(let j=1;j<=n;j++){const t=j/n,px=sx+(ex-sx)*t,py=sy+(ey-sy)*t+Math.sin(t*Math.PI)*24-(t>.85?12:0),
        dir=Math.atan2(ey-sy,ex-sx||1),L=Math.min(112,28+h*.14)*(1.2-t*.45);
      for(const d of [-.85,.85,rnd()-.5])sprig(px,py,dir+d+(rnd()-.5)*.35,L*(.65+rnd()*.6),light*(.7+t*.45),18+rnd()*13)}
  }
  sprig(CX,TOP+170,-Math.PI/2,190,.5,28);
  // тёплые огоньки в глубине веток
  g.globalCompositeOperation='lighter';
  for(let i=0;i<170;i++){const y=TOP+120+Math.sqrt(rnd())*(BASE-TOP-200),x=CX+(rnd()*2-1)*half(y)*.82,r=7+rnd()*16,gl=g.createRadialGradient(x,y,0,x,y,r);
    gl.addColorStop(0,'#fff1c4cc');gl.addColorStop(.3,'#ffb34766');gl.addColorStop(1,'#ff900000');g.fillStyle=gl;g.fillRect(x-r,y-r,r*2,r*2)}
  return c.toDataURL('image/png');
}
const BULBS=['#8b6cff','#c4b0ff','#a855f7','#6d5ae0','#e0c8ff'];
const lights=SPOTS.slice(1).flatMap(([x,y],i)=>{const [px,py]=SPOTS[i],cx=(x+px)/2,cy=(y+py)/2+45;return [.25,.5,.75].map(t=>{const u=1-t;return [u*u*px+2*u*t*cx+t*t*x,u*u*py+2*u*t*cy+t*t*y]})})
  .map(([x,y],i)=>`<g class="lamp" style="animation-delay:${(i%5)*.3}s"><circle cx="${x|0}" cy="${y|0}" r="30" fill="url(#halo)"/><ellipse cx="${x|0}" cy="${(y|0)+4}" rx="7" ry="11" fill="#fff6d5"/></g>`).join('');
const bauble=(i,x,y)=>`<g class="toy" data-i="${i}" role="button" tabindex="0" aria-label="День ${i+1}" style="--c:${BULBS[i%5]}">
<ellipse cx="${x+10}" cy="${y+16}" rx="58" ry="58" fill="url(#cast)"/>
<path d="M${x} ${y-68}C${x-20} ${y-92} ${x+20} ${y-100} ${x+2} ${y-112}" fill="none" stroke="#d9c27a" stroke-width="4"/>
<rect x="${x-15}" y="${y-70}" width="30" height="20" rx="4" fill="url(#gold)"/><path d="M${x-8} ${y-68}v17M${x} ${y-68}v17M${x+8} ${y-68}v17" stroke="#7a5a12" stroke-width="2"/>
<circle class="ball" cx="${x}" cy="${y}" r="55" fill="url(#b${i%5})"/>
<ellipse cx="${x}" cy="${y+38}" rx="34" ry="11" fill="#fff" opacity=".16"/>
<ellipse cx="${x-20}" cy="${y-27}" rx="17" ry="9" transform="rotate(-38 ${x-20} ${y-27})" fill="#fff" opacity=".7"/><circle cx="${x-31}" cy="${y-9}" r="4" fill="#fff" opacity=".8"/>
<text x="${x}" y="${y+16}">${i+1}</text>
<g class="ok"><circle cx="${x+40}" cy="${y+36}" r="31" fill="#17c964" stroke="#fff" stroke-width="7"/><path d="M${x+26} ${y+36}l10 11 19-21" fill="none" stroke="#fff" stroke-width="9" stroke-linecap="round" stroke-linejoin="round"/></g></g>`;
$('tree').innerHTML=`<b class="evt">Новогодняя ёлка</b><p class="m" id="trtime"></p>
<svg viewBox="0 20 1500 2500" aria-label="Ёлка с гирляндой: 30 дней заданий">
<defs><linearGradient id="gold" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#8a6510"/><stop offset=".4" stop-color="#fff0b0"/><stop offset="1" stop-color="#8a6510"/></linearGradient>
<radialGradient id="halo"><stop offset="0" stop-color="#ffdf8a" stop-opacity=".95"/><stop offset=".35" stop-color="#ffb02e" stop-opacity=".45"/><stop offset="1" stop-color="#ffb02e" stop-opacity="0"/></radialGradient>
<radialGradient id="cast"><stop offset=".6" stop-color="#000" stop-opacity=".55"/><stop offset="1" stop-color="#000" stop-opacity="0"/></radialGradient>
${[['#c4b0ff','#6d4ae0','#1c0d52'],['#f0e8ff','#a78bfa','#3b2480'],['#ffffff','#c4bde8','#453d70'],['#a99cff','#4b3bb5','#120a40'],['#e5b8ff','#8b3fc4','#2c0a47']].map((c,i)=>`<radialGradient id="b${i}" cx=".38" cy=".32" r=".72"><stop offset="0" stop-color="${c[0]}"/><stop offset=".45" stop-color="${c[1]}"/><stop offset="1" stop-color="${c[2]}"/></radialGradient>`).join('')}</defs>
<image id="fir" x="0" y="0" width="1500" height="2500"/>
<path d="${wire}" fill="none" stroke="#0b1a12" stroke-width="5" opacity=".8"/>${lights}
<path id="trstar" transform="translate(32 30)" d="M680 45l42 90 98 12-72 68 20 97-88-48-88 48 20-97-72-68 98-12z"/>
${SPOTS.map(([x,y],i)=>bauble(i,x,y)).join('')}
</svg>
<p class="m">Нажмите на шарик, чтобы открыть задание</p><p><b id="trsum"></b></p><button id="trget" class="cta"></button>`;
document.body.insertAdjacentHTML('beforeend','<dialog id="toyd"></dialog>');
const stateOf=i=>dayDone(i)?'done':window.isVip()||i===dayNow()?'now':i<dayNow()?'miss':'lock';
let shown=null;
function toyDraw(){
  if(shown===null)return;const [,goal]=T_DAYS[shown],n=Math.min(goal,tree().d[shown]),st=stateOf(shown);
  $('toybar').style.width=n/goal*100+'%';$('toyn').textContent='Прогресс: '+n+' / '+goal;
  $('toymark').hidden=st!=='done';$('toyball').hidden=st==='done';
  $('toyst').textContent={done:'Задание выполнено!',now:'Задание активно',miss:'❌ День прошёл',lock:'🔒 Откроется в свой день'}[st];
  $('toygo').hidden=st!=='now';
}
function toyOpen(i){
  if(i<0||i>=T_DAYS.length||i!==dayNow())return;shown=i;const d=$('toyd'),k=T_DAYS[i][0],goal=T_DAYS[i][1];
  d.innerHTML=`<div class="phead"><button class="x" aria-label="Назад">←</button><b>День ${i+1}</b><span></span></div>
  <div id="toyball" style="--c:${BULBS[i%5]}">${i+1}</div><div id="toymark">✓</div>
  <p class="m">Ваше задание:</p><h3>${taskName(k)}${goal>1?' — '+goal.toLocaleString('ru-RU'):''}</h3>
  <div class="xp"><i id="toybar"></i></div><p><b id="toyn"></b></p><p id="toyst"></p><button id="toygo" class="cta">Выполнить ›</button>`;
  d.querySelector('.x').onclick=()=>d.close();d.onclose=()=>shown=null;
  $('toygo').onclick=()=>{d.close();
    if(['up','win','risk','ultra','row'].includes(k))return go('game');
    go('cases');if(k.startsWith('case:'))[...document.querySelectorAll('.case')].find(c=>c.querySelector('b').textContent===k.slice(5))?.click()};
  toyDraw();d.showModal();
}
document.querySelectorAll('.toy').forEach(g=>{g.onclick=()=>toyOpen(+g.dataset.i);g.onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();toyOpen(+g.dataset.i)}}});
$('trget').onclick=()=>{if(busy||!window.treeReady())return;tree().got=true;bal+=T_PRIZE;keep();save();draw();treeDraw();notify();SFX.win(T_PRIZE);popup(['🌟',T_PRIZE+' Star',T_PRIZE,'star'])};
function treeDraw(){
  const now=Date.now(),vip=window.isVip(),d=dayNow(),before=now<T_START,over=d>=T_DAYS.length;
  const left=ms=>(ms>=864e5?Math.floor(ms/864e5)+'д ':'')+clock(ms%864e5);
  $('trtime').textContent=before?(vip?'Для вас всё уже открыто · старт через ':'Начнётся с Новым годом · через ')+left(T_START-now):over?'Испытание завершено':`День ${d+1} из 30 · до конца дня ${left(T_START+(d+1)*864e5-now)}`;
  document.querySelectorAll('.toy').forEach(g=>{const st=stateOf(+g.dataset.i);for(const c of ['done','now','miss','lock'])g.classList.toggle(c,c===st)});
  $('trstar').classList.toggle('lit',allDone());
  $('trsum').textContent='Выполнено '+T_DAYS.filter((_,i)=>dayDone(i)).length+' из 30';
  $('trget').disabled=busy||!window.treeReady();
  $('trget').textContent=tree().got?'Приз получен ✓':'⭐ Забрать '+T_PRIZE.toLocaleString('ru-RU')+' Star';
  toyDraw();
}
const cash1=cash;cash=()=>{cash1();treeDraw()};
setInterval(treeDraw,1000);treeDraw();

// анимация при открытии вкладки
const go1=go;
go=(id,isBack)=>{go1(id,isBack);if(id==='bonus'&&!$('fir').hasAttribute('href'))$('fir').setAttribute('href',firPhoto());const el=$(id);el.classList.remove('tabin');el.offsetWidth;el.classList.add('tabin')};

// СОХРАНЕНИЕ В ОБЛАКЕ TELEGRAM: прогресс не пропадает после выхода
const cloud=tg?.initData&&tg.isVersionAtLeast?.('6.9')?tg.CloudStorage:null;
let cloudReady=false,dirty=false,timer,slot='a';
const ask=(m,...a)=>new Promise((ok,no)=>cloud[m](...a,(e,v)=>e?no(e):ok(v)));
async function push(){
  clearTimeout(timer);if(!cloudReady)return;
  dirty=false;pr.t=Date.now();try{localStorage.setItem('sg_profile',JSON.stringify(pr))}catch(e){}
  const p={...pr,log:(pr.log||[]).slice(-300)};if(p.ava.startsWith('data:'))delete p.ava;
  const text=JSON.stringify({g:window.snap||{bal,inv:invs.g,hist},p}),n=Math.ceil(text.length/4000),to=slot==='a'?'b':'a';
  try{
    for(let k=0;k<n;k++)await ask('setItem',`sg_${to}${k}`,text.slice(k*4000,(k+1)*4000));
    await ask('setItem','sg_meta',JSON.stringify({s:to,n,t:pr.t}));slot=to;
  }catch(e){dirty=true}
}
let queue=Promise.resolve();
const flush=()=>queue=queue.then(push);
window.sync=()=>{dirty=true;clearTimeout(timer);timer=setTimeout(flush,700)};
async function pull(){
  try{
    const meta=JSON.parse(await ask('getItem','sg_meta')||'null');
    if(meta){
      slot=meta.s;
      if(meta.t>startT){
        const keys=Array.from({length:meta.n},(_,k)=>`sg_${meta.s}${k}`),v=await ask('getItems',keys),d=JSON.parse(keys.map(k=>v[k]).join(''));
        while(busy)await new Promise(r=>setTimeout(r,500));
        bal=d.g.bal;inv=invs.g=d.g.inv.filter(i=>GIFTS[i]);hist=d.g.hist||[];sel=[];window.snap=d.g;delete pr.ev;delete pr.tree;Object.assign(pr,d.p);
        try{localStorage.setItem('upnova5',JSON.stringify(d.g));localStorage.setItem('sg_profile',JSON.stringify(pr))}catch(e){}
        draw();show();apply();freeMark();cash();
      }
    }
    cloudReady=true;if(!meta||meta.t<=startT)flush();
  }catch(e){setTimeout(pull,5000)}
}
if(cloud)pull();
addEventListener('visibilitychange',()=>{if(document.hidden&&dirty)flush()});

// ЯЗЫКИ: [русский, English, українська, қазақша, 中文]
const TR=`До следующего ранга|To next rank|До наступного рангу|Келесі дәрежеге дейін|距下一段位
Максимальный ранг|Highest rank|Найвищий ранг|Ең жоғары дәреже|最高段位
Очки ранга: 1 за каждую крутку или открытый кейс|Rank points: 1 per spin or opened case|Очки рангу: 1 за кожну прокрутку або відкритий кейс|Дәреже ұпайы: әр айналдыру не ашылған кейс үшін 1|段位积分：每次转动或开盒得1分
Докинуть до шанса|Add up to chance|Докинути до шансу|Мүмкіндікке дейін қосу|补到指定几率
Подарки уже дают больший шанс|Your gifts already give a higher chance|Подарунки вже дають більший шанс|Сыйлықтардың өзі жоғарырақ мүмкіндік береді|礼物本身的几率已更高
Не хватает Star для этого шанса|Not enough Star for this chance|Не вистачає Star для цього шансу|Бұл мүмкіндікке Star жетпейді|Star 不足以达到该几率
Цель слишком дешёвая для этого шанса|The target is too cheap for this chance|Ціль занадто дешева для цього шансу|Бұл мүмкіндік үшін мақсат тым арзан|目标价格太低，无法设置该几率
Сотрудничество / Партнёрство|Cooperation / Partnership|Співпраця / Партнерство|Ынтымақтастық / Серіктестік|商务合作 / 伙伴关系
Реклама и совместные проекты|Ads and joint projects|Реклама та спільні проєкти|Жарнама және бірлескен жобалар|广告与联合项目
Заходи каждый день и забирай подарок. Пропустил день — всё начинается с 1-го дня|Come back every day and claim a gift. Miss a day and it starts again from day 1|Заходь щодня та забирай подарунок. Пропустив день — все починається з 1-го дня|Күн сайын кіріп, сыйлық ал. Бір күн өткізсең, бәрі 1-күннен басталады|每天登录领取礼物。漏掉一天则从第1天重新开始
Дни с 1 по 30|Days 1 to 30|Дні з 1 по 30|1–30 күндер|第1至30天
Дни 1–20: по 1 Star. Дни 21–25: по 7 Star. Дни 26–29: Мишка. День 30: 50 Star.|Days 1–20: 1 Star each. Days 21–25: 7 Star each. Days 26–29: Bear. Day 30: 50 Star.|Дні 1–20: по 1 Star. Дні 21–25: по 7 Star. Дні 26–29: Ведмедик. День 30: 50 Star.|1–20 күн: 1 Star. 21–25 күн: 7 Star. 26–29 күн: Аю. 30-күн: 50 Star.|第1–20天：每天1 Star。第21–25天：每天7 Star。第26–29天：小熊。第30天：50 Star。
Инвентарь|Inventory|Інвентар|Инвентарь|物品栏
Апгрейдер|Upgrader|Апгрейдер|Апгрейдер|升级器
Итого|Total|Разом|Барлығы|总计
Профиль|Profile|Профіль|Профиль|个人
Игра|Game|Гра|Ойын|游戏
Кейсы|Cases|Кейси|Кейстер|盲盒
Бонусы|Bonuses|Бонуси|Бонустар|奖励
Настройки|Settings|Налаштування|Баптаулар|设置
Звук, эффекты, цвет|Sound, effects, colour|Звук, ефекти, колір|Дыбыс, эффектілер, түс|声音、特效、颜色
Открыть бесплатно|Open for free|Відкрити безкоштовно|Тегін ашу|免费打开
Открыть за|Open for|Відкрити за|Ашу бағасы|打开价格
Открыть|Open|Відкрити|Ашу|打开
Поддержка|Support|Підтримка|Қолдау|客服
Написать в поддержку|Contact support|Написати в підтримку|Қолдауға жазу|联系客服
Назад в профиль|Back to profile|Назад у профіль|Профильге оралу|返回个人页
Назад|Back|Назад|Артқа|返回
Изменить ник и аватарку|Edit profile|Змінити профіль|Профильді өзгерту|编辑资料
Мой профиль|My profile|Мій профіль|Менің профилім|我的资料
Загрузить фото|Upload photo|Завантажити фото|Фото жүктеу|上传照片
Готово|Done|Готово|Дайын|完成
В сети|Online|У мережі|Желіде|在线
онлайн|online|онлайн|онлайн|在线
Промокод|Promo code|Промокод|Промокод|优惠码
Введите промокод и получите бонус!|Enter a code and get a bonus!|Введіть промокод і отримайте бонус!|Кодты енгізіп, бонус алыңыз!|输入优惠码领取奖励！
Ваш код|Your code|Ваш код|Кодыңыз|你的代码
Активировать|Apply|Ввести|Қосу|激活
Такого промокода нет|No such code|Такого промокоду немає|Мұндай код жоқ|代码不存在
Этот промокод уже использован|This code was already used|Цей промокод уже використано|Бұл код қолданылған|代码已使用
Друзья|Friends|Друзі|Достар|好友
Приглашайте друзей играть!|Invite friends to play!|Запрошуйте друзів грати!|Достарды ойынға шақырыңыз!|邀请好友一起玩！
Пригласить|Invite|Запросити|Шақыру|邀请
Моя статистика|My statistics|Моя статистика|Менің статистикам|我的统计
День|Day|День|Күн|天
Неделя|Week|Тиждень|Апта|周
Месяц|Month|Місяць|Ай|月
Всё время|All|Увесь час|Бәрі|全部
Улучшить|Upgrade|Покращити|Жақсарту|升级
шанс|chance|шанс|мүмкіндік|几率
Ставка|Bet|Ставка|Бәс|投注
Мои предметы|My items|Мої предмети|Менің заттарым|我的物品
Выберите цель дороже|Pick a pricier target|Оберіть дорожчу ціль|Қымбатырақ мақсат таңдаңыз|请选择更贵的目标
Выберите цель|Pick a target|Оберіть ціль|Мақсат таңдаңыз|选择目标
Выберите ставку|Pick a bet|Оберіть ставку|Бәс таңдаңыз|请选择投注
Пока пусто|Empty for now|Поки порожньо|Әзірге бос|暂无内容
Поиск|Search|Пошук|Іздеу|搜索
Дорогие|Expensive|Дорогі|Қымбаттар|高价
Дешёвые|Cheap|Дешеві|Арзандар|低价
Мини|Mini|Міні|Мини|迷你
Войдите через Telegram|Log in with Telegram|Увійдіть через Telegram|Telegram арқылы кіріңіз|请通过 Telegram 登录
Откройте игру через нашего бота|Open the game through our bot|Відкрийте гру через нашого бота|Ойынды біздің бот арқылы ашыңыз|请通过我们的机器人打开游戏
Открыть бота|Open the bot|Відкрити бота|Ботты ашу|打开机器人
Звук|Sound|Звук|Дыбыс|声音
Без звука|Muted|Без звуку|Дыбыссыз|静音
Громкость|Volume|Гучність|Дыбыс деңгейі|音量
Тихо|Quiet|Тихо|Ақырын|小声
Средне|Medium|Середньо|Орташа|中等
Суперрргромко|Super loud|Суперрргучно|Өте қатты|超大声
Громко|Loud|Гучно|Қатты|大声
Быстрая крутка|Fast spin|Швидкий спін|Жылдам спин|快速旋转
Быстро|Fast|Швидко|Жылдам|快速
Вибрация|Vibration|Вібрація|Діріл|振动
Конфетти|Confetti|Конфеті|Конфетти|彩纸
Анимации|Animations|Анімації|Анимациялар|动画
Лента LIVE|LIVE feed|Стрічка LIVE|LIVE таспасы|LIVE 动态
Снег|Snow|Сніг|Қар|雪花
Уведомления о бонусах|Alerts|Сповіщення|Хабарлама|提醒
вкл|on|увімк|қосулы|开
выкл|off|вимк|өшірулі|关
Цвет оформления|Theme colour|Колір оформлення|Безендіру түсі|主题颜色
Кэшбэк|Cashback|Кешбек|Кэшбэк|返现
Нет кэшбэка|No cashback|Немає кешбеку|Кэшбэк жоқ|暂无返现
Забрать|Claim|Забрати|Алу|领取
Правила|Rules|Правила|Ережелер|规则
Конфиденциальность|Privacy|Конфіденційність|Құпиялылық|隐私
Честная игра|Fair play|Чесна гра|Әділ ойын|公平游戏
Версия|Version|Версія|Нұсқа|版本
Это бесплатная игра. Star и подарки игровые: их нельзя купить, продать за деньги или вывести. Каждый промокод действует один раз. Накручивать баланс и изменять игру нельзя.|This is a free game. Stars and gifts are virtual: they cannot be bought, sold for money or withdrawn. Each code works once. Cheating or modifying the game is not allowed.|Це безкоштовна гра. Star і подарунки ігрові: їх не можна купити, продати за гроші чи вивести. Кожен промокод діє один раз. Накручувати баланс і змінювати гру не можна.|Бұл тегін ойын. Star мен сыйлықтар ойынға ғана арналған: оларды сатып алуға, ақшаға сатуға немесе шығаруға болмайды. Әр код бір рет жарайды. Балансты қолдан көбейтуге және ойынды өзгертуге болмайды.|这是免费游戏。Star 和礼物仅为游戏道具，不能购买、兑换现金或提现。每个优惠码只能用一次。禁止刷余额或修改游戏。
Ник, аватарка, прогресс и статистика хранятся на вашем устройстве и, если игра открыта в Telegram, в облаке Telegram (фото туда не отправляется). Имя и ID из Telegram используются для профиля. Игра не отправляет их на свой сервер.|Your name, avatar, progress and statistics are stored on your device and, inside Telegram, in Telegram cloud (photos are not sent there). Your Telegram name and ID are used for the profile. The game does not send them to its own server.|Нік, аватарка, прогрес і статистика зберігаються на вашому пристрої та, якщо гру відкрито в Telegram, у хмарі Telegram (фото туди не надсилається). Ім’я та ID з Telegram використовуються для профілю. Гра не надсилає їх на свій сервер.|Ник, аватар, прогресс пен статистика құрылғыңызда, ал ойын Telegram ішінде ашылса, Telegram бұлтында да сақталады (фото жіберілмейді). Telegram аты мен ID профиль үшін қолданылады. Ойын оларды өз серверіне жібермейді.|昵称、头像、进度和统计保存在你的设备上；在 Telegram 中打开时也保存在 Telegram 云端（不上传照片）。Telegram 名称和 ID 用于个人资料，游戏不会将其发送到自己的服务器。
В апгрейде шанс равен ставке, делённой на цену цели, но не выше 85 %. В кейсах шанс каждого приза показан до открытия. В платных кейсах средний возврат не больше 95 % их цены, то есть со временем баланс уменьшается.|In upgrades the chance equals your bet divided by the target price, up to 85%. Case odds are shown before opening. Paid cases return at most 95% of their price on average, so over time your balance goes down.|В апгрейді шанс дорівнює ставці, поділеній на ціну цілі, але не вище 85 %. У кейсах шанс кожного призу показано до відкриття. У платних кейсах середнє повернення не більше 95 % їхньої ціни, тобто з часом баланс зменшується.|Жақсартуда мүмкіндік бәсті мақсат бағасына бөлгенге тең, бірақ 85 %-дан аспайды. Кейстерде әр жүлденің мүмкіндігі ашқанға дейін көрсетіледі. Ақылы кейстердің орташа қайтарымы бағасының 95 %-ынан аспайды, сондықтан уақыт өте баланс азаяды.|升级几率等于投注除以目标价格，最高 85%。盲盒中每件奖品的几率在打开前公布。付费盲盒平均返还不超过价格的 95%，因此长期来看余额会减少。`.split('\n').map(l=>l.split('|'));
const LANGS=['Русский','English','Українська','Қазақша','中文'];
const esc=x=>x.replace(/[.*+?^${}()|[\]\\]/g,'\\$&');
const RX=[...TR].sort((a,b)=>b[0].length-a[0].length).map(r=>[new RegExp('(^|[^А-Яа-яЁё])'+esc(r[0])+'(?![А-Яа-яЁё])','g'),r]);
let conv=s=>s;
const tr=s=>{const i=pr.lang||0;if(!i||!/[А-Яа-яЁё]/.test(s))return s;const done=[];
  for(const [rx,r] of RX)s=s.replace(rx,(m,p)=>p+'\u0001'+(done.push(r[i])-1)+'\u0001');
  return s.replace(/\u0001(\d+)\u0001/g,(m,n)=>done[n])};
function trNode(n){if(n.parentElement?.closest('script,style,#name,#langs,#docsd'))return;if(n.nodeValue!==n._out)n._ru=n.nodeValue;n._out=conv(tr(n._ru),n.parentElement);if(n.nodeValue!==n._out)n.nodeValue=n._out}
function walk(el){if(el.nodeType===3)return trNode(el);const w=document.createTreeWalker(el,NodeFilter.SHOW_TEXT);let n;while((n=w.nextNode()))trNode(n)}
function setLang(){walk(document.body);document.documentElement.lang=['ru','en','uk','kk','zh'][pr.lang||0];
  document.querySelectorAll('input[placeholder]').forEach(e=>{e._ph??=e.placeholder;e.placeholder=tr(e._ph)});
  document.querySelectorAll('#langs button').forEach((b,i)=>b.setAttribute('aria-pressed',i===(pr.lang||0)))}
$('opts').insertAdjacentHTML('afterbegin','<p class="m">🌐 Language</p><div id="langs" style="display:flex;flex-wrap:wrap;gap:6px;margin-bottom:8px"></div>');
LANGS.forEach((l,i)=>{const b=document.createElement('button');b.textContent=l;b.onclick=()=>{pr.lang=i;keep();setLang()};$('langs').append(b)});
new MutationObserver(list=>list.forEach(m=>m.type==='characterData'?trNode(m.target):m.addedNodes.forEach(walk))).observe(document.body,{subtree:true,childList:true,characterData:true});
const apply0=apply;apply=()=>{apply0();setLang()};
setLang();

// 1. онлайн / офлайн
function net(){const on=navigator.onLine;$('online').textContent=on?'● В сети':'○ Офлайн';$('online').classList.toggle('off',!on);if(on&&dirty)flush()}
addEventListener('online',net);addEventListener('offline',net);net();
$('name').parentNode.querySelector('i').parentNode.remove();
// 5. меню цели: кнопки внутри и фильтр по цене
const bar=$('snd').parentNode;$('want').before(bar);
window.range=[0,Infinity];const chips=document.createElement('div');chips.className='chips';chips.id='pchips';
[['Все',0,Infinity],['до 100',0,100],['100–1000',100,1000],['1000+',1000,Infinity]].forEach(([l,a,b],k)=>{const x=document.createElement('button');x.textContent=l;x.setAttribute('aria-pressed',!k);x.onclick=()=>{window.range=[a,b];[...chips.children].forEach(y=>y.setAttribute('aria-pressed',y===x));draw()};chips.append(x)});
$('q').after(chips);
const draw0=draw;draw=()=>{draw0();money()};
$('add').oninput=$('q').oninput=draw;
// валюты: только игровой пересчёт
const CUR={Star:1,'Евро':55,'Доллар':50,'Рубль':.6,'Грам':150};if(!(pr.cur in CUR))pr.cur='Star';
$('rank').insertAdjacentHTML('afterend','<div class="card"><b>💱 Валюта</b><div class="chips" id="curs"></div><p class="big" id="curv"></p><small class="m">Игровой пересчёт баланса. Это не деньги, вывести их нельзя.</small></div>');
function money(){const c=pr.cur||'Star';$('curv').textContent=(bal/CUR[c]).toLocaleString('ru-RU',{maximumFractionDigits:2})+' '+c;[...$('curs').children].forEach(b=>b.setAttribute('aria-pressed',b.textContent===c))}
Object.keys(CUR).forEach(c=>{const b=document.createElement('button');b.textContent=c;b.onclick=()=>{pr.cur=c;keep();money()};$('curs').append(b)});
// 8. привязка аккаунтов
$('rank').insertAdjacentHTML('beforebegin','<div class="card"><b>🔗 Аккаунты</b><p id="tgs"></p><div class="line"><input id="steam" class="grow" placeholder="steamcommunity.com/id/…" aria-label="Ссылка на профиль Steam"><button id="stsave" class="cta">Сохранить</button></div><small class="m" id="stmsg">Только публичная ссылка на профиль Steam, без пароля. Владелец не проверяется.</small></div>');
$('tgs').textContent=user?'Telegram привязан: '+(user.username?'@'+user.username:user.first_name):'Telegram: откройте игру через бота, привязка пройдёт сама';
$('steam').value=pr.steam||'';
$('stsave').onclick=()=>{const v=$('steam').value.trim();if(v&&!/^(https:\/\/)?steamcommunity\.com\/(id|profiles)\/[\w-]+\/?$/.test(v)){$('stmsg').textContent='Это не ссылка на профиль Steam';return}pr.steam=v;keep();$('stmsg').textContent=v?'Ссылка сохранена ✓':'Ссылка удалена'};
// 7. задание сегодняшнего дня
$('tree').insertAdjacentHTML('beforebegin','<div class="card" id="today"></div>');
function today(){const d=dayNow(),el=$('today');if(d<0||d>=T_DAYS.length){el.innerHTML='<span class="crown">🎁</span><b>Задание дня</b><p class="m">'+(d<0?'Первое появится 1 января':'Испытание завершено')+'</p>';return}
const [k,g]=T_DAYS[d],n=Math.min(g,tree().d[d]),h='<span class="crown">🎯</span><b>День '+(d+1)+'</b><p>'+taskName(k)+(g>1?' — '+g:'')+'</p><div class="xp"><i style="width:'+n/g*100+'%"></i></div><small>'+n+' / '+g+(n>=g?' ✓':' · нажмите, чтобы выполнить')+'</small>';
if(el._h!==h){el._h=h;el.innerHTML=h}}
$('today').onclick=()=>toyOpen(dayNow());setInterval(today,1000);today();
draw();setLang();

// валюта в шапке
const cb=document.createElement('button');cb.id='curbtn';document.querySelector('.top').append(cb);
document.body.insertAdjacentHTML('beforeend','<dialog id="curd"><b>💱 Выберите валюту</b><div id="curlist"></div><small class="m">Игровой пересчёт, это не деньги.</small><button id="curx">Закрыть</button></dialog>');
function top1(){const c=pr.cur||'Star';cb.textContent='💱 '+(bal/CUR[c]).toLocaleString('ru-RU',{maximumFractionDigits:2})+' '+c+' ▾';[...$('curlist').children].forEach(b=>b.setAttribute('aria-pressed',b.dataset.c===c))}
Object.keys(CUR).forEach(c=>{const b=document.createElement('button');b.dataset.c=c;b.textContent=c;b.onclick=()=>{pr.cur=c;keep();money();top1();$('curd').close()};$('curlist').append(b)});
cb.onclick=()=>{top1();$('curd').showModal()};$('curx').onclick=()=>$('curd').close();
const money0=money;money=()=>{money0();top1()};money();

// окно валют: карточки и пополнение
const ICON={Star:'⭐','Евро':'€','Доллар':'$','Рубль':'₽','Грам':'💠'};
$('curlist').insertAdjacentHTML('beforebegin','<div id="curtot"></div>');
$('curx').insertAdjacentHTML('beforebegin','<button id="topup">➕ Пополнить</button><div id="ways" hidden><button data-w="code">🎟️ Ввести промокод</button><button data-w="cash">👑 Кэшбэк</button><small class="m">Star в игре бесплатные, за деньги они не продаются.</small></div>');
const money1=money;money=()=>{money1();const c=pr.cur||'Star',f=k=>(bal/CUR[k]).toLocaleString('ru-RU',{maximumFractionDigits:2});$('curtot').textContent=ICON[c]+' '+f(c);[...$('curlist').children].forEach(b=>b.innerHTML='<i>'+ICON[b.dataset.c]+'</i>'+b.dataset.c+'<small class="m">'+f(b.dataset.c)+'</small>')};
cb.onclick=()=>{money();$('ways').hidden=true;$('curd').showModal()};
$('topup').onclick=()=>{const u='https://t.me/SendsGiftsbot';$('curd').close();if(tg?.initData)tg.openTelegramLink(u);else window.open(u,'_blank','noopener')};
$('ways').onclick=e=>{const w=e.target.closest('button')?.dataset.w;if(!w)return;$('curd').close();if(w==='code'){go('home');$('code').scrollIntoView({block:'center'});$('code').focus()}else go(w==='case'?'cases':'bonus')};
money();
$('curs').closest('.card').hidden=true;

// раздел «Мои предметы»
document.querySelector('main').insertAdjacentHTML('beforeend','<section id="mine" hidden><h3 class="sth">🎒 Инвентарь</h3><div class="items" id="mylist"></div></section>');
document.body.insertAdjacentHTML('beforeend','<dialog id="itd"></dialog>');
tabs.push(['mine','🎒\nИнвентарь']);
const nv=document.createElement('button');nv.id='nav-mine';nv.textContent='🎒\nИнвентарь';nv.onclick=()=>go('mine');document.querySelector('nav').append(nv);
function mine(){const box=$('mylist');box.textContent=inv.length?'':'Пока пусто';inv.forEach((id,n)=>{const b=document.createElement('button');b.className='tile';b.innerHTML=card(ITEMS[id]);b.disabled=busy;b.onclick=()=>itemOpen(n,id);box.append(b)})}
function itemOpen(n,id){
  const d=$('itd'),it=ITEMS[id],val=c=>(it[2]/CUR[c]).toLocaleString('ru-RU',{maximumFractionDigits:2})+' '+ICON[c];
  let c=pr.cur||'Star';
  d.innerHTML=card(it)+'<button data-a="sell" class="cta">💰 Продать</button><button data-a="up">⬆️ Улучшить</button><button data-a="x">Закрыть</button>';
  d.onclick=e=>{const t=e.target.closest('button');if(!t)return;
    if(t.dataset.c){c=t.dataset.c;d.querySelectorAll('[data-c]').forEach(b=>b.setAttribute('aria-pressed',b===t));return}
    const a=t.dataset.a;d.close();if(busy||inv[n]!==id)return;
    if(a==='sell'){inv.splice(n,1);sel=[];bal+=it[2];pr.cur=c;keep();save();draw();money()}
    if(a==='up'){sel=[n];let best=-1;ITEMS.forEach((x,k)=>{if(!x.only&&x[2]>=it[2]*2&&(best<0||x[2]<ITEMS[best][2]))best=k});if(best>=0)tar=best;go('game');draw()}
    };
  d.showModal();
}
const draw2=draw;draw=()=>{draw2();mine()};
draw();setLang();

// оформление инвентаря
$('mylist').insertAdjacentHTML('beforebegin','<div class="card" id="mysum"></div>');
const mine0=mine;mine=()=>{mine0();[...$('mylist').children].forEach((b,n)=>{b.style.setProperty('--r',rar(ITEMS[inv[n]][2]));b.style.animationDelay=Math.min(n,12)*.04+'s'});$('mysum').innerHTML='<span>Предметов: '+inv.length+'</span><b>★ '+inv.reduce((a,i)=>a+ITEMS[i][2],0).toLocaleString('ru-RU')+'</b>'};
const open0=itemOpen;itemOpen=(n,id)=>{$('itd').style.setProperty('--r',rar(ITEMS[id][2]));open0(n,id)};
draw();

// лента «Можно выбить»: главные призы кейсов и их настоящие шансы
const stats0=renderStats;renderStats=()=>{stats0();$('live').innerHTML='<b>🎁 МОЖНО ВЫБИТЬ</b>'+CASES.filter(c=>c[6]).map(c=>[c[6][5],c[1]]).sort((a,b)=>b[0][2]-a[0][2]).slice(0,12).map(([i,n])=>`<span style="--r:${rar(i[2])}">${i[0]} ${i[1]} <em>${i[2]} ★</em><small>кейс «${n}»</small></span>`).join('')};
renderStats();

// без блока «Аккаунты», зато с итогом по апгрейдеру и кейсам
$('tgs').closest('.card').remove();delete pr.steam;keep();
$('period').previousElementSibling.insertAdjacentHTML('beforebegin','<div class="card" id="pl"></div>');
const hit0=window.treeHit;window.treeHit=h=>{const t=pr.pl=pr.pl||{up:0,cs:0};if(h.up)t.up+=(h.win?ITEMS[tar][2]:0)-h.total;else t.cs+=h.prize-h.price;keep();hit0(h)};
function plDraw(){if(busy)return;const t=pr.pl||{up:0,cs:0},row=(l,v)=>`<li><span>${l}</span><b style="color:${v<0?'#ff6b81':'#4dffa0'}">${v>0?'+':''}${v.toLocaleString('ru-RU')} ★</b></li>`;
$('pl').innerHTML='<b>📊 Заработано / проиграно</b><ul>'+row('Апгрейдер',t.up)+row('Кейсы',t.cs)+row('Итого',t.up+t.cs)+'</ul><small class="m">Считается с этого обновления. Зелёный: в плюсе, красный: в минусе.</small>'}
const stats1=renderStats;renderStats=()=>{stats1();plDraw()};plDraw();

// итог каждой крутки под кругом
const hit1=window.treeHit;window.treeHit=h=>{hit1(h);if(!h.up)return;const v=(h.win?ITEMS[tar][2]:0)-h.total;setTimeout(()=>{$('msg').textContent=h.win?'✅ +'+Math.abs(v)+' ★':'❌ Проигрыш';$('msg').style.cssText='font-size:22px;font-weight:800;color:'+(h.win?'#4dffa0':'#ff6b81')})};
$('go').addEventListener('click',()=>$('msg').style.cssText='');

// крупный итог по центру экрана
const hit2=window.treeHit;window.treeHit=h=>{hit2(h);if(!h.up)return;const v=(h.win?ITEMS[tar][2]:0)-h.total;
if(h.win)setTimeout(()=>{const e=document.createElement('div');e.className='res '+(h.win?'w':'l');e.textContent=(h.win?'+':'−')+Math.abs(v).toLocaleString('ru-RU')+' ★';e.setAttribute('role','status');const d=document.querySelector('dialog.prize[open]');if(d){e.classList.add('in');d.querySelector('h3').after(e)}else{document.body.append(e);setTimeout(()=>e.remove(),v>0?2500:1000)}},0)};

// светлая / тёмная тема
$('opts').insertAdjacentHTML('afterbegin','<p class="m">🌗 Тема</p><div class="chips" id="lightmode"></div>');
function lightMode(){document.body.classList.toggle('light',!!pr.light);[...$('lightmode').children].forEach((b,i)=>b.setAttribute('aria-pressed',i===+!!pr.light))}
['🌙 Тёмная','☀️ Светлая'].forEach((l,i)=>{const b=document.createElement('button');b.textContent=l;b.onclick=()=>{pr.light=!!i;keep();lightMode()};$('lightmode').append(b)});lightMode();

// качество графики
$('opts').insertAdjacentHTML('afterbegin','<p class="m">🖥️ Графика</p><div class="chips" id="gfx"></div>');
function gfx(){const g=pr.gfx||'high';document.body.dataset.gfx=g;[...$('gfx').children].forEach(b=>b.setAttribute('aria-pressed',b.dataset.g===g))}
[['high','Высокая'],['mid','Средняя'],['low','Низкая']].forEach(([k,l])=>{const b=document.createElement('button');b.dataset.g=k;b.textContent=l;b.onclick=()=>{pr.gfx=k;keep();gfx()};$('gfx').append(b)});gfx();

// ползунок громкости — в самом верху настроек
$('opts').insertAdjacentHTML('afterbegin','<label for="vol" style="display:block">🔊 <span>Громкость</span>: <b id="voltext"></b></label><input id="vol" type="range" min="0" max="4" step="1" style="width:100%;height:36px">');
pr.vol??=2;
$('vol').oninput=e=>{const v=+e.target.value;pr.sound=v>0;if(v)pr.vol=v;keep();apply()};
apply();

// все суммы в выбранной валюте
const SIGN={'Евро':'€','Доллар':'$','Рубль':'₽','Грам':'💠'};
const NUM='\\d+(?:[ \\u00a0\\u202f]\\d{3})*';
const fm=x=>(+String(x).replace(/\s/g,'')/CUR[pr.cur]).toLocaleString('ru-RU',{maximumFractionDigits:2});
const money2=x=>fm(x)+' '+SIGN[pr.cur];
conv=(s,p)=>{const c=pr.cur||'Star';if(c==='Star'||!p||p.closest('#docsd,#curd,#curs,#curv,#curbtn,.docs,#name,#gid,#gid2,#uid'))return s;
  if(p.matches('#bal,#bal2,#addv,#quick button'))return /^\d+$/.test(s.trim())?money2(s):s;
  if(/^\s*(Star|★)\s*$/.test(s)&&p.querySelector('#bal,#bal2,#addv'))return '';
  if(p.closest('#pchips,.ach')||(p.closest('#today,#toyd')&&T_DAYS[dayNow()]?.[0]==='spent'&&/\/|—/.test(s)))
    return s.replace(new RegExp(NUM,'g'),m=>+m.replace(/\s/g,'')>=100?fm(m):m)+(p.closest('#pchips')&&/\d/.test(s)?' '+SIGN[c]:'');
  return s.replace('Ставка только Star','Ставка только с баланса').replace(new RegExp('★\\s*('+NUM+')','g'),(m,n)=>money2(n))
    .replace(new RegExp('('+NUM+')\\s*(?:★|Star(?![a-z]))','g'),(m,n)=>money2(n))
    .replace(/(До следующей Star: )(\d+)/,(m,a,n)=>'До следующей награды: '+money2(n))};
let shownCur;
function recur(){const c=pr.cur||'Star';if(c===shownCur)return;shownCur=c;walk(document.body);
  $('want').placeholder=c==='Star'?'Своя сумма':SIGN[c]+' Своя сумма';$('want').value=''}

// значки вместо эмодзи в интерфейсе
const I={user:'<circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6s8 2 8 6"/>',target:'<circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="5"/><circle cx="12" cy="12" r="1"/>',box:'<path d="M21 8l-9-5-9 5v8l9 5 9-5z"/><path d="M3 8l9 5 9-5M12 13v8"/>',crown:'<path d="M3 7l4 5 5-8 5 8 4-5-2 12H5z"/>',bag:'<path d="M5 8h14l1 13H4z"/><path d="M8 10V6a4 4 0 018 0v4"/>',chat:'<path d="M21 12a8 8 0 01-11.6 7L3 21l2-6.4A8 8 0 1121 12z"/>',users:'<circle cx="9" cy="8" r="4"/><path d="M2 21c0-4 3-6 7-6s7 2 7 6M16 4a4 4 0 010 8M18 15c3 .5 4 3 4 6"/>',gear:'<circle cx="12" cy="12" r="3"/><circle cx="12" cy="12" r="7"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M5 5l2 2M17 17l2 2M5 19l2-2M17 7l2-2"/>',ticket:'<path d="M3 7h18v3a2 2 0 000 4v3H3v-3a2 2 0 000-4z"/><path d="M14 8v8"/>',sound:'<path d="M4 9v6h4l5 5V4L8 9zM16 9a4 4 0 010 6M19 6a8 8 0 010 12"/>',mute:'<path d="M4 9v6h4l5 5V4L8 9zM17 9l5 6M22 9l-5 6"/>',bolt:'<path d="M13 2L4 14h7l-1 8 9-12h-7z"/>',sort:'<path d="M8 4v16M4 8l4-4 4 4M16 20V4M12 16l4 4 4-4"/>',coin:'<circle cx="12" cy="12" r="9"/><path d="M12 7v10M15 9h-4a2 2 0 000 4h2a2 2 0 010 4H9"/>',up:'<path d="M12 20V4M5 11l7-7 7 7"/>',again:'<path d="M20 11a8 8 0 10-2 7M20 4v7h-7"/>',out:'<path d="M12 15V3M7 8l5-5 5 5M4 14v7h16v-7"/>',plus:'<path d="M12 4v16M4 12h16"/>',gift:'<path d="M4 11h16v10H4zM3 7h18v4H3zM12 7v14M12 7C8 7 6 2 9 2s3 5 3 5 0-5 3-5 1 5-3 5z"/>',camera:'<path d="M3 7h4l2-3h6l2 3h4v13H3z"/><circle cx="12" cy="13" r="4"/>',medal:'<circle cx="12" cy="15" r="6"/><path d="M8 10L5 3h5l2 5 2-5h5l-3 7"/>',chart:'<path d="M4 20V10M10 20V4M16 20v-8M22 20H2"/>',swap:'<path d="M4 8h15l-4-4M20 16H5l4 4"/>',globe:'<circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c4 5 4 13 0 18-4-5-4-13 0-18z"/>',screen:'<path d="M3 4h18v13H3zM8 21h8M12 17v4"/>',drop:'<path d="M12 3a9 9 0 100 18c2 0 2-1 2-2-1-2 0-3 2-3h2c2 0 3-1 3-3 0-6-4-10-9-10z"/><path d="M7 11h.1M10 7h.1M15 7h.1"/>',vibe:'<path d="M8 3h8v18H8zM3 8v8M21 8v8"/>',spark:'<path d="M12 3l2 7 7 2-7 2-2 7-2-7-7-2 7-2z"/>',live:'<circle cx="12" cy="12" r="3"/><path d="M6 6a9 9 0 000 12M18 6a9 9 0 010 12"/>',snow:'<path d="M12 2v20M3 7l18 10M21 7L3 17"/>',bell:'<path d="M6 16V10a6 6 0 0112 0v6l2 2H4zM10 21h4"/>',star:'<path d="M12 3l3 6 6 1-4.5 4.5 1 6.5-5.5-3-5.5 3 1-6.5L3 10l6-1z"/>',lock:'<path d="M5 11h14v10H5zM8 11V7a4 4 0 018 0v4"/>',gem:'<path d="M6 3h12l4 6-10 12L2 9zM2 9h20"/>',ok:'<path d="M5 12l5 5 9-10"/>'};
I.cart='<path d="M3 4h3l2.5 11h10L21 7H7"/><circle cx="10" cy="20" r="1.5"/><circle cx="17" cy="20" r="1.5"/>';
I.doc='<path d="M6 3h9l4 4v14H6zM15 3v4h4M9 12h7M9 16h7"/>';
const EM={'📄':'doc','🛒':'cart','👤':'user','🎯':'target','📦':'box','👑':'crown','🎒':'bag','💬':'chat','👥':'users','⚙':'gear','🎟':'ticket','🔊':'sound','🔇':'mute','⚡':'bolt','↕':'sort','💰':'coin','⬆':'up','🔁':'again','📤':'out','➕':'plus','🎁':'gift','📷':'camera','🎖':'medal','🏅':'medal','📊':'chart','💱':'swap','🌐':'globe','🖥':'screen','🎨':'drop','📳':'vibe','🎉':'spark','✨':'spark','🔴':'live','❄':'snow','🔔':'bell','⭐':'star','🔒':'lock','💠':'gem','🆓':'gift'};
const ERX=new RegExp('^\\s*('+Object.keys(EM).join('|')+')\\uFE0F?\\s*','u');
const st=document.createElement('style');st.textContent=Object.entries(I).map(([k,v])=>`[data-ic="${k}"]::before{--i:url("data:image/svg+xml,${encodeURIComponent('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="#000" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">'+v+'</svg>')}")}`).join('');document.head.append(st);
const conv0=conv;conv=(s,p)=>{if(p&&!p.closest('.snow,.bit,.art,.tile,.case,.strip,.drops,#live span,.mix,#emo,#me,#me2,#ava,#cv .bigbox,#rbox')){const m=s.match(ERX);if(m){p.dataset.ic=EM[m[1]];s=s.slice(m[0].length)}}return conv0(s,p)};
walk(document.body);
$('want').placeholder=$('want').placeholder.replace(ERX,'');
const money3=money;money=()=>{money3();recur()};money();

// окна выбора и магазин
const sheet=(id,title,foot)=>{const d=document.createElement('dialog');d.id=id;d.className='sheet';d.innerHTML=`<div class="phead"><button class="x" aria-label="Назад">←</button><b>${title}</b><span></span></div><div class="body"></div>${foot||''}`;document.body.append(d);d.querySelector('.x').onclick=()=>d.close();return d};
const cards=[...document.querySelectorAll('.lists>.card')];
const pickInv=sheet('pickinv','Ваш предмет','<button class="cta ok">Готово</button>'),pickTar=sheet('picktar','Выбор цели','<button class="cta ok">Готово</button>');
$('snd').parentNode.id='tools';document.querySelector('.lists').before($('tools'));
pickInv.querySelector('.body').append(cards[0]);pickTar.querySelector('.body').append(cards[1]);
pickInv.querySelector('.ok').onclick=()=>pickInv.close();pickTar.querySelector('.ok').onclick=()=>pickTar.close();
const openBtns=document.createElement('div');openBtns.className='openers';openBtns.innerHTML='<button class="cta">🎒 Выбрать предмет</button><button class="cta">🎯 Выбрать цель</button>';
document.querySelector('.lists').replaceWith(openBtns);
const show1=d=>{if(!busy){d.showModal();d.scrollTop=0}};
openBtns.children[0].onclick=$('from').onclick=()=>{draw();show1(pickInv)};
openBtns.children[1].onclick=$('to').onclick=()=>show1(pickTar);
$('shop').addEventListener('click',e=>{if(e.target.closest('.tile'))setTimeout(()=>pickTar.close(),180)},true);
$('sell').addEventListener('click',()=>pickInv.close());

// магазин в окне «Ваш предмет»: набрать количество кнопками − и +, затем купить всё разом
const buyBox=document.createElement('div');buyBox.className='card';buyBox.innerHTML='<b>Магазин</b><br><small>нажмите на подарок, чтобы добавить в корзину</small><div class="items" id="buy"></div>';
pickInv.querySelector('.body').append(buyBox);
const cart=new Map(),payBtn=document.createElement('button');payBtn.className='cta';payBtn.id='pay';payBtn.hidden=true;
pickInv.querySelector('.ok').before(payBtn);
const total=()=>[...cart].reduce((t,[i,n])=>t+ITEMS[i][2]*n,0),count=()=>[...cart.values()].reduce((a,b)=>a+b,0);
function payMark(){
  const n=count(),sum=total();payBtn.hidden=!n;pickInv.querySelector('.ok').hidden=!!n;payBtn.disabled=busy;
  payBtn.textContent=sum>bal?`➕ Пополнить (не хватает ${sum-bal} Star)`:`Купить и поставить: ${n} шт. за ${sum} Star`;
}
function shopDraw(){
  const box=$('buy'),y=box.scrollTop;box.textContent='';
  [...ITEMS.keys()].filter(i=>!ITEMS[i].only&&!ITEMS[i][3]).sort((a,b)=>ITEMS[a][2]-ITEMS[b][2]).forEach(i=>{
    const n=cart.get(i)||0,d=document.createElement('div');d.className='tile';d.tabIndex=0;d.setAttribute('role','button');d.setAttribute('aria-pressed',n>0);
    d.innerHTML=card(ITEMS[i])+`<div class="step"${n?'':' style="visibility:hidden"'}><button aria-label="Меньше">−</button><b>${n}</b><button aria-label="Больше"${n<99?'':' disabled'}>+</button></div>`;
    const set=v=>{if(busy)return;v=Math.max(0,Math.min(99,v));v?cart.set(i,v):cart.delete(i);shopDraw()};
    d.onclick=()=>{if(!n)set(1)};d.onkeydown=e=>{if(e.key==='Enter'&&!n)set(1)};
    d.querySelectorAll('.step button').forEach((btn,k)=>btn.onclick=e=>{e.stopPropagation();set(n+(k?1:-1))});
    box.append(d)});
  box.scrollTop=y;payMark();
}
payBtn.onclick=()=>{
  if(busy||!cart.size)return;
  if(total()>bal){const u='https://t.me/SendsGiftsbot';if(tg?.initData)tg.openTelegramLink(u);else window.open(u,'_blank','noopener');return}
  bal-=total();
  const got=[];cart.forEach((n,i)=>{while(n--){inv.push(i);got.push(inv.length-1)}});
  sel=got.sort((a,b)=>ITEMS[inv[b]][2]-ITEMS[inv[a]][2]).slice(0,8);
  cart.clear();save();draw();pickInv.close();
};
const drawNoShop=draw;draw=()=>{drawNoShop();shopDraw()};
pickInv.addEventListener('close',()=>{cart.clear();payMark()});

$('docsopen').onclick=()=>{$('docsd').showModal();$('docsd').scrollTop=0};
$('docsd').querySelector('.x').onclick=()=>$('docsd').close();
$('docsd').querySelectorAll('.dtabs button').forEach((b,i,all)=>b.onclick=()=>{all.forEach(x=>x.setAttribute('aria-pressed',x===b));$('docsd').querySelector('.phead b').textContent=['Пользовательское соглашение','Политика конфиденциальности','Контакты'][i];$('docsd').querySelectorAll('.pg').forEach((p,k)=>p.hidden=k!==i);$('docsd').scrollTop=0});
</script>
<script>
// экран входа. Когда настроите worker.js, впишите сюда его адрес
const LOGIN_URL='';
const ENTRY_CODE='SGSTART'; // код регистрации, пока сервер не настроен
(()=>{
  const tu=window.Telegram?.WebApp?.initDataUnsafe?.user;
  const save=u=>localStorage.setItem('sg_user',JSON.stringify({...u,until:Date.now()+90*864e5}));
  const url=new URL(location.href);
  if(tu){register(tu);return}
  if(!LOGIN_URL&&url.searchParams.get('reg')===ENTRY_CODE){ // открыли по QR
    save({guest:true});url.searchParams.delete('reg');history.replaceState(null,'',url);return}
  try{const u=JSON.parse(localStorage.getItem('sg_user'));if(u&&u.until>Date.now()&&(!LOGIN_URL||u.id))return}catch(e){}

  styles();
  function styles(){
  document.head.insertAdjacentHTML('beforeend',`<style>
  #tglogin{box-sizing:border-box;width:min(820px,94vw);max-width:none;max-height:94dvh;overflow:auto;padding:0;border:1px solid #ffffff1f;border-radius:28px;background:#10132b;color:#fff;box-shadow:0 30px 90px #000a,0 0 70px #7c5cff55}
  #tglogin::backdrop{background:radial-gradient(circle at 25% 20%,#4a2fb0,#090b1c 65%)}
  #tglogin *{box-sizing:border-box}#tglogin [hidden]{display:none!important}
  #tglogin .wrap{display:grid;grid-template-columns:1fr 1.15fr}
  #tglogin .sgart{position:relative;min-height:440px;overflow:hidden;background:linear-gradient(160deg,#7c5cff,#2b1b78 55%,#141035);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;text-align:center;padding:24px;color:#fff}
  #tglogin .logo{font-size:34px;font-weight:900}#tglogin .logo i{color:#ffd45a;font-style:normal}
  #tglogin .hero{font-size:118px;line-height:1.2;filter:drop-shadow(0 18px 24px #0008);animation:sgf 3.5s ease-in-out infinite}
  #tglogin .sgart span{position:absolute;font-size:38px;animation:sgf 4s ease-in-out infinite}
  @keyframes sgf{50%{transform:translateY(-12px)}}
  @media(prefers-reduced-motion:reduce){#tglogin *{animation:none!important}}
  #tglogin .side{padding:30px 28px;text-align:left}
  #tglogin h3{font-size:28px;margin:0 0 6px}#tglogin p{margin:8px 0;line-height:1.45}
  #tglogin .soft{opacity:.7;font-size:14px}
  #tglogin label{display:flex;gap:12px;align-items:center;margin:14px 0;cursor:pointer}
  #tglogin input[type=checkbox]{width:24px;height:24px;flex:none;accent-color:#7c5cff;margin:0}
  #tglogin a{color:#b9a8ff}
  #tglogin .cta{display:block;width:100%;margin:12px 0 0;padding:16px;border:0;border-radius:16px;background:linear-gradient(90deg,#2aa7e8,#7c5cff);color:#fff;font-size:17px;font-weight:700;text-align:center;text-decoration:none;cursor:pointer}
  #tglogin .cta:disabled{opacity:.4;cursor:default}
  #tglogin .qr{background:#fff;padding:12px;width:204px;margin:14px auto;border-radius:18px;box-shadow:0 0 36px #7c5cff88}
  #tglogin .row{display:flex;gap:8px;margin-top:12px}
  #tglogin .row input{flex:1;min-width:0;padding:14px;border-radius:14px;border:1px solid #ffffff33;background:#ffffff12;color:inherit;font-size:16px}
  #tglogin .row .cta{width:auto;margin:0;padding:14px 20px}
  @media(max-width:620px){#tglogin .wrap{grid-template-columns:1fr}#tglogin .sgart{min-height:210px}#tglogin .hero{font-size:76px}#tglogin .side{padding:24px 20px}}
  #tglogin#tglogin{background:#10132b!important;color:#fff!important}
  #tglogin.reg{width:min(400px,92vw);text-align:center}
  #tglogin .top{padding:28px 20px 56px;background:linear-gradient(160deg,#7c5cff,#2b1b78 60%,#171440)}
  #tglogin .ph{width:92px;height:92px;margin:-46px auto 0;border-radius:50%;border:4px solid #10132b;background:linear-gradient(135deg,#2aa7e8,#7c5cff) center/cover;display:grid;place-items:center;font-size:38px;font-weight:800;position:relative;box-shadow:0 0 30px #7c5cffaa}
  #tglogin .body{padding:10px 22px 24px}
  #tglogin .idbox{margin:14px 0;padding:14px;border-radius:18px;border:1px solid #7c5cff77;background:#7c5cff22}
  #tglogin .idbox small{display:block;opacity:.7}
  #tglogin .idbox b{display:block;margin-top:4px;font:800 24px ui-monospace,Menlo,monospace;letter-spacing:2px;color:#ffd45a;user-select:all}
  #tglogin .body label{text-align:left}
  </style>`);
  }

  // регистрация внутри Telegram: ID привязывается к аккаунту и хранится в облаке Telegram
  async function register(u){
    const key='sg_reg',id=gameId(),ok=r=>r&&r.tg===u.id;
    const read=v=>{try{return JSON.parse(v||'null')}catch(e){return null}};
    // облако может не ответить, поэтому ждём не дольше 4 секунд
    const call=(...a)=>Promise.race([ask(...a),new Promise((_,no)=>setTimeout(no,4000))]);
    let local=null;try{local=read(localStorage.getItem(key))}catch(e){}
    const store=async r=>{try{localStorage.setItem(key,JSON.stringify(r))}catch(e){}if(cloud)await call('setItem',key,JSON.stringify(r))};
    if(ok(local)){if(cloud)store(local).catch(()=>{});return}
    if(cloud){try{const r=read(await call('getItem',key));if(ok(r)){store(r).catch(()=>{});return}}catch(e){}}

    styles();
    const d=document.createElement('dialog');d.id='tglogin';d.className='reg';
    d.innerHTML=`<div class="top"><div class="logo">Sends<i>Gifts</i></div></div><div class="ph"></div>
    <div class="body"><h3></h3><p class="soft un"></p>
    <div class="idbox"><small>Ваш игровой ID</small><b></b><small>Привязан к вашему Telegram</small></div>
    <label><input type="checkbox"><span>Мне есть 18 лет</span></label>
    <label><input type="checkbox"><span>Я принимаю <a href="#" class="rules">правила</a></span></label>
    <button class="cta" disabled>Зарегистрироваться</button><p class="soft msg" role="status"></p></div>`;
    const q=s=>d.querySelector(s),boxes=[...d.querySelectorAll('[type=checkbox]')],btn=q('.cta');
    const name=u.first_name||'Игрок',ph=q('.ph');
    q('h3').textContent='Привет, '+name+'!';q('.un').textContent=u.username?'@'+u.username:'';q('.idbox b').textContent=id;
    if(/^https:\/\/[^"'()\s]+$/.test(u.photo_url||''))ph.style.backgroundImage=`url("${u.photo_url}")`;else ph.textContent=[...name][0].toUpperCase();
    boxes.forEach(c=>c.onchange=()=>btn.disabled=!boxes.every(x=>x.checked));
    q('.rules').onclick=e=>{e.preventDefault();document.getElementById('docsd')?.showModal()};
    const close=()=>{d.onclose=null;d.close();d.remove()};
    btn.onclick=async()=>{
      btn.disabled=true;q('.msg').textContent='Сохраняем…';
      try{await store({tg:u.id,id,at:Date.now()})}catch(e){}
      window.Telegram.WebApp.HapticFeedback?.notificationOccurred('success');close()};
    d.oncancel=e=>e.preventDefault();d.onclose=()=>d.showModal();
    document.body.append(d);d.showModal();
  }

  const d=document.createElement('dialog');d.id='tglogin';
  d.innerHTML=`<div class="wrap"><div class="sgart">
  <span style="left:9%;top:14%">⭐</span><span style="right:10%;top:20%;animation-delay:-1s">💎</span><span style="left:6%;bottom:2%;animation-delay:-2s">🌹</span><span style="right:6%;bottom:3%;animation-delay:-3s">🚀</span>
  <div class="logo">Sends<i>Gifts</i></div><div class="hero">🎁</div><p>Открывай кейсы и собирай подарки</p></div>
  <div class="side"><h3>Вход в игру</h3><p class="soft">Пароль не нужен</p>
  <div class="first"><label><input type="checkbox">Мне есть 18 лет</label>
  <label><input type="checkbox"><span>Я принимаю <a href="#" class="rules">правила</a></span></label>
  <button class="cta start" disabled></button></div>
  <div class="box" hidden><div class="qr"></div><p class="soft hint"></p>
  <a class="cta open" target="_blank" rel="noopener">Открыть Telegram</a>
  <div class="row"><input class="code" placeholder="Код входа" aria-label="Код входа"><button class="cta enter">Войти</button></div></div>
  <p class="soft msg" role="status"></p></div></div>`;
  const q=s=>d.querySelector(s),boxes=[...d.querySelectorAll('[type=checkbox]')],start=q('.start'),msg=q('.msg');
  start.textContent=LOGIN_URL?'Войти через Telegram':'Открыть Telegram';
  boxes.forEach(c=>c.onchange=()=>start.disabled=!boxes.every(x=>x.checked));
  q('.rules').onclick=e=>{e.preventDefault();document.getElementById('docsd')?.showModal()};
  const qr=text=>{const box=q('.qr');box.textContent='';box.hidden=false;
    const draw=()=>new QRCode(box,{text,width:180,height:180});if(window.QRCode){draw();return}
    const lib=document.createElement('script');lib.src='https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js';
    lib.onload=draw;lib.onerror=()=>box.hidden=true;document.head.append(lib)};
  const show=()=>{q('.first').hidden=true;q('.box').hidden=false};
  const post=async(path,body)=>{const r=await fetch(LOGIN_URL+path,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(body||{})});if(!r.ok)throw 0;return r.json()};

  start.onclick=async()=>{
    if(!LOGIN_URL){ // без сервера: открываем бота и сразу регистрируем, ID придумывается сам
      window.open('https://t.me/SendsGiftsbot','_blank','noopener');save({guest:true});location.reload();return}
    q('.row').hidden=true;start.disabled=true;msg.textContent='Создаём ссылку…';
    try{
      const s=await post('/new'),link='https://t.me/SendsGiftsbot?start=login_'+s.id,end=Date.now()+s.ttl*1000;
      show();q('.open').href=link;qr(link);q('.hint').textContent='Отсканируйте код или откройте Telegram, затем нажмите «Войти» в боте';
      const poll=async()=>{
        let r={};try{r=await post('/status',{id:s.id,key:s.key})}catch(e){}
        if(r.user){save(r.user);location.reload();return}
        if(r.expired||Date.now()>end){msg.textContent='Ссылка устарела';q('.box').hidden=true;q('.first').hidden=false;start.disabled=false;return}
        const t=Math.max(0,Math.round((end-Date.now())/1000));msg.textContent=`Ждём подтверждения… ${Math.floor(t/60)}:${String(t%60).padStart(2,'0')}`;
        setTimeout(poll,2000)};
      poll();
    }catch(e){msg.textContent='Сервер входа не отвечает. Попробуйте ещё раз';start.disabled=false}
  };
  const enter=()=>{if(q('.code').value.trim().toUpperCase()!==ENTRY_CODE){msg.textContent='Неверный код';return}save({guest:true});location.reload()};
  q('.enter').onclick=enter;q('.code').onkeydown=e=>{if(e.key==='Enter')enter()};
  d.oncancel=e=>e.preventDefault();d.onclose=()=>d.showModal();
  document.body.append(d);d.showModal();
})();
</script>
<style>#freeprice{background:#17a85a;color:#fff;border-radius:99px;padding:2px 10px}
#maint{position:fixed;inset:0;z-index:99999;display:grid;place-content:center;text-align:center;padding:24px;color:#fff;background:radial-gradient(circle at 50% 30%,#4b2a8a,#0d0820 70%)}</style>
<script>
const MAINT=false; // true — включить экран «Технический перерыв»
if(MAINT)document.body.insertAdjacentHTML('beforeend','<div id="maint"><div style="font-size:72px">🛠️</div><h2>Технический перерыв</h2><p>Скоро вернёмся!</p></div>');
</script>
<script>
// вывод подарка: через 24 часа после получения
(()=>{const DAY=864e5;
const sync=()=>{const h=pr.held||(pr.held={}),n={};inv.forEach(i=>n[i]=(n[i]||0)+1);let ch=false;
  for(const k in h)if(!n[k]){delete h[k];ch=true}
  for(const k in n){const a=h[k]||(h[k]=[]);while(a.length<n[k]){a.push(Date.now());ch=true}if(a.length>n[k]){a.length=n[k];ch=true}}
  if(ch)keep()};
sync();setInterval(sync,1000);
const open1=itemOpen;itemOpen=(n,id)=>{sync();open1(n,id);
  const d=$('itd'),b=document.createElement('button');b.className='cta';d.append(b);
  const tick=()=>{const left=Math.max(0,pr.held[id]?.[0]+DAY-Date.now()||0),t=Math.ceil(left/1000);b.disabled=left>0||busy;
    b.textContent=left?'⏳ Вывод через '+[t/3600,t/60%60,t%60].map(x=>String(x|0).padStart(2,'0')).join(':'):'📤 Вывести'};
  tick();const timer=setInterval(()=>d.open&&b.isConnected?tick():clearInterval(timer),1000);
  b.onclick=e=>{e.stopPropagation();if(busy||inv[n]!==id||b.disabled)return;
    pr.held[id].shift();inv.splice(n,1);sel=[];keep();save();draw();d.close();
    const u='https://t.me/SendsGiftsbot?start=wd_'+id+'_'+String(gameId()).replace(/[^A-Za-z0-9_-]/g,'').slice(0,40);
    if(window.Telegram?.WebApp?.initData)Telegram.WebApp.openTelegramLink(u);else location.href=u}}})();
</script>
<script>
(()=>{const d0=draw;draw=()=>{d0();if(!busy&&stake()/ITEMS[tar][2]>.85)$('msg').textContent='Максимальный шанс 85 %: выберите цель дороже или уменьшите ставку'};draw()})();
</script>
<script>
// РАНГИ 1–10 и СТЕЙКИНГ
(()=>{
const D=864e5,COL=n=>n<5?'#3ddc84':n<8?'#ffd23f':'#ff4d6d';
const mult=()=>{const r=pr.rank||1;return r>=10?3:r>=8?2:r>=5?1.5:1};
const fmt=n=>Math.floor(n).toLocaleString('ru-RU');
// прошлые игры из истории тоже засчитываются (оборот и дни)
if(pr.turn==null){const l=pr.log||[];pr.turn=l.reduce((t,r)=>t+r[1],0);pr.days=[...new Set(l.map(r=>new Date(r[0]).toDateString()))].slice(-7)}
pr.days=pr.days||[];pr.opened=pr.opened||[];
const profit=()=>(pr.pl?pr.pl.up+pr.pl.cs:0)+(tree().got?T_PRIZE:0);
// [уровень, задание, сколько сделано, сколько нужно]
const TASKS=()=>[
 [2,'Играть 7 дней',pr.days.length,7],
 [3,'Оборот 5 000 ★',pr.turn,5000],
 [4,'Положить 500 ★ в стейкинг одним вкладом',pr.r4?1:0,1],
 [5,'Выиграть в апгрейде цель от 500 ★ с шансом до 10 %',pr.r5?1:0,1],
 [6,'Открыть 20 любых кейсов',pr.cases||0,20],
 [7,'Открыть каждый кейс хотя бы раз',CASES.filter(c=>pr.opened.includes(c[1])).length,CASES.length],
 [8,'Собрать 100 предметов в инвентаре',inv.length,100],
 [9,'Пройти новогоднюю ёлку',tree().got?1:0,1],
 [10,'Заработать 10 000 ★ на кейсах, ёлке и апгрейде',Math.max(0,profit()),10000]];

let html='';
window.ranks=()=>{
  const T=TASKS();let r=1;while(r<10&&T[r-1][2]>=T[r-1][3])r++;
  if(r>(pr.rank||1)){pr.rank=r;keep()}
  const lv=pr.rank||1,next=T[lv-1],m=mult();
  const h=`<div class="rankbox" style="--rc:${COL(lv)}"><div class="rhead"><span class="rmedal">${lv}</span><div><b>Уровень ${lv} из 10</b><small>${m>1?'Бонусы ×'+String(m).replace('.',',')+' · ':''}Кэшбэк ${String(cbRate()).replace('.',',')} %</small></div></div>`
   +(next?`<div class="xp"><i style="width:${Math.min(100,100*next[2]/next[3])}%"></i></div><small>До уровня ${next[0]}: ${next[1]}${next[3]>1?` (${fmt(Math.min(next[2],next[3]))} из ${fmt(next[3])})`:''}</small>`:'<small>Максимальный уровень</small>')
   +`<div class="ladder">${Array.from({length:10},(_,k)=>`<span style="border:2px solid ${COL(k+1)};border-radius:10px;opacity:${k<lv?1:.4};color:${COL(k+1)}"><b>${k+1}</b></span>`).join('')}</div>`
   +`</div>`;
  if(h!==html){html=h;$('rank').innerHTML=h}
};

// бонусы с множителем
cbRate=()=>5*mult();
$('daily').onclick=()=>{const {done,taken}=series();if(taken||busy)return;const v=GIFT_DAY[done],m=mult();
  if(v==='🧸'){inv.push(ITEMS.findIndex(x=>x[1]==='Мишка'));bal+=Math.round(15*(m-1))}else bal+=Math.ceil(v*m);
  pr.dgN=done+1;pr.dgDay=dayNo();keep();save();draw();cash()};
const cash0=cash;cash=()=>{cash0();const m=mult();if(m>1&&!series().taken)$('daily').textContent+=' ×'+String(m).replace('.',',')};
const tr=$('trget').onclick;
$('trget').onclick=()=>{const ok=!busy&&window.treeReady(),m=mult();tr();if(ok&&m>1){bal+=Math.round(T_PRIZE*(m-1));save();draw()}};

// учёт прогресса
const hit=window.treeHit;window.treeHit=h=>{hit(h);
  pr.turn+=h.up?h.total:h.price;
  const day=new Date().toDateString();if(pr.days.length<7&&!pr.days.includes(day))pr.days.push(day);
  if(h.up){if(h.win&&h.c<=.1001&&ITEMS[tar][2]>=500)pr.r5=true}
  else if(!pr.opened.includes(h.name))pr.opened.push(h.name);
  keep()};

// стейкинг: 30 дней, 2,5 % в день, вклад возвращается в конце
$('mylist').insertAdjacentHTML('beforebegin','<div class="card" id="stk"></div>');
let armed='',view='',amt=100;
function take(){const s=pr.stake;if(!s||busy||Date.now()<s.at+30*D)return;
  bal+=Math.floor(s.v*.75)-(s.paid||0);
  if(s.id==null)bal+=s.v;else inv.push(s.id);
  delete pr.stake;keep();save();draw()}
function draw1(){
  const s=pr.stake,el=$('stk');let h='<b>🔒 Стейкинг</b><p class="m">От 100 ★. 2,5 % в день, 30 дней. Забрать или продать раньше нельзя.</p>';
  if(s){const left=Math.max(0,s.at+30*D-Date.now()),t=Math.ceil(left/1000),two=n=>String(n).padStart(2,'0'),get=Math.floor(s.v*.75)-(s.paid||0);
    h=`<div style="display:grid;gap:8px;text-align:center"><div style="font-size:72px;line-height:1.2">🏆</div><b>Стейкинг</b>
     <p>${s.id==null?fmt(s.v)+' ★':ITEMS[s.id][0]+' '+ITEMS[s.id][1]+' ('+fmt(s.v)+' ★)'}</p>
     <p>В день: <b>${(s.v/40).toLocaleString('ru-RU')} ★</b></p><p>Всего за 30 дней: <b>${fmt(get)} ★</b></p>
     <p>${left?`Осталось: <b>${Math.floor(t/86400)} д ${two(Math.floor(t/3600)%24)}:${two(Math.floor(t/60)%60)}:${two(t%60)}</b>`:'<b>Готово!</b>'}</p>
     <button class="cta" data-s="take" ${left||busy?'disabled':''}>Забрать</button></div>`}
  else{const best=inv.filter(i=>!ITEMS[i][3]).sort((a,b)=>ITEMS[b][2]-ITEMS[a][2])[0];
    h+=''
     +(best===undefined?'<p class="m">В инвентаре нет подарков</p>':`<p>Лучший подарок: ${ITEMS[best][0]} ${ITEMS[best][1]} (${fmt(ITEMS[best][2])} ★)</p>`)
     +`<button class="cta" data-s="${best??''}" ${busy||best===undefined||ITEMS[best][2]<100?'disabled':''}>${armed===String(best)?'Нажмите ещё раз: запереть подарок':'Начать'}</button>`}
  if(h!==view&&document.activeElement?.id!=='stkamt'){view=h;el.innerHTML=h}}
$('stk').oninput=e=>{if(e.target.id==='stkamt'){amt=Math.floor(+e.target.value||0);armed=''}};
$('stk').onclick=e=>{const k=e.target.closest('button')?.dataset.s;if(k==='take'){take();draw1();return}if(!k||busy||pr.stake)return;
  if(k==='star'&&(amt<100||amt>bal)){$('stkerr').textContent=amt<100?'Минимум 100 ★':'Не хватает Star';return}
  document.activeElement?.blur();
  if(armed!==k){armed=k;setTimeout(()=>armed='',4000);draw1();return}
  armed='';
  if(k==='star'){bal-=amt;pr.stake={id:null,v:amt,at:Date.now(),paid:0}}
  else{const n=inv.indexOf(+k);if(n<0)return;inv.splice(n,1);sel=[];pr.stake={id:+k,v:ITEMS[+k][2],at:Date.now(),paid:0}}
  if(pr.stake.v>=500)pr.r4=true;keep();save();draw();draw1();window.ranks()};
const tick=()=>{window.ranks();draw1()};
tick();setInterval(tick,1000);
})();
</script>
