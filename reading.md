---
layout: default
---

<link rel="stylesheet" href="/assets/style.css">
<script src="/assets/theme.js"></script>

<main>

<h2>Things I Find Interesting</h2>

<p><em>Papers, essays and resources by other people that I keep coming back to.</em></p>

<div class="filters">
  <button class="filter active" data-filter="all">all</button><span class="sep">|</span><button class="filter" data-filter="paper">paper</button><span class="sep">|</span><button class="filter" data-filter="essay">essay</button><span class="sep">|</span><button class="filter" data-filter="book">book</button><span class="sep">|</span><button class="filter" data-filter="notes">notes</button><span class="sep">|</span><button class="filter" data-filter="cognitive-science">cognitive science</button><span class="sep">|</span><button class="filter" data-filter="language-models">language models</button><span class="sep">|</span><button class="filter" data-filter="reinforcement-learning">reinforcement learning</button>
</div>

<ul class="reading-list">
  <li data-tags="paper cognitive-science">
    <a href="https://cocosci.princeton.edu/tom/papers/LabPublications/GrowMind.pdf" target="_blank" rel="noopener">How to Grow a Mind: Statistics, Structure, and Abstraction</a> ↗
    <div class="meta">Tenenbaum, Kemp, Griffiths &amp; Goodman · Science, 2011</div>
    <div class="tags">paper · cognitive science</div>
  </li>

  <li data-tags="essay language-models">
    <a href="https://nsaphra.net/post/uncanny/" target="_blank" rel="noopener">Life on the Uncanny Precipice</a> ↗
    <div class="meta">Naomi Saphra</div>
    <div class="tags">essay · language models</div>
  </li>
</ul>

<div class="center">
  <a href="/">← Back to Home</a>
</div>

</main>

<script>
  (function () {
    var buttons = document.querySelectorAll('.filter');
    var items = document.querySelectorAll('.reading-list li');
    buttons.forEach(function (btn) {
      btn.addEventListener('click', function () {
        var tag = btn.getAttribute('data-filter');
        buttons.forEach(function (b) { b.classList.toggle('active', b === btn); });
        items.forEach(function (li) {
          var tags = li.getAttribute('data-tags').split(' ');
          li.style.display = (tag === 'all' || tags.indexOf(tag) !== -1) ? '' : 'none';
        });
      });
    });
  })();
</script>
