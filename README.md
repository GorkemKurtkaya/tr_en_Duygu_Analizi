# Türkçe ve İngilizce Metinlerde Metin Duygu Analizi

**Yapay Zeka ve Uygulamaları Dersi — Dönem Projesi**

## Proje Özeti

Bu proje, Türkçe ve İngilizce metinlerde duygu analizi gerçekleştiren makine öğrenmesi modelleri geliştirmeyi ve iki dil arasındaki performans farkını incelemeyi amaçlamaktadır.

## Dosya Yapısı

```
├── duygu_analizi.ipynb      # Ana proje kodu (Jupyter Notebook)
├── ilerleme_raporu.docx     # İlerleme raporu
├── final_raporu.docx        # Final raporu
└── README.md
```

## Kurulum

```bash
pip install pandas numpy scikit-learn nltk matplotlib seaborn datasets
```

## Veri Setleri

Tüm veri setleri HuggingFace üzerinden otomatik indirilir, ekstra dosya gerekmez.

| Dil | Veri Seti | Kaynak |
|-----|-----------|--------|
| İngilizce | Yelp Review Polarity | HuggingFace (`yelp_polarity`) |
| Türkçe | Turkish Sentiment Analysis Dataset | HuggingFace (`winvoker/turkish-sentiment-analysis-dataset`) |

## Kullanılan Modeller

- Naive Bayes (MultinomialNB)
- Logistic Regression

## Sonuçlar

| Dil | Model | Doğruluk | F1 Skoru |
|-----|-------|----------|----------|
| İngilizce | Naive Bayes | %88.1 | %88.1 |
| İngilizce | Logistic Regression | %90.0 | %89.9 |
| Türkçe | Naive Bayes | %84.0 | %84.0 |
| Türkçe | Logistic Regression | %85.4 | %85.4 |

## Çıktılar

Notebook çalıştırıldıktan sonra aşağıdaki grafikler oluşturulur ve kaydedilir:

- `grafik_1_dagilim.png` — Veri seti sınıf dağılımı
- `grafik_2_uzunluk.png` — Yorum uzunluğu dağılımı
- `grafik_3_karsilastirma.png` — Model performans karşılaştırması
- `grafik_4_confusion.png` — Confusion matrix
- `grafik_5_metrik.png` — Dil bazında metrik karşılaştırması