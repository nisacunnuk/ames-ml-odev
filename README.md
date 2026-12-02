# ames-ml-odev

BMM4111 Makine Öğrenmesi dönem ödevi: **aynı veri kümesi üzerinde üç farklı öğrenme görevi** (sınıflandırma, regresyon, kümeleme) ve bunları kapsayan bir veri sızıntısı denetimi.

- Öğrenci AD SOYAD: Nisanur Cünnük
- Öğrenci No: 202313709047

## Veri kümesi

Ames Housing, Kaggle "House Prices: Advanced Regression Techniques" yarışması, `train.csv`.

- Kaynak: https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques
- 1460 gözlem, 79 özellik (+ `Id` ve `SalePrice`); 38 sayısal, 43 kategorik sütun
- Veri, Dean De Cock'un Ames, Iowa konut satışları verisine dayanır.

## Görevler

| Görev | Hedef | Ana ölçüt |
|---|---|---|
| Sınıflandırma | `yuksek_kalite` (`OverallQual` ≥ 7 ise 1) | F1 |
| Regresyon | `SalePrice` | RMSE |
| Kümeleme | yok (yalnızca özellikler) | Silhouette, küme yorumu |

Üç görevde de aynı 78 özellik kullanılır. Bir görevin hedefi ve türevleri (`SalePrice`, `OverallQual`, `yuksek_kalite`) ve `Id` diğer görevlerde özellik olarak kullanılmaz.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `ames_ml_odev.ipynb` | Tüm analizin çalışan, yorumlanmış defteri |
| `train.csv` | Veri dosyası (Kaggle'dan alınmıştır, değiştirilmemiştir) |
| `README.md` | Bu dosya |

## Çalıştırma

**Google Colab ile (önerilen):**

1. Şu bağlantıyı açın: https://colab.research.google.com/github/nisacunnuk/ames-ml-odev/blob/main/ames_ml_odev.ipynb
2. **Çalışma zamanı → Tümünü çalıştır** deyin. Defterin ilk hücresi `train.csv` dosyasını bulamazsa bu depodan otomatik indirir.
3. Tüm hücreler yaklaşık 2 dakikada çalışır.

**Yerel olarak:**

```bash
pip install numpy pandas scikit-learn matplotlib jupyter
jupyter notebook ames_ml_odev.ipynb
```

`train.csv` dosyası defterle aynı klasörde olmalıdır.

## Defterin yapısı

1. Kurulum ve veri
2. Sütun türleri ve eksik değerler
3. Aykırı değerler, tutarsız değerler ve hedef dağılımları
4. Hedefler ve ortak özellik kümesi
5. Sınıflandırma: bölme ve ön işleme
6. Sınıflandırma: algoritmalar ve çapraz doğrulama
7. Sınıflandırma: baseline ve test değerlendirmesi
8. Sınıflandırma: karmaşıklık matrisi ve ölçütler
9. Regresyon: problem, bölme ve hedef dönüşümü denemesi
10. Regresyon: modeller ve çapraz doğrulama
11. Regresyon: baseline, metrikler ve grafik
12. Kümeleme: ölçekleme ve küme sayısı seçimi
13. Kümeleme: kümelerin profili ve yorumu
14. Veri sızıntısı denetimi

## Ana sonuçlar

| Görev | Model | Test sonucu |
|---|---|---|
| Sınıflandırma (F1) | Baseline | 0,000 |
| | Random Forest | 0,900 |
| | Yapay sinir ağı (32,), alpha = 0,01 | 0,847 |
| Regresyon (RMSE) | Baseline | 94.542 |
| | Ridge (alpha = 10) | 38.918 |
| | Random Forest | 41.644 |
| Kümeleme | K-Means, k = 3 | Silhouette 0,104 (k = 2 için 0,121) |

Ayrıntılı yorumlar raporda yer almaktadır.

## Yeniden üretilebilirlik ve veri sızıntısı önlemleri

- Tüm rastgele işlemlerde `random_state = 42` (bölme, çapraz doğrulama, Random Forest, yapay sinir ağı, K-Means) ve `np.random.seed(42)`.
- Veri önce bölünür; doldurma, ölçekleme ve kodlama `Pipeline` içinde yalnızca eğitim verisinden öğrenilir.
- Model seçimi yalnızca eğitim kümesindeki çapraz doğrulamaya dayanır; test kümesi son değerlendirmede kullanılır.
- Defterin son hücresi, bu önlemleri kodla doğrular.

## Not

`train.csv` dosyası Kaggle yarışma verisidir. Kaynağa ve kullanım koşullarına yukarıdaki bağlantıdan ulaşılabilir.
