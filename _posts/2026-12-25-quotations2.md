---
layout: post
title: "All quotations are Lies! (Well Sometimes)"
tags: [quotes, collection]
---

<style>
.quotes-wrapper { --q-accent: var(--link, #3b82f6); --q-border: rgba(128,128,128,0.25); --q-surface: rgba(128,128,128,0.05); --q-surface-hover: rgba(128,128,128,0.1); --q-muted: rgba(128,128,128,0.85); --q-star: #e5a93c; max-width: 100%; }
.quotes-toolbar { display: flex; flex-wrap: wrap; gap: 0.5rem; align-items: center; padding: 0.65rem 0.75rem; margin-bottom: 0.75rem; background: var(--q-surface); border: 1px solid var(--q-border); border-radius: 8px; }
.quote-input { padding: 0.4rem 0.7rem; border: 1px solid var(--q-border); border-radius: 6px; background: transparent; color: inherit; font-family: inherit; font-size: 0.88rem; }
.quote-input:focus { outline: none; border-color: var(--q-accent); }
.quote-search-wrap { position: relative; flex: 1 1 180px; display: flex; align-items: center; }
.quote-search-wrap .quote-input { width: 100%; padding-left: 1.85rem; }
.quote-search-icon { position: absolute; left: 0.6rem; font-size: 0.8rem; opacity: 0.55; pointer-events: none; }
.q-btn { padding: 0.4rem 0.75rem; border-radius: 6px; border: 1px solid var(--q-border); background: transparent; color: inherit; font-family: inherit; font-size: 0.86rem; font-weight: 500; cursor: pointer; display: inline-flex; align-items: center; gap: 0.3rem; }
.q-btn:hover { background: var(--q-surface-hover); }
.q-btn-primary { background: var(--q-accent); color: #fff; border-color: var(--q-accent); }
.q-btn-primary:hover { opacity: 0.9; background: var(--q-accent); }
.tag-accordion { margin-bottom: 1.15rem; border: 1px solid var(--q-border); border-radius: 8px; background: var(--q-surface); overflow: hidden; }
.tag-accordion summary { padding: 0.5rem 0.75rem; font-size: 0.84rem; font-weight: 500; color: var(--q-muted); cursor: pointer; user-select: none; display: flex; align-items: center; justify-content: space-between; list-style: none; }
.tag-accordion summary::-webkit-details-marker { display: none; }
.tag-accordion summary:hover { color: inherit; background: var(--q-surface-hover); }
.tag-accordion-chevron { font-size: 0.75rem; transition: transform 0.2s ease; }
.tag-accordion[open] .tag-accordion-chevron { transform: rotate(180deg); }
.tag-active-badge { font-size: 0.76rem; color: var(--q-accent); font-weight: 600; margin-left: 0.4rem; }
.tag-cloud { display: flex; flex-wrap: wrap; gap: 0.35rem; padding: 0.65rem 0.75rem; border-top: 1px solid var(--q-border); }
.tag-pill { font-size: 0.76rem !important; padding: 0.16rem 0.55rem !important; border-radius: 999px !important; border: 1px solid var(--q-border) !important; background: transparent !important; color: inherit !important; cursor: pointer; margin: 0 !important; line-height: 1.3; }
.tag-pill:hover { border-color: var(--q-accent) !important; color: var(--q-accent) !important; }
.tag-pill.active { background-color: var(--q-accent) !important; color: #fff !important; border-color: var(--q-accent) !important; }
#quotesContainer { display: flex; flex-direction: column; gap: 0.6rem; }
.quote-item { margin: 0 !important; padding: 0.75rem 1rem !important; background: var(--q-surface); border: 1px solid var(--q-border) !important; border-left: 3px solid var(--q-accent) !important; border-radius: 7px; font-style: normal; }
.quote-item:hover { background: var(--q-surface-hover); }
.quote-body { font-size: 0.96rem; line-height: 1.48; margin-bottom: 0.45rem; }
.quote-body p:first-child { margin-top: 0; }
.quote-body p:last-child { margin-bottom: 0; }
.quote-footer { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 0.4rem; font-size: 0.82rem; color: var(--q-muted); }
.quote-author-wrap { display: inline-flex; align-items: center; gap: 0.4rem; }
.quote-author-wrap strong { color: inherit; font-weight: 600; }
.quote-stars { color: var(--q-star); letter-spacing: 0.5px; font-size: 0.82rem; }
.quote-inline-tags { display: flex; flex-wrap: wrap; gap: 0.25rem; }
.quote-inline-tag { font-size: 0.72rem; padding: 0.05rem 0.42rem; border-radius: 4px; background: var(--q-surface-hover); color: var(--q-muted); text-decoration: none !important; cursor: pointer; }
.quote-inline-tag:hover { background: var(--q-accent); color: #fff !important; }
.empty-state { display: none; text-align: center; padding: 1.75rem 1rem; border: 1px dashed var(--q-border); border-radius: 8px; color: var(--q-muted); margin: 0.75rem 0; }
.quotes-pagination { text-align: center; margin-top: 1.25rem; }
</style>

<div class="quotes-wrapper">
<div class="quotes-toolbar">
  <button type="button" id="randomBtn" class="q-btn q-btn-primary"><span>🎲</span> Random</button>
  <button type="button" id="resetBtn" class="q-btn" style="display: none;">✕ Reset</button>
  <div class="quote-search-wrap">
    <span class="quote-search-icon">🔍</span>
    <input type="text" id="quoteSearch" class="quote-input" placeholder="Search keyword or author...">
  </div>
  <select id="ratingFilter" class="quote-input" aria-label="Filter by rating">
    <option value="0">All Ratings</option>
    <option value="5">★★★★★ Only</option>
    <option value="4">★★★★☆ & Up</option>
  </select>
</div>

{% assign all_tags = site.data.quotes | map: "tags" | compact | flatten | uniq | sort %}
{% if all_tags.size > 0 %}
<details id="tagAccordion" class="tag-accordion">
  <summary>
    <span>🏷️ Browse Topics ({{ all_tags.size }}) <span id="activeTagLabel" class="tag-active-badge"></span></span>
    <span class="tag-accordion-chevron">▼</span>
  </summary>
  <div class="tag-cloud">
    {% for tag in all_tags %}
      {% assign clean_tag = tag | downcase | strip %}
      <button type="button" class="tag-pill" data-tag="{{ clean_tag | escape }}">#{{ tag }}</button>
    {% endfor %}
  </div>
</details>
{% endif %}

<div id="quotesContainer">
  {% for q in site.data.quotes %}
    {% assign rating = q.rating | default: 0 %}
    <blockquote class="quote-item" data-rating="{{ rating }}" data-tags="{{ q.tags | join: ',' | downcase | escape }}">
      <div class="quote-body">{{ q.text | markdownify }}</div>
      <footer class="quote-footer">
        <div class="quote-author-wrap">
          <strong>— {{ q.author | default: "Unknown" }}</strong>
          {% if rating > 0 %}
            <span class="quote-stars" title="{{ rating }} out of 5 stars">{% for i in (1..rating) %}★{% endfor %}</span>
          {% endif %}
        </div>
        {% if q.tags and q.tags.size > 0 %}
          <div class="quote-inline-tags">
            {% for tag in q.tags %}
              {% assign clean_tag = tag | downcase | strip %}
              <a href="javascript:void(0)" class="quote-inline-tag" data-tag="{{ clean_tag | escape }}">#{{ tag }}</a>
            {% endfor %}
          </div>
        {% endif %}
      </footer>
    </blockquote>
  {% endfor %}
</div>

<div id="noResultsMsg" class="empty-state">
  <p style="margin: 0 0 0.6rem 0; font-size: 0.95rem;">No quotes match your current filters.</p>
  <button type="button" id="emptyResetBtn" class="q-btn">Clear Filters</button>
</div>

<div class="quotes-pagination">
  <p id="quoteCount" style="font-size: 0.82em; color: var(--q-muted); margin-bottom: 0.5rem;"></p>
  <button type="button" id="loadMoreBtn" class="q-btn">Load More Quotes</button>
</div>
</div>

<script>
(function() {
  var PAGE_SIZE = 25;
  var visibleLimit = PAGE_SIZE;
  var activeTag = '';
  var lastRandomIndex = -1;
  var searchInput = document.getElementById('quoteSearch');
  var ratingFilter = document.getElementById('ratingFilter');
  var resetBtn = document.getElementById('resetBtn');
  var emptyResetBtn = document.getElementById('emptyResetBtn');
  var randomBtn = document.getElementById('randomBtn');
  var loadMoreBtn = document.getElementById('loadMoreBtn');
  var quoteCountEl = document.getElementById('quoteCount');
  var noResultsEl = document.getElementById('noResultsMsg');
  var tagAccordion = document.getElementById('tagAccordion');
  var activeTagLabel = document.getElementById('activeTagLabel');
  function selectTag(tag) {
    activeTag = (activeTag === tag) ? '' : tag;
    if (tagAccordion && activeTag) tagAccordion.open = true;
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
    document.querySelectorAll('.tag-pill').forEach(function(pill) {
      var isMatch = activeTag && pill.getAttribute('data-tag') === activeTag;
      pill.classList.toggle('active', Boolean(isMatch));
    });
    if (activeTagLabel) activeTagLabel.textContent = activeTag ? ' • #' + activeTag : '';
  }
  function filterQuotes() {
    var query = searchInput ? searchInput.value.trim().toLowerCase() : '';
    var minRating = ratingFilter ? (parseInt(ratingFilter.value, 10) || 0) : 0;
    var hasActiveFilters = Boolean(query || activeTag || minRating > 0);
    if (resetBtn) resetBtn.style.display = hasActiveFilters ? 'inline-flex' : 'none';
    updateActivePills();
    var matchedCount = 0;
    var shownCount = 0;
    document.querySelectorAll('.quote-item').forEach(function(el) {
      var text = el.textContent.toLowerCase();
      var rating = parseInt(el.getAttribute('data-rating'), 10) || 0;
      var tagsAttr = el.getAttribute('data-tags') || '';
      var itemTags = tagsAttr ? tagsAttr.split(',').map(function(t) { return t.trim(); }) : new Array();
      var matchesText = !query || text.indexOf(query) !== -1;
      var matchesRating = rating >= minRating;
      var matchesTag = !activeTag || itemTags.indexOf(activeTag) !== -1;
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
    if (noResultsEl) noResultsEl.style.display = matchedCount === 0 ? 'block' : 'none';
    if (quoteCountEl) quoteCountEl.textContent = matchedCount === 0 ? '' : 'Showing ' + shownCount + ' of ' + matchedCount + ' quotes';
    if (loadMoreBtn) loadMoreBtn.style.display = (shownCount < matchedCount) ? 'inline-flex' : 'none';
  }
  function showRandomQuote() {
    var quotes = Array.from(document.querySelectorAll('.quote-item'));
    if (!quotes.length) return;
    var randomIndex = Math.floor(Math.random() * quotes.length);
    if (quotes.length > 1 && randomIndex === lastRandomIndex) randomIndex = (randomIndex + 1) % quotes.length;
    lastRandomIndex = randomIndex;
    activeTag = '';
    if (searchInput) searchInput.value = '';
    if (ratingFilter) ratingFilter.value = '0';
    updateActivePills();
    quotes.forEach(function(el, index) { el.style.display = (index === randomIndex) ? '' : 'none'; });
    if (noResultsEl) noResultsEl.style.display = 'none';
    if (resetBtn) resetBtn.style.display = 'inline-flex';
    if (loadMoreBtn) loadMoreBtn.style.display = 'none';
    if (quoteCountEl) quoteCountEl.textContent = 'Showing 1 random quote';
  }
  function resetQuotes() {
    activeTag = '';
    lastRandomIndex = -1;
    if (searchInput) searchInput.value = '';
    if (ratingFilter) ratingFilter.value = '0';
    resetAndFilter();
  }
  if (randomBtn) randomBtn.addEventListener('click', showRandomQuote);
  if (resetBtn) resetBtn.addEventListener('click', resetQuotes);
  if (emptyResetBtn) emptyResetBtn.addEventListener('click', resetQuotes);
  if (loadMoreBtn) loadMoreBtn.addEventListener('click', loadMore);
  if (searchInput) searchInput.addEventListener('input', resetAndFilter);
  if (ratingFilter) ratingFilter.addEventListener('change', resetAndFilter);
  document.addEventListener('click', function(e) {
    var tagTarget = e.target.closest('[data-tag]');
    if (tagTarget) {
      e.preventDefault();
      selectTag(tagTarget.getAttribute('data-tag'));
    }
  });
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', filterQuotes);
  } else {
    filterQuotes();
  }
})();
</script>
