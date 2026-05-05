<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ERM Strategist | Digital Marketing Portfolio</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        :root {
            --primary-blue: #003366; 
            --teal: #00a8b5;        
            --orange: #f39200;      
            --light-gray: #f4f7f6;
            --white: #ffffff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            line-height: 1.6;
            color: #333;
            background-color: var(--light-gray);
            scroll-behavior: smooth;
        }

        /* Navigation */
        nav {
            background: var(--white);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .logo-text {
            font-weight: bold;
            font-size: 1.5rem;
            color: var(--primary-blue);
            letter-spacing: 1px;
        }

        .nav-links {
            list-style: none;
            display: flex;
        }

        .nav-links li {
            margin-left: 25px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--primary-blue);
            font-weight: 600;
            transition: 0.3s;
        }

        .nav-links a:hover {
            color: var(--teal);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--white) 0%, #e0e0e0 100%);
            padding: 100px 5%;
            text-align: center;
        }

        .hero-logo {
            max-width: 280px;
            margin-bottom: 25px;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .hero h1 {
            font-size: 3.2rem;
            color: var(--primary-blue);
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 1.2rem;
            color: #555;
            max-width: 800px;
            margin: 0 auto 35px;
        }

        .btn {
            background: var(--teal);
            color: white;
            padding: 14px 35px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            display: inline-block;
            transition: 0.3s;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            background: var(--primary-blue);
            transform: translateY(-2px);
        }

        /* Services Section */
        .services {
            padding: 100px 5%;
            background: var(--white);
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
            color: var(--primary-blue);
            font-size: 2.5rem;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }

        .card {
            padding: 40px;
            text-align: center;
            background: var(--light-gray);
            border-radius: 10px;
            border-bottom: 5px solid var(--teal);
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }

        .card i {
            font-size: 3rem;
            color: var(--orange);
            margin-bottom: 20px;
        }

        .card h3 {
            margin-bottom: 15px;
            color: var(--primary-blue);
        }

        /* Contact Section */
        .contact {
            padding: 100px 5%;
            background: var(--light-gray);
        }

        .contact-container {
            max-width: 700px;
            margin: 0 auto;
            background: var(--white);
            padding: 50px;
            border-radius: 15px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.05);
        }

        .contact-container input, 
        .contact-container textarea {
            width: 100%;
            padding: 15px;
            margin-bottom: 25px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
        }

        /* Footer */
        footer {
            background: var(--primary-blue);
            color: white;
            text-align: center;
            padding: 50px 0;
        }

        .footer-socials {
            margin-bottom: 20px;
        }

        .footer-socials a {
            color: white;
            font-size: 1.5rem;
            margin: 0 15px;
            transition: 0.3s;
        }

        .footer-socials a:hover {
            color: var(--teal);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links { display: none; }
            .hero h1 { font-size: 2.2rem; }
            .contact-container { padding: 30px; }
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo-text">ERM STRATEGIST</div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <section class="hero" id="home">
        <img src="1000428059.jpg" alt="ERM Strategist Logo" class="hero-logo">
        <h1>Smart Strategies. Real Results.</h1>
        <p>ERM Strategist is a premier digital marketing agency dedicated to scaling brands through data-driven campaigns and cutting-edge creative solutions.</p>
        <a href="#contact" class="btn">Start Your Growth Journey</a>
    </section>

    <section class="services" id="services">
        <h2 class="section-title">What We Do</h2>
        <div class="grid">
            <div class="card">
                <i class="fas fa-search-dollar"></i>
                <h3>SEO Strategy</h3>
                <p>We optimize your digital footprint to ensure you rank where your customers are looking.</p>
            </div>
            <div class="card">
                <i class="fas fa-chart-pie"></i>
                <h3>Data Analytics</h3>
                <p>Turning complex data into actionable insights to improve your marketing ROI.</p>
            </div>
            <div class="card">
                <i class="fas fa-share-alt"></i>
                <h3>Social Media</h3>
                <p>Crafting engaging narratives that build loyal communities around your brand.</p>
            </div>
        </div>
    </section>

    <section class="contact" id="contact">
        <h2 class="section-title">Get In Touch</h2>
        <div class="contact-container">
            <form action="https://formspree.io/f/ermstrategist@outlook.com" method="POST">
                <label for="full-name">Full Name</label>
                <input type="text" name="name" id="full-name" placeholder="Enter your name" required>
                
                <label for="email-address">Email Address</label>
                <input type="email" name="_replyto" id="email-address" placeholder="email@example.com" required>
                
                <label for="message">Message</label>
                <textarea rows="6" name="message" id="message" placeholder="How can we help your business?" required></textarea>
                
                <input type="text" name="_gotcha" style="display:none">
                
                <button type="submit" class="btn" style="width: 100%;">Send Message</button>
            </form>
        </div>
    </section>

    <footer>
        <div class="footer-socials">
            <a href="#"><i class="fab fa-linkedin"></i></a>
            <a href="#"><i class="fab fa-instagram"></i></a>
            <a href="#"><i class="fab fa-facebook"></i></a>
        </div>
        <p>&copy; 2026 ERM STRATEGIST. All Rights Reserved.</p>
        <p style="font-size: 0.8rem; margin-top: 10px; opacity: 0.7;">Powered by Digital Innovation</p>
    </footer>

</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ERM Strategist | Digital Marketing Portfolio</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        :root {
            --primary-blue: #003366; 
            --teal: #00a8b5;        
            --orange: #f39200;      
            --light-gray: #f4f7f6;
            --white: #ffffff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            line-height: 1.6;
            color: #333;
            background-color: var(--light-gray);
            scroll-behavior: smooth;
        }

        /* Navigation */
        nav {
            background: var(--white);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .logo-text {
            font-weight: bold;
            font-size: 1.5rem;
            color: var(--primary-blue);
            letter-spacing: 1px;
        }

        .nav-links {
            list-style: none;
            display: flex;
        }

        .nav-links li {
            margin-left: 25px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--primary-blue);
            font-weight: 600;
            transition: 0.3s;
        }

        .nav-links a:hover {
            color: var(--teal);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--white) 0%, #e0e0e0 100%);
            padding: 100px 5%;
            text-align: center;
        }

        .hero-logo {
            max-width: 280px;
            margin-bottom: 25px;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .hero h1 {
            font-size: 3.2rem;
            color: var(--primary-blue);
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 1.2rem;
            color: #555;
            max-width: 800px;
            margin: 0 auto 35px;
        }

        .btn {
            background: var(--teal);
            color: white;
            padding: 14px 35px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            display: inline-block;
            transition: 0.3s;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            background: var(--primary-blue);
            transform: translateY(-2px);
        }

        /* Services Section */
        .services {
            padding: 100px 5%;
            background: var(--white);
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
            color: var(--primary-blue);
            font-size: 2.5rem;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }

        .card {
            padding: 40px;
            text-align: center;
            background: var(--light-gray);
            border-radius: 10px;
            border-bottom: 5px solid var(--teal);
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }

        .card i {
            font-size: 3rem;
            color: var(--orange);
            margin-bottom: 20px;
        }

        .card h3 {
            margin-bottom: 15px;
            color: var(--primary-blue);
        }

        /* Contact Section */
        .contact {
            padding: 100px 5%;
            background: var(--light-gray);
        }

        .contact-container {
            max-width: 700px;
            margin: 0 auto;
            background: var(--white);
            padding: 50px;
            border-radius: 15px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.05);
        }

        .contact-container input, 
        .contact-container textarea {
            width: 100%;
            padding: 15px;
            margin-bottom: 25px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
        }

        /* Footer */
        footer {
            background: var(--primary-blue);
            color: white;
            text-align: center;
            padding: 50px 0;
        }

        .footer-socials {
            margin-bottom: 20px;
        }

        .footer-socials a {
            color: white;
            font-size: 1.5rem;
            margin: 0 15px;
            transition: 0.3s;
        }

        .footer-socials a:hover {
            color: var(--teal);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links { display: none; }
            .hero h1 { font-size: 2.2rem; }
            .contact-container { padding: 30px; }
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo-text">ERM STRATEGIST</div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <section class="hero" id="home">
        <img src="1000428059.jpg" alt="ERM Strategist Logo" class="hero-logo">
        <h1>Smart Strategies. Real Results.</h1>
        <p>ERM Strategist is a premier digital marketing agency dedicated to scaling brands through data-driven campaigns and cutting-edge creative solutions.</p>
        <a href="#contact" class="btn">Start Your Growth Journey</a>
    </section>

    <section class="services" id="services">
        <h2 class="section-title">What We Do</h2>
        <div class="grid">
            <div class="card">
                <i class="fas fa-search-dollar"></i>
                <h3>SEO Strategy</h3>
                <p>We optimize your digital footprint to ensure you rank where your customers are looking.</p>
            </div>
            <div class="card">
                <i class="fas fa-chart-pie"></i>
                <h3>Data Analytics</h3>
                <p>Turning complex data into actionable insights to improve your marketing ROI.</p>
            </div>
            <div class="card">
                <i class="fas fa-share-alt"></i>
                <h3>Social Media</h3>
                <p>Crafting engaging narratives that build loyal communities around your brand.</p>
            </div>
        </div>
    </section>

    <section class="contact" id="contact">
        <h2 class="section-title">Get In Touch</h2>
        <div class="contact-container">
            <form action="https://formspree.io/f/ermstrategist@outlook.com" method="POST">
                <label for="full-name">Full Name</label>
                <input type="text" name="name" id="full-name" placeholder="Enter your name" required>
                
                <label for="email-address">Email Address</label>
                <input type="email" name="_replyto" id="email-address" placeholder="email@example.com" required>
                
                <label for="message">Message</label>
                <textarea rows="6" name="message" id="message" placeholder="How can we help your business?" required></textarea>
                
                <input type="text" name="_gotcha" style="display:none">
                
                <button type="submit" class="btn" style="width: 100%;">Send Message</button>
            </form>
        </div>
    </section>

    <footer>
        <div class="footer-socials">
            <a href="#"><i class="fab fa-linkedin"></i></a>
            <a href="#"><i class="fab fa-instagram"></i></a>
            <a href="#"><i class="fab fa-facebook"></i></a>
        </div>
        <p>&copy; 2026 ERM STRATEGIST. All Rights Reserved.</p>
        <p style="font-size: 0.8rem; margin-top: 10px; opacity: 0.7;">Powered by Digital Innovation</p>
    </footer>

</body>
</html>
