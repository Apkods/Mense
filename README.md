# Menşe

Teşvik robotu ve ihracatçı rehberi prototipi. Tüm site tek bir dosyada: `index.html`.

## Dosyalar

| Dosya | Ne işe yarar |
| --- | --- |
| `index.html` | Sitenin kendisi. Three.js ve yazı tipleri internetten (CDN) yüklenir, başka kurulum gerekmez. |
| `tesvik_data.json` | 123 teşvik programının ham verisi (oran, limit, şart, kaynak). Site bu dosyayı okumaz; veriyi kontrol ve güncelleme için tutuyoruz. |
| `.nojekyll` | GitHub Pages'in dosyaları olduğu gibi yayınlamasını sağlar. |

## GitHub Pages ile yayınlama

1. github.com'da sağ üstteki **+** → **New repository**. Ad: `menshe` (ya da istediğin). **Public** seç, **Create repository**.
2. Açılan sayfada **uploading an existing file** bağlantısına tıkla. Bu klasördeki dosyaları (`index.html`, `tesvik_data.json`, `README.md`, `.nojekyll`) sürükleyip bırak. **Commit changes**.
   - `.nojekyll` gizli dosya olduğu için Windows'ta görünmeyebilir. Yüklemesen de site çalışır.
3. Repo içinde **Settings** → soldan **Pages**.
4. **Source**: *Deploy from a branch*. **Branch**: `main`, klasör `/ (root)`. **Save**.
5. 1–2 dakika sonra aynı sayfada adres çıkar: `https://KULLANICIADIN.github.io/menshe/`

Güncellerken yeni `index.html` dosyasını aynı şekilde yükleyip üzerine yazman yeterli.

## Kendi alan adın (isteğe bağlı)

Pages ayarlarında **Custom domain** kutusuna alan adını yaz (örn. `menshe.com.tr`), alan adı sağlayıcında GitHub'ın verdiği DNS kayıtlarını ekle.

## Bilmen gerekenler

- Bu bir **prototip**. Üyelik, ödeme, giriş ve formlar tarayıcıda (localStorage) çalışır; sunucuya bir şey gönderilmez. Fiyatlar sayfasında paket düğmesine basan herkes ödeme yapmadan o pakete geçer.
- Gerçek üyelik ve ödeme için bir arka uç gerekir (örn. Supabase + iyzico/PayTR).
- İhracatçı rehberindeki 715 firma TİM'in 2025 ihracat listesinden alındı. Siteyi satışa açmadan önce bu verinin kullanım iznini kontrol et.
- "Firmanı ekle" formu ve onay ekranı GitHub Pages'te çalışmaz, bunun için ayrı bir sunucu gerekir.
- Danışmanlar gerçek kişi değildir, örnek kayıtlardır.
- Teşvik verisi en son 25 Aralık 2026'da güncellendi. Her programın kontrol tarihi `tesvik_data.json` içinde yazar. Oran ve limitler her yıl değişir; muhasebeci kontrolü için ayrıca bir kontrol tablosu var.
