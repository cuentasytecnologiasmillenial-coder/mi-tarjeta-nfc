<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mi Tarjeta Digital</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #111111, #252525);
      padding: 20px;
    }

    .card {
      width: 100%;
      max-width: 400px;
      background: white;
      border-radius: 25px;
      padding: 35px 25px;
      text-align: center;
      box-shadow: 0 15px 40px rgba(0,0,0,0.35);
    }

    .logo {
      width: 90px;
      height: 90px;
      margin: 0 auto 20px;
      border-radius: 50%;
      background: #111111;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 42px;
    }

    h1 {
      font-size: 28px;
      color: #111111;
      margin-bottom: 8px;
    }

    .subtitle {
      color: #777777;
      font-size: 16px;
      margin-bottom: 30px;
    }

    .button {
      display: block;
      width: 100%;
      padding: 17px;
      margin: 15px 0;
      border-radius: 15px;
      text-decoration: none;
      color: white;
      font-size: 18px;
      font-weight: bold;
      transition: transform 0.2s, opacity 0.2s;
    }

    .button:active {
      transform: scale(0.97);
      opacity: 0.85;
    }

    .facebook {
      background: #1877F2;
    }

    .whatsapp {
      background: #25D366;
    }

    .footer {
      margin-top: 25px;
      font-size: 13px;
      color: #999999;
    }
  </style>
</head>

<body>

  <div class="card">

    <div class="logo">📱</div>

    <h1>¡Hola! 👋</h1>

    <p class="subtitle">
      Encuéntrame en mis redes
    </p>

    <a
      class="button facebook"
      href="https://www.facebook.com/share/1BcPd78vvp/"
      target="_blank">
      🔵 Facebook
    </a>

    <a
      class="button whatsapp"
      href="https://wa.me/528671805946"
      target="_blank">
      🟢 WhatsApp
    </a>

    <div class="footer">
      Tarjeta digital NFC
    </div>

  </div>

</body>
</html>
```
