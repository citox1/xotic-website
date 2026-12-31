<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>XOTIC | Play Beyond the Ordinary</title>
<meta name="description" content="XOTIC is an upcoming Roblox gaming creator. Guides, tier lists, codes and game hubs.">
<meta name="theme-color" content="#000000">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 40 40'%3E%3Crect width='40' height='40' fill='%23000'/%3E%3Cpath d='M8 8L32 32M32 8L24 16M16 24L8 32' stroke='%23fff' stroke-width='5' fill='none'/%3E%3C/svg%3E">
<!-- Optional web fonts. If they fail to load, the fallbacks below are used. -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:opsz,wght@6..96,400;6..96,500&family=Manrope:wght@400;500;700&display=swap" rel="stylesheet">

<style>
/* ============ 1. SETTINGS ============ */
:root{
  --black:#000; --near:#080808; --char:#121212; --dark:#202020;
  --silver:#a0a0a0; --soft:#e5e5e5; --white:#fff;
  --line:rgba(160,160,160,.24);
  --serif:"Bodoni Moda","Bodoni 72",Didot,"Playfair Display",Georgia,serif;
  --sans:Manrope,"Avenir Next","Segoe UI",system-ui,sans-serif;
  --pad:clamp(1.15rem,5vw,5.5rem);
  --ease:cubic-bezier(.2,.75,.15,1);
  --nav:72px;
}

/* ============ 2. BASE ============ */
*,*::before,*::after{box-sizing:border-box}
html{-webkit-text-size-adjust:100%;background:var(--black);color-scheme:dark}
body{margin:0;background:var(--black);color:var(--soft);font:400 1rem/1.7 var(--sans);overflow-x:hidden;min-width:0}
body.lock{overflow:hidden}
h1,h2,h3,h4{font-family:var(--serif);font-weight:400;color:var(--white);line-height:1.04;margin:0 0 1rem;overflow-wrap:break-word;font-optical-sizing:auto}
h1{font-size:clamp(2.7rem,8.5vw,7rem);letter-spacing:-.02em}
h2{font-size:clamp(2.3rem,7vw,6rem);letter-spacing:-.015em}
h3{font-size:clamp(1.4rem,2.4vw,2rem)}
h4{font-size:1.15rem}
p{margin:0 0 1rem}
a{color:inherit}
button,input,select{font:inherit;color:inherit}
button{cursor:pointer;background:none;border:0;padding:0}
[hidden]{display:none!important}
:focus-visible{outline:2px solid var(--white);outline-offset:3px}
[tabindex="-1"]:focus{outline:none}
::selection{background:var(--white);color:var(--black)}
.wrap{padding-inline:var(--pad);max-width:1560px;margin-inline:auto}
.lead{color:var(--silver);max-width:52ch;font-size:clamp(1rem,1.4vw,1.15rem)}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}
.skip{position:fixed;left:1rem;top:-5rem;z-index:200;background:var(--white);color:var(--black);padding:.6rem 1rem}
.skip:focus{top:1rem}

/* Film grain over the whole page */
.grain{position:fixed;inset:0;z-index:90;pointer-events:none;opacity:.09;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.85' numOctaves='3' stitchTiles='stitch'/%3E%3CfeColorMatrix type='saturate' values='0'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E")}

/* ============ 3. BUTTONS AND CONTROLS ============ */
.btn{position:relative;display:inline-flex;align-items:center;justify-content:center;gap:.6rem;min-height:48px;padding:.75rem 1.6rem;
  border:1px solid var(--line);text-decoration:none;text-transform:uppercase;font-size:.75rem;font-weight:700;letter-spacing:.16em;overflow:hidden;isolation:isolate;transition:color .4s,border-color .4s}
.btn::before{content:"";position:absolute;inset:0;background:var(--white);transform:translateY(101%);transition:transform .5s var(--ease);z-index:-1}
.btn:hover,.btn:focus-visible{color:var(--black);border-color:var(--white)}
.btn:hover::before,.btn:focus-visible::before{transform:none}
.btn.solid{background:var(--soft);color:var(--black);border-color:var(--soft)}
.btn.solid::before{background:var(--black)}
.btn.solid:hover,.btn.solid:focus-visible{color:var(--white);border-color:var(--white)}
.btn.small{min-height:40px;padding:.45rem 1rem;font-size:.68rem}
.icon-btn{width:44px;height:44px;display:inline-grid;place-items:center;border:1px solid transparent;transition:border-color .3s}
.icon-btn:hover{border-color:var(--line)}
.field{width:100%;min-height:48px;background:var(--near);border:1px solid var(--line);padding:.7rem 1rem;border-radius:0}
.field:focus{border-color:var(--white)}
select.field{appearance:auto}
.chips{display:flex;flex-wrap:wrap;gap:.5rem}
.chip{min-height:40px;padding:.35rem 1rem;border:1px solid var(--line);font-size:.82rem;color:var(--silver);transition:.3s}
.chip:hover{color:var(--white);border-color:var(--silver)}
.chip[aria-pressed="true"]{background:var(--white);border-color:var(--white);color:var(--black);font-weight:700}
.tag{display:inline-block;border:1px solid var(--line);padding:.05rem .55rem;font-size:.72rem;color:var(--silver);line-height:1.8}
.tag.demo{border-style:dashed;color:var(--soft)}
.notice{border-left:2px solid var(--white);background:var(--char);padding:.9rem 1.2rem;margin:0 0 2rem;font-size:.9rem;max-width:80ch}
.empty{border:1px dashed var(--line);padding:2.5rem 1.5rem;text-align:center;color:var(--silver);grid-column:1/-1}

/* ============ 4. NAVIGATION ============ */
.nav{position:fixed;inset:0 0 auto;z-index:60;height:var(--nav);display:flex;align-items:center;gap:1rem;padding-inline:var(--pad);
  border-bottom:1px solid transparent;transition:background .4s,border-color .4s}
.nav.scrolled,.nav.open{background:rgba(0,0,0,.74);backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);border-color:var(--line)}
.logo{display:inline-flex;color:var(--white);padding:.4rem 0;flex:none}
.logo svg{width:112px;height:23px}
.links{display:flex;gap:clamp(.8rem,2vw,2rem);margin-inline:auto;padding:0;list-style:none}
.links a{position:relative;text-decoration:none;font-size:.85rem;color:var(--silver);padding:.5rem 0;transition:color .3s;white-space:nowrap}
.links a::after{content:"";position:absolute;left:0;right:0;bottom:0;height:1px;background:var(--white);transform:scaleX(0);transform-origin:left;transition:transform .45s var(--ease)}
.links a:hover,.links a[aria-current]{color:var(--white)}
.links a:hover::after,.links a[aria-current]::after{transform:scaleX(1)}
.tools{display:flex;align-items:center;gap:.4rem}
.burger{display:none}
.burger i{display:block;width:22px;height:1px;background:var(--white);transition:transform .4s var(--ease)}
.burger span{display:grid;gap:7px}
.burger[aria-expanded="true"] i:first-child{transform:translateY(4px) rotate(45deg)}
.burger[aria-expanded="true"] i:last-child{transform:translateY(-4px) rotate(-45deg)}
.menu{position:fixed;inset:var(--nav) 0 0;z-index:55;background:var(--black);padding:1.5rem var(--pad) 3rem;overflow-y:auto;
  opacity:0;visibility:hidden;clip-path:inset(0 0 100% 0);transition:clip-path .55s var(--ease),opacity .3s,visibility 0s .55s}
.menu.open{opacity:1;visibility:visible;clip-path:inset(0);transition:clip-path .55s var(--ease),opacity .3s}
.menu a{display:block;font-family:var(--serif);font-size:clamp(1.8rem,8vw,2.6rem);text-decoration:none;padding:.3rem 0;border-bottom:1px solid var(--line)}
.menu a[aria-current]{padding-left:1rem;border-color:var(--white)}
.progress{position:fixed;top:0;left:0;height:2px;width:100%;background:var(--white);z-index:100;transform:scaleX(0);transform-origin:left;pointer-events:none}
.progress.run{animation:load .55s var(--ease)}
@keyframes load{0%{transform:scaleX(0);opacity:1}75%{transform:scaleX(1);opacity:1}100%{transform:scaleX(1);opacity:0}}
@media (max-width:980px){
  .links{display:none}
  .tools{margin-left:auto}
  .burger{display:inline-grid}
}
@media (max-width:430px){.ask-btn .long{display:none}.ask-btn{padding-inline:.8rem}}
@media (max-width:360px){.nav{gap:.5rem}.logo svg{width:90px;height:19px}.tools{gap:.15rem}.tools .icon-btn{width:40px}}

/* ============ 5. VIEWS AND MOTION ============ */
.view{display:none;min-height:70svh}
.view.active{display:block;animation:view-in .55s var(--ease)}
@keyframes view-in{from{opacity:0}to{opacity:1}}
.page{padding-top:calc(var(--nav) + clamp(2.5rem,7vw,6rem));padding-bottom:clamp(4rem,9vw,8rem)}
.section{padding-block:clamp(5rem,11vw,10rem)}
.js .reveal{opacity:0;transform:translateY(28px);transition:opacity .9s var(--ease),transform .9s var(--ease)}
.js .reveal.in{opacity:1;transform:none}

/* ============ 6. HERO ============ */
.hero{position:relative;min-height:100vh;min-height:100svh;display:flex;align-items:flex-end;overflow:hidden;isolation:isolate}
.hero canvas{position:absolute;inset:-3%;width:106%;height:106%;z-index:-2;transform:translate3d(var(--px,0),var(--py,0),0)}
.hero::after{content:"";position:absolute;inset:0;z-index:-1;background:linear-gradient(to top,#000 4%,rgba(0,0,0,.6) 36%,transparent 68%)}
.hero .wrap{width:100%;padding-top:calc(var(--nav) + 2rem);padding-bottom:clamp(6rem,11vh,8rem)}
.label{font-size:.72rem;font-weight:700;letter-spacing:.28em;color:var(--soft);margin-bottom:1.4rem}
.hero h1{font-size:clamp(2rem,10.4vw,9.4rem);line-height:.98;margin-bottom:2rem}
.line{display:block;overflow:hidden;padding-bottom:.06em}
.line>span{display:block;width:max-content;animation:rise 1.25s var(--ease) both;animation-delay:.35s}
.line+.line>span{animation-delay:.52s}
@keyframes rise{from{transform:translateY(112%)}to{transform:none}}
.fade{animation:fade 1.2s var(--ease) both;animation-delay:.8s}
@keyframes fade{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
.hero-foot{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:flex-end;gap:1.5rem 3rem}
.hero-foot p{max-width:42ch;margin:0;color:var(--soft)}
.actions{display:flex;flex-wrap:wrap;gap:.75rem}
.scroll-cue{position:absolute;left:var(--pad);bottom:1.4rem;display:flex;align-items:center;gap:.8rem;font-size:.75rem;color:var(--silver)}
.scroll-cue i{width:56px;height:1px;background:var(--dark);overflow:hidden;position:relative}
.scroll-cue i::after{content:"";position:absolute;inset:0;background:var(--white);animation:slide 2.6s var(--ease) infinite}
@keyframes slide{0%{transform:translateX(-100%)}100%{transform:translateX(100%)}}

/* Short intro curtain (first visit per session). Pure CSS so it can never get stuck. */
.curtain{position:fixed;inset:0;z-index:150;background:#000;display:grid;place-items:center;pointer-events:none;animation:curtain 1.15s var(--ease) forwards}
.curtain svg{width:min(48vw,260px);height:60px;color:#fff}
@keyframes curtain{0%,55%{clip-path:inset(0);visibility:visible}100%{clip-path:inset(0 0 100% 0);visibility:hidden}}

/* ============ 7. START HERE ============ */
.paths{display:grid;grid-template-columns:1.35fr 1fr 1fr;gap:1.2rem;margin-top:4rem;align-items:start}
.path{position:relative;display:flex;flex-direction:column;justify-content:space-between;min-height:400px;padding:2rem;text-decoration:none;
  border:1px solid var(--line);background:linear-gradient(155deg,var(--char),var(--black) 65%);overflow:hidden;transition:transform .6s var(--ease)}
.path:nth-child(2){margin-top:3.5rem}
.path:nth-child(3){margin-top:7rem}
.path svg{width:74px;height:74px;stroke:var(--soft);stroke-width:1;fill:none;transition:transform .8s var(--ease)}
.path:hover{transform:translateY(-8px)}
.path:hover svg{transform:rotate(45deg)}
.path h3{font-size:clamp(2rem,3.4vw,3.2rem)}
.path p{color:var(--silver);margin:0;max-width:28ch}
/* Animated border: a light that travels around the edge */
@property --a{syntax:"<angle>";inherits:false;initial-value:0deg}
.glow::after{content:"";position:absolute;inset:0;padding:1px;pointer-events:none;opacity:0;transition:opacity .4s;
  background:conic-gradient(from var(--a),transparent 0 68%,#fff 80%,transparent 92%);
  -webkit-mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);-webkit-mask-composite:xor;mask-composite:exclude}
.glow:hover::after,.glow:focus-visible::after{opacity:1;animation:spin 3s linear infinite}
@keyframes spin{to{--a:360deg}}
@media (max-width:800px){.paths{grid-template-columns:1fr;margin-top:2.5rem}.path,.path:nth-child(n){min-height:270px;margin-top:0}}

/* ============ 8. GAME HUBS ============ */
.split{display:flex;justify-content:space-between;align-items:flex-end;flex-wrap:wrap;gap:1.5rem}
.arrows{display:flex;gap:.5rem}
.arrows .icon-btn{border-color:var(--line)}
.rail{display:grid;grid-auto-flow:column;grid-auto-columns:clamp(215px,24vw,320px);gap:1rem;overflow-x:auto;scroll-snap-type:x mandatory;padding:2.5rem 3px 1.5rem;scrollbar-width:thin;scrollbar-color:var(--dark) transparent}
.poster{position:relative;scroll-snap-align:start;aspect-ratio:3/4;border:1px solid var(--line);text-align:left;overflow:hidden;background:var(--near)}
.poster svg{position:absolute;inset:0;width:100%;height:100%;transition:transform 1.1s var(--ease)}
.poster:hover svg{transform:scale(1.08)}
.poster span{position:absolute;inset:auto 0 0;padding:3rem 1.2rem 1.2rem;background:linear-gradient(transparent,#000 75%);font-family:var(--serif);font-size:1.6rem;line-height:1.1;color:var(--white)}
.poster[aria-pressed="true"]{border-color:var(--white);box-shadow:inset 0 0 0 1px var(--white)}
.hub-panel{border-top:1px solid var(--white);padding-top:2rem;animation:view-in .5s}
.hub-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:2rem;margin-top:2rem}
.list{list-style:none;margin:0;padding:0}
.list li{border-bottom:1px solid var(--line)}
.list a{display:block;padding:.8rem 0;text-decoration:none;transition:padding .4s var(--ease),color .3s}
.list a:hover{padding-left:.6rem;color:var(--white)}
@media (max-width:800px){.hub-grid{grid-template-columns:1fr}}

/* ============ 9. CREATOR, COMMUNITY ============ */
.creator h2{font-size:clamp(2.3rem,5vw,4.6rem)}
.creator{display:grid;grid-template-columns:1fr 1.1fr;gap:clamp(2rem,6vw,7rem);align-items:center}
.frame{position:relative;aspect-ratio:4/5;border:1px solid var(--line);overflow:hidden;background:var(--near)}
.frame canvas{position:absolute;inset:0;width:100%;height:100%}
.frame figcaption{position:absolute;left:1.2rem;bottom:1rem;font-size:.75rem;color:var(--silver)}
figure{margin:0}
@media (max-width:860px){.creator{grid-template-columns:1fr}}
.community{position:relative;border-block:1px solid var(--line);overflow:hidden;background:radial-gradient(ellipse at 80% 20%,var(--dark),var(--black) 60%)}
.community>svg{position:absolute;inset:0;width:100%;height:100%;opacity:.55;pointer-events:none}
.community .wrap{position:relative}
.community .lead{margin-left:auto}
.community .end{margin-left:auto;max-width:52ch}
.drift{animation:drift 18s ease-in-out infinite alternate}
@keyframes drift{from{transform:translateX(-3%)}to{transform:translateX(3%)}}

/* ============ 10. GUIDES ============ */
.filters{display:grid;gap:1rem;margin:2.5rem 0}
.filter-row{display:grid;grid-template-columns:2fr 1fr auto;gap:.75rem;align-items:center}
@media (max-width:700px){.filter-row{grid-template-columns:1fr}}
.cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,320px),1fr));gap:1.2rem}
.card{position:relative;border:1px solid var(--line);background:var(--near);display:flex;flex-direction:column;transition:transform .5s var(--ease),background .4s}
.card:hover{transform:translateY(-6px);background:var(--char)}
.card>a{display:flex;flex-direction:column;flex:1;text-decoration:none;padding:0 1.5rem 1.5rem}
.card .art{height:150px;margin:0 -1.5rem 1.3rem;overflow:hidden;border-bottom:1px solid var(--line)}
.card .art svg{width:100%;height:100%}
.card p{color:var(--silver);font-size:.92rem;flex:1}
.meta{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center;font-size:.8rem;color:var(--silver)}
.fav{position:absolute;top:.7rem;right:.7rem;background:#000;border-color:var(--line);z-index:1}
.fav svg{width:20px;height:20px;fill:none;stroke:#fff;stroke-width:1.5}
.fav[aria-pressed="true"] svg{fill:#fff}
.crumbs{display:flex;flex-wrap:wrap;gap:.6rem;list-style:none;padding:0;margin:0 0 2rem;font-size:.82rem;color:var(--silver)}
.crumbs li+li::before{content:"/";margin-right:.6rem}
.article{max-width:780px}
.article h1{font-size:clamp(2.2rem,5.5vw,4.4rem)}
.article h2{font-size:clamp(1.5rem,3vw,2rem);margin-top:2.8rem}
.article p,.article li{color:var(--soft)}

/* ============ 11. TIER LISTS ============ */
.tier-row{display:grid;grid-template-columns:clamp(58px,10vw,150px) minmax(0,1fr);border-top:1px solid var(--line)}
.tier-letter{display:flex;align-items:flex-start;justify-content:center;padding-top:.6rem;font-family:var(--serif);font-size:clamp(2.6rem,6vw,5rem);line-height:1}
.tier-S .tier-letter{background:var(--white);color:var(--black)}
.tier-A .tier-letter{background:var(--silver);color:var(--black)}
.tier-B .tier-letter{background:var(--dark);color:var(--white)}
.tier-C .tier-letter{color:var(--silver);box-shadow:inset 0 0 0 1px var(--silver)}
.tier-D .tier-letter{color:var(--silver);border:1px dashed var(--line)}
.rank{border-bottom:1px solid var(--line)}
.rank:last-child{border:0}
.rank button{width:100%;text-align:left;display:flex;justify-content:space-between;gap:1rem;align-items:center;padding:1rem 1.2rem}
.rank button:hover{background:var(--char)}
.rank strong{display:block;color:var(--white)}
.rank small{display:block;color:var(--silver);font-size:.85rem}
.plus{flex:none;position:relative;width:14px;height:14px}
.plus::before,.plus::after{content:"";position:absolute;left:0;top:6px;width:14px;height:1px;background:var(--white);transition:transform .4s var(--ease)}
.plus::after{transform:rotate(90deg)}
[aria-expanded="true"] .plus::after{transform:none}
.collapse{display:grid;grid-template-rows:0fr;visibility:hidden;transition:grid-template-rows .45s var(--ease),visibility 0s .45s}
.collapse>div{overflow:hidden;min-height:0}
.collapse.open{grid-template-rows:1fr;visibility:visible;transition:grid-template-rows .45s var(--ease)}
.collapse .inner{padding:0 1.2rem 1.2rem;color:var(--silver);font-size:.92rem}

/* ============ 12. CODES, FAQ, CONTACT ============ */
.code{display:grid;grid-template-columns:minmax(0,1.4fr) minmax(0,1fr) auto;gap:1rem;align-items:center;border-top:1px solid var(--line);padding:1.3rem 0}
.code code{font:700 clamp(1rem,2.4vw,1.5rem)/1.4 ui-monospace,Menlo,Consolas,monospace;letter-spacing:.06em;color:var(--white);overflow-wrap:anywhere}
.code.expired code{text-decoration:line-through;color:var(--silver)}
@media (max-width:680px){.code{grid-template-columns:1fr}.code .btn{justify-self:start}}
.faq{max-width:920px;border-bottom:1px solid var(--line);margin-top:3rem}
.faq-item{border-top:1px solid var(--line)}
.faq-item h2{font-size:clamp(1.25rem,2.6vw,1.8rem);margin:0;letter-spacing:0}
.faq-item h2 button{width:100%;text-align:left;display:flex;justify-content:space-between;align-items:center;gap:1rem;padding:1.4rem 0;line-height:1.3}
.faq-item .inner{padding:0 0 1.4rem;max-width:68ch}
.big-mail{font-family:var(--serif);font-size:clamp(1.4rem,5vw,3.6rem);overflow-wrap:anywhere;display:block;margin:2rem 0}

/* ============ 13. OVERLAYS ============ */
dialog{color:var(--soft);border:1px solid var(--line);background:var(--near);padding:0}
dialog::backdrop{background:rgba(0,0,0,.82);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px)}
dialog[open]{animation:fade .45s var(--ease)}
#searchDialog{width:min(720px,calc(100% - 1.5rem));max-height:80vh;max-height:80dvh;margin-top:8vh}
.search-head{display:flex;gap:.5rem;padding:1rem;border-bottom:1px solid var(--line);position:sticky;top:0;background:var(--near)}
#results{padding:.5rem 1rem 1rem;list-style:none;margin:0}
#results a{display:flex;justify-content:space-between;gap:1rem;padding:.8rem .6rem;text-decoration:none;border-bottom:1px solid var(--line)}
#results a:hover,#results a:focus-visible{background:var(--white);color:var(--black)}
#results a:hover small,#results a:focus-visible small{color:var(--black)}
#results small{color:var(--silver);flex:none}
#soonDialog{width:min(520px,calc(100% - 2rem));text-align:center;padding:3rem 1.5rem}
.toast{position:fixed;left:50%;bottom:max(1.5rem,env(safe-area-inset-bottom));transform:translate(-50%,200%);z-index:120;background:var(--white);color:var(--black);padding:.7rem 1.2rem;font-size:.88rem;font-weight:700;width:max-content;max-width:calc(100% - 2rem);text-align:center;visibility:hidden;transition:transform .5s var(--ease),visibility 0s .5s}
.toast.show{transform:translate(-50%,0);visibility:visible;transition:transform .5s var(--ease)}
.top{position:fixed;left:1rem;bottom:max(1rem,env(safe-area-inset-bottom));z-index:40;background:#000;border-color:var(--line);opacity:0;visibility:hidden;transition:.35s}
.top.show{opacity:1;visibility:visible}

/* Ask Xotic panel */
.chat{position:fixed;right:1rem;bottom:1rem;z-index:80;width:min(400px,calc(100% - 2rem));height:min(620px,calc(100vh - 2rem));height:min(620px,calc(100dvh - 2rem));display:flex;flex-direction:column;background:var(--near);border:1px solid var(--silver);
  opacity:0;visibility:hidden;transform:translateY(30px) scale(.97);transform-origin:bottom right;transition:opacity .35s,transform .5s var(--ease),visibility 0s .5s}
.chat.open{opacity:1;visibility:visible;transform:none;transition:opacity .35s,transform .5s var(--ease)}
.chat-head{display:flex;align-items:center;gap:.7rem;padding:.8rem 1rem;border-bottom:1px solid var(--line)}
.chat-head h2{font-size:1.25rem;margin:0;line-height:1.1}
.chat-head small{display:block;color:var(--silver);font-size:.72rem}
.chat-head .grow{flex:1;min-width:0}
.xmark{width:30px;height:30px;flex:none}
.log{flex:1;overflow-y:auto;padding:1rem;display:flex;flex-direction:column;gap:.7rem;overscroll-behavior:contain}
.bubble{max-width:88%;padding:.65rem .9rem;border:1px solid var(--line);font-size:.9rem;line-height:1.55;animation:fade .4s var(--ease)}
.bubble.me{align-self:flex-end;background:var(--white);color:var(--black);border-color:var(--white)}
.bubble a{display:block;margin-top:.35rem;color:var(--white)}
.suggest{display:flex;gap:.4rem;overflow-x:auto;padding:.6rem 1rem;flex:none}
.suggest .chip{flex:none;font-size:.76rem;min-height:36px}
.chat form{display:flex;gap:.5rem;padding:.8rem 1rem max(.8rem,env(safe-area-inset-bottom));border-top:1px solid var(--line)}
@media (max-width:520px){.chat{inset:0;width:100%;height:100vh;height:100dvh;border:0}}

/* ============ 14. FOOTER AND CURSOR ============ */
footer{border-top:1px solid var(--line);padding-block:4rem 5.5rem;background:var(--near)}
footer>.wrap>svg{width:100%;height:auto;color:var(--soft);display:block;margin-bottom:3rem}
.foot-links{display:flex;flex-wrap:wrap;gap:.6rem 1.6rem;margin-bottom:2rem}
.foot-links a{text-decoration:none;font-size:.9rem;padding:.3rem 0}
.foot-links a:hover{text-decoration:underline}
.fine{font-size:.8rem;color:var(--silver);max-width:70ch}
.cursor{position:fixed;left:0;top:0;width:34px;height:34px;margin:-17px 0 0 -17px;border:1px solid #fff;border-radius:50%;pointer-events:none;z-index:300;mix-blend-mode:difference;opacity:0;transition:width .25s,height .25s,margin .25s,background .25s}
.cursor.hot{width:52px;height:52px;margin:-26px 0 0 -26px;background:#fff}
.has-cursor .cursor{opacity:1}
/* The normal pointer stays visible, so the ring never gets in the way. */

/* ============ 15. REDUCED MOTION ============ */
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation-duration:.001ms!important;animation-delay:0s!important;animation-iteration-count:1!important;transition-duration:.001ms!important;transition-delay:0s!important;scroll-behavior:auto!important}
  .curtain,.cursor{display:none}
}
.calm *,.calm *::before,.calm *::after{animation-duration:.001ms!important;animation-delay:0s!important;animation-iteration-count:1!important;transition-duration:.001ms!important;transition-delay:0s!important}
.calm .curtain,.calm .cursor{display:none}
</style>
</head>
<body>

<!-- Custom XOTIC wordmark, reused with <use href="#wordmark"> -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="wordmark" viewBox="0 0 202 40">
    <g fill="none" stroke="currentColor" stroke-width="7" stroke-miterlimit="6">
      <path d="M2.5 0L37.5 40M37.5 0L24.5 15M15.5 25L2.5 40"/>
      <path d="M63 3.5H81L90.5 13V27L81 36.5H63L53.5 27V13Z"/>
      <path d="M101 3.5H139M120 3.5V40"/>
      <path d="M151 0V40"/>
      <path d="M201 8L196.5 3.5H174L164.5 13V27L174 36.5H196.5L201 32"/>
    </g>
  </symbol>
</svg>

<div class="curtain" id="curtain" aria-hidden="true"><svg><use href="#wordmark"/></svg></div>
<button class="skip" id="skip" type="button">Skip to content</button>
<div class="grain" aria-hidden="true"></div>
<div class="progress" id="progress" aria-hidden="true"></div>
<div class="cursor" id="cursor" aria-hidden="true"></div>

<!-- ================= NAVIGATION ================= -->
<header class="nav" id="nav">
  <a class="logo" href="#/" aria-label="XOTIC home"><svg aria-hidden="true"><use href="#wordmark"/></svg></a>
  <nav aria-label="Main" style="margin-inline:auto">
    <ul class="links">
      <li><a href="#/" data-nav="home">Home</a></li>
      <li><a href="#/guides" data-nav="guides">Guides</a></li>
      <li><a href="#/tiers" data-nav="tiers">Tier Lists</a></li>
      <li><a href="#/codes" data-nav="codes">Codes</a></li>
      <li><a href="#/community" data-nav="community">Community</a></li>
    </ul>
  </nav>
  <div class="tools">
    <button class="icon-btn" type="button" id="searchBtn" aria-label="Search the site">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><circle cx="10.5" cy="10.5" r="7"/><path d="M16 16l5 5"/></svg>
    </button>
    <button class="btn small ask-btn" type="button" data-ask aria-controls="chat">Ask <span class="long">Xotic</span></button>
    <button class="icon-btn burger" type="button" id="burger" aria-label="Menu" aria-expanded="false" aria-controls="menu"><span><i></i><i></i></span></button>
  </div>
</header>
<nav class="menu" id="menu" aria-label="Mobile">
  <a href="#/" data-nav="home">Home</a>
  <a href="#/guides" data-nav="guides">Guides</a>
  <a href="#/tiers" data-nav="tiers">Tier Lists</a>
  <a href="#/codes" data-nav="codes">Codes</a>
  <a href="#/hubs" data-nav="hubs">Game Hubs</a>
  <a href="#/community" data-nav="community">Community</a>
  <a href="#/faq" data-nav="faq">FAQ</a>
  <a href="#/contact" data-nav="contact">Contact</a>
</nav>

<noscript><p style="padding:6rem 1.5rem">This site needs JavaScript. Please switch it on in your browser.</p></noscript>

<main id="main" tabindex="-1">

<!-- ================= HOME ================= -->
<section class="view" data-view="home" aria-label="Home">
  <div class="hero" id="hero">
    <canvas id="heroCanvas" aria-hidden="true"></canvas>
    <div class="wrap" id="heroContent">
      <p class="label fade">THE NEXT ERA OF ROBLOX GAMING</p>
      <h1 tabindex="-1"><span class="line"><span>PLAY BEYOND</span></span> <span class="line"><span>THE ORDINARY.</span></span></h1>
      <div class="hero-foot fade">
        <p>Welcome to XOTIC. Discover new worlds, master the games you love and experience Roblox differently.</p>
        <div class="actions">
          <a class="btn solid" href="#/guides">Explore guides</a>
          <button class="btn" type="button" data-youtube>Watch XOTIC</button>
        </div>
      </div>
    </div>
    <div class="scroll-cue" aria-hidden="true"><i></i>Scroll</div>
  </div>

  <div class="section wrap">
    <h2 class="reveal">WHAT DO YOU NEED?</h2>
    <div class="paths">
      <a class="path glow reveal" href="#/guides">
        <svg viewBox="0 0 64 64" aria-hidden="true"><path d="M32 4L60 32L32 60L4 32Z"/><path d="M32 16L48 32L32 48L16 32Z"/><path d="M32 4V60"/></svg>
        <div><h3>GUIDES</h3><p>Discover strategies, tutorials and game mechanics.</p></div>
      </a>
      <a class="path glow reveal" href="#/tiers">
        <svg viewBox="0 0 64 64" aria-hidden="true"><path d="M4 10H60M10 24H54M18 38H46M26 52H38"/></svg>
        <div><h3>TIER LISTS</h3><p>Compare rankings and understand the reasoning.</p></div>
      </a>
      <a class="path glow reveal" href="#/codes">
        <svg viewBox="0 0 64 64" aria-hidden="true"><path d="M22 10L4 32L22 54M42 10L60 32L42 54M38 14L26 50"/></svg>
        <div><h3>CODES</h3><p>Find and copy available Roblox game codes.</p></div>
      </a>
    </div>
  </div>

  <div class="wrap">
    <div class="split reveal">
      <h2>EVERY GAME.<br>ONE PLACE.</h2>
      <div class="arrows">
        <button class="icon-btn" type="button" data-rail="-1" aria-label="Scroll games left">&#8592;</button>
        <button class="icon-btn" type="button" data-rail="1" aria-label="Scroll games right">&#8594;</button>
      </div>
    </div>
    <div id="homeHub"></div>
  </div>

  <div class="section wrap">
    <div class="creator">
      <div class="reveal">
        <h2>MORE THAN<br>JUST A GAME.</h2>
        <p class="lead">XOTIC is an upcoming Roblox gaming creator focused on entertaining gameplay, useful guides, creative challenges and memorable experiences.</p>
        <p class="lead" id="ytStatus"></p>
        <button class="btn" type="button" data-youtube id="ytBtn">YouTube</button>
      </div>
      <figure class="frame reveal">
        <canvas id="creatorCanvas" aria-hidden="true"></canvas>
        <figcaption>XOTIC, chapter one</figcaption>
      </figure>
    </div>
  </div>
  <div id="homeCommunity"></div>
</section>

<!-- ================= OTHER VIEWS (filled by JavaScript) ================= -->
<section class="view" data-view="guides" aria-label="Guides">
  <div class="page wrap">
    <h1 tabindex="-1">GUIDES</h1>
    <p class="lead">Search, filter and save strategies for later.</p>
    <p class="notice">Every article here is a demonstration written to show the layout. None is verified game information.</p>
    <div class="filters">
      <div class="filter-row">
        <label><span class="sr">Search guides</span><input class="field" id="guideSearch" type="search" placeholder="Search guides" autocomplete="off"></label>
        <label><span class="sr">Sort guides</span><select class="field" id="guideSort">
          <option value="featured">Sort: Featured</option><option value="az">Sort: A to Z</option>
          <option value="short">Sort: Shortest read</option><option value="long">Sort: Longest read</option>
          <option value="saved">Sort: Favorites first</option>
        </select></label>
        <button class="chip" type="button" id="savedOnly" aria-pressed="false">Favorites only</button>
      </div>
      <div class="chips" id="guideGames" role="group" aria-label="Filter by game"></div>
      <div class="chips" id="guideCats" role="group" aria-label="Filter by category"></div>
    </div>
    <p class="fine" id="guideCount" role="status"></p>
    <div class="cards" id="guideList"></div>
  </div>
</section>

<section class="view" data-view="article" aria-label="Guide article"><div class="page wrap" id="articleBody"></div></section>

<section class="view" data-view="tiers" aria-label="Tier lists">
  <div class="page wrap">
    <h1 tabindex="-1">TIER LISTS</h1>
    <p class="lead">Every placement comes with its reasoning.</p>
    <p class="notice">Demonstration rankings only. The entries are placeholders, not real units or items.</p>
    <div class="filters">
      <label><span class="sr">Search tier lists and entries</span><input class="field" id="tierSearch" type="search" placeholder="Search lists or entries" autocomplete="off"></label>
      <div class="chips" id="tierGames" role="group" aria-label="Filter by game"></div>
    </div>
    <div class="cards" id="tierList"></div>
  </div>
</section>

<section class="view" data-view="tier" aria-label="Tier list"><div class="page wrap" id="tierBody"></div></section>

<section class="view" data-view="codes" aria-label="Codes">
  <div class="page wrap">
    <h1 tabindex="-1">CODES</h1>
    <p class="lead">Pick a game, copy a code, redeem it inside the game.</p>
    <p class="notice">This site has no live data. All codes below are made-up samples and will not redeem. Status labels only show how the categories look.</p>
    <div class="filters">
      <label><span class="sr">Search codes</span><input class="field" id="codeSearch" type="search" placeholder="Search codes or rewards" autocomplete="off"></label>
      <div class="chips" id="codeGames" role="group" aria-label="Choose a game"></div>
      <div class="chips" id="codeStatus" role="group" aria-label="Filter by status"></div>
    </div>
    <div id="codeList" aria-live="polite"></div>
  </div>
</section>

<section class="view" data-view="hubs" aria-label="Game hubs">
  <div class="page wrap">
    <div class="split">
      <h1 tabindex="-1">GAME HUBS</h1>
      <div class="arrows">
        <button class="icon-btn" type="button" data-rail="-1" aria-label="Scroll games left">&#8592;</button>
        <button class="icon-btn" type="button" data-rail="1" aria-label="Scroll games right">&#8594;</button>
      </div>
    </div>
    <p class="lead">These five games are examples. The final XOTIC lineup has not been announced.</p>
    <div id="pageHub"></div>
  </div>
</section>

<section class="view" data-view="community" aria-label="Community"><div id="communityPage" style="padding-top:var(--nav)"></div></section>

<section class="view" data-view="faq" aria-label="FAQ">
  <div class="page wrap">
    <h1 tabindex="-1">QUESTIONS</h1>
    <p class="lead">The short answers about XOTIC.</p>
    <div class="faq" id="faqList"></div>
  </div>
</section>

<section class="view" data-view="contact" aria-label="Contact">
  <div class="page wrap">
    <h1 tabindex="-1">CONTACT</h1>
    <p class="lead">Guide suggestions, corrections and creator enquiries.</p>
    <div id="contactBody"></div>
  </div>
</section>

<section class="view" data-view="missing" aria-label="Page not found">
  <div class="page wrap">
    <h1 tabindex="-1">LOST IN THE DARK.</h1>
    <p class="lead">That page doesn't exist. Head back to the start.</p>
    <a class="btn" href="#/">Go home</a>
  </div>
</section>
</main>

<footer>
  <div class="wrap">
    <svg viewBox="0 0 202 40" role="img" aria-label="XOTIC"><use href="#wordmark"/></svg>
    <nav class="foot-links" aria-label="Footer">
      <a href="#/guides">Guides</a><a href="#/tiers">Tier Lists</a><a href="#/codes">Codes</a><a href="#/hubs">Game Hubs</a>
      <a href="#/community">Community</a><a href="#/faq">FAQ</a><a href="#/contact">Contact</a><a href="#/ask">Ask Xotic</a>
    </nav>
    <div class="chips" style="margin-bottom:2rem">
      <button class="chip" type="button" id="motionPref" aria-pressed="false">Reduce motion</button>
      <button class="chip" type="button" id="cursorPref" aria-pressed="true">Cursor ring</button>
    </div>
    <p class="fine">XOTIC is an independent fan project. It is not affiliated with or endorsed by Roblox Corporation or any game developer. Game names belong to their owners.</p>
    <p class="fine">&copy; <span id="year"></span> XOTIC</p>
  </div>
</footer>

<button class="icon-btn top" type="button" id="toTop" aria-label="Back to top">&#8593;</button>

<!-- ================= OVERLAYS ================= -->
<dialog id="searchDialog" aria-label="Search XOTIC">
  <div class="search-head">
    <input class="field" id="siteSearch" type="search" placeholder="Search guides, games, codes, FAQ" aria-label="Search the site" autocomplete="off">
    <button class="btn small" type="button" data-close>Close</button>
  </div>
  <ul id="results"></ul>
</dialog>

<dialog id="soonDialog" aria-labelledby="soonTitle">
  <h2 id="soonTitle">Coming Soon</h2>
  <p>The XOTIC YouTube channel hasn't launched yet. In the meantime, explore the guides.</p>
  <div class="actions" style="justify-content:center;margin-top:1.5rem">
    <a class="btn solid" href="#/guides" data-close>Explore guides</a>
    <button class="btn" type="button" data-close>Close</button>
  </div>
</dialog>

<aside class="chat" id="chat" role="dialog" aria-label="Ask Xotic" inert>
  <div class="chat-head">
    <svg class="xmark" viewBox="0 0 40 40" aria-hidden="true"><path d="M7 7L33 33M33 7L24 16M16 24L7 33" stroke="#fff" stroke-width="4" fill="none"/></svg>
    <div class="grow"><h2>Ask Xotic</h2><small>Local site search. Not AI, no live data.</small></div>
    <button class="btn small" type="button" id="chatClear">Clear</button>
    <button class="icon-btn" type="button" id="chatClose" aria-label="Close Ask Xotic">&#10005;</button>
  </div>
  <div class="log" id="log" role="log" aria-live="polite"></div>
  <div class="suggest" id="suggest"></div>
  <form id="chatForm">
    <input class="field" id="chatInput" placeholder="Ask about guides or codes" aria-label="Your question" autocomplete="off" maxlength="200">
    <button class="btn small solid" type="submit">Send</button>
  </form>
</aside>

<div class="toast" id="toast" role="status"></div>

<script>
/* =====================================================================
   1. YOUR SETTINGS  (edit these)
   Leave a value as "" to hide it or show "Coming Soon".
   ===================================================================== */
const CONFIG = {
  youtubeUrl: "",          // e.g. "https://www.youtube.com/@yourchannel"
  email: "",               // e.g. "hello@yourdomain.com"
  social: {                // only filled-in links are shown
    Discord: "",
    TikTok: "",
    Instagram: "",
    X: "",
    "Roblox group": ""
  }
};

/* =====================================================================
   2. YOUR CONTENT  (edit these)
   ===================================================================== */
// lastUpdated: use "2027-01-15" only after you have really checked something.
const GAMES = [
  { id:"jujutsu-zero",      name:"Jujutsu Zero",      lastUpdated:"", overview:"Example hub. Planned home for XOTIC's notes on builds, progression and challenges." },
  { id:"blox-fruits",       name:"Blox Fruits",       lastUpdated:"", overview:"Example hub. Planned home for XOTIC's routes, fruit experiments and challenge runs." },
  { id:"anime-expeditions", name:"Anime Expeditions", lastUpdated:"", overview:"Example hub. Planned home for XOTIC's team ideas and stage walkthroughs." },
  { id:"slayer-2",          name:"Slayer 2",          lastUpdated:"", overview:"Example hub. Planned home for XOTIC's progression notes and boss attempts." },
  { id:"broken-blade",      name:"Broken Blade",      lastUpdated:"", overview:"Example hub. Planned home for XOTIC's first impressions and practice drills." }
];

// body = list of [heading, paragraph]. Reading time is calculated for you.
const GUIDES = [
  { slug:"first-hour", game:"jujutsu-zero", category:"Beginner", title:"Plan your first hour in a new game",
    summary:"A simple routine for learning a game without feeling lost.",
    body:[["Start with the basics","Before chasing rare rewards, find the settings menu, check the controls and look at the in-game tutorial or quest list. Knowing how to move, defend and reset your camera saves frustration later."],
          ["Choose one goal","Pick a single target for the session, such as finishing one quest line or learning one boss pattern. A small goal makes progress easy to see."],
          ["Write down what you learn","Keep a short note of where things are and what worked. Those notes can become your first real guide."]] },
  { slug:"practice-loop", game:"blox-fruits", category:"Combat", title:"A practice loop for harder fights",
    summary:"Improve one habit at a time instead of repeating the same mistake.",
    body:[["Watch first","On the first attempts, focus on staying alive. Notice which attacks have a visible warning and which ones catch you out."],
          ["Change one thing","Adjust only one part of your approach between attempts: distance, timing or equipment. If several things change at once, you cannot tell which one helped."],
          ["Take a break","When attempts start feeling rushed, stop for a few minutes. Calm runs teach more than angry ones."]] },
  { slug:"team-roles", game:"anime-expeditions", category:"Strategy", title:"Thinking in team roles",
    summary:"A way to compare any team, whatever the units are called.",
    body:[["Name the jobs","Most teams need something to deal damage, something to slow or control, and something that supports the others. Sort what you own into those jobs."],
          ["Look for gaps","A team of strong damage dealers can still fail if nothing handles fast or grouped enemies."],
          ["Test the change","Swap one member and replay the same stage so the comparison is fair."]] },
  { slug:"resource-budget", game:"slayer-2", category:"Progression", title:"Spending resources without regret",
    summary:"Questions to ask before using a rare item.",
    body:[["Wait if you are unsure","If you don't know what an upgrade changes, find out before spending. Saved resources can still be used later; spent ones often can't be recovered."],
          ["Check the date","Games change with updates. Advice written before a patch may no longer apply, so look for the date on any source."]] },
  { slug:"account-safety", game:"broken-blade", category:"Safety", title:"Keep your account safe while hunting rewards",
    summary:"Spot the common traps around free items and codes.",
    body:[["Never share your password","A real game code is typed into the game itself. It never needs your password, cookie or a download."],
          ["Skip free Robux offers","Sites and messages promising free Robux generators are scams. Close them."],
          ["Turn on extra protection","Use a unique password and enable two-step verification in your account settings. If you are unsure, ask a parent or trusted adult."]] },
  { slug:"record-clip", game:"blox-fruits", category:"Creator", title:"Turn a session into a short video",
    summary:"Plan a clip before you press record.",
    body:[["One clip, one idea","Decide what the viewer should get: a funny moment, a useful trick or a challenge result."],
          ["Open with the payoff","Show the most interesting second early, then explain how you got there."],
          ["Protect privacy","Hide chat and other players' names if the clip shows anything personal."]] }
];

const TIER_NOTE = {
  S:"Best fit for the sample criteria", A:"Strong with a small trade-off",
  B:"Reliable all-round choice", C:"Useful in narrow situations", D:"Needs a specific reason to pick"
};
const makeTierList = (game, title, noun) => ({
  id: game + "-sample", game, title,
  criteria:"Sample criteria: ease of use, consistency and team value.",
  entries:[
    ["S", noun+" Aurora", "Does well on all three sample criteria.", "Example detail: explain the matchups where it shines and what a player needs before using it."],
    ["A", noun+" Eclipse", "Very consistent, slightly harder to learn.", "Example detail: describe the trade-off that keeps it out of the top tier."],
    ["A", noun+" Halo",    "Great team value, weaker alone.", "Example detail: list which partners help it most."],
    ["B", noun+" Vector",  "A dependable middle option.", "Example detail: say when to replace it."],
    ["C", noun+" Ash",     "Only strong in one situation.", "Example detail: name that situation and how you tested it."],
    ["D", noun+" Static",  "Hard to justify under these criteria.", "Example detail: state what would need to change for it to move up."]
  ]
});
const TIERLISTS = [
  makeTierList("jujutsu-zero","Technique ranking layout","Technique"),
  makeTierList("blox-fruits","Fruit ranking layout","Fruit"),
  makeTierList("anime-expeditions","Unit ranking layout","Unit"),
  makeTierList("slayer-2","Style ranking layout","Style"),
  makeTierList("broken-blade","Loadout ranking layout","Loadout")
];

// status: "working", "expired" or "unverified".  checked: "" until you test it.
const CODES = [
  { game:"jujutsu-zero",      code:"SAMPLE-JZ-ONE",   reward:"Example reward", status:"working",    checked:"" },
  { game:"jujutsu-zero",      code:"SAMPLE-JZ-OLD",   reward:"Example reward", status:"expired",    checked:"" },
  { game:"blox-fruits",       code:"SAMPLE-BF-ONE",   reward:"Example reward", status:"working",    checked:"" },
  { game:"blox-fruits",       code:"SAMPLE-BF-NEW",   reward:"Example reward", status:"unverified", checked:"" },
  { game:"anime-expeditions", code:"SAMPLE-AE-NEW",   reward:"Example reward", status:"unverified", checked:"" },
  { game:"slayer-2",          code:"SAMPLE-S2-OLD",   reward:"Example reward", status:"expired",    checked:"" }
];

const hasSocial = () => Object.values(CONFIG.social).some(Boolean);
const FAQS = [
  ["Who is XOTIC?", "XOTIC is an upcoming Roblox gaming creator focused on entertaining gameplay, useful guides, creative challenges and memorable experiences."],
  ["What games will XOTIC cover?", "The final lineup hasn't been announced. Jujutsu Zero, Blox Fruits, Anime Expeditions, Slayer 2 and Broken Blade appear here as examples."],
  ["When will the YouTube channel launch?", CONFIG.youtubeUrl ? "The channel is linked from this site. Use the Watch XOTIC button." : "No launch date has been announced yet."],
  ["How often will guides be updated?", "No update schedule has been promised. Check the date on a guide when one is shown, and treat undated demo content as a placeholder."],
  ["How can I join the community?", hasSocial() ? "Use the official links on the Community page." : "Official community links haven't been published yet. They will appear on the Community page."],
  ["How can I suggest a guide?", CONFIG.email ? "Email your idea to " + CONFIG.email + "." : "A contact address hasn't been published yet. It will appear on the Contact page."]
];

/* =====================================================================
   3. HELPERS
   ===================================================================== */
const $  = (s, el=document) => el.querySelector(s);
const $$ = (s, el=document) => [...el.querySelectorAll(s)];
const esc = v => String(v).replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const gameName = id => (GAMES.find(g => g.id === id) || {name:id}).name;
const minutes = g => Math.max(1, Math.ceil((g.summary + g.body.flat().join(" ")).split(/\s+/).length / 220));
const safeUrl = u => /^https?:\/\//i.test(u) ? u : "";

// localStorage can be blocked (private mode), so every call is protected.
const store = {
  get(k, fallback){ try { const v = localStorage.getItem("xotic:"+k); return v === null ? fallback : JSON.parse(v); } catch { return fallback; } },
  set(k, v){ try { localStorage.setItem("xotic:"+k, JSON.stringify(v)); } catch {} }
};
let favorites = store.get("favorites", []);
if (!Array.isArray(favorites)) favorites = [];

const reducedQuery = matchMedia("(prefers-reduced-motion: reduce)");
let calm = store.get("calm", false);
const isCalm = () => calm || reducedQuery.matches;

let toastTimer;
function toast(message){
  const t = $("#toast");
  t.textContent = message;
  t.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove("show"), 2800);
}
async function copyText(text, message){
  let ok = false;
  try { await navigator.clipboard.writeText(text); ok = true; }
  catch {  // fallback for older browsers and some local files
    const area = document.createElement("textarea");
    area.value = text; area.style.position = "fixed"; area.style.opacity = "0";
    document.body.append(area); area.select();
    try { ok = document.execCommand("copy"); } catch {}
    area.remove();
  }
  toast(ok ? message : "Copy failed. Select the text and copy it yourself.");
}

/* Abstract SVG artwork, unique for each seed */
function art(seed, count=16){
  let n = [...seed].reduce((a,c) => a*31 + c.charCodeAt(0) >>> 0, 7);
  const rand = () => (n = (n*1664525 + 1013904223) >>> 0) / 4294967296;
  const a = rand()*260, b = rand()*300, c = rand()*300, d = rand()*260;
  let paths = "";
  for (let i=0; i<count; i++){
    const o = i*(5 + rand()*1.5);
    paths += `<path d="M-20 ${a+o} C ${60+o} ${b-o}, ${200-o} ${c+o*1.6}, 320 ${d+o*.4}" stroke-opacity="${(.08 + .7*Math.sin(Math.PI*i/count)**3).toFixed(2)}"/>`;
  }
  const turn = Math.round(rand()*80 - 40);
  return `<svg viewBox="0 0 300 300" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><g fill="none" stroke="#e5e5e5" stroke-width="1" transform="rotate(${turn} 150 150) translate(150 150) scale(1.45) translate(-150 -150)">${paths}</g></svg>`;
}

/* Filter buttons: one selected value per group */
function chips(el, options, current, onPick){
  el.innerHTML = options.map(([value,label]) => `<button type="button" class="chip" data-value="${esc(value)}" aria-pressed="${value===current}">${esc(label)}</button>`).join("");
  el.onclick = e => {
    const b = e.target.closest("button");
    if (!b) return;
    $$("button", el).forEach(x => x.setAttribute("aria-pressed", x === b));
    onPick(b.dataset.value);
  };
}
const gameOptions = (all="All games") => [["all",all], ...GAMES.map(g => [g.id, g.name])];

/* =====================================================================
   4. GUIDES
   ===================================================================== */
const guideState = { q:"", game:"all", cat:"all", sort:"featured", saved:false };

const heart = '<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 3h12v18l-6-4-6 4z"/></svg>';
const favButton = (g, cls="fav") =>
  `<button type="button" class="icon-btn ${cls}" data-fav="${g.slug}" aria-pressed="${favorites.includes(g.slug)}" aria-label="Favorite: ${esc(g.title)}">${heart}</button>`;

function renderGuides(){
  const s = guideState, q = s.q.trim().toLowerCase();
  let list = GUIDES.filter(g =>
    (s.game === "all" || g.game === s.game) &&
    (s.cat === "all" || g.category === s.cat) &&
    (!s.saved || favorites.includes(g.slug)) &&
    (g.title + g.summary + g.category + gameName(g.game) + g.body.flat().join(" ")).toLowerCase().includes(q));
  const sorters = {
    az:(a,b) => a.title.localeCompare(b.title),
    short:(a,b) => minutes(a)-minutes(b) || a.title.length-b.title.length,
    long:(a,b) => minutes(b)-minutes(a) || b.body.length-a.body.length,
    saved:(a,b) => favorites.includes(b.slug) - favorites.includes(a.slug)
  };
  if (sorters[s.sort]) list.sort(sorters[s.sort]);
  $("#guideCount").textContent = `${list.length} of ${GUIDES.length} demo guides`;
  $("#guideList").innerHTML = list.map(g => `
    <article class="card">
      ${favButton(g)}
      <a href="#/guides/${g.slug}">
        <div class="art">${art(g.slug)}</div>
        <div class="meta"><span class="tag demo">Demo</span><span>${esc(gameName(g.game))}</span></div>
        <h3 style="margin-top:.8rem">${esc(g.title)}</h3>
        <p>${esc(g.summary)}</p>
        <div class="meta"><span class="tag">${esc(g.category)}</span><span>${minutes(g)} min read</span></div>
      </a>
    </article>`).join("") ||
    `<div class="empty">No guides match. Clear the search, pick "All games", or turn off "Favorites only".</div>`;
}

const crumbs = items => `<nav aria-label="Breadcrumb"><ol class="crumbs">${items.map(([label,href]) =>
  `<li>${href ? `<a href="${href}">${esc(label)}</a>` : `<span aria-current="page">${esc(label)}</span>`}</li>`).join("")}</ol></nav>`;

function renderArticle(slug){
  const g = GUIDES.find(x => x.slug === slug);
  if (!g) return false;
  const related = GUIDES.filter(x => x !== g).slice(0,3);
  $("#articleBody").innerHTML = `
    <article class="article">
      ${crumbs([["Home","#/"],["Guides","#/guides"],[g.title]])}
      <h1 tabindex="-1">${esc(g.title)}</h1>
      <div class="meta" style="margin-bottom:2rem">
        <span class="tag demo">Demonstration article</span><a href="#/hubs/${g.game}">${esc(gameName(g.game))}</a>
        <span>${esc(g.category)}</span><span>${minutes(g)} min read</span>${favButton(g,"")}
      </div>
      <p class="notice">This is general sample advice to show the article layout. It is not tested information about ${esc(gameName(g.game))}.</p>
      <p class="lead">${esc(g.summary)}</p>
      ${g.body.map(([h,p]) => `<h2>${esc(h)}</h2><p>${esc(p)}</p>`).join("")}
      <h2>Keep reading</h2>
      <ul class="list">${related.map(r => `<li><a href="#/guides/${r.slug}">${esc(r.title)}</a></li>`).join("")}</ul>
    </article>`;
  return true;
}

/* =====================================================================
   5. TIER LISTS
   ===================================================================== */
const tierState = { q:"", game:"all" };
function renderTiers(){
  const q = tierState.q.trim().toLowerCase();
  const list = TIERLISTS.filter(t => (tierState.game === "all" || t.game === tierState.game) &&
    (t.title + gameName(t.game) + t.entries.map(e => e[1]).join(" ")).toLowerCase().includes(q));
  $("#tierList").innerHTML = list.map(t => `
    <article class="card"><a href="#/tiers/${t.id}">
      <div class="art">${art(t.id, 9)}</div>
      <div class="meta"><span class="tag demo">Demo</span><span>${esc(gameName(t.game))}</span></div>
      <h3 style="margin-top:.8rem">${esc(t.title)}</h3>
      <p>${esc(t.criteria)}</p>
      <div class="meta">${t.entries.length} sample entries</div>
    </a></article>`).join("") || `<div class="empty">No tier lists match. Try another game or a shorter search.</div>`;
}

function renderTier(id){
  const t = TIERLISTS.find(x => x.id === id);
  if (!t) return false;
  $("#tierBody").innerHTML = `
    ${crumbs([["Home","#/"],["Tier Lists","#/tiers"],[t.title]])}
    <h1 tabindex="-1">${esc(t.title)}</h1>
    <p class="meta"><span class="tag demo">Demonstration ranking</span><a href="#/hubs/${t.game}">${esc(gameName(t.game))}</a></p>
    <p class="notice">${esc(t.criteria)} These placeholders do not rank anything that exists in the game.</p>
    <div class="filter-row" style="margin-bottom:2rem">
      <input class="field" id="entrySearch" type="search" placeholder="Search this list" aria-label="Search this list">
      <button type="button" class="chip" id="expandAll" aria-pressed="false">Expand all</button>
    </div>
    ${Object.keys(TIER_NOTE).map(tier => {
      const rows = t.entries.filter(e => e[0] === tier);
      return !rows.length ? "" : `<section class="tier-row tier-${tier}" aria-label="${tier} tier">
        <div class="tier-letter">${tier}</div>
        <div>${rows.map(([,name,why,detail]) => `
          <div class="rank" data-name="${esc((name+" "+why).toLowerCase())}">
            <button type="button" aria-expanded="false">
              <span><strong>${esc(name)}</strong><small>${esc(why)}</small></span><i class="plus" aria-hidden="true"></i>
            </button>
            <div class="collapse"><div><div class="inner">${esc(TIER_NOTE[tier])}. ${esc(detail)}</div></div></div>
          </div>`).join("")}
        </div></section>`;
    }).join("")}
    <p class="empty" id="noEntry" hidden>No entries match your search.</p>`;

  const body = $("#tierBody");
  $("#entrySearch").oninput = e => {
    const q = e.target.value.trim().toLowerCase();
    $$(".rank", body).forEach(r => r.hidden = !r.dataset.name.includes(q));
    $$(".tier-row", body).forEach(row => row.hidden = !$$(".rank", row).some(r => !r.hidden));
    $("#noEntry").hidden = $$(".rank", body).some(r => !r.hidden);
  };
  $("#expandAll").onclick = e => {
    const open = e.currentTarget.getAttribute("aria-pressed") !== "true";
    e.currentTarget.setAttribute("aria-pressed", open);
    e.currentTarget.textContent = open ? "Collapse all" : "Expand all";
    $$(".rank button", body).forEach(b => setOpen(b, open));
  };
  return true;
}
function setOpen(button, open){
  button.setAttribute("aria-expanded", open);
  (button.closest("h2") || button).nextElementSibling.classList.toggle("open", open);
}

/* =====================================================================
   6. CODES
   ===================================================================== */
const codeState = { q:"", game:"all", status:"all" };
function renderCodes(){
  const q = codeState.q.trim().toLowerCase();
  const list = CODES.filter(c => (codeState.game === "all" || c.game === codeState.game) &&
    (codeState.status === "all" || c.status === codeState.status) &&
    (c.code + c.reward + gameName(c.game)).toLowerCase().includes(q));
  const labels = { working:"Working", expired:"Expired", unverified:"Unverified" };
  $("#codeList").innerHTML = list.map(c => `
    <div class="code ${c.status}">
      <div><code>${esc(c.code)}</code><div class="meta"><span class="tag demo">Sample, not real</span><span>${esc(gameName(c.game))}</span></div></div>
      <div class="meta"><span class="tag">${labels[c.status]} (example)</span><span>${esc(c.reward)}</span><span>Last checked: ${c.checked ? esc(c.checked) : "never"}</span></div>
      <button type="button" class="btn small" data-copy="${esc(c.code)}" aria-label="Copy code ${esc(c.code)}">Copy</button>
    </div>`).join("") || `<div class="empty">No codes here yet. Try another game or status.</div>`;
}

/* =====================================================================
   7. GAME HUBS (used on the home page and the hubs page)
   ===================================================================== */
let currentGame = store.get("game", GAMES[0].id);
if (!GAMES.some(g => g.id === currentGame)) currentGame = GAMES[0].id;

function buildHub(root){
  root.innerHTML = `<div class="rail" role="group" aria-label="Choose a game">${GAMES.map(g =>
    `<button type="button" class="poster glow" data-game="${g.id}" aria-pressed="false">${art(g.id, 22)}<span>${esc(g.name)}</span></button>`).join("")}</div>
    <div class="hub-slot" aria-live="polite"></div>`;
  $(".rail", root).onclick = e => {
    const b = e.target.closest("[data-game]");
    if (!b) return;
    if (root.id === "pageHub") location.hash = "#/hubs/" + b.dataset.game;
    else selectGame(b.dataset.game);
  };
}
function selectGame(id){
  currentGame = id;
  store.set("game", id);
  const g = GAMES.find(x => x.id === id);
  const items = (list, make, none) => list.length ? `<ul class="list">${list.map(x => `<li>${make(x)}</li>`).join("")}</ul>` : `<p class="fine">${none}</p>`;
  const html = `
    <div class="hub-panel">
      <h3>${esc(g.name)}</h3>
      <p class="lead">${esc(g.overview)}</p>
      <div class="meta"><span class="tag demo">Example content</span><span>Last updated: ${g.lastUpdated ? esc(g.lastUpdated) : "no verified data yet"}</span></div>
      <div class="hub-grid">
        <div><h4>Guides</h4>${items(GUIDES.filter(x => x.game===id), x => `<a href="#/guides/${x.slug}">${esc(x.title)}</a>`, "No guides yet.")}</div>
        <div><h4>Tier lists</h4>${items(TIERLISTS.filter(x => x.game===id), x => `<a href="#/tiers/${x.id}">${esc(x.title)} (demo)</a>`, "No tier lists yet.")}</div>
        <div><h4>Codes</h4>${items(CODES.filter(x => x.game===id), x => `<a href="#/codes/${x.game}">${esc(x.code)} (sample)</a>`, "No codes listed yet.")}</div>
      </div>
    </div>`;
  $$(".hub-slot").forEach(s => s.innerHTML = html);
  $$("[data-game]").forEach(b => b.setAttribute("aria-pressed", b.dataset.game === id));
}

/* =====================================================================
   8. COMMUNITY, FAQ, CONTACT, YOUTUBE
   ===================================================================== */
function communityMarkup(level){
  const links = Object.entries(CONFIG.social).filter(([,u]) => safeUrl(u));
  let waves = "";
  for (let i=0;i<22;i++) waves += `<path d="M-100 ${300+i*9} C 250 ${40+i*16}, 620 ${560-i*11}, 1300 ${90+i*12}" stroke-opacity="${(.06+i/60).toFixed(2)}"/>`;
  return `<div class="community section">
    <svg viewBox="0 0 1200 600" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><g class="drift" fill="none" stroke="#a0a0a0">${waves}</g></svg>
    <div class="wrap">
      <h${level} tabindex="-1" class="reveal">EVERY GAME<br>HAS A STORY.</h${level}>
      <div class="end reveal">
        <p class="lead">Share the clutch moments, the failed attempts and the ideas you want to see next. XOTIC is just getting started, and there is room for yours.</p>
        ${links.length
          ? `<div class="actions">${links.map(([n,u]) => `<a class="btn" href="${esc(u)}" target="_blank" rel="noopener noreferrer">${esc(n)}</a>`).join("")}</div>`
          : `<p class="fine">Official community links are coming soon. Be careful with anyone claiming to run a XOTIC server before links appear here.</p>
             <div class="actions"><a class="btn" href="#/faq">Read the FAQ</a></div>`}
      </div>
    </div>
  </div>`;
}

function renderStatic(){
  $("#homeCommunity").innerHTML = communityMarkup(2);
  $("#communityPage").innerHTML = communityMarkup(1);

  $("#faqList").innerHTML = FAQS.map(([q,a],i) => `
    <div class="faq-item">
      <h2><button type="button" id="q${i}" aria-expanded="false" aria-controls="a${i}"><span>${esc(q)}</span><i class="plus" aria-hidden="true"></i></button></h2>
      <div class="collapse" id="a${i}" role="region" aria-labelledby="q${i}"><div><div class="inner">${esc(a)}</div></div></div>
    </div>`).join("");

  $("#contactBody").innerHTML = CONFIG.email
    ? `<a class="big-mail" href="mailto:${esc(CONFIG.email)}">${esc(CONFIG.email)}</a>
       <div class="actions"><a class="btn solid" href="mailto:${esc(CONFIG.email)}">Write an email</a>
       <button type="button" class="btn" data-copy="${esc(CONFIG.email)}" data-msg="Email address copied">Copy address</button></div>`
    : `<p class="big-mail">Email coming soon.</p><p class="lead">No contact address has been published yet.</p>
       <div class="actions"><a class="btn" href="#/faq">Read the FAQ</a></div>`;

  const live = safeUrl(CONFIG.youtubeUrl);
  $("#ytStatus").textContent = live ? "New videos live on YouTube." : "The YouTube channel is coming soon.";
  $("#ytBtn").textContent = live ? "Visit the channel" : "YouTube: coming soon";
}

function openYouTube(){
  const url = safeUrl(CONFIG.youtubeUrl);
  if (url) window.open(url, "_blank", "noopener");
  else $("#soonDialog").showModal();
}

/* =====================================================================
   9. SITE SEARCH
   ===================================================================== */
const INDEX = [
  ...GUIDES.map(g => ({ type:"Guide", title:g.title, url:"#/guides/"+g.slug, text:[g.summary,g.category,gameName(g.game),...g.body.flat()].join(" ") })),
  ...TIERLISTS.map(t => ({ type:"Tier list", title:`${gameName(t.game)}: ${t.title}`, url:"#/tiers/"+t.id, text:t.entries.map(e => e[1]).join(" ") })),
  ...GAMES.map(g => ({ type:"Game hub", title:g.name, url:"#/hubs/"+g.id, text:g.overview })),
  ...CODES.map(c => ({ type:"Sample code", title:c.code, url:"#/codes/"+c.game, text:gameName(c.game)+" "+c.reward+" "+c.status })),
  ...FAQS.map(([q,a]) => ({ type:"FAQ", title:q, url:"#/faq", text:a })),
  { type:"Page", title:"Community", url:"#/community", text:"social discord join" },
  { type:"Page", title:"Contact", url:"#/contact", text:"email suggest" }
];
function searchSite(q){
  const words = q.toLowerCase().split(/\s+/).filter(Boolean);
  return INDEX.map(item => {
    const title = item.title.toLowerCase(), all = `${title} ${item.type} ${item.text}`.toLowerCase();
    const ok = words.every(w => all.includes(w));
    return { item, score: ok ? 1 + words.filter(w => title.includes(w)).length*3 : 0 };
  }).filter(x => x.score).sort((a,b) => b.score-a.score).map(x => x.item);
}
function renderSearch(){
  const q = $("#siteSearch").value.trim();
  const found = q ? searchSite(q).slice(0,12) : INDEX.filter(i => i.type === "Game hub");
  $("#results").innerHTML = found.map(i => `<li><a href="${i.url}"><span>${esc(i.title)}</span><small>${i.type}</small></a></li>`).join("")
    || `<li class="empty">Nothing found. Try a game name, "codes" or "launch".</li>`;
}
function openSearch(){
  closeMenu(); closeChat();
  const d = $("#searchDialog");
  if (!d.open) d.showModal();
  $("#siteSearch").value = "";
  renderSearch();
  $("#siteSearch").focus();
}

/* =====================================================================
   10. ASK XOTIC (matches words against the data above; no AI, no network)
   ===================================================================== */
const SUGGESTIONS = ["Who is XOTIC?","When does the channel launch?","Blox Fruits guides","Jujutsu Zero codes","How do I stay safe?"];
const STOP = new Set("a an the is are was do does did how what when where who why can could i me my you your to of for in on and or with will would show give get tell about any some please there it this that be have has need want".split(" "));

function answer(question){
  const q = question.toLowerCase();
  const link = (label, url) => ({label, url});
  if (/^\s*(hi|hello|hey|yo)\b/.test(q)) return { text:"Hi. Ask me about guides, tier lists, codes or XOTIC itself.", links:[] };
  if (/(are you|you an?) .*(ai|bot|human|real)/.test(q)) return { text:"I'm not an AI or a person. I'm a small search helper that looks through this site's stored text.", links:[] };

  const game = GAMES.find(g => q.includes(g.name.toLowerCase()) || q.includes(g.id));
  if (/\bcodes?\b/.test(q)){
    const n = CODES.filter(c => !game || c.game === game.id).length;
    return { text: n ? `I have ${n} sample code${n>1?"s":""}${game ? " for "+game.name : ""}. They are made up for demonstration and will not redeem. I can't check live codes.`
                     : `No codes are stored for ${game.name} yet.`, links:[link("Open codes", "#/codes" + (game ? "/"+game.id : ""))] };
  }
  if (/\b(tier|tiers|best|rank|ranking|meta)\b/.test(q)){
    const lists = TIERLISTS.filter(t => !game || t.game === game.id);
    return { text:"I only have demonstration rankings with placeholder entries, so I can't tell you what is actually best.",
             links: lists.slice(0,3).map(t => link(`${gameName(t.game)} (demo)`, "#/tiers/"+t.id)) };
  }
  if (/(launch|youtube|channel|video|release)/.test(q)) return { text:FAQS[2][1], links:[link("FAQ","#/faq")] };
  if (/(safe|scam|password|robux|hack)/.test(q)){
    const g = GUIDES.find(x => x.category === "Safety");
    if (g) return { text:g.body[0][1], links:[link(g.title, "#/guides/"+g.slug)] };
  }
  if (game){
    const guides = GUIDES.filter(g => g.game === game.id);
    return { text: guides.length ? `Here is what's stored for ${game.name}. These are demo articles.` : `No guides are stored for ${game.name} yet.`,
             links:[...guides.map(g => link(g.title, "#/guides/"+g.slug)), link(game.name+" hub", "#/hubs/"+game.id)] };
  }
  // General matching: count how many meaningful words each entry contains.
  const words = (q.match(/[a-z0-9]+/g) || []).filter(w => w.length > 2 && !STOP.has(w));
  const score = text => { const t = text.toLowerCase(); return words.filter(w => t.includes(w)).length; };
  const faq = FAQS.map(([fq,fa]) => ({ fa, s: score(fq)*2 + score(fa) })).sort((a,b) => b.s-a.s)[0];
  const hits = INDEX.filter(i => i.type !== "FAQ").map(i => ({ i, s: score(i.title)*2 + score(i.text) })).filter(x => x.s).sort((a,b) => b.s-a.s);
  if (faq && faq.s >= 2 && (!hits.length || faq.s >= hits[0].s)) return { text:faq.fa, links:[link("FAQ","#/faq")] };
  if (hits.length) return { text:"This is the closest match I found on the site:", links:hits.slice(0,3).map(x => link(x.i.title, x.i.url)) };
  return { text:"I don't have an answer for that. I only know what is written on this site. Try a game name, \"codes\" or \"launch\".", links:[] };
}

function addBubble(text, who="bot", links=[]){
  const b = document.createElement("div");
  b.className = "bubble " + who;
  b.textContent = text;  // textContent keeps typed input harmless
  links.forEach(l => { const a = document.createElement("a"); a.href = l.url; a.textContent = l.label; b.append(a); });
  $("#log").append(b);
  $("#log").scrollTop = $("#log").scrollHeight;
}
function ask(text){
  if (!text.trim()) return;
  addBubble(text.trim(), "me");
  const reply = answer(text);
  addBubble(reply.text, "bot", reply.links);
}
function resetChat(){
  $("#log").innerHTML = "";
  addBubble("Ask me about this site's guides, demo tier lists, sample codes or XOTIC. I search stored text only.");
}
let chatOpener;
function openChat(){
  closeMenu();
  $$("dialog[open]").forEach(d => d.close());
  chatOpener = document.activeElement;
  const c = $("#chat");
  c.inert = false; c.classList.add("open");
  setTimeout(() => (matchMedia("(pointer:fine)").matches ? $("#chatInput") : $("#chatClose")).focus(), 60);
}
function closeChat(returnFocus){
  const c = $("#chat");
  if (!c.classList.contains("open")) return;
  c.classList.remove("open"); c.inert = true;
  if (returnFocus && chatOpener && chatOpener.isConnected) chatOpener.focus();
}

/* =====================================================================
   11. MENU AND ROUTER
   ===================================================================== */
function setMenu(open){
  $("#menu").classList.toggle("open", open);
  $("#nav").classList.toggle("open", open);
  $("#burger").setAttribute("aria-expanded", open);
  document.body.classList.toggle("lock", open);
  $("#main").inert = open;
  $("footer").inert = open;
}
const closeMenu = () => setMenu(false);

let firstRoute = true, lastPath = "";
function route(){
  const [page="", param] = location.hash.replace(/^#\/?/,"").split("/");

  // "#/ask" opens the assistant on top of the current page.
  if (page === "ask"){
    history.replaceState(null, "", "#/" + lastPath);
    if (firstRoute) route();
    openChat();
    return;
  }
  let view = page || "home";
  if (page === "guides" && param) view = renderArticle(param) ? "article" : "missing";
  else if (page === "tiers" && param) view = renderTier(param) ? "tier" : "missing";
  else if (page === "codes"){
    codeState.game = GAMES.some(g => g.id === param) ? param : codeState.game;
    $$("#codeGames button").forEach(b => b.setAttribute("aria-pressed", b.dataset.value === codeState.game));
    renderCodes();
  }
  else if (page === "hubs") selectGame(GAMES.some(g => g.id === param) ? param : currentGame);
  if (page === "guides" && !param) renderGuides();
  if (!$(`[data-view="${CSS.escape(view)}"]`)) view = "missing";

  lastPath = location.hash.replace(/^#\/?/,"");
  closeMenu(); closeChat();
  $$("dialog[open]").forEach(d => d.close());
  $$(".view").forEach(v => v.classList.toggle("active", v.dataset.view === view));

  const section = { article:"guides", tier:"tiers" }[view] || view;
  $$("[data-nav]").forEach(a => a.dataset.nav === section ? a.setAttribute("aria-current","page") : a.removeAttribute("aria-current"));

  const heading = $(".view.active h1");
  document.title = view === "home" || !heading ? "XOTIC | Play Beyond the Ordinary" : `${heading.textContent.trim()} | XOTIC`;
  scrollTo({ top:0, behavior:"instant" });
  if (!firstRoute){
    heading && heading.focus({ preventScroll:true });
    const p = $("#progress"); p.classList.remove("run"); void p.offsetWidth; p.classList.add("run");
  }
  firstRoute = false;
  observeReveals();
  fitHeadline();
  onScroll();
}

/* =====================================================================
   12. MOTION: ribbons, reveals, parallax, cursor
   ===================================================================== */
function ribbons(canvas, layers){
  const ctx = canvas.getContext("2d");
  let w = 0, h = 0, visible = false, frame = 0, last = 0, time = 8;

  function draw(){
    ctx.clearRect(0,0,w,h);
    const glow = ctx.createRadialGradient(w*.72,h*.3,0, w*.72,h*.3, Math.max(w,h)*.7);
    glow.addColorStop(0,"rgba(110,110,110,.2)"); glow.addColorStop(1,"rgba(0,0,0,0)");
    ctx.fillStyle = glow; ctx.fillRect(0,0,w,h);

    const strands = w < 700 ? 34 : 68, steps = w < 700 ? 60 : 100;
    layers.forEach((r, index) => {
      const t = time * r.speed;
      const points = [];
      for (let i=0;i<=steps;i++){
        const u = i/steps;
        const x = u*w*1.3 - w*.15;
        const y = h*(r.y - r.tilt*(u-.5) + r.amp*Math.sin(u*r.freq*6.28 + t + r.phase) + r.amp*.35*Math.sin(u*r.freq*13 - t*1.6 + index));
        const twist = u*r.twist + t*.7 + r.phase;
        const half = h*r.width*(.25 + .75*Math.sin(Math.PI*u)**2);
        points.push([x, y, Math.sin(twist)*half*.45, Math.cos(twist)*half]);
      }
      const at = (p, s) => [p[0] + p[2]*s, p[1] + p[3]*s];

      // Dark body first, so front ribbons hide the ones behind (depth).
      ctx.globalCompositeOperation = "source-over";
      ctx.globalAlpha = .45; ctx.fillStyle = "#050505";
      ctx.beginPath();
      points.forEach(p => ctx.lineTo(...at(p,1)));
      for (let i=points.length-1;i>=0;i--) ctx.lineTo(...at(points[i],-1));
      ctx.fill();

      // Then fine silver strands with a moving highlight.
      ctx.globalCompositeOperation = "lighter";
      const shine = ctx.createLinearGradient(0,0,w,h*.3);
      const move = .5 + .22*Math.sin(t*.8 + index);
      shine.addColorStop(0,"#222"); shine.addColorStop(move*.6,"#999");
      shine.addColorStop(move,"#fff"); shine.addColorStop(Math.min(.98, move+.2),"#555"); shine.addColorStop(1,"#bbb");
      ctx.strokeStyle = shine; ctx.lineWidth = 1;
      for (let k=0;k<strands;k++){
        const s = k/(strands-1)*2 - 1;
        const highlight = Math.exp(-((s - .55*Math.sin(t*.6 + index*2))**2)*22);
        ctx.globalAlpha = Math.min(1, (.05 + .5*highlight + .3*Math.abs(s)**7) * r.alpha * (w < 700 ? 1.25 : 1));
        ctx.beginPath();
        points.forEach(p => ctx.lineTo(...at(p,s)));
        ctx.stroke();
      }
    });
    ctx.globalAlpha = 1; ctx.globalCompositeOperation = "source-over";
  }
  function loop(now){
    frame = 0;
    if (!visible || document.hidden || isCalm()) return;
    if (now - last > 32){                 // about 30 frames per second saves battery
      time += Math.min(.05, (now - last)/1000);
      last = now; draw();
    }
    frame = requestAnimationFrame(loop);
  }
  function start(){ if (!frame && visible && !isCalm()) frame = requestAnimationFrame(loop); }
  function resize(){
    const rect = canvas.getBoundingClientRect();
    if (!rect.width) return;
    const dpr = Math.min(devicePixelRatio || 1, 1.5);
    w = canvas.clientWidth; h = canvas.clientHeight;
    canvas.width = w*dpr; canvas.height = h*dpr;
    ctx.setTransform(dpr,0,0,dpr,0,0);
    draw();
  }
  new ResizeObserver(resize).observe(canvas);
  new IntersectionObserver(([e]) => { visible = e.isIntersecting; start(); }).observe(canvas);
  document.addEventListener("visibilitychange", start);
  return { start };
}

let revealObserver;
function observeReveals(){
  if (!("IntersectionObserver" in window)) return $$(".reveal").forEach(el => el.classList.add("in"));
  revealObserver ||= new IntersectionObserver(entries => entries.forEach(e => {
    if (e.isIntersecting){ e.target.classList.add("in"); revealObserver.unobserve(e.target); }
  }), { threshold:.08 });
  $$(".view.active .reveal:not(.in)").forEach(el => revealObserver.observe(el));
}

function onScroll(){
  $("#nav").classList.toggle("scrolled", scrollY > 20);
  $("#toTop").classList.toggle("show", scrollY > 600);
  const content = $("#heroContent");
  if (content) content.style.transform = !isCalm() && scrollY < innerHeight ? `translate3d(0,${scrollY*.12}px,0)` : "";
}

// Keeps the big headline inside the screen, whichever font loads.
function fitHeadline(){
  const h = $(".hero h1");
  if (!h.clientWidth) return;
  h.style.fontSize = "";
  const widest = Math.max(...$$(".line > span", h).map(s => s.offsetWidth));
  if (widest > h.clientWidth) h.style.fontSize = (parseFloat(getComputedStyle(h).fontSize) * h.clientWidth / widest * .99) + "px";
}

function initMotion(){
  const animations = [
    ribbons($("#heroCanvas"), [
      { y:.24, amp:.09, width:.13, freq:.9, twist:5,   speed:.22, phase:2.2, tilt:.25, alpha:.45 },
      { y:.40, amp:.14, width:.25, freq:.75,twist:6.5, speed:.17, phase:0,   tilt:.42, alpha:1 },
      { y:.58, amp:.10, width:.14, freq:1.1,twist:4,   speed:.26, phase:4,   tilt:.18, alpha:.55 }
    ]),
    ribbons($("#creatorCanvas"), [
      { y:.35, amp:.12, width:.2,  freq:.8, twist:6, speed:.18, phase:1,  tilt:-.35, alpha:.7 },
      { y:.62, amp:.15, width:.24, freq:.7, twist:7, speed:.14, phase:3.6,tilt:.3,   alpha:1 }
    ])
  ];

  const hero = $("#hero"), cursor = $("#cursor"), fine = matchMedia("(hover:hover) and (pointer:fine)");
  let ring = store.get("cursor", true);
  const syncPrefs = () => {
    document.documentElement.classList.toggle("calm", calm);
    $("#motionPref").setAttribute("aria-pressed", calm);
    $("#cursorPref").setAttribute("aria-pressed", ring);
    $("#cursorPref").hidden = !fine.matches;
    if (!ring || !fine.matches) document.documentElement.classList.remove("has-cursor");
  };
  syncPrefs();
  $("#motionPref").onclick = () => { calm = !calm; store.set("calm", calm); syncPrefs(); onScroll(); animations.forEach(a => a.start()); };
  $("#cursorPref").onclick = () => { ring = !ring; store.set("cursor", ring); syncPrefs(); };

  addEventListener("pointermove", e => {
    if (e.pointerType !== "mouse" || isCalm()) return;
    hero.style.setProperty("--px", ((e.clientX/innerWidth - .5) * -22) + "px");
    hero.style.setProperty("--py", ((e.clientY/innerHeight - .5) * -16) + "px");
    if (!ring || !fine.matches) return;
    document.documentElement.classList.add("has-cursor");
    cursor.style.transform = `translate3d(${e.clientX}px,${e.clientY}px,0)`;
    cursor.classList.toggle("hot", !!e.target.closest("a,button,select,input"));
  }, { passive:true });
  document.addEventListener("pointerleave", () => document.documentElement.classList.remove("has-cursor"));
}

/* =====================================================================
   13. START
   ===================================================================== */
document.documentElement.classList.add("js");
$("#year").textContent = new Date().getFullYear();

// Play the intro only once per browser session.
try {
  if (sessionStorage.getItem("xotic:intro")) $("#curtain").remove();
  else sessionStorage.setItem("xotic:intro","1");
} catch {}

renderStatic();
buildHub($("#homeHub"));
buildHub($("#pageHub"));
selectGame(currentGame);

chips($("#guideGames"), gameOptions(), "all", v => { guideState.game = v; renderGuides(); });
chips($("#guideCats"), [["all","All categories"], ...[...new Set(GUIDES.map(g => g.category))].map(c => [c,c])], "all", v => { guideState.cat = v; renderGuides(); });
chips($("#tierGames"), gameOptions(), "all", v => { tierState.game = v; renderTiers(); });
chips($("#codeGames"), gameOptions(), "all", v => { codeState.game = v; history.replaceState(null,"","#/codes" + (v==="all" ? "" : "/"+v)); renderCodes(); });
chips($("#codeStatus"), [["all","All"],["working","Working"],["expired","Expired"],["unverified","Unverified"]], "all", v => { codeState.status = v; renderCodes(); });
chips($("#suggest"), SUGGESTIONS.map(s => [s,s]), null, v => ask(v));

$("#guideSearch").oninput = e => { guideState.q = e.target.value; renderGuides(); };
$("#guideSort").value = guideState.sort = store.get("sort", "featured");
$("#guideSort").onchange = e => { guideState.sort = e.target.value; store.set("sort", guideState.sort); renderGuides(); };
$("#savedOnly").onclick = e => { guideState.saved = !guideState.saved; e.currentTarget.setAttribute("aria-pressed", guideState.saved); renderGuides(); };
$("#tierSearch").oninput = e => { tierState.q = e.target.value; renderTiers(); };
$("#codeSearch").oninput = e => { codeState.q = e.target.value; renderCodes(); };
renderGuides(); renderTiers(); renderCodes();

// One click handler for buttons that are created on the fly.
document.addEventListener("click", e => {
  const t = e.target.closest("button, a");
  if (!t) return;
  if (t.dataset.fav){
    const slug = t.dataset.fav;
    favorites = favorites.includes(slug) ? favorites.filter(x => x !== slug) : [...favorites, slug];
    store.set("favorites", favorites);
    const on = favorites.includes(slug);
    $$(`[data-fav="${slug}"]`).forEach(b => b.setAttribute("aria-pressed", on));
    if (guideState.saved || guideState.sort === "saved") renderGuides();
    toast(on ? "Added to favorites" : "Removed from favorites");
  }
  if (t.dataset.copy) copyText(t.dataset.copy, t.dataset.msg || `Copied ${t.dataset.copy} (sample code)`);
  if (t.hasAttribute("data-youtube")) openYouTube();
  if (t.hasAttribute("data-ask")) openChat();
  if (t.hasAttribute("data-close")) t.closest("dialog").close();
  if (t.dataset.rail){
    const rail = $(".view.active .rail");
    rail.scrollBy({ left: rail.clientWidth*.7*Number(t.dataset.rail), behavior: isCalm() ? "auto" : "smooth" });
  }
  if (t.matches(".rank > button, .faq-item h2 button")) setOpen(t, t.getAttribute("aria-expanded") !== "true");
  // Clicking a link to the page you are already on should still close overlays.
  if (t.matches('a[href^="#/"]') && t.getAttribute("href") === location.hash){
    closeMenu(); closeChat(); $$("dialog[open]").forEach(d => d.close());
  }
});

$("#searchBtn").onclick = openSearch;
$("#siteSearch").oninput = renderSearch;
$("#searchDialog").addEventListener("keydown", e => {
  const links = $$("#results a");
  if (!links.length) return;
  let i = links.indexOf(document.activeElement);
  if (e.key === "ArrowDown"){ e.preventDefault(); links[Math.min(i+1, links.length-1)].focus(); }
  if (e.key === "ArrowUp"){ e.preventDefault(); i <= 0 ? $("#siteSearch").focus() : links[i-1].focus(); }
  if (e.key === "Enter" && e.target.id === "siteSearch"){ e.preventDefault(); links[0].click(); }
});
$$("dialog").forEach(d => d.addEventListener("click", e => { if (e.target === d && e.clientY) {
  const r = d.getBoundingClientRect();
  if (e.clientX < r.left || e.clientX > r.right || e.clientY < r.top || e.clientY > r.bottom) d.close();
}}));

$("#burger").onclick = () => { closeChat(); setMenu($("#burger").getAttribute("aria-expanded") !== "true"); };
addEventListener("resize", () => { if (innerWidth > 980) closeMenu(); });
$("#chatClose").onclick = () => closeChat(true);
$("#chatClear").onclick = () => { resetChat(); toast("Conversation cleared"); };
$("#chatForm").onsubmit = e => { e.preventDefault(); ask($("#chatInput").value); $("#chatInput").value = ""; };
$("#toTop").onclick = () => scrollTo({ top:0, behavior: isCalm() ? "auto" : "smooth" });
$("#skip").onclick = () => $("#main").focus();

document.addEventListener("keydown", e => {
  const typing = /INPUT|TEXTAREA|SELECT/.test(document.activeElement.tagName);
  if ((e.key === "/" && !typing) || ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "k")){ e.preventDefault(); openSearch(); }
  if (e.key === "Escape"){
    if ($("#menu").classList.contains("open")){ closeMenu(); $("#burger").focus(); }
    else closeChat(true);
  }
});

addEventListener("scroll", onScroll, { passive:true });
addEventListener("hashchange", route);
addEventListener("resize", fitHeadline);
document.fonts?.ready.then(fitHeadline);
document.fonts?.addEventListener("loadingdone", fitHeadline);
resetChat();
initMotion();
route();
</script>
</body>
</html>
