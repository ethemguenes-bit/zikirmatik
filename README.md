# Zikirmatik

Dijital tesbih: tek sayfa (`index.html`), tarayıcıda açmanız yeterli.

- 33 boncuklu tesbih halkası; halkaya, **Say** düğmesine ya da boşluk tuşuna basarak sayılır
- Hazır zikirler (Sübhanallah, Elhamdülillah, Allahu Ekber, Lâ ilâhe illallah, Estağfirullah, Salavat, Yâ Latîf 129, Yâ Mukaddim); kendi zikrini ekleme, düzenleme, silme
- İstenen hedef sayı (örn. 129) veya sınırsız; tesbihat sırası (33-33-33) otomatik ilerler
- Geri al, onaylı sıfırla, ses, ekran kapanmasın
- **Takip**: her zikir gün gün kaydedilir; günlük vird hedefi, seri (arka arkaya gün), son 7 gün, son 14 günün grafiği ve gün gün döküm
- **Yedek**: verileri dosyaya indirme ve geri yükleme (telefon değiştirirken)
- İlk açılıştan sonra çevrimdışı çalışır (`sw.js`); telefonda "Ana ekrana ekle" ile uygulama gibi kurulur (`manifest.webmanifest`, simgeler)
- Sayılar yalnızca o tarayıcıda saklanır

Sayfa değiştiğinde `sw.js` içindeki `VERSION` değerini artırın ki telefonlar yeni hâli alsın.
