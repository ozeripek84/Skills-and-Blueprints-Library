---
tags: [web-sitesi, tasarim, hub, yetenek-hatti]
guncelleme: 2026-12-02
kaynak: YouTube "12 GitHub repos" videosu (3oP6NYZZK5w, transkript) + 12 reponun README/LICENSE/sürüm notları (GitHub API, 2026-12-02)
---

# 🧭 Web Sitesi Yetenek Hattı — Tüm Araçlar Tek Yerde (ANA)

> [[Web Sitesi Yapımı — MOC|🌐 Web MOC]] · [[00 HOME|🏠 Ana sayfa]]
> Bir web sitesi yapacaksan **giriş noktası bu not.** Kütüphanedeki her web yeteneği (TR skill'ler, blueprint'ler, rehberler, vendor tasarım skill'leri) ve dışarıdaki 12 GitHub reposu, sitenin yapım sırasına göre **tek hatta** dizildi. Her aşamada "ne zaman hangisi" ve dürüst sınırları yazılı.
> Claude için: site/landing/portföy işi geldiğinde bu hattı izle → [[skill-kutuphanesi/web-saas/web-sitesi-yapim-hatti|⚙️ skill]] · [[project mdleri/web-saas/web-sitesi-yapim-hatti|▶️ /web-saas:web-sitesi-yapim-hatti]]

---

## Hat bir bakışta

```
0 BRIEF & METİN → 1 REFERANS → 2 TASARIM YÖNÜ (tek!) → 3 BİLEŞEN & HAREKET → 4 3D (ops.) → 5 İNŞA → 6 DENETİM → 7 YAYIN
 premium-site-     site-clone     hallmark | taste |      react-bits · emil     blender-to-web   blueprint'ler   /jury · audit    vercel-deploy
 metni             DESIGN.md      impeccable |            oil-motion · animate  anymachine       TR skill'ler    SEO · test       og-image
                   Stitch         /awwwards                                     blueprint(ev)    no-code         break-ui
```

Kural 1: **Metin tasarımdan önce gelir.** Kural 2: **Aşama 2'de tek ana yön seç** (aşağıda neden). Kural 3: **"Bitti" demeden önce Aşama 6'dan en az biri koşar.**

---

## 0 — Brief & metin (site ne diyecek?)
- [[skill-kutuphanesi/icerik-pazarlama/premium-site-metni|premium-site-metni]] — marka sitesi metni bölüm bölüm → build prompt'u. Tam site için varsayılan.
- [[skill-kutuphanesi/icerik-pazarlama/donusum-landing|donusum-landing]] — tek hedefli lead-capture landing.
- Not: `/awwwards` (Aşama 2) kendi brief'ini çıkarır ama gerçek içerik yoksa **işaretli yer tutucu** bırakır. Gerçek isim, iş, yer ve 2-3 gerçek proje vermek sonucu en çok iyileştiren girdi.

## 1 — Referans & ilham (neye benzesin, nasıl yapılmış?)
| İhtiyaç | Araç |
|---|---|
| "Şu sitenin teknik olarak nasıl yapıldığını anlat" | **Site Clone** `--analyze-only` → kanıt etiketli `TEARDOWN.md` (aşağıda #4) |
| "Şu sitenin **bir özelliğini** kendi projeme al" | [[skill-kutuphanesi/araclar/site-ve-yetenek-kopyalama|site-ve-yetenek-kopyalama]] (davranışı kopyala, ifadeyi değil) |
| "Bir markanın tasarım dilini (renk/font/buton) bilmek istiyorum" | **Awesome DESIGN.md** (#5) |
| Görsel tasarla → koda taşı (ücretsiz) | [[Stitch Metodu — Google Stitch + Claude Code (MCP) (referans)]] (aynı DESIGN.md formatı) |
| Hazır tema görerek seçmek | **Hallmark** tema galerisi (#3) · usehallmark.com |
| Ödüllü dinamik site yöntemi | [[Yıldız Dikme — Web Tasarım Prompt Yöntemi]] |

## 2 — Tasarım yönü (TEK ana yön seç)
Hallmark, taste, impeccable ve /awwwards **aynı işi farklı kurallarla** yapar: hepsi "AI slop" izlerini yasaklar, hepsi kendi linter/kapısını koşar, kuralları kısmen çelişir (ör. taste gradient'i kapıdan geçirmez; /awwwards konsept isterse izin verir). İkisini birden "ana yön" yapmak çelişen talimat demek. **Birini seç, diğerlerini en fazla denetçi olarak kullan.**

| Durum | Ana yön | Neden |
|---|---|---|
| Kurumsal/işletme sitesi, müşteri "görerek seçmek" istiyor | **Hallmark** (#3) | 50 tema görseliyle; rezervasyon sayfası rezerve eder, dükkan satar (iş-odaklı anatomi) |
| Ödül seviyesinde portföy/marka sitesi, tek satır brief | **/awwwards** (#12) | konsept → DESIGN.md → GSAP/Lenis/OGL → 8/10'a kadar tarayıcıda QA döngüsü |
| Yarım kalmış bir projeyi aynı dilde sürdürmek | **taste-skill** (#2) mevcut stack'te · ya da `/impeccable document` ile önce DESIGN.md çıkar | ikisi de projenin mevcut bileşen ve token'larını okur |
| Ürün arayüzü / sürekli cila / "şu bölümü düzelt" | **impeccable** (#1) | `live` modu: sayfada elementi seç → varyant → karşılaştır → kabul |
| Hızlı stil/palet/font kararı | [[ui-ux-pro-max-skill/README|ui-ux-pro-max]] + frontend-design (built-in) | veri tabanı gibi; tek başına "yön" değil, karar desteği |

## 3 — Bileşen & hareket
- **React Bits** (#6) — 215+ hazır animasyonlu React bileşeni/arka plan. Kod yazdırmadan kopyala-yapıştır; shadcn MCP ile ajan da ekleyebilir.
- [[emilkowalski-skill/README|Emil Kowalski skill'leri]] — animasyon kararları (`animate`, `review-animations`, `break-ui`, `mobile-native`). Uzman denetçi olarak her yönle uyumlu.
- **Oil Motion** (#7) — videoyu/görseli scroll/fare/sürükleme ile kontrol edilen animasyona çevirir (ürün patlatma, kamera geçişi).
- **Animate** (#8) — canvas'ta kodla anlatı videosu → MP4. Site içi tanıtım videosu, launch reel.
- TR iç skill: [[skill-kutuphanesi/frontend/animasyon|frontend/animasyon]] · [[skill-kutuphanesi/frontend/component-library|component-library]] · [[skill-kutuphanesi/frontend/skeleton-loading|skeleton-loading]] · [[skill-kutuphanesi/frontend/dark-mode|dark-mode]].

## 4 — 3D (opsiyonel; çoğu siteye gerekmez)
- **Blender to Web** (#10) — Blender modeli → GLB → Three.js etkileşimli hero (sürükle-döndür, tıkla-aç, scroll hikâyesi).
- **AnyMachine** (#9) — referans görselden Blender'da çalışan mekanik rig (menteşe, bacak, hidrolik). Deneysel.
- **Blueprint** (#11) — kâğıt kat planı/eskiz → Blender'da 3D ev + kendini inşa eden film. İnşaat/emlak nişi.
- İç blueprint'ler: [[blueprints/3d-camera-landing-page/CLAUDE|3d-camera-landing-page]] (R3F, scroll'da dönen model) · [[blueprints/threejs-fluid-portfolio/CLAUDE|threejs-fluid-portfolio]] · [[blueprints/scroll-narrative-site/CLAUDE|scroll-narrative-site]].
- Yıldız Dikme kuralı geçerli: GLB ≤ 2 MB, mobilde hafif/statik yedek, performans %90+.

## 5 — İnşa
| Yol | Ne zaman |
|---|---|
| [[$10K Web Sitesi — Claude Code Tasarım İş Akışı]] | Claude Code'da premium klasik site (varsayılan iş akışı) |
| [[skill-kutuphanesi/web-saas/landing-page|web-saas/landing-page]] · [[skill-kutuphanesi/web-saas/pricing-page|pricing-page]] · [[skill-kutuphanesi/web-saas/cms-builder|cms-builder]] · [[skill-kutuphanesi/web-saas/membership-site|membership-site]] | Belirli sayfa/özellik iskeleti |
| [[blueprints/site-builder-v2/CLAUDE|site-builder-v2]] · [[blueprints/portfolio-site-builder/CLAUDE|portfolio-site-builder]] | Hazır iskelet (`/kur`) |
| [[skill-kutuphanesi/e-ticaret/urun-katalogu|e-ticaret/*]] (katalog, sepet, iyzico, Stripe) | Satış yapan site |
| [[skill-kutuphanesi/frontend/i18n|i18n]] · [[skill-kutuphanesi/frontend/form-validasyon|form-validasyon]] · [[skill-kutuphanesi/icerik-pazarlama/blog-sistemi|blog-sistemi]] | Çok dil, form, blog |
| [[Lovable — AI Full-Stack Site-App Üretici (referans)|Lovable]] · [[Hostinger Horizons — No-Code İşlevsel MVP (referans)|Hostinger Horizons]] · [[Brila — Google Maps'ten Yerel İşletme Sitesi (referans)|Brila]] | Kod yazmadan |
| [[Claude Design — Tasarım Çıkar, Claude Code'da Optimize Et (referans)|Claude Design]] | Tasarımı orada çıkar, burada optimize et |

## 6 — Denetim (bitti demeden önce)
| Ne ölçülüyor | Araç |
|---|---|
| Awwwards jürisi gibi puan + kazandıracağı puana göre sıralı düzeltme listesi | **/jury** (#12) |
| Tasarım anti-pattern'leri (61+ deterministik detektör) | `/impeccable audit` · `npx impeccable detect <url>` |
| AI-slop izleri 8 genişlikte, işlev kaybı kontrolü (redesign) | `/hallmark audit <yol>` · `sloplint --render` |
| SEO, schema, Core Web Vitals, AI arama (GEO) | [[Claude SEO — 25 Skill + 18 Ajanlı SEO Denetimi (referans)|Claude SEO]] (`/seo audit`) · [[skill-kutuphanesi/icerik-pazarlama/seo-optimizasyon|seo-optimizasyon]] |
| İşlev: formlar gerçekten gidiyor mu, linkler, e2e, a11y | [[skill-kutuphanesi/test-kalite/test-kalite|test-kalite]] · [[Playwright Tarayıcı Otomasyonu (Claude Code) — referans|Playwright]] · gstack `/qa` |
| En kötü veriyle kırma (uzun isim, boş liste, emoji) | Emil `break-ui` |

## 7 — Yayın
[[skill-kutuphanesi/devops/vercel-deploy|vercel-deploy]] · [[skill-kutuphanesi/icerik-pazarlama/og-image-generator|og-image-generator]] · sitemap/robots (`/awwwards` kendi `ship` adımında yapar; deploy'u onaysız yapmaz) · Hostinger zip tuzağı → [[$10K Web Sitesi — Claude Code Tasarım İş Akışı|$10K notu]].

---

## 📦 12 repo — kart kart (2026-12-02 itibarıyla doğrulandı)

| # | Repo | Hattaki yeri | ★ | Lisans | Ücretsiz mi? |
|---|---|---|---|---|---|
| 1 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 2 yön · 6 denetim | 120K | Apache-2.0 | ✅ |
| 2 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 2 yön | 124K | MIT | ✅ |
| 3 | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | 2 yön · 6 denetim | 65K | MIT | ✅ |
| 4 | [cth9191/site-clone](https://github.com/cth9191/site-clone) | 1 referans | 247 | MIT | ✅ (remix'te görsel üretimi opsiyonel/paralı) |
| 5 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 1 referans | 130K | MIT (içerik: markaların görünümü) | ✅ repo · getdesign.md "pro/istek" paralı |
| 6 | [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) | 3 bileşen | 53K | MIT + **Commons Clause** | ✅ (Pro paralı, gerekmez) |
| 7 | [oil-oil/oil-motion](https://github.com/oil-oil/oil-motion) | 3 hareket | 3K | MIT | ⚠️ yerel işleme bedava, **AI üretimi paralı** |
| 8 | [cth9191/animate](https://github.com/cth9191/animate) | 3 video | 2.7K | MIT | ✅ (ElevenLabs seslendirme opsiyonel) |
| 9 | [apekshik/anymachine](https://github.com/apekshik/anymachine) | 4 3D | 1.4K | MIT | ✅ referans yolu · mesh üretimi (Meshy/Tripo) paralı |
| 10 | [cth9191/blender-to-web](https://github.com/cth9191/blender-to-web) | 4 3D | 205 | MIT | ✅ |
| 11 | [Nyxera0x/blueprint](https://github.com/Nyxera0x/blueprint) | 4 3D | 332 | MIT (malzemeler CC0) | ✅ |
| 12 | [juliobsz/skills](https://github.com/juliobsz/skills) (`/awwwards` + `/jury`) | 2 yön · 6 denetim | 1.7K | MIT | ✅ |

### 1 · Impeccable — "bölümü seç, ajan düzeltsin, önce/sonra karşılaştır"
Videonun anlattığı özellik gerçek: `/impeccable live` sayfada elementi seçtirir, 3'e kadar varyant üretir, beğendiğini kabul edersin. Ayrıca 24 alt komut (`craft`, `critique`, `audit`, `polish`, `document`…) ve deterministik detektör.
- **Kur:** `npx impeccable install` → `/impeccable init` (kurucu Node ≥ 22.18).
- ⚠️ Varsayılan kurulum UI düzenlemelerinde koşan bir **hook** ekler (onaydan bağımsız çalışır; istemezsen `--no-hooks`).
- 🔄 Vault kopyası 4.6.0; güncel **4.13.0** (2026-12-01; critique artık önceki koşuyu hatırlıyor). Kur komutu zaten en yeniyi çeker. Detay: [[Dış Kütüphaneler MOC]].

### 2 · Taste Skill — "yarım projenin dilini okuyup devam eder"
Mevcut React/Next/Vue/Svelte/Astro projesinde kendi bileşen ve stack'iyle çalışır, iddia makul. **v2.5.1** (2026-11-07): artık **tek skill** (`design-taste-frontend`); eski alt-skill'ler (minimalist, brutalist, redesign…) ayrı repolara taşındı. Yeni: `gate.mjs` bitiş kapısı (Claude Code'da Stop hook), sektöre göre palet, lisanslı stok yerine Wikimedia fotoğrafları, metin katmanı.
- **Kur:** `npx skills add https://github.com/Leonxlnx/taste-skill` · Node 22+ ve Chrome/Edge/Chromium.
- ⚠️ v2.0'ın kendi kör testinde jüri puanı skill'siz Claude'la aynıydı (7.7 vs 7.8). Değeri "daha güzel"den çok **ölçülebilir slop izlerini temizlemek** ve lisanslı görsel bulmak.
- ⚠️ Stop hook'u: build `GATE: PASS` olmadan bitmiş sayılmaz (en fazla 3 tur; `gate.mjs --done` ile kullanıcı bitirebilir).

### 3 · Hallmark — "50 hazır tema, kendi font ve renginle uyarlarsın" *(Together AI)*
Doğru. Tema bir **malzeme** (kâğıt, tip, renk, doku), plan değil: aynı temada iki prompt iki farklı sayfa çıkarır. Akış: proje ön-kontrolü (font/palet/`design.md` okunur, gerçek foto/rakam istenir, **hiçbir şey uydurulmaz**) → `theme.mjs deal` 3 tema önerir → hero tek başına kurulup soğuk incelenir → `sloplint --render` 8 genişlikte → taze-bağlamlı alt-ajan son sözü söyler. `custom` dersen tema yok, yalnız kurallar.
- `/hallmark redesign <yol>` mevcut sayfayı **içerik ve kablolamayı koruyarak** yeniden kurar; `sloplint --kept` bir link/alan/handler kaybolursa başarısız sayar. `/hallmark audit <yol>` yalnız raporlar.
- **Kur:** `npx skills add nutlope/hallmark -g --agent claude-code` · Node 18+; tarayıcı kontrolleri için `npm i -g puppeteer-core` + Chrome.
- ✅ 755 açık lisanslı Wikimedia fotoğrafı, sayfada kredilendirilir; Unsplash/Pexels kullanmaz (AI seçimini yasaklıyorlar).
- ⚠️ Taste'teki gibi yayımlanmış kör test sonucu yok (eval düzeneği var, rapor yok). Kalite iddiası doğrulanmadı.

### 4 · Site Clone — "sevdiğin sitenin teknik olarak nasıl yapıldığını çözer"
Doğru ve videonun söylediğinden fazlası: canlı sayfada probe'larla GSAP/ScrollTrigger parametrelerini, token'ları, canvas/WebGL yüzeylerini ölçer; her iddiayı **CONFIRMED / OBSERVED / INFERRED** diye etiketleyen `TEARDOWN.md` yazar. Tam modda neredeyse piksel-birebir yeniden inşa + Playwright piksel-diff yapar; sonra `/remix-site` ile marka/metin/görsel değiştirip 3 yön sunar.
- **Kur:** `git clone https://github.com/cth9191/site-clone.git && cp -r site-clone/skills/* ~/.claude/skills/` · tarayıcı aracı (Playwright), Node 18+.
- ⛔ **Kütüphane çizgisi:** piksel-birebir klonu **yayımlama/teslim etme.** Kullanım: `--analyze-only` (öğrenme) ya da klon → zorunlu `remix-site` (repo'nun kendi kuralı da: logo, metin, insan fotoğrafı, lisanslı font sahibine ait). Bot duvarı/login arkası sayfada çalışmaz. Davranış kopyalama çerçevesi → [[skill-kutuphanesi/araclar/site-ve-yetenek-kopyalama|site-ve-yetenek-kopyalama]].
- Tam koşum 10-45 dk.

### 5 · Awesome DESIGN.md — "markaların tasarım kuralları tek dosyada"
Gerçek: Apple, Linear, Vercel, Notion, Stripe… gibi markalardan çıkarılmış hazır `DESIGN.md` dosyaları (Google Stitch formatı: atmosfer, renk rolleri, tipografi tablosu, bileşen durumları, boşluk, gölge, yap/yapma, responsive, ajan prompt rehberi). Proje köküne koy, ajana "bunu kullan" de.
- Videodaki "yalnız bir fontu ya da buton rengini alırsın" kısmen doğru: dosya **bütün** tasarım sistemi; parçasını elle sen seçersin.
- ⚠️ Bir müşteri sitesini Apple'a benzetmek marka/ticari görünüm (trade dress) riski. **Öğrenme ve temel** olarak kullan, birebir giydirme.
- Bizdeki karşılığı: [[Stitch Metodu — Google Stitch + Claude Code (MCP) (referans)|Stitch metodu]] aynı formatı üretir; impeccable `document` kendi projenin DESIGN.md'sini çıkarır.

### 6 · React Bits — "animasyonlu React bileşenleri, arka planlar"
215+ ücretsiz bileşen (33 metin animasyonu, 38 animasyon, 48 bileşen, 34 mikro, 63 arka plan), JS/TS × CSS/Tailwind. Videodaki "AI'a bile gerek yok, kopyala-yapıştır" doğru.
- **Kur:** `npx shadcn@latest add @react-bits/SplitText-TS-TW` · ajan için `components.json`'a registry + `npx shadcn@latest mcp init --client claude`.
- ⚠️ **Lisans: MIT + Commons Clause.** Müşteri sitesinde ticari kullanım serbest; **bileşenlerin kendisini satmak/yeniden dağıtmak (şablon paketi, bileşen kiti) yasak.**
- ⚠️ "Her yere efekt" tuzağı: /awwwards'ın kuralı burada da geçerli — bir imza anı, gerisi sakin.

### 7 · Oil Motion — "video/görseli scroll, sürükleme, hareketle canlandırır"
Doğru. Anahtar kareleri önce onaylatır → aradaki hareketi AI videoyla üretir → kareleri temizler/sıkıştırır → scroll/fare/dokunma/cihaz eğimine bağlar. Reduced-motion ve yükleme hatasında statik yedek.
- **Kur:** `npx skills add oil-oil/oil-motion` · Python 3.10+ ve FFmpeg.
- ⚠️ **Ücret:** elindeki videoyu/kareleri işlemek bedava; **yeni kare/video üretimi ZenMux API'si üzerinden paralı** (her üretim ücretli; önce pilot). Anahtar macOS anahtar zincirine yazılır.
- ⚠️ README ağırlıklı Çince (`README.en.md` var). CSS/JS/Lottie ile yapılabilecek arayüz geçişleri için **kullanma**; yalnız öznenin kendisi değişiyorsa (ürün patlatma, karakter dönüşü).
- Ücretsiz alternatif zincir: Animate (#8) ile MP4 üret → Oil Motion'ın yerel işleme kısmıyla scroll'a bağla (videonun önerdiği kombinasyon).

### 8 · Animate — "hareketli videoyu kodda planlar, MP4 verir"
Doğru. Tek `<canvas>`, deterministik, 7 hazır stil (kesik kâğıt, mürekkep tarama, riso, eskiz, math/manim, piksel, izometrik) ya da referansından yeni stil. Onay kapıları: hikâye → görünüm → storyboard → inşa. Senin müziğini beat'lere göre keser; sitenin gerçek ekranlarını yakalayıp sahnede kullanır; 9:16, 1:1, 4:5, 16:9.
- **Kur:** `/plugin marketplace add cth9191/animate` → `/plugin install animate@animate` · Node 18+, Playwright+Chromium, ffmpeg.
- Siteyle ilişkisi dolaylı: launch videosu, hero videosu, ürün tanıtımı. Video üretimi için kütüphanedeki diğer hat → [[Higgsfield MCP-CLI — Görsel-Video Üretimi (referans)|Higgsfield]] (paralı).

### 9 · AnyMachine — "referans görselden Blender'da çalışan mekanizma"
Doğru ama **deneysel** (repo kendisi "experiments, henüz bitmiş bir uç yok" diyor). Örnek: 160 parçalı, her eklemde çalışan hidroliği olan 30 m'lik yürüyen makine, tek Python betiğiyle. Ajan: Claude Fable 5.2 + Claude Code.
- Gereken: Blender 5.2. Mesh-üretme yolu Meshy/Tripo (paralı); referans yolu bedava.
- Web sitesiyle bağı: modeli GLB'ye aktarıp Blender to Web (#10) ile tarayıcıya taşımak. Çoğu müşteri sitesi için gereksiz; 3D ürün/oyun/sanat portföyü nişi.

### 10 · Blender to Web — "Blender modelini Three.js ile siteye getirir"
Doğru. İş akışı + çalışan referans proje (APERTURE): mockup → Blender'da Python ile model → GLB → Three.js etkileşim (sürükle-döndür, tıkla-aç, ışık dalgası, scroll hikâyesi) → cila/test. Mobil ve reduced-motion'da statik görsel.
- Örneği çalıştır: `git clone … && node assets/reference-project/outputs/infinity-site/server.cjs` → `127.0.0.1:4175` (bağımlılık yok).
- ⚠️ **Codex skill'i olarak paketlenmiş** (`python scripts/install_skill.py` → `~/.codex/skills`). Format `SKILL.md`, Claude Code'a `~/.claude/skills/blender-to-web` olarak elle kopyalanabilir; **Claude Code'da denenmedi.**
- ⚠️ Repo kendisi söylüyor: tek tık dönüştürücü değil, Blender fiziği tarayıcıya kendiliğinden geçmez; orijinal iş birden çok deneme ve revizyonla çıktı.

### 11 · Blueprint — "kâğıttaki kat planından Blender'da 3D ev"
Doğru. Eskiz/kat planı/3 referans → metre cinsinden oda/duvar/açıklık → her tahta ayrı obje olan tek Blender betiği → referansla yan yana karşılaştırıp düzeltme → evin kendini inşa ettiği, içinde yüründüğü ses efektli film.
- **Kur:** `npx skills add Nyxera0x/blueprint -g -a claude-code` · Blender 4.2+, Python (pillow, opencv, numpy), ffmpeg; 8 GB ekran kartına sığacak şekilde ayarlı.
- Nişi: inşaat, mimarlık, emlak sitelerine **içerik** (film/görsel) üretmek. Örnek evler Japon geleneksel mimarisi; başka stil = yeni betik işi. Repo 2026-11-24'te açıldı, çok yeni.

### 12 · Awwwards + Jury — "sitenizi Awwwards jürisi gibi puanlar"
Repo **iki** skill içerir; video yalnız `/jury`'yi gösterdi:
- **`/awwwards`** — tek satırdan ödül seviyesinde site kurar: brief → 3 konsept (puanlanır) → DESIGN.md + "jeneriklik testi" → Next.js/Astro + GSAP + Lenis + OGL → tarayıcıda QA döngüsü (masaüstü, telefon, reduced motion, axe, LCP/CLS) her kategori 8/10 olana kadar → OG/favicon/sitemap → **onayla** deploy. Kuralları: tek fikir, tek imza anı; sahte ödül/logo/metrik yok; lorem ipsum yok.
- **`/jury`** — herhangi bir siteyi (seninki, rakibin, iki site karşılaştırma) puanlar. Kodu ve sunumunu hiç görmeyen taze bir eleştirmen Design/Usability/Creativity/Content + 6 geliştirici alanını puanlar; her sayı bir ekran görüntüsüne ya da ölçüme dayanır; düzeltmeler kazandıracağı puana göre sıralı. Çıktı: `.jury/<host>/scorecard.md`. Yerel projede **production build**'i puanlar.
- **Kur:** `npx skills add juliobsz/skills -g -a claude-code` (tek skill: `--skill jury`) · Node 22.20+ (CLI), Playwright; telemetriyi kapatmak için `DISABLE_TELEMETRY=1`.
- ⚠️ **Kalibrasyon (videoda yok, önemli):** eleştirmen iki gerçek Ekim 2026 "Site of the Day" kazananına kör uygulandığında 6.15 ve 6.10 verdi; gerçek jüri 7.28 ve 7.24. Yani **gerçek jüriden ~1.1 puan sert.** Kart iki sayı gösterir: eleştirmen puanı ve jüri tahmini. Videodaki "6.1" eleştirmen puanıdır; jüri tahmini ~7.2 civarı olur. Kalibrasyon yalnız iki kazanan siteye dayanıyor; zayıf sitelerde nasıl tuttuğu ölçülmedi.
- ⚠️ Hareketin "hissini" ve sesi puanlamaz (durağan kare + ölçüm). Awwwards'la bağlantısı yok; ağırlıklar (Design %40, Usability %30, Creativity %20, Content %10) Awwwards'ın kamuya açık kriterleri.
- ⚠️ Tam `/awwwards` koşumu uzun ve token-ağır.

---

## 🎬 Video iddiası vs gerçek (özet)

| Videonun iddiası | Gerçek |
|---|---|
| "Bu 12 repo ile AI slop'tan sonunda kurtulursunuz" | 4'ü (impeccable, taste, hallmark, /awwwards) doğrudan buna yönelik; yapabildikleri **ölçülebilir kötü-tasarım izlerini** silmek. İyi tasarım kararı (konsept, içerik, kitle) yine girdiden gelir. Taste'in kendi kör testi skill'siz Claude'u geçemedi. |
| "Hepsi Claude, Codex, Antigravity ile çalışır" | 10'u `SKILL.md` formatında, çoğu çok-ajanlı kurulum sunuyor. **Blender to Web Codex için paketli** (Claude Code'a elle kopyalanır, denenmedi); React Bits ve Awesome DESIGN.md skill değil, kaynak/kütüphane. |
| "React Bits'i indir kullan, AI'a bile gerek yok" | Doğru; ama lisans Commons Clause: bileşenleri satamazsın. |
| "Oil Motion videoyu scroll'a bağlar" | Doğru; yeni hareket **üretmek paralı API** ister. |
| "6.1 aldım, bitmemiş haliyle iyi" | 6.1 eleştirmen puanı; repo'nun kalibrasyonuna göre gerçek jüri tahmini ~+1.1. |
| "Tasarım ne kadar iyi olsa da %50'yi geçemez" | Yanlış formülasyon: tasarımın **ağırlığı** %40; tek başına puanı taşımaz demek. Asıl ders doğru: kullanılabilirlik + içerik eksikse (404, iletişim sayfası yok) tasarım kurtarmaz. |
| "Site Clone sitenin teknik yapısını anlatır" | Doğru; ayrıca birebir klon yapar — burada kütüphanenin "yayımlama" çizgisi devreye girer. |
| Antigravity "Opus yavaşladı / Antigravity aynı sonucu daha hızlı" | Kişisel gözlem, ölçüm yok. Bu kütüphane Claude Code ile çalışıyor; skill'ler araçtan bağımsız. |

---

## ⚡ Kurulum hızlı listesi (yalnız ihtiyaç olanı kur)

```bash
# Aşama 2 — TEK ana yön seç:
npx impeccable install                                   # → /impeccable init   (Node ≥ 22.18; hook istemezsen --no-hooks)
npx skills add https://github.com/Leonxlnx/taste-skill    # Node 22 + Chrome
npx skills add nutlope/hallmark -g --agent claude-code   # Node 18; + npm i -g puppeteer-core
npx skills add juliobsz/skills -g -a claude-code         # /awwwards + /jury  (yalnız jüri: --skill jury)

# Aşama 1 — referans:
git clone https://github.com/cth9191/site-clone.git && cp -r site-clone/skills/* ~/.claude/skills/
#   DESIGN.md: github.com/VoltAgent/awesome-design-md/tree/main/design-md/<marka>/DESIGN.md → proje köküne

# Aşama 3 — bileşen & hareket:
npx shadcn@latest add @react-bits/<Bileşen>-TS-TW
npx skills add oil-oil/oil-motion                        # Python 3.10 + FFmpeg; üretim paralı
/plugin marketplace add cth9191/animate  →  /plugin install animate@animate

# Aşama 4 — 3D (Blender gerekir):
npx skills add Nyxera0x/blueprint -g -a claude-code
git clone https://github.com/cth9191/blender-to-web.git  # Codex skill; Claude Code'a elle kopyala
git clone https://github.com/apekshik/anymachine.git     # deneysel, betik olarak çalıştır
```

> Skill = ajanın izlediği talimat + makinende çalışan betikler. Kurmadan önce `SKILL.md`'yi oku (#12'nin kendi uyarısı). Aynı skill'i hem `npx skills` hem `/plugin` ile kurma; iki kez görünür.

---

## Bakım
- Bu not 12 repoyu **referans** olarak tutar; vault'a klonlanmadılar (React Bits ~11K dosya, AnyMachine GLB/render dolu). Vendor kopyası olan üçü: impeccable, taste-skill, emilkowalski-skill → [[Dış Kütüphaneler MOC]].
- Yeni bir web aracı/video gelirse: önce bu tabloya bak (anti-duplikasyon), yerini hat aşamasına göre bul, buraya bir satır/kart ekle; yeni not açma.
