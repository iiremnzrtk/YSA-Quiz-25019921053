# YSA-Quiz-25019921053 — MNIST El Yazısı Rakam Tanıma (YSA)

## Öğrenci Bilgileri
- **Ad Soyad:** İrem Nisa Öztürk
- **Öğrenci Numarası:** 25019921053
- **Bölüm / Program:** Elektrik ve Otomasyon Bölümü — Yapay Zekâ Operatörlüğü (Bartın Üniversitesi)

## Projenin Adı ve Amacı
Bu çalışmanın amacı, **MNIST** veri seti üzerinde el yazısıyla yazılmış **0–9** arasındaki rakamları sınıflandırabilen bir yapay sinir ağı (YSA) modeli geliştirmek, eğitmek, test etmek ve sonuçlarını görselleştirerek yorumlamaktır.

## Kullanılan Veri Seti
- **Veri Seti:** MNIST (Keras / TensorFlow üzerinden yüklenen standart el yazısı rakam veri seti)
- **Eğitim Seti:** 60.000 adet `28x28` piksel gri tonlamalı görüntü (0–9 etiketli)
- **Test Seti:** 10.000 adet `28x28` piksel gri tonlamalı görüntü (0–9 etiketli)
- **Ön İşleme:** Piksel değerleri `0–255` aralığından `0–1` aralığına normalize edilmiştir (`/ 255.0`).

## Kullanılan Teknolojiler ve Kütüphaneler
- **Python 3**
- **Google Colab**
- **TensorFlow / Keras** (model oluşturma, eğitim ve değerlendirme)
- **NumPy** (dizi işlemleri ve tahmin indeksleme)
- **Matplotlib** (örnek görüntüler, eğitim/kayıp grafikleri ve test tahmin görselleştirme)
- **GitHub** (sürüm kontrolü ve açık kaynak teslim)

## Model Mimarisi ve Eğitim Parametreleri
- **Giriş Katmanı:** `28x28` boyutlu girdi → `Flatten` (784 özellik)
- **Gizli Katmanlar:** En az iki gizli katman (ör. `Dense(256, activation="relu")` ve `Dense(128, activation="relu")`)
- **Çıkış Katmanı:** `Dense(10, activation="softmax")`
- **Optimizer:** Adam
- **Epoch:** 5
- **Batch Size:** 64
- **Kayıp Fonksiyonu (Loss):** `sparse_categorical_crossentropy` (tam sayı etiketler için)
- **Değerlendirme Metriği:** Accuracy

## Eğitim, Test ve Tahmin Sonuçları
- **Model Başarı Oranı (Test Accuracy):** *(Colab çıktısındaki değeri buraya yaz, örn. `%97.80`)*
- **Test Kaybı (Test Loss):** *(Colab çıktısındaki değeri buraya yaz)*
- **Grafikler ve Çıktılar:** Notebook (`.ipynb`) içerisindeki hücre çıktıları ve/veya repo'daki `.png` / `.txt` dosyaları.
- **Test Tahminleri:** Test setinden seçilen 5 görüntü için gerçek etiket, tahmin edilen etiket ve güven skoru notebook çıktısında yer almaktadır.

## Aşama 5 — Sonuçların Yorumlanması

### 1. Görüntüleri neden normalize ettiniz?
Ham piksel değerleri `0–255` aralığındadır. Bu değerleri `0–1` aralığına bölmek; ağırlık güncellemelerinin ölçeğini dengeler, gradyan inişinin daha kararlı ve hızlı yakınsamasını sağlar ve aktivasyon fonksiyonlarının erken aşamada doyuma ulaşma riskini azaltır.

### 2. Çıkış katmanında neden 10 nöron kullandınız?
MNIST veri setinde rakam sınıfları `0, 1, 2, 3, 4, 5, 6, 7, 8, 9` olmak üzere toplam **10 ayrı sınıf** içerir. Çıkış katmanındaki her nöron bu sınıflardan birine karşılık gelen skoru üretir.

### 3. Softmax aktivasyon fonksiyonunun görevi nedir?
Softmax, çıkış katmanındaki ham skorları (logitleri) üstel ve normalize ederek **0–1 arasında değerlere ve toplamı 1 olan bir olasılık dağılımına** dönüştürür. Böylece modelin her rakam için verdiği olasılıklar doğrudan karşılaştırılabilir ve en yüksek olasılığa sahip sınıf tahmin seçilir.

### 4. 60.000 eğitim örneği, 64 batch size ve 5 epoch için iterasyon hesabı
- **1 epoch içerisindeki iterasyon (batch) sayısı:**
  $$\lceil 60.000 / 64 \rceil = 938$$
  *(937 tam batch × 64 = 59.968 örnek; son eksik batch 32 örnek içerir ve işlenir.)*
- **5 epoch toplam iterasyon sayısı:**
  $$938 \times 5 = 4.690$$

### 5. Modelinizin başarı oranı nedir? Performansı artırmak için neler yapılabilir?
- **Başarı Oranı:** *(Colab'da çıkan test doğruluğunu buraya yaz.)*
- **İyileştirme Önerileri:**
  - Uzamsal özellikleri daha iyi yakalamak için tam bağlantılı (Dense) ağ yerine **CNN (`Conv2D` + `MaxPooling2D`)** mimarisine geçmek.
  - Aşırı öğrenmeyi (overfitting) azaltmak için **Dropout** ve **BatchNormalization** katmanları eklemek.
  - Kaydırma, döndürme ve hafif ölçekleme gibi **veri artırma (Data Augmentation)** teknikleri uygulamak.
  - Epoch sayısını, öğrenme oranını (learning rate) ve callback'leri (`EarlyStopping`, `ReduceLROnPlateau`) ayarlamak.
