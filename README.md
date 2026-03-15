<div align="center">

  <!-- 🔥 Animated Typing Header (Most Beautiful Animation at Start) -->
  <img src="https://readme-typing-svg.herokuapp.com?font=Inter&weight=700&size=38&pause=900&color=00ff9d&center=true&vCenter=true&width=850&lines=👋+Hey+there!;I'm+Syed+Wajahat+Hussain+Kazmi;Final-Semester+Computer+Science+Student;IT+Support+%26+ERP+Specialist;AI+%26+Data+Enthusiast;Open+to+Work+%F0%9F%9A%80" alt="Animated Typing - Syed Wajahat Hussain Kazmi">

  <br><br>

  <h3>
    <span style="background: linear-gradient(90deg, #00bfff, #00ff9d, #ff00cc); -webkit-background-clip: text; -webkit-text-fill-color: transparent; font-size: 1.8rem;">
      🚀 Seeking Entry-Level Roles in IT • Data Analysis • AI • ERP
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
  <img src="https://img.shields.io/badge/📍-Lahore,%20Pakistan-FF6F00?style=for-the-badge" alt="Location">

</div>

---

### 🌟 About Me
Dynamic **Computer Science** student with **6+ years** of real-world IT & ERP experience. Passionate about optimizing systems, automating processes, and turning data into actionable insights. Certified in **Modern AI**, **Cybersecurity**, and **Networking**. 

Strong analytical thinker who loves solving complex problems and delivering results in fast-paced environments.

---

### 🎮 Python Game Display – Play Right Here! (Below Introduction)

<div style="background: linear-gradient(135deg, #0f0f0f, #1a1a2e); padding: 25px; border-radius: 20px; max-width: 420px; margin: 30px auto; box-shadow: 0 0 30px rgba(0, 255, 157, 0.3); text-align: center; border: 2px solid #00ff9d;">
  
  <h3 style="color:#00ff9d; margin-bottom:10px;">🐍 Python-Inspired Number Guessing Game</h3>
  <p style="color:#ffffff; font-size:14px;">I thought of a number between <strong>1 and 100</strong>.<br>Can you guess it? (Demo powered by my Python skills)</p>
  
  <input id="guessInput" type="number" min="1" max="100" placeholder="Enter your guess" 
         style="padding:12px; width:70%; border-radius:10px; border:none; font-size:18px; background:#222; color:#fff; text-align:center;">
  
  <button onclick="checkGuess()" 
          style="margin-top:10px; padding:12px 25px; background:#00ff9d; color:#000; border:none; border-radius:10px; font-weight:bold; cursor:pointer; font-size:16px;">
    GUESS 🚀
  </button>
  
  <p id="result" style="margin-top:15px; font-size:18px; font-weight:bold; min-height:28px;"></p>
  <p id="attempts" style="color:#aaa; font-size:14px;">Attempts: <span id="count">0</span></p>

</div>

<script>
  let secretNumber = Math.floor(Math.random() * 100) + 1;
  let attempts = 0;
  function checkGuess() {
    const guess = parseInt(document.getElementById('guessInput').value);
    attempts++;
    document.getElementById('count').innerText = attempts;
    const result = document.getElementById('result');
    if (isNaN(guess) || guess < 1 || guess > 100) {
      result.style.color = '#ff5555';
      result.innerHTML = '❌ Please enter a number between 1-100';
    } else if (guess < secretNumber) {
      result.style.color = '#ffcc00';
      result.innerHTML = '📉 Too low! Try higher';
    } else if (guess > secretNumber) {
      result.style.color = '#ffcc00';
      result.innerHTML = '📈 Too high! Try lower';
    } else {
      result.style.color = '#00ff9d';
      result.innerHTML = `🎉 Correct! It was ${secretNumber}<br><small>You won in ${attempts} attempts!</small>`;
      document.getElementById('guessInput').disabled = true;
    }
  }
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
    <strong>📍 Lahore, Pakistan</strong>
  </p>

  <br>
  <img src="https://img.shields.io/badge/Thank%20You%20for%20Visiting-00ff9d?style=for-the-badge" alt="Thank You">

</div>
