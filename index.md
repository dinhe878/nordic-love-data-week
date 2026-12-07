---
layout: page
title: Nordic Love Data Week 2027
menu_title: Home
menu_icon: house-door
---

<style>
  .ldw27 { --red: #9a0000; --blush: #f7dde3; --muted: #5c5c5c; }

  .ldw27 .hero {
    display: grid;
    grid-template-columns: minmax(0, 1.1fr) minmax(0, .9fr);
    gap: 3rem;
    align-items: center;
  }
  .ldw27 .hero img { display: block; width: 100%; border-radius: 6px; }
  .ldw27 .hero h2 {
    font-size: 2.4rem;
    line-height: 1.1;
    margin: 0 0 .5rem;
    color: var(--red);
  }
  .ldw27 .welcome { font-size: 1.2rem; font-weight: 600; margin-bottom: 1.2rem; }
  .ldw27 .dates { font-size: 1.2rem; font-weight: 700; color: var(--red); }
  .ldw27 .hero .btn { margin-left: 0; }
  .ldw27 .btn-dark { background: var(--red); color: #fff !important; }
  .ldw27 .btn-dark:hover { outline-color: var(--red) !important; }

  .ldw27 .stats {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
    margin: 2.5rem 0;
    padding: 1.5rem;
    background: var(--blush);
    border-radius: 8px;
    text-align: center;
  }
  .ldw27 .stat__value { display: block; font-size: 2.3rem; line-height: 1.1; font-weight: 700; color: var(--red); }
  .ldw27 .stat__label { display: block; margin-top: .3rem; }
  .ldw27 .flags { display: flex; justify-content: center; align-items: center; gap: .35rem; min-height: 2.53rem; }
  .ldw27 .flags svg { width: 28px; height: 20px; border: 1px solid rgba(0, 0, 0, .12); }

  .ldw27 .why { margin: 3rem 0; }
  .ldw27 .why h2 { font-size: 2rem; margin-bottom: 1.2rem; }
  .ldw27 .why__grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1.5rem; }
  .ldw27 .why__item { border-top: 4px solid var(--red); padding-top: 1rem; }
  .ldw27 .why__item h3 { font-size: 1.2rem; margin-bottom: .5rem; }
  .ldw27 .why__item p { margin: 0; }

  .ldw27 .theme {
    background: var(--blush);
    border-top: 5px solid var(--red);
    border-bottom: 5px solid var(--red);
    padding: 2.2rem 1.8rem 2.4rem;
    margin: 2.5rem 0;
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.15fr);
    gap: 2.5rem;
    align-items: start;
  }
  .ldw27 .theme__eyebrow {
    display: inline-block;
    background: var(--red);
    color: #fff;
    font-weight: 700;
    font-size: 1rem;
    padding: 6px 15px;
    margin: 0 0 1rem;
  }
  .ldw27 .theme h2 {
    font-size: 2.6rem;
    line-height: 1.04;
    letter-spacing: -.025em;
    color: var(--red);
    margin: 0 0 .5rem;
  }
  .ldw27 .theme__blurb { font-size: 1.1rem; margin: 0; }
  .ldw27 .theme__hint { color: var(--muted); font-size: .95rem; margin: 1rem 0 0; }
  .ldw27 .theme ul { list-style: none; margin: 0; padding: 0; }
  .ldw27 .theme li {
    display: grid;
    grid-template-columns: auto minmax(0, 1fr);
    gap: 1rem;
    align-items: baseline;
    padding: .8rem 0;
    border-top: 1px solid rgba(154, 0, 0, .22);
  }
  .ldw27 .theme li:last-child { border-bottom: 1px solid rgba(154, 0, 0, .22); }
  .ldw27 .theme b { color: var(--red); white-space: nowrap; }

  .ldw27 .notes {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 1.8rem;
    margin-top: 2rem;
  }
  .ldw27 .notes h3 { margin: 0 0 .3rem; font-size: 1.02rem; }
  .ldw27 .notes p { margin: 0; color: var(--muted); }

  @media screen and (max-width: 800px) {
    .ldw27 .hero, .ldw27 .theme { grid-template-columns: 1fr; gap: 1.6rem; }
    .ldw27 .hero h2 { font-size: 1.9rem; }
    .ldw27 .hero img { max-width: 500px; margin: auto; }
    .ldw27 .why__grid { grid-template-columns: 1fr; }
    .ldw27 .theme h2 { font-size: 2rem; }
    .ldw27 .theme { padding: 1.6rem 1.2rem 1.8rem; }
  }
  @media screen and (max-width: 450px) {
    .ldw27 .stats { grid-template-columns: 1fr; gap: 1.3rem; }
  }
</style>

<div class="ldw27">

  <section class="hero">
    <div>
      <h2>Hei &ndash; Hej Data Lovers!</h2>
      <p class="welcome">Välkommen! Tervetuloa! Velkommen! Welcome!</p>
      <p>Nordic universities and research institutions are taking part in the international Love Data Week again with a Nordic edition: five days of free online talks, workshops and events about looking after research data.</p>
      <p>This year's theme is <strong>Love Data: Handle with Care.</strong> No registration needed: join each session through the link in the agenda.</p>
      <p class="dates">8&ndash;12 February 2027</p>
      <p><a class="btn btn-dark" href="{{ '/agenda/' | relative_url }}">Explore the agenda</a></p>
    </div>
    <div>
      <img src="{{ '/assets/nordic-love-data-week-2027.png' | relative_url }}"
           alt="Save the date: Nordic Love Data Week, 8 to 12 February 2027. Free, online, no registration needed.">
    </div>
  </section>

  <section class="stats" aria-label="Nordic Love Data Week at a glance">
    <div><span class="stat__value">5</span><span class="stat__label">Days</span></div>
    <div>
      <span class="flags" role="img" aria-label="Denmark, Finland, Iceland, Norway and Sweden">
        <svg viewBox="0 0 37 28" aria-hidden="true"><rect width="37" height="28" fill="#c8102e"/><path d="M12 0v28M0 14h37" stroke="#fff" stroke-width="4"/></svg>
        <svg viewBox="0 0 18 11" aria-hidden="true"><rect width="18" height="11" fill="#fff"/><path d="M6.5 0v11M0 5.5h18" stroke="#003580" stroke-width="3"/></svg>
        <svg viewBox="0 0 25 18" aria-hidden="true"><rect width="25" height="18" fill="#02529c"/><path d="M9 0v18M0 9h25" stroke="#fff" stroke-width="4"/><path d="M9 0v18M0 9h25" stroke="#dc1e35" stroke-width="2"/></svg>
        <svg viewBox="0 0 22 16" aria-hidden="true"><rect width="22" height="16" fill="#ba0c2f"/><path d="M7 0v16M0 8h22" stroke="#fff" stroke-width="4"/><path d="M7 0v16M0 8h22" stroke="#00205b" stroke-width="2"/></svg>
        <svg viewBox="0 0 16 10" aria-hidden="true"><rect width="16" height="10" fill="#006aa7"/><path d="M5 0v10M0 5h16" stroke="#fecc00" stroke-width="2"/></svg>
      </span>
      <span class="stat__label">Institutes from Nordics</span>
    </div>
    <div><span class="stat__value">Free</span><span class="stat__label">Online, no registration</span></div>
  </section>

  <section class="why">
    <h2>Why Attend?</h2>
    <div class="why__grid">
      <div class="why__item">
        <h3>Learn from experts</h3>
        <p>Hear from researchers and data professionals across the Nordics about keeping data safe, planning ahead with data management plans, and publishing data responsibly.</p>
      </div>
      <div class="why__item">
        <h3>Connect across the Nordics</h3>
        <p>Meet colleagues from universities and research institutions across the region, and see how others handle the same questions you do.</p>
      </div>
      <div class="why__item">
        <h3>Take action</h3>
        <p>Watch a live demo of a free tool for anonymizing data, start writing your data management plan in a hands-on workshop, and pick up habits that make the code behind your research easier to share and reuse.</p>
      </div>
    </div>
  </section>

  <section class="theme">
    <div>
      <p class="theme__eyebrow">This year's theme</p>
      <h2>Handle with care</h2>
      <p class="theme__blurb">Research data needs looking after. For one week in February, we talk about how.</p>
      <p class="theme__hint">Want to run a session? Get in touch with the <a href="{{ '/about/' | relative_url }}">organising team</a>.</p>
    </div>
    <ul>
      <li><b>Keep it safe</b><span>Security, privacy and the rules that apply to your data</span></li>
      <li><b>Keep it tidy</b><span>Organising and documenting data so others can follow it</span></li>
      <li><b>Plan ahead</b><span>Deciding early where data will live and how long you keep it</span></li>
      <li><b>Use it well</b><span>Sharing and reusing data responsibly, yours and other people's</span></li>
    </ul>
  </section>

  <section class="notes">
    <div>
      <h3>Everything from 2026 is still here</h3>
      <p>The <a href="{{ '/2026/agenda/' | relative_url }}">full agenda</a> and the <a href="{{ '/2026/videos-slides/' | relative_url }}">slides and recordings</a> from last February remain online.</p>
    </div>
    <div>
      <h3>Love Data Week worldwide</h3>
      <p>Hundreds of institutions take part each February. See the <a href="https://www.icpsr.umich.edu/sites/icpsr/about/news-events/international-love-data-week">international listing</a>.</p>
    </div>
    <div>
      <h3>Feedback</h3>
      <p>Have suggestions for agenda updates, content improvements, or other ideas? Please <a href="https://github.com/{{ site.github_repo }}/issues">raise an issue on GitHub</a> to share your feedback or request changes.</p>
    </div>
  </section>

</div>
