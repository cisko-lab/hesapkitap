# 💰 Hesap Kitap

Kişisel finans takip uygulaması — tek HTML dosyası, internet tarayıcısında çalışır, kurulum gerektirmez.

## Özellikler

- 📊 **Özet** — gelir/gider dengesi, grafikli önerilen ödeme planı, para biriktirme önerileri
- 🔁 **Abonelikler** · 🚗 **Araç** · 🏦 **Krediler** — düzenli kalemler ve yaklaşan ödemeler
- 💰 **Banka** — hesap bakiyesi, vadeli hesap getiri hesabı
- 💳 **Kart** — kredi kartı borç takibi, asgari/tam ödeme hesaplaması, PDF ekstre içe aktarma, harcama raporu ve işyeri hafızası
- ⚙️ **Ayarlar** — faiz oranları, banka kartı şifreleri, yedekleme

## Çalıştırma

`index.html` dosyasını tarayıcıda açmanız yeterli.

## Yayınlama (GitHub Pages)

1. Bu depoda `index.html` bulunsun
2. **Settings → Pages → Deploy from a branch → main / (root)**
3. `https://kullanıcı-adı.github.io/depo-adı/` adresinde yayınlanır

## Notlar

- Tüm veriler cihazda (localStorage) saklanır — sunucuya hiçbir şey gönderilmez
- Cihazlar arası taşıma: Ayarlar → Yedeği İndir / Geri Yükle
- Bağlantı gerektiren tek özellik: PDF ekstre okuma (pdf.js CDN'den yüklenir)

---
İsmetcan Özkütükçü tarafından tasarlanmıştır
