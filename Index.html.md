# MSN-QUIZ
MSN Educational Academy - Railway Signal Tech Quiz with Timer and Score Card
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Signal Tech 3 Paper - Railway Quiz</title>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@600;700&family=Noto+Sans:wght@400;600;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --blue: #003087;
    --blue2: #0057b8;
    --blue3: #1976d2;
    --gold: #FFB300;
    --green: #2e7d32;
    --red: #c62828;
    --bg: #e8f0fe;
    --white: #ffffff;
    --shadow: 0 4px 24px rgba(0,48,135,0.13);
  }

  * { margin:0; padding:0; box-sizing:border-box; }

  body {
    font-family: 'Noto Sans', sans-serif;
    background: linear-gradient(135deg, #e8f0fe 0%, #bbdefb 100%);
    min-height: 100vh;
    padding: 20px 10px;
  }

  /* ── HEADER ── */
  .header {
    background: linear-gradient(135deg, #001f6b 0%, #003087 60%, #0057b8 100%);
    border-radius: 16px;
    padding: 24px 20px 18px;
    text-align: center;
    margin-bottom: 20px;
    box-shadow: var(--shadow);
    position: relative;
    overflow: hidden;
  }
  .header::before {
    content: '🚦';
    position: absolute; top: 10px; left: 16px;
    font-size: 28px; opacity: 0.3;
  }
  .header::after {
    content: '🚂';
    position: absolute; top: 10px; right: 16px;
    font-size: 28px; opacity: 0.3;
  }
  .header h1 {
    font-family: 'Rajdhani', sans-serif;
    font-size: clamp(22px, 5vw, 36px);
    color: #FFB300;
    letter-spacing: 2px;
    text-shadow: 0 2px 8px rgba(0,0,0,0.4);
  }
  .header p {
    color: rgba(255,255,255,0.85);
    font-size: 13px;
    margin-top: 5px;
    font-weight: 600;
    letter-spacing: 1px;
  }
  .rules-bar {
    display: flex;
    justify-content: center;
    gap: 16px;
    flex-wrap: wrap;
    margin-top: 12px;
  }
  .rule-chip {
    background: rgba(255,255,255,0.12);
    border: 1px solid rgba(255,179,0,0.4);
    color: #FFD54F;
    font-size: 11px;
    font-weight: 700;
    padding: 4px 12px;
    border-radius: 20px;
    letter-spacing: 0.5px;
  }

  /* ── TIMER ── */
  .timer-box {
    background: var(--white);
    border-radius: 12px;
    padding: 14px 20px;
    margin-bottom: 18px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    box-shadow: var(--shadow);
    border-left: 5px solid var(--blue3);
  }
  .timer-label { color: var(--blue); font-weight: 700; font-size: 14px; }
  .timer-display {
    font-family: 'Rajdhani', sans-serif;
    font-size: 32px;
    font-weight: 700;
    color: var(--blue);
    letter-spacing: 2px;
    transition: color 0.3s;
  }
  .timer-display.warning { color: #e65100; }
  .timer-display.danger { color: #c62828; animation: blink 0.7s infinite; }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.4} }

  .progress-bar-wrap {
    background: #e0e0e0;
    border-radius: 8px;
    height: 8px;
    flex: 1;
    margin: 0 16px;
    overflow: hidden;
  }
  .progress-bar {
    height: 100%;
    background: linear-gradient(90deg, #1976d2, #FFB300);
    border-radius: 8px;
    transition: width 1s linear;
  }

  /* ── QUESTION CARD ── */
  .quiz-area { max-width: 720px; margin: 0 auto; }

  .q-counter {
    text-align: right;
    color: var(--blue2);
    font-weight: 700;
    font-size: 13px;
    margin-bottom: 8px;
    letter-spacing: 1px;
  }

  .question-card {
    background: var(--white);
    border-radius: 16px;
    padding: 24px 22px;
    box-shadow: var(--shadow);
    border-top: 4px solid var(--blue3);
    animation: slideIn 0.4s ease;
  }
  @keyframes slideIn {
    from { opacity:0; transform: translateY(16px); }
    to { opacity:1; transform: translateY(0); }
  }

  .q-number {
    display: inline-block;
    background: var(--blue);
    color: var(--gold);
    font-family: 'Rajdhani', sans-serif;
    font-size: 14px;
    font-weight: 700;
    padding: 3px 12px;
    border-radius: 6px;
    margin-bottom: 12px;
    letter-spacing: 1px;
  }

  .q-text-en {
    font-size: clamp(14px, 2.5vw, 17px);
    font-weight: 700;
    color: var(--blue);
    line-height: 1.5;
    margin-bottom: 6px;
  }
  .q-text-hi {
    font-size: clamp(12px, 2vw, 14px);
    color: #1565c0;
    font-weight: 600;
    margin-bottom: 18px;
    line-height: 1.5;
    padding-left: 4px;
    border-left: 3px solid #90caf9;
    padding-left: 10px;
  }

  /* ── OPTIONS ── */
  .options { display: flex; flex-direction: column; gap: 10px; }

  .option-btn {
    background: #f0f4ff;
    border: 2px solid #c5cae9;
    border-radius: 10px;
    padding: 13px 16px;
    cursor: pointer;
    text-align: left;
    transition: all 0.22s;
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .option-btn:hover:not(:disabled) {
    background: #e3eafd;
    border-color: var(--blue3);
    transform: translateX(4px);
  }
  .opt-label {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 28px; height: 28px;
    border-radius: 50%;
    background: var(--blue);
    color: white;
    font-weight: 900;
    font-size: 13px;
    flex-shrink: 0;
  }
  .opt-text {
    font-size: clamp(13px, 2vw, 15px);
    font-weight: 700;
    color: var(--blue);
    line-height: 1.4;
  }

  /* Selected / correct / wrong states */
  .option-btn.selected {
    background: #e3f2fd;
    border-color: var(--blue3);
  }
  .option-btn.correct {
    background: #e8f5e9 !important;
    border-color: var(--green) !important;
  }
  .option-btn.correct .opt-label { background: var(--green); }
  .option-btn.correct .opt-text { color: var(--green); }

  .option-btn.wrong {
    background: #ffebee !important;
    border-color: var(--red) !important;
  }
  .option-btn.wrong .opt-label { background: var(--red); }
  .option-btn.wrong .opt-text { color: var(--red); }

  /* ── NAV BUTTONS ── */
  .nav-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 20px;
    gap: 10px;
  }
  .nav-btn {
    background: linear-gradient(135deg, var(--blue), var(--blue2));
    color: white;
    border: none;
    border-radius: 10px;
    padding: 12px 24px;
    font-size: 14px;
    font-weight: 700;
    cursor: pointer;
    letter-spacing: 1px;
    transition: all 0.2s;
    font-family: 'Noto Sans', sans-serif;
  }
  .nav-btn:hover { transform: translateY(-2px); box-shadow: 0 6px 18px rgba(0,48,135,0.25); }
  .nav-btn:disabled { opacity: 0.4; cursor: not-allowed; transform: none; }
  .nav-btn.submit-btn {
    background: linear-gradient(135deg, #1b5e20, #2e7d32);
    padding: 12px 30px;
    font-size: 15px;
  }

  .dot-nav {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    justify-content: center;
  }
  .dot {
    width: 12px; height: 12px;
    border-radius: 50%;
    background: #c5cae9;
    border: 2px solid #9fa8da;
    cursor: pointer;
    transition: all 0.2s;
  }
  .dot.answered { background: var(--blue3); border-color: var(--blue); }
  .dot.current { background: var(--gold); border-color: #e65100; transform: scale(1.3); }

  /* ── SCORE CARD ── */
  #scoreCard { display: none; max-width: 720px; margin: 0 auto; }

  .score-header {
    background: linear-gradient(135deg, #001f6b, #003087);
    border-radius: 16px;
    padding: 28px 20px;
    text-align: center;
    margin-bottom: 20px;
    box-shadow: var(--shadow);
  }
  .score-emoji { font-size: 56px; margin-bottom: 10px; }
  .score-grade {
    font-family: 'Rajdhani', sans-serif;
    font-size: 32px;
    font-weight: 700;
    letter-spacing: 3px;
    margin-bottom: 8px;
  }
  .score-grade.vg { color: #69f0ae; }
  .score-grade.good { color: #FFD54F; }
  .score-grade.avg { color: #ff8a65; }
  .score-grade.poor { color: #ef9a9a; }

  .score-num {
    font-size: clamp(40px, 8vw, 60px);
    font-family: 'Rajdhani', sans-serif;
    font-weight: 700;
    color: #FFB300;
    line-height: 1;
  }
  .score-sub { color: rgba(255,255,255,0.7); font-size: 13px; margin-top: 6px; }

  .stats-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
    margin-bottom: 20px;
  }
  .stat-card {
    background: var(--white);
    border-radius: 12px;
    padding: 16px 10px;
    text-align: center;
    box-shadow: var(--shadow);
  }
  .stat-val {
    font-family: 'Rajdhani', sans-serif;
    font-size: 28px;
    font-weight: 700;
  }
  .stat-val.correct-val { color: var(--green); }
  .stat-val.wrong-val { color: var(--red); }
  .stat-val.skip-val { color: #757575; }
  .stat-lbl { font-size: 11px; font-weight: 700; color: #546e7a; margin-top: 2px; letter-spacing: 0.5px; }

  /* ── REVIEW SECTION ── */
  .review-title {
    font-family: 'Rajdhani', sans-serif;
    font-size: 22px;
    color: var(--blue);
    font-weight: 700;
    letter-spacing: 2px;
    margin-bottom: 14px;
    padding-bottom: 8px;
    border-bottom: 3px solid var(--gold);
  }

  .review-card {
    background: var(--white);
    border-radius: 14px;
    padding: 20px;
    margin-bottom: 16px;
    box-shadow: var(--shadow);
    border-left: 5px solid #90caf9;
  }
  .review-card.r-correct { border-left-color: var(--green); }
  .review-card.r-wrong { border-left-color: var(--red); }
  .review-card.r-skip { border-left-color: #9e9e9e; }

  .review-q {
    font-weight: 700;
    color: var(--blue);
    font-size: 14px;
    margin-bottom: 10px;
    line-height: 1.5;
  }
  .review-answers { display: flex; flex-direction: column; gap: 6px; margin-bottom: 12px; }
  .review-opt {
    padding: 8px 14px;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .review-opt.r-correct-opt {
    background: #e8f5e9;
    color: var(--green);
    border: 1.5px solid var(--green);
  }
  .review-opt.r-wrong-opt {
    background: #ffebee;
    color: var(--red);
    border: 1.5px solid var(--red);
  }
  .review-opt.r-normal {
    background: #f5f5f5;
    color: #546e7a;
    border: 1.5px solid #cfd8dc;
  }

  .explanation-box {
    background: linear-gradient(135deg, #e3f2fd, #f0f4ff);
    border-radius: 10px;
    padding: 14px 16px;
    border-left: 4px solid var(--blue3);
  }
  .exp-label {
    font-size: 11px;
    font-weight: 700;
    color: var(--blue3);
    letter-spacing: 1.5px;
    text-transform: uppercase;
    margin-bottom: 6px;
  }
  .exp-text {
    font-size: 13px;
    font-weight: 600;
    color: #1a237e;
    line-height: 1.6;
  }

  .restart-btn {
    width: 100%;
    padding: 16px;
    background: linear-gradient(135deg, var(--blue), var(--blue2));
    color: white;
    border: none;
    border-radius: 12px;
    font-size: 16px;
    font-weight: 700;
    cursor: pointer;
    letter-spacing: 2px;
    margin-top: 10px;
    font-family: 'Noto Sans', sans-serif;
    transition: all 0.3s;
  }
  .restart-btn:hover { box-shadow: 0 8px 25px rgba(0,48,135,0.35); transform: translateY(-2px); }

  /* Timeout overlay */
  .timeout-overlay {
    display: none;
    position: fixed; inset: 0;
    background: rgba(0,0,0,0.75);
    z-index: 999;
    align-items: center;
    justify-content: center;
  }
  .timeout-box {
    background: white;
    border-radius: 20px;
    padding: 40px 30px;
    text-align: center;
    max-width: 340px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.4);
  }
  .timeout-box h2 { color: var(--red); font-size: 28px; margin-bottom: 10px; }
  .timeout-box p { color: #546e7a; margin-bottom: 20px; }
  .timeout-box button {
    background: var(--blue);
    color: white;
    border: none;
    padding: 12px 30px;
    border-radius: 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
  }
</style>
</head>
<body>

<!-- HEADER -->
<div class="header">
  <h1>⚡ SIGNAL TECH 3 PAPER ⚡</h1>
  <p>INDIAN RAILWAYS — ELECTRICAL & SIGNAL TECHNOLOGY QUIZ</p>
  <div class="rules-bar">
    <span class="rule-chip">📝 10 Questions</span>
    <span class="rule-chip">⏱️ 5 Minutes</span>
    <span class="rule-chip">✅ +1 Correct</span>
    <span class="rule-chip">❌ -1/3 Wrong</span>
    <span class="rule-chip">⭕ 0 Skip</span>
  </div>
</div>

<!-- QUIZ AREA -->
<div class="quiz-area" id="quizArea">

  <!-- Timer -->
  <div class="timer-box">
    <span class="timer-label">⏱️ Time Left</span>
    <div class="progress-bar-wrap">
      <div class="progress-bar" id="progressBar" style="width:100%"></div>
    </div>
    <div class="timer-display" id="timerDisplay">05:00</div>
  </div>

  <!-- Question Counter -->
  <div class="q-counter" id="qCounter">Question 1 / 10</div>

  <!-- Question Card -->
  <div class="question-card" id="questionCard">
    <div class="q-number" id="qNum">Q 01</div>
    <div class="q-text-en" id="qTextEn"></div>
    <div class="q-text-hi" id="qTextHi"></div>
    <div class="options" id="optionsContainer"></div>
  </div>

  <!-- Dot Navigation -->
  <div class="dot-nav" id="dotNav" style="margin:16px 0;"></div>

  <!-- Nav Buttons -->
  <div class="nav-row">
    <button class="nav-btn" id="prevBtn" onclick="navigate(-1)" disabled>◀ Prev</button>
    <button class="nav-btn" id="skipBtn" onclick="skipQuestion()">Skip ⏭</button>
    <button class="nav-btn" id="nextBtn" onclick="navigate(1)">Next ▶</button>
  </div>
  <div style="text-align:center; margin-top:14px;">
    <button class="nav-btn submit-btn" onclick="confirmSubmit()">✅ Submit Quiz</button>
  </div>
</div>

<!-- SCORE CARD -->
<div id="scoreCard"></div>

<!-- Timeout Overlay -->
<div class="timeout-overlay" id="timeoutOverlay">
  <div class="timeout-box">
    <h2>⏰ Time Up!</h2>
    <p>5 minutes completed! Your quiz is being submitted automatically.</p>
    <button onclick="submitQuiz()">View Results →</button>
  </div>
</div>

<script>
const questions = [
  {
    en: "Which instrument is commonly used to measure current in an electrical circuit?",
    hi: "విద్యుత్ పరిపథం లో ధారను మాపడానికి సాధారణంగా ఏ యంత్రాన్ని వాడతారు?",
    options: ["Voltmeter / వోల్ట్‌మీటర్", "Ammeter / ఆమ్మీటర్", "Wattmeter / వాట్‌మీటర్", "Megger / మెగర్"],
    answer: 1,
    explanation: "Ammeter is used to measure electric current (amps) in a circuit. It is always connected in series. అమ్మీటర్ విద్యుత్ ధారను (amps లో) కొలవడానికి వాడబడుతుంది మరియు సర్క్యూట్‌లో series లో అనుసంధానించబడుతుంది."
  },
  {
    en: "The unit of electrical resistance is:",
    hi: "విద్యుత్ నిరోధం యొక్క ప్రమాణం ఏమిటి?",
    options: ["Volt / వోల్ట్", "Ampere / ఆంపియర్", "Ohm / ఓం", "Henry / హెన్రీ"],
    answer: 2,
    explanation: "Ohm (Ω) is the unit of electrical resistance, named after Georg Simon Ohm. ఓం (Ω) అనేది విద్యుత్ నిరోధం యొక్క ప్రమాణం, దీన్ని Georg Simon Ohm పేరు మీద పెట్టారు."
  },
  {
    en: "Which law states that current is equal to voltage divided by resistance?",
    hi: "ఏ నియమం ప్రకారం ధార = వోల్టేజ్ ÷ నిరోధం?",
    options: ["Faraday's law / ఫెరడే నియమం", "Ohm's law / ఓం నియమం", "Newton's law / న్యూటన్ నియమం", "Coulomb's law / కూలాంబ్ నియమం"],
    answer: 1,
    explanation: "Ohm's Law: V = IR, so I = V/R. Current (I) equals Voltage (V) divided by Resistance (R). ఓం నియమం: V = IR, అంటే I = V/R. ఇది విద్యుత్ సర్క్యూట్ యొక్క ప్రాథమిక నియమం."
  },
  {
    en: "The flow of electrons in a conductor constitutes:",
    hi: "ఒక వాహకంలో ఎలక్ట్రాన్ల ప్రవాహం దేన్ని ఏర్పరుస్తుంది?",
    options: ["Resistance / నిరోధం", "Voltage / వోల్టేజ్", "Electric current / విద్యుత్ ధార", "Power factor / పవర్ ఫాక్టర్"],
    answer: 2,
    explanation: "Electric current is defined as the flow of electrons (or charge) through a conductor. It is measured in Amperes. విద్యుత్ ధార అనేది వాహకం గుండా ఎలక్ట్రాన్ల (లేదా చార్జ్) ప్రవాహంగా నిర్వచించబడింది."
  },
  {
    en: "Which property is mainly associated with a magnet?",
    hi: "అయస్కాంతంతో ముఖ్యంగా సంబంధించిన గుణం ఏది?",
    options: ["Capacitance / కెపాసిటెన్స్", "Inductance / ఇండక్టెన్స్", "Magnetic field / అయస్కాంత క్షేత్రం", "Reactance / రియాక్టెన్స్"],
    answer: 2,
    explanation: "A magnet produces a Magnetic field around it. This field exerts force on other magnets or magnetic materials. అయస్కాంతం తన చుట్టూ అయస్కాంత క్షేత్రాన్ని ఉత్పత్తి చేస్తుంది, ఇది ఇతర అయస్కాంత పదార్థాలపై బలాన్ని చూపిస్తుంది."
  },
  {
    en: "A digital signal generally has:",
    hi: "డిజిటల్ సిగ్నల్‌లో సాధారణంగా ఉండేది:",
    options: ["Infinite values / అనంత విలువలు", "Two distinct levels / రెండు స్పష్టమైన స్థాయిలు", "No voltage / వోల్టేజ్ ఉండదు", "Only negative values / కేవలం ఋణాత్మక విలువలు"],
    answer: 1,
    explanation: "Digital signals have only TWO levels: HIGH (1) and LOW (0). This makes them noise-resistant and reliable in Railway signalling. డిజిటల్ సిగ్నల్స్ కేవలం రెండు స్థాయిలను కలిగి ఉంటాయి: HIGH (1) మరియు LOW (0). రైల్వే సిగ్నలింగ్‌లో ఇవి చాలా నమ్మకమైనవి."
  },
  {
    en: "Binary numbers use the digits:",
    hi: "బైనరీ సంఖ్యా పద్ధతిలో వాడే అంకెలు:",
    options: ["0 and 1 / 0 మరియు 1", "1 and 2 / 1 మరియు 2", "0 to 9 / 0 నుండి 9", "A and B / A మరియు B"],
    answer: 0,
    explanation: "Binary (Base-2) number system uses only 0 and 1. All digital computers and railway signal systems work on binary logic. బైనరీ (Base-2) సంఖ్యా పద్ధతి కేవలం 0 మరియు 1 మాత్రమే వాడుతుంది. అన్ని డిజిటల్ రైల్వే సిగ్నల్ వ్యవస్థలు బైనరీ లాజిక్‌పై పనిచేస్తాయి."
  },
  {
    en: "The basic unit of electric power is:",
    hi: "విద్యుత్ శక్తి యొక్క మూల ప్రమాణం:",
    options: ["Joule / జూల్", "Watt / వాట్", "Tesla / టెస్లా", "Coulomb / కూలాంబ్"],
    answer: 1,
    explanation: "Watt (W) is the SI unit of electric power. P = VI (Power = Voltage × Current). Railway traction systems are rated in Watts or Kilowatts. వాట్ (W) అనేది విద్యుత్ శక్తి యొక్క SI ప్రమాణం. P = VI సూత్రం ద్వారా లెక్కిస్తారు."
  },
  {
    en: "A multimeter can generally measure:",
    hi: "మల్టీమీటర్ సాధారణంగా ఏమి కొలవగలదు?",
    options: ["Only current / కేవలం ధార", "Only voltage / కేవలం వోల్టేజ్", "Voltage, current and resistance / వోల్టేజ్, ధార మరియు నిరోధం", "Only frequency / కేవలం ఆవృత్తి"],
    answer: 2,
    explanation: "A Multimeter (also called AVO meter) measures Voltage, Current (Ampere) and Resistance (Ohm) — hence AVO. It is an essential tool for Railway Signal technicians. మల్టీమీటర్ వోల్టేజ్, ధార మరియు నిరోధం మూడింటినీ కొలవగలదు. రైల్వే సిగ్నల్ టెక్నీషియన్లకు ఇది అవసరమైన పరికరం."
  },
  {
    en: "Which of the following is a magnetic material?",
    hi: "కింది వాటిలో అయస్కాంత పదార్థం ఏది?",
    options: ["Rubber / రబ్బర్", "Copper / రాగి", "Iron / లోహం", "Glass / అద్దం"],
    answer: 2,
    explanation: "Iron (Fe) is a ferromagnetic material — it is strongly attracted by magnets and can be magnetised. It is used in relay cores in Railway signalling. ఇనుము (Fe) అయస్కాంత పదార్థం — ఇది అయస్కాంతాల ద్వారా బలంగా ఆకర్షించబడుతుంది మరియు రైల్వే రిలే కోర్లలో వాడబడుతుంది."
  }
];

let current = 0;
let userAnswers = Array(10).fill(null); // null=unanswered
let timer;
let totalSeconds = 300;
let secondsLeft = 300;

// ── INIT ──
function init() {
  renderDots();
  renderQuestion();
  startTimer();
}

function startTimer() {
  timer = setInterval(() => {
    secondsLeft--;
    updateTimerDisplay();
    document.getElementById('progressBar').style.width = (secondsLeft/totalSeconds*100) + '%';
    if (secondsLeft <= 0) {
      clearInterval(timer);
      document.getElementById('timeoutOverlay').style.display = 'flex';
    }
  }, 1000);
}

function updateTimerDisplay() {
  const m = Math.floor(secondsLeft / 60).toString().padStart(2,'0');
  const s = (secondsLeft % 60).toString().padStart(2,'0');
  const el = document.getElementById('timerDisplay');
  el.textContent = m + ':' + s;
  el.className = 'timer-display';
  if (secondsLeft <= 60) el.classList.add('danger');
  else if (secondsLeft <= 120) el.classList.add('warning');
}

function renderDots() {
  const nav = document.getElementById('dotNav');
  nav.innerHTML = '';
  questions.forEach((_, i) => {
    const d = document.createElement('div');
    d.className = 'dot' + (i === current ? ' current' : '') + (userAnswers[i] !== null ? ' answered' : '');
    d.onclick = () => goTo(i);
    nav.appendChild(d);
  });
}

function renderQuestion() {
  const q = questions[current];
  document.getElementById('qNum').textContent = 'Q ' + String(current+1).padStart(2,
