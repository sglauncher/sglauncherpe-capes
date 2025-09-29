<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SGLauncherPe Capes</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: yellow;
      margin: 0;
      padding: 0;
      text-align: center;
    }

    /* Orange Header Bar */
    .header-bar {
      width: 100%;
      height: 50px; /* Adjustable height */
      background-color: orange;
      position: fixed;
      top: 0;
      left: 0;
      z-index: 100;
    }

    .menu {
      position: fixed;
      top: 10px;
      left: 15px;
      cursor: pointer;
      font-size: 24px;
      z-index: 200;
      color: white;
    }

    .menu-content {
      display: none;
      position: absolute;
      top: 50px;
      left: 10px;
      background: white;
      border: 1px solid #ccc;
      padding: 10px;
    }
    .menu-content a {
      display: block;
      margin: 5px 0;
      text-decoration: none;
      color: black;
    }

    h1 { margin-top: 70px; }

    .cape {
      display: inline-block;
      margin: 20px;
      padding: 10px;
      border: 2px solid black;
      background: white;
      border-radius: 8px;
    }
    .cape img {
      width: 150px;
      height: auto;
      display: block;
      margin: auto;
    }
    .get-btn {
      margin-top: 10px;
      padding: 10px 20px;
      background: orange;
      color: white;
      border: none;
      cursor: pointer;
      font-size: 16px;
      border-radius: 5px;
    }
    .apply-box {
      margin-top: 10px;
      padding: 10px;
      display: none;
    }
    .apply-btn {
      background: green;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-size: 16px;
    }
  </style>
</head>
<body>

  <div class="header-bar"></div>
  <div class="menu">☰</div>

  <div class="menu-content" id="menuLinks">
    <a href="https://discord.gg/PqZsMN5nkq" target="_blank">🎮 Discord</a>
    <a href="https://youtube.com/@sgyt2.0" target="_blank">🟥 YouTube</a>
    <a href="https://instagram.com/sglauncher" target="_blank">📷 Instagram</a>
  </div>

  <h1>SGLauncherPE Cape Shop</h1>

  <!-- Hokage Cape -->
  <div class="cape">
    <img src=https://i.postimg.cc/8cXpXXyb/hokage.png alt="HokageCape">
    <h3>HokageCape</h3>
    <button class="get-btn" onclick="showCodeBox(this)">Get</button>
    <div class="apply-box">
      <input type="text" placeholder="Enter Code" oninput="checkCode(this, 'SG2025')">
      <div class="unavailable">Unavailable</div>
    </div>
  </div>

  <!-- HomeCape -->
  <div class="cape">
    <img src=data:image/jpeg;base64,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 alt="HomeCape">
    <h3>HomeCape</h3>
    <button class="get-btn" onclick="showCodeBox(this)">Get</button>
    <div class="apply-box">
      <input type="text" placeholder="Enter Code" oninput="checkCode(this, 'HOME321')">
      <div class="unavailable">Unavailable</div>
    </div>
  </div>

  <script>
    document.querySelector('.menu').addEventListener('click', () => {
      const menu = document.getElementById('menuLinks');
      menu.style.display = menu.style.display === "block" ? "none" : "block";
    });

    function showCodeBox(btn) {
      const box = btn.nextElementSibling;
      box.style.display = "block";
    }

    // Now supports different codes
    function checkCode(input, correctCode) {
      const box = input.nextElementSibling;
      if (input.value === correctCode) {
        box.innerHTML = '<button class="apply-btn">Apply</button>';
      } else {
        box.innerHTML = "Unavailable";
      }
    }
  </script>

</body>
</html>
