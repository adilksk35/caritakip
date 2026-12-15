# Cari Takip Web Uygulaması

## İçerik
- Cari işlem kaydı: tarih, unvan, işlem, açıklama, borç/alacak, durum, birim, miktar ve ürün.
- Ürün kartları: kod, kategori, birim, alış/satış fiyatı, başlangıç ve minimum stok.
- Stok giriş/çıkış hareketleri ve mevcut stok hesabı.
- Cari bakiye raporu.
- Tarih ve birim filtreli rapor; birim bazında adet/miktar/borç/alacak.
- CSV dışa aktarma ve JSON yedekleme/geri yükleme.
- IndexedDB ile cihaz/tarayıcı üzerinde yerel saklama; Kase birimi dahil.

## Telefonda çalıştırma
Bu klasörü bir HTTPS statik site olarak yayınlayın (ör. GitHub Pages). Android Chrome ile siteyi açın, menüden **Ana ekrana ekle** / **Uygulamayı yükle** seçin. İlk açılıştan sonra uygulama önbelleğe alınan dosyalarla çevrimdışı açılabilir.

## Önemli
- Veriler yalnızca aynı cihazdaki aynı tarayıcı profiline kaydedilir. Tarayıcı verilerini temizlemek kayıtları silebilir; düzenli JSON yedeği alın.
- Bu ilk çalışan sürüm, Excel şablonundaki ana veri alanlarını ve temel hesapları web arayüzüne taşır. Excel'deki mevcut dosyada kayıtlar boş şablon olduğundan veri aktarımı yapılmamıştır.
- CSV dosyaları Excel'de açılabilir. Tam XLSX içe/dışa aktarma ve Excel'deki bütün görsel raporların birebir eşlenmesi sonraki geliştirme adımıdır.
