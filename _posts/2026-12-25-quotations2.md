{::nomarkdown}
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
    if (tagAccordion && activeTag) {
      tagAccordion.open = true;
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

  function updateActivePills() {
    document.querySelectorAll('.tag-pill').forEach(function(pill) {
      var isMatch = activeTag && pill.getAttribute('data-tag') === activeTag;
      pill.classList.toggle('active', Boolean(isMatch));
    });
    if (activeTagLabel) {
      activeTagLabel.textContent = activeTag ? ' • #' + activeTag : '';
    }
  }

  function filterQuotes() {
    var query = searchInput ? searchInput.value.trim().toLowerCase() : '';
    var minRating = ratingFilter ? (parseInt(ratingFilter.value, 10) || 0) : 0;
    var hasActiveFilters = Boolean(query || activeTag || minRating > 0);

    if (resetBtn) {
      resetBtn.style.display = hasActiveFilters ? 'inline-flex' : 'none';
    }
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

    if (noResultsEl) {
      noResultsEl.style.display = matchedCount === 0 ? 'block' : 'none';
    }
    if (quoteCountEl) {
      quoteCountEl.textContent = matchedCount === 0
        ? ''
        : 'Showing ' + shownCount + ' of ' + matchedCount + ' quotes';
    }
    if (loadMoreBtn) {
      loadMoreBtn.style.display = (shownCount < matchedCount) ? 'inline-flex' : 'none';
    }
  }

  function showRandomQuote() {
    var quotes = Array.from(document.querySelectorAll('.quote-item'));
    if (!quotes.length) return;

    var randomIndex = Math.floor(Math.random() * quotes.length);
    if (quotes.length > 1 && randomIndex === lastRandomIndex) {
      randomIndex = (randomIndex + 1) % quotes.length;
    }
    lastRandomIndex = randomIndex;

    activeTag = '';
    if (searchInput) searchInput.value = '';
    if (ratingFilter) ratingFilter.value = '0';
    updateActivePills();

    quotes.forEach(function(el, index) {
      el.style.display = (index === randomIndex) ? '' : 'none';
    });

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
{:/nomarkdown}
