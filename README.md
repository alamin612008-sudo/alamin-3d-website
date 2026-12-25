
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ALAMIN | 3D Portfolio</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 background:#070817;color:white;
 font-family:Arial,sans-serif;
 overflow-x:hidden;
}
header{
 display:flex;justify-content:space-between;
 align-items:center;padding:22px 8%;
 position:sticky;top:0;background:#070817ee;
 z-index:10;backdrop-filter:blur(15px);
}
.logo{font-size:26px;font-weight:bold;color:#00eaff}
nav a{color:white;text-decoration:none;margin-left:18px}
.hero{
 min-height:90vh;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;text-align:center;padding:40px 20px;
}
.orb{
 width:190px;height:190px;border-radius:50%;
 background:radial-gradient(circle at 30% 25%,white,#00eaff 20%,#5424e8 55%,#080817 80%);
 box-shadow:0 0 35px #00eaff,0 0 100px #682aff;
 animation:float 4s ease-in-out infinite;
}
@keyframes float{
 50%{transform:translateY(-25px) rotateY(180deg)}
}
h1{
 font-size:clamp(40px,9vw,75px);
 margin:30px 0 15px;
 background:linear-gradient(90deg,#00eaff,#a855f7,#fff);
 background-clip:text;color:transparent;
}
.hero p{color:#b7bdd5;font-size:18px;line-height:1.7}
.btn{
 display:inline-block;margin-top:28px;padding:14px 28px;
 background:linear-gradient(90deg,#00eaff,#8b5cf6);
 color:#050817;border-radius:30px;
 text-decoration:none;font-weight:bold;
}
section{padding:75px 8%;text-align:center}
h2{font-size:32px;color:#00eaff;margin-bottom:28px}
.card{
 background:linear-gradient(145deg,#171a35,#0d1025);
 border:1px solid #343b67;
 padding:30px;border-radius:22px;
 max-width:650px;margin:18px auto;
 box-shadow:0 15px 35px #0008;
 transition:.4s;
}
.card:hover{transform:perspective(700px) rotateX(5deg) translateY(-8px);border-color:#00eaff}
.card p{color:#c5c8dd;line-height:1.8}
.skills{display:flex;justify-content:center;flex-wrap:wrap;gap:12px}
.skills span{
 padding:13px 20px;border-radius:15px;
 background:#171a35;border:1px solid #555b91;
 color:#00eaff;
}
footer{padding:30px;text-align:center;color:#aaa;border-top:1px solid #292b48}
@media(max-width:600px){
 header{padding:18px 5%}
 nav a{margin-left:8px;font-size:12px}
 section{padding:55px 6%}
}
</style>
</head>
<body>
<header>
 <div class="logo">ALAMIN.</div>
 <nav>
  <a href="#about">About</a>
  <a href="#skills">Skills</a>
  <a href="#contact">Contact</a>
 </nav>
</header>

<div class="hero">
 <div class="orb"></div>
 <h1>I'M ALAMIN</h1>
 <p>WELCOME TO MY DIGITAL WORLD</p>
 <p>Dream Big. Create Something Amazing.</p>
 <a class="btn" href="#about">EXPLORE MY WORLD</a>
</div>

<section id="about">
 <h2>ABOUT ME</h2>
 <div class="card">
  <h3>Hello, I'm Alamin 👋</h3>
  <p>I'm learning web development and building my future through creativity and technology.</p>
 </div>
</section>

<section id="skills">
 <h2>MY SKILLS</h2>
 <div class="skills">
  <span>HTML</span><span>CSS</span>
  <span>JavaScript</span><span>Creative Design</span>
 </div>
</section>

<section id="projects">
 <h2>MY PROJECTS</h2>
 <div class="card">
  <h3>My First Website 🚀</h3>
  <p>My personal 3D portfolio website.</p>
 </div>
</section>

<section id="contact">
 <h2>CONTACT ME</h2>
 <div class="card">
  <p>Thanks for visiting my website!</p>
  <a class="btn" href="mailto:your@email.com">EMAIL ME</a>
 </div>
</section>

<footer>© 2026 ALAMIN | All Rights Reserved</footer>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ALAMIN | 3D Portfolio</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 background:#070817;color:white;
 font-family:Arial,sans-serif;
 overflow-x:hidden;
}
header{
 display:flex;justify-content:space-between;
 align-items:center;padding:22px 8%;
 position:sticky;top:0;background:#070817ee;
 z-index:10;backdrop-filter:blur(15px);
}
.logo{font-size:26px;font-weight:bold;color:#00eaff}
nav a{color:white;text-decoration:none;margin-left:18px}
.hero{
 min-height:90vh;display:flex;
 flex-direction:column;justify-content:center;
 align-items:center;text-align:center;padding:40px 20px;
}
.orb{
 width:190px;height:190px;border-radius:50%;
 background:radial-gradient(circle at 30% 25%,white,#00eaff 20%,#5424e8 55%,#080817 80%);
 box-shadow:0 0 35px #00eaff,0 0 100px #682aff;
 animation:float 4s ease-in-out infinite;
}
@keyframes float{
 50%{transform:translateY(-25px) rotateY(180deg)}
}
h1{
 font-size:clamp(40px,9vw,75px);
 margin:30px 0 15px;
 background:linear-gradient(90deg,#00eaff,#a855f7,#fff);
 background-clip:text;color:transparent;
}
.hero p{color:#b7bdd5;font-size:18px;line-height:1.7}
.btn{
 display:inline-block;margin-top:28px;padding:14px 28px;
 background:linear-gradient(90deg,#00eaff,#8b5cf6);
 color:#050817;border-radius:30px;
 text-decoration:none;font-weight:bold;
}
section{padding:75px 8%;text-align:center}
h2{font-size:32px;color:#00eaff;margin-bottom:28px}
.card{
 background:linear-gradient(145deg,#171a35,#0d1025);
 border:1px solid #343b67;
 padding:30px;border-radius:22px;
 max-width:650px;margin:18px auto;
 box-shadow:0 15px 35px #0008;
 transition:.4s;
}
.card:hover{transform:perspective(700px) rotateX(5deg) translateY(-8px);border-color:#00eaff}
.card p{color:#c5c8dd;line-height:1.8}
.skills{display:flex;justify-content:center;flex-wrap:wrap;gap:12px}
.skills span{
 padding:13px 20px;border-radius:15px;
 background:#171a35;border:1px solid #555b91;
 color:#00eaff;
}
footer{padding:30px;text-align:center;color:#aaa;border-top:1px solid #292b48}
@media(max-width:600px){
 header{padding:18px 5%}
 nav a{margin-left:8px;font-size:12px}
 section{padding:55px 6%}
}
</style>
</head>
<body>
<header>
 <div class="logo">ALAMIN.</div>
 <nav>
  <a href="#about">About</a>
  <a href="#skills">Skills</a>
  <a href="#contact">Contact</a>
 </nav>
</header>

<div class="hero">
 <div class="orb"></div>
 <h1>I'M ALAMIN</h1>
 <p>WELCOME TO MY DIGITAL WORLD</p>
 <p>Dream Big. Create Something Amazing.</p>
 <a class="btn" href="#about">EXPLORE MY WORLD</a>
</div>

<section id="about">
 <h2>ABOUT ME</h2>
 <div class="card">
  <h3>Hello, I'm Alamin 👋</h3>
  <p>I'm learning web development and building my future through creativity and technology.</p>
 </div>
</section>

<section id="skills">
 <h2>MY SKILLS</h2>
 <div class="skills">
  <span>HTML</span><span>CSS</span>
  <span>JavaScript</span><span>Creative Design</span>
 </div>
</section>

<section id="projects">
 <h2>MY PROJECTS</h2>
 <div class="card">
  <h3>My First Website 🚀</h3>
  <p>My personal 3D portfolio website.</p>
 </div>
</section>

<section id="contact">
 <h2>CONTACT ME</h2>
 <div class="card">
  <p>Thanks for visiting my website!</p>
  <a class="btn" href="mailto:your@email.com">EMAIL ME</a>
 </div>
</section>

<footer>© 2026 ALAMIN | All Rights Reserved</footer>
</body>
</html>
# alamin-3d-website
Premium 3D Personal Website
