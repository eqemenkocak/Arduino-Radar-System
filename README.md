# Arduino ve Processing ile Radar Sistemi

Bu proje, HC-SR04 ultrasonik mesafe sensörü ve bir servo motor kullanılarak geliştirilmiş 180 derecelik bir radar sistemidir. Sensörden alınan veriler seri port üzerinden Processing arayüzüne aktarılarak görselleştirilmiştir.

## Kullanılan Donanımlar
* Arduino UNO (veya benzeri bir model)
* HC-SR04 Ultrasonik Sensör
* SG90 Servo Motor
* Jumper Kablolar ve Breadboard

## Kurulum ve Kullanım
1. Devre bağlantılarını yapın (Trig: Pin 12, Echo: Pin 11, Servo: Pin 10).
2. `Radar_Arduino.ino` dosyasını Arduino IDE ile karta yükleyin.
3. Arduino IDE'nin Seri Port Ekranı'nın kapalı olduğundan emin olun.
4. `Radar_Processing.pde` dosyasını Processing IDE ile açın.
5. Kodun içindeki "COM7" kısmını kendi Arduino portunuzla değiştirip programı çalıştırın.
