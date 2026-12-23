<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Теория вероятностей • 10 класс • ЕГЭ №5</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-400-normal.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-700-normal.css">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Inter', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
    color: #2d3748;
  }
  .container {
    max-width: 820px;
    margin: 0 auto;
    background: #fff;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
    overflow: hidden;
  }
  .header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: #fff;
    padding: 30px 40px;
    text-align: center;
  }
  .header h1 { font-size: 24px; margin-bottom: 8px; }
  .header p { opacity: 0.95; font-size: 15px; }
  .header .ege-badge {
    display: inline-block;
    background: rgba(255,255,255,0.25);
    padding: 4px 14px;
    border-radius: 20px;
    font-size: 13px;
    font-weight: 700;
    margin-top: 10px;
    letter-spacing: 0.5px;
  }
  .structure-info {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-top: 14px;
    flex-wrap: wrap;
  }
  .structure-badge {
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
  }
  .level-base { background: #c6f6d5; color: #22543d; }
  .level-advanced { background: #feebc8; color: #744210; }
  .level-high { background: #fed7d7; color: #742a2a; }
  .progress-wrap {
    padding: 20px 40px 0;
    background: #f7fafc;
  }
  .progress-info {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    color: #718096;
    margin-bottom: 8px;
    font-weight: 700;
  }
  .progress-bar {
    height: 8px;
    background: #e2e8f0;
    border-radius: 4px;
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #667eea, #764ba2);
    width: 0%;
    transition: width 0.4s ease;
  }
  .content { padding: 30px 40px 40px; }
  .question { animation: fadeIn 0.4s ease; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .q-number {
    display: inline-block;
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    font-weight: 700;
    margin-bottom: 14px;
  }
  .q-level {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-topic {
    display: inline-block;
    background: #edf2ff;
    color: #667eea;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-text {
    font-size: 17px;
    line-height: 1.7;
    margin-bottom: 18px;
    font-weight: 500;
    color: #2d3748;
  }
  .q-task {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 14px 18px;
    border-radius: 8px;
    font-size: 15px;
    margin: 12px 0 18px;
    color: #2d3748;
    font-weight: 600;
  }
  .fraction {
    display: inline-block;
    vertical-align: middle;
    text-align: center;
    margin: 0 4px;
    font-style: normal;
  }
  .fraction .num {
    display: block;
    border-bottom: 2px solid #2d3748;
    padding: 0 8px 4px;
    font-size: 1em;
  }
  .fraction .den {
    display: block;
    padding: 4px 8px 0;
    font-size: 1em;
  }
  .input-answer {
    width: 100%;
    padding: 14px 18px;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    font-size: 16px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .input-answer:focus { outline: none; border-color: #667eea; }
  .input-hint {
    font-size: 12px;
    color: #718096;
    margin-top: 6px;
    line-height: 1.5;
  }
  .btn-row {
    display: flex;
    gap: 10px;
    margin-top: 24px;
    justify-content: flex-end;
    flex-wrap: wrap;
  }
  .btn {
    padding: 12px 28px;
    border: none;
    border-radius: 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
    font-family: inherit;
  }
  .btn-primary {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
  }
  .btn-primary:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(102,126,234,0.4);
  }
  .btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }
  .btn-secondary { background: #edf2f7; color: #4a5568; }
  .btn-secondary:hover { background: #e2e8f0; }
  .btn-success {
    background: linear-gradient(135deg, #38a169, #2f855a);
    color: #fff;
  }
  .btn-success:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(56,161,105,0.4); }
  .feedback {
    margin-top: 20px;
    padding: 16px 20px;
    border-radius: 12px;
    font-size: 14px;
    line-height: 1.6;
    animation: fadeIn 0.3s;
  }
  .feedback.correct {
    background: #c6f6d5;
    color: #22543d;
    border-left: 4px solid #38a169;
  }
  .feedback.wrong {
    background: #fed7d7;
    color: #742a2a;
    border-left: 4px solid #e53e3e;
  }
  .feedback strong { display: block; margin-bottom: 6px; font-size: 15px; }
  .feedback .formula {
    display: inline-block;
    background: rgba(255,255,255,0.6);
    padding: 6px 12px;
    border-radius: 6px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    margin: 4px 0;
  }
  .result { text-align: center; animation: fadeIn 0.5s; }
  .result-emoji { font-size: 72px; margin-bottom: 10px; }
  .result-title {
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 10px;
    background: linear-gradient(135deg, #667eea, #764ba2);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .result-score {
    font-size: 48px;
    font-weight: 700;
    margin: 20px 0;
    color: #2d3748;
  }
  .result-score span { color: #a0aec0; font-size: 24px; }
  .result-message {
    font-size: 16px;
    color: #4a5568;
    margin-bottom: 24px;
    line-height: 1.6;
  }
  .time-info {
    background: #edf2ff;
    padding: 14px 18px;
    border-radius: 12px;
    margin: 16px 0;
    font-size: 14px;
    color: #4a5568;
    text-align: left;
  }
  .time-info div { margin: 4px 0; }
  .time-info strong { color: #2d3748; }
  .result-details {
    background: #f7fafc;
    border-radius: 12px;
    padding: 20px;
    margin: 20px 0;
    text-align: left;
  }
  .result-item {
    display: flex;
    justify-content: space-between;
    padding: 8px 0;
    border-bottom: 1px solid #e2e8f0;
    font-size: 14px;
  }
  .result-item:last-child { border-bottom: none; }
  .result-item .status-ok { color: #38a169; font-weight: 700; }
  .result-item .status-no { color: #e53e3e; font-weight: 700; }
  .reg-form { max-width: 500px; margin: 0 auto; }
  .form-group { margin-bottom: 18px; text-align: left; }
  .form-group label {
    display: block;
    font-size: 14px;
    font-weight: 700;
    margin-bottom: 6px;
    color: #4a5568;
  }
  .form-group input {
    width: 100%;
    padding: 12px 16px;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    font-size: 15px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .form-group input:focus { outline: none; border-color: #667eea; }
  .form-error {
    color: #e53e3e;
    font-size: 13px;
    margin-top: 6px;
    display: none;
  }
  .form-error.show { display: block; }
  .notice {
    background: #fef5e7;
    border-left: 4px solid #ed8936;
    padding: 12px 16px;
    border-radius: 8px;
    font-size: 13px;
    color: #744210;
    margin-top: 16px;
    text-align: left;
    line-height: 1.5;
  }
  .success-notice {
    background: #c6f6d5;
    border-left: 4px solid #38a169;
    padding: 16px 20px;
    border-radius: 10px;
    font-size: 14px;
    color: #22543d;
    margin-top: 16px;
    text-align: left;
    line-height: 1.6;
  }
  .success-notice strong { display: block; margin-bottom: 6px; }
  .timer {
    display: inline-block;
    background: rgba(255,255,255,0.2);
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    margin-top: 8px;
    font-weight: 700;
  }
  @media (max-width: 600px) {
    .header, .content, .progress-wrap { padding-left: 20px; padding-right: 20px; }
    .header h1 { font-size: 20px; }
    .q-text { font-size: 16px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>🎯 Теория вероятностей • Задачи на стрелка</h1>
      <p>Рабочий лист • 10 класс • 10 заданий</p>
      <div class="ege-badge">Прототип ЕГЭ профиль • задание №5</div>
      <div class="structure-info">
        <span class="structure-badge level-base">Базовый: 4</span>
        <span class="structure-badge level-advanced">Повышенный: 4</span>
        <span class="structure-badge level-high">Высокий: 2</span>
      </div>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Задание 1 из 10</span>
        <span id="scoreText">Баллы: 0</span>
      </div>
      <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
    </div>
    <div class="content" id="content"></div>
  </div>

<script>
// ============ УТИЛИТЫ ============
function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
function pick(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}
function formatTime(seconds) {
  const m = Math.floor(seconds / 60).toString().padStart(2, '0');
  const s = (seconds % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
}
function formatDateTime(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
}
function formatDate(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()}`;
}
function fracHTML(num, den) {
  return `<span class="fraction"><span class="num">${num}</span><span class="den">${den}</span></span>`;
}
function fracText(num, den) {
  return `${num}/${den}`;
}
// Округление до n знаков
function roundTo(num, digits) {
  return Number(Math.round(num + 'e' + digits) + 'e-' + digits);
}
// Формат десятичной дроби
function formatDec(num, digits = 4) {
  return String(roundTo(num, digits));
}
// Факториал
function factorial(n) {
  if (n <= 1) return 1;
  let r = 1;
  for (let i = 2; i <= n; i++) r *= i;
  return r;
}
// Сочетания C(n, k)
function C(n, k) {
  if (k > n || k < 0) return 0;
  return factorial(n) / (factorial(k) * factorial(n - k));
}
// Формула Бернулли
function bernoulli(n, k, p) {
  return C(n, k) * Math.pow(p, k) * Math.pow(1 - p, n - k);
}

// ============ ГЕНЕРАТОР ЗАДАЧ ============
function generateQuestions() {
  const questions = [];

  // ================= БАЗОВЫЙ УРОВЕНЬ (4 задания) =================

  // ---------- Q1 (Б): Вероятность попадания при одном выстреле ----------
  // Стрелок попадает с вероятностью p. Найти вероятность промаха.
  const p1 = pick([0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9]);
  const ans1 = roundTo(1 - p1, 2);
  questions.push({
    level: 'base',
    topic: 'Вероятность промаха',
    text: `Стрелок стреляет по мишени. Вероятность попадания в мишень при одном выстреле равна ${p1}.`,
    task: `Найди вероятность того, что стрелок при одном выстреле промахнётся.`,
    correct: formatDec(ans1, 2),
    formulaHTML: `P(промах) = 1 − P(попадание) = 1 − ${p1} = ${ans1}`,
    formulaText: `P = 1 − ${p1} = ${ans1}`,
    explanation: `События «попадание» и «промах» — противоположные. P(промах) = 1 − P(попадание) = 1 − ${p1} = ${ans1}.`
  });

  // ---------- Q2 (Б): Два выстрела — оба попадания ----------
  const p2 = pick([0.6, 0.7, 0.8, 0.9]);
  const ans2 = roundTo(p2 * p2, 4);
  questions.push({
    level: 'base',
    topic: 'Два попадания',
    text: `Стрелок стреляет по мишени дважды. Вероятность попадания при одном выстреле равна ${p2}. Выстрелы независимы.`,
    task: `Найди вероятность того, что стрелок попал в мишень оба раза.`,
    formulaHTML: `P = ${p2} · ${p2} = ${ans2}`,
    formulaText: `P = ${p2}² = ${ans2}`,
    correct: formatDec(ans2, 4),
    explanation: `События независимы. P(оба попадания) = ${p2} · ${p2} = ${p2}² = ${ans2}.`
  });

  // ---------- Q3 (Б): Два выстрела — ровно одно попадание ----------
  const p3 = pick([0.5, 0.6, 0.7, 0.8]);
  const q3 = 1 - p3;
  const ans3 = roundTo(2 * p3 * q3, 4);
  questions.push({
    level: 'base',
    topic: 'Ровно одно попадание',
    text: `Стрелок стреляет по мишени дважды. Вероятность попадания при одном выстреле равна ${p3}. Выстрелы независимы.`,
    task: `Найди вероятность того, что стрелок попал в мишень ровно один раз.`,
    formulaHTML: `P = 2 · ${p3} · ${q3} = ${ans3}`,
    formulaText: `P = 2·${p3}·${q3} = ${ans3}`,
    correct: formatDec(ans3, 4),
    explanation: `Возможны два сценария: (попадание, промах) или (промах, попадание). P = ${p3}·${q3} + ${q3}·${p3} = 2·${p3}·${q3} = ${ans3}.`
  });

  // ---------- Q4 (Б): Три выстрела — все попадания ----------
  const p4 = pick([0.6, 0.7, 0.8]);
  const ans4 = roundTo(p4 * p4 * p4, 4);
  questions.push({
    level: 'base',
    topic: 'Три попадания',
    text: `Стрелок стреляет по мишени три раза. Вероятность попадания при одном выстреле равна ${p4}. Выстрелы независимы.`,
    task: `Найди вероятность того, что стрелок попал в мишень все три раза.`,
    formulaHTML: `P = ${p4} · ${p4} · ${p4} = ${p4}³ = ${ans4}`,
    formulaText: `P = ${p4}³ = ${ans4}`,
    correct: formatDec(ans4, 4),
    explanation: `События независимы. P(все 3 попадания) = ${p4} · ${p4} · ${p4} = ${p4}³ = ${ans4}.`
  });

  // ================= ПОВЫШЕННЫЙ УРОВЕНЬ (4 задания) =================

  // ---------- Q5 (П): Формула Бернулли — ровно k попаданий из n ----------
  const n5 = pick([4, 5]);
  const k5 = pick([2, 3]);
  const p5 = pick([0.6, 0.7, 0.8]);
  const ans5 = roundTo(bernoulli(n5, k5, p5), 4);
  questions.push({
    level: 'advanced',
    topic: 'Формула Бернулли',
    text: `Стрелок стреляет по мишени ${n5} раз. Вероятность попадания при одном выстреле равна ${p5}. Выстрелы независимы.`,
    task: `Найди вероятность того, что стрелок попал в мишень ровно ${k5} раза.`,
    formulaHTML: `P = C(${n5}, ${k5}) · ${p5}${supHTML(k5)} · ${(1-p5).toFixed(1)}${supHTML(n5-k5)} = ${ans5}`,
    formulaText: `P = C(${n5},${k5})·${p5}^${k5}·${(1-p5).toFixed(1)}^${n5-k5} = ${ans5}`,
    correct: formatDec(ans5, 4),
    explanation: `По формуле Бернулли: P = C(${n5},${k5}) · ${p5}^${k5} · ${(1-p5).toFixed(1)}^${n5-k5} = ${C(n5,k5)} · ${Math.pow(p5,k5).toFixed(4)} · ${Math.pow(1-p5,n5-k5).toFixed(4)} = ${ans5}.`
  });

  // ---------- Q6 (П): Стрельба до первого попадания ----------
  const p6 = pick([0.5, 0.6, 0.7, 0.8]);
  const k6 = pick([2, 3, 4]);
  const q6 = 1 - p6;
  const ans6 = roundTo(Math.pow(q6, k6 - 1) * p6, 4);
  questions.push({
    level: 'advanced',
    topic: 'До первого попадания',
    text: `Стрелок стреляет по мишени до первого попадания. Вероятность попадания при одном выстреле равна ${p6}.`,
    task: `Найди вероятность того, что стрелку потребуется ровно ${k6} выстрелов для попадания в мишень.`,
    formulaHTML: `P = ${q6}${supHTML(k6-1)} · ${p6} = ${ans6}`,
    formulaText: `P = ${q6}^${k6-1}·${p6} = ${ans6}`,
    correct: formatDec(ans6, 4),
    explanation: `Первые ${k6-1} выстрелов — промахи (вероятность ${q6}), ${k6}-й — попадание (вероятность ${p6}). P = ${q6}^${k6-1} · ${p6} = ${ans6}.`
  });

  // ---------- Q7 (П): Два стрелка — оба попали ----------
  const pA7 = pick([0.6, 0.7, 0.8]);
  const pB7 = pick([0.5, 0.6, 0.7, 0.8]);
  const ans7 = roundTo(pA7 * pB7, 4);
  questions.push({
    level: 'advanced',
    topic: 'Два стрелка',
    text: `Два стрелка стреляют по мишени одновременно, делая по одному выстрелу. Вероятность попадания первого стрелка равна ${pA7}, второго — ${pB7}.`,
    task: `Найди вероятность того, что оба стрелка попали в мишень.`,
    formulaHTML: `P = ${pA7} · ${pB7} = ${ans7}`,
    formulaText: `P = ${pA7}·${pB7} = ${ans7}`,
    correct: formatDec(ans7, 4),
    explanation: `События независимы. P(оба попали) = ${pA7} · ${pB7} = ${ans7}.`
  });

  // ---------- Q8 (П): Хотя бы одно попадание из n выстрелов ----------
  const p8 = pick([0.5, 0.6, 0.7]);
  const n8 = pick([2, 3]);
  const q8 = 1 - p8;
  const ans8 = roundTo(1 - Math.pow(q8, n8), 4);
  questions.push({
    level: 'advanced',
    topic: 'Хотя бы одно попадание',
    text: `Стрелок стреляет по мишени ${n8} раза. Вероятность попадания при одном выстреле равна ${p8}. Выстрелы независимы.`,
    task: `Найди вероятность того, что стрелок попал в мишень хотя бы один раз.`,
    formulaHTML: `P = 1 − ${q8}${supHTML(n8)} = 1 − ${Math.pow(q8, n8).toFixed(4)} = ${ans8}`,
    formulaText: `P = 1 − ${q8}^${n8} = ${ans8}`,
    correct: formatDec(ans8, 4),
    explanation: `P(хотя бы одно попадание) = 1 − P(все промахи) = 1 − ${q8}^${n8} = 1 − ${Math.pow(q8, n8).toFixed(4)} = ${ans8}.`
  });

  // ================= ВЫСОКИЙ УРОВЕНЬ (2 задания) =================

  // ---------- Q9 (В): Два стрелка — хотя бы один попал ----------
  const pA9 = pick([0.6, 0.7, 0.8]);
  const pB9 = pick([0.5, 0.6, 0.7]);
  const qA9 = 1 - pA9;
  const qB9 = 1 - pB9;
  const ans9 = roundTo(1 - qA9 * qB9, 4);
  questions.push({
    level: 'high',
    topic: 'Два стрелка — хотя бы один попал',
    text: `Два стрелка стреляют по мишени одновременно, делая по одному выстрелу. Вероятность попадания первого стрелка равна ${pA9}, второго — ${pB9}.`,
    task: `Найди вероятность того, что хотя бы один стрелок попал в мишень.`,
    formulaHTML: `P = 1 − ${qA9} · ${qB9} = 1 − ${(qA9*qB9).toFixed(4)} = ${ans9}`,
    formulaText: `P = 1 − ${qA9}·${qB9} = ${ans9}`,
    correct: formatDec(ans9, 4),
    explanation: `P(оба промахнулись) = ${qA9} · ${qB9} = ${(qA9*qB9).toFixed(4)}. P(хотя бы один попал) = 1 − ${(qA9*qB9).toFixed(4)} = ${ans9}.`
  });

  // ---------- Q10 (В): Стрелок стреляет до двух промахов подряд ----------
  // Упрощённая задача: стрелок делает 3 выстрела. Найти вероятность того, что
  // ровно 2 попадания и они подряд.
  const p10 = pick([0.6, 0.7, 0.8]);
  const q10 = 1 - p10;
  // Варианты: ППМ, ПМП, МПП — 3 варианта
  // Подряд: ППМ и МПП — 2 варианта
  const ans10 = roundTo(2 * p10 * p10 * q10, 4);
  questions.push({
    level: 'high',
    topic: 'Подряд идущие попадания',
    text: `Стрелок стреляет по мишени 3 раза. Вероятность попадания при одном выстреле равна ${p10}. Выстрелы независимы.`,
    task: `Найди вероятность того, что стрелок попал в мишень ровно 2 раза подряд (т.е. два попадания идут одно за другим).`,
    formulaHTML: `Варианты: ППМ, МПП<br>P = 2 · ${p10}² · ${q10} = ${ans10}`,
    formulaText: `P = 2·${p10}²·${q10} = ${ans10}`,
    correct: formatDec(ans10, 4),
    explanation: `Возможные исходы с двумя попаданиями подряд: ППМ и МПП. Каждый имеет вероятность ${p10}²·${q10}. Итого: P = 2·${p10}²·${q10} = ${ans10}.`
  });

  return questions;
}

// Вспомогательная функция для степеней
function supHTML(n) {
  const supMap = {'0':'⁰','1':'¹','2':'²','3':'³','4':'⁴','5':'⁵','6':'⁶','7':'⁷','8':'⁸','9':'⁹'};
  return String(n).split('').map(c => supMap[c] || c).join('');
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
let startTime = new Date();
let endTime = null;
let timerInterval = null;

function levelName(level) {
  if (level === 'base') return 'Базовый';
  if (level === 'advanced') return 'Повышенный';
  return 'Высокий';
}
function levelClass(level) {
  if (level === 'base') return 'level-base';
  if (level === 'advanced') return 'level-advanced';
  return 'level-high';
}

// ============ ЭКРАНЫ ============
const content = document.getElementById('content');
const progressWrap = document.getElementById('progressWrap');
const timerEl = document.getElementById('timer');
const timerValue = document.getElementById('timerValue');

function startGlobalTimer() {
  timerEl.style.display = 'inline-block';
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.getTime()) / 1000);
    timerValue.textContent = formatTime(elapsed);
  }, 1000);
}

function showRegistration() {
  progressWrap.style.display = 'none';
  content.innerHTML = `
    <div class="reg-form">
      <h2 style="margin-bottom:8px; text-align:center;">📝 Задания на урок</h2>
      <p style="text-align:center; color:#718096; margin-bottom:24px; font-size:14px;">
        Укажи фамилию и имя перед началом работы
      </p>
      <div class="form-group">
        <label for="lastName">Фамилия *</label>
        <input type="text" id="lastName" placeholder="Иванов" autocomplete="off">
        <div class="form-error" id="lastNameError">Введи фамилию</div>
      </div>
      <div class="form-group">
        <label for="firstName">Имя *</label>
        <input type="text" id="firstName" placeholder="Иван" autocomplete="off">
        <div class="form-error" id="firstNameError">Введи имя</div>
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-primary" id="startBtn">Начать работу →</button>
      </div>
      <div class="notice">
        ⚠️ Тебе предстоит решить <strong>10 заданий</strong> по теме «Теория вероятностей» (задачи на стрелка) в формате ЕГЭ:<br>
        • <span class="structure-badge level-base">Базовый: 4 задания</span><br>
        • <span class="structure-badge level-advanced">Повышенный: 4 задания</span><br>
        • <span class="structure-badge level-high">Высокий: 2 задания</span><br><br>
        📌 Отвечай десятичной дробью (например: 0,36).<br>
        📌 После завершения файл со статистикой будет <strong>автоматически скачан</strong>.<br>
        ⏱ <strong>Время отсчитывается с момента открытия страницы</strong>.
      </div>
    </div>
  `;
  document.getElementById('startBtn').addEventListener('click', startTest);
  document.getElementById('firstName').addEventListener('keypress', (e) => {
    if (e.key === 'Enter') startTest();
  });
}

function startTest() {
  const lastName = document.getElementById('lastName').value.trim();
  const firstName = document.getElementById('firstName').value.trim();

  let valid = true;
  if (lastName.length < 2) {
    document.getElementById('lastNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('lastNameError').classList.remove('show');
  }
  if (firstName.length < 2) {
    document.getElementById('firstNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('firstNameError').classList.remove('show');
  }
  if (!valid) return;

  student = { lastName, firstName };
  questions = generateQuestions();
  current = 0;
  score = 0;
  answers = [];

  progressWrap.style.display = 'block';
  renderQuestion();
}

function updateProgress() {
  document.getElementById('progressText').textContent = `Задание ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <div>
      <span class="q-number">Задание ${current + 1}</span>
      <span class="q-level ${levelClass(q.level)}">${levelName(q.level)}</span>
      <span class="q-topic">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>
    <div class="q-task">🎯 ${q.task}</div>
    <input type="text" class="input-answer" id="userInput" placeholder="Введи ответ (десятичную дробь, например: 0,36)..." autocomplete="off">
    <div class="input-hint">Запиши ответ в виде десятичной дроби.</div>
    <div class="btn-row">
      <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
    </div>
    <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  const input = document.getElementById('userInput');
  const checkBtn = document.getElementById('checkBtn');
  input.addEventListener('input', () => {
    checkBtn.disabled = input.value.trim() === '';
  });
  input.addEventListener('keypress', (e) => {
    if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
  });
  input.focus();
  checkBtn.addEventListener('click', checkAnswer);
}

function normalizeAnswer(s) {
  return s.trim().replace(/\s+/g, '').replace(',', '.');
}

function checkAnswer() {
  const q = questions[current];
  const input = document.getElementById('userInput');
  const userAnswer = normalizeAnswer(input.value);
  input.disabled = true;

  const correctNorm = normalizeAnswer(q.correct);
  const userNum = parseFloat(userAnswer);
  const correctNum = parseFloat(correctNorm);

  let isCorrect = false;
  if (userAnswer === correctNorm) {
    isCorrect = true;
  } else if (!isNaN(userNum) && !isNaN(correctNum) && Math.abs(userNum - correctNum) < 1e-6) {
    isCorrect = true;
  }

  if (isCorrect) score++;
  input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
  input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';

  answers.push({
    correct: isCorrect,
    userAnswer: input.value.trim(),
    correctAnswer: q.correct,
    question: `${q.text} ${q.task}`,
    topic: q.topic,
    level: q.level,
    formula: q.formulaText
  });

  const feedback = document.getElementById('feedback');
  feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
  feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
    ${!isCorrect ? `Твой ответ: ${input.value.trim()}. Правильный ответ: <strong>${q.correct}</strong>.<br>` : ''}
    <div class="formula">${q.formulaHTML}</div><br>
    ${q.explanation}`;

  const btnRow = document.querySelector('.btn-row');
  const isLast = current === questions.length - 1;
  btnRow.innerHTML = `<button class="btn btn-primary" id="nextBtn">${isLast ? 'Показать результат' : 'Далее →'}</button>`;
  document.getElementById('nextBtn').addEventListener('click', () => {
    current++;
    if (current < questions.length) renderQuestion();
    else showResult();
  });
}

// ============ ФОРМИРОВАНИЕ И СКАЧИВАНИЕ ФАЙЛА ============
function buildFileContent() {
  const elapsedSec = Math.floor((endTime - startTime) / 1000);
  const percent = (score / questions.length) * 100;

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  let c = `====================================================\n`;
  c += `  РАБОЧИЙ ЛИСТ — СТАТИСТИКА\n`;
  c += `  Тема: Теория вероятностей (задачи на стрелка)\n`;
  c += `  Формат: ЕГЭ профиль • задание №5\n`;
  c += `  Класс: 10\n`;
  c += `====================================================\n\n`;
  c += `УЧЕНИК(ЦА)\n`;
  c += `  Фамилия: ${student.lastName}\n`;
  c += `  Имя:     ${student.firstName}\n`;
  c += `  Дата:    ${formatDate(endTime)}\n`;
  c += `\n`;
  c += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
  c += `  Страница открыта: ${formatDateTime(startTime)}\n`;
  c += `  Работа завершена: ${formatDateTime(endTime)}\n`;
  c += `  Общее время:      ${formatTime(elapsedSec)}\n`;
  c += `  (включая время регистрации)\n`;
  c += `\n`;
  c += `ОБЩИЙ РЕЗУЛЬТАТ\n`;
  c += `  Правильных ответов: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТЫ ПО УРОВНЯМ\n`;
  c += `  Базовый (4 задания):        ${byLevel.base.correct} / ${byLevel.base.total}\n`;
  c += `  Повышенный (4 задания):     ${byLevel.advanced.correct} / ${byLevel.advanced.total}\n`;
  c += `  Высокий (2 задания):        ${byLevel.high.correct} / ${byLevel.high.total}\n`;
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\nЗадание ${i + 1} [${levelName(a.level)} / ${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    c += `  Решение: ${a.formula}\n`;
    c += `  Ответ ученика:    ${a.userAnswer}\n`;
    c += `  Правильный ответ: ${a.correctAnswer}\n`;
    c += `  Статус: ${a.correct ? 'ВЕРНО' : 'НЕВЕРНО'}\n`;
  });
  c += `\n====================================================\n`;
  c += `Файл сформирован: ${formatDateTime(new Date())}\n`;
  c += `====================================================\n`;
  return c;
}

function downloadResultFile() {
  const fileContent = buildFileContent();
  const blob = new Blob([fileContent], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  const fileName = `${student.lastName}_${student.firstName}_10класс_вероятность.txt`;
  a.href = url;
  a.download = fileName;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  return fileName;
}

function showResult() {
  clearInterval(timerInterval);
  endTime = new Date();
  const elapsedSec = Math.floor((endTime - startTime) / 1000);

  document.getElementById('progressFill').style.width = '100%';
  document.getElementById('progressText').textContent = 'Работа завершена';
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  timerEl.style.display = 'none';

  const fileName = downloadResultFile();

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все задания решены верно! Ты отлично владеешь теорией вероятностей.'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо понимаешь тему. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори формулу Бернулли и задачи на независимые события.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить правила сложения и умножения вероятностей, формулу Бернулли.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию вероятностей и попробуй ещё раз.'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Задание ${i + 1} <span class="q-level ${levelClass(a.level)}" style="margin-left:6px; font-size:11px;">${levelName(a.level)}</span></span>
      <span class="${a.correct ? 'status-ok' : 'status-no'}">${a.correct ? '✓ Верно' : '✗ Неверно'}</span>
    </div>`).join('');

  content.innerHTML = `
    <div class="result">
      <div class="result-emoji">${emoji}</div>
      <div class="result-title">${title}</div>
      <div class="result-score">${score} <span>/ ${questions.length}</span></div>
      <div class="result-message">${message}</div>
      <div class="time-info">
        <div><strong>Ученик(ца):</strong> ${student.lastName} ${student.firstName}</div>
        <div><strong>Дата:</strong> ${formatDate(endTime)}</div>
        <div><strong>Страница открыта:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Работа завершена:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Общее время:</strong> ${formatTime(elapsedSec)} <span style="font-size:12px; color:#718096;">(включая регистрацию)</span></div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
        <div style="margin-top:8px; border-top:1px solid #cbd5e0; padding-top:8px;">
          <strong>По уровням:</strong><br>
          <span class="q-level level-base">Базовый</span> ${byLevel.base.correct} / ${byLevel.base.total} &nbsp;
          <span class="q-level level-advanced">Повышенный</span> ${byLevel.advanced.correct} / ${byLevel.advanced.total} &nbsp;
          <span class="q-level level-high">Высокий</span> ${byLevel.high.correct} / ${byLevel.high.total}
        </div>
      </div>
      <div class="result-details">${details}</div>
      <div class="success-notice">
        <strong>✅ Файл со статистикой автоматически сформирован и скачан!</strong>
        Имя файла: <strong>${fileName}</strong><br>
        Файл сохранён в папку «Загрузки» на твоём устройстве.
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-success" id="downloadAgainBtn">📥 Скачать файл ещё раз</button>
        <button class="btn btn-secondary" id="restartBtn">🔄 Пройти ещё раз</button>
      </div>
    </div>
  `;

  document.getElementById('downloadAgainBtn').addEventListener('click', downloadResultFile);
  document.getElementById('restartBtn').addEventListener('click', () => {
    startTime = new Date();
    startGlobalTimer();
    showRegistration();
  });
}

// ============ СТАРТ ============
startGlobalTimer();
showRegistration();
</script>
</body>
</html>
