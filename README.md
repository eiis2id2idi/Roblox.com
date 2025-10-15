<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Redeem Roblox Gift Card</title>
  <link rel="icon" href="https://upload.wikimedia.org/wikipedia/commons/6/6b/Roblox_Logo_Black.svg">
  <link href="https://fonts.googleapis.com/css2?family=Source+Sans+Pro:wght@400;600;700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Source Sans Pro', Arial, sans-serif;
    }

    body {
      background-color: #E3E3E3;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
    }

    /* --- Barra superior --- */
    header {
      width: 100%;
      background-color: #fff;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 25px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.08);
    }

    .logo-text {
      font-size: 24px;
      font-weight: 700;
      color: #191919;
      letter-spacing: 0.5px;
      user-select: none;
    }

    header button {
      background-color: #00B06F;
      color: white;
      border: none;
      padding: 9px 20px;
      border-radius: 6px;
      font-weight: bold;
      font-size: 14px;
      cursor: pointer;
      transition: 0.3s;
    }

    header button:hover {
      background-color: #00935d;
    }

    /* --- Caixa central --- */
    .container {
      background-color: white;
      width: 90%;
      max-width: 850px;
      margin-top: 45px;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
      padding: 35px;
      display: flex;
      flex-direction: row;
      gap: 30px;
    }

    .left, .right {
      flex: 1;
    }

    h1 {
      font-size: 28px;
      color: #222;
      margin-bottom: 12px;
    }

    p {
      font-size: 15px;
      color: #444;
      margin-bottom: 18px;
    }

    input[type="text"] {
      width: 100%;
      padding: 12px;
      font-size: 16px;
      border-radius: 6px;
      border: 1px solid #B5B5B5;
      margin-bottom: 18px;
      outline: none;
      transition: border 0.2s, box-shadow 0.2s;
    }

    input[type="text"]:focus {
      border-color: #00A2FF;
      box-shadow: 0 0 3px #00A2FF;
    }

    label {
      font-size: 13px;
      color: #555;
      display: flex;
      align-items: flex-start;
      gap: 8px;
      margin-bottom: 18px;
      line-height: 1.4;
    }

    .resgatar-btn {
      background-color: #00B06F;
      color: white;
      font-size: 16px;
      font-weight: bold;
      padding: 12px 20px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      width: 100%;
      transition: 0.3s;
    }

    .resgatar-btn:hover {
      background-color: #00935d;
    }

    .right h3 {
      color: #333;
      font-size: 18px;
      margin-bottom: 10px;
    }

    .links {
      margin-top: 10px;
      margin-bottom: 15px;
    }

    .links a {
      display: block;
      color: #0074cc;
      text-decoration: none;
      margin-bottom: 6px;
      font-size: 14px;
    }

    .links a:hover {
      text-decoration: underline;
    }

    .right img {
      width: 100%;
      border-radius: 8px;
      margin-top: 10px;
    }

    /* --- Rodapé --- */
    footer {
      margin-top: 60px;
      text-align: center;
      font-size: 13px;
      color: #666;
    }

    footer a {
      color: #0074cc;
      text-decoration: none;
      margin: 0 6px;
    }

    footer a:hover {
      text-decoration: underline;
    }

    @media (max-width: 750px) {
      .container {
        flex-direction: column;
      }
    }
  </style>
</head>

<body>

  <header>
    <div class="logo-text">Suporte</div>
    <button>Entrar</button>
  </header>

  <div class="container">
    <div class="left">
      <h1>Resgatar Roblox Gift Card</h1>
      <p>Digite o código de seu cartão presente, item virtual ou código promocional abaixo.</p>

      <input type="text" placeholder="Digite seu código aqui" />

      <label>
        <input type="checkbox" />
        Ao marcar a caixa, você confirma que tem pelo menos 18 anos ou é o responsável legal do proprietário da conta, e concorda com nossos Termos de Uso e Política de Privacidade.
      </label>

      <button class="resgatar-btn" onclick="window.location.href='https://www.roblox.com/share?code=79127649cd21f84fb622655801eac4e4&type=Server'">Resgatar</button>
    </div>

    <div class="right">
      <h3>Informações adicionais</h3>
      <div class="links">
        <a href="#">Como resgatar cartões presente (vídeo)</a>
        <a href="#">Mais ajuda com cartões presente</a>
        <a href="#">Como resgatar códigos de itens virtuais</a>
        <a href="#">Como resgatar códigos promocionais</a>
      </div>

      <img src="https://i.postimg.cc/PqJ08QhF/Screenshot-20251014-092710-Google.jpg" alt="Roblox Gift Cards" />
    </div>
  </div>

  <footer>
    <p>©2025 Roblox Corporation. Todos os direitos reservados.</p>
    <p>
      <a href="#">Termos de Uso</a> |
      <a href="#">Política de Privacidade</a> |
      <a href="#">Ajuda</a>
    </p>
  </footer>

</body>
</html>
