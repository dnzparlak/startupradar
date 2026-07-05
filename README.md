# StartupRadar — Frontend (Canlı Site)

Girişimcilik ekosistemindeki (TÜBİTAK, KOSGEB, teknoparklar, odalar vb.)
güncel fon, etkinlik ve haber duyurularını tek sayfada toplayan platform.

**Canlı site:** https://dnzparlak.github.io/startupradar/

- Bu repo SADECE frontend'i (tek `index.html`) barındırır, GitHub Pages ile yayınlanır.
- Asıl geliştirme deposu: `betulkarabacak1/girisimcilik-platformu` (private).
  Oradaki `kisi3_frontend/index.html` değiştiğinde, ana repodaki
  `frontend-sync.yml` workflow'u buradaki kopyayı otomatik günceller
  (ana repoda `SYNC_TOKEN` secret'ının tanımlı olması gerekir; detay
  workflow dosyasının başındaki açıklamada).
- Backend: https://girisimcilik-platformu.onrender.com (Render, PostgreSQL).
- `keep-alive.yml`: Render ücretsiz katmanı 15 dk işlem görmeyince uykuya dalar;
  bu workflow gündüz saatlerinde 10 dakikada bir API'ye ping atarak
  departmandaki kullanıcının "soğuk başlangıç" beklemesini azaltır.
