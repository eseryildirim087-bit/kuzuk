<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Kuzuma</title>
<style>
  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    -webkit-tap-highlight-color: transparent;
  }

  html, body {
    width: 100%;
    height: 100%;
    background: #020102;
    overflow: hidden;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    color: #fff;
  }

  /* Açılış ekranı */
  #intro {
    position: fixed;
    inset: 0;
    background: #020102;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    z-index: 20;
    transition: opacity 1s ease, visibility 1s ease;
  }

  #intro.hidden {
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
  }

  .open-btn {
    position: relative;
    padding: 18px 46px;
    font-size: 20px;
    font-weight: 800;
    letter-spacing: 5px;
    color: #ffe9ec;
    background: linear-gradient(135deg, #4b0014, #800020, #3a000f);
    border: 1.5px solid rgba(255, 160, 180, 0.55);
    border-radius: 999px;
    cursor: pointer;
    box-shadow:
      0 0 25px rgba(160, 10, 45, 0.65),
      0 0 60px rgba(128, 0, 32, 0.35),
      inset 0 0 18px rgba(255, 120, 150, 0.2);
    animation: pulseBtn 2s infinite ease-in-out;
    transition: transform 0.2s ease;
  }

  .open-btn:active {
    transform: scale(0.94);
  }

  .hint {
    margin-top: 18px;
    font-size: 13px;
    letter-spacing: 2px;
    color: rgba(255, 190, 205, 0.55);
    text-transform: uppercase;
  }

  @keyframes pulseBtn {
    0%, 100% {
      transform: scale(1);
      box-shadow: 0 0 22px rgba(160, 10, 45, 0.55), 0 0 50px rgba(128, 0, 32, 0.3);
    }
    50% {
      transform: scale(1.06);
      box-shadow: 0 0 38px rgba(220, 30, 75, 0.85), 0 0 85px rgba(150, 10, 45, 0.5);
    }
  }

  /* Ana sahne */
  #scene {
    position: fixed;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 1.2s ease;
    background: radial-gradient(circle at 50% 48%, rgba(95, 5, 28, 0.32) 0%, #020102 68%);
  }

  #scene.active {
    opacity: 1;
  }

  canvas#fx {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 2;
  }

  /* Şeritli parlayan ışıklar */
  .ribbons {
    position: fixed;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
    z-index: 3;
  }

  .ribbon {
    position: absolute;
    left: -30%;
    width: 160%;
    height: 2px;
    background: linear-gradient(
      90deg,
      transparent 0%,
      rgba(255, 120, 150, 0.1) 20%,
      rgba(255, 210, 220, 0.95) 50%,
      rgba(255, 120, 150, 0.1) 80%,
      transparent 100%
    );
    filter: drop-shadow(0 0 10px rgba(255, 60, 105, 0.9)) drop-shadow(0 0 22px rgba(180, 0, 45, 0.8));
    opacity: 0;
    transform-origin: center;
  }

  #scene.active .ribbon {
    animation: sweep 5.5s infinite ease-in-out;
  }

  .ribbon.r1 { top: 22%; transform: rotate(-14deg); animation-delay: 0.4s; height: 2.5px; }
  .ribbon.r2 { top: 48%; transform: rotate(12deg); animation-delay: 1.8s; height: 2px; }
  .ribbon.r3 { top: 74%; transform: rotate(-10deg); animation-delay: 3.1s; height: 2.5px; }

  @keyframes sweep {
    0% { opacity: 0; transform: translateX(-35%) rotate(var(--rot, -12deg)); }
    25% { opacity: 0.95; }
    65% { opacity: 0.65; }
    100% { opacity: 0; transform: translateX(35%) rotate(var(--rot, -12deg)); }
  }

  /* Kalp şeklinde güller + Etiket */
  .center-wrap {
    position: relative;
    width: min(92vw, 430px);
    height: min(92vw, 430px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 5;
  }

  .roses-ring {
    position: absolute;
    inset: 0;
  }

  .rose {
    position: absolute;
    left: 50%;
    top: 50%;
    width: var(--size, 44px);
    height: var(--size, 44px);
    transform: translate(-50%, -50%) scale(0);
    opacity: 0;
    filter: drop-shadow(0 0 12px rgba(185, 10, 52, 0.9)) drop-shadow(0 0 26px rgba(120, 0, 30, 0.75));
    transition: transform 0.9s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.9s ease;
  }

  #scene.active .rose.show {
    opacity: 1;
    transform: translate(-50%, -50%) scale(1) rotate(var(--rot, 0deg));
    animation: roseGlow 3.2s infinite ease-in-out;
    animation-delay: var(--glowDelay, 0s);
  }

  @keyframes roseGlow {
    0%, 100% {
      filter: drop-shadow(0 0 10px rgba(185, 10, 52, 0.85)) drop-shadow(0 0 22px rgba(110, 0, 28, 0.65));
    }
    50% {
      filter: drop-shadow(0 0 18px rgba(255, 55, 105, 1)) drop-shadow(0 0 38px rgba(175, 0, 48, 0.9));
    }
  }

  /* KUZUMA etiketi */
  .tag {
    position: relative;
    z-index: 10;
    padding: 16px 34px;
    border-radius: 16px;
    background: linear-gradient(145deg, rgba(40, 2, 12, 0.88), rgba(18, 1, 6, 0.92));
    border: 1.5px solid rgba(255, 170, 190, 0.65);
    box-shadow:
      0 0 30px rgba(180, 10, 50, 0.75),
      0 0 70px rgba(110, 0, 28, 0.55),
      inset 0 0 20px rgba(255, 120, 150, 0.16);
    text-align: center;
    opacity: 0;
    transform: scale(0.75) translateY(12px);
    transition: opacity 1s ease 1.1s, transform 1s cubic-bezier(0.22, 1, 0.36, 1) 1.1s;
    overflow: hidden;
  }

  #scene.active .tag {
    opacity: 1;
    transform: scale(1) translateY(0);
  }

  .tag::after {
    content: "";
    position: absolute;
    top: 0;
    left: -120%;
    width: 75%;
    height: 100%;
    background: linear-gradient(
      115deg,
      transparent 0%,
      rgba(255, 220, 230, 0.38) 50%,
      transparent 100%
    );
    animation: shineTag 3.8s infinite ease-in-out 2s;
  }

  @keyframes shineTag {
    0% { left: -120%; }
    45%, 100% { left: 160%; }
  }

  .tag-text {
    font-size: clamp(32px, 9vw, 52px);
    font-weight: 900;
    letter-spacing: 6px;
    color: #fff2f4;
    text-shadow:
      0 0 12px rgba(255, 90, 130, 0.9),
      0 0 28px rgba(190, 10, 55, 0.85),
      0 2px 4px rgba(0, 0, 0, 0.8);
    line-height: 1;
  }

  /* Alt kısa mesaj */
  .subtitle {
    position: fixed;
    bottom: 9vh;
    left: 0;
    right: 0;
    text-align: center;
    font-size: 16px;
    letter-spacing: 2px;
    color: rgba(255, 210, 220, 0.82);
    text-shadow: 0 0 12px rgba(180, 10, 50, 0.7);
    z-index: 6;
    opacity: 0;
    transform: translateY(10px);
    transition: opacity 1.2s ease 1.8s, transform 1.2s ease 1.8s;
  }

  #scene.active .subtitle {
    opacity: 1;
    transform: translateY(0);
  }
</style>
</head>
<body>

  <!-- Açılış -->
  <div id="intro">
    <button class="open-btn" id="openBtn">DOKUN</button>
    <div class="hint">Sana küçük bir sürpriz</div>
  </div>

  <!-- Ana Sahne -->
  <div id="scene">
    <canvas id="fx"></canvas>

    <div class="ribbons">
      <div class="ribbon r1" style="--rot:-14deg;"></div>
      <div class="ribbon r2" style="--rot:12deg;"></div>
      <div class="ribbon r3" style="--rot:-10deg;"></div>
    </div>

    <div class="center-wrap">
      <div class="roses-ring" id="rosesRing"></div>
      <div class="tag">
        <div class="tag-text">KUZUMA</div>
      </div>
    </div>

    <div class="subtitle">İyi ki varsın ♥</div>
  </div>

<script>
  const intro = document.getElementById('intro');
  const openBtn = document.getElementById('openBtn');
  const scene = document.getElementById('scene');
  const rosesRing = document.getElementById('rosesRing');
  const canvas = document.getElementById('fx');
  const ctx = canvas.getContext('2d');

  let W, H;
  function resize() {
    W = canvas.width = window.innerWidth;
    H = canvas.height = window.innerHeight;
  }
  window.addEventListener('resize', resize);
  resize();

  // Bordo gül SVG'si
  function createRoseSVG() {
    return `
      <svg viewBox="0 0 100 100" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <radialGradient id="rg" cx="45%" cy="40%" r="60%">
            <stop offset="0%" stop-color="#c41e42"/>
            <stop offset="45%" stop-color="#7a001e"/>
            <stop offset="85%" stop-color="#3f000f"/>
            <stop offset="100%" stop-color="#220008"/>
          </radialGradient>
        </defs>
        <circle cx="50" cy="50" r="44" fill="url(#rg)"/>
        <path d="M50 18 C68 18 82 32 78 52 C74 70 54 82 34 74 C18 67 14 44 26 30 C35 20 45 18 50 18 Z"
              fill="#6a001b" opacity="0.88"/>
        <path d="M50 26 C64 26 72 38 68 52 C64 65 48 72 36 64 C26 57 26 39 36 31 C42 27 46 26 50 26 Z"
              fill="#8f0026" opacity="0.92"/>
        <path d="M50 35 C59 35 64 43 60 52 C56 60 45 62 39 55 C34 49 36 39 44 36 Z"
              fill="#b01438"/>
        <path d="M47 44 C53 41 58 47 54 53 C50 57 43 54 45 48 Z"
              fill="#e03a5e" opacity="0.85"/>
        <circle cx="49" cy="49" r="3.5" fill="#ff7597" opacity="0.65"/>
      </svg>
    `;
  }

  // Kalp şeklinde bordo gülleri diz
  function buildHeartRoses() {
    rosesRing.innerHTML = '';
    const count = 26;
    const scale = Math.min(window.innerWidth, 430) * 0.025;

    for (let i = 0; i < count; i++) {
      const t = (Math.PI * 2 * i) / count;
      const x = 16 * Math.pow(Math.sin(t), 3);
      const y = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));

      const el = document.createElement('div');
      el.className = 'rose';
      el.innerHTML = createRoseSVG();

      const size = 40 + (i % 3) * 7;
      el.style.setProperty('--size', `${size}px`);
      el.style.setProperty('--rot', `${(Math.random() * 40 - 20).toFixed(1)}deg`);
      el.style.setProperty('--glowDelay', `${(i * 0.14).toFixed(2)}s`);
      el.style.left = `calc(50% + ${x * scale}px)`;
      el.style.top = `calc(48% + ${y * scale}px)`;

      rosesRing.appendChild(el);
    }
  }

  // Dökülen bordo gül yaprakları ve parıltılar
  const petals = [];
  const sparkles = [];

  function spawnPetal(randomY = false) {
    return {
      x: Math.random() * W,
      y: randomY ? Math.random() * H : -20 - Math.random() * 60,
      size: 7 + Math.random() * 11,
      speedY: 0.7 + Math.random() * 1.4,
      speedX: (Math.random() - 0.5) * 0.8,
      sway: Math.random() * Math.PI * 2,
      swaySpeed: 0.015 + Math.random() * 0.02,
      rot: Math.random() * Math.PI * 2,
      rotSpeed: (Math.random() - 0.5) * 0.03,
      alpha: 0.55 + Math.random() * 0.4,
      color: ['#6b001a', '#8c0024', '#4d0013', '#a60d34'][Math.floor(Math.random() * 4)]
    };
  }

  function spawnSparkle() {
    return {
      x: Math.random() * W,
      y: Math.random() * H,
      r: 0.8 + Math.random() * 2,
      alpha: Math.random(),
      da: 0.01 + Math.random() * 0.025
    };
  }

  for (let i = 0; i < 34; i++) petals.push(spawnPetal(true));
  for (let i = 0; i < 55; i++) sparkles.push(spawnSparkle());

  let animating = false;
  function animate() {
    if (!animating) return;
    ctx.clearRect(0, 0, W, H);

    // Parıltılar
    for (const s of sparkles) {
      s.alpha += s.da;
      if (s.alpha >= 1 || s.alpha <= 0.05) s.da *= -1;
      ctx.beginPath();
      ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
      ctx.fillStyle = `rgba(255, 195, 210, ${s.alpha})`;
      ctx.shadowBlur = 10;
      ctx.shadowColor = 'rgba(255, 80, 125, 0.9)';
      ctx.fill();
    }
    ctx.shadowBlur = 0;

    // Dökülen gül yaprakları
    for (let i = 0; i < petals.length; i++) {
      const p = petals[i];
      p.sway += p.swaySpeed;
      p.y += p.speedY;
      p.x += p.speedX + Math.sin(p.sway) * 0.7;
      p.rot += p.rotSpeed;

      if (p.y > H + 30) petals[i] = spawnPetal(false);

      ctx.save();
      ctx.translate(p.x, p.y);
      ctx.rotate(p.rot);
      ctx.globalAlpha = p.alpha;
      ctx.fillStyle = p.color;
      ctx.beginPath();
      ctx.moveTo(0, -p.size);
      ctx.bezierCurveTo(p.size, -p.size * 0.6, p.size * 0.85, p.size * 0.8, 0, p.size);
      ctx.bezierCurveTo(-p.size * 0.85, p.size * 0.8, -p.size, -p.size * 0.6, 0, -p.size);
      ctx.fill();
      ctx.restore();
    }

    requestAnimationFrame(animate);
  }

  // Aç / Dokun butonu
  openBtn.addEventListener('click', () => {
    intro.classList.add('hidden');
    buildHeartRoses();
    scene.classList.add('active');
    animating = true;
    animate();

    // Gülleri tek tek belirginleştir
    const roses = document.querySelectorAll('.rose');
    roses.forEach((r, idx) => {
      setTimeout(() => r.classList.add('show'), idx * 55);
    });
  });
</script>
</body>
</html>
