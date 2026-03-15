<div align="center">

  <!-- 🔥 Most Beautiful Animated Typing Header -->
  <img src="https://readme-typing-svg.herokuapp.com?font=Inter&weight=700&size=38&pause=900&color=00ff9d&center=true&vCenter=true&width=850&lines=👋+Hey+there!;I'm+Syed+Wajahat+Hussain+Kazmi;Final-Semester+Computer+Science+Student;IT+Support+%26+ERP+Specialist;AI+%26+Data+Enthusiast;Open+to+Work+%F0%9F%9A%80" alt="Animated Typing - Syed Wajahat Hussain Kazmi">

  <br><br>

  <h3>
    <span style="background: linear-gradient(90deg, #00bfff, #00ff9d, #ff00cc); -webkit-background-clip: text; -webkit-text-fill-color: transparent; font-size: 1.8rem;">
      🚀 IT Specialist | Data Analyst | AI & ML | ERP | CRM
    </span>
  </h3>

  <!-- Social & Contact -->
  <p>
    <a href="https://linkedin.com/in/syed-wajahat-hussain-kazmi"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white&label=Connect" alt="LinkedIn"></a>
    <a href="mailto:syedwajahat764@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white&label=Email" alt="Email"></a>
    <a href="tel:+923010059719"><img src="https://img.shields.io/badge/Phone-25D366?style=for-the-badge&logo=whatsapp&logoColor=white&label=Call" alt="Phone"></a>
  </p>

  <br>

  <!-- Tech Stack -->
  <h3>🛠️ Tech Stack & Tools</h3>
  <p>
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML">
    <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL">
    <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" alt="Excel">
    <img src="https://img.shields.io/badge/SAP-0072B6?style=for-the-badge&logo=sap&logoColor=white" alt="SAP">
    <img src="https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco">
    <img src="https://img.shields.io/badge/AI-FF6F00?style=for-the-badge&logo=artificial-intelligence&logoColor=white" alt="AI">
    <img src="https://img.shields.io/badge/KNIME-00C853?style=for-the-badge&logo=knime&logoColor=white" alt="KNIME">
  </p>

  <img src="https://img.shields.io/badge/🌟-Open%20To%20Work-00ff9d?style=for-the-badge" alt="Open to Work">
  <img src="https://img.shields.io/badge/📍-Muzaffarabad,%20Pakistan-FF6F00?style=for-the-badge" alt="Location">

</div>

---

### 🌟 About Me
Dynamic **Computer Science** student with **6+ years** of real-world IT & ERP experience. Passionate about optimizing systems, automating processes, and turning data into actionable insights. Certified in **Modern AI**, **Cybersecurity**, and **Networking**. 

Strong analytical thinker who loves solving complex problems and delivering results in fast-paced environments.

---

### 🎮 Snake Game 🐍 – Play Right Here! (After Tech Stack)
<div style="background: linear-gradient(135deg, #0f0f0f, #1a1a2e); padding: 30px; border-radius: 25px; max-width: 460px; margin: 40px auto; box-shadow: 0 0 35px rgba(0, 255, 157, 0.4); text-align: center; border: 3px solid #00ff9d;">

  <h3 style="color:#00ff9d; margin-bottom:12px;">🐍 Classic Snake Game</h3>
  <p style="color:#ffffff; font-size:15px;">Use <strong>↑ ↓ ← → Arrow Keys</strong> to control • Eat red food to grow • Built to showcase my coding & logic skills!</p>

  <canvas id="snakeCanvas" width="400" height="400" style="border: 5px solid #00ff9d; background:#111; border-radius:12px; box-shadow: 0 0 20px #00ff9d;"></canvas>

  <p style="color:#fff; font-size:22px; margin:18px 0 8px;">Score: <span id="score" style="color:#00ff9d; font-weight:bold;">0</span></p>

  <div id="gameStatus" style="color:#ff3366; font-size:19px; min-height:48px;"></div>

  <button onclick="resetGame()" style="padding:12px 28px; background:#00ff9d; color:#000; border:none; border-radius:10px; font-weight:bold; cursor:pointer; font-size:16px;">Restart Game</button>

</div>

<script>
  const canvas = document.getElementById('snakeCanvas');
  const ctx = canvas.getContext('2d');
  const GRID = 20;
  const TILE = 20;

  let snake, foodX, foodY, dx, dy, score, gameInterval, isGameOver;

  function placeFood() {
    do {
      foodX = Math.floor(Math.random() * TILE);
      foodY = Math.floor(Math.random() * TILE);
    } while (snake.some(s => s.x === foodX && s.y === foodY));
  }

  function draw() {
    ctx.fillStyle = '#111111';
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    ctx.fillStyle = '#00ff9d';
    snake.forEach(part => {
      ctx.fillRect(part.x * GRID, part.y * GRID, GRID - 2, GRID - 2);
    });

    ctx.fillStyle = '#ff3366';
    ctx.beginPath();
    ctx.arc(foodX * GRID + GRID/2, foodY * GRID + GRID/2, GRID/2 - 3, 0, Math.PI * 2);
    ctx.fill();
  }

  function update() {
    if (isGameOver) return;

    const head = { x: snake[0].x + dx, y: snake[0].y + dy };

    if (head.x < 0 || head.x >= TILE || head.y < 0 || head.y >= TILE || snake.some(s => s.x === head.x && s.y === head.y)) {
      gameOver();
      return;
    }

    snake.unshift(head);

    if (head.x === foodX && head.y === foodY) {
      score += 10;
      document.getElementById('score').textContent = score;
      placeFood();
    } else {
      snake.pop();
    }

    draw();
  }

  function gameOver() {
    isGameOver = true;
    clearInterval(gameInterval);
    document.getElementById('gameStatus').innerHTML = `💥 GAME OVER!<br>Final Score: ${score}`;
  }

  function changeDirection(e) {
    if (isGameOver) return;
    switch (e.key) {
      case 'ArrowLeft':  if (dx !== 1) { dx = -1; dy = 0; } break;
      case 'ArrowUp':    if (dy !== 1) { dx = 0; dy = -1; } break;
      case 'ArrowRight': if (dx !== -1) { dx = 1; dy = 0; } break;
      case 'ArrowDown':  if (dy !== -1) { dx = 0; dy = 1; } break;
    }
  }

  function startGame() {
    snake = [{x:13,y:10}, {x:12,y:10}, {x:11,y:10}];
    dx = 1; dy = 0;
    score = 0;
    isGameOver = false;
    document.getElementById('score').textContent = score;
    document.getElementById('gameStatus').innerHTML = '';
    placeFood();
    draw();
    if (gameInterval) clearInterval(gameInterval);
    gameInterval = setInterval(update, 130);
  }

  function resetGame() {
    startGame();
  }

  document.addEventListener('keydown', changeDirection);
  window.addEventListener('load', startGame);
</script>

---

### 🎓 Education
- **Bachelor of Science in Computer Science**  
  Virtual University of Pakistan • Feb 2022 – Present

- **Intermediate (Pre-Engineering)**  
  Quaid-e-Azam Science College, Muzaffarabad • Aug 2017 – Jun 2019

---

### 💼 Professional Experience

**CSR – Vehicle Protection Services**  
**Onyx Communications, Lahore** • Jan 2026 – Present  
- ✅ Full-cycle call screening & lead qualification for vehicle service contracts  
- ✅ 100% script adherence with friendly, conversational tone  
- ✅ Built strong rapport and positioned company as a trusted partner

**Senior IT Officer**  
**Premier Sales (Pvt.) Ltd, Muzaffarabad** • Jul 2024 – Jun 2025  
- ✅ Led IT projects, vendor coordination & team mentoring  
- ✅ Optimized ERP & SalesFlo systems for real-time sales reporting & order management  
- ✅ Automated claims, returns & reconciliation processes → faster cash collection  
- ✅ Improved field sales operations in high-volume FMCG environment  
- ✅ Created SOPs and trained teams for seamless growth

**IT Officer**  
**Premier Sales (Pvt.) Ltd, Muzaffarabad** • Jul 2019 – Jun 2024  
- ✅ Accurate ERP data entry & maintenance of sales/purchase records  
- ✅ Handled customer queries & cross-team coordination  
- ✅ Managed financial records in accountant’s absence  
- ✅ Supported data reconciliation and continuous process improvement

---

### 🛠️ Skills

**Technical**  
• HTML • SQL • Python • Advanced Excel • SAP ERP • CRM • Data Cleaning & Visualization • MS Outlook

**Soft Skills**  
• Communication • Project Management • Analytical Thinking • Problem Solving • Team Collaboration • Adaptability

---

### 📜 Certifications
- **CCNA: Introduction to Networks** – Cisco  
- **Introduction to Modern AI** – Cisco  
- **Introduction to Cybersecurity** – Cisco  
- **AI-Powered Data & Product Masterclass** – MTF Institute  
- **AI in Action Job Simulation** – Forage  
- **Basic Proficiency in KNIME Analytics Platform** – KNIME

---

### 🏆 Awards & Training
- **Best Speaker Award** 🥇 (Nov 2022 & Apr 2023) – Premier Sales (Pvt.) Ltd  
- **Soft Skills Training** – International Centre for Migration Policy Development (Feb 2026)  
- **Training of Trainers** – Helping Hand Pakistan (Aug 2025)

---

<div align="center">

  <h3>🌐 Let's Connect & Build Something Amazing Together!</h3>

  <p>
    <strong>📧 syedwajahat764@gmail.com</strong><br>
    <strong>📱 +92 301 0059719</strong><br>
    <strong>📍 Muzaffarabad, Pakistan</strong>
  </p>

  <br>
  <img src="https://img.shields.io/badge/Thank%20You%20for%20Visiting-00ff9d?style=for-the-badge" alt="Thank You">

</div>
