---
title: Alex Olhava
hide_title: true
sidebar: true
---

<!--
The left column (photo + contact links) is the <aside class="sidebar"> below;
everything inside <div class="about-main"> is the text column beside it.
On narrow screens the sidebar stacks above the text.

Sidebar width (= photo width) and text-column width are knobs in assets/css/style.css:
  --photo    sidebar / photo width
  --measure  width of the text column
-->

<div class="about" markdown="0">
  <aside class="sidebar">
    <img src="{{ '/assets/img/profile.jpeg' | relative_url }}" alt="Photo of Alex Olhava">
    <ul class="links">
      <li><a href="mailto:{{ site.email }}">Email</a></li>
      <li><a href="{{ site.linkedin }}">LinkedIn</a></li>
      <li><a href="{{ site.github }}">GitHub</a></li>
      <!-- <li><a href="{{ '/assets/files/cv.pdf' | relative_url }}">CV</a></li> -->
    </ul>
  </aside>
  <div class="about-main" markdown="1">

# About me

<!-- One or two sentences: who you are, where you are, what you work on. -->
I'm a mathematics PhD student at Northwestern University working in probability theory.

## Research interests

<!-- Replace with the real list. Keep it to a handful of lines. -->
I am broadly interested in probability and statistics of high dimensional systems (spin models, random matrices, random graphs) and applications towards machine learning. I also currently work on AI safety research focusing on model collusion at Lida/SPAR. As an undergraduate, I worked on random matrix theory under Vadim Gorin at UC Berkeley.


## A few personal facts

<!-- Three to six short lines. This is the part people actually read. -->
I enjoy outdoor activities like hiking, skiing, sailing, and recently bird watching. At one point I could read latin, but now I only am only literate in english.
Occasionally I write [poetry]({{ '/poetry/' | relative_url }}) which I may infrequently post.

## Friends

<!-- Add or remove rows freely. -->
<div class="friends" markdown="1">
- [Alice Cannon](https://sites.google.com/brown.edu/alicecannon/home)
- [Jingyuan Chen](https://jingyuanchenxyz.github.io/)
- [Jad Damaj](https://math.berkeley.edu/~jdamaj/)
- [Vadim Gorin](https://www.stat.berkeley.edu/~vadicgor/)
- [Yuhan Jiang](https://math.berkeley.edu/~jyh/)
- [Serkan Salik](https://serkansalik.github.io/)
- [Julie Shields](https://juliptic.github.io)
- [David Stephens](https://davidstephens1104-hash.github.io/)
</div>

  </div>
</div>
