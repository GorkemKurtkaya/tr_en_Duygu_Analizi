# 🧠 Türkçe ve İngilizce Metinlerde Metin Duygu Analizi

**Yapay Zeka ve Uygulamaları Dersi — Dönem Projesi**

## 📌 Proje Özeti

Bu proje, Türkçe ve İngilizce metinlerde duygu analizi gerçekleştiren makine öğrenmesi modelleri geliştirmeyi ve iki dil arasındaki performans farkını incelemeyi amaçlamaktadır.

## 📁 Dosya Yapısı

```
├── duygu_analizi.ipynb      # Ana proje kodu (Jupyter Notebook)
├── IMDB Dataset.csv         # İngilizce veri seti (Kaggle'dan indirilecek)
├── ilerleme_raporu.docx     # İlerleme raporu
└── README.md
```

## 🔧 Kurulum

```bash
pip install pandas numpy scikit-learn nltk matplotlib seaborn datasets
```

## 📥 Veri Setleri

| Dil | Veri Seti | Kaynak |
|-----|-----------|--------|
| İngilizce | IMDB Movie Reviews | [Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews) |
| Türkçe | Turkish Product Reviews | HuggingFace (`winvoker/turkish-sentiment-analysis-dataset`) |

## 🤖 Kullanılan Modeller

- Naive Bayes (MultinomialNB)
- Logistic Regression

## 📊 Çıktılar

Notebook çalıştırıldıktan sonra aşağıdaki grafikler oluşturulur:
- `grafik_1_dagilim.png` — Veri seti sınıf dağılımı
- `grafik_2_uzunluk.png` — Yorum uzunluğu dağılımı  
- `grafik_3_karsilastirma.png` — Model performans karşılaştırması
- `grafik_4_confusion.png` — Confusion matrix
- `grafik_5_metrik.png` — Dil bazında metrik karşılaştırması