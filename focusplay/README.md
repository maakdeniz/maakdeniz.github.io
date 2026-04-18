# FocusPlay — GitHub Pages

Bu klasör FocusPlay uygulamasının yasal belge sayfalarını (Gizlilik Politikası, Kullanım Koşulları) GitHub Pages üzerinde ücretsiz yayınlamak için hazırlanmıştır.

## Dosyalar

- `index.html` — Ana sayfa (uygulama tanıtımı, navigasyon)
- `privacy.html` — Gizlilik Politikası
- `terms.html` — Kullanım Koşulları
- `style.css` — Ortak stil

## GitHub Pages Kurulumu (Ücretsiz)

1. GitHub'da yeni bir repo oluştur: `focusplay` (public olmalı — Pro hesap yoksa private için Pages ücretli).
2. Bu `docs/` klasörünü repo'nun köküne push et.
3. GitHub repo sayfasında: **Settings → Pages**
4. **Source:** `Deploy from a branch`
5. **Branch:** `main`, folder: `/docs` → **Save**
6. Birkaç dakika içinde şu URL'lerde yayınlanır:
   - `https://<kullaniciadin>.github.io/focusplay/`
   - `https://<kullaniciadin>.github.io/focusplay/privacy.html`
   - `https://<kullaniciadin>.github.io/focusplay/terms.html`

## Swift'te URL'leri güncelle

`ProfileView.swift` dosyasında şu satırları kendi GitHub kullanıcı adınla değiştir:

```swift
private let websiteURL = "https://<kullaniciadin>.github.io/focusplay/"
private let privacyURL = "https://<kullaniciadin>.github.io/focusplay/privacy.html"
private let termsURL   = "https://<kullaniciadin>.github.io/focusplay/terms.html"
private let contactEmail = "<gercek-email>@gmail.com"
```

Bu URL'leri App Store Connect'te App Privacy URL alanına da girebilirsin.

## İçerik güncelleme

Belge içeriklerini değiştirmek için `privacy.html` / `terms.html` dosyalarını düzenleyip commit et. Birkaç dakika içinde canlıya yansır.

Swift uygulamasındaki metinler `Localizable.xcstrings` içinde ayrı ayrı tutuluyor — iki yerde de tutarlı olmaları gerekir. Şimdilik her iki yeri manuel güncellemen gerekiyor.
