<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para Mi Amor ✨ | Ella es Mi Todo</title>
    <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>💖</text></svg>">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #0a0a2a 0%, #1a1a40 100%);
            color: white;
            font-family: 'Arial', sans-serif;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Pantalla de carga */
        .loading {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #0a0a2a;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            transition: opacity 1s;
        }

        .loading.hidden {
            opacity: 0;
            pointer-events: none;
        }

        .spinner {
            width: 60px;
            height: 60px;
            border: 5px solid rgba(255, 107, 157, 0.3);
            border-top-color: #ff6b9d;
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-bottom: 20px;
        }

        /* Estrellas */
        #stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .star {
            position: absolute;
            background: white;
            border-radius: 50%;
            animation: twinkle linear infinite;
        }

        /* Contenido principal */
        .container {
            position: relative;
            z-index: 2;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        /* Header */
        .header {
            text-align: center;
            margin-bottom: 40px;
            padding: 20px;
            animation: fadeIn 2s ease-out;
        }

        .main-title {
            font-size: clamp(2.5rem, 5vw, 4rem);
            background: linear-gradient(45deg, #ff6b9d, #ffd166, #06d6a0);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 20px;
            text-shadow: 0 0 30px rgba(255, 107, 157, 0.3);
        }

        .subtitle {
            font-size: 1.2rem;
            opacity: 0.8;
            margin-bottom: 30px;
        }

        /* Reproductor de música */
        .music-player {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 20px;
            margin: 20px auto;
            max-width: 500px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        .song-info {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 20px;
        }

        .album-art {
            width: 80px;
            height: 80px;
            border-radius: 10px;
            background: linear-gradient(45deg, #ff6b9d, #ff8e6b);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 30px;
        }

        .song-details h3 {
            color: #ffd166;
            margin-bottom: 5px;
        }

        .controls {
            display: flex;
            align-items: center;
            gap: 15px;
            justify-content: center;
        }

        .control-btn {
            background: #ff6b9d;
            border: none;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            color: white;
            font-size: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .control-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 0 20px #ff6b9d;
        }

        .volume-slider {
            width: 100px;
            -webkit-appearance: none;
            height: 5px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 5px;
            outline: none;
        }

        .volume-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: #ff6b9d;
            cursor: pointer;
        }

        /* Mensaje de amor */
        .love-letter {
            background: linear-gradient(135deg, 
                rgba(255, 107, 157, 0.1) 0%, 
                rgba(255, 209, 102, 0.1) 100%);
            backdrop-filter: blur(15px);
            border-radius: 25px;
            padding: 40px;
            margin: 30px 0;
            border: 1px solid rgba(255, 255, 255, 0.2);
            animation: fadeInUp 2s ease-out;
            position: relative;
            overflow: hidden;
        }

        .love-letter::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, 
                transparent, #ff6b9d, #ffd166, #06d6a0, transparent);
        }

        .message-content {
            font-size: 1.2rem;
            line-height: 1.8;
            margin-bottom: 30px;
        }

        .message-content p {
            margin-bottom: 20px;
            opacity: 0.9;
        }

        .highlight {
            color: #ffd166;
            font-weight: bold;
        }

        .signature {
            text-align: right;
            font-style: italic;
            font-size: 1.3rem;
            color: #ff6b9d;
            margin-top: 30px;
            padding-top: 20px;
            border-top: 2px solid rgba(255, 107, 157, 0.3);
        }

        /* Letra de la canción */
        .lyrics-container {
            background: rgba(0, 0, 0, 0.3);
            border-radius: 20px;
            padding: 25px;
            margin: 30px 0;
            border-left: 5px solid #ff6b9d;
        }

        .lyrics-title {
            color: #ffd166;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .lyrics-line {
            margin: 15px 0;
            padding: 10px;
            border-radius: 10px;
            transition: all 0.3s ease;
            opacity: 0.7;
        }

        .lyrics-line.active {
            background: rgba(255, 107, 157, 0.2);
            opacity: 1;
            transform: translateX(10px);
            border-left: 3px solid #ff6b9d;
        }

        /* Galería */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 20px;
            margin: 40px 0;
        }

        .memory-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 20px;
            text-align: center;
            transition: all 0.3s ease;
            cursor: pointer;
            border: 1px solid transparent;
        }

        .memory-card:hover {
            transform: translateY(-10px);
            background: rgba(255, 107, 157, 0.1);
            border-color: #ff6b9d;
        }

        .memory-icon {
            font-size: 40px;
            margin-bottom: 15px;
        }

        /* Botones interactivos */
        .interactive-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            justify-content: center;
            margin: 40px 0;
        }

        .magic-btn {
            background: linear-gradient(45deg, #ff6b9d, #ff8e6b);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 50px;
            cursor: pointer;
            font-size: 1.1rem;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 10px;
            box-shadow: 0 5px 15px rgba(255, 107, 157, 0.3);
        }

        .magic-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(255, 107, 157, 0.5);
        }

        /* Corazones animados */
        .heart {
            position: absolute;
            pointer-events: none;
            font-size: 20px;
            opacity: 0;
            z-index: 5;
            animation: heartFloat linear forwards;
        }

        /* Footer */
        .footer {
            text-align: center;
            margin-top: 50px;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            opacity: 0.7;
            font-size: 0.9rem;
        }

        /* Animaciones */
        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes fadeInUp {
            from { 
                opacity: 0;
                transform: translateY(30px);
            }
            to { 
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.2; }
            50% { opacity: 1; }
        }

        @keyframes heartFloat {
            0% {
                transform: translateY(100vh) rotate(0deg) scale(0.5);
                opacity: 0;
            }
            10% {
                opacity: 1;
            }
            90% {
                opacity: 1;
            }
            100% {
                transform: translateY(-100px) rotate(360deg) scale(1);
                opacity: 0;
            }
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .container {
                padding: 15px;
            }
            
            .love-letter {
                padding: 25px;
            }
            
            .message-content {
                font-size: 1.1rem;
            }
            
            .main-title {
                font-size: 2.5rem;
            }
            
            .interactive-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .magic-btn {
                width: 100%;
                max-width: 300px;
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <!-- Pantalla de carga -->
    <div class="loading" id="loading">
        <div class="spinner"></div>
        <div style="margin-top: 20px; text-align: center;">
            <div style="color: #ff6b9d; font-size: 1.2rem; margin-bottom: 10px;">
                Cargando tu sorpresa de amor... 💖
            </div>
            <div style="opacity: 0.7; font-size: 0.9rem;">
                Preparando estrellas, música y magia para ti
            </div>
        </div>
    </div>

    <!-- Estrellas de fondo -->
    <div id="stars"></div>

    <!-- Contenido principal -->
    <div class="container">
        <!-- Header -->
        <header class="header">
            <h1 class="main-title">💖 Para el Amor de Mi Vida 💖</h1>
            <div class="subtitle">
                "Ella es mi todo" - Kaleth Morales
            </div>
        </header>

        <!-- Reproductor de música -->
        <div class="music-player">
            <div class="song-info">
                <div class="album-art">🎵</div>
                <div class="song-details">
                    <h3>Ella es mi todo</h3>
                    <div>Kaleth Morales</div>
                    <div style="opacity: 0.7; font-size: 0.9rem;">Tu canción, nuestro amor</div>
                </div>
            </div>
            <div class="controls">
                <button class="control-btn" id="prevBtn">⏮</button>
                <button class="control-btn" id="playBtn">▶️</button>
                <button class="control-btn" id="nextBtn">⏭</button>
                <input type="range" min="0" max="100" value="70" class="volume-slider" id="volumeSlider">
                <div style="font-size: 0.9rem; opacity: 0.8;">Volumen</div>
            </div>
        </div>

        <!-- Carta de amor -->
        <div class="love-letter">
            <div class="message-content" id="loveMessage">
                <p>Mi amor, mi vida, mi todo...</p>
                
                <p>Cada vez que escucho <span class="highlight">"Ella es mi todo"</span> de Kaleth Morales, 
                pienso en ti. Como dice la canción, <span class="highlight">tú eres mi razón de ser</span>, 
                la luz que ilumina mi camino, la dueña absoluta de mi corazón.</p>
                
                <p>Recuerdo cuando te conocí, y cómo desde ese momento supe que mi vida 
                cambiaría para siempre. Eres esa <span class="highlight">mujer única</span> que cantaba Kaleth, 
                la que llena cada espacio de mi ser, la que da sentido a mis días.</p>
                
                <p><span class="highlight">"Sin ti no soy nada"</span> dice la canción, y es tan cierto... 
                Porque contigo descubrí lo que es amar de verdad, lo que es sentir que 
                alguien es tu complemento perfecto, tu media naranja, tu alma gemela.</p>
                
                <p>Prometo amarte como se merece el amor más puro, cuidarte como al tesoro 
                más valioso, y estar a tu lado en cada momento, <span class="highlight">hasta que la vida nos separe</span>.</p>
                
                <p>Eres mi inspiración, mi fortaleza, mi paz. Eres... <span class="highlight">mi todo</span>.</p>
            </div>
            
            <div class="signature">
                Con todo el amor de mi corazón,<br>
                <span style="font-size: 1.5rem; color: #ffd166;">Para siempre tuyo</span>
            </div>
        </div>

        <!-- Letra de la canción -->
        <div class="lyrics-container">
            <h3 class="lyrics-title">🎶 Letra que habla de nuestro amor:</h3>
            <div id="lyrics">
                <div class="lyrics-line" data-time="5">Ella es mi todo, mi vida entera</div>
                <div class="lyrics-line" data-time="10">La dueña de este corazón</div>
                <div class="lyrics-line" data-time="15">Sin ella no soy nada en esta vida</div>
                <div class="lyrics-line" data-time="20">Con ella soy el dueño de la creación</div>
                <div class="lyrics-line" data-time="25">Ella es mi aire, mi amanecer</div>
                <div class="lyrics-line" data-time="30">La luz que alumbra mi camino</div>
                <div class="lyrics-line" data-time="35">Sin ella no soy nada en esta vida</div>
                <div class="lyrics-line" data-time="40">Con ella hasta la muerte yo me arrimo</div>
            </div>
        </div>

        <!-- Galería de recuerdos -->
        <div class="gallery">
            <div class="memory-card" onclick="createHearts(10)">
                <div class="memory-icon">🌟</div>
                <h4>Nuestra Estrella</h4>
                <p>Eres la estrella que guía mi camino</p>
            </div>
            <div class="memory-card" onclick="showSpecialMessage()">
                <div class="memory-icon">💝</div>
                <h4>Corazón Eterno</h4>
                <p>Mi corazón late solo por ti</p>
            </div>
            <div class="memory-card" onclick="createStarRain()">
                <div class="memory-icon">✨</div>
                <h4>Magia de Amor</h4>
                <p>Cada momento contigo es mágico</p>
            </div>
            <div class="memory-card" onclick="playLoveSound()">
                <div class="memory-icon">🎵</div>
                <h4>Nuestra Canción</h4>
                <p>Esta melodía es nuestro himno</p>
            </div>
        </div>

        <!-- Botones interactivos -->
        <div class="interactive-buttons">
            <button class="magic-btn" onclick="createHearts(30)">
                ❤️ Lluvia de Corazones
            </button>
            <button class="magic-btn" onclick="createStarRain()">
                ✨ Lluvia de Estrellas
            </button>
            <button class="magic-btn" onclick="showSecretMessage()">
                💌 Mensaje Secreto
            </button>
            <button class="magic-btn" onclick="toggleFullscreen()">
                ⛶ Pantalla Completa
            </button>
        </div>

        <!-- Footer -->
        <div class="footer">
            <p>Hecho con 💖 para el amor de mi vida</p>
            <p>Cada estrella representa un motivo por el que te amo</p>
            <p style="margin-top: 10px; font-size: 0.8rem; opacity: 0.5;">
                Esta página contiene 1000 estrellas y todo mi amor para ti
            </p>
        </div>
    </div>

    <!-- Audio -->
    <audio id="loveSong" loop>
        <!-- Usamos un enlace directo a la canción de Kaleth Morales -->
        <source src="https://audio.jukehost.co.uk/6aR4D0jPFU5g7Lc7hVCFC9ThW3LVtKKr" type="audio/mpeg">
        <source src="https://cdn.pixabay.com/download/audio/2022/02/22/audio_ec4cfa2f98.mp3" type="audio/mpeg">
        Tu navegador no soporta el elemento de audio.
    </audio>

    <script>
        // ================= INICIALIZACIÓN =================
        document.addEventListener('DOMContentLoaded', function() {
            // Ocultar pantalla de carga
            setTimeout(() => {
                document.getElementById('loading').classList.add('hidden');
                // Iniciar efectos después de cargar
                setTimeout(initPage, 500);
            }, 2000);
        });

        function initPage() {
            createStars();
            initMusicPlayer();
            initLyrics();
            
            // Efecto de bienvenida
            setTimeout(() => {
                createHearts(15);
                showNotification('💖 Bienvenida a tu página de amor 💖');
            }, 1000);
        }

        // ================= ESTRELLAS =================
        function createStars() {
            const starsContainer = document.getElementById('stars');
            const starCount = 1000;
            
            for (let i = 0; i < starCount; i++) {
                const star = document.createElement('div');
                star.classList.add('star');
                
                const size = Math.random() * 3 + 1;
                const x = Math.random() * 100;
                const y = Math.random() * 100;
                const duration = Math.random() * 3 + 2;
                const delay = Math.random() * 5;
                
                star.style.width = `${size}px`;
                star.style.height = `${size}px`;
                star.style.left = `${x}%`;
                star.style.top = `${y}%`;
                star.style.animationDuration = `${duration}s`;
                star.style.animationDelay = `${delay}s`;
                
                // Colores aleatorios para algunas estrellas
                if (Math.random() > 0.7) {
                    const colors = ['#ff6b9d', '#ffd166', '#06d6a0', '#118ab2'];
                    star.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
       
