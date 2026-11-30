---
layout: about
title: about
permalink: /
subtitle: Surgical AI · Computer Vision · Robotics

profile:
  align: right
  image: waverly-rose-brim.jpg
  image_circular: false # crops the image to make it circular

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: false # a scroll box clips items on narrow screens; keep the list short instead
  limit: 4 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<style>
  .intro-links a { margin-right: 1.1rem; white-space: nowrap; }
  @media (min-width: 576px) { .profile { width: 38%; } }
  .selected-research { clear: both; padding-top: 0.5rem; margin-bottom: 2.5rem; }
  .research-item { margin-bottom: 2rem; }
  .research-item h3 { font-size: 1.2rem; font-weight: 600; margin-bottom: 0.35rem; }
  .research-item h3 .research-topic { font-weight: 400; color: var(--global-text-color-light); }
  .research-item p { margin-bottom: 0.5rem; }
  .research-label { font-size: 0.85rem; color: var(--global-text-color-light); margin-bottom: 0.35rem; }
  .research-figure { margin: 0.5rem 0 0.75rem; }
  .research-figure img { width: 100%; height: auto; }
  .research-figure figcaption { font-size: 0.9rem; line-height: 1.45; margin-top: 0.5rem; color: var(--global-text-color); }
  .research-figure figcaption strong { color: var(--global-theme-color); }
  .research-links a { margin-right: 1.1rem; white-space: nowrap; }

  /* Project carousel */
  .rc { margin: 0.5rem 0 1.5rem; }
  .rc-heading { font-size: 1rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.06em; color: var(--global-text-color-light); margin-bottom: 0.75rem; }
  .rc-track { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; scroll-behavior: smooth; scrollbar-width: none; border-radius: 0.5rem; }
  .rc-track::-webkit-scrollbar { display: none; }
  .rc-track:focus-visible { outline: 2px solid var(--global-theme-color); outline-offset: 3px; }
  .rc-slide { flex: 0 0 100%; scroll-snap-align: start; display: grid; grid-template-columns: minmax(0, 5fr) minmax(0, 6fr); gap: 1.5rem; align-items: center; padding: 1.25rem; background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-radius: 0.5rem; }
  .rc-thumb { display: block; border-radius: 0.375rem; overflow: hidden; }
  .rc-thumb figure { margin: 0; }
  .rc-thumb img { display: block; width: 100%; aspect-ratio: 16 / 10; object-fit: cover; transition: transform 0.3s ease; }
  .rc-thumb:hover img, .rc-thumb:focus-visible img { transform: scale(1.03); }
  .rc-body h3 { font-size: 1.15rem; font-weight: 600; margin-bottom: 0.15rem; }
  .rc-body .research-topic { display: block; font-size: 0.95rem; color: var(--global-text-color-light); margin-bottom: 0.4rem; }
  .rc-body p { margin-bottom: 0.5rem; }
  .rc-mosaic { display: grid; grid-template-columns: 1fr 1fr; gap: 0.4rem; border-radius: 0.375rem; overflow: hidden; }
  .rc-mosaic figure { margin: 0; }
  .rc-mosaic img { display: block; width: 100%; aspect-ratio: 16 / 10; object-fit: cover; transition: transform 0.3s ease; }
  .rc-mosaic:hover img { transform: scale(1.03); }
  .rc-all-link { display: inline-block; margin-top: 0.4rem; padding: 0.45rem 1.1rem; border: 1px solid var(--global-theme-color); border-radius: 999px; font-weight: 600; color: var(--global-theme-color); }
  .rc-all-link:hover, .rc-all-link:focus-visible { background: var(--global-theme-color); color: var(--global-bg-color); text-decoration: none; }
  .rc-controls { display: flex; align-items: center; justify-content: center; gap: 0.75rem; margin-top: 0.85rem; }
  .rc-btn { width: 2.25rem; height: 2.25rem; border-radius: 50%; border: 1px solid var(--global-divider-color); background: var(--global-bg-color); color: var(--global-text-color); font-size: 1.1rem; line-height: 1; cursor: pointer; }
  .rc-btn:hover, .rc-btn:focus-visible { border-color: var(--global-theme-color); color: var(--global-theme-color); }
  .rc-btn:disabled { opacity: 0.35; cursor: default; }
  .rc-dots { display: flex; gap: 0.5rem; }
  .rc-dot { width: 0.6rem; height: 0.6rem; padding: 0; border-radius: 50%; border: 1px solid var(--global-text-color-light); background: transparent; cursor: pointer; }
  .rc-dot[aria-current="true"] { background: var(--global-theme-color); border-color: var(--global-theme-color); }
  @media (max-width: 767px) {
    .rc-slide { grid-template-columns: 1fr; gap: 0.85rem; padding: 1rem; align-items: start; align-content: start; }
  }
  @media (prefers-reduced-motion: reduce) {
    .rc-track { scroll-behavior: auto; }
    .rc-thumb img, .rc-mosaic img { transition: none; }
  }
</style>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "WebSite",
      "@id": "{{ site.url }}/#website",
      "url": "{{ site.url }}/",
      "name": "Waverly Rose Brim",
      "inLanguage": "en"
    },
    {
      "@type": "ProfilePage",
      "@id": "{{ site.url }}/#profilepage",
      "url": "{{ site.url }}/",
      "name": "Waverly Rose Brim",
      "isPartOf": { "@id": "{{ site.url }}/#website" },
      "mainEntity": { "@id": "{{ site.url }}/#person" }
    },
    {
      "@type": "Person",
      "@id": "{{ site.url }}/#person",
      "name": "Waverly Rose Brim",
      "givenName": "Waverly Rose",
      "familyName": "Brim",
      "url": "{{ site.url }}/",
      "image": "{{ site.url }}/assets/img/waverly-rose-brim.jpg",
      "jobTitle": "AI Research Engineer",
      "description": "AI research engineer in surgical data science, working on computer vision and surgical robotics.",
      "affiliation": [
        {
          "@type": "CollegeOrUniversity",
          "name": "Johns Hopkins University",
          "sameAs": "https://en.wikipedia.org/wiki/Johns_Hopkins_University"
        },
        {
          "@type": "Organization",
          "name": "Yale School of Medicine, Department of Neurosurgery"
        }
      ],
      "alumniOf": {
        "@type": "CollegeOrUniversity",
        "name": "Western Connecticut State University",
        "sameAs": "https://en.wikipedia.org/wiki/Western_Connecticut_State_University"
      },
      "knowsAbout": [
        "Surgical data science",
        "Computer vision",
        "Surgical robotics",
        "Hand pose estimation",
        "Medical artificial intelligence",
        "Machine learning"
      ],
      "sameAs": [
        "https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}",
        "https://github.com/{{ site.data.socials.github_username }}",
        "https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}",
        "https://orcid.org/{{ site.data.socials.orcid_id }}"
      ]
    }
  ]
}
</script>

I’m an AI research engineer working in surgical data science, with a focus on computer vision and surgical robotics. I study what operating room video can teach us about how surgeons handle instruments, adjust to tissue response, and decide what to do next. I’m especially interested in how models can use the sequence of events in a procedure to interpret a gesture that would be ambiguous in a single frame.

My goal is to help build the next generation of intelligent operating rooms, where computer vision gives surgical teams a clearer picture of each procedure as it unfolds. I want to bring that understanding into surgical robotics so robots can anticipate the surgeon’s next move, perform selected tasks autonomously, and recognize when to return control to the surgeon.

I’m completing my M.S. in Artificial Intelligence at Johns Hopkins University and expect to graduate in May 2027.

<p class="intro-links">
  <a href="{{ '/cv/' | relative_url }}">CV</a>
  <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}">Google Scholar</a>
  <a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a>
  <a href="mailto:{{ site.data.socials.email }}">Email</a>
</p>

<section class="selected-research">
  <h2>selected research</h2>

  <div class="research-item">
    <h3><a href="{{ '/projects/1_scrub/' | relative_url }}">SCRUB</a> <span class="research-topic">— Gloved-hand pose estimation</span></h3>
    <figure class="research-figure">
      <img src="{{ 'assets/img/projects/scrub_qualitative.png' | relative_url }}" class="rounded z-depth-1" width="1280" height="549" loading="eager" alt="Operating-room frame of a white-gloved surgeon's hand with SCRUB keypoint predictions in blue overlaid on annotated ground-truth keypoints in green.">
      <figcaption><strong>Selected success frame, not a typical result.</strong> On this white surgical-glove image SCRUB scored PCK@20 = 0.92; MediaPipe Hands detected no hand. Blue: SCRUB predictions. Green: annotated ground truth.</figcaption>
    </figure>
    <p>On the same white surgical-glove images, SCRUB localized 36.17% of annotated hand keypoints within the PCK@20 threshold; MediaPipe Hands scored 0.00%. This is partial recovery, not a solved problem. The comparison is a paired image-level evaluation: both systems are scored on identical images and ground-truth keypoints.</p>
    <p class="research-label">Poster, Women in Machine Learning Symposium at the International Conference on Machine Learning (ICML) 2026</p>
    <p class="research-links">
      <a href="{{ '/projects/1_scrub/' | relative_url }}">Methods and results</a>
      <a href="https://ep.jhu.edu/news/student-travel-fund-recipient-presents-poster-in-seoul-south-korea/">Poster presentation</a>
    </p>
  </div>

  <div class="rc" role="region" aria-roledescription="carousel" aria-label="More projects">
    <p class="rc-heading">More projects</p>
    <div class="rc-track" tabindex="0" aria-label="Project slides; use the arrow keys or the buttons below to move between projects">

      <article class="rc-slide" aria-roledescription="slide" aria-label="1 of 6: Peritoneal Seeding Detection">
        <a class="rc-thumb" href="{{ '/projects/9_peritoneal_seeding/' | relative_url }}" tabindex="-1" aria-hidden="true">
          {% include figure.liquid path="assets/img/projects/peritoneal_thumbnail.png" sizes="(min-width: 768px) 380px, 90vw" loading="lazy" alt="Color-coded segmentation masks over peritoneal nodules in a laparoscopic frame" %}
        </a>
        <div class="rc-body">
          <h3><a href="{{ '/projects/9_peritoneal_seeding/' | relative_url }}">Peritoneal Seeding Detection</a></h3>
          <span class="research-topic">Biopsy selection in laparoscopic video</span>
          <p class="research-label">Team prototype · 2025</p>
          <p>At IHU Strasbourg, our team prototyped an overlay to help surgeons choose which peritoneal nodules to biopsy during gastric cancer staging. I led the design of the segmentation task and the interface that shows candidate regions on the laparoscopic view. The overlay is a mockup; diagnostic performance and a surgeon reader study are planned as future evaluation.</p>
        </div>
      </article>

      <article class="rc-slide" aria-roledescription="slide" aria-label="2 of 6: VIGIL">
        <a class="rc-thumb" href="{{ '/projects/vigil/' | relative_url }}" tabindex="-1" aria-hidden="true">
          {% include figure.liquid path="assets/img/projects/vigil-certify-ep6301.jpg" sizes="(min-width: 768px) 380px, 90vw" loading="lazy" alt="Endoscope view of a da Vinci Research Kit driving a suture needle into ex vivo tissue" %}
        </a>
        <div class="rc-body">
          <h3><a href="{{ '/projects/vigil/' | relative_url }}">VIGIL</a></h3>
          <span class="research-topic">When should the surgeon step in?</span>
          <p class="research-label">Research in development · Johns Hopkins University · 2026</p>
          <p>An independent second opinion for autonomous surgical robots. Before a robot moves, VIGIL checks the proposed motion against what the endoscope sees and returns CERTIFY, ABSTAIN, or BLIND. In held-out offline testing on ex vivo recordings, it certified none of the mismatched motions.</p>
        </div>
      </article>

      <article class="rc-slide" aria-roledescription="slide" aria-label="3 of 6: Circlage">
        <a class="rc-thumb" href="{{ '/projects/6_circlage/' | relative_url }}" tabindex="-1" aria-hidden="true">
          {% include figure.liquid path="assets/img/projects/circlage.jpg" sizes="(min-width: 768px) 380px, 90vw" loading="lazy" alt="Circlage dashboard and ophthalmic surgery video review screens" %}
        </a>
        <div class="rc-body">
          <h3><a href="{{ '/projects/6_circlage/' | relative_url }}">Circlage</a></h3>
          <span class="research-topic">Surgical skill assessment and case-duration modeling</span>
          <p class="research-label">Johns Hopkins AI for Surgery Lab · 2023–2024</p>
          <p>In the Johns Hopkins AI for Surgery Lab, I prototyped a recurrent model for surgical case duration and designed an OR dashboard for utilization and staffing. This work was part of Circlage, the team's computer-vision platform for surgical skill assessment.</p>
        </div>
      </article>

      <article class="rc-slide" aria-roledescription="slide" aria-label="4 of 6: LumiSense">
        <a class="rc-thumb" href="{{ '/projects/8_lumisense/' | relative_url }}" tabindex="-1" aria-hidden="true">
          {% include figure.liquid path="assets/img/projects/lumisense.jpg" sizes="(min-width: 768px) 380px, 90vw" loading="lazy" alt="LumiSense handheld cannula concept" %}
        </a>
        <div class="rc-body">
          <h3><a href="{{ '/projects/8_lumisense/' | relative_url }}">LumiSense</a></h3>
          <span class="research-topic">Sensing-guided cannula for corneal transplant surgery</span>
          <p class="research-label">Device concept · Johns Hopkins Medical Device Innovation and Design · 2025</p>
          <p>A handheld cannula concept for deep anterior lamellar keratoplasty that senses stromal depth at the tip and stops the needle before it reaches Descemet's membrane. As technical lead, I designed the sensing-to-inference-to-actuation architecture and the safety stop.</p>
        </div>
      </article>

      <article class="rc-slide" aria-roledescription="slide" aria-label="5 of 6: Spine Oncology Tumor-Board System">
        <a class="rc-thumb" href="{{ '/projects/2_spine_rag/' | relative_url }}" tabindex="-1" aria-hidden="true">
          {% include figure.liquid path="assets/img/projects/spine-rag.jpg" sizes="(min-width: 768px) 380px, 90vw" loading="lazy" alt="Illustration of a cervical spine tumor" %}
        </a>
        <div class="rc-body">
          <h3><a href="{{ '/projects/2_spine_rag/' | relative_url }}">Spine Oncology Tumor-Board System</a></h3>
          <span class="research-topic">Clinical engineering</span>
          <p class="research-label">Yale Neurosurgery · 2025–present</p>
          <p>A privacy-safe LLM/RAG service for Yale Neurosurgery spine tumor boards. It turns imaging impressions, pathology reports, surgical history, and guideline literature into one-page briefs with citations to the source documents.</p>
        </div>
      </article>

      <article class="rc-slide rc-slide-all" aria-roledescription="slide" aria-label="6 of 6: All projects">
        <a class="rc-mosaic" href="{{ '/projects/' | relative_url }}" tabindex="-1" aria-hidden="true">
          {% include figure.liquid path="assets/img/projects/mindeye.jpg" sizes="(min-width: 768px) 190px, 45vw" loading="lazy" alt="" %}
          {% include figure.liquid path="assets/img/projects/soft-knn.jpg" sizes="(min-width: 768px) 190px, 45vw" loading="lazy" alt="" %}
          {% include figure.liquid path="assets/img/projects/meningioma.png" sizes="(min-width: 768px) 190px, 45vw" loading="lazy" alt="" %}
          {% include figure.liquid path="assets/img/projects/gevi.jpg" sizes="(min-width: 768px) 190px, 45vw" loading="lazy" alt="" %}
        </a>
        <div class="rc-body">
          <h3>Explore the full portfolio</h3>
          <span class="research-topic">Every project, current and past</span>
          <p>Also on the projects page: MindEye2-Demo, Soft-kNN ICU Mortality, the Meningioma Multimodal Pipeline, and Genetically Encoded Voltage Indicators.</p>
          <a class="rc-all-link" href="{{ '/projects/' | relative_url }}">All Projects &rarr;</a>
        </div>
      </article>

    </div>
    <div class="rc-controls">
      <button type="button" class="rc-btn rc-prev" aria-label="Previous project">&#8249;</button>
      <div class="rc-dots"></div>
      <button type="button" class="rc-btn rc-next" aria-label="Next project">&#8250;</button>
    </div>

  </div>
</section>

<script>
  (function () {
    var root = document.querySelector('.rc');
    if (!root) return;
    var track = root.querySelector('.rc-track');
    var slides = Array.prototype.slice.call(track.querySelectorAll('.rc-slide'));
    var prev = root.querySelector('.rc-prev');
    var next = root.querySelector('.rc-next');
    var dotsBox = root.querySelector('.rc-dots');
    var current = 0;

    var dots = slides.map(function (slide, i) {
      var b = document.createElement('button');
      b.type = 'button';
      b.className = 'rc-dot';
      b.setAttribute('aria-label', 'Go to project ' + (i + 1) + ' of ' + slides.length);
      b.addEventListener('click', function () { go(i); });
      dotsBox.appendChild(b);
      return b;
    });

    function go(i) {
      i = Math.max(0, Math.min(slides.length - 1, i));
      track.scrollTo({ left: slides[i].offsetLeft - slides[0].offsetLeft, behavior: 'smooth' });
      mark(i);
    }

    function update() {
      mark(Math.round(track.scrollLeft / track.clientWidth));
    }

    function mark(i) {
      current = Math.max(0, Math.min(slides.length - 1, i));
      dots.forEach(function (d, k) { d.setAttribute('aria-current', k === current ? 'true' : 'false'); });
      prev.disabled = current === 0;
      next.disabled = current === slides.length - 1;
    }

    prev.addEventListener('click', function () { go(current - 1); });
    next.addEventListener('click', function () { go(current + 1); });
    track.addEventListener('keydown', function (e) {
      if (e.key === 'ArrowRight') { e.preventDefault(); go(current + 1); }
      if (e.key === 'ArrowLeft') { e.preventDefault(); go(current - 1); }
    });
    var t;
    track.addEventListener('scroll', function () { clearTimeout(t); t = setTimeout(update, 60); }, { passive: true });
    window.addEventListener('resize', update);
    update();
  })();
</script>
