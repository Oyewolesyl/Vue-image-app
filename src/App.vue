<template>
  <div class="app">

    <header class="header">
      <div class="header-top">
        <span class="site-tag">Vue · Props · Loading States</span>
        <span class="site-year">2025</span>
      </div>
      <h1 class="header-title">
        <span class="title-main">Places I'd</span>
        <span class="title-accent">rather be</span>
      </h1>
      <p class="header-sub">
        Three images. Each one loads on its own timeline —
        watch the skeleton dissolve as the photo arrives.
      </p>
    </header>

    <main class="gallery">

      <!-- 01 — wide hero shot -->
      <div class="slot slot--hero">
        <div class="slot-number">01</div>
        <AppImage
          src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=1200&q=85"
          alt="Swiss Alps at dusk"
          label="Alps, Switzerland"
          caption="Somewhere above the clouds, the noise finally stops."
          height="460px"
          border-radius="12px"
        />
      </div>

      <!-- 02 — portrait left -->
      <div class="slot slot--portrait">
        <div class="slot-number">02</div>
        <AppImage
          src="https://images.unsplash.com/photo-1448375240586-882707db888b?w=800&q=85"
          alt="Dense forest with sunbeams"
          label="Black Forest, Germany"
          caption="Light doing what light does best — showing up uninvited and stealing the scene."
          height="340px"
          border-radius="12px"
        />
      </div>

      <!-- 03 — portrait right -->
      <div class="slot slot--portrait">
        <div class="slot-number">03</div>
        <AppImage
          src="https://images.unsplash.com/photo-1439405326854-014607f694d7?w=800&q=85"
          alt="Ocean horizon at golden hour"
          label="Pacific Coast"
          caption="The horizon is the most honest line in nature — always there, never reachable."
          height="340px"
          border-radius="12px"
        />
      </div>

    </main>

    <footer class="footer">
      <div class="footer-inner">
        <span class="footer-label">Built with</span>
        <div class="footer-tags">
          <span>Vue 3</span>
          <span>Reusable components</span>
          <span>Prop-driven</span>
          <span>Shimmer skeletons</span>
          <span>Fade transitions</span>
        </div>
      </div>
    </footer>

  </div>
</template>

<script>
import AppImage from './components/AppImage.vue'

export default {
  name: 'App',
  components: { AppImage }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,700;1,9..144,400&family=DM+Sans:wght@300;400;500&display=swap');

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg:      #0e0e0e;
  --surface: #161616;
  --border:  #2a2a2a;
  --muted:   #555;
  --mid:     #888;
  --light:   #d4d0c8;
  --white:   #f2f0ea;
  --gold:    #c9a84c;
}

body {
  background: var(--bg);
  color: var(--white);
  font-family: 'DM Sans', sans-serif;
  min-height: 100vh;
}

/* ── Shell ── */
.app {
  max-width: 1040px;
  margin: 0 auto;
  padding: 56px 32px 80px;
}

/* ── Header ── */
.header {
  margin-bottom: 64px;
}

.header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 36px;
  padding-bottom: 20px;
  border-bottom: 1px solid var(--border);
}

.site-tag {
  font-size: 0.65rem;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--gold);
  font-weight: 500;
}

.site-year {
  font-size: 0.65rem;
  letter-spacing: 0.1em;
  color: var(--muted);
}

.header-title {
  display: flex;
  flex-direction: column;
  line-height: 1;
  margin-bottom: 20px;
}

.title-main {
  font-family: 'Fraunces', serif;
  font-size: clamp(3rem, 7vw, 5.2rem);
  font-weight: 300;
  color: var(--light);
  letter-spacing: -0.03em;
}

.title-accent {
  font-family: 'Fraunces', serif;
  font-size: clamp(3rem, 7vw, 5.2rem);
  font-weight: 700;
  font-style: italic;
  color: var(--gold);
  letter-spacing: -0.03em;
}

.header-sub {
  font-size: 0.9rem;
  font-weight: 300;
  color: var(--muted);
  max-width: 380px;
  line-height: 1.7;
}

/* ── Gallery ── */
.gallery {
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: auto auto;
  gap: 20px;
}

.slot {
  position: relative;
}

.slot--hero {
  grid-column: 1 / -1; /* full width */
}

.slot-number {
  font-family: 'DM Sans', sans-serif;
  font-size: 0.62rem;
  font-weight: 500;
  letter-spacing: 0.14em;
  color: var(--muted);
  margin-bottom: 10px;
}

/* ── Footer ── */
.footer {
  margin-top: 56px;
  padding-top: 24px;
  border-top: 1px solid var(--border);
}

.footer-inner {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
}

.footer-label {
  font-size: 0.68rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: var(--muted);
}

.footer-tags {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.footer-tags span {
  font-size: 0.7rem;
  letter-spacing: 0.04em;
  color: var(--mid);
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 4px 10px;
  border-radius: 4px;
}

/* ── Responsive ── */
@media (max-width: 580px) {
  .gallery {
    grid-template-columns: 1fr;
  }
  .slot--hero {
    grid-column: 1;
  }
}
</style>
