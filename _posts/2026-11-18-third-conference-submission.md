---
layout: post
title: Third submission, 80 minutes before the end of Tuesday, AoE

images:
  - /assets/img/2026-11-18-third-conference-submission/1.jpeg
  - /assets/img/2026-11-18-third-conference-submission/2.jpeg
  - /assets/img/2026-11-18-third-conference-submission/3.jpeg
  - /assets/img/2026-11-18-third-conference-submission/4.jpeg
  - /assets/img/2026-11-18-third-conference-submission/5.jpeg

---
Chaeri, Chaeyoung, and I submitted our **third** paper together, almost a year after our very first one. This one is about finding the same function across differently compiled binaries, even after the compiler has inlined it into another function. Hope it went through well—once more.

<!--more-->

<div id="carouselExampleControls" class="carousel slide mb-4" data-ride="carousel">
    <div class="carousel-inner">
        {% for img in page.images %}
            <div class="carousel-item {% if forloop.first %}active{% endif %}">
                <img src="{{ img }}" class="d-block w-100" alt="">
            </div>
        {% endfor %}
    </div>
    <a class="carousel-control-prev" href="#carouselExampleControls" role="button" data-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
        <span class="sr-only">Previous</span>
    </a>
    <a class="carousel-control-next" href="#carouselExampleControls" role="button" data-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true"></span>
        <span class="sr-only">Next</span>
    </a>
</div>

The screens are blurred on purpose: the paper is under anonymous review.
