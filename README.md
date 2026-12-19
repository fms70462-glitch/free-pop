پارسا: <!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#6558ed">
<title>AHOURA TOOLS | اهورا غفاری</title>

<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root {
  --bg: #f4f6fc;
  --card: #ffffff;
  --text: #172033;
  --muted: #8792a7;
  --primary: #6558ed;
  --border: #e9ecf4;
  --shadow: 0 12px 40px rgba(37,43,80,.08);
}

body.dark {
  --bg: #111526;
  --card: #1c2338;
  --text: #f4f5ff;
  --muted: #a0a9c0;
  --border: #303951;
  --shadow: 0 12px 40px rgba(0,0,0,.2);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: 'Vazirmatn', sans-serif;
  transition: .25s;
}

button, input, textarea, select {
  font: inherit;
}

button {
  cursor: pointer;
}

.container {
  width: min(900px, 92%);
  margin: auto;
}

header {
  padding: 19px 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  display: flex;
  align-items: center;
  gap: 11px;
  font-size: 19px;
  font-weight: 800;
}

.logo-icon {
  width: 44px;
  height: 44px;
  display: grid;
  place-items: center;
  border-radius: 15px;
  color: white;
  background: linear-gradient(135deg,#5145d8,#a18bff);
  font-size: 23px;
  box-shadow: 0 7px 20px #6558ed55;
}

.theme {
  border: 1px solid var(--border);
  background: var(--card);
  color: var(--text);
  border-radius: 13px;
  padding: 10px 14px;
  font-size: 18px;
}

.hero {
  margin-top: 18px;
  padding: 34px;
  border-radius: 27px;
  color: white;
  background: linear-gradient(120deg,#5145d8,#8878ff 65%,#a89cff);
  box-shadow: 0 15px 40px #6558ed35;
  position: relative;
  overflow: hidden;
}

.hero:after {
  content: "✦";
  position: absolute;
  font-size: 180px;
  opacity: .12;
  left: 20px;
  top: -50px;
}

.hero small {
  opacity: .85;
}

.hero h1 {
  font-size: clamp(26px,5vw,39px);
  margin: 12px 0;
}

.hero p {
  opacity: .9;
  margin: 0;
}

.tabs {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin: 25px 0 18px;
}

.tab {
  border: 1px solid var(--border);
  background: var(--card);
  color: var(--text);
  padding: 16px;
  border-radius: 17px;
  font-weight: 700;
  font-size: 15px;
  transition: .2s;
}

.tab.active {
  background: var(--primary);
  color: white;
  border-color: var(--primary);
  box-shadow: 0 7px 20px #6558ed40;
}

.panel {
  display: none;
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 24px;
  padding: 25px;
  box-shadow: var(--shadow);
  animation: show .3s ease;
}

.panel.active {
  display: block;
}

@keyframes show {
  from {
    opacity: 0;
    transform: translateY(8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.panel h2 {
  margin-top: 0;
  font-size: 21px;
}

.description {
  color: var(--muted);
  font-size: 13px;
}

.calc-display {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 19px;
  padding: 20px;
  margin: 20px 0;
}

.calc-display input {
  width: 100%;
  border: 0;
  outline: 0;
  background: transparent;
  color: var(--text);
  font-size: 32px;
  font-weight: 700;
  text-align: left;
  direction: ltr;
}

.result {
  margin-top: 10px;
  color: var(--primary);
  font-size: 18px;
  font-weight: 700;
}

.calc-inputs {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.field label {
  display: block;
  color: var(--muted);
  font-size: 13px;
  margin-bottom: 8px;
}

.field input,
.translate-area,
.language {
  width: 100%;
  background: var(--bg);
  color: var(--text);
  border: 1px solid var(--border);
  outline: none;
  border-radius: 14px;
  padding: 14px;
  font-size: 16px;
}

.operations {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 13px;
  margin-top: 17px;
}

.op {
  padding: 17px;
  border: 0;
  border-radius: 15px;
  background: linear-gradient(135deg,#6558ed,#9183ff);
  color: white;
  font-size: 25px;
  font-weight: 800;
  box-shado
پارسا: w: 0 6px 15px #6558ed30;
  transition: .2s;
}

.op:active {
  transform: scale(.96);
}

.clear {
  width: 100%;
  margin-top: 12px;
  padding: 13px;
  border: 1px solid var(--border);
  border-radius: 13px;
  background: var(--bg);
  color: var(--text);
}

.languages {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  gap: 10px;
  margin: 18px 0;
}

.language {
  cursor: pointer;
}

.swap {
  border: 0;
  width: 42px;
  height: 42px;
  border-radius: 13px;
  background: var(--primary);
  color: white;
  font-size: 20px;
}

.translate-area {
  min-height: 135px;
  resize: vertical;
  line-height: 1.9;
}

.translate-area:focus,
.field input:focus {
  border-color: var(--primary);
}

.translate-btn {
  width: 100%;
  padding: 15px;
  margin-top: 13px;
  border: 0;
  border-radius: 14px;
  color: white;
  background: linear-gradient(120deg,#6558ed,#9585ff);
  font-size: 16px;
  font-weight: 700;
}

.translate-result {
  margin-top: 17px;
  padding: 17px;
  min-height: 90px;
  border-radius: 15px;
  border: 1px solid var(--border);
  background: var(--bg);
  line-height: 2;
  overflow-wrap: anywhere;
}

.actions {
  display: flex;
  gap: 10px;
  margin-top: 12px;
}

.actions button {
  flex: 1;
  padding: 11px;
  border: 1px solid var(--border);
  background: var(--card);
  color: var(--text);
  border-radius: 12px;
}

footer {
  text-align: center;
  padding: 30px 10px;
  color: var(--muted);
  font-size: 13px;
}

footer strong {
  color: var(--primary);
}

@media(max-width:500px) {
  .hero {
    padding: 26px 21px;
  }

  .panel {
    padding: 18px;
  }

  .calc-inputs {
    gap: 9px;
  }
}
</style>
</head>

<body>

<div class="container">

<header>
  <div class="logo">
    <div class="logo-icon">A</div>
    <span>AHOURA TOOLS</span>
  </div>

  <button class="theme" id="themeBtn" aria-label="تغییر پوسته">
    ☾
  </button>
</header>

<section class="hero">
  <small>خوش آمدید به ابزارهای هوشمند</small>

  <h1>سلام، اهورا غفاری! ✨</h1>

  <p>
    یک فضای ساده، زیبا و کاربردی برای محاسبه و ترجمه.
  </p>
</section>

<nav class="tabs">
  <button class="tab active" data-tab="calculator">
    🧮 ماشین‌حساب
  </button>

  <button class="tab" data-tab="translator">
    🌐 مترجم آنلاین
  </button>
</nav>

<!-- ماشین حساب -->

<section class="panel active" id="calculator">

  <h2>ماشین‌حساب ساده</h2>

  <p class="description">
    فقط جمع و ضرب؛ سریع و آسان.
  </p>

  <div class="calc-display">

    <input
      id="calcResult"
      value="0"
      readonly
      aria-label="نتیجه"
    >

    <div class="result" id="calcMessage">
      نتیجه محاسبه اینجا نمایش داده می‌شود
    </div>

  </div>

  <div class="calc-inputs">

    <div class="field">
      <label for="num1">عدد اول</label>

      <input
        id="num1"
        type="number"
        inputmode="decimal"
        placeholder="مثلاً 12"
      >
    </div>

    <div class="field">
      <label for="num2">عدد دوم</label>

      <input
        id="num2"
        type="number"
        inputmode="decimal"
        placeholder="مثلاً 5"
      >
    </div>

  </div>

  <div class="operations">

    <button class="op" onclick="calculate('+')">
      ＋ جمع
    </button>

    <button class="op" onclick="calculate('*')">
      × ضرب
    </button>

  </div>

  <button class="clear" onclick="clearCalc()">
    پاک کردن اعداد
  </button>

</section>

<!-- مترجم آنلاین -->

<section class="panel" id="translator">

  <h2>مترجم آنلاین</h2>

  <p class="description">
    متن را وارد کن و زبان مبدأ و مقصد را انتخاب کن.
  </p>

  <div class="languages">

    <select class="language" id="source">
      <option value="fa">فارسی</option>
      <option value="en" selected>انگلیسی</option>
      <option value="de">آلمانی</option>
      <option value="fr">فرانسوی</option>
      <option value="es">اسپانیایی</option>
      <option value="ar">عربی</option>
      <option value="tr">ترکی</option>
      <option value="it">ایتالیایی</option>
      <option value="ru">روسی</option>
      <option value="ja">ژاپنی</option>
    </select>

    <button
      class="swap"
      onclick=
پارسا: "swapLanguages()"
      title="جابجایی زبان‌ها"
    >
      ⇄
    </button>

    <select class="language" id="target">
      <option value="fa" selected>فارسی</option>
      <option value="en">انگلیسی</option>
      <option value="de">آلمانی</option>
      <option value="fr">فرانسوی</option>
      <option value="es">اسپانیایی</option>
      <option value="ar">عربی</option>
      <option value="tr">ترکی</option>
      <option value="it">ایتالیایی</option>
      <option value="ru">روسی</option>
      <option value="ja">ژاپنی</option>
    </select>

  </div>

  <textarea
    class="translate-area"
    id="sourceText"
    placeholder="متن موردنظر را اینجا بنویس..."
  ></textarea>

  <button
    class="translate-btn"
    id="translateBtn"
    onclick="translateText()"
  >
    ترجمه کن ✨
  </button>

  <div class="translate-result" id="translatedText">
    ترجمه در این قسمت نمایش داده می‌شود.
  </div>

  <div class="actions">

    <button onclick="copyTranslation()">
      کپی ترجمه
    </button>

    <button onclick="clearTranslation()">
      پاک کردن
    </button>

  </div>

  <p class="description" id="translateNote">
    برای ترجمه به اینترنت نیاز است.
    متن برای سرویس ترجمه ارسال می‌شود.
  </p>

</section>

<footer>
  ساخته‌شده با علاقه برای
  <strong>اهورا غفاری</strong> 💜
</footer>

</div>

<script>

// جابه‌جایی بین بخش‌ها

document.querySelectorAll('.tab').forEach(button => {

  button.addEventListener('click', () => {

    document.querySelectorAll('.tab, .panel')
      .forEach(el => el.classList.remove('active'));

    button.classList.add('active');

    document.getElementById(button.dataset.tab)
      .classList.add('active');

  });

});


// تغییر حالت شب و روز

document.getElementById('themeBtn')
.addEventListener('click', () => {

  document.body.classList.toggle('dark');

  document.getElementById('themeBtn').textContent =
    document.body.classList.contains('dark') ? '☀' : '☾';

});


// ماشین حساب جمع و ضرب

function calculate(operator) {

  const a = document.getElementById('num1').value;
  const b = document.getElementById('num2').value;

  const output = document.getElementById('calcResult');
  const message = document.getElementById('calcMessage');

  if (a.trim() === '' || b.trim() === '') {

    message.textContent = 'لطفاً هر دو عدد را وارد کن.';
    output.value = '—';

    return;
  }

  const x = Number(a);
  const y = Number(b);

  if (!Number.isFinite(x) || !Number.isFinite(y)) {

    message.textContent = 'عدد معتبر وارد کن.';
    output.value = '—';

    return;
  }

  const answer = operator === '+' ? x + y : x * y;

  output.value = Number.isFinite(answer)
    ? String(Number(answer.toPrecision(12)))
    : 'خطا';

  message.textContent = operator === '+'
    ? 'حاصل جمع دو عدد'
    : 'حاصل‌ضرب دو عدد';

}


// پاک کردن ماشین حساب

function clearCalc() {

  document.getElementById('num1').value = '';
  document.getElementById('num2').value = '';

  document.getElementById('calcResult').value = '0';

  document.getElementById('calcMessage').textContent =
    'نتیجه محاسبه اینجا نمایش داده می‌شود';

}


// جابه‌جایی زبان‌ها

function swapLanguages() {

  const a = document.getElementById('source');
  const b = document.getElementById('target');

  const value = a.value;

  a.value = b.value;
  b.value = value;

}


// مترجم آنلاین

async function translateText() {

  const text = document.getElementById('sourceText').value.trim();

  const output = document.getElementById('translatedText');

  const btn = document.getElementById('translateBtn');

  const from = document.getElementById('source').value;
  const to = document.getElementById('target').value;

  if (!text) {

    output.textContent = 'ابتدا متنی برای ترجمه وارد کن.';

    return;
  }

  if (from === to) {

    output.textContent = 'زبان مبدأ و مقصد یکسان هستند.';

    return;
  }

  btn.disabled = true;
  btn.textContent = 'در حال ترجمه...';

  output.textContent = 'لطفاً کمی صبر کن...';

  try {

    const url =
      'https://api.mymemory.translated.net/get?q=' +
      encodeURIComponent(text) +
      '&langpair=' +
      e
پارسا: ncodeURIComponent(from + '|' + to);

    const response = await fetch(url);

    if (!response.ok) {
      throw new Error('network');
    }

    const data = await response.json();

    if (data.responseStatus !== 200) {
      throw new Error(data.responseDetails || 'translation');
    }

    output.textContent =
      data.responseData.translatedText || 'ترجمه‌ای دریافت نشد.';

  } catch (error) {

    output.textContent =
      'ترجمه انجام نشد. اتصال اینترنت یا محدودیت سرویس را بررسی کن و دوباره تلاش کن.';

  } finally {

    btn.disabled = false;
    btn.textContent = 'ترجمه کن ✨';

  }

}


// کپی ترجمه

function copyTranslation() {

  const text =
    document.getElementById('translatedText').textContent;

  if (navigator.clipboard && window.isSecureContext) {

    navigator.clipboard.writeText(text)
      .then(() => alert('ترجمه کپی شد.'))
      .catch(() => alert('کپی خودکار ممکن نشد.'));

  } else {

    alert('امکان کپی خودکار در این مرورگر وجود ندارد.');

  }

}


// پاک کردن مترجم

function clearTranslation() {

  document.getElementById('sourceText').value = '';

  document.getElementById('translatedText').textContent =
    'ترجمه در این قسمت نمایش داده می‌شود.';

}

</script>

</body>
</html>
