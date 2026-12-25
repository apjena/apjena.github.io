---
layout: post
title: "My Curated Quotations"
tags: [quotes, collection]
---

<div style="margin-bottom: 1.5rem;">
  <input type="text" id="quoteSearch" placeholder="Search keyword or author..." onkeyup="filterQuotes()">
  <select id="ratingFilter" onchange="filterQuotes()">
    <option value="0">All Ratings</option>
    <option value="5">★★★★★ Only</option>
    <option value="4">★★★★☆ & Up</option>
  </select>
</div>

<div id="quotesContainer">
  {% for q in site.data.quotes %}
  <blockquote class="quote-item" data-rating="{{ q.rating }}" data-tags="{{ q.tags | join: ',' | downcase }}">
    <p>"{{ q.text }}"</p>
    <footer>
      — <strong>{{ q.author }}</strong> 
      <span>({% for i in (1..q.rating) %}★{% endfor %})</span>
      <br>
      <small>Keywords: {{ q.tags | join: ", " }}</small>
    </footer>
  </blockquote>
  {% endfor %}
</div>

<script>
function filterQuotes() {
  const query = document.getElementById('quoteSearch').value.toLowerCase();
  const minRating = parseInt(document.getElementById('ratingFilter').value);
  
  document.querySelectorAll('.quote-item').forEach(el => {
    const text = el.innerText.toLowerCase();
    const rating = parseInt(el.getAttribute('data-rating'));
    const matchesSearch = text.includes(query);
    const matchesRating = rating >= minRating;
    el.style.display = (matchesSearch && matchesRating) ? '' : 'none';
  });
}
</script>
