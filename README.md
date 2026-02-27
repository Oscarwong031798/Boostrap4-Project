<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Awesome Site</title>
  <!-- Bootstrap 4 CSS -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
</head>
<body>

  <!-- Navbar -->
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <a class="navbar-brand" href="#">My Awesome Site</a>
    <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" 
      aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav ml-auto">
           <li class="nav-item active"><a class="nav-link" href="#">Home</a></li>
           <li class="nav-item"><a class="nav-link" href="#">Portfolio</a></li>
           <li class="nav-item"><a class="nav-link" href="#">Blog</a></li>
           <li class="nav-item"><a class="nav-link" href="#">Contact</a></li>
      </ul>
    </div>
  </nav>

  <!-- Hero Section with Image -->
  <div class="container mt-4">
    <div class="row align-items-center">
      <div class="col-md-6">
        <h2>Hi! Let's Learn Web Development Together!</h2>
        <p>This is my first Bootstrap website. I’m practicing layouts, buttons, and cards! Explore the layout and features!</p>
        <button class="btn btn-info">Start Exploring</button>
      </div>
      <div class="col-md-6">
        <img src="https://via.placeholder.com/500x300.png?text=Hero+Image" 
             class="img-fluid rounded" alt="Hero Image">
      </div>
    </div>
  </div>

  <!-- About Section -->
  <div class="container mt-5">
    <div class="row">
      <div class="col-md-12 text-center">
        <h3>It's Oscar</h3>
        <p>Hello! My name is Oscar but, you can call me Miko. That's way more cooler, right? I’m exploring HTML, CSS, and Bootstrap. This project is my first step toward building real websites! EXPLORE WITH ME! LEARN WITH ME! Let's have fun together.</p>
      </div>
    </div>
  </div>

  <!-- Services Section with Images -->
  <div class="container mt-5">
    <div class="row">
      <div class="col-md-4">
        <div class="card mb-3">
          <img src="https://via.placeholder.com/350x200.png?text=Service+1" class="card-img-top" alt="Service 1">
          <div class="card-body">
            <h5 class="card-title">Service One</h5>
            <p class="card-text">This is a description of a service or feature you offer.</p>
            <button class="btn btn-success">Learn More</button>
          </div>
        </div>
      </div>
      <div class="col-md-4">
        <div class="card mb-3">
          <img src="https://via.placeholder.com/350x200.png?text=Service+2" class="card-img-top" alt="Service 2">
          <div class="card-body">
            <h5 class="card-title">Web Design</h5>
            <p class="card-text">I can create responsive and attractive websites using HTML, CSS, and Bootstrap.</p>
            <button class="btn btn-warning">View Details</button>
          </div>
        </div>
      </div>
      <div class="col-md-4">
        <div class="card mb-3">
          <img src="https://via.placeholder.com/350x200.png?text=Service+3" class="card-img-top" alt="Service 3">
          <div class="card-body">
            <h5 class="card-title">Service Three</h5>
            <p class="card-text">Cards are flexible and easy to use with Bootstrap 4.</p>
            <button class="btn btn-success">Learn More</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <footer class="bg-dark text-white text-center py-3 mt-5">
    &copy; 2026 My Awesome Site. All rights reserved.
  </footer>

  <!-- Bootstrap 4 JS and dependencies -->
  <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
