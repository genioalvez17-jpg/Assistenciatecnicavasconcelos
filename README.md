[index.html](https://github.com/user-attachments/files/25242026/index.html)

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Vasconcelos Assistência Técnica</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
/* ================= RESET ================= */
* {
    box-sizing: border-box;
}

/* ================= FUNDO HI-TECH ================= */
body {
    margin: 0;
    font-family: 'Segoe UI', Arial, sans-serif;
    color: #e0e0e0;
    background:
        radial-gradient(circle at 20% 20%, #0d47a1 0%, transparent 40%),
        radial-gradient(circle at 80% 80%, #00bcd4 0%, transparent 45%),
        linear-gradient(135deg, #020617, #020b2d);
    background-attachment: fixed;
}

/* ================= HEADER ================= */
header {
    background: linear-gradient(135deg, rgba(13,71,161,0.9), rgba(0,188,212,0.7));
    backdrop-filter: blur(6px);
    color: white;
    padding: 70px 20px;
    text-align: center;
    border-bottom: 1px solid rgba(255,255,255,0.1);
}

header h1 {
    margin: 0;
    font-size: 2.8em;
    letter-spacing: 1px;
    text-shadow: 0 0 15px rgba(0,188,212,0.6);
}

header p {
    font-size: 1.2em;
    opacity: 0.9;
}

/* ================= NAV ================= */
nav {
    background: rgba(2,6,23,0.85);
    backdrop-filter: blur(8px);
    padding: 14px;
    text-align: center;
    border-bottom: 1px solid rgba(0,188,212,0.3);
}

nav a {
    color: #00e5ff;
    margin: 0 18px;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

nav a:hover {
    color: #ffffff;
    text-shadow: 0 0 10px #00e5ff;
}

/* ================= SECTIONS ================= */
section {
    max-width: 1150px;
    margin: auto;
    padding: 60px 20px;
}

h2 {
    color: #00e5ff;
    margin-bottom: 30px;
    text-shadow: 0 0 8px rgba(0,229,255,0.4);
}

/* ================= SERVIÇOS ================= */
.services {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 25px;
}

.card {
    background: rgba(255,255,255,0.08);
    backdrop-filter: blur(12px);
    padding: 28px;
    border-radius: 14px;
    border: 1px solid rgba(0,188,212,0.3);
    box-shadow: 0 0 25px rgba(0,188,212,0.15);
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-6px) scale(1.02);
    box-shadow: 0 0 35px rgba(0,188,212,0.4);
}

.card h3 {
    color: #00e5ff;
    margin-top: 0;
    margin-bottom: 12px;
}

.card ul {
    padding-left: 18px;
}

.card li {
    margin-bottom: 10px;
}

/* ================= SOBRE ================= */
.about {
    background: rgba(255,255,255,0.07);
    backdrop-filter: blur(10px);
    border-radius: 16px;
    padding: 35px;
    border: 1px solid rgba(0,188,212,0.25);
    box-shadow: 0 0 30px rgba(0,188,212,0.15);
}

/* ================= CONTATO ================= */
.contact {
    background: linear-gradient(135deg, rgba(0,188,212,0.15), rgba(13,71,161,0.2));
    border-radius: 18px;
    padding: 40px;
    text-align: center;
    box-shadow: 0 0 35px rgba(0,188,212,0.25);
    border: 1px solid rgba(0,188,212,0.4);
}

/* ================= WHATSAPP ================= */
.whatsapp {
    position: fixed;
    bottom: 22px;
    right: 22px;
    background: linear-gradient(135deg, #25d366, #00c853);
    color: white;
    padding: 16px 22px;
    border-radius: 50px;
    font-weight: bold;
    text-decoration: none;
    box-shadow: 0 0 20px rgba(37,211,102,0.7);
    transition: 0.3s;
}

.whatsapp:hover {
    transform: scale(1.1);
    box-shadow: 0 0 30px rgba(37,211,102,1);
}

/* ================= FOOTER ================= */
footer {
    background: rgba(2,6,23,0.95);
    color: #9e9e9e;
    text-align: center;
    padding: 18px;
    border-top: 1px solid rgba(0,188,212,0.2);
}

/* ================= RESPONSIVO ================= */
@media (max-width: 600px) {
    header h1 {
        font-size: 2.2em;
    }
}
</style>
</head>

<body>

<header>
    <h1>Vasconcelos Assistência Técnica</h1>
    <p>Especialistas em Informática, Eletrônica e Impressoras</p>
</header>

<nav>
    <a href="#servicos">Serviços</a>
    <a href="#sobre">Sobre</a>
    <a href="#contato">Contato</a>
</nav>

<section id="servicos">
    <h2>🛠️ Nossos Serviços</h2>

    <div class="services">
        <div class="card">
            <h3>Notebooks</h3>
            <ul>
                <li>Formatação e upgrades</li>
                <li>Troca de tela, teclado e bateria</li>
                <li><strong>Reparo em dobradiças</strong></li>
                <li>Limpeza interna</li>
                <li>Reparo em placa lógica</li>
            </ul>
        </div>

        <div class="card">
            <h3>Celulares</h3>
            <ul>
                <li>Troca de tela</li>
                <li>Conector de carga</li>
                <li>Troca de bateria</li>
                <li>Software</li>
            </ul>
        </div>

        <div class="card">
            <h3>Videogames</h3>
            <ul>
                <li>PS4, PS5, Xbox e Nintendo</li>
                <li>Limpeza interna</li>
                <li>Reparos eletrônicos</li>
            </ul>
        </div>

        <div class="card">
            <h3>Impressoras</h3>
            <ul>
                <li>Manutenção geral</li>
                <li><strong>Reset</strong></li>
                <li>Limpeza técnica</li>
                <li><strong>Reparo em placa</strong></li>
            </ul>
        </div>
    </div>
</section>

<section id="sobre">
    <h2>📌 Sobre</h2>
    <div class="about">
        <p>
            A <strong>Vasconcelos Assistência Técnica</strong> trabalha com tecnologia,
            precisão e soluções definitivas em eletrônica.
        </p>
        <p>Qualidade, segurança e garantia em cada serviço.</p>
    </div>
</section>

<section id="contato">
    <h2>📞 Contato</h2>
    <div class="contact">
        <p><strong>WhatsApp:</strong> (91) 98033-0081</p>
        <p><strong>Email:</strong> vasconcelosassistenciatec@gmail.com</p>
        <p><strong>Endereço:</strong> Rod. Arthur Bernardes N118 – Belém</p>
    </div>
</section>

<a class="whatsapp" href="https://wa.me/91980330081" target="_blank">
💬 WhatsApp
</a>

<footer>
    © 2026 Vasconcelos Assistência Técnica
</footer>

</body>
</html>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Vasconcelos Assistência Técnica</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
/* ================= RESET ================= */
* { box-sizing: border-box; }

/* ================= FUNDO ================= */
body {
    margin: 0;
    font-family: 'Segoe UI', Arial, sans-serif;
    color: #e0e0e0;
    background: #020617;
    overflow-x: hidden;
}

/* Canvas fundo animado */
#tech-bg {
    position: fixed;
    inset: 0;
    z-index: -1;
}

/* ================= SEU CSS (INALTERADO) ================= */
header {
    background: linear-gradient(135deg, rgba(13,71,161,0.9), rgba(0,188,212,0.7));
    color: white;
    padding: 70px 20px;
    text-align: center;
}

header h1 {
    margin: 0;
    font-size: 2.8em;
    text-shadow: 0 0 15px rgba(0,188,212,0.6);
}

nav {
    background: rgba(2,6,23,0.85);
    padding: 14px;
    text-align: center;
}

nav a {
    color: #00e5ff;
    margin: 0 18px;
    text-decoration: none;
    font-weight: bold;
}

section {
    max-width: 1150px;
    margin: auto;
    padding: 60px 20px;
}

h2 { color: #00e5ff; }

.services {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 25px;
}

.card {
    background: rgba(255,255,255,0.08);
    padding: 28px;
    border-radius: 14px;
    border: 1px solid rgba(0,188,212,0.3);
}

.contact {
    background: rgba(0,188,212,0.15);
    padding: 40px;
    border-radius: 18px;
    text-align: center;
}

.whatsapp {
    position: fixed;
    bottom: 22px;
    right: 22px;
    background: #25d366;
    color: white;
    padding: 16px 22px;
    border-radius: 50px;
    text-decoration: none;
}

footer {
    background: rgba(2,6,23,0.95);
    text-align: center;
    padding: 18px;
}
</style>
</head>

<body>

<!-- FUNDO HI-TECH -->
<canvas id="tech-bg"></canvas>



<a class="whatsapp" href="https://wa.me/91980330081" target="_blank">💬 WhatsApp</a>

<footer>© 2026 Vasconcelos Assistência Técnica</footer>

<script>
const canvas = document.getElementById("tech-bg");
const ctx = canvas.getContext("2d");

function resize() {
    canvas.width = innerWidth;
    canvas.height = innerHeight;
}
resize();
addEventListener("resize", resize);

// Trilhas da placa
const paths = [];
for (let i = 0; i < 160; i++) {
    paths.push({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        length: Math.random() * 100 + 40,
        speed: Math.random() * 0.8 + 0.3,
        dir: Math.random() > 0.5 ? "h" : "v",
        pulse: Math.random() * 100
    });
}

function animate() {
    ctx.fillStyle = "#020617";
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    paths.forEach(p => {
        ctx.strokeStyle = "rgba(0,229,255,0.25)";
        ctx.lineWidth = 2;

        ctx.beginPath();
        ctx.moveTo(p.x, p.y);
        if (p.dir === "h") {
            ctx.lineTo(p.x + p.length, p.y);
            p.x += p.speed;
            if (p.x > canvas.width) p.x = -p.length;
        } else {
            ctx.lineTo(p.x, p.y + p.length);
            p.y += p.speed;
            if (p.y > canvas.height) p.y = -p.length;
        }
        ctx.stroke();

        // Pulso de energia
        ctx.fillStyle = "#00e5ff";
        ctx.beginPath();
        ctx.arc(
            p.dir === "h" ? p.x + (p.pulse % p.length) : p.x,
            p.dir === "v" ? p.y + (p.pulse % p.length) : p.y,
            3,
            0,
            Math.PI * 2
        );
        ctx.fill();

        p.pulse += p.speed * 2;
    });

    requestAnimationFrame(animate);
}
animate();
</script>

</body>
</html>
