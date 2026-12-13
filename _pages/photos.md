---
title: "Photos"
layout: page
permalink: /photos/

# ------------------------------------------------------------
# Add sections and photos here. Photos go in images/gallery/.
# caption is optional. Sections appear in the order listed.
# ------------------------------------------------------------
gallery:
  - section: "NOEMA (NOrthern Extended Millimeter Array)"
    photos:
      - file: noema-1.png
      - file: noema-2.png
      - file: noema-3.png
      - file: noema-4.png
      - file: noema-5.png
      - file: noema-6.png
      - file: noema-7.png
      - file: noema-8.png
      - file: noema-9.png
      - file: noema-10.png
      - file: noema-11.png
      - file: noema-12.png
      - file: noema-13.png
      - file: noema-14.png

  - section: "VLA (Very large Array)"
    photos:
      - file: talk-1.jpg
        caption: "AAS 247"
      - file: talk-2.jpg

  - section: "CHIME"
    photos:
      - file: group-1.jpg
        caption: "Group outing"
---



<div class="photo-gallery" markdown="0">
{% for group in page.gallery %}
  <h2>{{ group.section }}</h2>
  <div class="gallery-grid">
  {% for photo in group.photos %}
    {% assign src = photo.file | prepend: '/images/gallery/' | relative_url %}
    <a class="gallery-item" href="{{ src }}" data-caption="{{ photo.caption | escape }}">
      <img src="{{ src }}" alt="{{ photo.caption | default: group.section | escape }}" loading="lazy">
    </a>
  {% endfor %}
  </div>
{% endfor %}
</div>

<div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="Photo viewer" hidden>
  <button class="lb-btn lb-close" type="button" aria-label="Close">&times;</button>
  <button class="lb-btn lb-prev" type="button" aria-label="Previous photo">&#8249;</button>
  <figure class="lb-figure">
    <img class="lb-img" src="" alt="">
    <figcaption class="lb-caption"><span class="lb-text"></span> <span class="lb-count"></span></figcaption>
  </figure>
  <button class="lb-btn lb-next" type="button" aria-label="Next photo">&#8250;</button>
</div>

<style>
.photo-gallery h2 { margin-top: var(--space-10); }
.photo-gallery h2:first-child { margin-top: var(--space-6); }
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: var(--space-3);
}
.gallery-item {
  display: block;
  overflow: hidden;
  border-radius: var(--radius-md);
  background: var(--bg-secondary);
  cursor: zoom-in;
}
.gallery-item img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  display: block;
  transition: transform 0.3s ease;
}
.gallery-item:hover img,
.gallery-item:focus-visible img { transform: scale(1.04); }
.gallery-item:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }

.lightbox {
  position: fixed;
  inset: 0;
  z-index: 2000;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(10, 12, 14, 0.92);
  padding: 3rem 4.5rem;
}
.lightbox[hidden] { display: none; }
.lb-figure { margin: 0; max-width: 100%; max-height: 100%; display: flex; flex-direction: column; align-items: center; }
.lb-img {
  max-width: 100%;
  max-height: calc(100vh - 9rem);
  object-fit: contain;
  border-radius: 6px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
}
.lb-caption { color: #eef0f2; font-size: 0.9375rem; margin-top: 0.875rem; text-align: center; }
.lb-count { color: #a9b0b8; font-size: 0.8125rem; margin-left: 0.5rem; }
.lb-btn {
  position: absolute;
  background: rgba(255, 255, 255, 0.1);
  color: #ffffff;
  border: none;
  border-radius: 50%;
  width: 3rem;
  height: 3rem;
  font-size: 2rem;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}
.lb-btn:hover, .lb-btn:focus-visible { background: rgba(255, 255, 255, 0.25); outline: none; }
.lb-close { top: 1rem; right: 1rem; font-size: 1.75rem; }
.lb-prev { left: 1rem; top: 50%; transform: translateY(-50%); }
.lb-next { right: 1rem; top: 50%; transform: translateY(-50%); }
@media (max-width: 600px) {
  .lightbox { padding: 3.5rem 0.5rem 4.5rem; }
  .lb-prev, .lb-next { top: auto; bottom: 1rem; transform: none; }
  .lb-prev { left: calc(50% - 3.5rem); }
  .lb-next { right: calc(50% - 3.5rem); }
}
</style>

<script>
(function () {
  var items = Array.prototype.slice.call(document.querySelectorAll('.gallery-item'));
  var box = document.getElementById('lightbox');
  if (!items.length || !box) return;
  var img = box.querySelector('.lb-img');
  var text = box.querySelector('.lb-text');
  var count = box.querySelector('.lb-count');
  var current = 0;
  var lastFocus = null;

  function show(i) {
    current = (i + items.length) % items.length;
    var a = items[current];
    img.src = a.getAttribute('href');
    img.alt = a.querySelector('img').alt;
    text.textContent = a.getAttribute('data-caption') || '';
    count.textContent = (current + 1) + ' / ' + items.length;
    // preload the neighbours so arrowing feels instant
    [current - 1, current + 1].forEach(function (j) {
      var n = items[(j + items.length) % items.length];
      (new Image()).src = n.getAttribute('href');
    });
  }
  function open(i) {
    lastFocus = document.activeElement;
    show(i);
    box.hidden = false;
    document.body.style.overflow = 'hidden';
    box.querySelector('.lb-close').focus();
  }
  function close() {
    box.hidden = true;
    img.src = '';
    document.body.style.overflow = '';
    if (lastFocus) lastFocus.focus();
  }

  items.forEach(function (a, i) {
    a.addEventListener('click', function (e) { e.preventDefault(); open(i); });
  });
  box.querySelector('.lb-close').addEventListener('click', close);
  box.querySelector('.lb-prev').addEventListener('click', function () { show(current - 1); });
  box.querySelector('.lb-next').addEventListener('click', function () { show(current + 1); });
  box.addEventListener('click', function (e) { if (e.target === box) close(); });

  document.addEventListener('keydown', function (e) {
    if (box.hidden) return;
    if (e.key === 'Escape') close();
    else if (e.key === 'ArrowLeft') show(current - 1);
    else if (e.key === 'ArrowRight') show(current + 1);
  });

  // swipe left/right on phones
  var startX = null;
  box.addEventListener('touchstart', function (e) { startX = e.touches[0].clientX; }, { passive: true });
  box.addEventListener('touchend', function (e) {
    if (startX === null) return;
    var dx = e.changedTouches[0].clientX - startX;
    if (Math.abs(dx) > 50) show(current + (dx < 0 ? 1 : -1));
    startX = null;
  });
})();
</script>
