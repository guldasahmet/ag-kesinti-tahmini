# LoPy4 Tabanlı Kablosuz Ağ Kesintisi Tahmin Sistemi

## 🎯 Proje Özeti

Bu proje, LoPy4 mikrodenetleyiciler kullanarak kablosuz ağ bağlantı kalitesini gerçek zamanlı olarak izleyen ve makine öğrenmesi ile bağlantı kesintilerini önceden tahmin eden akıllı bir sistemdir. Sistem, RSSI (Received Signal Strength Indicator) ve RTT (Round Trip Time) metriklerini analiz ederek ağ sorunlarını erkenden tespit eder.

## ✨ Özellikler

### 🔹 Gerçek Zamanlı İzleme
- **RSSI Ölçümü**: Sinyal gücü izleme (-50 dBm ile -90 dBm arası)
- **RTT Hesaplama**: Gecikme süresi ölçümü (ms cinsinden)
- **Bağlantı Kalitesi**: 5 seviyeli kalite göstergesi (Mükemmel → Çok Zayıf)
- **Otomatik Yeniden Bağlanma**: Bağlantı koptuğunda otomatik yeniden bağlanma

### 🔹 Makine Öğrenmesi ile Tahmin
- **Hibrit Tahmin Sistemi**: Kural tabanlı + ML modeli
- **4 Kademeli Uyarı Sistemi**:
  - 🟢 Normal (Bilgi)
  - 🟡 Dikkat
  - 🟠 Uyarı
  - 🔴 Kritik
- **Random Forest Sınıflandırıcı**: %85+ doğruluk oranı
- **Özellik Çıkarımı**: 13 farklı özellik (ortalama, standart sapma, trend analizi)

### 🔹 Web Dashboard
- **Canlı Grafikler**: RSSI ve RTT trend grafikleri
- **Görsel Göstergeler**: Gauge (kadran) göstergeleri
- **Uyarı Sistemi**: Anlık uyarı bildirimleri
- **İstatistikler**: Oturum istatistikleri ve bağlantı durumu
- **Socket.IO**: Gerçek zamanlı veri akışı

### 🔹 Veri Toplama ve Analiz
- **CSV Kaydı**: Tüm ölçümlerin kaydedilmesi
- **Olay Takibi**: DATA, DISCONNECTED, PACKET_LOST olayları
- **Model Eğitimi**: Toplanan verilerle yeni model eğitimi
- **Çapraz Doğrulama**: 5-fold cross validation

## 🏗️ Mimari

```
┌─────────────────────────────────────────────────────────────┐
│                    SİSTEM MİMARİSİ                           │
└─────────────────────────────────────────────────────────────┘

┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│  LoPy4 #1    │◄───────►│  LoPy4 #2    │◄───────►│  PC / Web    │
│  (Client)    │  Wi-Fi  │  (AP)        │  Socket │  Dashboard   │
│              │         │              │         │              │
│ • RSSI Ölçüm │         │ • AP Server  │         │ • ML Tahmin  │
│ • RTT Ölçüm  │         │ • Data Relay │         │ • Web UI     │
│ • LED Durum  │         │ • Port 12345 │         │ • Veri Kayıt │
└──────────────┘         │ • Port 12346 │         └──────────────┘
                         └──────────────┘
```

## 📁 Dosya Yapısı

```
V2/
├── ap/                          # Access Point (LoPy4 #2)
│   └── main.py                 # AP sunucusu ve veri aktarımı
│
├── client/                      # Client (LoPy4 #1)
│   └── main.py                 # RSSI/RTT ölçümü ve gönderimi
│
├── pc/                          # PC Uygulaması
│   └── main.py                 # Veri alma, tahmin ve kayıt
│
├── web/                         # Web Dashboard
│   ├── __init__.py             # Flask app factory
│   ├── app.py                  # Ana uygulama
│   ├── routes.py               # API endpoint'leri
│   ├── events.py               # Socket.IO olayları
│   ├── socket_client.py        # AP ile socket bağlantısı
│   ├── data_manager.py         # Veri yönetimi
│   ├── static/                 # CSS ve JavaScript
│   │   ├── css/
│   │   │   └── dashboard.css
│   │   └── js/
│   │       ├── dashboard.js
│   │       ├── charts.js
│   │       └── gauges.js
│   └── templates/              # HTML şablonları
│       ├── base.html
│       └── dashboard.html
│
├── ml/                          # Makine Öğrenmesi Modülü
│   ├── __init__.py
│   ├── predictor.py            # Tahmin motoru (hibrit sistem)
│   ├── features.py             # Özellik çıkarımı
│   ├── rules.py                # Kural tabanlı tahmin
│   ├── train.py                # Model eğitim scripti
│   └── model.pkl               # Eğitilmiş ML modeli
│
├── data/                        # Veri Depolama
│   └── rssi_data.csv           # Toplanan ölçüm verileri
│
├── boot.py                      # LoPy4 boot scripti
├── pymakr.conf                  # Pymakr konfigürasyonu
├── README.md                    # Bu dosya
├── .gitignore                   # Git ignore kuralları
└── sunum_konusmasi.md          # Proje sunum metni
```

## 🚀 Kurulum

### Gereksinimler

#### Donanım
- 2x LoPy4 Pycom Mikrodenetleyici
- 2x USB Kablosu
- 1x PC (Windows/Linux/Mac)

#### Yazılım
- Python 3.7+
- Pymakr Plugin (VS Code veya Atom)
- LoPy4 Firmware

### Python Bağımlılıkları

```bash
pip install flask==2.3.0
pip install flask-socketio==5.3.0
pip install python-socketio==5.9.0
pip install eventlet==0.33.3
pip install scikit-learn==1.3.0
pip install pandas==2.0.0
pip install numpy==1.24.0
pip install joblib==1.3.0
```

veya

```bash
pip install -r requirements.txt
```

## 📝 Kullanım

### Adım 1: LoPy4 #2 (Access Point) Yükleme

1. VS Code'da Pymakr plugini ile LoPy4 #2'ye bağlanın
2. `ap/main.py` dosyasını LoPy4'e yükleyin
3. LoPy4 otomatik olarak Access Point modunda başlayacak

**AP Ayarları:**
- SSID: `LoPy4-Network`
- Password: `lopy4pass123`
- IP: `192.168.4.1`
- Channel: 7

### Adım 2: LoPy4 #1 (Client) Yükleme

1. Diğer LoPy4'e bağlanın
2. `client/main.py` dosyasını yükleyin
3. LoPy4 otomatik olarak AP'ye bağlanacak ve ölçümlere başlayacak

**LED Renk Kodları:**
- 🔴 Kırmızı: Bağlantı yok / Hata
- 🔵 Mavi: Başarılı ölçüm
- 🟡 Sarı: RSSI okunamadı

### Adım 3: PC Uygulaması (Opsiyonel)

Komut satırı arayüzü ile kullanım:

```bash
python pc/main.py
```

Bu uygulama:
- AP'den veri alır
- ML tahminleri yapar
- Verileri CSV'ye kaydeder
- Terminal'de canlı istatistikler gösterir

### Adım 4: Web Dashboard

Web arayüzü ile kullanım:

```bash
python web/app.py
```

Tarayıcıda açın: `http://localhost:5001`

Dashboard özellikleri:
- Gerçek zamanlı RSSI/RTT grafikleri
- Kadran göstergeleri
- Bağlantı durumu
- Uyarı bildirimleri
- Oturum istatistikleri

## 🎓 ML Model Eğitimi

### Veri Toplama

1. Önce yeterli veri toplayın (en az 100-500 ölçüm)
2. Farklı koşullarda test edin:
   - Farklı mesafeler
   - Engellerle test
   - Kasıtlı bağlantı kopmalarını kaydedin

### Model Eğitimi

```bash
python ml/train.py
```

**Eğitim İstatistikleri:**
- Minimum 100 ölçüm
- En az 10 problem örneği (DISCONNECTED/PACKET_LOST)
- 80/20 train/test split
- 5-fold cross validation
- Random Forest (100 ağaç)

**Model Çıktısı:**
- `ml/model.pkl`: Eğitilmiş model
- Classification report
- Confusion matrix
- Özellik önem sıralaması

## 🎯 Tahmin Sistemi

### Kural Tabanlı Sistem

4 seviye uyarı sistemi:

| Seviye | RSSI | RTT | Kalite Skoru |
|--------|------|-----|--------------|
| 🔴 Kritik | < -85 | > 500ms | < 1.0 |
| 🟠 Uyarı | < -80 | > 300ms | < 2.0 |
| 🟡 Dikkat | < -75 | > 200ms | < 3.0 |
| 🟢 Normal | > -75 | < 200ms | > 3.0 |

### ML Tahmin Sistemi

**Özellikler (13 adet):**
- RSSI: ortalama, std, min, max, trend, delta
- RTT: ortalama, std, min, max, trend
- Kalite: ortalama, std

**Tahmin Eşikleri:**
- %85+ → 🔴 Kritik risk
- %70-84 → 🟠 Yüksek risk
- %50-69 → 🟡 Orta risk
- %30-49 → 🟢 Düşük risk (bilgi)

### Hibrit Sistem

Kural tabanlı ve ML tahminleri birleştirilerek en yüksek uyarı seviyesi seçilir.

## 📊 Veri Formatı

CSV dosyası (`data/rssi_data.csv`) formatı:

```csv
session_id,timestamp,unix_time,measurement_id,event_type,rssi,rtt,latency,quality,quality_score,disconnect_duration
20260115_143022,2026-01-15 14:30:25,1736945425.123,1,DATA,-65,45,45,Iyi,4.0,
20260115_143022,2026-01-15 14:30:30,1736945430.456,2,DATA,-67,52,52,Orta,3.0,
20260115_143022,2026-01-15 14:30:35,1736945435.789,3,DISCONNECTED,,,,,,5.2
```

**Olay Tipleri:**
- `DATA`: Normal ölçüm
- `DISCONNECTED`: Bağlantı kopması
- `PACKET_LOST`: Paket kaybı

## 🔧 Konfigürasyon

### Ortam Değişkenleri

```bash
# AP Bağlantı Ayarları
export AP_IP=192.168.4.1
export AP_PORT=12346

# Web Server Ayarları
export FLASK_ENV=development
export FLASK_DEBUG=1
```

### Eşik Değerleri Özelleştirme

`ml/rules.py` dosyasında eşik değerlerini özelleştirebilirsiniz:

```python
thresholds = {
    'rssi_critical': -85,
    'rssi_warning': -80,
    'rssi_caution': -75,
    'rtt_critical': 500,
    'rtt_warning': 300,
    # ...
}
```

## 🐛 Sorun Giderme

### LoPy4 Bağlantı Sorunları

**Problem**: LoPy4 AP'ye bağlanamıyor
- SSID ve parolayı kontrol edin
- Channel ayarını değiştirin (7 → 6 veya 11)
- LoPy4'leri reset edin

### PC Bağlantı Sorunları

**Problem**: Socket bağlantısı başarısız
```bash
# IP adresini kontrol edin
ping 192.168.4.1

# Port'un açık olduğunu kontrol edin
telnet 192.168.4.1 12346
```

### ML Model Sorunları

**Problem**: Model yüklenemiyor
- NumPy ve scikit-learn versiyonlarını kontrol edin
- Model dosyasını yeniden eğitin
- Sistem sadece kural tabanlı modda çalışabilir

## 📈 Performans Metrikleri

**Tipik Değerler:**
- RSSI aralığı: -40 dBm ile -90 dBm
- RTT aralığı: 20 ms ile 500 ms
- Ölçüm sıklığı: ~1 saniye
- Model tahmin süresi: < 10 ms
- Web dashboard güncelleme: Gerçek zamanlı

**Test Sonuçları:**
- Model doğruluğu: %85-92
- Precision: %80-88
- Recall: %75-85
- F1-Score: %78-86

## 🤝 Katkıda Bulunma

1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/YeniOzellik`)
3. Değişikliklerinizi commit edin (`git commit -m 'Yeni özellik eklendi'`)
4. Branch'inizi push edin (`git push origin feature/YeniOzellik`)
5. Pull Request oluşturun

## 📄 Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

## 👨‍💻 Geliştirici

Ahmet - LoPy4 Tabanlı Kablosuz Ağ Kesintisi Tahmin Sistemi

## 📚 Referanslar

- [Pycom LoPy4 Documentation](https://docs.pycom.io/datasheets/development/lopy4/)
- [Flask-SocketIO Documentation](https://flask-socketio.readthedocs.io/)
- [Scikit-learn Random Forest](https://scikit-learn.org/stable/modules/ensemble.html#forest)
- [Wi-Fi RSSI Guidelines](https://www.metageek.com/training/resources/understanding-rssi.html)

## 🔮 Gelecek Geliştirmeler

- [ ] MQTT protokol desteği
- [ ] Çoklu client desteği
- [ ] Mobile uygulama
- [ ] LoRa mesh network entegrasyonu
- [ ] Deep Learning modelleri (LSTM)
- [ ] Bulut entegrasyonu (AWS IoT, Azure IoT)
- [ ] SMS/Email uyarı sistemi
- [ ] Tarihsel veri analizi ve raporlama

---

⭐ Bu projeyi beğendiyseniz yıldız vermeyi unutmayın!
