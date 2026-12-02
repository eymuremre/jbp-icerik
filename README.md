# Jelly Block Pop uzaktan içerik deposu (`eymuremre/jbp-icerik`)

Bu klasör GitHub'daki **herkese açık** `eymuremre/jbp-icerik` deposunun içeriğidir (dal `main`; Mac'te
`~/Documents/GitHub/jbp-icerik`). Jelly Block Pop (0.7 ve sonrası) her açılışta şu adresi okur:

    https://raw.githubusercontent.com/eymuremre/jbp-icerik/main/icerik.json

Şimdilik yalnız **"Oyunlarımız"** listesi buradan gelir (ana menünün altındaki üçüncü ikon ve açtığı "Diğer oyunlarımız"
sayfası). Yalnız VERİ vardır (kod yok; Apple kuralı 2.5.2). İnternet yoksa, dosya bozuksa ya da ulaşılamazsa oyun hiçbir
şey göstermeden devam eder: son indirdiği listeyi kullanır; hiç liste inmediyse "Oyunlarımız" ikonu görünmez.
Oyun tarafı: `kodlar/icerik_guncelleme.gd`, `kodlar/oyunlarimiz.gd`, `kodlar/oyunlarimiz_sayfasi.gd`.

## Dosya: `icerik.json`

```json
{
 "bicim": 1,
 "icerik_surumu": 1,
 "min_uygulama_build": 0,
 "oyunlarimiz": []
}
```

| Alan | Ne işe yarar |
|---|---|
| `bicim` | Hep `1`. |
| `icerik_surumu` | **Her değişiklikte 1 artır.** Oyun yalnız elindekinden BÜYÜK sürümü alır. Geri almak için eski içeriği daha büyük numarayla yayınla. |
| `min_uygulama_build` | Bu içerik yalnız bu build ve üstündeki uygulamalara gider (0 = herkese). |
| `oyunlarimiz` | "Diğer oyunlarımız" listesi (aşağıda). |

Dosya en çok 4 MB.

## "Oyunlarımız" listesi (`oyunlarimiz`)
Sayfa yatay kaydırılan büyük kartlardan oluşur: üstte oyunun mağaza ekran görüntüsü (ya da oynanış videosu), altında
ikon + ad + "İndir" / "Yakında" + kısa açıklama. Listede gösterilecek öğe yoksa ikon hiç görünmez. Jelly Block Pop'un
kendisi (`kimlik` = `jelly_block_pop`) yazılsa bile listede gösterilmez. Dosyalar bu depodaki `oyunlarimiz/` klasöründedir:
- ikonlar: 256×256 ya da 512×512 PNG, köşeleri yuvarlatılmış uygulama ikonu (en çok 512 KB, en çok 1024 px);
- mağaza ekran görüntüleri: oyunun App Store'daki **ilk** görüntüsü, **540 px genişlikte JPG (~%82 kalite)**, her biri
  hedef ≤250 KB (en çok 512 KB, en çok 2048 px). Kartta varsayılan olarak **kırpılmadan bütün** gösterilir.
- oynanış videoları: `.ogv` (Theora, sessiz), en çok 3 MB.

**Dil.** Oyun telefon dili Türkçe ise **tr**, değilse **en** seçer. `ad`, `aciklama`, `app_store_id`, `durum`, `ikon`,
`gorsel`, `kirp` ve `video` ya düz değerdir (dize / tek dosya kaydı) ya da dil sözlüğüdür: `{"tr": ..., "en": ...}`.
Her alan için önce **oyunun dili**, yoksa `"en"`, o da yoksa `"tr"` seçilir. Hiçbiri yoksa: `ad` / `ikon` / `durum` →
öğe gösterilmez; `aciklama` → boş; `app_store_id` → boş ("Yakında" gibi); `gorsel` / `video` → yok.
**Bir oyunu yalnız bir dilde göstermek için** `durum`'u dil sözlüğü yap ve öteki dile `"gizli"` yaz. Örnek: Bağ-Daş
Türkçe bir kelime oyunu, İngilizce oyunculara gösterilmez → `"durum": {"tr": "yakinda", "en": "gizli"}`
(`en` yazılmazsa `tr` değerine düşülür ve İngilizcede de görünür!).

```json
"oyunlarimiz": [
 {"kimlik": "purrfect_sort", "ad": "Purrfect Sort: Luna's Shop",
  "aciklama": {"tr": "Luna'nın dükkânında rafları düzenle, aynı üç eşyayı eşleştir.",
               "en": "Tidy the shelves in Luna's shop and match three of the same item."},
  "app_store_id": "6834770628", "durum": "yayinda", "sira": 1,
  "ikon": {"dosya": "oyunlarimiz/purrfect_sort.png", "sha256": "...", "boyut": 114585},
  "gorsel": {"tr": {"dosya": "oyunlarimiz/purrfect_sort_tr.jpg", "sha256": "...", "boyut": 123091},
             "en": {"dosya": "oyunlarimiz/purrfect_sort_en.jpg", "sha256": "...", "boyut": 119848}},
  "video": {"dosya": "oyunlarimiz/purrfect_sort.ogv", "sha256": "...", "boyut": 976585}},
 {"kimlik": "bagdas", "ad": {"tr": "Bağ-Daş"}, "aciklama": {"tr": "..."}, "app_store_id": {"tr": "6841696549"},
  "durum": {"tr": "yakinda", "en": "gizli"}, "sira": 4,
  "ikon": {"dosya": "oyunlarimiz/bagdas.png", "sha256": "...", "boyut": 228738}}
]
```

| Alan | Ne işe yarar |
|---|---|
| `kimlik` | Kısa, benzersiz ad (harf, rakam, `_`, `-`; en çok 40). Ölçümde (Firestore `tanitim_olaylari`, `hedef`) bu görünür. Dilsiz. |
| `ad` | Oyunun adı (en çok 40 karakter). Düz ya da dil sözlüğü. |
| `aciklama` | Kısa açıklama, **en çok 80 karakter** (uzunsa öğe gösterilmez). Düz ya da dil sözlüğü. |
| `app_store_id` | App Store sayısal kimliği (yalnız rakam, ör. `"6834770628"`); henüz yoksa `""`. Düz ya da dil sözlüğü. |
| `durum` | `"yayinda"`, `"yakinda"` ya da `"gizli"` (aşağıda). Düz ya da dil sözlüğü. |
| `sira` | Kartların sırası (küçük sayı önce). Dilsiz. |
| `ikon` | `{"dosya": "oyunlarimiz/<ad>.png", "sha256", "boyut"}` ya da dil sözlüğü — dosya bu depoda olmalı; sha256 / boyut tutmazsa öğe gösterilmez. |
| `gorsel` | (İsteğe bağlı) mağaza ekran görüntüsü, aynı biçim. Yoksa / bozuksa kart görselsiz (ikon büyük) gösterilir. |
| `kirp` | (İsteğe bağlı) yoksa ya da `"yok"` → görsel kırpılmadan bütün (varsayılan); `"ust"` / `"orta"` / `"alt"` → görsel alanını doldurur, o hizadan kırpılır. |
| `video` | (İsteğe bağlı) 3-5 sn **sessiz oynanış videosu** `.ogv` (Theora), en çok 3 MB. Kartta görselin yerinde döngüde oynar; yalnız ekrandaki kartınki oynar. Yoksa / bozuksa görsel gösterilir. |

**Durum değerleri**
- `yayinda` → kartta **"İndir" / "Download"**; "İndir"e ya da kartın görseline dokununca
  `https://apps.apple.com/app/id<app_store_id>` açılır (`app_store_id` boşsa "Yakında" gibi davranır).
- `yakinda` → görünür, dokunulamaz, kartta **"Yakında" / "Coming Soon"**.
- `gizli` → hiç görünmez.
- Bozuk öğe (eksik alan, yanlış tip, ikonu inmeyen) tek başına atlanır; diğerleri görünür.

**Yeni oyun eklemek**
1. Oyunun 1024 px uygulama ikonunu 256 ya da 512 px PNG'ye küçült (Claude yapar: köşeler iPhone ikonu gibi
   yuvarlatılır), `oyunlarimiz/<ad>.png` olarak bu depoya koy.
2. Oyunun ilk mağaza ekran görüntüsünü (her dil için) 540 px genişliğe küçültüp JPG (~%82) yap:
   `oyunlarimiz/<ad>_tr.jpg`, `oyunlarimiz/<ad>_en.jpg` (iki dilde aynıysa tek dosya, düz kayıt).
   (İsteğe bağlı) oynanış videosu: `ffmpeg -ss <başlangıç> -i kayit.mp4 -t 4.5 -an -vf "crop=...,scale=540:-2,fps=30" -c:v libtheora -q:v 7 oyunlarimiz/<ad>.ogv`.
3. Her dosyanın `sha256` ve `boyut`unu hesapla: `shasum -a 256 oyunlarimiz/<dosya>` ve `stat -f%z oyunlarimiz/<dosya>`.
4. `oyunlarimiz` listesine yeni öğeyi ekle (`durum`: henüz çıkmadıysa `"yakinda"`), `icerik_surumu`'nu 1 artır.
5. JSON'un geçerli olduğundan emin ol (`python3 -m json.tool icerik.json`).
6. GitHub Desktop ile commit + push (dosyalar ve `icerik.json` birlikte). raw.githubusercontent ~5 dakika önbellekler:
   oyuncular en geç birkaç dakika sonra, **bir sonraki açılışta** alır.

**Yayın günü ("yakinda" → "yayinda")**
1. Oyun App Store'da yayına girdikten sonra öğenin `durum`unu `"yayinda"` yap (dil sözlüğüyse ilgili dilde);
   `app_store_id`'nin doğru olduğundan emin ol (App Store Connect > Uygulama Bilgileri > Apple Kimliği).
2. `icerik_surumu`'nu 1 artır, commit + push.

**Ölçüm (Firestore `tanitim_olaylari`, proje `jelly-block-pop-56fe7`, yerleşim `liste`, tanıtım `oyunlarimiz`)**:
sayfa açılışı bir kez (`tanitim_goster`, hedef `sayfa`); her kart o açılışta ilk kez göründüğünde bir kez
(`tanitim_goster`, hedef = kimlik); dokunuş (`tanitim_dokun`, hedef = kimlik). `bolum` alanında oyuncunun o ana dek
bitirdiği oyun sayısı yazar (JBP'de bölüm yok).
