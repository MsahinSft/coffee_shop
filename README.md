# Coffee Shop ☕️

Basit bir kahve dükkanı ürün yönetim uygulaması. Bu proje Ruby on Rails 8 kullanılarak geliştirilmiştir ve SQLite ile desteklenmektedir. Ürünlerin detaylarını, fiyatlarını tutmak ve Active Storage kullanarak ürün görsellerini eklemek mümkündür.

## Özellikler ✨
- **Ürün Yönetimi:** Ürün adı, açıklaması ve fiyatını tutan basit CRUD (Oluştur, Oku, Güncelle, Sil) işlemleri.
- **Görsel Yükleme:** Active Storage altyapısı sayesinde ürünlere kolayca resim eklenebilir. Görüntüleme esnasında yüklenen resim ürün sayfasında listelenir.
- **Hafif Veritabanı:** Geliştirme aşamasında lokal kullanıma uygun SQLite veritabanı.

## Gerekli Kurulumlar 🛠
Bu projeyi bilgisayarınızda çalıştırmak için aşağıdaki gereksinimlerin yüklü olduğundan emin olun:
* Ruby sürümü: `3.4.0` veya üzeri
* Rails sürümü: `8.0.x`
* Veritabanı: `SQLite3`

## Çalıştırma Adımları 🚀
1. Depoyu klonlayın veya zip olarak indirin.
2. Proje dizinine terminalinizden gidin:
   ```bash
   cd coffee_shop
   ```
3. Gerekli Gem'leri yükleyin:
   ```bash
   bundle install
   ```
4. Veritabanını oluşturun ve migrasyonları çalıştırın (Active Storage tabloları dahil):
   ```bash
   rails db:create db:migrate
   ```
5. Rails sunucusunu başlatın:
   ```bash
   rails server
   ```
6. Tarayıcınızdan `http://localhost:3000/products` adresine giderek uygulamayı inceleyebilirsiniz.

## Katkıda Bulunma 🤝
Eğer projeye katkıda bulunmak veya geliştirmek isterseniz Pull Request (PR) açabilirsiniz. Hata bildirimleri ve öneriler için Issues kısmını kullanabilirsiniz.
