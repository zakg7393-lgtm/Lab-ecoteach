<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>EcoTeach — Биология және Экология Платформасы</title>
  <style>
    :root {
      --bg: #f4f7f5;
      --card: #ffffff;
      --primary: #1b6b48;
      --primary-dark: #124b32;
      --text: #1e2923;
      --muted: #55655c;
      --border: #dce6e0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    header {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      color: #fff;
      padding: 2.5rem 1.25rem;
      text-align: center;
    }

    header h1 {
      font-size: 2rem;
      margin-bottom: 0.5rem;
    }

    header p {
      max-width: 680px;
      margin: 0 auto;
      opacity: 0.92;
    }

    main {
      max-width: 960px;
      margin: 2rem auto;
      padding: 0 1.25rem 3rem;
    }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1.5rem;
    }

    .tab-btn {
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      padding: 0.6rem 1rem;
      border-radius: 8px;
      cursor: pointer;
      font-size: 0.95rem;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    .tab-btn.active,
    .tab-btn:hover {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.04);
    }

    .card h2 {
      color: var(--primary-dark);
      margin-bottom: 0.75rem;
      font-size: 1.4rem;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1rem;
      margin-top: 1.25rem;
    }

    .mini-box {
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1rem;
      background: #fafcfb;
    }

    .mini-box h3 {
      font-size: 1.05rem;
      margin-bottom: 0.4rem;
      color: var(--primary);
    }

    .mini-box p {
      font-size: 0.92rem;
      color: var(--muted);
    }

    .panel {
      display: none;
    }

    .panel.active {
      display: block;
    }

    footer {
      text-align: center;
      padding: 1.5rem;
      color: var(--muted);
      font-size: 0.88rem;
    }
  </style>
</head>
<body>
  <header>
    <h1>EcoTeach Платформасы</h1>
    <p>Оқушыларға арналған экологиялық мәдениет, табиғатты зерттеу және цифрлық ортадағы саулық бойынша оқу-зертханалық кеңістік.</p>
  </header>

  <main>
    <div class="tabs" role="tablist">
      <button class="tab-btn active" data-tab="overview">Жалпы шолу</button>
      <button class="tab-btn" data-tab="co2">Ауа және CO₂</button>
      <button class="tab-btn" data-tab="digital">Цифрлық гигиена</button>
      <button class="tab-btn" data-tab="labs">Зертханалық тапсырмалар</button>
    </div>

    <section id="overview" class="panel active card">
      <h2>Платформа мақсаты</h2>
      <p>Бұл бет — платформаның жұмыс істеп тұрғанын тексеруге және негізгі бөлімдерді жүйелеуге арналған бастапқы нұсқа. Кейін мұнда жаңа сабақтар, зертханалық жұмыстар мен тест материалдарын толықтыруға болады.</p>
      <div class="grid">
        <div class="mini-box">
          <h3>Экологиялық сауаттылық</h3>
          <p>Күнделікті өмірдегі экологиялық факторларды талдау және қоршаған ортаны қорғау дағдылары.</p>
        </div>
        <div class="mini-box">
          <h3>Зерттеу және тәжірибе</h3>
          <p>Деректермен жұмыс істеу, салыстыру және қарапайым зертханалық бақылаулар жүргізу.</p>
        </div>
        <div class="mini-box">
          <h3>Саналы әдеттер</h3>
          <p>Оқу кезіндегі жайлылық, уақытты тиімді бөлу және денсаулықты сақтау қағидалары.</p>
        </div>
      </div>
    </section>

    <section id="co2" class="panel card">
      <h2>Сыныптағы ауа сапасы және CO₂</h2>
      <p>Жабық бөлмеде адам көп болғанда және ауа алмасуы азайғанда көмірқышқыл газының ($\text{CO}_2$) концентрациясы артуы мүмкін. Бұл зейін шоғырландыруға және шаршау деңгейіне әсер етеді.</p>
      <div class="grid">
        <div class="mini-box">
          <h3>Бақылау қадамы</h3>
          <p>Сабақ басында, ортасында және соңында бөлмені желдету жиілігі мен оқушылардың жағдайын салыстырыңыз.</p>
        </div>
        <div class="mini-box">
          <h3>Қорытынды жасау</h3>
          <p>Өлшемдер мен бақылауларды кестеге түсіріп, ауаны жаңартудың нақты әсерін бағалаңыз.</p>
        </div>
      </div>
    </section>

    <section id="digital" class="panel card">
      <h2>Цифрлық гигиена және көз саулығы</h2>
      <p>Экран алдында ұзақ отырғанда көздің талуын азайту және жұмыс ырғағын сақтау үшін үзіліс жасау, жарықты дұрыс реттеу және экран қашықтығын қадағалау маңызды.</p>
      <div class="grid">
        <div class="mini-box">
          <h3>Үзіліс тәртібі</h3>
          <p>Әр 20–30 минут сайын көзді алыс нүктеге бағыттап, қысқа демалыс жасаңыз.</p>
        </div>
        <div class="mini-box">
          <h3>Жұмыс орны</h3>
          <p>Экранның жарықтығын айналадағы жарыққа сәйкестендіріп, отыру қалпын түзеңіз.</p>
        </div>
      </div>
    </section>

    <section id="labs" class="panel card">
      <h2>Зертханалық және практикалық бөлім</h2>
      <p>Бұл бөлімге кейін виртуалды тәжірибелерді, бақылау парақтарын және оқушыларға арналған тапсырмалар сілтемелерін қосуға болады.</p>
      <div class="grid">
        <div class="mini-box">
          <h3>1-модуль</h3>
          <p>Тақырыпты таңдау, болжам құру және бастапқы деректерді жинау.</p>
        </div>
        <div class="mini-box">
          <h3>2-модуль</h3>
          <p>Нәтижелерді салыстыру, график немесе кесте жасау және қорытынды шығару.</p>
        </div>
      </div>
    </section>
  </main>

  <footer>
    EcoTeach • GitHub Pages арқылы жарияланған оқу платформасы
  </footer>

  <script>
    const buttons = document.querySelectorAll(".tab-btn");
    const panels = document.querySelectorAll(".panel");

    buttons.forEach((btn) => {
      btn.addEventListener("click", () => {
        const targetId = btn.getAttribute("data-tab");

        buttons.forEach((b) => b.classList.remove("active"));
        panels.forEach((p) => p.classList.remove("active"));

        btn.classList.add("active");
        document.getElementById(targetId).classList.add("active");
      });
    });
  </script>
</body>
</html>
