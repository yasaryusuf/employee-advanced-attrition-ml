# Employee Advanced Attrition Analysis

Bu projede, çalışanların işten ayrılma (attrition) durumunu tahmin etmek amacıyla
gerçekçi ve büyük ölçekli bir veri seti üzerinde kapsamlı bir veri bilimi süreci
uygulanmıştır. Çalışma boyunca eksik veri yönetimi, skew analizi, feature engineering
ve katsayıya dayalı feature selection adımları ele alınmıştır.

---

## 🎯 Proje Amacı

Bu projenin amacı, çalışanların işten ayrılma olasılığını etkileyen faktörleri
belirlemek ve sadeleştirilmiş, yorumlanabilir bir makine öğrenmesi modeli
oluşturmaktır. Özellikle HR analitiği bağlamında, işten ayrılacak çalışanları
kaçırmamak (recall metriği) öncelikli hedef olarak ele alınmıştır.

---

## 📊 Veri Seti

- 5000 satırdan oluşan sentetik fakat gerçekçi bir çalışan veri seti
- Bilerek eklenmiş eksik veriler
- Sağa çarpık (skewed) dağılıma sahip değişkenler
- Outlier içeren sütunlar

### Öne çıkan değişkenler:
- age
- salary
- overtime_hours
- absences
- job_satisfaction
- performance_score
- department
- resigned (target)

---

## 🔍 Uygulanan Adımlar

- Keşifsel Veri Analizi (EDA)
- Eksik veri analizi ve uygun doldurma stratejileri
- Skew analizi ve log dönüşümleri
- Feature engineering (birleştirilmiş ve oran bazlı değişkenler)
- One-hot encoding
- Logistic Regression ile modelleme
- Katsayı analizine dayalı feature selection
- Tam model ve sade model performans karşılaştırması

---

## 📈 Model Sonuçları

İki farklı model karşılaştırılmıştır:

| Model | Accuracy | Recall | ROC-AUC |
|------|----------|--------|---------|
| Tam Model | 0.734 | 0.755 | 0.823 |
| Sade Model | 0.732 | 0.768 | 0.822 |

Sadeleştirilmiş model, daha az değişken kullanmasına rağmen performansını
korumuş ve recall metriğinde iyileşme sağlamıştır.

---

## 🧠 Sonuç ve Değerlendirme

Bu çalışma, düşük katkıya sahip değişkenlerin modelden çıkarılmasının
modelin genelleme gücünü koruyabileceğini ve yorumlanabilirliğini artırabileceğini
göstermektedir. Daha sade bir model ile benzer performans elde edilmesi,
gereksiz değişkenlerin her zaman fayda sağlamadığını ortaya koymaktadır.

---

## 🛠️ Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn

---

## 📂 Dosya Yapısı

