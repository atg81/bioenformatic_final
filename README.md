# 🧬 DNA Sequence Classification with Machine Learning

Bu proje, insan genetiğine ait DNA dizilerini (A, C, G, T nükleotidleri) kullanarak verilen bir DNA dizisinin hangi **gen ailesine** (7 farklı sınıf) ait olduğunu makine öğrenmesi yöntemleriyle tahmin etmeyi amaçlar.

---

## 📌 Proje Özeti

DNA dizileri ham metin (string) formatında olduğu için doğrudan makine öğrenmesi algoritmalarına verilemez. Bu projede, Doğal Dil İşleme (NLP) tekniklerinden esinlenilerek **k-mer sayımı** ve **Bag of Words (Kelime Çantası)** yaklaşımları kullanılmış, DNA verileri sayısal vektörlere dönüştürülmüştür.

### 🔬 İş Akışı (Methodology)
1. **Veri Ön İşleme & K-Mer Analizi:** DNA dizileri 6'şar nükleotidlik ($k=6$) parçalara (k-mer kelimelerine) bölünmüştür.
2. **Vektörleştirme:** `CountVectorizer` (4-gram) kullanılarak k-mer dizilimleri sayısal matrislere aktarılmıştır.
3. **Modelleme:** Sınıflandırma için **Random Forest** ve **Support Vector Machine (SVM)** algoritmaları eğitilmiştir.
4. **Değerlendirme:** Modeller Accuracy, Precision, Recall, F1-Skoru ve Confusion Matrix metrikleri ile kıyaslanmıştır.

---

## 📊 Veri Seti

* **Kaynak:** [Kaggle - DNA Sequence Dataset](https://www.kaggle.com/datasets/nageshsingh/dna-sequence-dataset)
* **İçerik:** `human_data.txt` (İnsan geni DNA dizileri ve 7 farklı gen ailesi etiketi)

---

## 📈 Model Performansı ve Sonuçlar

Veri seti %80 Eğitim (Train) ve %20 Test olarak ayrılmıştır:

| Model | Doğruluk (Accuracy) | F1-Score (Weighted Avg) |
| :--- | :---: | :---: |
| **SVM (Linear)** | **%87.24** | **0.87** |
| **Random Forest** | **%85.46** | **0.85** |

*Sonuçlar, k-mer bazlı NLP yaklaşımlarının ve SVM algoritmasının gen ailelerini tespit etmede oldukça başarılı olduğunu göstermektedir.*

---

## 🛠️ Kurulum ve Çalıştırma

### Gereksinimler
Projeyi çalıştırmak için aşağıdaki Python kütüphaneleri gereklidir:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Projeyi Çalıştırma
Jupyter Notebook ortamında `data.ipynb` dosyasını açıp hücreleri sırasıyla çalıştırabilirsiniz:

```bash
jupyter notebook data.ipynb
```

---

## 📁 Proje Yapısı

```
.
├── data.ipynb         # EDA, Veri İşleme ve Model Eğitim Notebook'u
├── human_data.txt     # İnsan DNA Dizisi Veri Seti
└── README.md          # Proje Dokümantasyonu
```
