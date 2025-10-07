# Navdeep
Personal web site 
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Navdeep Sharma - Personal Site</title>
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: "Poppins", sans-serif;
      background: linear-gradient(120deg, #2193b0, #6dd5ed, #b5fffc, #2193b0);
      background-size: 400% 400%;
      animation: gradientMove 15s ease infinite;
      color: white;
      margin: 0;
      padding: 0;
    }

    @keyframes gradientMove {
      0% {background-position: 0% 50%;}
      50% {background-position: 100% 50%;}
      100% {background-position: 0% 50%;}
    }

    header {
      padding: 60px 20px;
      text-align: center;
    }

    h1 {
      font-size: 2.8em;
      margin-bottom: 10px;
    }

    h2 {
      font-size: 2em;
      margin-bottom: 20px;
    }

    p {
      font-size: 1.1em;
      margin-bottom: 20px;
    }

    .btn {
      background: #fff;
      color: #2193b0;
      padding: 12px 30px;
      border-radius: 30px;
      text-decoration: none;
      font-weight: bold;
      box-shadow: 0 4px 6px rgba(0,0,0,0.2);
      transition: all 0.3s ease;
      display: inline-block;
    }

    .btn:hover {
      background: #2193b0;
      color: #fff;
      transform: translateY(-2px);
      box-shadow: 0 6px 10px rgba(0,0,0,0.3);
    }

    section {
      padding: 60px 20px;
      text-align: center;
    }

    .portfolio {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      max-width: 1000px;
      margin: 0 auto;
    }

    .project-card {
      background: rgba(255, 255, 255, 0.1);
      padding: 20px;
      border-radius: 15px;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .project-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 6px 12px rgba(0,0,0,0.3);
    }

    .social-links a {
      margin: 0 10px;
      color: white;
      font-size: 1.5em;
      text-decoration: none;
      transition: color 0.3s;
    }

    .social-links a:hover {
      color: #ffeb3b;
    }

    footer {
      padding: 20px;
      font-size: 0.9em;
      background: rgba(255,255,255,0.1);
      text-align: center;
    }

    @media (max-width: 600px) {
      h1 { font-size: 2em; }
      h2 { font-size: 1.5em; }
      p { font-size: 1em; }
      .btn { padding: 10px 20px; }
      .social-links a { font-size: 1.3em; }
    }
  </style>
  <!-- Font Awesome for social icons -->
  <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>नवदीप शर्मा</h1>
    <p>सेल्स मार्केटिंग प्रोफेशनल | भविष्य का ऑनलाइन बिज़नेस ओनर 🚀</p>
    <a href="mailto:navdeep@example.com" class="btn" aria-label="Contact Navdeep Sharma">संपर्क करें</a>
  </header>

  <!-- About Me Section -->
  <section id="about">
    <h2>मेरे बारे में</h2>
    <p>मैं नवदीप शर्मा, एक सेल्स मार्केटिंग प्रोफेशनल हूँ। मुझे नए बिज़नेस आइडियाज़ और ऑनलाइन बिज़नेस की दुनिया में अनुभव हासिल करना पसंद है। मैं हमेशा सीखने और खुद को बेहतर बनाने के लिए तैयार रहता हूँ।</p>
  </section>

  <!-- Portfolio Section -->
  <section id="portfolio">
    <h2>मेरे प्रोजेक्ट्स</h2>
    <div class="portfolio">
      <div class="project-card">
        <h3>Online Store Concept</h3>
        <p>एक विचार ऑनलाइन बेडशीट और ब्लैंकेट के लिए।</p>
      </div>
      <div class="project-card">
        <h3>Marketing Campaign</h3>
        <p>एक सेल्स मार्केटिंग कैंपेन की रणनीति और परिणाम।</p>
      </div>
      <div class="project-card">
        <h3>Personal Blog</h3>
        <p>कृषि और कीटनाशक पर मेरी रिसर्च और ब्लॉग।</p>
      </div>
    </div>
  </section>

  <!-- Social Links Section -->
  <section id="social">
    <h2>मुझे सोशल मीडिया पर फॉलो करें</h2>
    <div class="social-links">
      <a href="#" target="_blank" aria-label="LinkedIn"><i class="fab fa-linkedin"></i></a>
      <a href="#" target="_blank" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
      <a href="#" target="_blank" aria-label="Instagram"><i class="fab fa-instagram"></i></a>
      <a href="#" target="_blank" aria-label="Facebook"><i class="fab fa-facebook"></i></a>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    © 2025 Navdeep Sharma | सर्वाधिकार सुरक्षित
  </footer>

</body>
</html>
