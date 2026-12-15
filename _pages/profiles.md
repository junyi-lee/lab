---
layout: page
# layout: profiles
permalink: /people/
title: People
display_description: false
description: Current and former members of the Lee Lab.
nav: true
nav_order: 2

# profiles:
#   # if you want to include more than one profile, just replicate the following block
#   # and create one content file for each profile inside _pages/
#   - align: left
#     image: junyi_lee.jpeg
#     content: about_junyi_lee.md
#     image_circular: false # crops the image to make it circular
#     # more_info: >
#     #   <p>555 your office number</p>
#     #   <p>123 your address street</p>
#     #   <p>Your City, State 12345</p>
#   - align: left
#     image: prof_pic.jpg
#     content: about_einstein.md
#     image_circular: false # crops the image to make it circular
#     more_info: >
#       <p>555 your office number</p>
#       <p>123 your address street</p>
#       <p>Your City, State 12345</p>
---

{% assign pi = site.data.people.principal_investigator %}

## Principal Investigator

<div class="flex flex-col sm:flex-row items-start mb-6" style="gap: 2rem;">
  <div style="flex-shrink: 0; width: 160px;">
    <img src="{{ '/assets/img/' | append: pi.img | relative_url }}" class="rounded" style="width: 100%; height: auto; display: block;" alt="{{ pi.name }}">
  </div>
  <div>
    <h3 class="mt-0 mb-1 text-lg font-semibold">{{ pi.name }}</h3>
    <p class="my-1">
      {{ pi.role }}<br>
      {{ pi.department }}<br>
      {{ pi.institution }}<br>
      {{ pi.office }}<br>
      {{ pi.location }}
    </p>
    <p class="mb-0">
      <a href="{{ pi.profile_link | relative_url }}">Profile</a>
    </p>
  </div>
</div>


<!-- ## Principal Investigator

<div class="row mb-4 align-items-center">
  <div class="col-sm-auto mb-3 mb-sm-0">
    <img src="{{ '/assets/img/' | append: pi.img | relative_url }}" class="img-fluid rounded" style="max-width: 160px;" alt="{{ pi.name }}">
  </div>
  <div class="col">
    <h3 class="mt-0">{{ pi.name }}</h3>
    <p class="mb-1">
      {{ pi.role }}<br>
      {{ pi.department }}<br>
      {{ pi.institution }}<br>
      {{ pi.office }}<br>
      {{ pi.location }}
    </p>
    <p class="mb-0">
      <a href="{{ pi.profile_link | relative_url }}">Profile</a>
      &nbsp;·&nbsp;
      <a href="{% if pi.cv_link contains '://' %}{{ pi.cv_link }}{% else %}{{ pi.cv_link | relative_url }}{% endif %}" target="_blank" rel="noopener noreferrer" aria-label="CV (opens in new tab)">CV</a>
    </p>
  </div>
</div> -->

---
