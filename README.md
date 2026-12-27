# Reaction Timer Mix — Proyek Android APK (GitHub Actions)

Proyek Android WebView ringan (tanpa dependency eksternal) yang membungkus aplikasi offline **Reaction Timer Mix** (`app/src/main/assets/index.html`) lengkap dengan:
- **Native Android TextToSpeech (TTS)** via `window.AndroidTTS` (100% offline, minim delay)
- **File Chooser multi-gambar** (JPG / PNG / WebP) dari galeri Android
- **Penyimpanan Permanen IndexedDB & localStorage** melalui origin aman `https://appassets.local`
- **Native Vibrator & WakeLock** (`FLAG_KEEP_SCREEN_ON` + `PARTIAL_WAKE_LOCK`)
- **Ekspor/Impor Backup JSON** menggunakan dialog simpan file Android (SAF)

## Build APK di GitHub Actions
1. Buat repository baru di GitHub.
2. Upload seluruh isi folder `ReactionTimerMix_AndroidAPK/` ke root repository (pastikan file `.github/workflows/build-apk.yml` ikut masuk, atau buat manual via tab **Actions**).
3. Buka tab **Actions** -> jalankan workflow **Build Reaction Timer Mix APK**.
4. Tunggu ~1–3 menit sampai centang hijau, lalu download artifact **ReactionTimerMix-APK** -> ekstrak `.zip` -> install `app-debug.apk`.
