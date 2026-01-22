Of course! While I can't code a live website for you, I can provide you with the complete, ready-to-use HTML, CSS, and JavaScript code for a modern, responsive product sales website. You can copy this code into a text editor (like VSCode, Notepad++, or even Notepad), save it with an `.html` extension (e.g., `index.html`), and open it in any web browser.

This template includes:
*   A responsive navigation bar.
*   A hero banner with a call-to-action.
*   A featured products section.
*   A footer.
*   Simple hover effects and a clean design.

---

### Complete Code for the Product Sales Website

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PrimeShop - Quality Products</title>
    <style>
        /* Base Styles & Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f8f9fa;
            color: #333;
            line-height: 1.6;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        /* Container */
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header & Navigation */
        header {
            background-color: #fff;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #4a89dc;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 30px;
        }

        .nav-links a:hover {
            color: #4a89dc;
        }

        .cart-icon {
            font-size: 1.2rem;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(to right, #4a89dc, #6bb9f0);
            color: white;
            padding: 80px 0;
            text-align: center;
            margin-bottom: 50px;
        }

        .hero h1 {
            font-size: 2.8rem;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }

        .btn {
            display: inline-block;
            background: #fff;
            color: #4a89dc;
            padding: 12px 30px;
            border-radius: 30px;
            font-weight: bold;
            text-transform: uppercase;
            transition: all 0.3s ease;
        }

        .btn:hover {
            background: #e6e6e6;
            transform: translateY(-3px);
        }

        /* Products Section */
        .section-title {
            text-align: center;
            font-size: 2.2rem;
            margin-bottom: 40px;
            color: #444;
        }

        .products {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 60px;
        }

        .product-card {
            background: #fff;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
            transition: transform 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-10px);
        }

        .product-img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .product-info {
            padding: 20px;
        }

        .product-title {
            font-size: 1.1rem;
            margin-bottom: 10px;
        }

        .product-price {
            font-size: 1.2rem;
            font-weight: bold;
            color: #e74c3c;
            margin-bottom: 15px;
        }

        .add-to-cart {
            background-color: #4a89dc;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            width: 100%;
            font-weight: bold;
            transition: background 0.3s ease;
        }

        .add-to-cart:hover {
            background-color: #3b7bd4;
        }

        /* Footer */
        footer {
            background-color: #2c3e50;
            color: #ecf0f1;
            padding: 40px 0 20px;
            text-align: center;
        }

        .footer-content {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
            margin-bottom: 30px;
        }

        .footer-section {
            flex: 1;
            min-width: 200px;
            margin: 15px;
        }

        .footer-section h3 {
            margin-bottom: 15px;
            font-size: 1.3rem;
        }

        .footer-bottom {
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                display: none; /* For simplicity, hiding nav on mobile. Consider a hamburger menu for a real site. */
            }
            .hero h1 {
                font-size: 2.2rem;
            }
            .products {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <div class="container">
            <nav>
                <a href="#" class="logo">PrimeShop</a>
                <ul class="nav-links">
                    <li><a href="#">Home</a></li>
                    <li><a href="#products">Products</a></li>
                    <li><a href="#">About</a></li>
                    <li><a href="#">Contact</a></li>
                    <li><a href="#"><span class="cart-icon">🛒</span> Cart (0)</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Banner -->
    <section class="hero">
        <div class="container">
            <h1>Summer Sale Up To 50% Off</h1>
            <p>Discover amazing deals on high-quality products. Free shipping on orders over $50!</p>
            <a href="#products" class="btn">Shop Now</a>
        </div>
    </section>

    <!-- Featured Products -->
    <section class="container" id="products">
        <h2 class="section-title">Featured Products</h2>
        <div class="products">

            <!-- Product 1 -->
            <div class="product-card">
                <img src="https://via.placeholder.com/300x200/4a89dc/ffffff?text=Wireless+Headphones" alt="Wireless Headphones" class="product-img">
                <div class="product-info">
                    <h3 class="product-title">Premium Wireless Headphones</h3>
                    <p class="product-price">$129.99</p>
                    <button class="add-to-cart">Add to Cart</button>
                </div>
            </div>

            <!-- Product 2 -->
            <div class="product-card">
                <img src="https://via.placeholder.com/300x200/e74c3c/ffffff?text=Smart+Watch" alt="Smart Watch" class="product-img">
                <div class="product-info">
                    <h3 class="product-title">Fitness Smart Watch</h3>
                    <p class="product-price">$89.99</p>
                    <button class="add-to-cart">Add to Cart</button>
                </div>
            </div>

            <!-- Product 3 -->
            <div class="product-card">
                <img src="https://via.placeholder.com/300x200/2ecc71/ffffff?Text=Coffee+Mug" alt="Ceramic Coffee Mug" class="product-img">
                <div class="product-info">
                    <h3 class="product-title">Artisan Ceramic Coffee Mug</h3>
                    <p class="product-price">$24.99</p>
                    <button class="add-to-cart">Add to Cart</button>
                </div>
            </div>

            <!-- Product 4 -->
            <
