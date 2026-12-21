<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hind.fitness | تدريب نسائي وتغذية ونحت الجسم بمنهج علمي</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #140f12;
      --bg-card: #1f171c;
      --bg-card-hover: #291e25;
      --sunrise-1: #ff7e5f;
      --sunrise-2: #feb47b;
      --rose-gold: #e8a598;
      --text-main: #fdf8f6;
      --text-muted: #cbbab5;
      --border-soft: rgba(254, 180, 123, 0.18);
      --gradient-sunrise: linear-gradient(135deg, #ff7e5f 0%, #feb47b 100%);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Cairo', sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-main);
      line-height: 1.7;
      overflow-x: hidden;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    .container {
      width: 90%;
      max-width: 1180px;
      margin: 0 auto;
    }

    /* الشريط العلوي */
    header {
      position: sticky;
      top: 0;
      z-index: 1000;
      background: rgba(20, 15, 18, 0.88);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-soft);
    }

    .nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 0;
    }

    .logo {
      font-size: 1.5rem;
      font-weight: 800;
      background: var(--gradient-sunrise);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .nav-links {
      display: flex;
      gap: 24px;
      list-style: none;
      align-items: center;
    }

    .nav-links a {
      font-size: 0.95rem;
      color: var(--text-muted);
      transition: color 0.3s;
    }

    .nav-links a:hover {
      color: var(--sunrise-2);
    }

    .btn-primary {
      display: inline-block;
      background: var(--gradient-sunrise);
      color: #1a0f12;
      font-weight: 700;
      padding: 12px 26px;
      border-radius: 50px;
      border: none;
      cursor: pointer;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
      box-shadow: 0 8px 25px rgba(255, 126, 95, 0.3);
    }

    .btn-primary:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 30px rgba(255, 126, 95, 0.45);
    }

    .btn-outline {
      display: inline-block;
      border: 1px solid var(--sunrise-2);
      color: var(--sunrise-2);
      font-weight: 600;
      padding: 11px 24px;
      border-radius: 50px;
      transition: all 0.3s ease;
    }

    .btn-outline:hover {
      background: rgba(254, 180, 123, 0.12);
      transform: translateY(-2px);
    }

    /* قسم الواجهة الرئيسية + مقاس الصورة الاحترافي */
    .hero {
      padding: 70px 0 80px;
      background: radial-gradient(circle at top left, rgba(255, 126, 95, 0.14), transparent 50%);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 48px;
      align-items: center;
    }

    .badge {
      display: inline-block;
      padding: 6px 16px;
      border-radius: 50px;
      background: rgba(255, 126, 95, 0.12);
      border: 1px solid var(--border-soft);
      color: var(--sunrise-2);
      font-size: 0.88rem;
      font-weight: 600;
      margin-bottom: 16px;
    }

    .hero h1 {
      font-size: clamp(2rem, 4vw, 3.1rem);
      font-weight: 800;
      line-height: 1.3;
      margin-bottom: 18px;
    }

    .hero h1 span {
      background: var(--gradient-sunrise);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero p {
      color: var(--text-muted);
      font-size: 1.08rem;
      margin-bottom: 28px;
      max-width: 560px;
    }

    .hero-actions {
      display: flex;
      gap: 14px;
      flex-wrap: wrap;
    }

    /* إطار صورة الواجهة بمقاس المهندسين والبورتريه الاحترافي (4:5) */
    .hero-image-wrapper {
      position: relative;
      max-width: 390px;
      width: 100%;
      margin: 0 auto;
    }

    .hero-image-wrapper::before {
      content: "";
      position: absolute;
      inset: -10px;
      border-radius: 28px;
      background: var(--gradient-sunrise);
      opacity: 0.35;
      filter: blur(18px);
      z-index: 0;
    }

    .coach-frame {
      position: relative;
      z-index: 1;
      width: 100%;
      aspect-ratio: 4 / 5;
      border-radius: 24px;
      overflow: hidden;
      border: 2px solid rgba(254, 180, 123, 0.35);
      background: var(--bg-card);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }

    .coach-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center top;
      display: block;
      transition: transform 0.5s ease;
    }

    .coach-frame:hover img {
      transform: scale(1.03);
    }

    /* العناوين العامة للأقسام */
    section {
      padding: 75px 0;
    }

    .section-header {
      text-align: center;
      max-width: 680px;
      margin: 0 auto 48px;
    }

    .section-header span {
      color: var(--sunrise-2);
      font-size: 0.9rem;
      font-weight: 700;
      display: block;
      margin-bottom: 8px;
    }

    .section-header h2 {
      font-size: clamp(1.7rem, 3vw, 2.3rem);
      margin-bottom: 12px;
    }

    .section-header p {
      color: var(--text-muted);
    }

    /* الخدمات */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 24px;
    }

    .service-card {
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: 20px;
      padding: 28px;
      transition: transform 0.3s ease, border-color 0.3s ease;
    }

    .service-card:hover {
      transform: translateY(-6px);
      border-color: var(--sunrise-1);
    }

    .service-icon {
      font-size: 1.6rem;
      color: var(--sunrise-2);
      margin-bottom: 14px;
      display: inline-block;
    }

    .service-card h3 {
      font-size: 1.2rem;
      margin-bottom: 10px;
    }

    .service-card p {
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    /* قسم الشهادات المعتمدة بحركة ثلاثية الأبعاد 3D */
    .certs-section {
      background: linear-gradient(180deg, rgba(255,126,95,0.04) 0%, rgba(20,15,18,0) 100%);
    }

    .certs-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 28px;
      perspective: 1200px;
    }

    .cert-card-3d {
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: 22px;
      padding: 22px;
      transform-style: preserve-3d;
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.3s ease, border-color 0.3s ease;
      cursor: pointer;
      position: relative;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: 0 14px 35px rgba(0, 0, 0, 0.35);
      user-select: none;
    }

    .cert-card-3d:hover {
      border-color: var(--sunrise-2);
      box-shadow: 0 22px 45px rgba(255, 126, 95, 0.18);
    }

    /* حركة الانضغاط والانقلاب ثلاثي الأبعاد عند النقر */
    .cert-card-3d.is-pressed {
      transform: scale(0.95) rotateX(12deg) rotateY(-12deg) !important;
      box-shadow: 0 6px 18px rgba(255, 126, 95, 0.35);
    }

    .cert-preview {
      width: 100%;
      aspect-ratio: 4 / 3;
      border-radius: 14px;
      overflow: hidden;
      margin-bottom: 18px;
      background: #140f12;
      border: 1px solid rgba(255, 255, 255, 0.08);
      display: flex;
      align-items: center;
      justify-content: center;
      transform: translateZ(20px);
    }

    .cert-preview img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .pdf-badge-box {
      text-align: center;
      padding: 20px;
    }

    .pdf-badge-box span {
      display: inline-block;
      font-size: 2.5rem;
      margin-bottom: 8px;
    }

    .pdf-badge-box small {
      display: block;
      color: var(--sunrise-2);
      font-weight: 700;
      letter-spacing: 1px;
    }

    .cert-body {
      transform: translateZ(30px);
    }

    .cert-tag {
      display: inline-block;
      font-size: 0.78rem;
      padding: 3px 10px;
      border-radius: 20px;
      background: rgba(254, 180, 123, 0.14);
      color: var(--sunrise-2);
      margin-bottom: 8px;
      font-weight: 600;
    }

    .cert-body h3 {
      font-size: 1.12rem;
      margin-bottom: 6px;
    }

    .cert-body p {
      font-size: 0.9rem;
      color: var(--text-muted);
      margin-bottom: 16px;
    }

    .cert-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 100%;
      padding: 10px 16px;
      border-radius: 12px;
      background: rgba(255, 126, 95, 0.12);
      border: 1px solid var(--border-soft);
      color: var(--sunrise-2);
      font-weight: 700;
      font-size: 0.92rem;
      transition: all 0.25s ease;
      transform: translateZ(35px);
    }

    .cert-card-3d:hover .cert-btn {
      background: var(--gradient-sunrise);
      color: #1a0f12;
    }

    /* حاسبة السعرات */
    .calc-box {
      max-width: 680px;
      margin: 0 auto;
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: 24px;
      padding: 32px;
    }

    .calc-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 16px;
      margin-bottom: 20px;
    }

    .form-group label {
      display: block;
      font-size: 0.9rem;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .form-group input,
    .form-group select {
      width: 100%;
