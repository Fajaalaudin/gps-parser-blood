# gps-parser-blood

Program kecil yang membaca data GPS mentah lalu mengubahnya jadi informasi
yang rapi. Ditulis dengan bahasa [Blood](https://github.com/anomalyco/blood)
sebagai project belajar pertama.

Semua data di project ini **dummy**. Program ini tidak terhubung ke alat GPS
atau server mana pun.

## Format data

Satu baris data berisi lima kolom yang dipisahkan koma:

```
lat,lon,kecepatan_kmh,satelit,status
```

Contoh:

```
-7.1507,111.8817,42.5,9,online
```

- `lat` dan `lon`: koordinat, wajib ada dan harus masuk akal
  (lat antara -90 sampai 90, lon antara -180 sampai 180).
- `kecepatan_kmh` dan `satelit`: boleh kosong kalau alat tidak mengirimnya,
  misalnya `-7.1507,111.8817,,,offline`.
- `status`: salah satu dari `online`, `offline`, atau `restart`.

Kalau datanya rusak, program tidak diam-diam error. Dia bilang terus terang
bagian mana yang salah: baris kosong, jumlah kolom salah, angka tidak valid,
status tidak dikenal, atau koordinat di luar jangkauan.

## Cara menjalankan

Butuh Blood terinstall (project ini dibuat dan dites dengan Blood 0.0.24).

```
blood check   # memeriksa kode
blood test    # menjalankan 8 test
blood run     # menjalankan contoh
```

## Contoh output

```
lat -7.1507, lon 111.8817, 42.5 km/jam, 9 satelit, status online
lat -7.1507, lon 111.8817, kecepatan tidak diketahui, satelit tidak diketahui, status offline
jumlah kolom salah: "data rusak"
baris kosong, dilewati
```

## Yang dipakai dari Blood

- `struct Fix` membungkus satu titik GPS jadi satu benda.
- `enum Status` membatasi status alat hanya ke pilihan yang dikenal.
- `Option` untuk kecepatan dan satelit yang mungkin kosong.
- Failure type `ParseError` supaya tiap jenis data rusak jelas sebabnya.
- Test bawaan Blood, termasuk kasus data kosong dan data rusak.

Catatan: Blood masih early pre-alpha dan akan berubah banyak sebelum 1.0,
jadi project ini bahan belajar, bukan untuk produksi.
