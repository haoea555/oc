[index.html](https://github.com/user-attachments/files/36892335/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>What's your OC ABOE?</title>
<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/css2?family=Noto+Sans+SC:wght@300;400;500;700;900&display=swap">
<style>
  *{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  :root{
    --bg:#fdf3f7; --card:#ffffff; --text:#3a2a35; --muted:#9a7f8e;
    --line:rgba(150,80,110,.1); --shadow:0 16px 40px rgba(190,110,140,.16);
    --radius:26px;
  }
  html,body{min-height:100%}
  body{
    font-family:"Noto Sans SC",-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
    color:var(--text);
    background:linear-gradient(170deg,#fdf3f7 0%,#fbe9f1 55%,#fceef4 100%);
  }
  .app{max-width:460px;margin:0 auto;min-height:100vh;padding:22px 18px 40px;position:relative}
  .screen{display:none}
  .screen.active{display:block;animation:fade .34s ease both}
  @keyframes fade{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}

  /* 封面 */
  .cover{padding:44px 6px 20px;text-align:center}
  .cover .kicker{display:inline-flex;align-items:center;gap:8px;padding:9px 18px;border-radius:999px;background:#fff;border:1px solid var(--line);font-size:12px;font-weight:700;letter-spacing:.18em;color:var(--muted);box-shadow:var(--shadow)}
  .cover .kicker i{width:7px;height:7px;border-radius:50%;background:linear-gradient(135deg,#f0a8c4,#d96a8c)}
  .cover h1{font-size:34px;font-weight:900;letter-spacing:.01em;margin:28px 0 14px;line-height:1.3; background:linear-gradient(120deg,#4a2a3a,#d96a8c 60%,#f0a8c4);-webkit-background-clip:text;background-clip:text;color:transparent}
  .cover .sub{font-size:15px;line-height:1.8;color:var(--muted);max-width:320px;margin:0 auto 26px}
  .chips{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;margin:24px 0 30px}
  .chip{padding:11px 18px;border-radius:999px;font-weight:900;font-size:13px;letter-spacing:.12em;color:#fff;box-shadow:var(--shadow)}
  .primary{width:100%;padding:18px 22px;border:none;border-radius:999px;font-family:inherit;font-size:17px;font-weight:800;letter-spacing:.04em;color:#fff;background:linear-gradient(135deg,#d96a8c,#f0a8c4 60%,#f5bcd2);box-shadow:0 14px 30px rgba(217,106,140,.3);cursor:pointer;transition:transform .15s}
  .primary:active{transform:scale(.98)}
  .unlock{background:none;border:none;color:var(--muted);font-size:13px;font-weight:700;margin-top:18px;cursor:pointer;font-family:inherit;text-decoration:underline}

  /* 密钥 / 卡片通用 */
  .card{background:var(--card);border-radius:var(--radius);padding:26px 22px;box-shadow:var(--shadow);border:1px solid var(--line);margin-bottom:16px}
  .card h3{font-size:15px;font-weight:900;margin-bottom:14px;display:flex;align-items:center;gap:9px}
  .card h3 i{width:8px;height:8px;border-radius:50%;background:linear-gradient(135deg,#f0a8c4,#d96a8c)}
  .lock-card{margin-top:30px;text-align:center}
  .lock-card h3{justify-content:center}
  #keyInput{width:100%;padding:15px 18px;border:1.5px solid var(--line);border-radius:16px;font-size:18px;letter-spacing:.3em;text-align:center;font-family:inherit;margin:14px 0 16px;outline:none}
  #keyInput:focus{border-color:#f0a8c4}
  .err{color:#d96a8c;font-size:13px;min-height:18px;margin-bottom:8px}
  .back-link{background:none;border:none;color:var(--muted);font-size:13px;font-weight:700;cursor:pointer;font-family:inherit}

  /* 答题 */
  .quiz-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px}
  .quiz-top .pill{display:inline-flex;align-items:center;gap:8px;font-size:12px;font-weight:700;color:var(--muted)}
  .quiz-top .pill i{width:7px;height:7px;border-radius:50%;background:linear-gradient(135deg,#f0a8c4,#d96a8c)}
  .progress-text{font-size:13px;font-weight:700;color:var(--muted)}
  .track{height:9px;border-radius:999px;background:rgba(150,80,110,.09);overflow:hidden;margin-bottom:24px}
  .track i{display:block;height:100%;border-radius:999px;background:linear-gradient(90deg,#f0a8c4,#d96a8c);transition:width .28s ease}
  .q-card{background:var(--card);border-radius:var(--radius);padding:28px 22px;box-shadow:var(--shadow);border:1px solid var(--line)}
  .q-index{display:inline-flex;padding:7px 13px;border-radius:999px;background:rgba(217,106,140,.12);color:#c2567c;font-size:12px;font-weight:800;letter-spacing:.08em;margin-bottom:16px}
  .q-title{font-size:20px;line-height:1.55;font-weight:800;margin-bottom:24px}
  .opts{display:flex;flex-direction:column;gap:13px}
  .opt{display:flex;align-items:flex-start;gap:13px;width:100%;text-align:left;padding:16px;border-radius:19px;background:#fdf7fa;border:1.5px solid transparent;color:#3a2a35;font-size:15px;line-height:1.6;font-weight:600;font-family:inherit;cursor:pointer;transition:all .16s}
  .opt:active{transform:scale(.985)}
  .opt.sel{border-color:#f0a8c4;background:rgba(240,168,196,.15)}
  .opt .k{flex:0 0 28px;width:28px;height:28px;border-radius:9px;background:#fff;border:1px solid var(--line);display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:900;color:#c2567c}
  .opt.sel .k{background:#f0a8c4;color:#fff}
  .quiz-nav{display:flex;gap:12px;margin-top:16px}
  .quiz-nav .back{margin-top:0;flex:0 0 38%;background:transparent;color:var(--muted);font-size:14px;font-weight:700;padding:10px 4px;border:none;font-family:inherit;cursor:pointer}
  .quiz-nav .primary{flex:1;padding:15px 22px;font-size:15px}

  /* 结果 */
  .poster{border-radius:28px;padding:36px 24px 30px;text-align:center;color:#fff;position:relative;overflow:hidden;margin-bottom:16px;box-shadow:0 24px 60px rgba(120,60,90,.26)}
  .poster::before{content:"";position:absolute;width:220px;height:220px;border-radius:50%;background:rgba(255,255,255,.16);top:-90px;right:-70px;filter:blur(4px)}
  .poster::after{content:"";position:absolute;width:180px;height:180px;border-radius:50%;background:rgba(255,255,255,.13);bottom:-70px;left:-60px}
  .poster-inner{position:relative;z-index:1}
  .poster .kicker{display:inline-block;padding:8px 16px;border-radius:999px;background:rgba(255,255,255,.2);border:1px solid rgba(255,255,255,.28);font-size:12px;font-weight:700;letter-spacing:.14em}
  .poster .emoji{font-size:56px;margin:18px 0 8px}
  .poster h2{font-size:32px;font-weight:900;margin:6px 0 8px;text-shadow:0 4px 18px rgba(0,0,0,.16)}
  .poster .en{font-size:13px;font-weight:700;letter-spacing:.22em;opacity:.85;margin-bottom:10px}
  .poster .slogan{font-size:15px;line-height:1.7;opacity:.95;max-width:300px;margin:0 auto}
  .poster .scent{margin-top:14px;display:inline-block;padding:9px 16px;border-radius:999px;background:rgba(255,255,255,.22);border:1px solid rgba(255,255,255,.3);font-size:14px;font-weight:800;letter-spacing:.03em}
  .card p{font-size:15px;line-height:1.85;color:#4a3a44}
  .tags{display:flex;flex-wrap:wrap;gap:9px;margin-top:14px}
  .tags span{font-size:12.5px;padding:7px 13px;border-radius:999px;background:#fdf0f5;color:#c2567c;font-weight:700}
  .note{font-size:14px;line-height:1.8;color:#5b4852}
  .footer-actions{margin-top:8px}

  /* 全结果画廊 */
  .g-card{background:var(--card);border-radius:var(--radius);overflow:hidden;box-shadow:var(--shadow);border:1px solid var(--line);margin-bottom:18px}
  .g-banner{padding:24px 22px;text-align:center;color:#fff}
  .g-emoji{font-size:42px;margin-bottom:6px}
  .g-en{font-size:20px;font-weight:900;letter-spacing:.18em}
  .g-name{font-size:13px;font-weight:700;opacity:.85;margin-top:4px}
  .g-body{padding:20px 22px}
  .g-slogan{font-size:15px;font-weight:800;margin-bottom:10px}
  .g-traits{font-size:14px;line-height:1.8;color:#4a3a44;margin-bottom:14px}
  .g-scent{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:12px 14px;border-radius:16px;background:#fdf0f5;margin-bottom:12px}
  .g-scent-label{font-size:12px;font-weight:800;color:var(--muted);letter-spacing:.08em}
  .g-scent-main{font-size:15px;font-weight:900;color:#c2567c}
  .g-pool{display:flex;flex-wrap:wrap;gap:8px}
  .g-pool span{font-size:12px;padding:6px 12px;border-radius:999px;background:#fdf7fa;color:#6b5563;font-weight:700;border:1px solid var(--line)}
</style>
</head>
<body>
<div class="app">

  <!-- 封面 -->
  <section id="cover" class="screen active">
    <div class="cover">
      <span class="kicker"><i></i>OC 分化测试</span>
      <h1>你的 OC<br>会分化成什么？</h1>
      <p class="sub">十五个直觉情景，看看你的 OC 属于哪一种分化类型。</p>
      <div class="chips" id="chipBox"></div>
      <button class="primary" onclick="startQuiz()">开始测试</button>
      <br>
      <button class="unlock" onclick="openLock()">🔑 查看全部结果</button>
    </div>
  </section>

  <!-- 密钥 -->
  <section id="lock" class="screen">
    <div class="card lock-card">
      <h3><i></i>输入密钥</h3>
      <input id="keyInput" type="password" inputmode="numeric" placeholder="····" onkeydown="if(event.key==='Enter')tryUnlock()">
      <button class="primary" onclick="tryUnlock()">解锁</button>
      <p class="err" id="keyErr"></p>
      <button class="back-link" onclick="showView('cover')">← 返回</button>
    </div>
  </section>

  <!-- 全结果画廊 -->
  <section id="gallery" class="screen">
    <div class="quiz-top">
      <span class="pill"><i></i>全部结果</span>
      <button class="back-link" onclick="showView('cover')">← Back</button>
    </div>
    <div id="galleryBox"></div>
  </section>

  <!-- 答题 -->
  <section id="quiz" class="screen">
    <div class="quiz-top">
      <span class="pill"><i></i>OC 人格分化</span>
      <span class="progress-text" id="progressText">1 / 15</span>
    </div>
    <div class="track"><i id="trackFill"></i></div>
    <div class="q-card">
      <span class="q-index" id="qIndex">QUESTION 01</span>
      <h2 class="q-title" id="qTitle"></h2>
      <div class="opts" id="optsBox"></div>
    </div>
    <div class="quiz-nav">
      <button class="back" id="backBtn" onclick="prevQ()">← 返回上一题</button>
      <button class="primary" id="nextBtn" onclick="nextQ()">下一题</button>
    </div>
  </section>

  <!-- 结果 -->
  <section id="result" class="screen">
    <div class="poster" id="poster">
      <div class="poster-inner">
        <div class="kicker">你的分化结果</div>
        <div class="emoji" id="rEmoji"></div>
        <h2 id="rEn"></h2>
        <p class="slogan" id="rSlogan"></p>
        <div class="scent" id="rScent"></div>
      </div>
    </div>

    <div class="card">
      <h3><i></i>人格特质</h3>
      <p id="rTraits"></p>
      <div class="tags" id="rTags"></div>
    </div>

    <div class="card">
      <h3><i></i>相处提示</h3>
      <p class="note" id="rNote"></p>
    </div>

    <div class="footer-actions">
      <button class="primary" onclick="startQuiz()">重新测一次</button>
    </div>
  </section>

</div>

<script>
/* ============ 四类型档案 ============ */
const KEY = "6868";
const TYPES = {
  alpha:{name:"阿尔法",en:"ALPHA",emoji:"🦅",color:"#d96a8c",
    slogan:"天生牵头，把局面握在自己手里",
    traits:"果断强势，遇到矛盾先争取话语权；危机时愿意扛风险、拿主意；习惯独自硬扛，不轻易外露脆弱；看重掌控感和被需要感。",
    note:"强项是担当和决断，要留意别把掌控变成压迫，也学会允许自己示弱。",
    tags:["主导","果断","担当","强势"],
    scent:"🔥 黑咖啡",
    pool:["黑咖啡","苦艾酒","黑巧味","烟草香","焦糖酒"]},
  beta:{name:"贝塔",en:"BETA",emoji:"🤝",color:"#e8a878",
    slogan:"稳住秩序，做团队里的稳定轴",
    traits:"配合度高，擅长协调各方、找折中；遇事按部就班慢慢消化，不喜欢僵持冲突；务实稳重，是让人放心的配合者。",
    note:"稳定是你的长处，也要留意别一味退让，适当表达自己的立场和需求。",
    tags:["协调","稳重","务实","配合"],
    scent:"🍵 白桃茶",
    pool:["白桃茶","柠檬水","青草香","热牛奶","白茶味"]},
  omega:{name:"欧米伽",en:"OMEGA",emoji:"🌸",color:"#f0a8c4",
    slogan:"柔软敏感，把别人情绪放在心上",
    traits:"共情力强，习惯安抚身边人、优先照顾他人感受；害怕关系裂痕，容易优先妥协；渴望被偏爱和安全感，只在信任的人面前卸下防备。",
    note:"温柔值得被珍惜，别把所有情绪都自己接住，也要记得照顾自己的感受。",
    tags:["共情","柔软","敏感","渴望偏爱"],
    scent:"🍓 草莓奶",
    pool:["草莓奶","水蜜桃","甜荔枝","香草糖","茉莉茶"]},
  enigma:{name:"伊格玛",en:"ENIGMA",emoji:"🌙",color:"#9a90c0",
    slogan:"自成逻辑，游离在群体之外",
    traits:"习惯独来独往，不依附群体判断；不参与争辩，也不求被理解；情绪深埋心底，神秘疏离，按自己的直觉和规则行事。",
    note:"独立是你的保护色，若愿意偶尔敞开一点，别人才知道怎么靠近你。",
    tags:["独立","疏离","神秘","自成逻辑"],
    scent:"🌫️ 海盐味",
    pool:["海盐味","薄荷茶","松木香","黑加仑","冷泡茶"]}
};
/* 同分优先级：高到低 */
const PRIORITY = ["alpha","beta","omega","enigma"];

const QUESTIONS = [
  {q:"和人产生立场冲突时，OC 通常会？",opts:[
    {t:"坚持想法，争取话语权",f:"alpha"},
    {t:"不愿僵持，适度退让搁置矛盾",f:"beta"},
    {t:"害怕裂痕，优先妥协",f:"omega"},
    {t:"不参与争辩，不求对方理解",f:"enigma"}]},
  {q:"面对伤痛，OC 一贯的处理方式是？",opts:[
    {t:"独自硬扛，不外露脆弱",f:"alpha"},
    {t:"照常生活，让情绪慢慢平复",f:"beta"},
    {t:"只在信任的人面前流露难过",f:"omega"},
    {t:"深埋心底，几乎无人察觉",f:"enigma"}]},
  {q:"遭遇危机，OC 第一选择是？",opts:[
    {t:"牵头破局，承担最大风险",f:"alpha"},
    {t:"配合团队，稳住现有秩序",f:"beta"},
    {t:"安抚身边人情绪，优先照顾他人",f:"omega"},
    {t:"独自另寻出路，不依附群体判断",f:"enigma"}]},
  {q:"在群体里，OC 更常扮演？",opts:[
    {t:"拿主意、做决定的人",f:"alpha"},
    {t:"调和气氛、协调各方的人",f:"beta"},
    {t:"被照顾、依赖他人的人",f:"omega"},
    {t:"游离在外、独来独往的人",f:"enigma"}]},
  {q:"面对压力，OC 倾向于？",opts:[
    {t:"正面顶住，想办法压过去",f:"alpha"},
    {t:"按部就班，慢慢消化",f:"beta"},
    {t:"找人依靠，寻求安慰",f:"omega"},
    {t:"自己闷着，不和人说",f:"enigma"}]},
  {q:"别人受伤时，OC 会？",opts:[
    {t:"给方案，帮对方解决问题",f:"alpha"},
    {t:"陪着做事，提供实际支持",f:"beta"},
    {t:"先共情情绪，温柔安慰",f:"omega"},
    {t:"保持距离，不太会安慰人",f:"enigma"}]},
  {q:"做决定时，OC 更看重？",opts:[
    {t:"掌控局面和结果",f:"alpha"},
    {t:"稳妥、不引发矛盾",f:"beta"},
    {t:"大家的感受和关系",f:"omega"},
    {t:"自己的判断与直觉",f:"enigma"}]},
  {q:"被误解时，OC 通常？",opts:[
    {t:"当场澄清，夺回主动权",f:"alpha"},
    {t:"懒得争辩，清者自清",f:"beta"},
    {t:"委屈，但不轻易辩解",f:"omega"},
    {t:"懒得解释，随便别人怎么想",f:"enigma"}]},
  {q:"一段关系里，OC 需要？",opts:[
    {t:"主导权，被需要感",f:"alpha"},
    {t:"稳定安稳，彼此配合",f:"beta"},
    {t:"偏爱和安全感，被惦记",f:"omega"},
    {t:"自由空间，不被捆绑",f:"enigma"}]},
  {q:"团队意见不一时，OC？",opts:[
    {t:"拍板定调，推动执行",f:"alpha"},
    {t:"从中协调，找折中方案",f:"beta"},
    {t:"迁就多数，避免冲突",f:"omega"},
    {t:"保留意见，按自己想法走",f:"enigma"}]},
  {q:"情绪低落时，OC 最想？",opts:[
    {t:"自己扛过去，证明自己",f:"alpha"},
    {t:"做点事转移注意力",f:"beta"},
    {t:"被人陪着、被哄哄",f:"omega"},
    {t:"一个人待着，谁都别打扰",f:"enigma"}]},
  {q:"面对规则，OC 的态度？",opts:[
    {t:"必要时打破规则，只为结果",f:"alpha"},
    {t:"遵守秩序，按规则行事",f:"beta"},
    {t:"看氛围，不想惹别人不快",f:"omega"},
    {t:"我行我素，规则与我无关",f:"enigma"}]},
  {q:"朋友向 OC 倾诉，OC？",opts:[
    {t:"帮他分析利弊给建议",f:"alpha"},
    {t:"听着，陪着出主意",f:"beta"},
    {t:"跟着一起共情，安慰对方",f:"omega"},
    {t:"听归听，不太能接住情绪",f:"enigma"}]},
  {q:"OC 最反感别人？",opts:[
    {t:"软弱犹豫、不敢担事",f:"alpha"},
    {t:"制造冲突、破坏稳定",f:"beta"},
    {t:"冷漠疏离、不在乎自己",f:"omega"},
    {t:"干涉自己、试图掌控",f:"enigma"}]},
  {q:"对未来，OC 更想要？",opts:[
    {t:"掌控权、地位与成就",f:"alpha"},
    {t:"安稳、踏实的生活",f:"beta"},
    {t:"被爱、被稳稳接住",f:"omega"},
    {t:"自由、不受束缚的人生",f:"enigma"}]}
];

/* ============ 状态 ============ */
let current=0;
let answers=new Array(QUESTIONS.length).fill(-1);
const $=id=>document.getElementById(id);

/* 封面标签 */
const chipBox=$("chipBox");
PRIORITY.forEach(k=>{
  const d=TYPES[k];
  const c=document.createElement("span");
  c.className="chip"; c.style.background=d.color; c.textContent=d.en;
  chipBox.appendChild(c);
});

/* 全结果画廊 */
function renderGallery(){
  const box=$("galleryBox"); box.innerHTML="";
  PRIORITY.forEach(k=>{
    const d=TYPES[k];
    const el=document.createElement("div"); el.className="g-card";
    el.innerHTML=
      '<div class="g-banner" style="background:linear-gradient(155deg,'+d.color+','+shade(d.color,-14)+')">'+
        '<div class="g-emoji">'+d.emoji+'</div>'+
        '<div class="g-en">'+d.en+'</div>'+
      '</div>'+
      '<div class="g-body">'+
        '<div class="g-slogan">'+d.slogan+'</div>'+
        '<div class="g-traits">'+d.traits+'</div>'+
        '<div class="g-scent"><span class="g-scent-label">信息素</span><span class="g-scent-main">'+d.scent+'</span></div>'+
        '<div class="g-pool">'+d.pool.map(p=>"<span>"+p+"</span>").join("")+'</div>'+
      '</div>';
    box.appendChild(el);
  });
}

function showView(id){
  document.querySelectorAll(".screen").forEach(v=>v.classList.remove("active"));
  $(id).classList.add("active");
}
function openLock(){ $("keyErr").textContent=""; $("keyInput").value=""; showView("lock"); }
function tryUnlock(){
  if(($("keyInput").value||"").trim()===KEY){ renderGallery(); showView("gallery"); }
  else{ $("keyErr").textContent="密钥不正确，请重试"; }
}
function startQuiz(){ current=0; answers=new Array(QUESTIONS.length).fill(-1); renderQ(); showView("quiz"); }

function renderQ(){
  const item=QUESTIONS[current];
  $("progressText").textContent=(current+1)+" / "+QUESTIONS.length;
  $("trackFill").style.width=((current+1)/QUESTIONS.length*100)+"%";
  $("qTitle").textContent=item.q;
  $("qIndex").textContent="QUESTION "+String(current+1).padStart(2,"0");
  const box=$("optsBox"); box.innerHTML="";
  const keys=["A","B","C","D"];
  item.opts.forEach((o,i)=>{
    const b=document.createElement("button");
    b.className="opt"+(answers[current]===i?" sel":"");
    b.innerHTML='<span class="k">'+keys[i]+'</span>'+o.t;
    b.onclick=()=>{answers[current]=i;renderQ();};
    box.appendChild(b);
  });
  $("backBtn").style.visibility=current===0?"hidden":"visible";
  $("nextBtn").textContent=current===QUESTIONS.length-1?"查看结果":"下一题";
}
function prevQ(){ if(current>0){current--;renderQ();} }
function nextQ(){
  if(answers[current]===-1){return;}
  if(current<QUESTIONS.length-1){current++;renderQ();}
  else finish();
}

function finish(){
  const scores={}; PRIORITY.forEach(k=>scores[k]=0);
  QUESTIONS.forEach((item,qi)=>{ scores[item.opts[answers[qi]].f]+=1; });
  /* 找最高分；同分按优先级 */
  let best=null,bestScore=-1;
  PRIORITY.forEach(k=>{ if(scores[k]>bestScore){bestScore=scores[k];best=k;} });
  const d=TYPES[best];

  $("poster").style.background="linear-gradient(155deg,"+d.color+" 0%,"+shade(d.color,16)+" 55%,"+shade(d.color,-12)+" 100%)";
  $("rEmoji").textContent=d.emoji;
  $("rEn").textContent=d.en;
  $("rSlogan").textContent=d.slogan;
  const emoji=d.scent.split(" ")[0];
  const pick=d.pool[Math.floor(Math.random()*d.pool.length)];
  $("rScent").textContent="信息素 · "+emoji+" "+pick;
  $("rTraits").textContent=d.traits;
  $("rNote").textContent=d.note;
  $("rTags").innerHTML=d.tags.map(t=>"<span>"+t+"</span>").join("");
  showView("result");
}

function shade(hex,amt){
  let c=hex.replace("#","");
  let r=parseInt(c.slice(0,2),16),g=parseInt(c.slice(2,4),16),b=parseInt(c.slice(4,6),16);
  r=Math.max(0,Math.min(255,r+amt));g=Math.max(0,Math.min(255,g+amt));b=Math.max(0,Math.min(255,b+amt));
  return "#"+[r,g,b].map(x=>x.toString(16).padStart(2,"0")).join("");
}
</script>
</body>
</html>
