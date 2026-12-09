# DASS — Kaygı ve Depresyon Tahmini (BMM4111 Makine Öğrenmesi Dönem Ödevi)

Bir veri kümesi, üç problem: **sınıflandırma** (kaygı düzeyi), **regresyon** (depresyon puanı) ve **kümeleme**.

## Veri kümesi

- **Ad:** Depression Anxiety Stress Scales (DASS-42) çevrimiçi yanıtları, 2017–2019
- **Kaynak:** Open-Source Psychometrics Project — https://openpsychometrics.org/_rawdata/
  (dosya: `DASS_data_21.02.19.zip`)
- **Boyut:** 39.775 kişi × 172 sütun (temizlik sonrası 38.627 kişi)
- Veri depoya eklenmemiştir; `01` numaralı defter ilk çalıştırmada kaynaktan otomatik indirir.

## Kullanım senaryosu

Bir psikolojik danışman, DASS anketini uygulamadan **önce**, kişiden kolayca alınabilecek bilgilerle
(yaş, eğitim, 10 soruluk kişilik testi, demografi) ön değerlendirme yapıyor. Bu yüzden anket cevapları,
cevap süreleri ve web sitesine ait teknik bilgiler modele **girmez** (ayrıntı: `02` numaralı defter, bölüm 1).

## Defterler

| Defter | İçerik |
|---|---|
| [`01_veri_tanima_ve_temizlik.ipynb`](notebooks/01_veri_tanima_ve_temizlik.ipynb) | Veri tanıma, gizli eksik değerler, aykırı değerler, satır bazlı temizlik, hedeflerin hesaplanması |
| [`02_siniflandirma.ipynb`](notebooks/02_siniflandirma.ipynb) | Kaygı düzeyi (5 sınıf): baseline, lojistik regresyon, yapay sinir ağı (MLP), CV, karmaşıklık matrisi |
| [`03_regresyon.ipynb`](notebooks/03_regresyon.ipynb) | Depresyon puanı (0–42): baseline, Ridge, yapay sinir ağı (MLP), MAE/MSE/RMSE/R², gerçek–tahmin grafiği |
| [`04_kumeleme.ipynb`](notebooks/04_kumeleme.ipynb) | Kişilik profilleri: 5 kişilik boyutu, ölçekleme, k-means, dirsek ve silhouette ile k seçimi, küme yorumu |

## Çalıştırma

**Google Colab:** Defteri GitHub'dan Colab'da açın (`File → Open notebook → GitHub` sekmesine bu deponun
adresini yapıştırın) ve tüm hücreleri sırayla çalıştırın. İlk hücre depoyu klonlar ve gereken veriyi hazırlar.

**Yerel:**

```bash
git clone https://github.com/gulheda/dass-kaygi-ml.git
cd dass-kaygi-ml
pip install -r requirements.txt
cd notebooks
jupyter notebook   # defterleri 01 → 02 → 03 → 04 sırasıyla çalıştırın
```

## Yeniden üretilebilirlik

- Tüm rastgelelikler `SEED = 42` ile sabitlenmiştir (bölme, çapraz doğrulama, modeller).
- Eğitim/test bölmesi bir kez yapılır; test indeksleri `data/processed/test_indeksleri.csv` dosyasına yazılır ve
  regresyonda da aynı bölme kullanılır.
- Ön işleme (doldurma, ölçekleme, kodlama) `Pipeline` içindedir; yalnız eğitim verisinden öğrenilir.

## Klasör yapısı

```
notebooks/   defterler
figures/     grafikler
results/     sonuç tabloları (CSV)
data/        (git dışı) ham ve işlenmiş veri — defterler üretir
```
