# EXP-01-PORTFOLIO---MODERN-WEB

## Name: INFANT JESUS S

## Reg No: 212224240058

## Date: 02.02.2026

## AIM :

To create a Portfolio using HTML and CSS.

## ALGORITHM :

### STEP 1

Create an HTML file (index.html)

### STEP 2

Create a CSS file (style.css)

### STEP 3

Include a navigation bar with links to different sections.

### STEP 4

Add structured sections for introduction, about, projects, and contact details.

### STEP 5

Define global styles for fonts, colors, and layout.

### STEP 6

Style the header, navigation bar, and sections.

### STEP 7

Use Flexbox or CSS Grid for layout design.

### STEP 8

Add hover effects and transitions for interactivity.

### STEP 9

Add Images and Media.

### STEP 10

Use optimized images for a professional look.

### STEP 11

Open the HTML file in a browser to check layout and functionality.

### STEP 12

Fix styling issues and refine content placement.

### STEP 13

Deploy the Portfolio.

### STEP 14

Upload to GitHub Pages for free hosting.

## PROGRAM:


## index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Yuvarani T| Portfolio</title>
  <link rel="stylesheet" href="style.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap">
  <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</head>
<body>
  <header>
    <div class="navbar">
    <div class="nav-left">Yuvarani T</div>
    <div class="nav-center">
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#qualification">Qualification</a>
      <a href="#projects">Projects</a>
      <a href="#certificates">Certificates</a>
      <a href="#contact">Contact-Me</a>
    </div>
    <div class="nav-right">
      <button class="toggle-theme">☀️</button>
    </div>
    </div>
  </header>

  <section class="hero">
    <div class="hero-text">
      <h2>Hi, I'm <span>Yuvarani T</span></h2>
      <p class="subtitle">Computer Science and IoT Engineering Student</p>
      <p>Computer Science Engineer | IoT Enthusiast | Data Analyst | Cloud Computing</p>
      <p class="description">
        A third-year undergraduate engineering student at Saveetha Engineering College, Chennai, passionate about IoT, AI, and smart systems.
      </p>
      <a href="#contact" class="btn">Contact me <i class="fas fa-arrow-right"></i></a>
    </div>
  </section>

  <section class="section" id="about">
    <h2>About Me</h2>
    <p>      I am a passionate and dedicated undergraduate student pursuing a B.E. in Computer Science Engineering (Internet of Things) at Saveetha Engineering College, Chennai, with a CGPA of 8.6 (2022–2026). With a keen interest in integrating smart technology into real-world applications, I specialize in IoT systems, machine learning, and cloud computing. <br><br>
             I have hands-on experience in building projects like smart irrigation, face detection, fraud detection using ML, and AI-based applications. My goal is to contribute to innovative tech-driven solutions that positively impact society. 
             I’m also an active participant in hackathons and technical events, always eager to learn and grow.I love building smart systems and solving real-world problems using tech.
    </p>
  </section>

  <section class="section" id="education">
    <h2>Academic Background</h2>
    <p><strong>Saveetha Engineering College, Chennai</strong></p>
    <p>B.E. CSE (IoT), 2022–2026 | GPA: 8.6</p>
  </section>

  <!-- Skills Section -->
  <section class="section" id="skills">
  <h2>Skills</h2>
  <ul class="item-list">
    <li><strong>Programming Languages:</strong> Python, C, HTML, Java</li>
    <li><strong>Cloud Platforms:</strong> AWS, Google Cloud, Things-Speak</li>
    <li><strong>Databases:</strong> MongoDB, SQL</li>
    <li><strong>Tools & Technologies:</strong> OpenCV, IoT, FastAPI, Git</li>
    <li><strong>Soft Skills:</strong> Problem-solving, Communication, Time Management, Teamwork</li>
  </ul>
  </section>

  <!-- Projects Section -->
  <section class="section" id="projects">
  <h2>Projects</h2>
  <div class="project-container">

    <!-- Project 1 -->
    <div class="project-card">
      <img src="C:\Users\thula\OneDrive\Documents\portfolio\images\chatbot.png" alt="Healthcare Chatbot">
      <h3>AI-Based Healthcare Chatbot</h3>
      <p>Smart chatbot for basic medical support using NLP and ML.</p>
      <button class="details-button" onclick="toggleDetails('project1')">See Details</button>
      <div class="project-details" id="project1">
        <p>This chatbot assists users by analyzing symptoms and giving initial medical advice using machine learning and natural language processing. Built with Python, Flask, and healthcare datasets.</p>
      </div>
    </div>

    <!-- Project 2 -->
    <div class="project-card">
      <img src="C:\Users\thula\OneDrive\Documents\portfolio\images\nav.jpg" alt="Nav Tamil App">
      <h3>Nav Tamil (Airport Assistant)</h3>
      <p>Helps Tamil-speaking travelers navigate the airport.</p>
      <button class="details-button" onclick="toggleDetails('project2')">See Details</button>
      <div class="project-details" id="project2">
        <p>NavTamil is a bilingual app offering flight status, live chat, weather, voice commands, and maps, all in Tamil and English. Developed with HTML, JavaScript, and React, with real-time APIs.</p>
      </div>
    </div>

    <!-- Project 3 -->
    <div class="project-card">
      <img src="C:\Users\thula\OneDrive\Documents\portfolio\images\online.png" alt="Fraud Detection System">
      <h3>Fraud Detection System</h3>
      <p>Detects fake online transactions using ML.</p>
      <button class="details-button" onclick="toggleDetails('project3')">See Details</button>
      <div class="project-details" id="project3">
        <p>A machine learning model that analyzes transaction data to detect fraud. Integrated into a web app where users can test and visualize transaction security in real-time.</p>
      </div>
    </div>

    <!-- Project 4 -->
    <div class="project-card">
      <img src="C:\Users\thula\OneDrive\Documents\portfolio\images\face.png" alt="Face Detection">
      <h3>Face Detection</h3>
      <p>Facial recognition system using OpenCV.</p>
      <button class="details-button" onclick="toggleDetails('project4')">See Details</button>
      <div class="project-details" id="project4">
        <p>Real-time face detection and recognition using Python, OpenCV, and Haar Cascade classifiers. Can be integrated into security systems or smart authentication.</p>
      </div>
    </div>

    <!-- Project 5 -->
    <div class="project-card">
      <img src="C:\Users\thula\OneDrive\Documents\portfolio\images\water.png" alt="Smart Fire & Irrigation System">
      <h3>Fire & Irrigation Automation</h3>
      <p>IoT systems for safety and smart farming.</p>
      <button class="details-button" onclick="toggleDetails('project5')">See Details</button>
      <div class="project-details" id="project5">
        <p>Built with sensors, microcontrollers, and actuators to detect fire and automate irrigation. Ideal for precision farming and safety automation using IoT frameworks.</p>
      </div>
    </div>

  </div>
  </section>



  <section class="section" id="certifications">
  <h2>Certifications</h2>
  <ul class="cert-list">
    <li>AWS Certified Cloud Practitioner</li>
    <li>Google Cloud Associate Cloud Engineer</li>
    <li>AI and Big Data in IoT</li>
    <li>MongoDB for Students</li>
    <li>Cybersecurity for Everyone</li>
    <li>DevOps – Infosys Springboard</li>
    <li>Generative AI for Everyone</li>
    <li>Introduction to Public Speaking – Coursera</li>
  </ul>
  </section>
  <!-- Contact Section -->
  <section class="section" id="contact">
  <h2>Contact Me</h2>
  <div class="contact-container">
    <form class="contact-form" action="mailto:your-email@example.com" method="post" enctype="text/plain">
      <input type="text" name="name" placeholder="Your Name" required>
      <input type="email" name="email" placeholder="Your Email" required>
      <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
      <button type="submit">Send Message</button>
    </form>
    <div class="contact-info">
      <p><strong>Email:</strong> tyuvarani8@gmail.com</p>
      <p><strong>Phone:</strong> +91 6383257380</p>
      <p><strong>Location:</strong> Chennai, India</p>
    </div>
  </div>
  </section>


  <section class="section" id="cv">
    <h2>Download CV</h2>
    <a href="resume.pdf" download class="btn">Download PDF</a>
  </section>

  <footer>
    <p>&copy; 2025 Yuvarani T. All rights reserved.</p>
  </footer>
</body>
</html>

```
## CSS
```
/* =========================================
   STYLE.CSS - TYLER DURDEN AESTHETIC
   ========================================= */

/* Import Fonts */
@import url('https://fonts.googleapis.com/css2?family=Anton&family=Inter:wght@300;400;600&display=swap');

/* Variables */
:root {
    --bg-color: #050505;       /* Deep Black */
    --text-color: #ffffff;     /* White */
    --acc<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gokul Sharan | Portfolio</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Anton&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">

    <style>
        /* =========================================
           CSS RESET & BASE STYLES
           ========================================= */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        :root {
            --bg-color: #050505;
            --text-color: #ffffff;
            --accent-gray: #888888;
            --font-display: 'Anton', sans-serif;
            --font-body: 'Inter', sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: var(--font-body);
            overflow-x: hidden;
            line-height: 1.6;
        }

        a {
            text-decoration: none;
            color: inherit;
            transition: all 0.3s ease;
        }

        /* =========================================
           UTILITY CLASSES
           ========================================= */
        .container {
            width: 88%;
            max-width: 1000px;
            margin: 0 auto;
            padding: 80px 0;
        }

        .section-title {
            font-family: var(--font-display);
            font-size: 4rem;
            text-transform: uppercase;
            margin-bottom: 40px;
            letter-spacing: 2px;
            border-bottom: 2px solid #222;
            padding-bottom: 10px;
        }

        /* =========================================
           HERO SECTION (HOME)
           ========================================= */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .hero-title {
            font-family: var(--font-display);
            font-size: clamp(3rem, 11vw, 8rem); /* Responsive Giant Text */
            text-transform: uppercase;
            line-height: 0.9;
            letter-spacing: -2px;
            margin-bottom: 20px;
            white-space: nowrap;
        }

        .hero-image-frame {
            width: 100%;
            max-width: 700px;
            aspect-ratio: 16/9;
            background-color: #111;
            margin-bottom: 30px;
            overflow: hidden;
            position: relative;
            /* The Gritty Filter Effect */
            filter: grayscale(100%) contrast(1.1) brightness(0.9);
            border: 1px solid #222;
        }

        .hero-image-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .hero-nav {
            display: flex;
            gap: 40px;
            margin-bottom: 30px;
        }

        .hero-nav a {
            font-size: 1.1rem;
            text-transform: uppercase;
            letter-spacing: 3px;
            font-weight: 400;
        }

        .hero-nav a:hover {
            color: var(--accent-gray);
            text-decoration: line-through;
        }

        .tagline {
            font-size: 0.85rem;
            color: var(--accent-gray);
            text-transform: uppercase;
            letter-spacing: 4px;
        }

        /* =========================================
           ABOUT SECTION
           ========================================= */
        .about-text {
            font-size: 1.5rem;
            max-width: 800px;
            color: #ccc;
            line-height: 1.8;
            font-weight: 300;
        }

        .about-text strong {
            color: #fff;
            font-weight: 600;
        }

        /* =========================================
           WORK SECTION
           ========================================= */
        .work-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }

        .project-card {
            background: #111;
            aspect-ratio: 1/1;
            position: relative;
            overflow: hidden;
            border: 1px solid #222;
            cursor: pointer;
        }

        .project-card:hover img {
            transform: scale(1.05);
            opacity: 0.5;
        }

        .project-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            filter: grayscale(100%);
            transition: transform 0.5s ease, opacity 0.5s ease;
        }

        .project-info {
            position: absolute;
            bottom: 20px;
            left: 20px;
            pointer-events: none;
        }

        .project-title {
            font-family: var(--font-display);
            font-size: 2rem;
            text-transform: uppercase;
            color: #fff;
        }

        .project-cat {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #aaa;
        }

        /* =========================================
           CONTACT SECTION
           ========================================= */
        .contact-area {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .email-link {
            font-family: var(--font-display);
            font-size: clamp(2rem, 5vw, 4rem);
            text-transform: uppercase;
            color: #fff;
            border-bottom: 1px solid transparent;
        }

        .email-link:hover {
            color: #aaa;
            border-bottom: 1px solid #aaa;
        }

        .socials {
            display: flex;
            gap: 20px;
            margin-top: 20px;
        }

        .socials a {
            font-size: 1rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            border: 1px solid #333;
            padding: 10px 20px;
        }

        .socials a:hover {
            background: #fff;
            color: #000;
        }

        /* =========================================
           FOOTER
           ========================================= */
        footer {
            text-align: center;
            padding: 40px 0;
            border-top: 1px solid #111;
            margin-top: 80px;
            font-size: 0.75rem;
            color: #444;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        /* Mobile Adjustments */
        @media (max-width: 768px) {
            .hero-nav {
                flex-direction: column;
                gap: 15px;
            }
            .section-title {
                font-size: 2.5rem;
            }
        }
    </style>
</head>
<body>

    <section class="hero" id="home">
        <div class="container">
            <h1 class="hero-title">GOKUL SHARAN</h1>
            
            <div class="hero-image-frame">
                <img src="your-image.jpg" alt="Gokul Sharan Portrait">
            </div>

            <nav class="hero-nav">
                <a href="#about">About</a>
                <a href="#work">Work</a>
                <a href="#contact">Contact</a>
            </nav>

            <p class="tagline">Minimalist. Artist. Nihilist.</p>
        </div>
    </section>

    <section class="container" id="about">
        <h2 class="section-title">Who am I?</h2>
        <p class="about-text">
            I am a creator operating in the shadows of the digital realm. My work strips away the unnecessary, focusing only on raw structure and function. 
            <br><br>
            <strong>I do not design for comfort. I design for impact.</strong>
            <br><br>
            Like a copy of a copy, the web is full of noise. I am here to bring the silence. Based in Chennai, I specialize in web aesthetics that challenge the norm.
        </p>
    </section>

    <section class="container" id="work">
        <h2 class="section-title">Selected Works</h2>
        <div class="work-grid">
            <div class="project-card">
                <img src="https://images.unsplash.com/photo-1480796927426-f609979314bd?q=80&w=1000&auto=format&fit=crop" alt="Project 1">
                <div class="project-info">
                    <h3 class="project-title">Project Mayhem</h3>
                    <span class="project-cat">Web Design</span>
                </div>
            </div>

            <div class="project-card">
                <img src="https://images.unsplash.com/photo-1517487881594-2787fef5ebf7?q=80&w=1000&auto=format&fit=crop" alt="Project 2">
                <div class="project-info">
                    <h3 class="project-title">Paper Street</h3>
                    <span class="project-cat">Branding</span>
                </div>
            </div>

            <div class="project-card">
                <img src="https://images.unsplash.com/photo-1550684848-fac1c5b4e853?q=80&w=1000&auto=format&fit=crop" alt="Project 3">
                <div class="project-info">
                    <h3 class="project-title">Zero Hour</h3>
                    <span class="project-cat">Development</span>
                </div>
            </div>
             <div class="project-card">
                <img src="https://images.unsplash.com/photo-1494438639946-1ebd1d20bf85?q=80&w=1000&auto=format&fit=crop" alt="Project 4">
                <div class="project-info">
                    <h3 class="project-title">Soap Co.</h3>
                    <span class="project-cat">Product</span>
                </div>
            </div>
        </div>
    </section>

    <section class="container" id="contact">
        <h2 class="section-title">Get In Touch</h2>
        <div class="contact-area">
            <p style="color: #888; margin-bottom: 10px;">READY TO BURN IT ALL DOWN?</p>
            <a href="mailto:gokztechz@gmail.com" class="email-link">GOKZTECHZ@GMAIL.COM</a>
            
            <div class="socials">
                <a href="#">Instagram</a>
                <a href="#">Twitter</a>
                <a href="#">LinkedIn</a>
            </div>
        </div>
    </section>

    <footer>
        &copy; 2025 Gokul Sharan. All Rights Reserved.
    </footer>

</body>
</html>ent-gray: #888888;    /* Muted Gray */
    --font-display: 'Anton', sans-serif;
    --font-body: 'Inter', sans-serif;
}

/* Base Reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background-color: var(--bg-color);
    color: var(--text-color);
    font-family: var(--font-body);
    overflow-x: hidden;
    line-height: 1.6;
}

a {
    text-decoration: none;
    color: inherit;
    transition: all 0.3s ease;
}

/* =========================================
   UTILITY CLASSES
   ========================================= */
.container {
    width: 88%;
    max-width: 1000px;
    margin: 0 auto;
    padding: 80px 0;
}

.section-title {
    font-family: var(--font-display);
    font-size: 4rem;
    text-transform: uppercase;
    margin-bottom: 40px;
    letter-spacing: 2px;
    border-bottom: 2px solid #222;
    padding-bottom: 10px;
}

/* =========================================
   HERO SECTION (HOME)
   ========================================= */
.hero {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.hero-title {
    font-family: var(--font-display);
    font-size: clamp(3rem, 11vw, 8rem); /* Responsive Giant Text */
    text-transform: uppercase;
    line-height: 0.9;
    letter-spacing: -2px;
    margin-bottom: 20px;
    white-space: nowrap;
}

.hero-image-frame {
    width: 100%;
    max-width: 700px;
    aspect-ratio: 16/9;
    background-color: #111;
    margin-bottom: 30px;
    overflow: hidden;
    position: relative;
    /* The Gritty Filter Effect */
    filter: grayscale(100%) contrast(1.1) brightness(0.9);
    border: 1px solid #222;
}

.hero-image-frame img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

.hero-nav {
    display: flex;
    gap: 40px;
    margin-bottom: 30px;
}

.hero-nav a {
    font-size: 1.1rem;
    text-transform: uppercase;
    letter-spacing: 3px;
    font-weight: 400;
}

.hero-nav a:hover {
    color: var(--accent-gray);
    text-decoration: line-through;
}

.tagline {
    font-size: 0.85rem;
    color: var(--accent-gray);
    text-transform: uppercase;
    letter-spacing: 4px;
}

/* =========================================
   ABOUT SECTION
   ========================================= */
.about-text {
    font-size: 1.5rem;
    max-width: 800px;
    color: #ccc;
    line-height: 1.8;
    font-weight: 300;
}

.about-text strong {
    color: #fff;
    font-weight: 600;
}

/* =========================================
   WORK SECTION
   ========================================= */
.work-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
}

.project-card {
    background: #111;
    aspect-ratio: 1/1;
    position: relative;
    overflow: hidden;
    border: 1px solid #222;
    cursor: pointer;
}

.project-card:hover img {
    transform: scale(1.05);
    opacity: 0.5;
}

.project-card img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    filter: grayscale(100%);
    transition: transform 0.5s ease, opacity 0.5s ease;
}

.project-info {
    position: absolute;
    bottom: 20px;
    left: 20px;
    pointer-events: none;
}

.project-title {
    font-family: var(--font-display);
    font-size: 2rem;
    text-transform: uppercase;
    color: #fff;
    margin-bottom: 5px;
}

.project-cat {
    font-size: 0.8rem;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: #aaa;
}

/* =========================================
   CONTACT SECTION
   ========================================= */
.contact-area {
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.email-link {
    font-family: var(--font-display);
    font-size: clamp(2rem, 5vw, 4rem);
    text-transform: uppercase;
    color: #fff;
    border-bottom: 1px solid transparent;
}

.email-link:hover {
    color: #aaa;
    border-bottom: 1px solid #aaa;
}

.socials {
    display: flex;
    gap: 20px;
    margin-top: 20px;
}

.socials a {
    font-size: 1rem;
    text-transform: uppercase;
    letter-spacing: 2px;
    border: 1px solid #333;
    padding: 10px 20px;
    color: #fff;
}

.socials a:hover {
    background: #fff;
    color: #000;
}

/* =========================================
   FOOTER
   ========================================= */
footer {
    text-align: center;
    padding: 40px 0;
    border-top: 1px solid #111;
    margin-top: 80px;
    font-size: 0.75rem;
    color: #444;
    text-transform: uppercase;
    letter-spacing: 2px;
}

/* =========================================
   MEDIA QUERIES (RESPONSIVE)
   ========================================= */
@media (max-width: 768px) {
    .hero-nav {
        flex-direction: column;
        gap: 15px;
    }
    
    .section-title {
        font-size: 2.5rem;
    }
    
    .container {
        width: 90%;
        padding: 60px 0;
    }
}
```


## OUTPUT:

<img width="2013" height="1792" alt="Gemini_Generated_Image_vulhaqvulhaqvulh" src="https://github.com/user-attachments/assets/2067c020-1945-462e-a7cb-d2f0231ac23a" />










## RESULT:
The program for creating Portfolio using HTML and CSS is executed successfully.
