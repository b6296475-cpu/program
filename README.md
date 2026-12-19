# Program NPB NYELL

Aplikasi web satu file (`index.html`) untuk pengolahan data toko — versi **v1.79**.

## Isi Repo
- `index.html` — program utama, berisi semua fitur: SUMBER DATA, SALIN FILE, JADWAL, PBRO, MONITORING, FRAC, KDSB, MINOR, ID DPD DOUBLE, KKSO, EXPDATE

## Cara Pakai
- Jalankan melalui aplikasi desktop `NPB NYELL.exe`, atau
- Buka `index.html` langsung di browser (Chrome/Edge), lalu sambungkan folder data saat pertama kali dibuka

## Riwayat Perubahan v1.79
- Optimasi pemuatan awal: deklarasi charset dipindah ke awal dokumen
- Polling folder berhenti saat aplikasi berada di tab belakang (hemat CPU)
- Tulis-ulang panel folder dilewati bila isi tidak berubah
- Fitur LINE00 di menu utama dihapus (proses setara sudah ada di fitur KKSO)
