# SELISIH: Guyub di tiga bentuk layar

| Bentuk layar | Lebar | Yang terlihat | Sesuai rancangan? | Yang tidak bisa diuji di bentuk ini |
|---|---|---|---|---|
| Chrome sempit | 390 | Daftar satu kolom, detail di halaman baru | Ya | Sentuhan jari, kamera |
| Chrome medium | 700 | Satu kolom selebar 600 di tengah | Ya | Sentuhan jari, kamera |
| Chrome lebar | 1280 | Daftar di kiri, detail kartu terpilih di panel kanan | Ya | Sentuhan jari, kamera |
| Windows / Android | - | Tidak bisa dijalankan | - | HP tidak dikenali Windows lewat kabel USB ("USB device not recognized"), jadi Flutter tidak bisa menemukan perangkat |

## Mengapa tanda kartu terpilih bertahan sesudah muat ulang?

Karena PapanModel menyimpan kode kartu yang dipilih (String), bukan objek ItemBacklog-nya, sehingga sesudah muat() mengganti semua objek, kode yang sama tetap menemukan kartu barunya di daftar.