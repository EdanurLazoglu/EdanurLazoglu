<svg width="100%" viewBox="0 0 900 240" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bg2" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#ede9fe" />
      <stop offset="50%" stop-color="#f5e1ff" />
      <stop offset="100%" stop-color="#ffedd5" />
    </linearGradient>
    <radialGradient id="aur2a" cx="50%" cy="50%" r="50%">
      <stop offset="0%" stop-color="#c4b5fd" stop-opacity="0.65" />
      <stop offset="100%" stop-color="#c4b5fd" stop-opacity="0" />
    </radialGradient>
    <radialGradient id="aur2b" cx="50%" cy="50%" r="50%">
      <stop offset="0%" stop-color="#fdba74" stop-opacity="0.45" />
      <stop offset="100%" stop-color="#fdba74" stop-opacity="0" />
    </radialGradient>
    <clipPath id="clip2"><rect width="900" height="240" rx="18" /></clipPath>
    <style>
      .name-2 { font-family: "Palatino Linotype", "Book Antiqua", Georgia, serif; font-weight: 700; font-style: italic; font-size: 54px; fill: #3b2259; text-anchor: middle; letter-spacing: 0.4px; }
      .sub-2 { font-family: "Segoe UI", system-ui, -apple-system, sans-serif; font-size: 12.5px; font-weight: 600; fill: #6b468c; text-anchor: middle; letter-spacing: 3.2px; }
      @keyframes driftA2 { 0%, 100% { transform: translate(0, 0); } 50% { transform: translate(35px, -16px); } }
      @keyframes driftB2 { 0%, 100% { transform: translate(0, 0); } 50% { transform: translate(-30px, 18px); } }
      @keyframes cubeFloat { 0%, 100% { transform: translateY(0px); } 50% { transform: translateY(-10px); } }
      @keyframes spark2 { 0%, 100% { opacity: 0.25; transform: scale(0.75); } 50% { opacity: 1; transform: scale(1.2); } }
      .a2a { animation: driftA2 10s ease-in-out infinite; }
      .a2b { animation: driftB2 12s ease-in-out infinite; }
      .cb1 { animation: cubeFloat 4.6s ease-in-out infinite; }
      .cb2 { animation: cubeFloat 5.8s ease-in-out 0.9s infinite; }
      .cb3 { animation: cubeFloat 5.2s ease-in-out 1.6s infinite; }
      .sp2 { transform-origin: center; transform-box: fill-box; animation: spark2 3.2s ease-in-out infinite; }
      .sp2b { transform-origin: center; transform-box: fill-box; animation: spark2 3.8s ease-in-out 1.1s infinite; }
    </style>
  </defs>
  <g clip-path="url(#clip2)">
    <rect width="900" height="240" fill="url(#bg2)" />
    <ellipse class="a2a" cx="200" cy="80" rx="260" ry="150" fill="url(#aur2a)" />
    <ellipse class="a2b" cx="720" cy="160" rx="260" ry="150" fill="url(#aur2b)" />
    <!-- 3 Floating Isometric Wireframe Cubes -->
    <g class="cb1" transform="translate(112, 86)" stroke="#6d28d9" stroke-width="1.2" fill="#ffffff" fill-opacity="0.28" stroke-linejoin="round">
      <polygon points="0,-20 17,-10 17,10 0,20 -17,10 -17,-10" />
      <line x1="0" y1="0" x2="0" y2="20" /><line x1="0" y1="0" x2="17" y2="-10" /><line x1="0" y1="0" x2="-17" y2="-10" />
    </g>
    <g class="cb2" transform="translate(178, 168)" stroke="#9a3412" stroke-width="1" fill="#ffedd5" fill-opacity="0.35" stroke-linejoin="round" opacity="0.75">
      <polygon points="0,-13 11,-6.5 11,6.5 0,13 -11,6.5 -11,-6.5" />
      <line x1="0" y1="0" x2="0" y2="13" /><line x1="0" y1="0" x2="11" y2="-6.5" /><line x1="0" y1="0" x2="-11" y2="-6.5" />
    </g>
    <g class="cb3" transform="translate(784, 134)" stroke="#7c3aed" stroke-width="1.2" fill="#ffffff" fill-opacity="0.3" stroke-linejoin="round">
      <polygon points="0,-22 19,-11 19,11 0,22 -19,11 -19,-11" />
      <line x1="0" y1="0" x2="0" y2="22" /><line x1="0" y1="0" x2="19" y2="-11" /><line x1="0" y1="0" x2="-19" y2="-11" />
    </g>
    <!-- Twinkling Sparkles -->
    <path class="sp2" d="M 218 52 L 220 59 L 227 61 L 220 63 L 218 70 L 216 63 L 209 61 L 216 59 Z" fill="#a855f7" />
    <path class="sp2b" d="M 718 58 L 720 64 L 726 66 L 720 68 L 718 74 L 716 68 L 710 66 L 716 64 Z" fill="#fb923c" />
    <path class="sp2" d="M 832 62 L 833.5 66 L 837.5 67.5 L 833.5 69 L 832 73 L 830.5 69 L 826.5 67.5 L 830.5 66 Z" fill="#ffffff" />
    <circle class="sp2b" cx="76" cy="176" r="3.5" fill="#c084fc" opacity="0.7" />
    <circle class="sp2" cx="836" cy="184" r="3" fill="#fdba74" opacity="0.8" />
    <!-- Typography -->
    <text x="450" y="114" class="name-2">Edanur Lazoğlu</text>
    <text x="450" y="144" class="sub-2">KONYA TECHNICAL UNIVERSITY · AI &amp; ML</text>
  </g>
</svg>
