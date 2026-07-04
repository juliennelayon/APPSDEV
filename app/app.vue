<script setup lang="ts">
const navItems = [
  { label: 'Home', href: '#home' },
  { label: 'About', href: '#about' },
  { label: 'Contact', href: '#contact' },
]

const activeSection = ref('home')
const mapsUrl = 'https://www.google.com/maps/search/?api=1&query=Toledo%20City%20Philippines'

const aboutPoints = [
  '3rd-year BSIT student at Consolatrix College of Toledo City, Inc.',
  'I want to build a projects that are practical, responsive, and easy to maintain.',
]

onMounted(() => {
  const sections = navItems
    .map((item) => document.querySelector<HTMLElement>(item.href))
    .filter(Boolean) as HTMLElement[]

  const observer = new IntersectionObserver(
    (entries) => {
      const visibleEntry = entries.find((entry) => entry.isIntersecting)
      if (visibleEntry) {
        activeSection.value = visibleEntry.target.id
      }
    },
    {
      threshold: 0.35,
      rootMargin: '-20% 0px -40% 0px',
    },
  )

  sections.forEach((section) => observer.observe(section))

  onBeforeUnmount(() => {
    observer.disconnect()
  })
})
</script>

<template>
  <div class="site-shell">
    <NuxtRouteAnnouncer />

    <header class="nav-wrap" aria-label="Main navigation">
      <a class="brand-mark" href="#home" aria-label="Go to home">
        <span class="brand-symbol">J</span>
        <span class="brand-copy">
          <strong>Julienne</strong>
          <small>Portfolio</small>
        </span>
      </a>

      <nav class="nav-links" aria-label="Page sections">
        <a
          v-for="item in navItems"
          :key="item.href"
          :href="item.href"
          :class="{ active: activeSection === item.href.slice(1) }"
        >
          {{ item.label }}
        </a>
      </nav>

      <a class="location-button" :href="mapsUrl" target="_blank" rel="noreferrer">
        <span aria-hidden="true">⌖</span>
        Toledo City
      </a>
    </header>

    <main>
      <section id="home" class="hero-section section-band" aria-labelledby="hero-title">
        <div class="hero-grid">
          <div class="hero-copy">
            <p class="eyebrow">BSIT • 3rd year • Consolatrix College of Toledo City, INC.</p>
            <h1 id="hero-title">Hi, I’m Julienne J. Layon.</h1>
            <p class="hero-lede">
              I’m a student  who enjoys learning new different things and creating meaningful experiences with clear determination,
              thoughtful visuals, and practical purpose.
            </p>

            <div class="hero-actions" aria-label="Primary actions">
              <a class="primary-link" href="#about">About me</a>
              <a class="ghost-link" href="#contact">Contact</a>
            </div>

            <div class="mini-badges" aria-label="Highlights">
              <span>Introvert</span>
              <span>Music Lover</span>
              <span>Anime Enthusiast</span>
              <span>Bookworm</span>
            </div>
          </div>

          <div class="portrait-wrap" aria-label="Profile photo presentation">
            <div class="portrait-frame">
              <img src="profile-photo.svg.jpg" alt="Julienne J. Layon profile photo" />
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="about-section section-band" aria-labelledby="about-title">
        <div class="section-grid">
          <p class="section-kicker">About me</p>
          <div>
            <h2 id="about-title">I’m shaping my future through learning different things.</h2>
            <p>
              I’m Julienne J. Layon, a 3rd-year BSIT student at Consolatrix College of Toledo City, Inc. My goal is to
              become a skilled web developer and software engineer by continuously learning modern technologies,
              building real-world projects, and gaining valuable experience in this field.
            </p>

            <ul class="detail-list">
              <li v-for="point in aboutPoints" :key="point">{{ point }}</li>
            </ul>

            <div class="values-row" aria-label="Focus areas">
              <article>
                <span>Student</span>
                <p>Currently a third year BSIT student at Consolatrix College of Toledo City, Inc.</p>
              </article>
              <article>
                <span>Motto</span>
                <p>Padayon, Everything Happens For A Reason.</p>
              </article>
              <article>
                <span>Growth</span>
                <p>Constant improvement through real learning, feedback, and practical experience.</p>
              </article>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="contact-section section-band" aria-labelledby="contact-title">
        <div class="contact-layout">
          <div>
            <p class="section-kicker">Contact</p>
            <h2 id="contact-title">Let’s create something thoughtful and useful together.</h2>
            <p>Feel free to reach out for projects, collaboration, or a friendly conversation.</p>
          </div>

          <div class="contact-actions">
            <a href="tel:+639674597764">09674597764</a>
            <a href="mailto:juliennelayon@gmail.com">juliennelayon@gmail.com</a>
            <a :href="mapsUrl" target="_blank" rel="noreferrer">
              <span aria-hidden="true">⌖</span>
              Toledo City, Philippines
            </a>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <p>© 2026 Julienne J. Layon. One Page Portfolio</p>
      <a href="#home">Back to top</a>
    </footer>
  </div>
</template>

<style>
:root {
  color-scheme: light;
  --paper: #f5fbf7;
  --mint: #bdeed5;
  --mint-deep: #3f8c6d;
  --forest: #163b2f;
  --forest-soft: #28564b;
  --leaf: #7caf6f;
  --ink: #14241e;
  --muted: #62776d;
  --line: rgba(22, 59, 47, 0.16);
  --white: #ffffff;
  --shadow: 0 24px 70px rgba(22, 59, 47, 0.14);
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  background:
    radial-gradient(circle at top left, rgba(189, 238, 213, 0.55), transparent 34rem),
    linear-gradient(135deg, #f7fcf8 0%, var(--paper) 58%, #ecf7ef 100%);
  color: var(--ink);
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

a {
  color: inherit;
  text-decoration: none;
}

button,
a {
  -webkit-tap-highlight-color: transparent;
}

.site-shell {
  min-height: 100vh;
  overflow-x: hidden;
}

.nav-wrap {
  position: sticky;
  top: 18px;
  z-index: 10;
  width: min(1120px, calc(100% - 32px));
  min-height: 72px;
  margin: 18px auto 0;
  padding: 10px;
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  gap: 14px;
  border: 1px solid var(--line);
  border-radius: 16px;
  background: rgba(245, 251, 247, 0.82);
  backdrop-filter: blur(18px);
  box-shadow: 0 14px 38px rgba(22, 59, 47, 0.08);
}

.brand-mark,
.location-button,
.nav-links {
  min-width: 0;
}

.brand-mark {
  display: inline-flex;
  align-items: center;
  gap: 10px;
}

.brand-symbol {
  width: 42px;
  height: 42px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: var(--forest);
  color: var(--mint);
  font-weight: 800;
}

.brand-copy {
  display: grid;
  line-height: 1.08;
}

.brand-copy strong {
  font-size: 0.97rem;
}

.brand-copy small {
  color: var(--muted);
  font-size: 0.74rem;
}

.nav-links {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 5px;
  border: 1px solid var(--line);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.62);
}

.nav-links a {
  padding: 10px 14px;
  border-radius: 999px;
  color: var(--forest-soft);
  font-size: 0.9rem;
  transition: background 180ms ease, color 180ms ease, transform 180ms ease;
}

.nav-links a:hover,
.nav-links a.active {
  background: var(--forest);
  color: var(--mint);
  transform: translateY(-1px);
}

.location-button,
.primary-link,
.ghost-link,
.contact-actions a {
  border: 1px solid var(--line);
  border-radius: 999px;
  transition: transform 180ms ease, box-shadow 180ms ease, background 180ms ease;
}

.location-button {
  justify-self: end;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-height: 44px;
  padding: 0 16px;
  background: var(--white);
  color: var(--forest);
}

.location-button:hover,
.primary-link:hover,
.ghost-link:hover,
.contact-actions a:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 28px rgba(22, 59, 47, 0.12);
}

.section-band {
  width: min(1120px, calc(100% - 32px));
  margin: 0 auto;
  padding: 96px 0;
}

.hero-section {
  min-height: calc(100vh - 92px);
  display: grid;
  align-items: center;
  padding-top: 58px;
}

.hero-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.02fr) minmax(320px, 0.78fr);
  align-items: center;
  gap: clamp(40px, 8vw, 88px);
}

.eyebrow,
.section-kicker {
  margin: 0 0 18px;
  color: var(--mint-deep);
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

h1,h2,p {
  overflow-wrap: anywhere;
}

h1,
h2 {
  margin: 0;
  color: var(--forest);
  line-height: 0.98;
}

h1 {
  max-width: 730px;
  font-size: clamp(4rem, 5.7vw, 4.2rem);
}

h2 {
  max-width: 730px;
  font-size: clamp(2rem, 4.7vw, 3.8rem);
}

.hero-lede,
.section-grid p,
.contact-layout p {
  max-width: 640px;
  color: var(--muted);
  font-size: 1.04rem;
  line-height: 1.8;
}

.hero-lede {
  margin: 24px 0 0;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 30px;
}

.primary-link,
.ghost-link {
  min-height: 48px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0 20px;
  font-weight: 800;
}

.primary-link {
  background: var(--forest);
  color: var(--mint);
}

.ghost-link {
  background: rgba(255, 255, 255, 0.64);
  color: var(--forest);
}

.mini-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 24px;
}

.mini-badges span {
  padding: 8px 12px;
  border: 1px solid var(--line);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.58);
  color: var(--forest-soft);
  font-size: 0.86rem;
}

.portrait-wrap {
  position: relative;
  min-height: 520px;
  display: grid;
  align-items: center;
}

.portrait-frame {
  position: relative;
  aspect-ratio: 4 / 5;
  width: min(100%, 430px);
  margin-left: auto;
  border: 1px solid rgba(22, 59, 47, 0.22);
  border-radius: 20px;
  background: #d6f0e3;
  box-shadow: var(--shadow);
  overflow: hidden;
}

.portrait-frame::before {
  content: "";
  position: absolute;
  inset: 18px;
  border: 1px solid rgba(255, 255, 255, 0.76);
  border-radius: 14px;
  z-index: 1;
  pointer-events: none;
}

.portrait-frame img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
  transition: transform 500ms ease;
}

.portrait-frame:hover img {
  transform: scale(1.035);
}

.orbit-note {
  position: absolute;
  left: 0;
  bottom: 40px;
  width: min(280px, 82%);
  padding: 18px;
  border: 1px solid var(--line);
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.84);
  backdrop-filter: blur(14px);
  box-shadow: 0 18px 42px rgba(22, 59, 47, 0.12);
}

.orbit-note span {
  color: var(--leaf);
  font-size: 0.82rem;
  font-weight: 900;
}

.orbit-note p {
  margin: 8px 0 0;
  color: var(--forest);
  line-height: 1.5;
}

.section-grid {
  display: grid;
  grid-template-columns: 180px minmax(0, 1fr);
  gap: clamp(30px, 6vw, 82px);
  border-top: 1px solid var(--line);
  padding-top: 42px;
}

.detail-list {
  display: grid;
  gap: 14px;
  margin: 28px 0 0;
  padding: 0;
  list-style: none;
}

.detail-list li {
  position: relative;
  padding-left: 28px;
  color: var(--forest-soft);
  line-height: 1.7;
}

.detail-list li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0.72em;
  width: 14px;
  height: 2px;
  background: var(--leaf);
}

.values-row {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  margin-top: 32px;
}

.values-row article {
  min-height: 168px;
  padding: 20px;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.56);
}

.values-row span {
  color: var(--forest);
  font-weight: 900;
}

.values-row p {
  margin: 14px 0 0;
  color: var(--muted);
  line-height: 1.65;
}

.contact-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(280px, 380px);
  gap: 42px;
  align-items: end;
  border-top: 1px solid var(--line);
  padding-top: 42px;
}

.contact-actions {
  display: grid;
  gap: 12px;
}

.contact-actions a {
  min-height: 58px;
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 0 18px;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.66);
  color: var(--forest);
  font-weight: 800;
}

.site-footer {
  width: min(1120px, calc(100% - 32px));
  margin: 0 auto;
  padding: 28px 0 42px;
  display: flex;
  justify-content: space-between;
  gap: 18px;
  border-top: 1px solid var(--line);
  color: var(--muted);
  font-size: 0.92rem;
}

.site-footer p {
  margin: 0;
}

.site-footer a {
  color: var(--forest);
  font-weight: 800;
}

@media (max-width: 820px) {
  .nav-wrap {
    position: relative;
    top: 0;
    grid-template-columns: 1fr;
  }

  .nav-links {
    width: 100%;
    justify-content: space-between;
  }

  .nav-links a {
    flex: 1;
    text-align: center;
  }

  .location-button {
    justify-self: stretch;
  }

  .hero-section {
    min-height: auto;
    padding-top: 66px;
  }

  .hero-grid,
  .section-grid,
  .contact-layout {
    grid-template-columns: 1fr;
  }

  .portrait-wrap {
    min-height: 430px;
  }

  .portrait-frame {
    margin: 0;
    width: min(100%, 380px);
  }

  .orbit-note {
    right: 0;
    left: auto;
    bottom: 12px;
  }

  .values-row {
    grid-template-columns: 1fr;
  }

  .site-footer {
    flex-direction: column;
  }
}

@media (max-width: 520px) {
  .section-band {
    padding: 72px 0;
  }

  h1 {
    font-size: clamp(2.6rem, 13vw, 4.4rem);
  }

  .brand-copy {
    display: none;
  }

  .hero-actions,
  .primary-link,
  .ghost-link {
    width: 100%;
  }

  .portrait-wrap {
    min-height: 390px;
  }
}
</style>
