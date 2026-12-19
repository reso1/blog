---
layout: default
---

## About Me

I am a Ph.D. candidate in the School of Computing Science at Simon Fraser University (SFU). My advisor is Professor [Hang Ma](https://www2.cs.sfu.ca/~hangma/) in the [AIRob Lab](https://airob-group.github.io/).
My research integrates artificial intelligence, robotics, and operations research. I exploit the structure of robot planning problems to make graph search and mathematical optimization scale to larger teams. I study how robots can divide a workspace for coverage, coordinate their trajectories, and plan task sequences and motions together. Applications include warehouse logistics, infrastructure inspection, and precision agriculture.
As a research intern at Augmenta (December 2025–April 2026), I used graphs of convex sets to minimize the cost of routing conduits through 3D building designs. Previously, I was a research assistant with Professor [Tin Lun Lam](https://www.freeformrobotics.org/tllam/) at the Shenzhen Institute of Artificial Intelligence and Robotics for Society (2021–2022). I completed my master's degree at East China Normal University (ECNU) with Professor [Xinyu Zhang](https://faculty.ecnu.edu.cn/_s43/zxy2/main.psp).

<hr>

## Research
<table class="research-projects">
<tbody>
  {% for project in site.data.projects %}
    {% include research_project.html project=project %}
  {% endfor %}
</tbody>
</table>
