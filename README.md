<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Personal Website</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {

            background-image: url('https://preview.redd.it/laufey-wallpaper-v0-h4kmmdfa2zxd1.jpeg?width=1080&format=pjpg&auto=webp&s=784090cd38ddcc91bc256973f0aa619a095fd110');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            background-repeat: no-repeat;
            background-color: #f4f4f9;
            color: #333;
            line-height: 1.6;
            overflow-x: hidden;
        }

        .nav-toggle {
            position: fixed;
            top: 20px;
            left: 20px;
            z-index: 2000;
            background-color: #2c3e50;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1.5rem;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
            transition: background-color 0.3s;
        }

        .nav-toggle:hover { background-color: #34495e; }

        .side-nav {
            position: fixed;
            top: 0;
            left: -250px;
            width: 250px;
            height: 100%;
            background-color: #2c3e50;
            z-index: 1999;
            transition: left 0.3s ease;
            padding-top: 80px;
            box-shadow: 2px 0 5px rgba(0,0,0,0.2);
        }

        .side-nav.active { left: 0; }
        .side-nav ul { list-style: none; }
        .side-nav ul li { margin: 15px 0; }

        .side-nav ul li a {
            color: white;
            text-decoration: none;
            font-size: 1.2rem;
            display: block;
            padding: 10px 20px;
            transition: background-color 0.3s;
        }

        .side-nav ul li a:hover { background-color: #3498db; }

        .overlay {
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background-color: rgba(0,0,0,0.5);
            z-index: 1998;
            display: none;
        }

        .overlay.active { display: block; }

        .hero {
            text-align: center;
            padding: 100px 20px 60px;
            background-color: rgba(255,255,255,0.88);
            margin-bottom: 20px;
        }

        .profile-pic {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #3498db;
            margin-bottom: 20px;
        }

        .hero h1 { margin-bottom: 10px; color: #2c3e50; }
        .hero p { color: #7f8c8d; font-size: 1.1rem; }

        .my-task-label {
            text-align: center;
            font-size: 1.4rem;
            font-weight: bold;
            padding: 20px;
            color: white;
            letter-spacing: 2px;
            text-shadow: 1px 1px 4px rgba(0,0,0,0.6);
        }

        .gallery-section {
            background-color: rgba(255,255,255,0.88);
            padding: 40px 20px;
        }

        .gallery-section h2 {
            text-align: center;
            margin-bottom: 40px;
            color: #2c3e50;
            font-size: 1.8rem;
        }

        .pt-group {
            max-width: 1100px;
            margin: 0 auto 50px auto;
        }

        .pt-title {
            font-size: 1.3rem;
            font-weight: bold;
            color: #3498db;
            margin-bottom: 15px;
            padding-bottom: 8px;
            border-bottom: 2px solid #3498db;
        }

        .pt-images {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 16px;
        }

        .gallery-item {
            overflow: hidden;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        .gallery-item img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            display: block;
            cursor: zoom-in;
            transition: transform 0.3s ease;
        }

        .gallery-item img:hover {
            transform: scale(1.1);
        }

        .img-caption {
            text-align: center;
            padding: 8px;
            background-color: #f9f9f9;
            font-weight: bold;
            color: #2c3e50;
            font-size: 0.85rem;
        }

        .contact-info {
            background-color: #2c3e50;
            color: white;
            padding: 40px 20px;
            text-align: center;
        }

        .contact-grid {
            display: flex;
            justify-content: center;
            gap: 40px;
            flex-wrap: wrap;
            margin-top: 20px;
        }

        .contact-item {
            background: rgba(255,255,255,0.1);
            padding: 20px;
            border-radius: 8px;
            min-width: 200px;
        }

        .contact-item h3 { margin-bottom: 10px; color: #3498db; }

        footer {
            text-align: center;
            padding: 20px;
            background-color: #1a252f;
            color: #bdc3c7;
            font-size: 0.9rem;
        }

        @media (max-width: 700px) {
            .side-nav { width: 200px; }
            .pt-images { grid-template-columns: repeat(2, 1fr); }
        }
    </style>
</head>
<body>

    <button class="nav-toggle" onclick="toggleNav()">☰</button>
    <div class="overlay" id="overlay" onclick="toggleNav()"></div>

    <nav class="side-nav" id="sideNav">
        <ul>
            <li><a href="#home" onclick="toggleNav()">Home</a></li>
            <li><a href="#gallery" onclick="toggleNav()">Gallery</a></li>
            <li><a href="#contact" onclick="toggleNav()">Contact</a></li>
        </ul>
    </nav>

    <main>
        <section id="home" class="hero">
            <img src="profile.jpg" alt="Profile Picture" class="profile-pic">
            <h1>Hello, I'm James Brian D. Auza</h1>
            <p>Newbie Programmer | Gamer</p
            <div>
            
            <h1>ABOUT ME.</h1>
            <p> 
            Im a SHS programming students, new to programming but eager to learn.
            </p>
            
            
            
            
            </div>
            
        </section>

        <div class="my-task-label">MY TASK</div>

        <section id="gallery" class="gallery-section">
            <h2>My Gallery</h2>

            <!-- PT1 - 3 images -->
            <div class="pt-group">
                <div class="pt-title">PT 1</div>
                <div class="pt-images">
                    <div class="gallery-item">
                        <img src="PT1(A).PNG" alt="PT1 Image 1">
                        <div class="img-caption">PT1 – A</div>
                    </div>
                    <div class="gallery-item">
                        <img src="PT1(B).PNG" alt="PT1 Image 2">
                        <div class="img-caption">PT1 – B</div>
                    </div>
                    <div class="gallery-item">
                        <img src="PT1(C).PNG" alt="PT1 Image 3">
                        <div class="img-caption">PT1 – C</div>
                    </div>
                </div>
            </div>

            <!-- PT2 - 3 images -->
            <div class="pt-group">
                <div class="pt-title">PT 2</div>
                <div class="pt-images">
                    <div class="gallery-item">
                        <img src="PT2(AUTO).PNG" alt="PT2 Auto">
                        <div class="img-caption">PT2 – Auto</div>
                    </div>
                    <div class="gallery-item">
                        <img src="PT2(CONCAN).PNG" alt="PT2 Concan">
                        <div class="img-caption">PT2 – Concan</div>
                    </div>
                    <div class="gallery-item">
                        <img src="PT2 final(GA).PNG" alt="PT2 GA">
                        <div class="img-caption">PT2 – GA</div>
                    </div>
                </div>
            </div>

            <!-- PT3 - 1 image -->
            <div class="pt-group">
                <div class="pt-title">PT 3</div>
                <div class="pt-images">
                    <div class="gallery-item">
                        <img src="PT3Grades (auza&Grepaldo).PNG" alt="PT3 Image 1">
                        <div class="img-caption">PT3 – Grades</div>
                    </div>
                </div>
            </div>

            <!-- PT4 - 1 image -->
            <div class="pt-group">
                <div class="pt-title">PT 4</div>
                <div class="pt-images">
                    <div class="gallery-item">
                        <img src="PT4 AUZA ARRAYS.PNG" alt="PT4 Arrays">
                        <div class="img-caption">PT4 – Arrays</div>
                    </div>
                </div>
            </div>

            <!-- PT6 - 1 image -->
            <div class="pt-group">
                <div class="pt-title">PT 6</div>
                <div class="pt-images">
                    <div class="gallery-item">
                        <img src="PT6 AUZA LO.jpg" alt="PT6 Image 1">
                        <div class="img-caption">PT6 – Image 1</div>
                    </div>
                </div>
            </div>

        </section>

        <!-- Contact -->
        <section id="contact" class="contact-info">
            <h2>Get In Touch</h2>
            <p>Feel free to reach out to me for collaborations or just a friendly hello.</p>
            <div class="contact-grid">
                <div class="contact-item">
                    <h3>📞 Phone</h3>
                    <p>+639951289829</p>
                </div>
                <div class="contact-item">
                    <h3>✉️ Email</h3>
                    <p>auzajamesbrian@gmail.com</p>
                </div>
                <div class="contact-item">
                    <h3>📍 Location</h3>
                    <p>Philippines, Cavite</p>
                </div>
            </div>
        </section>
    </main>


    <footer>
        <p>&copy; 2025 James Brian D. Auza. All rights reserved.</p>
    </footer>
    
        <footer>
        <p>Live,Lauve,Laufey</p>
    </footer>

    <!-- Lightbox -->
    <div id="lightbox" onclick="closeLightbox()" style="display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.88);z-index:9999;justify-content:center;align-items:center;cursor:zoom-out;">
        <img id="lightbox-img" src="BG.jpg" style="max-width:92vw;max-height:92vh;border-radius:8px;box-shadow:0 8px 40px rgba(0,0,0,0.6);">
    </div>

    <script>
        function toggleNav() {
            document.getElementById('sideNav').classList.toggle('active');
            document.getElementById('overlay').classList.toggle('active');
        }

        document.querySelectorAll('.gallery-item img').forEach(function(img) {
            img.addEventListener('click', function() {
                document.getElementById('lightbox-img').src = this.src;
                document.getElementById('lightbox').style.display = 'flex';
                document.body.style.overflow = 'hidden';
            });
        });

        function closeLightbox() {
            document.getElementById('lightbox').style.display = 'none';
            document.body.style.overflow = '';
        }

        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') closeLightbox();
        });
    </script>

</body>
</html>
