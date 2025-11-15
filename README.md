<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>تنبيه</title>
  <style>
    html,body {
      height: 100%;
      margin: 0;
      font-family: "Segoe UI", Tahoma, "Helvetica Neue", Arial, sans-serif;
      background: radial-gradient(circle at 20% 20%, #220000, #000000);
      color: #fff;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }

    .wrap {
      min-height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      box-sizing: border-box;
      text-align: center;
      flex-direction: column;
      gap: 18px;
    }

    .message {
      font-size: clamp(28px, 6vw, 72px);
      font-weight: 800;
      line-height: 1;
      color: #ffdddd;
      text-shadow:
        0 2px 0 rgba(0,0,0,0.6),
        0 8px 30px rgba(255, 0, 0, 0.25);
      transform: rotate(-1deg);
      letter-spacing: 1px;
    }

    .sub {
      font-size: clamp(14px, 2.2vw, 20px);
      color: #ffdede;
      opacity: 0.9;
    }

    .controls {
      margin-top: 12px;
      display: flex;
      gap: 12px;
      align-items: center;
      justify-content: center;
    }

    .btn {
      background: transparent;
      border: 2px solid rgba(255,255,255,0.18);
      padding: 10px 16px;
      border-radius: 10px;
      color: #fff;
      cursor: pointer;
      font-size: 14px;
      backdrop-filter: blur(4px);
    }

    .btn:hover { transform: translateY(-2px); }

    .disclaimer {
      max-width: 720px;
      font-size: 13px;
      color: #ffecec;
      opacity: 0.85;
      margin-top: 18px;
      border-top: 1px solid rgba(255,255,255,0.04);
      padding-top: 12px;
    }

    /* simple pulsing red dot */
    .dot {
      width: 12px; height: 12px; border-radius: 50%;
      background: #ff3b3b;
      box-shadow: 0 0 8px rgba(255,59,59,0.6);
      animation: pulse 1.3s infinite;
      display: inline-block;
      vertical-align: middle;
      margin-left: 8px;
    }

    @keyframes pulse {
      0% { transform: scale(1); opacity: 1; }
      70% { transform: scale(1.6); opacity: 0.45; }
      100% { transform: scale(1); opacity: 1; }
    }
  </style>
</head>
<body>
  <div class="wrap" role="main">
    <div class="message">تم إختراق جهازك ❗</div>

    <div class="sub">احمد الفن عمك.</div>

    <div class="controls" aria-hidden="false">
      <button class="btn" onclick="closePage()">خروج</button>
      <button class="btn" onclick="showInfo()">معلومات</button>
    </div>

    <div id="info" class="disclaimer" style="display:none;">
    </div>

    <div style="margin-top:18px; opacity:0.95;">حالة الاتصال <span class="dot" aria-hidden="true"></span></div>
  </div>

  <script>
    function closePage() {
      // محاولة إغلاق النافذة/التبويب (يعمل فقط إذا فتح من نافذة script)
      try { window.close(); } catch(e) {}
      // لو ما انغلقت، نعيد التوجيه لصفحة آمنة
      location.href = "about:blank";
    }

    function showInfo() {
      const el = document.getElementById('info');
      el.style.display = (el.style.display === 'none') ? 'block' : 'none';
    }
  </script>
</body>
</html>
