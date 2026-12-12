# Daily Stars

Papan bintang harian untuk anak. Anak mencentang rutinitas di iPad, orang tua memverifikasi dari HP (dengan PIN), dan bintang yang disetujui bisa ditukar hadiah.

## Fitur
- Rutinitas harian dengan poin bintang (1–5)
- Verifikasi orang tua dengan PIN, tolak dengan alasan
- Penanda siapa yang menyetujui (Ayah/Bunda)
- Tukar hadiah (anak minta → orang tua memberikan)
- Mode perangkat anak (tombol Orang tua disembunyikan; tekan-tahan logo 3 detik untuk masuk)
- Data sinkron antar perangkat lewat Firebase Firestore, dikelompokkan per **kode keluarga**

## Setup
1. **Firebase**: buat project di https://console.firebase.google.com → Build → Firestore Database → Create database.
2. Salin isi `firestore.rules` ke tab **Rules** di Firestore, lalu **Publish**.
3. Project settings → Your apps → tambah **Web app** → salin objek `firebaseConfig` ke `config.js` (`window.FIREBASE_CONFIG = {...}`).
4. **GitHub Pages**: repo ini harus publik (Settings → General → Change visibility), lalu Settings → Pages → Deploy from a branch → `main` / root.
5. Buka `https://<user>.github.io/daily-stars/`, ketuk **Buat keluarga baru** di HP orang tua, lalu bagikan link keluarga (Atur → Perangkat) ke perangkat lain.

Tanpa konfigurasi Firebase, aplikasi tetap jalan dalam mode offline (data hanya di perangkat itu).
