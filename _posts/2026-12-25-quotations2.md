---
layout: post
title: "All quotations are Lies! (Well Sometimes)"
tags: [quotes, collection]
---

<style>
  .quotes-wrapper {
    --q-accent: var(--link, #3b82f6);
    --q-border: color-mix(in srgb, currentColor 14%, transparent);
    --q-surface: color-mix(in srgb, currentColor 3.5%, transparent);
    --q-surface-hover: color-mix(in srgb, currentColor 6.5%, transparent);
    --q-muted: color-mix(in srgb, currentColor 65%, transparent);
    --q-star: #e5a93c;
    max-width: 100%;
  }

  /* Compact Toolbar */
  .quotes-toolbar {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    align-items: center;
    padding: 0.65rem 0.75rem;
    margin-bottom: 0.75rem;
    background: var(--q-surface);
    border: 1px solid var(--q-border);
    border-radius: 8px;
  }

  .quote-input {
    padding: 0.4rem 0.7rem;
    border: 1px solid var(--q-border);
    border-radius: 6px;
    background: transparent;
    color: inherit;
    font-family: inherit;
    font-size: 0.88rem;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
  }

  .quote-input:focus {
    outline: none;
    border-color: var(--q-accent);
    box-shadow: 0 0 0 2px color-mix(in srgb, var(--q-accent) 20%, transparent);
  }

  .quote-search-wrap {
    position: relative;
    flex: 1 1 180px;
    display: flex;
    align-items: center;
  }

  .quote-search-wrap .quote-input {
    width: 100%;
    padding-left: 1.85rem;
  }

  .quote-search-icon {
    position: absolute;
    left: 0.6rem;
    font-size: 0.8rem;
    opacity: 0.55;
    pointer-events: none;
  }

  .q-btn {
    padding: 0.4rem 0.75rem;
    border-radius: 6px;
    border: 1px solid var(--q-border);
    background: transparent;
    color: inherit;
    font-family: inherit;
    font-size: 0.86rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.15s ease;
    display: inline-flex;
    align-items: center;
    gap: 0.3rem;
  }

  .q-btn:hover {
    background: var(--q-surface-hover);
    border-color: color-mix(in srgb, currentColor 28%, transparent);
  }

  .q-btn-primary {
    background: var(--q-accent);
    color: #fff;
    border-color: var(--q-accent);
  }

  .q-btn-primary:hover {
    opacity: 0.92;
    background: var(--q-accent);
  }

  /* Collapsible Tag Cloud */
  .tag-accordion {
    margin-bottom: 1.15rem;
    border: 1px solid var(--q-border);
    border-radius: 8px;
    background: var(--q-surface);
    overflow: hidden;
  }

  .tag-accordion summary {
    padding: 0.5rem 0.75rem;
    font-size: 0.84rem;
    font-weight: 500;
    color: var(--q-muted);
    cursor: pointer;
    user-select: none;
    display: flex;
    align-items: center;
    justify-content: space-between;
    list-style: none;
  }

  .tag-accordion summary::-webkit-details-marker {
    display: none;
  }

  .tag-accordion summary:hover {
    color: inherit;
    background: var(--q-surface-hover);
  }

  .tag-accordion-chevron {
    font-size: 0.75rem;
    transition: transform 0.2s ease;
  }

  .tag-accordion[open] .tag-accordion-chevron {
    transform: rotate(180deg);
  }

  .tag-active-badge {
    font-size: 0.76rem;
    color: var(--q-accent);
    font-weight: 600;
    margin-left: 0.4rem;
  }

  .tag-cloud {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem;
    padding: 0.65rem 0.75rem;
    border-top: 1px solid var(--q-border);
  }

  .tag-pill {
    font-size: 0.76rem !important;
    padding: 0.16rem 0.55rem !important;
    border-radius: 999px !important;
    border: 1px solid var(--q-border) !important;
    background: transparent !important;
    color: inherit !important;
    cursor: pointer;
    transition: all 0.15s ease;
    margin: 0 !important;
    line-height: 1.3;
  }

  .tag-pill:hover {
    border-color: var(--q-accent) !important;
    color: var(--q-accent) !important;
  }

  .tag-pill.active {
    background-color: var(--q-accent) !important;
    color: #fff !important;
    border-color: var(--q-accent) !important;
  }

  /* Compact Quote List */
  #quotesContainer {
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
  }

  .quote-item {
    margin: 0 !important;
    padding: 0.75rem 1rem !important;
    background: var(--q-surface);
    border: 1px solid var(--q-border) !important;
    border-left: 3px solid var(--q-accent) !important;
    border-radius: 7px;
    font-style: normal;
    transition: background-color 0.15s ease;
    animation: quoteFadeIn 0.2s ease;
  }

  .quote-item:hover {
    background: var(--q-surface-hover);
  }

  .quote-body {
    font-size: 0.96rem;
    line-height: 1.48;
    margin-bottom: 0.45rem;
  }

  .quote-body p:first-child { margin-top: 0; }
  .quote-body p:last-child { margin-bottom: 0; }

  .quote-footer {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 0.4rem;
    font-size: 0.82rem;
    color: var(--q-muted);
  }

  .quote-author-wrap {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
  }

  .quote-author-wrap strong {
    color: inherit;
    font-weight: 600;
  }

  .quote-stars {
    color: var(--q-star);
    letter-spacing: 0.5px;
    font-size: 0.82rem;
  }

  .quote-inline-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.25rem;
  }

  .quote-inline-tag {
    font-size: 0.72rem;
    padding: 0.05rem 0.42rem;
    border-radius: 4px;
    background: color-mix(in srgb, currentColor 6%, transparent);
    color: var(--q-muted);
    text-decoration: none !important;
    transition: all 0.15s ease;
  }

  .quote-inline-tag:hover {
    background: var(--q-accent);
    color: #fff !important;
  }

  /* Empty State & Pagination */
  .empty-state {
    display: none;
    text-align: center;
    padding: 1.75rem 1rem;
    border: 1px dashed var(--q-border);
    border-radius: 8px;
    color: var(--q-muted);
    margin: 0.75rem 0;
  }

  .quotes-pagination {
    text-align: center;
    margin-top: 1.25rem;
  }

  @keyframes quoteFadeIn {
    from { opacity: 0; transform: translateY(3px); }
    to { opacity: 1; transform: translateY(0); }
  }
</style>

<div class="quotes-wrapper">
  <!-- Controls Bar -->
  <div class="quotes-toolbar">
    <button type="button" class="q-btn q-btn-primary" onclick="showRandomQuote()">
      <span>🎲</span> Random
    </button>
    <button type="button" id="resetBtn" class="q-btn" onclick="resetQuotes()" style="display: none;">
      ✕ Reset
    </button>

    <div class="quote-search-wrap">
      <span class="quote-search-icon">🔍</span>
      <input type="text" id="quoteSearch" class="quote-input" placeholder="Search keyword or author..." oninput="resetAndFilter()">
    </div>

    <select id="ratingFilter" class="quote-input" onchange="resetAndFilter()" aria-label="Filter by rating">
      <option value="0">All Ratings</option>
      <option value="5">★★★★★ Only</option>
      <option value="4">★★★★☆ & Up</option>
    </select>
  </div>

  <!-- Collapsible Auto-generated Tag Cloud -->
  {% assign all_tags = site.data.quotes | map: "tags" | compact | flatten | uniq | sort %}
  {% if all_tags.size > 0 %}
  <details id="tagAccordion" class="tag-accordion">
    <summary>
      <span>
        🏷️ Browse Topics ({{ all_tags.size }})
        <span id="activeTagLabel" class="tag-active-badge"></span>
      </span>
      <span class="tag-accordion-chevron">▼</span>
    </summary>
    <div class="tag-cloud">
      {% for tag in all_tags %}
        {% assign clean_tag = tag | downcase | strip %}
        <button type="button" class="tag-pill" data-tag="{{ clean_tag | escape }}" onclick="selectTag(this.getAttribute('data-tag'))">
          #{{ tag }}
        </button>
      {% endfor %}
    </div>
  </details>
  {% endif %}

  <!-- Quotes List -->
  <div id="quotesContainer">
    {% for q in site.data.quotes %}
      {% assign rating = q.rating | default: 0 %}
      <blockquote class="quote-item" data-rating="{{ rating }}" data-tags="{{ q.tags | join: ',' | downcase | escape }}">
        <div class="quote-body">
          {{ q.text | markdownify }}
        </div>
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
                <a href="javascript:void(0)" class="quote-inline-tag" data-tag="{{ clean_tag | escape }}" onclick="selectTag(this.getAttribute('data-tag'))">#{{ tag }}</a>
              {% endfor %}
            </div>
          {% endif %}
        </footer>
      </blockquote>
    {% endfor %}
  </div>

  <!-- Empty State -->
  <div id="noResultsMsg" class="empty-state">
    <p style="margin: 0 0 0.6rem 0; font-size: 0.95rem;">No quotes match your current filters.</p>
    <button type="button" class="q-btn" onclick="resetQuotes()">Clear Filters</button>
  </div>

  <!-- Pagination / Load More Controls -->
  <div class="quotes-pagination">
    <p id="quoteCount" style="font-size: 0.82em; color: var(--q-muted); margin-bottom: 0.5rem;"></p>
    <button type="button" id="loadMoreBtn" class="q-btn" onclick="loadMore()">Load More Quotes</button>
  </div>
</div>

<script>
  const PAGE_SIZE = 25;
  let visibleLimit = PAGE_SIZE;
  let activeTag = '';
  let lastRandomIndex = -1;

  function selectTag(tag) {
    activeTag = (activeTag === tag) ? '' : tag;
    const accordion = document.getElementById('tagAccordion');
    if (accordion && activeTag) {
      accordion.open = true;
    }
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

