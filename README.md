# Proje Önerisi: Akıllı Şehir Ulaşım Simülasyonu

Bu depo, Mersin Üniversitesi Bilişim Sistemleri ve Teknolojileri bölümü kapsamında geliştirilen simülasyon projesinin ön hazırlık raporunu içermektedir.

## 1. Problem Tanımı
Şehir içi toplu taşımada pik saatlerdeki yığılmalar ve dezavantajlı grupların (65+ yaş) duraklarda bekleme sürelerinin artması.

## 2. Kullanılacak Teknoloji Yığını
- **Simülasyon Motoru:** Python & SimPy (Kesikli Olay Simülasyonu)
- **Veri Analizi:** Pandas & NumPy
- **Görselleştirme:** Seaborn (Isı Haritası) & Matplotlib
- **Arayüz:** Streamlit

## 3. Veri Seti
Kaggle'dan temin edilen `.parquet` formatındaki gerçek zamanlı yolcu biniş verileri kullanılacaktır.

## 4. Planlanan Özellikler
- **Dinamik Trafik Modeli:** Günün saatlerine göre değişken seyir süreleri.
- **Akıllı Denetçi:** Kritik eşik aşıldığında ek sefer uyarısı.
- **Isı Haritası:** Durak bazlı yoğunluk analizi.

