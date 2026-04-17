<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Hanley Adoption Law Group — Staff Discovery</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;0,600;1,400&family=DM+Sans:wght@300;400;500&display=swap');

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #f9f7f4;
      --card: #ffffff;
      --text: #1a1a1a;
      --muted: #6b6b6b;
      --accent: #2d5a4f;
      --accent-light: #e8f0ee;
      --border: #e2ddd8;
      --radius: 12px;
      --shadow: 0 2px 20px rgba(0,0,0,0.07);
    }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 40px 20px 80px;
    }

    header {
      text-align: center;
      margin-bottom: 36px;
      max-width: 560px;
    }

    header h1 {
      font-family: 'Lora', serif;
      font-size: 1.5rem;
      font-weight: 500;
      color: var(--text);
      letter-spacing: -0.01em;
    }

    header p {
      margin-top: 6px;
      font-size: 0.85rem;
      color: var(--muted);
      font-weight: 300;
      letter-spacing: 0.05em;
      text-transform: uppercase;
    }

    .progress-bar-wrap {
      width: 100%;
      max-width: 560px;
      margin-bottom: 28px;
    }

    .progress-label {
      font-size: 0.78rem;
      color: var(--muted);
      margin-bottom: 6px;
      display: flex;
      justify-content: space-between;
    }

    .progress-track {
      height: 3px;
      background: var(--border);
      border-radius: 99px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      background: var(--accent);
      border-radius: 99px;
      transition: width 0.4s ease;
    }

    .card {
      background: var(--card);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 40px 44px;
      max-width: 560px;
      width: 100%;
      animation: fadeUp 0.35s ease both;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(14px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .step { display: none; }
    .step.active { display: block; }

    .step-label {
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: var(--accent);
      font-weight: 500;
      margin-bottom: 10px;
    }

    h2 {
      font-family: 'Lora', serif;
      font-size: 1.35rem;
      font-weight: 500;
      line-height: 1.4;
      color: var(--text);
      margin-bottom: 10px;
    }

    .subtext {
      font-size: 0.88rem;
      color: var(--muted);
      line-height: 1.6;
      margin-bottom: 28px;
      font-weight: 300;
    }

    .question-block { margin-bottom: 28px; }

    .question-block:last-child { margin-bottom: 0; }

    .q-label {
      font-size: 0.88rem;
      font-weight: 500;
      color: var(--text);
      margin-bottom: 12px;
      line-height: 1.45;
    }

    .q-hint {
      font-size: 0.8rem;
      color: var(--muted);
      margin-bottom: 12px;
      font-style: italic;
    }

    /* Checkbox / radio options */
    .options { display: flex; flex-direction: column; gap: 9px; }

    .option {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      padding: 12px 14px;
      border: 1.5px solid var(--border);
      border-radius: 8px;
      cursor: pointer;
      transition: border-color 0.18s, background 0.18s;
      font-size: 0.88rem;
      line-height: 1.4;
      user-select: none;
    }

    .option:hover { border-color: var(--accent); background: var(--accent-light); }

    .option input { margin-top: 2px; accent-color: var(--accent); flex-shrink: 0; }

    .option-text strong {
      display: block;
      font-weight: 500;
      color: var(--text);
    }

    .option-text span {
      font-size: 0.8rem;
      color: var(--muted);
      font-weight: 300;
    }

    .option.selected { border-color: var(--accent); background: var(--accent-light); }

    /* Textarea */
    textarea {
      width: 100%;
      border: 1.5px solid var(--border);
      border-radius: 8px;
      padding: 12px 14px;
      font-family: 'DM Sans', sans-serif;
      font-size: 0.88rem;
      color: var(--text);
      resize: vertical;
      min-height: 90px;
      background: #fff;
      transition: border-color 0.18s;
      outline: none;
    }

    textarea:focus { border-color: var(--accent); }
    textarea::placeholder { color: #bbb; }

    /* Range slider */
    .slider-wrap { padding: 4px 0 8px; }

    input[type=range] {
      width: 100%;
      accent-color: var(--accent);
      cursor: pointer;
    }

    .slider-labels {
      display: flex;
      justify-content: space-between;
      font-size: 0.75rem;
      color: var(--muted);
      margin-top: 4px;
    }

    /* Divider */
    .divider {
      border: none;
      border-top: 1px solid var(--border);
      margin: 28px 0;
    }

    /* Navigation */
    .nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 36px;
      padding-top: 24px;
      border-top: 1px solid var(--border);
    }

    .btn {
      font-family: 'DM Sans', sans-serif;
      font-size: 0.88rem;
      font-weight: 500;
      padding: 11px 28px;
      border-radius: 8px;
      cursor: pointer;
      border: none;
      transition: all 0.18s;
    }

    .btn-primary {
      background: var(--accent);
      color: #fff;
    }

    .btn-primary:hover { background: #224840; }

    .btn-ghost {
      background: transparent;
      color: var(--muted);
      border: 1.5px solid var(--border);
    }

    .btn-ghost:hover { border-color: var(--accent); color: var(--accent); }

    .btn:disabled { opacity: 0.35; cursor: not-allowed; }

    /* Thank you */
    .thankyou { text-align: center; padding: 20px 0 10px; }

    .check-icon {
      width: 56px;
      height: 56px;
      background: var(--accent-light);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 20px;
      font-size: 1.5rem;
    }

    .thankyou h2 {
      font-size: 1.5rem;
      margin-bottom: 10px;
    }

    .thankyou p {
      font-size: 0.9rem;
      color: var(--muted);
      line-height: 1.65;
      max-width: 400px;
      margin: 0 auto 28px;
    }

    .response-box {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 16px 18px;
      font-size: 0.82rem;
      color: var(--muted);
      text-align: left;
    }

    .response-box strong {
      display: block;
      font-weight: 500;
      color: var(--text);
      margin-bottom: 4px;
      font-size: 0.85rem;
    }
  </style>
</head>
<body>

<header>
  <h1>Hanley Adoption Law Group</h1>
  <p>Staff Discovery — Confidential</p>
</header>

<div class="progress-bar-wrap">
  <div class="progress-label">
    <span id="step-label-top">Step 1 of 6</span>
    <span id="step-section-top">Day-to-day</span>
  </div>
  <div class="progress-track">
    <div class="progress-fill" id="progress-fill" style="width: 16.6%"></div>
  </div>
</div>

<div class="card">

  <!-- STEP 1 -->
  <div class="step active" id="step-1">
    <div class="step-label">Step 1 of 6 — Day-to-day</div>
    <h2>Walk me through what a typical week looks like for you.</h2>
    <p class="subtext">Think about the tasks that take up the most time, feel repetitive, or pile up when things get busy.</p>

    <div class="question-block">
      <div class="q-label">Which tasks take up most of your time? <em style="font-weight:300">(Select all that apply)</em></div>
      <div class="options" id="q1">
        <label class="option"><input type="checkbox" value="intake"><div class="option-text"><strong>Client intake support</strong><span>Collecting forms, prepping files, scheduling initial consultations</span></div></label>
        <label class="option"><input type="checkbox" value="docs"><div class="option-text"><strong>Document prep and filing</strong><span>Formatting, printing, organizing, and sending court filings</span></div></label>
        <label class="option"><input type="checkbox" value="comms"><div class="option-text"><strong>Client communication</strong><span>Answering calls, returning emails, routing questions to the attorney</span></div></label>
        <label class="option"><input type="checkbox" value="deadlines"><div class="option-text"><strong>Tracking deadlines and follow-ups</strong><span>Keeping cases on track, reminding clients of next steps</span></div></label>
        <label class="option"><input type="checkbox" value="billing"><div class="option-text"><strong>Billing and invoicing</strong><span>Preparing invoices, tracking payments, following up on balances</span></div></label>
        <label class="option"><input type="checkbox" value="admin"><div class="option-text"><strong>General admin</strong><span>Filing, scanning, ordering supplies, maintaining records</span></div></label>
      </div>
    </div>

    <div class="nav">
      <span></span>
      <button class="btn btn-primary" onclick="nextStep()">Continue</button>
    </div>
  </div>

  <!-- STEP 2 -->
  <div class="step" id="step-2">
    <div class="step-label">Step 2 of 6 — Repetitive work</div>
    <h2>Where do things slow down or pile up?</h2>
    <p class="subtext">We want to understand which parts of your day feel like they could be faster or easier.</p>

    <div class="question-block">
      <div class="q-label">When things get busy, what's the first thing that falls behind?</div>
      <div class="options" id="q2a">
        <label class="option"><input type="radio" name="q2a" value="emails"><div class="option-text"><strong>Returning emails and calls</strong><span>Messages sit longer than they should</span></div></label>
        <label class="option"><input type="radio" name="q2a" value="filing"><div class="option-text"><strong>Filing and document organization</strong><span>Papers and files pile up</span></div></label>
        <label class="option"><input type="radio" name="q2a" value="followups"><div class="option-text"><strong>Following up with clients</strong><span>Reminders and status updates slip</span></div></label>
        <label class="option"><input type="radio" name="q2a" value="billing2"><div class="option-text"><strong>Billing tasks</strong><span>Invoices or payment follow-ups get delayed</span></div></label>
        <label class="option"><input type="radio" name="q2a" value="other"><div class="option-text"><strong>Something else</strong><span>It varies depending on the week</span></div></label>
      </div>
    </div>

    <hr class="divider">

    <div class="question-block">
      <div class="q-label">Are there tasks you do repeatedly that feel like they could just be faster?</div>
      <div class="q-hint">For example: sending the same type of email over and over, re-entering the same info in multiple places, reformatting documents...</div>
      <textarea placeholder="Describe anything that feels repetitive or inefficient..."></textarea>
    </div>

    <div class="nav">
      <button class="btn btn-ghost" onclick="prevStep()">Back</button>
      <button class="btn btn-primary" onclick="nextStep()">Continue</button>
    </div>
  </div>

  <!-- STEP 3 -->
  <div class="step" id="step-3">
    <div class="step-label">Step 3 of 6 — Client communication</div>
    <h2>Let's talk about how much time goes into client communication.</h2>
    <p class="subtext">Support staff often carry a big share of the day-to-day client load. We want to understand what that looks like for you.</p>

    <div class="question-block">
      <div class="q-label">How often do clients contact you directly with questions or status requests?</div>
      <div class="options" id="q3a">
        <label class="option"><input type="radio" name="q3a" value="constant"><div class="option-text"><strong>Constantly — it's one of the biggest time drains</strong></div></label>
        <label class="option"><input type="radio" name="q3a" value="regular"><div class="option-text"><strong>Regularly but we manage it</strong></div></label>
        <label class="option"><input type="radio" name="q3a" value="occasional"><div class="option-text"><strong>Occasionally — clients generally wait to hear from us</strong></div></label>
        <label class="option"><input type="radio" name="q3a" value="rarely"><div class="option-text"><strong>Rarely — the process keeps them well informed</strong></div></label>
      </div>
    </div>

    <hr class="divider">

    <div class="question-block">
      <div class="q-label">Are there questions you find yourself answering over and over?</div>
      <div class="q-hint">Things like explaining what documents are needed, where things stand, what the next step is...</div>
      <textarea placeholder="Describe common questions or explanations you repeat most often..."></textarea>
    </div>

    <div class="nav">
      <button class="btn btn-ghost" onclick="prevStep()">Back</button>
      <button class="btn btn-primary" onclick="nextStep()">Continue</button>
    </div>
  </div>

  <!-- STEP 4 -->
  <div class="step" id="step-4">
    <div class="step-label">Step 4 of 6 — Tools and technology</div>
    <h2>What tools are you working with today?</h2>
    <p class="subtext">We want to understand what software you use and where there are gaps.</p>

    <div class="question-block">
      <div class="q-label">What tools or software do you use on a daily or weekly basis?</div>
      <div class="q-hint">For example: Word, Outlook, Clio, a case management system, billing software...</div>
      <textarea placeholder="List the tools you use most..."></textarea>
    </div>

    <hr class="divider">

    <div class="question-block">
      <div class="q-label">How comfortable are you with learning new technology?</div>
      <div class="options" id="q4b">
        <label class="option"><input type="radio" name="q4b" value="very"><div class="option-text"><strong>Very comfortable</strong><span>I pick up new tools quickly</span></div></label>
        <label class="option"><input type="radio" name="q4b" value="somewhat"><div class="option-text"><strong>Somewhat comfortable</strong><span>Happy to try with a little guidance</span></div></label>
        <label class="option"><input type="radio" name="q4b" value="hesitant"><div class="option-text"><strong>A little hesitant</strong><span>I prefer sticking with what I know</span></div></label>
        <label class="option"><input type="radio" name="q4b" value="not"><div class="option-text"><strong>Not comfortable</strong><span>New tools tend to stress me out</span></div></label>
      </div>
    </div>

    <hr class="divider">

    <div class="question-block">
      <div class="q-label">Is there a tool or system the firm doesn't have that would make your job easier?</div>
      <textarea placeholder="Even a rough idea is helpful..."></textarea>
    </div>

    <div class="nav">
      <button class="btn btn-ghost" onclick="prevStep()">Back</button>
      <button class="btn btn-primary" onclick="nextStep()">Continue</button>
    </div>
  </div>

  <!-- STEP 5 -->
  <div class="step" id="step-5">
    <div class="step-label">Step 5 of 6 — Frustrations</div>
    <h2>What's the hardest part of your job day-to-day?</h2>
    <p class="subtext">No wrong answers here. The more honest you are, the more useful this is.</p>

    <div class="question-block">
      <div class="q-label">How much of your day feels like it's spent on tasks below your skill level?</div>
      <div class="slider-wrap">
        <input type="range" min="1" max="5" value="3" id="slider5">
        <div class="slider-labels"><span>Not much</span><span>A significant chunk</span></div>
      </div>
    </div>

    <hr class="divider">

    <div class="question-block">
      <div class="q-label">What is the most frustrating part of your day-to-day work?</div>
      <textarea placeholder="Be as specific as you'd like — small frustrations are worth mentioning too..."></textarea>
    </div>

    <hr class="divider">

    <div class="question-block">
      <div class="q-label">Have you used any AI tools at work or personally? <em style="font-weight:300">(ChatGPT, Copilot, etc.)</em></div>
      <div class="options" id="q5c">
        <label class="option"><input type="radio" name="q5c" value="regularly"><div class="option-text"><strong>Yes, regularly</strong></div></label>
        <label class="option"><input type="radio" name="q5c" value="afew"><div class="option-text"><strong>Yes, a few times</strong></div></label>
        <label class="option"><input type="radio" name="q5c" value="curious"><div class="option-text"><strong>No, but I'm curious</strong></div></label>
        <label class="option"><input type="radio" name="q5c" value="notforme"><div class="option-text"><strong>No, and I'm not sure it's for me</strong></div></label>
      </div>
    </div>

    <div class="nav">
      <button class="btn btn-ghost" onclick="prevStep()">Back</button>
      <button class="btn btn-primary" onclick="nextStep()">Continue</button>
    </div>
  </div>

  <!-- STEP 6 -->
  <div class="step" id="step-6">
    <div class="step-label">Step 6 of 6 — Priorities</div>
    <h2>Last one. If you had extra time back each week, what would you do with it?</h2>
    <p class="subtext">This helps us understand what would actually make a difference for you.</p>

    <div class="question-block">
      <div class="q-label">If you had an extra 5 hours a week, you'd use them on: <em style="font-weight:300">(Select all that apply)</em></div>
      <div class="options" id="q6a">
        <label class="option"><input type="checkbox" value="clients"><div class="option-text"><strong>Better supporting clients</strong><span>More time to be responsive and thorough</span></div></label>
        <label class="option"><input type="checkbox" value="learn"><div class="option-text"><strong>Learning and getting better at my job</strong><span>Training, skills, staying current</span></div></label>
        <label class="option"><input type="checkbox" value="proactive"><div class="option-text"><strong>Getting ahead instead of catching up</strong><span>Being proactive rather than reactive</span></div></label>
        <label class="option"><input type="checkbox" value="worklife"><div class="option-text"><strong>Personal time — work-life balance could be better</strong></div></label>
        <label class="option"><input type="checkbox" value="other2"><div class="option-text"><strong>Something else</strong></div></label>
      </div>
    </div>

    <hr class="divider">

    <div class="question-block">
      <div class="q-label">If AI could take one task off your plate completely, what would you want it to be?</div>
      <textarea placeholder="No wrong answers — even if it sounds small..."></textarea>
    </div>

    <hr class="divider">

    <div class="question-block">
      <div class="q-label">Is there anything about how the firm operates that you wish could just be easier?</div>
      <textarea placeholder="Anything at all — processes, communication, tools, workflows..."></textarea>
    </div>

    <div class="nav">
      <button class="btn btn-ghost" onclick="prevStep()">Back</button>
      <button class="btn btn-primary" onclick="finish()">Finish</button>
    </div>
  </div>

  <!-- THANK YOU -->
  <div class="step" id="step-thanks">
    <div class="thankyou">
      <div class="check-icon">✓</div>
      <h2>Thank you so much.</h2>
      <p>That's everything we needed. These answers give a clear picture of where the real friction is in your day-to-day. The next step is a short conversation to walk through what we found and what could realistically help.</p>
      <div class="response-box">
        <strong>Your responses</strong>
        A follow-up conversation will be scheduled shortly.
      </div>
    </div>
  </div>

</div>

<script>
  let current = 1;
  const total = 6;

  const sections = ['Day-to-day','Repetitive work','Client communication','Tools and technology','Frustrations','Priorities'];

  function updateProgress() {
    const pct = (current / total) * 100;
    document.getElementById('progress-fill').style.width = pct + '%';
    document.getElementById('step-label-top').textContent = `Step ${current} of ${total}`;
    document.getElementById('step-section-top').textContent = sections[current - 1];
  }

  function nextStep() {
    document.getElementById('step-' + current).classList.remove('active');
    current++;
    if (current <= total) {
      document.getElementById('step-' + current).classList.add('active');
      updateProgress();
    }
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function prevStep() {
    document.getElementById('step-' + current).classList.remove('active');
    current--;
    document.getElementById('step-' + current).classList.add('active');
    updateProgress();
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function finish() {
    document.getElementById('step-' + current).classList.remove('active');
    document.getElementById('step-thanks').classList.add('active');
    document.querySelector('.progress-bar-wrap').style.display = 'none';
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  // Highlight selected options
  document.querySelectorAll('.option').forEach(opt => {
    opt.addEventListener('click', () => {
      const input = opt.querySelector('input');
      if (input.type === 'radio') {
        const name = input.name;
        document.querySelectorAll(`input[name="${name}"]`).forEach(r => {
          r.closest('.option').classList.remove('selected');
        });
        opt.classList.add('selected');
      } else {
        opt.classList.toggle('selected', input.checked);
      }
    });
  });
</script>
</body>
</html>
