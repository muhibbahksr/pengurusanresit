# PWA Pengurusan Resit PSSGM MUHIBBAH KSR

Pautan sistem Google Apps Script:
https://script.google.com/macros/s/AKfycbwZdOXy2NNnOwjAZcTyZyJZWNCp8i_culN_0VVffmnSumiYDVVchc5VuhOizW4-VwLA7A/exec

## Penting: semua fail di root
Semua fail termasuk gambar ikon berada terus di root repository. Tiada folder `assets`, `icons` atau folder gambar.

Fail:
- index.html
- manifest.json
- sw.js
- favicon-32.png
- apple-touch-icon.png
- icon-192.png
- icon-512.png

## Terbitkan di GitHub Pages
1. Cipta repository baharu, contohnya `pengurusan-resit`.
2. Extract ZIP ini.
3. Upload semua fail yang disenaraikan di atas terus ke root repository.
4. Commit changes.
5. Buka Settings → Pages.
6. Pilih Deploy from a branch, branch `main`, folder `/(root)`, kemudian Save.
7. Tunggu GitHub Pages menerbitkan laman.

## Pasang pada telefon
- iPhone: buka URL GitHub Pages menggunakan Safari → Share → Add to Home Screen.
- Android: buka URL GitHub Pages menggunakan Chrome → menu ⋮ → Install app / Add to Home screen.

## Nota
Ikon PWA menggunakan PNG yang dijana daripada imej rujukan. Fail ikon dipautkan terus dari root, bukan dari folder. Internet diperlukan untuk rekod dan fungsi Google Apps Script; cache offline hanya menyimpan halaman PWA dan ikon.
