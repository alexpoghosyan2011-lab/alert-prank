<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Важное сообщение</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #06080d;
      color: #f3f4f6;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      overflow: hidden;
    }
    .card {
      width: min(440px, 92vw);
      padding: 28px;
      border-radius: 16px;
      background: #101522;
      border: 1px solid #26314a;
      text-align: center;
      box-shadow: 0 24px 80px rgba(0, 0, 0, 0.7);
    }
    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      background: rgba(239, 68, 68, 0.16);
      color: #f87171;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      margin-bottom: 14px;
    }
    h1 { margin: 0 0 10px; font-size: 22px; }
    p { margin: 0 0 20px; color: #9ca3af; line-height: 1.5; }
    button {
      width: 100%;
      padding: 14px 18px;
      border: 0;
      border-radius: 12px;
      background: #ef4444;
      color: #fff;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
    }
    .shake {
      animation: shake 0.12s infinite;
      background: #1b0508 !important;
    }
    @keyframes shake {
      0% { transform: translate(0, 0); }
      25% { transform: translate(-8px, 6px); }
      50% { transform: translate(8px, -6px); }
      75% { transform: translate(-6px, -8px); }
      100% { transform: translate(6px, 8px); }
    }
    .overlay {
      position: fixed;
      inset: 0;
      display: none;
      place-items: center;
      background: radial-gradient(circle, rgba(220, 38, 38, 0.35), #050507 70%);
      padding: 24px;
      text-align: center;
    }
    .overlay.active { display: grid; }
    .code {
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      color: #fca5a5;
      margin-top: 12px;
      font-size: 14px;
    }
    .close-btn {
      margin-top: 22px;
      max-width: 240px;
      background: #f3f4f6;
      color: #090d16;
    }
  </style>
</head>
<body>
  <div id="startCard" class="card">
    <div class="badge">Безопасность</div>
    <h1>Обнаружена подозрительная сессия</h1>
    <p>Нажмите кнопку ниже, чтобы подтвердить устройство и остановить утечку.</p>
    <button id="triggerBtn" type="button">Остановить сейчас</button>
  </div>

  <div id="prankOverlay" class="overlay">
    <div class="card">
      <div class="badge">Тревога</div>
      <h1 id="alertTitle">СИСТЕМА ЗАБЛОКИРОВАНА</h1>
      <p id="alertDesc">Передача истории браузера и фото в облако...</p>
      <div id="counterBox" class="code">Таймер: 5</div>
      <button id="stopBtn" class="close-btn" type="button">Закрыть прикол</button>
    </div>
  </div>

  <script>
    const startCard = document.getElementById("startCard");
    const triggerBtn = document.getElementById("triggerBtn");
    const prankOverlay = document.getElementById("prankOverlay");
    const alertTitle = document.getElementById("alertTitle");
    const alertDesc = document.getElementById("alertDesc");
    const counterBox = document.getElementById("counterBox");
    const stopBtn = document.getElementById("stopBtn");

    let audioCtx = null;
    let sirenTimer = null;
    let countdownTimer = null;

    // Генерируем короткий тревожный сигнал после клика пользователя
    function playSirenBurst() {
      const AudioContextRef = window.AudioContext || window.webkitAudioContext;
      if (!AudioContextRef) return;
      if (!audioCtx) audioCtx = new AudioContextRef();

      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = "sawtooth";
      osc.frequency.setValueAtTime(520, audioCtx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(980, audioCtx.currentTime + 0.28);

      gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.32);

      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + 0.33);
    }

    function finishPrank() {
      clearInterval(sirenTimer);
      clearInterval(countdownTimer);
      document.body.classList.remove("shake");
      alertTitle.textContent = "ХА-ХА, ЭТО ПРИКОЛ";
      alertDesc.textContent = "Ничего не взломано и никуда не отправлено.";
      counterBox.textContent = "Можно закрывать вкладку.";
      stopBtn.textContent = "Готово";
      stopBtn.onclick = () => {
        prankOverlay.classList.remove("active");
        startCard.style.display = "block";
      };
    }

    triggerBtn.addEventListener("click", async () => {
      try {
        if (document.documentElement.requestFullscreen) {
          await document.documentElement.requestFullscreen();
        }
      } catch (_) {}

      startCard.style.display = "none";
      prankOverlay.classList.add("active");
      document.body.classList.add("shake");

      playSirenBurst();
      sirenTimer = setInterval(playSirenBurst, 450);

      let secondsLeft = 5;
      counterBox.textContent = `Таймер: ${secondsLeft}`;
      countdownTimer = setInterval(() => {
        secondsLeft -= 1;
        if (secondsLeft <= 0) {
          finishPrank();
        } else {
          counterBox.textContent = `Таймер: ${secondsLeft}`;
        }
      }, 1000);
    });

    stopBtn.addEventListener("click", finishPrank);
  </script>
</body>
</html>
