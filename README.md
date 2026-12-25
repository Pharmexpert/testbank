# Test banklari — qidiruv sahifasi (GitHub Pages)

31 ta sahifa: 1 ta bosh sahifa + 30 ta fan sahifasi. Sof HTML/CSS — hech qanday
kutubxona, build yoki server kerak emas.

## 1. GitHub'da nashr qilish (10 daqiqa, bepul)

1. https://github.com/new — **Repository name:** `testbank`, **Public** tanlang,
   "Add a README" **belgilamang**. `Create repository`.
2. Repo sahifasida `uploading an existing file` havolasini bosing.
3. Shu papkadagi **barcha fayllarni** (`index.html`, `fan/` papkasi,
   `sitemap.xml`, `robots.txt`, `.nojekyll`) sudrab tashlang → `Commit changes`.
4. `Settings` → chap menyuda `Pages` → **Source: Deploy from a branch**,
   **Branch: main / (root)** → `Save`.
5. 1–2 daqiqadan so'ng sayt shu manzilda ochiladi:
   **https://pharmexpert.github.io/testbank/**

> Agar repo nomini boshqacha qo'ysangiz, `gen.py` ichidagi `BASE` o'zgaruvchisini
> yangi manzilga moslab, skriptni qayta ishga tushirish kerak — aks holda
> `canonical` va `sitemap.xml` ichidagi manzillar noto'g'ri bo'ladi.

## 2. Google'ga ko'rsatish (eng muhim qadam)

Saytni yaratishning o'zi yetarli emas — Google'ga uning borligini aytish kerak.

1. https://search.google.com/search-console — `Add property` → **URL prefix** →
   `https://pharmexpert.github.io/testbank/`
2. Tasdiqlash usuli: **HTML file** — Google bergan faylni repoga yuklang.
3. Tasdiqlangach: chap menyuda `Sitemaps` → `sitemap.xml` kiriting → `Submit`.
4. `URL Inspection` orqali bosh sahifani kiritib, `Request indexing` bosing.

Indekslanish odatda **3 kundan 3 haftagacha** vaqt oladi.

## 3. Haqiqiy kutilma

Hech kim Google'da birinchi o'rinni kafolatlay olmaydi. Realistik natija:
**"jismoniy tarbiya 6-sinf test javoblari bilan"** kabi aniq, uzun va
raqobati kam so'rovlarda chiqish. Umumiy **"testlar"** kabi so'rovlarda yangi
sayt yuqoriga chiqmaydi.

## 4. Saytni yangilash

Yangi mahsulot qo'shilganda:

```bash
python3 gen.py      # products_raw.json dan hamma sahifani qayta yaratadi
```

so'ng fayllarni repoga qayta yuklang.
