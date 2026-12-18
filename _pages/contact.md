---
layout: page
permalink: /contact/
title: Contact
display_description: false
description: Map of Old Dominion University's Physics Department
nav: true
nav_order: 5
---

{% assign pi = site.data.people.principal_investigator %}

We are located at 4600 Elkhorn Ave, Norfolk, VA 23529. Drop us an e-mail, phone call, and/or come by to visit us!

<h2 class="mt-0 mb-1 text-lg font-semibold">{{ pi.name }}</h2>
<p class="my-1">
  {{ pi.role }}<br>
  {{ pi.department }}<br>
  {{ pi.institution }}<br>
  {{ pi.office }}<br>
  {{ pi.location }}<br>
  {{ pi.phone }}<br>
  <a href="mailto:{{ site.data.socials.email }}">E-mail</a>
</p>

## Map

<div class="mt-3 mb-4">
  <iframe src="https://www.google.com/maps/d/embed?mid=16v2GcYOGOlcW9Z44YW-5XBUoDgtuL3Y&ehbc=2E312F&noprof=1" width="100%" height="480"></iframe>
</div>

The physics department is shown as a red pin on the map above. The nearest parking is shown as a blue pin. Please see [ODU Parking Services](https://www.odu.edu/parking) for current rates and information.
