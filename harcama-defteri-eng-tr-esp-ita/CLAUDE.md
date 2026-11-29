# Monibo: Claude Code rehberi

Monibo, Expo SDK 58 (React Native 0.88, React 19, TypeScript strict) ile yazılmış kişisel bütçe uygulamasıdır.
Klasör adı tarihsel (`harcama-defteri-eng-tr-esp-ita`); uygulama adı **Monibo**.

@AGENTS.md

> Not: `AGENTS.md` genel Expo şablonudur. Oradaki **Expo Router bölümü bu projeye uymaz**: uygulama tek `App.tsx` içinde
> `screen` durumuyla gezinir (`'ozet' | 'harcamalar' | 'raporlar' | 'abonelikler' | 'butce' | 'ayarlar'`), `src/app/` klasörü yoktur.

## Kurulum

```bash
npm install            # Node 20+ (geliştirme Node 22 ile yapıldı)
npx expo start         # Expo Go ile telefonda aç (SDK 58)
npm test               # typecheck + i18n + birim testleri (hepsi geçmeli)
npm run check:release  # yayın hazırlığı: şu an 7 engel, hepsi src/legal/config.ts'teki REPLACE_ME yasal alanları
```

Tarayıcı (Playwright) testleri önce web paketi ister:

```bash
npx expo export --platform web --output-dir ./.web-out
WEB_DIR=./.web-out node scripts/ui-test.js            # ayrıca currency-ui-test.js, gesture-ui-test.js
WEB_DIR=./.web-out npx tsx scripts/dashboard-ui-test.ts en   # ayrıca theme-ui-test.ts
EXPO_PUBLIC_AUTH_MOCK=1 npx expo export --clear --platform web --output-dir ./.web-auth
WEB_DIR=./.web-auth npx tsx scripts/auth-ui-test.ts tr
```

Testler `playwright-core` kullanır (tarayıcı indirmez). Bilgisayardaki Chrome'u `PW_CHROMIUM` ile göster:
macOS `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"`, Windows `"C:\Program Files\Google\Chrome\Application\chrome.exe"`
(PowerShell'de `$env:PW_CHROMIUM="..."`; ya da `npx playwright@1.64 install chromium` ile indirilen tarayıcı).
SQL testleri (`npm run test:sql`) PostgreSQL 16 ister.

## Yapı

| Dosya | İçerik |
|---|---|
| `App.tsx` | Kök bileşen, ekran durumu, kayıt ekleme/silme işleyicileri, açılış animasyonu |
| `src/store.ts` | Veri modeli, AsyncStorage (`harcama-defteri:v1`), `normalize`/`merge` (yedek ve eski kayıt uyumu) |
| `src/lib.ts` | Tipler (Expense, Income, Sub, Settings), analiz, bütçe, yorumlar; kategoriler `CATS` (8 sabit) |
| `src/currency.ts` | 5 para birimi (TRY, USD, EUR, GBP, CNY), kur sağlayıcıları, biçimleme, gizlilik kipi (`money`, `fmtShown`) |
| `src/region.ts` | İlk kurulumda cihaz bölgesinden para birimi |
| `src/sheets.tsx` | Alt sayfalar: harcama/gelir/abonelik formları, bütçe, ayarlar, kurlar |
| `src/dashboard.tsx` | Özet ve rapor kartları, grafikler |
| `src/palette.ts`, `src/theme.ts`, `src/design.ts` | Tema = mod × vurgu × zemin tonu; WCAG kontrast kuralları `scripts/theme-test.ts` ile denetlenir |
| `src/i18n/` | tr, en, es, it, zh katalogları; `npm run check:i18n` eksik anahtarları yakalar |
| `src/auth/`, `supabase/` | İsteğe bağlı hesap (Supabase). `EXPO_PUBLIC_SUPABASE_URL/ANON_KEY` yoksa hesap arayüzü tamamen gizlenir |
| `src/legal/` | Gizlilik/şartlar metinleri; `config.ts` 7 alan REPLACE_ME |
| `plugins/without-push-entitlement.js` | iOS'tan kullanılmayan `aps-environment` yetkisini çıkarır |
| `locales/` | iOS izin metinleri (Face ID) 5 dilde |
| `docs/DESIGN-2.md` | Görsel dil, Sanzo Wada renk kombinasyonları |

## Kurallar

- Çalışan özellikleri, 5 dili ve 5 para birimini koru. Her yeni metin 5 katalogda olmalı.
- Paket eklerken `npx expo install` kullan. Yerel modül eklemek Expo Go'da görünmez, yeni `eas build` ister.
- `ios/` ve `android/` elle oluşturulmaz (prebuild). Yerel ayarlar `app.json` ve config eklentileriyle yapılır.
- Bundle ID `com.karabag.harcamadefteri.global`, EAS proje kimliği ve `runtimeVersion` politikası (`appVersion`) değiştirilmez.
- Bir işi bitirmeden önce `npm test` çalıştır; arayüze dokunduysan ilgili Playwright testini de.

## Durum ve raporlar (`../audit/`)

- `audit/SPENDLY-YAYIN-DENETIMI-2026-10-23.md`: ilk uçtan uca denetim.
- `audit/appstore/0-ORTAK-SONUC.md`: App Store gönderim denetimi (Opus/Sonnet/Haiku) ve güncel durum tablosu.
- `audit/rakip-analizi/RAKIP-ANALIZI-2026-11-09.md`: 8 rakip, 4.298 yorum, P0–P3 iyileştirme programı.
- Açık işler: yasal bilgiler (REPLACE_ME), privacy manifest, kısa açılış animasyonu, rakip analizindeki 1.1 paketi
  (kendi kategorisini ekleme, birikim hedefleri, maaş günü, haftalık tekrar).
