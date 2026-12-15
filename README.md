# Makine Öğrenmesi Dönem Ödevi — Diamonds

BMM4111 Makine Öğrenmesi dersi dönem ödevi: tek bir veri kümesi üzerinde **sınıflandırma**, **regresyon** ve **kümeleme**.

[![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EceSol/makine_ogrenmesi_odev/blob/main/odev.ipynb)

## Veri kümesi

- **Diamonds:** 53.940 elmas, 10 sütun (7 sayısal, 3 kategorik).
- **Kaynak:** `ggplot2` R paketi ([belge](https://ggplot2.tidyverse.org/reference/diamonds.html)), Kaggle'da da açık: [shivam2503/diamonds](https://www.kaggle.com/datasets/shivam2503/diamonds).
- Dosya [seaborn-data](https://github.com/mwaskom/seaborn-data) deposundan alındı ve `data/diamonds.csv` olarak bu depoda duruyor; defter dış bir siteye bağımlı değil.

| Görev | Hedef | Açıklama |
|---|---|---|
| Sınıflandırma | `cut` | 5 sınıflı kesim kalitesi (Fair … Ideal) |
| Regresyon | `price` | ABD doları cinsinden fiyat |
| Kümeleme | — | hedefler dışarıda, yalnız özelliklerle doğal gruplar |

## Çalıştırma

**Colab:** Yukarıdaki düğmeyle defteri açın → *Çalışma zamanı → Tümünü çalıştır*. Veri dosyası bu depodan otomatik okunur.

**Yerel:**

```bash
git clone https://github.com/EceSol/makine_ogrenmesi_odev.git
cd makine_ogrenmesi_odev
pip install -r requirements.txt jupyter
jupyter notebook odev.ipynb
```

Bütün rastgele işlemler `SEED = 42` ile sabitlendiği için defter her çalıştırmada aynı sonuçları verir.

Defter, Colab'ın paket sürümleriyle (scikit-learn 1.6.1, pandas 2.2.3, numpy 2.4.6, matplotlib 3.10.0) baştan sona çalıştırılarak test edildi; depodaki çıktılar bu sürümlerle üretildi.

Model aramaları (çapraz doğrulama) zaman alır: defterin tamamı 12 çekirdekli bir bilgisayarda yaklaşık 4,5 dakikada çalışıyor; 2 çekirdekli ücretsiz Colab'da bunun birkaç katı sürebilir.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `odev.ipynb` | Bütün adımlar: bölme, veri tanıma, temizleme, üç görev, sızıntı denetimi |
| `data/diamonds.csv` | Veri kümesi |
| `requirements.txt` | Gerekli Python paketleri |
| `BMM4111_Donem_Odevi (f26).pdf` | Ödev yönergesi |
