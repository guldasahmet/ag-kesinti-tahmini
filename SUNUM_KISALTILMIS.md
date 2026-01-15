# LoPy4 Kablosuz Ağ Kesintisi Tahmin Sistemi
## Kısa Sunum Rehberi (5 Kişi x 2-3 Dakika)

---

# KIŞI 1: GİRİŞ VE MİMARİ (2-3 dk)

## Anlatılacak Slayt İçeriği:

### Slayt 1: Proje Tanıtımı
**Söylenecekler:**
> "Merhaba, projemizin adı LoPy4 Tabanlı Kablosuz Ağ Kesintisi Tahmin Sistemi. 
> Bu projede kablosuz ağ bağlantı kalitesini gerçek zamanlı izleyip, 
> bağlantı kopmadan ÖNCE kullanıcıyı uyaran bir sistem geliştirdik."

### Slayt 2: Problem ve Çözüm
**Söylenecekler:**
> "Günümüzde Wi-Fi kesintileri büyük sorun. Geleneksel sistemler bağlantı 
> KOPTUKTAN SONRA müdahale eder. Bizim sistemimiz ise KOPMADAN ÖNCE uyarı verir.
> Buna proaktif yaklaşım diyoruz."

### Slayt 3: Sistem Mimarisi
**Söylenecekler:**
> "Sistemimiz 3 ana bileşenden oluşuyor:
> 1. LoPy4 Client - sinyal ölçer
> 2. LoPy4 Access Point - veri toplar  
> 3. Bilgisayar - analiz yapar ve web arayüzü sunar"

```
[Client] --Wi-Fi--> [AP] --TCP--> [PC] --Web--> [Dashboard]
```

### Slayt 4: Temel Metrikler
**Söylenecekler:**
> "İki temel metrik ölçüyoruz:
> - RSSI: Sinyal gücü, -50'den büyükse iyi, -80'den küçükse kötü
> - RTT: Gecikme süresi, düşük olması iyi"

---

# KIŞI 2: DONANIM - LoPy4 (2-3 dk)

## Anlatılacak Slayt İçeriği:

### Slayt 5: LoPy4 Nedir?
**Söylenecekler:**
> "LoPy4, Pycom firmasının ürettiği bir IoT geliştirme kartıdır.
> ESP32 işlemci içerir, Wi-Fi ve Bluetooth destekler.
> En önemli özelliği MicroPython ile programlanabilmesi."

### Slayt 6: Access Point Kodu
**Söylenecekler:**
> "AP cihazı 'LoPy4-Network' adında bir Wi-Fi ağı oluşturur.
> İki TCP sunucu çalıştırır:
> - Port 12345: Client'tan veri alır
> - Port 12346: PC'ye veri gönderir"

```python
# Ağ oluşturma
wlan = WLAN(mode=WLAN.AP, ssid='LoPy4-Network')

# Veri formatı: "DATA:-65,45,123"
# (RSSI, RTT, Sayaç)
```

### Slayt 7: Client Kodu
**Söylenecekler:**
> "Client cihazı ağa bağlanır ve her saniye:
> 1. RSSI ölçer (wlan.scan ile)
> 2. RTT hesaplar (gönder-al süresi)
> 3. AP'ye gönderir"

```python
# RSSI ölçümü
networks = wlan.scan()
rssi = network.rssi  # örn: -55 dBm

# RTT = t2 - t1 (milisaniye)
```

### Slayt 8: LED Göstergeleri
**Söylenecekler:**
> "Cihazlar RGB LED ile durum gösterir:
> - Yeşil: Bağlı ve çalışıyor
> - Turuncu: Veri bekleniyor  
> - Kırmızı: Bağlantı yok"

---

# KIŞI 3: PC UYGULAMA VE VERİ (2-3 dk)

## Anlatılacak Slayt İçeriği:

### Slayt 9: PC Uygulaması
**Söylenecekler:**
> "PC uygulaması Python ile yazıldı.
> AP'ye TCP ile bağlanır ve gelen verileri işler.
> Hem konsol çıktısı hem CSV kaydı yapar."

### Slayt 10: Veri İşleme
**Söylenecekler:**
> "Gelen her veri için:
> 1. RSSI'dan sinyal kalitesi hesaplanır
> 2. RTT'den gecikme bulunur
> 3. CSV dosyasına kaydedilir"

```python
# Kalite sınıflandırma
if rssi >= -50: kalite = "Mükemmel"
elif rssi >= -60: kalite = "İyi"
elif rssi >= -70: kalite = "Orta"
elif rssi >= -80: kalite = "Zayıf"
else: kalite = "Çok Zayıf"
```

### Slayt 11: CSV Kayıt
**Söylenecekler:**
> "Tüm ölçümler rssi_data.csv dosyasına kaydedilir.
> Bu veri ML modeli eğitmek için kullanılır."

```
Kayıt: timestamp, rssi, rtt, kalite, event_type
Örnek: 2026-01-14, -55, 23, Mükemmel, DATA
```

### Slayt 12: İstatistikler
**Söylenecekler:**
> "Oturum sonunda detaylı istatistik gösterilir:
> Minimum, maksimum, ortalama RSSI ve RTT değerleri,
> Paket kayıp oranı, bağlantı kopma sayısı."

---

# KIŞI 4: MAKİNE ÖĞRENMESİ (2-3 dk)

## Anlatılacak Slayt İçeriği:

### Slayt 13: Tahmin Sistemi
**Söylenecekler:**
> "Sistemimiz iki tahmin yöntemi kullanır:
> 1. Kural Tabanlı: Eşik değerlerle anlık kontrol
> 2. ML Tabanlı: Geçmiş veriden örüntü öğrenme
> İkisini birleştirip hibrit sistem oluşturduk."

### Slayt 14: Kural Tabanlı Tahmin
**Söylenecekler:**
> "Basit kurallar tanımladık:
> - RSSI < -75 ise UYARI
> - RSSI < -85 ise KRİTİK
> - RSSI düşüş trendi varsa DİKKAT
> Bu kurallar anlık durumu değerlendirir."

```python
# Örnek kural
if rssi < -85:
    return "KRİTİK: Sinyal çok zayıf!"
```

### Slayt 15: ML Modeli
**Söylenecekler:**
> "Random Forest algoritması kullandık.
> Son 10 ölçümden 13 özellik çıkarıyoruz:
> RSSI ortalaması, trendi, standart sapması...
> Model kopma olasılığını yüzde olarak verir."

```python
# 13 özellik örneği
features = [rssi_mean, rssi_std, rssi_trend,
            rtt_mean, rtt_std, quality_mean...]
```

### Slayt 16: Uyarı Seviyeleri
**Söylenecekler:**
> "4 kademeli uyarı sistemi:
> - %30+: BİLGİ - Hafif dalgalanma
> - %50+: DİKKAT - Stabilite düşüyor
> - %70+: UYARI - Yüksek risk
> - %85+: KRİTİK - Her an kopabilir"

---

# KIŞI 5: WEB DASHBOARD + DEMO (2-3 dk)

## Anlatılacak Slayt İçeriği:

### Slayt 17: Web Teknolojileri
**Söylenecekler:**
> "Dashboard için Flask web framework kullandık.
> Gerçek zamanlı güncelleme için SocketIO,
> Grafikler için Chart.js kullandık."

### Slayt 18: Dashboard Özellikleri
**Söylenecekler:**
> "Dashboard'da şunları görüyorsunuz:
> - RSSI ve RTT göstergeleri (gauge)
> - Zaman serisi grafikleri
> - Kalite dağılım pastası
> - Uyarı listesi"

### Slayt 19: Canlı Demo
**Söylenecekler:**
> "Şimdi sistemi çalışır halde görelim..."

**DEMO ADIMLARI:**
1. Dashboard'u göster (localhost:5001)
2. Anlık değerleri göster
3. Grafiklerin güncellenmesini göster
4. (Varsa) Uyarı tetikle

### Slayt 20: Sonuç
**Söylenecekler:**
> "Özetle, bu sistemle:
> - Kablosuz ağ kalitesini izliyoruz
> - Kopma riskini önceden tahmin ediyoruz
> - Kullanıcıyı uyarıyoruz
> Sorularınız varsa yanıtlayalım."

---

# ZAMAN ÇİZELGESİ

| Kişi | Konu | Süre | Slayt |
|------|------|------|-------|
| 1 | Giriş, Problem, Mimari | 2-3 dk | 1-4 |
| 2 | LoPy4, AP, Client | 2-3 dk | 5-8 |
| 3 | PC Uygulama, Veri, CSV | 2-3 dk | 9-12 |
| 4 | Kural Tabanlı, ML, Uyarılar | 2-3 dk | 13-16 |
| 5 | Web, Dashboard, Demo | 2-3 dk | 17-20 |
| **TOPLAM** | | **10-15 dk** | **20 slayt** |

---

# HER KİŞİ İÇİN ANAHTAR NOTLAR

## Kişi 1 Bilmeli:
- RSSI: Sinyal gücü (dBm), -50 iyi, -80 kötü
- RTT: Gidiş-dönüş süresi (ms)
- Proaktif = önceden uyarı

## Kişi 2 Bilmeli:
- LoPy4 = ESP32 + MicroPython
- AP modu = ağ oluşturur
- Client modu = ağa bağlanır
- wlan.scan() ile RSSI ölçülür

## Kişi 3 Bilmeli:
- TCP soket ile veri alımı
- 5 kalite seviyesi (Mükemmel → Çok Zayıf)
- CSV formatı: timestamp, rssi, rtt, kalite

## Kişi 4 Bilmeli:
- Random Forest = karar ağaçları topluluğu
- 13 özellik (feature) çıkarılıyor
- 4 uyarı seviyesi (Bilgi → Kritik)
- Hibrit = Kural + ML birleşimi

## Kişi 5 Bilmeli:
- Flask = Python web framework
- SocketIO = gerçek zamanlı iletişim
- Chart.js = JavaScript grafik kütüphanesi
- Demo akışı

---

# SORU-CEVAP HAZIRLIĞI

**S: Neden LoPy4?**
> MicroPython desteği, Wi-Fi özelliği, IoT için uygun

**S: Neden Random Forest?**
> Yorumlanabilir, hızlı, overfitting'e dayanıklı

**S: Ne kadar önceden uyarı verir?**
> Yaklaşık 15-30 saniye öncesinden

**S: Gerçek hayatta nerede kullanılır?**
> Akıllı ev, endüstriyel IoT, sağlık cihazları

---

# DEMO KONTROL LİSTESİ

Sunum öncesi kontrol edin:

- [ ] LoPy4 AP açık mı?
- [ ] LoPy4 Client açık ve bağlı mı?
- [ ] PC "LoPy4-Network" ağına bağlı mı?
- [ ] `python web/app.py` çalışıyor mu?
- [ ] Tarayıcıda http://localhost:5001 açık mı?
- [ ] Grafiklerde veri görünüyor mu?

**Demo çalışmazsa:** Ekran görüntüleri yedek olarak hazır olsun!

---

*Toplam sunum süresi: 10-15 dakika + Soru-Cevap*
