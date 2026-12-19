# LoPy4 ile kablosuz ağ kesintisi tahmini

İki LoPy4 kartından gelen sinyal gücü ve gecikme ölçümlerini kullanarak bağlantı kalitesini izleyen ekip projesi. Flask panelinde bağlantı durumunu ve tahminleri birlikte gösterir.

<p align="center">
  <img src="docs/assets/cover.jpg" width="780" alt="Kablosuz bağlantıyı izleyen iki mikrodenetleyici kartı">
  <br><sub>Temsili kapak görseli yapay zekâ ile üretildi.</sub>
</p>

[Sunum (PDF)](docs/presentation/sunum.pdf) · [Slaytlar](docs/presentation) · [Model eğitimi](ml/train.py) · [Web paneli](web/app.py)

## 📋 Proje Bilgileri

**Ders:** BM-5 Kablosuz Ağlar (2025-2026 Güz)  
**Üniversite:** Bursa Teknik Üniversitesi - Bilgisayar Mühendisliği  
**Hocalar:** Doç. Dr. İzzet Fatih Şentürk, Talha Koruk

### 👥 Proje Ekibi
- Miraç Bayoğlu
- Duha Keskin
- Yunus Avşar
- Eren Bezek
- Ahmet Güldaş

---

## 🎯 Proje Özeti

Sistem, **RSSI** (sinyal gücü) ve **RTT** (gecikme) metriklerini analiz ederek ağ kesintilerini önceden tahmin eder. Hibrit tahmin motoru (kural tabanlı + Random Forest ML modeli) ile 4 seviyeli erken uyarı sistemi sağlar.

**Temel Özellikler:**
- 📡 Gerçek zamanlı RSSI/RTT izleme
- 🤖 Random Forest ile kesinti tahmini
- 📊 Web dashboard ile canlı görselleştirme
- ⚠️ 4 seviyeli uyarı sistemi (Normal → Kritik)

---

## 🏗️ Sistem Mimarisi

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│  LoPy4 #1    │  Wi-Fi  │  LoPy4 #2    │  Socket │  PC + Web    │
│  (Client)    │◄───────►│  (AP)        │◄───────►│  Dashboard   │
│              │         │              │         │              │
│ RSSI/RTT     │         │ Data Relay   │         │ ML Tahmin    │
│ Ölçüm        │         │ Port 12345/6 │         │ Görselleştir │
└──────────────┘         └──────────────┘         └──────────────┘
```

**Veri Akışı:** Client ölçer → AP'ye gönderir → PC alır → ML tahmin yapar → Dashboard gösterir

---

## 🚀 Hızlı Başlangıç

### Gereksinimler
- 2x **Pycom LoPy4** mikrodenetleyici
- Python 3.7+
- Pymakr Plugin (VS Code)

### Kurulum

```bash
# Python bağımlılıklarını yükle
pip install flask flask-socketio python-socketio eventlet
pip install scikit-learn pandas numpy joblib

# LoPy4 #1 (Client) - client/main.py yükle
# LoPy4 #2 (AP) - ap/main.py yükle

# Web Dashboard başlat
python web/app.py
```

Tarayıcıda açın: `http://localhost:5001`

---

## 📊 Tahmin Sistemi

### Uyarı Seviyeleri

| Seviye | RSSI | RTT | Açıklama |
|--------|------|-----|----------|
| 🟢 Normal | > -75 dBm | < 200ms | Bağlantı stabil |
| 🟡 Dikkat | < -75 dBm | > 200ms | İzleme gerekli |
| 🟠 Uyarı | < -80 dBm | > 300ms | Kesinti riski yüksek |
| 🔴 Kritik | < -85 dBm | > 500ms | Kesinti bekleniyor |

### ML Modeli
- **Algoritma:** Random Forest (100 ağaç)
- **Özellikler:** 13 adet (RSSI/RTT istatistikleri, trend analizi)
- **Ders raporunda belirtilen doğruluk:** %85–92. Bu oran farklı ağlara genellenemez.
- **Eğitim:** 5-fold cross validation

---

## 📁 Proje Yapısı

```
V2/
├── ap/main.py              # LoPy4 Access Point
├── client/main.py          # LoPy4 Client (ölçüm)
├── pc/main.py              # PC uygulaması (terminal)
├── web/                    # Web Dashboard
│   ├── app.py              # Flask sunucu
│   ├── static/js/          # Grafikler, gauge
│   └── templates/          # HTML arayüz
├── ml/                     # Makine Öğrenmesi
│   ├── predictor.py        # Hibrit tahmin motoru
│   ├── train.py            # Model eğitimi
│   └── model.pkl           # Eğitilmiş model
└── data/rssi_data.csv      # Toplanan veri
```

---

## 📝 Kullanım

### 1. LoPy4 Kurulumu

**Access Point (LoPy4 #2):**
- SSID: `LoPy4-Network`
- IP: `192.168.4.1`
- Port: 12345 (client), 12346 (PC)

**Client (LoPy4 #1):**
- Otomatik AP'ye bağlanır
- 1 saniyede bir RSSI/RTT ölçer
- LED ile durum gösterir

### 2. Model Eğitimi

```bash
# Veri topla (en az 100 ölçüm)
python pc/main.py

# Modeli eğit
python ml/train.py
```

### 3. Dashboard Kullanımı

```bash
python web/app.py
```

Dashboard özellikleri:
- Canlı RSSI/RTT grafikleri
- Gauge göstergeleri
- Anlık uyarılar
- Oturum istatistikleri

---

## 🔧 Önemli Dosyalar

**LoPy4 Kod:**
- [ap/main.py](ap/main.py): Access Point sunucusu
- [client/main.py](client/main.py): Ölçüm ve veri gönderimi

**ML Modülü:**
- [ml/predictor.py](ml/predictor.py): Hibrit tahmin sistemi
- [ml/features.py](ml/features.py): Özellik çıkarımı
- [ml/train.py](ml/train.py): Model eğitim scripti

**Web Dashboard:**
- [web/app.py](web/app.py): Flask + SocketIO sunucu
- [web/static/js/charts.js](web/static/js/charts.js): Grafikler
- [web/templates/dashboard.html](web/templates/dashboard.html): Arayüz

---

## 🐛 Sorun Giderme

**LoPy4 bağlanmıyor:**
- SSID/şifre kontrolü
- Channel değiştir (7→6)
- Reset yapın

**Socket hatası:**
```bash
ping 192.168.4.1
telnet 192.168.4.1 12346
```

**Model yüklenemiyor:**
- Python paketleri kontrol
- `python ml/train.py` ile yeniden eğit

---

## 📈 Performans

- **RSSI Aralığı:** -40 ~ -90 dBm
- **RTT Aralığı:** 20 ~ 500 ms
- **Ölçüm Sıklığı:** ~1 saniye
- **Tahmin Süresi:** < 10 ms


---

## 📚 Referanslar

- [Pycom LoPy4 Docs](https://docs.pycom.io/datasheets/development/lopy4/)
- [Flask-SocketIO](https://flask-socketio.readthedocs.io/)
- [Scikit-learn Random Forest](https://scikit-learn.org/stable/modules/ensemble.html#forest)

---

## 📄 Lisans

MIT License

---

⭐ Projeyi beğendiyseniz yıldız vermeyi unutmayın!
