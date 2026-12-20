<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Our Sky</title>
<meta name="claude:search" content="A romantic one-page site for a couple. A heart-shaped constellation of twelve stars, each revealing a reason to love someone, plus a live counter of time together and a button that sends floating hearts. Dark night-sky look that switches to a soft dawn look in light mode. Similar to a digital love letter or anniversary page.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;1,500;1,600&family=Nunito:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#fdf0ec; --bg2:#f8dfe4; --ink:#3a1a3f; --soft:#7a5a80;
  --star:#e0922f; --found:#d6336c; --line:rgba(214,51,108,.35); --card:#ffffffcc;
  --serif:"Cormorant Garamond",Georgia,"Times New Roman",serif;
  --sans:"Nunito",system-ui,-apple-system,"Segoe UI",sans-serif;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#140e2b; --bg2:#2b1650; --ink:#f7eefb; --soft:#bba6d6;
    --star:#ffd9a0; --found:#ff7fa3; --line:rgba(255,127,163,.4); --card:#ffffff12;
  }
}
:root[data-theme="dark"]{
  --bg:#140e2b; --bg2:#2b1650; --ink:#f7eefb; --soft:#bba6d6;
  --star:#ffd9a0; --found:#ff7fa3; --line:rgba(255,127,163,.4); --card:#ffffff12;
}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{
  margin:0; min-height:100vh; color:var(--ink); font-family:var(--sans); line-height:1.6;
  background:radial-gradient(120% 80% at 50% 0%,var(--bg2),var(--bg) 70%) no-repeat, var(--bg);
}
main{max-width:640px; margin:0 auto; padding:48px 20px 72px; text-align:center}
h1{font-family:var(--serif); font-style:italic; font-weight:600; font-size:clamp(2.6rem,9vw,4.2rem); line-height:1.05; margin:0 0 8px}
.sub{color:var(--soft); margin:0 0 28px}
.clock{display:flex; justify-content:center; gap:10px; flex-wrap:wrap; margin:0 0 8px}
.clock div{min-width:68px; padding:10px 8px; background:var(--card); border-radius:14px}
.clock b{display:block; font-family:var(--serif); font-size:1.9rem; font-weight:600; font-variant-numeric:tabular-nums}
.clock span{font-size:.8rem; color:var(--soft)}
.since{font-size:.9rem; color:var(--soft); margin:0 0 36px}
svg{width:100%; max-width:440px; height:auto; display:block; margin:0 auto}
.link{stroke:var(--line); stroke-width:1.2; fill:none; stroke-linejoin:round}
.star{cursor:pointer; outline:none}
.star .core{fill:var(--star); transition:fill .3s, r .3s}
.star .halo{fill:none; stroke:var(--star); stroke-opacity:.0; stroke-width:1.5; transition:stroke-opacity .3s}
.star.found .core{fill:var(--found)}
.star:hover .halo,.star:focus-visible .halo,.star.current .halo{stroke-opacity:.8}
.star:focus-visible .halo{stroke:var(--ink); stroke-opacity:1}
.hint{color:var(--soft); font-size:.95rem; margin:6px 0 14px}
.note{
  min-height:7.5rem; margin:0 auto; max-width:30rem; padding:20px 22px; background:var(--card); border-radius:18px;
  font-family:var(--serif); font-style:italic; font-size:1.45rem; line-height:1.35; display:flex; align-items:center; justify-content:center;
}
.finale{margin:28px auto 0; max-width:30rem; font-family:var(--serif); font-size:1.5rem; font-style:italic}
.finale[hidden]{display:none}
button.kiss{
  margin-top:30px; font:600 1rem var(--sans); color:#fff; background:var(--found); border:0; border-radius:999px;
  padding:12px 26px; cursor:pointer;
}
button.kiss:hover{filter:brightness(1.08)}
button.kiss:focus-visible{outline:3px solid var(--ink); outline-offset:3px}
.fly{position:fixed; bottom:-30px; font-size:1.6rem; pointer-events:none; animation:up 2.6s ease-out forwards; z-index:5}
@keyframes up{to{transform:translateY(-105vh) rotate(18deg); opacity:0}}
@media (prefers-reduced-motion:reduce){.fly{animation:none; bottom:40%; opacity:.9}}
</style>
</head>
<body>
<main>
  <h1 id="names"></h1>
  <p class="sub">Twelve stars. Tap each one to find out why.</p>

  <div class="clock" id="clock" role="timer" aria-label="Time together">
    <div><b id="d">0</b><span>days</span></div>
    <div><b id="h">0</b><span>hours</span></div>
    <div><b id="m">0</b><span>minutes</span></div>
    <div><b id="s">0</b><span>seconds</span></div>
  </div>
  <p class="since" id="since"></p>

  <svg id="sky" viewBox="0 0 400 350" role="group" aria-label="Constellation shaped like a heart"></svg>
  <p class="hint" id="hint"></p>
  <div class="note" id="note" aria-live="polite">Pick a star.</div>
  <p class="finale" id="finale" hidden></p>

  <button class="kiss" id="kiss" type="button">Send a kiss</button>
</main>

<script>
// Edit these four things to make it yours.
const CONFIG = {
  nameA: "Me",
  nameB: "You",
  start: "2024-02-14T00:00:00", // placeholder: the day you became a couple
  reasons: [
    "You laugh at my worst jokes and make them better.",
    "Quiet time with you is my favorite place.",
    "You are brave in ways you don’t notice.",
    "You remember the small things I say.",
    "Every ordinary day is better with you in it.",
    "Your smile fixes my whole mood.",
    "You make home feel like a person.",
    "You believe in me when I’m not sure.",
    "You are kind to everyone, even when it’s hard.",
    "Planning the future with you feels easy.",
    "You turn bad days into stories we laugh about.",
    "Because it’s you. It was always going to be you."
  ],
  finale: "That’s the whole sky. I’d write more, but it would never fit."
};

const NS = "http://www.w3.org/2000/svg";
const $ = id => document.getElementById(id);
$("names").textContent = CONFIG.nameA + " & " + CONFIG.nameB;
document.title = CONFIG.nameA + " & " + CONFIG.nameB + " | Our Sky";

// Live counter
const startMs = new Date(CONFIG.start).getTime();
function pad(n){ return String(n).padStart(2, "0"); }
function tick(){
  if (!Number.isFinite(startMs)) { $("since").textContent = "Set a valid start date in CONFIG."; return; }
  let diff = Math.floor((Date.now() - startMs) / 1000);
  const future = diff < 0; diff = Math.abs(diff);
  $("d").textContent = Math.floor(diff / 86400);
  $("h").textContent = pad(Math.floor(diff % 86400 / 3600));
  $("m").textContent = pad(Math.floor(diff % 3600 / 60));
  $("s").textContent = pad(diff % 60);
  $("since").textContent = (future ? "Until " : "Together since ") +
    new Date(startMs).toLocaleDateString(undefined, {year:"numeric", month:"long", day:"numeric"});
}
tick(); setInterval(tick, 1000);

// Heart constellation: classic parametric heart, one star per reason.
const n = CONFIG.reasons.length;
const pts = CONFIG.reasons.map((_, i) => {
  const t = i / n * 2 * Math.PI;
  const x = 16 * Math.pow(Math.sin(t), 3);
  const y = 13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t);
  return [200 + 10.5 * x, 150 - 10 * y];
});
const sky = $("sky");
const path = document.createElementNS(NS, "polygon");
path.setAttribute("class", "link");
path.setAttribute("points", pts.map(p => p.join(",")).join(" "));
sky.appendChild(path);

const found = new Set();
let currentEl = null;
function updateHint(){
  $("hint").textContent = found.size + " of " + n + " stars found";
}
function openStar(i, el){
  if (currentEl) currentEl.classList.remove("current");
  currentEl = el; el.classList.add("current");
  el.classList.add("found"); found.add(i);
  $("note").textContent = CONFIG.reasons[i];
  updateHint();
  if (found.size === n) { $("finale").textContent = CONFIG.finale; $("finale").hidden = false; }
}
pts.forEach((p, i) => {
  const g = document.createElementNS(NS, "g");
  g.setAttribute("class", "star");
  g.setAttribute("tabindex", "0");
  g.setAttribute("role", "button");
  g.setAttribute("aria-label", "Star " + (i + 1) + " of " + n);
  g.innerHTML = '<circle cx="'+p[0]+'" cy="'+p[1]+'" r="20" fill="transparent"/>' +
                '<circle class="halo" cx="'+p[0]+'" cy="'+p[1]+'" r="13"/>' +
                '<circle class="core" cx="'+p[0]+'" cy="'+p[1]+'" r="6.5"/>';
  g.addEventListener("click", () => openStar(i, g));
  g.addEventListener("keydown", e => {
    if (e.key === "Enter" || e.key === " ") { e.preventDefault(); openStar(i, g); }
  });
  sky.appendChild(g);
});
updateHint();

// Floating hearts
const glyphs = ["\u2764\uFE0F", "\uD83D\uDC96", "\uD83D\uDC95", "\uD83D\uDC97"];
$("kiss").addEventListener("click", () => {
  for (let k = 0; k < 14; k++) {
    const s = document.createElement("span");
    s.className = "fly";
    s.textContent = glyphs[k % glyphs.length];
    s.style.left = (5 + Math.random() * 90) + "vw";
    s.style.animationDelay = (Math.random() * 0.6) + "s";
    document.body.appendChild(s);
    setTimeout(() => s.remove(), 3600);
  }
});
</script>
</body>
</html>
