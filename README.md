<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>zxn.lol // access terminal</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#05070a;
    --panel:#080c11;
    --green:#38f58f;
    --green-dim:#1c7a49;
    --cyan:#4fd6ff;
    --magenta:#ff4fd8;
    --amber:#ffcc4f;
    --text:#c8ffd9;
    --muted:#3c5a49;
    --scan:rgba(56,245,143,.04);
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%}
  body{
    background:
      radial-gradient(120% 90% at 50% 0%, #0a1119 0%, var(--bg) 55%, #020304 100%);
    color:var(--text);
    font-family:'JetBrains Mono',ui-monospace,monospace;
    min-height:100%;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:24px;
    overflow-x:hidden;
    position:relative;
  }
  /* CRT scanlines + flicker */
  body::before{
    content:"";
    position:fixed;inset:0;pointer-events:none;z-index:9;
    background:repeating-linear-gradient(0deg,var(--scan) 0 2px,transparent 2px 4px);
    mix-blend-mode:screen;
  }
  body::after{
    content:"";position:fixed;inset:0;pointer-events:none;z-index:8;
    background:radial-gradient(140% 100% at 50% 50%,transparent 60%,rgba(0,0,0,.55) 100%);
  }
  @keyframes flicker{0%,100%{opacity:1}50%{opacity:.985}}
  .wrap{width:100%;max-width:720px;animation:flicker 6s infinite}

  .terminal{
    background:linear-gradient(180deg,rgba(8,14,20,.92),rgba(4,7,10,.96));
    border:1px solid var(--green-dim);
    border-radius:10px;
    box-shadow:0 0 0 1px rgba(56,245,143,.12),0 0 60px rgba(56,245,143,.10),inset 0 0 40px rgba(0,0,0,.6);
    overflow:hidden;
  }
  .bar{
    display:flex;align-items:center;gap:8px;
    padding:11px 14px;
    border-bottom:1px solid rgba(56,245,143,.15);
    background:rgba(56,245,143,.03);
  }
  .dot{width:11px;height:11px;border-radius:50%;background:#1b2a22;border:1px solid var(--green-dim)}
  .dot.r{background:#3a0f14;border-color:#ff4f5e}
  .dot.y{background:#3a3110;border-color:var(--amber)}
  .dot.g{background:#0f3a22;border-color:var(--green)}
  .bar .title{margin-left:8px;font-size:12px;color:var(--muted);letter-spacing:.5px}
  .bar .stamp{margin-left:auto;font-size:11px;color:var(--muted)}

  .screen{
    padding:22px 22px 26px;
    font-size:14.5px;
    line-height:1.7;
    min-height:420px;
  }
  .line{white-space:pre-wrap;word-break:break-word}
  .prompt{color:var(--green);font-weight:700}
  .prompt .u{color:var(--cyan)}
  .prompt .h{color:var(--magenta)}
  .cmd{color:#eafff2}
  .out{color:var(--text);opacity:.92}
  .ok{color:var(--green)}
  .key{color:var(--amber)}
  .comment{color:var(--muted)}
  a.link{
    color:var(--cyan);text-decoration:none;
    border-bottom:1px dotted var(--green-dim);
  }
  a.link:hover{color:var(--green);border-bottom-color:var(--green)}
  a.link:focus-visible{outline:2px solid var(--green);outline-offset:3px}

  .banner{color:var(--green);font-weight:700;line-height:1.15;font-size:12px;text-shadow:0 0 12px rgba(56,245,143,.5)}
  .cursor{
    display:inline-block;width:9px;height:16px;
    background:var(--green);vertical-align:-2px;
    box-shadow:0 0 8px var(--green);
    animation:blink 1s steps(1) infinite;
  }
  @keyframes blink{50%{opacity:0}}

  .status{
    display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
    gap:8px;margin:6px 0 2px;
  }
  .cell{border:1px solid rgba(56,245,143,.18);border-radius:6px;padding:8px 10px;background:rgba(56,245,143,.02)}
  .cell .k{font-size:10.5px;color:var(--muted);text-transform:uppercase;letter-spacing:1px}
  .cell .v{font-size:14px;color:var(--green)}

  @media (max-width:520px){.screen{font-size:13px;padding:16px}.banner{font-size:9px}}
  @media (prefers-reduced-motion:reduce){
    .cursor{animation:none}.wrap{animation:none}
  }
  .hint{margin-top:14px;text-align:center;font-size:11px;color:var(--muted)}
</style>
</head>
<body>
  <div class="wrap">
    <div class="terminal">
      <div class="bar">
        <span class="dot r"></span><span class="dot y"></span><span class="dot g"></span>
        <span class="title">root@zxn.lol: ~/profile</span>
        <span class="stamp" id="stamp"></span>
      </div>
      <div class="screen" id="screen"></div>
    </div>
    <div class="hint">// data pulled from your repo README — edit the CONFIG block to change it</div>
  </div>

<script>
/* ==========================================================
   CONFIG — change everything here. This is your data profile.
   ========================================================== */
const CONFIG = {
  handle: "mrzxn",
  domain: "zxn.lol",
  role: "// developer & producer",
  tagline: "The Vibe Coder",
  status: "ONLINE",
  bio: "Vibe coder at the intersection of code and creativity.",
  interests: [
    { k: "focus",  v: "development" },
    { k: "sound",  v: "music production" },
    { k: "chain",  v: "crypto projects" },
    { k: "idle",   v: "gaming" },
  ],
  skills: ["html5", "css3", "javascript", "music production", "crypto", "gaming"],
  links: [
    { label: "telegram",  handle: "@Noodle_cup",       url: "https://t.me/Noodle_cup" },
    { label: "youtube",   handle: "@AnotherLightbro",  url: "https://youtube.com/@AnotherLightbro" },
    { label: "tiktok",    handle: "@mrzxn6",           url: "https://tiktok.com/@mrzxn6" },
    { label: "discord",   handle: "@onezdev",          url: "https://discord.com/users/onezdev" },
    { label: "github",    handle: "@MrZXN777",         url: "https://github.com/MrZXN777" },
  ],
};
/* ========================================================== */

const BANNER =
"███████╗██╗  ██╗███╗   ██╗   ██╗      ██████╗ ██╗\n"+
"╚══███╔╝╚██╗██╔╝████╗  ██║   ██║     ██╔═══██╗██║\n"+
"  ███╔╝  ╚███╔╝ ██╔██╗ ██║   ██║     ██║   ██║██║\n"+
" ███╔╝   ██╔██╗ ██║╚██╗██║   ██║     ██║   ██║██║\n"+
"███████╗██╔╝ ██╗██║ ╚████║   ███████╗╚██████╔╝███████╗\n"+
"╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝   ╚══════╝ ╚═════╝ ╚══════╝";

const screen = document.getElementById('screen');
const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
document.getElementById('stamp').textContent = new Date().toISOString().slice(0,19).replace('T',' ');

const wait = ms => new Promise(r => setTimeout(r, reduce ? 0 : ms));

function el(cls){ const d=document.createElement('div'); d.className=cls; screen.appendChild(d); return d; }

async function type(node, text, speed=14){
  if(reduce){ node.innerHTML = text; return; }
  for(let i=0;i<text.length;i++){
    node.textContent += text[i];
    await wait(speed + (Math.random()*10|0));
  }
}

function promptHTML(){
  return '<span class="prompt"><span class="u">'+CONFIG.handle+'</span>@<span class="h">'+CONFIG.domain+'</span>:~$ </span>';
}

async function command(cmd, render){
  const line = el('line');
  line.innerHTML = promptHTML() + '<span class="cursor" id="c"></span>';
  const cur = line.querySelector('#c');
  const buf = document.createElement('span'); buf.className='cmd';
  line.insertBefore(buf, cur);
  await wait(280);
  await type(buf, cmd, 26);
  cur.remove();
  await wait(220);
  render && render();
  await wait(160);
}

function out(html, cls='out'){ const d=el('line '+cls); d.innerHTML=html; }

async function boot(){
  const b = el('line banner'); 
  if(reduce){ b.textContent = BANNER; } else { await type(b, BANNER, 3); }
  out('<span class="comment">secure shell established · '+CONFIG.domain+' · access granted</span>');
  out('&nbsp;');

  await command('whoami', ()=>{
    out('<span class="ok">'+CONFIG.handle+'</span> <span class="comment">'+CONFIG.role+'</span>');
  });

  await command('cat ./profile.json', ()=>{
    out('{');
    out('&nbsp;&nbsp;"status":&nbsp;&nbsp;"<span class="ok">'+CONFIG.status+'</span>",');
    out('&nbsp;&nbsp;"alias":&nbsp;&nbsp;&nbsp;"<span class="key">'+CONFIG.tagline+'</span>",');
    out('&nbsp;&nbsp;"bio":&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"'+CONFIG.bio+'"');
    out('}');
  });

  await command('cat ./interests', ()=>{
    const grid = el('status');
    CONFIG.interests.forEach(s=>{
      const c=document.createElement('div'); c.className='cell';
      c.innerHTML='<div class="k">'+s.k+'</div><div class="v">'+s.v+'</div>';
      grid.appendChild(c);
    });
  });

  await command('stack --list', ()=>{
    out('<span class="ok">['+CONFIG.skills.length+' loaded]</span> '+
      CONFIG.skills.map(s=>'<span class="key">'+s+'</span>').join(' <span class="comment">·</span> '));
  });

  await command('ls ./links/', ()=>{
    CONFIG.links.forEach(l=>{
      out('<span class="comment">→</span> <a class="link" href="'+l.url+'" target="_blank" rel="noopener">'+
        l.label+'</a> <span class="comment">'+l.handle+'</span>');
    });
  });

  const last = el('line');
  last.innerHTML = promptHTML() + '<span class="cursor"></span>';
}
boot();
</script>
</body>
</html>
