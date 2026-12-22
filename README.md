<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 320" width="100%" role="img" aria-label="Mohit Nandanwar · Web Developer">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#090D16" />
      <stop offset="50%" stop-color="#0F172A" />
      <stop offset="100%" stop-color="#090D16" />
    </linearGradient>

    <linearGradient id="accentGrad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#38BDF8">
        <animate attributeName="stop-color" values="#38BDF8;#818CF8;#F472B6;#38BDF8" dur="6s" repeatCount="indefinite" />
      </stop>
      <stop offset="100%" stop-color="#818CF8">
        <animate attributeName="stop-color" values="#818CF8;#F472B6;#38BDF8;#818CF8" dur="6s" repeatCount="indefinite" />
      </stop>
    </linearGradient>

    <filter id="glow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="8" result="blur" />
      <feComposite in="SourceGraphic" in2="blur" operator="over" />
    </filter>
  </defs>

  <style>
    .title { font: 800 52px 'Segoe UI', system-ui, -apple-system, sans-serif; fill: #F8FAFC; letter-spacing: -1px; }
    .subtitle { font: 600 22px 'JetBrains Mono', 'Fira Code', monospace; fill: #38BDF8; }
    .meta { font: 500 17px 'Segoe UI', system-ui, sans-serif; fill: #94A3B8; }
    .tag { font: 600 14px 'JetBrains Mono', monospace; fill: #E2E8F0; }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); opacity: 0.5; }
      50% { transform: translateY(-12px); opacity: 0.9; }
    }
    @keyframes blink {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }
    @keyframes scanline {
      0% { transform: translateX(-1200px); }
      100% { transform: translateX(1200px); }
    }
    @keyframes pulseRing {
      0%, 100% { transform: scale(1); opacity: 0.35; }
      50% { transform: scale(1.08); opacity: 0.7; }
    }

    .orb-1 { animation: floatSlow 5s ease-in-out infinite; }
    .orb-2 { animation: floatSlow 7s ease-in-out infinite 1.2s; }
    .orb-3 { animation: floatSlow 6s ease-in-out infinite 2.4s; }
    .cursor { animation: blink 1s step-end infinite; }
    .beam { animation: scanline 4.5s linear infinite; }
    .ring { transform-origin: 1030px 160px; animation: pulseRing 4s ease-in-out infinite; }
  </style>

  <!-- Card Background -->
  <rect width="1200" height="320" rx="20" fill="url(#bgGrad)" />

  <!-- Subtle Grid -->
  <g stroke="#1E293B" stroke-width="1" opacity="0.45">
    <path d="M0 80 H1200 M0 160 H1200 M0 240 H1200" />
    <path d="M200 0 V320 M400 0 V320 M600 0 V320 M800 0 V320 M1000 0 V320" />
  </g>

  <!-- Animated Top Accent Line -->
  <rect x="0" y="0" width="1200" height="4" rx="2" fill="url(#accentGrad)" />
  <rect class="beam" x="0" y="0" width="240" height="4" fill="#FFFFFF" opacity="0.6" filter="url(#glow)" />

  <!-- Floating Particles -->
  <circle class="orb-1" cx="920" cy="70" r="5" fill="#38BDF8" />
  <circle class="orb-2" cx="1100" cy="95" r="7" fill="#818CF8" />
  <circle class="orb-3" cx="960" cy="250" r="4" fill="#F472B6" />

  <!-- Right-side Animated Orbital Badge -->
  <g class="ring">
    <circle cx="1030" cy="160" r="76" fill="none" stroke="url(#accentGrad)" stroke-width="2" stroke-dasharray="10 6" />
    <circle cx="1030" cy="160" r="54" fill="#0F172A" stroke="#334155" stroke-width="1.5" />
    <text x="1030" y="155" text-anchor="middle" class="subtitle" font-size="18">&lt;MERN/&gt;</text>
    <text x="1030" y="180" text-anchor="middle" class="meta" font-size="13">FULL STACK</text>
  </g>

  <!-- Left Content -->
  <rect x="64" y="54" width="188" height="32" rx="16" fill="#0F172A" stroke="#38BDF8" stroke-width="1" />
  <circle cx="84" cy="70" r="5" fill="#10B981">
    <animate attributeName="opacity" values="1;0.3;1" dur="1.8s" repeatCount="indefinite" />
  </circle>
  <text x="98" y="75" class="tag">OPEN TO BUILD</text>

  <text x="64" y="148" class="title">Mohit Nandanwar</text>

  <text x="64" y="196" class="subtitle">&gt; Web Developer · MERN Stack</text>
  <rect class="cursor" x="458" y="177" width="12" height="22" rx="2" fill="#38BDF8" />

  <text x="64" y="248" class="meta">👨‍💻 IT Student  |  Developer  |  Problem Solver  ·  📍 Nagpur, India</text>

  <!-- Border -->
  <rect x="1" y="1" width="1198" height="318" rx="19" fill="none" stroke="#1E293B" stroke-width="2" />
</svg>
