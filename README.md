# ANIMATED-VIDE
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Generating Secure Passwords — Tumbler Visualization</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=JetBrains+Mono:wght@400;500;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#1a1c22;
    --ink-deep:#111318;
    --panel:#22252c;
    --rivet:#0c0d10;
    --brass:#c9a35c;
    --brass-bright:#e3c07f;
    --brass-dim:#7a6640;
    --paper:#f3f1ea;
    --paper-dim:#a7a49a;
    --teal:#4bc9ac;
    --amber:#e0a339;
    --coral:#e2635f;
  }

  *{ box-sizing:border-box; }

  body{
    margin:0;
    min-height:100vh;
    background:
      radial-gradient(ellipse at 20% -10%, rgba(201,163,92,0.08), transparent 55%),
      radial-gradient(ellipse at 100% 110%, rgba(75,201,172,0.06), transparent 50%),
      var(--ink-deep);
    font-family:'Inter', sans-serif;
    color:var(--paper);
    display:flex;
    align-items:center;
    justify-content:center;
    padding: 30px 14px;
  }

  .vault{
    width:min(760px, 100%);
    background: linear-gradient(160deg, #2a2d35, #17191f);
    border-radius:20px;
    padding: 6px;
    box-shadow: 0 40px 80px -30px rgba(0,0,0,0.7), inset 0 0 0 1px rgba(255,255,255,0.04);
  }

  .rivets{
    display:flex; justify-content:space-between;
    padding: 10px 18px 0;
  }
  .rivet{
    width:6px; height:6px; border-radius:50%;
    background: radial-gradient(circle at 35% 30%, #4a4c53, var(--rivet));
    box-shadow: 0 1px 0 rgba(255,255,255,0.05);
  }

  .panel{
    background: var(--panel);
    border-radius:16px;
    padding: 28px clamp(18px,4vw,42px) 32px;
  }

  .eyebrow{
    font-family:'JetBrains Mono', monospace;
    font-size:11px;
    letter-spacing:3px;
    text-transform:uppercase;
    color: var(--brass);
    margin: 0 0 10px 1px;
  }

  h1{
    font-family:'Fraunces', serif;
    font-weight:600;
    font-size: clamp(28px, 5vw, 38px);
    margin:0 0 8px;
    line-height:1.08;
    letter-spacing:-0.01em;
  }

  .sub{
    font-size:13.5px;
    color: var(--paper-dim);
    max-width: 56ch;
    margin: 0 0 26px;
    line-height:1.55;
  }

  /* ---------- example readout ---------- */
  .example-row{
    display:flex;
    align-items:baseline;
    justify-content:space-between;
    flex-wrap:wrap;
    gap:8px;
    margin-bottom:16px;
    font-family:'JetBrains Mono', monospace;
    font-size:12px;
    color: var(--paper-dim);
  }
  .example-row b{ color: var(--paper); font-weight:500; }
  .example-index{ color: var(--brass); }

  /* ---------- tumbler stage ---------- */
  .stage{
    background: var(--ink);
    border-radius:12px;
    padding: 22px 16px;
    margin-bottom: 20px;
    box-shadow: inset 0 2px 8px rgba(0,0,0,0.5), inset 0 0 0 1px rgba(255,255,255,0.03);
    overflow-x:auto;
  }

  .tumbler-row{
    display:flex;
    gap:6px;
    justify-content:center;
    min-width:min-content;
  }

  .cell{
    width: 30px;
    height: 44px;
    border-radius:6px;
    background: linear-gradient(180deg, #2c2f37, #1c1e24);
    box-shadow: inset 0 0 0 1px rgba(255,255,255,0.05), 0 2px 0 rgba(0,0,0,0.4);
    display:flex;
    align-items:center;
    justify-content:center;
    font-family:'JetBrains Mono', monospace;
    font-weight:700;
    font-size: 18px;
    color: var(--paper-dim);
    position:relative;
    overflow:hidden;
    flex-shrink:0;
    transition: box-shadow 200ms;
  }

  .cell .glyph{
    display:inline-block;
    transition: transform 90ms linear;
  }

  .cell.locked{
    color: var(--paper);
    box-shadow: inset 0 0 0 1px rgba(201,163,92,0.5), 0 0 0 3px rgba(201,163,92,0.12), 0 2px 0 rgba(0,0,0,0.4);
    animation: thunk 260ms ease-out;
  }

  @keyframes thunk{
    0%{ transform: scale(1.18); }
    55%{ transform: scale(0.94); }
    100%{ transform: scale(1); }
  }

  /* ---------- strength meter ---------- */
  .strength{
    display:flex;
    align-items:center;
    gap:14px;
    margin-bottom: 26px;
    flex-wrap:wrap;
  }
  .meter{
    display:flex;
    gap:4px;
    flex:1;
    min-width: 140px;
  }
  .seg{
    height:8px;
    flex:1;
    border-radius:3px;
    background: rgba(255,255,255,0.08);
    transition: background 300ms;
  }
  .strength-label{
    font-family:'JetBrains Mono', monospace;
    font-size:12px;
    white-space:nowrap;
    display:flex;
    gap:8px;
    align-items:baseline;
  }
  .strength-label .bits{ color: var(--paper-dim); font-size:11px; }

  /* ---------- controls ---------- */
  .controls{
    display:flex;
    align-items:center;
    gap:12px;
    flex-wrap:wrap;
    padding: 16px 0;
    border-top: 1px dashed rgba(255,255,255,0.1);
  }

  button{
    font-family:'JetBrains Mono', monospace;
    font-size:11.5px;
    letter-spacing:0.4px;
    text-transform:uppercase;
    background: rgba(255,255,255,0.05);
    color: var(--paper);
    border:1px solid rgba(255,255,255,0.14);
    padding: 9px 15px;
    border-radius:7px;
    cursor:pointer;
    transition: background 150ms, transform 100ms;
  }
  button:hover{ background: rgba(255,255,255,0.1); }
  button:active{ transform: scale(0.96); }
  button:focus-visible{ outline:2px solid var(--brass); outline-offset:2px; }

  #playBtn{ background: rgba(201,163,92,0.16); border-color: var(--brass-dim); color: var(--brass-bright); }
  #playBtn:hover{ background: rgba(201,163,92,0.26); }

  .speed-label{
    font-family:'JetBrains Mono', monospace;
    font-size:11px;
    color: var(--paper-dim);
    display:flex;
    align-items:center;
    gap:8px;
  }
  input[type="range"]{ width:86px; accent-color: var(--brass); }

  .divider-text{
    display:flex; align-items:center; gap:12px;
    margin: 22px 0 18px;
    font-family:'JetBrains Mono', monospace;
    font-size:11px;
    letter-spacing:2px;
    text-transform:uppercase;
    color: var(--paper-dim);
  }
  .divider-text::before, .divider-text::after{
    content:''; flex:1; height:1px; background: rgba(255,255,255,0.1);
  }

  /* ---------- custom panel ---------- */
  .custom{
    background: rgba(255,255,255,0.02);
    border: 1px solid rgba(255,255,255,0.06);
    border-radius: 12px;
    padding: 18px 18px 20px;
  }

  .row{
    display:flex;
    align-items:center;
    gap:14px;
    margin-bottom:14px;
    flex-wrap:wrap;
  }
  .row label.length-label{
    font-size:12.5px;
    color: var(--paper-dim);
    display:flex;
    align-items:center;
    gap:10px;
    font-family:'JetBrains Mono', monospace;
  }
  .row label.length-label b{ color:var(--paper); font-weight:600; }
  #lengthRange{ width: 150px; accent-color: var(--brass); }

  .toggles{
    display:flex;
    gap:10px;
    flex-wrap:wrap;
    margin-bottom:16px;
  }
  .toggle{
    display:flex;
    align-items:center;
    gap:7px;
    font-size:12.5px;
    color: var(--paper-dim);
    background: rgba(255,255,255,0.03);
    border:1px solid rgba(255,255,255,0.08);
    padding: 7px 12px;
    border-radius:20px;
    cursor:pointer;
    user-select:none;
    transition: background 150ms, border-color 150ms, color 150ms;
  }
  .toggle input{ accent-color: var(--teal); }
  .toggle.active{
    color: var(--paper);
    border-color: rgba(75,201,172,0.5);
    background: rgba(75,201,172,0.1);
  }

  .action-row{
    display:flex;
    gap:10px;
    align-items:center;
    flex-wrap:wrap;
  }

  #generateBtn{
    background: linear-gradient(180deg, var(--brass-bright), var(--brass));
    color: var(--ink-deep);
    font-weight:700;
    border: none;
    box-shadow: 0 6px 14px rgba(201,163,92,0.25);
  }
  #generateBtn:hover{ filter: brightness(1.06); }

  #copyBtn{ position:relative; }
  #copyBtn.copied{ background: rgba(75,201,172,0.2); border-color: var(--teal); color: var(--teal); }

  .footnote{
    margin-top:18px;
    font-size:11.5px;
    color: var(--paper-dim);
    line-height:1.5;
  }
  .footnote code{
    font-family:'JetBrains Mono', monospace;
    background: rgba(255,255,255,0.06);
    padding: 1px 5px;
    border-radius:4px;
  }

  @media (max-width:520px){
    .cell{ width:24px; height:38px; font-size:15px; }
    #lengthRange{ width:110px; }
  }

  @media (prefers-reduced-motion: reduce){
    .cell .glyph, .cell.locked{ animation:none !important; transition:none !important; }
  }
</style>
</head>
<body>

<div class="vault">
  <div class="rivets">
    <span class="rivet"></span><span class="rivet"></span>
  </div>
  <div class="panel">

    <p class="eyebrow">Client-side Demo · Web Crypto API</p>
    <h1>Generating Secure Passwords</h1>
    <p class="sub">Every password below is rolled from real randomness in your browser — nothing is sent anywhere. Watch a few common examples lock into place, then build your own.</p>

    <div class="example-row">
      <span>Example <b class="example-index" id="exIndex">1</b> of <b id="exTotal">5</b> — <b id="exLabel">Wi-Fi Network</b></span>
      <span id="exCharset">a-z · A-Z · 0-9</span>
    </div>

    <div class="stage">
      <div class="tumbler-row" id="tumblerRow"></div>
    </div>

    <div class="strength">
      <div class="meter" id="meter">
        <div class="seg"></div><div class="seg"></div><div class="seg"></div><div class="seg"></div>
      </div>
      <div class="strength-label">
        <span id="strengthWord">—</span>
        <span class="bits" id="strengthBits"></span>
      </div>
    </div>

    <div class="controls">
      <button id="playBtn">⏸ Pause</button>
      <button id="stepBtn">Step →</button>
      <span class="speed-label">Speed
        <input type="range" id="speed" min="1200" max="4500" step="100" value="2600">
      </span>
    </div>

    <div class="divider-text">or build your own</div>

    <div class="custom">
      <div class="row">
        <label class="length-label">Length: <b id="lengthVal">14</b>
          <input type="range" id="lengthRange" min="6" max="24" value="14">
        </label>
      </div>

      <div class="toggles">
        <label class="toggle active" id="toggle-lower"><input type="checkbox" checked data-set="lower"> a–z</label>
        <label class="toggle active" id="toggle-upper"><input type="checkbox" checked data-set="upper"> A–Z</label>
        <label class="toggle active" id="toggle-digits"><input type="checkbox" checked data-set="digits"> 0–9</label>
        <label class="toggle" id="toggle-symbols"><input type="checkbox" data-set="symbols"> #!@$</label>
      </div>

      <div class="action-row">
        <button id="generateBtn">⚙ Generate</button>
        <button id="copyBtn">Copy</button>
      </div>

      <p class="footnote">Randomness comes from <code>crypto.getRandomValues()</code>, the same source browsers use for cryptographic keys — not <code>Math.random()</code>. Strength categories here are illustrative, not a formal security audit.</p>
    </div>

  </div>
</div>

<script>
(function(){
  const CHARSETS = {
    lower:  'abcdefghijklmnopqrstuvwxyz',
    upper:  'ABCDEFGHIJKLMNOPQRSTUVWXYZ',
    digits: '0123456789',
    symbols:'!@#$%^&*()-_=+?'
  };
  const FLICKER_POOL = CHARSETS.lower + CHARSETS.upper + CHARSETS.digits + CHARSETS.symbols;

  const EXAMPLES = [
    { label:'Wi-Fi Network',      length:12, sets:['lower','upper','digits'] },
    { label:'Email Account',      length:16, sets:['lower','upper','digits','symbols'] },
    { label:'Numeric App PIN',    length:8,  sets:['digits'] },
    { label:'API Secret Key',     length:24, sets:['lower','upper','digits','symbols'] },
    { label:'Quick Guest Login',  length:8,  sets:['lower','digits'] },
  ];

  const tumblerRow = document.getElementById('tumblerRow');
  const exIndexEl = document.getElementById('exIndex');
  const exLabelEl = document.getElementById('exLabel');
  const exCharsetEl = document.getElementById('exCharset');
  document.getElementById('exTotal').textContent = EXAMPLES.length;

  const segs = document.querySelectorAll('.seg');
  const strengthWord = document.getElementById('strengthWord');
  const strengthBits = document.getElementById('strengthBits');

  const SET_LABELS = { lower:'a-z', upper:'A-Z', digits:'0-9', symbols:'symbols' };

  function secureIndex(max){
    const arr = new Uint32Array(1);
    crypto.getRandomValues(arr);
    return arr[0] % max;
  }

  function poolFor(sets){
    return sets.map(s => CHARSETS[s]).join('');
  }

  function entropyBits(length, poolSize){
    if(poolSize <= 1) return 0;
    return Math.round(length * Math.log2(poolSize));
  }

  function strengthTier(bits){
    if(bits < 30) return { idx:1, word:'Weak', color:'var(--coral)' };
    if(bits < 50) return { idx:2, word:'Fair', color:'var(--amber)' };
    if(bits < 75) return { idx:3, word:'Strong', color:'var(--teal)' };
    return { idx:4, word:'Very strong', color:'var(--brass-bright)' };
  }

  function updateStrength(length, sets){
    const bits = entropyBits(length, poolFor(sets).length);
    const tier = strengthTier(bits);
    segs.forEach((seg, i) => {
      seg.style.background = (i < tier.idx) ? tier.color : 'rgba(255,255,255,0.08)';
    });
    strengthWord.textContent = tier.word;
    strengthWord.style.color = tier.color;
    strengthBits.textContent = '~' + bits + ' bits';
  }

  let flickerTimers = [];

  function clearFlickers(){
    flickerTimers.forEach(t => clearInterval(t));
    flickerTimers = [];
  }

  function buildPassword(length, sets){
    const pool = poolFor(sets) || CHARSETS.lower;
    let out = '';
    for(let i=0;i<length;i++){
      out += pool[secureIndex(pool.length)];
    }
    return out;
  }

  let currentPassword = '';

  function reveal(password, sets, onDone){
    clearFlickers();
    tumblerRow.innerHTML = '';
    const cells = [];

    password.split('').forEach((finalChar, i) => {
      const cell = document.createElement('div');
      cell.className = 'cell';
      const glyph = document.createElement('span');
      glyph.className = 'glyph';
      glyph.textContent = FLICKER_POOL[Math.floor(Math.random()*FLICKER_POOL.length)];
      cell.appendChild(glyph);
      tumblerRow.appendChild(cell);
      cells.push({ cell, glyph, finalChar });
    });

    cells.forEach((c, i) => {
      const flicker = setInterval(() => {
        c.glyph.textContent = FLICKER_POOL[Math.floor(Math.random()*FLICKER_POOL.length)];
      }, 45);
      flickerTimers.push(flicker);

      const stopDelay = 260 + i * 70 + Math.random()*80;
      setTimeout(() => {
        clearInterval(flicker);
        c.glyph.textContent = c.finalChar;
        c.cell.classList.add('locked');
      }, stopDelay);
    });

    const totalTime = 260 + cells.length * 70 + 150;
    setTimeout(() => { if(onDone) onDone(); }, totalTime);
  }

  /* ---------------- Autoplay through examples ---------------- */
  let exIdx = 0;
  let playing = true;
  let timer = null;

  function runExample(i, animate){
    const ex = EXAMPLES[i];
    exIndexEl.textContent = i + 1;
    exLabelEl.textContent = ex.label;
    exCharsetEl.textContent = ex.sets.map(s => SET_LABELS[s]).join(' · ');
    const pwd = buildPassword(ex.length, ex.sets);
    currentPassword = pwd;
    updateStrength(ex.length, ex.sets);
    reveal(pwd, ex.sets);
  }

  function nextExample(){
    exIdx = (exIdx + 1) % EXAMPLES.length;
    runExample(exIdx);
  }

  function startTimer(){
    stopTimer();
    const speed = parseInt(document.getElementById('speed').value, 10);
    timer = setInterval(nextExample, speed);
  }
  function stopTimer(){ if(timer){ clearInterval(timer); timer = null; } }

  const playBtn = document.getElementById('playBtn');
  function pauseAuto(){
    playing = false;
    playBtn.textContent = '▶ Play';
    stopTimer();
  }
  function playAuto(){
    playing = true;
    playBtn.textContent = '⏸ Pause';
    startTimer();
  }
  playBtn.addEventListener('click', () => { playing ? pauseAuto() : playAuto(); });
  document.getElementById('stepBtn').addEventListener('click', () => { pauseAuto(); nextExample(); });
  document.getElementById('speed').addEventListener('input', () => { if(playing) startTimer(); });

  /* ---------------- Custom builder ---------------- */
  const lengthRange = document.getElementById('lengthRange');
  const lengthVal = document.getElementById('lengthVal');
  lengthRange.addEventListener('input', () => { lengthVal.textContent = lengthRange.value; });

  function activeSets(){
    return Array.from(document.querySelectorAll('.toggle input:checked')).map(el => el.dataset.set);
  }

  document.querySelectorAll('.toggle').forEach(label => {
    const input = label.querySelector('input');
    input.addEventListener('change', () => {
      label.classList.toggle('active', input.checked);
      // never allow zero sets selected
      if(activeSets().length === 0){
        input.checked = true;
        label.classList.add('active');
      }
    });
  });

  document.getElementById('generateBtn').addEventListener('click', () => {
    pauseAuto();
    const length = parseInt(lengthRange.value, 10);
    const sets = activeSets();
    exLabelEl.textContent = 'Custom';
    exCharsetEl.textContent = sets.map(s => SET_LABELS[s]).join(' · ');
    const pwd = buildPassword(length, sets);
    currentPassword = pwd;
    updateStrength(length, sets);
    reveal(pwd, sets);
  });

  const copyBtn = document.getElementById('copyBtn');
  copyBtn.addEventListener('click', () => {
    const finish = () => {
      copyBtn.textContent = 'Copied!';
      copyBtn.classList.add('copied');
      setTimeout(() => {
        copyBtn.textContent = 'Copy';
        copyBtn.classList.remove('copied');
      }, 1400);
    };
    if(navigator.clipboard && navigator.clipboard.writeText){
      navigator.clipboard.writeText(currentPassword).then(finish).catch(() => fallbackCopy());
    } else {
      fallbackCopy();
    }
    function fallbackCopy(){
      const ta = document.createElement('textarea');
      ta.value = currentPassword;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try{ document.execCommand('copy'); }catch(e){}
      document.body.removeChild(ta);
      finish();
    }
  });

  /* ---------------- Init ---------------- */
  runExample(0);
  startTimer();
})();
</script>

</body>
</html>
