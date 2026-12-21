
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hind.fitness | تدريب نسائي وتغذية</title>
  <style>
    :root { --bg: #faf8f6; --card: #ffffff; --text: #222; --accent: #b86b52; }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, sans-serif; }
    body { background: var(--bg); color: var(--text); line-height: 1.6; }
    header { display: flex; justify-content: space-between; align-items: center; padding: 18px 6%; background: var(--card); box-shadow: 0 2px 10px rgba(0,0,0,.04); position: sticky; top: 0; z-index: 10; }
    nav a { margin-right: 18px; text-decoration: none; color: var(--text); font-weight: 500; }
    .hero { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; padding: 50px 6%; gap: 30px; }
    .hero-text { flex: 1; min-width: 280px; }
    .hero-text h1 { font-size: 2.2rem; margin: 12px 0; }
    .hero-text span { color: var(--accent); }
    .btn { display: inline-block; background: var(--accent); color: #fff; padding: 12px 24px; border-radius: 10px; text-decoration: none; margin-top: 16px; border: none; cursor: pointer; }
    /* ضبط مقاس وموضع صورة الواجهة لتنزيل الرأس قليلاً */
    .hero-img { width: 340px; height: 420px; border-radius: 24px; overflow: hidden; box-shadow: 0 15px 35px rgba(0,0,0,.1); }
    .hero-img img { width: 100%; height: 100%; object-fit: cover; object-position: center 22%; }
    section { padding: 50px 6%; }
    h2 { text-align: center; margin-bottom: 30px; font-size: 1.8rem; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; perspective: 1000px; }
    .card { background: var(--card); padding: 24px; border-radius: 16px; box-shadow: 0 6px 20px rgba(0,0,0,.05); transition: transform .35s ease, box-shadow .35s ease; transform-style: preserve-3d; }
    /* حركة ثلاثية الأبعاد عند التمرير والضغط */
    .card:hover { transform: translateY(-6px) rotateX(6deg) rotateY(-6deg); box-shadow: 0 18px 30px rgba(0,0,0,.12); }
    .card:active { transform: scale(.96) rotateX(12deg) rotateY(8deg); }
    .cert-thumb { width: 100%; height: 160px; object-fit: cover; border-radius: 10px; margin-bottom: 12px; }
    .calc { max-width: 480px; margin: auto; background: var(--card); padding: 28px; border-radius: 18px; box-shadow: 0 8px 25px rgba(0,0,0,.06); }
    .calc input, .calc select { width: 100%; padding: 10px; margin: 8px 0 16px; border: 1px solid #ddd; border-radius: 8px; }
    footer { text-align: center; padding: 30px; background: #eee8e2; margin-top: 40px; }
  </style>
</head>
<body>

<header>
  <strong>Hind.fitness</strong>
  <nav>
    <a href="#services">الخدمات</a>
    <a href="#certificates">الشهادات</a>
    <a href="#calculator">حاسبة السعرات</a>
  </nav>
</header>

<div class="hero">
  <div class="hero-text">
    <p>تدريب • تغذية • صحة المرأة</p>
    <h1>قوة جسمك تبدأ من <span>فهم احتياجه</span></h1>
    <p>برامج علمية لنحت الجسم، بناء القوة، وتحسين القوام بتدرّج يناسب مستواك.</p>
    <a href="#calculator" class="btn">احسبي احتياجك مجاناً</a>
  </div>
  <div class="hero-img">
    <img src="assets/coach-hind.jpg" alt="Coach Hind" />
  </div>
</div>

<section id="services">
  <h2>مسارات التدريب</h2>
  <div class="grid">
    <div class="card"><h3>نحت الجسم للنساء</h3><p>تمارين مقاومة لتناسق العضلات وبناء القوة.</p></div>
    <div class="card"><h3>التغذية حسب الهدف</h3><p>خطط مرنة لخسارة الدهون أو بناء العضلات.</p></div>
    <div class="card"><h3>صحة المرأة</h3><p>تأهيل الجذع وما بعد الولادة وتمارين قاع الحوض.</p></div>
  </div>
</section>

<section id="certificates">
  <h2>الشهادات المعتمدة</h2>
  <div class="grid">
    <div class="card">
      <img src="assets/cer-1.jpg" class="cert-thumb" alt="شهادة 1" />
      <h3>الشهادة المعتمدة 1</h3>
      <a href="assets/cer-1.jpg" target="_blank" class="btn">عرض الشهادة ↗</a>
    </div>
    <div class="card">
      <img src="assets/cer-2.jpg" class="cert-thumb" alt="شهادة 2" />
      <h3>الشهادة المعتمدة 2</h3>
      <a href="assets/cer-2.jpg" target="_blank" class="btn">عرض الشهادة ↗</a>
    </div>
    <div class="card">
      <h3>الشهادة المعتمدة 3 (PDF)</h3>
      <p>وثيقة اعتماد رسمية بصيغة PDF.</p>
      <a href="assets/cer-3.pdf" target="_blank" class="btn">فتح الملف ↗</a>
    </div>
    <div class="card">
      <h3>الشهادة المعتمدة 4 (PDF)</h3>
      <p>وثيقة اعتماد رسمية بصيغة PDF.</p>
      <a href="assets/cer-4.pdf" target="_blank" class="btn">فتح الملف ↗</a>
    </div>
    <div class="card">
      <h3>الشهادة المعتمدة 5 (PDF)</h3>
      <p>وثيقة اعتماد رسمية بصيغة PDF.</p>
      <a href="assets/cer-5.pdf" target="_blank" class="btn">فتح الملف ↗</a>
    </div>
  </div>
</section>

<section id="calculator">
  <h2>حاسبة السعرات التقديرية</h2>
  <div class="calc">
    <label>الوزن (كغ)</label><input type="number" id="w" placeholder="65" />
    <label>الطول (سم)</label><input type="number" id="h" placeholder="165" />
    <label>العمر (سنة)</label><input type="number" id="a" placeholder="28" />
    <label>النشاط</label>
    <select id="act">
      <option value="1.2">قليل الحركة</option>
      <option value="1.375">نشاط خفيف</option>
      <option value="1.55">نشاط متوسط</option>
    </select>
    <button class="btn" onclick="calcCal()">احسبي الآن</button>
    <p id="res" style="margin-top:15px;font-weight:bold;"></p>
  </div>
</section>

<footer>© Hind.fitness — جميع الحقوق محفوظة</footer>

<script>
  function calcCal() {
    const w = +document.getElementById('w').value, h = +document.getElementById('h').value, a = +document.getElementById('a').value, act = +document.getElementById('act').value;
    if (!w || !h || !a) return;
    const cal = Math.round(((10 * w) + (6.25 * h) - (5 * a) - 161) * act);
    document.getElementById('res').innerText = "احتياجك اليومي التقريبي: " + cal + " سعرة حرارية";
  }
</script>
</body>
</html>
