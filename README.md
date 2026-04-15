<!-- ================= HTML ================= -->
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Servicios Diseño Web</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

<header>
  <h1>Paquetes de Diseño Web</h1>
  <p>Soluciones simples para ayudarte a conseguir clientes online</p>
</header>

<section>
  <div class="card">
    <h2>🟢 Pack Básico — Presencia Online</h2>
    <p class="price">💰 50€ – 150€</p>

    <h3>Incluye:</h3>
    <ul>
      <li>1 página (landing page)</li>
      <li>Diseño moderno y responsive</li>
      <li>Sección de servicios</li>
      <li>Botón de WhatsApp</li>
      <li>Formulario de contacto</li>
      <li>Entrega en 3–5 días</li>
    </ul>

    <h3>Ideal para:</h3>
    <ul>
      <li>Negocios pequeños</li>
      <li>Personas sin web</li>
    </ul>

    <button class="btn" onclick="contactar()">Solicitar este servicio</button>
  </div>
</section>

<footer>
  <p>© 2026 - Servicios de Diseño Web</p>
</footer>

<script src="script.js"></script>
</body>
</html>


<!-- ================= CSS (styles.css) ================= -->
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #f5f7fa;
  color: #222;
}

header {
  background: #0f172a;
  color: white;
  padding: 60px 20px;
  text-align: center;
}

header h1 {
  font-size: 2.5rem;
}

section {
  max-width: 900px;
  margin: 40px auto;
  padding: 20px;
}

.card {
  background: white;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 5px 20px rgba(0,0,0,0.08);
}

h2 {
  color: #16a34a;
}

ul {
  margin-top: 10px;
  padding-left: 20px;
}

.price {
  font-size: 1.3rem;
  font-weight: bold;
  margin: 10px 0;
}

.btn {
  display: inline-block;
  margin-top: 20px;
  padding: 12px 20px;
  background: #16a34a;
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: bold;
  cursor: pointer;
}

footer {
  text-align: center;
  padding: 30px;
  background: #0f172a;
  color: white;
  margin-top: 40px;
}


<!-- ================= JAVASCRIPT (script.js) ================= -->
function contactar() {
  window.location.href = "mailto:joselitom.d.10@gmail.com?subject=Solicitud%20de%20servicio%20web&body=Hola,%20me%20interesa%20tu%20Pack%20Básico.%20Me%20gustaría%20más%20información.";
}
