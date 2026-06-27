<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Atlas Studios | Cinematic Real Estate Media</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #0F0F0F;
    color: #FFFFFF;
}

/* NAV */
nav {
    display: flex;
    justify-content: space-between;
    padding: 20px 60px;
    align-items: center;
}

nav h1 {
    font-size: 18px;
    letter-spacing: 4px;
    font-weight: 300;
}

nav a {
    color: #FFFFFF;
    margin-left: 20px;
    text-decoration: none;
    font-size: 14px;
}

/* HERO */
.hero {
    height: 90vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 0 20px;
}

.hero h2 {
    font-size: 50px;
    letter-spacing: 6px;
    margin: 0;
}

.hero p {
    font-size: 16px;
    margin-top: 20px;
    color: #A0A0A0;
    max-width: 600px;
}

.btn {
    margin-top: 30px;
    padding: 12px 25px;
    border: 1px solid #C8A24C;
    color: #C8A24C;
    text-decoration: none;
    font-size: 14px;
    letter-spacing: 2px;
}

/* SECTIONS */
.section {
    padding: 80px 15%;
}

.section h3 {
    font-size: 28px;
    letter-spacing: 3px;
    margin-bottom: 20px;
}

.section p {
    color: #A0A0A0;
    line-height: 1.6;
}

/* PACKAGES */
.packages {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.card {
    border: 1px solid #222;
    padding: 20px;
}

.card h4 {
    color: #C8A24C;
    font-size: 18px;
}

.price {
    font-size: 20px;
    margin: 10px 0;
}

/* FOOTER */
footer {
    text-align: center;
    padding: 40px;
    color: #666;
    font-size: 12px;
}

/* RESPONSIVE */
@media(max-width: 900px){
    .packages {
        grid-template-columns: 1fr;
    }

    nav {
        flex-direction: column;
    }

    .hero h2 {
        font-size: 32px;
    }
}
</style>

</head>

<body>

<!-- NAV -->
<nav>
    <h1>ATLAS STUDIOS</h1>
    <div>
        <a href="#services">Services</a>
        <a href="#packages">Packages</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<!-- HERO -->
<section class="hero">
    <h2>ELEVATING EVERY PERSPECTIVE</h2>
    <p>
        Cinematic real estate media and aerial visuals for properties that deserve to stand out.
        Luxury photography. Drone imagery. Story-driven visuals.
    </p>
    <a class="btn" href="#contact">Book a Shoot</a>
</section>

<!-- SERVICES -->
<section class="section" id="services">
    <h3>SERVICES</h3>
    <p>
        Real estate photography, aerial drone visuals, and cinematic property video production.
        Designed to elevate how properties are seen, marketed, and remembered.
    </p>
</section>

<!-- PACKAGES -->
<section class="section" id="packages">
    <h3>PACKAGES</h3>

    <div class="packages">

        <div class="card">
            <h4>ESSENTIAL LISTING</h4>
            <div class="price">$150 – $200</div>
            <p>Photography + drone photos + basic editing. Fast delivery.</p>
        </div>

        <div class="card">
            <h4>SIGNATURE LISTING</h4>
            <div class="price">$250 – $350</div>
            <p>Full photography + drone + advanced editing. Most popular.</p>
        </div>

        <div class="card">
            <h4>CINEMATIC ELITE</h4>
            <div class="price">$400 – $550</div>
            <p>Full photo set + drone + cinematic video + premium editing.</p>
        </div>

    </div>
</section>

<!-- ABOUT -->
<section class="section">
    <h3>ABOUT ATLAS STUDIOS</h3>
    <p>
        Atlas Studios is a Montreal-based visual media company specializing in cinematic real estate photography and drone production.
        We focus on quality, storytelling, and luxury presentation.
    </p>
</section>

<!-- CONTACT -->
<section class="section" id="contact">
    <h3>CONTACT</h3>
    <p>Email: atlasstudios.contact@gmail.com</p>
    <p>Montreal, Quebec</p>
    <a class="btn" href="#">Request a Quote</a>
</section>

<!-- FOOTER -->
<footer>
    © Atlas Studios — Cinematic Real Estate Media
</footer>

</body>
</html>
