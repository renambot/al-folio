---
layout: post
title: Riccardo Bonfanti defends his MS thesis in the Arcade
date: 2026-12-04
related_posts: true
tags: [event, research, vr]
image: "assets/img/bonfanti-presenting-800.webp"
---

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/bonfanti-cave2.jpg" avoid_scaling=true class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Exploring 3D Gaussian Splatting scenes across the tiled stereoscopic displays of CAVE2.
</div>

Congratulations to EVL MS student Riccardo Bonfanti, who defended the thesis
**"Head-Centered Sorting and Color Evaluation for 3D Gaussian Splatting on Tiled Stereoscopic Displays"**
on Friday, December 4, 2026, in the Arcade. Riccardo holds a B.S. from Politecnico di Milano and was advised by EVL faculty member Saeed Boorboor.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/bonfanti-presenting-800.webp" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Riccardo Bonfanti presenting WallSplat running on CAVE2, the Arcade display wall and the CAVERN stereo wall.
</div>

### The work

The thesis presents **WallSplat**, a 3D Gaussian Splatting renderer for head-tracked, tiled stereoscopic displays, with one rendering process per display.

- Existing renderers sort the Gaussians and compute their colors separately for each eye. That duplicates work, and nothing guarantees that neighboring displays agree.
- WallSplat does the sorting and color evaluation once per display, from the tracked center of the viewer's head, and shares the result between both eyes. Projection and rasterization still run per eye.
- Gaussians are sorted by their distance to the head rather than by depth on each display, so the order does not depend on how a display is oriented.
- An error bound limits color sharing to where every pixel stays within one 8-bit level of rendering each eye separately.

WallSplat was tested on a 22-display CAVE and on a two-panel stereo wall, with scenes of up to 106 million Gaussians.
Sharing the work cut frame time by up to 2.4 ms, at a mean FLIP difference of 0.011 compared with rendering each eye separately.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/bonfanti-committee-800.webp" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Explaining the head-centered ordering of the Gaussians to the committee and audience in the Arcade.
</div>

### Committee

- Dr. Saeed Boorboor, chair and advisor
- Dr. Luc Renambot
- Dr. Marco Gribaudo, Politecnico di Milano

The work was partially supported by [NSF award #2320261](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2320261),
"Research Infrastructure: MRI: Track 2 Acquisition of Data Observation and Computation Collaboratory (DOCC)",
and by the U.S. Department of Energy, Office of Science, Advanced Scientific Computing Research (ASCR),
Competitive Portfolios Project "PIONEER: Program for Intelligent Optimization for Next-generation Experiments, Exploration, and Research",
under Contract DE-AC02-06CH11357.

Congratulations, Riccardo!
