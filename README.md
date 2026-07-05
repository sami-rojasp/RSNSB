# RSNSB
pagina web de proyecto escolar para la prevención del ciberacoso 
DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RED SEGURA N.S.B - Tesis Informativa</title>
    <style>
        /* RESET BÁSICO */
        * { margin: 0; padding: 0; box-sizing: border-box; text-decoration: none; list-style: none; font-family: 'Helvetica', sans-serif; scroll-behavior: smooth;}
        body { background-color: #ffbbf4; color: #000000; line-height: 1.8;}
        .container { max-width: 1200px; margin: 0 auto; padding: 0 30px;}
        
        /* HEADER Y BANNER INICIAL */
        .header { background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('image_0.png') no-repeat center; background-size: cover; height: 90vh; display: flex; align-items: center; justify-content: center; text-align: center; color: rgb(255, 255, 255);}
        .menu { position: fixed; top: 0; width: 100%; padding: 25px 50px; display: flex; justify-content: space-between; align-items: center; background-color: oklch(25.698% 0.07316 272.596 / 0.9); z-index: 1000;}
        .logo { font-size: 28px; font-weight: bold; color: white; letter-spacing: 1px;}
        .navbar ul li { display: inline-block; margin-left: 30px;}
        .navbar ul li a { color: rgb(255, 255, 255); font-weight: bold; font-size: 16px; transition: 0.3s;}
        .navbar ul li a:hover { color: #18d1d1;}
        
        .header-content h1 { font-size: 65px; text-transform: uppercase; margin-bottom: 25px; letter-spacing: 2px;}
        .header-content p { font-size: 22px; margin-bottom: 40px; font-weight: 300; max-width: 800px; margin-left: auto; margin-right: auto;}
        
        /* SECCIONES GENERALES */
        .seccion { padding: 100px 0;}
        h2 { text-align: center; color: #152c42; margin-bottom: 60px; font-size: 45px; text-transform: uppercase; position: relative;}
        h2::after { content: ''; display: block; width: 80px; height: 4px; background: #9b2323; margin: 20px auto 0; border-radius: 2px;}
        h3 { color: #33347c; margin-bottom: 20px; font-size: 26px;}
        p { margin-bottom: 25px; font-size: 18px;}

        /* SECCIÓN QUIENES SOMOS */
        .quienes-somos { background-color: #ffffff; display: flex; align-items: center; justify-content: space-between; border-radius: 15px; box-shadow: 0 10px 30px rgba(0,0,0,0.05); overflow: hidden;}
        .quienes-somos-content { width: 55%; padding: 60px;}
        .quienes-somos-image { width: 45%; background: url('image_2.png') no-repeat center; background-size: cover; height: 100%;}
        .autores { background: #cfcaee; padding: 25px; border-radius: 10px; margin-top: 30px; border-left: 5px solid #73b3dd;}
        .autores p { margin-bottom: 10px; font-weight: bold; font-size: 17px; color: #070f18;}

        /* CUADRÍCULA DE TARJETAS (CARDS) */
        .card-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(350px, 1fr)); gap: 40px; margin-top: 50px;}
        .card { background: rgb(233, 230, 238); padding: 40px; border-radius: 15px; box-shadow: 0 10px 30px rgba(0,0,0,0.08); transition: 0.3s; border: 1px solid #eee;}
        .card:hover { transform: translateY(-10px); box-shadow: 0 15px 40px rgba(0,0,0,0.12);}
        .card img { width: 100%; border-radius: 10px; margin-bottom: 25px;}

        /* FOOTER */
        .footer { background: #0a223a; color: rgb(255, 255, 255); text-align: center; padding: 60px; margin-top: 80px;}
        .footer p { margin-bottom: 10px; font-size: 16px; opacity: 0.8;}

        /* RESPONSIVIDAD */
        @media (max-width: 991px) {
            .header-content h1 { font-size: 45px;}
            .quienes-somos { flex-direction: column-reverse;}
            .quienes-somos-content, .quienes-somos-image { width: 100%;}
            .quienes-somos-image { height: 400px;}
            .menu { flex-direction: column; padding: 20px;}
            .navbar ul { margin-top: 15px;}
            .navbar ul li { margin: 0 10px;}
        }
    </style>
</head>
<body>

    <!-- MENÚ DE NAVEGACIÓN -->
    <header class="header">
        <div class="menu">
            <a href="#" class="logo">U.E Colegio Nuestra Señora De Begoña</a>
            <nav class="navbar">
                <ul>
                    <li><a href="#inicio">Inicio</a></li>
                    <li><a href="#somos">Quiénes Somos</a></li>
                    <li><a href="#info">Investigación</a></li>
                    <li><a href="#protocolos">Protocolos</a></li>
                </ul>
            </nav>
        </div>
        
        <!-- BANNER INICIAL CON IMAGEN_0.PNG -->
        <div class="header-content" id="inicio">
            <h1>RED SEGURA N.S.B</h1>
            <p>Pagina Wed para la prevencion del Ciberacoso y la construcción de una Ciudadanía Digital Responsable en la Comunidad Educativa.</p>
        </div>
    </header>

    <!-- SECCIÓN QUIENES SOMOS CON IMAGEN_2.PNG -->
    <div class="container seccion" id="somos">
        <div class="quienes-somos">
            <div class="quienes-somos-content">
                <h2>Quiénes Somos</h2>
                <p>"RED SEGURA N.S.B" no es solo una página web; es el producto final de una rigurosa investigación de tesis desarrollada para abordar el fenómeno del ciberacoso dentro de nuestro entorno escolar.</p>
                <p>Nuestra misión es doble: por un lado, recopilar y sistematizar la información teórica y práctica necesaria para comprender el problema en profundidad; y por el otro, diseñar e implementar herramientas de acción que permitan a estudiantes, docentes y padres prevenir y gestionar situaciones críticas.</p>
                <div class="autores">
                    <p>Esta plataforma ha sido conceptualizada, investigada, diseñada y programada integralmente por:</p>
                    <p>Estudiantes de 5to año sección "A":</p>
                    <p>• Farías O., Samuel A.</p>
                    <p>• Palma G., Oriana R.</p>
                    <p>• Rojas P., Samantha L.C.</p>
                </div>
            </div>
            <div class="quienes-somos-image"></div>
        </div>
    </div>

    <!-- SECCIÓN DE INVESTIGACIÓN TEÓRICA -->
    <div class="container seccion" id="info">
        <h2>Área de Investigación Teórica</h2>
        <p style="text-align: center; max-width: 800px; margin-left: auto; margin-right: auto; margin-bottom: 60px;">Esta sección sistematiza los hallazgos de nuestro proyecto de investigación, proporcionando una base conceptual sólida para comprender el ciberacoso en la era digital.</p>
        
        <div class="card-grid">
            <div class="card">
                <h3>El Ciberacoso: Concepto y Contexto</h3>
                <p>El ciberacoso (o cyberbullying) se define como un comportamiento repetitivo y deliberado que tiene como objetivo intimidar, hostigar, humillar o difamar a una persona a través de medios digitales como redes sociales, plataformas de mensajería o juegos en línea.</p>
                <p>A diferencia del acoso tradicional, el ciberacoso posee características únicas: la anonimidad potencial del agresor, la viralidad instantánea y la imposibilidad de la víctima de "escapar", ya que el acoso puede ocurrir las 24 horas del día, los 7 días de la semana, en el espacio personal de la víctima.</p>
            </div>
            <div class="card">
                <h3>Consecuencias Psicosociales</h3>
                <p>Nuestra tesis profundiza en los efectos devastadores del ciberacoso. Las víctimas suelen experimentar altos niveles de ansiedad, depresión, estrés postraumático, disminución drástica de la autoestima, aislamiento social e ideación suicida en casos graves.</p>
                <p>A nivel académico, esto se traduce en una caída del rendimiento escolar, desmotivación, absentismo e incluso deserción. Las secuelas pueden persistir hasta la edad adulta si no se abordan adecuadamente.</p>
            </div>
            <div class="card">
                <h3>Prevención Integral</h3>
                <p>La tesis concluye que la solución requiere un enfoque educativo preventivo y sistémico:</p>
                <ul>
                    <li>• Educación en Ciudadanía Digital: Enseñar el respeto, la empatía y la etiqueta en la red.</li>
                    <li>• Configuración de Privacidad: Empoderar a los estudiantes para que controlen quién ve su información.</li>
                    <li>• Pensamiento Crítico: Fomentar la evaluación antes de publicar o compartir, entendiendo la "huella digital".</li>
                    <li>• Fomento de la Denuncia: Crear canales seguros y anónimos para reportar casos sin miedo a represalias.</li>
                </ul>
            </div>
        </div>
    </div>

    <!-- SECCIÓN DE PROTOCOLOS DE ACCIÓN -->
    <div class="container seccion" id="protocolos" style="background-color: white; border-radius: 15px; box-shadow: 0 10px 30px rgba(0,0,0,0.05);">
        <h2>Protocolos y Herramientas Prácticas</h2>
        <p style="text-align: center; max-width: 800px; margin-left: auto; margin-right: auto; margin-bottom: 60px;">Nuestra propuesta de intervención consiste en guías claras y sistematizadas para cada miembro de la comunidad educativa, diseñadas con el respaldo de nuestra investigación.</p>
        
        <div class="card-grid">
            <div class="card">
                <img src="image_3.png" alt="Protocolo Docentes">
                <h3>Protocolo para Docentes</h3>
                <p>Es vital que los educadores estén capacitados para detectar y gestionar el ciberacoso. Este protocolo incluye: la detección de señales de alerta, el manejo de la primera escucha con confidencialidad, el resguardo de evidencias digitales, y la activación de las rutas de denuncia institucional.</p>
                <p>El enfoque no debe ser punitivo, sino restaurativo, trabajando tanto con la víctima como con el agresor y los espectadores.</p>
            </div>
            <div class="card">
                <img src="image_1.png" alt="Protocolo Estudiantes">
                <h3>Protocolo para Estudiantes</h3>
                <p>Esta guía empodera a los estudiantes con una ruta clara: No responder a la agresión, Recopilar pruebas (capturas de pantalla), Bloquear al agresor, Reportar en la plataforma y, lo más importante, Hablar con un adulto de confianza inmediatamente.</p>
                <p>También se enfoca en el rol de los espectadores, enseñándoles a no ser cómplices, a no difundir y a brindar apoyo a la víctima.</p>
            </div>
            <div class="card">
                <img src="image_4.png" alt="Guías Informativas">
                <h3>Guías y Recursos Descargables</h3>
                <p>Ofrecemos acceso directo a nuestros recursos de tesis sintetizados. Estas guías en formato PDF están diseñadas para ser material de apoyo rápido y efectivo para estudiantes, docentes y padres.</p>
                <a href="#" class="btn" style="display: block; text-align: center; padding: 15px 25px; background-color: #417394; color: white; border-radius: 5px; margin-top: 20px; font-weight: bold;">Descargar Guía Estudiantil (PDF)</a>
                <a href="#" class="btn" style="display: block; text-align: center; padding: 15px 25px; background-color: #417394; color: white; border-radius: 5px; margin-top: 15px; font-weight: bold;">Descargar Guía para Docentes (PDF)</a>
            </div>
        </div>
    </div>

    <!-- FOOTER -->
    <footer class="footer">
        <div class="container">
            <p>RED SEGURA N.S.B - Plataforma Digital Educativa</p>
            <p>Proyecto Socio-Productivo </p>
            <p>&copy; 2026 Comunidad Educativa</p>
        </div>
