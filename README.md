<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>krishna  College</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f4f6f9;
}

/* Navbar */
.navbar {
    background: #002147;
    color: white;
    padding: 15px 40px;
    display: flex;
    justify-content: space-between;
}

.navbar h2 {
    color: #ffd700;
}

.navbar a {
    color: white;
    margin-left: 20px;
    text-decoration: none;
}

/* Hero */
.hero {
    background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)),
                url('https://images.unsplash.com/photo-1562774053-701939374585');
    background-size: cover;
    color: white;
    text-align: center;
    padding: 80px 20px;
}

/* Section */
.section {
    padding: 40px;
    text-align: center;
}

.section h2 {
    margin-bottom: 20px;
    color: #002147;
}

/* Cards */
.card-container {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

.card {
    background: white;
    padding: 20px;
    width: 250px;
    border-radius: 10px;
    box-shadow: 0 5px 10px rgba(0,0,0,0.1);
}

/* Footer */
.footer {
    background: #002147;
    color: white;
    text-align: center;
    padding: 15px;
}
</style>
</head>

<body>

<!-- Navbar -->
<div class="navbar">
    <h2>krishna College</h2>
    <div>
        <a href="#">Home</a>
        <a href="#">Courses</a>
        <a href="#">Vision</a>
        <a href="#">Contact</a>
    </div>
</div>

<!-- Hero -->
<div class="hero">
    <h1>Welcome to krishna College</h1>
    <p>Empowering Students for a Better Future</p>
</div>

<!-- Vision -->
<div class="section">
    <h2>Vision</h2>
    <p>To become a center of excellence in education and research.</p>
</div>

<!-- Mission -->
<div class="section">
    <h2>Mission</h2>
    <p>To provide quality education, develop skills, and promote innovation.</p>
</div>

<!-- Program Outcomes -->
<div class="section">
    <h2>Program Specific Outcomes</h2>
    <div class="card-container">
        <div class="card">Strong technical knowledge</div>
        <div class="card">Problem-solving skills</div>
        <div class="card">Industry readiness</div>
    </div>
</div>

<!-- Courses -->
<div class="section">
    <h2>Courses Offered</h2>
    <div class="card-container">
        <div class="card">BCA</div>
        <div class="card">B.Tech</div>
        <div class="card">MBA</div>
        <div class="card">BBA</div>
    </div>
</div>

<!-- Recruiters -->
<div class="section">
    <h2>Top Recruiters</h2>
    <div class="card-container">
        <div class="card">TCS</div>
        <div class="card">Infosys</div>
        <div class="card">Wipro</div>
        <div class="card">Accenture</div>
    </div>
</div>

<!-- Footer -->
<div class="footer">
    <p>© 2026 krishna College | All Rights Reserved</p>
</div>

</body>
</html>







