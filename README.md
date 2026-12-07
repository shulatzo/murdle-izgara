# Dedektif Izgarası

Cinayet bulmacaları için mantık ızgarası (PWA). 100 özgün vaka, dört zorluk seviyesi, bilgi kartları, sunum modu ve Ek A–D oyun rehberi. Çevrimdışı çalışır, telefona ya da bilgisayara kurulabilir.

Bulmacalar özgündür; herhangi bir yayınlanmış kitabın içeriği değildir.

## Yayınlama (GitHub Pages)

1. Dosyaları reponun köküne yükleyin.
2. Settings → Pages → Branch: `main`, klasör: `/ (root)`.
3. Açılan `https://<kullanıcı>.github.io/<repo>/` adresi uygulamanın adresidir.

Yerelde denemek için: `python3 -m http.server` ve `http://localhost:8000`.

## Dosyalar

- `index.html`: uygulamanın tamamı (arayüz, ikonlar, Ek A–D)
- `puzzles.json`: 100 bulmaca
- `manifest.webmanifest`, `sw.js`, `icons/`: PWA dosyaları
- Önbelleği yenilemek için `sw.js` içindeki `VERSION` değerini artırın.
