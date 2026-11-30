<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AshishGangwar-123 — Interactive Floating UI</title>
  <style>
    :root {
      --bg-dark: #070913;
      --bg-card: rgba(17, 24, 39, 0.62);
      --border-glass: rgba(255, 255, 255, 0.1);
      --text-main: #f3f4f6;
      --text-muted: #9ca3af;
      --accent-1: #6366f1;
      --accent-2: #06b6d4;
      --accent-3: #a855f7;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Inter", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      min-height: 100vh;
      background-color: var(--bg-dark);
      color: var(--text-main);
      overflow: hidden;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Ambient Cursor Spotlight */
    .cursor-glow {
      position: fixed;
      width: 520px;
      height: 520px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(99, 102, 241, 0.18), rgba(6, 182, 212, 0.06) 45%, transparent 70%);
      pointer-events: none;
      transform: translate(-50%, -50%);
      z-index: 1;
      transition: opacity 0.3s ease;
    }

    /* Floating Background Layer */
    .floating-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .float-item {
      position: absolute;
      will-change: transform;
      transition: transform 0.18s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .orb {
      border-radius: 50%;
      filter: blur(2px);
    }

    .orb-1 {
      width: 140px;
      height: 140px;
      top: 12%;
      left: 10%;
      background: linear-gradient(135deg, rgba(99, 102, 241, 0.35), rgba(168, 85, 247, 0.12));
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .orb-2 {
      width: 90px;
      height: 90px;
      bottom: 16%;
      right: 12%;
      background: linear-gradient(135deg, rgba(6, 182, 212, 0.35), rgba(99, 102, 241, 0.1));
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .shape-ring {
      width: 110px;
      height: 110px;
      top: 18%;
      right: 18%;
      border-radius: 28px;
      border: 1.5px solid rgba(168, 85, 247, 0.35);
      background: rgba(168, 85, 247, 0.04);
    }

    .shape-pill {
      padding: 10px 16px;
      border-radius: 999px;
      background: rgba(17, 24, 39, 0.72);
      border: 1px solid rgba(255, 255, 255, 0.1);
      color: #cbd5e1;
      font-size: 0.78rem;
      letter-spacing: 0.02em;
      backdrop-filter: blur(10px);
    }

    .pill-1 {
      bottom: 22%;
      left: 14%;
    }

    .pill-2 {
      top: 68%;
      right: 26%;
    }

    /* Idle gentle bobbing inside inner wrapper so mouse parallax stays smooth */
    .bob-slow {
      animation: bobSlow 6s ease-in-out infinite;
    }

    .bob-fast {
      animation: bobFast 4.5s ease-in-out infinite;
    }

    @keyframes bobSlow {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-14px) rotate(4deg); }
    }

    @keyframes bobFast {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(12px) rotate(-5deg); }
    }

    /* Main Glass UI Card */
    .container {
      position: relative;
      z-index: 2;
      width: min(92vw, 760px);
      padding: 40px 36px;
      border-radius: 24px;
      background: var(--bg-card);
      border: 1px solid var(--border-glass);
      backdrop-filter: blur(20px);
      box-shadow: 0 24px 80px rgba(0, 0, 0, 0.55);
      transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.8rem;
      color: #a5f3fc;
      background: rgba(6, 182, 212, 0.12);
      border: 1px solid rgba(6, 182, 212, 0.25);
      margin-bottom: 18px;
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #22d3ee;
      box-shadow: 0 0 10px #22d3ee;
    }

    h1 {
      font-size: clamp(1.9rem, 4vw, 2.8rem);
      line-height: 1.15;
      font-weight: 700;
      margin-bottom: 14px;
      background: linear-gradient(90deg, #ffffff, #c4b5fd, #67e8f9);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    p.subtitle {
      color: var(--text-muted);
      font-size: 1rem;
      line-height: 1.65;
      margin-bottom: 28px;
      max-width: 60ch;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 16px;
      margin-bottom: 28px;
    }

    .mini-card {
      padding: 18px;
      border-radius: 16px;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(255, 255, 255, 0.08);
      transition: transform 0.25s ease, border-color 0.25s ease, background 0.25s ease;
    }

    .mini-card:hover {
      transform: translateY(-4px);
      border-color: rgba(99, 102, 241, 0.45);
      background: rgba(255, 255, 255, 0.06);
    }

    .mini-card h3 {
      font-size: 0.95rem;
      margin-bottom: 6px;
      color: #f9fafb;
    }

    .mini-card span {
      font-size: 0.84rem;
      color: var(--text-muted);
      line-height: 1.45;
      display: block;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      align-items: center;
    }

    .btn-primary {
      padding: 12px 22px;
      border-radius: 12px;
      border: none;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.92rem;
      color: #fff;
      background: linear-gradient(135deg, var(--accent-1), var(--accent-3));
      box-shadow: 0 10px 25px rgba(99, 102, 241, 0.35);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 14px 30px rgba(99, 102, 241, 0.5);
    }

    .btn-secondary {
      padding: 12px 20px;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.14);
      background: transparent;
      color: var(--text-main);
      font-size: 0.92rem;
      cursor: pointer;
      transition: background 0.2s ease, border-color 0.2s ease;
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.06);
      border-color: rgba(255, 255, 255, 0.28);
    }
  </style>
</head>
<body>
  <div class="cursor-glow" id="cursorGlow"></div>

  <div class="floating-layer" aria-hidden="true">
    <div class="float-item orb orb-1" data-speed="28">
      <div class="bob-slow" style="width:100%;height:100%;"></div>
    </div>
    <div class="float-item orb orb-2" data-speed="-34">
      <div class="bob-fast" style="width:100%;height:100%;"></div>
    </div>
    <div class="float-item shape-ring" data-speed="22">
      <div class="bob-fast" style="width:100%;height:100%;"></div>
    </div>
    <div class="float-item shape-pill pill-1" data-speed="-18">
      <div class="bob-slow">⚡ FastAPI & Python</div>
    </div>
    <div class="float-item shape-pill pill-2" data-speed="24">
      <div class="bob-fast">✦ Interactive UI</div>
    </div>
  </div>

  <main class="container" id="tiltCard">
    <div class="badge">
      <span class="dot"></span>
      Mouse-Reactive Floating UI
    </div>

    <h1>Modern UI with Smooth Mouse Floating Motion</h1>
    <p class="subtitle">
      Apna mouse cursor move karein—background elements aur floating badges depth ke hisaab se smooth parallax motion ke saath move karte hain.
    </p>

    <div class="grid">
      <div class="mini-card">
        <h3>Depth Parallax</h3>
        <span>Har floating element ka apna <code>data-speed</code> hai jo realistic layers banata hai.</span>
      </div>
      <div class="mini-card">
        <h3>Glassmorphism</h3>
        <span>Semi-transparent dark card aur backdrop blur ke saath clean modern contrast.</span>
      </div>
      <div class="mini-card">
        <h3>Zero Dependencies</h3>
        <span>Pure HTML, CSS aur vanilla JavaScript—kisi external library ki zaroorat nahi.</span>
      </div>
    </div>

    <div class="actions">
      <button class="btn-primary" id="toggleMotionBtn">Pause Parallax</button>
      <button class="btn-secondary" id="resetCenterBtn">Reset Position</button>
    </div>
  </main>

  <script>
    const floatItems = document.querySelectorAll(".float-item");
    const cursorGlow = document.getElementById("cursorGlow");
    const tiltCard = document.getElementById("tiltCard");
    const toggleMotionBtn = document.getElementById("toggleMotionBtn");
    const resetCenterBtn = document.getElementById("resetCenterBtn");

    let parallaxEnabled = true;
    let targetX = 0;
    let targetY = 0;
    let currentX = 0;
    let currentY = 0;

    window.addEventListener("mousemove", (e) => {
      cursorGlow.style.left = `${e.clientX}px`;
      cursorGlow.style.top = `${e.clientY}px`;

      if (!parallaxEnabled) return;

      const nx = (e.clientX / window.innerWidth - 0.5) * 2;
      const ny = (e.clientY / window.innerHeight - 0.5) * 2;
      targetX = nx;
      targetY = ny;
    });

    function animate() {
      currentX += (targetX - currentX) * 0.08;
      currentY += (targetY - currentY) * 0.08;

      floatItems.forEach((el) => {
        const speed = parseFloat(el.dataset.speed || "20");
        const moveX = -currentX * speed;
        const moveY = -currentY * speed;
        el.style.transform = `translate3d(${moveX}px, ${moveY}px, 0)`;
      });

      if (tiltCard && parallaxEnabled) {
        const rotateY = currentX * 4;
        const rotateX = -currentY * 4;
        tiltCard.style.transform = `perspective(1000px) rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
      }

      requestAnimationFrame(animate);
    }

    toggleMotionBtn.addEventListener("click", () => {
      parallaxEnabled = !parallaxEnabled;
      toggleMotionBtn.textContent = parallaxEnabled ? "Pause Parallax" : "Resume Parallax";
      if (!parallaxEnabled) {
        targetX = 0;
        targetY = 0;
        tiltCard.style.transform = "perspective(1000px) rotateX(0deg) rotateY(0deg)";
      }
    });

    resetCenterBtn.addEventListener("click", () => {
      targetX = 0;
      targetY = 0;
      tiltCard.style.transform = "perspective(1000px) rotateX(0deg) rotateY(0deg)";
    });

    animate();
  </script>
</body>
</html>
