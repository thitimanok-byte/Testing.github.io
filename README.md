# Testing.github.io
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nakhon Digital Solutions Co., Ltd.</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* =========================================
           CSS VARIABLES & RESET
           ========================================= */
        :root {
            --primary: #0056b3;
            --secondary: #0a192f;
            --accent: #00bcd4;
            --bg-light: #f8f9fa;
            --bg-white: #ffffff;
            --text-dark: #333333;
            --text-light: #ffffff;
            --text-muted: #6c757d;
            --shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            --shadow-hover: 0 8px 25px rgba(0, 86, 179, 0.15);
            --transition: all 0.3s ease;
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
            font-family: 'Inter', sans-serif;
            color: var(--text-dark);
            line-height: 1.6;
            background-color: var(--bg-white);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            color: var(--secondary);
            margin-bottom: 15px;
            font-weight: 700;
        }

        .section-subtitle {
            text-align: center;
            color: var(--text-muted);
            margin-bottom: 50px;
            font-size: 1.1rem;
        }

        section {
            padding: 80px 0;
        }

        /* =========================================
           BUTTONS
           ========================================= */
        .btn {
            display: inline-block;
            padding: 12px 28px;
            border-radius: 5px;
            font-weight: 600;
            text-decoration: none;
            transition: var(--transition);
            cursor: pointer;
            border: none;
            font-size: 1rem;
        }

        .btn-primary {
            background-color: var(--primary);
            color: var(--text-light);
        }

        .btn-primary:hover {
            background-color: #004494;
            transform: translateY(-2px);
            box-shadow: var(--shadow-hover);
        }

        .btn-outline {
            background-color: transparent;
            color: var(--text-light);
            border: 2px solid var(--text-light);
        }

        .btn-outline:hover {
            background-color: var(--text-light);
            color: var(--primary);
            transform: translateY(-2px);
        }

        /* =========================================
           NAVIGATION
           ========================================= */
        header {
            background-color: var(--bg-white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--secondary);
            text-decoration: none;
        }

        .logo span {
            color: var(--primary);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 500;
            transition: var(--transition);
            position: relative;
        }

        .nav-links a:hover, .nav-links a.active {
            color: var(--primary);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -5px;
            left: 0;
            background-color: var(--primary);
            transition: var(--transition);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .hamburger {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--secondary);
        }

        /* =========================================
           HERO SECTION
           ========================================= */
        #home {
            background: linear-gradient(135deg, var(--secondary) 0%, #112240 100%);
            color: var(--text-light);
            padding: 150px 0 100px;
            text-align: center;
            margin-top: 70px; /* Offset for fixed nav */
        }

        .hero-content h1 {
            font-size: 3rem;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .hero-content p {
            font-size: 1.2rem;
            margin-bottom: 35px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
            opacity: 0.9;
        }

        .hero-buttons {
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
        }

        /* =========================================
           ABOUT SECTION
           ========================================= */
        #about {
            background-color: var(--bg-light);
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .about-text h3 {
            color: var(--primary);
            margin-bottom: 15px;
            font-size: 1.5rem;
        }

        .about-text p {
            margin-bottom: 20px;
            color: var(--text-muted);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .stat-card {
            background: var(--bg-white);
            padding: 25px;
            border-radius: 10px;
            text-align: center;
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .stat-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-hover);
        }

        .stat-card h2 {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 5px;
        }

        .stat-card p {
            color: var(--text-muted);
            font-weight: 500;
        }

        /* =========================================
           SERVICES SECTION
           ========================================= */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
        }

        .service-card {
            background: var(--bg-white);
            padding: 35px 25px;
            border-radius: 10px;
            text-align: center;
            box-shadow: var(--shadow);
            transition: var(--transition);
            border: 1px solid #eee;
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hover);
            border-color: var(--accent);
        }

        .service-icon {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 20px;
            background: rgba(0, 86, 179, 0.1);
            width: 80px;
            height: 80px;
            line-height: 80px;
            border-radius: 50%;
            margin-left: auto;
            margin-right: auto;
        }

        .service-card h3 {
            margin-bottom: 15px;
            color: var(--secondary);
        }

        .service-card p {
            color: var(--text-muted);
            margin-bottom: 20px;
            font-size: 0.95rem;
        }

        /* =========================================
           PORTFOLIO SECTION
           ========================================= */
        #portfolio {
            background-color: var(--bg-light);
        }

        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .portfolio-card {
            background: var(--bg-white);
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .portfolio-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-hover);
        }

        .portfolio-img {
            width: 100%;
            height: 200px;
            background-color: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 3rem;
        }

        .portfolio-content {
            padding: 20px;
        }

        .portfolio-content h3 {
            color: var(--secondary);
            margin-bottom: 10px;
        }

        .portfolio-content p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* =========================================
           CONTACT SECTION
           ========================================= */
        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1.5fr;
            gap: 50px;
        }

        .contact-info h3 {
            color: var(--secondary);
            margin-bottom: 20px;
        }

        .info-item {
            display: flex;
            align-items: flex-start;
            gap: 15px;
            margin-bottom: 25px;
        }

        .info-item i {
            font-size: 1.2rem;
            color: var(--primary);
            margin-top: 5px;
        }

        .info-item h4 {
            margin-bottom: 5px;
            color: var(--secondary);
        }

        .info-item p {
            color: var(--text-muted);
        }

        .contact-form {
            background: var(--bg-light);
            padding: 35px;
            border-radius: 10px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: var(--secondary);
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-family: inherit;
            font-size: 1rem;
            transition: var(--transition);
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(0, 86, 179, 0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        /* =========================================
           FOOTER
           ========================================= */
        footer {
            background-color: var(--secondary);
            color: var(--text-light);
            padding: 50px 0 20px;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr;
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-col h4 {
            margin-bottom: 20px;
            color: var(--accent);
        }

        .footer-col p, .footer-col a {
            color: #a8b2d1;
            text-decoration: none;
            display: block;
            margin-bottom: 10px;
            transition: var(--transition);
        }

        .footer-col a:hover {
            color: var(--accent);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #233554;
            color: #8892b0;
            font-size: 0.9rem;
        }

        /* =========================================
           RESPONSIVE DESIGN
           ========================================= */
        @media (max-width: 1024px) {
            .services-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            .portfolio-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            .footer-grid {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 768px) {
            .hamburger {
                display: block;
            }

            .nav-links {
                position: fixed;
                top: 70px;
                left: -100%;
                width: 100%;
                height: calc(100vh - 70px);
                background: var(--bg-white);
                flex-direction: column;
                align-items: center;
                justify-content: flex-start;
                padding-top: 50px;
                gap: 30px;
                transition: var(--transition);
                box-shadow: 0 10px 10px rgba(0,0,0,0.1);
            }

            .nav-links.active {
                left: 0;
            }

            .hero-content h1 {
                font-size: 2.2rem;
            }

            .about-grid, .contact-grid {
                grid-template-columns: 1fr;
            }

            .services-grid, .portfolio-grid {
                grid-template-columns: 1fr;
            }

            .footer-grid {
                grid-template-columns: 1fr;
                text-align: center;
            }
            
            section {
                padding: 60px 0;
            }
        }
    </style>
</head>
<body>

    <!-- =========================================
         NAVIGATION
         ========================================= -->
    <header>
        <div class="container">
            <nav>
                <a href="#home" class="logo">Nakhon<span>Digital</span></a>
                <ul class="nav-links" id="navLinks">
                    <li><a href="#home" class="nav-link active">HOME</a></li>
                    <li><a href="#about" class="nav-link">ABOUT</a></li>
                    <li><a href="#services" class="nav-link">SERVICES</a></li>
                    <li><a href="#portfolio" class="nav-link">PORTFOLIO</a></li>
                    <li><a href="#contact" class="nav-link">CONTACT</a></li>
                </ul>
                <div class="hamburger" id="hamburger">
                    <i class="fas fa-bars"></i>
                </div>
            </nav>
        </div>
    </header>

    <!-- =========================================
         HERO SECTION (HOME)
         ========================================= -->
    <section id="home">
        <div class="container hero-content">
            <h1>Digital Solutions for Smarter Business</h1>
            <p>We help businesses grow with Web Development, Data Analytics and Artificial Intelligence.</p>
            <div class="hero-buttons">
                <a href="#services" class="btn btn-primary">Our Services</a>
                <a href="#contact" class="btn btn-outline">Contact Us</a>
            </div>
        </div>
    </section>

    <!-- =========================================
         ABOUT SECTION
         ========================================= -->
    <section id="about">
        <div class="container">
            <h2 class="section-title">ABOUT US</h2>
            <p class="section-subtitle">Technology for Smarter Business</p>
            <div class="about-grid">
                <div class="about-text">
                    <h3>Company Profile</h3>
                    <p>Nakhon Digital Solutions Co., Ltd. is a leading IT service provider based in Nakhon Sawan, Thailand. Established in 2022, we specialize in delivering high-quality digital solutions tailored for SMEs, retail, hospitality, and educational institutions.</p>
                    <h3>Vision & Mission</h3>
                    <p>Our vision is to bring easy-to-use digital technology to enhance business efficiency. We are committed to developing digital systems that solve real business problems, supporting SMEs in their Digital Transformation journey through AI and Data Analytics.</p>
                </div>
                <div class="stats-grid">
                    <div class="stat-card">
                        <h2>25+</h2>
                        <p>Team Members</p>
                    </div>
                    <div class="stat-card">
                        <h2>80+</h2>
                        <p>Projects Completed</p>
                    </div>
                    <div class="stat-card">
                        <h2>50+</h2>
                        <p>Business Clients</p>
                    </div>
                    <div class="stat-card">
                        <h2>4+</h2>
                        <p>Years Experience</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================
         SERVICES SECTION
         ========================================= -->
    <section id="services">
        <div class="container">
            <h2 class="section-title">OUR SERVICES</h2>
            <p class="section-subtitle">Comprehensive digital solutions for your business</p>
            <div class="services-grid">
                <!-- Service 1 -->
                <div class="service-card">
                    <div class="service-icon"><i class="fas fa-globe"></i></div>
                    <h3>Website Development</h3>
                    <p>Professional website design and development for corporations, retail, hotels, and restaurants.</p>
                    <a href="#contact" class="btn btn-primary">Learn More</a>
                </div>
                <!-- Service 2 -->
                <div class="service-card">
                    <div class="service-icon"><i class="fas fa-laptop-code"></i></div>
                    <h3>Business Application</h3>
                    <p>Custom organizational systems including Sales, Inventory, Customer, and Employee Management.</p>
                    <a href="#contact" class="btn btn-primary">Learn More</a>
                </div>
                <!-- Service 3 -->
                <div class="service-card">
                    <div class="service-icon"><i class="fas fa-chart-line"></i></div>
                    <h3>Data Analytics</h3>
                    <p>Business data analysis services including Sales Dashboards, Customer Analysis, and BI.</p>
                    <a href="#contact" class="btn btn-primary">Learn More</a>
                </div>
                <!-- Service 4 -->
                <div class="service-card">
                    <div class="service-icon"><i class="fas fa-robot"></i></div>
                    <h3>AI Solutions</h3>
                    <p>Implementing AI into business operations such as Chatbots, Generative AI, and Marketing Automation.</p>
                    <a href="#contact" class="btn btn-primary">Learn More</a>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================
         PORTFOLIO SECTION
         ========================================= -->
    <section id="portfolio">
        <div class="container">
            <h2 class="section-title">PORTFOLIO</h2>
            <p class="section-subtitle">Some of our recent successful projects</p>
            <div class="portfolio-grid">
                <!-- Project 1 -->
                <div class="portfolio-card">
                    <div class="portfolio-img" style="background-color: #0056b3;"><i class="fas fa-utensils"></i></div>
                    <div class="portfolio-content">
                        <h3>Project 01 – Restaurant Website</h3>
                        <p>Corporate website and digital menu system for a modern restaurant.</p>
                    </div>
                </div>
                <!-- Project 2 -->
                <div class="portfolio-card">
                    <div class="portfolio-img" style="background-color: #112240;"><i class="fas fa-chart-bar"></i></div>
                    <div class="portfolio-content">
                        <h3>Project 02 – Sales Dashboard</h3>
                        <p>Interactive dashboard for analyzing and visualizing daily sales performance.</p>
                    </div>
                </div>
                <!-- Project 3 -->
                <div class="portfolio-card">
                    <div class="portfolio-img" style="background-color: #00bcd4;"><i class="fas fa-boxes"></i></div>
                    <div class="portfolio-content">
                        <h3>Project 03 – Inventory System</h3>
                        <p>Comprehensive product and warehouse management system.</p>
                    </div>
                </div>
                <!-- Project 4 -->
                <div class="portfolio-card">
                    <div class="portfolio-img" style="background-color: #0a192f;"><i class="fas fa-hotel"></i></div>
                    <div class="portfolio-content">
                        <h3>Project 04 – Hotel Website</h3>
                        <p>Corporate website and room booking showcase for a boutique hotel.</p>
                    </div>
                </div>
                <!-- Project 5 -->
                <div class="portfolio-card">
                    <div class="portfolio-img" style="background-color: #0056b3;"><i class="fas fa-comments"></i></div>
                    <div class="portfolio-content">
                        <h3>Project 05 – AI Customer Assistant</h3>
                        <p>AI-powered Chatbot for handling customer inquiries 24/7.</p>
                    </div>
                </div>
                <!-- Project 6 -->
                <div class="portfolio-card">
                    <div class="portfolio-img" style="background-color: #112240;"><i class="fas fa-users"></i></div>
                    <div class="portfolio-content">
                        <h3>Project 06 – Customer Analytics</h3>
                        <p>System for analyzing customer behavior and purchasing patterns.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================
         CONTACT SECTION
         ========================================= -->
    <section id="contact">
        <div class="container">
            <h2 class="section-title">CONTACT US</h2>
            <p class="section-subtitle">Get in touch with us for your next project</p>
            <div class="contact-grid">
                <div class="contact-info">
                    <h3>Let's talk</h3>
                    <div class="info-item">
                        <i class="fas fa-map-marker-alt"></i>
                        <div>
                            <h4>Address</h4>
                            <p>Nakhon Sawan, Thailand</p>
                        </div>
                    </div>
                    <div class="info-item">
                        <i class="fas fa-phone"></i>
                        <div>
                            <h4>Phone</h4>
                            <p>056-000-000</p>
                        </div>
                    </div>
                    <div class="info-item">
                        <i class="fas fa-envelope"></i>
                        <div>
                            <h4>Email</h4>
                            <p>contact@example.com</p>
                        </div>
                    </div>
                    <div class="info-item">
                        <i class="fas fa-clock"></i>
                        <div>
                            <h4>Business Hours</h4>
                            <p>Monday – Friday<br>08:30 – 17:30</p>
                        </div>
                    </div>
                </div>
                <div class="contact-form">
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Name</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">Phone</label>
                            <input type="tel" id="phone" name="phone">
                        </div>
                        <div class="form-group">
                            <label for="subject">Subject</label>
                            <input type="text" id="subject" name="subject" required>
                        </div>
                        <div class="form-group">
                            <label for="message">Message</label>
                            <textarea id="message" name="message" required></textarea>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">Send Message</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================
         FOOTER
         ========================================= -->
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-col">
                    <h4>Nakhon Digital Solutions</h4>
                    <p>Technology for Smarter Business. We provide high-quality IT services and digital transformation solutions for SMEs and organizations.</p>
                </div>
                <div class="footer-col">
                    <h4>Quick Links</h4>
                    <a href="#home">Home</a>
                    <a href="#about">About Us</a>
                    <a href="#services">Services</a>
                    <a href="#portfolio">Portfolio</a>
                    <a href="#contact">Contact</a>
                </div>
                <div class="footer-col">
                    <h4>Contact Info</h4>
                    <p><i class="fas fa-map-marker-alt"></i> Nakhon Sawan, Thailand</p>
                    <p><i class="fas fa-phone"></i> 056-000-000</p>
                    <p><i class="fas fa-envelope"></i> contact@example.com</p>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2026 Nakhon Digital Solutions Co., Ltd. All Rights Reserved.</p>
            </div>
        </div>
    </footer>

    <!-- =========================================
         JAVASCRIPT
         ========================================= -->
    <script>
        // Mobile Menu Toggle
        const hamburger = document.getElementById('hamburger');
        const navLinks = document.getElementById('navLinks');

        hamburger.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Close mobile menu when a link is clicked
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
            });
        });

        // Active Navigation Link on Scroll
        const sections = document.querySelectorAll('section');
        const navItems = document.querySelectorAll('.nav-link');

        window.addEventListener('scroll', () => {
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 100;
                if (pageYOffset >= sectionTop) {
                    current = section.getAttribute('id');
                }
            });

            navItems.forEach(item => {
                item.classList.remove('active');
                if (item.getAttribute('href').substring(1) === current) {
                    item.classList.add('active');
                }
            });
        });

        // Contact Form Handling (No Backend)
        const contactForm = document.getElementById('contactForm');
        contactForm.addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thank you for your message! We will get back to you soon.');
            contactForm.reset();
        });
    </script>
</body>
</html>
