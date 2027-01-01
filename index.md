---
layout: default
title: "Meet Amin - Home"
---

<style>
  body {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  .container {
    flex: 1;
    display: flex;
    flex-direction: column;
  }

  .hero {
    flex: 1;
    display: grid;
    place-items: center;
    text-align: center;
  }

  .hero-lockup {
    --hero-size: clamp(3rem, 12vw, 7.2rem);
    position: relative;
    display: inline-block;
    font-size: var(--hero-size);
    line-height: 1;
    letter-spacing: 0.02em;
  }

  .hero-word {
    margin: 0;
    font-size: 1em;
    line-height: 1;
    font-weight: 700;
    letter-spacing: inherit;
  }

  .hero-note {
    position: absolute;
    right: calc(var(--hero-size) * 0.62);
    bottom: calc(var(--hero-size) * -0.06);
    margin: 0;
    font-size: calc(var(--hero-size) * 0.145);
    line-height: 1;
    font-weight: 400;
    letter-spacing: 0.01em;
    color: #444;
    white-space: nowrap;
  }
</style>

<section class="hero" aria-label="Home Hero">
  <div class="hero-lockup">
    <h2 class="hero-word">tinkering</h2>
    <p class="hero-note">(mostly with CTAs or warps!)</p>
  </div>
</section>
