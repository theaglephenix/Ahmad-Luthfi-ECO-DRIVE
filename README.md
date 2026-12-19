# ECO-DRIVE: Kendali Motor DC dengan Driver L298 di Proteus
 
Seleksi Divisi Electrical & Technology - KHAD TEAM UMY
 
## Deskripsi
Simulasi kendali motor DC di Proteus 8 Professional memakai Simulino Uno, driver L298 (dual H-bridge), dan motor DC. Motor berakselerasi, melaju, melambat, jeda, lalu berbalik arah secara otomatis dan berulang.
 
## Rangkaian
| Dari | Ke |
|---|---|
| Arduino D10 | L298 IN1 (pin 5) - PWM maju |
| Arduino D9 | L298 IN2 (pin 7) - PWM mundur |
| +5V | VCC (9), ENA (6), ENB (11) |
| +12V | VS (4) |
| Ground | SENSA (1), SENSB (15), GND (8) |
| OUT1 (2), OUT2 (3) | Terminal MOTOR |
| +5V & Ground | Pin 5V & GND Arduino |
 
IN3, IN4, OUT3, OUT4 tidak dihubungkan.
 
## Cara Kerja
Program memakai tabel fase (`DAFTAR_FASE`) dan `millis()` tanpa `delay()`:
 
| Fase | Aksi | Durasi |
|---|---|---|
| 1 | Diam | 2 s |
| 2 | Maju, 0% -> 100% | 4 s |
| 3 | Maju konstan 100% | 3 s |
| 4 | Maju, 100% -> 0% | 4 s |
| 5 | Jeda sebelum balik arah | 1 s |
| 6 | Mundur, 0% -> 50% | 2 s |
| 7 | Mundur konstan 50% | 3 s |
| 8 | Mundur, 50% -> 0% | 2 s |
 
Fungsi utama: `perbaruiFase()`, `hitungPwm()` (interpolasi linear), `gerakkanMotor()`, `catatLog()`.
Keamanan: motor diam saat start; arah hanya berubah setelah PWM 0 dan jeda 1 detik. 50% = `analogWrite` 128.
Log CSV (`waktu_ms,fase,arah,pwm`) dikirim ke Virtual Terminal (bonus).
 
## Cara Menjalankan
1. Buka `ECO_DRIVE_L298.ino` di Arduino IDE, pilih board Arduino Uno.
2. `Sketch > Export Compiled Binary` untuk menghasilkan file `.hex`.
3. Buka proyek Proteus, klik ganda Simulino Uno, isi Program File dengan `.hex`.
4. Jalankan simulasi. Pasang oscilloscope di D9/D10 atau voltmeter DC di motor.
 
## Tangkapan Layar
(tambahkan screenshot rangkaian dan simulasi di sini)
 
## Kendala
beberapa kendala yang saya temuin yaitu pertama ada di library arduino unonya blum terpasang, lalu ketika play simulationnya ga bisa di play, error karna lisensi apknya 

<img width="666" height="243" alt="{5BE3D9A5-AF34-46AA-B2BC-F7803CCC3138}" src="https://github.com/user-attachments/assets/30357db2-a6da-41a3-adde-6dd62095888a" />

 
