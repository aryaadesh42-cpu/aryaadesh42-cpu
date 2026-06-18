<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ARYA ADESH | Portfolio</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: 'Segoe UI', sans-serif;
}

body{
    background:#0b1020;
    color:white;
    line-height:1.6;
}

.container{
    width:90%;
    max-width:1200px;
    margin:auto;
}

header{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    background:linear-gradient(135deg,#0b1020,#121c3b);
}

.hero h1{
    font-size:4rem;
    margin-bottom:15px;
}

.hero h2{
    color:#00d4ff;
    margin-bottom:20px;
}

.hero p{
    max-width:700px;
    margin:auto;
    color:#ccc;
    margin-bottom:30px;
}

.btn{
    display:inline-block;
    padding:12px 28px;
    margin:10px;
    border-radius:50px;
    text-decoration:none;
    font-weight:600;
    transition:0.3s;
}

.primary{
    background:#00d4ff;
    color:#000;
}

.primary:hover{
    background:#00b8de;
}

.secondary{
    border:1px solid #00d4ff;
    color:#00d4ff;
}

.secondary:hover{
    background:#00d4ff;
    color:#000;
}

section{
    padding:80px 0;
}

.section-title{
    text-align:center;
    margin-bottom:50px;
    font-size:2.2rem;
}

.about{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:40px;
}

.code-box{
    background:#121a33;
    padding:25px;
    border-radius:15px;
    overflow:auto;
    color:#00ff99;
}

.skills{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.skill-card{
    background:#121a33;
    padding:25px;
    border-radius:15px;
    transition:.3s;
}

.skill-card:hover{
    transform:translateY(-5px);
}

.skill-card h3{
    color:#00d4ff;
    margin-bottom:15px;
}

.skill-card ul{
    list-style:none;
}

.skill-card li{
    margin-bottom:8px;
}

.projects{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:25px;
}

.project-card{
    background:#121a33;
    padding:25px;
    border-radius:15px;
}

.project-card h3{
    margin-bottom:10px;
    color:#00d4ff;
}

.contact{
    text-align:center;
}

.contact a{
    color:#00d4ff;
    text-decoration:none;
}

footer{
    text-align:center;
    padding:25px;
    border-top:1px solid rgba(255,255,255,0.1);
    color:#aaa;
}

@media(max-width:768px){
    .hero h1{
        font-size:2.5rem;
    }

    .about{
        grid-template-columns:1fr;
    }
}
</style>
</head>

<body>

<header>
    <div class="hero container">
        <h1>Shivaraju H N</h1>
        <h2>Full Stack Developer & AI Enthusiast</h2>

        <p>
            Passionate about building AI-powered applications, scalable web
            solutions, and automation tools that solve real-world problems.
        </p>

        <a href="#projects" class="btn primary">View Projects</a>
        <a href="#contact" class="btn secondary">Contact Me</a>
    </div>
</header>

<section id="about">
    <div class="container">
        <h2 class="section-title">About Me</h2>

        <div class="about">
            <div>
                <p>
                    I am a Full Stack Developer focused on creating modern,
                    scalable, and impactful software solutions. My interests
                    include AI applications, web development, automation,
                    cloud technologies, and product engineering.
                </p>
            </div>

            <div class="code-box">
<pre>
class ShivarajuHN:
    def __init__(self):
        self.role = "Full Stack Developer"
        self.focus = [
            "AI Apps",
            "Web Development",
            "Automation"
        ]
        self.goal = "Build impactful software"
</pre>
            </div>
        </div>
    </div>
</section>

<section id="skills">
    <div class="container">
        <h2 class="section-title">Skills</h2>

        <div class="skills">

            <div class="skill-card">
                <h3>Frontend</h3>
                <ul>
                    <li>HTML5</li>
                    <li>CSS3</li>
                    <li>JavaScript</li>
                    <li>React.js</li>
                    <li>Vue.js</li>
                </ul>
            </div>

            <div class="skill-card">
                <h3>Backend</h3>
                <ul>
                    <li>Python</li>
                    <li>Node.js</li>
                    <li>Django</li>
                    <li>REST APIs</li>
                </ul>
            </div>

            <div class="skill-card">
                <h3>Database</h3>
                <ul>
                    <li>MySQL</li>
                    <li>MongoDB</li>
                    <li>PostgreSQL</li>
                </ul>
            </div>

            <div class="skill-card">
                <h3>Cloud & DevOps</h3>
                <ul>
                    <li>AWS</li>
                    <li>Azure</li>
                    <li>Docker</li>
                    <li>GitHub Actions</li>
                </ul>
            </div>

            <div class="skill-card">
                <h3>AI & ML</h3>
                <ul>
                    <li>TensorFlow</li>
                    <li>Pandas</li>
                    <li>NumPy</li>
                    <li>OpenAI APIs</li>
                </ul>
            </div>

        </div>
    </div>
</section>

<section id="projects">
    <div class="container">
        <h2 class="section-title">Featured Projects</h2>

        <div class="projects">

            <div class="project-card">
                <h3>AI Powered Applications</h3>
                <p>
                    Smart applications using modern AI and automation.
                </p>
            </div>

            <div class="project-card">
                <h3>Full Stack Web Systems</h3>
                <p>
                    End-to-end scalable applications with clean architecture.
                </p>
            </div>

            <div class="project-card">
                <h3>Automation Solutions</h3>
                <p>
                    Productivity tools and workflow automation projects.
                </p>
            </div>

        </div>
    </div>
</section>

<section id="contact">
    <div class="container contact">
        <h2 class="section-title">Contact</h2>

        <p>Email: yourmail@example.com</p>
        <p>
            LinkedIn:
            <a href="<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shivaraju H N | Portfolio</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: 'Segoe UI', sans-serif;
}

body{
    background:#0b1020;
    color:white;
    line-height:1.6;
}

.container{
    width:90%;
    max-width:1200px;
    margin:auto;
}

header{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    background:linear-gradient(135deg,#0b1020,#121c3b);
}

.hero h1{
    font-size:4rem;
    margin-bottom:15px;
}

.hero h2{
    color:#00d4ff;
    margin-bottom:20px;
}

.hero p{
    max-width:700px;
    margin:auto;
    color:#ccc;
    margin-bottom:30px;
}

.btn{
    display:inline-block;
    padding:12px 28px;
    margin:10px;
    border-radius:50px;
    text-decoration:none;
    font-weight:600;
    transition:0.3s;
}

.primary{
    background:#00d4ff;
    color:#000;
}

.primary:hover{
    background:#00b8de;
}

.secondary{
    border:1px solid #00d4ff;
    color:#00d4ff;
}

.secondary:hover{
    background:#00d4ff;
    color:#000;
}

section{
    padding:80px 0;
}

.section-title{
    text-align:center;
    margin-bottom:50px;
    font-size:2.2rem;
}

.about{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:40px;
}

.code-box{
    background:#121a33;
    padding:25px;
    border-radius:15px;
    overflow:auto;
    color:#00ff99;
}

.skills{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.skill-card{
    background:#121a33;
    padding:25px;
    border-radius:15px;
    transition:.3s;
}

.skill-card:hover{
    transform:translateY(-5px);
}

.skill-card h3{
    color:#00d4ff;
    margin-bottom:15px;
}

.skill-card ul{
    list-style:none;
}

.skill-card li{
    margin-bottom:8px;
}

.projects{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:25px;
}

.project-card{
    background:#121a33;
    padding:25px;
    border-radius:15px;
}

.project-card h3{
    margin-bottom:10px;
    color:#00d4ff;
}

.contact{
    text-align:center;
}

.contact a{
    color:#00d4ff;
    text-decoration:none;
}

footer{
    text-align:center;
    padding:25px;
    border-top:1px solid rgba(255,255,255,0.1);
    color:#aaa;
}

@media(max-width:768px){
    .hero h1{
        font-size:2.5rem;
    }

    .about{
        grid-template-columns:1fr;
    }
}
</style>
</head>

<body>

<header>
    <div class="hero container">
        <h1>Shivaraju H N</h1>
        <h2>Full Stack Developer & AI Enthusiast</h2>

        <p>
            Passionate about building AI-powered applications, scalable web
            solutions, and automation tools that solve real-world problems.
        </p>

        <a href="#projects" class="btn primary">View Projects</a>
        <a href="#contact" class="btn secondary">Contact Me</a>
    </div>
</header>

<section id="about">
    <div class="container">
        <h2 class="section-title">About Me</h2>

        <div class="about">
            <div>
                <p>
                    I am a Full Stack Developer focused on creating modern,
                    scalable, and impactful software solutions. My interests
                    include AI applications, web development, automation,
                    cloud technologies, and product engineering.
                </p>
            </div>

            <div class="code-box">
<pre>
class ShivarajuHN:
    def __init__(self):
        self.role = "Full Stack Developer"
        self.focus = [
            "AI Apps",
            "Web Development",
            "Automation"
        ]
        self.goal = "Build impactful software"
</pre>
            </div>
        </div>
    </div>
</section>

<section id="skills">
    <div class="container">
        <h2 class="section-title">Skills</h2>

        <div class="skills">

            <div class="skill-card">
                <h3>Frontend</h3>
                <ul>
                    <li>HTML5</li>
                    <li>CSS3</li>
                    <li>JavaScript</li>
                    <li>React.js</li>
                    <li>Vue.js</li>
                </ul>
            </div>

            <div class="skill-card">
                <h3>Backend</h3>
                <ul>
                    <li>Python</li>
                    <li>Node.js</li>
                    <li>Django</li>
                    <li>REST APIs</li>
                </ul>
            </div>

            <div class="skill-card">
                <h3>Database</h3>
                <ul>
                    <li>MySQL</li>
                    <li>MongoDB</li>
                    <li>PostgreSQL</li>
                </ul>
            </div>

            <div class="skill-card">
                <h3>Cloud & DevOps</h3>
                <ul>
                    <li>AWS</li>
                    <li>Azure</li>
                    <li>Docker</li>
                    <li>GitHub Actions</li>
                </ul>
            </div>

            <div class="skill-card">
                <h3>AI & ML</h3>
                <ul>
                    <li>TensorFlow</li>
                    <li>Pandas</li>
                    <li>NumPy</li>
                    <li>OpenAI APIs</li>
                </ul>
            </div>

        </div>
    </div>
</section>

<section id="projects">
    <div class="container">
        <h2 class="section-title">Featured Projects</h2>

        <div class="projects">

            <div class="project-card">
                <h3>AI Powered Applications</h3>
                <p>
                    Smart applications using modern AI and automation.
                </p>
            </div>

            <div class="project-card">
                <h3>Full Stack Web Systems</h3>
                <p>
                    End-to-end scalable applications with clean architecture.
                </p>
            </div>

            <div class="project-card">
                <h3>Automation Solutions</h3>
                <p>
                    Productivity tools and workflow automation projects.
                </p>
            </div>

        </div>
    </div>
</section>

<section id="contact">
    <div class="container contact">
        <h2 class="section-title">Contact</h2>

        <p>Email: yourmail@example.com</p>
        <p>
            LinkedIn:
            <a href="https://linkedin.com/in/arya-adesh-17b6b9245" target="_blank">
                linkedin.com/in/shivaraju-hn-744823374
            </a>
        </p>
    </div>
</section>

<footer>
    © 2026 Shivaraju H N | Portfolio
</footer>

</body>
</html>4" target="_blank">
                linkedin.com/in/shivaraju-hn-744823374
            </a>
        </p>
    </div>
</section>

<footer>
 
</footer>

</body>
</html>
