<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import profileImg from './assets/profile.jpg'
import schoolWebsiteImg from './assets/school-website.jpg'

const isDark = ref(true)

const toggleTheme = () => {
  isDark.value = !isDark.value
  document.body.classList.toggle('light', !isDark.value)
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
}

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const handleSend = () => {
  const name = document.getElementById('cf-name')?.value.trim()
  const email = document.getElementById('cf-email')?.value.trim()
  const msg = document.getElementById('cf-message')?.value.trim()
  if (!name || !email || !msg) {
    alert('Please fill in all required fields.')
    return
  }
  const toast = document.getElementById('toast')
  toast?.classList.add('show')
  setTimeout(() => toast?.classList.remove('show'), 3500)
    ;['cf-name', 'cf-email', 'cf-subject', 'cf-message'].forEach((id) => {
      const el = document.getElementById(id)
      if (el) el.value = ''
    })
}

let cleanupFns = []

onMounted(() => {
  // Restore saved theme preference
  const saved = localStorage.getItem('theme')
  if (saved === 'light') {
    isDark.value = false
    document.body.classList.add('light')
  }

  const cursor = document.getElementById('cursor')
  const cursorRing = document.getElementById('cursorRing')
  let mx = 0
  let my = 0
  let rx = 0
  let ry = 0
  let rafId

  const onMouseMove = (e) => {
    mx = e.clientX
    my = e.clientY
    if (cursor) {
      cursor.style.left = mx + 'px'
      cursor.style.top = my + 'px'
    }
  }
  document.addEventListener('mousemove', onMouseMove)

  const animateRing = () => {
    rx += (mx - rx) * 0.12
    ry += (my - ry) * 0.12
    if (cursorRing) {
      cursorRing.style.left = rx + 'px'
      cursorRing.style.top = ry + 'px'
    }
    rafId = requestAnimationFrame(animateRing)
  }
  animateRing()

  const hoverTargets = document.querySelectorAll('a,button,.service-card,.project-card')
  const enter = () => {
    if (cursorRing) cursorRing.style.transform = 'translate(-50%,-50%) scale(1.8)'
  }
  const leave = () => {
    if (cursorRing) cursorRing.style.transform = 'translate(-50%,-50%) scale(1)'
  }
  hoverTargets.forEach((el) => {
    el.addEventListener('mouseenter', enter)
    el.addEventListener('mouseleave', leave)
  })

  const roles = ['Frontend Developer', 'UI Designer', 'Content Writer', 'Web Enthusiast']
  let ri = 0
  let ci = 0
  let deleting = false
  const typed = document.getElementById('typed-role')
  let typingTimer
  const typeLoop = () => {
    const current = roles[ri]
    if (typed) typed.textContent = deleting ? current.slice(0, ci--) : current.slice(0, ci++)
    if (!deleting && ci > current.length) {
      typingTimer = setTimeout(() => {
        deleting = true
        typeLoop()
      }, 1800)
      return
    }
    if (deleting && ci < 0) {
      deleting = false
      ri = (ri + 1) % roles.length
      ci = 0
    }
    typingTimer = setTimeout(typeLoop, deleting ? 60 : 100)
  }
  typeLoop()

  const onScroll = () => {
    const pct = (window.scrollY / (document.body.scrollHeight - window.innerHeight)) * 100
    const progress = document.getElementById('progress-bar')
    const backTop = document.getElementById('backTop')
    if (progress) progress.style.width = pct + '%'
    backTop?.classList.toggle('visible', window.scrollY > 400)

    let current = ''
    sections.forEach((s) => {
      if (window.scrollY >= s.offsetTop - 80) current = s.id
    })
    document.querySelectorAll('.nav-link').forEach((a) => {
      a.classList.toggle('active', a.getAttribute('href') === '#' + current)
    })
  }
  window.addEventListener('scroll', onScroll)

  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) e.target.classList.add('visible')
      })
    },
    { threshold: 0.15 }
  )
  document.querySelectorAll('.reveal').forEach((el) => observer.observe(el))

  const skillObs = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) {
          e.target.querySelectorAll('.skill-fill').forEach((b) => {
            b.style.width = b.dataset.width + '%'
          })
        }
      })
    },
    { threshold: 0.3 }
  )
  document.querySelectorAll('#skills').forEach((el) => skillObs.observe(el))

  const counterObs = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) {
          e.target.querySelectorAll('[data-target]').forEach((el) => {
            const target = Number(el.dataset.target)
            let count = 0
            const step = Math.max(1, Math.floor(target / 40))
            const timer = setInterval(() => {
              count = Math.min(count + step, target)
              el.textContent = count + '+'
              if (count >= target) clearInterval(timer)
            }, 40)
          })
          counterObs.unobserve(e.target)
        }
      })
    },
    { threshold: 0.4 }
  )
  document.querySelectorAll('.stats-section').forEach((el) => counterObs.observe(el))

  const sections = document.querySelectorAll('section[id]')
  onScroll()

  cleanupFns = [
    () => document.removeEventListener('mousemove', onMouseMove),
    () => window.removeEventListener('scroll', onScroll),
    () => cancelAnimationFrame(rafId),
    () => clearTimeout(typingTimer),
    () => observer.disconnect(),
    () => skillObs.disconnect(),
    () => counterObs.disconnect(),
    () =>
      hoverTargets.forEach((el) => {
        el.removeEventListener('mouseenter', enter)
        el.removeEventListener('mouseleave', leave)
      }),
  ]
})

onUnmounted(() => {
  cleanupFns.forEach((fn) => fn())
})
</script>

<template>
  <div class="cursor" id="cursor"></div>
  <div class="cursor-ring" id="cursorRing"></div>
  <div id="progress-bar"></div>
  <button id="backTop" @click="scrollToTop"><i class="bi bi-arrow-up"></i></button>
  <div class="toast-msg" id="toast"><i class="bi bi-check-circle-fill"></i> Message sent! I'll get back to you soon.
  </div>

  <nav class="navbar navbar-expand-lg navbar-dark fixed-top">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">kayy dev.</a>
      <button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#nav"><span
          class="navbar-toggler-icon"></span></button>
      <div class="collapse navbar-collapse" id="nav">
        <ul class="navbar-nav mx-auto">
          <li class="nav-item"><a class="nav-link active" href="#home">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="#services">Services</a></li>
          <li class="nav-item"><a class="nav-link" href="#skills">Skills</a></li>
          <li class="nav-item"><a class="nav-link" href="#projects">Projects</a></li>
          <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
          <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
        </ul>
        <button class="theme-toggle me-2" @click="toggleTheme" :title="isDark ? 'Switch to Light Mode' : 'Switch to Dark Mode'">
          <i :class="isDark ? 'bi bi-sun' : 'bi bi-moon-stars'"></i>
        </button>
        <a class="btn btn-custom" href="#">View Resume <i class="bi bi-download ms-1"></i></a>
      </div>
    </div>
  </nav>

  <section class="hero" id="home">
    <div class="hero-grid"></div>
    <div class="container position-relative">
      <div class="fade-up">
        <p
          style="color:var(--muted);font-size:0.85rem;letter-spacing:0.15em;text-transform:uppercase;margin-bottom:1rem;">
          👋 Welcome to my portfolio</p>
      </div>
      <div class="fade-up">
        <h1 class="fw-bold">Hi, I am <span class="highlight">Olukoya Kayode</span></h1>
      </div>
      <div class="fade-up">
        <p class="mt-3">A seasoned <span class="highlight" id="typed-role">Frontend Developer</span><span
            class="typing-cursor"></span><br />transforming ideas into stunning digital experiences.</p>
      </div>
      <div class="social mt-4 fade-up">
        <!-- github profile -->
        <a href="https://github.com/olukoyakayode95-a11y"><i class="bi bi-github"></i></a>
        <!-- gmail profile -->
        <a href="https://mail.google.com/mail/?view=cm&to=olukoyakayode95@gmail.com" target="_blank"
          rel="noopener noreferrer">
          <i class="bi bi-envelope"></i>
        </a>
        <!-- linkedin profile -->
        <a
          href="https://www.linkedin.com/in/olukoya-kayode-1a5b133ab?utm_source=share_via&utm_content=profile&utm_medium=member_android&fbclid=IwY2xjawRcEidleHRuA2FlbQIxMABicmlkETF2S05DM2dycW9YaDBST3Zwc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHu4KB4Rm9-P5cVgWVVHwWJTNwq-eQ2JE6vSjZDWmCmfGLhfuB4oKcFNkqtp1_aem_1Tk3yG-oX8FwhqOYM4fZDA"><i
            class="bi bi-linkedin"></i></a>

        <!-- twitter profile -->
        <a href="https://x.com/fwkayode"><i class="bi bi-twitter-x"></i></a>

        <!-- whatsapp profile -->
        <a href="https://wa.me/+2348085215005" target="_blank" rel="noopener noreferrer">
          <i class="bi bi-whatsapp"></i>
        </a>
      </div>
      <div class="mt-4 fade-up">
        <a href="#contact" class="btn btn-custom me-2">Hire Me <i class="bi bi-arrow-right ms-1"></i></a>
        <a href="#projects" class="btn-resume ms-2">See My Work <i class="bi bi-eye ms-1"></i></a>
      </div>
    </div>
    <div class="scroll-indicator">
      <div class="scroll-dot"></div>
      <span>SCROLL</span>
    </div>
  </section>

  <section class="stats-section reveal">
    <div class="container">
      <div class="row g-0">
        <div class="col-6 col-md-3">
          <div class="stat-item">
            <div class="stat-num" data-target="30">0</div>
            <div class="stat-label">Projects Done</div>
          </div>
        </div>
        <div class="col-6 col-md-3">
          <div class="stat-item">
            <div class="stat-num" data-target="18">0</div>
            <div class="stat-label">Happy Clients</div>
          </div>
        </div>
        <div class="col-6 col-md-3">
          <div class="stat-item">
            <div class="stat-num" data-target="3">0</div>
            <div class="stat-label">Years Experience</div>
          </div>
        </div>
        <div class="col-6 col-md-3">
          <div class="stat-item">
            <div class="stat-num" data-target="12">0</div>
            <div class="stat-label">Technologies</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="services" class="container pb-5">
    <div class="section-title reveal"><small>what i offer</small>
      <h2>My <span>Services.</span></h2>
    </div>
    <div class="row g-4">
      <div class="col-md-4 reveal">
        <div class="service-card active-card">
          <div class="num">01</div>
          <div class="icon"><i class="bi bi-code-slash"></i></div>
          <h5>Web Development</h5>
          <p>Building modern, responsive digital solutions with HTML5, CSS3, JavaScript, and Tailwind.</p>
        </div>
      </div>
      <div class="col-md-4 reveal">
        <div class="service-card">
          <div class="num">02</div>
          <div class="icon"><i class="bi bi-palette"></i></div>
          <h5>UI Design</h5>
          <p>Crafting user-centric designs that blend aesthetics and usability into smooth interfaces.</p>
        </div>
      </div>
      <div class="col-md-4 reveal">
        <div class="service-card">
          <div class="num">03</div>
          <div class="icon"><i class="bi bi-pencil"></i></div>
          <h5>Content Writing</h5>
          <p>Creating meaningful content with clarity, creativity, and purpose that communicates value.</p>
        </div>
      </div>
      <div class="col-md-4 reveal">
        <div class="service-card">
          <div class="num">04</div>
          <div class="icon"><i class="bi bi-phone"></i></div>
          <h5>Responsive Design</h5>
          <p>Pixel-perfect experiences across all screen sizes, from mobile to ultra-wide displays.</p>
        </div>
      </div>
      <div class="col-md-4 reveal">
        <div class="service-card">
          <div class="num">05</div>
          <div class="icon"><i class="bi bi-speedometer2"></i></div>
          <h5>Performance Optimization</h5>
          <p>Tuning web apps for speed, accessibility, and SEO with proven best practices.</p>
        </div>
      </div>
      <div class="col-md-4 reveal">
        <div class="service-card">
          <div class="num">06</div>
          <div class="icon"><i class="bi bi-github"></i></div>
          <h5>Version Control</h5>
          <p>Managing codebases with Git and GitHub to keep projects organized and scalable.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="skills" class="container">
    <div class="section-title reveal"><small>my stack</small>
      <h2>Technical <span>Skills.</span></h2>
    </div>
    <div class="row g-4">
      <div class="col-md-6 reveal">
        <div class="skill-item">
          <div class="skill-label"><span>HTML5</span><span class="text-cyan">95%</span></div>
          <div class="skill-bar">
            <div class="skill-fill" data-width="95"></div>
          </div>
        </div>
        <div class="skill-item">
          <div class="skill-label"><span>CSS3 / Tailwind</span><span class="text-cyan">90%</span></div>
          <div class="skill-bar">
            <div class="skill-fill" data-width="90"></div>
          </div>
        </div>
        <div class="skill-item">
          <div class="skill-label"><span>JavaScript</span><span class="text-cyan">82%</span></div>
          <div class="skill-bar">
            <div class="skill-fill" data-width="82"></div>
          </div>
        </div>
        <div class="skill-item">
          <div class="skill-label"><span>Vue.js</span><span class="text-cyan">75%</span></div>
          <div class="skill-bar">
            <div class="skill-fill" data-width="75"></div>
          </div>
        </div>
      </div>
      <div class="col-md-6 reveal">
        <div class="skill-item">
          <div class="skill-label"><span>Bootstrap</span><span class="text-cyan">92%</span></div>
          <div class="skill-bar">
            <div class="skill-fill" data-width="92"></div>
          </div>
        </div>
        <div class="skill-item">
          <div class="skill-label"><span>React</span><span class="text-cyan">68%</span></div>
          <div class="skill-bar">
            <div class="skill-fill" data-width="68"></div>
          </div>
        </div>
        <div class="skill-item">
          <div class="skill-label"><span>Git / GitHub</span><span class="text-cyan">85%</span></div>
          <div class="skill-bar">
            <div class="skill-fill" data-width="85"></div>
          </div>
        </div>
        <div class="skill-item">
          <div class="skill-label"><span>Figma</span><span class="text-cyan">78%</span></div>
          <div class="skill-bar">
            <div class="skill-fill" data-width="78"></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="projects" class="container">
    <div class="col-md-6 col-lg-4 reveal">
      <div class="project-card">
        <div class="project-thumb" style="overflow:hidden;padding:0">
            <img :src="schoolWebsiteImg" alt="School Website Project" style="width:100%;height:100%;object-fit:cover;display:block;" />
          </div>
        <div class="project-body">
          <h6 class="mb-1" style="color:var(--heading)">SCHOOL WEBSITE</h6>
          <p style="font-size:0.82rem;color:var(--muted)">A fully responsive school website built to improve
            communication, showcase school information, and enhance digital learning experience.</p>
          <div class="project-tags"><span class="tag">Vue.js</span><span class="tag">Tailwind</span></div>
          <div class="project-links"><a href="#"><i class="bi bi-github"></i></a><a href="#"><i
                class="bi bi-box-arrow-up-right"></i></a></div>
          <a href="https://ijebu-ode-grammar-school-full-proje-five.vercel.app/" target="_blank"
            class="btn btn-sm btn-outline-info">Visit Project</a>
        </div>
      </div>
    </div>
  </section>

  <section id="about" class="about-section">
    <div class="container">
      <div class="row align-items-center g-5">
        <div class="col-12 col-md-5 d-flex justify-content-center reveal">
          <div class="avatar-wrapper">
            <div class="orbit-ring"></div>
            <div class="avatar-circle">
              <img
                :src="profileImg"
                alt="Olukoya Kayode" />
            </div>
            <div class="tech-badge badge-html">5</div>
            <div class="tech-badge badge-js">JS</div>
            <div class="tech-badge badge-react">
              <svg viewBox="0 0 100 100" width="22" fill="currentColor">
                <ellipse cx="50" cy="50" rx="48" ry="18" fill="none" stroke="currentColor" stroke-width="6" />
                <ellipse cx="50" cy="50" rx="48" ry="18" fill="none" stroke="currentColor" stroke-width="6"
                  transform="rotate(60 50 50)" />
                <ellipse cx="50" cy="50" rx="48" ry="18" fill="none" stroke="currentColor" stroke-width="6"
                  transform="rotate(120 50 50)" />
                <circle cx="50" cy="50" r="8" />
              </svg>
            </div>
            <div class="tech-badge badge-css">3</div>
          </div>
        </div>
        <div class="col-12 col-md-7 reveal">
          <p class="about-label mb-1">MY BIO</p>
          <h2 class="about-title mb-4">About <span>me.</span></h2>
          <div class="bio-text">
            <p>I am a passionate frontend developer focused on building modern, responsive, and highly interactive web
              applications. I enjoy transforming ideas into fully functional digital experiences that feel smooth and
              intuitive across all devices.</p>
            <p>My journey started with curiosity about how websites work, growing into a deep interest in crafting
              interfaces with HTML, CSS, JavaScript, Vue, Bootstrap, and Tailwind.</p>
            <p>I pay strong attention to detail — layout, spacing, responsiveness, and user interaction — believing a
              good frontend makes users feel comfortable, engaged, and guided.</p>
            <div class="availability-badge"><span class="availability-dot"></span> Available for freelance work</div>
            <br /><br />
            <a href="#" class="btn-resume">View Resume <i class="bi bi-briefcase ms-1"></i></a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="testimonials" class="container">
    <div class="section-title reveal"><small>client feedback</small>
      <h2>What They <span>Say.</span></h2>
    </div>
    <div class="row g-4 pb-5">
      <div class="col-md-4 reveal">
        <div class="testimonial-card">
          <div class="quote-icon"><i class="bi bi-quote"></i></div>
          <p class="testimonial-text">"Kayode delivered beyond expectations. Our landing page conversion rate jumped by
            40% after his redesign. Clean code, beautiful UI, fast delivery."</p>
          <div class="stars">★★★★★</div>
          <div class="testimonial-author">
            <div class="author-avatar">AM</div>
            <div>
              <div class="author-name">Daniel George</div>
              <div class="author-role">CEO, Brandly Agency</div>
            </div>
          </div>
        </div>
      </div>
      <div class="col-md-4 reveal">
        <div class="testimonial-card">
          <div class="quote-icon"><i class="bi bi-quote"></i></div>
          <p class="testimonial-text">"Working with Kayode was a pleasure. He understood our vision immediately and
            translated it into a pixel-perfect, responsive interface."</p>
          <div class="stars">★★★★★</div>
          <div class="testimonial-author">
            <div class="author-avatar">TJ</div>
            <div>
              <div class="author-name">Tobi James</div>
              <div class="author-role">Product Manager, TechLag</div>
            </div>
          </div>
        </div>
      </div>
      <div class="col-md-4 reveal">
        <div class="testimonial-card">
          <div class="quote-icon"><i class="bi bi-quote"></i></div>
          <p class="testimonial-text">"Incredibly talented! He rebuilt our dashboard from scratch, made it fully
            responsive, and added beautiful micro-interactions. 10/10 recommend."</p>
          <div class="stars">★★★★★</div>
          <div class="testimonial-author">
            <div class="author-avatar">SK</div>
            <div>
              <div class="author-name">Seyi Kola</div>
              <div class="author-role">Founder, DataPulse</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="contact" class="container">
    <div class="section-title reveal"><small>get in touch</small>
      <h2>Contact <span>Me.</span></h2>
    </div>
    <div class="row g-4 pb-5">
      <div class="col-lg-7 reveal">
        <div class="contact-card">
          <h5 style="color:var(--heading);margin-bottom:1.5rem">Send a Message</h5>
          <div class="row g-3">
            <div class="col-md-6"><label class="form-label">Your Name</label><input type="text" class="form-control"
                placeholder="John Doe" id="cf-name" /></div>
            <div class="col-md-6"><label class="form-label">Email Address</label><input type="email"
                class="form-control" placeholder="john@example.com" id="cf-email" /></div>
            <div class="col-12"><label class="form-label">Subject</label><input type="text" class="form-control"
                placeholder="Project inquiry..." id="cf-subject" /></div>
            <div class="col-12"><label class="form-label">Message</label><textarea class="form-control" rows="5"
                placeholder="Tell me about your project..." id="cf-message" style="resize:none"></textarea></div>
            <div class="col-12"><button class="btn-send" @click="handleSend">Send Message <i
                  class="bi bi-send ms-2"></i></button></div>
          </div>
        </div>
      </div>
      <div class="col-lg-5 reveal">
        <div class="contact-info mt-3">
          <p style="color:var(--muted);font-size:0.9rem;margin-bottom:2rem">I'm always open to discussing new projects,
            creative ideas, or opportunities. Let's build something amazing together.</p>
          <div class="contact-info-item">
            <div class="contact-icon"><i class="bi bi-envelope"></i></div>
            <div class="contact-info-text">
              <h6>Email</h6>
              <p>olukoyakayode95@gmail.com</p>
            </div>
          </div>
          <div class="contact-info-item">
            <div class="contact-icon"><i class="bi bi-telephone"></i></div>
            <div class="contact-info-text">
              <h6>Phone</h6>
              <p>+234 808 521 5005</p>
            </div>
          </div>
          <div class="contact-info-item">
            <div class="contact-icon"><i class="bi bi-geo-alt"></i></div>
            <div class="contact-info-text">
              <h6>Location</h6>
              <p>Ijebu-Ode, Nigeria</p>
            </div>
          </div>
          <div class="contact-info-item">
            <div class="contact-icon"><i class="bi bi-clock"></i></div>
            <div class="contact-info-text">
              <h6>Response Time</h6>
              <p>Within 24 hours</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      <div class="row g-4">
        <div class="col-lg-4">
          <div class="footer-brand">kayy dev.</div>
          <p class="footer-tagline">Building beautiful, responsive digital experiences one line of code at a time.</p>
          <div class="availability-badge mt-3"><span class="availability-dot"></span> Open to opportunities</div>
          <div class="footer-social mt-3">
            <!-- github profile -->
            <a href="https://github.com/olukoyakayode95-a11y"><i class="bi bi-github"></i></a>
            <!-- gmail profile -->
            <a href="https://mail.google.com/mail/?view=cm&to=olukoyakayode95@gmail.com" target="_blank"
              rel="noopener noreferrer">
              <i class="bi bi-envelope"></i>
            </a>
            <!-- linkedin profile -->
            <a
              href="https://www.linkedin.com/in/olukoya-kayode-1a5b133ab?utm_source=share_via&utm_content=profile&utm_medium=member_android&fbclid=IwY2xjawRcEidleHRuA2FlbQIxMABicmlkETF2S05DM2dycW9YaDBST3Zwc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHu4KB4Rm9-P5cVgWVVHwWJTNwq-eQ2JE6vSjZDWmCmfGLhfuB4oKcFNkqtp1_aem_1Tk3yG-oX8FwhqOYM4fZDA"><i
                class="bi bi-linkedin"></i></a>

            <!-- twitter profile -->
            <a href="https://x.com/fwkayode"><i class="bi bi-twitter-x"></i></a>

            <!-- whatsapp profile -->
            <a href="https://wa.me/+2348085215005" target="_blank" rel="noopener noreferrer">
              <i class="bi bi-whatsapp"></i>
            </a>
          </div>
        </div>
        <div class="col-6 col-lg-2">
          <p class="footer-title">Quick Links</p>
          <ul class="footer-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
          </ul>
        </div>
        <div class="col-6 col-lg-2">
          <p class="footer-title">Services</p>
          <ul class="footer-links">
            <li><a href="#">Web Development</a></li>
            <li><a href="#">UI Design</a></li>
            <li><a href="#">Content Writing</a></li>
            <li><a href="#">Responsive Design</a></li>
            <li><a href="#">Performance Audit</a></li>
          </ul>
        </div> 
        <div class="col-lg-4">
          <p class="footer-title">Get In Touch</p>
          <ul class="footer-links">
            <li><a href="mailto:kayode@kaydev.com"><i class="bi bi-envelope me-2"
                  style="color:var(--teal)"></i>olukoyakayode95@gmail.com</a></li>
            <li><a href="tel:+2348085215005"><i class="bi bi-telephone me-2" style="color:var(--teal)"></i>+234 808 521
                5005</a></li>
            <li style="color:var(--muted);font-size:0.88rem"><i class="bi bi-geo-alt me-2"
                style="color:var(--teal)"></i>Lagos, Nigeria</li>
          </ul>
          <div style="margin-top:1.2rem">
            <p class="footer-title">Newsletter</p>
            <div style="display:flex;gap:8px">
              <input type="email" class="form-control" placeholder="Your email"
                style="max-width:220px;font-size:0.82rem" />
              <button class="btn btn-custom"
                style="white-space:nowrap;font-size:0.82rem;padding:0 1rem">Subscribe</button>
            </div>
          </div>
        </div>
      </div>
      <hr class="footer-divider" />
      <div class="footer-bottom d-flex flex-wrap justify-content-between align-items-center gap-2">
        <span>© 2026 <span class="teal">kayy dev.</span> — All rights reserved.</span>
        <span>Crafted with <span class="teal">♥</span> in Ogun State, Nigeria</span>
        <span><a href="#" style="color:var(--muted);text-decoration:none;margin-right:1rem;font-size:0.8rem">Privacy
            Policy</a><a href="#" style="color:var(--muted);text-decoration:none;font-size:0.8rem">Terms of
            Service</a></span>
      </div>
    </div>
  </footer>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --teal: #00e5c3;
  --teal-dim: #00c4a7;
  --bg: #0b0f1a;
  --bg2: #141a22;
  --bg3: #1a2235;
  --border: #1f2a36;
  --text: #cdd5df;
  --muted: #9ba5b0;
  --heading: #e6edf3;
}

/* ── Light mode overrides ── */
body.light {
  --bg: #f0f4f8;
  --bg2: #ffffff;
  --bg3: #e2e8f0;
  --border: #cbd5e1;
  --text: #334155;
  --muted: #64748b;
  --heading: #0f172a;
}

body.light .navbar {
  background: rgba(240, 244, 248, 0.95);
}

body.light .hero::before {
  background: radial-gradient(ellipse 60% 50% at 50% 50%, rgba(0, 229, 195, 0.1) 0%, transparent 70%);
}

body.light .hero-grid {
  background-image: linear-gradient(rgba(0, 229, 195, 0.07) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 229, 195, 0.07) 1px, transparent 1px);
}

body.light .social a {
  background: var(--bg3);
  color: var(--heading);
}

body.light .active-card p {
  color: #0b0f1a;
}

body.light .avatar-circle {
  background: #e2e8f0;
}

body.light footer {
  background: var(--bg2);
}

/* ── Theme toggle button ── */
.theme-toggle {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  border: 1.5px solid var(--border);
  background: var(--bg3);
  color: var(--teal);
  font-size: 1rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background 0.25s, border-color 0.25s, transform 0.2s;
}

.theme-toggle:hover {
  background: var(--teal);
  color: black;
  border-color: var(--teal);
  transform: rotate(20deg);
}

/* ── Smooth theme transition ── */
body, body * {
  transition: background-color 0.3s ease, border-color 0.3s ease, color 0.3s ease;
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'Poppins', sans-serif;
  cursor: none;
}

.cursor {
  width: 12px;
  height: 12px;
  background: var(--teal);
  border-radius: 50%;
  position: fixed;
  top: 0;
  left: 0;
  pointer-events: none;
  z-index: 9999;
  mix-blend-mode: difference;
}

.cursor-ring {
  width: 36px;
  height: 36px;
  border: 1.5px solid var(--teal);
  border-radius: 50%;
  position: fixed;
  top: 0;
  left: 0;
  pointer-events: none;
  z-index: 9998;
  transition: transform 0.35s ease;
  opacity: 0.5;
}

body:hover .cursor {
  transform: translate(-50%, -50%);
}

body:hover .cursor-ring {
  transform: translate(-50%, -50%);
}

.highlight,
.text-cyan {
  color: var(--teal);
}

.navbar {
  background: rgba(11, 15, 26, 0.92);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid var(--border);
}

.navbar-brand {
  font-size: 1.25rem;
  color: var(--teal) !important;
}

.nav-link {
  color: var(--muted) !important;
  transition: color 0.2s;
  font-size: 0.88rem;
}

.nav-link:hover,
.nav-link.active {
  color: var(--teal) !important;
}

.btn-custom {
  background: var(--teal);
  color: black;
  font-weight: 600;
  font-size: 0.85rem;
  border-radius: 4px;
}

.btn-custom:hover {
  background: var(--teal-dim);
  color: black;
}

.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse 60% 50% at 50% 50%, rgba(0, 229, 195, 0.07) 0%, transparent 70%);
  pointer-events: none;
}

.hero-grid {
  position: absolute;
  inset: 0;
  background-image: linear-gradient(rgba(0, 229, 195, 0.04) 1px, transparent 1px), linear-gradient(90deg, rgba(0, 229, 195, 0.04) 1px, transparent 1px);
  background-size: 60px 60px;
  pointer-events: none;
}

.hero h1 {
  font-size: clamp(2rem, 5vw, 3.2rem);
  font-weight: 700;
}

.hero p {
  font-size: 1.05rem;
  color: var(--muted);
}

.typing-cursor {
  border-right: 2px solid var(--teal);
  animation: blink 0.8s step-end infinite;
  padding-right: 2px;
}

@keyframes blink {

  0%,
  100% {
    border-color: transparent
  }

  50% {
    border-color: var(--teal)
  }
}

.social a {
  width: 44px;
  height: 44px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: var(--bg3);
  color: white;
  margin: 0 5px;
  font-size: 1.1rem;
  transition: 0.3s;
  text-decoration: none;
}

.social a:hover {
  background: var(--teal);
  color: black;
  transform: translateY(-5px);
}

.scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  color: var(--muted);
  font-size: 0.75rem;
  letter-spacing: 0.1em;
}

.scroll-dot {
  width: 6px;
  height: 22px;
  border: 1.5px solid var(--teal);
  border-radius: 3px;
  position: relative;
  overflow: hidden;
}

.scroll-dot::after {
  content: '';
  width: 4px;
  height: 6px;
  background: var(--teal);
  border-radius: 2px;
  position: absolute;
  left: 50%;
  top: 3px;
  transform: translateX(-50%);
  animation: scrollPulse 1.8s ease infinite;
}

@keyframes scrollPulse {
  0% {
    top: 3px;
    opacity: 1
  }

  100% {
    top: 12px;
    opacity: 0
  }
}

.section-title {
  text-align: center;
  margin-top: 80px;
  margin-bottom: 40px;
}

.section-title small {
  color: var(--muted);
  letter-spacing: 0.15em;
  font-size: 0.78rem;
  text-transform: uppercase;
}

.section-title h2 {
  font-size: 2rem;
  font-weight: 700;
  color: var(--heading);
}

.section-title span {
  color: var(--teal);
}

.service-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 15px;
  padding: 25px;
  height: 100%;
  transition: 0.3s;
  position: relative;
  overflow: hidden;
  color: var(--text);
}

.service-card:hover {
  transform: translateY(-10px);
  border-color: var(--teal);
  box-shadow: 0 0 25px rgba(0, 229, 195, 0.15);
}

.active-card {
  background: var(--teal);
  color: black;
  border-color: var(--teal);
}

.active-card p {
  color: #0b0f1a;
}

.num {
  position: absolute;
  top: 10px;
  right: 15px;
  font-size: 28px;
  opacity: 0.2;
  font-weight: bold;
}

.icon {
  font-size: 24px;
  margin-bottom: 10px;
}

#skills {
  padding: 4rem 0;
}

.skill-item {
  margin-bottom: 1.4rem;
}

.skill-label {
  display: flex;
  justify-content: space-between;
  margin-bottom: 6px;
  font-size: 0.88rem;
}

.skill-bar {
  height: 6px;
  background: var(--bg3);
  border-radius: 3px;
  overflow: hidden;
}

.skill-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--teal), #00c4a7);
  border-radius: 3px;
  width: 0;
  transition: width 1.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.stats-section {
  padding: 3rem 0;
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

.stat-item {
  text-align: center;
  padding: 1rem;
}

.stat-num {
  font-size: 2.4rem;
  font-weight: 700;
  color: var(--teal);
  line-height: 1;
}

.stat-label {
  font-size: 0.82rem;
  color: var(--muted);
  margin-top: 4px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

#projects {
  padding: 4rem 0;
}

.project-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 16px;
  overflow: hidden;
  transition: 0.3s;
  height: 100%;
}

.project-card:hover {
  transform: translateY(-8px);
  border-color: var(--teal);
  box-shadow: 0 0 30px rgba(0, 229, 195, 0.12);
}

.project-thumb {
  height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
  position: relative;
  overflow: hidden;
}

.project-thumb::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(0, 229, 195, 0.08), transparent);
}

.project-body {
  padding: 1.2rem;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin: 0.6rem 0;
}

.tag {
  font-size: 0.7rem;
  padding: 2px 10px;
  background: rgba(0, 229, 195, 0.1);
  color: var(--teal);
  border: 1px solid rgba(0, 229, 195, 0.25);
  border-radius: 20px;
}

.project-links a {
  color: var(--muted);
  font-size: 1.1rem;
  margin-right: 0.8rem;
  transition: color 0.2s;
  text-decoration: none;
}

.project-links a:hover {
  color: var(--teal);
}

.about-section {
  padding: 5rem 1rem;
}

.about-label {
  font-size: 0.75rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--muted);
}

.about-title {
  font-size: 2.4rem;
  font-weight: 700;
  color: var(--heading);
}

.about-title span {
  color: var(--teal);
}

.avatar-wrapper {
  position: relative;
  width: 280px;
  height: 280px;
  margin: 0 auto;
}

.orbit-ring {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  border: 1.5px solid rgba(0, 229, 195, 0.25);
  animation: spin 18s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.avatar-circle {
  position: absolute;
  inset: 20px;
  border-radius: 50%;
  overflow: hidden;
  border: 3px solid rgba(0, 229, 195, 0.4);
  box-shadow: 0 0 30px rgba(0, 229, 195, 0.15);
  background: #161b22;
}

.avatar-circle img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.tech-badge {
  position: absolute;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  font-weight: 700;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.5);
  animation: counter-spin 18s linear infinite;
}

@keyframes counter-spin {
  to {
    transform: rotate(-360deg);
  }
}

.badge-html {
  top: -10px;
  left: 14px;
  background: #e34c26;
  color: #fff;
}

.badge-js {
  top: -10px;
  right: 14px;
  background: #f0db4f;
  color: #222;
}

.badge-react {
  bottom: 0;
  left: 5px;
  background: #222;
  color: #61dafb;
  border: 1.5px solid #61dafb44;
}

.badge-css {
  bottom: 0;
  right: 5px;
  background: #264de4;
  color: #fff;
}

.bio-text p {
  font-size: 0.93rem;
  line-height: 1.8;
  color: var(--muted);
  margin-bottom: 1.1rem;
}

.btn-resume {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.65rem 1.6rem;
  background: transparent;
  color: var(--teal);
  border: 1.5px solid var(--teal);
  border-radius: 4px;
  font-family: 'Poppins', sans-serif;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  text-decoration: none;
  transition: background 0.25s, color 0.25s, box-shadow 0.25s;
  margin-top: 0.5rem;
}

.btn-resume:hover {
  background: var(--teal);
  color: var(--bg);
  box-shadow: 0 0 20px rgba(0, 229, 195, 0.35);
}

#testimonials {
  padding: 4rem 0;
}

.testimonial-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 1.8rem;
  height: 100%;
  transition: 0.3s;
}

.testimonial-card:hover {
  border-color: var(--teal);
  box-shadow: 0 0 20px rgba(0, 229, 195, 0.1);
}

.quote-icon {
  color: var(--teal);
  font-size: 1.8rem;
  opacity: 0.5;
  margin-bottom: 0.5rem;
}

.testimonial-text {
  font-size: 0.9rem;
  line-height: 1.7;
  color: var(--muted);
  font-style: italic;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-top: 1.2rem;
}

.author-avatar {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--teal), #00c4a7);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  color: black;
  font-size: 0.9rem;
}

.author-name {
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--heading);
}

.author-role {
  font-size: 0.75rem;
  color: var(--muted);
}

.stars {
  color: var(--teal);
  font-size: 0.8rem;
}

#contact {
  padding: 5rem 0;
}

.contact-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 2.5rem;
}

.form-control,
.form-control:focus {
  background: var(--bg3);
  border: 1px solid var(--border);
  color: var(--text);
  border-radius: 8px;
  font-size: 0.9rem;
  padding: 0.75rem 1rem;
  box-shadow: none;
}

.form-control:focus {
  border-color: var(--teal);
}

.form-control::placeholder {
  color: var(--muted);
}

.form-label {
  font-size: 0.82rem;
  color: var(--muted);
  margin-bottom: 6px;
}

.btn-send {
  background: var(--teal);
  color: black;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  padding: 0.75rem 2rem;
  font-size: 0.9rem;
  transition: 0.3s;
  cursor: pointer;
  width: 100%;
}

.btn-send:hover {
  background: var(--teal-dim);
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0, 229, 195, 0.25);
}

.contact-info {
  padding: 1.5rem 0;
}

.contact-info-item {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.contact-icon {
  width: 44px;
  height: 44px;
  border-radius: 10px;
  background: rgba(0, 229, 195, 0.1);
  border: 1px solid rgba(0, 229, 195, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--teal);
  font-size: 1.1rem;
  flex-shrink: 0;
}

.contact-info-text h6 {
  font-size: 0.8rem;
  color: var(--muted);
  margin-bottom: 2px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.contact-info-text p {
  font-size: 0.9rem;
  color: var(--heading);
  margin: 0;
}

.toast-msg {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  z-index: 9999;
  background: var(--teal);
  color: black;
  padding: 0.9rem 1.4rem;
  border-radius: 10px;
  font-size: 0.88rem;
  font-weight: 600;
  transform: translateY(100px);
  opacity: 0;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.toast-msg.show {
  transform: translateY(0);
  opacity: 1;
}

footer {
  background: var(--bg2);
  border-top: 1px solid var(--border);
  padding: 3.5rem 0 1.5rem;
}

.footer-brand {
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--teal);
  margin-bottom: 0.5rem;
}

.footer-tagline {
  font-size: 0.85rem;
  color: var(--muted);
  max-width: 240px;
}

.footer-title {
  font-size: 0.78rem;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 0.12em;
  margin-bottom: 1rem;
  font-weight: 600;
}

.footer-links {
  list-style: none;
  padding: 0;
}

.footer-links li {
  margin-bottom: 0.5rem;
}

.footer-links a {
  color: var(--muted);
  text-decoration: none;
  font-size: 0.88rem;
  transition: color 0.2s;
}

.footer-links a:hover {
  color: var(--teal);
}

.footer-social a {
  width: 38px;
  height: 38px;
  border-radius: 8px;
  background: var(--bg3);
  border: 1px solid var(--border);
  color: var(--muted);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  margin-right: 8px;
  transition: 0.25s;
  text-decoration: none;
}

.footer-social a:hover {
  background: var(--teal);
  color: black;
  border-color: var(--teal);
  transform: translateY(-3px);
}

.footer-divider {
  border-color: var(--border);
  margin: 2rem 0 1rem;
}

.footer-bottom {
  font-size: 0.8rem;
  color: var(--muted);
}

.footer-bottom .teal {
  color: var(--teal);
}

.availability-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(0, 229, 195, 0.08);
  border: 1px solid rgba(0, 229, 195, 0.2);
  border-radius: 20px;
  padding: 4px 14px;
  font-size: 0.78rem;
  color: var(--teal);
  margin-top: 1rem;
}

.availability-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--teal);
  animation: pulse 1.5s ease infinite;
}

@keyframes pulse {

  0%,
  100% {
    opacity: 1;
    transform: scale(1)
  }

  50% {
    opacity: 0.5;
    transform: scale(1.4)
  }
}

#backTop {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  z-index: 900;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--teal);
  color: black;
  border: none;
  font-size: 1.1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  pointer-events: none;
  transition: 0.3s;
  cursor: pointer;
  box-shadow: 0 4px 16px rgba(0, 229, 195, 0.3);
}

#backTop.visible {
  opacity: 1;
  pointer-events: all;
}

#backTop:hover {
  transform: translateY(-4px);
}

.fade-up {
  opacity: 0;
  transform: translateY(24px);
  animation: fadeUp 0.7s ease forwards;
}

.fade-up:nth-child(1) {
  animation-delay: 0.1s
}

.fade-up:nth-child(2) {
  animation-delay: 0.25s
}

.fade-up:nth-child(3) {
  animation-delay: 0.4s
}

.fade-up:nth-child(4) {
  animation-delay: 0.55s
}

@keyframes fadeUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

#progress-bar {
  position: fixed;
  top: 0;
  left: 0;
  height: 3px;
  background: var(--teal);
  z-index: 9999;
  width: 0%;
  transition: width 0.1s;
  box-shadow: 0 0 8px var(--teal);
}
</style>
