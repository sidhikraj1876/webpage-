<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Website</title>
    <style>
        /* Basic Reset & Typography */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        body {
            line-height: 1.6;
            color: #333;
            background-color: #f9f9f9;
        }

        /* Navigation Bar */
        header {
            background: #222;
            color: #fff;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        header nav a {
            color: #fff;
            text-decoration: none;
            margin-left: 20px;
        }
        header nav a:hover {
            color: #00bcd4;
        }

        /* Hero Section */
        .hero {
            background: #007bff;
            color: #fff;
            text-align: center;
            padding: 80px 20px;
        }
        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 20px;
        }
        .btn {
            display: inline-block;
            background: #fff;
            color: #007bff;
            padding: 10px 25px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
        }

        /* Main Content Section */
        .container {
            max-width: 1000px;
            margin: 40px auto;
            padding: 0 20px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }
        .card {
            background: #fff;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        /* Footer */
        footer {
            background: #222;
            color: #fff;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>
<body>

    <!-- Header & Navigation -->
    <header>
        <h2>BrandName</h2>
        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#services">Services</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Hero Banner -->
    <section class="hero" id="home">
        <h1>Welcome to My Website</h1>
        <p>A clean, simple, and responsive starting point for your project.</p>
        <a href="#services" class="btn">Learn More</a>
    </section>

    <!-- Content Cards -->
    <main class="container" id="services">
        <div class="card">
            <h3>Feature One</h3>
            <p>Briefly describe your first service, product, or highlight here.</p>
        </div>
        <div class="card">
            <h3>Feature Two</h3>
            <p>Briefly describe your second service, product, or highlight here.</p>
        </div>
        <div class="card">
            <h3>Feature Three</h3>
            <p>Briefly describe your third service, product, or highlight here.</p>
        </div>
    </main>

    <!-- Footer -->
    <footer id="contact">
        <p>&copy; 2026 BrandName. All rights reserved.</p>
    </footer>

</body>
</html>
