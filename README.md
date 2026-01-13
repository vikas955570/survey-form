<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Attractive Survey Form</title>
  <style>
    :root {
      --bg: #0f1220;
      --card: rgba(255, 255, 255, 0.06);
      --card-border: rgba(255, 255, 255, 0.18);
      --text: #e6e7ef;
      --muted: #acb0c3;
      --primary: #7c5cff;
      --primary-600: #6a4af2;
      --accent: #2ce5b1;
      --error: #ff6464;
      --success: #2ecc71;
      --input-bg: rgba(255, 255, 255, 0.08);
      --input-border: rgba(255, 255, 255, 0.2);
      --focus: #9d87ff;
      --shadow: 0 10px 25px rgba(0, 0, 0, 0.35);
      --radius: 14px;
      --radius-sm: 10px;
      --space: 16px;
      --space-lg: 22px;
      --fw-semibold: 600;
      --fw-bold: 700;
    }

    /* Reset & base */
    *, *::before, *::after { box-sizing: border-box; }
    html, body {
      height: 100%;
      margin: 0;
      color: var(--text);
      background:
        radial-gradient(900px 400px at 10% 10%, #192037 0%, transparent 60%),
        radial-gradient(900px 500px at 90% 10%, #1a233e 0%, transparent 60%),
        linear-gradient(180deg, #0b0e19 0%, #0f1220 100%);
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial;
    }

    .container {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 24px;
    }

    .card {
      width: 100%;
      max-width: 760px;
      background: var(--card);
      border: 1px solid var(--card-border);
      backdrop-filter: blur(10px) saturate(120%);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      position: relative;
      overflow: hidden;
    }

    /* Decorative accent */
    .card::before {
      content: "";
      position: absolute;
      inset: -30% -10% auto auto;
      width: 320px;
      height: 320px;
      background: radial-gradient(closest-side, rgba(124, 92, 255, 0.35), transparent 70%);
      transform: translate(35%, -40%) rotate(20deg);
      pointer-events: none;
    }

    .header {
      padding: 28px var(--space-lg) 8px var(--space-lg);
      border-bottom: 1px solid var(--card-border);
    }

    .title {
      margin: 0 0 6px;
      font-size: 1.6rem;
      font-weight: var(--fw-bold);
      letter-spacing: 0.2px;
    }

    .subtitle {
      margin: 0 0 2px;
      color: var(--muted);
      font-size: 0.98rem;
    }

    form {
      padding: var(--space-lg);
      display: grid;
      gap: 18px;
    }

    /* Grid layout for fields */
    .grid {
      display: grid;
      gap: 16px;
    }

    @media (min-width: 640px) {
      .grid.two {
        grid-template-columns: 1fr 1fr;
      }
    }

    .field {
      display: grid;
      gap: 8px;
    }

    label {
      font-weight: var(--fw-semibold);
      font-size: 0.95rem;
      color: var(--text);
    }

    .hint {
      margin-top: -4px;
      color: var(--muted);
      font-size: 0.85rem;
    }

    /* Inputs */
    input[type="text"],
    input[type="email"],
    input[type="number"],
    select,
    textarea {
      width: 100%;
      padding: 12px 14px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--input-border);
      background: var(--input-bg);
      color: var(--text);
      outline: none;
      transition: border-color 160ms ease, box-shadow 160ms ease, background 160ms ease;
    }

    textarea { min-height: 120px; resize: vertical; }

    input::placeholder,
    textarea::placeholder { color: #b9bdd1; opacity: 0.7; }

    input:focus,
    select:focus,
    textarea:focus {
      border-color: var(--focus);
      box-shadow: 0 0 0 3px rgba(157, 135, 255, 0.25);
      background: rgba(255, 255, 255, 0.12);
    }

    /* Radio group */
    .radio-group {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .radio {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      border-radius: 999px;
      border: 1px solid var(--input-border);
      background: var(--input-bg);
      cursor: pointer;
      user-select: none;
      transition: border-color 160ms ease, background 160ms ease;
    }

    .radio input {
      accent-color: var(--primary);
      transform: translateY(1px);
    }

    .radio:hover { border-color: var(--focus); background: rgba(255,255,255,0.12); }

    /* Actions */
    .actions {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-top: 6px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      padding: 12px 18px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      font-weight: var(--fw-semibold);
      color: #0b0e19;
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-600) 60%);
      box-shadow: 0 8px 18px rgba(124, 92, 255, 0.35);
      transition: transform 160ms ease, box-shadow 160ms ease, filter 160ms ease;
    }

    .btn:hover { transform: translateY(-1px); filter: brightness(1.05); }
    .btn:active { transform: translateY(0); box-shadow: 0 6px 14px rgba(124, 92, 255, 0.3); }

    .btn-outline {
      background: transparent;
      color: var(--text);
      border: 1px solid var(--input-border);
      box-shadow: none;
    }

    .btn-outline:hover { border-color: var(--focus); background: rgba(255,255,255,0.08); }

    /* Messages */
    .message {
      display: none;
      padding: 12px 14px;
      border-radius: var(--radius-sm);
      font-size: 0.95rem;
    }

    .message.success {
      display: none;
      color: #0c2416;
      background: linear-gradient(0deg, rgba(46, 204, 113, 0.16), rgba(46, 204, 113, 0.16));
      border: 1px solid rgba(46, 204, 113, 0.4);
    }

    .message.error {
      display: none;
      color: #2b0f0f;
      background: linear-gradient(0deg, rgba(255, 100, 100, 0.16), rgba(255, 100, 100, 0.16));
      border: 1px solid rgba(255, 100, 100, 0.4);
    }

    .footer-note {
      padding: 0 var(--space-lg) var(--space-lg) var(--space-lg);
      color: var(--muted);
      font-size: 0.86rem;
    }
  </style>
</head>
<body>
  <main class="container" role="main">
    <section class="card" aria-label="Survey form">
      <div class="header">
        <h1 class="title">Quick survey</h1>
        <p class="subtitle">Help us improve by sharing a few details. It takes less than a minute.</p>
      </div>

      <form id="surveyForm" novalidate>
        <!-- Messages -->
        <div id="successMsg" class="message success" role="alert" aria-live="polite">
          Thank you! Your response has been submitted.
        </div>
        <div id="errorMsg" class="message error" role="alert" aria-live="polite">
          Please fix the highlighted fields and try again.
        </div>

        <!-- Name & Email -->
        <div class="grid two">
          <div class="field">
            <label for="name">Name</label>
            <input id="name" name="name" type="text" placeholder="Your full name" autocomplete="name" required />
            <span class="hint">Use your preferred name.</span>
          </div>

          <div class="field">
            <label for="email">Email</label>
            <input id="email" name="email" type="email" placeholder="you@example.com" autocomplete="email" required />
            <span class="hint">We’ll only contact you if needed.</span>
          </div>
        </div>

        <!-- Age -->
        <div class="field">
          <label for="age">Age</label>
          <input id="age" name="age" type="number" inputmode="numeric" min="1" max="120" placeholder="e.g., 28" required />
          <span class="hint">Enter a whole number between 1 and 120.</span>
        </div>

        <!-- Gender -->
        <div class="field">
          <label>Gender</label>
          <div class="radio-group" role="radiogroup" aria-label="Gender">
            <label class="radio">
              <input type="radio" name="gender" value="Male" required />
              <span>Male</span>
            </label>
            <label class="radio">
              <input type="radio" name="gender" value="Female" required />
              <span>Female</span>
            </label>
            <label class="radio">
              <input type="radio" name="gender" value="Non-binary" required />
              <span>Non-binary</span>
            </label>
            <label class="radio">
              <input type="radio" name="gender" value="Prefer not to say" required />
              <span>Prefer not to say</span>
            </label>
          </div>
        </div>

        <!-- Favorite color -->
        <div class="field">
          <label for="color">Favorite color</label>
          <select id="color" name="color" required>
            <option value="" disabled selected>Select one</option>
            <option value="Blue">Blue</option>
            <option value="Green">Green</option>
            <option value="Purple">Purple</option>
            <option value="Red">Red</option>
            <option value="Black">Black</option>
            <option value="White">White</option>
            <option value="Other">Other</option>
          </select>
        </div>

        <!-- Comments -->
        <div class="field">
          <label for="comments">Comments</label>
          <textarea id="comments" name="comments" placeholder="Share anything else you'd like us to know..." maxlength="1000"></textarea>
          <span class="hint">Optional. Keep it under 1000 characters.</span>
        </div>

        <!-- Actions -->
        <div class="actions">
          <button type="submit" class="btn" aria-label="Submit survey">
            <span>Submit</span>
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <path d="M5 12h14M13 5l7 7-7 7" stroke="#0b0e19" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>
          <button type="reset" class="btn btn-outline" aria-label="Reset form">Reset</button>
        </div>
      </form>

      <p class="footer-note">Your input stays private and is used only to improve the experience.</p>
    </section>
  </main>

  <script>
    (function () {
      const form = document.getElementById('surveyForm');
      const successMsg = document.getElementById('successMsg');
      const errorMsg = document.getElementById('errorMsg');

      const showMessage = (el) => { el.style.display = 'block'; };
      const hideMessage = (el) => { el.style.display = 'none'; };

      const setFieldError = (input, hasError) => {
        input.style.borderColor = hasError ? 'var(--error)' : 'var(--input-border)';
        input.style.boxShadow = hasError ? '0 0 0 3px rgba(255,100,100,0.25)' : 'none';
      };

      const isValidEmail = (value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);

      form.addEventListener('submit', (e) => {
        e.preventDefault();
        hideMessage(successMsg);
        hideMessage(errorMsg);

        const name = form.name;
        const email = form.email;
        const age = form.age;
        const color = form.color;
        const gender = form.querySelector('input[name="gender"]:checked');

        let valid = true;

        // Name
        if (!name.value.trim()) {
          valid = false; setFieldError(name, true);
        } else { setFieldError(name, false); }

        // Email
        if (!isValidEmail(email.value.trim())) {
          valid = false; setFieldError(email, true);
        } else { setFieldError(email, false); }

        // Age
        const ageVal = Number(age.value);
        if (!age.value || isNaN(ageVal) || ageVal < 1 || ageVal > 120) {
          valid = false; setFieldError(age, true);
        } else { setFieldError(age, false); }

        // Gender
        if (!gender) {
          valid = false;
          // Subtle nudge: outline all radios
          form.querySelectorAll('input[name="gender"]').forEach(r => {
            r.parentElement.style.borderColor = 'var(--error)';
          });
        } else {
          form.querySelectorAll('input[name="gender"]').forEach(r => {
            r.parentElement.style.borderColor = 'var(--input-border)';
          });
        }

        // Color
        if (!color.value) {
          valid = false; setFieldError(color, true);
        } else { setFieldError(color, false); }

        if (!valid) {
          showMessage(errorMsg);
          return;
        }

        // Simulate submission
        const payload = {
          name: name.value.trim(),
          email: email.value.trim(),
          age: ageVal,
          gender: gender ? gender.value : null,
          color: color.value,
          comments: form.comments.value.trim()
        };

        console.log('Survey submission:', payload);

        showMessage(successMsg);
        // Optionally clear the form after a short delay
        setTimeout(() => { form.reset(); }, 600);
      });

      form.addEventListener('reset', () => {
        hideMessage(successMsg);
        hideMessage(errorMsg);
        // Clear error styling
        [form.name, form.email, form.age, form.color].forEach(i => setFieldError(i, false));
        form.querySelectorAll('input[name="gender"]').forEach(r => {
          r.parentElement.style.borderColor = 'var(--input-border)';
        });
      });
    })();
  </script>
</body>
</html>
