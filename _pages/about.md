---
layout: about
title: about
permalink: /
subtitle:

profile:
  align: right
  image: 7714.png
  image_circular: false

selected_papers: false
announcements:
  enabled: true
  scrollable: false
  limit: 5
---

<style>
/* .selected-publications {
  margin-top: 0 !important;
} */

.profile {
  max-width: 170px;
}

.profile img {
  width: 100%;
  height: auto;
  more_info: |
    <div class="profile-links">
      <a href="mailto:sl3979@drexel.edu" aria-label="Email" title="Email">
        <i class="fa-solid fa-envelope" aria-hidden="true"></i>
      </a>
      <a href="https://scholar.google.com/citations?user=Fe8N_ZIAAAAJ" aria-label="Google Scholar" title="Google Scholar">
        <i class="ai ai-google-scholar" aria-hidden="true"></i>
      </a>
    </div>
}

.profile {
  position: relative;
}

.profile-links {
  position: absolute;
  top: 0;
  right: calc(100% + 8px);
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.profile-links a {
  display: grid;
  place-items: center;
  width: 32px;
  height: 32px;
  font-size: 17px;
}

@media (max-width: 767px) {
  .profile-links {
    position: static;
    flex-direction: row;
    justify-content: center;
    margin-top: 6px;
  }
}
</style>


Hi! My name is Seo-young Lee and I am a **postdoctoral researcher at A.J. Drexel Autism Institute**. I worked as a **Senior User Experience (UX) Manager at Samsung Life Insurance**. Also, I earned my **Ph.D. in Human-Centered Design** and **B.A. in Communication at Cornell University**.


My research examines how **emerging technologies shape human collaboration in healthcare**. I also investigate **how human-centered technologies can empower underserved populations, particularly autistic children and their families**, by considering the broader social ecosystems in which these technologies are used.


<section id="about-publications" markdown="1">

## Publications


{% include bib_search.liquid %}

<div class="pub-filters">
  <button data-filter="all">All</button>
  <button data-filter="ai">AI</button>
  <button data-filter="collaboration">Collaboration</button>
  <button data-filter="decision">Decision-Making</button>
  <button data-filter="healthcare">Healthcare</button>
  <button data-filter="design">Design</button>
  <button data-filter="underserved">Underserved Population</button>
</div>

<div id="pub-all" class="pub-group">
  <div class="publications">
    {% bibliography %}
  </div>
</div>

<div id="pub-ai" class="pub-group" style="display:none;">
  <div class="publications">
    {% bibliography --query @*[keywords ~= ai] %}
  </div>
</div>

<div id="pub-collaboration" class="pub-group" style="display:none;">
  <div class="publications">
    {% bibliography --query @*[keywords ~= collaboration] %}
  </div>
</div>

<div id="pub-decision" class="pub-group" style="display:none;">
  <div class="publications">
    {% bibliography --query @*[keywords ~= decision] %}
  </div>
</div>

<div id="pub-healthcare" class="pub-group" style="display:none;">
  <div class="publications">
    {% bibliography --query @*[keywords ~= healthcare] %}
  </div>
</div>

<div id="pub-design" class="pub-group" style="display:none;">
  <div class="publications">
    {% bibliography --query @*[keywords ~= design] %}
  </div>
</div>

<div id="pub-underserved" class="pub-group" style="display:none;">
  <div class="publications">
    {% bibliography --query @*[keywords ~= underserved] %}
  </div>
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const buttons = document.querySelectorAll(".pub-filters button");
  const groups = document.querySelectorAll(".pub-group");

  buttons.forEach(function (button) {
    button.addEventListener("click", function () {
      const filter = this.dataset.filter;

      groups.forEach(function (group) {
        group.style.display = "none";
      });

      document.getElementById("pub-" + filter).style.display = "block";

      buttons.forEach(function (btn) {
        btn.classList.remove("active");
      });

      this.classList.add("active");
    });
  });
});
</script>

</section>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    const publications = document.getElementById("about-publications");
    publications.closest("article").append(publications);
  });
</script>
