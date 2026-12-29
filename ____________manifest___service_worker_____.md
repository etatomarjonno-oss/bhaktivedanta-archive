# গীতা রিডার: অ্যাপ ইনস্টল ও অফলাইন ফাইল

## কীভাবে ব্যবহার করবেন

১. একটি ফোল্ডার বানান, যেমন `gita-app`।
২. এই ফোল্ডারে তিনটি ফাইল রাখুন: `index.html` (আপনার আগের ফাইল), নিচের `manifest.webmanifest` এবং `sw.js`।
৩. তিনটি ফাইল একই ফোল্ডারে থাকতে হবে।
৪. ফাইল তিনটি HTTPS-এ হোস্ট করুন। সহজ উপায়: **Netlify Drop** (app.netlify.com/drop) বা **GitHub Pages**-এ পুরো ফোল্ডার আপলোড করুন।
৫. হোস্ট করা লিংকটি ফোনের Chrome বা ডেস্কটপ Chrome/Edge-এ খুলুন। মেনু থেকে **Add to Home screen** বা **Install app** চাপুন।

> **গুরুত্বপূর্ণ:** `file://` দিয়ে সরাসরি খুললে service worker চলে না, তাই অফলাইন ক্যাশিং ও ইনস্টল কাজ করবে না। সাধারণ পড়ার জন্য ফাইলটি এভাবেও খোলা যাবে।

---

## ১. `manifest.webmanifest`

```json
{
  "name": "ভগবদ্গীতা যথাযথ",
  "short_name": "গীতা",
  "lang": "bn",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#f4f0e7",
  "theme_color": "#f4f0e7",
  "icons": [
    {
      "src": "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='96' fill='%2380501c'/%3E%3Crect x='136' y='120' width='240' height='280' rx='16' fill='%23f4f0e7'/%3E%3Ccircle cx='256' cy='200' r='40' fill='%2380501c'/%3E%3C/svg%3E",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any"
    }
  ]
}
```

---

## ২. `sw.js`

```javascript
const CACHE = 'gita-reader-v1';
const APP_SHELL = ['./', './index.html', './manifest.webmanifest'];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE).then((cache) => cache.addAll(APP_SHELL)).then(() => self.skipWaiting())
  );
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys()
      .then((keys) => Promise.all(keys.filter((k) => k !== CACHE).map((k) => caches.delete(k))))
      .then(() => self.clients.claim())
  );
});

self.addEventListener('fetch', (event) => {
  const req = event.request;
  if (req.method !== 'GET') return;
  const url = new URL(req.url);
  if (url.origin !== self.location.origin) return;

  event.respondWith(
    caches.match(req).then((cached) => {
      if (cached) return cached;
      return fetch(req).then((res) => {
        if (res && res.status === 200 && res.type === 'basic') {
          const copy = res.clone();
          caches.open(CACHE).then((cache) => cache.put(req, copy));
        }
        return res;
      }).catch(() => caches.match('./index.html'));
    })
  );
});
```

---

## পরে যা পরিবর্তন করলে কাজ হবে

- `sw.js`-এর `CACHE` নামটি বদলালে (যেমন `gita-reader-v2`) পুরোনো ক্যাশ নতুন করে নেওয়া হবে। আপডেটের পর এটি বদলানো দরকার।
- আইকন বদলাতে চাইলে `manifest.webmanifest`-এর `src`-এর ভেতরের SVG অংশটি বদলান।

## এখনো যাচাই করা হয়নি

আমি এই ফাইলগুলো ব্রাউজারে চালিয়ে পরীক্ষা করিনি। তাই ইনস্টল বোতাম আসবে কি না, তা হোস্ট করার পর Chrome-এর DevTools → Application → Manifest ও Service Workers ট্যাবে দেখে নিন।
