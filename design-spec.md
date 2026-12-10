# Dayco Tekstil – Tek Sayfa Kurumsal Site: Tasarım Spec'i

Yaklaşım: clean / minimalist. Bol beyaz boşluk, az öğe, net hiyerarşi, tek vurgu rengi (logo mavisi). Dil: Türkçe (`<html lang="tr">`). Sadece statik HTML/CSS/vanilla JS; framework gerekmez.

---

## 1. Görsel Envanter (assets/)

| Dosya | Boyut (px) | Yön | İçerik | Kullanım |
|---|---|---|---|---|
| `dayco_tekstil_logo.jpeg` | 1600x964 | Yatay | Beyaz zemin; solda 5 yuvarlak uçlu mavi yatay çubuk (iplik/şerit simgesi), sağda büyük serif/yüksek kontrastlı "DAYCO", altında geniş harf aralıklı ince "TEKSTİL". Tek renk mavi. Çevresinde çok fazla beyaz kenar boşluğu var (içerik kutusu kabaca x:85–1555, y:365–735). | Header + footer logosu |
| `dayco_1.jpeg` | 900x1125 | Dikey (4:5) | Açık gri-krem zeminde iki adet kırık beyaz boxer (erkek iç giyim), stüdyo çekimi | Galeri |
| `dayco_2.jpeg` | 1200x1254 | Dikeye yakın (~25:26) | Lacivert pamuklu kumaş + koyu lacivert lastikli bel bantı yakın çekim, 3 kat | Galeri |
| `dayco_3.jpeg` | 1065x1600 | Dikey (2:3) | Açık gri zeminde siyah/bej/beyaz külot üçlüsü + pamuk dalı (doğal pamuk vurgusu). En "marka" hissi veren, en temiz fotoğraf | **Hero** |
| `dayco_4.jpeg` | 1024x1536 | Dikey (2:3) | Açık gri / koyu gri / vizon renkli üç iç giyim, dikiş detayı yakın çekim | Galeri |
| `dayco_5.jpeg` | 1600x1200 | Yatay (4:3) | Üretim atölyesi: dikiş makineleri, mavi spiral hava hortumları, kumaş yığınları, beyaz tezgahlar | Galeri (tesis) |
| `dayco_6.jpeg` | 1600x1200 | Yatay (4:3) | Kesim/depolama alanı: beyaz masalar, renk renk katlanmış kumaş/ürün yığınları, mavi raflar | Galeri (tesis) |
| `dayco_7.jpeg` | 1600x1200 | Yatay (4:3) | Yönetim ofisi: kahverengi deri koltuklar, koyu ahşap masa, tablolar, antika fotoğraf makineleri | Galeri (tesis) |

Notlar:
- Hero'ya `dayco_3` seçildi: dikey, sade, açık zemin, pamuk dalı ile "doğal/kalite" hissi; sitenin beyaz/açık gri paletiyle bütünleşir.
- Atölye/ofis fotoğrafları (5, 6, 7) dağınık/sıcak tonlu; hero'ya konmaz, galeride küçük-orta boyutlu kullanılır. Üzerlerine filtre/gradient koyma; sadece hafif `filter: saturate(.92)` opsiyonel.
- Tüm görsellere anlamlı Türkçe `alt` yaz (bkz. Bölüm 9).

### Logo hazırlığı (önemli)
Logo dosyası geniş beyaz kenar boşluklarına sahip. Kodlayıcı, orijinali bozmadan kırpılmış bir kopya üretmeli:
```
sips -c 400 1520 --cropOffset 350 70 assets/dayco_tekstil_logo.jpeg --out assets/dayco_tekstil_logo_crop.jpeg
```
(Alternatif: kırpılmış kopya sonrası görsel olarak kontrol et; amaç simge + yazı çevresinde ~10px boşluk bırakmak. Kırpılmış oran yaklaşık 3.8:1.) Arka plan beyaz olduğu için logo yalnızca beyaz/çok açık zeminlerde kullanılmalı; koyu zeminde logo KULLANMA (footer açık zeminli tutulur).

---

## 2. Renk Paleti

Logo mavisi piksel örneklemesiyle ölçüldü: **#185C9B** (rgb 24, 92, 155). Palet bu maviden türetilmiştir.

```css
:root {
  /* Marka */
  --color-primary:        #185C9B; /* logo mavisi; buton, link, vurgu çizgileri */
  --color-primary-hover:  #124A7E; /* hover/active */
  --color-primary-soft:   #E8F0F8; /* çok açık mavi yüzey, odak halkası dolgusu, etiketler */
  --color-accent:         #C8B79E; /* sıcak kum/bej (ürün fotoğraflarındaki bej tonundan); SADECE dekoratif: ince çizgi, nokta. Metin rengi olarak KULLANMA */

  /* Metin */
  --color-text:           #0F2338; /* koyu lacivert-siyah; ana metin, başlıklar */
  --color-text-muted:     #4A5A6E; /* yardımcı metin, alt başlıklar */

  /* Zemin & yüzey */
  --color-bg:             #FFFFFF; /* ana arka plan */
  --color-surface:        #F5F7FA; /* alternatif bölüm arka planı (mesaj bölümü) */
  --color-border:         #DDE3EA; /* ayraç, kart çerçevesi, input çizgisi */

  /* Durum */
  --color-focus:          #185C9B; /* odak halkası (2px + 3px offset) */
  --color-on-primary:     #FFFFFF; /* primary üzerindeki metin */
}
```

### Kontrast doğrulaması (WCAG, hesaplanmış yaklaşık oranlar)
| Metin | Zemin | Oran | Sonuç |
|---|---|---|---|
| `--color-text` #0F2338 | #FFFFFF | ~15.6:1 | AAA |
| `--color-text` #0F2338 | #F5F7FA | ~14.5:1 | AAA |
| `--color-text-muted` #4A5A6E | #FFFFFF | ~7.0:1 | AAA |
| `--color-text-muted` #4A5A6E | #F5F7FA | ~6.5:1 | AA (normal metin) |
| `--color-primary` #185C9B | #FFFFFF | ~6.9:1 | AA/AAA (link metni olarak güvenli) |
| `--color-primary` #185C9B | #F5F7FA | ~6.4:1 | AA |
| #FFFFFF | `--color-primary` #185C9B (buton) | ~6.9:1 | AA |
| #FFFFFF | `--color-primary-hover` #124A7E | ~9.0:1 | AAA |

`--color-accent` ve `--color-border` metin kontrastı için kullanılmaz (dekoratif).

---

## 3. Tipografi

Google Fonts, Türkçe karakter (ğ, ü, ş, ı, İ, ö, ç) destekli `latin-ext` subset'i ŞART.

- **Başlıklar / vurgu: "Cormorant Garamond"** (serif, zarif; logodaki yüksek kontrastlı serif karakterle uyumlu). Ağırlıklar: 500, 600; italik: 500 italic. 
- **Gövde / UI: "Inter"** (sans, çok okunaklı). Ağırlıklar: 400, 500, 600.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500&family=Inter:wght@400;500;600&display=swap&subset=latin-ext" rel="stylesheet">
```
Fallback yığını:
```css
--font-heading: "Cormorant Garamond", Georgia, "Times New Roman", serif;
--font-body: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
```
Türkçe büyük/küçük harf: `text-transform: uppercase` kullanılacak yerlerde `lang="tr"` sayesinde i → İ doğru dönüşür; yine de mümkünse metni zaten büyük harfle yazma, `uppercase` kullan ve `html lang="tr"` olduğundan emin ol.

### Ölçek (fluid, `clamp`)
| Token | Kullanım | Mobil → Masaüstü | Font | Ağırlık | Satır yüksekliği | Letter-spacing |
|---|---|---|---|---|---|---|
| `--fs-display` | Hero başlığı | 40px → 72px: `clamp(2.5rem, 1.6rem + 4vw, 4.5rem)` | heading | 500 | 1.08 | -0.01em |
| `--fs-h2` | Bölüm başlıkları | 30px → 44px: `clamp(1.875rem, 1.4rem + 2vw, 2.75rem)` | heading | 500 | 1.15 | 0 |
| `--fs-quote` | Mesaj vurgusu "Gücümüz Üretimimiz, Kalitemiz İmzamız." | 32px → 56px: `clamp(2rem, 1.3rem + 3.2vw, 3.5rem)` | heading *italic* | 500 | 1.15 | 0 |
| `--fs-lead` | Hero alt metni, kapanış vurgusu | 18px → 22px | body | 400 | 1.6 | 0 |
| `--fs-body` | Paragraflar | 16px → 18px: `clamp(1rem, .95rem + .25vw, 1.125rem)` | body | 400 | 1.75 | 0 |
| `--fs-small` | Etiket, footer, caption | 14px | body | 500 | 1.5 | 0.02em |
| `--fs-eyebrow` | Üst etiket ("HAKKIMIZDA" vb.) | 13px | body | 600 | 1.4 | 0.16em, uppercase |

Okuma genişliği: paragraflar `max-width: 62ch`. Başlıklar `text-wrap: balance`, paragraflar `text-wrap: pretty`.

---

## 4. Boşluk, Grid ve Kırılma Noktaları

### Boşluk ölçeği (8px tabanı)
```css
--space-1: 4px;  --space-2: 8px;  --space-3: 16px; --space-4: 24px;
--space-5: 32px; --space-6: 48px; --space-7: 64px; --space-8: 96px; --space-9: 144px;
```
- Bölüm dikey padding: mobil `--space-8` (96px üst/alt → 72px kullanılabilir), masaüstü `--space-9` (144px; `clamp(72px, 10vw, 144px)` önerilir).
- Bölüm başlığı → içerik arası: 48px (mobil 32px).

### Container & grid
- `--container: 1200px` (max-width), yatay padding: mobil 20px, tablet 32px, masaüstü 40px. Container ortalı (`margin-inline: auto`).
- 12 kolonlu grid, `column-gap: 24px` (mobil 16px, 4 kolon).
- Köşe yuvarlama: görseller ve butonlar için `--radius: 4px` (minimalist, keskine yakın; logodaki yuvarlak uçlara referansla butonlar için `--radius-pill: 999px` alternatif olarak seçilebilir. KARAR: butonlar `999px` pill, görseller `4px`).
- Gölge: neredeyse yok. Sadece header scroll sonrası `0 1px 0 var(--color-border)`.

### Kırılma noktaları (mobile-first, `min-width`)
| Ad | Genişlik | Not |
|---|---|---|
| base | 0–599 | Tek kolon |
| `sm` | ≥600px | Galeri 2 kolon |
| `md` | ≥900px | Hero 2 kolon, galeri 3 kolon, nav yatay |
| `lg` | ≥1200px | Container tam genişlik 1200px |

---

## 5. Bölüm Sırası ve Yerleşim

Sıra: **Header → Hero → Hakkımızda (mesaj) → Galeri → İletişim → Footer**. Bölüm id'leri: `#anasayfa`, `#hakkimizda`, `#galeri`, `#iletisim`.
Arka plan ritmi: Hero beyaz → Hakkımızda `--color-surface` → Galeri beyaz → İletişim `--color-surface` → Footer beyaz (üstte 1px `--color-border`).

### 5.1 Header / Nav
- **Yapışkan (sticky) header**, yükseklik masaüstü 80px, mobil 64px, arka plan `rgba(255,255,255,.92)` + `backdrop-filter: blur(8px)`; scroll > 8px olunca alt 1px `--color-border` çizgisi belirir.
- **Sol:** logo (`dayco_tekstil_logo_crop.jpeg`), yükseklik masaüstü 40px, mobil 32px (`width:auto`). Logo `<a href="#anasayfa">` içinde; `alt="Dayco Tekstil"`.
- **Sağ (masaüstü ≥900):** metin linkleri: `Hakkımızda` · `Galeri` · `İletişim`, aralarında 40px. Link stili: 15px/500, renk `--color-text`; hover: renk `--color-primary` + altında 2px çizgi soldan sağa genişler (200ms). Aktif bölüm: `--color-primary` + kalıcı alt çizgi (IntersectionObserver ile `aria-current="true"`).
- **Mobil (<900):** sağda hamburger butonu (44x44px, 2 çizgi ikon, `aria-expanded`, `aria-controls`). Menü, header altından açılan tam genişlik beyaz panel; linkler dikey, her biri 56px yükseklikte, 20px font, aralarında `--color-border` ayraç. Linke tıklayınca menü kapanır; `Esc` ile kapanır. Panel açılışı: yükseklik/opacity 200ms; reduced-motion'da anında.
- "Skip link": "İçeriğe geç" (ilk odaklanılabilir öğe, odakta görünür).

### 5.2 Hero (#anasayfa)
- **Görsel:** `dayco_3.jpeg` (dikey).
- **Masaüstü (≥900):** 12 kolon; sol 6 kolon metin (dikey ortalı), sağ 5 kolon görsel (1 kolon boşluk). Hero yüksekliği `min-height: calc(100vh - 80px)` ama en fazla 820px. Görsel: `aspect-ratio: 4 / 5; object-fit: cover; object-position: 30% 50%` (pamuk dalı ve ürünler kadraja girsin), `border-radius: 4px`.
- **Metin yığını (yukarıdan aşağı):**
  1. Eyebrow: `İÇ GİYİM ÜRETİMİ` (accent renkli 32px yatay ince çizgi + eyebrow metni, `--color-primary`).
  2. H1 (display): `Dayco Tekstil` (tek satır; mobilde de tek satır sığmalı).
  3. Alt başlık (lead, `--color-text-muted`, max 36ch): `İç giyim üretiminde güvenilir ortağınız`
  4. Butonlar: birincil `İletişime Geçin` (→ `#iletisim`), ikincil metin-link `Galeriyi Gör` (→ `#galeri`) yanında ok işareti `→`.
- **Mobil:** tek kolon; önce metin (üst padding 40px), sonra görsel tam genişlik, `aspect-ratio: 4 / 5` (maks yükseklik 70vh). Butonlar alt alta değil yan yana sığmıyorsa dikey; birincil buton mobilde tam genişlik.
- Dekoratif: görselin arkasında sağ-alta kaymış 1px `--color-border` çerçeve (opsiyonel; transform `translate(16px,16px)`, `z-index:-1`). Fazla öğe ekleme.

### 5.3 Hakkımızda / Mesaj (#hakkimizda)
- **Arka plan:** `--color-surface`. Görsel yok (tipografik bölüm); sadelik için fotoğraf kullanılmaz.
- **Düzen masaüstü:** container içinde 12 kolon; sol 4 kolon: eyebrow `HAKKIMIZDA` + (yok başka); sağ 8 kolon: içerik. Alternatif: ortalanmış tek kolon (max 880px). KARAR: sol-hizalı, sağ 8 kolon düzen (editoryal his).
- **Sıra:**
  1. Eyebrow: `HAKKIMIZDA`
  2. Vurgu başlığı (`<h2>` veya `<blockquote>` değil, `<h2>`): **"Gücümüz Üretimimiz, Kalitemiz İmzamız."** — Cormorant Garamond *italic* 500, `--fs-quote`, renk `--color-primary`; "Üretimimiz" ve "İmzamız" sözcüklerini ayrıca vurgulama (sadelik); satır sonu doğal, `text-wrap: balance`. Altında 48px genişliğinde 2px `--color-accent` çizgi, 32px boşluk.
  3. Paragraf 1, 2, 3 (aşağıda birebir) — `--fs-body`, `--color-text`; paragraflar arası 24px; paragraf 1 biraz büyük (`--fs-lead`, `--color-text`) olabilir (giriş paragrafı).
  4. Kapanış vurgusu: üstte 1px `--color-border` çizgi, 48px boşluk; metin `--fs-lead`, Inter 600, `--color-text`; "Dayco Tekstil" kısmı `--color-primary`. Metin: **"Dayco Tekstil – Kaliteyle Üretiyor, Güvenle Büyüyoruz."**
- **Mobil:** tek kolon; eyebrow → başlık → paragraflar → kapanış. Aynı stiller, sadece fluid font küçülür.

Birebir metinler:
> Dayco Tekstil olarak, tekstil sektöründeki deneyimimiz, güçlü üretim altyapımız ve kalite odaklı yaklaşımımızla iç giyim sektörüne değer katıyoruz.
>
> Modern üretim anlayışımızı, yenilikçi teknolojiler ve titiz işçilikle birleştirerek yüksek kalite standartlarında ürünler geliştiriyoruz.
>
> Her aşamada kaliteyi, güveni ve sürdürülebilirliği ön planda tutarak yalnızca bugünün değil, geleceğin ihtiyaçlarına da cevap veriyoruz.

### 5.4 Galeri (#galeri)
- **Başlık:** eyebrow `GALERİ`, `<h2>`: `Ürünlerimiz ve Üretim Alanımız` (kısa, uydurma iddia içermez). Alt metin yok.
- **Görseller ve oranlar (iki satır):**
  - **Satır 1 – ürünler:** `dayco_1.jpeg`, `dayco_2.jpeg`, `dayco_4.jpeg` — hepsi `aspect-ratio: 4 / 5; object-fit: cover`. Odak: `dayco_1` `object-position: center 40%`; `dayco_2` `center`; `dayco_4` `center 35%`.
  - **Satır 2 – tesis:** `dayco_5.jpeg`, `dayco_6.jpeg`, `dayco_7.jpeg` — hepsi `aspect-ratio: 4 / 3; object-fit: cover`; `object-position: center`.
- **Masaüstü (≥900):** 3 kolon grid, `gap: 24px`; iki satır (toplam 6 kare/dikdörtgen). Satırlar arası ek boşluk 24px (aynı gap).
- **Tablet (600–899):** 2 kolon; 6 öğe 3 satıra yerleşir (karışık oranlar için her öğe kendi aspect-ratio'suyla, satır içinde `align-items: start`). Alternatif: ürünler 2 kolon, tesis fotoları 1. + 2. yan yana, 3. tam genişlik. KARAR: 2 kolon, ürünler (1,2), (4,5)? Karışık oran sorunu çıkmaması için **tüm görselleri tabletde 4:3 ile kırp** (`dayco_1/2/4` tabletde `aspect-ratio: 4/3` olur; `object-position` yukarıdakilerle aynı kalsın, ürünler kırpılırken bel bandı kesilmesin diye `center 40%`).
- **Mobil (<600):** tek kolon, her görsel tam genişlik; ürünler 4:5, tesis 4:3 (kendi oranlarında). `gap: 16px`.
- **Kart stili:** çerçeve yok, `border-radius: 4px`, `overflow: hidden`. Altında/üstünde caption **yok** (az öğe). Hover (yalnızca `hover: hover` cihazlarda): görsel `transform: scale(1.03)` 500ms ease-out; kapsayıcı overflow hidden. Lightbox YOK (kapsam dışı).
- Yükleme: ilk görünür görseller hariç `loading="lazy"`, `decoding="async"`, `width`/`height` öznitelikleri (CLS önleme), `sizes` ile responsive.

### 5.5 İletişim (#iletisim)
- **Arka plan:** `--color-surface`.
- **Başlık:** eyebrow `İLETİŞİM`, `<h2>`: `Bizimle İletişime Geçin`.
- **Masaüstü:** 2 kolonlu basit blok (formsuz, harita yok): sol 6 kolon `<h2>` + kısa tanıtım yok; sağ 6 kolon iki iletişim satırı. Alternatif sade çözüm: başlık solda, bilgiler sağda, her bilgi satırı üstte 1px `--color-border` çizgi ile ayrılır.
- **Bilgi satırları** (her biri: küçük etiket `--fs-eyebrow` `--color-text-muted`, altında değer `--fs-lead`):
  1. Etiket `ADRES` → `Nuripaşa mah. 22/6 sok. no:8-10A Zeytinburnu/İstanbul` (`<address>` içinde; tıklanabilir link YOK, istenirse Google Maps linki eklenmez; harita ekleme).
  2. Etiket `E-POSTA` → `berkan@daycotekstil.com` — `<a href="mailto:berkan@daycotekstil.com">`; link rengi `--color-primary`, hover alt çizgi.
- Telefon, sosyal medya, çalışma saatleri, form EKLEME (verilmedi).
- Birincil buton (opsiyonel, tek): `E-posta Gönderin` → `mailto:berkan@daycotekstil.com` (pill, birincil stil). Satırdaki e-posta linkiyle tekrar olmaması için buton yalnızca masaüstünde bilgi bloğunun altında; yoksa sadece link yeter. KARAR: buton var, link de var.
- **Mobil:** tek kolon, başlık → bilgi satırları → buton (tam genişlik).

### 5.6 Footer
- Arka plan `--color-bg`, üstte 1px `--color-border`. Padding dikey 48px.
- **Masaüstü:** flex, solda logo (yükseklik 32px), ortada/sağda `Hakkımızda · Galeri · İletişim` küçük linkler (`--fs-small`, `--color-text-muted`, hover `--color-primary`), en altta ayrı satır (24px boşluk): `© 2026 Dayco Tekstil. Tüm hakları saklıdır.` (`--fs-small`, `--color-text-muted`). Yıl JS ile `new Date().getFullYear()` dinamik olabilir.
- **Mobil:** dikey, ortalanmış değil sol hizalı; logo → linkler (dikey, 44px dokunma alanı) → telif.

---

## 6. Buton ve Link Stilleri

**Birincil buton (`.btn`):**
- Arka plan `--color-primary`, metin `--color-on-primary`, Inter 600, 16px, padding `14px 28px`, `border-radius: 999px`, `min-height: 48px`, kenarlık yok.
- Hover: arka plan `--color-primary-hover`, `translateY(-1px)`; 180ms ease.
- Active: `translateY(0)`, arka plan `#0F3E6B`.
- Odak (`:focus-visible`): `outline: 2px solid var(--color-focus); outline-offset: 3px;` (arka plan değişmez). Kesinlikle `outline: none` bırakma.

**İkincil metin-link (`.link-arrow`):** `--color-primary`, 600, alt çizgi yok; sonunda `→` (hover'da 4px sağa kayar), hover'da alt 1px çizgi. Odak: aynı odak halkası.

**Nav linkleri:** bkz. 5.1. **Footer linkleri:** hover'da renk geçişi, alt çizgi.

**Genel `a:focus-visible`:** `outline: 2px solid var(--color-focus); outline-offset: 3px; border-radius: 2px`.
Dokunma hedefleri ≥44x44px.

---

## 7. Hareket / Animasyon (ince, ölçülü)

- **Scroll reveal:** öğeler `opacity:0; transform: translateY(16px)` başlar → görünür olunca `opacity:1; translateY(0)`, 600ms `cubic-bezier(.2,.7,.2,1)`. `IntersectionObserver` (`threshold: .15`, `rootMargin: 0 0 -10% 0`), bir kez tetiklenir, sonra `unobserve`. Kademeli gecikme: aynı grup içindeki öğeler 80ms arayla (galeri görselleri: sıraya göre `transition-delay: calc(var(--i) * 80ms)`, en fazla 400ms).
- Hero metni sayfa yüklenince 700ms fade-up (reveal ile aynı, gecikmeli 100/200/300ms); hero görseli 900ms fade (opacity) — scale değil.
- Header: scroll ile alt çizgi 200ms fade.
- Hover geçişleri 180–200ms; galeri zoom 500ms.
- **`prefers-reduced-motion: reduce`:** tüm reveal ve transform animasyonlarını kapat (öğeler baştan görünür, `transition: none`, `scroll-behavior: auto`, hover'da `transform` yok; renk değişimi kalabilir). Reveal'i JS'siz de çalışır tut: `<noscript>` veya `html:not(.js) .reveal { opacity:1; transform:none }`.
- `html { scroll-behavior: smooth }` yalnızca reduced-motion olmayan kullanıcıda; çapa hedeflerine `scroll-margin-top: 88px` (sticky header payı).

---

## 8. Performans ve Teknik Notlar
- Görseller büyük olabilir (maks 1600px): hero hariç hepsi `loading="lazy"`. Hero görseli `fetchpriority="high"`, lazy DEĞİL. İstenirse WebP/AVIF kopyaları `<picture>` ile ekle (zorunlu değil; orijinal jpeg'ler yedek kalır).
- Her `<img>`'e `width`/`height` ver (CLS=0).
- CSS dosyası tek (`styles.css`), JS tek (`main.js`): sadece menü toggle, header scroll sınıfı, reveal observer, aktif nav bölümü, yıl.
- `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<meta name="theme-color" content="#185C9B">`, `<title>Dayco Tekstil | İç Giyim Üretimi</title>`, `<meta name="description" content="Dayco Tekstil: tekstil sektöründeki deneyimi ve güçlü üretim altyapısıyla iç giyim sektörüne değer katıyor.">`. Open Graph görseli: `dayco_3.jpeg`.
- Favicon: logo simgesi (5 çubuk) kırpılıp kullanılabilir; yoksa atlanabilir.
- İçerikte uydurma rakam/telefon/iddia YOK.

---

## 9. Erişilebilirlik Notları
- Semantik yapı: `<header>`, `<nav aria-label="Ana menü">`, `<main>`, her bölüm `<section aria-labelledby="...">`, `<footer>`, `<address>` (adres). Başlık hiyerarşisi: tek `<h1>` (hero), diğer bölümler `<h2>`.
- Hero H1: "Dayco Tekstil" (görünür metin); logo `alt="Dayco Tekstil"`, footer'daki logo da aynı.
- Alt metin önerileri:
  - `dayco_3`: "Siyah, bej ve beyaz iç giyim ürünleri ve pamuk dalı"
  - `dayco_1`: "Kırık beyaz iki adet erkek boxer"
  - `dayco_2`: "Lacivert pamuklu kumaş ve koyu lacivert lastikli bel bandı yakın çekim"
  - `dayco_4`: "Açık gri, koyu gri ve vizon renkli üç iç giyim ürünü"
  - `dayco_5`: "Dikiş makinelerinin bulunduğu üretim atölyesi"
  - `dayco_6`: "Kumaş ve ürün yığınlarının bulunduğu kesim ve depolama alanı"
  - `dayco_7`: "Dayco Tekstil yönetim ofisi"
- Skip link, görünür odak halkası, klavye ile tüm menü/linklere erişim; mobil menü butonunda `aria-expanded` güncellenir, `Esc` kapatır, odak yönetimi (açılınca ilk link, kapanınca butona geri).
- Renk tek başına bilgi taşımaz; kontrast bölüm 2'deki gibi AA+.
- Metin 200% zoom'da taşmadan akmalı; `rem` bazlı boyutlar (kök 16px), `px` sadece kenarlık/ince çizgilerde.
- Dekoratif öğeler (accent çizgisi, ok) `aria-hidden="true"`.
- `mailto` link metni gerçek e-posta adresidir (ekran okuyucu için açık).

---

## 10. Uygulama Kontrol Listesi (kodlayıcı için)

**Hazırlık**
- [ ] `assets/dayco_tekstil_logo.jpeg` beyaz kenarlarını kırp, `assets/dayco_tekstil_logo_crop.jpeg` üret (oran ≈ 3.8:1); orijinali silme.
- [ ] Dosyalar: `index.html`, `styles.css`, `main.js` (proje kökünde), görseller `assets/` içinde, göreli yollarla.
- [ ] Google Fonts: Cormorant Garamond (500, 600, 500 italic) + Inter (400, 500, 600), `latin-ext` dahil, `display=swap`.
- [ ] `<html lang="tr">`, meta etiketleri, favicon (opsiyonel).

**Tasarım sistemi**
- [ ] Bölüm 2'deki CSS değişkenleri `:root`'ta tanımlı; kodda sabit hex yok (hover `#0F3E6B` hariç token yapılabilir).
- [ ] Tipografi ölçeği `clamp()` ile; paragraf `max-width: 62ch`; başlıklarda `text-wrap: balance`.
- [ ] Container 1200px, kenar padding 20/32/40px; bölüm padding `clamp(72px, 10vw, 144px)`.
- [ ] Breakpoint'ler: 600 / 900 / 1200 (mobile-first).

**Bölümler (sıra: Header → Hero → Hakkımızda → Galeri → İletişim → Footer)**
- [ ] Header sticky, logo solda, nav sağda (≥900); mobilde hamburger + açılır panel; skip link var.
- [ ] Hero: eyebrow `İÇ GİYİM ÜRETİMİ`, H1 `Dayco Tekstil`, lead `İç giyim üretiminde güvenilir ortağınız`, buton `İletişime Geçin`, link `Galeriyi Gör`; görsel `dayco_3.jpeg` (4:5, cover, `fetchpriority="high"`).
- [ ] Hakkımızda: `--color-surface` zemin; başlık "Gücümüz Üretimimiz, Kalitemiz İmzamız." Cormorant italic, büyük, `--color-primary`; 3 paragraf BİREBİR; kapanış "Dayco Tekstil – Kaliteyle Üretiyor, Güvenle Büyüyoruz." (tire karakteri "–" en dash korunur).
- [ ] Galeri: başlık `Ürünlerimiz ve Üretim Alanımız`; `dayco_1/2/4` 4:5, `dayco_5/6/7` 4:3 (`object-fit: cover`); 3 kolon / 2 kolon (tablet, hepsi 4:3) / 1 kolon; lazy-load; hover zoom (yalnız `hover:hover`).
- [ ] İletişim: adres `Nuripaşa mah. 22/6 sok. no:8-10A Zeytinburnu/İstanbul` (`<address>`), e-posta `berkan@daycotekstil.com` (`mailto:`); form/harita/telefon YOK.
- [ ] Footer: logo, 3 nav linki, `© [yıl] Dayco Tekstil. Tüm hakları saklıdır.`

**Etkileşim & erişilebilirlik**
- [ ] Tüm `a`/`button` için `:focus-visible` halkası; hover/active durumları bölüm 6'ya uygun.
- [ ] Scroll reveal (IntersectionObserver, bir kez) + `prefers-reduced-motion` ile devre dışı; JS yokken içerik görünür.
- [ ] `scroll-margin-top: 88px` ve (reduced-motion yoksa) smooth scroll; aktif nav bağlantısı vurgusu.
- [ ] Mobil menü: `aria-expanded`, `Esc` ile kapanma, linke tıklayınca kapanma.
- [ ] Tüm görsellerde Türkçe `alt`, `width`/`height`; dekoratif öğelerde `aria-hidden`.
- [ ] Başlık hiyerarşisi: tek H1, bölümler H2.

**Doğrulama**
- [ ] 360px, 768px, 1024px, 1440px genişliklerde yatay kaydırma yok, metin taşması yok.
- [ ] Türkçe karakterler (ğ ü ş ı İ ö ç) doğru render ediliyor (özellikle "İLETİŞİM", "İMZAMIZ", "GALERİ", "İÇ GİYİM").
- [ ] Kontrast AA (özellikle `--color-text-muted` ve `--color-primary` üzerinde `--color-surface`).
- [ ] Klavye ile tam gezinti, ekran okuyucu için etiketler doğru.
- [ ] İçerikte spec dışı metin/rakam/iddia yok.
