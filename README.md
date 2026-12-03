
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Personal portfolio of a web developer. Explore my skills, projects and services.">
<title>Your Name | Web Developer Portfolio</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

:root {
    --bg: #080b16;
    --card: #111729;
    --purple: #a78bfa;
    --blue: #60a5fa;
    --text: #f8fafc;
    --muted: #9ca9bd;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 85px;
}

body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    line-height: 1.7;
}

a {
    text-decoration: none;
    color: inherit;
}

.container {
    width: 88%;
    max-width: 1150px;
    margin: auto;
}

header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(8,11,22,.92);
    backdrop-filter: blur(14px);
    border-bottom: 1px solid #20283b;
}

nav {
    min-height: 75px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 23px;
    font-weight: 800;
    color: var(--purple);
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 28px;
}

.nav-links a {
    color: var(--muted);
    font-size: 14px;
    transition: .3s;
}

.nav-links a:hover {
    color: var(--purple);
}

.menu-btn {
    display: none;
    background: none;
    border: 0;
    color: white;
    font-size: 27px;
    cursor: pointer;
}

.hero {
    min-height: 610px;
    display: flex;
    align-items: center;
    position: relative;
    overflow: hidden;
}

.hero::before {
    content: "";
    position: absolute;
    width: 450px;
    height: 450px;
    background: #7c3aed;
    opacity: .13;
    filter: blur(130px);
    right: 0;
    top: 30px;
    border-radius: 50%;
}

.hero-content {
    position: relative;
    z-index: 1;
    max-width: 750px;
    padding: 90px 0;
}

.tag {
    display: inline-block;
    border: 1px solid #42346b;
    background: #17142b;
    color: var(--purple);
    border-radius: 30px;
    padding: 7px 16px;
    font-size: 13px;
    margin-bottom: 25px;
}

.hero h1 {
    font-size: clamp(38px, 7vw, 68px);
    line-height: 1.13;
    margin-bottom: 22px;
    letter-spacing: -2px;
}

.gradient {
    background: linear-gradient(90deg, #a78bfa, #60a5fa);
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
}

.hero p {
    color: var(--muted);
    font-size: 17px;
    max-width: 610px;
    margin-bottom: 30px;
}

.buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
}

.btn {
    display: inline-block;
    padding: 12px 24px;
    border-radius: 9px;
    font-weight: 600;
    font-size: 14px;
    transition: .3s;
}

.primary {
    background: linear-gradient(90deg,#7c3aed,#4f46e5);
    color: white;
}

.secondary {
    border: 1px solid #39445d;
    color: white;
}

.btn:hover {
    transform: translateY(-4px);
    opacity: .88;
}

section {
    padding: 95px 0;
}

.section-title {
    text-align: center;
    margin-bottom: 48px;
}

.section-title h2 {
    font-size: 36px;
    margin-bottom: 10px;
}

.section-title p {
    color: var(--muted);
}

.about-grid {
    display: grid;
    grid-template-columns: 1.2fr .8fr;
    gap: 40px;
    align-items: center;
}

.about-text {
    color: var(--muted);
}

.about-text h3 {
    font-size: 25px;
    color: white;
    margin-bottom: 18px;
}

.about-box {
    padding: 30px;
    border: 1px solid #29344c;
    background: var(--card);
    border-radius: 16px;
}

.about-box h3 {
    margin-bottom: 15px;
}

.about-box p {
    color: var(--muted);
    margin-bottom: 10px;
}

.skills-grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 18px;
}

.skill {
    background: var(--card);
    border: 1px solid #29344c;
    padding: 25px;
    border-radius: 13px;
    transition: .3s;
}

.skill:hover {
    transform: translateY(-6px);
    border-color: var(--purple);
}

.skill h3 {
    color: var(--purple);
    margin-bottom: 8px;
}

.skill p {
    font-size: 14px;
    color: var(--muted);
}

.projects-grid {
    display: grid;
    grid-template-columns: repeat(2,1fr);
    gap: 25px;
}

.project {
    background: var(--card);
    border: 1px solid #29344c;
    border-radius: 16px;
    padding: 30px;
    transition: .3s;
}

.project:hover {
    transform: translateY(-7px);
    border-color: var(--purple);
}

.project-icon {
    font-size: 35px;
    margin-bottom: 17px;
}

.project h3 {
    font-size: 21px;
    margin-bottom: 10px;
}

.project p {
    color: var(--muted);
    font-size: 14px;
    margin-bottom: 18px;
}

.tech {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 22px;
}

.tech span {
    color: var(--purple);
    background: #211d39;
    padding: 5px 10px;
    border-radius: 5px;
    font-size: 12px;
}

.project-link {
    color: var(--blue);
    font-size: 14px;
    font-weight: 600;
}

.contact-box {
    max-width: 720px;
    margin: auto;
    padding: 40px;
    text-align: center;
    background: var(--card);
    border: 1px solid #29344c;
    border-radius: 18px;
}

.contact-box p {
    color: var(--muted);
    margin: 15px 0 25px;
}

.socials {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
    margin-top: 25px;
}

.socials a {
    border: 1px solid #39445d;
    padding: 9px 17px;
    border-radius: 8px;
    color: var(--purple);
}

footer {
    border-top: 1px solid #20283b;
    text-align: center;
    padding: 25px;
    color: var(--muted);
    font-size: 13px;
}

.reveal {
    opacity: 0;
    transform: translateY(25px);
    transition: opacity .7s, transform .7s;
}

.reveal.show {
    opacity: 1;
    transform: translateY(0);
}

@media(max-width:768px) {
    .menu-btn {
        display: block;
    }

    .nav-links {
        display: none;
        position: absolute;
        top: 75px;
        left: 0;
        width: 100%;
        background: #111729;
        flex-direction: column;
        padding: 25px;
        gap: 20px;
    }

    .nav-links.active {
        display: flex;
    }

    .about-grid,
    .projects-grid {
        grid-template-columns: 1fr;
    }

    .skills-grid {
        grid-template-columns: repeat(2,1fr);
    }

    section {
        padding: 70px 0;
    }

    .hero {
        min-height: 520px;
    }
}

@media(max-width:480px) {
    .skills-grid {
        grid-template-columns: 1fr;
    }

    .section-title h2 {
        font-size: 29px;
    }

    .contact-box {
        padding: 25px;
    }

    .hero h1 {
        letter-spacing: -1px;
    }
}

@media(prefers-reduced-motion:reduce) {
    html { scroll-behavior: auto; }
    *, *::before, *::after {
        animation-duration: .01ms !important;
        transition-duration: .01ms !important;
    }
    .reveal {
        opacity: 1;
        transform: none;
    }
}
</style>
</head>

<body>

<header>
    <nav class="container">
        <a href="#home" class="logo">&lt;Portfolio/&gt;</a>

        <button class="menu-btn" id="menuBtn"
                aria-label="Toggle navigation"
                aria-expanded="false">☰</button>

        <div class="nav-links" id="navLinks">
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>
</header>

<main>
<section class="hero container" id="home">
    <div class="hero-content reveal show">
        <span class="tag">● Available for opportunities</span>

        <h1>
            Hi, I'm <span class="gradient">Your Name</span><br>
            Web Developer.
        </h1>

        <p>
            I design and develop modern, responsive and
            user-friendly websites. I love turning creative
            ideas into real digital experiences.
        </p>

        <div class="buttons">
            <a href="#projects" class="btn primary">Explore My Work ↗</a>
            <a href="#contact" class="btn secondary">Let's Connect</a>
        </div>
    </div>
</section>

<section id="about">
    <div class="container">
        <div class="section-title reveal">
            <h2>About <span class="gradient">Me</span></h2>
            <p>Get to know me and what I do.</p>
        </div>

        <div class="about-grid reveal">
            <div class="about-text">
                <h3>Building digital experiences that matter.</h3>
                <p>
                    Hello! I'm a passionate web development enthusiast
                    interested in creating beautiful and functional
                    websites. I enjoy solving problems, learning
                    technologies and building projects that make
                    people's lives easier.
                </p>
                <br>
                <p>
                    My goal is to become a skilled full-stack developer
                    and work on meaningful real-world projects.
                </p>
            </div>

            <div class="about-box">
                <h3>Quick Information</h3>
                <p>👨‍💻 Role: Web Developer</p>
                <p>📍 Location: Your City, India</p>
                <p>🎯 Focus: Full Stack Development</p>
                <p>💡 Interest: Building Web Applications</p>
            </div>
        </div>
    </div>
</section>

<section id="skills">
    <div class="container">
        <div class="section-title reveal">
            <h2>My <span class="gradient">Skills</span></h2>
            <p>Technologies and tools I work with.</p>
        </div>

        <div class="skills-grid">
            <div class="skill reveal">
                <h3>HTML5</h3>
                <p>Creating structured and semantic web pages.</p>
            </div>

            <div class="skill reveal">
                <h3>CSS3</h3>
                <p>Modern styling, responsive layouts and animations.</p>
            </div>

            <div class="skill reveal">
                <h3>JavaScript</h3>
                <p>Building interactive website experiences.</p>
            </div>

            <div class="skill reveal">
                <h3>React.js</h3>
                <p>Developing reusable frontend components.</p>
            </div>

            <div class="skill reveal">
                <h3>Node.js</h3>
                <p>Learning backend development and APIs.</p>
            </div>

            <div class="skill reveal">
                <h3>MongoDB</h3>
                <p>Working with database concepts and data storage.</p>
            </div>
        </div>
    </div>
</section>

<section id="projects">
    <div class="container">
        <div class="section-title reveal">
            <h2>Featured <span class="gradient">Projects</span></h2>
            <p>Some projects I have built or am developing.</p>
        </div>

        <div class="projects-grid">

            <div class="project reveal">
                <div class="project-icon">🌐</div>
                <h3>Personal Portfolio</h3>
                <p>
                    A modern personal portfolio website to showcase
                    skills, projects and professional information.
                </p>
                <div class="tech">
                    <span>HTML</span>
                    <span>CSS</span>
                    <span>JavaScript</span>
                </div>
                <a class="project-link"
                   href="https://github.com/yourusername"
                   target="_blank" rel="noopener">
                   View Source Code ↗
                </a>
            </div>

            <div class="project reveal">
                <div class="project-icon">📋</div>
                <h3>Task Management System</h3>
                <p>
                    A task management application to organize,
                    track and manage everyday activities.
                </p>
                <div class="tech">
                    <span>React</span>
                    <span>Node.js</span>
                    <span>MongoDB</span>
                </div>
                <a class="project-link"
                   href="https://github.com/yourusername"
                   target="_blank" rel="noopener">
                   View Source Code ↗
                </a>
            </div>

            <div class="project reveal">
                <div class="project-icon">🌤️</div>
                <h3>Weather Application</h3>
                <p>
                    A weather application displaying weather
                    information using an external API.
                </p>
                <div class="tech">
                    <span>HTML</span>
                    <span>CSS</span>
                    <span>API</span>
                </div>
                <a class="project-link"
                   href="https://github.com/yourusername"
                   target="_blank" rel="noopener">
                   View Source Code ↗
                </a>
            </div>

            <div class="project reveal">
                <div class="project-icon">🛒</div>
                <h3>E-commerce Website</h3>
                <p>
                    An online shopping interface with product
                    cards, navigation and responsive design.
                </p>
                <div class="tech">
                    <span>React</span>
                    <span>CSS</span>
                    <span>JavaScript</span>
                </div>
                <a class="project-link"
                   href="https://github.com/yourusername"
                   target="_blank" rel="noopener">
                   View Source Code ↗
                </a>
            </div>

        </div>
    </div>
</section>

<section id="contact">
    <div class="container">
        <div class="section-title reveal">
            <h2>Let's <span class="gradient">Connect</span></h2>
            <p>Have a project or opportunity? Let's talk.</p>
        </div>

        <div class="contact-box reveal">
            <h2>Let's build something great together.</h2>
            <p>
                I'm interested in web development projects,
                collaborations and career opportunities.
            </p>

            <a class="btn primary"
               href="mailto:your-email@example.com">
               Send Me an Email ↗
            </a>

            <div class="socials">
                <a href="https://github.com/yourusername"
                   target="_blank" rel="noopener">GitHub</a>

                <a href="https://linkedin.com/in/yourusername"
                   target="_blank" rel="noopener">LinkedIn</a>
            </div>
        </div>
    </div>
</section>
</main>

<footer>
    <p>© <span id="year"></span> Your Name. Designed with ❤️</p>
</footer>

<script>
const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", () => {
    const isOpen = navLinks.classList.toggle("active");
    menuBtn.setAttribute("aria-expanded", isOpen);
    menuBtn.textContent = isOpen ? "✕" : "☰";
});

document.querySelectorAll(".nav-links a").forEach(link => {
    link.addEventListener("click", () => {
        navLinks.classList.remove("active");
        menuBtn.setAttribute("aria-expanded", "false");
        menuBtn.textContent = "☰";
    });
});

document.getElementById("year").textContent =
    new Date().getFullYear();

const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add("show");
            observer.unobserve(entry.target);
        }
    });
}, { threshold: 0.12 });

document.querySelectorAll(".reveal:not(.show)").forEach(item => {
    observer.observe(item);
});
</script>

</body>
</html>
