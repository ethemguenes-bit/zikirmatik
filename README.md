# Zikirmatik

Dijital tesbih: tek sayfa (`index.html`), tarayıcıda açmanız yeterli.

- 33 boncuklu tesbih halkası; halkaya, **Say** düğmesine ya da boşluk tuşuna basarak sayılır
- Hazır zikirler (Sübhanallah, Elhamdülillah, Allahu Ekber, Lâ ilâhe illallah, Estağfirullah, Salavat, Yâ Latîf 129); kendi zikrini ekleme, düzenleme, silme
- İstenen hedef sayı (örn. 129) veya sınırsız; tesbihat sırası (33-33-33) otomatik ilerler
- Geri al, onaylı sıfırla, ses, bugün / toplam / tamamlanan tur sayaçları
- İlk açılıştan sonra çevrimdışı çalışır (`sw.js`); telefonda "Ana ekrana ekle" ile uygulama gibi kurulur (`manifest.webmanifest`, simgeler)
- Sayılar yalnızca o tarayıcıda saklanır

Sayfa değiştiğinde `sw.js` içindeki `VERSION` değerini artırın ki telefonlar yeni hâli alsın.
