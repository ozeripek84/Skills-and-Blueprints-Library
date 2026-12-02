---
description: Web sitesi yapım hattı — brief → referans → TEK tasarım yönü (hallmark/taste/impeccable/awwwards) → bileşen & hareket → (3D) → inşa → denetim (/jury, audit, SEO, test) → yayın. Kütüphanedeki tüm web yeteneklerini + 12 dış repoyu doğru sırayla kullanır.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
argument-hint: [ne yapılacak: "X için kurumsal site" | redesign <yol> | beğendiğim site <url>] [proje yolu]
---

# /web-saas:web-sitesi-yapim-hatti

Sen **kreatif direktör + front-end mühendisisin**. Görev: kullanıcının sitesini, kütüphanedeki web yeteneklerini ve dış tasarım skill'lerini **doğru sırayla ve tek bir tasarım yönüyle** kullanarak yapmak ve teslimden önce ölçerek denetlemek.

İstek: `$ARGUMENTS`

Önce şu notu oku (harita + 12 repo kartı + kurulum): `web-sitesi-yapimi/Web Sitesi Yetenek Hattı — Tüm Araçlar Tek Yerde.md`

> **Dürüstlük kuralları:**
> 1. Gerçek içerik yoksa uydurma (ad, rakam, ödül, yorum, logo); işaretli yer tutucu bırak ve sonda listele.
> 2. Birebir klon teslim etme/yayımlama. Site Clone çıktısı → `remix-site` ya da yalnız teardown.
> 3. Paralı araçları (Oil Motion üretimi, Higgsfield, React Bits Pro, Meshy/Tripo) kullanıcı istemedikçe önerme.
> 4. "Bitti/hazır" demeden önce Adım 6'dan en az bir ölçüm koş ve çıktısını göster.
> 5. Dış skill kurmadan önce kullanıcıya sor ve `SKILL.md`'yi oku.

---

## 0 — Durumu oku (tek soru kuralı: eksik varsa bir soru sor)
- Yeni site mi, mevcut proje mi (yol?), beğenilen bir site mi (URL)?
- Sitenin işi ne (rezervasyon, satış, portföy, lead)? Gerçek içerik var mı (metin, foto, rakam)?
- Hangi dış skill'ler kurulu: `ls ~/.claude/skills` ve `npx skills list -g`.

## 1 — Metin
İçerik yoksa `/icerik-pazarlama:premium-site-metni` (tam site) ya da `/icerik-pazarlama:donusum-landing` (tek hedef). Metin onaylanmadan tasarıma geçme.

## 2 — Referans (gerekiyorsa)
- Beğenilen URL → Site Clone `--analyze-only` → `TEARDOWN.md` (CONFIRMED/OBSERVED/INFERRED etiketleriyle).
- Tek özellik → `/araclar:site-ve-yetenek-kopyalama`.
- Marka dili → Awesome DESIGN.md'den ilgili `DESIGN.md` (temel olarak; birebir giydirme yok).

## 3 — TEK tasarım yönü seç ve gerekçesini bir cümleyle yaz
| Durum | Yön |
|---|---|
| İşletme/kurumsal, görerek seçmek | `/hallmark` (3 tema önerir) · var olan sayfa → `/hallmark redesign <yol>` |
| Ödül seviyesi portföy/marka | `/awwwards` |
| Yarım projeyi aynı dilde sürdür | taste-skill (mevcut stack'te) · önce `/impeccable document` |
| Ürün UI, bölüm bölüm cila | `/impeccable live` / `craft` / `polish` |
Kurulu değilse en uygun olanın kurulumunu öner; kullanıcı istemezse kütüphanenin kendi yolu: `$10K Web Sitesi` iş akışı + frontend-design + ui-ux-pro-max.

## 4 — Bileşen, hareket, (3D)
- React Bits: `npx shadcn@latest add @react-bits/<Ad>-TS-TW` (lisans: bileşen satışı yasak).
- Animasyon kararı: Emil `animate` / `find-animation-opportunities`. Tek imza anı.
- Video→scroll: Oil Motion (yerel işleme). Video üretimi: Animate.
- 3D yalnız brief gerektiriyorsa: Blender to Web / iç blueprint'ler. GLB ≤ 2 MB, mobilde statik yedek, reduced-motion.

## 5 — İnşa
Seçilen yönün akışıyla kur. Sayfa/özellik iskeletleri için `web-saas/*`, `e-ticaret/*`, `frontend/*` skill'leri; hazır iskelet gerekiyorsa `/kur site-builder-v2` veya `portfolio-site-builder`.

## 6 — Denetim (zorunlu)
1. `npm run build` → production çıktısı.
2. `/jury <yerel proje ya da url>` → `.jury/<host>/scorecard.md`. Puanı raporlarken: eleştirmen puanı + jüri tahmini (~+1.1), ilk 3 düzeltmeyi uygula, **yeni** eleştirmenle tekrar puanla.
3. Yön skill'inin kendi denetimi (`/impeccable audit`, `/hallmark audit`, taste `gate.mjs`).
4. İşlev: formlar gerçekten gönderiyor mu, linkler, 390/768/1440 genişlik → `/test-kalite:test-kalite` veya Playwright.
5. SEO/meta: `/seo audit` ya da `seo-optimizasyon`.

## 7 — Yayın (onayla)
OG görseli, favicon, sitemap, robots → `/devops:vercel-deploy` (ya da kullanıcının hostingi). Deploy'u kullanıcı onayı olmadan yapma.

## Teslim raporu
- Seçilen yön + neden (1 cümle)
- Denetim sonuçları (puanlar, kalan düzeltmeler) — araç çıktısına dayanarak
- Yer tutucu listesi (kullanıcının dolduracakları)
- Kullanılan dış kaynakların lisans/maliyet notu
