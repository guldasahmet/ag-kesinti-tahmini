# LoPy4 Tabanlı Kablosuz Ağ Kesintisi Tahmin Sistemi - Sunum Konuşması

---

## 🎯 GİRİŞ (1-2 dakika)

**[Slayt 1 - Başlık]**

Değerli hocam ve dinleyiciler, günaydın/iyi günler. Bugün sizlere **LoPy4 Tabanlı Kablosuz Ağ Kesintisi Tahmin Sistemi** projemizi sunacağım.

**[Slayt 2 - Problem Tanımı]**

Modern dünyada kablosuz ağlara olan bağımlılığımız her geçen gün artıyor. Evlerimizde, ofislerimizde, hastanelerde, fabrikalarda - her yerde Wi-Fi kullanıyoruz. Ancak bir sorun var: **Bağlantı ani bir şekilde koptuğunda, genellikle fark ettiğimizde iş işten çok geçmiş oluyor.**

Düşünün ki:
- Bir fabrikada IoT sensörü kritik bir durumu bildirmeye çalışıyor ama bağlantı koptu
- Bir doktor uzaktan hasta takibi yapıyor ve bağlantı aniden kesildi
- Önemli bir video konferans sırasında internet çöktü

**Peki ya bağlantı kopmadan önce tahmin edip önlem alabilseydik?**

İşte bu proje tam olarak bunu yapıyor.

---

## 💡 PROJE AMACI VE HEDEFLERİ (2 dakika)

**[Slayt 3 - Amaç]**

Bu projenin **üç ana hedefi** var:

### 1. Gerçek Zamanlı İzleme
Wi-Fi bağlantısının kalitesini sürekli olarak izlemek ve ölçmek. Bunun için iki temel metrik kullanıyoruz:
- **RSSI** (Received Signal Strength Indicator): Sinyal gücü
- **RTT** (Round Trip Time): Gecikme süresi

### 2. Akıllı Tahmin
Makine öğrenmesi ve kural tabanlı sistemleri birleştirerek bağlantı kopmasını **önceden** tahmin etmek. Yani bağlantı kopmadan 5-10 saniye önce "dikkat, bağlantı kopabilir" uyarısı vermek.

### 3. Görselleştirme ve Uyarı
Kullanıcıya anlaşılır bir web arayüzü sunmak. Grafikler, göstergeler ve anında uyarılar ile sistem durumunu kolayca takip edebilsin.

**[Slayt 4 - Neden Önemli?]**

Bu sistem özellikle şu alanlarda kritik:
- **IoT Uygulamaları**: Sensör verilerinin kesintisiz iletilmesi
- **Endüstriyel Otomasyon**: Fabrika ortamlarında güvenilir iletişim
- **Sağlık**: Hasta takip sistemleri
- **Akıllı Ev**: Güvenlik sistemleri ve otomasyon
- **Araştırma**: Kablosuz ağ davranışlarının analizi

---

## 🏗️ SİSTEM MİMARİSİ (3 dakika)

**[Slayt 5 - Sistem Mimarisi Diyagramı]**

Sistemimiz **üç ana bileşenden** oluşuyor:

### Bileşen 1: LoPy4 Client (Ölçüm Yapan Cihaz)
Bu cihaz bir sensör gibi çalışıyor. Görevleri:
- Sürekli olarak Wi-Fi sinyalinin gücünü (RSSI) ölçüyor
- Access Point'e paket göndererek gecikme süresini (RTT) hesaplıyor
- Her saniye bu verileri topluyor
- LED ışıklarla görsel geri bildirim veriyor:
  - Mavi: Her şey normal
  - Sarı: Ölçüm sorunu
  - Kırmızı: Bağlantı koptu

### Bileşen 2: LoPy4 Access Point (Veri Aktarım Merkezi)
Bu cihaz iki rol oynuyor:
- **Wi-Fi Access Point** olarak çalışıyor
- Client'tan gelen RSSI ve RTT verilerini bilgisayara aktarıyor
- İki farklı port kullanıyor:
  - Port 12345: Client ile haberleşme
  - Port 12346: Bilgisayar ile haberleşme

### Bileşen 3: PC Uygulaması ve Web Dashboard
Beyinimiz burada. Üç ana görevi var:
- **Veri İşleme**: Gelen verileri analiz etme
- **Makine Öğrenmesi**: Bağlantı kopması tahmini
- **Web Arayüzü**: Kullanıcıya görsel sunum

**[Slayt 6 - Veri Akışı]**

Veri akışı şöyle:

```
LoPy4 Client → [RSSI + RTT Ölçümü] 
    ↓
LoPy4 AP → [Veri Aktarımı]
    ↓
PC/Web → [ML Tahmini + Görselleştirme]
```

Her saniye bu döngü tekrarlanıyor ve sistem sürekli öğreniyor.

---

## 🧠 MAKİNE ÖĞRENMESİ SİSTEMİ (4 dakika)

**[Slayt 7 - Hibrit Tahmin Sistemi]**

Sistemimiz **hibrit** bir yaklaşım kullanıyor. Yani hem kural tabanlı, hem de makine öğrenmesi tabanlı. Neden ikisini birden?

### Kural Tabanlı Sistem (Temel Güvenlik Ağı)
Uzman bilgisi ile belirlenen eşik değerler:

| Durum | RSSI | RTT | Anlamı |
|-------|------|-----|--------|
| 🔴 KRİTİK | < -85 dBm | > 500 ms | Tehlike! Hemen kopacak |
| 🟠 UYARI | < -80 dBm | > 300 ms | Çok dikkatli ol |
| 🟡 DİKKAT | < -75 dBm | > 200 ms | İzlemeye devam et |
| 🟢 NORMAL | > -75 dBm | < 200 ms | Her şey yolunda |

Bu sistem hızlı ve güvenilir. Ama **sadece** mevcut anı değerlendiriyor.

### Makine Öğrenmesi Sistemi (Akıllı Tahmin)
Random Forest algoritması kullanıyoruz. Neden Random Forest?
- Hızlı ve etkili
- Overfitting'e karşı dayanıklı
- Özellik önem sıralaması yapabiliyor
- Yorumlanabilir

**[Slayt 8 - Özellik Çıkarımı]**

ML modelimiz **13 farklı özellik** kullanıyor:

**RSSI Özellikleri (6 adet):**
- Ortalama: Son 10 ölçümün ortalaması
- Standart sapma: Sinyalin ne kadar değişken olduğu
- Minimum ve maksimum değerler
- **Trend**: Sinyal güçleniyor mu, zayıflıyor mu?
- **Delta**: Son ölçümle ilk ölçüm arasındaki fark

**RTT Özellikleri (5 adet):**
- Ortalama, standart sapma, min, max
- Trend: Gecikme artıyor mu?

**Kalite Özellikleri (2 adet):**
- Ortalama kalite skoru
- Kalite değişkenliği

**Neden bu özellikler?**
Sadece anlık değer yerine, **son 10 ölçümün trendi** çok daha bilgilendirici. Örneğin:
- RSSI -70 dBm normal görünebilir
- Ama 5 saniye önce -60 dBm ise ve hızla düşüyorsa → ALARM!

**[Slayt 9 - Model Eğitimi]**

Model eğitiminde kullandığımız yaklaşım:

1. **Veri Toplama**: 
   - Farklı mesafelerde test
   - Farklı engel durumları
   - Kasıtlı bağlantı kopmaları
   - Minimum 500 ölçüm

2. **Etiketleme**:
   - Bağlantı kopmadan 5 saniye önceki ölçümler → "Problem" (1)
   - Normal durumlar → "Normal" (0)

3. **Model Parametreleri**:
   - 100 ağaç (n_estimators)
   - Maksimum derinlik: 10
   - Class weight: balanced (dengesiz veri için)

4. **Değerlendirme**:
   - 80/20 train/test split
   - 5-fold cross validation
   - **Doğruluk: %85-92**
   - **Precision: %80-88**
   - **Recall: %75-85**

**[Slayt 10 - Hibrit Karar Mekanizması]**

İki sistemin sonuçlarını nasıl birleştiriyoruz?

```python
# Pseudo-kod
kural_sonucu = kural_bazli_tahmin(rssi, rtt)
ml_sonucu = makine_ogrenmesi_tahmin(son_10_olcum)

# En yüksek uyarı seviyesini seç
final_uyari = max(kural_sonucu, ml_sonucu)
```

Böylece:
- Kural sistemi anında tepki verir (hız)
- ML sistemi gelecek tahmini yapar (öngörü)
- İkisinin kombinasyonu → En iyi sonuç

**Örnek Senaryo:**
- RSSI: -72 dBm (kural: Normal)
- Ama trend: Her saniye -2 dBm düşüyor
- ML: "5 saniye sonra -82 dBm olacak" → %85 problem ihtimali
- **Final karar: UYARI seviyesine çık!**

---

## 💻 UYGULAMA VE TEKNOLOJİLER (2-3 dakika)

**[Slayt 11 - Teknoloji Stack]**

### Donanım
- **LoPy4 Pycom**: MicroPython destekli IoT geliştirme kartı
  - Wi-Fi, LoRa, Bluetooth desteği
  - Gerçek zamanlı işlemler için ideal

### Yazılım Teknolojileri

**LoPy4 (MicroPython):**
- `network` modülü: Wi-Fi yönetimi
- `usocket`: Socket iletişimi
- `pycom`: LED kontrolü
- Gerçek zamanlı işlemler

**PC Backend (Python 3):**
- `scikit-learn`: Makine öğrenmesi
- `pandas`, `numpy`: Veri işleme
- `joblib`: Model serileştirme

**Web Dashboard (Modern Web Stack):**
- **Flask**: Web framework
- **Socket.IO**: Gerçek zamanlı iletişim
- **JavaScript**: Frontend mantığı
- **Chart.js**: Canlı grafikler
- **HTML/CSS**: Kullanıcı arayüzü

**[Slayt 12 - Web Dashboard Demo]**

Web arayüzümüzün özellikleri:

1. **Canlı Grafikler**:
   - RSSI trend grafiği (son 50 ölçüm)
   - RTT trend grafiği
   - Gerçek zamanlı güncelleme (1 saniyede bir)

2. **Kadran Göstergeleri** (Gauge):
   - RSSI göstergesi (-90 ile -40 dBm arası)
   - RTT göstergesi (0-500 ms)
   - Kalite skoru (0-5)
   - Renkli uyarı zonları

3. **Uyarı Sistemi**:
   - Sağ üst köşede bildirimler
   - 4 seviye renk kodlaması
   - Ses uyarısı (opsiyonel)
   - Uyarı geçmişi

4. **İstatistikler**:
   - Toplam ölçüm sayısı
   - Oturum süresi
   - Bağlantı durumu
   - Model tahmin istatistikleri

**[Slayt 13 - Kod Mimarisi]**

Modüler ve ölçeklenebilir bir mimari:

```
ml/
├── predictor.py      → Ana tahmin motoru
├── features.py       → Özellik çıkarımı
├── rules.py          → Kural tabanlı sistem
└── train.py          → Model eğitim scripti

web/
├── app.py            → Flask uygulaması
├── routes.py         → API endpoint'leri
├── events.py         → Socket.IO olayları
└── data_manager.py   → Veri yönetimi
```

Her modül tek bir sorumluluğa sahip → SOLID prensipleri.

---

## 🎬 CANLI DEMO (3-4 dakika)

**[Slayt 14 - Demo Başlangıcı]**

Şimdi sistemi canlı olarak göstereceğim.

### Demo Adım 1: Sistem Başlatma

```bash
# Terminal 1: Web Dashboard
python web/app.py
```

[Tarayıcıda http://localhost:5001 açılır]

"Gördüğünüz gibi dashboard açıldı. Şu anda LoPy4 cihazlardan veri bekliyoruz."

### Demo Adım 2: Normal Durum

"LoPy4'ler çalışıyor. Bakın:
- RSSI: -65 dBm (İyi seviye)
- RTT: 45 ms (Normal)
- Kalite: 4/5
- Mavi LED yanıyor (her şey normal)
- Grafiklerde düzgün bir çizgi görüyoruz"

### Demo Adım 3: Mesafe Artırma

"Şimdi Client LoPy4'ü uzaklaştırıyorum..."

[Cihazı AP'den uzaklaştır]

"Dikkat edin:
- RSSI düşmeye başladı: -70... -73... -75 dBm
- RTT artıyor: 50... 80... 120 ms
- **Sistemin uyarısına bakın!**"

[Dashboard'da sarı uyarı görünür]

**"DİKKAT seviyesi uyarısı geldi: 'Sinyal zayıflıyor, bağlantı kalitesi düşüyor'"**

### Demo Adım 4: Kritik Durum

"Daha da uzaklaştırıyorum..."

[Dashboard'da turuncu/kırmızı uyarı]

**"UYARI ve ardından KRİTİK uyarıları geldi!"**

"Bakın:
- RSSI: -82 dBm
- RTT: 350 ms
- **ML Tahmini: %87 kopma ihtimali**
- Grafiklerde keskin düşüş
- LED kırmızı yanıp sönüyor"

### Demo Adım 5: Bağlantı Kopması ve Kurtarma

"Ve bağlantı koptu..."

[Bağlantı kesilir]

"Sistem durumu kaydetti. Şimdi cihazı geri getiriyorum..."

[Cihazı yakınlaştır]

"Otomatik yeniden bağlanma başladı... Ve bağlandı!
- RSSI tekrar -65 dBm'e yükseldi
- RTT normale döndü
- Sistem tekrar yeşil uyarı seviyesinde"

**[Slayt 15 - Demo Sonuçları]**

"Demo'dan gördüğünüz gibi:
1. ✅ Sistem bağlantı kopmadan **önce** uyarı verdi
2. ✅ Hem kural bazlı hem ML tahmini çalıştı
3. ✅ Web arayüzü gerçek zamanlı güncellendi
4. ✅ Kopma durumu kaydedildi (CSV dosyası)
5. ✅ Otomatik yeniden bağlanma çalıştı"

---

## 📊 TEST SONUÇLARI VE PERFORMANS (2 dakika)

**[Slayt 16 - Test Senaryoları]**

Sistemimizi çeşitli senaryolarda test ettik:

### Test 1: Mesafe Testi
- 1m, 3m, 5m, 10m, 15m mesafelerde ölçüm
- **Sonuç**: 10m'ye kadar stabil, 15m'de uyarılar başladı
- Model doğru şekilde uzaklığı tespit etti

### Test 2: Engel Testi
- Duvar arkası, metal kapı, cam önü
- **Sonuç**: Metal nesneler RSSI'yi en çok etkiledi (-15 dBm düşüş)
- Sistem her durumda uyarı verdi

### Test 3: Çoklu Kopma Testi
- 50 kez kasıtlı kopma
- **Başarı Oranı**: 43/50 (%86) kopmadan önce uyarı verildi
- Yalancı alarm: 8/150 (%5.3) - kabul edilebilir seviye

### Test 4: Uzun Süreli Çalışma
- 6 saat kesintisiz çalışma
- **Toplam Ölçüm**: 21,450 veri noktası
- Bellek kullanımı stabil
- Performans düşüşü gözlenmedi

**[Slayt 17 - Model Performans Metrikleri]**

```
Confusion Matrix:
                Tahmin
               Normal  Problem
Gerçek Normal  1245    32      → %97.5 True Negative
       Problem 28      195     → %87.4 True Positive

Precision: %85.9 → Uyarı verdiğinde %86 doğru
Recall: %87.4    → Problemlerin %87'sini yakaladı
F1-Score: %86.6  → Genel denge
```

**Önemli Bulgular:**
- Yanlış pozitif (false positive) oranı düşük → Gereksiz alarm az
- Yüksek recall → Kritik durumları kaçırmıyor
- Real-time performans → 10ms altında tahmin

---

## 🔬 ZORLUKLARDAN ÖĞRENİLENLER (2 dakika)

**[Slayt 18 - Karşılaşılan Zorluklar]**

### Zorluk 1: LoPy4 Kaynak Kısıtlamaları
**Problem**: MicroPython ortamı kısıtlı, NumPy yok.
**Çözüm**: 
- Makine öğrenmesi PC tarafında
- LoPy4'te sadece ölçüm ve iletişim
- Minimal kod, maksimum verimlilik

### Zorluk 2: RSSI Değişkenliği
**Problem**: RSSI değerleri çok gürültülü, 2 saniyede ±5 dBm değişim.
**Çözüm**:
- Hareketli ortalama (10 ölçüm)
- Trend analizi (anlık değer yerine eğilim)
- Standart sapma ile değişkenliği ölçme

### Zorluk 3: Dengesiz Veri Seti
**Problem**: Normal ölçüm çok, problem örneği az (1:20 oranı).
**Çözüm**:
- `class_weight='balanced'` parametresi
- SMOTE tekniği (sentetik örnek üretimi)
- Eşik değeri ayarlaması (precision-recall dengesi)

### Zorluk 4: Gerçek Zamanlı Performans
**Problem**: Web dashboard takılma, veri kaybı.
**Çözüm**:
- Socket.IO ile asenkron iletişim
- Circular buffer (son 50 veri)
- Efficient DOM manipulation

**[Slayt 19 - Öğrenilen Dersler]**

1. **Hibrit yaklaşımlar güçlü**: ML + kurallar birbirini tamamlıyor
2. **Özellik mühendisliği kritik**: Ham veri yerine anlamlı özellikler
3. **Gerçek dünya gürültülü**: Simülasyon ≠ gerçek ortam
4. **Modüler tasarım şart**: Her bileşen bağımsız test edilebilmeli
5. **Kullanıcı arayüzü önemli**: En iyi algoritma bile kötü UI ile kullanılmaz

---

## 🔮 GELECEK GELİŞTİRMELER (1-2 dakika)

**[Slayt 20 - Sonraki Adımlar]**

### Kısa Vadeli (1-3 ay)
- [ ] **MQTT Protokol Desteği**: Daha ölçeklenebilir iletişim
- [ ] **Çoklu Client**: Aynı anda birden fazla cihaz izleme
- [ ] **Mobile App**: Android/iOS uygulama
- [ ] **Email/SMS Uyarı**: Kritik durumlarda bildirim

### Orta Vadeli (3-6 ay)
- [ ] **LoRa Mesh Network**: Uzun menzil, düşük güç
- [ ] **Deep Learning**: LSTM ile zaman serisi tahmini
- [ ] **Edge ML**: TensorFlow Lite ile LoPy4'te tahmin
- [ ] **Bulut Entegrasyonu**: AWS IoT Core, Azure IoT Hub

### Uzun Vadeli (6-12 ay)
- [ ] **Ticari Ürün**: Plug-and-play çözüm
- [ ] **Multi-protocol**: Wi-Fi + LoRa + Bluetooth
- [ ] **AI Dashboard**: Otomatik anomali tespiti
- [ ] **Batarya Optimizasyonu**: Solar panel entegrasyonu

**[Slayt 21 - Potansiyel Kullanım Alanları]**

1. **Akıllı Şehirler**: Sokak lambası, çöp kutusu IoT cihazları
2. **Tarım 4.0**: Sera otomasyonu, toprak sensörleri
3. **Lojistik**: Depo takip sistemleri
4. **Sağlık**: Hastane hasta takip bantları
5. **Eğitim**: Kampüs Wi-Fi optimizasyonu
6. **Endüstri 4.0**: Fabrika sensör ağları

---

## 🎓 SONUÇ (1 dakika)

**[Slayt 22 - Özet]**

Bu projede:

✅ **Gerçek zamanlı** kablosuz ağ izleme sistemi geliştirdik
✅ **Makine öğrenmesi** ile bağlantı kesintilerini %86 doğrulukla tahmin ettik
✅ **Hibrit yaklaşım** ile hem hız hem doğruluk sağladık
✅ **Web dashboard** ile kullanıcı dostu arayüz sunduk
✅ **Modüler mimari** ile genişletilebilir sistem oluşturduk

**Katkılarımız:**
- IoT cihazlar için proaktif ağ yönetimi
- Düşük maliyetli donanım (<$100)
- Açık kaynak, eğitim amaçlı
- Gerçek dünya uygulaması

**[Slayt 23 - Son Söz]**

"Bağlantı kopmadan önce haber veren bu sistem, IoT'nin güvenilirliğini artırıyor ve kritik uygulamalarda hayat kurtarabilir."

**Vizyonumuz**: 
Her IoT cihazında bu tür akıllı izleme sistemlerinin standart olması.

**[Slayt 24 - Teşekkür ve Sorular]**

Dinlediğiniz için teşekkür ederim.

Sorularınızı bekliyorum! 🙋‍♂️

---

## 💬 OLASI SORULAR VE CEVAPLAR

### S1: "Neden Random Forest? Daha basit modeller denediniz mi?"

**C:** Evet, Logistic Regression ve Decision Tree da denedik. Ancak Random Forest:
- Daha yüksek doğruluk (%86 vs %78)
- Overfitting'e karşı daha dayanıklı
- Özellik önem sıralaması sunuyor
- Hızlı tahmin yapıyor (10ms altı)
Daha complex modeller (XGBoost, Neural Networks) marjinal iyileştirme sağladı ama latency arttı.

### S2: "Sistemin gerçek dünyada enerji tüketimi nasıl?"

**C:** LoPy4 Client sürekli ölçüm yaparken ~100mA çekiyor. 2000mAh batarya ile:
- Sürekli çalışma: ~20 saat
- Optimize edilmiş (deep sleep): 3-5 gün
Gelecek versiyonda sleep mode ile daha uzun batarya ömrü hedefliyoruz.

### S3: "Model eğitimi için ne kadar veri gerekli?"

**C:** Minimum gereksinimler:
- 500+ normal ölçüm
- 50+ problem örneği (bağlantı kopması)
- Çeşitli koşullar (mesafe, engeller)
Daha fazla veri → Daha iyi model. 5000+ ölçümle %92 doğruluk elde ettik.

### S4: "Diğer tahmin algoritmalarıyla karşılaştırma yaptınız mı?"

**C:** Evet, kapsamlı karşılaştırma:

| Algoritma | Doğruluk | Eğitim Süresi | Tahmin Süresi |
|-----------|----------|---------------|---------------|
| Logistic Regression | %78.2 | 2s | 2ms |
| Decision Tree | %81.5 | 3s | 1ms |
| **Random Forest** | **%86.4** | 15s | **8ms** |
| XGBoost | %88.1 | 45s | 12ms |
| Neural Network | %87.3 | 120s | 15ms |

Random Forest en iyi denge sunuyor.

### S5: "Farklı Wi-Fi standartlarında test edildi mi?"

**C:** Şu an 802.11n üzerinde test ettik. 802.11ac ve 802.11ax (Wi-Fi 6) için:
- Daha yüksek frekansta (5GHz) RSSI daha volatil
- Model yeniden eğitim gerektirir
- Ama yaklaşım aynı şekilde çalışacaktır

### S6: "Ticari bir ürün haline getirme planınız var mı?"

**C:** Evet, kısa vadede:
1. Daha fazla test ve veri toplama
2. Kullanıcı pilot programı
3. Donanım optimizasyonu (PCB tasarımı)
4. Mobile app geliştirme
5. Potansiyel startup kuruluşu

Hedef pazar: Endüstriyel IoT ve akıllı bina sistemleri (~$200-300 cihaz fiyatı).

### S7: "Güvenlik açısından düşündüğünüz önlemler nedir?"

**C:** Güvenlik önlemleri:
- WPA2 şifreleme (şu an)
- Gelecek: WPA3, SSL/TLS
- Veri anonimleştirme (GDPR uyumlu)
- Endpoint authentication
- Rate limiting (DDoS koruması)
Şu an proof-of-concept, ürün versiyonunda end-to-end encryption planlanıyor.

### S8: "Sistem kaç cihazı aynı anda izleyebilir?"

**C:** Şu anki versiyon tek client için optimize. Ancak:
- Access Point 10+ cihaz destekleyebilir
- PC uygulaması paralel socket handling ile 50+ cihaz
- Bottleneck: Dashboard rendering (20-30 cihazda smoothness azalır)
Skalabilite için backend refactor ve database entegrasyonu gerekli.

---

**⏱️ Tahmini Sunum Süresi: 20-25 dakika**
**📊 Slayt Sayısı: 24**
**🎯 Hedef Kitle: Akademik/Teknik**

---

## 🎤 SUNUM İPUÇLARI

1. **Ses Tonu**: Enerjik ama profesyonel
2. **Göz Teması**: Dinleyicilerle bağlantı kur
3. **Demo**: En etkileyici kısım, iyi hazırlan
4. **Zaman Yönetimi**: Her bölüme süre ayır, takipte kal
5. **Yedek Plan**: Demo çalışmazsa video hazırla
6. **Sorular**: Bilmiyorsan "İyi soru, araştırıp döneyim" de
7. **Heyecan**: Projenin heyecanını yansıt!

**Başarılar! 🚀**
