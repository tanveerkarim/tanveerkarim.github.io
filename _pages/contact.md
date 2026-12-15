---
layout: archive
title: "Contact"
subtitle: "For research collaborations, seminar invitations, prospective student mentoring, or questions about my work."
permalink: /contact/
author_profile: false
---

<div class="contact-grid">
  <div class="contact-card">
    <p class="contact-card__label">Email</p>
    <p class="contact-card__value">
      <code>tanveer [dot] karim [at] utoronto [dot] ca</code>
    </p>
    <p class="contact-card__note">Written in this format to deter automated scrapers. Replace <code>[dot]</code> with <code>.</code> and <code>[at]</code> with <code>@</code>.</p>
    <button type="button" class="cta" id="copy-email-btn">Copy email address</button>
    <span class="contact-card__status" id="copy-email-status" aria-live="polite"></span>
  </div>

  <div class="contact-card">
    <p class="contact-card__label">Affiliation</p>
    <p class="contact-card__value">Dunlap Institute for Astronomy &amp; Astrophysics</p>
    <p class="contact-card__note">University of Toronto<br>50 St. George Street<br>Toronto, ON M5S 3H4, Canada</p>
  </div>
</div>

<h2>Profiles</h2>

<div class="profile-bar">
  <a class="pub-pill" href="https://scholar.google.com/citations?user=WPKWZDcAAAAJ" target="_blank" rel="noopener"><i class="fas fa-graduation-cap" aria-hidden="true"></i> Google Scholar</a>
  <a class="pub-pill" href="https://orcid.org/0000-0002-5652-8870" target="_blank" rel="noopener"><i class="ai ai-orcid" aria-hidden="true"></i> ORCID</a>
  <a class="pub-pill" href="https://github.com/tanveerkarim" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>
  <a class="pub-pill" href="https://www.linkedin.com/in/tanveerkarim" target="_blank" rel="noopener"><i class="fab fa-linkedin" aria-hidden="true"></i> LinkedIn</a>
</div>

<script>
  (function () {
    var btn = document.getElementById('copy-email-btn');
    var status = document.getElementById('copy-email-status');
    if (!btn) return;
    btn.addEventListener('click', function () {
      var addr = ['tanveer', 'karim'].join('.') + String.fromCharCode(64) + ['utoronto', 'ca'].join('.');
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(addr).then(function () {
          status.textContent = 'Copied to clipboard.';
        }, function () {
          status.textContent = addr;
        });
      } else {
        status.textContent = addr;
      }
    });
  })();
</script>
