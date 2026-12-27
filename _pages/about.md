---
layout: home
permalink: /
title: "Human-autonomy teaming"
description: "Rene Mai is a postdoctoral research fellow in Robotics at the University of Michigan who studies how humans should work together with autonomous systems."
department: "Robotics Department"
question: "How should humans work together with autonomous systems?"
lead: "I develop data-driven and control-theoretic frameworks that let people, robots, and artificial intelligence agents collaborate in real time, so that the team exceeds what either could do alone."
selected_publications:
  - permalink: /publication/2025-IAV-Control-Blending
    venue: "IFAC Symposium on Intelligent Autonomous Vehicles, 2025"
  - permalink: /publication/2024-06-07-analysis-of-human-steering-2024-CPHS
    venue: "IFAC Workshop on Cyber-Physical Human Systems, 2024"
  - permalink: /publication/2024-06-06-generalized-two-point-model
    venue: "ASME Letters in Dynamic Systems and Control, 2024"
    note: "Finalist, Best Student Research Award"
  - permalink: /publication/2023-05-31-human-as-advisor-in-the-loop-for-autonomous-lane-keeping
    venue: "American Control Conference, 2023"
redirect_from:
  - /about/
  - /about.html
---

<section class="home__section home__section--wide" markdown="1">
## Research

I study how humans perceive the world and themselves, and how those perceptions turn into actions. In my framework, human decisions happen at three levels. I use control theory, system identification, stochastic modeling, and modern artificial intelligence methods to capture all three, and to build teams with interdependence, situational awareness, and trust.

{% include research-levels.html %}

[More about my research](/research/)
{: .home__more}
</section>

<section class="home__section" markdown="1">
## Where I apply it

<div markdown="1">
### Shared-autonomy vehicles

My doctoral work modeled how drivers steer when an autonomous controller shares the wheel. My [generalized two-point model](/publication/2024-06-06-generalized-two-point-model) reduced modeling error by 85% in replicating specific human steering behavior, and it lets a vehicle use the driver's steering to interpret ambiguous lane markings.

### Multi-robot construction in space

At Michigan, I study how humans team with multiple robots for space manufacturing and construction, including the repair and health monitoring of lunar landing pads.

### Sensing and control for machines

I collaborate on sensor fusion that detects faults in subsurface planetary drilling, and on [acoustic sensing for closed-loop control](/publication/2025-SFF-WAAM-Acoustic) in wire arc additive manufacturing.
</div>
</section>

<section class="home__section" markdown="1">
## Selected publications

<div markdown="1">
{% assign featured = site.publications | where: "permalink", "/publication/2026-IFAC-shared-autonomy-driver-behavior" | first %}
<div style="margin-bottom: 1.75rem; padding: 1.25rem 1.5rem; background: #edf2f7; border-radius: 4px">
  <p style="margin-bottom: 0.25rem">Featured paper, 2026 IFAC World Congress</p>
  <h3 style="margin: 0 0 0.6rem; font-size: 1.3rem; line-height: 1.3"><a href="{{ featured.url }}">{{ featured.title }}</a></h3>
  <p>Drivers change how they steer as an autonomous controller takes on more of the work. We studied 11 drivers at four levels of autonomous input and found that their behavior depends systematically on the autonomy level. Our generalized two-point model captures that change.</p>
  <p style="margin-bottom: 0"><a href="{{ featured.paperurl }}">Read the preprint (PDF)</a></p>
</div>

{% include selected-publications.html %}

[All publications](/publications/)
</div>
</section>

<section class="home__section" markdown="1">
## Teaching and mentoring

<div markdown="1">
At Rensselaer, I was a graduate teaching assistant for Mechatronics, where students rated me 4.81/5 (Spring 2024) and 4.50/5 (Fall 2023), and for Modeling & Control of Dynamic Systems (4.26/5, Fall 2022). I revised the Mechatronics magnetic levitation project to follow the engineering design process, so that students solve the problem themselves rather than follow explicit directions.

I have mentored 16 undergraduate, master's, and PhD students. Former mentees are now engineers at NASA and General Motors, and PhD students at Rensselaer.

I am prepared to teach controls, dynamics, robotics, and mechatronics, and I will develop new courses on human-autonomy teaming, state estimation, and engineering ethics.

[Future courses, teaching experience, and guest lectures](/teaching/)
</div>
</section>

<section class="home__section" markdown="1">
## Background

<div markdown="1">
My research focuses on the most efficient methods for teams to accomplish joint goals. My professional path has been less direct. I practiced as a patent litigation attorney at Weil, Gotshal & Manges LLP and Pillsbury Winthrop Shaw Pittman LLP. Analyzing complex technologies, from solar cells to the Internet and cellular standards, led me to discover my love of research and leave my legal career to pursue a PhD and, eventually, a career as a professor. During my PhD, I also worked on spacecraft navigation at Draper and on large language models at NASA Ames Research Center.

<dl class="facts">
  <dt>2026</dt><dd>PhD, Mechanical Engineering, Rensselaer Polytechnic Institute</dd>
  <dt>2025</dt><dd>MEng, Aeronautical Engineering, Rensselaer Polytechnic Institute</dd>
  <dt>2013</dt><dd>JD, University of Texas at Austin School of Law</dd>
  <dt>2010</dt><dd>BA, Physics, Texas A&amp;M University</dd>
</dl>
</div>
</section>

<section class="home__section" markdown="1">
## Selected Honors and fellowships

<dl class="facts">
  <dt>2026</dt><dd>NextProf Nexus</dd>
  <dt>2026</dt><dd>Schmidt Science Fellowship Finalist</dd>
  <dt>2025</dt><dd>WiscProf: Future Faculty in Engineering Workshop</dd>
  <dt>2024–2026</dt><dd>Link Foundation Modeling, Simulation &amp; Training Fellowship</dd>
  <dt>2024</dt><dd>National Science Foundation Cyber-Physical Human Systems Fellow</dd>
  <dt>2024</dt><dd>Carnegie Mellon University Rising Stars in Mechanical Engineering</dd>
</dl>
</section>
