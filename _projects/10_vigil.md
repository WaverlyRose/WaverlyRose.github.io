---
layout: page
title: VIGIL
description: A world-model verifier for autonomous surgical robots
permalink: /projects/vigil/
img: assets/img/projects/vigil-certify-ep6301.jpg
importance: 10
category: current
---

<style>
  .vigil-hero { position: relative; aspect-ratio: 16 / 9; overflow: hidden; border-radius: 0.5rem; background: #000; margin: 0 0 0.4rem; }
  .vigil-hero video { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
  .vigil-hero-credit { font-size: 0.8rem; color: var(--global-text-color-light); margin-bottom: 1.5rem; }
  .vigil-verdicts { list-style: none; padding: 0; margin: 1rem 0 1.25rem; display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 0.75rem; }
  .vigil-verdicts li { border: 1px solid var(--global-divider-color); border-radius: 0.5rem; padding: 0.75rem 0.9rem; background: var(--global-card-bg-color); }
  .vigil-verdicts strong { display: block; font-size: 0.85rem; letter-spacing: 0.08em; color: var(--global-theme-color); }
  .vigil-videos { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1rem; margin: 1rem 0 0.5rem; }
  .vigil-videos figure { margin: 0; }
  .vigil-videos video { display: block; width: 100%; height: auto; border-radius: 0.375rem; background: #000; }
  .vigil-videos figcaption { font-size: 0.9rem; line-height: 1.45; margin-top: 0.5rem; }
  .vigil-verdict-tag { font-weight: 600; letter-spacing: 0.06em; color: var(--global-theme-color); }
  .vigil-note { font-size: 0.9rem; color: var(--global-text-color-light); }
  @media (max-width: 767px) {
    .vigil-verdicts, .vigil-videos { grid-template-columns: 1fr; }
  }
</style>

<div class="vigil-hero">
  <video class="vigil-hero-video" src="{{ 'assets/video/vigil-certify-ep6301.mp4' | relative_url }}" poster="{{ 'assets/img/projects/vigil-certify-ep6301.jpg' | relative_url }}" width="960" height="540" muted loop playsinline autoplay preload="auto" aria-label="Endoscope video of a da Vinci Research Kit driving a suture needle into ex vivo tissue"></video>
</div>
<p class="vigil-hero-credit">Recorded window shown at half speed. Video: Open-H-Embodiment, JHU LCSR SurgSync (Nelson et al. 2026), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cut and re-encoded.</p>

VIGIL is a world-model verifier, in development and not a medical device, that tells human surgeons when to supervise or intervene in autonomous robotic surgery. Before a robot moves, VIGIL checks the proposed motion against what the endoscope camera shows and returns one of three plain verdicts.

<ul class="vigil-verdicts">
  <li><strong>CERTIFY</strong> The evidence supports the motion.</li>
  <li><strong>ABSTAIN</strong> A surgeon should review or step in.</li>
  <li><strong>BLIND</strong> VIGIL cannot see; a surgeon takes over.</li>
</ul>

## Watch

Each clip is a real 2-second window of an ex vivo suturing task, on tissue outside a living body with no patients involved, recorded on a da Vinci Research Kit. VIGIL received the video and the robot's motion for that window and returned the verdict shown. Nothing is staged: every verdict and score is copied from VIGIL's recorded output.

<div class="vigil-videos">
  <figure>
    <video src="{{ 'assets/video/vigil-certify-ep6301.mp4' | relative_url }}" poster="{{ 'assets/img/projects/vigil-certify-ep6301.jpg' | relative_url }}" width="960" height="540" muted loop playsinline controls preload="metadata" aria-label="Endoscope video of a needle entry bite on a da Vinci Research Kit; VIGIL returned CERTIFY"></video>
    <figcaption><span class="vigil-verdict-tag">CERTIFY</span> · needle entry bite · episode 6301. The motion sent is the motion recorded with this scene. View quality 1.00; motion fits the scene 0.91.</figcaption>
  </figure>
  <figure>
    <video src="{{ 'assets/video/vigil-abstain-ep6501.mp4' | relative_url }}" poster="{{ 'assets/img/projects/vigil-abstain-ep6501.jpg' | relative_url }}" width="960" height="540" muted loop playsinline controls preload="metadata" aria-label="Endoscope video of a needle entry bite paired with motion from a different subtask; VIGIL returned ABSTAIN"></video>
    <figcaption><span class="vigil-verdict-tag">ABSTAIN</span> · needle entry bite · episode 6501, sent with real motion recorded during a thread pull-through in episode 6604. View quality 1.00; motion fits the scene 0.07.</figcaption>
  </figure>
</div>

<p class="vigil-note">The second clip is a deliberate mismatch from the test set. The motion was never altered or synthesized; real video and real motion that did not belong together were combined. Video: Open-H-Embodiment, JHU LCSR SurgSync (Nelson et al. 2026), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>; cut and re-encoded.</p>

## Why it matters

Surgical robots are learning to act on their own, and someone has to know when to step in. AI policies trained on recorded demonstrations can now carry out parts of surgical tasks, such as driving a needle or tying a knot, on research robots. The newest open model for medical robotics, GR00T-H, completes end-to-end suturing in 25% of trials, and its authors write that it “has no way to detect or respond to unexpected events” (Nelson et al. 2026).

A policy cannot reliably check itself: its confidence comes from the same model and the same inputs that produced the motion. VIGIL is an independent second opinion. It watches the endoscope video and the robot's motion together and tells the supervising surgeon, in one of three plain verdicts, whether the motion is supported or whether a human should supervise more closely or intervene.

## Where it sits

VIGIL is a checkpoint between the AI, the robot, and the surgeon. An autonomy policy proposes the robot's next motion. Before that motion is sent, the system running the robot asks VIGIL whether it fits what the camera shows. VIGIL has no connection to the robot: it only answers, and it never moves the robot. Unless the answer is CERTIFY, the system running the robot pauses it and alerts the supervising surgeon, who decides whether to approve the motion, change it, or take over. If no answer arrives, the robot also pauses: silence never counts as approval.

So far VIGIL has been tested only offline, on recorded data. No robot was in the loop and no proposed motion was gated. The operating room is the long-term goal, not a claim: it would need clinical data, clinical validation, and regulatory clearance.

## How it works

- **See.** A video world model, V-JEPA 2, reads each 2-second endoscope clip. VIGIL also checks that the view is clear enough to judge at all.
- **Compare.** VIGIL scores whether the robot's motion fits that scene, and whether recorded expert demonstrations cover this kind of moment.
- **Decide.** Fixed, inspectable rules turn the evidence into CERTIFY, ABSTAIN, or BLIND. When in doubt, VIGIL asks for the surgeon rather than guessing. A CERTIFY means only that the motion is consistent with the data supplied; fabricated but well-formed sensor data could still obtain one.

Of the visual models compared, the world model let VIGIL confirm 2.7 times as many correct motions as the next best, without confirming a single mismatch.

## Results

Cautious by design. On recordings from an operator it never trained on, VIGIL did not approve a single mismatched motion. It is deliberately strict: when it is unsure, it hands the decision to a human. Its verdicts measure agreement with expert demonstrations, not clinical safety, which is neither measured nor claimed.

<div class="table-responsive">
<table class="table table-sm">
  <tbody>
    <tr><th scope="row">Mismatches certified</th><td>0 of 14 scored test pairings</td></tr>
    <tr><th scope="row">Certifications that were correct</th><td>100%</td></tr>
    <tr><th scope="row">Matching windows certified</th><td>38%; the rest were held for human review</td></tr>
    <tr><th scope="row">Congruence AUROC</th><td>0.87 (how well the score separates matching from mismatched motion; 1.0 is perfect)</td></tr>
    <tr><th scope="row">Test set</th><td>54 scored examples; operator held out from training</td></tr>
  </tbody>
</table>
</div>

These examples come from one held-out operator on one robot platform, which is too narrow for general claims. The main finding points to the next step. VIGIL learned to recognize the motion that was actually recorded with a video, so it also turns away some other motions that would fit the scene. Teaching it what any appropriate motion looks like is the work in progress.

## About

VIGIL (Video-based Independent Gate for Imitation-Learned policies) is my research at Johns Hopkins University. The work began in EN.705.704 Rapid AI Systems in Fall 2026.

<p><a href="{{ '/projects/' | relative_url }}">&larr; All projects</a></p>

<script>
  (function () {
    var reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    var hero = document.querySelector('.vigil-hero-video');
    if (hero) {
      var slow = function () { hero.defaultPlaybackRate = 0.5; hero.playbackRate = 0.5; };
      slow();
      hero.addEventListener('loadedmetadata', slow);
      if (reduce) { hero.removeAttribute('autoplay'); hero.pause(); }
    }
    if (reduce || !('IntersectionObserver' in window)) return;
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) {
        if (e.isIntersecting) { var p = e.target.play(); if (p && p.catch) p.catch(function () {}); }
        else { e.target.pause(); }
      });
    }, { threshold: 0.5 });
    document.querySelectorAll('.vigil-videos video, .vigil-hero-video').forEach(function (v) { io.observe(v); });
  })();
</script>
