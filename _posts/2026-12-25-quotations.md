---
layout: post
title: "All quotations are Lies! (Well Sometimes)"
tags: [quotes, collection]
---

<style>
  .quote-input {
    padding: 0.45rem 0.75rem;
    border: 1px solid var(--border, #ccc);
    border-radius: 4px;
    background: transparent;
    color: inherit;
    font-family: inherit;
  }
  .tag-pill {
    font-size: 0.8em !important;
    padding: 0.15rem 0.6rem !important;
    border-radius: 20px !important;
    margin: 0 !important;
  }
  .tag-pill.active {
    background-color: var(--link, #337ab7) !important;
    color: #fff !important;
    border-color: var(--link, #337ab7) !important;
  }
</style>

<!-- Controls Bar -->
<div style="margin-bottom: 1rem; display: flex; gap: 0.5rem; flex-wrap: wrap; align-items: center;">
  <button type="button" class="button" onclick="showRandomQuote()">🎲 Random Quote</button>
  <button type="button" id="resetBtn" class="button" onclick="resetQuotes()" style="display: none;">Show All</button>
  
  <input type="text" id="quoteSearch" class="quote-input" placeholder="Search keyword or author..." onkeyup="resetAndFilter()" style="flex: 1; min-width: 180px;">
  
  <select id="ratingFilter" class="quote-input" onchange="resetAndFilter()">
    <option value="0">All Ratings</option>
    <option value="5">★★★★★ Only</option>
    <option value="4">★★★★☆ & Up</option>
  </select>
</div>

<!-- Auto-generated Tag Pills -->
{% assign all_tags = site.data.quotes | map: "tags" | flatten | uniq | sort %}
<div style="margin-bottom: 1.5rem; display: flex; gap: 0.4rem; flex-wrap: wrap; align-items: center;">
  <small style="opacity: 0.8;">Keywords:</small>
  {% for tag in all_tags %}
    <button type="button" class="button tag-pill" data-tag="{{ tag | downcase }}" onclick="selectTag('{{ tag | downcase }}')">
      #{{ tag }}
    </button>
  {% endfor %}
</div>

<!-- Quotes List -->
<div id="quotesContainer">
  {% for q in site.data.quotes %}
  <blockquote class="quote-item" data-rating="{{ q.rating }}" data-tags="{{ q.tags | join: ',' | downcase }}">
    <div class="quote-body">
      {{ q.text | markdownify }}
    </div>
    <footer>
      — <strong>{{ q.author }}</strong> 
      <span>({% for i in (1..q.rating) %}★{% endfor %})</span>
      <br>
      <small>Keywords: 
        {% for tag in q.tags %}
          <a href="javascript:void(0)" onclick="selectTag('{{ tag | downcase }}')">#{{ tag }}</a>{% unless forloop.last %}, {% endunless %}
        {% endfor %}
      </small>
    </footer>
  </blockquote>
  {% endfor %}
</div>

<!-- Pagination / Load More Controls -->
<div style="text-align: center; margin-top: 1.5rem;">
  <p id="quoteCount" style="font-size: 0.85em; opacity: 0.75;"></p>
  <button type="button" id="loadMoreBtn" class="button" onclick="loadMore()">Load More Quotes</button>
</div>

<script>
const PAGE_SIZE = 20;
let visibleLimit = PAGE_SIZE;

function selectTag(tag) {
  const searchInput = document.getElementById('quoteSearch');
  searchInput.value = (searchInput.value.toLowerCase() === tag) ? '' : tag;
  resetAndFilter();
}

function resetAndFilter() {
  visibleLimit = PAGE_SIZE;
  filterQuotes();
}

function loadMore() {
  visibleLimit += PAGE_SIZE;
  filterQuotes();
}

function updateActivePills(query) {
  document.querySelectorAll('.tag-pill').forEach(pill => {
    const isMatch = query && pill.getAttribute('data-tag') === query;
    pill.classList.toggle('active', isMatch);
  });
}

function filterQuotes() {
  document.getElementById('resetBtn').style.display = 'none';
  const query = document.getElementById('quoteSearch').value.toLowerCase();
  const minRating = parseInt(document.getElementById('ratingFilter').value || 0);
  
  updateActivePills(query);

  let matchedCount = 0;
  let shownCount = 0;
  
  document.querySelectorAll('.quote-item').forEach(el => {
    const text = el.innerText.toLowerCase();
    const rating = parseInt(el.getAttribute('data-rating'));
    const isMatch = text.includes(query) && (rating >= minRating);
    
    if (isMatch) {
      matchedCount++;
      if (shownCount < visibleLimit) {
        el.style.display = '';
        shownCount++;
      } else {
        el.style.display = 'none';
      }
    } else {
      el.style.display = 'none';
    }
  });

  document.getElementById('quoteCount').innerText = `Showing ${shownCount} of ${matchedCount} quotes`;
  document.getElementById('loadMoreBtn').style.display = (shownCount < matchedCount) ? 'inline-block' : 'none';
}

function showRandomQuote() {
  const quotes = Array.from(document.querySelectorAll('.quote-item'));
  if (!quotes.length) return;
  
  const randomIndex = Math.floor(Math.random() * quotes.length);
  quotes.forEach((el, index) => {
    el.style.display = (index === randomIndex) ? '' : 'none';
  });
  
  updateActivePills('');
  document.getElementById('resetBtn').style.display = 'inline-block';
  document.getElementById('loadMoreBtn').style.display = 'none';
  document.getElementById('quoteCount').innerText = 'Showing 1 random quote';
  document.getElementById('quoteSearch').value = '';
  document.getElementById('ratingFilter').value = '0';
}

function resetQuotes() {
  document.getElementById('quoteSearch').value = '';
  document.getElementById('ratingFilter').value = '0';
  resetAndFilter();
}

document.addEventListener('DOMContentLoaded', filterQuotes);
</script>
