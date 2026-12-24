# Doğal Dil İşleme ile Sosyal Medya Analizi

[English](README.md)

Haliç Üniversitesi Meslek Yüksekokulu, Bilgisayar Programcılığı bitirme projesi (2025).

**Hazırlayan:** Furkan Yavuz Genç
**Danışman:** Sara Naghib Zadeh

Proje, 100 kişilik bir sosyal medya kullanım anketinin yanıtlarını üç duygu analizi aracıyla (TextBlob, VADER, Hugging Face Transformers) işler. Sonuçları, katılımcıların kendi bildirdiği bağımlılık durumuna göre karşılaştırır.

## İçerik

| Yol | Açıklama |
|---|---|
| `kod/genel.ipynb` | Tüm anketin analizi, grafikler ve sonuçların Excel'e kaydı |
| `kod/tek.ipynb` | Seçilen tek bir satırın analizi |
| `veri/README.md` | Kodun beklediği veri dosyası ve sütunlar |
| `tez/bitirme_projesi_tez.pdf` | Bitirme projesi tezi |
| `makale/README.md` | Bu projeden çıkan kongre makalesinin tanıtımı (İngilizce) |
| `KAYNAKCA.md` | Kaynakça |

## Kurulum

Python 3.10 ile geliştirildi.

```
pip install -r requirements.txt
```

1. Anket dosyanızı `veri/anketcevaplari.xlsx` adıyla kaydedin (biçimi için [veri/README.md](veri/README.md)).
2. Not defterlerini `kod/` klasöründen çalıştırın. Önce `genel.ipynb`'yi çalıştırın; VADER sözlüğünü o indirir.

Hugging Face modeli ilk çalıştırmada internetten indirilir.

## Veri

Anket verisi, katılımcıların gizliliği nedeniyle paylaşılmamıştır. Not defterlerinin kayıtlı çıktıları da aynı nedenle temizlenmiştir.

## Bilinen sınırlamalar

- TextBlob ve VADER İngilizce için geliştirilmiştir. Türkçe anket yanıtlarının tamamını "Nötr" olarak etiketlemişlerdir.
- `pipeline("sentiment-analysis")` model adı verilmeden çağrıldığı için İngilizce bir model yükler (`distilbert-base-uncased-finetuned-sst-2-english`). Bu model yalnızca `POSITIVE` ve `NEGATIVE` etiketleri üretir. Türkçe yanıtlardaki etiketleri güvenilir kabul edilmemelidir.
- Sonraki adım olarak Türkçe için eğitilmiş bir duygu analizi modeli kullanılmalıdır.

## Yayın

Nagib Zadeh, S., Yaman Atcı, Ş., Genç, F. Y. (2025). *Social Media Analysis with Natural Language Processing*. 11. International Palandoken Scientific Studies Congress, 20-21 Haziran 2025, Erzurum, s. 498-509. ISBN 978-625-378-254-2.

Makale hakkında (İngilizce): [makale/README.md](makale/README.md)
