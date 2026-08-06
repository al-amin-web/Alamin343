<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio | Home</title>

    <style>
        
        *{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#f5f5f5;
    color:#333;
}

header{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 10%;
    background:#0d47a1;
    color:white;
    position:sticky;
    top:0;
}

.logo h2{
    color:white;
}

nav ul{
    display:flex;
    list-style:none;
}

nav ul li{
    margin-left:20px;
}

nav ul li a{
    color:white;
    text-decoration:none;
}

.active{
    color:#FFD54F;
}

.menu-btn{
    display:none;
    cursor:pointer;
    font-size:30px;
}

.hero{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:80px 10%;
    flex-wrap:wrap;
}

.hero-text{
    flex:1;
}

.hero-text h1{
    font-size:50px;
}

.hero-text span{
    color:#0d47a1;
}

.hero-text h3{
    color:#ff5722;
    margin:20px 0;
}

.hero-text p{
    margin-bottom:20px;
    line-height:1.7;
}

.btn{
    padding:12px 30px;
    background:#0d47a1;
    color:white;
    text-decoration:none;
    border-radius:5px;
}

.hero-image{
    flex:1;
    text-align:center;
}

.hero-image img{
    width:320px;
    border-radius:50%;
    box-shadow:0 0 20px rgba(0,0,0,.3);
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    padding:50px 10%;
}

.card{
    background:white;
    padding:30px;
    text-align:center;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,.2);
    transition:.4s;
}

.card:hover{
    transform:translateY(-10px);
}

.card a{
    display:inline-block;
    margin-top:15px;
    color:#0d47a1;
    text-decoration:none;
    font-weight:bold;
}

footer{
    background:#0d47a1;
    color:white;
    text-align:center;
    padding:20px;
}

#topBtn{
    position:fixed;
    bottom:20px;
    right:20px;
    padding:12px;
    display:none;
    cursor:pointer;
}

@media(max-width:768px){

.hero{
    flex-direction:column;
    text-align:center;
}

nav ul{
    display:none;
    flex-direction:column;
    background:#0d47a1;
    width:100%;
}

nav ul.show{
    display:flex;
}

.menu-btn{
    display:block;
}

.hero-image img{
    margin-top:30px;
}

}
    </style>
</head>
<body>

<header>

    <div class="logo">
        <h2>MyPortfolio</h2>
    </div>

    <nav>
        <ul id="menu">
            <li><a href="index.html" class="active">Home</a></li>
            <li><a href="about.html">About</a></li>
            <li><a href="skills.html">Skills</a></li>
            <li><a href="projects.html">Projects</a></li>
            <li><a href="certificates.html">Certificates</a></li>
            <li><a href="media.html">Audio & Video</a></li>
            <li><a href="gallery.html">Gallery</a></li>
            <li><a href="resume.html">Resume</a></li>
            <li><a href="contact.html">Contact</a></li>
            <li><a href="feedback.html">Feedback</a></li>
        </ul>

        <div class="menu-btn" onclick="toggleMenu()">
            ☰
        </div>

    </nav>

</header>

<section class="hero">

    <div class="hero-text">

        <h1>Hello, I'm <span>Your Name</span></h1>

        <h3 id="typing"></h3>

        <p>
            Welcome to my personal portfolio website.
            Here you can learn about me, my projects,
            certificates, skills and more.
        </p>

        <a href="contact.html" class="btn">
            Contact Me
        </a>

    </div>

    <div class="hero-image">

        <img src="images/profile.jpg" alt="Profile">

    </div>

</section>

<section class="cards">

    <div class="card">

        <h2>About Me</h2>

        <p>
            Learn more about my education,
            interests and background.
        </p>

        <a href="about.html">Read More</a>

    </div>

    <div class="card">

        <h2>Projects</h2>

        <p>
            View some of the projects
            I have completed.
        </p>

        <a href="projects.html">View Projects</a>

    </div>

    <div class="card">

        <h2>Certificates</h2>

        <p>
            Browse through my academic
            and professional certificates.
        </p>

        <a href="certificates.html">Open</a>

    </div>

</section>

<footer>

<p>

© 2026 My Portfolio | Designed with HTML, CSS & JavaScript

</p>

</footer>

<button onclick="topFunction()" id="topBtn">

↑

</button>

<script src="js/script.js"></script>

</body>
</html>    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio | Home</title>
    <style>
        
        *{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

  </style>
