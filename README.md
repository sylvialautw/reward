<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Star Teams Reward Board</title>
<meta name="claude:search" content="A cute classroom points board for young learners. Teams of four students sit together on desk cards with animal buddies that can be dragged around the room plan; the teacher taps a team to give +1, +5 or +10 points, which sets off stars, hearts, confetti, rainbows and sounds. Includes a class goal jar, team levels, a lucky team picker, rankings, star students and name setup for several classes. Like a group sticker chart or class reward dojo.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@600;800&family=Nunito:wght@600;800;900&display=swap">
<style>
/* VOICE: playful, warm and big enough to read from the back of a Primary One classroom
   IDEA: a sunny playmat sticker chart; each team is a desk island with its own animal buddy
   PICTURE: the board itself, full screen, desks you drag like the real tables in the room
   COLOUR and TYPE: sky blue field, sunshine yellow, bubblegum pink; a starry night in dark. Baloo 2 + Nunito
   LAYOUT: slim top bar with the goal jar and tools, the board fills everything below */
:root{color-scheme:light dark;--sky:light-dark(#aee0ff,#1c1a4d);--sky2:light-dark(#e9f8ff,#302c78);--ink:light-dark(#2b2452,#f6f3ff);--soft:light-dark(#5f5888,#c3bdf0);--card:light-dark(#ffffff,#2d2a66);--line:light-dark(#2b2452,#0d0b2b);--sun:#ffd23f;--pink:#ff5fa2;--mint:#6fe0b4;--hill:light-dark(#93dc72,#2d6a5a);--hill2:light-dark(#71c95c,#22564b);--glass:light-dark(rgb(255 255 255/.8),rgb(32 29 86/.85));--field:light-dark(#fff,#201d52)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
html,body{margin:0;min-height:100%}
body{background:linear-gradient(var(--sky2),var(--sky) 75%);background-attachment:fixed;color:var(--ink);font:700 16px/1.4 Nunito,system-ui,"PingFang HK","Microsoft JhengHei",sans-serif;overflow-x:clip;-webkit-tap-highlight-color:transparent}
h1,h2,h3,.bub{font-family:"Baloo 2",Nunito,system-ui,"PingFang HK","Microsoft JhengHei",sans-serif;font-weight:800;margin:0;line-height:1.05}
button{font:inherit;color:inherit;cursor:pointer}
:focus-visible{outline:4px solid var(--pink);outline-offset:3px}
[hidden]{display:none!important}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><clipPath id="mfc"><circle cx="50" cy="58" r="32.4"/></clipPath></svg>

<style>
.top{position:sticky;top:0;z-index:20;display:flex;align-items:center;gap:10px 14px;flex-wrap:wrap;padding:10px max(2vw,12px);background:var(--glass);backdrop-filter:blur(8px);border-bottom:3px solid light-dark(#fff,#4a4596)}
.brand{display:flex;align-items:center;gap:10px}
.brand h1{font-size:clamp(26px,2.6vw,38px);white-space:nowrap}
.brand h1 i{font-style:normal;color:var(--pink)}
.cls{border:3px solid var(--line);background:var(--sun);color:#2b2452;border-radius:999px;padding:4px 16px;font:800 19px "Baloo 2",sans-serif;min-height:44px;box-shadow:0 3px 0 var(--line)}
.jar{display:flex;align-items:center;gap:8px;margin-inline:auto;border:0;background:transparent;padding:2px 10px;border-radius:18px;text-align:left}
.jar svg{width:44px;height:54px;flex:none;overflow:visible}
.jar b{display:block;font:800 22px/1 "Baloo 2",sans-serif;white-space:nowrap}
.jar small{color:var(--soft);font-size:14px}
.jar.full b{color:var(--pink)}
.tools{display:flex;gap:7px;flex-wrap:wrap}
.tb{display:inline-flex;align-items:center;gap:6px;min-height:46px;min-width:46px;justify-content:center;padding:6px 12px;border-radius:15px;border:3px solid var(--line);background:var(--card);box-shadow:0 4px 0 var(--line);font-weight:900;white-space:nowrap}
.tb:active{transform:translateY(3px);box-shadow:0 1px 0 var(--line)}
.tb svg{width:22px;height:22px;flex:none;fill:none;stroke:currentColor;stroke-width:2.3;stroke-linecap:round;stroke-linejoin:round}
.tb.y{background:var(--sun);color:#2b2452}.tb.pk{background:var(--pink);color:#fff}.tb.on{background:var(--mint);color:#2b2452}
.tb.sv.ok{background:var(--mint);color:#2b2452}.tb.sv.saving,.tb.sv.connecting{background:var(--field)}.tb.sv.fail{background:#ff6b6b;color:#fff}.tb.sv.local{background:var(--sun);color:#2b2452}
@media(max-width:1180px){.tb span{display:none}.tb{padding:6px 9px}.tb.sv span{display:inline;font-size:14px}}
@media(max-width:700px){.jar{order:3;margin:0}.tools{order:2;margin-left:auto}}
</style>
<header class="top">
  <div class="brand"><h1>Star <i>Teams</i></h1><button class="cls" id="clsBtn" title="Switch class">P.1A</button></div>
  <button class="jar" id="jarBtn" title="Class goal">
    <svg viewBox="0 0 46 56" aria-hidden="true"><defs><clipPath id="jc"><path d="M8 15h30v33a7 7 0 0 1-7 7H15a7 7 0 0 1-7-7z"/></clipPath></defs>
      <g clip-path="url(#jc)"><rect id="jarFill" x="0" y="55" width="46" height="60" fill="#ffd23f"/><g id="jarStars" fill="#fff" opacity=".85"><circle cx="16" cy="44" r="2"/><circle cx="28" cy="38" r="2.4"/><circle cx="22" cy="50" r="1.7"/><circle cx="33" cy="48" r="1.6"/></g></g>
      <path d="M8 15h30v33a7 7 0 0 1-7 7H15a7 7 0 0 1-7-7z" fill="none" stroke="currentColor" stroke-width="3"/><rect x="5" y="6" width="36" height="9" rx="4" fill="#ff5fa2" stroke="currentColor" stroke-width="3"/></svg>
    <div><b id="jarNum">0 / 500</b><small id="jarTxt">Class party</small></div>
  </button>
  <div class="tools">
    <button class="tb sv connecting" id="saveBtn" title="Saving"><svg viewBox="0 0 24 24"></svg><span>Connecting…</span></button>
    <button class="tb y" id="luckyBtn" title="Pick a lucky team"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="8.5" cy="8.5" r="1.2" fill="currentColor"/><circle cx="15.5" cy="15.5" r="1.2" fill="currentColor"/><circle cx="12" cy="12" r="1.2" fill="currentColor"/><circle cx="15.5" cy="8.5" r="1.2" fill="currentColor"/><circle cx="8.5" cy="15.5" r="1.2" fill="currentColor"/></svg><span>Lucky team</span></button>
    <button class="tb pk" id="allBtn" title="Give every team +5"><svg viewBox="0 0 24 24"><path d="M12 2.5l2.9 6.2 6.8.7-5.1 4.6 1.5 6.7L12 17.3l-6.1 3.4 1.5-6.7-5.1-4.6 6.8-.7z"/></svg><span>Everyone +5</span></button>
    <button class="tb" id="undoBtn" title="Undo last"><svg viewBox="0 0 24 24"><path d="M9 14 4 9l5-5"/><path d="M4 9h10.5a5.5 5.5 0 0 1 0 11H11"/></svg><span>Undo</span></button>
    <button class="tb" id="rankBtn" title="Rankings"><svg viewBox="0 0 24 24"><path d="M8 21h8M12 17v4M7 4h10v5a5 5 0 0 1-10 0zM17 5h3v2a3 3 0 0 1-3 3M7 5H4v2a3 3 0 0 0 3 3"/></svg><span>Rankings</span></button>
    <button class="tb" id="soundBtn" title="Sound on/off"><svg viewBox="0 0 24 24"><path d="M11 5 6 9H3v6h3l5 4z"/><path class="w" d="M15.5 8.5a5 5 0 0 1 0 7M18.5 5.5a9 9 0 0 1 0 13"/><path class="m" d="M16 9l5 6M21 9l-5 6"/></svg></button>
    <button class="tb" id="fsBtn" title="Full screen"><svg viewBox="0 0 24 24"><path d="M4 9V4h5M20 9V4h-5M4 15v5h5M20 15v5h-5"/></svg></button>
    <button class="tb" id="toolBtn" title="Teacher tools"><svg viewBox="0 0 24 24"><path d="M4 20h4L19 9l-4-4L4 16z"/><path d="M13.5 6.5l4 4"/></svg><span>Teacher tools</span></button>
  </div>
</header>

<style>
.board{position:relative;height:calc(100dvh - 76px);min-height:560px;overflow:hidden}
.scene{position:absolute;inset:0;pointer-events:none;overflow:hidden}
.scene svg{position:absolute}
.hills{left:0;bottom:0;width:100%;height:24%}
.sunm{top:14px;right:2.5vw;width:110px;height:110px}
.sunm .rays{transform-origin:50px 50px;animation:spin 30s linear infinite;stroke:light-dark(#ffd23f,transparent)}
.cloud{width:180px;height:70px;fill:light-dark(#fff,#4b468f);opacity:.9;animation:drift linear infinite}
.twinkle circle{fill:light-dark(transparent,#fff);animation:tw 3s ease-in-out infinite alternate}
@keyframes drift{from{transform:translateX(-220px)}to{transform:translateX(calc(100vw + 40px))}}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes tw{to{opacity:.25}}
#teams{position:absolute;inset:0}
.ebar{position:absolute;left:50%;top:12px;transform:translateX(-50%);z-index:6;display:flex;gap:12px;align-items:center;background:var(--sun);color:#2b2452;border:3px solid var(--line);border-radius:999px;padding:6px 8px 6px 18px;box-shadow:0 4px 0 var(--line);font-weight:900;width:max-content;max-width:94%}
.ebar button{border:3px solid var(--line);border-radius:999px;background:#fff;color:#2b2452;padding:4px 14px;min-height:40px;font-weight:900}
.chip{position:fixed;left:50%;bottom:14px;transform:translateX(-50%);z-index:15;display:flex;gap:10px;align-items:center;background:var(--card);border:3px solid var(--line);border-radius:999px;padding:6px 8px 6px 18px;box-shadow:0 4px 0 var(--line);font-size:15px;width:max-content;max-width:94%}
.chip button{border:0;border-radius:999px;background:var(--pink);color:#fff;padding:6px 14px;min-height:40px;font-weight:900}
.load{position:absolute;inset:0;display:grid;place-items:center;font:800 28px "Baloo 2",sans-serif}
</style>
<main class="board" id="board">
  <div class="scene" aria-hidden="true">
    <svg class="sunm" viewBox="0 0 100 100"><g class="rays" stroke-width="6" stroke-linecap="round"><path d="M50 4v12M50 84v12M4 50h12M84 50h12M17 17l9 9M74 74l9 9M17 83l9-9M74 26l9-9"/></g><circle cx="50" cy="50" r="26" style="fill:light-dark(#ffd23f,#fff3c4)" stroke="#2b2452" stroke-width="3"/><circle cx="42" cy="48" r="3" fill="#2b2452"/><circle cx="58" cy="48" r="3" fill="#2b2452"/><path d="M43 58q7 6 14 0" fill="none" stroke="#2b2452" stroke-width="3" stroke-linecap="round"/></svg>
    <svg class="twinkle" style="inset:0;width:100%;height:70%" viewBox="0 0 100 60" preserveAspectRatio="none"><circle cx="8" cy="8" r=".35"/><circle cx="22" cy="18" r=".3" style="animation-delay:1s"/><circle cx="40" cy="6" r=".3"/><circle cx="63" cy="14" r=".35" style="animation-delay:.6s"/><circle cx="82" cy="30" r=".3"/><circle cx="51" cy="28" r=".25" style="animation-delay:1.6s"/><circle cx="93" cy="44" r=".3"/><circle cx="12" cy="40" r=".3" style="animation-delay:2s"/></svg>
    <svg class="cloud" style="top:8%;animation-duration:85s;animation-delay:-20s" viewBox="0 0 180 70"><path d="M30 62a24 24 0 0 1 6-47 30 30 0 0 1 56-6 26 26 0 0 1 46 12 22 22 0 0 1 12 41z"/></svg>
    <svg class="cloud" style="top:30%;width:130px;animation-duration:110s;animation-delay:-70s" viewBox="0 0 180 70"><path d="M30 62a24 24 0 0 1 6-47 30 30 0 0 1 56-6 26 26 0 0 1 46 12 22 22 0 0 1 12 41z"/></svg>
    <svg class="cloud" style="top:55%;width:110px;opacity:.6;animation-duration:140s;animation-delay:-40s" viewBox="0 0 180 70"><path d="M30 62a24 24 0 0 1 6-47 30 30 0 0 1 56-6 26 26 0 0 1 46 12 22 22 0 0 1 12 41z"/></svg>
    <svg class="hills" viewBox="0 0 1000 200" preserveAspectRatio="none"><path d="M0 90C160 20 330 40 470 95S800 150 1000 60V200H0z" style="fill:var(--hill)"/><path d="M0 150C220 95 420 120 600 150S880 120 1000 130V200H0z" style="fill:var(--hill2)"/><g fill="#fff" opacity=".8"><circle cx="120" cy="150" r="5"/><circle cx="350" cy="165" r="4"/><circle cx="640" cy="170" r="5"/><circle cx="860" cy="160" r="4"/></g><g fill="#ff8fc0"><circle cx="120" cy="150" r="2.2"/><circle cx="640" cy="170" r="2.2"/></g></svg>
  </div>
  <div class="ebar" id="ebar" hidden>Editing: tap a team to change names, buddy or colour <button id="ebarDone">Done</button></div>
  <div id="teams"></div>
</main>
<div class="chip" id="sampleChip" hidden>These are made-up sample names <button id="sampleBtn">Put in my class</button></div>

<style>
.team{--c:#ff7a6b;--cw:clamp(185px,min(17.5vw,27vh),300px);position:absolute;left:min(calc(var(--x)*1%),calc(100% - var(--cw) - 10px));top:min(calc(var(--y)*1%),calc(100% - var(--h,.86)*var(--cw) - 10px));width:var(--cw);touch-action:none;user-select:none;-webkit-user-select:none;cursor:grab;z-index:2;font-size:calc(var(--cw)*.072)}
.team.dragging{z-index:9;cursor:grabbing}
.team.dragging .deck{transform:rotate(-3deg) scale(1.06);box-shadow:0 calc(var(--cw)*.03) 0 var(--line),0 30px 40px rgb(0 0 0/.25)}
.deck{position:relative;background:var(--card);border:4px solid var(--line);border-radius:calc(var(--cw)*.09);box-shadow:0 calc(var(--cw)*.03) 0 var(--line),0 12px 24px rgb(20 10 60/.16);transition:transform .2s}
.hd{display:flex;align-items:center;gap:.3em;background:var(--c);border-radius:calc(var(--cw)*.075) calc(var(--cw)*.075) 0 0;padding:.25em .45em .25em 0;border-bottom:4px solid var(--line);min-height:calc(var(--cw)*.24)}
.buddy{width:calc(var(--cw)*.32);height:calc(var(--cw)*.32);flex:none;margin:calc(var(--cw)*-.13) 0 calc(var(--cw)*-.02) calc(var(--cw)*-.05);animation:bob 3s ease-in-out infinite;animation-delay:var(--d,0s);filter:drop-shadow(0 3px 0 rgb(0 0 0/.12))}
.buddy svg{width:100%;height:100%;display:block;overflow:visible}
.buddy .eh,.buddy.happy .eo{display:none}.buddy.happy .eh{display:inline}
.buddy.happy{animation:hop .35s ease-in-out 4 alternate}
@keyframes bob{50%{transform:translateY(-5px) rotate(-3deg)}}
@keyframes hop{to{transform:translateY(-22%) rotate(8deg) scale(1.1)}}
.hd h3{flex:1;font-size:1.08em;line-height:1;color:#2b2452;overflow:hidden;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow-wrap:anywhere}
.pts{background:#fff;color:#2b2452;border:3px solid var(--line);border-radius:999px;padding:0 .45em;text-align:center;line-height:1;min-width:2.4em}
.pts b{display:block;font:800 1.85em/1.15 "Baloo 2",sans-serif}
.desks{display:grid;grid-template-columns:1fr 1fr;gap:.32em;padding:.45em}
.seat{position:relative;display:grid;place-items:center;height:calc(var(--cw)*.17);padding:0 .3em;border:3px solid var(--line);border-radius:calc(var(--cw)*.045);background:color-mix(in srgb,var(--c) 22%,var(--card));font-weight:900;font-size:1.08em;overflow:hidden}
.seat span{max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.seat.empty{border-style:dashed;color:var(--soft);font-weight:700;background:transparent}
.seat i{position:absolute;right:-1px;top:-1px;font:900 .62em/1 Nunito,sans-serif;font-style:normal;background:var(--sun);color:#2b2452;border-radius:0 0 0 8px;padding:2px 5px 3px}
.lv{display:flex;align-items:center;gap:.4em;padding:0 .55em .5em;font-size:.72em;color:var(--soft);white-space:nowrap}
.lv b{color:var(--ink)}
.bar{flex:1;height:.95em;border:2.5px solid var(--line);border-radius:999px;background:var(--field);overflow:hidden}
.bar i{display:block;height:100%;background:repeating-linear-gradient(45deg,var(--c) 0 8px,color-mix(in srgb,var(--c) 70%,#fff) 8px 16px);border-radius:999px;transition:width .7s cubic-bezier(.3,1.4,.5,1)}
.crown{position:absolute;width:calc(var(--cw)*.22);right:calc(var(--cw)*.06);top:calc(var(--cw)*-.15);z-index:3;animation:bob 2s ease-in-out infinite;display:none}
.team.lead .crown{display:block}
.team.spot .deck{transform:scale(1.07);box-shadow:0 0 0 8px var(--sun),0 0 0 16px rgb(255 210 63/.4),0 calc(var(--cw)*.03) 0 var(--line)}
body.editing .team{cursor:pointer}body.editing .deck{border-style:dashed}
@media(max-width:700px){
 .board{height:auto;min-height:calc(100dvh - 130px);overflow:visible}
 #teams{position:relative;display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:44px 18px;padding:70px 14px 110px;justify-items:center}
 .team{position:relative;left:auto;top:auto;--cw:min(88vw,290px);touch-action:manipulation}
 .scene .hills{position:fixed}
}
</style>

<style>
.veil{position:fixed;inset:0;z-index:40;background:rgb(25 18 70/.5);display:grid;place-items:center;padding:14px;overflow:auto}
.sheet{position:relative;width:min(620px,100%);max-height:calc(100dvh - 28px);overflow:auto;background:var(--card);border:4px solid var(--line);border-radius:30px;box-shadow:0 10px 0 var(--line);padding:22px clamp(16px,3vw,28px) 24px;animation:pop .38s cubic-bezier(.3,1.6,.5,1)}
@keyframes pop{from{transform:scale(.6);opacity:0}}
.sheet h2{font-size:clamp(28px,4vw,38px)}
.sheet p{margin:.4em 0}
.sheet .sub{color:var(--soft)}
.x{position:absolute;right:14px;top:14px;width:46px;height:46px;border-radius:50%;border:3px solid var(--line);background:var(--card);font:900 24px/1 Nunito,sans-serif}
.awh{display:flex;align-items:center;gap:14px;padding-right:50px}
.awh .buddy{width:96px;height:96px;margin:0}
.awb{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px;margin:20px 0 14px}
.ab{position:relative;min-height:140px;border:4px solid var(--line);border-radius:28px;box-shadow:0 7px 0 var(--line);font:800 clamp(44px,7vw,60px)/1 "Baloo 2",sans-serif;color:#2b2452;overflow:hidden;transition:transform .08s}
.ab small{display:block;font:900 15px/1.2 Nunito,sans-serif;margin-top:4px}
.ab:active{transform:translateY(5px);box-shadow:0 2px 0 var(--line)}
.ab svg{position:absolute;width:30px;fill:#fff;opacity:.6}
.a1{background:var(--mint)}.a5{background:var(--sun)}.a10{background:var(--pink);color:#fff}
.mem{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px}
.mem button{border:3px solid var(--line);border-radius:999px;padding:6px 14px;min-height:46px;background:color-mix(in srgb,var(--c) 25%,var(--card));font-weight:900;font-size:17px}
.mem button span{color:#b07800;margin-left:4px}
:root[data-theme=dark] .mem button span{color:var(--sun)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]) .mem button span{color:var(--sun)}}
.row{display:flex;gap:10px;flex-wrap:wrap;margin-top:16px;align-items:center}
.row .grow{flex:1}
.btn{min-height:48px;padding:8px 18px;border-radius:15px;border:3px solid var(--line);background:var(--card);box-shadow:0 4px 0 var(--line);font-weight:900}
.btn:active{transform:translateY(3px);box-shadow:0 1px 0 var(--line)}
.btn.pri{background:var(--sun);color:#2b2452}.btn.bad{background:#ff6b6b;color:#fff}.btn.sm{min-height:42px;padding:4px 12px;font-size:14px}
label.f{display:block;margin-top:14px;font-weight:900}
input[type=text],input[type=number],textarea,select{display:block;width:100%;margin-top:6px;font:700 16px Nunito,sans-serif;padding:10px 12px;border:3px solid var(--line);border-radius:13px;background:var(--field);color:var(--ink)}
textarea{min-height:170px;resize:vertical}
.chk{display:flex;gap:10px;align-items:center;margin-top:12px;min-height:40px}.chk input{width:24px;height:24px;accent-color:var(--pink)}
.seats{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.pick{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));gap:6px;margin-top:6px}
.pick button{aspect-ratio:1;border:3px solid transparent;border-radius:16px;background:var(--field);padding:4px}
.pick button[aria-pressed=true]{border-color:var(--line);background:var(--sun)}
.pick svg{width:100%;height:100%;display:block}
.sw button{border-radius:50%;border:3px solid var(--line)}.sw button[aria-pressed=true]{box-shadow:0 0 0 4px var(--card),0 0 0 7px var(--line)}
@media(max-width:520px){.pick{grid-template-columns:repeat(4,minmax(0,1fr))}.ab{min-height:110px}.awh .buddy{width:70px;height:70px}}
.tl{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:10px;margin-top:16px}
.tl button{display:flex;gap:12px;align-items:center;text-align:left;border:3px solid var(--line);border-radius:18px;background:var(--field);padding:10px 12px;min-height:64px;box-shadow:0 4px 0 var(--line)}
.tl button:active{transform:translateY(3px);box-shadow:0 1px 0 var(--line)}
.tl b{display:block;font-size:17px}.tl small{display:block;color:var(--soft);font-weight:700;font-size:13.5px}
.tl .dot{width:38px;height:38px;flex:none;border-radius:12px;border:3px solid var(--line);display:grid;place-items:center;font:900 18px "Baloo 2",sans-serif;color:#2b2452}
.rk{list-style:none;padding:0;margin:16px 0 0;display:grid;gap:10px}
.rk li{display:grid;grid-template-columns:44px 56px minmax(0,1fr);gap:10px;align-items:center}
.rk .md{width:44px;height:44px;border-radius:50%;border:3px solid var(--line);display:grid;place-items:center;font:800 22px "Baloo 2",sans-serif;background:var(--field);color:var(--ink)}
.rk li:nth-child(1) .md{background:#ffd23f;color:#2b2452}.rk li:nth-child(2) .md{background:#dfe6f2;color:#2b2452}.rk li:nth-child(3) .md{background:#f0a868;color:#2b2452}
.rk .buddy{width:56px;height:56px;margin:0}
.rk .nm{display:flex;justify-content:space-between;gap:8px;font-weight:900}
.rk .nm span:last-child{font:800 20px/1 "Baloo 2",sans-serif}
.rk .bar{height:18px;margin-top:4px}
.cl{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
.cl button{border:3px solid var(--line);border-radius:999px;background:var(--field);padding:6px 16px;min-height:46px;font:800 18px "Baloo 2",sans-serif}
.cl button[aria-current=true]{background:var(--sun);color:#2b2452}
.mini{font-size:13.5px;color:var(--soft);margin-top:10px}
</style>
<div class="veil" id="veil" hidden><div class="sheet" id="sheet" role="dialog" aria-modal="true"></div></div>

<style>
#fx{position:fixed;inset:0;z-index:55;pointer-events:none;overflow:hidden}
.p{position:fixed;left:0;top:0;will-change:transform,opacity}
.p svg{width:100%;height:100%;display:block;overflow:visible}
.p i{display:block;width:100%;height:60%;border-radius:3px}
.ft{position:fixed;font:800 60px/1 "Baloo 2",sans-serif;color:var(--sun);-webkit-text-stroke:4px #2b2452;paint-order:stroke fill;text-shadow:0 6px 0 #2b2452;white-space:nowrap;transform:translate(-50%,-50%)}
.ring{position:fixed;border:7px solid var(--sun);border-radius:50%}
.party{position:fixed;inset:0;z-index:60;display:grid;place-items:center;padding:20px;background:radial-gradient(circle,rgb(255 225 110/.55),rgb(30 18 80/.6));cursor:pointer}
.pc{--c:#ffd23f;text-align:center;background:var(--card);border:5px solid var(--line);border-radius:40px;padding:26px clamp(22px,5vw,56px) 30px;box-shadow:0 12px 0 var(--line);animation:pop .55s cubic-bezier(.3,1.7,.5,1);max-width:min(760px,94vw)}
.pc .art{width:clamp(130px,18vw,200px);height:clamp(130px,18vw,200px);margin:calc(clamp(130px,18vw,200px)*-.6) auto 4px}
.pc .art .buddy,.pc .art>svg{width:100%;height:100%;margin:0}
.pc h2{font-size:clamp(46px,8vw,96px);background:linear-gradient(transparent 62%,color-mix(in srgb,var(--c) 75%,transparent) 62%);display:inline;padding:0 .15em}
.pc p{font-size:clamp(18px,2.4vw,26px);margin:.5em 0 0}
.toast{position:fixed;left:50%;bottom:70px;transform:translateX(-50%);z-index:45;display:flex;gap:12px;align-items:center;background:#2b2452;color:#fff;border-radius:999px;padding:8px 8px 8px 20px;font-weight:900;box-shadow:0 6px 18px rgb(0 0 0/.25);animation:pop .3s;width:max-content;max-width:94%}
.toast button{border:0;border-radius:999px;background:var(--sun);color:#2b2452;padding:6px 14px;min-height:40px;font-weight:900}
</style>
<div id="fx" aria-hidden="true"></div>
<div class="party" id="party" hidden role="status"></div>
<div class="toast" id="toast" hidden role="status"></div>

<script>
{
const $=s=>document.querySelector(s);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const RM=matchMedia('(prefers-reduced-motion: reduce)').matches;
const isMobile=()=>matchMedia('(max-width:700px)').matches;
const wait=ms=>new Promise(r=>setTimeout(r,ms));
const uid=()=>Math.random().toString(36).slice(2,10);
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
const COLORS=['#ff7a6b','#ffa53d','#ffd23f','#4fd1a5','#4cb8ff','#a58bff','#ff7eb9','#2ec4c4'];
const KINDS=['cat','bear','bunny','frog','chick','panda','fox','pig'];
const KNAME={cat:'Kitty',bear:'Bear',bunny:'Bunny',frog:'Froggy',chick:'Chick',panda:'Panda',fox:'Fox',pig:'Piggy'};
const BODY={cat:'#ffb86b',bear:'#c99368',bunny:'#f6f1ff',frog:'#86dc5f',chick:'#ffe04a',panda:'#ffffff',fox:'#ff8c42',pig:'#ffb6c9'};
const POS=[[4,20],[27,3],[53,19],[77,35],[29,40],[4,58],[55,56],[30,76]];
const SAMPLE=[['Amy','Ben','Chloe','Dylan'],['Ella','Felix','Grace','Hugo'],['Ivy','Jayden','Kayla','Lucas'],['Mia','Nathan','Olivia','Ryan'],['Sophie','Tim','Una','Victor'],['Wing','Yan','Zoe','Aaron'],['Bella','Carson','Daisy','Ethan'],['Fiona','Gabriel','Hailey','Isaac']];
const SHAPE={star:'M12 1.5l3.1 6.6 7.2.8-5.4 4.9 1.5 7.1L12 17.3l-6.4 3.6 1.5-7.1L1.7 8.9l7.2-.8z',heart:'M12 21s-7.6-4.6-9.7-9.1C.8 8.4 3 4.4 6.7 4.4c2.2 0 3.7 1.2 5.3 3.1 1.6-1.9 3.1-3.1 5.3-3.1 3.7 0 5.9 4 4.4 7.5C19.6 16.4 12 21 12 21z',spark:'M12 1c1 6.2 4.8 10 11 11-6.2 1-10 4.8-11 11-1-6.2-4.8-10-11-11 6.2-1 10-4.8 11-11z'};
const FXC=['#ffd23f','#ff5fa2','#4cb8ff','#6fe0b4','#a58bff','#ffa53d','#ff7a6b'];
const pal=()=>FXC[Math.floor(Math.random()*FXC.length)];
const safeC=c=>/^#[0-9a-f]{6}$/i.test(c||'')?c:COLORS[0];
const safeK=k=>BODY[k]?k:'cat';
const num=(v,d=0)=>Number.isFinite(+v)?+v:d;

function mascot(k){k=safeK(k);const b=BODY[k],o='#2b2452',S=`stroke="${o}" stroke-width="3.2" stroke-linejoin="round"`;let back='',mid='',front='',ey=56,mouth=`<path d="M44 71q6 6 12 0" fill="none" stroke="${o}" stroke-width="3" stroke-linecap="round"/>`;
 switch(k){
 case'cat':back=`<path d="M20 46 24 12 47 30Z" fill="${b}" ${S}/><path d="M80 46 76 12 53 30Z" fill="${b}" ${S}/><path d="M27 23 28 35 37 31Z" fill="#ff9bb8"/><path d="M73 23 72 35 63 31Z" fill="#ff9bb8"/>`;front=`<path d="M12 63h14M13 71l13-3M88 63H74M87 71l-13-3" stroke="${o}" stroke-width="2.2" stroke-linecap="round"/><path d="M47 64h6l-3 3z" fill="#ff7fa8" ${S}/>`;break;
 case'bear':back=`<circle cx="24" cy="32" r="13" fill="${b}" ${S}/><circle cx="76" cy="32" r="13" fill="${b}" ${S}/><circle cx="24" cy="32" r="6" fill="#f2c7a5"/><circle cx="76" cy="32" r="6" fill="#f2c7a5"/>`;front=`<ellipse cx="50" cy="71" rx="13" ry="10" fill="#f2d6bc" ${S}/><ellipse cx="50" cy="67" rx="5" ry="3.5" fill="${o}"/><path d="M46 74q4 3 8 0" fill="none" stroke="${o}" stroke-width="2.4" stroke-linecap="round"/>`;mouth='';break;
 case'bunny':back=`<ellipse cx="36" cy="20" rx="9" ry="22" fill="${b}" ${S}/><ellipse cx="64" cy="20" rx="9" ry="22" fill="${b}" ${S}/><ellipse cx="36" cy="22" rx="4" ry="14" fill="#ffb3c9"/><ellipse cx="64" cy="22" rx="4" ry="14" fill="#ffb3c9"/>`;front=`<path d="M46 64h8l-4 4z" fill="#ff8fb0" ${S}/>`;break;
 case'frog':back=`<circle cx="31" cy="30" r="14" fill="${b}" ${S}/><circle cx="69" cy="30" r="14" fill="${b}" ${S}/>`;ey=31;mouth=`<path d="M32 68q18 14 36 0" fill="none" stroke="${o}" stroke-width="3.2" stroke-linecap="round"/>`;break;
 case'chick':back=`<path d="M47 27c-8-10 0-17 4-9 3-9 13-6 5 5" fill="${b}" ${S}/>`;front=`<path d="M43 63h14l-7 10z" fill="#ff9f1c" ${S}/>`;mouth='';break;
 case'panda':back=`<circle cx="24" cy="31" r="12" fill="${o}"/><circle cx="76" cy="31" r="12" fill="${o}"/>`;mid=`<ellipse cx="37" cy="56" rx="9" ry="11.5" fill="${o}" transform="rotate(28 37 56)"/><ellipse cx="63" cy="56" rx="9" ry="11.5" fill="${o}" transform="rotate(-28 63 56)"/>`;front=`<ellipse cx="50" cy="66" rx="4.5" ry="3" fill="${o}"/>`;break;
 case'fox':back=`<path d="M17 48 21 10 47 30Z" fill="${b}" ${S}/><path d="M83 48 79 10 53 30Z" fill="${b}" ${S}/><path d="M21 10 23 23 31 18Z" fill="${o}"/><path d="M79 10 77 23 69 18Z" fill="${o}"/>`;mid=`<path d="M14 60q20 2 36 20q16-18 36-20v40H14z" fill="#fff"/>`;front=`<ellipse cx="50" cy="69" rx="4.5" ry="3.2" fill="${o}"/>`;mouth=`<path d="M45 75q5 4 10 0" fill="none" stroke="${o}" stroke-width="2.6" stroke-linecap="round"/>`;break;
 case'pig':back=`<path d="M22 40 19 16 43 28Z" fill="${b}" ${S}/><path d="M78 40 81 16 57 28Z" fill="${b}" ${S}/>`;front=`<ellipse cx="50" cy="69" rx="11" ry="8" fill="#ff8fb0" ${S}/><ellipse cx="46" cy="69" rx="2" ry="2.6" fill="${o}"/><ellipse cx="54" cy="69" rx="2" ry="2.6" fill="${o}"/>`;mouth=`<path d="M45 81q5 3 10 0" fill="none" stroke="${o}" stroke-width="2.4" stroke-linecap="round"/>`;break;}
 const pd=k==='panda',ec=pd?'#fff':o;
 const eyes=`<g class="eo"><circle cx="38" cy="${ey}" r="5.4" fill="${pd?'#fff':o}"/><circle cx="62" cy="${ey}" r="5.4" fill="${pd?'#fff':o}"/>${pd?`<circle cx="38.5" cy="${ey+.5}" r="2.8" fill="${o}"/><circle cx="61.5" cy="${ey+.5}" r="2.8" fill="${o}"/>`:''}<circle cx="39.8" cy="${ey-2}" r="1.9" fill="#fff"/><circle cx="63.8" cy="${ey-2}" r="1.9" fill="#fff"/></g><g class="eh"><path d="M32 ${ey+2}q6-8 12 0M56 ${ey+2}q6-8 12 0" fill="none" stroke="${ec}" stroke-width="3.6" stroke-linecap="round"/></g>`;
 return `<svg viewBox="0 0 100 100" aria-hidden="true">${back}<circle cx="50" cy="58" r="34" fill="${b}" ${S}/><g clip-path="url(#mfc)">${mid}</g><ellipse cx="27" cy="67" rx="6.5" ry="3.8" fill="#ff7fa8" opacity=".55"/><ellipse cx="73" cy="67" rx="6.5" ry="3.8" fill="#ff7fa8" opacity=".55"/>${eyes}${front}${mouth}</svg>`;}

/* ---------- data ---------- */
function newGroup(i,names){const k=KINDS[i%8],w=Math.floor(i/8)*5;return{id:uid(),name:KNAME[k]+' Team',kind:k,color:COLORS[i%8],x:POS[i%8][0]+w,y:POS[i%8][1]+w,pts:0,m:(names||['','','','']).map(n=>({n,s:0}))}}
function newClass(name,sample){const g=Array.from({length:8},(_,i)=>newGroup(i,sample?SAMPLE[i]:null));if(sample){[35,50,20,45,15,60,30,25].forEach((p,i)=>g[i].pts=p);g[1].m[2].s=2;g[5].m[0].s=1}return{name,groups:g,jar:sample?280:0,goal:500,reward:'Class party',step:50,locked:false,sample:!!sample,rev:0,log:[]}}
const LS='starTeams.v1';
let store=null;try{store=JSON.parse(localStorage.getItem(LS))}catch(e){}
if(!store||!store.meta||!store.classes||!Array.isArray(store.meta.list)){const id=uid();store={meta:{cur:id,list:[{id,name:'P.1A'}]},classes:{[id]:newClass('P.1A',true)}}}
const C=()=>store.classes[store.meta.cur];
const find=id=>C()?.groups.find(g=>g.id===id);
let editing=false,muted=false;try{muted=localStorage.getItem(LS+'.mute')==='1'}catch(e){}

/* ---------- saving ---------- */
let ucol=null,dbReady=false,writing=false,again=false,timer=0,retryT=0,retryMs=4000,unsub=null,dlNs=null,statK='connecting',lastOk=0;
let metaStr=(()=>{try{return localStorage.getItem(LS+'.ms')||''}catch(e){return''}})();
const dirty=new Set((()=>{try{return JSON.parse(localStorage.getItem(LS+'.pend'))||[]}catch(e){return[]}})());
function cache(){try{localStorage.setItem(LS,JSON.stringify(store));localStorage.setItem(LS+'.pend',JSON.stringify([...dirty]));localStorage.setItem(LS+'.ms',metaStr)}catch(e){}}
function save(){const c=C();if(c){c.rev=(c.rev||0)+1;c.at=Date.now();if(c.log.length>40)c.log=c.log.slice(-40);dirty.add(store.meta.cur)}cache();if(dbReady)setStat('saving');clearTimeout(timer);timer=setTimeout(flush,400)}
const withTO=(p,ms)=>Promise.race([p,new Promise((_,r)=>setTimeout(()=>r(new Error('timeout')),ms))]);
async function flush(){clearTimeout(timer);if(!ucol||!dbReady)return;if(writing){again=true;return}writing=true;let ok=true;
 try{const ms=JSON.stringify(store.meta);if(ms!==metaStr){await withTO(ucol.doc('meta').set(JSON.parse(ms)),12000);metaStr=ms}
  for(const id of [...dirty]){const c=store.classes[id];if(!c){dirty.delete(id);continue}const snap=JSON.parse(JSON.stringify(c));
   await withTO(ucol.doc('c_'+id).set(snap),12000);if(!store.classes[id]||store.classes[id].rev===snap.rev)dirty.delete(id)}
 }catch(e){ok=false}
 writing=false;cache();
 if(ok){retryMs=4000;if(again||dirty.size||JSON.stringify(store.meta)!==metaStr){again=false;return flush()}lastOk=Date.now();setStat('ok')}
 else{again=false;setStat('fail');clearTimeout(retryT);retryT=setTimeout(flush,retryMs);retryMs=Math.min(retryMs*2,60000)}}
const ICO={ok:'<path d="M7 18.5h10.5a4 4 0 0 0 .4-8 6 6 0 0 0-11.6 1.6A3.4 3.4 0 0 0 7 18.5z"/><path d="M9.5 14l2 2 3.6-3.8"/>',
 saving:'<path d="M7 18.5h10.5a4 4 0 0 0 .4-8 6 6 0 0 0-11.6 1.6A3.4 3.4 0 0 0 7 18.5z"/><path d="M12 16.5v-5M9.8 13.6 12 11.4l2.2 2.2"/>',
 fail:'<path d="M7 18.5h10.5a4 4 0 0 0 .4-8 6 6 0 0 0-11.6 1.6A3.4 3.4 0 0 0 7 18.5z"/><path d="M12 11.5v3M12 16.6v.1"/>',
 local:'<rect x="3" y="4" width="18" height="12" rx="2"/><path d="M8 20h8M12 16v4"/>'};
ICO.connecting=ICO.saving;
const STXT={connecting:'Connecting…',saving:'Saving…',fail:'Not saved yet',local:'This computer only'};
function setStat(k){statK=k;const b=$('#saveBtn');if(!b)return;b.className='tb sv '+k;b.querySelector('svg').innerHTML=ICO[k]||ICO.ok;
 const t=k==='ok'?'Saved '+new Date(lastOk||Date.now()).toLocaleTimeString([], {hour:'numeric',minute:'2-digit'}):STXT[k];b.querySelector('span').textContent=t;b.title=k==='ok'?'All changes are saved to your account':k==='fail'?'Could not reach your account. Tap to try again.':k==='local'?'Changes are kept on this computer only':'Saving'}
function statLine(){return statK==='ok'||statK==='saving'?'Your board saves to your Claude account by itself':statK==='fail'?'Your account could not be reached just now, so recent changes are waiting to save':statK==='local'?'This view can only save on this computer, so make a backup file too':'Connecting to your account'}
function watchClass(){if(!ucol)return;unsub&&unsub();const id=store.meta.cur;
 unsub=ucol.doc('c_'+id).onSnapshot(s=>{
  if(!s.exists){if(s.metadata&&s.metadata.fromCache)return;if(!store.classes[id]){const n=(store.meta.list.find(x=>x.id===id)||{}).name||'My class';store.classes[id]=newClass(n,false);render()}dirty.add(id);flush();return}
  const d=JSON.parse(JSON.stringify(s.data()));if(!d||!Array.isArray(d.groups))return;const old=store.classes[id];
  if(!old||(!dirty.has(id)&&(num(d.rev)!==num(old.rev)||num(d.at)!==num(old.at)))){store.classes[id]=d;cache();if(id!==store.meta.cur)return;render();if(old)remoteFx(old,d)}
 },()=>{})}
function remoteFx(a,b){b.groups.forEach((g,i)=>{const o=a.groups.find(x=>x.id===g.id);if(o&&g.pts>o.pts)setTimeout(()=>celebrate(g.id,g.pts-o.pts,o.pts),i*120)});updateJar()}
async function connect(){try{
 if(!window.claude||!claude.use){setStat('local');return}
 claude.use('downloads').then(n=>{dlNs=n}).catch(()=>{});
 const[d,u]=await withTO(Promise.all([claude.use('db'),claude.use('user')]),30000);if(!d||!u){setStat('local');return}
 const id=await withTO(u.id(),12000);if(!id){setStat('local');return}ucol=d.collection('data/users/'+id);
 const ms=await withTO(ucol.doc('meta').get(),15000);const localMeta=JSON.stringify(store.meta);
 if(ms.exists){const m=JSON.parse(JSON.stringify(ms.data()));if(m&&Array.isArray(m.list)&&m.list.length){const cloud=JSON.stringify(m);if(localMeta===metaStr||!metaStr){store.meta=m;metaStr=cloud}}}
 else{if(ms.metadata&&ms.metadata.fromCache)throw new Error('cache');metaStr='';Object.keys(store.classes).forEach(k=>dirty.add(k))}
 dbReady=true;cache();render();watchClass();if(dirty.size||JSON.stringify(store.meta)!==metaStr){setStat('saving');flush()}else{lastOk=Date.now();setStat('ok')}
}catch(e){if(!dbReady){setStat('fail');setTimeout(connect,15000)}}}
connect();
addEventListener('visibilitychange',()=>{if(document.visibilityState==='hidden')flush()});
addEventListener('pagehide',()=>flush());

/* ---------- render ---------- */
const teamsEl=$('#teams');
const CROWN='<svg class="crown" viewBox="0 0 60 42" aria-hidden="true"><path d="M6 36 4 10l14 12L30 3l12 19 14-12-2 26Z" fill="#ffd23f" stroke="#2b2452" stroke-width="3.2" stroke-linejoin="round"/><circle cx="30" cy="24" r="4" fill="#ff5fa2" stroke="#2b2452" stroke-width="2"/></svg>';
function teamHTML(g,i,lead){const st=C().step||50,p=num(g.pts),lv=Math.floor(p/st)+1,pr=(p%st)/st*100,rows=Math.ceil(g.m.length/2);
 return `<div class="team${lead?' lead':''}" data-id="${esc(g.id)}" tabindex="0" role="button" aria-label="${esc(g.name)}, ${p} points" style="--x:${num(g.x)};--y:${num(g.y)};--c:${safeC(g.color)};--d:${(i*.37).toFixed(2)}s;--h:${(.42+rows*.2).toFixed(2)}">${CROWN}
 <div class="deck"><div class="hd"><div class="buddy">${mascot(g.kind)}</div><h3>${esc(g.name)}</h3><div class="pts"><b>${p}</b></div></div>
 <div class="desks">${g.m.map((m,j)=>m.n?`<div class="seat"><span>${esc(m.n)}</span>${m.s>0?`<i>★${num(m.s)}</i>`:''}</div>`:`<div class="seat empty"><span>Seat ${j+1}</span></div>`).join('')}</div>
 <div class="lv"><b>Lv ${lv}</b><div class="bar"><i style="width:${pr}%"></i></div><span>${st-p%st} to go</span></div></div></div>`}
function render(){const c=C();
 if(!c){teamsEl.innerHTML='<p class="load">Opening your class…</p>';return}
 $('#clsBtn').textContent=c.name||'My class';
 const top=Math.max(0,...c.groups.map(g=>num(g.pts)));const leads=c.groups.filter(g=>num(g.pts)===top).length;
 teamsEl.innerHTML=c.groups.map((g,i)=>teamHTML(g,i,top>0&&leads<c.groups.length&&num(g.pts)===top)).join('');
 document.body.classList.toggle('editing',editing);$('#ebar').hidden=!editing;
 $('#sampleChip').hidden=!c.sample;updateJar();
 $('#soundBtn').classList.toggle('on',!muted);$('#soundBtn').querySelector('.w').style.display=muted?'none':'';$('#soundBtn').querySelector('.m').style.display=muted?'':'none';}
function updateJar(){const c=C();if(!c)return;const g=Math.max(1,num(c.goal,500)),j=num(c.jar),p=Math.min(1,j/g);
 $('#jarFill').setAttribute('y',55-40*p);$('#jarStars').style.opacity=p>.2?.85:0;
 $('#jarNum').textContent=j>=g?'Goal reached!':`${j} / ${g}`;$('#jarTxt').textContent=c.reward||'Class goal';$('#jarBtn').classList.toggle('full',j>=g)}
const teamEl=id=>teamsEl.querySelector(`.team[data-id="${CSS.escape(id)}"]`);

/* ---------- sound ---------- */
let ac=null;
function A(){if(muted)return null;if(!ac){try{ac=new(window.AudioContext||window.webkitAudioContext)()}catch(e){return null}}if(ac.state==='suspended')ac.resume().catch(()=>{});return ac}
function tone(f,t0,d,type='triangle',v=.16){const a=A();if(!a)return;const o=a.createOscillator(),g=a.createGain(),t=a.currentTime+t0;o.type=type;o.frequency.value=f;g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(v,t+.02);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g).connect(a.destination);o.start(t);o.stop(t+d+.05)}
const sfx={
 award(d){const s=d>=10?[523,659,784,1047,1319,1568]:d>=5?[523,659,784,1047]:[784,1175];s.forEach((f,i)=>{tone(f,i*.075,.35);tone(f*2,i*.075,.18,'sine',.04)});if(d>=10)for(let i=0;i<7;i++)tone(1800+Math.random()*1800,.5+i*.06,.14,'sine',.05)},
 minus(){tone(494,0,.2);tone(392,.13,.3)},tick(){tone(1250,0,.05,'square',.045)},ding(){tone(1319,0,.3);tone(1760,.08,.4)},
 fanfare(){[[523,0],[523,.14],[523,.28],[659,.42],[784,.7],[659,.9],[784,1.04],[1047,1.24]].forEach(([f,t])=>{tone(f,t,.32,'square',.06);tone(f,t,.4,'triangle',.14)})}};

/* ---------- effects ---------- */
const fx=$('#fx');
function part(x,y,k,s,col){const d=document.createElement('div');d.className='p';d.style.cssText=`left:${x-s/2}px;top:${y-s/2}px;width:${s}px;height:${s}px`;d.innerHTML=k==='conf'?`<i style="background:${col}"></i>`:`<svg viewBox="0 0 24 24"><path d="${SHAPE[k]}" fill="${col}" stroke="#2b2452" stroke-width="1.4" stroke-linejoin="round"/></svg>`;fx.appendChild(d);return d}
function burst(x,y,n,kinds,dist){if(RM)return;for(let i=0;i<n;i++){const a=Math.random()*Math.PI*2,r=dist*(.45+Math.random()*.75),dx=Math.cos(a)*r,dy=Math.sin(a)*r*.8-30,rot=(Math.random()-.5)*540,p=part(x,y,kinds[i%kinds.length],14+Math.random()*24,pal());
 p.animate([{transform:'translate(0,0) scale(.2)',opacity:1},{transform:`translate(${dx}px,${dy}px) scale(1) rotate(${rot}deg)`,opacity:1,offset:.5},{transform:`translate(${dx*1.15}px,${dy+110}px) scale(.7) rotate(${rot*1.7}deg)`,opacity:0}],{duration:1200+Math.random()*800,easing:'cubic-bezier(.15,.7,.3,1)'}).onfinish=()=>p.remove()}}
function floatText(x,y,t,size){const d=document.createElement('div');d.className='ft';d.textContent=t;d.style.cssText=`left:${x}px;top:${y}px;font-size:${size}px`;fx.appendChild(d);
 d.animate([{transform:'translate(-50%,-30%) scale(.3)',opacity:0},{transform:'translate(-50%,-90%) scale(1.25)',opacity:1,offset:.25},{transform:'translate(-50%,-120%) scale(1)',opacity:1,offset:.7},{transform:'translate(-50%,-200%) scale(.9)',opacity:0}],{duration:RM?900:1700,easing:'ease-out'}).onfinish=()=>d.remove()}
function ring(x,y,n){if(RM)return;for(let i=0;i<n;i++){const d=document.createElement('div');d.className='ring';d.style.cssText=`left:${x-60}px;top:${y-60}px;width:120px;height:120px;border-color:${i?'#ff5fa2':'#ffd23f'}`;fx.appendChild(d);d.animate([{transform:'scale(.2)',opacity:1},{transform:`scale(${2.6+i})`,opacity:0}],{duration:900,delay:i*160,easing:'ease-out',fill:'backwards'}).onfinish=()=>d.remove()}}
function rainbow(x,y,w){if(RM)return;const d=document.createElement('div');d.className='p';const W=w*1.5;d.style.cssText=`left:${x-W/2}px;top:${y-W*.42}px;width:${W}px;height:${W/2}px`;
 d.innerHTML=`<svg viewBox="0 0 200 100">${['#ff6b6b','#ffa53d','#ffd23f','#6fe0b4','#4cb8ff','#a58bff'].map((c,i)=>`<path d="M${10+i*9} 100a${90-i*9} ${90-i*9} 0 0 1 ${180-i*18} 0" fill="none" stroke="${c}" stroke-width="9"/>`).join('')}<g fill="#fff" stroke="#2b2452" stroke-width="2.5"><circle cx="20" cy="94" r="13"/><circle cx="34" cy="90" r="11"/><circle cx="180" cy="94" r="13"/><circle cx="166" cy="90" r="11"/></g></svg>`;fx.prepend(d);
 d.animate([{transform:'scale(.2) translateY(40%)',opacity:0},{transform:'scale(1)',opacity:1,offset:.25},{transform:'scale(1)',opacity:1,offset:.8},{transform:'scale(1.05) translateY(-10%)',opacity:0}],{duration:2300,easing:'cubic-bezier(.3,1.4,.5,1)'}).onfinish=()=>d.remove()}
function rain(n){if(RM)return;const W=innerWidth,H=innerHeight;for(let i=0;i<n;i++){const x=Math.random()*W,k=['conf','conf','star','heart'][i%4],p=part(x,-30,k,12+Math.random()*16,pal()),sw=(Math.random()-.5)*160;
 p.animate([{transform:'translate(0,0) rotate(0)'},{transform:`translate(${sw}px,${H*.5}px) rotate(${Math.random()*360}deg)`},{transform:`translate(${-sw/2}px,${H+60}px) rotate(${Math.random()*720}deg)`}],{duration:2200+Math.random()*1800,delay:Math.random()*600,easing:'linear',fill:'backwards'}).onfinish=()=>p.remove()}}
function fireworks(ms){if(RM)return;const end=Date.now()+ms;const go=()=>{burst(innerWidth*(.12+Math.random()*.76),innerHeight*(.15+Math.random()*.5),22,['star','spark','conf','heart'],150+Math.random()*90);if(Date.now()<end)setTimeout(go,320)};go()}
function flyToJar(x,y,n){if(RM)return;const r=$('#jarBtn svg').getBoundingClientRect(),tx=r.left+r.width/2,ty=r.top+r.height/2;
 for(let i=0;i<n;i++){const p=part(x,y,'star',22,'#ffd23f'),mx=(x+tx)/2+(Math.random()-.5)*200,my=Math.min(y,ty)-80-Math.random()*80;
  p.animate([{transform:'translate(0,0) scale(.4)'},{transform:`translate(${mx-x}px,${my-y}px) scale(1.2) rotate(180deg)`},{transform:`translate(${tx-x}px,${ty-y}px) scale(.5) rotate(360deg)`}],{duration:900,delay:250+i*90,easing:'ease-in',fill:'backwards'}).onfinish=()=>{p.remove();$('#jarBtn svg').animate([{transform:'scale(1)'},{transform:'scale(1.25) rotate(-8deg)'},{transform:'scale(1)'}],{duration:300})}}}
function countUp(el,a,b){if(!el)return;if(RM){el.textContent=b;return}const t0=performance.now(),D=750;el.textContent=a;const f=t=>{const k=Math.min(1,(t-t0)/D);el.textContent=Math.round(a+(b-a)*(1-Math.pow(1-k,3)));if(k<1)requestAnimationFrame(f)};requestAnimationFrame(f)}
let partyT=0;
function party(title,sub,art,color,ms){const p=$('#party');p.innerHTML=`<div class="pc" style="--c:${safeC(color)}"><div class="art">${art}</div><h2>${esc(title)}</h2><p>${esc(sub)}</p></div>`;p.hidden=false;fireworks(ms-700);rain(70);clearTimeout(partyT);partyT=setTimeout(()=>p.hidden=true,ms)}
$('#party').onclick=()=>{$('#party').hidden=true};
const BIGSTAR=`<svg viewBox="0 0 24 24"><path d="${SHAPE.star}" fill="#ffd23f" stroke="#2b2452" stroke-width="1.2" stroke-linejoin="round"/><circle cx="9.6" cy="11" r=".9" fill="#2b2452"/><circle cx="14.4" cy="11" r=".9" fill="#2b2452"/><path d="M10.4 13.4q1.6 1.4 3.2 0" fill="none" stroke="#2b2452" stroke-width=".8" stroke-linecap="round"/></svg>`;

function celebrate(id,d,before){const el=teamEl(id);const g=find(id);if(!el||!g)return;const r=el.getBoundingClientRect(),cx=r.left+r.width/2,cy=r.top+r.height/2;
 countUp(el.querySelector('.pts b'),before,before+d);
 const bud=el.querySelector('.buddy');bud.classList.add('happy');setTimeout(()=>bud.classList.remove('happy'),1600);
 const big=d>=10,mid=d>=5,dk=el.querySelector('.deck');
 if(!RM)dk.animate(big?[{transform:'scale(1)'},{transform:'scale(1.14) rotate(-4deg)'},{transform:'scale(.95) rotate(3deg)'},{transform:'scale(1.06) rotate(-2deg)'},{transform:'scale(1)'}]:[{transform:'translateY(0)'},{transform:`translateY(-${mid?18:9}px) scale(${mid?1.06:1.03})`},{transform:'translateY(0)'}],{duration:big?800:450,easing:'ease-out'});
 if(big)rainbow(cx,r.top+10,r.width);
 burst(cx,cy,big?46:mid?22:9,big?['star','heart','conf','spark']:mid?['star','spark','heart']:['spark','star'],big?300:mid?200:120);
 ring(cx,cy,big?2:mid?1:0);floatText(cx,r.top,(d>0?'+':'')+d,big?110:mid?84:58);
 if(big)rain(50);flyToJar(cx,cy,big?5:mid?3:1);sfx.award(d);
 const st=g&&C().step||50;if(Math.floor(before/st)<Math.floor((before+d)/st))setTimeout(()=>levelUp(g),big?1100:800)}
function levelUp(g){const lv=Math.floor(num(g.pts)/(C().step||50))+1;sfx.fanfare();party(`Level ${lv}!`,`${g.name} is levelling up!`,`<div class="buddy happy">${mascot(g.kind)}</div>`,g.color,3400)}
function goalParty(){const c=C();setTimeout(()=>{sfx.fanfare();setTimeout(()=>sfx.award(10),1400);party('Class goal reached!',`Everyone did it together: ${c.reward||'a class treat'}!`,BIGSTAR,'#ff5fa2',5200)},1300)}

/* ---------- actions ---------- */
let toastT=0;
function toast(msg,undo=true){const t=$('#toast');t.innerHTML=`<span>${esc(msg)}</span>${undo?'<button>Undo</button>':''}`;t.hidden=false;const b=t.querySelector('button');if(b)b.onclick=()=>{undoLast();t.hidden=true};clearTimeout(toastT);toastT=setTimeout(()=>t.hidden=true,4200)}
function award(id,d){const c=C(),g=find(id);if(!g)return;const before=num(g.pts);g.pts=Math.max(0,before+d);const real=g.pts-before;if(!real)return;
 const jb=num(c.jar);c.jar=Math.max(0,jb+real);c.log.push({t:'g',g:id,d:real});c.sample=false;save();render();
 if(real>0){celebrate(id,real,before);if(jb<num(c.goal)&&c.jar>=num(c.goal))goalParty()}else{sfx.minus();const el=teamEl(id);el&&el.querySelector('.deck').animate([{transform:'translateX(0)'},{transform:'translateX(-8px)'},{transform:'translateX(8px)'},{transform:'translateX(0)'}],{duration:300})}
 toast(`${g.name} ${real>0?'+':''}${real}`)}
function awardAll(d){const c=C();if(!c||!c.groups.length)return;const before=c.groups.map(g=>num(g.pts));c.groups.forEach(g=>g.pts=num(g.pts)+d);const jb=num(c.jar);c.jar=jb+d*c.groups.length;
 c.log.push({t:'all',ids:c.groups.map(g=>g.id),d});c.sample=false;save();render();A();
 const st=c.step||50;let lv=[];c.groups.forEach((g,i)=>{if(Math.floor(before[i]/st)<Math.floor(g.pts/st))lv.push(g);setTimeout(()=>{const el=teamEl(g.id);if(!el)return;const r=el.getBoundingClientRect();countUp(el.querySelector('.pts b'),before[i],g.pts);const b=el.querySelector('.buddy');b.classList.add('happy');setTimeout(()=>b.classList.remove('happy'),1400);burst(r.left+r.width/2,r.top+r.height/2,14,['star','heart','spark'],170);floatText(r.left+r.width/2,r.top,'+'+d,70);flyToJar(r.left+r.width/2,r.top+r.height/2,1)},i*140)});
 sfx.award(10);rain(60);toast(`Everyone +${d}`);
 setTimeout(()=>{if(lv.length===1)levelUp(lv[0]);else if(lv.length>1){sfx.fanfare();party('Level up!',lv.map(g=>g.name).join(', '),BIGSTAR,'#ffd23f',3600)}},c.groups.length*140+700);
 if(jb<num(c.goal)&&c.jar>=num(c.goal))goalParty()}
function undoLast(){const c=C();const e=c&&c.log.pop();if(!e){toast('Nothing to undo',false);return}
 if(e.t==='g'){const g=find(e.g);if(g){g.pts=Math.max(0,num(g.pts)-e.d);c.jar=Math.max(0,num(c.jar)-e.d)}}
 else if(e.t==='all'){e.ids.forEach(id=>{const g=find(id);if(g)g.pts=Math.max(0,num(g.pts)-e.d)});c.jar=Math.max(0,num(c.jar)-e.d*e.ids.length)}
 else if(e.t==='s'){const g=find(e.g);if(g&&g.m[e.m])g.m[e.m].s=Math.max(0,num(g.m[e.m].s)-1)}
 save();render();sfx.minus();toast('Undone',false)}

/* ---------- drag & tap ---------- */
let drag=null;
teamsEl.addEventListener('pointerdown',e=>{const t=e.target.closest('.team');if(!t||e.button>0)return;drag={t,id:t.dataset.id,sx:e.clientX,sy:e.clientY,ox:t.offsetLeft,oy:t.offsetTop,pid:e.pointerId,moved:false,cancel:false}});
addEventListener('pointermove',e=>{if(!drag||e.pointerId!==drag.pid||drag.cancel)return;const dx=e.clientX-drag.sx,dy=e.clientY-drag.sy;
 if(!drag.moved){if(Math.hypot(dx,dy)<10)return;if(C().locked||isMobile()){drag.cancel=true;return}drag.moved=true;drag.t.classList.add('dragging');try{drag.t.setPointerCapture(e.pointerId)}catch(_){}}
 const W=teamsEl.clientWidth,H=teamsEl.clientHeight,x=clamp(drag.ox+dx,0,W-drag.t.offsetWidth-10),y=clamp(drag.oy+dy,0,H-drag.t.offsetHeight-10);
 drag.t.style.setProperty('--x',(x/W*100).toFixed(2));drag.t.style.setProperty('--y',(y/H*100).toFixed(2))});
addEventListener('pointerup',e=>{if(!drag||e.pointerId!==drag.pid)return;const d=drag;drag=null;
 if(d.moved){d.t.classList.remove('dragging');const g=find(d.id);if(g){g.x=num(d.t.style.getPropertyValue('--x'));g.y=num(d.t.style.getPropertyValue('--y'));save()}}
 else if(!d.cancel)editing?openEdit(d.id):openAward(d.id)});
addEventListener('pointercancel',()=>{if(drag&&drag.moved)drag.t.classList.remove('dragging');drag=null});
teamsEl.addEventListener('keydown',e=>{const t=e.target.closest('.team');if(t&&(e.key==='Enter'||e.key===' ')){e.preventDefault();editing?openEdit(t.dataset.id):openAward(t.dataset.id)}});

/* ---------- sheets ---------- */
const sheet=$('#sheet'),veil=$('#veil');let acts={};
function open(html,a){sheet.innerHTML='<button class="x" data-a="close" aria-label="Close">×</button>'+html;acts=a||{};veil.hidden=false;sheet.scrollTop=0;const f=sheet.querySelector('[autofocus]');if(f)f.focus()}
function close(){veil.hidden=true}
sheet.addEventListener('click',e=>{const b=e.target.closest('[data-a]');if(!b)return;if(b.dataset.a==='close')return close();acts[b.dataset.a]&&acts[b.dataset.a](b,e)});
veil.addEventListener('click',e=>{if(e.target===veil)close()});
addEventListener('keydown',e=>{if(e.key==='Escape'){if(!veil.hidden)close();$('#party').hidden=true}});
const deco=`<svg viewBox="0 0 24 24" style="right:8px;top:8px"><path d="${SHAPE.star}"/></svg><svg viewBox="0 0 24 24" style="left:10px;bottom:10px;width:20px"><path d="${SHAPE.spark}"/></svg>`;

function openAward(id){const g=find(id);if(!g)return;A();const c=C(),st=c.step||50;
 const mem=()=>g.m.map((m,j)=>m.n?`<button data-a="star" data-m="${j}">${esc(m.n)}<span>★ ${num(m.s)}</span></button>`:'').join('');
 open(`<div style="--c:${safeC(g.color)}"><div class="awh"><div class="buddy">${mascot(g.kind)}</div><div><h2>${esc(g.name)}</h2><p class="sub">${num(g.pts)} points · Level ${Math.floor(num(g.pts)/st)+1}</p></div></div>
 <div class="awb"><button class="ab a1" data-a="add" data-v="1">${deco}+1<small>Nice try!</small></button><button class="ab a5" data-a="add" data-v="5" autofocus>${deco}+5<small>Great job!</small></button><button class="ab a10" data-a="add" data-v="10">${deco}+10<small>Superstar!</small></button></div>
 ${g.m.some(m=>m.n)?`<p class="sub">Star student? Tap a name to give a personal star.</p><div class="mem" id="mem">${mem()}</div>`:''}
 <div class="row"><span class="grow"></span><button class="btn sm" data-a="add" data-v="-1">−1 point</button></div></div>`,
 {add:b=>{close();setTimeout(()=>award(id,+b.dataset.v),140)},
  star:b=>{const j=+b.dataset.m;if(!g.m[j])return;g.m[j].s=num(g.m[j].s)+1;C().log.push({t:'s',g:id,m:j});save();sfx.ding();$('#mem').innerHTML=mem();const r=sheet.querySelector(`[data-m="${j}"]`).getBoundingClientRect();burst(r.left+r.width/2,r.top+r.height/2,12,['star','spark'],90);render()}})}

function openEdit(id){const g=find(id);if(!g)return;let kind=safeK(g.kind),color=safeC(g.color);
 const seatsHTML=n=>Array.from({length:n},(_,j)=>`<input type="text" maxlength="20" placeholder="Student ${j+1}" value="${esc(g.m[j]?g.m[j].n:'')}" aria-label="Student ${j+1}">`).join('');
 open(`<h2>Edit team</h2><label class="f">Team name<input type="text" id="eN" maxlength="24" value="${esc(g.name)}"></label>
 <label class="f">Students</label><div class="seats" id="eS">${seatsHTML(Math.max(1,g.m.length))}</div>
 <div class="row" style="margin-top:8px"><button class="btn sm" data-a="seat">Add a seat</button><span class="mini" style="margin:0">Up to 6. Leave a box empty to remove that seat.</span></div>
 <label class="f">Animal buddy</label><div class="pick" id="eK">${KINDS.map(k=>`<button data-a="kind" data-k="${k}" aria-pressed="${k===kind}" aria-label="${KNAME[k]}">${mascot(k)}</button>`).join('')}</div>
 <label class="f">Colour</label><div class="pick sw" id="eC">${COLORS.map(c=>`<button data-a="col" data-c="${c}" aria-pressed="${c===color}" style="background:${c}" aria-label="Colour ${c}"></button>`).join('')}</div>
 <div class="row"><button class="btn bad" data-a="del">Remove team</button><span class="grow"></span><button class="btn" data-a="close">Cancel</button><button class="btn pri" data-a="save">Save</button></div>`,
 {seat:()=>{const s=$('#eS');if(s.children.length<6)s.insertAdjacentHTML('beforeend',`<input type="text" maxlength="20" placeholder="Student ${s.children.length+1}" aria-label="Student">`)},
  kind:b=>{kind=b.dataset.k;$('#eK').querySelectorAll('button').forEach(x=>x.setAttribute('aria-pressed',x===b))},
  col:b=>{color=b.dataset.c;$('#eC').querySelectorAll('button').forEach(x=>x.setAttribute('aria-pressed',x===b))},
  del:b=>{if(!b.dataset.sure){b.dataset.sure=1;b.textContent='Tap again to remove';return}const c=C();c.groups=c.groups.filter(x=>x!==g);save();render();close()},
  save:()=>{const vals=[...$('#eS').querySelectorAll('input')].map(i=>i.value.trim());const old=g.m;let m=vals.map((n,j)=>({n,s:old[j]&&old[j].n===n?num(old[j].s):0})).filter(x=>x.n);if(!m.length)m=[{n:'',s:0},{n:'',s:0},{n:'',s:0},{n:'',s:0}];
   g.m=m;g.name=$('#eN').value.trim()||KNAME[kind]+' Team';g.kind=kind;g.color=color;C().sample=false;save();render();close()}})}

function openTools(){const c=C();if(!c)return;
 const T=(a,col,ch,t,s)=>`<button data-a="${a}"><span class="dot" style="background:${col}">${ch}</span><span><b>${t}</b><small>${s}</small></span></button>`;
 open(`<h2>Teacher tools</h2><p class="sub">${esc(c.name)} · ${c.groups.length} teams · ${c.groups.reduce((a,g)=>a+g.m.filter(m=>m.n).length,0)} students</p><div class="tl">
 ${T('edit','#ffd23f','✎',editing?'Stop editing':'Edit teams','Change names, buddies and colours')}
 ${T('fill','#ff7eb9','≡','Fill names from a list','Paste your class list, make teams of 4')}
 ${T('lock','#6fe0b4',c.locked?'⊠':'⊡',c.locked?'Unlock desks':'Lock desks',c.locked?'Desks can be dragged again':'Stop desks moving by accident')}
 ${T('add','#4cb8ff','+','Add a team','A new desk with empty seats')}
 ${T('tidy','#a58bff','▦','Tidy desks','Line the desks up in neat rows')}
 ${T('goal','#ffa53d','★','Class goal & levels',`Jar target ${num(c.goal)}, level every ${c.step||50}`)}
 ${T('classes','#2ec4c4','◎','My classes','Switch, add or rename classes')}
 ${T('reset','#ff6b6b','↺','Reset points','Start a new week; names stay')}
 ${T('backup','#dfe6f2','⇅','Backup & restore','Copy or paste all your classes')}
 </div><p class="mini">${esc(statLine())}. Tip: open this page on your phone too, signed in to the same account, and give points from anywhere in the room.</p>`,
 {edit:()=>{editing=!editing;render();close()},fill:openFill,lock:()=>{c.locked=!c.locked;save();openTools()},
  add:()=>{const g=newGroup(c.groups.length);g.x=40;g.y=38;c.groups.push(g);save();render();openEdit(g.id)},
  tidy:()=>{tidy(c);save();render();close()},goal:openGoal,classes:openClasses,reset:openReset,backup:openBackup})}
function tidy(c){const n=c.groups.length,cols=n<=3?n:n<=8?4:n<=15?5:6,rows=Math.ceil(n/cols);c.groups.forEach((g,i)=>{const col=i%cols,row=Math.floor(i/cols);g.x=+(3+col*(94/cols)).toFixed(1);g.y=+(4+row*(90/rows)+(col%2?3:0)).toFixed(1)})}

function openFill(){const c=C();const cur=c.sample?'':c.groups.flatMap(g=>g.m.map(m=>m.n)).filter(Boolean).join('\n');
 open(`<h2>Fill names from a list</h2><p class="sub">One name per line (or separated by commas). Chinese or English names both work.</p>
 <textarea id="fT" placeholder="Chan Tai Man&#10;Wong Siu Ming&#10;…">${esc(cur)}</textarea>
 <label class="f">Students per team<select id="fS">${[2,3,4,5,6].map(n=>`<option ${n===4?'selected':''}>${n}</option>`).join('')}</select></label>
 <label class="chk"><input type="checkbox" id="fR"> Mix up the order (random teams)</label>
 <p class="mini">This rebuilds the teams and sets every team's points to 0. Buddies, colours and desk spots are kept.</p>
 <div class="row"><span class="grow"></span><button class="btn" data-a="close">Cancel</button><button class="btn pri" data-a="go">Make teams</button></div>`,
 {go:()=>{let names=$('#fT').value.split(/\r?\n|[,，、]/).map(s=>s.trim().slice(0,20)).filter(Boolean).slice(0,72);if(!names.length){$('#fT').focus();return}
  if($('#fR').checked)for(let i=names.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[names[i],names[j]]=[names[j],names[i]]}
  const sz=+$('#fS').value,n=names.length,k=Math.ceil(n/sz),old=c.groups,grew=k>old.length;let p=0;c.groups=[];
  for(let i=0;i<k;i++){const s=Math.floor(n/k)+(i<n%k?1:0),base=old[i]||newGroup(i);c.groups.push({...base,pts:0,m:names.slice(p,p+s).map(x=>({n:x,s:0}))});p+=s}
  if(grew)tidy(c);c.sample=false;c.log=[];save();render();close();sfx.award(5);rain(40)}})}

function openGoal(){const c=C();open(`<h2>Class goal & levels</h2><p class="sub">Every point any team earns also drops a star in the class jar.</p>
 <label class="f">Jar target (points)<input type="number" id="gG" min="10" max="9999" value="${num(c.goal,500)}"></label>
 <label class="f">Reward when the jar is full<input type="text" id="gR" maxlength="40" value="${esc(c.reward||'')}" placeholder="Class party"></label>
 <label class="f">Teams level up every<select id="gS">${[20,25,30,50,100].map(n=>`<option value="${n}" ${n===(c.step||50)?'selected':''}>${n} points</option>`).join('')}</select></label>
 <p class="mini">The jar has ${num(c.jar)} points in it now.</p>
 <div class="row"><button class="btn" data-a="empty">Empty the jar</button><span class="grow"></span><button class="btn pri" data-a="save">Save</button></div>`,
 {empty:b=>{if(!b.dataset.sure){b.dataset.sure=1;b.textContent='Tap again to empty';return}c.jar=0;save();render();close()},
  save:()=>{c.goal=clamp(Math.round(num($('#gG').value,500)),10,9999);c.reward=$('#gR').value.trim()||'Class party';c.step=+$('#gS').value||50;save();render();close()}})}

function openReset(){open(`<h2>Reset points?</h2><p class="sub">Every team goes back to 0. Names, buddies and desk spots stay.</p>
 <label class="chk"><input type="checkbox" id="rS" checked> Also clear star-student stars</label><label class="chk"><input type="checkbox" id="rJ"> Also empty the class jar</label>
 <div class="row"><span class="grow"></span><button class="btn" data-a="close">Keep points</button><button class="btn bad" data-a="go">Reset to 0</button></div>`,
 {go:()=>{const c=C();c.groups.forEach(g=>{g.pts=0;if($('#rS').checked)g.m.forEach(m=>m.s=0)});if($('#rJ').checked)c.jar=0;c.log=[];c.sample=false;save();render();close();toast('Points reset — fresh start!',false)}})}

function switchTo(id){store.meta.cur=id;editing=false;cache();clearTimeout(timer);timer=setTimeout(flush,300);render();watchClass()}
function openClasses(){const L=store.meta.list,c=C();
 open(`<h2>My classes</h2><div class="cl">${L.map(x=>`<button data-a="sw" data-id="${esc(x.id)}" aria-current="${x.id===store.meta.cur}">${esc(x.name)}</button>`).join('')}</div>
 <label class="f">Rename this class<input type="text" id="cR" maxlength="20" value="${esc(c?c.name:'')}"></label><div class="row"><button class="btn sm" data-a="ren">Rename</button>${L.length>1?'<span class="grow"></span><button class="btn sm bad" data-a="del">Delete this class</button>':''}</div>
 <label class="f">Add a new class<input type="text" id="cN" maxlength="20" placeholder="P.1B"></label><div class="row"><button class="btn pri" data-a="new">Add class</button></div>`,
 {sw:b=>{switchTo(b.dataset.id);close()},
  ren:()=>{const n=$('#cR').value.trim();if(!n||!c)return;c.name=n;const e=L.find(x=>x.id===store.meta.cur);if(e)e.name=n;save();render();openClasses()},
  new:()=>{const n=$('#cN').value.trim()||'New class',id=uid();store.classes[id]=newClass(n,false);L.push({id,name:n});dirty.add(id);switchTo(id);save();close();setTimeout(openFill,250)},
  del:b=>{if(!b.dataset.sure){b.dataset.sure=1;b.textContent='Tap again to delete';return}const id=store.meta.cur;store.meta.list=L.filter(x=>x.id!==id);delete store.classes[id];if(ucol)ucol.doc('c_'+id).delete().catch(()=>{});switchTo(store.meta.list[0].id);close()}})}

function restoreFrom(text){const o=JSON.parse(text);if(!o||!o.meta||!Array.isArray(o.meta.list)||!o.classes||!o.meta.list.length)throw 0;o.meta.list=o.meta.list.filter(x=>o.classes[x.id]&&Array.isArray(o.classes[x.id].groups));if(!o.meta.list.length)throw 0;if(!o.classes[o.meta.cur])o.meta.cur=o.meta.list[0].id;
 Object.values(o.classes).forEach(c=>{c.rev=num(c.rev)+1000;c.at=Date.now()});store=o;Object.keys(o.classes).forEach(k=>dirty.add(k));save();switchTo(o.meta.cur);close();toast('Backup restored',false)}
function backupName(){const d=new Date(),p=n=>String(n).padStart(2,'0');return `Star Teams backup ${d.getFullYear()}-${p(d.getMonth()+1)}-${p(d.getDate())}.json`}
function openBackup(){open(`<h2>Backup & restore</h2><p class="sub">${esc(statLine())}. A backup file is extra peace of mind: keep one at the end of each week.</p>
 ${dlNs?`<div class="row"><button class="btn pri" data-a="dl">Save a backup file to this computer</button></div><p class="mini" id="dM"></p>`:''}
 <label class="f">Open a backup file<input type="file" id="bF" accept=".json,application/json"></label><p class="mini" id="fM"></p>
 <details style="margin-top:14px"><summary style="cursor:pointer;font-weight:900;min-height:40px;display:flex;align-items:center">Or copy and paste the backup as text</summary>
 <textarea id="bO" readonly>${esc(JSON.stringify(store))}</textarea><div class="row"><button class="btn" data-a="copy">Copy backup text</button><span id="bM" class="mini"></span></div>
 <label class="f">Paste a backup to restore<textarea id="bI" placeholder="Paste a backup here"></textarea></label><div class="row"><span class="grow"></span><button class="btn bad" data-a="rest">Restore</button></div></details>`,
 {dl:async()=>{const m=$('#dM');try{await dlNs.save({filename:backupName(),data:JSON.stringify(store,null,1)});m.textContent='Saved! Look in your Downloads folder.'}catch(e){m.textContent=e&&e.code==='declined'?'Not saved.':'This screen could not save a file. Use "copy and paste" below instead.'}},
  copy:async()=>{try{await navigator.clipboard.writeText($('#bO').value);$('#bM').textContent='Copied!'}catch(e){$('#bO').select();$('#bM').textContent='Selected — press Ctrl+C to copy'}},
  rest:()=>{try{restoreFrom($('#bI').value)}catch(e){$('#bI').value='';$('#bI').placeholder='That did not look like a Star Teams backup. Try pasting again.'}}});
 $('#bF').onchange=async e=>{const f=e.target.files&&e.target.files[0];if(!f)return;try{restoreFrom(await f.text())}catch(_){$('#fM').textContent='That file is not a Star Teams backup.'}}}

function openRank(){const c=C();if(!c)return;const g=[...c.groups].sort((a,b)=>num(b.pts)-num(a.pts)),top=Math.max(1,num(g[0]&&g[0].pts));
 open(`<h2>Rankings</h2><p class="sub">${esc(c.name)} · ${num(c.jar)} points in the class jar</p><ol class="rk">${g.map((x,i)=>`<li style="--c:${safeC(x.color)}"><span class="md">${i+1}</span><div class="buddy">${mascot(x.kind)}</div><div><div class="nm"><span>${esc(x.name)}</span><span>${num(x.pts)}</span></div><div class="bar"><i style="width:${num(x.pts)/top*100}%"></i></div></div></li>`).join('')}</ol>`);
 if(g[0]&&num(g[0].pts)>0){sfx.fanfare();setTimeout(()=>{const b=sheet.querySelector('.rk li .buddy');if(b){b.classList.add('happy');const r=b.getBoundingClientRect();burst(r.left+r.width/2,r.top+r.height/2,24,['star','heart','spark'],140)}},350)}}

async function lucky(){const els=[...teamsEl.querySelectorAll('.team')];if(!els.length||lucky.busy)return;lucky.busy=1;A();
 for(let i=els.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[els[i],els[j]]=[els[j],els[i]]}
 const steps=14+els.length+Math.floor(Math.random()*els.length);let d=60,last;
 for(let k=0;k<steps;k++){els.forEach(e=>e.classList.remove('spot'));last=els[k%els.length];last.classList.add('spot');sfx.tick();await wait(RM?40:d);d*=1.09}
 const g=find(last.dataset.id);sfx.award(10);const r=last.getBoundingClientRect();burst(r.left+r.width/2,r.top+r.height/2,30,['star','spark','heart'],220);
 if(g)party('Lucky team!',g.name,`<div class="buddy happy">${mascot(g.kind)}</div>`,g.color,2800);
 setTimeout(()=>{last.classList.remove('spot');lucky.busy=0},3400)}

/* ---------- top bar ---------- */
$('#saveBtn').onclick=()=>{if(statK==='local')return openBackup();if(!dbReady){connect();return}if(dirty.size||JSON.stringify(store.meta)!==metaStr){setStat('saving');flush()}else toast('Everything is saved to your account',false)};
$('#luckyBtn').onclick=lucky;$('#allBtn').onclick=()=>awardAll(5);$('#undoBtn').onclick=undoLast;$('#rankBtn').onclick=openRank;
$('#toolBtn').onclick=openTools;$('#clsBtn').onclick=openClasses;$('#jarBtn').onclick=openGoal;$('#ebarDone').onclick=()=>{editing=false;render()};
$('#sampleBtn').onclick=openFill;
$('#soundBtn').onclick=()=>{muted=!muted;try{localStorage.setItem(LS+'.mute',muted?'1':'0')}catch(e){}render();if(!muted)sfx.ding()};
$('#fsBtn').onclick=()=>{try{const p=document.fullscreenElement?document.exitFullscreen():document.documentElement.requestFullscreen();p&&p.catch&&p.catch(()=>{})}catch(e){}};
render();
}
</script>
</body>
</html>
