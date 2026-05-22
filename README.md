[אתר להזמנות של תלת מימד.html](https://github.com/user-attachments/files/28145744/default.html)
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>תלת מימד מקום ראשון — הדפסת תלת מימד איכותית בישראל</title>
  <meta name="description" content="הדפסת תלת מימד איכותית בישראל — פיגורינות, קישוטים, חלקים טכניים ומתנות אישיות. הצעת מחיר מהירה בוואטסאפ." />
  <meta name="keywords" content="הדפסת תלת מימד, 3D printing ישראל, פיגורינות תלת מימד, קישוטים מודפסים, הדפסה אישית" />
  <meta name="robots" content="index, follow" />
  <meta property="og:title" content="תלת מימד מקום ראשון — הדפסת תלת מימד איכותית" />
  <meta property="og:description" content="מוצרים מודפסים בתלת מימד איכותיים — מעיצוב ועד הדפסה, הכל במקום אחד. צרו קשר בוואטסאפ." />
  <meta property="og:type" content="website" />
  <meta property="og:locale" content="he_IL" />
  <meta name="theme-color" content="#080b14" />
  <!-- Google Analytics: כנס ל-analytics.google.com, צור נכס חדש, קבל ID בפורמט G-XXXXXXXXXX והחלף למטה -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'G-XXXXXXXXXX');
  </script>
  <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><polygon points='50,5 95,28 95,72 50,95 5,72 5,28' fill='%23FFD700'/><polygon points='50,5 95,28 50,51 5,28' fill='%23FFC107'/><polygon points='5,28 50,51 50,95 5,72' fill='%23B8860B'/><polygon points='95,28 50,51 50,95 95,72' fill='%23DAA520'/></svg>" />
  <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><polygon points='50,5 95,28 95,72 50,95 5,72 5,28' fill='%23FFD700'/><polygon points='50,5 95,28 50,51 5,28' fill='%23FFC107'/><polygon points='5,28 50,51 50,95 5,72' fill='%23B8860B'/><polygon points='95,28 50,51 50,95 95,72' fill='%23DAA520'/></svg>" />
  <style>
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    :root {
      --bg: #080b14;
      --surface: #0e1220;
      --border: rgba(255,255,255,0.08);
      --accent: #00d4ff;
      --accent2: #7c3aed;
      --text: #e2e8f0;
      --muted: #64748b;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
    }

    /* NAV */
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0 2.5rem;
      height: 68px;
      background: rgba(8,11,20,0.92);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      font-size: 1.5rem;
      font-weight: 900;
      letter-spacing: 0.04em;
      color: #FFD700;
      text-shadow: 0 0 20px rgba(255,215,0,0.4);
      text-decoration: none;
    }

    .nav-links { list-style: none; display: flex; gap: 0.2rem; }
    .nav-links a {
      display: flex;
      align-items: center;
      gap: 0.45rem;
      color: var(--muted);
      text-decoration: none;
      font-size: 0.88rem;
      font-weight: 600;
      padding: 0.5rem 1rem;
      border-radius: 7px;
      transition: color 0.2s, background 0.2s;
    }
    .nav-links a:hover {
      color: #FFD700;
      background: rgba(255,215,0,0.1);
    }
    .nav-links a.active { color: #FFD700; }

    .hamburger {
      display: none;
      flex-direction: column;
      gap: 5px;
      cursor: pointer;
      padding: 4px;
      background: none;
      border: none;
    }
    .hamburger span {
      display: block;
      width: 24px;
      height: 2px;
      background: var(--text);
      border-radius: 2px;
      transition: all 0.3s;
    }
    .hamburger.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
    .hamburger.open span:nth-child(2) { opacity: 0; }
    .hamburger.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

    .mobile-menu {
      display: none;
      position: fixed;
      top: 68px;
      left: 0; right: 0;
      background: rgba(8,11,20,0.98);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
      padding: 1rem 1.5rem;
      z-index: 99;
      flex-direction: column;
      gap: 0.2rem;
    }
    .mobile-menu.open { display: flex; }
    .mobile-menu a {
      color: var(--muted);
      text-decoration: none;
      font-size: 1rem;
      font-weight: 600;
      padding: 0.75rem 0.5rem;
      border-bottom: 1px solid var(--border);
      transition: color 0.2s;
    }
    .mobile-menu a:last-child { border-bottom: none; }
    .mobile-menu a:hover { color: #FFD700; }

    /* HERO */
    .hero {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      min-height: calc(100vh - 65px);
      padding: 4rem 2rem;
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: '';
      position: absolute;
      width: 700px;
      height: 700px;
      background: radial-gradient(circle, rgba(0,212,255,0.07) 0%, transparent 65%);
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      pointer-events: none;
    }

    .hero::after {
      content: '';
      position: absolute;
      width: 500px;
      height: 500px;
      background: radial-gradient(circle, rgba(124,58,237,0.06) 0%, transparent 65%);
      top: 30%;
      right: 10%;
      pointer-events: none;
    }

    .hero-tag {
      display: inline-block;
      background: rgba(0,212,255,0.08);
      border: 1px solid rgba(0,212,255,0.25);
      color: var(--accent);
      padding: 0.4rem 1.2rem;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 1.8rem;
    }

    h1 {
      font-size: clamp(2.8rem, 8vw, 5rem);
      font-weight: 900;
      line-height: 1.08;
      margin-bottom: 1.4rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      letter-spacing: -0.03em;
    }

    h1 span {
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-sub {
      max-width: 480px;
      color: var(--muted);
      font-size: 1.05rem;
      line-height: 1.75;
      margin-bottom: 2.8rem;
    }

    .hero-btns { display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center; }

    .btn {
      padding: 0.85rem 2.2rem;
      border-radius: 10px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
      transition: transform 0.2s, opacity 0.2s;
      display: inline-block;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      color: #fff;
      border: none;
    }
    .btn-primary:hover { opacity: 0.85; transform: translateY(-2px); }

    .btn-outline {
      background: transparent;
      color: var(--text);
      border: 1px solid var(--border);
    }
    .btn-outline:hover { background: rgba(255,255,255,0.05); transform: translateY(-2px); }

    .phone-link {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      margin-top: 2rem;
      color: #FFD700;
      text-decoration: none;
      font-size: 1rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      transition: opacity 0.2s;
    }
    .phone-link:hover { opacity: 0.75; }

    .resource-links {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      margin-top: 2.2rem;
      flex-wrap: wrap;
      justify-content: center;
    }

    .resource-label {
      font-size: 0.8rem;
      color: var(--muted);
      font-weight: 500;
    }

    .resource-btn {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      padding: 0.45rem 1rem;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,0.1);
      color: var(--muted);
      text-decoration: none;
      font-size: 0.82rem;
      font-weight: 600;
      transition: border-color 0.2s, color 0.2s, background 0.2s;
    }

    .resource-btn:hover {
      border-color: rgba(255,215,0,0.4);
      color: #FFD700;
      background: rgba(255,215,0,0.06);
    }

    /* PRICING */
    .pricing {
      text-align: center;
      padding: 4rem 2rem 5rem;
      border-top: 1px solid var(--border);
    }

    .pricing-tag {
      display: inline-block;
      background: rgba(255,215,0,0.08);
      border: 1px solid rgba(255,215,0,0.25);
      color: #FFD700;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    .pricing-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 900;
      margin-bottom: 2.5rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .pricing-cards {
      display: flex;
      justify-content: center;
      gap: 1.5rem;
      flex-wrap: wrap;
    }

    .pricing-card {
      background: #0e1220;
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 2rem 2.5rem;
      width: 240px;
      transition: border-color 0.25s, transform 0.25s;
    }

    .pricing-card:hover {
      border-color: rgba(255,215,0,0.3);
      transform: translateY(-4px);
    }

    .pricing-icon {
      font-size: 2.2rem;
      margin-bottom: 0.8rem;
    }

    .pricing-name {
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 0.6rem;
      letter-spacing: 0.03em;
    }

    .pricing-price {
      font-size: 1.7rem;
      font-weight: 900;
      color: #FFD700;
      text-shadow: 0 0 16px rgba(255,215,0,0.3);
      margin-bottom: 0.7rem;
    }

    .pricing-note {
      font-size: 0.8rem;
      color: var(--muted);
      line-height: 1.6;
    }

    /* ARTICLES */
    .articles {
      padding: 5rem 2rem;
      border-top: 1px solid var(--border);
      text-align: center;
    }

    .articles-tag {
      display: inline-block;
      background: rgba(124,58,237,0.1);
      border: 1px solid rgba(124,58,237,0.3);
      color: #a78bfa;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    .articles-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 900;
      margin-bottom: 0.8rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .articles-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 3rem;
    }

    .articles-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
      max-width: 980px;
      margin: 0 auto;
      text-align: right;
    }

    .article-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.8rem;
      transition: border-color 0.25s, transform 0.25s;
    }

    .article-card:hover {
      border-color: rgba(124,58,237,0.35);
      transform: translateY(-4px);
    }

    .article-avatar {
      width: 46px;
      height: 46px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.2rem;
      font-weight: 900;
      color: #fff;
      margin-bottom: 1rem;
    }

    .article-author {
      font-size: 0.9rem;
      font-weight: 700;
      color: var(--text);
      margin-bottom: 0.2rem;
    }

    .article-role {
      font-size: 0.78rem;
      color: var(--muted);
      margin-bottom: 1rem;
    }

    .article-stars {
      color: #FFD700;
      font-size: 0.9rem;
      margin-bottom: 0.8rem;
      letter-spacing: 0.05em;
    }

    .article-body {
      font-size: 0.9rem;
      color: #94a3b8;
      line-height: 1.75;
    }

    /* PAYMENT */
    .payment {
      padding: 4rem 2rem 5rem;
      border-top: 1px solid var(--border);
      text-align: center;
    }

    .payment-tag {
      display: inline-block;
      background: rgba(0,212,255,0.08);
      border: 1px solid rgba(0,212,255,0.25);
      color: var(--accent);
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    .payment-title {
      font-size: clamp(1.5rem, 4vw, 2.2rem);
      font-weight: 900;
      margin-bottom: 0.8rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .payment-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 2.5rem;
    }

    .payment-methods {
      display: flex;
      justify-content: center;
      gap: 1.2rem;
      flex-wrap: wrap;
      margin-bottom: 2rem;
    }

    .payment-badge {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 0.9rem 1.6rem;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text);
      transition: border-color 0.25s, transform 0.25s;
    }

    .payment-badge:hover { border-color: rgba(0,212,255,0.3); transform: translateY(-2px); }

    .payment-badge.bit {
      border-color: rgba(255,80,80,0.3);
      background: rgba(255,80,80,0.06);
    }

    .payment-badge.bit .badge-icon { color: #ff5050; font-size: 1.4rem; }

    .payment-badge.cash .badge-icon { color: #FFD700; font-size: 1.4rem; }

    .payment-note {
      font-size: 0.85rem;
      color: var(--muted);
      margin-top: 1rem;
    }

    /* GALLERY */
    .gallery {
      padding: 5rem 2rem;
      border-top: 1px solid var(--border);
      text-align: center;
    }

    .gallery-tag {
      display: inline-block;
      background: rgba(0,212,255,0.08);
      border: 1px solid rgba(0,212,255,0.25);
      color: var(--accent);
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    .gallery-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 900;
      margin-bottom: 0.8rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .gallery-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 3rem;
    }

    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1.2rem;
      max-width: 1000px;
      margin: 0 auto;
    }

    .gallery-item {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      overflow: hidden;
      transition: border-color 0.25s, transform 0.25s;
      cursor: pointer;
    }

    .gallery-item:hover {
      border-color: rgba(0,212,255,0.35);
      transform: translateY(-5px);
    }

    .gallery-thumb {
      width: 100%;
      aspect-ratio: 1;
      position: relative;
      overflow: hidden;
      background: #0a0d1a;
    }

    .gallery-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      transition: transform 0.4s ease;
    }

    .gallery-item:hover .gallery-thumb img {
      transform: scale(1.06);
    }

    .gallery-thumb::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(to bottom, transparent 50%, rgba(14,18,32,0.85) 100%);
    }

    .gallery-info {
      padding: 1rem 1.2rem;
      text-align: right;
    }

    .gallery-name {
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text);
      margin-bottom: 0.3rem;
    }

    .gallery-desc {
      font-size: 0.8rem;
      color: var(--muted);
    }

    /* HOW IT WORKS */
    .how {
      padding: 5rem 2rem;
      border-top: 1px solid var(--border);
      text-align: center;
    }

    .how-tag {
      display: inline-block;
      background: rgba(255,215,0,0.08);
      border: 1px solid rgba(255,215,0,0.25);
      color: #FFD700;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    .how-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 900;
      margin-bottom: 3rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .how-steps {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0;
      flex-wrap: wrap;
      max-width: 900px;
      margin: 0 auto;
    }

    .how-card {
      background: #0e1220;
      border: 1px solid rgba(255,215,0,0.15);
      border-radius: 20px;
      padding: 2.2rem 1.8rem;
      width: 220px;
      flex-shrink: 0;
      position: relative;
      transition: border-color 0.25s, transform 0.25s;
    }

    .how-card:hover {
      border-color: rgba(255,215,0,0.5);
      transform: translateY(-5px);
    }

    .how-num {
      font-size: 3.5rem;
      font-weight: 900;
      line-height: 1;
      background: linear-gradient(135deg, #FFD700, #ff9800);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 1rem;
    }

    .how-icon {
      font-size: 2rem;
      margin-bottom: 0.8rem;
    }

    .how-card-title {
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text);
      line-height: 1.5;
    }

    .how-arrow {
      font-size: 1.8rem;
      color: rgba(255,215,0,0.4);
      padding: 0 0.5rem;
      flex-shrink: 0;
      transform: scaleX(-1);
    }

    @media (max-width: 720px) {
      .how-arrow { display: none; }
      .how-steps { gap: 1rem; }
      .how-card { width: 100%; max-width: 300px; }
    }

    /* QR SECTION */
    .qr-section {
      padding: 4rem 2rem;
      border-top: 1px solid var(--border);
      text-align: center;
    }

    .qr-section-tag {
      display: inline-block;
      background: rgba(37,211,102,0.08);
      border: 1px solid rgba(37,211,102,0.25);
      color: #25D366;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    .qr-section-title {
      font-size: clamp(1.3rem, 3vw, 1.9rem);
      font-weight: 900;
      margin-bottom: 0.5rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .qr-section-sub {
      color: var(--muted);
      font-size: 0.9rem;
      margin-bottom: 2rem;
    }

    .qr-box {
      display: inline-block;
      background: #0e1220;
      border: 1px solid rgba(37,211,102,0.25);
      border-radius: 20px;
      padding: 1.8rem;
    }

    .qr-box img {
      display: block;
      width: 180px;
      height: 180px;
      border-radius: 10px;
    }

    .qr-label {
      margin-top: 1rem;
      font-size: 0.82rem;
      color: var(--muted);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.4rem;
    }

    /* COLORS NOTICE */
    .colors-notice {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 1rem;
      flex-wrap: wrap;
      margin: 2.5rem auto 0;
      max-width: 700px;
      background: var(--surface);
      border: 1px solid rgba(255,215,0,0.2);
      border-radius: 14px;
      padding: 1rem 1.8rem;
    }

    .colors-notice-icon { font-size: 1.3rem; }

    .colors-notice-text {
      font-size: 0.92rem;
      color: var(--muted);
    }

    .colors-notice-text strong {
      color: #FFD700;
    }

    .color-dots {
      display: flex;
      gap: 7px;
      align-items: center;
    }

    .cdot {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      display: inline-block;
      transition: transform 0.15s;
      cursor: default;
    }

    .cdot:hover { transform: scale(1.25); }

    .cdot-more {
      background: rgba(255,255,255,0.08);
      border: 1px solid var(--border);
      color: var(--muted);
      font-size: 0.75rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .colors-notice-btn {
      background: rgba(255,215,0,0.1);
      border: 1px solid rgba(255,215,0,0.3);
      color: #FFD700;
      border-radius: 8px;
      padding: 0.4rem 1rem;
      font-size: 0.82rem;
      font-weight: 700;
      cursor: pointer;
      transition: background 0.2s;
    }
    .colors-notice-btn:hover { background: rgba(255,215,0,0.2); }

    /* COLORS PAGE */
    #page-colors {
      display: none;
      min-height: calc(100vh - 68px);
      padding: 3rem 2rem 5rem;
      max-width: 800px;
      margin: 0 auto;
    }

    .colors-page-header {
      text-align: center;
      margin-bottom: 3rem;
    }

    .colors-page-tag {
      display: inline-block;
      background: rgba(255,215,0,0.08);
      border: 1px solid rgba(255,215,0,0.25);
      color: #FFD700;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    .colors-page-title {
      font-size: clamp(1.6rem, 4vw, 2.2rem);
      font-weight: 900;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 0.5rem;
    }

    .colors-page-sub {
      color: var(--muted);
      font-size: 0.9rem;
    }

    .color-category {
      margin-bottom: 2.5rem;
    }

    .color-category-title {
      display: flex;
      align-items: center;
      gap: 0.8rem;
      margin-bottom: 1.2rem;
    }

    .cat-num {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      color: #fff;
      font-weight: 900;
      font-size: 1rem;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .cat-label {
      font-size: 1rem;
      font-weight: 700;
      color: var(--text);
    }

    .cat-divider {
      flex: 1;
      height: 1px;
      background: var(--border);
    }

    .color-swatches {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .swatch {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0.5rem;
      cursor: default;
    }

    .swatch-circle {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .swatch:hover .swatch-circle {
      transform: scale(1.12);
      box-shadow: 0 0 16px rgba(255,255,255,0.15);
    }

    .swatch-name {
      font-size: 0.78rem;
      color: var(--muted);
      font-weight: 600;
    }

    .cat-empty {
      color: var(--muted);
      font-size: 0.88rem;
      font-style: italic;
      padding: 1rem 0;
    }

    /* ORDER FORM */
    .order {
      padding: 5rem 2rem;
      border-top: 1px solid var(--border);
      text-align: center;
    }

    .order-tag {
      display: inline-block;
      background: rgba(255,215,0,0.08);
      border: 1px solid rgba(255,215,0,0.25);
      color: #FFD700;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    .order-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 900;
      margin-bottom: 0.6rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .order-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 2.5rem;
    }

    .order-form {
      max-width: 560px;
      margin: 0 auto;
      text-align: right;
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }

    .form-group label {
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--muted);
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 0.75rem 1rem;
      color: var(--text);
      font-size: 0.92rem;
      font-family: inherit;
      transition: border-color 0.2s;
      outline: none;
      width: 100%;
    }

    .form-group input:focus,
    .form-group select:focus,
    .form-group textarea:focus {
      border-color: rgba(255,215,0,0.5);
    }

    .form-group select option { background: #0e1220; }

    .form-group textarea { resize: vertical; min-height: 90px; }

    .btn-submit {
      width: 100%;
      padding: 1rem;
      border-radius: 10px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      border: none;
      background: linear-gradient(135deg, #25D366, #128C7E);
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.6rem;
      transition: opacity 0.2s, transform 0.2s;
      margin-top: 0.5rem;
    }
    .btn-submit:hover { opacity: 0.88; transform: translateY(-2px); }

    /* SIDE NAV */
    .side-nav {
      position: fixed;
      left: 16px;
      top: 50%;
      transform: translateY(-50%);
      z-index: 200;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .side-btn {
      width: 52px;
      height: 52px;
      border-radius: 14px;
      border: 1px solid var(--border);
      background: rgba(14,18,32,0.92);
      backdrop-filter: blur(10px);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 3px;
      transition: border-color 0.2s, background 0.2s, transform 0.2s;
      color: var(--muted);
      font-size: 1.3rem;
      text-decoration: none;
    }

    .side-btn span {
      font-size: 0.55rem;
      font-weight: 700;
      letter-spacing: 0.03em;
    }

    .side-btn:hover,
    .side-btn.active {
      border-color: #FFD700;
      background: rgba(255,215,0,0.1);
      color: #FFD700;
      transform: scale(1.06);
    }

    /* AI PAGE */
    #page-ai {
      display: none;
      min-height: calc(100vh - 68px);
      padding: 3rem 2rem 4rem;
      max-width: 700px;
      margin: 0 auto;
    }

    .ai-header {
      text-align: center;
      margin-bottom: 2.5rem;
    }

    .ai-tag {
      display: inline-block;
      background: rgba(124,58,237,0.1);
      border: 1px solid rgba(124,58,237,0.3);
      color: #a78bfa;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }

    .ai-title {
      font-size: clamp(1.6rem, 4vw, 2.2rem);
      font-weight: 900;
      background: linear-gradient(135deg, #a78bfa, #00d4ff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 0.5rem;
    }

    .ai-sub {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .ai-chat {
      display: flex;
      flex-direction: column;
      gap: 1.5rem;
      margin-bottom: 2rem;
      min-height: 200px;
    }

    .ai-bubble {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.2rem 1.4rem;
      font-size: 0.92rem;
      color: var(--muted);
      line-height: 1.6;
      text-align: right;
    }

    .ai-bubble.user {
      background: rgba(124,58,237,0.08);
      border-color: rgba(124,58,237,0.25);
      color: var(--text);
      align-self: flex-end;
      max-width: 80%;
    }

    .ai-bubble.bot {
      align-self: flex-start;
      max-width: 100%;
    }

    .ai-bubble.bot img {
      width: 100%;
      max-width: 400px;
      border-radius: 12px;
      display: block;
      margin: 0.8rem 0;
    }

    .ai-bubble.loading {
      display: flex;
      align-items: center;
      gap: 8px;
      color: var(--muted);
    }

    .ai-dots span {
      display: inline-block;
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: #a78bfa;
      animation: dot-bounce 1.2s infinite;
    }
    .ai-dots span:nth-child(2) { animation-delay: 0.2s; }
    .ai-dots span:nth-child(3) { animation-delay: 0.4s; }

    @keyframes dot-bounce {
      0%, 80%, 100% { transform: scale(0.7); opacity: 0.5; }
      40% { transform: scale(1); opacity: 1; }
    }

    .ai-input-row {
      display: flex;
      gap: 0.8rem;
      align-items: flex-end;
    }

    .ai-input {
      flex: 1;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 0.85rem 1.1rem;
      color: var(--text);
      font-size: 0.95rem;
      font-family: inherit;
      outline: none;
      resize: none;
      min-height: 52px;
      max-height: 120px;
      transition: border-color 0.2s;
      direction: rtl;
    }
    .ai-input:focus { border-color: rgba(124,58,237,0.5); }
    .ai-input::placeholder { color: var(--muted); }

    .ai-send {
      width: 52px;
      height: 52px;
      border-radius: 12px;
      border: none;
      background: linear-gradient(135deg, #7c3aed, #00d4ff);
      color: #fff;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.2rem;
      transition: opacity 0.2s, transform 0.2s;
      flex-shrink: 0;
    }
    .ai-send:hover { opacity: 0.85; transform: scale(1.05); }
    .ai-send:disabled { opacity: 0.4; cursor: not-allowed; transform: none; }

    .ai-order-btn {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      margin-top: 0.8rem;
      padding: 0.6rem 1.2rem;
      border-radius: 8px;
      background: linear-gradient(135deg, #25D366, #128C7E);
      color: #fff;
      font-size: 0.85rem;
      font-weight: 700;
      text-decoration: none;
      transition: opacity 0.2s;
    }
    .ai-order-btn:hover { opacity: 0.85; }

    .ai-hint {
      font-size: 0.8rem;
      color: var(--muted);
      text-align: center;
      margin-top: 0.8rem;
    }

    /* WHATSAPP FLOAT */
    .wa-float {
      position: fixed;
      bottom: 28px;
      left: 28px;
      z-index: 300;
      width: 60px;
      height: 60px;
      border-radius: 50%;
      background: #25D366;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 20px rgba(37,211,102,0.45);
      text-decoration: none;
      animation: wa-pulse 2.2s infinite;
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .wa-float:hover {
      transform: scale(1.1);
      box-shadow: 0 6px 28px rgba(37,211,102,0.65);
      animation: none;
    }

    @keyframes wa-pulse {
      0%   { box-shadow: 0 0 0 0 rgba(37,211,102,0.55); }
      70%  { box-shadow: 0 0 0 14px rgba(37,211,102,0); }
      100% { box-shadow: 0 0 0 0 rgba(37,211,102,0); }
    }

    @keyframes wa-shake {
      0%, 60%, 100% { transform: rotate(0deg); }
      65%  { transform: rotate(-15deg); }
      70%  { transform: rotate(15deg); }
      75%  { transform: rotate(-10deg); }
      80%  { transform: rotate(10deg); }
      85%  { transform: rotate(-5deg); }
      90%  { transform: rotate(5deg); }
    }

    .wa-float svg { animation: wa-shake 3.5s ease-in-out infinite; }
    .wa-float:hover svg { animation: none; }

    .wa-float::before {
      content: '💬 שלח הודעה עכשיו';
      position: absolute;
      right: 70px;
      top: 50%;
      transform: translateY(-50%) translateX(8px);
      background: #fff;
      color: #128C7E;
      padding: 0.45rem 0.9rem;
      border-radius: 8px;
      font-size: 0.82rem;
      font-weight: 700;
      white-space: nowrap;
      box-shadow: 0 2px 14px rgba(0,0,0,0.18);
      opacity: 0;
      transition: opacity 0.25s, transform 0.25s;
      pointer-events: none;
    }
    .wa-float:hover::before {
      opacity: 1;
      transform: translateY(-50%) translateX(0);
    }

    @media (max-width: 600px) {
      nav { padding: 0 1.2rem; }
      .nav-links { display: none; }
      .hamburger { display: flex; }
      .articles-grid { grid-template-columns: 1fr; }
      .gallery-grid { grid-template-columns: repeat(2, 1fr); }
      .form-row { grid-template-columns: 1fr; }
      .side-nav { left: 8px; }
      .side-btn { width: 44px; height: 44px; font-size: 1.1rem; }
      .wa-float { bottom: 20px; left: 20px; width: 54px; height: 54px; }
    }

    /* FAQ */
    .faq { padding: 5rem 2rem; border-top: 1px solid var(--border); text-align: center; }
    .faq-tag {
      display: inline-block;
      background: rgba(0,212,255,0.08);
      border: 1px solid rgba(0,212,255,0.25);
      color: var(--accent);
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }
    .faq-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 900;
      margin-bottom: 2.5rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .faq-list { max-width: 700px; margin: 0 auto; text-align: right; display: flex; flex-direction: column; gap: 0.8rem; }
    .faq-item { background: var(--surface); border: 1px solid var(--border); border-radius: 14px; overflow: hidden; transition: border-color 0.2s; }
    .faq-item.open { border-color: rgba(0,212,255,0.35); }
    .faq-q {
      width: 100%;
      background: none;
      border: none;
      color: var(--text);
      font-size: 0.95rem;
      font-weight: 700;
      padding: 1.1rem 1.4rem;
      text-align: right;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      font-family: inherit;
    }
    .faq-icon { font-size: 1.3rem; color: var(--accent); flex-shrink: 0; transition: transform 0.25s; }
    .faq-item.open .faq-icon { transform: rotate(45deg); }
    .faq-a { display: none; padding: 0 1.4rem 1.2rem; color: var(--muted); font-size: 0.9rem; line-height: 1.75; }
    .faq-item.open .faq-a { display: block; }

    /* FOOTER */
    .footer { border-top: 1px solid var(--border); background: #060810; padding: 3.5rem 2rem 0; }
    .footer-inner {
      max-width: 1000px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: 2fr 1fr 1fr;
      gap: 3rem;
      padding-bottom: 3rem;
    }
    .footer-logo { font-size: 1.15rem; font-weight: 900; color: #FFD700; text-shadow: 0 0 14px rgba(255,215,0,0.3); display: block; margin-bottom: 0.6rem; }
    .footer-tagline { color: var(--muted); font-size: 0.85rem; line-height: 1.65; margin-bottom: 1.2rem; }
    .footer-socials { display: flex; gap: 0.6rem; }
    .social-btn {
      width: 38px; height: 38px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--muted);
      display: flex; align-items: center; justify-content: center;
      text-decoration: none;
      transition: border-color 0.2s, color 0.2s, background 0.2s;
    }
    .social-btn:hover { border-color: #FFD700; color: #FFD700; background: rgba(255,215,0,0.08); }
    .footer-links-title { font-size: 0.78rem; font-weight: 700; color: var(--muted); letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 1rem; }
    .footer-col { display: flex; flex-direction: column; gap: 0.55rem; }
    .footer-col a { color: var(--muted); text-decoration: none; font-size: 0.88rem; transition: color 0.2s; }
    .footer-col a:hover { color: #FFD700; }
    .footer-contact-item { color: var(--muted); font-size: 0.88rem; text-decoration: none; display: flex; align-items: center; gap: 0.5rem; }
    a.footer-contact-item:hover { color: #FFD700; }
    .footer-bottom { border-top: 1px solid var(--border); padding: 1.2rem 0; text-align: center; color: var(--muted); font-size: 0.78rem; }
    @media (max-width: 720px) { .footer-inner { grid-template-columns: 1fr; gap: 2rem; } }

    /* LIGHTBOX */
    .lightbox {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 1000;
      background: rgba(0,0,0,0.93);
      align-items: center;
      justify-content: center;
      flex-direction: column;
      padding: 2rem;
      cursor: zoom-out;
    }
    .lightbox.open { display: flex; }
    .lightbox-img {
      max-width: 90vw;
      max-height: 76vh;
      border-radius: 14px;
      object-fit: contain;
      box-shadow: 0 20px 60px rgba(0,0,0,0.6);
      cursor: default;
    }
    .lightbox-close {
      position: absolute;
      top: 1.5rem;
      right: 1.5rem;
      background: rgba(255,255,255,0.1);
      border: 1px solid rgba(255,255,255,0.2);
      color: white;
      width: 42px; height: 42px;
      border-radius: 50%;
      font-size: 1.1rem;
      cursor: pointer;
      display: flex; align-items: center; justify-content: center;
      transition: background 0.2s;
      z-index: 1001;
    }
    .lightbox-close:hover { background: rgba(255,255,255,0.22); }
    .lightbox-caption { margin-top: 1rem; color: rgba(255,255,255,0.65); font-size: 0.9rem; text-align: center; }

    /* PROGRESS BAR */
    .scroll-progress {
      position: fixed;
      top: 0; left: 0;
      height: 3px;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      z-index: 9999;
      width: 0%;
      transition: width 0.08s linear;
      pointer-events: none;
    }

    /* STATS */
    .stats { padding: 3rem 2rem; border-top: 1px solid var(--border); }
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1.2rem;
      max-width: 860px;
      margin: 0 auto;
    }
    .stat-card {
      text-align: center;
      padding: 1.6rem 1rem;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      transition: border-color 0.25s, transform 0.25s;
    }
    .stat-card:hover { border-color: rgba(255,215,0,0.35); transform: translateY(-4px); }
    .stat-num {
      font-size: 2.4rem;
      font-weight: 900;
      background: linear-gradient(135deg, #FFD700, #ff9800);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      line-height: 1;
      margin-bottom: 0.45rem;
    }
    .stat-label { font-size: 0.82rem; color: var(--muted); font-weight: 600; }
    @media (max-width: 600px) { .stats-grid { grid-template-columns: repeat(2, 1fr); } }

    /* GALLERY FILTER */
    .gallery-filters { display: flex; justify-content: center; gap: 0.6rem; flex-wrap: wrap; margin-bottom: 2rem; }
    .filter-btn {
      padding: 0.45rem 1.1rem;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: transparent;
      color: var(--muted);
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      font-family: inherit;
      transition: all 0.2s;
    }
    .filter-btn:hover { border-color: rgba(0,212,255,0.4); color: var(--accent); }
    .filter-btn.active { background: rgba(0,212,255,0.1); border-color: rgba(0,212,255,0.45); color: var(--accent); }
    .gallery-item.hidden { display: none; }

    /* SCROLL REVEAL */
    .reveal { opacity: 0; transform: translateY(28px); transition: opacity 0.55s ease, transform 0.55s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }

    /* BACK TO TOP */
    .back-to-top {
      position: fixed;
      bottom: 28px;
      right: 28px;
      z-index: 300;
      width: 46px; height: 46px;
      border-radius: 12px;
      background: rgba(14,18,32,0.92);
      border: 1px solid var(--border);
      backdrop-filter: blur(10px);
      color: var(--muted);
      font-size: 1.3rem;
      cursor: pointer;
      display: flex; align-items: center; justify-content: center;
      opacity: 0;
      pointer-events: none;
      transform: translateY(10px);
      transition: opacity 0.3s, transform 0.3s, border-color 0.2s, color 0.2s;
    }
    .back-to-top.visible { opacity: 1; pointer-events: all; transform: translateY(0); }
    .back-to-top:hover { border-color: #FFD700; color: #FFD700; }
    @media (max-width: 600px) { .back-to-top { bottom: 20px; right: 20px; } }

    /* DELIVERY BADGE */
    .delivery-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: rgba(37,211,102,0.08);
      border: 1px solid rgba(37,211,102,0.25);
      color: #25D366;
      padding: 0.42rem 1.1rem;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      margin-top: 0.8rem;
    }

    /* WA REVIEWS */
    .wa-reviews { padding: 5rem 2rem; border-top: 1px solid var(--border); text-align: center; }
    .wa-reviews-tag {
      display: inline-block;
      background: rgba(37,211,102,0.08);
      border: 1px solid rgba(37,211,102,0.25);
      color: #25D366;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }
    .wa-reviews-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 900;
      margin-bottom: 0.7rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .wa-reviews-sub { color: var(--muted); font-size: 0.92rem; margin-bottom: 2.5rem; }
    .wa-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.2rem;
      max-width: 960px;
      margin: 0 auto;
      text-align: right;
    }
    .wa-card {
      background: #111b21;
      border: 1px solid rgba(37,211,102,0.15);
      border-radius: 16px;
      padding: 1.2rem;
      transition: border-color 0.25s, transform 0.25s;
    }
    .wa-card:hover { border-color: rgba(37,211,102,0.35); transform: translateY(-4px); }
    .wa-card-header { display: flex; align-items: center; gap: 0.6rem; margin-bottom: 0.9rem; }
    .wa-avatar {
      width: 40px; height: 40px;
      border-radius: 50%;
      background: linear-gradient(135deg, #25D366, #128C7E);
      display: flex; align-items: center; justify-content: center;
      font-size: 0.95rem; font-weight: 700; color: #fff;
      flex-shrink: 0;
    }
    .wa-sender { font-size: 0.88rem; font-weight: 700; color: #e9edef; }
    .wa-time-label { font-size: 0.7rem; color: var(--muted); margin-right: auto; }
    .wa-msg {
      background: #005c4b;
      border-radius: 12px 0 12px 12px;
      padding: 0.8rem 1rem;
      font-size: 0.88rem;
      color: #e9edef;
      line-height: 1.7;
    }
    .wa-ticks { color: #53bdeb; font-size: 0.68rem; text-align: left; margin-top: 0.35rem; }

    /* WA CHECKLIST */
    .wa-checklist {
      max-width: 440px;
      margin: 2.2rem auto 0;
      background: rgba(37,211,102,0.05);
      border: 1px solid rgba(37,211,102,0.2);
      border-radius: 14px;
      padding: 1.3rem 1.6rem;
      text-align: right;
    }
    .wa-checklist-title {
      font-size: 0.85rem;
      font-weight: 700;
      color: #25D366;
      margin-bottom: 0.85rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }
    .wa-checklist ul { list-style: none; display: flex; flex-direction: column; gap: 0.5rem; }
    .wa-checklist li { font-size: 0.85rem; color: var(--muted); display: flex; align-items: center; gap: 0.6rem; }
    .wa-checklist li::before { content: '✓'; color: #25D366; font-weight: 700; flex-shrink: 0; }

    /* VIDEO SECTION */
    .video-section { padding: 5rem 2rem; border-top: 1px solid var(--border); text-align: center; }
    .video-tag {
      display: inline-block;
      background: rgba(124,58,237,0.1);
      border: 1px solid rgba(124,58,237,0.3);
      color: #a78bfa;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }
    .video-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 900;
      margin-bottom: 0.7rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .video-sub { color: var(--muted); font-size: 0.95rem; margin-bottom: 2.5rem; }
    .video-wrapper {
      max-width: 820px;
      margin: 0 auto;
      border-radius: 18px;
      overflow: hidden;
      border: 1px solid var(--border);
      background: var(--surface);
      aspect-ratio: 16/9;
      position: relative;
    }
    .video-wrapper iframe { width: 100%; height: 100%; border: none; display: block; }
    .video-placeholder {
      position: absolute; inset: 0;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center; gap: 1.2rem;
      background: radial-gradient(circle at 50% 40%, rgba(124,58,237,0.08) 0%, transparent 70%);
    }
    .video-play-icon {
      width: 76px; height: 76px;
      border-radius: 50%;
      background: rgba(124,58,237,0.15);
      border: 2px solid rgba(124,58,237,0.45);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.9rem;
      color: #a78bfa;
    }
    .video-placeholder-text { color: var(--muted); font-size: 0.95rem; }
    .video-placeholder-hint { color: rgba(100,116,139,0.55); font-size: 0.78rem; font-style: italic; }

    /* PRICE CALCULATOR */
    .calc { padding: 5rem 2rem; border-top: 1px solid var(--border); text-align: center; }
    .calc-tag {
      display: inline-block;
      background: rgba(255,215,0,0.08);
      border: 1px solid rgba(255,215,0,0.25);
      color: #FFD700;
      padding: 0.35rem 1.1rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-bottom: 1rem;
    }
    .calc-title {
      font-size: clamp(1.6rem, 4vw, 2.4rem);
      font-weight: 900;
      margin-bottom: 0.7rem;
      background: linear-gradient(160deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .calc-sub { color: var(--muted); font-size: 0.95rem; margin-bottom: 2.5rem; }
    .calc-card {
      max-width: 720px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 2.5rem;
      display: grid;
      grid-template-columns: 1fr 200px;
      gap: 2.5rem;
      text-align: right;
    }
    @media (max-width: 680px) { .calc-card { grid-template-columns: 1fr; } }
    .calc-field { margin-bottom: 1.6rem; }
    .calc-field:last-child { margin-bottom: 0; }
    .calc-field label { display: block; font-size: 0.8rem; font-weight: 700; color: var(--muted); margin-bottom: 0.65rem; letter-spacing: 0.04em; text-transform: uppercase; }
    .calc-options { display: flex; gap: 0.5rem; flex-wrap: wrap; }
    .calc-opt {
      padding: 0.55rem 1rem;
      border-radius: 9px;
      border: 1px solid var(--border);
      background: transparent;
      color: var(--muted);
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      font-family: inherit;
      display: flex; flex-direction: column; align-items: center; gap: 2px;
      transition: all 0.18s;
    }
    .calc-opt span { font-size: 0.68rem; font-weight: 400; opacity: 0.7; }
    .calc-opt:hover { border-color: rgba(255,215,0,0.4); color: #FFD700; }
    .calc-opt.active { background: rgba(255,215,0,0.1); border-color: rgba(255,215,0,0.5); color: #FFD700; }
    .calc-qty { display: flex; align-items: center; gap: 1rem; }
    .calc-qty-btn {
      width: 36px; height: 36px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: transparent;
      color: var(--text);
      font-size: 1.2rem;
      cursor: pointer;
      font-family: inherit;
      display: flex; align-items: center; justify-content: center;
      transition: border-color 0.2s, color 0.2s;
    }
    .calc-qty-btn:hover { border-color: rgba(255,215,0,0.4); color: #FFD700; }
    .calc-qty-num { font-size: 1.25rem; font-weight: 700; min-width: 2ch; text-align: center; }
    .calc-result {
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      text-align: center;
      background: rgba(255,215,0,0.04);
      border: 1px solid rgba(255,215,0,0.18);
      border-radius: 14px;
      padding: 1.8rem 1.2rem;
      gap: 0.55rem;
    }
    .calc-result-label { font-size: 0.75rem; color: var(--muted); font-weight: 700; text-transform: uppercase; letter-spacing: 0.08em; }
    .calc-result-price { font-size: 2rem; font-weight: 900; color: #FFD700; text-shadow: 0 0 20px rgba(255,215,0,0.3); line-height: 1; }
    .calc-discount { font-size: 0.75rem; color: #4ade80; font-weight: 600; display: none; }
    .calc-result-note { font-size: 0.72rem; color: var(--muted); line-height: 1.5; }
    .calc-wa-btn {
      display: inline-flex; align-items: center; gap: 0.45rem;
      margin-top: 0.3rem;
      padding: 0.6rem 1.1rem;
      border-radius: 9px;
      background: linear-gradient(135deg, #25D366, #128C7E);
      color: #fff;
      font-size: 0.8rem; font-weight: 700;
      text-decoration: none;
      transition: opacity 0.2s;
      white-space: nowrap;
    }
    .calc-wa-btn:hover { opacity: 0.85; }
  </style>
</head>
<body>

  <div class="scroll-progress" id="scroll-progress"></div>

  <!-- WHATSAPP FLOAT -->
  <a class="wa-float" href="https://wa.me/972553079835?text=%D7%94%D7%99%D7%99%2C%20%D7%90%D7%A0%D7%99%20%D7%9E%D7%A2%D7%95%D7%A0%D7%99%D7%99%D7%9F%20%D7%91%D7%94%D7%93%D7%A4%D7%A1%D7%AA%20%D7%AA%D7%9C%D7%AA%20%D7%9E%D7%99%D7%9E%D7%93" target="_blank" rel="noopener" aria-label="צור קשר בוואטסאפ">
    <svg width="30" height="30" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347zm-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884z"/></svg>
  </a>

  <!-- SIDE NAV -->
  <nav class="side-nav">
    <button class="side-btn active" id="btn-main" onclick="showPage('main')" title="עמוד ראשי">
      🏠<span>ראשי</span>
    </button>
    <button class="side-btn" id="btn-colors" onclick="showPage('colors')" title="צבעים">
      🎨<span>צבעים</span>
    </button>
  </nav>

  <header>
    <nav>
      <a href="#" class="logo" onclick="navTo('main','')">תלת מימד מקום ראשון</a>
      <ul class="nav-links">
        <li><a href="#gallery" onclick="navTo('main','gallery')">🖼️ גלריה</a></li>
        <li><a href="#pricing" onclick="navTo('main','pricing')">💰 מחירון</a></li>
        <li><a href="#reviews" onclick="navTo('main','reviews')">⭐ ביקורות</a></li>
        <li><a href="#faq" onclick="navTo('main','faq')">❓ שאלות</a></li>
      </ul>
      <button class="hamburger" id="hamburger" aria-label="תפריט">
        <span></span><span></span><span></span>
      </button>
    </nav>
  </header>
  <div class="mobile-menu" id="mobile-menu">
    <a href="#gallery" onclick="navTo('main','gallery');closeMobile()">🖼️ גלריה</a>
    <a href="#pricing" onclick="navTo('main','pricing');closeMobile()">💰 מחירון</a>
    <a href="#reviews" onclick="navTo('main','reviews');closeMobile()">⭐ ביקורות</a>
    <a href="#faq" onclick="navTo('main','faq');closeMobile()">❓ שאלות נפוצות</a>
    <a href="#" onclick="showPage('colors');closeMobile();return false;">🎨 צבעים זמינים</a>
  </div>

  <div id="page-main">
  <div class="hero">
    <span class="hero-tag">חנות הדפסות תלת מימד</span>
    <h1>העולם <span>בתלת מימד</span><br />בקצות אצבעותיך</h1>
    <p class="hero-sub">
      מוצרים מודפסים בתלת מימד איכותיים — מעיצוב ועד הדפסה, הכל במקום אחד.
    </p>
    <div class="hero-btns">
      <a href="https://wa.me/972553079835" target="_blank" rel="noopener" class="btn btn-primary">הזמן עכשיו</a>
      <a href="#gallery" class="btn btn-outline">גלה מוצרים</a>
    </div>

    <div class="delivery-badge">⚡ רוב ההזמנות מוכנות תוך 3–5 ימי עסקים</div>

    <a href="https://wa.me/972553079835" target="_blank" rel="noopener" class="phone-link">
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/></svg>
      צור קשר בוואטסאפ
    </a>

    <div class="resource-links">
      <span class="resource-label">מודלים להדפסה:</span>
      <a href="https://makerworld.com" target="_blank" rel="noopener" class="resource-btn">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="12 2 22 8.5 22 15.5 12 22 2 15.5 2 8.5 12 2"/><line x1="12" y1="22" x2="12" y2="15.5"/><polyline points="22 8.5 12 15.5 2 8.5"/></svg>
        MakerWorld
      </a>
      <a href="https://www.thingiverse.com" target="_blank" rel="noopener" class="resource-btn">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
        Thingiverse
      </a>
    </div>
  </div>

  <!-- STATS -->
  <section class="stats">
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-num" data-target="150">0</div>
        <div class="stat-label">לקוחות מרוצים</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" data-target="500">0</div>
        <div class="stat-label">מוצרים הודפסו</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" data-target="3">0</div>
        <div class="stat-label">שנות ניסיון</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" data-target="5">0</div>
        <div class="stat-label">כוכבי דירוג ★</div>
      </div>
    </div>
  </section>

  <!-- HOW IT WORKS -->
  <section class="how">
    <span class="how-tag">תהליך ההזמנה</span>
    <h2 class="how-title">איך זה עובד?</h2>

    <div class="how-steps">

      <div class="how-card">
        <div class="how-num">1</div>
        <div class="how-icon">💬</div>
        <div class="how-card-title">שלח לנו תמונה או רעיון בוואטסאפ</div>
      </div>

      <div class="how-arrow">➜</div>

      <div class="how-card">
        <div class="how-num">2</div>
        <div class="how-icon">⚡</div>
        <div class="how-card-title">קבל הצעת מחיר תוך יום או יומיים</div>
      </div>

      <div class="how-arrow">➜</div>

      <div class="how-card">
        <div class="how-num">3</div>
        <div class="how-icon">📦</div>
        <div class="how-card-title">קבל את המוצר המוכן</div>
      </div>

    </div>
  </section>

  <!-- GALLERY -->
  <section class="gallery" id="gallery">
    <span class="gallery-tag">גלריה</span>
    <h2 class="gallery-title">גלריה</h2>
    <p class="gallery-sub">דוגמאות מעבודות שהדפסנו — החליפו בתמונות אמיתיות שלכם</p>

    <div class="gallery-filters">
      <button class="filter-btn active" onclick="filterGallery('all', this)">הכל</button>
      <button class="filter-btn" onclick="filterGallery('figures', this)">פיגורינות</button>
      <button class="filter-btn" onclick="filterGallery('decorations', this)">קישוטים</button>
      <button class="filter-btn" onclick="filterGallery('statues', this)">פסלים</button>
    </div>

    <div class="gallery-grid">

      <div class="gallery-item">
        <div class="gallery-thumb">
          <img src="https://images.unsplash.com/photo-1610081574260-e61e93e6e1aa?w=600&h=600&fit=crop&q=80" alt="דרקון מודפס" loading="lazy" />
        </div>
        <div class="gallery-info">
          <div class="gallery-name">דרקון מיניאטורה</div>
          <div class="gallery-desc">פיגורינה עם פרטים עדינים</div>
        </div>
      </div>

      <div class="gallery-item">
        <div class="gallery-thumb">
          <img src="https://images.unsplash.com/photo-1776426284678-5f0ac0dd2112?w=600&h=600&fit=crop&q=80" alt="פסל מודפס" loading="lazy" />
        </div>
        <div class="gallery-info">
          <div class="gallery-name">פסל פנטזיה</div>
          <div class="gallery-desc">עיצוב מפורט בתלת מימד</div>
        </div>
      </div>

      <div class="gallery-item">
        <div class="gallery-thumb">
          <img src="https://images.unsplash.com/photo-1744974573252-b437cc3e3507?w=600&h=600&fit=crop&q=80" alt="קישוטים מודפסים" loading="lazy" />
        </div>
        <div class="gallery-info">
          <div class="gallery-name">קישוטים לאירועים</div>
          <div class="gallery-desc">סטים מותאמים לכל אירוע</div>
        </div>
      </div>

      <div class="gallery-item">
        <div class="gallery-thumb">
          <img src="https://images.unsplash.com/photo-1772121034449-e4bace4ca1d5?w=600&h=600&fit=crop&q=80" alt="דמות מודפסת" loading="lazy" />
        </div>
        <div class="gallery-info">
          <div class="gallery-name">דמויות קולקציה</div>
          <div class="gallery-desc">לאספנים ולמתנות</div>
        </div>
      </div>

      <div class="gallery-item">
        <div class="gallery-thumb">
          <img src="https://images.unsplash.com/photo-1767498051835-b5249a2d1daf?w=600&h=600&fit=crop&q=80" alt="עיצוב הלואין מודפס" loading="lazy" />
        </div>
        <div class="gallery-info">
          <div class="gallery-name">עיצוב עונתי</div>
          <div class="gallery-desc">קישוטים לחגים ואירועים</div>
        </div>
      </div>

      <div class="gallery-item">
        <div class="gallery-thumb">
          <img src="https://images.unsplash.com/photo-1776426400619-414d635cb703?w=600&h=600&fit=crop&q=80" alt="פסל מפורט" loading="lazy" />
        </div>
        <div class="gallery-info">
          <div class="gallery-name">פסל אמנותי</div>
          <div class="gallery-desc">עיצוב יחודי לפי בקשה</div>
        </div>
      </div>

    </div>

    <!-- COLORS NOTICE -->
    <div class="colors-notice">
      <span class="colors-notice-icon">🎨</span>
      <span class="colors-notice-text">ניתן להדפיס עד <strong>4 צבעים</strong> בהדפסה אחת</span>
      <button class="colors-notice-btn" onclick="showPage('colors')">לצבעים הזמינים ←</button>
    </div>
  </section>

  <!-- ARTICLES -->
  <section class="articles" id="reviews">
    <span class="articles-tag">ביקורות לקוחות</span>
    <h2 class="articles-title">מה הלקוחות אומרים</h2>
    <p class="articles-sub">חוויות אמיתיות מאנשים שהדפיסו איתנו</p>

    <div class="articles-grid">

      <div class="article-card">
        <div class="article-avatar">נ</div>
        <div class="article-author">נועם כהן</div>
        <div class="article-role">מעצב פנים</div>
        <div class="article-stars">★★★★★</div>
        <p class="article-body">
          הדפסתי כמה פריטים לפרויקט עיצוב פנים — האיכות פשוט מדהימה. הפרטים יצאו חדים וחלקים, בדיוק כמו שביקשתי. ממליץ בחום!
        </p>
      </div>

      <div class="article-card">
        <div class="article-avatar">מ</div>
        <div class="article-author">מיכל לוי</div>
        <div class="article-role">אמנית ויוצרת תוכן</div>
        <div class="article-stars">★★★★★</div>
        <p class="article-body">
          הזמנתי קישוטים מותאמים אישית לאירוע — קיבלתי אותם תוך יומיים! השירות מהיר, אדיב ומקצועי. בטוח אחזור.
        </p>
      </div>

      <div class="article-card">
        <div class="article-avatar">א</div>
        <div class="article-author">אלון שפירא</div>
        <div class="article-role">מהנדס וחובב DIY</div>
        <div class="article-stars">★★★★★</div>
        <p class="article-body">
          ביקשתי חלק חלופי לדגם שאי אפשר יותר למצוא בחנויות. הם עיצבו אותו מאפס על פי המפרט שלי — עבד מושלם מהניסיון הראשון. גאונות.
        </p>
      </div>

    </div>
  </section>

  <!-- WA REVIEWS -->
  <section class="wa-reviews">
    <span class="wa-reviews-tag">ביקורות וואטסאפ</span>
    <h2 class="wa-reviews-title">מה לקוחות כתבו לנו</h2>
    <p class="wa-reviews-sub">הודעות אמיתיות מלקוחות מרוצים</p>

    <div class="wa-grid">

      <div class="wa-card">
        <div class="wa-card-header">
          <div class="wa-avatar">י</div>
          <div>
            <div class="wa-sender">יונתן מ.</div>
          </div>
          <span class="wa-time-label">אתמול, 18:42</span>
        </div>
        <div class="wa-msg">
          וואו האיכות פשוט מדהימה 😍 הדרקון יצא בדיוק כמו שרציתי, הפרטים חדים ממש. תודה רבה!! 🙏🙏
          <div class="wa-ticks">✓✓</div>
        </div>
      </div>

      <div class="wa-card">
        <div class="wa-card-header">
          <div class="wa-avatar">ש</div>
          <div>
            <div class="wa-sender">שירה כ.</div>
          </div>
          <span class="wa-time-label">לפני 3 ימים</span>
        </div>
        <div class="wa-msg">
          קיבלתי את הקישוטים לאירוע תוך יומיים!! הרבה לפני שציפיתי. כל האורחים שאלו מאיפה 😄 בטוח אחזור!
          <div class="wa-ticks">✓✓</div>
        </div>
      </div>

      <div class="wa-card">
        <div class="wa-card-header">
          <div class="wa-avatar">א</div>
          <div>
            <div class="wa-sender">אריאל ד.</div>
          </div>
          <span class="wa-time-label">לפני שבוע</span>
        </div>
        <div class="wa-msg">
          ביקשתי חלק שאי אפשר למצוא בשום מקום — עיצבת אותו לפי המידות שלי ויצא מושלם 👌 עבד מהניסיון הראשון!
          <div class="wa-ticks">✓✓</div>
        </div>
      </div>

    </div>
  </section>

  <!-- PRICING -->
  <section class="pricing" id="pricing">
    <span class="pricing-tag">מחירון</span>
    <h2 class="pricing-title">כמה זה עולה?</h2>

    <div class="pricing-cards">

      <div class="pricing-card">
        <div class="pricing-icon">🎨</div>
        <div class="pricing-name">עיצוב אישי</div>
        <div class="pricing-price">30₪ – 50₪</div>
        <p class="pricing-note">המחיר נקבע לפי החומר, הצורה והגודל.</p>
      </div>

      <div class="pricing-card">
        <div class="pricing-icon">📦</div>
        <div class="pricing-name">פריטים קטנים</div>
        <div class="pricing-price">10₪ – 30₪</div>
      </div>

    </div>
  </section>

  <!-- CALCULATOR -->
  <section class="calc" id="calc">
    <span class="calc-tag">מחשבון מחיר</span>
    <h2 class="calc-title">כמה זה עולה לי?</h2>
    <p class="calc-sub">בחר פרטים וקבל הערכת מחיר מיידית</p>

    <div class="calc-card">
      <div>
        <div class="calc-field">
          <label>גודל המוצר</label>
          <div class="calc-options" id="calc-size">
            <button class="calc-opt active" data-val="small" onclick="selectCalcOpt(this,'calc-size')">קטן<span>עד 5 ס"מ</span></button>
            <button class="calc-opt" data-val="medium" onclick="selectCalcOpt(this,'calc-size')">בינוני<span>5–15 ס"מ</span></button>
            <button class="calc-opt" data-val="large" onclick="selectCalcOpt(this,'calc-size')">גדול<span>מעל 15 ס"מ</span></button>
          </div>
        </div>

        <div class="calc-field">
          <label>מספר צבעים</label>
          <div class="calc-options" id="calc-colors">
            <button class="calc-opt active" data-val="1" onclick="selectCalcOpt(this,'calc-colors')">1</button>
            <button class="calc-opt" data-val="2" onclick="selectCalcOpt(this,'calc-colors')">2</button>
            <button class="calc-opt" data-val="3" onclick="selectCalcOpt(this,'calc-colors')">3</button>
            <button class="calc-opt" data-val="4" onclick="selectCalcOpt(this,'calc-colors')">4</button>
          </div>
        </div>

        <div class="calc-field">
          <label>כמות יחידות</label>
          <div class="calc-qty">
            <button class="calc-qty-btn" onclick="changeQty(-1)">−</button>
            <span class="calc-qty-num" id="calc-qty-val">1</span>
            <button class="calc-qty-btn" onclick="changeQty(1)">+</button>
          </div>
        </div>
      </div>

      <div class="calc-result">
        <div class="calc-result-label">הערכת מחיר</div>
        <div class="calc-result-price" id="calc-price">10 – 25 ₪</div>
        <div class="calc-discount" id="calc-discount"></div>
        <div class="calc-result-note">* המחיר הסופי לפי גודל וחומר מדויקים</div>
        <a href="https://wa.me/972553079835" target="_blank" rel="noopener" class="calc-wa-btn">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347zm-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884z"/></svg>
          הצעת מחיר מדויקת
        </a>
      </div>
    </div>
  </section>

  <!-- PAYMENT -->
  <section class="payment">
    <span class="payment-tag">תשלום</span>
    <h2 class="payment-title">אפשרויות תשלום</h2>
    <p class="payment-sub">אנחנו מקלים עליכם — שלמו בדרך שנוחה לכם</p>

    <div class="payment-methods">
      <div class="payment-badge bit">
        <span class="badge-icon">💳</span>
        <span>ביט (Bit)</span>
      </div>
      <div class="payment-badge" style="border-color:rgba(100,180,255,0.3);background:rgba(100,180,255,0.06);">
        <span class="badge-icon" style="color:#64b4ff;font-size:1.4rem;">📱</span>
        <span>PayBox</span>
      </div>
      <div class="payment-badge" style="border-color:rgba(167,139,250,0.3);background:rgba(167,139,250,0.06);">
        <span class="badge-icon" style="color:#a78bfa;font-size:1.4rem;">🏦</span>
        <span>העברה בנקאית</span>
      </div>
    </div>

    <p class="payment-note">לתשלום בביט או לפרטים נוספים — <a href="https://wa.me/972553079835" target="_blank" rel="noopener" style="color:#FFD700;text-decoration:none;font-weight:700;">צרו קשר בוואטסאפ</a></p>
  </section>

  <!-- FAQ -->
  <section class="faq" id="faq">
    <span class="faq-tag">שאלות נפוצות</span>
    <h2 class="faq-title">שאלות ותשובות</h2>
    <div class="faq-list">

      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">
          כמה זמן לוקח להדפיס?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-a">רוב הפריטים מוכנים תוך 1–3 ימי עסקים, תלוי בגודל ובמורכבות של המוצר.</div>
      </div>

      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">
          איזה פורמט קבצים צריך לשלוח?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-a">אנחנו מקבלים קבצי STL, OBJ, 3MF. אפשר גם לשלוח תמונה או רעיון — ונמצא מודל מתאים.</div>
      </div>

      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">
          מה הגודל המקסימלי שאפשר להדפיס?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-a">שטח ההדפסה המקסימלי הוא 256×256×256 מ"מ. לפריטים גדולים יותר נחלק להדפסות מרובות ונחבר.</div>
      </div>

      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">
          האם אפשר להזמין כמויות?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-a">כן! אנחנו מציעים הנחות על הזמנות גדולות. צרו קשר ונתאים מחיר מיוחד.</div>
      </div>

      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">
          באיזה חומר מדפיסים?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-a">אנחנו מדפיסים ב-PLA — חומר איכותי, חזק ועמיד. לפריטים עם דרישות מיוחדות ניתן לדון בחומרים נוספים.</div>
      </div>

      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">
          מה אם אין לי קובץ — רק רעיון?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-a">אין בעיה! שלחו תמונה, סקיצה, או תיאור בטקסט — ונציע לכם מודל מתאים מהספריות שלנו.</div>
      </div>

    </div>
  </section>

  <!-- QR SECTION -->
  <section class="qr-section">
    <span class="qr-section-tag">סרוק ופנה אלינו</span>
    <h2 class="qr-section-title">סרוק לפתיחת וואטסאפ</h2>
    <p class="qr-section-sub">סרקו עם הטלפון ותגיעו ישירות לצ'אט שלנו</p>
    <div class="qr-box">
      <img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https%3A%2F%2Fwa.me%2F972553079835&color=25D366&bgcolor=0e1220" alt="QR קוד וואטסאפ" />
      <div class="wa-checklist">
      <div class="wa-checklist-title">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="#25D366"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347zm-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884z"/></svg>
        מה לכלול בפנייה לוואטסאפ?
      </div>
      <ul>
        <li>מה רוצים להדפיס (תמונה / תיאור / קובץ STL)</li>
        <li>גודל משוער של המוצר</li>
        <li>צבע מועדף</li>
        <li>כמות יחידות</li>
        <li>תאריך שצריך לקבל (אם יש)</li>
      </ul>
    </div>

    <div class="qr-label">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="#25D366"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347zm-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884z"/></svg>
        055-3079835
      </div>
    </div>
  </section>

  </div><!-- end page-main -->

  <!-- COLORS PAGE -->
  <div id="page-colors">
    <div class="colors-page-header">
      <span class="colors-page-tag">צבעים זמינים</span>
      <h2 class="colors-page-title">בחר את הצבעים שלך</h2>
      <p class="colors-page-sub">ניתן לשלב עד 4 צבעים בהדפסה אחת</p>
    </div>

    <!-- קטגוריה 1 -->
    <div class="color-category">
      <div class="color-category-title">
        <div class="cat-num">1</div>
        <span class="cat-label">קטגוריה 1</span>
        <div class="cat-divider"></div>
      </div>
      <div class="color-swatches">
        <div class="swatch">
          <div class="swatch-circle" style="background:#f5f5f5;border:1.5px solid #555;"></div>
          <span class="swatch-name">לבן</span>
        </div>
        <div class="swatch">
          <div class="swatch-circle" style="background:#757575;"></div>
          <span class="swatch-name">אפור</span>
        </div>
        <div class="swatch">
          <div class="swatch-circle" style="background:#1e88e5;"></div>
          <span class="swatch-name">כחול</span>
        </div>
        <div class="swatch">
          <div class="swatch-circle" style="background:#1a1a1a;border:1.5px solid #444;"></div>
          <span class="swatch-name">שחור</span>
        </div>
        <div class="swatch">
          <div class="swatch-circle" style="background:#e53935;"></div>
          <span class="swatch-name">אדום</span>
        </div>
        <div class="swatch">
          <div class="swatch-circle" style="background:#d0d0d0;border:1.5px solid #555;"></div>
          <span class="swatch-name">אפור בהיר</span>
        </div>
      </div>
    </div>

    <!-- קטגוריה 2 -->
    <div class="color-category">
      <div class="color-category-title">
        <div class="cat-num">2</div>
        <span class="cat-label">קטגוריה 2</span>
        <div class="cat-divider"></div>
      </div>
      <div class="color-swatches">
        <div class="swatch">
          <div class="swatch-circle" style="background:#f06292;"></div>
          <span class="swatch-name">ורוד</span>
        </div>
        <div class="swatch">
          <div class="swatch-circle" style="background:#43a047;"></div>
          <span class="swatch-name">ירוק</span>
        </div>
        <div class="swatch">
          <div class="swatch-circle" style="background:#ff7043;"></div>
          <span class="swatch-name">כתום</span>
        </div>
      </div>
    </div>

  </div>

  <!-- FOOTER -->
  <footer class="footer">
    <div class="footer-inner">
      <div>
        <span class="footer-logo">תלת מימד מקום ראשון</span>
        <p class="footer-tagline">מוצרים מודפסים בתלת מימד איכותיים —<br>מעיצוב ועד הדפסה, הכל במקום אחד.</p>
        <div class="footer-socials">
          <a href="https://wa.me/972553079835" target="_blank" rel="noopener" class="social-btn" title="וואטסאפ">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347zm-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884z"/></svg>
          </a>
          <a href="https://ig.me/m/OmerAll" target="_blank" rel="noopener" class="social-btn" title="אינסטגרם">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
          </a>
        </div>
      </div>
      <div class="footer-col">
        <p class="footer-links-title">ניווט מהיר</p>
        <a href="#gallery" onclick="navTo('main','gallery')">גלריה</a>
        <a href="#pricing" onclick="navTo('main','pricing')">מחירון</a>
        <a href="#reviews" onclick="navTo('main','reviews')">ביקורות</a>
        <a href="#faq" onclick="navTo('main','faq')">שאלות נפוצות</a>
        <a href="#" onclick="showPage('colors');return false;">צבעים זמינים</a>
      </div>
      <div class="footer-col">
        <p class="footer-links-title">יצירת קשר</p>
        <a href="https://wa.me/972553079835" target="_blank" rel="noopener" class="footer-contact-item">📱 055-3079835</a>
        <span class="footer-contact-item">🕐 ראשון–שישי, 09:00–20:00</span>
        <span class="footer-contact-item">📍 ישראל</span>
        <a href="https://makerworld.com" target="_blank" rel="noopener" class="footer-contact-item" style="margin-top:0.4rem;">🌐 MakerWorld</a>
        <a href="https://www.thingiverse.com" target="_blank" rel="noopener" class="footer-contact-item">🌐 Thingiverse</a>
      </div>
    </div>
    <div class="footer-bottom">
      © 2025 תלת מימד מקום ראשון. כל הזכויות שמורות.
    </div>
  </footer>

  <button class="back-to-top" id="back-to-top" onclick="window.scrollTo({top:0,behavior:'smooth'})" title="חזור למעלה">↑</button>

  <!-- LIGHTBOX -->
  <div id="lightbox" class="lightbox" onclick="closeLightbox()">
    <button class="lightbox-close" onclick="closeLightbox()">✕</button>
    <img id="lightbox-img" class="lightbox-img" src="" alt="" onclick="event.stopPropagation()" />
    <div id="lightbox-caption" class="lightbox-caption"></div>
  </div>

  <script>
    // ── Page switching ──
    function showPage(page) {
      document.getElementById('page-main').style.display   = page === 'main'   ? 'block' : 'none';
      document.getElementById('page-colors').style.display = page === 'colors' ? 'block' : 'none';
      document.getElementById('btn-main').classList.toggle('active',   page === 'main');
      document.getElementById('btn-colors').classList.toggle('active', page === 'colors');
      window.scrollTo(0, 0);
    }

    function navTo(page, id) {
      showPage(page);
      if (id) {
        setTimeout(() => {
          const el = document.getElementById(id);
          if (el) el.scrollIntoView({ behavior: 'smooth' });
        }, 50);
      }
    }

    // ── Progress bar + Back to top ──
    const progressBar = document.getElementById('scroll-progress');
    const backToTop   = document.getElementById('back-to-top');
    window.addEventListener('scroll', () => {
      const scrolled  = window.scrollY;
      const maxScroll = document.documentElement.scrollHeight - window.innerHeight;
      progressBar.style.width = (maxScroll > 0 ? scrolled / maxScroll * 100 : 0) + '%';
      backToTop.classList.toggle('visible', scrolled > 400);
    }, { passive: true });

    // ── Stats counter ──
    const statsObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (!entry.isIntersecting || entry.target.dataset.counted) return;
        entry.target.dataset.counted = '1';
        const target = parseInt(entry.target.dataset.target);
        const suffix = target >= 100 ? '+' : target === 5 ? '/5' : '';
        const duration = 1400;
        const steps = 60;
        const stepVal = target / steps;
        let current = 0, tick = 0;
        const timer = setInterval(() => {
          tick++;
          current = Math.min(Math.round(stepVal * tick), target);
          entry.target.textContent = current + suffix;
          if (current >= target) clearInterval(timer);
        }, duration / steps);
      });
    }, { threshold: 0.5 });
    document.querySelectorAll('.stat-num[data-target]').forEach(el => statsObserver.observe(el));

    // ── Gallery filter ──
    const categoryMap = {
      'דרקון מיניאטורה': 'figures',
      'פסל פנטזיה': 'statues',
      'קישוטים לאירועים': 'decorations',
      'דמויות קולקציה': 'figures',
      'עיצוב עונתי': 'decorations',
      'פסל אמנותי': 'statues'
    };
    document.querySelectorAll('.gallery-item').forEach(item => {
      const name = item.querySelector('.gallery-name')?.textContent;
      if (name && categoryMap[name]) item.dataset.category = categoryMap[name];
    });
    function filterGallery(cat, btn) {
      document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      document.querySelectorAll('.gallery-item').forEach(item => {
        item.classList.toggle('hidden', cat !== 'all' && item.dataset.category !== cat);
      });
    }

    // ── Scroll reveal ──
    const revealObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          revealObserver.unobserve(entry.target);
        }
      });
    }, { threshold: 0.08 });
    document.querySelectorAll(
      '.how-card, .article-card, .pricing-card, .payment-badge, .stat-card, .faq-item, .gallery-item, .qr-box'
    ).forEach((el, i) => {
      el.classList.add('reveal');
      el.style.transitionDelay = (i % 4 * 0.08) + 's';
      revealObserver.observe(el);
    });

    // ── Hamburger ──
    const hamburger = document.getElementById('hamburger');
    const mobileMenu = document.getElementById('mobile-menu');
    hamburger.addEventListener('click', () => {
      hamburger.classList.toggle('open');
      mobileMenu.classList.toggle('open');
    });
    function closeMobile() {
      hamburger.classList.remove('open');
      mobileMenu.classList.remove('open');
    }

    // ── FAQ accordion ──
    function toggleFaq(btn) {
      const item = btn.closest('.faq-item');
      const isOpen = item.classList.contains('open');
      document.querySelectorAll('.faq-item.open').forEach(i => i.classList.remove('open'));
      if (!isOpen) item.classList.add('open');
    }

    // ── Lightbox ──
    function openLightbox(src, caption) {
      document.getElementById('lightbox-img').src = src;
      document.getElementById('lightbox-caption').textContent = caption || '';
      document.getElementById('lightbox').classList.add('open');
      document.body.style.overflow = 'hidden';
    }
    function closeLightbox() {
      document.getElementById('lightbox').classList.remove('open');
      document.body.style.overflow = '';
    }
    document.querySelectorAll('.gallery-item').forEach(item => {
      item.style.cursor = 'zoom-in';
      item.addEventListener('click', () => {
        const img = item.querySelector('img');
        const name = item.querySelector('.gallery-name')?.textContent || '';
        const desc = item.querySelector('.gallery-desc')?.textContent || '';
        if (img) openLightbox(img.src, name + (desc ? ' — ' + desc : ''));
      });
    });
    document.addEventListener('keydown', e => { if (e.key === 'Escape') closeLightbox(); });

    // ── Price calculator ──
    const PRICES = { small: [10,25], medium: [20,45], large: [40,75] };
    let calcQty = 1;

    function selectCalcOpt(btn, groupId) {
      document.querySelectorAll('#' + groupId + ' .calc-opt').forEach(function(b) {
        b.classList.remove('active');
      });
      btn.classList.add('active');
      calcUpdate();
    }

    function calcUpdate() {
      var sizeEl   = document.querySelector('#calc-size .calc-opt.active');
      var colorsEl = document.querySelector('#calc-colors .calc-opt.active');
      var size     = sizeEl   ? sizeEl.dataset.val   : 'small';
      var colors   = colorsEl ? parseInt(colorsEl.dataset.val) : 1;

      var colorMult   = 1 + (colors - 1) * 0.15;
      var qtyDiscount = calcQty >= 6 ? 0.85 : calcQty >= 3 ? 0.90 : 1;
      var baseMin = PRICES[size][0];
      var baseMax = PRICES[size][1];
      var min = Math.round(baseMin * colorMult * calcQty * qtyDiscount);
      var max = Math.round(baseMax * colorMult * calcQty * qtyDiscount);

      document.getElementById('calc-price').textContent = min + ' – ' + max + ' ₪';

      var disc = document.getElementById('calc-discount');
      if (calcQty >= 6) {
        disc.textContent = '✓ הנחת כמות 15% כלולה';
        disc.style.display = 'block';
      } else if (calcQty >= 3) {
        disc.textContent = '✓ הנחת כמות 10% כלולה';
        disc.style.display = 'block';
      } else {
        disc.style.display = 'none';
      }
    }

    function changeQty(delta) {
      calcQty = Math.max(1, Math.min(20, calcQty + delta));
      document.getElementById('calc-qty-val').textContent = calcQty;
      calcUpdate();
    }

    // ── YouTube video ──
    // כדי להוסיף סרטון: העתק את ה-ID מהלינק של YouTube
    // לדוגמה: youtube.com/watch?v=ABC123xyz → הכנס "ABC123xyz" בין הגרשיים
    var YOUTUBE_ID = '';  // ← הכנס כאן את ה-ID של הסרטון שלך
    if (YOUTUBE_ID) {
      var vw = document.querySelector('.video-wrapper');
      if (vw) vw.innerHTML = '<iframe src="https://www.youtube.com/embed/' + YOUTUBE_ID + '?autoplay=0&rel=0" allowfullscreen allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"></iframe>';
    }

    // ── Order form → WhatsApp ──
    function submitOrder(e) {
      e.preventDefault();
      const name  = document.getElementById('order-name').value.trim();
      const phone = document.getElementById('order-phone').value.trim();
      const type  = document.getElementById('order-type').value;
      const size  = document.getElementById('order-size').value;
      const color = document.getElementById('order-color').value;
      const notes = document.getElementById('order-notes').value.trim();

      let msg = `היי! אני ${name}`;
      if (phone) msg += ` (${phone})`;
      msg += `\n\nרוצה להזמין הדפסת תלת מימד:`;
      if (type) msg += `\n📦 סוג: ${type}`;
      msg += `\n📐 גודל: ${size}`;
      msg += `\n🎨 צבע: ${color}`;
      if (notes) msg += `\n\n💬 הערות: ${notes}`;
      msg += `\n\nאשמח לקבל הצעת מחיר 🙏`;

      window.open(`https://wa.me/972553079835?text=${encodeURIComponent(msg)}`, '_blank');
    }
  </script>

</body>
</html>
