---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
description: Curriculum vitae — research, experience, and publications.
---

{% assign cv_pdf = '/assets/pdf/waverly-rose-brim-cv.pdf' | relative_url %}

<style>
  .cv-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 0.6rem; margin: 0 0 1rem; }
  .cv-btn { display: inline-flex; align-items: center; gap: 0.45rem; padding: 0.45rem 0.95rem; border-radius: 0.375rem; font-size: 0.95rem; text-decoration: none !important; border: 1px solid var(--global-theme-color); }
  .cv-btn-primary { background: var(--global-theme-color); color: #fff !important; }
  .cv-btn-primary:hover { filter: brightness(1.08); }
  .cv-btn-secondary { color: var(--global-theme-color) !important; background: transparent; }
  .cv-btn-secondary:hover { background: var(--global-card-bg-color); }
  .cv-updated { font-size: 0.85rem; color: var(--global-text-color-light); margin-left: auto; }
  .cv-viewer { width: 100%; height: 85vh; min-height: 640px; border: 1px solid var(--global-divider-color); border-radius: 0.5rem; background: #525659; display: block; }
  @media (max-width: 767px) {
    .cv-viewer { display: none; }
    .cv-updated { margin-left: 0; width: 100%; }
  }
</style>

<div class="cv-actions">
  <a class="cv-btn cv-btn-primary" href="{{ cv_pdf }}" download="Waverly-Rose-Brim-CV.pdf"><i class="fa-solid fa-download" aria-hidden="true"></i> Download PDF</a>
  <a class="cv-btn cv-btn-secondary" href="{{ cv_pdf }}" target="_blank" rel="noopener"><i class="fa-solid fa-up-right-from-square" aria-hidden="true"></i> Open in new tab</a>
  <span class="cv-updated">Updated November 2026</span>
</div>

<iframe class="cv-viewer" src="{{ cv_pdf }}#view=FitH&navpanes=0" title="Waverly Rose Brim, curriculum vitae (PDF)" loading="lazy"></iframe>
