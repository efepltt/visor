# VISOR — Web Erişilebilirlik & Renk Körlüğü Co-Pilotu

[![Web](https://img.shields.io/badge/Web-webvisor.app-071226?style=flat-square)](https://webvisor.app)
[![Chrome Extension](https://img.shields.io/badge/Chrome-Manifest%20V3-3b82f6?style=flat-square)](https://webvisor.app/pricing)
[![WCAG](https://img.shields.io/badge/Standard-WCAG%202.1%20AA%2FAAA-10b981?style=flat-square)](https://webvisor.app/kaynakca)

**VISOR**, görme farklılığı olan kullanıcılar (renk körlüğü, düşük görme, disleksi) ve web geliştiricileri için tasarlanmış gerçek zamanlı erişilebilirlik ve WCAG 2.1 denetim eklentisidir.

> Bu depo **VISOR’un resmi topluluk, dokümantasyon, sürüm notları ve hata/özellik bildirim (Issue Tracker)** merkezidir. Eklenti ve bulut platformunun kaynak kodu kapalı olarak geliştirilmektedir.

---

## Temel Özellikler

### Sonsuza Kadar Ücretsiz (Yerel Tarayıcı Motoru)
- **6 Görme & Erişilebilirlik Profili:** Protanopia (kırmızı körlüğü), Deuteranopia (yeşil körlüğü), Tritanopia (mavi-sarı körlüğü), Düşük Görme (AAA kontrast), Disleksi (okuma cetveli + sıcak kağıt) ve Klavye/Motor odak rehberi.
- **Bilimsel Simülasyon:** Machado, Oliveira & Fernandes (2009) fizyolojik renk görme matrisleriyle kalibre edilmiş canlı önizleme ve röntgen katmanı.
- **Sınırsız Yerel WCAG 2.1 Denetimi:** `axe-core` motoruyla tek tıkla sayfa analizi ve deterministik kontrast/renk onarımı.
- **Sesli Klavye Odak Rehberi:** Klavye/motor profilinde Tab geçişlerini isteğe bağlı kısa sesli bildirimlerle takip etme.

### VISOR Bulut AI (Ücretsiz 10 Deneme/Ay · VISOR Pro 300/Ay)
- Karmaşık semantik WCAG ihlalleri (eksik `alt` metinleri, ARIA etiketleri, form erişilebilirliği) için sıfır kurulumlu Bulut AI çözümü ve tek tıkla canlı DOM yaması.
- Geliştiriciler için CSS/HTML yama dışa aktarımı ve uyumluluk raporlama.

---

## Hızlı Bağlantılar

- **Resmi Web Sitesi:** [webvisor.app](https://webvisor.app)
- **Planlar & VISOR Pro:** [webvisor.app/pricing](https://webvisor.app/pricing)
- **Müşteri Paneli:** [webvisor.app/account](https://webvisor.app/account)
- **Bilimsel Kaynakça:** [webvisor.app/kaynakca](https://webvisor.app/kaynakca)
- **Gizlilik Politikası:** [webvisor.app/privacy](https://webvisor.app/privacy)
- **Kullanım Koşulları:** [webvisor.app/terms](https://webvisor.app/terms)

---

## Hata Bildirimi & Özellik Önerisi

Bir web sitesinde beklenmeyen bir görünüm veya hata mı fark ettiniz?
- **Hata Bildir:** [Issues → Yeni Hata Raporu](https://github.com/efepltt/visor/issues/new?template=bug_report.yml)
- **Özellik Öner:** [Issues → Özellik Talebi](https://github.com/efepltt/visor/issues/new?template=feature_request.yml)
- **Güvenlik Açığı Bildirimi:** Lütfen public issue açmayın; [SECURITY.md](SECURITY.md) adımlarını izleyin.
- **Genel & Kurumsal Destek:** `support@webvisor.app`

---

## Gizlilik İlkesi

VISOR, erişilebilirliği korumak için tasarlanmıştır — verilerinizi toplamak için değil:
- Ziyaret ettiğiniz URL’ler, gezinti geçmişiniz veya sayfa içerikleriniz sunucularımızda **asla saklanmaz**.
- Tüm görme profilleri ve yerel WCAG taraması **%100 tarayıcınızda** çalışır.
- Hesabınızı ve tüm ilişkili verilerinizi dilediğiniz an [webvisor.app/account#security](https://webvisor.app/account#security) üzerinden kalıcı olarak silebilirsiniz.

---

## Ekip — Sudon’t

*KodRota Hackathon 2026 — 2.’lik Ödülü*

- **Efe Polat Kafa** — [GitHub](https://github.com/efepltt) · [LinkedIn](https://www.linkedin.com/in/efepltt/)
- **Yaşar Bilgi** — [GitHub](https://github.com/yasarr45) · [LinkedIn](https://www.linkedin.com/in/ya%C5%9Far-bilgi-7b0564419)
- **Yusufhan Deveci** — [GitHub](https://github.com/Rulloss) · [LinkedIn](https://www.linkedin.com/in/yusufhan-deveci/)
