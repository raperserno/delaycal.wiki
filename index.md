<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Delay Calculator</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/jetbrains-mono@latest/latin-400-normal.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-400-normal.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-600-normal.css">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  
  :root {
    --bg: #0a0a0b;
    --surface: #141416;
    --surface-2: #1c1c1f;
    --border: #2a2a2e;
    --text: #e8e8ea;
    --text-dim: #8a8a92;
    --accent: #ff6b35;
    --accent-glow: rgba(255, 107, 53, 0.15);
    --accent-soft: rgba(255, 107, 53, 0.08);
  }
  
  body {
    font-family: 'Inter', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    padding: 2rem;
    overflow-x: hidden;
  }
  
  body::before {
    content: '';
    position: fixed;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: radial-gradient(circle at 50% 50%, var(--accent-glow) 0%, transparent 50%);
    opacity: 0.5;
    pointer-events: none;
    z-index: 0;
  }
  
  .container {
    max-width: 960px;
    margin: 0 auto;
    position: relative;
    z-index: 1;
  }
  
  header {
    text-align: center;
    margin-bottom: 3rem;
    padding-top: 2rem;
  }
  
  header h1 {
    font-size: 2.5rem;
    font-weight: 600;
    letter-spacing: -0.02em;
    margin-bottom: 0.5rem;
    background: linear-gradient(135deg, var(--text) 0%, var(--text-dim) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  
  header p {
    color: var(--text-dim);
    font-size: 0.95rem;
  }
  
  .bpm-section {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 2.5rem;
    margin-bottom: 2rem;
    position: relative;
    overflow: hidden;
  }
  
  .bpm-section::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--accent), transparent);
    opacity: 0.5;
  }
  
  .bpm-display {
    text-align: center;
    margin-bottom: 2rem;
  }
  
  .bpm-value {
    font-family: 'JetBrains Mono', monospace;
    font-size: 5rem;
    font-weight: 400;
    color: var(--accent);
    line-height: 1;
    text-shadow: 0 0 40px var(--accent-glow);
    transition: all 0.1s ease;
  }
  
  .bpm-label {
    font-size: 0.85rem;
    color: var(--text-dim);
    text-transform: uppercase;
    letter-spacing: 0.15em;
    margin-top: 0.5rem;
  }
  
  .bpm-controls {
    display: flex;
    align-items: center;
    gap: 1.5rem;
    margin-bottom: 1.5rem;
  }
  
  .slider-wrapper {
    flex: 1;
    position: relative;
  }
  
  input[type="range"] {
    -webkit-appearance: none;
    appearance: none;
    width: 100%;
    height: 4px;
    background: var(--border);
    border-radius: 2px;
    outline: none;
    cursor: pointer;
  }
  
  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    appearance: none;
    width: 20px;
    height: 20px;
    background: var(--accent);
    border-radius: 50%;
    cursor: pointer;
    box-shadow: 0 0 20px var(--accent-glow);
    transition: transform 0.15s ease;
  }
  
  input[type="range"]::-webkit-slider-thumb:hover {
    transform: scale(1.2);
  }
  
  input[type="range"]::-moz-range-thumb {
    width: 20px;
    height: 20px;
    background: var(--accent);
    border-radius: 50%;
    cursor: pointer;
    border: none;
    box-shadow: 0 0 20px var(--accent-glow);
  }
  
  .bpm-input {
    width: 90px;
    background: var(--surface-2);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 0.75rem 1rem;
    color: var(--text);
    font-family: 'JetBrains Mono', monospace;
    font-size: 1.1rem;
    text-align: center;
    outline: none;
    transition: border-color 0.2s ease;
  }
  
  .bpm-input:focus {
    border-color: var(--accent);
  }
  
  .presets {
    display: flex;
    gap: 0.5rem;
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .preset-btn {
    background: var(--surface-2);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 0.5rem 1rem;
    color: var(--text-dim);
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.8rem;
    cursor: pointer;
    transition: all 0.2s ease;
  }
  
  .preset-btn:hover {
    border-color: var(--accent);
    color: var(--accent);
    background: var(--accent-soft);
  }
  
  .preset-btn.active {
    border-color: var(--accent);
    color: var(--accent);
    background: var(--accent-soft);
  }
  
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 1rem;
  }
  
  .delay-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 1.5rem;
    cursor: pointer;
    transition: all 0.25s ease;
    position: relative;
    overflow: hidden;
  }
  
  .delay-card::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at 50% 0%, var(--accent-soft) 0%, transparent 70%);
    opacity: 0;
    transition: opacity 0.25s ease;
  }
  
  .delay-card:hover {
    border-color: rgba(255, 107, 53, 0.3);
    transform: translateY(-2px);
  }
  
  .delay-card:hover::before {
    opacity: 1;
  }
  
  .delay-card.playing {
    border-color: var(--accent);
    box-shadow: 0 0 30px var(--accent-glow);
  }
  
  .delay-card.playing::before {
    opacity: 1;
  }
  
  .card-content {
    position: relative;
    z-index: 1;
  }
  
  .card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
  }
  
  .card-title {
    font-size: 0.8rem;
    color: var(--text-dim);
    text-transform: uppercase;
    letter-spacing: 0.1em;
  }
  
  .play-btn {
    width: 28px;
    height: 28px;
    background: var(--surface-2);
    border: 1px solid var(--border);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.2s ease;
    color: var(--text-dim);
  }
  
  .play-btn:hover {
    border-color: var(--accent);
    color: var(--accent);
  }
  
  .delay-card.playing .play-btn {
    background: var(--accent);
    border-color: var(--accent);
    color: var(--bg);
  }
  
  .card-value {
    font-family: 'JetBrains Mono', monospace;
    font-size: 1.8rem;
    color: var(--text);
    line-height: 1;
    margin-bottom: 0.25rem;
  }
  
  .card-unit {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.75rem;
    color: var(--text-dim);
  }
  
  .pulse-dot {
    position: absolute;
    top: 1rem;
    right: 1rem;
    width: 6px;
    height: 6px;
    background: var(--accent);
    border-radius: 50%;
    opacity: 0;
  }
  
  .delay-card.playing .pulse-dot {
    animation: pulse var(--pulse-duration) infinite;
  }
  
  @keyframes pulse {
    0%, 100% { opacity: 0; transform: scale(1); }
    50% { opacity: 1; transform: scale(1.5); }
  }
  
  .section-title {
    font-size: 0.8rem;
    color: var(--text-dim);
    text-transform: uppercase;
    letter-spacing: 0.15em;
    margin-bottom: 1rem;
    padding-left: 0.25rem;
  }
  
  .info-bar {
    display: flex;
    justify-content: center;
    gap: 2rem;
    margin-top: 2rem;
    padding: 1rem;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
  }
  
  .info-item {
    text-align: center;
  }
  
  .info-item .label {
    font-size: 0.7rem;
    color: var(--text-dim);
    text-transform: uppercase;
    letter-spacing: 0.1em;
    margin-bottom: 0.25rem;
  }
  
  .info-item .value {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.9rem;
    color: var(--text);
  }
  
  @media (max-width: 640px) {
    body { padding: 1rem; }
    header h1 { font-size: 1.8rem; }
    .bpm-value { font-size: 3.5rem; }
    .bpm-section { padding: 1.5rem; }
    .grid { grid-template-columns: repeat(2, 1fr); gap: 0.75rem; }
    .delay-card { padding: 1.25rem; }
    .card-value { font-size: 1.4rem; }
    .bpm-controls { flex-direction: column; }
    .info-bar { flex-direction: column; gap: 1rem; }
  }
</style>
</head>
<body>
<div class="container">
  <header>
    <h1>Delay Calculator</h1>
    <p>Рассчитай идеальную задержку для ревербератора</p>
  </header>
  
  <div class="bpm-section">
    <div class="bpm-display">
      <div class="bpm-value" id="bpmDisplay">120</div>
      <div class="bpm-label">BPM</div>
    </div>
    
    <div class="bpm-controls">
      <div class="slider-wrapper">
        <input type="range" id="bpmSlider" min="40" max="220" value="120" step="1">
      </div>
      <input type="number" class="bpm-input" id="bpmInput" min="40" max="220" value="120">
    </div>
    
    <div class="presets" id="presets">
      <button class="preset-btn" data-bpm="60">60</button>
      <button class="preset-btn" data-bpm="80">80</button>
      <button class="preset-btn" data-bpm="90">90</button>
      <button class="preset-btn" data-bpm="100">100</button>
      <button class="preset-btn active" data-bpm="120">120</button>
      <button class="preset-btn" data-bpm="128">128</button>
      <button class="preset-btn" data-bpm="140">140</button>
      <button class="preset-btn" data-bpm="150">150</button>
      <button class="preset-btn" data-bpm="174">174</button>
    </div>
  </div>
  
  <div class="section-title">Основные длительности</div>
  <div class="grid" id="mainGrid"></div>
  
  <div class="section-title" style="margin-top: 2rem;">Триольные длительности</div>
  <div class="grid" id="tripletGrid"></div>
  
  <div class="section-title" style="margin-top: 2rem;">Пунктирные длительности</div>
  <div class="grid" id="dottedGrid"></div>
  
  <div class="info-bar">
    <div class="info-item">
      <div class="label">1 такт</div>
      <div class="value" id="barValue">2000.00 ms</div>
    </div>
    <div class="info-item">
      <div class="label">1 доля</div>
      <div class="value" id="beatValue">500.00 ms</div>
    </div>
    <div class="info-item">
      <div class="label">Hz</div>
      <div class="value" id="hzValue">2.00 Hz</div>
    </div>
  </div>
</div>

<script>
  const delays = {
    main: [
      { name: '1/1', label: 'Whole', multiplier: 4 },
      { name: '1/2', label: 'Half', multiplier: 2 },
      { name: '1/4', label: 'Quarter', multiplier: 1 },
      { name: '1/8', label: 'Eighth', multiplier: 0.5 },
      { name: '1/16', label: 'Sixteenth', multiplier: 0.25 },
      { name: '1/32', label: 'Thirty-second', multiplier: 0.125 },
    ],
    triplet: [
      { name: '1/4T', label: 'Quarter Triplet', multiplier: 2/3 },
      { name: '1/8T', label: 'Eighth Triplet', multiplier: 1/3 },
      { name: '1/16T', label: 'Sixteenth Triplet', multiplier: 1/6 },
    ],
    dotted: [
      { name: '1/4.', label: 'Dotted Quarter', multiplier: 1.5 },
      { name: '1/8.', label: 'Dotted Eighth', multiplier: 0.75 },
      { name: '1/16.', label: 'Dotted Sixteenth', multiplier: 0.375 },
    ]
  };
  
  let currentBpm = 120;
  let audioCtx = null;
  let activeTimeouts = [];
  
  function getAudioContext() {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    return audioCtx;
  }
  
  function playClick() {
    const ctx = getAudioContext();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.frequency.value = 1000;
    osc.type = 'sine';
    gain.gain.setValueAtTime(0.3, ctx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.05);
    osc.start(ctx.currentTime);
    osc.stop(ctx.currentTime + 0.05);
  }
  
  function calcDelay(bpm, multiplier) {
    const beatMs = 60000 / bpm;
    return beatMs * multiplier;
  }
  
  function createCard(delay, gridId) {
    const ms = calcDelay(currentBpm, delay.multiplier);
    const card = document.createElement('div');
    card.className = 'delay-card';
    card.dataset.multiplier = delay.multiplier;
    card.dataset.name = delay.name;
    card.innerHTML = `
      <div class="pulse-dot" style="--pulse-duration: ${ms}ms"></div>
      <div class="card-content">
        <div class="card-header">
          <span class="card-title">${delay.name}</span>
          <button class="play-btn" aria-label="Play">
            <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
              <path d="M3 2L10 6L3 10V2Z" fill="currentColor"/>
            </svg>
          </button>
        </div>
        <div class="card-value">${ms.toFixed(2)}</div>
        <div class="card-unit">ms · ${delay.label}</div>
      </div>
    `;
    
    const playBtn = card.querySelector('.play-btn');
    playBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      togglePlay(card, ms);
    });
    
    card.addEventListener('click', () => togglePlay(card, ms));
    
    document.getElementById(gridId).appendChild(card);
    return card;
  }
  
  function togglePlay(card, ms) {
    // Stop all other playing cards
    document.querySelectorAll('.delay-card.playing').forEach(c => {
      if (c !== card) stopPlay(c);
    });
    
    if (card.classList.contains('playing')) {
      stopPlay(card);
    } else {
      startPlay(card, ms);
    }
  }
  
  function startPlay(card, ms) {
    card.classList.add('playing');
    playClick();
    
    const interval = setInterval(() => {
      if (!card.classList.contains('playing')) {
        clearInterval(interval);
        return;
      }
      playClick();
    }, ms);
    
    card._interval = interval;
  }
  
  function stopPlay(card) {
    card.classList.remove('playing');
    if (card._interval) {
      clearInterval(card._interval);
      card._interval = null;
    }
  }
  
  function updateAll() {
    const beatMs = 60000 / currentBpm;
    const barMs = beatMs * 4;
    
    document.getElementById('bpmDisplay').textContent = currentBpm;
    document.getElementById('beatValue').textContent = beatMs.toFixed(2) + ' ms';
    document.getElementById('barValue').textContent = barMs.toFixed(2) + ' ms';
    document.getElementById('hzValue').textContent = (1000 / beatMs).toFixed(2) + ' Hz';
    
    document.querySelectorAll('.delay-card').forEach(card => {
      const multiplier = parseFloat(card.dataset.multiplier);
      const ms = calcDelay(currentBpm, multiplier);
      card.querySelector('.card-value').textContent = ms.toFixed(2);
      card.querySelector('.pulse-dot').style.setProperty('--pulse-duration', ms + 'ms');
    });
  }
  
  function setBpm(bpm) {
    bpm = Math.max(40, Math.min(220, Math.round(bpm)));
    currentBpm = bpm;
    document.getElementById('bpmSlider').value = bpm;
    document.getElementById('bpmInput').value = bpm;
    
    document.querySelectorAll('.preset-btn').forEach(btn => {
      btn.classList.toggle('active', parseInt(btn.dataset.bpm) === bpm);
    });
    
    updateAll();
  }
  
  // Init grids
  delays.main.forEach(d => createCard(d, 'mainGrid'));
  delays.triplet.forEach(d => createCard(d, 'tripletGrid'));
  delays.dotted.forEach(d => createCard(d, 'dottedGrid'));
  
  // Events
  document.getElementById('bpmSlider').addEventListener('input', (e) => setBpm(e.target.value));
  document.getElementById('bpmInput').addEventListener('input', (e) => {
    const val = parseInt(e.target.value);
    if (!isNaN(val)) setBpm(val);
  });
  
  document.getElementById('presets').addEventListener('click', (e) => {
    const btn = e.target.closest('.preset-btn');
    if (btn) setBpm(parseInt(btn.dataset.bpm));
  });
  
  // Keyboard
  document.addEventListener('keydown', (e) => {
    if (document.activeElement === document.getElementById('bpmInput')) return;
    if (e.key === 'ArrowUp') setBpm(currentBpm + 1);
    if (e.key === 'ArrowDown') setBpm(currentBpm - 1);
  });
  
  updateAll();
</script>
</body>
</html>
