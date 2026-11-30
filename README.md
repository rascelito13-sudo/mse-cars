<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="RME CARS — explore a curated collection of cars.">
  <title>MSE CARS | Find Your Drive</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
  <link rel="preconnect" href="https://images.unsplash.com">
  <link rel="stylesheet" href="style.css">
</head>
<body>
<nav class="navbar navbar-expand-lg navbar-dark fixed-top mse-nav">
  <div class="container">
    <a class="navbar-brand fw-bold" href="#home"><span class="brand-mark">M</span> MSE <span class="brand-light">CARS</span></a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mainNav" aria-controls="mainNav" aria-expanded="false" aria-label="Toggle navigation"><span class="navbar-toggler-icon"></span></button>
    <div class="collapse navbar-collapse" id="mainNav">
      <ul class="navbar-nav ms-auto align-items-lg-center gap-lg-3">
        <li class="nav-item"><a class="nav-link active" href="#home">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
        <li class="nav-item"><a class="nav-link" href="#products">Products</a></li>
        <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
        <li class="nav-item"><button class="btn btn-outline-light cart-button" data-bs-toggle="modal" data-bs-target="#cartModal"><i class="bi bi-bag"></i> Cart <span id="cartCount" class="cart-count">0</span></button></li>
      </ul>
    </div>
  </div>
</nav>

<header id="home" class="hero-section">
  <div class="hero-overlay"></div>
  <div class="container hero-content">
    <p class="eyebrow"><span></span> DRIVE YOUR NEXT CHAPTER</p>
    <h1>Find the car<br><em>that moves you.</em></h1>
    <p class="hero-copy">Discover standout performance, timeless design, and everyday comfort — all in one place.</p>
    <a class="btn btn-accent btn-lg" href="#products">Explore our cars <i class="bi bi-arrow-up-right"></i></a>
    <div class="hero-note"><i class="bi bi-shield-check"></i> Curated selection · Clear pricing · Easy inquiries</div>
  </div>
  <div class="hero-bottom container"><span>01 / 04</span><span>THE RASCELITO'S MSE COLLECTION</span></div>
</header>

<section id="about" class="about-section section-pad">
  <div class="container">
    <div class="row align-items-center g-5">
      <div class="col-lg-5">
        <p class="section-kicker">WHO WE ARE</p>
        <h2 class="section-title">More than a car.<br><em>It's your next move.</em></h2>
      </div>
      <div class="col-lg-7">
        <p class="about-copy">Welcome to <strong>MSE CARS</strong>, Looking for your next car? Browse different styles, compare prices side-by-side, and find a ride that actually fits what you need. <strong>basta rasi, sulit!</strong>

</p>
        <div class="row g-3 mt-3">
          <div class="col-sm-4"><div class="stat-box"><strong>100</strong><span>Car listings</span></div></div>
          <div class="col-sm-4"><div class="stat-box"><strong>4</strong><span>Easy sections</span></div></div>
          <div class="col-sm-4"><div class="stat-box"><strong>1</strong><span>Place to explore</span></div></div>
        </div>
        <p class="small text-secondary mt-3 mb-0">Note: This is a sample school project storefront. Prices and listings are for demonstration only, char char lang sa ni</p>
      </div>
    </div>
  </div>
</section>

<section id="products" class="products-section section-pad">
  <div class="container">
    <div class="d-flex flex-column flex-lg-row justify-content-between align-items-lg-end gap-3 mb-4">
      <div><p class="section-kicker">THE COLLECTION</p><h2 class="section-title mb-0">Explore our <em>cars.</em></h2></div>
      <div class="product-tools">
        <div class="input-group search-box"><span class="input-group-text"><i class="bi bi-search"></i></span><input id="searchInput" type="search" class="form-control" placeholder="Search cars..." aria-label="Search cars"></div>
        <select id="sortSelect" class="form-select" aria-label="Sort products"><option value="default">Sort: Featured</option><option value="low">Price: Low to high</option><option value="high">Price: High to low</option><option value="az">Name: A to Z</option></select>
      </div>
    </div>
    <div class="d-flex justify-content-between align-items-center mb-3"><span class="results-label"><span id="resultCount">100</span> VEHICLES</span><span class="small text-secondary">Prices in Philippine pesos (₱)</span></div>
    <div id="productGrid" class="row g-4"></div>
    <div id="emptyState" class="text-center py-5 d-none"><i class="bi bi-car-front display-4 text-secondary"></i><h3 class="h5 mt-3">No cars found</h3><p class="text-secondary">Try another search term.</p></div>
  </div>
</section>

<section id="contact" class="contact-section section-pad">
  <div class="container">
    <div class="row align-items-center g-4">
      <div class="col-lg-7"><p class="section-kicker">LET'S TALK CARS</p><h2 class="section-title">Your next drive<br><em>starts here.</em></h2><p class="contact-copy">Have a question about a listing? Send us a message and include the car name you're interested in.</p></div>
      <div class="col-lg-5"><div class="contact-card"><div class="contact-line"><i class="bi bi-envelope"></i><div><small>EMAIL</small><strong>rascelito13@gmail.com</strong></div></div><div class="contact-line"><i class="bi bi-geo-alt"></i><div><small>LOCATION</small><strong>Bugo Trinitas, Cagayan de Oro City</strong></div></div><a class="btn btn-accent w-100 mt-3" href="mailto:rascelito13@gmail.com.example?subject=MSE%20CARS%20Inquiry">Send an inquiry <i class="bi bi-arrow-up-right"></i></a><small class="text-secondary d-block mt-2"></small></div></div>
    </div>
  </div>
</section><img />

<footer class="footer"><div class="container d-flex flex-column flex-md-row justify-content-between gap-2"><span class="fw-bold">MSE CARS</span><span>© 2026 MSE CARS. School project demonstration.</span><a href="#home">Back to top ↑</a></div></footer>

<div class="modal fade" id="detailsModal" tabindex="-1" aria-hidden="true"><div class="modal-dialog modal-dialog-centered"><div class="modal-content detail-modal"><div class="modal-header border-0"><h5 class="modal-title" id="detailsTitle">Car details</h5><button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body" id="detailsBody"></div></div></div></div>
<div class="modal fade" id="cartModal" tabindex="-1" aria-hidden="true"><div class="modal-dialog modal-dialog-centered"><div class="modal-content detail-modal"><div class="modal-header border-0"><h5 class="modal-title">Your saved cars</h5><button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal" aria-label="Close"></button></div><div class="modal-body" id="cartItems"><p class="text-secondary">Your cart is empty.</p></div><div class="modal-footer border-0"><button class="btn btn-outline-light" data-bs-dismiss="modal">Continue browsing</button><a class="btn btn-accent" href="#contact" data-bs-dismiss="modal">Inquire now</a></div></div></div></div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<script src="script.js"></script>
</body>
</html>
