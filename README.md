<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>💌 Pesan Cinta</title>
    <link rel="stylesheet" href="styles.css">
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
</head>
<body>
    <div class="container">
        <header class="header">
            <h1>💌 Pesan Cinta</h1>
            <p>Koleksi pesan cinta dan momen berharga bernuansa pink soft & maroon</p>
        </header>
        <nav class="nav">
            <button class="nav-btn active" data-section="pesan">💌 Pesan Cinta</button>
            <button class="nav-btn" data-section="galeri">📸 Momen</button>
        </nav>
        <section id="pesan" class="section active">
            <h2>💕 Pesan Cinta Untukmu</h2>
            <div id="pesanContainer"></div>
        </section>
        <section id="galeri" class="section">
            <h2>📸 Momen Bernuansa</h2>
            <div id="galeriContainer"></div>
        </section>
    </div>
    <script src="script.js"></script>
</body>
</html>
