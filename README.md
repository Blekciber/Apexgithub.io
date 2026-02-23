<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Apex Studios | Official Site</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Rajdhani:wght@400;500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --primary: #ff6a00; 
            --dark: #050505;
            --gray-card: #111111;
            --text-white: #ffffff;
            --font-cyber: 'Orbitron', sans-serif;
            --font-main: 'Rajdhani', sans-serif;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; scroll-behavior: smooth; }

        body {
            background-color: var(--dark);
            color: var(--text-white);
            font-family: var(--font-main);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* --- HEADER Y BOTÓN HAMBURGUESA --- */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 18px 25px;
            background: rgba(0, 0, 0, 0.98);
            border-bottom: 2px solid var(--primary);
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 4000;
        }

        .logo { font-family: var(--font-cyber); font-size: 1.2rem; font-weight: 700; }
        .logo span { color: var(--primary); text-shadow: 0 0 10px var(--primary); }

        .hamburger {
            display: flex;
            flex-direction: column;
            justify-content: space-around;
            width: 30px;
            height: 25px;
            cursor: pointer;
            z-index: 5000;
        }

        .hamburger span {
            width: 100%;
            height: 3px;
            background: var(--primary);
            border-radius: 10px;
            transition: all 0.3s linear;
            position: relative;
            transform-origin: 1px;
        }

        .hamburger.open span:nth-child(1) { transform: rotate(45deg); }
        .hamburger.open span:nth-child(2) { opacity: 0; transform: translateX(20px); }
        .hamburger.open span:nth-child(3) { transform: rotate(-45deg); }

        /* --- MENÚ DESPLEGABLE --- */
        nav {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            background: rgba(5, 5, 5, 0.96);
            backdrop-filter: blur(10px);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            gap: 40px;
            transform: translateY(-100%);
            transition: transform 0.5s cubic-bezier(0.77, 0.2, 0.05, 1.0);
            z-index: 3500;
        }

        nav.active { transform: translateY(0); }

        nav a {
            text-decoration: none;
            color: white;
            font-family: var(--font-cyber);
            font-size: 1.8rem;
            text-transform: uppercase;
            letter-spacing: 3px;
            transition: 0.3s;
        }

        nav a:hover { color: var(--primary); text-shadow: 0 0 15px var(--primary); }

        /* --- SECCIONES --- */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            background: radial-gradient(circle at center, #1a1a1a 0%, #050505 100%);
        }

        .hero h1 { font-family: var(--font-cyber); font-size: 2.8rem; margin-bottom: 10px; }
        .hero h1 span { color: var(--primary); }

        .about { padding: 80px 25px; background: #080808; border-bottom: 1px solid #111; }
        .about h2 { font-family: var(--font-cyber); color: var(--primary); margin-bottom: 20px; }
        .about-box { background: var(--gray-card); padding: 25px; border-radius: 10px; border: 1px solid #222; }
        .highlight { color: var(--primary); font-weight: bold; }

        .container { padding: 80px 20px; }
        .section-title { font-family: var(--font-cyber); text-align: center; margin-bottom: 40px; color: var(--primary); }

        .card { background: var(--gray-card); padding: 25px; border-radius: 12px; margin-bottom: 30px; border: 1px solid #222; }
        .badge { display: inline-block; padding: 4px 12px; font-size: 0.7rem; font-weight: bold; font-family: var(--font-cyber); border-radius: 4px; margin-bottom: 15px; }
        .badge-exclusive { background: #ff0000; color: white; }
        .badge-dev { background: #444; color: white; }
        .badge-apk { background: #24d164; color: black; }

        .status-info { margin-top: 15px; padding: 12px; background: rgba(255, 106, 0, 0.05); border-left: 3px solid var(--primary); font-size: 0.9rem; }

        footer { padding: 50px 20px; text-align: center; background: #000; border-top: 1px solid #111; }
        footer p { font-size: 0.8rem; color: #444; }
    </style>
</head>
<body>

    <header>
        <div class="logo">APEX <span>STUDIOS</span></div>
        <div class="hamburger" id="hamburger">
            <span></span>
            <span></span>
            <span></span>
        </div>
    </header>

    <nav id="mobile-menu">
        <a href="#inicio" onclick="closeMenu()">Inicio</a>
        <a href="#estudio" onclick="closeMenu()">El Estudio</a>
        <a href="#creaciones" onclick="closeMenu()">Creaciones</a>
    </nav>

    <section id="inicio" class="hero">
        <p style="color: var(--primary); letter-spacing: 4px; font-weight: bold;">SITIO OFICIAL</p>
        <h1>APEX <span>STUDIOS</span></h1>
        <p>Expertos en la creación de videojuegos y apps en toda plataforma (Móvil/PC).</p>
    </section>

    <section id="estudio" class="about">
        <h2>NUESTRA HISTORIA</h2>
        <div class="about-box">
            <p>Apex Studios nació en el año <span class="highlight">2023</span> como un estudio dedicado a la innovación tecnológica y el desarrollo creativo de alto nivel.</p>
            <p>Somos un equipo enfocado en romper las barreras digitales, desarrollando proyectos que van desde el entretenimiento inmersivo hasta herramientas de seguridad y sistemas inteligentes.</p>
            <p>Con una mentalidad <span class="highlight">multiplataforma (Móvil/PC)</span>, nuestro objetivo es llevar cada una de nuestras creaciones a la cima del mercado global, garantizando calidad y originalidad en cada línea de código.</p>
        </div>
    </section>

    <section id="creaciones" class="container">
        <h2 class="section-title">Proyectos Destacados</h2>
        
        <div class="card">
            <span class="badge badge-exclusive">Exclusivo Struckd</span>
            <h3>Plastic Nightmares</h3>
            <p>Un videojuego de <span class="highlight">terror, puzzles y acción</span> en desarrollo para Mobile y PC. Actualmente disponible solo para la comunidad de Struckd.</p>
            <div class="status-info">
                <strong>PRÓXIMAMENTE:</strong> Lanzamiento general en Roblox, Play Store y Steam.
            </div>
        </div>

        <div class="card">
            <span class="badge badge-apk">Exclusivo APKPure</span>
            <h3 style="color: #24d164;">GhostCat Labs</h3>
            <p>Aplicación profesional de <span class="highlight">ciberseguridad</span> diseñada para la protección digital avanzada de los usuarios.</p>
            <div class="status-info">
                <strong>DISTRIBUCIÓN:</strong> Disponible exclusivamente en la plataforma APKPure.
            </div>
        </div>

        <div class="card">
            <span class="badge badge-dev">Proyecto IA</span>
            <h3 style="color: #00f2ff;">Apex AI (En Desarrollo)</h3>
            <p>Tecnología revolucionaria: Inteligencia Artificial diseñada para funcionar <span class="highlight">sin necesidad de internet</span> (Offline).</p>
        </div>
    </section>

    <footer>
        <p>APEX STUDIOS &copy; 2026 | Fundado en 2023</p>
        <p style="margin-top: 10px;">Colaboradores Oficiales: Struckd Studio & Roblox Studio</p>
    </footer>

    <script>
        const hamburger = document.getElementById('hamburger');
        const menu = document.getElementById('mobile-menu');

        hamburger.addEventListener('click', () => {
            hamburger.classList.toggle('open');
            menu.classList.toggle('active');
            document.body.style.overflow = menu.classList.contains('active') ? 'hidden' : 'auto';
        });

        function closeMenu() {
            hamburger.classList.remove('open');
            menu.classList.remove('active');
            document.body.style.overflow = 'auto';
        }
    </script>
</body>
</html>
