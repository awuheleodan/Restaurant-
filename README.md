<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Leo Dan | Intercontinental Chef</title>
    
    <!-- Google Fonts for Typography (Inspired by the references) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,600;1,400&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">

    <style>
        /* --- CSS VARIABLES & RESET --- */
        :root {
            --bg-color: #0f0f0f;
            --text-main: #e0e0e0;
            --text-muted: #888888;
            --accent-gold: #c5a059;
            --accent-green: #2e5c3e;
            --font-display: 'Cormorant Garamond', serif;
            --font-body: 'Montserrat', sans-serif;
            --spacing-section: 120px;
            --container-width: 1200px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: var(--font-body);
            line-height: 1.6;
            overflow-x: hidden;
        }

        a {
            text-decoration: none;
            color: inherit;
            transition: color 0.3s ease;
        }

        ul {
            list-style: none;
        }

        img {
            max-width: 100%;
            display: block;
            object-fit: cover;
        }

        /* --- TYPOGRAPHY --- */
        h1, h2, h3, h4 {
            font-family: var(--font-display);
            font-weight: 400;
            letter-spacing: 0.02em;
        }

        .section-title {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            color: var(--accent-gold);
        }

        .section-subtitle {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 0.2em;
            color: var(--text-muted);
            margin-bottom: 1rem;
            display: block;
        }

        /* --- NAVIGATION --- */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 2rem 4rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: linear-gradient(to bottom, rgba(15,15,15,0.9), transparent);
            transition: background 0.3s;
        }

        nav.scrolled {
            background: rgba(15,15,15,0.95);
            padding: 1.5rem 4rem;
            border-bottom: 1px solid rgba(255,255,255,0.05);
        }

        .logo {
            font-family: var(--font-display);
            font-size: 1.8rem;
            font-weight: 600;
            letter-spacing: 0.05em;
        }

        .nav-links {
            display: flex;
            gap: 3rem;
        }

        .nav-links a {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 1px;
            bottom: -5px;
            left: 0;
            background-color: var(--accent-gold);
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* --- HERO SECTION --- */
        header {
            height: 100vh;
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            /* Using the Roast Goose image for the hero background - striking colors */
            background-image: url('https://z-cdn-media.chatglm.cn/files/4cfde5ae-ad10-42c3-a95e-430c930e6b95.jpg?auth_key=1870572755-a62d55f81e834679aeb58642eaa2cd05-0-e5bb232de19c996fcbc4d7e138f8c744');
            background-size: cover;
            background-position: center;
            opacity: 0.4;
            transform: scale(1.1);
            animation: slowZoom 20s infinite alternate;
        }

        @keyframes slowZoom {
            from { transform: scale(1.1); }
            to { transform: scale(1.2); }
        }

        .hero-content {
            position: relative;
            z-index: 2;
            text-align: center;
            padding: 0 20px;
        }

        .hero-content h1 {
            font-size: 5rem;
            line-height: 1.1;
            margin-bottom: 1.5rem;
        }

        .hero-content p {
            font-size: 1.2rem;
            max-width: 600px;
            margin: 0 auto 2rem auto;
            color: var(--text-main);
            font-weight: 300;
        }

        .scroll-indicator {
            position: absolute;
            bottom: 40px;
            left: 50%;
            transform: translateX(-50%);
            animation: bounce 2s infinite;
            opacity: 0.7;
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {transform: translateX(-50%) translateY(0);}
            40% {transform: translateX(-50%) translateY(-10px);}
            60% {transform: translateX(-50%) translateY(-5px);}
        }

        /* --- LAYOUT UTILITIES --- */
        .container {
            max-width: var(--container-width);
            margin: 0 auto;
            padding: 0 2rem;
        }

        section {
            padding: var(--spacing-section) 0;
        }

        /* --- ABOUT SECTION --- */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .about-image {
            position: relative;
        }

        .about-image img {
            width: 100%;
            height: auto;
            border-radius: 2px;
            filter: grayscale(20%);
            transition: filter 0.5s;
        }

        .about-image:hover img {
            filter: grayscale(0%);
        }

        .about-image::after {
            content: '';
            position: absolute;
            top: 20px;
            left: 20px;
            width: 100%;
            height: 100%;
            border: 1px solid var(--accent-gold);
            z-index: -1;
        }

        .about-text p {
            margin-bottom: 1.5rem;
            color: var(--text-muted);
            font-size: 1.05rem;
        }

        .signature {
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
            font-size: 2rem;
            color: var(--accent-gold);
            margin-top: 1rem;
        }

        /* --- CUISINE SPECIALIZATION --- */
        .cuisine-banner {
            background-color: #141414;
            padding: 4rem 0;
            text-align: center;
            border-top: 1px solid #222;
            border-bottom: 1px solid #222;
        }

        .cuisine-list {
            display: flex;
            justify-content: center;
            gap: 4rem;
            flex-wrap: wrap;
            margin-top: 2rem;
        }

        .cuisine-item h3 {
            font-size: 2rem;
            color: var(--text-main);
            margin-bottom: 0.5rem;
        }

        .cuisine-item span {
            color: var(--accent-green);
            text-transform: uppercase;
            font-size: 0.8rem;
            letter-spacing: 0.15em;
        }

        /* --- PORTFOLIO / GALLERY --- */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .gallery-item {
            position: relative;
            overflow: hidden;
            aspect-ratio: 4/3;
            cursor: pointer;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            transition: transform 0.7s ease;
        }

        .gallery-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.6);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            opacity: 0;
            transition: opacity 0.4s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        }

        .gallery-title {
            font-family: var(--font-display);
            font-size: 1.8rem;
            transform: translateY(20px);
            transition: transform 0.4s ease;
        }

        .gallery-item:hover .gallery-title {
            transform: translateY(0);
        }

        /* --- CONTACT SECTION --- */
        .contact-section {
            text-align: center;
            background: linear-gradient(to top, #1a1a1a, var(--bg-color));
        }

        .contact-card {
            border: 1px solid #333;
            padding: 3rem;
            display: inline-block;
            margin-top: 2rem;
            transition: border-color 0.3s;
        }

        .contact-card:hover {
            border-color: var(--accent-gold);
        }

        .contact-method {
            margin: 2rem 0;
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .btn {
            display: inline-block;
            padding: 1rem 2.5rem;
            background-color: transparent;
            border: 1px solid var(--text-main);
            color: var(--text-main);
            text-transform: uppercase;
            letter-spacing: 0.1em;
            font-size: 0.8rem;
            transition: all 0.3s ease;
            margin-top: 1rem;
        }

        .btn:hover {
            background-color: var(--accent-gold);
            border-color: var(--accent-gold);
            color: #000;
        }

        .btn-whatsapp {
            background-color: #25D366;
            border-color: #25D366;
            color: white;
        }

        .btn-whatsapp:hover {
            background-color: #1ebc57;
            border-color: #1ebc57;
            color: white;
        }

        /* --- FOOTER --- */
        footer {
            padding: 3rem 0;
            text-align: center;
            border-top: 1px solid #222;
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        /* --- ANIMATIONS & UTILS --- */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.8s ease-out, transform 0.8s ease-out;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* --- RESPONSIVE --- */
        @media (max-width: 768px) {
            .hero-content h1 { font-size: 3rem; }
            .nav-links { display: none; } /* Simplified mobile handling */
            .about-grid { grid-template-columns: 1fr; }
            .section-title { font-size: 2.5rem; }
            nav { justify-content: center; }
        }
    </style>
</head>
<body>

    <!-- NAVIGATION -->
    <nav id="navbar">
        <div class="logo">LEO DAN</div>
        <div class="nav-links">
            <a href="#about">About</a>
            <a href="#cuisine">Specialization</a>
            <a href="#portfolio">Portfolio</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>

    <!-- HERO SECTION -->
    <header>
        <div class="hero-bg"></div>
        <div class="hero-content fade-in">
            <span class="section-subtitle">Intercontinental Chef</span>
            <h1>Artistry of <br> Asian Cuisine</h1>
            <p>Experience the authentic flavors of China and Singapore, crafted with passion and precision.</p>
            <a href="#portfolio" class="btn">View My Creations</a>
        </div>
        <div class="scroll-indicator">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2">
                <path d="M7 13l5 5 5-5M7 6l5 5 5-5"/>
            </svg>
        </div>
    </header>

    <!-- ABOUT SECTION -->
    <section id="about">
        <div class="container">
            <div class="about-grid">
                <div class="about-image fade-in">
                    <!-- Using the selfie image as the Chef's Portrait placeholder -->
                    <img src="https://z-cdn-media.chatglm.cn/files/eff398b5-f312-4cc6-b176-643b859e3212.jpg?auth_key=1870572755-3dfda83bdf5242dc974a9e1937632e73-0-99fa57e7e01166f7800ad8e6a2b2ef1a" alt="Chef Leo Dan Portrait">
                </div>
                <div class="about-text fade-in">
                    <span class="section-subtitle">The Chef</span>
                    <h2 class="section-title">Leo Dan</h2>
                    <p>Cooking is more than just sustenance; it is a language that transcends borders. As an Intercontinental Chef, I have dedicated my career to bridging culinary traditions.</p>
                    <p>My journey has taken me across continents, but my heart lies in the intricate balance of flavors found in Asian kitchens. I specialize in the vibrant, fiery, and aromatic dishes of China and the rich, multicultural heritage of Singaporean cuisine.</p>
                    <p>Whether it is the perfect wok hei or the delicate folding of a dumpling, I bring authenticity and modern elegance to every plate I serve.</p>
                    <div class="signature">Leo Dan</div>
                </div>
            </div>
        </div>
    </section>

    <!-- SPECIALIZATION BANNER -->
    <section id="cuisine" class="cuisine-banner fade-in">
        <div class="container">
            <span class="section-subtitle">Expertise</span>
            <h2 style="font-size: 2.5rem; color: var(--text-main);">Culinary Focus</h2>
            <div class="cuisine-list">
                <div class="cuisine-item">
                    <h3>Chinese</h3>
                    <span>Sichuan, Cantonese, Dim Sum</span>
                </div>
                <div class="cuisine-item">
                    <h3>Singaporean</h3>
                    <span>Street Food, Fusion, Laksa</span>
                </div>
                <div class="cuisine-item">
                    <h3>Asian Fusion</h3>
                    <span>Modern Techniques</span>
                </div>
            </div>
        </div>
    </section>

    <!-- PORTFOLIO SECTION -->
    <section id="portfolio">
        <div class="container">
            <span class="section-subtitle">Visual Gallery</span>
            <h2 class="section-title">Curated Dishes</h2>
            
            <div class="gallery-grid">
                <!-- Item 1: The Roast Duck (from Hero description, reused for gallery) -->
                <div class="gallery-item fade-in">
                    <img src="https://z-cdn-media.chatglm.cn/files/4cfde5ae-ad10-42c3-a95e-430c930e6b95.jpg?auth_key=1870572755-a62d55f81e834679aeb58642eaa2cd05-0-e5bb232de19c996fcbc4d7e138f8c744" alt="Roast Goose Plating">
                    <div class="gallery-overlay">
                        <span class="gallery-title">Signature Roast</span>
                        <span style="color: var(--accent-gold); text-transform: uppercase; font-size: 0.8rem; letter-spacing: 2px;">Traditional Method</span>
                    </div>
                </div>

                <!-- Item 2: Intricate Plating -->
                <div class="gallery-item fade-in">
                    <img src="https://z-cdn-media.chatglm.cn/files/da4a08fb-2119-478b-bc97-3fe971a2fa25.jpg?auth_key=1870572755-bf0e9ab4de03494a85ac67b7e755cade-0-c62f4bc670c85c175020114f0ac7a774" alt="Fine Dining Plating">
                    <div class="gallery-overlay">
                        <span class="gallery-title">Fine Plating</span>
                        <span style="color: var(--accent-gold); text-transform: uppercase; font-size: 0.8rem; letter-spacing: 2px;">Texture & Form</span>
                    </div>
                </div>

                <!-- Item 3: Bird Noodles -->
                <div class="gallery-item fade-in">
                    <img src="https://z-cdn-media.chatglm.cn/files/e341b437-ae5d-41f9-a598-abecc7618203.jpg?auth_key=1870572755-15e0a77bfc134457af82ecc29b58c539-0-41ae8dd46dad512b17daff5cf9519a9c" alt="Artistic Noodles">
                    <div class="gallery-overlay">
                        <span class="gallery-title">Artisan Noodles</span>
                        <span style="color: var(--accent-gold); text-transform: uppercase; font-size: 0.8rem; letter-spacing: 2px;">Handcrafted</span>
                    </div>
                </div>

                 <!-- Item 4: Behind the scenes/Collaboration (The 2 person selfie) -->
                 <div class="gallery-item fade-in">
                    <img src="https://z-cdn-media.chatglm.cn/files/34305728-8802-4d13-8154-b513bd6c9bf9.jpg?auth_key=1870572755-9dacd8fc4d6c400782cf52342b05bfb6-0-8a3e544997db75547a0f3ac0265cbdef" alt="Culinary Collaboration">
                    <div class="gallery-overlay">
                        <span class="gallery-title">Collaboration</span>
                        <span style="color: var(--accent-gold); text-transform: uppercase; font-size: 0.8rem; letter-spacing: 2px;">Exchange of Ideas</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CONTACT SECTION -->
    <section id="contact" class="contact-section">
        <div class="container fade-in">
            <span class="section-subtitle">Get In Touch</span>
            <h2 class="section-title">Work With Me</h2>
            <p style="max-width: 500px; margin: 0 auto; color: var(--text-muted);">
                Available for private dining, consultancy, and culinary events. Connect with me to discuss your next gastronomic experience.
            </p>

            <div class="contact-card">
                <div class="contact-method">
                    <a href="https://wa.me/2347068737332" target="_blank" class="btn btn-whatsapp">WhatsApp Me</a>
                    <a href="mailto:awuheleodan@gmail.com" class="btn">Send Email</a>
                </div>
                <div style="margin-top: 2rem; font-size: 0.9rem; color: var(--text-main);">
                    <p>+234 706 873 7332</p>
                    <p>awuheleodan@gmail.com</p>
                </div>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <div class="container">
            <p>&copy; 2024 Leo Dan Culinary Portfolio. All rights reserved.</p>
        </div>
    </footer>

    <!-- SCRIPT FOR SCROLL EFFECTS -->
    <script>
        // Change Navbar background on scroll
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Intersection Observer for Fade-in Animations
        const observerOptions = {
            root: null,
            rootMargin: '0px',
            threshold: 0.1
        };

        const observer = new IntersectionObserver((entries, observer) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                    observer.unobserve(entry.target); // Only animate once
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });
    </script>
</body>
</html>
