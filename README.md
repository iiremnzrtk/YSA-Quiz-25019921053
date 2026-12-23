# 🔢 MNIST El Yazısı Rakam Tanıma (YSA Quiz)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 👤 Öğrenci Bilgileri

| Bilgi | Değer |
| :--- | :--- |
| **Ad Soyad** | `[Adın Soyadın]` |
| **Öğrenci Numarası** | `[Öğrenci Numaran]` |

---

## 🎯 Projenin Adı ve Amacı

**Proje Adı:** MNIST Veri Seti ile El Yazısı Rakam Tanıma  
**Amaç:** Yapay Sinir Ağı (YSA) modeli geliştirerek 0–9 arasındaki el yazısıyla yazılmış rakam görüntülerini doğru şekilde sınıflandırmak, modelin eğitim/test performansını görselleştirmek ve sonuçları yorumlamaktır.

---

## 📊 Kullanılan Veri Seti

- **Veri Seti:** MNIST (Modified National Institute of Standards and Technology)
- **Eğitim Verisi:** 60.000 adet 28×28 piksel gri tonlamalı rakam görüntüsü
- **Test Verisi:** 10.000 adet 28×28 piksel gri tonlamalı rakam görüntüsü
- **Sınıf Sayısı:** 10 (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)

---

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler

- **Python** – Programlama dili
- **TensorFlow / Keras** – Yapay sinir ağı modelinin oluşturulması, eğitilmesi ve değerlendirilmesi
- **NumPy** – Sayısal işlemler ve tahmin dizilerinin işlenmesi
- **Matplotlib** – Örnek görüntülerin, eğitim grafiklerinin ve tahmin sonuçlarının görselleştirilmesi

---

## 🧠 Model Mimarisi ve Eğitim Parametreleri

### Katman Yapısı
| Katman | Türü | Çıkış Boyutu | Aktivasyon Fonksiyonu |
| :--- | :--- | :--- | :--- |
| Giriş Katmanı | `Flatten` | 784 | - |
| 1. Gizli Katman | `Dense` | 128 | ReLU |
| 2. Gizli Katman | `Dense` | 64 | ReLU |
| Çıkış Katmanı | `Dense` | 10 | Softmax |

### Eğitim Parametreleri
| Parametre | Değer |
| :--- | :--- |
| **Optimizer** | Adam |
| **Loss Function** | `sparse_categorical_crossentropy` |
| **Değerlendirme Metriği** | Accuracy |
| **Epoch** | 5 |
| **Batch Size** | 64 |

---

## 📈 Eğitim ve Test Sonuçları

| Metrik | Değer |
| :--- | :--- |
| **Test Kaybı (Test Loss)** | `[Örn: 0.0812]` |
| **Test Doğruluğu (Test Accuracy)** | `[Örn: %97.65]` |

### Görseller

#### 1. Veri Setinden Örnek Görüntüler
![Örnek Görüntüler](ornek_goruntuler.png)

#### 2. Eğitim ve Doğrulama Doğruluk / Kayıp Grafikleri
![Eğitim Grafikleri](egitim_grafikleri.png)

#### 3. Test Verisi Üzerinden Örnek Tahmin Sonuçları
![Tahmin Sonuçları](tahmin_sonuclari.png)

---

## 💬 Aşama 5 – Soruların Cevapları

### 1. Görüntüleri neden normalize ettiniz?
Görüntülerdeki piksel değerleri başlangıçta `0` ile `255` arasındadır. Bu değerleri `255.0` ile bölerek `[0, 1]` aralığına çekmek (normalize etmek), gradyan inişi (gradient descent) algoritmasının daha hızlı ve kararlı yakınsamasını sağlar. Ayrıca büyük giriş değerlerinin ağırlık güncellemelerinde dengesizliğe yol açmasını önler.

### 2. Çıkış katmanında neden 10 nöron kullandınız?
MNIST veri setinde `0`'dan `9`'a kadar toplam **10 farklı rakam sınıfı** bulunmaktadır. Çok sınıflı sınıflandırma problemlerinde her sınıfı temsil eden ayrı bir çıkış nöronu gerektiği için çıkış katmanında 10 nöron kullanılmıştır.

### 3. Softmax aktivasyon fonksiyonunun görevi nedir?
Softmax, çıkış katmanından gelen ham skorları (logit değerlerini) `0` ile `1` arasında olasılık değerlerine dönüştürür ve tüm çıkış nöronlarının toplamının `1` olmasını sağlar. Böylece modelin çıktısı her rakam sınıfı için bir olasılık dağılımı olarak yorumlanır ve en yüksek olasılığa sahip sınıf tahmin olarak seçilir.

### 4. 60.000 eğitim örneği, 64 batch size ve 5 epoch için bir epoch içerisindeki ve toplam iterasyon sayısını hesaplayınız.
*(Son eksik batch'in de işlendiği kabul edilmiştir.)*
- **1 epoch içerisindeki iterasyon sayısı:**  
  `60.000 / 64 = 937,5` → Son eksik batch (32 örnek) de işlendiği için yukarı yuvarlanır: **938 iterasyon**
- **5 epoch toplam iterasyon sayısı:**  
  `938 × 5 =` **4.690 iterasyon**

### 5. Modelinizin başarı oranı nedir? Modelinizin performansını artırmak için neler yapılabilir?
Modelin test veri seti üzerindeki başarı oranı **`[Örn: %97.65]`** olarak elde edilmiştir. Performansı daha da artırmak için:
- Epoch sayısı artırılabilir.
- Gizli katman sayısı veya nöron sayıları artırılabilir.
- Aşırı öğrenmeyi (overfitting) azaltmak için `Dropout` veya `BatchNormalization` katmanları eklenebilir.
- Görüntü işleme problemlerinde uzamsal özellikleri daha iyi yakalayan **Evrişimli Sinir Ağları (CNN)** kullanılabilir.
- Veri artırma (Data Augmentation) ve öğrenme oranı (learning rate) ayarı yapılabilir.
