# username.github.io
Unfiltered Podcast ZW
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Unfiltered Podcast - Raw Conversations, Real Stories</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #8B0000;
            --secondary: #1a1a1a;
            --accent: #FFD700;
            --light: #f8f9fa;
            --gray: #6c757d;
        }

        body {
            background-color: #111;
            color: var(--light);
            line-height: 1.6;
        }

        /* Header & Navigation */
        header {
            background-color: rgba(26, 26, 26, 0.95);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            padding: 1rem 0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo h1 {
            font-size: 1.8rem;
            color: var(--accent);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .logo span {
            color: var(--primary);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: var(--light);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            font-size: 1.1rem;
        }

        .nav-links a:hover {
            color: var(--accent);
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--light);
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.9)), url('https://images.unsplash.com/photo-1598899134739-24c46f58b8c0?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
            padding-top: 80px;
        }

        .hero-content h2 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            color: var(--light);
        }

        .hero-content h2 span {
            color: var(--accent);
        }

        .hero-content p {
            font-size: 1.3rem;
            max-width: 800px;
            margin: 0 auto 2rem;
            color: #ddd;
        }

        .cta-btn {
            display: inline-block;
            background-color: var(--primary);
            color: white;
            padding: 15px 40px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.2rem;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin: 10px;
        }

        .cta-btn:hover {
            background-color: var(--accent);
            color: var(--secondary);
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        /* Team Section */
        .section-title {
            text-align: center;
            margin: 4rem 0 2rem;
            font-size: 2.5rem;
            color: var(--accent);
            position: relative;
        }

        .section-title:after {
            content: '';
            position: absolute;
            width: 100px;
            height: 4px;
            background-color: var(--primary);
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }

        .team-section {
            padding: 4rem 0;
            background-color: var(--secondary);
        }

        .team-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .team-member {
            background-color: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
            border-top: 4px solid var(--primary);
        }

        .team-member:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(139, 0, 0, 0.2);
        }

        .member-img {
            height: 250px;
            background-color: #333;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            color: var(--accent);
        }

        .member-info {
            padding: 1.5rem;
        }

        .member-info h3 {
            color: var(--accent);
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }

        .member-role {
            color: var(--primary);
            font-weight: bold;
            margin-bottom: 1rem;
            display: block;
        }

        /* Podcast Episodes */
        .episodes-section {
            padding: 4rem 0;
            background-color: #111;
        }

        .episodes-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .episode-card {
            background-color: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            overflow: hidden;
            transition: transform 0.3s;
        }

        .episode-card:hover {
            transform: translateY(-5px);
        }

        .episode-img {
            height: 200px;
            background-color: #222;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            color: var(--accent);
        }

        .episode-content {
            padding: 1.5rem;
        }

        .episode-title {
            color: var(--light);
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
        }

        .episode-date {
            color: var(--gray);
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }

        .play-btn {
            background-color: var(--primary);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: background-color 0.3s;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .play-btn:hover {
            background-color: var(--accent);
            color: var(--secondary);
        }

        /* Footer */
        footer {
            background-color: #000;
            padding: 3rem 0 1.5rem;
            margin-top: 4rem;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-column {
            flex: 1;
            min-width: 250px;
        }

        .footer-column h3 {
            color: var(--accent);
            margin-bottom: 1.5rem;
            font-size: 1.3rem;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.8rem;
        }

        .footer-links a {
            color: #aaa;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: var(--accent);
        }

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }

        .social-icon {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: #222;
            border-radius: 50%;
            color: var(--light);
            font-size: 1.2rem;
            transition: all 0.3s;
        }

        .social-icon:hover {
            background-color: var(--primary);
            transform: translateY(-3px);
        }

        .copyright {
            text-align: center;
            padding-top: 1.5rem;
            border-top: 1px solid #333;
            color: #777;
            font-size: 0.9rem;
        }

        /* Responsive Styles */
        @media (max-width: 992px) {
            .hero-content h2 {
                font-size: 2.8rem;
            }
            
            .nav-links {
                gap: 1.5rem;
            }
        }

        @media (max-width: 768px) {
            .mobile-menu-btn {
                display: block;
            }
            
            .nav-links {
                position: fixed;
                top: 80px;
                left: 0;
                background-color: var(--secondary);
                width: 100%;
                flex-direction: column;
                align-items: center;
                padding: 2rem 0;
                gap: 1.5rem;
                transform: translateY(-100%);
                opacity: 0;
                transition: all 0.3s;
                box-shadow: 0 10px 15px rgba(0, 0, 0, 0.1);
            }
            
            .nav-links.active {
                transform: translateY(0);
                opacity: 1;
            }
            
            .hero-content h2 {
                font-size: 2.3rem;
            }
            
            .hero-content p {
                font-size: 1.1rem;
            }
        }

        @media (max-width: 576px) {
            .hero-content h2 {
                font-size: 2rem;
            }
            
            .cta-btn {
                padding: 12px 30px;
                font-size: 1rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .team-container, .episodes-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <div class="container nav-container">
            <div class="logo">
                <i class="fas fa-podcast" style="color: var(--accent); font-size: 2rem;"></i>
                <h1>UNFILTERED<span>PODCAST</span></h1>
            </div>
            <button class="mobile-menu-btn" id="mobileMenuBtn">
                <i class="fas fa-bars"></i>
            </button>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Home</a></li>
                <li><a href="#team">Team</a></li>
                <li><a href="#episodes">Episodes</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container hero-content">
            <h2>Raw Conversations. <span>Real Stories.</span></h2>
            <p>Join the Unfiltered Podcast team as they dive deep into uncensored conversations about life, culture, business, and entertainment. No filters, no holding back.</p>
            <div>
                <a href="#episodes" class="cta-btn"><i class="fas fa-headphones"></i> Listen Now</a>
                <a href="#team" class="cta-btn" style="background-color: transparent; border: 2px solid var(--accent);">Meet The Team</a>
            </div>
        </div>
    </section>

    <!-- Team Section -->
    <section class="team-section" id="team">
        <div class="container">
            <h2 class="section-title">Meet The Team</h2>
            <p style="text-align: center; max-width: 800px; margin: 0 auto 2rem; color: #aaa; font-size: 1.1rem;">
                Behind every great conversation is an incredible team. Get to know the voices and minds that make Unfiltered Podcast possible.
            </p>
            
            <div class="team-container">
                <!-- CEO -->
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-crown"></i>
                    </div>
                    <div class="member-info">
                        <h3>Nigel Mukweva</h3>
                        <span class="member-role">Chief Executive Officer (CEO)</span>
                        <p>Visionary leader steering the podcast's strategic direction and overall growth.</p>
                    </div>
                </div>
                
                <!-- MD -->
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-briefcase"></i>
                    </div>
                    <div class="member-info">
                        <h3>Lovemore Chiwetu</h3>
                        <span class="member-role">Managing Director (MD)</span>
                        <p>Oversees daily operations and ensures the podcast's mission is effectively executed.</p>
                    </div>
                </div>
                
                <!-- Supervisor -->
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-clipboard-check"></i>
                    </div>
                    <div class="member-info">
                        <h3>Faith Muziki</h3>
                        <span class="member-role">Supervisor</span>
                        <p>Coordinates team activities and maintains content quality and consistency.</p>
                    </div>
                </div>
                
                <!-- Assistant Supervisor -->
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-tasks"></i>
                    </div>
                    <div class="member-info">
                        <h3>Wellington Tonderai Buwerimwe</h3>
                        <span class="member-role">Assistant Supervisor</span>
                        <p>Supports the supervisor in managing team tasks and episode production.</p>
                    </div>
                </div>
                
                <!-- Entertainer & Choreographer -->
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-music"></i>
                    </div>
                    <div class="member-info">
                        <h3>Tanyaradzwa Lesley Chiwaya</h3>
                        <span class="member-role">Entertainer & Choreographer (ARTGANG OFFICIAL)</span>
                        <p>Brings energy, creativity, and entertainment value to the podcast experience.</p>
                    </div>
                </div>
                
                <!-- Executive Officer -->
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-user-tie"></i>
                    </div>
                    <div class="member-info">
                        <h3>Natalie Pine Mukundwa</h3>
                        <span class="member-role">Executive Officer</span>
                        <p>Handles administrative functions and supports executive decision-making.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Episodes Section -->
    <section class="episodes-section" id="episodes">
        <div class="container">
            <h2 class="section-title">Latest Episodes</h2>
            <p style="text-align: center; max-width: 800px; margin: 0 auto 2rem; color: #aaa; font-size: 1.1rem;">
                Catch up on our most recent unfiltered conversations. New episodes released weekly.
            </p>
            
            <div class="episodes-container">
                <!-- Episode 1 -->
                <div class="episode-card">
                    <div class="episode-img">
                        <i class="fas fa-microphone"></i>
                    </div>
                    <div class="episode-content">
                        <h3 class="episode-title">The Art of Unfiltered Conversation</h3>
                        <div class="episode-date">May 15, 2023 | 1 hr 24 min</div>
                        <p>Nigel and Lovemore discuss the importance of raw, honest dialogue in today's filtered world.</p>
                        <button class="play-btn" style="margin-top: 1rem;"><i class="fas fa-play"></i> Play Episode</button>
                    </div>
                </div>
                
                <!-- Episode 2 -->
                <div class="episode-card">
                    <div class="episode-img">
                        <i class="fas fa-theater-masks"></i>
                    </div>
                    <div class="episode-content">
                        <h3 class="episode-title">Entertainment Beyond Boundaries</h3>
                        <div class="episode-date">May 8, 2023 | 1 hr 42 min</div>
                        <p>Tanyaradzwa (ARTGANG OFFICIAL) shares insights on choreography and entertainment industry challenges.</p>
                        <button class="play-btn" style="margin-top: 1rem;"><i class="fas fa-play"></i> Play Episode</button>
                    </div>
                </div>
                
                <!-- Episode 3 -->
                <div class="episode-card">
                    <div class="episode-img">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <div class="episode-content">
                        <h3 class="episode-title">Leadership in Modern Media</h3>
                        <div class="episode-date">May 1, 2023 | 1 hr 18 min</div>
                        <p>Faith and Wellington discuss effective supervision strategies in creative environments.</p>
                        <button class="play-btn" style="margin-top: 1rem;"><i class="fas fa-play"></i> Play Episode</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="team-section" id="about" style="background-color: #111;">
        <div class="container">
            <h2 class="section-title">About Unfiltered Podcast</h2>
            <div style="max-width: 900px; margin: 0 auto; background-color: rgba(255,255,255,0.05); padding: 2.5rem; border-radius: 15px; border-left: 5px solid var(--accent);">
                <h3 style="color: var(--accent); margin-bottom: 1rem; font-size: 1.8rem;">Our Mission</h3>
                <p style="margin-bottom: 1.5rem; font-size: 1.1rem;">
                    Unfiltered Podcast was created to break through the noise of curated content and polished narratives. We believe in the power of authentic conversation — the kind that challenges perspectives, sparks innovation, and connects people on a human level.
                </p>
                
                <h3 style="color: var(--accent); margin-bottom: 1rem; font-size: 1.8rem;">What Makes Us Different</h3>
                <p style="margin-bottom: 1.5rem; font-size: 1.1rem;">
                    Unlike traditional podcasts, we don't shy away from difficult topics or controversial viewpoints. Our diverse team brings together expertise from business, entertainment, media, and the arts to create a truly multidimensional listening experience.
                </p>
                
                <h3 style="color: var(--accent); margin-bottom: 1rem; font-size: 1.8rem;">Join the Conversation</h3>
                <p style="font-size: 1.1rem;">
                    We're more than just a podcast — we're a community. Subscribe to our channels, share your thoughts, and become part of the unfiltered dialogue.
                </p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>UNFILTERED PODCAST</h3>
                    <p style="color: #aaa; margin-bottom: 1.5rem;">Raw conversations about life, business, culture, and entertainment without the filters.</p>
                    <div class="social-links">
                        <a href="#" class="social-icon"><i class="fab fa-spotify"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-apple"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-youtube"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="social-icon"><i class="fab fa-twitter"></i></a>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <ul class="footer-links">
                        <li><a href="#home">Home</a></li>
                        <li><a href="#team">Meet The Team</a></li>
                        <li><a href="#episodes">Episodes</a></li>
                        <li><a href="#about">About Us</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Contact Info</h3>
                    <ul class="footer-links">
                        <li><i class="fas fa-envelope" style="margin-right: 10px; color: var(--accent);"></i> contact@unfilteredpodcast.com</li>
                        <li><i class="fas fa-phone" style="margin-right: 10px; color: var(--accent);"></i> +263 123 456 789</li>
                        <li><i class="fas fa-map-marker-alt" style="margin-right: 10px; color: var(--accent);"></i> Harare, Zimbabwe</li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 Unfiltered Podcast. All rights reserved. | Designed with <i class="fas fa-heart" style="color: var(--primary);"></i> for raw conversations.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const navLinks = document.getElementById('navLinks');
        
        mobileMenuBtn.addEventListener('click', () => {
            navLinks.classList.toggle('active');
            mobileMenuBtn.innerHTML = navLinks.classList.contains('active') 
                ? '<i class="fas fa-times"></i>' 
                : '<i class="fas fa-bars"></i>';
        });
        
        // Close mobile menu when clicking a link
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
                mobileMenuBtn.innerHTML = '<i class="fas fa-bars"></i>';
            });
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Play episode button functionality
        document.querySelectorAll('.play-btn').forEach(button => {
            button.addEventListener('click', function() {
                const episodeTitle = this.closest('.episode-card').querySelector('.episode-title').textContent;
                alert(`Now playing: "${episodeTitle}". In a full implementation, this would launch the podcast player.`);
            });
        });
        
        // Header background on scroll
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if(window.scrollY > 50) {
                header.style.backgroundColor = 'rgba(26, 26, 26, 0.98)';
                header.style.backdropFilter = 'blur(10px)';
            } else {
                header.style.backgroundColor = 'rgba(26, 26, 26, 0.95)';
                header.style.backdropFilter = 'none';
            }
        });
    </script>
</body>
</html>
