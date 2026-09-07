# BULGULAR — dış denetim (2026-09-07)

> Çok-repolu bir öğrenme oturumunda bu site, kaynağı olan kod deposuyla
> (`heliumnitrate/eigenvision`) yan yana denetlendi. Siteye dokunulmadı.
>
> **Kusur bulunamadı.** Bu kısa dosya bir doğrulama kaydıdır — bir sonraki
> oturum aynı denetimi tekrarlamasın diye.

## Denetlenenler

| ne | sonuç |
|---|---|
| Yerel varlıklar (5 dosya: 3 logo, `signals.png`, segmentasyon mp4'ü) | **hepsi mevcut**, eksik yok |
| İç bağlantılar (anchor) | sayfada iç anchor bağlantısı **yok** → kırık bağ da yok |
| Sitenin iddiaları ↔ kod deposunun gerçek durumu | **tutarlı** — aşağıya bak |

## İddia ↔ gerçek: tutarlı, hatta muhafazakâr

Site üç bileşeni **Edge · Surface · Motion** diye tanıtıyor, sonra
yalnızca birini gösteriyor: *"first module: segmentation"*,
*"First visible module"*. Sayısal hiçbir iddia yok.

Kod deposunun kendi durumu (`EigenVision/README.md`, "Durum"):

* Modül 1 (segmentation) — çalışır durumda ✓
* Modül 2 (surface analysis) — temel bloklar mevcut
* Modül 3 (motion & scale) — planlama aşamasında

Yani site, **elde olandan fazlasını göstermiyor**; üç bileşenli çerçeveyi
tanıtırken çalışan tek modülü açıkça "ilk görünür modül" diye
işaretliyor. Diğer depolarda rastlanan "site kodun önünde koşuyor"
sorunundan **eser yok**.

## Ne denetlenmedi

Site tarayıcıda açılıp görsel olarak incelenmedi (video oynatma, düzen,
duyarlılık). Dış bağlantılar ağ üzerinden sınanmadı.
