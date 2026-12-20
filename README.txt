<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#172d49">
<meta name="description" content="Hind.fitness - تدريب وتغذية ونحت الجسم وصحة المرأة بمنهج علمي.">
<title>Hind.fitness | نحت أنثوي بمنهج علمي</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Alexandria:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root{
--navy:#172d49;
--blue:#397ca8;
--sky:#dceef6;
--burgundy:#873e50;
--paper:#f7fafc;
--ink:#34434f;
--muted:#718796;
--white:#fff;
--line:#d9e6ec;
--shadow:0 15px 40px rgba(23,45,73,.10);
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
margin:0;background:var(--paper);color:var(--ink);
font-family:'Alexandria',Tahoma,sans-serif;line-height:1.9
}
a{text-decoration:none;color:inherit}
button{font:inherit;cursor:pointer}
.container{width:min(1160px,calc(100% - 36px));margin:auto}
.topline{height:4px;background:linear-gradient(90deg,var(--burgundy),var(--blue),var(--sky))}
header{
position:sticky;top:0;z-index:20;
background:rgba(247,250,252,.96);
backdrop-filter:blur(15px);
border-bottom:1px solid var(--line)
}
nav{
min-height:75px;display:flex;align-items:center;
justify-content:space-between;gap:20px
}
.logo{font-size:25px;font-weight:800;color:var(--navy);direction:ltr}
.logo span{color:var(--burgundy)}
.links{display:flex;gap:20px;font-size:13px;color:var(--navy)}
.links a:hover{color:var(--burgundy)}
.btn{
display:inline-flex;justify-content:center;align-items:center;
border:0;border-radius:30px;padding:12px 23px;
background:var(--burgundy);color:white;font-weight:700;
transition:.2s;box-shadow:0 8px 20px rgba(135,62,80,.18)
}
.btn:hover{transform:translateY(-3px)}
.btn.blue{background:var(--navy)}
.btn.light{background:var(--sky);color:var(--navy)}
.menu{display:none}
.hero{padding:75px 0}
.hero-grid{
display:grid;grid-template-columns:1fr 1fr;
gap:60px;align-items:center
}
.photo-wrap{position:relative;max-width:430px}
.photo{
height:520px;border-radius:48% 48% 25px 25px;
overflow:hidden;background:var(--sky);box-shadow:var(--shadow);
border:1px solid var(--line)
}
.photo img{width:100%;height:100%;object-fit:cover}
.eyebrow{color:var(--blue);font-weight:700;font-size:13px}
h1,h2,h3{color:var(--navy);line-height:1.5}
h1{font-size:clamp(34px,5vw,58px);margin:15px 0}
h1 span{color:var(--burgundy)}
.hero p{color:#617481;font-size:15px}
.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:25px}
section{padding:70px 0}
.soft{background:linear-gradient(130deg,#edf6fa,#f8fbfd)}
.heading{text-align:center;max-width:700px;margin:0 auto 38px}
.heading h2{font-size:29px;margin:8px 0}
.heading p{color:var(--muted);font-size:14px}
.stroke{width:100px;border-top:2px solid var(--burgundy);border-radius:50%;margin:15px auto}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.card{
background:white;border:1px solid var(--line);
border-radius:23px;padding:25px;
box-shadow:0 8px 25px rgba(23,45,73,.05);
transition:.25s
}
.card:hover{transform:translateY(-5px);box-shadow:var(--shadow)}
.card-icon{
width:52px;height:52px;border-radius:16px;
background:var(--sky);display:grid;place-items:center;
font-size:25px;color:var(--blue);margin-bottom:15px
}
.card h3{font-size:17px;margin:5px 0}
.card p{font-size:13px;color:var(--muted)}
.product-card{overflow:hidden;padding:0;display:flex;flex-direction:column}
.product-art{
height:175px;display:grid;place-items:center;
background:linear-gradient(135deg,#dceef6,#eee4e9);
font-size:54px;color:var(--burgundy)
}
.product-info{padding:23px;display:flex;flex-direction:column;flex:1}
.product-info .btn{margin-top:auto}
.tag{
display:inline-block;background:#f5e9ed;color:var(--burgundy);
border-radius:20px;padding:4px 12px;font-size:11px;
width:max-content
}
.price{font-size:19px;font-weight:800;color:var(--burgundy);margin:12px 0}
.coming{font-size:11px;color:var(--muted);margin-bottom:16px}
.details{
margin:0 0 18px;background:#f7fafc;
border:1px solid var(--line);border-radius:14px;padding:12px
}
.details summary{cursor:pointer;color:var(--navy);font-size:12px;font-weight:700}
.details ul{padding-right:18px;color:var(--muted);font-size:12px;margin-bottom:0}
.split{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.panel{
background:white;padding:30px;border-radius:25px;
border:1px solid var(--line);box-shadow:var(--shadow)
}
.checklist{list-style:none;padding:0}
.checklist li{padding:7px 0;font-size:14px}
.checklist li:before{content:"✓";color:var(--burgundy);font-weight:bold;margin-left:10px}
.calculator{
background:var(--navy);color:white;border-radius:28px;padding:30px
}
.calculator h2{color:white}
.calculator p{color:#d2e0e9;font-size:13px}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:13px}
label{display:block;font-size:12px;margin-bottom:5px}
input,select{
width:100%;padding:12px;border-radius:12px;
border:1px solid var(--line);background:white;font:inherit
}
.calculator button{margin-top:18px;background:var(--sky);color:var(--navy)}
.result{
display:none;margin-top:18px;padding:17px;
background:#ffffff18;border-radius:15px
}
.result strong{font-size:22px;color:var(--sky)}
.faq{max-width:800px;margin:auto}
details.faq-item{
background:white;border:1px solid var(--line);
border-radius:15px;padding:17px;margin:10px 0
}
details.faq-item summary{cursor:pointer;font-weight:700;color:var(--navy)}
details.faq-item p{font-size:13px;color:var(--muted)}
.cta{
background:linear-gradient(120deg,var(--navy),#244f70);
color:white;text-align:center;border-radius:30px;padding:45px 20px
}
.cta h2{color:white}
.cta p{color:#dceef6}
footer{background:#12253d;color:#dce7ed;padding:40px 0}
footer .logo{color:white}
.footer-bottom{border-top:1px solid #ffffff25;margin-top:25px;padding-top:15px;font-size:12px}
.notice{
background:#fff;border:1px solid var(--line);
padding:16px;border-radius:15px;text-align:center;
color:var(--muted);font-size:12px;margin-top:25px
}
@media(max-width:800px){
.links{gap:10px;font-size:11px}
.hero-grid{gap:25px}
.photo{height:420px}
.grid{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:600px){
nav{min-height:65px}
.menu{display:block;background:white;border:1px solid var(--line);padding:8px 13px;border-radius:10px}
.links{
display:none;position:absolute;top:65px;right:0;left:0;
background:var(--paper);padding:20px;
flex-direction:column;border-bottom:1px solid var(--line)
}
.links.open{display:flex}
nav>.btn{display:none}
.hero{padding:40px 0}
.hero-grid,.split{grid-template-columns:1fr}
.hero-copy{order:1}
.photo-wrap{order:2;margin:auto;width:90%}
.photo{height:390px}
.grid{grid-template-columns:1fr}
section{padding:50px 0}
.form-grid{grid-template-columns:1fr}
}
</style>
</head>

<body>
<div class="topline"></div>

<header>
<div class="container">
<nav>
<a class="logo" href="#home">Hind<span>.</span>fitness</a>
<button class="menu" id="menuBtn" aria-label="فتح القائمة">☰</button>
<div class="links" id="navLinks">
<a href="#services">الخدمات</a>
<a href="#store">المتجر</a>
<a href="#women">صحة المرأة</a>
<a href="#calculator">حاسبة السعرات</a>
<a href="#contact">تواصل معنا</a>
</div>
<a class="btn" href="#store">تسوقي الآن</a>
</nav>
</div>
</header>

<main>
<section class="hero" id="home">
<div class="container hero-grid">
<div class="photo-wrap">
<div class="photo">
<img src="assets/coach-hind.jpg" alt="Coach Hind" onerror="this.style.display='none';this.parentElement.innerHTML='<div style=&quot;height:100%;display:grid;place-items:center;color:#397ca8;font-size:22px&quot;>Coach Hind</div>';">
</div>
</div>
<div class="hero-copy">
<span class="eyebrow">تدريب • تغذية • صحة المرأة</span>
<h1>قوة جسمك تبدأ من <span>فهم احتياجه</span></h1>
<p>تدريب وتغذية حسب هدفك واحتياج جسمك. نساعدك على نحت الجسم وبناء القوة وتحسين القوام بمنهج علمي وتدرّج يناسبك.</p>
<div class="actions">
<a class="btn" href="#store">اكتشفي البرامج</a>
<a class="btn blue" href="#calculator">احسبي احتياجك</a>
</div>
<p class="eyebrow">نحت أنثوي بمنهج علمي.</p>
</div>
</div>
</section>

<section id="services">
<div class="container">
<div class="heading">
<span class="eyebrow">خدماتنا</span>
<h2>مسارات تناسب أهدافك</h2>
<p>كل جسم له احتياجه، وكل هدف يحتاج خطة مناسبة.</p>
<div class="stroke"></div>
</div>
<div class="grid">
<article class="card">
<div class="card-icon">✧</div>
<h3>نحت الجسم للنساء</h3>
<p>برامج مقاومة لتحسين التناسق العضلي وبناء القوة.</p>
</article>
<article class="card">
<div class="card-icon">♡</div>
<h3>التغذية حسب الهدف</h3>
<p>خطط مرنة لخسارة الدهون أو بناء العضلات.</p>
</article>
<article class="card">
<div class="card-icon">〰</div>
<h3>صحة المرأة</h3>
<p>برامج حركة تدريجية لعضلات الجذع وقاع الحوض.</p>
</article>
<article class="card">
<div class="card-icon">⌁</div>
<h3>تحسين القوام</h3>
<p>تمارين الوعي الحركي والتوازن والتحكم بالوضعية.</p>
</article>
<article class="card">
<div class="card-icon">↗</div>
<h3>بناء العضلات</h3>
<p>تدريب مقاومة للمبتدئات والمتقدمات.</p>
</article>
<article class="card">
<div class="card-icon">＋</div>
<h3>الأكاديمية والورشات</h3>
<p>محتوى تعليمي في اللياقة والتغذية والحركة.</p>
</article>
</div>
</div>
</section>

<section class="soft" id="store">
<div class="container">
<div class="heading">
<span class="eyebrow">Hind Digital Store</span>
<h2>متجر البرامج الرقمية</h2>
<p>معرفة علمية وخطوات عملية تساعدك على فهم جسمك والعمل نحو هدفك.</p>
<div class="stroke"></div>
</div>

<div class="grid">
<article class="card product-card">
<div class="product-art">✧</div>
<div class="product-info">
<span class="tag">برنامج تدريبي</span>
<h3>برنامج نحت الجسم</h3>
<p>دليل تدريبي يساعدك على بناء القوة وتحسين تناسق الجسم بطريقة تدريجية.</p>
<div class="price">السعر يحدد لاحقاً</div>
<div class="coming">قريباً — ملف PDF رقمي</div>
<details class="details">
<summary>تفاصيل البرنامج</summary>
<ul>
<li>مبادئ التدريب بالمقاومة.</li>
<li>تنظيم التمارين والتدرّج.</li>
<li>فهم المجموعات والتكرارات والراحة.</li>
<li>متابعة تطور الأداء.</li>
</ul>
</details>
<button class="btn" onclick="showComing()">قريباً</button>
</div>
</article>

<article class="card product-card">
<div class="product-art">♡</div>
<div class="product-info">
<span class="tag">صحة المرأة</span>
<h3>برنامج عضلات البطن والانفصال العضلي</h3>
<p>دليل توعوي وتدريبي لفهم عضلات الجذع والتنفس والتحكم الحركي.</p>
<div class="price">السعر يحدد لاحقاً</div>
<div class="coming">قريباً — ملف PDF رقمي</div>
<details class="details">
<summary>تفاصيل البرنامج</summary>
<ul>
<li>التعرّف على عضلات الجذع.</li>
<li>التنفس والتحكم بالضغط داخل البطن.</li>
<li>التدرّج في تمارين التحكم والثبات.</li>
<li>متى تحتاجين إلى تقييم مختص؟</li>
</ul>
</details>
<button class="btn" onclick="showComing()">قريباً</button>
</div>
</article>

<article class="card product-card">
<div class="product-art">⌁</div>
<div class="product-info">
<span class="tag">دليل تغذية</span>
<h3>دليل التغذية والسعرات</h3>
<p>دليل مبسط لفهم السعرات والاحتياجات الغذائية وتنظيم الوجبات حسب الهدف.</p>
<div class="price">السعر يحدد لاحقاً</div>
<div class="coming">قريباً — ملف PDF رقمي</div>
<details class="details">
<summary>تفاصيل الدليل</summary>
<ul>
<li>ما هي السعرات الحرارية؟</li>
<li>فهم البروتين والكربوهيدرات والدهون.</li>
<li>تقدير الاحتياج اليومي.</li>
<li>تنظيم الوجبات بمرونة.</li>
</ul>
</details>
<button class="btn" onclick="showComing()">قريباً</button>
</div>
</article>
</div>

<div class="notice" id="storeNotice">
نعمل حالياً على تجهيز الأدلة والبرامج الرقمية. سيتم الإعلان عن الأسعار وإتاحة الشراء عند اكتمالها.
</div>
</div>
</section>

<section id="women">
<div class="container split">
<div>
<span class="eyebrow">اهتمام خاص بصحة المرأة</span>
<h2>مش كل جسم بحاجة لنفس الخطة</h2>
<p>نبدأ بفهم الهدف ومستوى النشاط والخبرة والظروف الصحية، ثم نختار خطة مناسبة وقابلة للتطوير.</p>
<ul class="checklist">
<li>العودة التدريجية للنشاط بعد الولادة.</li>
<li>تقوية عضلات الجذع والتحكم بالتنفس.</li>
<li>التوعية بتمارين قاع الحوض.</li>
<li>تحسين القوام والتوازن الحركي.</li>
</ul>
</div>
<div class="panel">
<h2>منهج علمي وتدرّج واقعي</h2>
<ul class="checklist">
<li>تحديد هدف واضح.</li>
<li>اختيار مستوى تدريب مناسب.</li>
<li>تغذية مرنة تراعي الاحتياج.</li>
<li>متابعة التقدم وتعديل الخطة.</li>
</ul>
</div>
</div>
</section>

<section class="soft" id="calculator">
<div class="container split">
<div>
<span class="eyebrow">أداة مجانية</span>
<h2>احسبي احتياجك التقريبي من السعرات</h2>
<p>أدخلي بياناتك للحصول على تقدير لمعدل الأيض الأساسي واحتياج المحافظة على الوزن.</p>
<p style="font-size:12px;color:var(--muted)">الحاسبة للبالغين فقط، ولا تناسب الحمل أو الرضاعة أو الحالات الطبية التي تتطلب إشرافاً متخصصاً.</p>
</div>
<div class="calculator">
<h2>حاسبة السعرات</h2>
<p>معادلة Mifflin–St Jeor التقديرية.</p>
<form id="calorieForm">
<div class="form-grid">
<div>
<label for="sex">الجنس</label>
<select id="sex">
<option value="female">أنثى</option>
<option value="male">ذكر</option>
</select>
</div>
<div>
<label for="age">العمر</label>
<input id="age" type="number" min="18" max="90" required placeholder="30">
</div>
<div>
<label for="weight">الوزن بالكيلو</label>
<input id="weight" type="number" min="30" max="300" step=".1" required placeholder="65">
</div>
<div>
<label for="height">الطول بالسم</label>
<input id="height" type="number" min="120" max="230" required placeholder="165">
</div>
<div style="grid-column:1/-1">
<label for="activity">مستوى النشاط</label>
<select id="activity">
<option value="1.2">قليل الحركة</option>
<option value="1.375">نشاط خفيف</option>
<option value="1.55">نشاط متوسط</option>
<option value="1.725">نشاط مرتفع</option>
<option value="1.9">نشاط مرتفع جداً</option>
</select>
</div>
</div>
<button class="btn" type="submit">احسبي الآن</button>
</form>
<div class="result" id="result" aria-live="polite"></div>
</div>
</div>
</section>

<section id="faq">
<div class="container">
<div class="heading">
<span class="eyebrow">أسئلة شائعة</span>
<h2>قبل ما تبدئي</h2>
<div class="stroke"></div>
</div>
<div class="faq">
<details class="faq-item">
<summary>هل البرامج متاحة أونلاين؟</summary>
<p>المنتجات الرقمية ستكون متاحة للشراء والتنزيل بعد اكتمال تجهيزها.</p>
</details>
<details class="faq-item">
<summary>هل أحتاج خبرة سابقة؟</summary>
<p>سيتم توضيح المستوى المناسب لكل برنامج عند نشر تفاصيله.</p>
</details>
<details class="faq-item">
<summary>هل توجد خطة واحدة تناسب الجميع؟</summary>
<p>لا، تختلف الخطة بحسب الهدف والقياسات والنشاط والتفضيلات.</p>
</details>
<details class="faq-item">
<summary>هل تمارين انفصال عضلات البطن مناسبة للجميع؟</summary>
<p>اختيار التمارين يعتمد على التقييم والأعراض، وقد تحتاج بعض الحالات إلى مختص مؤهل.</p>
</details>
</div>
</div>
</section>

<section id="contact">
<div class="container">
<div class="cta">
<span class="eyebrow" style="color:var(--sky)">خطوتك الأولى</span>
<h2>جاهزة تبدئي بطريقة تناسبك؟</h2>
<p>تابعي جديد البرامج والخدمات التدريبية والتغذوية.</p>
<a class="btn light" href="#store">اكتشفي البرامج</a>
</div>
</div>
</section>
</main>

<footer>
<div class="container">
<a class="logo" href="#home">Hind<span>.</span>fitness</a>
<p>نحت أنثوي بمنهج علمي.</p>
<div class="footer-bottom">© <span id="year"></span> Hind.fitness. جميع الحقوق محفوظة.</div>
</div>
</footer>

<script>
const menuBtn=document.getElementById('menuBtn');
const navLinks=document.getElementById('navLinks');

menuBtn.addEventListener('click',()=>{
navLinks.classList.toggle('open');
});

navLinks.querySelectorAll('a').forEach(link=>{
link.addEventListener('click',()=>{
navLinks.classList.remove('open');
});
});

document.getElementById('year').textContent=new Date().getFullYear();

function showComing(){
document.getElementById('storeNotice').scrollIntoView({
behavior:'smooth',
block:'center'
});
}

document.getElementById('calorieForm').addEventListener('submit',function(e){
e.preventDefault();

if(!this.reportValidity())return;

const age=Number(document.getElementById('age').value);
const weight=Number(document.getElementById('weight').value);
const height=Number(document.getElementById('height').value);
const activity=Number(document.getElementById('activity').value);
const sex=document.getElementById('sex').value;

const bmr=10*weight+6.25*height-5*age+(sex==='female'?-161:5);
const maintenance=Math.round(bmr*activity);

const result=document.getElementById('result');
result.style.display='block';
result.innerHTML=`
<div>معدل الأيض الأساسي التقديري</div>
<strong>${Math.round(bmr).toLocaleString('en-US')} سعرة</strong>
<div style="margin-top:12px">احتياج المحافظة على الوزن</div>
<strong>${maintenance.toLocaleString('en-US')} سعرة يومياً</strong>
<div style="font-size:11px;margin-top:10px;color:#dceef6">
النتيجة تقديرية وليست وصفة غذائية أو هدفاً إلزامياً.
</div>`;
});
</script>
</body>
</html>
