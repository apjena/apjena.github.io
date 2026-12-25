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
    cursor: pointer;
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
  <input type="text" id="quoteSearch" class="quote-input" placeholder="Search keyword or author..." oninput="resetAndFilter()" style="flex: 1; min-width: 180px;">
  <select id="ratingFilter" class="quote-input" onchange="resetAndFilter()">
    <option value="0">All Ratings</option>
    <option value="5">★★★★★ Only</option>
    <option value="4">★★★★☆ & Up</option>
  </select>
</div>

<!-- Auto-generated Tag Pills -->
{% assign all_tags = site.data.quotes | map: "tags" | compact | flatten | uniq | sort %}
{% if all_tags.size > 0 %}
<div style="margin-bottom: 1.5rem; display: flex; gap: 0.4rem; flex-wrap: wrap; align-items: center;">
  <small style="opacity: 0.8;">Keywords:</small>
  {% for tag in all_tags %}
    {% assign clean_tag = tag | downcase | strip %}
    <button type="button" class="button tag-pill" data-tag="{{ clean_tag | escape }}" onclick="selectTag(this.getAttribute('data-tag'))">
      #{{ tag }}
    </button>
  {% endfor %}
</div>
{% endif %}

<!-- Quotes List -->
<div id="quotesContainer">
  {% for q in site.data.quotes %}
    {% assign rating = q.rating | default: 0 %}
    <blockquote class="quote-item" data-rating="{{ rating }}" data-tags="{{ q.tags | join: ',' | downcase | escape }}">
      <div class="quote-body">
        {{ q.text | markdownify }}
      </div>
      <footer>
        — <strong>{{ q.author | default: "Unknown" }}</strong>
        {% if rating > 0 %}
          <span>({% for i in (1..rating) %}★{% endfor %})</span>
        {% endif %}
        {% if q.tags and q.tags.size > 0 %}
          <br>
          <small>Keywords: 
            {% for tag in q.tags %}
              {% assign clean_tag = tag | downcase | strip %}
              <a href="javascript:void(0)" data-tag="{{ clean_tag | escape }}" onclick="selectTag(this.getAttribute('data-tag'))">#{{ tag }}</a>{% unless forloop.last %}, {% endunless %}
            {% endfor %}
          </small>
        {% endif %}
      </footer>
    </blockquote>
  {% endfor %}
</div>

<!-- Empty State -->
<p id="noResultsMsg" style="display: none; text-align: center; opacity: 0.75; margin: 2rem 0;">
  No quotes match your current search or filters.
</p>

<!-- Pagination / Load More Controls -->
<div style="text-align: center; margin-top: 1.5rem;">
  <p id="quoteCount" style="font-size: 0.85em; opacity: 0.75;"></p>
  <button type="button" id="loadMoreBtn" class="button" onclick="loadMore()">Load More Quotes</button>
</div>

<script>
  const PAGE_SIZE = 20;
  let visibleLimit = PAGE_SIZE;
  let activeTag = '';
  let lastRandomIndex = -1;

  function selectTag(tag) {
    activeTag = (activeTag === tag) ? '' : tag;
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

  function updateActivePills() {
    document.querySelectorAll('.tag-pill').forEach(pill => {
      const isMatch = activeTag && pill.getAttribute('data-tag') === activeTag;
      pill.classList.toggle('active', isMatch);
    });
  }

  function filterQuotes() {
    const query = document.getElementById('quoteSearch').value.trim().toLowerCase();
    const minRating = parseInt(document.getElementById('ratingFilter').value, 10) || 0;
    const hasActiveFilters = Boolean(query || activeTag || minRating > 0);

    document.getElementById('resetBtn').style.display = hasActiveFilters ? 'inline-block' : 'none';
    updateActivePills();

    let matchedCount = 0;
    let shownCount = 0;

    document.querySelectorAll('.quote-item').forEach(el => {
      const text = el.innerText.toLowerCase();
      const rating = parseInt(el.getAttribute('data-rating'), 10) || 0;
      const tagsAttr = el.getAttribute('data-tags') || '';
      const itemTags = tagsAttr ? tagsAttr.split(',').map(t => t.trim()) : [];

      const matchesText = !query || text.includes(query);
      const matchesRating = rating >= minRating;
      const matchesTag = !activeTag || itemTags.includes(activeTag);

      if (matchesText && matchesRating && matchesTag) {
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

    document.getElementById('noResultsMsg').style.display = matchedCount === 0 ? 'block' : 'none';
    document.getElementById('quoteCount').innerText = matchedCount === 0 
      ? '' 
      : `Showing ${shownCount} of ${matchedCount} quotes`;
    document.getElementById('loadMoreBtn').style.display = (shownCount < matchedCount) ? 'inline-block' : 'none';
  }

  function showRandomQuote() {
    const quotes = Array.from(document.querySelectorAll('.quote-item'));
    if (!quotes.length) return;

    let randomIndex = Math.floor(Math.random() * quotes.length);
    if (quotes.length > 1 && randomIndex === lastRandomIndex) {
      randomIndex = (randomIndex + 1) % quotes.length;
    }
    lastRandomIndex = randomIndex;

    activeTag = '';
    document.getElementById('quoteSearch').value = '';
    document.getElementById('ratingFilter').value = '0';
    updateActivePills();

    quotes.forEach((el, index) => {
      el.style.display = (index === randomIndex) ? '' : 'none';
    });

    document.getElementById('noResultsMsg').style.display = 'none';
    document.getElementById('resetBtn').style.display = 'inline-block';
    document.getElementById('loadMoreBtn').style.display = 'none';
    document.getElementById('quoteCount').innerText = 'Showing 1 random quote';
  }

  function resetQuotes() {
    activeTag = '';
    lastRandomIndex = -1;
    document.getElementById('quoteSearch').value = '';
    document.getElementById('ratingFilter').value = '0';
    resetAndFilter();
  }

  document.addEventListener('DOMContentLoaded', filterQuotes);
</script>
