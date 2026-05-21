# jahwalab
jahwamade Landing Page
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>자화 - 스스로 피는 꽃</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+KR:wght@300;400;500;600;700&family=Noto+Sans+KR:wght@300;400;500&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #1a1a18;
    --cream: #f5f0e8;
    --sage: #4a5e47;
    --sage-light: #7a9477;
    --gold: #b8972a;
    --gold-light: #d4b860;
    --mist: #e8ede6;
    --warm-white: #faf8f3;
    --lavender-deep: #6b5b7b;
    --pine-deep: #2d4a3e;
    --amber: #c4823a;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--warm-white);
    color: var(--ink);
    font-family: 'Noto Sans KR', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
  }

  /* Grain overlay */
  body::before {
    content: '';
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.03'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: 0.4;
  }

  /* === HERO === */
  .hero {
    min-height: 100vh;
    background: var(--pine-deep);
    position: relative;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    padding: 80px 40px;
  }

  .hero-bg-pattern {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 60% 80% at 20% 50%, rgba(74,94,71,0.5) 0%, transparent 70%),
      radial-gradient(ellipse 50% 60% at 80% 30%, rgba(184,151,42,0.15) 0%, transparent 60%),
      radial-gradient(ellipse 40% 40% at 70% 80%, rgba(107,91,123,0.2) 0%, transparent 60%);
  }

  /* Botanical circles */
  .hero-circle {
    position: absolute;
    border-radius: 50%;
    border: 1px solid rgba(212,184,96,0.15);
    animation: slowRotate 30s linear infinite;
  }
  .hero-circle:nth-child(1) { width: 600px; height: 600px; top: 50%; left: 50%; transform: translate(-50%,-50%); }
  .hero-circle:nth-child(2) { width: 900px; height: 900px; top: 50%; left: 50%; transform: translate(-50%,-50%); animation-direction: reverse; animation-duration: 50s; }
  .hero-circle:nth-child(3) { width: 400px; height: 400px; top: 50%; left: 50%; transform: translate(-50%,-50%); animation-duration: 20s; }

  @keyframes slowRotate {
    from { transform: translate(-50%,-50%) rotate(0deg); }
    to { transform: translate(-50%,-50%) rotate(360deg); }
  }

  /* Floating petals */
  .petal {
    position: absolute;
    opacity: 0;
    animation: floatUp 8s ease-in infinite;
  }
  .petal::before {
    content: '';
    display: block;
    width: 8px;
    height: 14px;
    background: rgba(212,184,96,0.4);
    border-radius: 50% 0 50% 0;
    transform: rotate(45deg);
  }
  @keyframes floatUp {
    0% { transform: translateY(100px) rotate(0deg); opacity: 0; }
    20% { opacity: 1; }
    80% { opacity: 0.6; }
    100% { transform: translateY(-200px) rotate(180deg); opacity: 0; }
  }

  .hero-content {
    position: relative;
    z-index: 2;
    text-align: center;
    max-width: 800px;
  }

  .hero-label {
    font-family: 'Cormorant Garamond', serif;
    font-size: 13px;
    letter-spacing: 6px;
    color: var(--gold-light);
    text-transform: uppercase;
    margin-bottom: 24px;
    opacity: 0;
    animation: fadeInUp 1s ease 0.3s forwards;
  }

  .hero-title-kr {
    font-family: 'Noto Serif KR', serif;
    font-size: clamp(72px, 12vw, 120px);
    font-weight: 300;
    color: var(--cream);
    letter-spacing: 16px;
    line-height: 1;
    margin-bottom: 8px;
    opacity: 0;
    animation: fadeInUp 1s ease 0.5s forwards;
  }

  .hero-title-hanja {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(14px, 2vw, 18px);
    color: var(--gold-light);
    letter-spacing: 8px;
    margin-bottom: 32px;
    opacity: 0;
    animation: fadeInUp 1s ease 0.7s forwards;
  }

  .hero-divider {
    display: flex;
    align-items: center;
    gap: 20px;
    justify-content: center;
    margin-bottom: 32px;
    opacity: 0;
    animation: fadeInUp 1s ease 0.9s forwards;
  }
  .hero-divider-line {
    width: 60px;
    height: 1px;
    background: linear-gradient(to right, transparent, var(--gold-light));
  }
  .hero-divider-line:last-child {
    background: linear-gradient(to left, transparent, var(--gold-light));
  }
  .hero-divider-dot {
    width: 5px; height: 5px;
    border-radius: 50%;
    background: var(--gold-light);
  }

  .hero-subtitle {
    font-family: 'Noto Serif KR', serif;
    font-size: clamp(15px, 2.5vw, 19px);
    color: rgba(245,240,232,0.75);
    font-weight: 300;
    line-height: 1.9;
    letter-spacing: 1px;
    opacity: 0;
    animation: fadeInUp 1s ease 1.1s forwards;
  }

  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 12px;
    margin-top: 48px;
    padding: 14px 28px;
    border: 1px solid rgba(184,151,42,0.4);
    background: rgba(184,151,42,0.08);
    backdrop-filter: blur(10px);
    color: var(--gold-light);
    font-size: 12px;
    letter-spacing: 3px;
    opacity: 0;
    animation: fadeInUp 1s ease 1.3s forwards;
  }

  .badge-dot {
    width: 6px; height: 6px;
    background: var(--gold-light);
    border-radius: 50%;
    animation: pulse 2s ease infinite;
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1); opacity: 1; }
    50% { transform: scale(1.4); opacity: 0.6; }
  }

  .scroll-hint {
    position: absolute;
    bottom: 40px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    color: rgba(212,184,96,0.5);
    font-size: 10px;
    letter-spacing: 3px;
    opacity: 0;
    animation: fadeIn 1s ease 2s forwards;
  }
  .scroll-line {
    width: 1px; height: 50px;
    background: linear-gradient(to bottom, rgba(212,184,96,0.5), transparent);
    animation: scrollLine 2s ease infinite;
  }
  @keyframes scrollLine {
    0% { transform: scaleY(0); transform-origin: top; }
    50% { transform: scaleY(1); transform-origin: top; }
    51% { transform: scaleY(1); transform-origin: bottom; }
    100% { transform: scaleY(0); transform-origin: bottom; }
  }

  @keyframes fadeInUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  /* === PROBLEM SECTION === */
  .problem-section {
    background: var(--cream);
    padding: 120px 40px;
    position: relative;
    overflow: hidden;
  }

  .problem-section::before {
    content: '';
    position: absolute;
    top: -100px; right: -100px;
    width: 500px; height: 500px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(74,94,71,0.07) 0%, transparent 70%);
  }

  .section-eyebrow {
    font-family: 'Cormorant Garamond', serif;
    font-size: 12px;
    letter-spacing: 5px;
    color: var(--sage);
    text-transform: uppercase;
    margin-bottom: 16px;
  }

  .section-title {
    font-family: 'Noto Serif KR', serif;
    font-size: clamp(28px, 4vw, 44px);
    font-weight: 400;
    line-height: 1.5;
    margin-bottom: 24px;
  }

  .container {
    max-width: 1100px;
    margin: 0 auto;
  }

  .problem-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3px;
    margin-top: 60px;
  }

  .problem-card {
    background: var(--ink);
    padding: 50px 44px;
    position: relative;
    overflow: hidden;
    transition: transform 0.4s ease;
  }
  .problem-card:hover { transform: scale(1.01); z-index: 2; }

  .problem-card:nth-child(1) { background: #1a1a18; }
  .problem-card:nth-child(2) { background: #232320; }
  .problem-card:nth-child(3) { background: #1e2218; }
  .problem-card:nth-child(4) { background: #201a1a; }

  .problem-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 3px; height: 100%;
    background: var(--gold);
  }

  .problem-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 64px;
    font-weight: 300;
    color: rgba(184,151,42,0.15);
    line-height: 1;
    margin-bottom: 16px;
  }

  .problem-title {
    font-family: 'Noto Serif KR', serif;
    font-size: 20px;
    font-weight: 500;
    color: var(--cream);
    margin-bottom: 14px;
    letter-spacing: 1px;
  }

  .problem-desc {
    font-size: 14px;
    color: rgba(245,240,232,0.55);
    line-height: 2;
    letter-spacing: 0.5px;
  }

  /* === PHILOSOPHY === */
  .philosophy-section {
    background: var(--pine-deep);
    padding: 140px 40px;
    position: relative;
    overflow: hidden;
    text-align: center;
  }

  .philosophy-section::after {
    content: '';
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 50% 50%, rgba(74,94,71,0.4) 0%, transparent 60%);
    pointer-events: none;
  }

  .philosophy-quote {
    position: relative;
    z-index: 2;
    max-width: 780px;
    margin: 0 auto;
  }

  .quote-mark {
    font-family: 'Cormorant Garamond', serif;
    font-size: 120px;
    line-height: 0.5;
    color: rgba(184,151,42,0.2);
    display: block;
    margin-bottom: 40px;
  }

  .quote-text {
    font-family: 'Noto Serif KR', serif;
    font-size: clamp(20px, 3vw, 30px);
    font-weight: 300;
    color: var(--cream);
    line-height: 1.9;
    letter-spacing: 2px;
  }

  .quote-text em {
    color: var(--gold-light);
    font-style: normal;
    border-bottom: 1px solid rgba(184,151,42,0.4);
    padding-bottom: 2px;
  }

  .quote-attribution {
    font-family: 'Cormorant Garamond', serif;
    font-size: 15px;
    letter-spacing: 4px;
    color: rgba(212,184,96,0.5);
    margin-top: 48px;
  }

  /* Leaf SVG decorations */
  .leaf-left, .leaf-right {
    position: absolute;
    opacity: 0.08;
  }
  .leaf-left { bottom: 60px; left: 80px; transform: rotate(-20deg); }
  .leaf-right { top: 60px; right: 80px; transform: rotate(160deg); }

  /* === FOUNDERS === */
  .founders-section {
    background: var(--warm-white);
    padding: 120px 40px;
  }

  .founders-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    margin-top: 60px;
  }

  .founder-card {
    border: 1px solid rgba(74,94,71,0.15);
    padding: 50px 44px;
    position: relative;
    transition: border-color 0.3s ease, box-shadow 0.3s ease;
  }
  .founder-card:hover {
    border-color: rgba(184,151,42,0.4);
    box-shadow: 0 20px 60px rgba(45,74,62,0.08);
  }

  .founder-icon {
    width: 56px; height: 56px;
    border: 1px solid rgba(184,151,42,0.3);
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 28px;
    position: relative;
  }

  .founder-icon svg {
    width: 26px; height: 26px;
    stroke: var(--gold);
    fill: none;
    stroke-width: 1.5;
    stroke-linecap: round;
  }

  .founder-role {
    font-family: 'Cormorant Garamond', serif;
    font-size: 11px;
    letter-spacing: 5px;
    color: var(--gold);
    text-transform: uppercase;
    margin-bottom: 10px;
  }

  .founder-name {
    font-family: 'Noto Serif KR', serif;
    font-size: 22px;
    font-weight: 500;
    margin-bottom: 16px;
    color: var(--pine-deep);
  }

  .founder-desc {
    font-size: 14px;
    line-height: 2.1;
    color: rgba(26,26,24,0.65);
  }

  /* === PRODUCTS === */
  .products-section {
    background: var(--ink);
    padding: 140px 40px;
    position: relative;
    overflow: hidden;
  }

  .products-section .section-eyebrow { color: var(--gold-light); }
  .products-section .section-title { color: var(--cream); }

  .products-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3px;
    margin-top: 60px;
  }

  /* === PRODUCT CARD - AWAKENING === */
  .product-card-awakening {
    background: linear-gradient(145deg, #1e2d20 0%, #2d4a3e 50%, #1a3028 100%);
    padding: 64px 52px;
    position: relative;
    overflow: hidden;
    transition: transform 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  }

  .product-card-awakening:hover { transform: translateY(-4px); }

  .product-card-awakening::before {
    content: '';
    position: absolute;
    top: -100px; right: -100px;
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(122,148,119,0.12) 0%, transparent 70%);
    border-radius: 50%;
  }

  /* === PRODUCT CARD - CALMING === */
  .product-card-calming {
    background: linear-gradient(145deg, #22183a 0%, #3d2d5a 50%, #2a1f48 100%);
    padding: 64px 52px;
    position: relative;
    overflow: hidden;
    transition: transform 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  }

  .product-card-calming:hover { transform: translateY(-4px); }

  .product-card-calming::before {
    content: '';
    position: absolute;
    top: -100px; right: -100px;
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(107,91,123,0.15) 0%, transparent 70%);
    border-radius: 50%;
  }

  .product-type-tag {
    display: inline-block;
    padding: 6px 16px;
    font-family: 'Cormorant Garamond', serif;
    font-size: 11px;
    letter-spacing: 4px;
    text-transform: uppercase;
    border: 1px solid;
    margin-bottom: 32px;
    position: relative;
    z-index: 1;
  }

  .awakening-tag {
    border-color: rgba(122,148,119,0.5);
    color: var(--sage-light);
  }

  .calming-tag {
    border-color: rgba(107,91,123,0.5);
    color: #a990c4;
  }

  .product-name-en {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(38px, 5vw, 58px);
    font-weight: 300;
    color: var(--cream);
    line-height: 1.1;
    margin-bottom: 6px;
    position: relative;
    z-index: 1;
  }

  .product-name-kr {
    font-family: 'Noto Serif KR', serif;
    font-size: 16px;
    font-weight: 300;
    margin-bottom: 32px;
    position: relative;
    z-index: 1;
  }

  .awakening .product-name-kr { color: var(--sage-light); }
  .calming .product-name-kr { color: #a990c4; }

  .product-desc {
    font-size: 14px;
    line-height: 2.1;
    color: rgba(245,240,232,0.65);
    margin-bottom: 40px;
    position: relative;
    z-index: 1;
  }

  .ingredients-label {
    font-family: 'Cormorant Garamond', serif;
    font-size: 11px;
    letter-spacing: 4px;
    text-transform: uppercase;
    margin-bottom: 16px;
    position: relative;
    z-index: 1;
  }

  .awakening .ingredients-label { color: var(--sage-light); }
  .calming .ingredients-label { color: #a990c4; }

  .ingredients-list {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    position: relative;
    z-index: 1;
  }

  .ingredient-chip {
    padding: 7px 14px;
    font-size: 12px;
    letter-spacing: 1px;
    border-radius: 0;
    transition: all 0.3s ease;
  }

  .awakening .ingredient-chip {
    background: rgba(74,94,71,0.25);
    border: 1px solid rgba(122,148,119,0.3);
    color: rgba(245,240,232,0.8);
  }
  .awakening .ingredient-chip:hover {
    background: rgba(74,94,71,0.5);
    border-color: rgba(122,148,119,0.6);
  }

  .calming .ingredient-chip {
    background: rgba(107,91,123,0.25);
    border: 1px solid rgba(107,91,123,0.35);
    color: rgba(245,240,232,0.8);
  }
  .calming .ingredient-chip:hover {
    background: rgba(107,91,123,0.5);
    border-color: rgba(107,91,123,0.6);
  }

  /* Brainwave effect visual */
  .brainwave-container {
    margin-top: 40px;
    position: relative;
    z-index: 1;
  }

  .brainwave-label {
    font-size: 11px;
    letter-spacing: 3px;
    margin-bottom: 12px;
    opacity: 0.5;
    color: var(--cream);
  }

  .brainwave-svg {
    width: 100%;
    height: 40px;
  }

  /* === SCIENCE SECTION === */
  .science-section {
    background: var(--cream);
    padding: 140px 40px;
    position: relative;
  }

  .science-grid {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: 80px;
    margin-top: 60px;
    align-items: start;
  }

  .science-left {
    position: sticky;
    top: 100px;
  }

  .science-quote {
    font-family: 'Noto Serif KR', serif;
    font-size: clamp(18px, 2.5vw, 24px);
    font-weight: 400;
    line-height: 1.8;
    color: var(--pine-deep);
    margin-bottom: 24px;
  }

  .science-quote em {
    color: var(--gold);
    font-style: normal;
  }

  .science-source {
    font-size: 12px;
    letter-spacing: 2px;
    color: var(--sage);
  }

  .science-items {
    display: flex;
    flex-direction: column;
    gap: 3px;
  }

  .science-item {
    background: var(--warm-white);
    padding: 36px 40px;
    border-left: 3px solid transparent;
    transition: all 0.3s ease;
    cursor: default;
  }

  .science-item:hover {
    border-left-color: var(--gold);
    background: white;
    transform: translateX(4px);
  }

  .science-item-header {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 12px;
  }

  .science-item-icon {
    width: 40px; height: 40px;
    background: var(--pine-deep);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }
  .science-item-icon svg {
    width: 20px; height: 20px;
    stroke: var(--gold-light);
    fill: none;
    stroke-width: 1.5;
    stroke-linecap: round;
  }

  .science-item-title {
    font-family: 'Noto Serif KR', serif;
    font-size: 16px;
    font-weight: 500;
    color: var(--pine-deep);
  }

  .science-item-desc {
    font-size: 13.5px;
    line-height: 2;
    color: rgba(26,26,24,0.6);
    padding-left: 56px;
  }

  /* === HOW TO USE === */
  .howto-section {
    background: var(--pine-deep);
    padding: 120px 40px;
    position: relative;
    overflow: hidden;
  }

  .howto-section .section-eyebrow { color: var(--gold-light); }
  .howto-section .section-title { color: var(--cream); }

  .howto-steps {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 3px;
    margin-top: 60px;
    position: relative;
    z-index: 1;
  }

  .step-card {
    background: rgba(245,240,232,0.04);
    border: 1px solid rgba(184,151,42,0.1);
    padding: 40px 32px;
    transition: all 0.3s ease;
  }

  .step-card:hover {
    background: rgba(245,240,232,0.07);
    border-color: rgba(184,151,42,0.3);
  }

  .step-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 56px;
    font-weight: 300;
    color: rgba(184,151,42,0.2);
    line-height: 1;
    margin-bottom: 20px;
  }

  .step-title {
    font-family: 'Noto Serif KR', serif;
    font-size: 16px;
    font-weight: 500;
    color: var(--cream);
    margin-bottom: 12px;
    letter-spacing: 1px;
  }

  .step-desc {
    font-size: 13px;
    color: rgba(245,240,232,0.5);
    line-height: 2;
  }

  /* === SCENT GUIDE === */
  .scent-guide {
    background: var(--warm-white);
    padding: 120px 40px;
  }

  .scent-cards {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3px;
    margin-top: 60px;
  }

  .scent-detail {
    padding: 60px 52px;
    border: 1px solid;
    position: relative;
    overflow: hidden;
  }

  .scent-awakening {
    border-color: rgba(74,94,71,0.2);
    background: linear-gradient(135deg, rgba(45,74,62,0.03) 0%, transparent 60%);
  }

  .scent-calming {
    border-color: rgba(107,91,123,0.2);
    background: linear-gradient(135deg, rgba(107,91,123,0.04) 0%, transparent 60%);
  }

  .scent-big-num {
    position: absolute;
    top: 30px;
    right: 44px;
    font-family: 'Cormorant Garamond', serif;
    font-size: 100px;
    font-weight: 300;
    line-height: 1;
    opacity: 0.07;
    color: var(--ink);
  }

  .scent-header {
    margin-bottom: 40px;
  }

  .scent-type {
    font-family: 'Cormorant Garamond', serif;
    font-size: 11px;
    letter-spacing: 5px;
    text-transform: uppercase;
    margin-bottom: 8px;
  }
  .scent-awakening .scent-type { color: var(--sage); }
  .scent-calming .scent-type { color: var(--lavender-deep); }

  .scent-name {
    font-family: 'Noto Serif KR', serif;
    font-size: clamp(24px, 3vw, 34px);
    font-weight: 400;
    color: var(--pine-deep);
    margin-bottom: 8px;
  }

  .scent-effect {
    font-size: 14px;
    color: rgba(26,26,24,0.5);
    letter-spacing: 1px;
  }

  .ingredients-detail {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .ingredient-row {
    display: flex;
    align-items: flex-start;
    gap: 20px;
    padding-bottom: 16px;
    border-bottom: 1px solid rgba(26,26,24,0.06);
  }
  .ingredient-row:last-child { border-bottom: none; }

  .ingredient-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    flex-shrink: 0;
    margin-top: 5px;
  }
  .scent-awakening .ingredient-dot { background: var(--sage); }
  .scent-calming .ingredient-dot { background: var(--lavender-deep); }

  .ingredient-info {}

  .ingredient-kr {
    font-family: 'Noto Serif KR', serif;
    font-size: 15px;
    font-weight: 500;
    color: var(--ink);
    margin-bottom: 3px;
  }

  .ingredient-en {
    font-family: 'Cormorant Garamond', serif;
    font-size: 13px;
    letter-spacing: 1px;
    margin-bottom: 4px;
  }
  .scent-awakening .ingredient-en { color: var(--sage); }
  .scent-calming .ingredient-en { color: var(--lavender-deep); }

  .ingredient-benefit {
    font-size: 12.5px;
    color: rgba(26,26,24,0.5);
    line-height: 1.7;
  }

  /* === TESTIMONIAL === */
  .testimonial-section {
    background: #f0ece2;
    padding: 120px 40px;
  }

  .testimonial-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 3px;
    margin-top: 60px;
  }

  .testimonial-card {
    background: var(--warm-white);
    padding: 44px 40px;
    position: relative;
    border-top: 3px solid transparent;
    transition: all 0.3s ease;
  }
  .testimonial-card:hover {
    border-top-color: var(--gold);
    transform: translateY(-3px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.06);
  }

  .testimonial-stars {
    display: flex;
    gap: 4px;
    margin-bottom: 20px;
  }
  .star {
    width: 12px; height: 12px;
    background: var(--gold);
    clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%);
  }

  .testimonial-text {
    font-family: 'Noto Serif KR', serif;
    font-size: 14px;
    line-height: 2.1;
    color: rgba(26,26,24,0.75);
    margin-bottom: 24px;
    font-style: italic;
  }

  .testimonial-author {
    font-size: 12px;
    color: rgba(26,26,24,0.4);
    letter-spacing: 2px;
  }

  .testimonial-author span {
    color: var(--sage);
    font-weight: 500;
  }

  /* === CTA SECTION === */
  .cta-section {
    background: var(--pine-deep);
    padding: 160px 40px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  .cta-section::before {
    content: '';
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 70% 70% at 50% 50%, rgba(184,151,42,0.07) 0%, transparent 60%);
  }

  .cta-title {
    font-family: 'Noto Serif KR', serif;
    font-size: clamp(28px, 4vw, 48px);
    font-weight: 300;
    color: var(--cream);
    line-height: 1.7;
    margin-bottom: 16px;
    position: relative;
    z-index: 1;
  }

  .cta-subtitle {
    font-size: 15px;
    color: rgba(245,240,232,0.5);
    letter-spacing: 1px;
    margin-bottom: 56px;
    position: relative;
    z-index: 1;
  }

  .cta-buttons {
    display: flex;
    gap: 16px;
    justify-content: center;
    flex-wrap: wrap;
    position: relative;
    z-index: 1;
  }

  .btn-primary {
    padding: 18px 44px;
    background: var(--gold);
    color: var(--ink);
    font-family: 'Noto Serif KR', serif;
    font-size: 14px;
    font-weight: 500;
    letter-spacing: 2px;
    cursor: pointer;
    border: none;
    transition: all 0.3s ease;
    position: relative;
    overflow: hidden;
  }

  .btn-primary::before {
    content: '';
    position: absolute;
    top: 0; left: -100%;
    width: 100%; height: 100%;
    background: rgba(255,255,255,0.2);
    transition: left 0.4s ease;
  }
  .btn-primary:hover::before { left: 100%; }
  .btn-primary:hover { background: var(--gold-light); transform: translateY(-2px); box-shadow: 0 10px 30px rgba(184,151,42,0.3); }

  .btn-secondary {
    padding: 18px 44px;
    background: transparent;
    color: var(--cream);
    font-family: 'Noto Serif KR', serif;
    font-size: 14px;
    font-weight: 400;
    letter-spacing: 2px;
    cursor: pointer;
    border: 1px solid rgba(245,240,232,0.3);
    transition: all 0.3s ease;
  }
  .btn-secondary:hover {
    border-color: rgba(245,240,232,0.7);
    background: rgba(245,240,232,0.05);
  }

  /* === FOOTER === */
  .footer {
    background: #111110;
    padding: 60px 40px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-top: 1px solid rgba(184,151,42,0.1);
  }

  .footer-logo {
    font-family: 'Noto Serif KR', serif;
    font-size: 28px;
    font-weight: 300;
    color: var(--cream);
    letter-spacing: 8px;
  }

  .footer-tagline {
    font-family: 'Cormorant Garamond', serif;
    font-size: 12px;
    letter-spacing: 4px;
    color: rgba(245,240,232,0.3);
    margin-top: 4px;
  }

  .footer-info {
    text-align: right;
    font-size: 12px;
    color: rgba(245,240,232,0.3);
    line-height: 2;
    letter-spacing: 1px;
  }

  /* === SCROLL ANIMATIONS === */
  .reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }
  .reveal-delay-4 { transition-delay: 0.4s; }

  /* === RESPONSIVE === */
  @media (max-width: 900px) {
    .problem-grid, .founders-grid, .products-grid, .scent-cards {
      grid-template-columns: 1fr;
    }
    .science-grid { grid-template-columns: 1fr; }
    .science-left { position: static; }
    .howto-steps { grid-template-columns: repeat(2, 1fr); }
    .testimonial-grid { grid-template-columns: 1fr; }
    .footer { flex-direction: column; gap: 20px; text-align: center; }
    .footer-info { text-align: center; }
  }

  @media (max-width: 600px) {
    .howto-steps { grid-template-columns: 1fr; }
    .problem-card, .product-card-awakening, .product-card-calming { padding: 40px 28px; }
    .scent-detail { padding: 40px 28px; }
  }
</style>
</head>
<body>

<!-- === HERO === -->
<section class="hero">
  <div class="hero-bg-pattern"></div>
  <div class="hero-circle"></div>
  <div class="hero-circle"></div>
  <div class="hero-circle"></div>

  <!-- Floating petals -->
  <div class="petal" style="left:15%;bottom:0;animation-delay:0s;animation-duration:7s;"></div>
  <div class="petal" style="left:30%;bottom:0;animation-delay:2s;animation-duration:9s;"></div>
  <div class="petal" style="left:50%;bottom:0;animation-delay:4s;animation-duration:6s;"></div>
  <div class="petal" style="left:70%;bottom:0;animation-delay:1s;animation-duration:8s;"></div>
  <div class="petal" style="left:85%;bottom:0;animation-delay:3s;animation-duration:10s;"></div>

  <div class="hero-content">
    <div class="hero-label">Functional Aromatherapy Diffuser</div>
    <div class="hero-title-kr">자화</div>
    <div class="hero-title-hanja">自 花</div>
    <div class="hero-divider">
      <div class="hero-divider-line"></div>
      <div class="hero-divider-dot"></div>
      <div class="hero-divider-dot"></div>
      <div class="hero-divider-dot"></div>
      <div class="hero-divider-line"></div>
    </div>
    <p class="hero-subtitle">
      스스로 피는 꽃처럼<br>
      아이들이 자신만의 빛으로 피어나도록<br>
      <em style="color:var(--gold-light);font-style:normal;">의사와 교육전문가</em>가 함께 만든 기능성 디퓨저
    </p>
    <div class="hero-badge">
      <div class="badge-dot"></div>
      DOCTOR x EDUCATOR — SCIENCE-BACKED AROMATHERAPY
    </div>
  </div>

  <div class="scroll-hint">
    <span>SCROLL</span>
    <div class="scroll-line"></div>
  </div>
</section>

<!-- === PROBLEM SECTION === -->
<section class="problem-section">
  <div class="container">
    <div class="reveal">
      <div class="section-eyebrow">The Problem We Solve</div>
      <h2 class="section-title">
        우리 아이들이<br>처한 현실
      </h2>
      <p style="font-size:15px;color:rgba(26,26,24,0.6);line-height:2;max-width:560px;">
        고카페인 음료와 수면 부족으로 공부하는 아이들, 시험 전 극도의 불안으로 실력 발휘를 못하는 아이들 — 자화는 이 문제를 환경에서 해결합니다.
      </p>
    </div>

    <div class="problem-grid">
      <div class="problem-card reveal reveal-delay-1">
        <div class="problem-num">01</div>
        <div class="problem-title">고카페인 의존</div>
        <div class="problem-desc">에너지 드링크와 고카페인 음료에 의존해 공부하는 학생들. 심장 두근거림, 수면 장애, 집중력 저하의 악순환이 반복됩니다.</div>
      </div>
      <div class="problem-card reveal reveal-delay-2">
        <div class="problem-num">02</div>
        <div class="problem-title">시험 불안 증후군</div>
        <div class="problem-desc">충분히 준비했음에도 시험장에서 극도의 불안으로 실력을 발휘하지 못하는 학생들. 심리적 장벽이 성적을 좌우합니다.</div>
      </div>
      <div class="problem-card reveal reveal-delay-3">
        <div class="problem-num">03</div>
        <div class="problem-title">집중력의 한계</div>
        <div class="problem-desc">장시간 학습 시 자연스럽게 저하되는 집중력. 억지로 버티는 공부는 효율이 낮고 피로도만 높입니다.</div>
      </div>
      <div class="problem-card reveal reveal-delay-4">
        <div class="problem-num">04</div>
        <div class="problem-title">환경의 부재</div>
        <div class="problem-desc">아이들이 최고의 컨디션으로 공부할 수 있는 환경 자체를 만들어주지 못했습니다. 자화는 공간에서 답을 찾습니다.</div>
      </div>
    </div>
  </div>
</section>

<!-- === PHILOSOPHY === -->
<section class="philosophy-section">
  <!-- Botanical leaf decorations (SVG) -->
  <svg class="leaf-left" width="200" height="280" viewBox="0 0 200 280" fill="none">
    <path d="M100 260 C100 260 20 180 20 100 C20 20 100 10 100 10 C100 10 180 20 180 100 C180 180 100 260 100 260Z" fill="rgba(122,148,119,0.8)" stroke="none"/>
    <line x1="100" y1="10" x2="100" y2="260" stroke="rgba(45,74,62,0.5)" stroke-width="1"/>
    <line x1="60" y1="70" x2="100" y2="100" stroke="rgba(45,74,62,0.3)" stroke-width="0.8"/>
    <line x1="60" y1="130" x2="100" y2="150" stroke="rgba(45,74,62,0.3)" stroke-width="0.8"/>
    <line x1="140" y1="70" x2="100" y2="100" stroke="rgba(45,74,62,0.3)" stroke-width="0.8"/>
    <line x1="140" y1="130" x2="100" y2="150" stroke="rgba(45,74,62,0.3)" stroke-width="0.8"/>
  </svg>
  <svg class="leaf-right" width="200" height="280" viewBox="0 0 200 280" fill="none">
    <path d="M100 260 C100 260 20 180 20 100 C20 20 100 10 100 10 C100 10 180 20 180 100 C180 180 100 260 100 260Z" fill="rgba(122,148,119,0.8)" stroke="none"/>
    <line x1="100" y1="10" x2="100" y2="260" stroke="rgba(45,74,62,0.5)" stroke-width="1"/>
  </svg>

  <div class="philosophy-quote reveal">
    <span class="quote-mark">"</span>
    <p class="quote-text">
      자화(自花) — <em>스스로 피는 꽃</em>.<br>
      우리는 아이들에게 억지로 피어나라고 강요하지 않습니다.<br>
      다만 <em>꽃이 피어날 수 있는 환경</em>을 만들어줄 뿐입니다.
    </p>
    <div class="quote-attribution">— JAHWA DIFFUSER, 2024</div>
  </div>
</section>

<!-- === FOUNDERS === -->
<section class="founders-section">
  <div class="container">
    <div class="reveal">
      <div class="section-eyebrow">Founded By</div>
      <h2 class="section-title">의학과 교육의 만남</h2>
    </div>

    <div class="founders-grid">
      <div class="founder-card reveal reveal-delay-1">
        <div class="founder-icon">
          <svg viewBox="0 0 24 24">
            <path d="M12 2a5 5 0 0 1 5 5 5 5 0 0 1-5 5 5 5 0 0 1-5-5 5 5 0 0 1 5-5"/>
            <path d="M15 14H9a6 6 0 0 0-6 6v1h18v-1a6 6 0 0 0-6-6"/>
            <path d="M12 11v3M10 13h4"/>
          </svg>
        </div>
        <div class="founder-role">Co-Founder / Medical Director</div>
        <div class="founder-name">의학 전문가</div>
        <div class="founder-desc">
          아로마테라피와 뇌파에 관한 다수의 임상 논문을 바탕으로 각 성분의 효능을 검증했습니다. 편백나무, 페퍼민트, 라벤더 등 기능성 에센셜 오일의 뇌파 영향을 과학적으로 분석하여 자화 디퓨저의 배합 기준을 설계했습니다.
        </div>
      </div>

      <div class="founder-card reveal reveal-delay-2">
        <div class="founder-icon">
          <svg viewBox="0 0 24 24">
            <path d="M4 19V6a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v13"/>
            <path d="M4 19h16"/>
            <path d="M8 10h8M8 14h5"/>
          </svg>
        </div>
        <div class="founder-role">Co-Founder / Education Director</div>
        <div class="founder-name">대치동 교육 전문가</div>
        <div class="founder-desc">
          대한민국 최고의 교육 현장인 대치동에서 수천 명의 학생들을 지도해온 전문가. 시험 전 불안, 고카페인 의존, 집중력 저하 문제를 현장에서 직접 목격하고 해결책을 모색해 왔습니다. 아이들이 진정한 실력을 발휘할 수 있는 환경을 만들기 위해 자화를 설립했습니다.
        </div>
      </div>
    </div>
  </div>
</section>

<!-- === PRODUCTS === -->
<section class="products-section">
  <div class="container">
    <div class="reveal">
      <div class="section-eyebrow">Our Products</div>
      <h2 class="section-title">두 가지 기능성 향</h2>
    </div>

    <div class="products-grid">
      <!-- Awakening -->
      <div class="product-card-awakening awakening reveal reveal-delay-1">
        <div class="product-type-tag awakening-tag">AWAKENING SCENT</div>
        <div class="product-name-en">Awakening</div>
        <div class="product-name-kr">각성향 — 집중과 각성을 위한 향</div>
        <p class="product-desc">
          고카페인 음료 없이도 깨어있을 수 있습니다. 뇌파 연구에 기반한 6가지 에센셜 오일 블렌드가 베타파와 알파파를 자극하여 자연스러운 집중 상태로 이끕니다. 공부 시작 전, 집중이 필요한 순간에 사용하세요.
        </p>

        <div class="brainwave-container">
          <div class="brainwave-label">BRAIN WAVE EFFECT — BETA WAVE ACTIVATION</div>
          <svg class="brainwave-svg" viewBox="0 0 400 40" fill="none" xmlns="http://www.w3.org/2000/svg">
            <polyline points="0,20 20,20 25,8 30,32 35,8 40,32 45,15 50,25 55,20 80,20 85,5 90,35 95,5 100,35 105,10 110,30 115,10 120,30 125,20 160,20 165,4 170,36 175,4 180,36 185,8 190,32 195,8 200,32 205,20 240,20 245,6 250,34 255,6 260,34 265,12 270,28 275,12 280,28 285,20 320,20 325,8 330,32 335,8 340,32 345,16 350,24 355,20 400,20"
              stroke="rgba(122,148,119,0.6)" stroke-width="1.5" fill="none"/>
          </svg>
        </div>

        <div class="ingredients-label" style="margin-top:32px;">Key Ingredients</div>
        <div class="ingredients-list">
          <span class="ingredient-chip">편백나무</span>
          <span class="ingredient-chip">파인</span>
          <span class="ingredient-chip">페퍼민트</span>
          <span class="ingredient-chip">네롤리</span>
          <span class="ingredient-chip">버가못</span>
          <span class="ingredient-chip">비터오렌지</span>
        </div>
      </div>

      <!-- Calming -->
      <div class="product-card-calming calming reveal reveal-delay-2">
        <div class="product-type-tag calming-tag">CALMING SCENT</div>
        <div class="product-name-en">Calming</div>
        <div class="product-name-kr">안정향 — 불안 해소와 안정을 위한 향</div>
        <p class="product-desc">
          시험 전날, 시험 당일 아침의 극도의 불안. 준비된 실력을 마음껏 펼칠 수 있도록 도와줍니다. 세타파와 알파파를 유도하는 블렌드로 긴장을 풀고 명료한 정신 상태를 만들어줍니다.
        </p>

        <div class="brainwave-container">
          <div class="brainwave-label">BRAIN WAVE EFFECT — ALPHA WAVE INDUCTION</div>
          <svg class="brainwave-svg" viewBox="0 0 400 40" fill="none" xmlns="http://www.w3.org/2000/svg">
            <polyline points="0,20 40,20 50,12 60,28 70,12 80,28 90,20 140,20 150,10 170,30 190,10 210,30 230,20 280,20 290,14 310,26 330,14 350,26 370,20 400,20"
              stroke="rgba(107,91,123,0.6)" stroke-width="1.5" fill="none"/>
          </svg>
        </div>

        <div class="ingredients-label" style="margin-top:32px;">Key Ingredients</div>
        <div class="ingredients-list">
          <span class="ingredient-chip">라벤더</span>
          <span class="ingredient-chip">네롤리</span>
          <span class="ingredient-chip">만다린</span>
          <span class="ingredient-chip">시더우드</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- === SCIENCE === -->
<section class="science-section">
  <div class="container">
    <div class="reveal">
      <div class="section-eyebrow">Science Behind Jahwa</div>
      <h2 class="section-title">논문으로 증명된 향의 힘</h2>
    </div>

    <div class="science-grid">
      <div class="science-left reveal">
        <p class="science-quote">
          아로마테라피는 <em>감성적인 취미</em>가 아닙니다.<br>
          뇌파를 바꾸는 <em>과학</em>입니다.
        </p>
        <p class="science-source">— BASED ON PEER-REVIEWED JOURNALS</p>
      </div>

      <div class="science-items">
        <div class="science-item reveal reveal-delay-1">
          <div class="science-item-header">
            <div class="science-item-icon">
              <svg viewBox="0 0 24 24">
                <path d="M9 3H5a2 2 0 0 0-2 2v4M9 3h6M9 3v18M15 3h4a2 2 0 0 1 2 2v4M15 3v18M9 21H5a2 2 0 0 1-2-2v-4M15 21h4a2 2 0 0 0 2-2v-4M3 9h18M3 15h18"/>
              </svg>
            </div>
            <div class="science-item-title">편백나무 & 파인 — 피톤치드의 각성 효과</div>
          </div>
          <div class="science-item-desc">피톤치드 성분이 교감신경을 활성화시켜 베타파(13-30Hz)를 증가시킵니다. 숲 속 공기처럼 정신을 맑게 하고 인지 기능을 향상시킵니다. 편백나무의 세스퀴테르펜은 혈액-뇌 장벽을 통과하여 직접적인 뇌 활성화 효과를 보입니다.</div>
        </div>

        <div class="science-item reveal reveal-delay-2">
          <div class="science-item-header">
            <div class="science-item-icon">
              <svg viewBox="0 0 24 24">
                <circle cx="12" cy="12" r="3"/>
                <path d="M12 1v4M12 19v4M4.22 4.22l2.83 2.83M16.95 16.95l2.83 2.83M1 12h4M19 12h4M4.22 19.78l2.83-2.83M16.95 7.05l2.83-2.83"/>
              </svg>
            </div>
            <div class="science-item-title">페퍼민트 & 버가못 — 집중력과 기억력 강화</div>
          </div>
          <div class="science-item-desc">페퍼민트의 멘톨 성분은 뇌의 아세틸콜린 수용체에 작용하여 기억력과 집중력을 높입니다. 버가못의 리날릴 아세테이트는 도파민 분비를 촉진하여 동기부여와 집중 지속 시간을 늘려줍니다.</div>
        </div>

        <div class="science-item reveal reveal-delay-3">
          <div class="science-item-header">
            <div class="science-item-icon">
              <svg viewBox="0 0 24 24">
                <path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"/>
                <path d="M12 6v6l4 2"/>
              </svg>
            </div>
            <div class="science-item-title">라벤더 & 시더우드 — 코르티솔 감소와 이완</div>
          </div>
          <div class="science-item-desc">라벤더의 리날로올은 GABA 수용체에 작용하여 불안 완화 효과를 냅니다. 시더우드의 세드롤 성분은 코르티솔(스트레스 호르몬) 수치를 낮추고 알파파(8-12Hz)를 증가시켜 긴장 없이 맑은 집중 상태를 만들어줍니다.</div>
        </div>

        <div class="science-item reveal reveal-delay-4">
          <div class="science-item-header">
            <div class="science-item-icon">
              <svg viewBox="0 0 24 24">
                <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/>
              </svg>
            </div>
            <div class="science-item-title">네롤리 & 만다린 — 시험 전 불안 완화</div>
          </div>
          <div class="science-item-desc">네롤리(쓴 오렌지꽃)의 페닐에탄올과 네롤리돌은 강력한 항불안 효과를 지닙니다. 만다린의 리모넨은 세로토닌 생성을 촉진하여 시험 전 두려움과 자신감 저하를 해소합니다.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- === HOW TO USE === -->
<section class="howto-section">
  <div class="container">
    <div class="reveal">
      <div class="section-eyebrow">How to Use</div>
      <h2 class="section-title">자화 디퓨저 사용법</h2>
    </div>

    <div class="howto-steps">
      <div class="step-card reveal reveal-delay-1">
        <div class="step-num">01</div>
        <div class="step-title">공부 시작 전</div>
        <div class="step-desc">각성향 디퓨저를 책상 주변에 배치합니다. 공부 시작 15분 전부터 작동시켜 공간에 향이 배어들도록 합니다.</div>
      </div>
      <div class="step-card reveal reveal-delay-2">
        <div class="step-num">02</div>
        <div class="step-title">집중 학습 중</div>
        <div class="step-desc">각성향이 자연스러운 집중 상태를 유지시켜 줍니다. 고카페인 음료 없이 맑은 정신으로 학습 효율을 높이세요.</div>
      </div>
      <div class="step-card reveal reveal-delay-3">
        <div class="step-num">03</div>
        <div class="step-title">시험 전날 / 당일</div>
        <div class="step-desc">안정향으로 교체합니다. 취침 전과 시험 당일 아침, 불안함을 가라앉히고 차분하고 자신감 있는 상태를 만드세요.</div>
      </div>
      <div class="step-card reveal reveal-delay-4">
        <div class="step-num">04</div>
        <div class="step-title">시험장 직전</div>
        <div class="step-desc">시험 시작 전 잠시 안정향을 흡입합니다. 준비된 실력이 온전히 발휘될 수 있도록 심리적 장벽을 제거합니다.</div>
      </div>
    </div>
  </div>
</section>

<!-- === SCENT GUIDE === -->
<section class="scent-guide">
  <div class="container">
    <div class="reveal">
      <div class="section-eyebrow">Ingredient Detail</div>
      <h2 class="section-title">성분 상세 가이드</h2>
    </div>

    <div class="scent-cards">
      <!-- Awakening Detail -->
      <div class="scent-detail scent-awakening reveal reveal-delay-1">
        <div class="scent-big-num">I</div>
        <div class="scent-header">
          <div class="scent-type">Awakening Scent</div>
          <div class="scent-name">각성향</div>
          <div class="scent-effect">집중 / 각성 / 기억력 강화</div>
        </div>
        <div class="ingredients-detail">
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">편백나무</div>
              <div class="ingredient-en">Hinoki Cypress</div>
              <div class="ingredient-benefit">피톤치드로 뇌를 활성화하고 공기를 정화. 베타파 증가 및 면역력 강화.</div>
            </div>
          </div>
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">파인</div>
              <div class="ingredient-en">Pine</div>
              <div class="ingredient-benefit">알파-피넨 성분이 각성 효과와 함께 기억력 및 인지 기능 향상에 기여.</div>
            </div>
          </div>
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">페퍼민트</div>
              <div class="ingredient-en">Peppermint</div>
              <div class="ingredient-benefit">멘톨 성분으로 즉각적인 각성 효과. 집중력과 주의력을 높여줍니다.</div>
            </div>
          </div>
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">네롤리</div>
              <div class="ingredient-en">Neroli</div>
              <div class="ingredient-benefit">집중력 향상과 함께 가벼운 불안감 완화. 각성향과 안정향 모두에 사용.</div>
            </div>
          </div>
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">버가못</div>
              <div class="ingredient-en">Bergamot</div>
              <div class="ingredient-benefit">도파민 분비 촉진으로 동기부여 강화. 기분을 밝게 하고 집중 지속력 향상.</div>
            </div>
          </div>
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">비터오렌지</div>
              <div class="ingredient-en">Bitter Orange</div>
              <div class="ingredient-benefit">시네프린 성분의 가벼운 각성 효과. 상쾌한 향으로 피로감 감소.</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Calming Detail -->
      <div class="scent-detail scent-calming reveal reveal-delay-2">
        <div class="scent-big-num">II</div>
        <div class="scent-header">
          <div class="scent-type">Calming Scent</div>
          <div class="scent-name">안정향</div>
          <div class="scent-effect">불안 해소 / 안정 / 자신감 회복</div>
        </div>
        <div class="ingredients-detail">
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">라벤더</div>
              <div class="ingredient-en">Lavender</div>
              <div class="ingredient-benefit">GABA 수용체 활성화로 강력한 항불안 효과. 시험 전 극도의 긴장 완화에 탁월.</div>
            </div>
          </div>
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">네롤리</div>
              <div class="ingredient-en">Neroli</div>
              <div class="ingredient-benefit">페닐에탄올 성분의 항불안 및 항우울 효과. 심리적 안정감과 자신감을 높여줍니다.</div>
            </div>
          </div>
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">만다린</div>
              <div class="ingredient-en">Mandarin</div>
              <div class="ingredient-benefit">리모넨이 세로토닌 생성 촉진. 두려움과 긴장을 부드럽게 이완시킵니다.</div>
            </div>
          </div>
          <div class="ingredient-row">
            <div class="ingredient-dot"></div>
            <div class="ingredient-info">
              <div class="ingredient-kr">시더우드</div>
              <div class="ingredient-en">Cedarwood</div>
              <div class="ingredient-benefit">세드롤 성분으로 코르티솔 수치 감소. 알파파를 증가시켜 평온하고 명료한 상태 유지.</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- === TESTIMONIALS === -->
<section class="testimonial-section">
  <div class="container">
    <div class="reveal">
      <div class="section-eyebrow">Real Stories</div>
      <h2 class="section-title">자화를 경험한 가족들</h2>
    </div>

    <div class="testimonial-grid">
      <div class="testimonial-card reveal reveal-delay-1">
        <div class="testimonial-stars">
          <div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div>
        </div>
        <p class="testimonial-text">"고1 아이가 에너지 드링크를 매일 마시던 게 걱정이었어요. 각성향 디퓨저 쓰기 시작하고 2주 만에 스스로 에너지 드링크를 줄이더라고요. 집중력도 훨씬 좋아졌다고 하고요."</p>
        <div class="testimonial-author"><span>서울 강남구</span> 학부모, 고1 자녀</div>
      </div>
      <div class="testimonial-card reveal reveal-delay-2">
        <div class="testimonial-stars">
          <div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div>
        </div>
        <p class="testimonial-text">"수능 당일 아침에 안정향을 맡고 시험장에 들어갔는데 신기하게 평소보다 덜 떨렸어요. 예상보다 잘 본 것 같아요. 플라시보든 아니든 효과가 있었습니다."</p>
        <div class="testimonial-author"><span>수능 응시생</span> 18세, 현 대학생</div>
      </div>
      <div class="testimonial-card reveal reveal-delay-3">
        <div class="testimonial-stars">
          <div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div>
        </div>
        <p class="testimonial-text">"의사 선생님이 직접 논문을 보고 만들었다고 해서 믿고 구매했어요. 성분이 근거 없는 제품들과 달라요. 아이 방에 각성향, 시험 전에는 안정향 — 이 루틴이 생겼어요."</p>
        <div class="testimonial-author"><span>경기도 분당</span> 학부모, 중3 자녀</div>
      </div>
    </div>
  </div>
</section>

<!-- === CTA === -->
<section class="cta-section">
  <div class="cta-title reveal">
    아이의 꽃이 피어날<br>
    환경을 선물하세요
  </div>
  <div class="cta-subtitle reveal">고카페인 없이. 불안 없이. 스스로 피어나도록.</div>
  <div class="cta-buttons reveal">
    <button class="btn-primary">각성향 구매하기</button>
    <button class="btn-primary" style="background:var(--lavender-deep);color:var(--cream);">안정향 구매하기</button>
    <button class="btn-secondary">두 가지 세트 보기</button>
  </div>
</section>

<!-- === FOOTER === -->
<footer class="footer">
  <div>
    <div class="footer-logo">자화</div>
    <div class="footer-tagline">自花 — A Flower That Blooms On Its Own</div>
  </div>
  <div class="footer-info">
    <div>에센셜 오일 기능성 디퓨저</div>
    <div>의학 + 교육 전문가 공동 개발</div>
    <div style="margin-top:8px;color:rgba(245,240,232,0.15);">© 2024 Jahwa. All rights reserved.</div>
  </div>
</footer>

<script>
  // Scroll reveal
  const revealElements = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });

  revealElements.forEach(el => observer.observe(el));

  // Ingredient chip hover ripple
  document.querySelectorAll('.ingredient-chip').forEach(chip => {
    chip.addEventListener('mouseenter', function() {
      this.style.transform = 'translateY(-2px)';
    });
    chip.addEventListener('mouseleave', function() {
      this.style.transform = 'translateY(0)';
    });
  });

  // Smooth parallax on hero elements
  window.addEventListener('scroll', () => {
    const scrolled = window.pageYOffset;
    const heroContent = document.querySelector('.hero-content');
    if (heroContent && scrolled < window.innerHeight) {
      heroContent.style.transform = `translateY(${scrolled * 0.25}px)`;
      heroContent.style.opacity = 1 - (scrolled / window.innerHeight) * 1.5;
    }

    const circles = document.querySelectorAll('.hero-circle');
    circles.forEach((circle, i) => {
      if (scrolled < window.innerHeight) {
        circle.style.transform = `translate(-50%, calc(-50% + ${scrolled * (0.1 + i * 0.05)}px)) rotate(${scrolled * 0.02}deg)`;
      }
    });
  });
</script>

</body>
</html>
