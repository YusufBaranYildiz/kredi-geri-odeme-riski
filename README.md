# Kredi Geri Ödeme Riski Tahmini

Müşterilerin kredi geri ödeme riskini tahmin eden bir sınıflandırma projesi. Keşifsel analiz, eksik değer işleme, kategorik kodlama, model karşılaştırması ve öznitelik önemi analizi aynı notebook içinde uçtan uca ele alınır.

## Öne Çıkan Sonuçlar

- `RandomForestClassifier` yaklaşık `%84,6` doğrulukla test edilen modeller arasında ilk sırada yer alır. Gradient Boosting `%76,3`, Decision Tree `%76,2` ve Logistic Regression `%73,2` seviyesindedir.
- Modelin en çok kullandığı beş değişken `Credit Score`, `Current Loan Amount`, `Credit Usage`, `Monthly Debt` ve `Maximum Open Credit` olarak öne çıkar.
- Notebook, kredi tutarı ve borç göstergelerinin geri ödeme riski üzerindeki etkisini sayısal özetler ve model yorumlarıyla birlikte inceler.

## Dosyalar

| Dosya | Açıklama |
| --- | --- |
| [kredi-riski-tahmini.ipynb](kredi-riski-tahmini.ipynb) | Keşifsel analiz, veri ön işleme, model eğitimi ve öznitelik önemi karşılaştırması |

## Veri Seti

Notebook `LoansTrainingSet.csv` dosyasını depo kökünde bekler. Yaklaşık 46 MB büyüklüğündeki veri seti depoya eklenmedi. Kayıtlı hücre çıktıları veri indirmeden de incelenebilir.

## Kurulum ve Çalıştırma

```powershell
python -m pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```
