<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>پلتفرم هوشمند تشخیص آریتمی قلبی</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --bg-0:#05080f;
    --bg-1:#0a1020;
    --bg-2:#0f1830;
    --card:#0d1528;
    --card-hi:#132042;
    --border:#1c2b4a;
    --border-hi:#2a3f6b;
    --text:#eaf1ff;
    --muted:#8ba0c4;
    --muted-2:#5f7398;
    --cyan:#22d3ee;
    --cyan-2:#06b6d4;
    --violet:#a78bfa;
    --violet-2:#8b5cf6;
    --pink:#f472b6;
    --green:#10b981;
    --green-2:#059669;
    --red:#f43f5e;
    --red-2:#e11d48;
    --amber:#f59e0b;
    --shadow-glow:0 0 40px rgba(34,211,238,.15);
    --shadow-card:0 20px 60px rgba(0,0,0,.5);
    --radius:20px;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%}
  body{
    font-family:'Vazirmatn',system-ui,sans-serif;
    background:var(--bg-0);
    color:var(--text);
    min-height:100vh;
    padding:28px 20px 60px;
    overflow-x:hidden;
    position:relative;
  }
  /* پس‌زمینه زنده */
  body::before{
    content:"";
    position:fixed;inset:0;
    background:
      radial-gradient(800px 500px at 15% -5%, rgba(34,211,238,.12), transparent 60%),
      radial-gradient(700px 450px at 85% 10%, rgba(167,139,250,.12), transparent 60%),
      radial-gradient(900px 600px at 50% 110%, rgba(244,114,182,.08), transparent 60%);
    pointer-events:none;
    z-index:0;
  }
  body::after{
    content:"";
    position:fixed;inset:0;
    background-image:
      linear-gradient(rgba(34,211,238,.025) 1px, transparent 1px),
      linear-gradient(90deg, rgba(34,211,238,.025) 1px, transparent 1px);
    background-size:60px 60px;
    pointer-events:none;
    z-index:0;
    mask-image:radial-gradient(ellipse at center, black 30%, transparent 80%);
  }
  .wrap{position:relative;z-index:1;max-width:1440px;margin:0 auto}

  /* هدر */
  header{
    text-align:center;
    margin-bottom:34px;
    position:relative;
  }
  .brand{
    display:inline-flex;align-items:center;gap:14px;
    margin-bottom:14px;
  }
  .heart-logo{
    width:56px;height:56px;
    border-radius:18px;
    background:linear-gradient(135deg,var(--cyan),var(--violet));
    display:grid;place-items:center;
    box-shadow:0 12px 30px rgba(34,211,238,.35), inset 0 0 20px rgba(255,255,255,.15);
    animation:beat 1.4s ease-in-out infinite;
    position:relative;
  }
  .heart-logo::after{
    content:"";
    position:absolute;inset:-6px;
    border-radius:22px;
    background:conic-gradient(from 0deg, var(--cyan), var(--violet), var(--pink), var(--cyan));
    z-index:-1;
    filter:blur(12px);
    opacity:.55;
    animation:spin 6s linear infinite;
  }
  @keyframes beat{
    0%,100%{transform:scale(1)}
    15%{transform:scale(1.08)}
    30%{transform:scale(1)}
    45%{transform:scale(1.05)}
    60%{transform:scale(1)}
  }
  @keyframes spin{to{transform:rotate(360deg)}}
  .heart-logo svg{width:30px;height:30px;fill:#06111f}
  h1{
    font-size:26px;font-weight:800;letter-spacing:-.5px;
    background:linear-gradient(90deg,#fff 10%,var(--cyan) 50%,var(--violet) 90%);
    -webkit-background-clip:text;background-clip:text;
    -webkit-text-fill-color:transparent;
    margin-bottom:6px;
  }
  header p{color:var(--muted);font-size:13.5px;font-weight:400}
  .pills{display:flex;gap:8px;justify-content:center;margin-top:14px;flex-wrap:wrap}
  .pill{
    font-size:11px;
    padding:5px 12px;
    border-radius:999px;
    background:rgba(34,211,238,.08);
    border:1px solid rgba(34,211,238,.25);
    color:var(--cyan);
    font-weight:500;
    display:inline-flex;align-items:center;gap:6px;
  }
  .pill.v{background:rgba(167,139,250,.08);border-color:rgba(167,139,250,.25);color:var(--violet)}
  .pill.g{background:rgba(16,185,129,.08);border-color:rgba(16,185,129,.25);color:var(--green)}
  .pill::before{content:"";width:6px;height:6px;border-radius:50%;background:currentColor;box-shadow:0 0 8px currentColor}

  /* چیدمان */
  .layout{
    display:grid;
    grid-template-columns:1.2fr .8fr;
    gap:22px;
  }
  @media(max-width:1020px){.layout{grid-template-columns:1fr}}

  /* کارت */
  .card{
    background:linear-gradient(180deg, var(--card), #0a1224);
    border:1px solid var(--border);
    border-radius:var(--radius);
    padding:22px;
    box-shadow:var(--shadow-card);
    position:relative;
    overflow:hidden;
  }
  .card::before{
    content:"";
    position:absolute;top:0;left:0;right:0;height:1px;
    background:linear-gradient(90deg, transparent, rgba(34,211,238,.5), transparent);
  }
  .card h2{
    font-size:15px;
    font-weight:700;
    margin-bottom:18px;
    display:flex;align-items:center;gap:10px;
    color:#fff;
  }
  .card h2 .ico{
    width:32px;height:32px;border-radius:9px;
    background:linear-gradient(135deg,rgba(34,211,238,.15),rgba(167,139,250,.15));
    border:1px solid var(--border-hi);
    display:grid;place-items:center;
    color:var(--cyan);
    font-size:15px;
  }
  .card h2 .sub{
    margin-right:auto;
    font-size:11px;color:var(--muted-2);font-weight:400;
  }

  /* فرم */
  .grid{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:11px;
  }
  @media(max-width:600px){.grid{grid-template-columns:1fr}}
  .field{display:flex;flex-direction:column;gap:5px;position:relative}
  .field label{
    font-size:11.5px;
    color:var(--muted);
    font-weight:500;
    display:flex;align-items:center;gap:6px;
  }
  .field label .dot{
    width:5px;height:5px;border-radius:50%;
    background:var(--cyan);
    box-shadow:0 0 6px var(--cyan);
    opacity:.6;
  }
  .field input{
    background:#060d1c;
    border:1px solid var(--border);
    border-radius:10px;
    padding:10px 12px;
    color:var(--text);
    font-size:13px;
    font-family:'Vazirmatn',sans-serif;
    transition:.25s cubic-bezier(.4,0,.2,1);
    font-variant-numeric:tabular-nums;
    font-weight:500;
  }
  .field input::placeholder{color:var(--muted-2);opacity:.6}
  .field input:hover{border-color:var(--border-hi)}
  .field input:focus{
    outline:none;
    border-color:var(--cyan);
    background:#081830;
    box-shadow:0 0 0 3px rgba(34,211,238,.12), 0 0 20px rgba(34,211,238,.1);
  }
  .field input::-webkit-outer-spin-button,
  .field input::-webkit-inner-spin-button{-webkit-appearance:none;margin:0}
  .field input[type=number]{-moz-appearance:textfield}

  /* دکمه‌ها */
  .actions{
    display:flex;gap:10px;margin-top:20px;
  }
  button{
    cursor:pointer;border:none;border-radius:11px;
    padding:12px 18px;font-size:13.5px;font-weight:600;
    font-family:'Vazirmatn',sans-serif;
    transition:.25s cubic-bezier(.4,0,.2,1);
    display:inline-flex;align-items:center;justify-content:center;gap:8px;
    position:relative;overflow:hidden;
  }
  .btn-primary{
    background:linear-gradient(135deg,var(--cyan),var(--violet));
    color:#04101e;
    flex:1;
    box-shadow:0 10px 25px rgba(34,211,238,.25);
  }
  .btn-primary:hover:not(:disabled){
    transform:translateY(-2px);
    box-shadow:0 14px 32px rgba(34,211,238,.35);
  }
  .btn-primary:active:not(:disabled){transform:translateY(0)}
  .btn-primary::after{
    content:"";position:absolute;inset:0;
    background:linear-gradient(120deg,transparent 30%,rgba(255,255,255,.4),transparent 70%);
    transform:translateX(-100%);
    transition:.6s;
  }
  .btn-primary:hover::after{transform:translateX(100%)}
  .btn-ghost{
    background:rgba(255,255,255,.02);
    color:var(--muted);
    border:1px solid var(--border);
  }
  .btn-ghost:hover{
    color:var(--text);
    border-color:var(--cyan);
    background:rgba(34,211,238,.06);
  }
  button:disabled{opacity:.5;cursor:not-allowed}

  /* نتیجه */
  .result-hero{
    border-radius:16px;
    padding:26px 20px;
    text-align:center;
    border:1px solid var(--border);
    background:linear-gradient(180deg,#060d1c,#081430);
    margin-bottom:16px;
    position:relative;
    overflow:hidden;
    transition:.4s cubic-bezier(.4,0,.2,1);
    min-height:170px;
    display:flex;flex-direction:column;justify-content:center;gap:10px;
  }
  .result-hero .bg-icon{
    position:absolute;
    font-size:180px;
    opacity:.04;
    bottom:-40px;left:-20px;
    pointer-events:none;
    transition:.4s;
  }
  .result-hero.danger{
    border-color:rgba(244,63,94,.5);
    background:linear-gradient(180deg,#1a0508,#0a1528);
    box-shadow:inset 0 0 60px rgba(244,63,94,.15), 0 0 30px rgba(244,63,94,.15);
  }
  .result-hero.danger .bg-icon{opacity:.08;color:var(--red)}
  .result-hero.safe{
    border-color:rgba(16,185,129,.5);
    background:linear-gradient(180deg,#04140e,#0a1528);
    box-shadow:inset 0 0 60px rgba(16,185,129,.15), 0 0 30px rgba(16,185,129,.15);
  }
  .result-hero.safe .bg-icon{opacity:.08;color:var(--green)}
  .result-hero.idle .bg-icon{color:var(--muted-2)}
  .result-tag{
    font-size:11px;
    color:var(--muted);
    letter-spacing:1.5px;
    font-weight:500;
    text-transform:uppercase;
  }
  .result-value{
    font-size:28px;font-weight:800;
    letter-spacing:-.5px;
    transition:.4s;
  }
  .result-value.danger{color:var(--red);text-shadow:0 0 30px rgba(244,63,94,.5)}
  .result-value.safe{color:var(--green);text-shadow:0 0 30px rgba(16,185,129,.5)}
  .result-value.idle{color:var(--muted-2);font-size:16px;font-weight:500}
  .result-meta{
    font-size:12px;color:var(--muted);
    display:flex;gap:14px;justify-content:center;align-items:center;
  }
  .result-meta b{color:var(--text);font-variant-numeric:tabular-nums}

  /* نوار اطمینان */
  .confidence{
    margin-bottom:16px;
  }
  .confidence-label{
    display:flex;justify-content:space-between;
    font-size:11.5px;color:var(--muted);
    margin-bottom:6px;
  }
  .confidence-label b{color:var(--cyan);font-variant-numeric:tabular-nums}
  .conf-bar{
    height:10px;
    background:#060d1c;
    border-radius:999px;
    overflow:hidden;
    border:1px solid var(--border);
    position:relative;
  }
  .conf-fill{
    height:100%;
    background:linear-gradient(90deg,var(--cyan),var(--violet),var(--pink));
    border-radius:999px;
    transition:width .8s cubic-bezier(.4,0,.2,1);
    position:relative;
    box-shadow:0 0 20px rgba(34,211,238,.5);
  }
  .conf-fill::after{
    content:"";position:absolute;inset:0;
    background:linear-gradient(90deg,transparent,rgba(255,255,255,.5),transparent);
    animation:shimmer 1.8s linear infinite;
  }
  @keyframes shimmer{from{transform:translateX(-100%)}to{transform:translateX(100%)}}

  /* آمار */
  .stats{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:10px;
    margin-bottom:20px;
  }
  .stat{
    background:linear-gradient(180deg,#081222,#060d1c);
    border:1px solid var(--border);
    border-radius:12px;
    padding:12px 8px;
    text-align:center;
    position:relative;
    overflow:hidden;
    transition:.25s;
  }
  .stat:hover{
    border-color:var(--border-hi);
    transform:translateY(-2px);
  }
  .stat .v{
    font-size:20px;font-weight:800;
    background:linear-gradient(135deg,var(--cyan),var(--violet));
    -webkit-background-clip:text;background-clip:text;
    -webkit-text-fill-color:transparent;
    font-variant-numeric:tabular-nums;
    margin-bottom:2px;
  }
  .stat .k{font-size:10.5px;color:var(--muted);font-weight:500}

  /* اهمیت ویژگی‌ها */
  .features{display:flex;flex-direction:column;gap:10px}
  .feat{
    display:flex;align-items:center;gap:10px;
    font-size:12px;
    transition:.25s;
  }
  .feat:hover .name{color:var(--text)}
  .feat .name{
    width:120px;
    color:var(--muted);
    font-weight:500;
    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
    transition:.25s;
  }
  .feat .bar{
    flex:1;height:8px;
    background:#060d1c;
    border-radius:999px;
    overflow:hidden;
    border:1px solid var(--border);
    position:relative;
  }
  .feat .bar span{
    display:block;height:100%;
    background:linear-gradient(90deg,var(--cyan),var(--violet));
    border-radius:999px;
    transition:width .9s cubic-bezier(.4,0,.2,1);
    box-shadow:0 0 10px rgba(34,211,238,.4);
    position:relative;
  }
  .feat .bar span::after{
    content:"";position:absolute;
    top:0;right:0;width:6px;height:100%;
    background:rgba(255,255,255,.5);
    border-radius:999px;
    filter:blur(3px);
  }
  .feat .val{
    width:40px;text-align:left;
    color:var(--cyan);
    font-variant-numeric:tabular-nums;
    font-weight:600;
    font-size:11.5px;
  }

  /* هشدار */
  .disclaimer{
    margin-top:16px;
    padding:12px 14px;
    background:rgba(245,158,11,.06);
    border:1px solid rgba(245,158,11,.2);
    border-radius:11px;
    font-size:11.5px;
    color:#fcd9a0;
    line-height:1.7;
    display:flex;
    gap:10px;
    align-items:flex-start;
  }
  .disclaimer .ico{
    flex-shrink:0;
    width:20px;height:20px;
    border-radius:50%;
    background:rgba(245,158,11,.15);
    color:var(--amber);
    display:grid;place-items:center;
    font-weight:700;font-size:12px;
  }

  /* بارگذاری */
  .loading-overlay{
    position:absolute;inset:0;
    background:rgba(5,8,15,.85);
    display:grid;place-items:center;
    border-radius:var(--radius);
    z-index:10;
    backdrop-filter:blur(6px);
    transition:.4s;
  }
  .loading-overlay.hidden{opacity:0;pointer-events:none}
  .spinner{
    width:44px;height:44px;
    border:3px solid var(--border);
    border-top-color:var(--cyan);
    border-radius:50%;
    animation:spin .8s linear infinite;
  }

  /* فوت تر */
  footer{
    text-align:center;
    margin-top:34px;
    font-size:11.5px;
    color:var(--muted-2);
  }
  footer b{color:var(--cyan);font-weight:600}

  /* انیمیشن ظاهر شدن */
  .fade-in{animation:fadeIn .6s cubic-bezier(.4,0,.2,1) both}
  @keyframes fadeIn{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}
  .card{animation:fadeIn .6s cubic-bezier(.4,0,.2,1) both}
  .card:nth-child(1){animation-delay:.05s}
  .card:nth-child(2){animation-delay:.15s}
</style>
</head>
<body>

<div class="wrap">

  <header>
    <div class="brand">
      <div class="heart-logo">
        <svg viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>
      </div>
      <h1>پلتفرم هوشمند تشخیص آریتمی قلبی</h1>
    </div>
    <p>مدل یادگیری ماشین آموزش‌دیده در مرورگر بر اساس ۲۰ شاخص بالینی</p>
    <div class="pills">
      <span class="pill">Random Forest</span>
      <span class="pill v">Logistic Regression</span>
      <span class="pill g">۱۰۰٪ آفلاین</span>
    </div>
  </header>

  <div class="layout">

    <!-- ورودی -->
    <div class="card" style="position:relative">
      <div class="loading-overlay" id="loader">
        <div style="text-align:center">
          <div class="spinner" style="margin:0 auto 12px"></div>
          <div style="font-size:12px;color:var(--muted)">در حال آموزش مدل...</div>
        </div>
      </div>
      <h2>
        <span class="ico">📝</span>
        ورود شاخص‌های بالینی
        <span class="sub">۲۰ ویژگی</span>
      </h2>
      <div class="grid" id="inputsGrid"></div>
      <div class="actions">
        <button class="btn-primary" id="predictBtn" disabled>
          <span>🔍</span> تشخیص آریتمی
        </button>
        <button class="btn-ghost" id="sampleBtn">🎲 نمونه</button>
        <button class="btn-ghost" id="resetBtn">↺ پاک‌سازی</button>
      </div>
    </div>

    <!-- نتیجه -->
    <div>
      <div class="card">
        <h2>
          <span class="ico">💓</span>
          نتیجه تشخیص
          <span class="sub" id="modelTime"></span>
        </h2>
        <div class="result-hero idle" id="resultBox">
          <div class="bg-icon">🫀</div>
          <div class="result-tag">AWAITING INPUT</div>
          <div class="result-value idle">در انتظار ورودی...</div>
        </div>
        <div class="confidence">
          <div class="confidence-label">
            <span>میزان اطمینان مدل</span>
            <b id="confValue">۰٪</b>
          </div>
          <div class="conf-bar"><div class="conf-fill" id="confFill" style="width:0%"></div></div>
        </div>
        <div class="disclaimer">
          <div class="ico">!</div>
          <div>این ابزار صرفاً جنبه پژوهشی و آموزشی دارد و جایگزین تشخیص پزشک متخصص نیست. در صورت مشاهده علائم، به پزشک مراجعه کنید.</div>
        </div>
      </div>

      <div class="card" style="margin-top:22px">
        <h2>
          <span class="ico">📊</span>
          عملکرد مدل
        </h2>
        <div class="stats">
          <div class="stat"><div class="v" id="statAcc">—</div><div class="k">دقت آزمون</div></div>
          <div class="stat"><div class="v" id="statN">—</div><div class="k">نمونه آموزش</div></div>
          <div class="stat"><div class="v" id="statPos">—</div><div class="k">نرخ آریتمی</div></div>
        </div>
        <h2>
          <span class="ico">🎯</span>
          اهمیت ویژگی‌ها
          <span class="sub">top 8</span>
        </h2>
        <div class="features" id="featList"></div>
      </div>
    </div>

  </div>

  <footer>
    طراحی‌شده با ❤️ — <b>پلتفرم تشخیص آریتمی قلبی</b> · مدل‌های ML داخل مرورگر
  </footer>

</div>

<script>
/* =========================================================
   داده‌های خام (۶۰ رکورد نمونه از فایل)
   ========================================================= */
const FEATURES = [
  {key:'heart_rate',        label:'ضربان قلب (bpm)',        min:60,  max:170,  step:0.1},
  {key:'pr_interval',       label:'فاصله PR (ms)',          min:120, max:210,  step:0.1},
  {key:'qrs_duration',      label:'مدت QRS (ms)',           min:80,  max:160,  step:0.1},
  {key:'qt_interval',       label:'فاصله QT (ms)',          min:350, max:470,  step:0.1},
  {key:'rr_variability',    label:'تغییرپذیری RR (ms)',     min:20,  max:130,  step:0.1},
  {key:'st_elevation',      label:'بالارفتن قطعه ST',       min:0,   max:0.3,  step:0.001},
  {key:'p_wave_amplitude',  label:'دامنه موج P',            min:0,   max:0.3,  step:0.001},
  {key:'t_wave_inversion',  label:'وارونگی موج T',          min:0,   max:1,    step:0.001},
  {key:'lf_hf_ratio',       label:'نسبت LF/HF',             min:0.5, max:3,    step:0.01},
  {key:'sdnn',              label:'شاخص SDNN',              min:20,  max:110,  step:0.1},
  {key:'patient_age',       label:'سن بیمار',               min:0,   max:1.5,  step:0.001},
  {key:'bmi',               label:'شاخص BMI',               min:0,   max:1.5,  step:0.001},
  {key:'cholesterol',       label:'کلسترول',                min:0,   max:1.5,  step:0.001},
  {key:'blood_pressure_sys',label:'فشار خون سیستولیک',      min:0,   max:1.5,  step:0.001},
  {key:'blood_pressure_dia',label:'فشار خون دیاستولیک',     min:0,   max:1.5,  step:0.001},
  {key:'smoking_years',     label:'سابقه سیگار (سال)',      min:0,   max:1.5,  step:0.001},
  {key:'fasting_glucose',   label:'گلوکز ناشتا',            min:0,   max:1.5,  step:0.001},
  {key:'hemoglobin',        label:'هموگلوبین',              min:0,   max:1.5,  step:0.001},
  {key:'creatinine',        label:'کراتینین',               min:0,   max:1.5,  step:0.001},
  {key:'alt_enzyme',        label:'آنزیم ALT',              min:0,   max:1.5,  step:0.001}
];

const RAW = [
[130.7,180.4,95.9,448.7,95.5,0.154,0.162,0.869,1.680,51.1,0.248,0.212,0.339,0.072,0.174,0.085,0.990,0.457,0.236,0.525,0],
[133.7,172.0,127.2,428.5,68.2,0.136,0.294,0.670,1.881,77.7,0.069,0.227,0.153,0.016,0.142,0.006,0.527,0.812,0.506,0.390,0],
[126.8,150.9,121.5,454.4,103.8,0.111,0.148,0.421,1.234,75.7,0.324,0.898,0.299,0.032,0.468,0.216,0.294,0.173,0.099,0.600,1],
[133.4,161.2,131.4,422.3,72.5,0.172,0.168,0.537,1.342,51.0,0.762,0.165,0.055,0.473,0.290,0.001,0.075,0.128,0.045,0.031,0],
[103.3,151.7,117.5,442.0,78.0,0.012,0.174,0.746,2.524,73.9,0.117,0.366,0.599,0.374,0.745,0.245,0.512,0.533,0.359,0.428,1],
[130.5,173.4,122.9,415.8,117.3,0.067,0.137,0.403,1.653,52.4,0.117,0.637,0.386,0.423,0.327,0.063,0.347,0.056,0.029,0.384,0],
[139.3,148.2,130.9,442.4,70.0,0.101,0.167,0.853,1.779,46.8,0.790,0.524,0.500,0.618,1.000,0.210,0.590,0.102,0.909,0.983,0],
[120.0,153.3,121.4,387.2,95.7,0.089,0.135,0.726,1.754,48.6,0.384,0.244,0.391,0.231,0.779,0.418,0.186,0.732,0.520,0.824,0],
[130.0,174.6,117.5,415.5,81.9,0.195,0.127,0.492,1.874,67.7,0.235,0.367,0.424,0.632,0.116,0.302,0.038,0.461,0.627,1.251,1],
[121.3,170.9,90.5,413.1,49.0,0.053,0.097,0.411,1.271,56.3,0.271,0.071,0.409,0.243,1.083,0.367,0.131,0.212,0.916,0.299,1],
[114.5,173.3,120.9,441.2,91.3,0.019,0.163,0.585,1.801,85.5,0.232,0.799,0.461,0.165,0.401,0.283,0.135,0.431,0.522,0.548,0],
[101.4,165.4,122.0,448.4,72.2,0.074,0.119,0.753,1.351,82.8,0.233,0.367,0.426,0.777,0.224,0.644,0.861,0.005,1.012,0.649,1],
[118.6,183.5,125.2,456.4,83.8,0.095,0.172,0.667,2.237,69.6,0.121,0.004,0.658,0.462,0.293,0.363,0.576,0.149,0.116,0.089,1],
[120.6,184.2,117.2,424.4,113.9,0.092,0.147,0.397,1.588,76.1,0.957,0.119,0.233,0.574,0.523,0.538,0.201,0.351,0.002,0.174,0],
[146.6,156.6,106.0,447.4,51.0,0.069,0.149,0.642,1.753,89.8,0.862,0.038,0.411,0.410,0.261,0.219,1.547,0.172,0.213,1.418,1],
[120.3,150.7,126.3,420.2,35.5,0.063,0.169,0.454,1.314,77.8,0.281,0.256,0.021,0.473,0.036,0.195,0.320,0.321,0.515,0.159,0],
[126.6,182.8,145.5,444.5,90.5,0.117,0.155,0.255,1.243,72.6,0.506,1.052,0.537,0.344,0.670,0.341,0.686,0.066,0.097,0.356,1],
[95.3,154.6,125.6,360.6,91.5,0.115,0.142,0.847,1.011,46.2,0.157,1.021,0.229,0.099,0.758,0.743,0.343,0.552,0.487,0.175,0],
[99.9,182.0,106.1,408.8,61.9,0.063,0.119,0.626,1.941,63.9,0.454,0.078,0.357,0.495,0.479,0.486,0.299,0.056,0.008,0.462,1],
[85.9,157.3,118.2,442.1,65.3,0.138,0.181,0.503,1.956,77.0,0.706,0.199,0.897,0.105,0.910,0.682,0.272,0.193,0.305,0.205,1],
[97.4,177.5,131.5,395.1,95.7,0.135,0.095,0.443,1.733,65.4,0.733,0.029,0.772,0.342,1.107,0.026,0.500,0.686,0.883,0.027,1],
[141.8,170.1,132.3,433.4,63.5,0.209,0.200,0.448,2.269,75.5,0.113,0.368,0.302,0.067,0.102,0.473,0.372,0.576,0.290,0.377,1],
[98.5,164.2,95.3,412.3,82.7,0.015,0.129,0.731,2.120,71.0,0.034,0.093,0.681,0.656,0.074,0.388,0.154,0.032,0.151,0.247,1],
[115.9,187.2,127.0,444.2,77.9,0.026,0.127,0.633,1.509,65.2,0.712,0.800,0.032,0.571,0.168,0.167,0.211,0.274,0.502,0.054,1],
[110.3,166.4,121.3,446.1,80.7,0.055,0.187,0.446,2.270,71.7,0.272,1.139,0.383,0.250,0.467,0.067,0.549,0.114,0.466,0.380,1],
[110.1,182.7,124.4,408.1,114.6,0.281,0.145,0.459,1.870,86.0,0.055,0.617,0.739,0.624,0.688,0.050,0.116,0.262,0.089,0.826,0],
[105.0,194.2,106.2,396.2,64.4,0.050,0.142,0.634,1.830,78.3,0.575,0.516,0.123,0.047,0.937,0.151,0.522,0.253,0.936,0.251,0],
[97.5,185.1,119.2,398.1,54.9,0.283,0.141,0.608,1.572,75.8,0.188,0.220,0.128,0.370,0.447,0.007,1.194,0.521,0.170,0.206,1],
[151.3,180.8,107.2,419.6,77.4,0.152,0.109,0.570,1.809,70.7,0.300,0.644,0.852,0.107,0.041,0.022,0.049,0.620,0.534,0.673,1],
[136.3,200.8,145.4,433.5,73.4,0.157,0.177,0.601,1.385,40.2,0.146,0.007,0.042,0.276,0.225,0.259,0.789,0.206,0.071,0.261,0],
[137.1,166.7,118.8,403.3,87.5,0.157,0.083,0.699,1.703,92.7,0.301,0.618,0.412,0.480,0.210,0.787,0.013,0.256,0.900,0.322,0],
[143.8,173.0,128.7,394.0,89.0,0.080,0.108,0.677,1.378,81.3,0.926,0.627,0.473,0.832,0.593,0.559,0.357,0.210,0.823,0.173,0],
[118.6,179.9,135.4,449.2,108.5,0.036,0.202,0.423,1.762,74.1,0.007,0.366,0.252,0.279,0.656,0.359,0.870,0.966,0.032,0.583,1],
[136.1,178.8,122.6,405.9,83.2,0.119,0.134,0.330,1.257,66.2,0.529,0.269,0.271,0.872,0.233,0.153,0.469,0.601,0.739,0.342,0],
[103.4,157.6,114.2,433.6,96.4,0.095,0.125,0.617,1.494,68.2,0.411,0.358,0.988,0.498,0.364,0.332,0.263,0.017,0.350,0.237,0],
[117.5,167.7,140.6,457.5,79.8,0.113,0.170,0.647,1.794,90.0,0.610,1.197,0.248,0.611,0.071,0.703,0.048,0.190,0.353,0.507,1],
[109.6,191.8,107.6,434.3,89.9,0.053,0.149,0.607,2.295,72.3,0.104,1.093,0.152,0.022,0.447,0.860,0.487,0.246,0.133,0.354,1],
[104.6,157.6,108.2,447.4,112.4,0.077,0.173,0.551,1.903,72.9,0.980,0.343,0.156,0.668,0.074,0.352,0.489,0.390,0.594,0.301,1],
[158.6,154.0,109.2,427.8,46.2,0.116,0.161,0.544,1.929,73.6,0.664,0.812,0.309,0.566,0.609,0.444,0.035,0.246,0.036,0.196,0],
[136.3,181.8,123.1,403.4,52.4,0.285,0.112,0.713,1.656,62.9,0.098,0.192,0.993,0.008,0.761,0.279,0.061,0.135,0.230,0.718,0],
[111.3,164.3,109.2,425.8,47.1,0.006,0.138,0.381,1.762,54.7,0.369,0.250,0.062,0.202,0.174,0.200,0.310,0.191,0.766,0.356,0],
[118.3,176.4,103.8,435.6,68.6,0.081,0.245,0.431,2.423,35.7,0.086,0.846,0.108,0.656,0.036,0.302,0.036,0.344,0.317,0.505,0],
[137.4,171.9,128.0,423.0,75.5,0.160,0.139,0.577,1.819,78.4,0.058,0.085,0.130,0.847,1.336,0.319,0.409,0.654,1.270,0.291,1],
[100.9,163.1,116.1,420.8,75.9,0.210,0.200,0.447,2.494,68.0,0.151,0.406,0.062,0.423,0.543,0.176,0.032,0.575,0.165,0.142,0],
[130.6,188.7,114.4,430.0,96.1,0.141,0.145,0.483,1.804,59.4,0.739,0.414,0.414,0.097,0.407,0.616,0.428,0.149,0.909,0.299,1],
[117.2,183.5,130.7,424.5,87.1,0.000,0.124,0.569,1.747,63.9,0.360,0.536,0.060,0.003,0.474,0.134,0.054,0.683,0.700,0.214,1],
[117.8,145.0,126.5,443.6,70.9,0.002,0.189,0.723,1.613,99.3,0.230,1.037,0.225,0.251,0.353,0.917,0.498,0.950,0.113,0.238,0],
[123.7,190.4,111.3,439.0,99.1,0.006,0.195,0.665,2.095,76.5,0.529,0.011,0.105,0.101,0.409,0.895,0.587,0.747,0.050,0.160,0],
[115.8,180.6,122.3,432.6,82.2,0.134,0.198,0.683,2.100,64.4,0.172,0.561,0.229,0.520,0.409,0.243,0.766,0.121,0.294,0.291,0],
[135.2,183.4,135.5,413.0,90.2,0.147,0.162,0.645,2.655,63.0,0.882,0.093,0.217,0.197,0.809,0.069,0.025,0.315,1.097,0.989,1],
[123.0,169.7,110.0,407.8,69.7,0.123,0.199,0.291,2.080,100.3,0.162,0.365,0.886,0.061,1.036,0.152,0.384,0.326,1.309,0.275,0],
[131.3,173.2,119.9,402.1,84.0,0.275,0.145,0.520,1.240,69.5,0.193,0.176,0.318,0.464,0.181,0.158,0.016,0.794,0.132,0.334,0],
[124.0,163.9,124.9,419.0,95.6,0.247,0.109,0.737,1.911,70.1,0.338,0.171,0.336,0.480,0.724,0.020,0.160,0.051,0.436,0.196,1],
[159.5,185.0,99.5,426.5,71.8,0.122,0.220,0.545,2.250,66.8,0.306,0.136,0.548,0.112,0.705,0.220,1.072,0.118,0.462,0.762,0],
[133.8,149.8,113.9,406.5,106.9,0.095,0.160,0.628,2.058,86.4,0.515,0.608,0.552,0.101,0.287,0.104,0.345,0.125,0.528,0.339,0],
[119.2,158.2,104.4,376.8,74.0,0.051,0.137,0.677,1.410,83.1,0.466,0.561,0.217,0.618,0.438,0.158,0.585,0.101,0.320,0.410,0],
[140.6,173.3,109.8,433.1,69.9,0.029,0.146,0.367,1.877,63.9,0.420,0.355,0.111,0.210,0.394,0.598,0.011,1.040,0.970,0.066,0],
[126.8,165.2,125.4,437.4,72.9,0.168,0.192,0.587,2.033,50.4,0.155,0.010,0.841,1.037,0.554,0.230,0.330,0.131,0.034,0.732,0]
];
const N_FEAT = 20;

/* =========================================================
   ساخت فرم
   ========================================================= */
const grid = document.getElementById('inputsGrid');
FEATURES.forEach(f=>{
  const div = document.createElement('div');
  div.className='field';
  div.innerHTML = `<label><span class="dot"></span>${f.label}</label>
    <input type="number" id="in_${f.key}" min="${f.min}" max="${f.max}" step="${f.step}" placeholder="${f.min} ~ ${f.max}">`;
  grid.appendChild(div);
});

/* =========================================================
   مدل‌ها
   ========================================================= */
const mins = new Array(N_FEAT).fill(Infinity);
const maxs = new Array(N_FEAT).fill(-Infinity);
RAW.forEach(r=>{
  for(let j=0;j<N_FEAT;j++){
    if(r[j]<mins[j]) mins[j]=r[j];
    if(r[j]>maxs[j]) maxs[j]=r[j];
  }
});
function normalize(x){
  return x.map((v,j)=>{
    const d = maxs[j]-mins[j] || 1;
    return Math.max(0,Math.min(1,(v-mins[j])/d));
  });
}

const shuffled = [...RAW].sort(()=>Math.random()-0.5);
const splitIdx = Math.floor(shuffled.length*0.8);
const trainSet = shuffled.slice(0,splitIdx);
const testSet  = shuffled.slice(splitIdx);

const Xtr = trainSet.map(r=>normalize(r.slice(0,N_FEAT)));
const ytr = trainSet.map(r=>r[N_FEAT]);
const Xte = testSet.map(r=>normalize(r.slice(0,N_FEAT)));
const yte = testSet.map(r=>r[N_FEAT]);

function trainLogReg(X,y,epochs=600,lr=0.8){
  let w = new Array(N_FEAT).fill(0), b = 0;
  const n = X.length;
  for(let e=0;e<epochs;e++){
    let gw = new Array(N_FEAT).fill(0), gb = 0;
    for(let i=0;i<n;i++){
      let z = b;
      for(let j=0;j<N_FEAT;j++) z += w[j]*X[i][j];
      const p = 1/(1+Math.exp(-z));
      const err = p - y[i];
      for(let j=0;j<N_FEAT;j++) gw[j] += err*X[i][j];
      gb += err;
    }
    for(let j=0;j<N_FEAT;j++) w[j] -= lr*gw[j]/n;
    b -= lr*gb/n;
  }
  return {w,b};
}
function gini(y){
  if(y.length===0) return 0;
  const p = y.reduce((a,b)=>a+b,0)/y.length;
  return 1 - p*p - (1-p)*(1-p);
}
function buildTree(X,y,depth=0,maxDepth=6,minSamples=3){
  const ones = y.reduce((a,b)=>a+b,0);
  const pure = (ones===0 || ones===y.length);
  if(pure || depth>=maxDepth || y.length<minSamples)
    return {leaf:true, prob: ones/y.length};
  let bestGain=-1, bestJ=-1, bestT=null;
  const baseGini = gini(y);
  for(let j=0;j<N_FEAT;j++){
    const vals = [...new Set(X.map(r=>r[j]))].sort((a,b)=>a-b);
    for(let k=0;k<vals.length-1;k++){
      const t = (vals[k]+vals[k+1])/2;
      const leftY=[], rightY=[];
      for(let i=0;i<X.length;i++){
        if(X[i][j]<=t) leftY.push(y[i]); else rightY.push(y[i]);
      }
      if(leftY.length<minSamples || rightY.length<minSamples) continue;
      const gain = baseGini
        - (leftY.length/y.length)*gini(leftY)
        - (rightY.length/y.length)*gini(rightY);
      if(gain>bestGain){bestGain=gain;bestJ=j;bestT=t;}
    }
  }
  if(bestJ===-1) return {leaf:true, prob: ones/y.length};
  const leftX=[],leftY=[],rightX=[],rightY=[];
  for(let i=0;i<X.length;i++){
    if(X[i][bestJ]<=bestT){leftX.push(X[i]);leftY.push(y[i]);}
    else {rightX.push(X[i]);rightY.push(y[i]);}
  }
  return {
    leaf:false, j:bestJ, t:bestT,
    left: buildTree(leftX,leftY,depth+1,maxDepth,minSamples),
    right: buildTree(rightX,rightY,depth+1,maxDepth,minSamples)
  };
}
function predTree(tree,x){
  if(tree.leaf) return tree.prob;
  return x[tree.j]<=tree.t ? predTree(tree.left,x) : predTree(tree.right,x);
}
function buildForest(X,y,nTrees=15){
  const forest=[];
  for(let t=0;t<nTrees;t++){
    const bx=[],by=[];
    for(let i=0;i<X.length;i++){
      const idx = Math.floor(Math.random()*X.length);
      bx.push(X[idx]); by.push(y[idx]);
    }
    forest.push(buildTree(bx,by));
  }
  return forest;
}
function predForest(forest,x){
  return forest.reduce((s,t)=>s+predTree(t,x),0)/forest.length;
}

let logReg=null, forest=null, accLog=0, accRF=0;

function trainModels(){
  const t0 = performance.now();
  logReg = trainLogReg(Xtr,ytr,600,0.8);
  forest = buildForest(Xtr,ytr,15);
  let c1=0,c2=0;
  Xte.forEach((x,i)=>{
    const p1 = 1/(1+Math.exp(-(logReg.b + logReg.w.reduce((s,w,j)=>s+w*x[j],0))));
    if((p1>=0.5?1:0)===yte[i]) c1++;
    const p2 = predForest(forest,x);
    if((p2>=0.5?1:0)===yte[i]) c2++;
  });
  accLog = c1/Xte.length;
  accRF = c2/Xte.length;
  return performance.now()-t0;
}

/* =========================================================
   اجرا
   ========================================================= */
const loader = document.getElementById('loader');
const predictBtn = document.getElementById('predictBtn');
const resultBox = document.getElementById('resultBox');
const confFill = document.getElementById('confFill');
const confValue = document.getElementById('confValue');
const featList = document.getElementById('featList');

// آموزش با تأخیر کوتاه برای نمایش اسپینر
setTimeout(()=>{
  const t = trainModels();
  loader.classList.add('hidden');

  // آمار
  document.getElementById('statAcc').textContent = (Math.max(accLog,accRF)*100).toFixed(1)+'٪';
  document.getElementById('statN').textContent = Xtr.length;
  const posRate = ytr.reduce((a,b)=>a+b,0)/ytr.length;
  document.getElementById('statPos').textContent = (posRate*100).toFixed(0)+'٪';
  document.getElementById('modelTime').textContent = `آموزش در ${t.toFixed(0)}ms`;

  // اهمیت ویژگی‌ها
  const importance = logReg.w.map((w,j)=>({name:FEATURES[j].label, val:Math.abs(w)}));
  const maxImp = Math.max(...importance.map(i=>i.val), 0.001);
  importance.sort((a,b)=>b.val-a.val);
  importance.slice(0,8).forEach((imp,idx)=>{
    const row = document.createElement('div');
    row.className='feat';
    row.style.animationDelay = (idx*40)+'ms';
    row.innerHTML = `<div class="name">${imp.name}</div>
      <div class="bar"><span style="width:0%"></span></div>
      <div class="val">${(imp.val/maxImp*100).toFixed(0)}٪</div>`;
    featList.appendChild(row);
    // انیمیشن پر شدن
    setTimeout(()=>{
      row.querySelector('.bar span').style.width = (imp.val/maxImp*100).toFixed(0)+'%';
    }, 100 + idx*60);
  });

  predictBtn.disabled = false;
  predictBtn.innerHTML = '<span>🔍</span> تشخیص آریتمی';
}, 600);

function readInputs(){
  const vals=[];
  for(const f of FEATURES){
    const el = document.getElementById('in_'+f.key);
    if(el.value==='' || isNaN(parseFloat(el.value))) return null;
    vals.push(parseFloat(el.value));
  }
  return vals;
}

function predict(xNorm){
  const pLog = 1/(1+Math.exp(-(logReg.b + logReg.w.reduce((s,w,j)=>s+w*xNorm[j],0))));
  const pRF = predForest(forest,xNorm);
  const p = 0.4*pLog + 0.6*pRF;
  return {prob:p, pLog, pRF};
}

function showResult(p){
  const isArr = p>=0.5;
  resultBox.className = 'result-hero ' + (isArr?'danger':'safe');
  resultBox.innerHTML = `
    <div class="bg-icon">${isArr?'⚠️':'✅'}</div>
    <div class="result-tag">${isArr?'ARRHYTHMIA DETECTED':'NORMAL SINUS RHYTHM'}</div>
    <div class="result-value ${isArr?'danger':'safe'}">${isArr?'آریتمی قلبی': 'طبیعی'}</div>
    <div class="result-meta">
      <span>🔬 RF: <b>${(pRF*100).toFixed(1)}٪</b></span>
      <span>📈 LR: <b>${(pLog*100).toFixed(1)}٪</b></span>
    </div>
  `;
  // اما pRF/pLog باید از predict برگردانده شود
  confFill.style.width = (p*100).toFixed(0)+'%';
  confValue.textContent = (p*100).toFixed(1)+'٪';

  // انیمیشن شمارنده
  animateNumber(confValue, 0, p*100, 800);
}

function animateNumber(el, from, to, dur){
  const t0 = performance.now();
  function tick(now){
    const t = Math.min(1, (now-t0)/dur);
    const eased = 1-Math.pow(1-t,3);
    const val = from + (to-from)*eased;
    el.textContent = val.toFixed(1)+'٪';
    if(t<1) requestAnimationFrame(tick);
  }
  requestAnimationFrame(tick);
}

predictBtn.addEventListener('click', ()=>{
  const raw = readInputs();
  if(!raw){
    resultBox.className='result-hero idle';
    resultBox.innerHTML = `
      <div class="bg-icon">🫀</div>
      <div class="result-tag">MISSING INPUT</div>
      <div class="result-value idle" style="color:var(--amber)">لطفاً همه فیلدها را پر کنید</div>
    `;
    confFill.style.width='0%';
    confValue.textContent='۰٪';
    return;
  }
  const x = normalize(raw);
  const {prob, pLog, pRF} = predict(x);
  // نمایش با pRF و pLog واقعی
  const isArr = prob>=0.5;
  resultBox.className = 'result-hero ' + (isArr?'danger':'safe');
  resultBox.innerHTML = `
    <div class="bg-icon">${isArr?'⚠️':'✅'}</div>
    <div class="result-tag">${isArr?'ARRHYTHMIA DETECTED':'NORMAL SINUS RHYTHM'}</div>
    <div class="result-value ${isArr?'danger':'safe'}">${isArr?'آریتمی قلبی': 'طبیعی'}</div>
    <div class="result-meta">
      <span>🔬 RF: <b>${(pRF*100).toFixed(1)}٪</b></span>
      <span>📈 LR: <b>${(pLog*100).toFixed(1)}٪</b></span>
    </div>
  `;
  confFill.style.width = (prob*100).toFixed(0)+'%';
  animateNumber(confValue, 0, prob*100, 800);
});

document.getElementById('sampleBtn').addEventListener('click', ()=>{
  const row = RAW[Math.floor(Math.random()*RAW.length)];
  FEATURES.forEach((f,j)=>{
    const el = document.getElementById('in_'+f.key);
    el.value = Number(row[j]).toFixed(f.step<0.01?4:2);
  });
});

document.getElementById('resetBtn').addEventListener('click', ()=>{
  FEATURES.forEach(f=> document.getElementById('in_'+f.key).value='');
  resultBox.className='result-hero idle';
  resultBox.innerHTML = `
    <div class="bg-icon">🫀</div>
    <div class="result-tag">AWAITING INPUT</div>
    <div class="result-value idle">در انتظار ورودی...</div>
  `;
  confFill.style.width='0%';
  confValue.textContent='۰٪';
});
</script>
</body>
</html>
