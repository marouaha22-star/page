<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My App - Landing Page</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: #f9f9f9;
      color: #333;
    }
    header {
      background: #fff;
      padding: 1rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      position: sticky;
      top: 0;
      z-index: 1000;
    }
    header .logo {
      font-size: 1.5rem;
      font-weight: 600;
      color: #007bff;
    }
    nav a {
      margin-left: 1.5rem;
      text-decoration: none;
      color: #333;
      font-weight: 500;
    }
    nav a:hover {
      color: #007bff;
    }
    .hero {
      text-align: center;
      padding: 4rem 2rem;
      background: linear-gradient(to right, #007bff, #00c6ff);
      color: #fff;
    }
    .hero h1 {
      font-size: 2.5rem;
      margin-bottom: 1rem;
    }
    .hero p {
      font-size: 1.2rem;
      margin-bottom: 2rem;
    }
    .download-buttons {
      display: flex;
      gap: 1rem;
      justify-content: center;
      flex-wrap: wrap;
    }
    .btn-store img {
      height: 50px;
      transition: transform 0.2s ease-in-out;
    }
    .btn-store img:hover {
      transform: scale(1.05);
    }
    section {
      padding: 3rem 2rem;
      text-align: center;
    }
    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
    }
    .feature-card {
      background: #fff;
      padding: 2rem;
      border-radius: 12px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    /* Testimonials */
    .testimonials {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
    }
    .testimonial-card {
      background: #fff;
      padding: 1.5rem;
      border-radius: 12px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      font-style: italic;
    }
    .testimonial-card h4 {
      margin-top: 1rem;
      font-weight: 600;
      color: #007bff;
    }
    /* Pricing */
    .pricing {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
      margin-top: 2rem;
    }
    .price-card {
      background: #fff;
      padding: 2rem;
      border-radius: 12px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .price-card h3 {
      color: #007bff;
    }
    .price {
      font-size: 2rem;
      margin: 1rem 0;
      color: #333;
    }
    .price-card button {
      background: #007bff;
      color: #fff;
      border: none;
      padding: 0.8rem 1.5rem;
      border-radius: 8px;
      cursor: pointer;
      transition: 0.3s;
    }
    .price-card button:hover {
      background: #0056b3;
    }
    footer {
      background: #333;
      color: #fff;
      text-align: center;
      padding: 1.5rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="logo">MyApp</div>
    <nav>
      <a href="#features">Features</a>
      <a href="#testimonials">Testimonials</a>
      <a href="#pricing">Pricing</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- Hero -->
  <section class="hero">
    <h1>Discover MyApp</h1>
    <p>The best mobile app for your daily tasks. Simple, fast, and secure.</p>
    
    <!-- ✅ Download buttons -->
    <div class="download-buttons">
      <a href="https://play.google.com" class="btn-store google-play" aria-label="Download on Google Play">
        <img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Get it on Google Play">
      </a>
      <a href="https://www.apple.com/app-store/" class="btn-store app-store" aria-label="Download on the App Store">
        <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" alt="Download on the App Store">
      </a>
    </div>
  </section>

  <!-- Features -->
  <section id="features">
    <h2>Features</h2>
    <div class="features">
      <div class="feature-card">
        <h3>⚡ Fast</h3>
        <p>Experience lightning-fast performance.</p>
      </div>
      <div class="feature-card">
        <h3>🔒 Secure</h3>
        <p>Your data is protected with top security.</p>
      </div>
      <div class="feature-card">
        <h3>🎨 Easy to Use</h3>
        <p>A clean and simple user experience.</p>
      </div>
      <div class="feature-card">
        <h3>💬 24/7 Support</h3>
        <p>Always here to help whenever you need.</p>
      </div>
    </div>
  </section>

  <!-- Testimonials -->
  <section id="testimonials">
    <h2>What Our Users Say</h2>
    <div class="testimonials">
      <div class="testimonial-card">
        "MyApp changed my life! It’s so easy and efficient."
        <h4>- Sarah K.</h4>
      </div>
      <div class="testimonial-card">
        "The best app I’ve ever downloaded. Highly recommend!"
        <h4>- James P.</h4>
      </div>
      <div class="testimonial-card">
        "Excellent design and amazing support team."
        <h4>- Lina R.</h4>
      </div>
    </div>
  </section>

  <!-- Pricing -->
  <section id="pricing">
    <h2>Choose Your Plan</h2>
    <div class="pricing">
      <div class="price-card">
        <h3>Basic</h3>
        <p class="price">$0/month</p>
        <p>✔ Limited Features</p>
        <p>✔ Basic Support</p>
        <button>Get Started</button>
      </div>
      <div class="price-card">
        <h3>Pro</h3>
        <p class="price">$9.99/month</p>
        <p>✔ All Features</p>
        <p>✔ Priority Support</p>
        <button>Upgrade</button>
      </div>
      <div class="price-card">
        <h3>Enterprise</h3>
        <p class="price">Custom</p>
        <p>✔ Unlimited Features</p>
        <p>✔ Dedicated Manager</p>
        <button>Contact Us</button>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer id="contact">
    <p>&copy; 2025 MyApp. All rights reserved.</p>
    <p>Contact us: support@myapp.com</p>
  </footer>

</body>
</html># page
