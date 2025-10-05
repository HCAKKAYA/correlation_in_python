# 🎬 Movie Data Analysis

Bu proje, **`movie analysis.ipynb`** not defteri ile bir film veri seti üzerinde **temizleme, keşifsel veri analizi (EDA)** ve **korelasyon incelemesi** yapar. Amaç; bütçe, hasılat, oy sayısı, puan gibi metrikler arasındaki ilişkileri görmek ve temel içgörüler elde etmektir.

> Not: Not defterinde `movies.csv` dosyası okunmaktadır. Aynı dizinde bulunmalıdır.

---

## 📂 Proje İçeriği

- **Notebook:** `movie analysis.ipynb`
- **Veri dosyası:** `movies.csv` (kullanıcı tarafından sağlanmalı)
- **Çıktılar:** Grafikler (matplotlib & seaborn), korelasyon tabloları ve ısı haritaları

---

## 🧰 Kullanılan Kütüphaneler

- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- (Notebook içinde stil: `plt.style.use('ggplot')`)

---

## 🗂️ Veri Seti Sütunları (Notebook’ta kullanılanlar)

- **Sayısal:** `budget`, `gross`, `runtime`, `score`, `votes`
- **Kategorik / Metinsel:** `rating`, `country`, `company`, `star`, `writer`, `released`
- **Türetilen alanlar:** `released_date` (tarihe çevrilmiş), `year_correct` (yıl)

> Notebook’ta `released` bilgisinden tarih çıkarımı yapılıp `released_date` oluşturuluyor ve buradan **`year_correct`** (yıl) üretiliyor. Ardından orijinal `released` ve `year` sütunları temizleniyor.

---

## 🧹 Veri Temizleme & Dönüştürme Adımları

1. **Eksik değerler:**
   - `gross` ve `budget` gibi sayısal alanlar **medyan** ile dolduruluyor.
   - `star` gibi metinsel alanlar **'Unknown'** ile dolduruluyor.
2. **Tip dönüşümleri:**
   - `budget` ve `gross` → `int64`
3. **Tarih işlemleri:**
   - `released` sütunundaki metinden **parantez öncesi tarih** ayrıştırılıyor → `released_date`
   - `released_date` → `datetime` (hatalılar için `coerce`)
   - `year_correct` → `released_date`’ten yıl bilgisi
4. **Sıralama ve tekrar kontrolleri:**
   - `gross`’a göre azalan sıralama
   - Kayıt **duplikasyon** kontrolü
5. **Kodlanmış veri kümesi (opsiyonel):**
   - Korelasyon analizi için kategorik sütunlar **kategori kodu**’na çevriliyor (`cat.codes`).

---

## 📊 Analizler ve Görselleştirmeler

- **Bütçe vs. Hasılat (Scatter Plot):**  
  Bütçenin hasılatla ilişkisi görselleştirilir (seaborn `regplot` ile trend çizgisi dahil).

- **Sayısal Değişken Korelasyonu (Heatmap):**  
  `budget`, `gross`, `score`, `votes`, `runtime` gibi sütunlar arasında **Pearson korelasyon** ısı haritası.

- **Kategorik Kodlanmış Korelasyon:**  
  Kategorik değişkenler (`company`, `star`, `writer`, `country`, `rating`) kodlanarak tüm değişkenler arası korelasyon matrisi incelenir ve **yüksek korelasyon çiftleri** listelenir.

> **İpucu:** Genellikle `budget` ile `gross` arasında **pozitif yönlü** bir ilişki gözlenir. Kesin değerler, not defteri çalıştırıldığında üretilecek tablolarda görülebilir.

---

## 🚀 Hızlı Başlangıç

1. Bu depoya (veya klasöre) `movies.csv` dosyasını ekleyin.
2. Gerekli kütüphaneleri kurun:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Jupyter Notebook’u açın ve tüm hücreleri çalıştırın:
   ```bash
   jupyter notebook "movie analysis.ipynb"
   ```

> Grafikler hücre çıktısı olarak üretilecektir. `display.max_rows` ayarı geçici olarak artırıldığı için uzun tablolar tam listelenebilir.

---

## 📌 Çıktılar / Beklenen İçgörüler

- **Temizlenmiş ve tipleri standartlaştırılmış** bir veri çerçevesi
- **Bütçe ↔ Hasılat** ilişkisine dair görsel ve istatistiksel fikir
- **Oy sayısı (`votes`) / puan (`score`)** gibi metriklerle hasılat arasındaki olası ilişkiler
- **Korelasyon ısı haritaları** ve **yüksek korelasyon çiftleri** listesi

> Not: Bu README, paylaşılan not defterindeki kod akışına göre hazırlanmıştır. Mutlak metrik değerleri ve en yüksek korelasyon çiftleri veri setine bağlı olarak değişebilir.

---

## 📁 Örnek Dosya Yapısı

```
.
├── movie analysis.ipynb
├── movies.csv           # (kullanıcı sağlamalı)
└── README.md
```

---

## 🧭 Genişletme Fikirleri

- **Özellik mühendisliği:** Tür, yönetmen, oyuncu popülerliği gibi ek değişkenler
- **Regresyon modellemesi:** `gross` tahmini için basit/çoklu doğrusal regresyon
- **Zaman etkisi:** `year_correct` ile dönemsel trendler
- **Aykırı değer analizi:** `budget/gross` aşırı uçların incelenmesi

---

## 📜 Lisans

Bu çalışma eğitim ve portföy amaçlıdır. Veri setinin lisansı ve kullanım koşulları `movies.csv` kaynağına bağlıdır.
