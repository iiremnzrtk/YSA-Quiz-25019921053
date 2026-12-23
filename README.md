```markdown
<div align="center">

# 🧠✨ MNIST El Yazısı Rakam Tanıma (YSA) ✨🔢

**Yapay Sinir Ağları ile 0–9 Rakam Sınıflandırma • Bartın Üniversitesi Quiz Çalışması**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow%20%2F%20Keras-Deep%20Learning-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Array%20Engine-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)
![Status](https://img.shields.io/badge/Repo-Public%20%7C%20Quiz%20Submission-10B981?style=for-the-badge)

</div>

---

## 👩‍💻 Öğrenci & Proje Künyesi

| Alan | Bilgi |
| :--- | :--- |
| **Ad Soyad** | İrem Nisa Öztürk |
| **Öğrenci Numarası** | `25019921053` |
| **Bölüm / Program** | Elektrik ve Otomasyon Bölümü — Yapay Zekâ Operatörlüğü |
| **Kurum** | Bartın Üniversitesi |
| **Repository** | `YSA-Quiz-25019921053` |

---

## 🎯 Projenin Amacı

Bu projede, el yazısıyla yazılmış rakamların bulunduğu **MNIST** veri seti kullanılarak **0–9** arasındaki sınıfları tanıyabilen bir **Yapay Sinir Ağı (YSA)** modeli geliştirilmiştir. Çalışma; veri hazırlığı, normalizasyon, çok katmanlı mimari kurgusu, eğitim, görselleştirme ve sonuç yorumlama adımlarının tamamını kapsar.

---

## 🗺️ Çalışma Akışı

```mermaid
flowchart LR
    A["📥 MNIST Yükle\n(60k Train / 10k Test)"] --> B["🎨 Normalizasyon\n(0-255 → 0-1)"]
    B --> C["🧩 Flatten\n(28×28 → 784)"]
    C --> D["⚡ Dense + ReLU\n(Gizli Katmanlar)"]
    D --> E["🎯 Dense + Softmax\n(10 Sınıf Olasılığı)"]
    E --> F["📊 Test & Grafikler\n(Accuracy / Loss)"]

```

---

## 📦 Veri Seti Özeti

* **Eğitim Seti:** `60.000` adet `28×28` gri tonlamalı görüntü
* **Test Seti:** `10.000` adet `28×28` gri tonlamalı görüntü
* **Etiket Aralığı:** `0, 1, 2, 3, 4, 5, 6, 7, 8, 9`
* **Ön İşleme:** Piksel değerleri `[0, 255]` aralığından `[0.0, 1.0]` aralığına ölçeklenmiştir.

---

## 🛠️ Kullanılan Teknolojiler & Kütüphaneler

| Katman | Araç / Kütüphane | Görevi |
| --- | --- | --- |
| **Ortam** | Google Colab | Kod yürütme ve çıktı alma |
| **Modelleme** | TensorFlow / Keras | Katmanlı YSA kurgusu ve eğitim |
| **Sayısal İşlem** | NumPy | Matris işlemleri ve `argmax` tahmini |
| **Görselleştirme** | Matplotlib | Örnek kareler, eğitim eğrileri ve tahminler |
| **Paylaşım** | GitHub | Kod, dokümantasyon ve teslim |

---

## 🏗️ Model Mimarisi ve Eğitim Parametreleri

| Bileşen | Ayar / Değer |
| --- | --- |
| **Giriş Katmanı** | `28×28` → `Flatten` (784 nöron) |
| **Gizli Katman 1** | `Dense(256, activation="relu")` |
| **Gizli Katman 2** | `Dense(128, activation="relu")` |
| **Çıkış Katmanı** | `Dense(10, activation="softmax")` |
| **Optimizer** | `Adam` |
| **Epoch** | `5` |
| **Batch Size** | `64` |
| **Loss Fonksiyonu** | `sparse_categorical_crossentropy` |
| **Metrik** | `accuracy` |

---

## 📈 Eğitim, Test ve Görsel Çıktılar

> 💡 **Not:** Aşağıdaki doğruluk ve kayıp satırlarını Colab çıktındaki gerçek değerlerle güncelleyebilirsin.

* **Test Doğruluğu (Accuracy):** Colab çıktısındaki test doğruluk yüzdesi
* **Test Kaybı (Loss):** Colab çıktısındaki test kayıp değeri
* **Notebook:** `mnist_ysa.ipynb` (tüm hücre ve çıktılar)
* **Görseller (repo’ya yüklendiyse):**
* `ornek_goruntuler.png` — Eğitim setinden 5 örnek ve etiketleri
* `egitim_grafikleri.png` — Epoch bazlı doğruluk ve kayıp eğrileri
* `test_tahminleri.png` — Test setinden 5 tahmin karşılaştırması



---

## 💬 Aşama 5 — Sonuçların Yorumlanması

### 1️⃣ Görüntüleri neden normalize ettiniz?

Piksel değerlerini `0–255` aralığından `0–1` aralığına çekmek; gradyan inişinin daha dengeli ve kararlı ilerlemesini sağlar, ağırlık güncellemelerinde ölçek farklarını azaltır ve aktivasyonların erken doyuma ulaşmasını engeller.

### 2️⃣ Çıkış katmanında neden 10 nöron kullandınız?

MNIST problemi `0–9` arası **10 ayrı rakam sınıfından** oluştuğu için her sınıfın puanını ayrı bir ünitede temsil etmek amacıyla 10 çıkış nöronu kullanılır.

### 3️⃣ Softmax aktivasyon fonksiyonunun görevi nedir?

Çıkış katmanındaki ham skorları (logitleri) üstel ve normalize ederek **toplamı 1 olan olasılık dağılımına** çevirir; böylece en yüksek olasılığa sahip rakam doğrudan tahmin olarak seçilir.

### 4️⃣ 60.000 eğitim örneği, 64 batch size ve 5 epoch için iterasyon hesabı

* **1 Epoch iterasyon sayısı:** `938` (937 tam batch × 64 = 59.968; son eksik batch 32 örnek içerir ve işlenir)
* **5 Epoch toplam iterasyon sayısı:** `4.690` (938 × 5)

### 5️⃣ Modelinizin başarı oranı nedir? Performansı artırmak için neler yapılabilir?

* **Başarı Oranı:** Colab test çıktısındaki doğruluk oranı.
* **İyileştirme Fikirleri:**
* Uzamsal desenleri daha güçlü yakalamak için **CNN (`Conv2D` + `MaxPooling2D`)** mimarisine geçmek.
* Aşırı öğrenmeyi sınırlamak için **Dropout** ve **BatchNormalization** eklemek.
* Döndürme, kaydırma ve hafif ölçekleme ile **Data Augmentation** uygulamak.
* **Learning rate** ve `ReduceLROnPlateau` / `EarlyStopping` stratejilerini denemek.



---

💜 *Bartın Üniversitesi — Yapay Zekâ Operatörlüğü Quiz Teslimi* 💜
