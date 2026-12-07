# BİL482 Doğal Dil İşleme – Dönem Projesi Verileri

**Türkçe E-Ticaret Yorumlarında Yön Bazlı Duygu Analizi (ABSA)**

| Dosya | İçerik |
|---|---|
| `absa_etiketli_2000.csv` | 2.000 ürün/mağaza yorumu; 4 yön (`urun`, `kargo`, `fiyat`, `satici`) için etiket: 0 = yok, 1 = olumlu, 2 = olumsuz, 3 = nötr/karışık. `bolum` sütunu: train / val / test. Test kümesi insan tarafından doğrulanmıştır; `*_llm` sütunları doğrulama öncesi LLM etiketleridir. |
| `etiket_1.csv` … `etiket_4.csv` | 4 bağımsız etiketleyici oturumunun ham etiketleri |
| `ortak_idler.csv` | 4 etiketleyici tarafından ortak etiketlenen 60 yorum (Fleiss κ hesabı için) |
| `uyumlastirma_kaydi.csv` | Etiketleyiciler arası kural farklarının uyumlaştırılması sırasında değiştirilen etiketler |
| `etiketleme_yonergesi.md` | Etiketleme yönergesi (yön tanımları, kodlar, karar kuralları, örnekler) |
| `normalizasyon_test_1000.csv` | ByT5 normalizasyon modeli için sentetik test çiftleri (bozuk girdi → doğru hedef) |

**Kaynak veri:** [winvoker/turkish-sentiment-analysis-dataset](https://huggingface.co/datasets/winvoker/turkish-sentiment-analysis-dataset) (CC-BY-SA-4.0) – `urun_yorumlari` ve `magaza_yorumlari` alt kümeleri. Bu depodaki türetilmiş veriler de **CC-BY-SA-4.0** lisansı ile paylaşılmıştır.

**Normalizasyon modeli:** [gulcinn/byt5-small-tr-normalizasyon](https://huggingface.co/gulcinn/byt5-small-tr-normalizasyon)
