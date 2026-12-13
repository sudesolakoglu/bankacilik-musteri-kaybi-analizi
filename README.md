# Bankacılık Müşteri Kaybı (Customer Churn) ve Risk Faktörleri Analizi (Python)

Bu projede, 10.000 bankacılık müşterisine ait demografik ve finansal veriler kullanılarak müşteri kaybı (churn) dinamikleri **Python** ekosisteminde analiz edilmiştir.

## Kullanılan Kütüphaneler ve Yöntemler
* **Veri Manipülasyonu:** `Pandas`, `NumPy`
* **Veri Görselleştirme:** `Matplotlib`, `Seaborn`
* **İstatistiksel Hipotez Testleri:** `SciPy` (Ki-Kare Bağımsızlık Testi, Welch Bağımsız İki Örneklem t-Testi)

## Temel Bulgular
* **Genel Kayıp Oranı:** Veri setindeki müşterilerin **%20,37'si** bankayı terk etmiştir.
* **Coğrafi Risk:** Almanya'daki müşterilerin terk oranı (**%32,4**), Fransa (%16,2) ve İspanya'nın (%16,7) iki katıdır ($\chi^2$, $p < 0.001$).
* **Ürün Sahipliği:** 2 ürüne sahip müşterilerde terk oranı **%7,6** iken, 3 ürünlü müşterilerde **%82,7'ye**, 4 ürünlü müşterilerde **%100'e** yükselmektedir.
* **Üyelik Aktifliği & Yaş:** Pasif üyelerin terk oranı (**%26,9**), aktif üyelerin (%14,3) neredeyse iki katıdır ve terk eden müşterilerin yaş ortalaması istatistiksel olarak anlamlı düzeyde daha yüksektir ($p < 0.001$).

## Görsel Çıktılar

### Keşifçi Veri Analizi (EDA)
![EDA Grafikleri](churn_eda_grafikleri.png)

### Korelasyon Matrisi
![Korelasyon Matrisi](churn_korelasyon_matrisi.png)
