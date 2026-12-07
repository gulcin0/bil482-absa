# Yön Bazlı Duygu Etiketleme Yönergesi (ABSA – Türkçe Ürün Yorumları)

Her yorum için **4 yön** ayrı ayrı etiketlenir. Her yön için tek bir kod verilir.

## Yönler

| Yön | Kapsadığı konular |
|---|---|
| `urun` | Ürünün kalitesi, performansı, işlevi, görünüşü, malzemesi, dayanıklılığı, kokusu/tadı, beklentiyi karşılaması, orijinalliği, ürünün genel olarak tavsiye edilmesi |
| `kargo` | Kargo/teslimat hızı, teslimat süreci, kargo firması, kurye, paketleme/ambalaj, ürünün hasarlı/kırık/ezik gelmesi (taşıma kaynaklı) |
| `fiyat` | Fiyat, ucuzluk/pahalılık, fiyat/performans, "parasını hak ediyor/etmiyor", indirim, kampanya, "uygun fiyat" |
| `satici` | Satıcı/mağaza/platform (Hepsiburada, Amazon vb.) hizmeti, müşteri hizmetleri, iade/değişim süreci, fatura, garanti işlemleri, yanlış/eksik ürün gönderilmesi, stok/sipariş iptali, satıcıya teşekkür |

## Kodlar

| Kod | Anlam |
|---|---|
| `0` | **Yok** – Yorumda bu yönden hiç söz edilmiyor |
| `1` | **Olumlu** – Bu yön olumlu değerlendiriliyor |
| `2` | **Olumsuz** – Bu yön olumsuz değerlendiriliyor |
| `3` | **Nötr / Karışık** – Yönden söz ediliyor ama ya değerlendirme yok ("kargo 3 günde geldi") ya da aynı yön için hem olumlu hem olumsuz ifade var |

## Karar kuralları

1. Yalnızca **açıkça ifade edilen** veya çok güçlü biçimde ima edilen değerlendirmeler etiketlenir. Tahmin yürütülmez.
2. "Tavsiye ederim", "çok memnunum", "harika", "berbat" gibi **hedefi belirtilmemiş genel yargılar** → `urun` yönüne yazılır.
3. "Hızlı kargo", "ertesi gün elimdeydi", "özenli paketleme" → `kargo = 1`.
4. "Kargo geç geldi", "kutu ezik geldi", "kırık geldi" → `kargo = 2`. Ürün kalitesi ayrıca yorumlanmıyorsa `urun = 0`.
5. "Yanlış ürün gönderildi", "eksik parça çıktı (gönderim hatası)", "iade kabul edilmedi", "müşteri hizmetleri ilgisiz" → `satici = 2`.
6. "Hepsiburada'ya teşekkürler", "güvenilir satıcı", "sorunsuz alışveriş" → `satici = 1`.
7. "Fiyatına göre iyi", "fiyat/performans ürünü" → `fiyat = 1` ve ürün değerlendirmesine göre `urun`.
8. "Bu parayı hak etmiyor", "pahalı" → `fiyat = 2`.
9. "Uygun" kelimesi yalnızca fiyat bağlamında ise `fiyat = 1` sayılır.
10. Ürün **bozuk/arızalı çıktı** (taşıma kaynaklı olduğu belirtilmiyorsa) → `urun = 2`.
11. Aynı yön için hem olumlu hem olumsuz ifade varsa → `3`.
12. Yorum hiçbir yön içermiyorsa (soru, alakasız metin) → tüm yönler `0`.
13. Türkçe karaktersiz yazılmış yorumlar ("hizli kargo") normal yorum gibi okunup etiketlenir.
14. Veri setindeki orijinal Positive/Negative etiketine bakılmaz; yalnızca metin esas alınır.

## Örnekler

| Yorum | urun | kargo | fiyat | satici |
|---|---|---|---|---|
| cok guzel olmus ama kargo gec geldi | 1 | 2 | 0 | 0 |
| hızlı kargo, temiz alışveriş. teşekkür ederim. | 0 | 1 | 0 | 1 |
| fiyatına göre gayet iyi bir ürün, tavsiye ederim | 1 | 0 | 1 | 0 |
| ürün kırık geldi, iade ettim, para iadesi hızlı yapıldı | 0 | 2 | 0 | 1 |
| bu parayı hak etmiyor, plastik ve çok dandik | 2 | 0 | 2 | 0 |
| kargo 3 gün sürdü, ürün idare eder | 3 | 3 | 0 | 0 |
| telefonun kamerası süper ama bataryası çabuk bitiyor | 3 | 0 | 0 | 0 |
| siparişimi iptal ettiler, stokta yokmuş, hiç bilgi verilmedi | 0 | 0 | 0 | 2 |

## Çıktı biçimi

CSV, başlık satırı ile: `id,urun,kargo,fiyat,satici` — her yorum için bir satır.
