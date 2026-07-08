<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pixel Marketing Studio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

body{
background:#f7f9fc;
color:#333;
line-height:1.6;
}

header{
background:#fff;
padding:18px 8%;
display:flex;
justify-content:space-between;
align-items:center;
position:sticky;
top:0;
box-shadow:0 2px 10px rgba(0,0,0,.08);
z-index:999;
}

.logo{
font-size:28px;
font-weight:700;
color:#4f46e5;
}

nav a{
margin-left:25px;
text-decoration:none;
color:#444;
font-weight:500;
}

.hero{
padding:80px 8%;
display:flex;
align-items:center;
justify-content:space-between;
flex-wrap:wrap;
}

.hero-text{
max-width:550px;
}

.hero h1{
font-size:50px;
color:#1e293b;
margin-bottom:20px;
}

.hero p{
font-size:18px;
color:#555;
margin-bottom:30px;
}

.btn{
display:inline-block;
background:#4f46e5;
color:white;
padding:14px 28px;
text-decoration:none;
border-radius:8px;
font-weight:600;
transition:.3s;
}

.btn:hover{
background:#3730a3;
}

.hero-image img{
width:500px;
max-width:100%;
}

section{
padding:70px 8%;
}

.section-title{
text-align:center;
font-size:36px;
margin-bottom:50px;
color:#1e293b;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:white;
padding:30px;
border-radius:15px;
box-shadow:0 8px 20px rgba(0,0,0,.08);
transition:.3s;
}

.card:hover{
transform:translateY(-8px);
}

.card h3{
margin-bottom:15px;
color:#4f46e5;
}

.about{
display:flex;
align-items:center;
gap:60px;
flex-wrap:wrap;
}

.about img{
width:450px;
max-width:100%;
border-radius:15px;
}

.about-text{
flex:1;
}

.testimonials{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:25px;
}

.testimonial{
background:white;
padding:25px;
border-radius:12px;
box-shadow:0 6px 15px rgba(0,0,0,.08);
}

.contact{
background:#4f46e5;
color:white;
text-align:center;
padding:60px 8%;
}

.contact h2{
margin-bottom:20px;
}

footer{
background:#1f2937;
color:#ccc;
text-align:center;
padding:20px;
}

@media(max-width:768px){

.hero{
text-align:center;
}

.hero h1{
font-size:38px;
}

.hero{
justify-content:center;
}

}

</style>

</head>

<body>

<header>

<div class="logo">Pixel Marketing Studio</div>

<nav>
<a href="#services">Services</a>
<a href="#about">About</a>
<a href="#testimonials">Testimonials</a>
<a href="#contact">Contact</a>
</nav>

</header>

<section class="hero">

<div class="hero-text">

<h1>Grow Your Brand with Creative Digital Marketing</h1>

<p>
At Pixel Marketing Studio, we help businesses attract more customers
through innovative digital marketing strategies, social media campaigns,
branding, and creative content.
</p>

<a href="#contact" class="btn">Get Started</a>

</div>

<div class="hero-image">

<img src="https://images.unsplash.com/photo-1552664730-d307ca884978?w=900" alt="Marketing Team">

</div>

</section>

<section id="services">

<h2 class="section-title">Our Services</h2>

<div class="cards">

<div class="card">
<h3>📈 Digital Marketing</h3>
<p>Comprehensive marketing strategies that drive measurable business growth.</p>
</div>

<div class="card">
<h3>📱 Social Media</h3>
<p>Create engaging campaigns across Facebook, Instagram, LinkedIn, and X.</p>
</div>

<div class="card">
<h3>🎨 Branding</h3>
<p>Build memorable brand identities that connect with your audience.</p>
</div>

<div class="card">
<h3>📧 Email Campaigns</h3>
<p>Create and automate email marketing campaigns that convert subscribers into customers.</p>
</div>

</div>

</section>

<section id="about">

<div class="about">

<img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=900" alt="Team">

<div class="about-text">

<h2 class="section-title" style="text-align:left;">About Us</h2>

<p>
Pixel Marketing Studio is a creative agency dedicated to helping startups,
small businesses, and enterprises grow their online presence through
innovative marketing solutions and data-driven campaigns.
</p>

<br>

<p>
Our mission is to transform ideas into successful digital experiences that
deliver measurable results.
</p>

</div>

</div>

</section>

<section id="testimonials">

<h2 class="section-title">What Our Clients Say</h2>

<div class="testimonials">

<div class="testimonial">
⭐⭐⭐⭐⭐
<p><br>
"Pixel Marketing Studio completely transformed our online presence. Their campaigns delivered outstanding results."
</p>

<br>
<b>- Sarah Williams</b>

</div>

<div class="testimonial">

⭐⭐⭐⭐⭐

<p><br>
"Professional, creative, and highly responsive. We saw a significant increase in customer engagement."
</p>

<br>

<b>- Michael Brown</b>

</div>

<div class="testimonial">

⭐⭐⭐⭐⭐

<p><br>

"The team exceeded our expectations with innovative marketing ideas and excellent execution."

</p>

<br>

<b>- Emily Davis</b>

</div>

</div>

</section>

<section id="contact" class="contact">

<h2>Let's Grow Your Business Together</h2>

<p>
Ready to elevate your brand? Get in touch with our team today.
</p>

<br>

<a href="mailto:hello@pixelmarketingstudio.com" class="btn">
Contact Us
</a>

</section>

<footer>

© 2026 Pixel Marketing Studio. All Rights Reserved.

</footer>

<!-- ===================================================== -->
<!-- Paste your Mailchimp Popup Script Here                -->
<!-- Example: Mailchimp Embedded or Popup JavaScript Code  -->
<!-- ===================================================== -->

</body>
</html>
