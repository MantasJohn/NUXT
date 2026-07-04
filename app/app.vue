<template>
  <div class="page-shell">
    <NuxtRouteAnnouncer />

    <header class="topbar">
      <a class="brand" href="#">
        <span class="brand-mark">◉</span>
        <span>Blanco Arena</span>
      </a>
      <nav class="topnav" aria-label="Primary navigation">
        <a href="#features">Features</a>
        <a href="#trust">Trust</a>
        <a href="#register">Join</a>
      </nav>
    </header>

    <main>
      <section class="hero" id="home">
        <div class="hero-copy">
          <span class="eyebrow">Premium competitive gaming</span>
          <h1>Where competitive gaming begins.</h1>
          <p>
            Join a world-class platform built for serious players, elite communities,
            and high-stakes competition with immersive performance from the first click.
          </p>
          <div class="hero-actions">
            <a class="btn btn-primary" href="#register">Log In</a>
            <a class="btn btn-secondary" href="#register">Create Account</a>
          </div>
          <ul class="hero-points" aria-label="Platform highlights">
            <li>Low-latency matchmaking</li>
            <li>Secure elite authentication</li>
            <li>Live esports events</li>
          </ul>
        </div>

        <div class="hero-panel" aria-label="Login preview">
          <div class="glow-ring glow-one" />
          <div class="glow-ring glow-two" />
          <div class="panel-card">
            <div class="panel-header">
              <div>
                <p class="panel-kicker">Secure access</p>
                <h2>Enter the arena</h2>
              </div>
              <span class="status-badge">Online</span>
            </div>

            <form class="login-form">
              <label class="field">
                <span>Username or Email</span>
                <input type="text" placeholder="player@blanco.gg" />
              </label>

              <label class="field">
                <span>Password</span>
                <input type="password" value="••••••••" />
              </label>

              <div class="form-row">
                <label class="check-row">
                  <input type="checkbox" checked />
                  <span>Remember me</span>
                </label>
                <a href="#">Forgot password?</a>
              </div>

              <div class="button-stack">
                <button type="button" class="btn btn-primary btn-block">Log In</button>
                <button type="button" class="btn btn-secondary btn-block">Create Account</button>
              </div>

              <div class="divider"><span>or continue with</span></div>

              <div class="social-actions">
                <button type="button" class="social-btn">Google</button>
                <button type="button" class="social-btn">Discord</button>
              </div>
            </form>
          </div>
        </div>
      </section>

      <section class="section" id="features">
        <div class="section-heading">
          <span class="eyebrow">Core experience</span>
          <h2>Designed for the next generation of competitive play.</h2>
          <p>
            Every interaction is tuned for clarity, confidence, and premium performance.
          </p>
        </div>

        <div class="feature-grid">
          <article class="feature-card">
            <div class="icon-wrap">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M4 7h16M7 3v4m10-4v4M6 11h12l-1 9H7l-1-9Z" />
              </svg>
            </div>
            <h3>Competitive Matchmaking</h3>
            <p>Skill-balanced matchmaking with low-latency routing for pressure-free ranked sessions.</p>
          </article>

          <article class="feature-card">
            <div class="icon-wrap">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M12 3l2.5 5.2 5.7.8-4.1 4 1 5.6L12 15.9 6.9 18.6l1-5.6-4.1-4 5.7-.8L12 3Z" />
              </svg>
            </div>
            <h3>Player Profiles</h3>
            <p>Track achievements, match history, cosmetics, and progression in a polished profile hub.</p>
          </article>

          <article class="feature-card">
            <div class="icon-wrap">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M5 19V9m7 10V5m7 14v-7" />
              </svg>
            </div>
            <h3>Global Leaderboards</h3>
            <p>Compete with elite players worldwide and follow your climb through dynamic rankings.</p>
          </article>

          <article class="feature-card">
            <div class="icon-wrap">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M8 6h8M8 12h5m-5 6h8" />
              </svg>
            </div>
            <h3>Community Events</h3>
            <p>Weekly tournaments, seasonal cups, and exclusive in-platform events that reward momentum.</p>
          </article>
        </div>
      </section>

      <section class="section trust-section" id="trust">
        <div class="section-heading">
          <span class="eyebrow">Trusted performance</span>
          <h2>Elevated reliability for every session.</h2>
        </div>

        <div class="stats-grid">
          <article class="stat-card">
            <strong>4.2M+</strong>
            <span>Matches played</span>
          </article>
          <article class="stat-card">
            <strong>180K+</strong>
            <span>Active players</span>
          </article>
          <article class="stat-card">
            <strong>99.9%</strong>
            <span>Uptime</span>
          </article>
          <article class="stat-card">
            <strong>256-bit</strong>
            <span>Secure auth</span>
          </article>
        </div>
      </section>

      <section class="cta-section" id="register">
        <div class="cta-card">
          <div>
            <span class="eyebrow">Enter the arena</span>
            <h2>Ready to enter the arena?</h2>
            <p>Build your presence, join elite competition, and unlock your next level.</p>
          </div>
          <div class="cta-actions">
            <a class="btn btn-primary" href="#">Create Account</a>
            <a class="btn btn-secondary" href="#">Log In</a>
          </div>
        </div>
      </section>
    </main>

    <footer class="footer">
      <a class="brand" href="#">
        <span class="brand-mark">◉</span>
        <span>Blanco Arena</span>
      </a>
      <div class="footer-links">
        <a href="#">Privacy Policy</a>
        <a href="#">Terms</a>
        <a href="#">Support</a>
        <a href="#">Discord</a>
        <a href="#">X</a>
        <a href="#">Instagram</a>
      </div>
      <p>© 2026 Blanco Arena. All rights reserved.</p>
    </footer>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Space+Grotesk:wght@500;700&display=swap');

:global(body) {
  margin: 0;
  font-family: 'Inter', sans-serif;
  background:
    radial-gradient(circle at top left, rgba(79, 140, 255, 0.16), transparent 28%),
    radial-gradient(circle at 85% 10%, rgba(139, 92, 246, 0.18), transparent 24%),
    linear-gradient(135deg, #07090f 0%, #0b0d12 40%, #121723 100%);
  color: #f7f8ff;
}

:global(*) {
  box-sizing: border-box;
}

:global(a) {
  color: inherit;
  text-decoration: none;
}

.page-shell {
  min-height: 100vh;
  padding: 24px 24px 32px;
  max-width: 1440px;
  margin: 0 auto;
}

.topbar,
.hero,
.section,
.cta-section,
.footer {
  position: relative;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 0 28px;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(79, 140, 255, 0.45), rgba(139, 92, 246, 0.3));
  box-shadow: inset 0 0 0 1px rgba(255,255,255,0.12);
}

.topnav {
  display: flex;
  gap: 22px;
  color: #a8b0c0;
}

.topnav a {
  transition: color 180ms ease;
}

.topnav a:hover,
.topnav a:focus-visible,
.footer-links a:hover,
.footer-links a:focus-visible {
  color: #ffffff;
}

.hero {
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  gap: 40px;
  align-items: center;
  padding: 48px 0 80px;
}

.hero-copy h1 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(2.6rem, 4.2vw, 4.4rem);
  line-height: 1.04;
  margin: 10px 0 16px;
  letter-spacing: -0.03em;
}

.hero-copy p,
.section-heading p,
.feature-card p,
.cta-card p,
.footer p {
  color: #a8b0c0;
  font-size: 1rem;
  line-height: 1.7;
}

.eyebrow {
  display: inline-block;
  padding: 7px 12px;
  border-radius: 999px;
  color: #8fd8ff;
  background: rgba(79, 140, 255, 0.12);
  border: 1px solid rgba(79, 140, 255, 0.2);
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
}

.hero-actions,
.cta-actions,
.button-stack,
.social-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  padding: 13px 20px;
  font-weight: 600;
  transition: transform 180ms ease, box-shadow 180ms ease, background 180ms ease;
  border: 1px solid transparent;
}

.btn:hover,
.btn:focus-visible {
  transform: translateY(-1px);
}

.btn-primary {
  color: white;
  background: linear-gradient(135deg, #4f8cff 0%, #8b5cf6 100%);
  box-shadow: 0 14px 34px rgba(79, 140, 255, 0.2);
}

.btn-primary:hover,
.btn-primary:focus-visible {
  box-shadow: 0 18px 38px rgba(79, 140, 255, 0.3);
}

.btn-secondary {
  background: rgba(255,255,255,0.05);
  border-color: rgba(255,255,255,0.14);
  color: #f7f8ff;
  backdrop-filter: blur(14px);
}

.btn-block {
  width: 100%;
}

.hero-points {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  padding: 0;
  margin: 24px 0 0;
  list-style: none;
  color: #a8b0c0;
}

.hero-points li {
  display: flex;
  align-items: center;
  gap: 8px;
}

.hero-points li::before {
  content: '•';
  color: #4f8cff;
  font-size: 1.1rem;
}

.hero-panel {
  position: relative;
  min-height: 560px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.glow-ring {
  position: absolute;
  border-radius: 50%;
  filter: blur(6px);
  opacity: 0.7;
  animation: drift 9s ease-in-out infinite alternate;
}

.glow-one {
  width: 220px;
  height: 220px;
  background: radial-gradient(circle, rgba(79, 140, 255, 0.28), transparent 70%);
  top: 32px;
  left: 42px;
}

.glow-two {
  width: 280px;
  height: 280px;
  background: radial-gradient(circle, rgba(255, 61, 90, 0.16), transparent 70%);
  bottom: 36px;
  right: 20px;
  animation-duration: 12s;
}

.panel-card {
  position: relative;
  z-index: 1;
  width: min(100%, 430px);
  padding: 24px;
  border-radius: 24px;
  background: rgba(255,255,255,0.06);
  border: 1px solid rgba(255,255,255,0.12);
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(24px);
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.panel-kicker {
  margin: 0 0 4px;
  color: #8fd8ff;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
}

.panel-header h2 {
  margin: 0;
  font-size: 1.35rem;
}

.status-badge {
  padding: 7px 10px;
  border-radius: 999px;
  color: #22c55e;
  background: rgba(34, 197, 94, 0.14);
  font-size: 0.82rem;
}

.login-form {
  display: grid;
  gap: 14px;
}

.field {
  display: grid;
  gap: 8px;
  color: #e4e8f3;
  font-size: 0.95rem;
}

.field input {
  width: 100%;
  padding: 13px 14px;
  border-radius: 14px;
  border: 1px solid rgba(255,255,255,0.12);
  background: rgba(7, 10, 16, 0.7);
  color: white;
  outline: none;
  transition: border-color 180ms ease, box-shadow 180ms ease;
}

.field input:focus {
  border-color: rgba(79, 140, 255, 0.8);
  box-shadow: 0 0 0 3px rgba(79, 140, 255, 0.18);
}

.form-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #a8b0c0;
  font-size: 0.92rem;
}

.check-row {
  display: inline-flex;
  gap: 8px;
  align-items: center;
}

.check-row input {
  accent-color: #4f8cff;
}

.divider {
  display: flex;
  align-items: center;
  justify-content: center;
  color: #6b7280;
  font-size: 0.82rem;
  margin: 6px 0;
}

.divider::before,
.divider::after {
  content: '';
  flex: 1;
  height: 1px;
  background: rgba(255,255,255,0.12);
  margin: 0 8px;
}

.social-btn {
  flex: 1;
  padding: 10px 12px;
  border-radius: 12px;
  border: 1px solid rgba(255,255,255,0.12);
  background: rgba(255,255,255,0.04);
  color: #f7f8ff;
  cursor: pointer;
}

.section {
  padding: 32px 0 60px;
}

.section-heading {
  max-width: 720px;
  margin-bottom: 28px;
}

.section-heading h2,
.cta-card h2 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(1.8rem, 2.5vw, 2.6rem);
  line-height: 1.18;
  margin: 10px 0 10px;
}

.feature-grid,
.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 18px;
}

.feature-card,
.stat-card,
.cta-card {
  background: rgba(255,255,255,0.06);
  border: 1px solid rgba(255,255,255,0.12);
  border-radius: 20px;
  backdrop-filter: blur(18px);
  box-shadow: 0 12px 38px rgba(0, 0, 0, 0.18);
}

.feature-card {
  padding: 24px;
  transition: transform 180ms ease, border-color 180ms ease;
}

.feature-card:hover,
.feature-card:focus-within {
  transform: translateY(-4px);
  border-color: rgba(79, 140, 255, 0.35);
}

.icon-wrap {
  width: 48px;
  height: 48px;
  display: grid;
  place-items: center;
  border-radius: 14px;
  background: linear-gradient(135deg, rgba(79, 140, 255, 0.18), rgba(139, 92, 246, 0.16));
  margin-bottom: 16px;
}

.icon-wrap svg {
  width: 22px;
  height: 22px;
  stroke: #8fd8ff;
  stroke-width: 1.8;
  fill: none;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.feature-card h3 {
  margin: 0 0 8px;
  font-size: 1.1rem;
}

.stat-card {
  padding: 24px;
  display: grid;
  gap: 8px;
}

.stat-card strong {
  font-size: 1.55rem;
  color: #ffffff;
}

.stat-card span {
  color: #a8b0c0;
}

.cta-section {
  padding: 24px 0 36px;
}

.cta-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
  padding: 28px 32px;
  overflow: hidden;
  position: relative;
}

.cta-card::before {
  content: '';
  position: absolute;
  inset: auto auto -90px -90px;
  width: 240px;
  height: 240px;
  background: radial-gradient(circle, rgba(79, 140, 255, 0.24), transparent 70%);
}

.footer {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 16px;
  padding: 28px 0 8px;
  border-top: 1px solid rgba(255,255,255,0.1);
  color: #6b7280;
  font-size: 0.95rem;
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
}

@keyframes drift {
  from { transform: translate3d(0, 0, 0); }
  to { transform: translate3d(12px, -16px, 0); }
}

@media (max-width: 1080px) {
  .hero {
    grid-template-columns: 1fr;
  }

  .hero-panel {
    min-height: 480px;
  }

  .feature-grid,
  .stats-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 760px) {
  .page-shell {
    padding: 18px 16px 24px;
  }

  .topbar {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }

  .hero {
    padding-top: 24px;
  }

  .feature-grid,
  .stats-grid {
    grid-template-columns: 1fr;
  }

  .cta-card {
    flex-direction: column;
    align-items: flex-start;
  }

  .footer {
    flex-direction: column;
  }
}
</style>
