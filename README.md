<!DOCTYPE html><html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Maktabi Akram</title>
  <style>
    * {
      box-sizing: border-box;
    }
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: #0e0e0e;
      color: #fff;
    }
    header {
      background: linear-gradient(90deg, #4a90e2, #6cc1ff);
      padding: 1rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      position: relative;
      overflow: hidden;
    }
    header::before, header::after {
      content: '';
      position: absolute;
      width: 100px;
      height: 100px;
      background: rgba(255, 255, 255, 0.1);
      box-shadow: 0 0 20px 5px #00ffff;
      animation: float 6s linear infinite;
    }
    header::after {
      top: auto;
      bottom: 0;
      right: 0;
    }
    @keyframes float {
      0% { transform: translate(0, 0); }
      50% { transform: translate(20px, 20px); }
      100% { transform: translate(0, 0); }
    }
    nav a {
      margin: 0 15px;
      color: white;
      text-decoration: none;
      font-weight: bold;
      cursor: pointer;
    }
    nav a:hover {
      text-decoration: underline;
    }
    .lang-buttons {
      margin: 1rem;
      text-align: center;
    }
    .lang-buttons button {
      margin: 0.5rem;
      padding: 0.5rem 1rem;
      border: none;
      border-radius: 5px;
      background: #4a90e2;
      color: white;
      cursor: pointer;
    }
    .container {
      padding: 2rem;
    }
    .section {
      display: none;
      border-radius: 20px;
      padding: 2rem;
      margin: 1rem auto;
      max-width: 900px;
      position: relative;
      overflow: hidden;
    }
    .section.active {
      display: block;
    }
    #home {
      background: radial-gradient(circle at top left, #1f1fff, #001133);
    }
    #about {
      background: linear-gradient(135deg, #00cba9, #003f39);
    }
    #contact {
      background: linear-gradient(135deg, #2d003f, #000);
    }
    .section::before, .section::after {
      content: '';
      position: absolute;
      width: 50px;
      height: 50px;
      background: rgba(0, 255, 255, 0.1);
      box-shadow: 0 0 15px 4px #00ffff;
      animation: float 5s ease-in-out infinite;
    }
    .section::after {
      bottom: 0;
      right: 0;
    }
    footer {
      background-color: #111;
      color: #aaa;
      text-align: center;
      padding: 1rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body><header>
  <div><strong>Maktabi Akram</strong></div>
  <nav>
    <a onclick="showSection('home')">Bosh sahifa</a>
    <a onclick="showSection('about')">Biz haqimizda</a>
    <a onclick="showSection('contact')">Aloqa</a>
  </nav>
</header><div class="lang-buttons">
  <button onclick="setLang('uz')">O‘zbek</button>
  <button onclick="setLang('ru')">Русский</button>
  <button onclick="setLang('en')">English</button>
  <button onclick="setLang('tj')">Тоҷикӣ</button>
</div><div class="container">
  <div id="home" class="section active">
    <h1 id="homeTitle"></h1>
    <p id="homeContent"></p>
  </div>  <div id="about" class="section">
    <h1 id="aboutTitle"></h1>
    <p id="aboutContent"></p>
  </div>  <div id="contact" class="section">
    <h1 id="contactTitle"></h1>
    <p id="contactContent"></p>
  </div>
</div><footer>
  &copy; 2025 Maktabi Akram. Barcha huquqlar himoyalangan.
</footer><script>
  const texts = {
    uz: {
      homeTitle: "Bosh sahifaga xush kelibsiz!",
      homeContent: "Bu sayt Maktabi Akram o‘quvchilari uchun mo‘ljallangan. O‘quvchilarimiz zamonaviy bilimlarni egallab, kelajak uchun tayyor bo‘lishadi. Har bir bo‘lim yangi texnologiyalar va yangiliklar bilan boyitilgan.",
      aboutTitle: "Biz haqimizda",
      aboutContent: "Xususiy “Akram” maktabi Spitamen tumani Istiqlol qishloq jamiyatida joylashgan. Maktab mahalliy tadbirkor Olimjon Yuldoshev tomonidan qurilgan. Ta’lim binosi 2 qavatdan va 12 ta sinfxonadan iborat. Viloyat raisi tashrifi chog‘ida ma’lum qilinishicha, maktab 0,37 gektar maydonda qurilgan bo‘lib, unda 100 o‘rinli oshxona, 20 o‘rinli yotoqxona va 100 o‘rinli o‘quv zali mavjud. Xususiy “Akram” maktabida o‘quvchilarni kasbiy tayyorgarlikka jalb etish maqsadida turli tadbirlar tashkil etilgan. Istiqlol qishloq jamiyati o‘quvchilari va o‘qituvchilari bilan suhbat davomida viloyat raisi zamonaviy maktab ochilishi bilan tabrikladi. Viloyat rahbari har yili xususiy ta’lim muassasalari soni ortib borayotganini ta’kidladi. Shuningdek, u o‘quvchilar aniq fanlar, xorijiy tillar va axborot texnologiyalarini chuqur o‘rganishga alohida e’tibor qaratishlari zarurligini qayd etdi.",
      contactTitle: "Aloqa",
      contactContent: "Beeline: +998 91 986 75 00\nTcell: +998 92 222 09 27"
    },
    ru: {
      homeTitle: "Добро пожаловать на главную страницу!",
      homeContent: "Этот сайт предназначен для учащихся Maktabi Akram. Мы обучаем новым технологиям и готовим лидеров будущего.",
      aboutTitle: "О нас",
      aboutContent: "Maktabi Akram — современное образовательное учреждение, где применяются инновационные методы, IT и языковое обучение. У нас индивидуальный подход, библиотека, лаборатории и опытные преподаватели.",
      contactTitle: "Контакты",
      contactContent: "Beeline: +998 91 986 75 00\nTcell: +998 92 222 09 27"
    },
    en: {
      homeTitle: "Welcome to the homepage!",
      homeContent: "This site is for students of Maktabi Akram. We provide modern education and prepare students for a digital future.",
      aboutTitle: "About Us",
      aboutContent: "Maktabi Akram is a modern educational institution focused on innovation, IT, languages, and creative thinking. We offer a library, IT labs, sports halls, and expert teachers with a student-centered approach.",
      contactTitle: "Contact",
      contactContent: "Beeline: +998 91 986 75 00\nTcell: +998 92 222 09 27"
    },
    tj: {
      homeTitle: "Хуш омадед ба саҳифаи асосӣ!",
      homeContent: "Ин сомона барои хонандагони мактаби Акрам пешбинӣ шудааст. Онҳо дониши муосирро омӯхта, барои оянда омода мешаванд.",
      aboutTitle: "Дар бораи мо",
      aboutContent: "Мактаби хусусии «Акрам» дар ҷамоати деҳаи Истиқлоли ноҳияи Спитамен ҷойгир аст. Он аз ҷониби соҳибкори маҳаллӣ Олимҷон Юлдашев бунёд шудааст. Бинои таълимӣ аз 2 ошёна ва 12 синфхона иборат аст. Дар вақти боздид ба раиси вилоят иттилоъ доданд, ки мактаб дар масоҳати 0,37 гектар сохта шудааст ва дорои ошхонаи 100 ҷойи нишаст, хобгоҳи 20 нафар ва толори хониши 100 ҷой мебошад. Бо мақсади ҷалби донишомӯзон ба тайёрии касбӣ дар мактаби хусусии «Акрам» чорабиниҳои гуногун баргузор карда шуданд. Дар мулоқот бо хонандагон ва омӯзгорони деҳа раиси вилоят онҳоро бо кушодашавии мактаби муосир табрик гуфт. Раис таъкид намуд, ки ҳар сол шумораи муассисаҳои хусусии таълимӣ меафзояд. Ҳамчунин таъкид шуд, ки хонандагон бояд ба омӯзиши фанҳои дақиқ, забонҳои хориҷӣ ва технологияи иттилоотӣ аҳамияти махсус зоҳир намоянд.",
      contactTitle: "Тамос",
      contactContent: "Beeline: +998 91 986 75 00\nTcell: +998 92 222 09 27"
    }
  };

  function setLang(lang) {
    document.getElementById("homeTitle").innerText = texts[lang].homeTitle;
    document.getElementById("homeContent").innerText = texts[lang].homeContent;
    document.getElementById("aboutTitle").innerText = texts[lang].aboutTitle;
    document.getElementById("aboutContent").innerText = texts[lang].aboutContent;
    document.getElementById("contactTitle").innerText = texts[lang].contactTitle;
    document.getElementById("contactContent").innerText = texts[lang].contactContent;
  }

  function showSection(sectionId) {
    document.querySelectorAll('.section').forEach(sec => sec.classList.remove('active'));
    document.getElementById(sectionId).classList.add('active');
  }

  // Set default language on load
  setLang('uz');
</script></body>
</html># Maktabi-Akram
