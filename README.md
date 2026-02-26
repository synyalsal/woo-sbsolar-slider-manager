# SBSolar Slider Yöneticisi

WordPress + Elementor ile çalışan ürün slider'larını **kod yazmadan** yönetmenizi sağlayan bir WordPress eklentisi.

![WordPress](https://img.shields.io/badge/WordPress-5.8%2B-blue?logo=wordpress) ![Elementor](https://img.shields.io/badge/Elementor-3.x-pink?logo=elementor) ![PHP](https://img.shields.io/badge/PHP-7.4%2B-purple?logo=php) ![License](https://img.shields.io/badge/license-MIT-green)

---

## Özellikler

- **Slide yönetimi** — Ekleme, düzenleme, silme; kod bilgisi gerekmez
- **Medya kütüphanesi entegrasyonu** — Arka plan görselini WordPress medya seçicisinden seçin
- **Otomatik Elementor güncellemesi** — Kaydettiğinizde `_elementor_data` meta alanı otomatik güncellenir
- **CSS editörü** — Animasyonlar ve slider stilleri için CodeMirror tabanlı sözdizimi vurgulu editör
- **Cache temizleme** — WP Rocket, W3 Total Cache, WP Super Cache ve Elementor cache'i otomatik temizlenir
- **Türkçe karakter desteği** — Tüm alanlarda tam UTF-8 desteği
- **Varsayılan CSS** — Responsive tasarım, fade animasyonu ve metin animasyonları dahil gelir

---

## Ekran Görüntüleri

### Slide İçerikleri Sekmesi
Mevcut slide'ları listeler, yeni slide ekleyebilir, düzenleyebilir veya silebilirsiniz.

### CSS & Animasyonlar Sekmesi
CodeMirror editörü ile slider stillerini ve animasyonlarını düzenleyebilirsiniz. Kaydettiğinizde `wp_head` üzerinden siteye anında uygulanır.

---

## Gereksinimler

| Bileşen | Minimum Sürüm |
|---------|--------------|
| WordPress | 5.8 |
| PHP | 7.4 |
| Elementor | 3.x |

---

## Kurulum

### ZIP ile (Önerilen)

1. Bu repoyu ZIP olarak indirin: **Code → Download ZIP**
2. WordPress admin panelinde **Eklentiler → Yeni Ekle → Eklenti Yükle** sayfasına gidin
3. ZIP dosyasını seçin ve **Şimdi Yükle** butonuna tıklayın
4. **Etkinleştir** butonuna tıklayın

### Manuel

1. Repoyu klonlayın:
   ```bash
   git clone https://github.com/synyalsal/woo-sbsolar-slider-manager.git
   ```
2. `sbsolar-slider-manager` klasörünü `/wp-content/plugins/` dizinine kopyalayın
3. WordPress admin panelinde **Eklentiler** sayfasından etkinleştirin

---

## Kullanım

### Slider Yönetimi

Eklenti etkinleştirildikten sonra WordPress admin menüsünde **🖼️ Slider** sayfası görünür.

**Yeni slide eklemek için:**
1. Sağdaki formdan alanları doldurun
2. **📁 Medyadan Seç** ile arka plan görselini seçin
3. **➕ Slide Ekle** butonuna tıklayın

**Mevcut slide'ı düzenlemek için:**
1. Listeden slide'ın yanındaki **✏️ Düzenle** butonuna tıklayın
2. Sağdaki formda değişikliklerinizi yapın
3. **💾 Güncelle** butonuna tıklayın

Her kayıt işleminde Elementor sayfası otomatik güncellenir.

### CSS Editörü

**CSS & Animasyonlar** sekmesinden slider stillerini düzenleyebilirsiniz.

- Kaydetmek için **💾 CSS'i Kaydet & Uygula** butonuna tıklayın
- Orijinal CSS'e dönmek için **🔄 Varsayılana Dön** butonuna tıklayın
- Customize → Ek CSS'deki eski slider CSS'ini kaldırabilirsiniz; artık bu eklenti yönetiyor

---

## Yapılandırma

`sbsolar-slider-manager.php` dosyasının üst kısmındaki sabitleri kendi sitenize göre düzenleyin:

```php
define('SBSLIDER_POST_ID', 3746); // Elementor HTML widget'ının bulunduğu sayfa ID'si
```

Sayfa ID'sini bulmak için: Elementor ile düzenlemek istediğiniz sayfayı açın, URL'deki `post=XXXX` değerini kullanın.

---

## Nasıl Çalışır?

```
Form → sbslider_clean() → wp_options (DB)
                               ↓
                    sbslider_build_html()
                               ↓
                  _elementor_data meta güncelle
                    (JSON array + regex fallback)
                               ↓
                     Cache temizle
                  (Rocket / W3TC / Elementor)
```

Eklenti, Elementor'un `_elementor_data` post meta alanını okur, içindeki HTML widget'ını bulur ve üretilen yeni HTML ile değiştirir. Widget bulunamazsa regex tabanlı yedek yöntem devreye girer.

---

## Desteklenen Cache Eklentileri

- WP Rocket
- W3 Total Cache
- WP Super Cache
- Elementor (dahili cache)

---

## Sık Sorulan Sorular

**Kaydettiğimde "Widget bulunamadı" hatası alıyorum.**

Elementor sayfanızdaki HTML widget'ının içinde `product-slider` veya `swiper-slide` metni geçmiyor olabilir. Eklentinin ürettiği HTML kodunu sayfadaki **📄 Üretilen HTML Kodu** kutusundan kopyalayıp Elementor HTML widget'ına manuel yapıştırın. Bir kez yapıştırdıktan sonra otomatik güncelleme çalışmaya başlar.

**Post ID'yi nasıl bulurum?**

Elementor editörünü açtığınızda tarayıcı URL'si şöyle görünür:
```
/wp-admin/post.php?post=3746&action=elementor
```
Buradaki `3746` post ID'dir.

**CSS değişiklikleri siteye yansımıyor.**

WP Rocket veya başka bir cache eklentisi kullanıyorsanız cache'i manuel temizleyin. Eklenti kayıt sırasında cache temizlemeyi dener, ancak bazı cache yapılandırmalarında manuel temizleme gerekebilir.

---

## Lisans

MIT License — Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.

---

## Katkıda Bulunma

Pull request ve issue'lar memnuniyetle karşılanır.

1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/yeni-ozellik`)
3. Değişikliklerinizi commit edin (`git commit -m 'Yeni özellik eklendi'`)
4. Branch'i push edin (`git push origin feature/yeni-ozellik`)
5. Pull Request açın
