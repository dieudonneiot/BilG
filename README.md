# 🌍 Wander Atlas — Kişisel Seyahat Günlüğü

**Ders:** Web Teknolojileri — HTML ve CSS Dönem Ödevi
**Seçenek:** A — Bireysel Web Sitesi Geliştirme
**Öğrenci:** Kossi _SOYADI_ <!-- ✏️ Ad-soyadınızı buraya yazın -->

Wander Atlas, şehirler, çöller ve sahiller üzerine hikâyeler, fotoğraflar ve gezi ipuçları paylaşan kişisel bir seyahat günlüğüdür. Site yalnızca **HTML5** ve **CSS3** ile geliştirilmiştir. **JavaScript kullanılmamıştır.** Menü, filtre, galeri ve SSS gibi etkileşimli bölümlerin tamamı CSS ile çalışır.

## 📄 Sayfalar

| Sayfa | Dosya | İçerik |
|---|---|---|
| Ana Sayfa | `src/index.html` | Tam ekran giriş (hero), kayan şehir şeridi, istatistikler, öne çıkan yerler, alıntı, “Nasıl seyahat ederim”, çağrı kutusu |
| Destinasyonlar | `src/destinations.html` | 11 kart, **yalnızca CSS ile çalışan filtre** (Şehir / Doğa / Sahil) |
| Günlük | `src/journal.html` | Öne çıkan makale, zaman çizelgesi, bütçe tablosu, açılır-kapanır SSS |
| Galeri | `src/gallery.html` | Mozaik ızgara ve **CSS `:target` ile açılan büyük görüntü (lightbox)** |
| İletişim | `src/contact.html` | Doğrulamalı iletişim formu (metin, e-posta, seçim, tarih, radyo, kaydırıcı, onay kutusu) |
| Teşekkürler | `src/thanks.html` | Form gönderildikten sonra açılan sayfa |

## 📁 Klasör yapısı

```
BilG/
├── README.md
└── src/
    ├── index.html, destinations.html, journal.html,
    │   gallery.html, contact.html, thanks.html
    ├── css/
    │   ├── theme.css   ← tüm renkler, yazı tipleri, boyutlar (CSS değişkenleri)
    │   └── style.css   ← sayfa düzeni ve bileşenler (16 numaralı bölüm)
    └── images/         ← sitede kullanılan tüm fotoğraflar
```

## 🛠️ Kullanılan HTML5 ve CSS3 teknikleri

**HTML5:** Anlamsal etiketler (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`, `figcaption`, `time`, `blockquote`), tablo (`thead`, `tbody`, `tfoot`, `caption`), `details`/`summary`, form öğeleri (`fieldset`, `legend`, `optgroup`, `required`, `type="email"`, `type="date"`, `type="range"`). Erişilebilirlik için `alt`, `aria-label` ve `aria-current` kullanıldı.

**CSS3:**
- CSS değişkenleri (`--color-accent` gibi) ve karanlık mod (`prefers-color-scheme`)
- Flexbox ve Grid (`auto-fill`, `minmax`, `grid-auto-flow: dense`)
- Duyarlı (responsive) tasarım: `@media`, `clamp()`, `min()`
- `:has()`, `:target`, `:checked`, `:user-invalid`, `::before`, `::after`, `::first-letter` seçicileri
- Geçişler (`transition`), animasyonlar (`@keyframes`), `transform`
- Degradeler, `backdrop-filter`, `mask-image`, `color-mix()`, `background-clip: text`
- Hareket azaltma tercihine saygı (`prefers-reduced-motion`)

## ▶️ Çalıştırma

`src/index.html` dosyasını bir tarayıcıda açmanız yeterlidir. Kurulum gerekmez.

## 📷 Görseller

Fotoğrafların tamamı [Unsplash](https://unsplash.com) sitesinden alınmıştır (ücretsiz Unsplash lisansı) ve `src/images/` klasöründe bulunmaktadır.

---

## 🎮 Play & learn (for me)

1. Open `src/css/theme.css`. It is the **control panel**. Change a colour, save, and refresh the browser. Every page changes.
2. Search for `👉 TRY` in `theme.css`, `style.css` and `destinations.html` to find ready-made experiments.
3. Use **F12** in the browser, click an element and edit its CSS live to try things without breaking anything.
4. Ideas to practise:
   - Add a 12th destination card (copy an `<li class="card">` block and change it).
   - Add a new filter button, for example “🏔️ Mountains” (an `input` + `label`, plus one CSS line in `style.css` § 9).
   - Change the hero photo in `style.css` § 6 (`url("../images/galata.jpg")`).
   - Make your own colour theme in `theme.css`.
