# Health Care Bracelet

[English](#english) | [Türkçe](#türkçe)

## English

Build a wearable bracelet with an ESP32 that sends your heart rate, SpO2, movement data and an emergency button signal to your own Firebase Realtime Database over Wi-Fi.

This repository contains the ESP32 firmware. To show the data on a phone or web page, connect your own app to the same Firebase database.

> This is an educational prototype, not a medical device. Do not rely on it for diagnosis, treatment or emergency monitoring.

### What you need

- ESP32 development board
- MAX30100 pulse oximeter sensor (heart rate and SpO2)
- MPU6050 accelerometer/gyroscope
- Push button
- Jumper wires and a USB cable
- [Arduino IDE](https://www.arduino.cc/en/software)
- A free [Firebase](https://console.firebase.google.com) account
- A 2.4 GHz Wi-Fi network

### 1. Wire the parts

| Part | Part pin | ESP32 pin |
| --- | --- | --- |
| MAX30100 and MPU6050 | SDA | GPIO 21 |
| MAX30100 and MPU6050 | SCL | GPIO 22 |
| MAX30100 and MPU6050 | GND | GND |
| Button | Leg 1 | GPIO 15 |
| Button | Leg 2 | GND |

Power each sensor module with the voltage given in its documentation. The button needs no external resistor.

### 2. Prepare Firebase

1. Create a project in the Firebase console.
2. Add a **Realtime Database** and copy its address.
3. The firmware sends data without signing in, so the database rules must allow writing to the device's path. For a short test with made-up data you can use:

   ```json
   {
     "rules": {
       "users": {
         "YOUR_USER_ID": {
           "patient": { "current": { ".write": true } }
         }
       }
     }
   }
   ```

   With this rule anyone who knows the address can write there. Turn it off after testing. For real use, add authentication to the firmware and require it in the rules.

### 3. Install the Arduino tools

1. In the Arduino IDE, install **esp32** from the Boards Manager.
2. Install these from the Library Manager:
   - **MAX30100lib**
   - **MPU6050_tockn**

### 4. Enter your settings

Download this repository, open `firmware/firmware.ino` and replace the placeholders:

| Setting | Replace with |
| --- | --- |
| `YOUR_WIFI_NAME` | Your Wi-Fi name |
| `YOUR_WIFI_PASSWORD` | Your Wi-Fi password |
| `YOUR-PROJECT-default-rtdb.REGION.firebasedatabase.app` | Your database address |
| `YOUR_USER_ID` | An ID for the wearer, the same as in your rules |

Keep `/patient/current.json` at the end of the address, or change your rules to match the new path.

### 5. Upload and use

1. Connect the ESP32, select your board and port, and click **Upload**.
2. Open the Serial Monitor at **115200** baud.
3. Place your finger on the MAX30100 sensor and keep still.
4. Watch the values change in the Firebase console.
5. Press the button to send an emergency signal immediately.

Data is sent about once per second:

```json
{
  "heart_rate": 75,
  "spo2": 98,
  "button_pressed": false,
  "timestamp": 123456789,
  "accel": { "x": 0.10, "y": 0.05, "z": 0.98 }
}
```

### Troubleshooting

Serial messages are in Turkish.

| What you see | Meaning and fix |
| --- | --- |
| Dots after `WiFi Baglaniyor` do not stop | Wi-Fi is not connecting. Check the name and password and use a 2.4 GHz network. |
| `HATA: MAX30100 Baslatilamadi!` | The sensor did not start. Check wiring and power, then restart the board. |
| `Firebase Guncellendi` | Data was sent successfully. |
| `Hata Kodu: 401` | Firebase refused the request. Check your database rules. |
| `Hata Kodu: -1` | No connection to the server. Check the address and your internet. |
| Heart rate and SpO2 are `0` | No heartbeat detected in the last 3 seconds. Adjust your finger. |

### Limitations

- `timestamp` is cut to 32 bits and does not show the real date.
- `button_pressed` stays `true` only until the next update, so your app should listen for changes continuously.
- The device does not detect falls; it only sends raw acceleration values.
- The gyroscope is not calibrated at startup.

Never publish your real Wi-Fi password or database address when you share your copy of the code.

## Türkçe

ESP32 ile nabız, SpO2, hareket verisi ve acil durum butonu bilgisini Wi-Fi üzerinden kendi Firebase Realtime Database'inize gönderen bir bileklik yapın.

Bu depoda ESP32 yazılımı bulunur. Verileri telefonda veya web sayfasında göstermek için kendi uygulamanızı aynı Firebase veritabanına bağlayın.

> Bu proje eğitim amaçlı bir prototiptir, tıbbi cihaz değildir. Tanı, tedavi veya acil durum takibi için güvenmeyin.

### Gerekenler

- ESP32 geliştirme kartı
- MAX30100 sensörü (nabız ve SpO2)
- MPU6050 ivmeölçer/jiroskop
- Buton
- Bağlantı kabloları ve USB kablosu
- [Arduino IDE](https://www.arduino.cc/en/software)
- Ücretsiz bir [Firebase](https://console.firebase.google.com) hesabı
- 2,4 GHz Wi-Fi ağı

### 1. Parçaları bağlayın

| Parça | Parça pini | ESP32 pini |
| --- | --- | --- |
| MAX30100 ve MPU6050 | SDA | GPIO 21 |
| MAX30100 ve MPU6050 | SCL | GPIO 22 |
| MAX30100 ve MPU6050 | GND | GND |
| Buton | 1. bacak | GPIO 15 |
| Buton | 2. bacak | GND |

Her sensör modülünü kendi belgesinde yazan gerilimle besleyin. Buton için harici direnç gerekmez.

### 2. Firebase'i hazırlayın

1. Firebase konsolunda bir proje oluşturun.
2. **Realtime Database** ekleyin ve adresini kopyalayın.
3. Cihaz oturum açmadan veri gönderir; bu yüzden veritabanı kuralları cihazın yazdığı yola izin vermelidir. Uydurma veriyle kısa bir deneme için:

   ```json
   {
     "rules": {
       "users": {
         "YOUR_USER_ID": {
           "patient": { "current": { ".write": true } }
         }
       }
     }
   }
   ```

   Bu kuralla adresi bilen herkes oraya yazabilir. Denemeden sonra kapatın. Gerçek kullanım için yazılıma kimlik doğrulama ekleyin ve kurallarda zorunlu tutun.

### 3. Arduino araçlarını kurun

1. Arduino IDE'de Kart Yöneticisi'nden **esp32** paketini kurun.
2. Kütüphane Yöneticisi'nden şunları kurun:
   - **MAX30100lib**
   - **MPU6050_tockn**

### 4. Kendi bilgilerinizi girin

Depoyu indirin, `firmware/firmware.ino` dosyasını açın ve örnek değerleri değiştirin:

| Ayar | Yazmanız gereken |
| --- | --- |
| `YOUR_WIFI_NAME` | Wi-Fi adınız |
| `YOUR_WIFI_PASSWORD` | Wi-Fi şifreniz |
| `YOUR-PROJECT-default-rtdb.REGION.firebasedatabase.app` | Veritabanı adresiniz |
| `YOUR_USER_ID` | Bilekliği takan kişi için bir kimlik; kurallardakiyle aynı olmalı |

Adresin sonundaki `/patient/current.json` kısmını koruyun; değiştirirseniz kuralları da yeni yola göre düzenleyin.

### 5. Yükleyin ve kullanın

1. ESP32'yi bağlayın, kartı ve portu seçip **Yükle** düğmesine basın.
2. Seri Port Ekranı'nı **115200** baud ile açın.
3. Parmağınızı MAX30100 sensörüne koyun ve sabit tutun.
4. Değerlerin değiştiğini Firebase konsolundan izleyin.
5. Acil durum bilgisini hemen göndermek için butona basın.

Veri yaklaşık saniyede bir gönderilir:

```json
{
  "heart_rate": 75,
  "spo2": 98,
  "button_pressed": false,
  "timestamp": 123456789,
  "accel": { "x": 0.10, "y": 0.05, "z": 0.98 }
}
```

### Sorun giderme

| Gördüğünüz | Anlamı ve çözümü |
| --- | --- |
| `WiFi Baglaniyor` sonrasında noktalar durmuyor | Wi-Fi bağlanmıyor. Adı ve şifreyi kontrol edin, 2,4 GHz ağ kullanın. |
| `HATA: MAX30100 Baslatilamadi!` | Sensör başlamadı. Kabloları ve beslemeyi kontrol edip kartı yeniden başlatın. |
| `Firebase Guncellendi` | Veri başarıyla gönderildi. |
| `Hata Kodu: 401` | Firebase isteği reddetti. Veritabanı kurallarını kontrol edin. |
| `Hata Kodu: -1` | Sunucuya bağlanılamadı. Adresi ve internet bağlantısını kontrol edin. |
| Nabız ve SpO2 `0` | Son 3 saniyede atış algılanmadı. Parmağınızın konumunu düzeltin. |

### Sınırlamalar

- `timestamp` 32 bite kırpıldığı için gerçek tarihi göstermez.
- `button_pressed` yalnızca bir sonraki gönderime kadar `true` kalır; uygulamanız değişiklikleri sürekli dinlemelidir.
- Cihaz düşme algılamaz; yalnızca ham ivme değerlerini gönderir.
- Açılışta jiroskop kalibrasyonu yapılmaz.

Kodun kendi kopyanızı paylaşırken gerçek Wi-Fi şifrenizi ve veritabanı adresinizi yayımlamayın.
