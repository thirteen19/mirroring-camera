# Kamera Mirror HP ke HP

Jadikan satu HP sebagai kamera dan tampilkan videonya langsung di HP lain.
Memakai WebRTC, jadi video dikirim langsung antar HP tanpa server.
Bisa lewat Wi-Fi/hotspot atau lewat kabel (USB tethering).

## Cara pakai (scan QR)

1. Buka aplikasi di kedua HP.
2. HP A pilih **HP ini jadi Kamera**. Layar menampilkan QR.
3. HP B pilih **HP ini jadi Monitor**, lalu arahkan kameranya ke QR di HP A.
4. HP B menampilkan QR balasan. Arahkan kamera HP A ke QR itu.
5. Video dari HP A muncul di HP B.

Jika scan gagal, buka **Tidak bisa scan? Pakai kode teks** lalu salin dan tempel kodenya.
Pustaka QR dimuat dari jsDelivr, jadi buka aplikasi sekali dengan internet. Setelah itu tersimpan di cache.

### Wireless
Kedua HP satu Wi-Fi, atau hidupkan hotspot di salah satu HP.

### Kabel
Colok kedua HP dengan kabel OTG/USB-C, lalu aktifkan USB tethering di salah satu HP.

Jika tidak tersambung, jaringan mungkin memblokir komunikasi antar-perangkat
(client isolation). Gunakan hotspot HP sendiri.

## Pasang sebagai aplikasi (PWA)

Buka alamat GitHub Pages di Chrome (Android) lalu pilih **Tambahkan ke layar utama**
atau **Instal aplikasi**. Di iPhone: Safari, tombol Bagikan, **Tambah ke Layar Utama**.

## Deploy ke GitHub Pages

1. Buat repo baru di GitHub, misalnya `kamera-mirror`.
2. Upload semua file proyek ini, atau lewat terminal:

   ```bash
   git init
   git add .
   git commit -m "Kamera Mirror pertama"
   git branch -M main
   git remote add origin https://github.com/USERNAME/kamera-mirror.git
   git push -u origin main
   ```
3. Di repo: **Settings > Pages > Build and deployment**, Source: **Deploy from a branch**,
   Branch: `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1-2 menit. Alamatnya: `https://USERNAME.github.io/kamera-mirror/`.

Kamera di browser hanya jalan di HTTPS, dan GitHub Pages sudah HTTPS.

## Jadi APK Android (opsional)

```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Kamera Mirror" com.contoh.kameramirror --web-dir=.
npx cap add android
npx cap sync
npx cap open android   # build APK dari Android Studio
```

Tambahkan izin `CAMERA` dan `RECORD_AUDIO` di `AndroidManifest.xml`.

## Lisensi

MIT
