<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>San Valentín ❤️</title>
  <style>
    body {
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: Arial, sans-serif;
      text-align: center;
      margin-top: 100px;
      color: white;
      overflow: hidden;
    }

    h1 {
      font-size: 2.5em;
    }

    button {
      padding: 12px 25px;
      font-size: 18px;
      border: none;
      border-radius: 25px;
      cursor: pointer;
      margin: 15px;
      transition: 0.3s;
    }

    .yes {
      background-color: #ff4d6d;
      color: white;
    }

    .no {
      background-color: white;
      color: #ff4d6d;
      position: absolute;
    }

    .yes:hover {
      transform: scale(1.1);
    }
  </style>
</head>
<body>

  <h1>¿Quieres ser mi San Valentín, mi niño? 💕</h1>

  <button class="yes" onclick="respuestaSi()">Sí 💖</button>
  <button class="no" onmouseover="moverBoton()">No 😢</button>

  <script>
    function respuestaSi() {
      document.body.innerHTML = "<h1>💘 No importa dónde estemos ni qué idioma hablemos, siempre encontraré la forma de decirte: Te amo, mi niño 💖</h1>";
    }

    function moverBoton() {
      const boton = document.querySelector('.no');
      boton.style.top = Math.random() * window.innerHeight + "px";
      boton.style.left = Math.random() * window.innerWidth + "px";
    }
  </script>

</body>
</html>
