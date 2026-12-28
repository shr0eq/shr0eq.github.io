---
layout: page
title: Quantum Computing Engineer at SAIT
description: "Won-Young Choi (최원영), Quantum Computing Engineer at Samsung Advanced Institute of Technology (SAIT) and Ph.D. student at Seoul National University. Spintronics and quantum computing."
profile_page: true
image: /assets/images/profile-2.jpeg
---

## About

I am Won-Young Choi (최원영), a Quantum Computing Engineer at **Samsung Advanced Institute of Technology (SAIT)** and a
Ph.D. student in Materials Science and Engineering at **Seoul National University**.

<p class="kw">Research Areas: Spintronics · Quantum Computing</p>

Explore my [CV]({{ '/cv/' | relative_url }}), [publications]({{ '/publications/' | relative_url }}), and [research projects]({{ '/project/' | relative_url }}), or visit my [Google Scholar profile](https://scholar.google.com/citations?user=NDs_xlsAAAAJ&hl=en).

## News

{% assign archive = site.pages | where: 'url', '/news/' | first %}
{% assign entries = archive.content | split: '<div class="news-item" id="' %}
<ul class="news-summary" id="home-news">
  {% for entry in entries offset:1 %}
  {% assign anchor = entry | split: '"' | first %}
  {% assign headline = entry | split: '<h3>' | last | split: '</h3>' | first %}
  <li{% if forloop.index > 5 %} style="display:none"{% endif %}><span class="n-date">{{ anchor | remove_first: 'n-' }}</span><a class="n-title" href="{{ '/news/' | relative_url }}#{{ anchor }}">{{ headline }}</a></li>
  {% endfor %}
</ul>
<nav id="home-news-pages" aria-label="News pages"></nav>
<style>
  #home-news-pages button { appearance: none; border: 0; border-radius: 0; box-shadow: none; background: transparent; padding: .25rem .4rem; color: #666; font: inherit; cursor: pointer; }
  #home-news-pages button[aria-current="page"] { font-weight: 700; text-decoration: underline; text-underline-offset: .2em; }
  #home-news-pages button:hover { text-decoration: underline; }
</style>
<script>
(() => {
  const items = Array.from(document.querySelectorAll('#home-news > li'));
  const nav = document.getElementById('home-news-pages');
  const buttons = [];
  const pageSize = 5;
  for (let start = 0; start < items.length; start += pageSize) {
    const button = document.createElement('button');
    button.type = 'button';
    button.textContent = String(buttons.length + 1);
    button.setAttribute('aria-controls', 'home-news');
    button.addEventListener('click', () => {
      items.forEach((item, index) => {
        item.style.display = index >= start && index < start + pageSize ? '' : 'none';
      });
      buttons.forEach(other => other.removeAttribute('aria-current'));
      button.setAttribute('aria-current', 'page');
    });
    buttons.push(button);
    nav.appendChild(button);
  }
  if (buttons.length > 1) buttons[0].setAttribute('aria-current', 'page');
  else nav.hidden = true;
})();
</script>

<p style="margin-top:16px"><a href="{{ '/news/' | relative_url }}">See all news &rarr;</a></p>
