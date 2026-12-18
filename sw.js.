self.addEventListener('install', (e) => {
  e.waitUntil(
    caches.open('techhulp-store').then((cache) => {
      return cache.addAll(['./index.html', './maurice.jpg']);
    })
  );
});

self.addEventListener('fetch', (e) => {
  e.respondWith(
    caches.match(e.request).then((response) => {
      return response || fetch(e.request);
    })
  );
});
