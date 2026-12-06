# BYM447 Makine Öğrenmesi Dönem Projesi

**Adult Census Income** veri seti (48.842 satır, 14 özellik) üzerinde uçtan uca gelir düzeyi sınıflandırması (`<=50K` / `>50K`).

## Veri Seti
- **Kaynak:** UCI Machine Learning Repository / OpenML (Version 2, ID: 1590)
- **Bağlantı:** https://www.openml.org/d/1590
- Veri dosyası repoya eklenmemiştir; notebook içerisinde `scikit-learn` (`fetch_openml`) aracılığıyla otomatik olarak çekilmektedir.

## Metodoloji ve Sonuçlar
- **Ön İşleme:** Veri sızıntısını önlemek için ön işlemeye başlamadan önce `%80 / %20` tabakalı ayrım yapılmış, tüm adımlar `Pipeline` ve `ColumnTransformer` içine alınmıştır.
- **Karşılaştırılan Modeller (5-Katlı CV):** DummyClassifier (Referans), Lojistik Regresyon, Karar Ağacı, Rastgele Orman, MLP ve HistGradientBoosting.
- **En İyi Model (`HistGradientBoosting`):** Test kümesinde **F1: 0.7162**, **ROC-AUC: 0.9293**, **Precision: 0.7946**, **Recall: 0.6518**, **Accuracy: 0.8763**.
- **Ek Analizler:** 5-katlı CV ablasyon çalışması, öğrenme ve doğrulama eğrileri, test kümesi hata analizi.

## Dosyalar
- `230601019_HevalDenizIzol_BYM447.ipynb`: Baştan sona tekrarlanabilir (`random_state=42`) proje kodu.
- `grafikler.zip`: Raporda kullanılan 7 adet analiz ve değerlendirme grafiği.
