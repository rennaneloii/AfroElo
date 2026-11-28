<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AfroElo</title>
<meta name="description" content="Ecossistema de cultura e economia negra da Região Metropolitana do Recife.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400..600;1,9..144,400..600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
/*
VOICE   caloroso e direto; fala com quem faz e com quem procura, sem jargão
IDEA    o elo: toda história de Raízes termina em gente real da Potência
PICTURE no hero, um card de história ligado por um fio ocre a um card de negócio
COLOUR  areia #FAF7F2 (60) · branco e verde-floresta (30) · terracota só em ação (10), ocre como fio
TYPE    Fraunces nos títulos, Plus Jakarta Sans no texto e nos botões
LAYOUT  grade editorial assimétrica; tab bar inferior no mobile, menu central no desktop
*/
:root{
  color-scheme:light;
  --bg:#FAF7F2;--surface:#FFFFFF;--line:#E6DFD3;--line-2:#D6CCBC;--hair:rgba(28,25,23,.08);
  --primary:#C85A32;--action:#A94A26;--action-hover:#8F3E1F;--primary-soft:#F7E7DE;
  --ochre:#D99B26;--ochre-soft:#F6EACF;--ochre-ink:#8A5F10;
  --forest:#16302B;--forest-2:#21423B;--ink:#1C1917;--ink-2:#4F4943;--ink-3:#716A60;
  --on-dark:#F1EBE0;--on-dark-2:rgba(241,235,224,.72);
  --serif:"Fraunces",Georgia,"Times New Roman",serif;
  --sans:"Plus Jakarta Sans",system-ui,-apple-system,"Segoe UI",sans-serif;
  --r-md:16px;--r-lg:24px;
  --sh-1:0 1px 2px rgba(28,25,23,.04),0 1px 1px rgba(28,25,23,.03);
  --sh-2:0 1px 2px rgba(28,25,23,.04),0 4px 8px -2px rgba(28,25,23,.05),0 18px 36px -18px rgba(28,25,23,.2);
  --ease:cubic-bezier(.2,.7,.2,1);
}
*,*::before,*::after{box-sizing:border-box;min-width:0}
html{-webkit-text-size-adjust:100%;scroll-padding-top:88px}
body{margin:0;background:var(--bg);color:var(--ink);font:400 16px/1.6 var(--sans);-webkit-font-smoothing:antialiased;overflow-x:clip;padding-bottom:calc(76px + env(safe-area-inset-bottom))}
body:has(dialog[open]){overflow:hidden}
@media(min-width:900px){body{padding-bottom:0}}
img{max-width:100%;display:block}
a{color:inherit}
button,input,select,textarea{font:inherit;color:inherit}
:focus-visible{outline:2px solid var(--primary);outline-offset:3px}
main:focus{outline:none}
[hidden]{display:none!important}
h1,h2,h3{font-family:var(--serif);font-weight:500;letter-spacing:-.022em;line-height:1.06;margin:0;text-wrap:balance}
p{margin:0}
.wrap{max-width:1240px;margin:0 auto;padding:0 20px}
@media(min-width:900px){.wrap{padding:0 40px}}
.sr{position:absolute!important;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
.skip{position:absolute;left:12px;top:-80px;z-index:100;background:var(--forest);color:#fff;padding:12px 16px;border-radius:10px;text-decoration:none;font-weight:600}
.skip:focus{top:12px}

/* topo */
.notice{background:var(--forest);color:var(--on-dark);font-size:13px}
.notice .wrap{display:flex;align-items:center;justify-content:space-between;gap:12px;min-height:40px;padding-top:4px;padding-bottom:4px}
.notice button{flex:none;background:none;border:0;color:inherit;min-width:44px;min-height:36px;border-radius:8px;cursor:pointer;display:grid;place-items:center}
.notice svg{width:16px;height:16px}
.top{position:sticky;top:0;z-index:50;background:rgba(250,247,242,.86);-webkit-backdrop-filter:saturate(1.5) blur(14px);backdrop-filter:saturate(1.5) blur(14px);border-bottom:1px solid var(--hair)}
.top .wrap{height:64px;display:flex;align-items:center;justify-content:space-between;gap:16px}
@media(min-width:900px){.top .wrap{display:grid;grid-template-columns:1fr auto 1fr;height:72px}}
.logo{display:inline-flex;align-items:center;gap:10px;min-height:44px;text-decoration:none;font-family:var(--serif);font-weight:600;font-size:23px;letter-spacing:-.035em}
.logo svg{width:30px;height:30px;flex:none}
.menu{display:none;gap:2px;padding:4px;border-radius:999px;background:rgba(28,25,23,.045)}
@media(min-width:900px){.menu{display:flex}}
.menu a{padding:9px 16px;border-radius:999px;text-decoration:none;font-weight:500;font-size:14.5px;color:var(--ink-2);transition:color .2s var(--ease),background-color .2s var(--ease),box-shadow .2s var(--ease)}
.menu a:hover{color:var(--ink)}
.menu a[aria-current="page"]{background:var(--surface);color:var(--ink);box-shadow:var(--sh-1),inset 0 0 0 1px var(--line)}
.top-cta{justify-self:end}
.top-cta .long{display:none}
@media(min-width:560px){.top-cta .long{display:inline}.top-cta .short{display:none}}
.tabbar{position:fixed;left:0;right:0;bottom:0;z-index:50;display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:4px;background:rgba(255,255,255,.94);-webkit-backdrop-filter:blur(14px);backdrop-filter:blur(14px);border-top:1px solid var(--line);padding:6px 8px calc(6px + env(safe-area-inset-bottom))}
.tabbar a{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;min-height:54px;border-radius:14px;text-decoration:none;font-size:11.5px;font-weight:600;color:var(--ink-3);transition:color .2s,background-color .2s}
.tabbar svg{width:22px;height:22px}
.tabbar a[aria-current="page"]{color:var(--action);background:var(--primary-soft)}
@media(min-width:900px){.tabbar{display:none}}

/* botões e rótulos */
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;min-height:48px;padding:0 22px;border-radius:999px;border:1px solid transparent;font:600 15px/1.1 var(--sans);text-decoration:none;cursor:pointer;text-align:center;transition:background-color .2s var(--ease),border-color .2s var(--ease),color .2s var(--ease),box-shadow .2s var(--ease),transform .2s var(--ease)}
.btn:active{transform:translateY(1px)}
.btn svg{width:18px;height:18px;flex:none}
.btn-primary{background:var(--action);color:#fff;box-shadow:inset 0 1px 0 rgba(255,255,255,.14),0 8px 18px -10px rgba(169,74,38,.7)}
.btn-primary:hover{background:var(--action-hover)}
.btn-ghost{background:var(--surface);border-color:var(--line);color:var(--ink)}
.btn-ghost:hover{border-color:var(--line-2);box-shadow:var(--sh-1)}
.btn-sm{min-height:44px;padding:0 16px;font-size:14px}
.btn-block{width:100%}
.link{display:inline-flex;align-items:center;gap:6px;min-height:44px;font-weight:600;font-size:14.5px;color:var(--action);text-decoration:none;background:none;border:0;padding:0;cursor:pointer}
.link:hover{text-decoration:underline;text-underline-offset:4px}
.link svg{width:16px;height:16px;transition:transform .2s var(--ease)}
.link:hover svg{transform:translateX(3px)}
.kicker{display:flex;align-items:center;gap:10px;margin-bottom:14px;font-size:14px;font-weight:600;color:var(--ochre-ink)}
.kicker::before{content:"";width:18px;height:2px;border-radius:2px;background:var(--ochre)}
.tag{display:inline-flex;align-items:center;gap:6px;padding:5px 11px;border-radius:999px;font-size:12.5px;font-weight:600;line-height:1.25;background:var(--forest);color:var(--on-dark)}
.tag-soft{background:rgba(22,48,43,.07);color:var(--forest)}
.seal{display:inline-flex;align-items:center;gap:6px;padding:6px 10px;border-radius:8px;background:var(--ochre-soft);color:var(--ochre-ink);font-size:12.5px;font-weight:600;line-height:1.3}
.seal svg{width:14px;height:14px;flex:none}
.new{display:inline-flex;padding:3px 8px;border-radius:999px;background:var(--primary-soft);color:var(--action);font:600 11.5px/1.3 var(--sans);font-style:normal;vertical-align:middle}
.row-top{display:flex;flex-wrap:wrap;align-items:center;gap:8px}

/* espaço para foto */
.ph{position:relative;margin:0;aspect-ratio:var(--ar,4/3);border-radius:var(--r-md);overflow:hidden;background:var(--tint,#ECE3D5);isolation:isolate}
.ph::before{content:"";position:absolute;inset:0;z-index:-1;background:radial-gradient(120% 90% at 85% 0%,rgba(255,255,255,.55),transparent 60%),repeating-linear-gradient(135deg,rgba(28,25,23,.045) 0 1px,transparent 1px 12px)}
.ph img{width:100%;height:100%;object-fit:cover}
.ph figcaption{position:absolute;left:14px;right:14px;bottom:12px;display:flex;gap:8px;font-size:12px;line-height:1.45;color:rgba(28,25,23,.66)}
.ph figcaption svg{width:14px;height:14px;flex:none;margin-top:2px;opacity:.7}
.ph .credit{position:absolute;right:8px;bottom:8px;max-width:calc(100% - 16px);padding:3px 8px;border-radius:6px;background:rgba(28,25,23,.62);color:#F4EFE6;font-size:10.5px;line-height:1.35;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.has-img figcaption{display:none}
.ph-fail figcaption{display:flex}
.ph-fail .credit{display:none}
.ph-mini .credit{display:none}
@media(max-width:700px){.hero-ph{aspect-ratio:4/3}}

/* início */
.hero{padding:40px 0 64px}
@media(min-width:900px){.hero{padding:72px 0 104px}}
.hero .wrap{display:grid;gap:48px}
@media(min-width:960px){.hero .wrap{grid-template-columns:minmax(0,1.15fr) minmax(0,.85fr);align-items:center;gap:56px}}
.eyebrow{display:inline-flex;align-items:center;gap:10px;padding:7px 14px 7px 10px;border-radius:999px;background:var(--surface);border:1px solid var(--line);font-size:13px;font-weight:500;color:var(--ink-2);line-height:1.35}
.eyebrow i{flex:none;width:8px;height:8px;border-radius:50%;background:var(--ochre);box-shadow:0 0 0 4px var(--ochre-soft)}
.hero h1{margin-top:24px;font-size:clamp(2.5rem,6.2vw,4.6rem);line-height:1.01;letter-spacing:-.035em}
.hero h1 em{font-weight:400}
.lede{margin-top:24px;max-width:36em;font-size:clamp(1.05rem,1.4vw,1.2rem);line-height:1.6;color:var(--ink-2)}
.actions{margin-top:32px;display:flex;flex-wrap:wrap;gap:12px}
.mosaic{position:relative;display:flex;flex-direction:column;width:100%;max-width:520px;justify-self:center}
.m-card{position:relative;display:block;background:var(--surface);border:1px solid var(--line);border-radius:var(--r-lg);box-shadow:var(--sh-2);padding:12px;text-decoration:none;text-align:left;cursor:pointer;transition:transform .3s var(--ease),box-shadow .3s var(--ease)}
.m-card:hover{transform:translateY(-3px)}
.m-story{width:88%}
.m-story .meta{padding:14px 6px 6px}
.m-story h3{margin-top:10px;font-size:20px}
.m-biz{width:86%;margin-left:auto;display:grid;grid-template-columns:60px minmax(0,1fr);gap:14px;align-items:center;padding:12px 16px 12px 12px}
.m-biz .ph{border-radius:12px}
.m-biz small{display:block;font-size:12.5px;color:var(--ink-3)}
.m-biz b{display:block;font-family:var(--serif);font-weight:500;font-size:19px;letter-spacing:-.02em;line-height:1.2}
.m-biz em{display:block;font-style:normal;font-size:13.5px;color:var(--ink-2)}
.m-thread{display:none}
.m-thread path{fill:none;stroke:var(--ochre);stroke-width:2;stroke-dasharray:6 7;animation:flow 1.6s linear infinite}
@keyframes flow{to{stroke-dashoffset:-26}}
.m-knot{position:relative;z-index:2;display:grid;place-items:center;width:42px;height:42px;margin:-10px 0 -10px 64%;border-radius:50%;background:var(--forest);color:var(--ochre);box-shadow:0 0 0 6px var(--bg)}
.m-knot svg{width:18px;height:18px}
.m-note{display:inline-flex;align-items:center;gap:8px;margin-top:16px;font-size:13px;font-weight:500;color:var(--ink-2)}
.m-note svg{width:16px;height:16px;color:var(--ochre-ink);flex:none}
@media(min-width:600px){
  .mosaic{display:block;height:500px}
  .m-card{position:absolute}
  .m-story{top:0;left:0;width:66%}
  .m-biz{right:0;bottom:40px;width:60%;margin:0}
  .m-thread{display:block;position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
  .m-knot{position:absolute;margin:0;left:calc(88% - 21px);top:calc(52% - 21px)}
  .m-note{position:absolute;left:0;bottom:0;margin:0;max-width:38%}
}
.how{padding:72px 0 88px;border-top:1px solid var(--line)}
.how .wrap{display:grid;gap:40px}
@media(min-width:1000px){.how .wrap{grid-template-columns:minmax(0,.8fr) minmax(0,2fr);gap:64px}}
.how h2{font-size:clamp(2rem,3.4vw,2.7rem)}
.how .intro p:last-child{margin-top:16px;color:var(--ink-2);max-width:28em}
.steps{list-style:none;margin:0;padding:0;display:grid;gap:16px}
@media(min-width:760px){.steps{grid-template-columns:repeat(3,minmax(0,1fr));align-items:start}.steps li:nth-child(2){margin-top:48px}.steps li:nth-child(3){margin-top:96px}}
.step{background:var(--surface);border:1px solid var(--line);border-radius:var(--r-lg);padding:24px;box-shadow:var(--sh-1)}
.step .k{display:flex;align-items:center;gap:10px;font-weight:600;font-size:14px;color:var(--forest)}
.step .k svg{width:22px;height:22px;color:var(--ochre-ink)}
.step h3{margin-top:18px;font-size:23px}
.step p:last-child{margin-top:12px;color:var(--ink-2);font-size:15px}
.showcase{padding:8px 0 96px}
.sec-head{display:flex;align-items:flex-end;justify-content:space-between;gap:12px 24px;flex-wrap:wrap;margin-bottom:24px}
.sec-head h2{font-size:clamp(1.75rem,3vw,2.3rem)}
.sec-head p{margin-top:8px;color:var(--ink-2);max-width:34em}
.sec-head.mt{margin-top:72px}
.bento{display:grid;gap:16px}
@media(min-width:900px){.bento{grid-template-columns:minmax(0,7fr) minmax(0,5fr)}}
.bento .col{display:grid;gap:16px;align-content:start}
.band-opps{background:var(--forest);color:var(--on-dark);padding:72px 0 80px}
.band-opps .sec-head h2{color:#FAF7F2}
.band-opps .sec-head p{color:var(--on-dark-2)}
.band-opps .link{color:var(--ochre)}

/* cards */
.story{display:flex;flex-direction:column;background:var(--surface);border:1px solid var(--line);border-radius:var(--r-lg);padding:12px;text-decoration:none;transition:transform .25s var(--ease),box-shadow .25s var(--ease),border-color .25s}
.story:hover{transform:translateY(-3px);box-shadow:var(--sh-2);border-color:var(--line-2)}
.story .body{display:flex;flex-direction:column;align-items:flex-start;gap:10px;flex:1;padding:16px 8px 6px}
.story h3{font-size:22px}
.story p{color:var(--ink-2);font-size:15px}
.story .foot{width:100%;margin-top:auto;padding-top:6px;display:flex;justify-content:space-between;align-items:center;gap:12px;font-size:13px;color:var(--ink-3)}
.story .foot span{display:inline-flex;align-items:center;gap:6px}
.story .foot svg{width:14px;height:14px;color:var(--ochre-ink)}
.story-big h3{font-size:clamp(26px,2.6vw,34px)}
.story-row{display:grid;grid-template-columns:104px minmax(0,1fr);gap:4px 16px;align-items:start}
@media(min-width:600px){.story-row{grid-template-columns:168px minmax(0,1fr)}}
.story-row .body{padding:6px 4px 4px 0}
.story-row h3{font-size:19px}
@media(min-width:760px){
  .story-feature{grid-column:1/-1;display:grid;grid-template-columns:minmax(0,1.1fr) minmax(0,1fr);gap:8px 32px}
  .story-feature .body{padding:28px 20px 16px 0;gap:14px}
  .story-feature h3{font-size:clamp(28px,3vw,38px)}
  .story-feature p{font-size:16.5px}
}
.biz{display:flex;flex-direction:column;background:var(--surface);border:1px solid var(--line);border-radius:var(--r-lg);padding:12px;transition:box-shadow .25s var(--ease),border-color .25s}
.biz:hover{box-shadow:var(--sh-2);border-color:var(--line-2)}
.biz.is-new{border-color:var(--primary);box-shadow:0 0 0 4px var(--primary-soft),var(--sh-2)}
.biz .body{display:flex;flex-direction:column;gap:6px;flex:1;padding:16px 8px 6px}
.biz .cat{font-size:12.5px;font-weight:600;color:var(--forest)}
.biz h3{font-size:22px;margin-top:2px}
.biz .who{font-size:14.5px;color:var(--ink-2)}
.biz .loc{display:flex;align-items:center;gap:6px;font-size:13.5px;color:var(--ink-3)}
.biz .loc svg{width:15px;height:15px;flex:none}
.biz .bottom{margin-top:auto;padding-top:14px;display:grid;gap:12px;justify-items:start}
.biz .delete-entry{justify-self:start;border:0;background:none;padding:6px 2px;color:#A2341C;font:500 13px/1.4 var(--sans);text-decoration:underline;text-underline-offset:3px;cursor:pointer}
.biz .delete-entry:hover{color:#7F2614}
.grid-3{display:grid;gap:16px;grid-template-columns:repeat(auto-fill,minmax(min(100%,300px),1fr))}

/* páginas internas */
.page-head{padding:48px 0 32px}
@media(min-width:900px){.page-head{padding:72px 0 40px}}
.page-head .wrap{display:grid;gap:16px 48px}
@media(min-width:960px){.page-head .wrap{grid-template-columns:minmax(0,1.2fr) minmax(0,1fr);align-items:end}}
.page-head h1{font-size:clamp(2.3rem,4.6vw,3.5rem)}
.sub{color:var(--ink-2);font-size:17px;max-width:32em}
.chips{display:flex;gap:8px;overflow-x:auto;margin:0 -20px 24px;padding:4px 20px;scrollbar-width:none}
.chips::-webkit-scrollbar{display:none}
@media(min-width:900px){.chips{flex-wrap:wrap;overflow:visible;margin:0 0 28px;padding:4px 0}}
.chip{flex:none;min-height:44px;padding:0 18px;border-radius:999px;border:1px solid var(--line);background:var(--surface);font-size:14px;font-weight:500;color:var(--ink-2);cursor:pointer;transition:background-color .2s var(--ease),border-color .2s,color .2s}
.chip:hover{border-color:var(--line-2);color:var(--ink)}
.chip[aria-pressed="true"]{background:var(--forest);border-color:var(--forest);color:#FAF7F2}
.chip .n{margin-left:8px;opacity:.6;font-variant-numeric:tabular-nums}
.feed{display:grid;gap:16px;padding-bottom:96px}
@media(min-width:760px){.feed{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(min-width:1100px){.feed{grid-template-columns:repeat(3,minmax(0,1fr))}}
.empty{grid-column:1/-1;list-style:none;padding:48px 24px;text-align:center;border:1px dashed var(--line-2);border-radius:var(--r-lg);background:rgba(255,255,255,.55)}
.empty h3{font-size:24px}
.empty p{color:var(--ink-2);margin:8px auto 20px;max-width:28em}

/* leitura */
.article-head{padding:28px 0 32px}
.back{display:inline-flex;align-items:center;gap:6px;min-height:44px;font-size:14.5px;font-weight:600;color:var(--ink-2);text-decoration:none}
.back:hover{color:var(--ink)}
.back svg{width:16px;height:16px}
.article-head .tag{margin-top:16px}
.article-head h1{margin-top:18px;font-size:clamp(2.2rem,5vw,3.7rem);max-width:15em}
.article-meta{display:flex;flex-wrap:wrap;align-items:center;gap:8px 20px;margin-top:24px;font-size:14px;color:var(--ink-3)}
.jump{display:inline-flex;align-items:center;gap:8px;min-height:44px;padding:0 16px;border-radius:999px;background:var(--ochre-soft);color:var(--ochre-ink);font-weight:600;text-decoration:none;transition:background-color .2s}
.jump:hover{background:#F1DFB8}
.jump svg{width:16px;height:16px}
.article-layout{display:grid;gap:48px;padding-top:48px;padding-bottom:72px}
@media(min-width:1000px){.article-layout{grid-template-columns:minmax(0,1fr) 384px;gap:72px;align-items:start}}
.prose{max-width:680px;font-size:18px;line-height:1.75;color:#2A2522}
.prose p+p{margin-top:1.1em}
.prose h2{font-size:27px;margin:1.7em 0 .55em}
.prose>p:first-child::first-letter{float:left;font-family:var(--serif);font-weight:500;font-size:4.1em;line-height:.86;padding:.06em .1em 0 0;color:var(--primary)}
.prose .note{margin-top:1.2em;padding:14px 18px;border-radius:14px;background:var(--ochre-soft);font-size:15px;line-height:1.6;color:var(--ink-2)}
@media(min-width:1000px){.elos{position:sticky;top:96px}}
.elos-box{background:var(--forest);color:var(--on-dark);border-radius:var(--r-lg);padding:24px;box-shadow:0 24px 48px -28px rgba(22,48,43,.7)}
.elos-box .k{display:flex;align-items:center;gap:8px;font-size:13px;font-weight:600;color:var(--ochre)}
.elos-box .k svg{width:16px;height:16px}
.elos-box h2{margin-top:12px;font-size:26px;color:#FAF7F2}
.elos-box .why{margin-top:8px;font-size:14px;color:var(--on-dark-2)}
.elos-sub{margin:24px 0 10px;font:600 13px/1.3 var(--sans);letter-spacing:0;color:var(--on-dark-2)}
.elo-list{list-style:none;margin:0;padding:0;display:grid;gap:8px}
.elo{width:100%;display:grid;grid-template-columns:52px minmax(0,1fr) 28px;gap:12px;align-items:center;padding:8px 10px 8px 8px;border-radius:14px;border:1px solid rgba(255,255,255,.08);background:rgba(255,255,255,.05);color:inherit;text-align:left;cursor:pointer;transition:background-color .2s,border-color .2s}
.elo:hover{background:rgba(255,255,255,.1);border-color:rgba(255,255,255,.16)}
.elo .ph{border-radius:10px}
.elo b{display:block;font-weight:600;font-size:15px;line-height:1.3;color:#FAF7F2}
.elo small{display:block;margin-top:2px;font-size:13px;color:var(--on-dark-2)}
.elo .go{color:var(--ochre)}
.elo .go svg{width:18px;height:18px}
.mini-date{display:grid;place-items:center;aspect-ratio:1;border-radius:10px;background:rgba(217,155,38,.14);color:var(--ochre);font-size:11px;font-weight:600;line-height:1.1;text-align:center}
.mini-date b{font-family:var(--serif);font-weight:500;font-size:20px;color:var(--ochre)}
.elos-cta{margin-top:20px;background:transparent;border-color:rgba(255,255,255,.2);color:#FAF7F2}
.elos-cta:hover{background:rgba(255,255,255,.08);border-color:rgba(255,255,255,.3)}
.elos-empty{padding:14px;border-radius:14px;border:1px dashed rgba(255,255,255,.2);font-size:14px;color:var(--on-dark-2)}
.next{padding-bottom:96px}
.next-link{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:4px 16px;align-items:center;padding:24px 0;border-top:1px solid var(--line);text-decoration:none}
.next-link small{grid-column:1;font-size:13.5px;font-weight:600;color:var(--ink-3)}
.next-link span{grid-column:1;font-family:var(--serif);font-size:clamp(22px,3vw,30px);letter-spacing:-.02em;line-height:1.15}
.next-link svg{grid-column:2;grid-row:1/3;width:28px;height:28px;color:var(--action);transition:transform .2s var(--ease)}
.next-link:hover svg{transform:translateX(4px)}

/* potência */
.controls{display:grid;gap:12px;margin-bottom:20px}
@media(min-width:760px){.controls{grid-template-columns:minmax(0,1.6fr) minmax(0,1fr) minmax(0,1fr)}}
.field{position:relative;border:0;margin:0;padding:0}
.input,.select,.textarea{width:100%;min-height:52px;padding:0 16px;border-radius:14px;border:1px solid var(--line);background:var(--surface);font-size:16px;transition:border-color .2s,box-shadow .2s;-webkit-appearance:none;appearance:none}
.input:hover,.select:hover,.textarea:hover{border-color:var(--line-2)}
.input:focus,.select:focus,.textarea:focus{outline:none;border-color:var(--primary);box-shadow:0 0 0 4px rgba(200,90,50,.14)}
.input::placeholder,.textarea::placeholder{color:#958C80}
.search svg{position:absolute;left:16px;top:50%;transform:translateY(-50%);width:18px;height:18px;color:var(--ink-3);pointer-events:none}
.search .input{padding-left:46px}
.select{padding-right:44px;cursor:pointer;background:var(--surface) url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Cpath d='M4 6l4 4 4-4' fill='none' stroke='%23716A60' stroke-width='1.6' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E") no-repeat right 16px center/14px}
.textarea{min-height:120px;padding:14px 16px;resize:vertical;line-height:1.5}
.results-meta{display:flex;justify-content:space-between;align-items:center;gap:12px;min-height:44px;margin-bottom:12px;font-size:14px;color:var(--ink-3)}
.pot{padding-bottom:96px}

/* oportunidades */
.opps{list-style:none;margin:0;padding:0;display:grid;gap:12px}
.opps-page{padding-bottom:96px}
.opp{display:grid;grid-template-columns:72px minmax(0,1fr);gap:16px;padding:18px;background:var(--surface);color:var(--ink);border:1px solid var(--line);border-radius:var(--r-lg);transition:box-shadow .25s var(--ease),border-color .25s}
.opp:hover{box-shadow:var(--sh-2);border-color:var(--line-2)}
@media(min-width:760px){.opp{grid-template-columns:92px minmax(0,1fr) auto;align-items:center;gap:24px;padding:20px 24px}}
.date{display:flex;flex-direction:column;align-items:center;justify-content:center;aspect-ratio:1;border-radius:16px;background:var(--bg);border:1px solid var(--hair)}
.date b{font-family:var(--serif);font-weight:500;font-size:30px;line-height:1;letter-spacing:-.02em}
.date span{margin-top:4px;font-size:12px;font-weight:600;color:var(--ink-3)}
.opp h3{margin-top:8px;font-size:21px}
.org{margin-top:4px;font-size:14.5px;color:var(--ink-2)}
.meta{display:flex;flex-wrap:wrap;gap:4px 16px;margin-top:10px;font-size:13.5px;color:var(--ink-3)}
.meta span{display:inline-flex;align-items:center;gap:6px}
.meta svg{width:15px;height:15px;flex:none}
.urgent{color:var(--action);font-weight:600}
.opp .btn{grid-column:1/-1}
@media(min-width:760px){.opp .btn{grid-column:auto}}
.type{display:inline-flex;padding:4px 10px;border-radius:999px;font-size:12px;font-weight:600;background:rgba(22,48,43,.07);color:var(--forest)}
.type-editais{background:var(--ochre-soft);color:var(--ochre-ink)}

/* cadastro */
.reg{padding:48px 0 96px}
@media(min-width:900px){.reg{padding:72px 0 112px}}
.reg .wrap{display:grid;gap:40px}
@media(min-width:1000px){.reg .wrap{grid-template-columns:minmax(0,1fr) minmax(0,1.1fr);gap:64px;align-items:start}.reg-side{position:sticky;top:104px}}
.reg-side h1{font-size:clamp(2.2rem,4.2vw,3.2rem)}
.reg-side .sub{margin-top:16px}
.flow{list-style:none;margin:24px 0 0;padding:0;display:grid;gap:0;counter-reset:f}
.flow li{position:relative;padding:0 0 20px 40px}
.flow li::before{content:"";position:absolute;left:11px;top:8px;bottom:-8px;width:2px;background:repeating-linear-gradient(var(--ochre) 0 5px,transparent 5px 10px)}
.flow li:last-child::before{display:none}
.flow li::after{content:"";position:absolute;left:4px;top:4px;width:16px;height:16px;border-radius:50%;background:var(--surface);border:2px solid var(--ochre)}
.flow b{display:block;font-weight:600}
.flow span{display:block;font-size:14.5px;color:var(--ink-2)}
.preview{margin-top:16px}
.preview-l{font-size:13px;font-weight:600;color:var(--ink-3);margin-bottom:10px}
.preview .biz{max-width:380px;pointer-events:none}
@media(max-width:999px){.preview{display:none}}
.form{display:grid;gap:22px;background:var(--surface);border:1px solid var(--line);border-radius:var(--r-lg);padding:24px;box-shadow:var(--sh-1)}
@media(min-width:600px){.form{padding:36px}}
.row-2{display:grid;gap:22px}
@media(min-width:600px){.row-2{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}}
.lbl{display:block;margin-bottom:8px;padding:0;font-weight:600;font-size:14.5px}
.opt{font-weight:400;color:var(--ink-3)}
.hint{margin-top:6px;font-size:13px;color:var(--ink-3)}
.err{display:none;margin-top:6px;font-size:13px;font-weight:500;color:#A2341C}
.invalid .err{display:block}
.invalid .input,.invalid .select,.invalid .textarea{border-color:#C2412B}
.split{display:flex;justify-content:space-between;gap:12px}
.split .hint{margin-left:auto;font-variant-numeric:tabular-nums}
.seg{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.seg label{display:flex;align-items:center;justify-content:center;min-height:52px;padding:0 12px;border:1px solid var(--line);border-radius:14px;cursor:pointer;font-weight:500;text-align:center;transition:background-color .2s,border-color .2s,color .2s}
.seg label:hover{border-color:var(--line-2)}
.seg input:checked+label{background:var(--forest);border-color:var(--forest);color:#FAF7F2}
.seg input:focus-visible+label{outline:2px solid var(--primary);outline-offset:2px}
.affix{position:relative}
.affix span{position:absolute;left:16px;top:50%;transform:translateY(-50%);color:var(--ink-3);pointer-events:none}
.affix .input{padding-left:34px}
.link-hint{display:flex;gap:8px;margin-top:10px;padding:12px 14px;border-radius:12px;background:var(--ochre-soft);color:var(--ochre-ink);font-size:13.5px;font-weight:500;line-height:1.45}
.link-hint svg{width:16px;height:16px;flex:none;margin-top:1px}
.link-hint[hidden]{display:none}
.fine{font-size:13px;color:var(--ink-3);line-height:1.5}

/* janelas */
dialog{border:0;padding:0;background:var(--surface);color:var(--ink);border-radius:var(--r-lg);width:min(880px,calc(100% - 32px));max-height:calc(100dvh - 48px);overflow:auto;box-shadow:0 32px 64px -24px rgba(22,48,43,.5)}
dialog::backdrop{background:rgba(22,48,43,.44);-webkit-backdrop-filter:blur(3px);backdrop-filter:blur(3px)}
dialog[open]{animation:rise .32s var(--ease)}
@keyframes rise{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:none}}
@media(max-width:640px){dialog{width:100%;max-width:100%;margin:auto 0 0;border-radius:24px 24px 0 0;max-height:92dvh}}
.dlg-x{position:absolute;top:12px;right:12px;z-index:3;width:44px;height:44px;display:grid;place-items:center;border-radius:50%;border:1px solid var(--line);background:rgba(255,255,255,.92);cursor:pointer;transition:background-color .2s}
.dlg-x:hover{background:#fff}
.dlg-x svg{width:18px;height:18px}
.profile{display:grid}
@media(min-width:760px){.profile{grid-template-columns:minmax(0,.9fr) minmax(0,1.1fr)}}
.profile .media{display:flex;padding:12px}
.profile .ph{flex:1;width:100%;aspect-ratio:auto;min-height:320px}
@media(max-width:759px){.profile .ph{flex:none;aspect-ratio:16/10;min-height:0}}
.info{display:flex;flex-direction:column;gap:18px;padding:12px 24px 28px}
@media(min-width:760px){.info{padding:48px 40px 36px 24px}}
.info h2{font-size:clamp(28px,3.4vw,36px)}
.info .who{display:flex;flex-wrap:wrap;align-items:center;gap:6px;margin-top:8px;font-size:15px;color:var(--ink-2)}
.info .who svg{width:15px;height:15px}
.desc{color:var(--ink-2)}
.mini-h{margin-bottom:10px;font:600 13px/1.3 var(--sans);letter-spacing:0;color:var(--ink-3)}
.services{list-style:none;margin:0;padding:0;display:flex;flex-wrap:wrap;gap:8px}
.services li{padding:8px 12px;border-radius:10px;background:var(--bg);border:1px solid var(--hair);font-size:14px}
.linked{list-style:none;margin:0;padding:0;display:grid}
.linked a{display:flex;justify-content:space-between;align-items:center;gap:12px;min-height:44px;padding:8px 0;border-bottom:1px solid var(--hair);font-size:15px;font-weight:500;text-decoration:none}
.linked a:hover{color:var(--action)}
.linked svg{width:16px;height:16px;flex:none}
.cta{display:grid;gap:10px;margin-top:4px}
.opp-detail{padding:32px 24px 28px;display:grid;gap:18px}
@media(min-width:760px){.opp-detail{padding:48px}}
.opp-detail h2{font-size:clamp(26px,3.2vw,34px);padding-right:40px}
.facts{display:grid;gap:12px;margin:0;padding:16px;border-radius:16px;background:var(--bg)}
@media(min-width:600px){.facts{grid-template-columns:repeat(3,minmax(0,1fr))}}
.facts dt{font-size:12.5px;font-weight:600;color:var(--ink-3)}
.facts dd{margin:2px 0 0;font-weight:500}
.pending{padding:14px 16px;border-radius:14px;border:1px dashed var(--line-2);font-size:14px;color:var(--ink-2)}

/* aviso flutuante */
.toast{position:fixed;left:50%;bottom:calc(92px + env(safe-area-inset-bottom));z-index:70;width:min(540px,calc(100% - 32px));display:flex;align-items:center;gap:14px;padding:14px 16px;border-radius:16px;background:var(--ink);color:#FAF7F2;font-size:14.5px;line-height:1.45;box-shadow:0 18px 40px -16px rgba(0,0,0,.45);opacity:0;pointer-events:none;transform:translate(-50%,16px);transition:opacity .25s var(--ease),transform .25s var(--ease)}
.toast.show{opacity:1;pointer-events:auto;transform:translate(-50%,0)}
@media(min-width:900px){.toast{bottom:28px}}
.toast svg{width:20px;height:20px;flex:none;color:var(--ochre)}
.toast a{margin-left:auto;flex:none;color:var(--ochre);font-weight:600;white-space:nowrap;min-height:44px;display:inline-flex;align-items:center}

/* rodapé */
.site-foot{background:var(--ink);color:#E9E2D5}
.site-foot .wrap{padding-top:64px;padding-bottom:32px}
.impact-head{display:flex;flex-wrap:wrap;align-items:flex-end;justify-content:space-between;gap:12px 24px}
.impact-head h2{font-size:clamp(1.6rem,3vw,2.2rem);color:#FAF7F2;max-width:18em}
.live{display:inline-flex;align-items:center;gap:8px;font-size:13px;color:rgba(233,226,213,.72)}
.live i{width:8px;height:8px;border-radius:50%;background:var(--ochre);animation:pulse 2s ease-in-out infinite}
@keyframes pulse{50%{opacity:.35}}
.metrics{display:grid;gap:1px;margin-top:32px;background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.1);border-radius:var(--r-lg);overflow:hidden}
@media(min-width:760px){.metrics{grid-template-columns:repeat(3,minmax(0,1fr))}}
.metric{background:var(--ink);padding:24px 24px 26px}
.metric b{display:block;font-family:var(--serif);font-weight:500;font-size:clamp(2.4rem,4.4vw,3.4rem);line-height:1;letter-spacing:-.03em;color:var(--ochre);font-variant-numeric:tabular-nums;white-space:nowrap;transform-origin:left center}
.metric b.bump{animation:bump .6s var(--ease)}
@keyframes bump{40%{transform:scale(1.06);color:#F2BE55}}
.metric span{display:block;margin-top:14px;font-weight:600;color:#FAF7F2}
.metric small{display:block;margin-top:4px;font-size:13px;line-height:1.5;color:rgba(233,226,213,.72)}
.foot-bottom{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:12px 32px;margin-top:56px;padding-top:20px;border-top:1px solid rgba(255,255,255,.1);font-size:14px;color:rgba(233,226,213,.72)}
.foot-bottom .logo{font-size:20px;color:#FAF7F2}
.foot-bottom nav{display:flex;flex-wrap:wrap;gap:0 20px}
.foot-bottom nav a{display:inline-flex;align-items:center;min-height:44px;text-decoration:none}
.foot-bottom nav a:hover{color:#fff}
.reset{min-height:44px;padding:0 16px;border-radius:999px;border:1px solid rgba(255,255,255,.18);background:none;color:inherit;font-size:13px;cursor:pointer}
.reset:hover{border-color:rgba(255,255,255,.35)}
.credits{margin-top:28px;font-size:13px;color:rgba(233,226,213,.72)}
.credits summary{display:inline-flex;align-items:center;min-height:44px;cursor:pointer;font-weight:600;color:#E9E2D5}
.credits ul{margin:8px 0 0;padding:0;list-style:none;display:grid;gap:6px;columns:1}
@media(min-width:900px){.credits ul{display:block;columns:2;column-gap:40px}.credits li{break-inside:avoid;margin-bottom:6px}}
.credits a{color:#E9E2D5}
.credits a:hover{color:#fff}

@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
.image-preview{margin-top:10px}.image-preview img{max-width:100%;max-height:220px;border-radius:12px;object-fit:cover}
</style>
</head>
<body>
<a class="skip" href="#main">Pular para o conteúdo</a>

<div class="notice" id="notice" hidden>
  <div class="wrap">
    <p>Protótipo de hackathon. Perfis, contatos e oportunidades são exemplos até a curadoria final.</p>
    <button type="button" data-dismiss aria-label="Fechar aviso"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18"/></svg></button>
  </div>
</div>

<header class="top">
  <div class="wrap">
    <a class="logo" href="#inicio" aria-label="AfroElo, página inicial" id="logo-top"></a>
    <nav class="menu" aria-label="Navegação principal">
      <a href="#inicio" data-nav="inicio">Descobrir</a>
      <a href="#raizes" data-nav="raizes">Raízes</a>
      <a href="#potencia" data-nav="potencia">Potência</a>
      <a href="#oportunidades" data-nav="oportunidades">Oportunidades</a>
    </nav>
    <a class="btn btn-primary btn-sm top-cta" href="#cadastrar" data-nav="cadastrar">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg>
      <span class="long">Cadastrar Iniciativa</span><span class="short">Cadastrar</span>
    </a>
  </div>
</header>

<main id="main" tabindex="-1"></main>

<footer class="site-foot">
  <div class="wrap">
    <div class="impact-head">
      <h2>O que a rede já movimentou</h2>
      <p class="live"><i></i>Atualiza a cada cadastro e a cada contato</p>
    </div>
    <div class="metrics">
      <div class="metric"><b id="m-biz">0</b><span>Negócios conectados</span><small>Perfis ativos na Potência.</small></div>
      <div class="metric"><b id="m-elos">0</b><span>Elos gerados</span><small>Ligações automáticas entre histórias, perfis e oportunidades.</small></div>
      <div class="metric"><b id="m-money">R$ 0</b><span>Circulação estimada</span><small id="m-money-note"></small></div>
    </div>
    <div class="foot-bottom">
      <span class="logo" id="logo-foot"></span>
      <nav aria-label="Rodapé">
        <a href="#raizes">Raízes</a><a href="#potencia">Potência</a><a href="#oportunidades">Oportunidades</a><a href="#cadastrar">Cadastrar iniciativa</a>
      </nav>
      <button type="button" class="reset" data-reset>Restaurar dados da demo</button>
    </div>
    <details class="credits"><summary>Créditos das imagens</summary><ul id="credits"></ul></details>
  </div>
</footer>

<nav class="tabbar" aria-label="Navegação principal">
  <a href="#inicio" data-nav="inicio"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M15.5 8.5l-2 5-5 2 2-5z"/></svg>Descobrir</a>
  <a href="#raizes" data-nav="raizes"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3v9M12 12c0 4-4.5 3.5-4.5 9M12 12c0 4 4.5 3.5 4.5 9M12 14v7M8 5.5c2 0 4 1.2 4 3.5M16 5c-2 0-4 1.3-4 4"/></svg>Raízes</a>
  <a href="#potencia" data-nav="potencia"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 9l1.5-5h13L20 9M4 9a2.7 2.7 0 0 0 5.3 0 2.7 2.7 0 0 0 5.4 0 2.7 2.7 0 0 0 5.3 0M5 11v9h14v-9M10 20v-5h4v5"/></svg>Potência</a>
  <a href="#oportunidades" data-nav="oportunidades"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3.5" y="5" width="17" height="15" rx="2"/><path d="M3.5 10h17M8 3v4M16 3v4"/></svg>Oportunidades</a>
</nav>

<dialog id="dlg-profile" aria-labelledby="p-title">
  <button class="dlg-x" type="button" data-close aria-label="Fechar perfil"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18"/></svg></button>
  <div class="dlg-body"></div>
</dialog>
<dialog id="dlg-opp" aria-labelledby="o-title">
  <button class="dlg-x" type="button" data-close aria-label="Fechar oportunidade"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18"/></svg></button>
  <div class="dlg-body"></div>
</dialog>

<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
{
/* ============ CONFIGURAÇÃO ============ */
const SHOW_DEMO_NOTICE = true;   // desligue para a apresentação final
const TICKET_MEDIO = 120;        // hipótese: valor médio por contrato, em R$. Substituir por dado com fonte.
const STORE_KEY = 'afroelo:v1';

/* ============ DADOS ============ */
const CATS = [
  {id:'estetica', label:'Estética & Tranças', tint:'#F1DDD0'},
  {id:'cultura', label:'Cultura Popular & Música', tint:'#F3E5C6'},
  {id:'gastronomia', label:'Gastronomia Afro', tint:'#EBD9C4'},
  {id:'moda', label:'Moda & Design', tint:'#DDE4DC'},
  {id:'saberes', label:'Saberes Ancestrais', tint:'#E6DFD2'}
];
const CITIES = ['Online', 'Abreu e Lima', 'Araçoiaba', 'Cabo de Santo Agostinho', 'Camaragibe', 'Igarassu', 'Ilha de Itamaracá', 'Ipojuca', 'Itapissuma', 'Jaboatão dos Guararapes', 'Moreno', 'Olinda', 'Paulista', 'Recife', 'São Lourenço da Mata'];

const OPP_TYPES = [
  {id:'editais', label:'Editais Culturais', short:'Edital'},
  {id:'cursos', label:'Cursos & Mentorias', short:'Curso'},
  {id:'eventos', label:'Eventos & Feiras', short:'Evento'}
];

// Textos-base de Raízes. Revisar com a equipe de pesquisa antes do pitch.
// "##" abre subtítulo; ">" marca uma nota de contexto.
const ARTICLES = [
  {slug:'trancas-como-linguagem', img:{file:'Fine Braids, Dimma (13307706094).jpg', by:'Stilfehler', alt:'Tranças nagô feitas da testa até a nuca, presas num coque baixo'}, category:'estetica', tags:['estetica','saberes'], read:4,
   title:'Mais que penteado: a trança como linguagem',
   summary:'Em muitas sociedades africanas, o desenho no couro cabeludo dizia de onde a pessoa vinha e em que momento da vida estava. Na diáspora, trançar virou também um jeito de não esquecer.',
   photo:'Close das mãos de uma trancista dividindo o cabelo em linhas nagô; luz natural lateral, fundo neutro.',
   body:[
    'Antes de virar tendência, a trança foi documento. Em várias sociedades da África Ocidental e Central, o desenho feito no couro cabeludo podia indicar origem, idade, estado civil ou posição dentro da comunidade. Quem sabia ler, lia.',
    '## Um tempo que se passa junto',
    'Trançar nunca foi rápido. Uma cabeça inteira pode levar horas, e esse tempo costumava ser dividido entre mulheres de gerações diferentes. Enquanto as mãos trabalhavam, circulavam conselhos, histórias de família e notícias do bairro. A técnica passava assim: olhando, errando, refazendo.',
    '## Na diáspora, memória',
    'Com o tráfico de pessoas escravizadas, muito do que identificava cada povo foi arrancado à força. Manter o cabelo trançado passou a ser uma das formas de guardar algo próprio.',
    '> Há relatos de tranças usadas para desenhar rotas de fuga, transmitidos principalmente pela tradição oral de comunidades afro-colombianas. É uma memória forte nessas comunidades, com pouca documentação escrita.',
    '## Hoje, ofício',
    'Na Região Metropolitana do Recife, a trança é profissão para muitas mulheres negras. Nagô, box braids, fulani, twist: cada técnica pede horas de trabalho, cuidado com o couro cabeludo e conhecimento de fio. Valorizar esse trabalho começa por pagar o preço justo por ele.'
   ]},
  {slug:'maracatu-nacao', img:{file:'Maracatu Nação (3).jpg', by:'Prefeitura de Olinda', lic:'CC BY 2.0', alt:'Cortejo de maracatu nação à noite em Olinda'}, category:'cultura', tags:['cultura','saberes'], read:5,
   title:'Maracatu Nação: o cortejo que coroa reis negros no Recife',
   summary:'Herdeiro das coroações de Reis do Congo e ligado aos terreiros de Xangô, o baque virado é patrimônio do Brasil e continua sendo feito nas periferias da cidade.',
   photo:'Cortejo de maracatu nação à noite, rainha sob o pálio e batuqueiros ao fundo; fotografia documental.',
   body:[
    'Quem ouve o baque virado pela primeira vez sente no peito antes de entender. Alfaias, caixas, taróis, gonguê e agbês marcam o passo de um cortejo com rei, rainha, damas do paço e a calunga, a boneca que carrega a força espiritual da nação.',
    '## Raiz no período colonial',
    'O maracatu nação descende das coroações de Reis do Congo, cerimônias organizadas por pessoas negras escravizadas e libertas, muitas vezes ligadas às irmandades de Nossa Senhora do Rosário. Com o tempo, as nações se aproximaram dos terreiros de Xangô pernambucano, e boa parte delas mantém essa ligação religiosa até hoje.',
    '## Patrimônio que mora nos bairros',
    'Em 2014, o Iphan registrou o Maracatu Nação como Patrimônio Cultural do Brasil. Nações centenárias, como o Leão Coroado, dividem o Carnaval com grupos mais jovens, quase sempre sediados em bairros periféricos do Recife e de Olinda.',
    'Na segunda-feira de Carnaval, a Noite dos Tambores Silenciosos reúne as nações no Pátio do Terço, em São José, em homenagem aos antepassados escravizados. À meia-noite, os tambores param.',
    '## Não confundir',
    'O maracatu de baque solto, ou maracatu rural, é outra manifestação, com raiz na Zona da Mata Norte e com o caboclo de lança como figura central. Os dois são pernambucanos e os dois são patrimônio, mas têm histórias, ritmos e figurinos diferentes.'
   ]},
  {slug:'cozinha-afro-nordestina', img:{file:'Baianas do Acarajé.jpg', by:'DiegoL569', lic:'CC BY-SA 4.0', alt:'Três baianas preparando acarajé numa barraca de rua'}, category:'gastronomia', tags:['gastronomia','saberes'], read:4,
   title:'Dendê, quiabo e fradinho: a cozinha afro-nordestina',
   summary:'Muito do que se come no Nordeste foi trazido, adaptado e reinventado por mãos africanas. Parte desse saber nasceu nos terreiros e ganhou as ruas.',
   photo:'Panela de barro com vatapá ao lado de um tabuleiro de acarajé; vista de cima, luz natural de cozinha.',
   body:[
    'O azeite de dendê, o quiabo, o feijão-fradinho e o inhame chegaram ao Brasil junto com pessoas africanas escravizadas, que trouxeram também técnicas: pilar, ralar, cozinhar na folha, temperar com paciência.',
    '## Do terreiro para a rua',
    'Muitos pratos que hoje associamos à comida de rua têm origem nas cozinhas de terreiro, onde o alimento também é oferenda. Acarajé, abará, caruru e vatapá são alguns deles. O ofício das baianas de acarajé é reconhecido pelo Iphan como patrimônio imaterial.',
    '## As ganhadeiras',
    'Nas cidades coloniais, mulheres negras vendiam quitutes em tabuleiros pelas ruas. Com esse dinheiro, algumas conseguiram comprar a própria liberdade ou a de parentes. A cozinha foi, desde cedo, também economia.',
    '## Na mesa pernambucana',
    'Mungunzá, cuscuz, angu e doces de tabuleiro guardam essa herança, muitas vezes sem que ninguém a nomeie. Comer num restaurante comandado por cozinheiras e cozinheiros negros é uma forma direta de manter essa história circulando.'
   ]},
  {slug:'moda-afro-autoral-recife', img:{file:'Wax.JPG', by:'Lucas Takerkart', lic:'CC BY-SA 4.0', alt:'Loja com rolos de tecido wax estampado empilhados'}, category:'moda', tags:['moda','estetica'], read:4,
   title:'Moda afro autoral no Recife: a roupa que conta de onde se vem',
   summary:'Estampas, turbantes e modelagens que dialogam com a herança africana estão nas mãos de ateliês independentes que costuram identidade e renda.',
   photo:'Ateliê com tecidos estampados pendurados e um manequim ao centro; luz de janela, composição editorial.',
   body:[
    'A moda afro-brasileira feita hoje no Recife não cabe numa estampa só. Ela passa por ateliês de bairro, marcas que vendem pelo Instagram e feiras que reúnem criadores negros em praças e centros culturais.',
    '## Um tecido de história cruzada',
    'O wax print, muito associado à África Ocidental, tem uma origem curiosa: foi industrializado por fábricas europeias a partir de técnicas de batik da Indonésia, e só depois foi adotado por povos africanos, que deram nomes e significados próprios às estampas. Muitas marcas locais preferem criar estampas autorais, com referências pernambucanas.',
    '## Turbante, torço, amarração',
    'Amarrar a cabeça com tecido tem sentidos diferentes conforme o contexto: pode ser estética, proteção ou parte de uma vestimenta religiosa. Saber essa diferença é parte do respeito com quem usa.',
    '## Comprar de quem cria',
    'Por trás de cada peça autoral há pesquisa, modelagem e produção em pequena escala. Comprar direto do ateliê mantém o dinheiro com quem criou e abre espaço para encomendas sob medida.'
   ]},
  {slug:'palavra-que-atravessa', img:{file:'Roda de coco em Olinda, Brasil.jpg', by:'Anizio (Olinda) da Silva', lic:'CC BY-SA 2.0', alt:'Roda de coco na rua em Olinda'}, category:'saberes', tags:['saberes','cultura'], read:3,
   title:'A palavra que atravessa gerações',
   summary:'Mestres e mestras da cultura popular guardam na memória o que nenhum livro registrou. Ouvir também é uma forma de preservar.',
   photo:'Mestra contando uma história para uma roda de jovens; retrato documental, luz de fim de tarde.',
   body:[
    'Em várias sociedades da África Ocidental, os griôs eram responsáveis por guardar a história de famílias e povos pela palavra falada: genealogias, canções, feitos e conselhos. No Brasil, esse papel aparece em mestres e mestras de coco, maracatu, ciranda, afoxé e terreiro.',
    '## O saber que não está escrito',
    'Muito do que se sabe sobre a cultura negra em Pernambuco foi passado de boca em boca: a letra de uma loa, o toque certo para cada momento, o preparo de uma comida de santo. Quando um mestre se vai sem ter ensinado, parte desse conhecimento vai junto.',
    '## Reconhecimento',
    'Pernambuco mantém o Registro do Patrimônio Vivo, que reconhece mestres, mestras e grupos da cultura popular e garante a eles uma bolsa mensal. O número de vagas, porém, é limitado.',
    '## Como apoiar',
    'Contratar oficinas, levar contação de histórias para escolas e registrar entrevistas com autorização das famílias são formas concretas de fazer esse saber circular, e de pagar quem o guarda.'
   ]}
];

// Perfis de demonstração (fictícios). Trocar pela curadoria real, com autorização de cada pessoa.
const SEED = [
  {id:'b1', img:{file:'Braid-wil7148.jpg', by:'Wilbert A. Minier'}, name:'Raiz Trançada', owner:'Dandara Lima', type:'negocio', category:'estetica', city:'Recife', area:'Água Fria',
   description:'Ateliê de tranças em casa, com hora marcada. Dandara aprendeu com a avó e trança há onze anos; atende adultos e crianças.',
   services:['Nagô com ou sem fio','Box braids','Tranças infantis','Manutenção'], whatsapp:'5581900000001', instagram:'raiztrancada.demo',
   photo:'Retrato de Dandara no ateliê, pente de cauda na mão; luz de janela, tons quentes.'},
  {id:'b3', img:{file:'Music instrument alfaia.jpg', by:'Lionel Baur'}, name:'Baque da Ribeira', owner:'Coletivo coordenado por Ivson Rocha', type:'iniciativa', category:'cultura', city:'Olinda', area:'Amaro Branco',
   description:'Coletivo de percussão que ensina baque virado para jovens do bairro e se apresenta em eventos e escolas.',
   services:['Oficinas de alfaia e caixa','Apresentações','Construção de alfaias'], whatsapp:'5581900000003', instagram:'baquedaribeira.demo',
   photo:'Ensaio na rua à noite, alfaias em primeiro plano; fotografia documental, luz de poste.'},
  {id:'b4', img:{file:'Acaraje-Baiana.jpg', by:'Acarajé da Baiana Cláudia', lic:'Domínio público'}, name:'Quintal do Dendê', owner:'Socorro Nascimento', type:'negocio', category:'gastronomia', city:'Recife', area:'Casa Amarela',
   description:'Almoço de quintal aos sábados, com cardápio que muda conforme a feira. Também faz acarajé e abará por encomenda.',
   services:['Almoço de sábado','Acarajé e abará por encomenda','Buffet para eventos'], whatsapp:'5581900000004', instagram:'quintaldodende.demo',
   photo:'Mesa posta no quintal, panelas de barro e luz de meio-dia; vista de cima.'},
  {id:'b6', img:{file:'Otan nnim akorokoro fabric.jpg', by:'Naa2Darkoa', lic:'CC BY-SA 4.0'}, name:'Estampa Preta', owner:'Thaís Monteiro', type:'negocio', category:'moda', city:'Online', area:'envio para todo o Brasil',
   description:'Camisetas e vestidos com estampas próprias, desenhadas a partir de azulejos e fachadas do centro do Recife.',
   services:['Camisetas','Vestidos','Estampas sob encomenda'], whatsapp:'5581900000006', instagram:'estampapreta.demo',
   photo:'Vestido estampado fotografado na Rua da Aurora; editorial de moda com luz de fim de tarde.'},
  {id:'b2', img:{file:'Long cornrows.jpg', by:'Hokuto lover'}, name:'Mãos de Nagô', owner:'Kátia Ferreira', type:'negocio', category:'estetica', city:'Jaboatão', area:'Prazeres',
   description:'Trancista e formadora. Além do atendimento, dá curso básico para quem quer começar na profissão.',
   services:['Nagô desenhada','Fulani','Curso para iniciantes'], whatsapp:'5581900000002', instagram:'maosdenago.demo',
   photo:'Mãos de Kátia finalizando uma nagô desenhada; close com fundo desfocado.'},
  {id:'b7', img:{file:'Abofra bo nwa.jpg', by:'Naa2Darkoa'}, name:'Tecelã Ateliê', owner:'Ruth Cavalcanti', type:'negocio', category:'moda', city:'Jaboatão', area:'Piedade',
   description:'Turbantes, torços e peças sob medida, com tecidos escolhidos junto com a cliente. Faz amarração para casamentos e formaturas.',
   services:['Turbantes','Peças sob medida','Amarração para eventos'], whatsapp:'5581900000007', instagram:'tecelaatelie.demo',
   photo:'Ruth medindo tecido na bancada do ateliê; luz natural, paleta terrosa.'},
  {id:'b5', img:{file:'Munguza.jpg', by:'Eurritimia', lic:'CC BY 2.0'}, name:'Mungunzá da Ladeira', owner:'Edilson Santos', type:'negocio', category:'gastronomia', city:'Olinda', area:'Varadouro',
   description:'Doces de tabuleiro feitos como a mãe fazia: mungunzá, cocada de forno e pé de moleque. Vende na rua e monta tabuleiro para festas.',
   services:['Mungunzá','Cocada de forno','Tabuleiro para festas'], whatsapp:'5581900000005', instagram:'mungunzadaladeira.demo',
   photo:'Tabuleiro de doces numa ladeira de Olinda; fotografia documental, luz da manhã.'},
  {id:'b8', img:{file:'Duck Duck Goose Again.jpg', by:'Eurritimia', lic:'CC BY 2.0'}, name:'Roda Griô', owner:'Luana e Pedro Araújo', type:'iniciativa', category:'saberes', city:'Online', area:'e presencial em escolas da RMR',
   description:'Contação de histórias afro-brasileiras para escolas e bibliotecas, com material de apoio para professores.',
   services:['Contação em escolas','Formação de professores','Sessões online'], whatsapp:'5581900000008', instagram:'rodagrio.demo',
   photo:'Crianças sentadas em roda ouvindo a contação; luz de sala de aula, cena espontânea.'}
];

// Oportunidades de demonstração. "days" conta a partir de hoje, para a demo nunca ficar vencida.
const OPPS = [
  {id:'o1', type:'editais', mode:'prazo', days:18, tags:['cultura','saberes'], url:'',
   title:'Edital de fomento a grupos de cultura popular', org:'Fundo estadual de cultura', place:'Pernambuco · inscrição online',
   audience:'Grupos, mestres e coletivos com atuação comprovada.', description:'Apoio financeiro para manutenção de grupos, compra de instrumentos e circulação de apresentações. Pede portfólio e documentação do grupo.'},
  {id:'o2', type:'eventos', mode:'prazo', days:9, tags:['moda','gastronomia','estetica'], url:'',
   title:'Feira de afroempreendedores: inscrição de expositores', org:'Coletivo de feiras afroempreendedoras', place:'Bairro do Recife, Recife',
   audience:'Marcas de moda, beleza e comida com produção própria.', description:'Seleção de expositores para uma edição de fim de semana. Cada banca recebe tenda e mesa; a taxa de participação está no regulamento.'},
  {id:'o3', type:'cursos', mode:'prazo', days:5, tags:['estetica'], url:'',
   title:'Mentoria em precificação para trancistas', org:'Programa de mentoria para mulheres empreendedoras', place:'Online',
   audience:'Trancistas e profissionais de beleza que atendem por conta própria.', description:'Quatro encontros sobre cálculo da hora de trabalho, custo de material e política de sinal para agendamentos.'},
  {id:'o5', type:'cursos', mode:'prazo', days:12, tags:['cultura'], url:'',
   title:'Oficina de baque virado para iniciantes', org:'Coletivo de percussão de Olinda', place:'Olinda',
   audience:'A partir de 14 anos. Não precisa ter instrumento.', description:'Seis encontros aos sábados com os toques básicos de alfaia, caixa e gonguê, e uma apresentação no fim.'},
  {id:'o6', type:'cursos', mode:'prazo', days:30, tags:['gastronomia'], url:'',
   title:'Gestão financeira para negócios de comida', org:'Instituição de capacitação empresarial', place:'Online',
   audience:'Pequenos negócios de alimentação, formais ou informais.', description:'Curso gratuito com controle de caixa, ficha técnica de pratos e formação de preço.'},
  {id:'o7', type:'eventos', mode:'data', days:16, tags:['saberes'], url:'',
   title:'Roda de conversa: memória oral e terreiros', org:'Centro cultural do Recife', place:'Recife',
   audience:'Aberta ao público, com entrada gratuita.', description:'Mestres e pesquisadores conversam sobre como registrar a memória oral com respeito e autorização das comunidades.'}
];

/* ============ UTILIDADES ============ */
const catById = Object.fromEntries(CATS.map(c => [c.id, c]));
const typeById = Object.fromEntries(OPP_TYPES.map(t => [t.id, t]));
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const norm = s => String(s).normalize('NFD').replace(/[̀-ͯ]/g, '').toLowerCase().trim();
const plural = (n, one, many) => `${n} ${n === 1 ? one : many}`;
const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
const $ = id => document.getElementById(id);

const P = {
  arrow:'<path d="M5 12h14M13 6l6 6-6 6"/>', back:'<path d="M19 12H5M11 18l-6-6 6-6"/>',
  pin:'<path d="M12 21s-7-6.2-7-11.5a7 7 0 0 1 14 0C19 14.8 12 21 12 21z"/><circle cx="12" cy="9.5" r="2.5"/>',
  link:'<path d="M10 14a4 4 0 0 0 5.7 0l3-3a4 4 0 0 0-5.7-5.7l-1 1"/><path d="M14 10a4 4 0 0 0-5.7 0l-3 3a4 4 0 0 0 5.7 5.7l1-1"/>',
  search:'<circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/>',
  chat:'<path d="M21 12a8 8 0 0 1-11.6 7.1L4 20l1-4.6A8 8 0 1 1 21 12z"/>',
  camera:'<rect x="3.5" y="3.5" width="17" height="17" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.2" cy="6.8" r=".6"/>',
  plus:'<path d="M12 5v14M5 12h14"/>', check:'<path d="M5 12.5l4.5 4.5L19 7.5"/>',
  photo:'<rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="10" r="2"/><path d="M21 16l-5-5-8 8"/>',
  roots:'<path d="M12 3v9M12 12c0 4-4.5 3.5-4.5 9M12 12c0 4 4.5 3.5 4.5 9M12 14v7M8 5.5c2 0 4 1.2 4 3.5M16 5c-2 0-4 1.3-4 4"/>',
  store:'<path d="M4 9l1.5-5h13L20 9M4 9a2.7 2.7 0 0 0 5.3 0 2.7 2.7 0 0 0 5.4 0 2.7 2.7 0 0 0 5.3 0M5 11v9h14v-9M10 20v-5h4v5"/>',
  calendar:'<rect x="3.5" y="5" width="17" height="15" rx="2"/><path d="M3.5 10h17M8 3v4M16 3v4"/>'
};
const ico = n => `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">${P[n]}</svg>`;
const LOGO = `<svg viewBox="0 0 32 32" fill="none" stroke-width="2.6" aria-hidden="true"><rect x="2.5" y="10" width="16" height="12" rx="6" stroke="#C85A32"/><rect x="13.5" y="10" width="16" height="12" rx="6" stroke="currentColor"/><path d="M12.5 10a6 6 0 0 1 6 6" stroke="#C85A32"/></svg><span>AfroElo</span>`;

const today = new Date(); today.setHours(0, 0, 0, 0);
const MONTHS = ['jan','fev','mar','abr','mai','jun','jul','ago','set','out','nov','dez'];
const due = o => o.date ? new Date(`${o.date}T12:00:00`) : new Date(today.getTime() + o.days * 864e5);
const fmtDate = d => `${d.getDate()} ${MONTHS[d.getMonth()]}`;
const byDue = (a, b) => (a.date ? Math.round((due(a)-today)/864e5) : a.days) - (b.date ? Math.round((due(b)-today)/864e5) : b.days);
const leftLabel = o => o.days === 0 ? 'encerra hoje' : o.days === 1 ? 'encerra amanhã' : `encerra em ${o.days} dias`;
const money = n => n.toLocaleString('pt-BR', {style:'currency', currency:'BRL', maximumFractionDigits:0});

/* ============ ESTADO ============ */
const store = {
  load(){ try { return JSON.parse(localStorage.getItem(STORE_KEY)) || {}; } catch (e) { return {}; } },
  save(d){ try { localStorage.setItem(STORE_KEY, JSON.stringify(d)); } catch (e) {} }
};
const saved = store.load();
const state = {
  added: Array.isArray(saved.added) ? saved.added : [],
  addedOpps: Array.isArray(saved.addedOpps) ? saved.addedOpps : [],
  clicks: Number(saved.clicks) || 0,
  f: {raizes:'todos', q:'', cat:'todas', city:'todas', opp:'todas'},
  highlight: null
};
const persist = () => store.save({added: state.added, addedOpps: state.addedOpps, clicks: state.clicks});
const allBiz = () => [...state.added, ...SEED];
const allOpps = () => [...state.addedOpps, ...OPPS];

/* ============ MOTOR DE CONEXÃO ============ */
const storiesFor = cat => ARTICLES.filter(a => a.tags.includes(cat));
const related = a => ({
  biz: allBiz().filter(b => a.tags.includes(b.category))
    .sort((x, y) => (y.createdAt || 0) - (x.createdAt || 0) || (y.category === a.category) - (x.category === a.category)),
  opps: [...state.addedOpps,...OPPS].filter(o => (o.tags || []).some(t => a.tags.includes(t))).sort(byDue)
});

/* ============ COMPONENTES ============ */
const place = b => b.city === 'Online' ? (b.area ? `Online ${b.area.startsWith('e ') ? '' : '· '}${b.area}` : 'Online') : (b.area ? `${b.area}, ${b.city}` : b.city);
const catLabel = c => (catById[c] || {}).label || 'Sem categoria';

// Fotos do Wikimedia Commons, carregadas por URL. Se não carregarem, o espaço volta a mostrar a descrição.
const COMMONS = 'https://commons.wikimedia.org/wiki/';
const imgSrc = (file, w) => `${COMMONS}Special:FilePath/${encodeURIComponent(file)}?width=${w}`;
const imgPage = file => `${COMMONS}File:${encodeURIComponent(file.replace(/ /g, '_'))}`;
const credit = i => `${i.by} · ${i.lic || 'licença livre'}`;
const ph = (item, ar, o = {}) => {
  const tint = (catById[item.category] || {}).tint || '#ECE3D5';
  const im = item.img;
  const uploaded = item.imageData || '';
  const desc = o.mini ? '' : `<figcaption>${ico('photo')}<span>${esc(item.photo || '')}</span></figcaption>`;
  const pic = uploaded
    ? `<img src="${uploaded}" alt="Capa enviada pela iniciativa" loading="lazy" decoding="async">`
    : im ? `<img src="${imgSrc(im.file, o.mini ? 160 : o.big ? 1600 : 800)}" alt="${o.alt ? esc(im.alt || '') : ''}" loading="lazy" decoding="async">
    <span class="credit">Foto: ${esc(credit(im))}</span>` : '';
  const hasImg = !!(uploaded || im);
  return `<figure class="ph ${hasImg ? 'has-img' : ''} ${o.mini ? 'ph-mini' : ''} ${o.cls || ''}" style="--ar:${ar};--tint:${tint}"${o.alt && hasImg ? '' : ' aria-hidden="true"'}>${pic}${uploaded ? '' : desc}</figure>`;
};
document.addEventListener('error', e => {
  const t = e.target;
  if (t.tagName === 'IMG' && t.closest('.ph')) { t.closest('.ph').classList.add('ph-fail'); t.remove(); }
}, true);

const storyCard = (a, v = '') => {
  const n = related(a).biz.length;
  const ar = v === 'row' ? '1' : v === 'feature' ? '4/3' : '3/2';
  return `<a class="story ${v ? 'story-' + v : ''}" href="#historia-${a.slug}">
    ${ph(a, ar, {mini: v === 'row'})}
    <div class="body">
      <span class="tag">${esc(catLabel(a.category))}</span>
      <h3>${esc(a.title)}</h3>
      ${v === 'row' ? '' : `<p>${esc(a.summary)}</p>`}
      <div class="foot"><span>${a.read} min de leitura</span><span>${ico('link')} ${plural(n, 'elo', 'elos')}</span></div>
    </div></a>`;
};

const bizCard = (b, o = {}) => {
  const n = storiesFor(b.category).length;
  const seal = o.preview && !catById[b.category] ? 'Escolha uma categoria para se conectar' : `Conectado a ${plural(n, 'história', 'histórias')} em Raízes`;
  return `<article class="biz${b.id === state.highlight ? ' is-new' : ''}" id="biz-${esc(b.id)}">
    ${ph(b, '4/3')}
    <div class="body">
      <div class="row-top"><span class="cat">${esc(catLabel(b.category))}</span>${b.createdAt ? '<span class="new">Novo</span>' : ''}</div>
      <h3>${esc(b.name)}</h3>
      <p class="who">${esc(b.owner)}</p>
      <p class="loc">${ico('pin')} ${esc(place(b))}</p>
      <div class="bottom">
        <span class="seal">${ico('link')} ${seal}</span>
        <button class="btn btn-ghost btn-sm btn-block" type="button" ${o.preview ? 'tabindex="-1" aria-hidden="true"' : `data-profile="${esc(b.id)}"`}>Ver perfil & conectar ${ico('arrow')}</button>
        ${b.createdAt && !o.preview ? `<button class="delete-entry" type="button" data-delete-biz="${esc(b.id)}">Remover cadastro</button>` : ''}
      </div>
    </div></article>`;
};

const oppRow = o => {
  const d = due(o), urgent = o.mode === 'prazo' && o.days <= 7;
  return `<li class="opp">
    <div class="date" aria-hidden="true"><b>${d.getDate()}</b><span>${MONTHS[d.getMonth()]}</span></div>
    <div>
      <span class="type type-${o.type}">${esc(typeById[o.type].short)}</span>
      <h3>${esc(o.title)}</h3>
      <p class="org">${esc(o.org)}</p>
      <p class="meta"><span>${ico('calendar')} ${o.mode === 'prazo' ? 'Inscrições até' : 'Acontece em'} ${fmtDate(d)}${urgent ? ` · <strong class="urgent">${leftLabel(o)}</strong>` : ''}</span><span>${ico('pin')} ${esc(o.place)}</span></p>
    </div>
    <button class="btn btn-ghost btn-sm" type="button" data-opp="${o.id}">Acessar oportunidade ${ico('arrow')}</button>
  </li>`;
};

const eloBiz = (b, a) => `<li><button type="button" class="elo" data-profile="${esc(b.id)}" data-from="${a.slug}">
  ${ph(b, '1', {mini: true})}
  <span><b>${esc(b.name)}${b.createdAt ? ' <i class="new">Novo</i>' : ''}</b><small>${esc(b.owner)} · ${esc(b.city === 'Online' ? 'Online' : (b.area || b.city))}</small></span>
  <span class="go">${ico('arrow')}</span></button></li>`;

const eloOpp = o => {
  const d = due(o);
  return `<li><button type="button" class="elo" data-opp="${o.id}">
    <span class="mini-date"><span><b>${d.getDate()}</b><br>${MONTHS[d.getMonth()]}</span></span>
    <span><b>${esc(o.title)}</b><small>${esc(typeById[o.type].short)} · ${esc(o.place)}</small></span>
    <span class="go">${ico('arrow')}</span></button></li>`;
};

const block = t => t.startsWith('## ') ? `<h2>${esc(t.slice(3))}</h2>`
  : t.startsWith('> ') ? `<p class="note">${esc(t.slice(2))}</p>` : `<p>${esc(t)}</p>`;

/* ============ TELAS ============ */
function viewHome(){
  const heroA = ARTICLES[0];
  const heroB = SEED[0];
  const nHero = related(heroA).biz.filter(b => b.category === heroA.category).length;
  const [feat, ...rest] = ARTICLES.slice(1, 4);
  return `
  <section class="hero"><div class="wrap">
    <div>
      <p class="eyebrow"><i></i>Ecossistema de Cultura e Economia Negra • Recife & Brasil</p>
      <h1>AfroElo: Cultura que conecta, <em>potência que circula.</em></h1>
      <p class="lede">Explore histórias, saberes e referências da cultura negra e conecte-se diretamente com empreendedores, artistas e oportunidades reais.</p>
      <div class="actions">
        <a class="btn btn-primary" href="#raizes">Explorar Raízes ${ico('arrow')}</a>
        <a class="btn btn-ghost" href="#potencia">Conhecer Negócios</a>
      </div>
    </div>
    <div class="mosaic">
      <a class="m-card m-story" href="#historia-${heroA.slug}">
        ${ph(heroA, '4/3')}
        <div class="meta"><span class="tag">Raízes · ${esc(catLabel(heroA.category))}</span><h3>${esc(heroA.title)}</h3></div>
      </a>
      <svg class="m-thread" viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true"><path vector-effect="non-scaling-stroke" d="M66 30 C 86 30, 92 42, 88 52 S 76 64, 74 72"/></svg>
      <span class="m-knot" aria-hidden="true">${ico('link')}</span>
      <button class="m-card m-biz" type="button" data-profile="${heroB.id}" data-from="${heroA.slug}">
        ${ph(heroB, '1', {mini: true})}
        <span><small>Potência · ${esc(heroB.area)}</small><b>${esc(heroB.name)}</b><em>${esc(heroB.owner)}</em></span>
      </button>
      <p class="m-note">${ico('link')} ${plural(nHero, 'trancista ligada', 'trancistas ligadas')} a esta história</p>
    </div>
  </div></section>

  <section class="how" aria-labelledby="how-t"><div class="wrap">
    <div class="intro">
      <p class="kicker">Como o elo funciona</p>
      <h2 id="how-t">Cada história termina em alguém que você pode contratar.</h2>
      <p>Você lê sobre um saber e, no fim do texto, encontra quem trabalha com ele hoje na Região Metropolitana do Recife.</p>
    </div>
    <ol class="steps">
      <li class="step"><p class="k">${ico('roots')} Raízes</p><h3>Descubra histórias e saberes.</h3><p>Textos curtos sobre tranças, maracatu, comida, moda e memória, com referências de Pernambuco.</p></li>
      <li class="step"><p class="k">${ico('link')} Conexão</p><h3>Cruzamos o tema cultural com quem faz acontecer hoje.</h3><p>O tema da história chama os perfis e as oportunidades da mesma área, sem você precisar buscar.</p></li>
      <li class="step"><p class="k">${ico('store')} Potência</p><h3>Contrate, apoie e gere circulação econômica.</h3><p>Um toque abre o WhatsApp com a mensagem pronta. A conversa é direto com quem faz.</p></li>
    </ol>
  </div></section>

  <section class="showcase"><div class="wrap">
    <div class="sec-head"><div><h2>Para começar a ler</h2><p>Três histórias de Raízes. Cada uma leva a pessoas da Potência.</p></div><a class="link" href="#raizes">Todas as histórias ${ico('arrow')}</a></div>
    <div class="bento">
      ${storyCard(feat, 'big')}
      <div class="col">${rest.map(a => storyCard(a, 'row')).join('')}</div>
    </div>
    <div class="sec-head mt"><div><h2>Quem faz acontecer</h2><p>Negócios e talentos da Região Metropolitana do Recife.</p></div><a class="link" href="#potencia">Ver catálogo completo ${ico('arrow')}</a></div>
    <div class="grid-3">${allBiz().slice(0, 3).map(b => bizCard(b)).join('')}</div>
  </div></section>

  <section class="band-opps"><div class="wrap">
    <div class="sec-head"><div><h2>Oportunidades abertas</h2><p>Os prazos mais próximos primeiro.</p></div><a class="link" href="#oportunidades">Ver mural ${ico('arrow')}</a></div>
    <ul class="opps">${[...OPPS].sort(byDue).slice(0, 2).map(oppRow).join('')}</ul>
  </div></section>`;
}

function viewRaizes(){
  return `
  <header class="page-head"><div class="wrap">
    <div><p class="kicker">Raízes</p><h1>Histórias que explicam o que a gente faz hoje.</h1></div>
    <p class="sub">Textos curtos sobre cultura negra em Pernambuco e no Brasil. No fim de cada um, você encontra quem mantém aquele saber vivo, com contato direto.</p>
  </div></header>
  <section class="wrap">
    <div class="chips" role="group" aria-label="Filtrar histórias por tema" id="chips-r"></div>
    <div class="feed" id="feed"></div>
  </section>`;
}
function renderFeed(){
  const f = state.f.raizes;
  $('chips-r').innerHTML = [{id:'todos', label:'Todos'}, ...CATS].map(c => {
    const n = c.id === 'todos' ? ARTICLES.length : storiesFor(c.id).length;
    return `<button type="button" class="chip" data-fr="${c.id}" aria-pressed="${f === c.id}">${esc(c.label)}<span class="n">${n}</span></button>`;
  }).join('');
  const list = f === 'todos' ? ARTICLES : storiesFor(f);
  $('feed').innerHTML = list.length
    ? list.map((a, i) => storyCard(a, i === 0 && list.length > 2 ? 'feature' : '')).join('')
    : `<div class="empty"><h3>Ainda sem histórias neste tema</h3><p>A curadoria está escrevendo. Enquanto isso, veja quem já trabalha com ele.</p><a class="btn btn-ghost" href="#potencia">Ir para Potência</a></div>`;
}

function viewArticle(slug){
  const a = ARTICLES.find(x => x.slug === slug);
  if (!a) return viewNotFound();
  const {biz, opps} = related(a);
  const next = ARTICLES[(ARTICLES.indexOf(a) + 1) % ARTICLES.length];
  return `<article>
    <header class="article-head"><div class="wrap">
      <a class="back" href="#raizes">${ico('back')} Raízes</a><br>
      <span class="tag">${esc(catLabel(a.category))}</span>
      <h1>${esc(a.title)}</h1>
      <p class="lede">${esc(a.summary)}</p>
      <div class="article-meta"><span>${a.read} min de leitura</span>
        <a class="jump" href="#elos" data-jump>${ico('link')} ${plural(biz.length, 'pessoa', 'pessoas')} e ${plural(opps.length, 'oportunidade', 'oportunidades')} ligadas a esta história</a></div>
    </div></header>
    <div class="wrap">${ph(a, '21/9', {cls: 'hero-ph', big: true, alt: true})}</div>
    <div class="wrap article-layout">
      <div class="prose">${a.body.map(block).join('')}</div>
      <aside class="elos" id="elos" aria-labelledby="elos-t">
        <div class="elos-box">
          <p class="k">${ico('link')} Conectado automaticamente</p>
          <h2 id="elos-t">Elos conectados a esta história</h2>
          <p class="why">Quem atua com ${a.tags.map(t => esc(catLabel(t))).join(' e ')} hoje.</p>
          <h3 class="elos-sub">Quem faz</h3>
          ${biz.length ? `<ul class="elo-list">${biz.map(b => eloBiz(b, a)).join('')}</ul>` : '<p class="elos-empty">Ninguém cadastrado neste tema ainda.</p>'}
          ${opps.length ? `<h3 class="elos-sub">Oportunidades da área</h3><ul class="elo-list">${opps.slice(0, 3).map(eloOpp).join('')}</ul>` : ''}
          <a class="btn btn-sm btn-block elos-cta" href="#cadastrar">${ico('plus')} Trabalha com isso? Cadastre-se</a>
        </div>
      </aside>
    </div>
    <nav class="wrap next" aria-label="Próxima história">
      <a class="next-link" href="#historia-${next.slug}"><small>Próxima história</small><span>${esc(next.title)}</span>${ico('arrow')}</a>
    </nav>
  </article>`;
}

function viewPotencia(){
  return `
  <header class="page-head"><div class="wrap">
    <div><p class="kicker">Potência</p><h1>Quem faz a cultura negra circular no Recife.</h1></div>
    <p class="sub">Trancistas, cozinheiras, artistas, ateliês e coletivos da Região Metropolitana. Abra o perfil e fale direto no WhatsApp.</p>
  </div></header>
  <section class="wrap pot">
    <form class="controls" role="search">
      <div class="field search"><label class="sr" for="q">Buscar perfis</label>${ico('search')}<input class="input" id="q" type="search" placeholder="Nome, serviço ou bairro" value="${esc(state.f.q)}" autocomplete="off"></div>
      <div class="field"><label class="sr" for="fcat">Categoria</label><select class="select" id="fcat"><option value="todas">Todas as categorias</option>${CATS.map(c => `<option value="${c.id}"${state.f.cat === c.id ? ' selected' : ''}>${esc(c.label)}</option>`).join('')}</select></div>
      <div class="field"><label class="sr" for="fcity">Cidade</label><select class="select" id="fcity"><option value="todas">Todas as cidades</option>${CITIES.map(c => `<option${state.f.city === c ? ' selected' : ''}>${c}</option>`).join('')}</select></div>
    </form>
    <div class="results-meta"><p id="pot-count" aria-live="polite"></p><button type="button" class="link" data-clear hidden>Limpar filtros</button></div>
    <div class="grid-3" id="pot-grid"></div>
  </section>`;
}
function renderPot(){
  const q = norm(state.f.q);
  const list = allBiz().filter(b =>
    (state.f.cat === 'todas' || b.category === state.f.cat) &&
    (state.f.city === 'todas' || b.city === state.f.city) &&
    (!q || norm([b.name, b.owner, b.area, b.city, b.description, (b.services || []).join(' '), catLabel(b.category)].join(' ')).includes(q)));
  $('pot-grid').innerHTML = list.length ? list.map(b => bizCard(b)).join('')
    : `<div class="empty"><h3>Nada por aqui com esses filtros</h3><p>Tente outra cidade ou categoria. Conhece alguém que deveria estar na lista?</p><a class="btn btn-ghost" href="#cadastrar">Cadastrar iniciativa</a></div>`;
  $('pot-count').textContent = plural(list.length, 'perfil', 'perfis');
  document.querySelector('[data-clear]').hidden = !(q || state.f.cat !== 'todas' || state.f.city !== 'todas');
}

function viewOpps(){
  return `
  <header class="page-head"><div class="wrap">
    <div><p class="kicker">Oportunidades</p><h1>Editais, cursos, mentorias, eventos e feiras num lugar só.</h1></div>
    <p class="sub">Ordenado pelo prazo mais próximo. Cada oportunidade também aparece nas histórias do mesmo tema em Raízes.</p>
  </div></header>
  <section class="wrap opps-page">
    <div class="chips" role="group" aria-label="Filtrar por tipo" id="chips-o"></div>
    <ul class="opps" id="opp-list" aria-live="polite"></ul>
  </section>`;
}
function renderOpps(){
  const f = state.f.opp;
  $('chips-o').innerHTML = [{id:'todas', label:'Todas'}, ...OPP_TYPES].map(t => {
    const all=[...state.addedOpps,...OPPS]; const n = t.id === 'todas' ? all.length : all.filter(o => o.type === t.id).length;
    return `<button type="button" class="chip" data-fo="${t.id}" aria-pressed="${f === t.id}">${esc(t.label)}<span class="n">${n}</span></button>`;
  }).join('');
  const list = [...state.addedOpps,...OPPS].filter(o => f === 'todas' || o.type === f).sort(byDue);
  $('opp-list').innerHTML = list.length ? list.map(oppRow).join('')
    : `<li class="empty"><h3>Nenhuma aberta agora</h3><p>Quando surgir algo deste tipo, ele aparece aqui e nas histórias do tema.</p></li>`;
}

function viewCadastro(){
  const opts = arr => arr.map(([v, l]) => `<option value="${v}">${esc(l)}</option>`).join('');
  return `<section class="reg"><div class="wrap">
    <div class="reg-side"><p class="kicker">Cadastrar iniciativa</p><h1>Coloque seu trabalho ou oportunidade no mapa da cultura negra do Recife.</h1><p class="sub">Escolha o tipo de publicação e preencha as informações.</p>
      <div class="preview" id="pot-preview-wrap"><p class="preview-l">Prévia do seu card</p><div id="preview"></div></div>
    </div>
    <form class="form" id="reg-form" novalidate>
      <div class="field" data-f="kind"><label class="lbl" for="r-kind">Tipo de cadastro</label><select class="select" id="r-kind" name="kind"><option value="potencia">Potência</option><option value="editais">Edital Cultural</option><option value="cursos">Cursos & Mentorias</option><option value="eventos">Eventos & Feiras</option></select></div>
      <div id="pot-fields">
        <div class="field" data-f="name"><label class="lbl" for="r-name">Nome do negócio ou projeto</label><input class="input" id="r-name" name="name" maxlength="60" autocomplete="organization" aria-describedby="e-name"><p class="err" id="e-name">Conte como seu negócio ou projeto se chama.</p></div>
        <div class="field" data-f="owner"><label class="lbl" for="r-owner">Seu nome</label><input class="input" id="r-owner" name="owner" maxlength="60" autocomplete="name" aria-describedby="h-owner e-owner"><p class="hint" id="h-owner">Aparece no card, abaixo do nome do negócio.</p><p class="err" id="e-owner">Precisamos de um nome para o card.</p></div>
        <fieldset class="field" data-f="type"><legend class="lbl">Tipo</legend><div class="seg"><input class="sr" type="radio" id="t-neg" name="type" value="negocio" checked><label for="t-neg">Negócio</label><input class="sr" type="radio" id="t-ini" name="type" value="iniciativa"><label for="t-ini">Iniciativa cultural</label></div></fieldset>
        <div class="field" data-f="category"><label class="lbl" for="r-cat">Categoria</label><select class="select" id="r-cat" name="category" aria-describedby="cat-hint e-cat"><option value="">Escolha o tema do seu trabalho</option>${opts(CATS.map(c => [c.id, c.label]))}</select><p class="link-hint" id="cat-hint" hidden></p><p class="err" id="e-cat">Escolha uma categoria. É ela que liga você às histórias.</p></div>
        <div class="row-2"><div class="field" data-f="city"><label class="lbl" for="r-city">Cidade</label><select class="select" id="r-city" name="city" aria-describedby="e-city"><option value="">Selecione</option>${opts(CITIES.map(c => [c, c]))}</select><p class="err" id="e-city">Selecione a cidade.</p></div><div class="field" data-f="area"><label class="lbl" for="r-area">Bairro <span class="opt">(opcional)</span></label><input class="input" id="r-area" name="area" maxlength="40" placeholder="Ex.: Casa Amarela"></div></div>
        <div class="field" data-f="description"><label class="lbl" for="r-desc">Descrição curta</label><textarea class="textarea" id="r-desc" name="description" maxlength="220" placeholder="O que você faz, para quem e desde quando." aria-describedby="e-desc desc-count"></textarea><div class="split"><p class="err" id="e-desc">Escreva pelo menos uma frase (20 caracteres).</p><p class="hint" id="desc-count">0/220</p></div></div>
        <div class="field" data-f="image"><label class="lbl" for="r-image">Imagem de capa <span class="opt">(opcional)</span></label><input class="input" id="r-image" name="image" type="file" accept="image/*"><p class="hint">A imagem escolhida será usada como capa da iniciativa.</p><div id="image-preview" hidden></div></div>
        <div class="row-2"><div class="field" data-f="whatsapp"><label class="lbl" for="r-wa">WhatsApp</label><input class="input" id="r-wa" name="whatsapp" type="tel" inputmode="tel" autocomplete="tel" placeholder="(81) 9 0000-0000" aria-describedby="e-wa"><p class="err" id="e-wa">Informe um WhatsApp com DDD ou um Instagram.</p></div><div class="field" data-f="instagram"><label class="lbl" for="r-ig">Instagram <span class="opt">(opcional)</span></label><div class="affix"><span>@</span><input class="input" id="r-ig" name="instagram" autocapitalize="off" spellcheck="false" placeholder="seuperfil"></div></div></div>
      </div>
      <div id="opp-fields" hidden>
        <div class="field" data-f="opp-title"><label class="lbl" for="r-opp-title">Título</label><input class="input" id="r-opp-title" name="oppTitle" maxlength="120" placeholder="Nome do edital, curso, evento ou feira"></div>
        <div class="field" data-f="opp-org"><label class="lbl" for="r-opp-org">Organização / responsável</label><input class="input" id="r-opp-org" name="oppOrg" maxlength="100" placeholder="Quem está promovendo"></div>
        <div class="field" data-f="opp-date"><label class="lbl" for="r-opp-date" id="r-date-label">Data</label><input class="input" id="r-opp-date" name="oppDate" type="date"></div>
        <div class="field" data-f="opp-place"><label class="lbl" for="r-opp-place">Local</label><input class="input" id="r-opp-place" name="oppPlace" maxlength="100" placeholder="Cidade, endereço ou Online"></div>
        <div class="field" data-f="opp-audience"><label class="lbl" for="r-opp-audience">Para quem</label><input class="input" id="r-opp-audience" name="oppAudience" maxlength="180" placeholder="Público elegível ou indicado"></div>
        <div class="field" data-f="opp-description"><label class="lbl" for="r-opp-description">Descrição</label><textarea class="textarea" id="r-opp-description" name="oppDescription" maxlength="700" placeholder="Detalhes, regras, conteúdo ou programação"></textarea></div>
        <div class="field" data-f="opp-url"><label class="lbl" for="r-opp-url">Link para inscrição ou informações <span class="opt">(opcional)</span></label><input class="input" id="r-opp-url" name="oppUrl" type="url" placeholder="https://"></div>
      </div>
      <button class="btn btn-primary btn-block" type="submit">Publicar no AfroElo</button><p class="fine">Confira as informações antes de publicar.</p>
    </form>
  </div></section>`;
}
const viewNotFound = () => `<section class="page-head"><div class="wrap"><div><p class="kicker">Página não encontrada</p><h1>Esse caminho não leva a lugar nenhum.</h1><div class="actions"><a class="btn btn-primary" href="#inicio">Voltar ao início</a></div></div></div></section>`;

/* ============ CADASTRO ============ */
const waNorm = raw => {
  let d = String(raw).replace(/\D/g, '');
  if (d.length === 10 || d.length === 11) d = '55' + d;
  return /^55\d{10,11}$/.test(d) ? d : '';
};
const readForm = form => {
  const fd=new FormData(form), v=k=>String(fd.get(k)||'').trim();
  return {kind:v('kind')||'potencia',name:v('name'),owner:v('owner'),type:v('type')||'negocio',category:v('category'),city:v('city'),area:v('area'),description:v('description'),rawWa:v('whatsapp'),whatsapp:waNorm(v('whatsapp')),instagram:v('instagram').replace(/^@+/,'').replace(/[^\w.]/g,''),imageData:form.dataset.imageData||'',oppTitle:v('oppTitle'),oppOrg:v('oppOrg'),oppDate:v('oppDate'),oppPlace:v('oppPlace'),oppAudience:v('oppAudience'),oppDescription:v('oppDescription'),oppUrl:v('oppUrl')};
};
function toggleRegKind(){const form=$('reg-form');if(!form)return;const kind=readForm(form).kind,isPot=kind==='potencia';$('pot-fields').hidden=!isPot;$('opp-fields').hidden=isPot;$('pot-preview-wrap').hidden=!isPot;$('r-date-label').textContent=kind==='editais'?'Inscrições até':'Data';if(isPot)updatePreview();}
function updatePreview(){const form=$('reg-form');if(!form||readForm(form).kind!=='potencia')return;const d=readForm(form);$('preview').innerHTML=bizCard({id:'preview',name:d.name||'Nome do seu negócio',owner:d.owner||'Seu nome',category:d.category,city:d.city||'Cidade',area:d.area,imageData:d.imageData,photo:d.imageData?'':'Sua foto entra aqui: retrato seu ou do trabalho, com luz natural.'},{preview:true});$('desc-count').textContent=`${d.description.length}/220`;const hint=$('cat-hint');if(catById[d.category]){const st=storiesFor(d.category);hint.hidden=false;hint.innerHTML=`${ico('link')}<span>Você vai aparecer em ${plural(st.length,'história','histórias')}: ${st.map(a=>esc(a.title)).join('; ')}.</span>`;}else hint.hidden=true;}
function submitReg(form){const d=readForm(form);
 if(d.kind!=='potencia'){
  const err={};if(d.oppTitle.length<3)err['opp-title']=1;if(d.oppOrg.length<2)err['opp-org']=1;if(!d.oppDate)err['opp-date']=1;if(d.oppPlace.length<2)err['opp-place']=1;if(d.oppAudience.length<2)err['opp-audience']=1;if(d.oppDescription.length<20)err['opp-description']=1;if(d.oppUrl&&!/^https?:\/\//i.test(d.oppUrl))err['opp-url']=1;
  form.querySelectorAll('#opp-fields .field[data-f]').forEach(f=>f.classList.toggle('invalid',!!err[f.dataset.f]));const first=Object.keys(err)[0];if(first){const el=form.querySelector(`#opp-fields [data-f="${first}"] input, #opp-fields [data-f="${first}"] textarea`);if(el)el.focus();return;}
  const date=new Date(`${d.oppDate}T12:00:00`),days=Math.max(0,Math.round((date-today)/864e5));const o={id:'u'+Date.now().toString(36),type:d.kind,mode:d.kind==='editais'?'prazo':'data',date:d.oppDate,days,title:d.oppTitle,org:d.oppOrg,place:d.oppPlace,audience:d.oppAudience,description:d.oppDescription,url:d.oppUrl,tags:[],createdAt:Date.now()};state.addedOpps.unshift(o);persist();form.reset();form.dataset.imageData='';const imPrev=$('image-preview');if(imPrev){imPrev.hidden=true;imPrev.innerHTML='';}toggleRegKind();toast(`<b>${esc(o.title)}</b> publicado no AfroElo.`);return;
 }
 const errs={};if(d.name.length<2)errs.name=1;if(d.owner.length<2)errs.owner=1;if(!catById[d.category])errs.category=1;if(!CITIES.includes(d.city))errs.city=1;if(d.description.length<20)errs.description=1;if((d.rawWa&&!d.whatsapp)||(!d.whatsapp&&!d.instagram))errs.whatsapp=1;
 form.querySelectorAll('#pot-fields .field[data-f]').forEach(f=>{const bad=!!errs[f.dataset.f];f.classList.toggle('invalid',bad);const c=f.querySelector('.input,.select,.textarea');if(c)bad?c.setAttribute('aria-invalid','true'):c.removeAttribute('aria-invalid');});const first=Object.keys(errs)[0];if(first){form.querySelector(`#pot-fields [data-f="${first}"] :is(.input,.select,.textarea)`).focus();return;}
 const b={id:'n'+Date.now().toString(36),name:d.name,owner:d.owner,type:d.type,category:d.category,city:d.city,area:d.area,description:d.description,services:[],whatsapp:d.whatsapp,instagram:d.instagram,createdAt:Date.now(),imageData:d.imageData,photo:d.imageData?'':'Foto enviada pela iniciativa: retrato ou trabalho em destaque, com luz natural.'};state.added.unshift(b);persist();state.highlight=b.id;Object.assign(state.f,{q:'',cat:'todas',city:'todas'});const st=storiesFor(b.category);afterRender=()=>{const el=$('biz-'+b.id);if(el)el.scrollIntoView({behavior:reduce?'auto':'smooth',block:'center'});toast(`<b>${esc(b.name)}</b> já está na Potência e aparece em ${plural(st.length,'história','histórias')} de Raízes.`,st[0]?{href:'#historia-'+st[0].slug,label:'Ver na história'}:null);};location.hash='potencia';updateFooter(true);
}
/* ============ JANELAS ============ */
const dlgP = $('dlg-profile'), dlgO = $('dlg-opp');
let lastFocus = null;
function openDlg(d){
  lastFocus = document.activeElement;
  if (!d.open) d.showModal();
  d.scrollTop = 0;
}
[dlgP, dlgO].forEach(d => {
  d.addEventListener('click', e => { if (e.target === d) d.close(); });
  d.addEventListener('close', () => { if (lastFocus && document.contains(lastFocus)) lastFocus.focus({preventScroll: true}); });
});

function openProfile(id, fromSlug){
  const b = allBiz().find(x => x.id === id);
  if (!b) return;
  const from = ARTICLES.find(a => a.slug === fromSlug);
  const st = storiesFor(b.category);
  const msg = `Olá! Conheci seu trabalho pelo AfroElo${from ? `, lendo "${from.title}",` : ''} e queria saber mais.`;
  const wa = b.whatsapp ? `https://wa.me/${b.whatsapp}?text=${encodeURIComponent(msg)}` : '';
  const ig = b.instagram ? `https://instagram.com/${encodeURIComponent(b.instagram)}` : '';
  dlgP.querySelector('.dlg-body').innerHTML = `<div class="profile">
    <div class="media">${ph(b, '4/5')}</div>
    <div class="info">
      <div class="row-top"><span class="tag">${esc(catLabel(b.category))}</span>${b.type === 'iniciativa' ? '<span class="tag tag-soft">Iniciativa cultural</span>' : ''}${b.createdAt ? '<span class="new">Novo</span>' : ''}</div>
      <div><h2 id="p-title">${esc(b.name)}</h2><p class="who">${esc(b.owner)} · ${ico('pin')} ${esc(place(b))}</p></div>
      <p class="desc">${esc(b.description)}</p>
      ${b.services && b.services.length ? `<div><h3 class="mini-h">Serviços e produtos</h3><ul class="services">${b.services.map(s => `<li>${esc(s)}</li>`).join('')}</ul></div>` : ''}
      ${st.length ? `<div><h3 class="mini-h">Aparece em Raízes</h3><ul class="linked">${st.map(a => `<li><a href="#historia-${a.slug}" data-close>${esc(a.title)} ${ico('arrow')}</a></li>`).join('')}</ul></div>` : ''}
      <div class="cta">
        ${wa ? `<a class="btn btn-primary btn-block" href="${wa}" target="_blank" rel="noopener" data-wa="${esc(b.id)}">${ico('chat')} Conectar via WhatsApp</a>` : ''}
        ${ig ? `<a class="btn btn-ghost btn-block" href="${ig}" target="_blank" rel="noopener">${ico('camera')} @${esc(b.instagram)}</a>` : ''}
        ${wa ? `<p class="fine">A mensagem já vai escrita: “${esc(msg)}”</p>` : ''}
      </div>
    </div></div>`;
  openDlg(dlgP);
}

function openOpp(id){
  const o = [...state.addedOpps,...OPPS].find(x => x.id === id);
  if (!o) return;
  const d = due(o);
  const st = ARTICLES.filter(a => (o.tags || []).some(t => a.tags.includes(t)));
  dlgO.querySelector('.dlg-body').innerHTML = `<div class="opp-detail">
    <div class="row-top"><span class="type type-${o.type}">${esc(typeById[o.type].label)}</span>${o.mode === 'prazo' && o.days <= 7 ? `<strong class="urgent">${leftLabel(o)}</strong>` : ''}</div>
    <div><h2 id="o-title">${esc(o.title)}</h2><p class="org">${esc(o.org)}</p></div>
    <dl class="facts">
      <div><dt>${o.mode === 'prazo' ? 'Inscrições até' : 'Data'}</dt><dd>${fmtDate(d)}</dd></div>
      <div><dt>Local</dt><dd>${esc(o.place)}</dd></div>
      <div><dt>Para quem</dt><dd>${esc(o.audience)}</dd></div>
    </dl>
    <p class="desc">${esc(o.description)}</p>
    ${st.length ? `<div><h3 class="mini-h">Histórias do mesmo tema</h3><ul class="linked">${st.map(a => `<li><a href="#historia-${a.slug}" data-close>${esc(a.title)} ${ico('arrow')}</a></li>`).join('')}</ul></div>` : ''}
    ${o.url ? `<a class="btn btn-primary" href="${esc(o.url)}" target="_blank" rel="noopener">Ir para a inscrição ${ico('arrow')}</a>`
      : '<p class="pending">Link de inscrição a confirmar pela curadoria.</p>'}
  </div>`;
  openDlg(dlgO);
}

/* ============ AVISO, RODAPÉ ============ */
let toastTimer;
function toast(html, action){
  const t = $('toast');
  t.innerHTML = `${ico('check')}<span>${html}</span>${action ? `<a href="${action.href}">${esc(action.label)}</a>` : ''}`;
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove('show'), 7000);
}
function updateFooter(bump){
  const biz = allBiz();
  const elos = biz.reduce((s, b) => s + storiesFor(b.category).length, 0)
    + [...state.addedOpps,...OPPS].reduce((s, o) => s + ARTICLES.filter(a => a.tags.some(t => (o.tags || []).includes(t))).length, 0);
  const set = (id, val) => {
    const el = $(id);
    if (el.textContent === val) return;
    el.textContent = val;
    if (bump) { el.classList.remove('bump'); void el.offsetWidth; el.classList.add('bump'); }
  };
  set('m-biz', String(biz.length));
  set('m-elos', String(elos));
  set('m-money', money(state.clicks * TICKET_MEDIO));
  $('m-money-note').textContent = `${plural(state.clicks, 'contato iniciado', 'contatos iniciados')} pelo WhatsApp × ticket médio de referência de ${money(TICKET_MEDIO)}.`;
}

/* ============ ROTAS ============ */
const ROUTES = {inicio:viewHome, raizes:viewRaizes, potencia:viewPotencia, oportunidades:viewOpps, cadastrar:viewCadastro};
const TITLES = {inicio:'AfroElo', raizes:'Raízes · AfroElo', potencia:'Potência · AfroElo', oportunidades:'Oportunidades · AfroElo', cadastrar:'Cadastrar · AfroElo'};
const main = $('main');
let afterRender = null, booted = false;

function render(){
  const h = decodeURIComponent(location.hash.slice(1)) || 'inicio';
  let nav = h;
  if (h.startsWith('historia-')) {
    main.innerHTML = viewArticle(h.slice(9));
    nav = 'raizes';
    const a = ARTICLES.find(x => x.slug === h.slice(9));
    document.title = a ? `${a.title} · AfroElo` : 'AfroElo';
  } else if (ROUTES[h]) {
    main.innerHTML = ROUTES[h]();
    document.title = TITLES[h];
  } else {
    main.innerHTML = viewNotFound();
    nav = '';
  }
  if (h !== 'potencia') state.highlight = null;
  if (h === 'raizes') renderFeed();
  if (h === 'potencia') renderPot();
  if (h === 'oportunidades') renderOpps();
  if (h === 'cadastrar') updatePreview();
  document.querySelectorAll('[data-nav]').forEach(a => a.dataset.nav === nav ? a.setAttribute('aria-current', 'page') : a.removeAttribute('aria-current'));
  [dlgP, dlgO].forEach(d => d.open && d.close());
  window.scrollTo(0, 0);
  if (booted) main.focus({preventScroll: true});
  booted = true;
  if (afterRender) { const fn = afterRender; afterRender = null; setTimeout(fn, 40); }
}

/* ============ EVENTOS ============ */
document.addEventListener('click', e => {
  const t = e.target.closest('[data-wa],[data-close],[data-profile],[data-opp],[data-fr],[data-fo],[data-clear],[data-jump],[data-reset],[data-dismiss],[data-delete-biz]');
  if (!t) return;
  const ds = t.dataset;
  if (ds.wa) { state.clicks++; persist(); updateFooter(true); return; }
  if ('close' in ds) { const d = t.closest('dialog'); if (d) d.close(); return; }
  if (ds.deleteBiz) {
    const b = state.added.find(x => x.id === ds.deleteBiz);
    if (!b) return;
    if (!confirm(`Remover o cadastro de "${b.name}"?`)) return;
    state.added = state.added.filter(x => x.id !== ds.deleteBiz);
    if (state.highlight === ds.deleteBiz) state.highlight = null;
    persist(); renderPot(); updateFooter(true); toast('Cadastro removido da Potência.'); return;
  }
  if (ds.profile) return openProfile(ds.profile, ds.from);
  if (ds.opp) return openOpp(ds.opp);
  if (ds.fr) { state.f.raizes = ds.fr; renderFeed(); document.querySelector(`[data-fr="${ds.fr}"]`).focus(); return; }
  if (ds.fo) { state.f.opp = ds.fo; renderOpps(); document.querySelector(`[data-fo="${ds.fo}"]`).focus(); return; }
  if ('clear' in ds) {
    Object.assign(state.f, {q:'', cat:'todas', city:'todas'});
    $('q').value = ''; $('fcat').value = 'todas'; $('fcity').value = 'todas';
    renderPot(); $('q').focus(); return;
  }
  if ('jump' in ds) { e.preventDefault(); $('elos').scrollIntoView({behavior: reduce ? 'auto' : 'smooth', block: 'start'}); return; }
  if ('dismiss' in ds) { $('notice').hidden = true; return; }
  if ('reset' in ds) {
    if (t.dataset.armed) {
      state.added = []; state.addedOpps = []; state.clicks = 0; state.highlight = null; persist();
      t.textContent = 'Restaurar dados da demo'; delete t.dataset.armed;
      render(); updateFooter(true); toast('Dados da demo restaurados.');
    } else {
      t.dataset.armed = '1'; t.textContent = 'Toque de novo para apagar os cadastros';
      setTimeout(() => { if (t.dataset.armed) { delete t.dataset.armed; t.textContent = 'Restaurar dados da demo'; } }, 4000);
    }
  }
});
document.addEventListener('input', e => {
  const t = e.target;
  if (t.id === 'q') { state.f.q = t.value; renderPot(); return; }
  if (t.closest('#reg-form')) {
    const f = t.closest('.field');
    if (f && f.classList.contains('invalid')) { f.classList.remove('invalid'); t.removeAttribute('aria-invalid'); }
    if (t.id === 'r-ig') { const w = document.querySelector('[data-f="whatsapp"]'); w.classList.remove('invalid'); $('r-wa').removeAttribute('aria-invalid'); }
    updatePreview();
  }
});
document.addEventListener('change', e => {
  const t = e.target;
  if (t.id === 'fcat') { state.f.cat = t.value; renderPot(); }
  if (t.id === 'fcity') { state.f.city = t.value; renderPot(); }
  if (t.id === 'r-kind') toggleRegKind();
  if (t.id === 'r-image' && t.files && t.files[0]) { const file=t.files[0]; if(file.size>3*1024*1024){toast('Imagem acima do limite de 3 MB.');t.value='';return;} const reader=new FileReader();reader.onload=()=>{const img=new Image();img.onload=()=>{const max=1200,scale=Math.min(1,max/Math.max(img.width,img.height)),canvas=document.createElement('canvas');canvas.width=Math.round(img.width*scale);canvas.height=Math.round(img.height*scale);canvas.getContext('2d').drawImage(img,0,0,canvas.width,canvas.height);const compressed=canvas.toDataURL('image/jpeg',0.82),form=$('reg-form');form.dataset.imageData=compressed;const box=$('image-preview');box.hidden=false;box.innerHTML=`<img src="${compressed}" alt="Prévia da capa" style="max-width:100%;max-height:220px;border-radius:12px;object-fit:cover">`;updatePreview();};img.src=reader.result;};reader.readAsDataURL(file); }
});
document.addEventListener('submit', e => {
  e.preventDefault();
  if (e.target.id === 'reg-form') submitReg(e.target);
});

/* ============ INÍCIO ============ */
$('logo-top').innerHTML = LOGO;
$('logo-foot').innerHTML = LOGO;
$('credits').innerHTML = [...ARTICLES.map(a => [a.title, a.img]), ...SEED.map(b => [`${b.name} (imagem ilustrativa)`, b.img])]
  .filter(([, i]) => i)
  .map(([where, i]) => `<li>${esc(where)}: <a href="${imgPage(i.file)}" target="_blank" rel="noopener">${esc(i.by)}</a>, ${esc(i.lic || 'licença na página do arquivo')}, via Wikimedia Commons</li>`).join('');
$('notice').hidden = !SHOW_DEMO_NOTICE;
window.addEventListener('hashchange', render);
render();
updateFooter(false);
}
</script>
</body>
</html>
