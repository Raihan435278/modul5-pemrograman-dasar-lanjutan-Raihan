# Modul 5 - Tipe Data dan Casting Python

Folder ini berisi contoh program untuk belajar tipe data dan cara mengubah nilai dari satu tipe ke tipe lainnya di Python. Materi disusun sebagai contoh singkat agar mudah dicoba, bahkan jika Anda baru mulai belajar Python.

## Apa yang dipelajari?

- Tipe data dasar: bilangan bulat (`int`), bilangan desimal (`float`), teks (`str`), dan nilai benar/salah (`bool`).
- **Casting**, yaitu mengubah tipe data, misalnya teks `"45"` menjadi bilangan `45`.
- Perbedaan casting eksplisit (kita meminta konversi) dan implisit (Python melakukan konversi otomatis).
- Mengubah masukan dari `input()`, yang selalu berupa teks, agar bisa dihitung.
- Mengubah data ke dalam `list`, `tuple`, `set`, dan `dict`.
- Menangani kesalahan saat teks tidak bisa diubah menjadi angka.

## Daftar contoh

| File | Isi |
| --- | --- |
| `TipeData.py` | Contoh nilai `int`, `float`, `str`, dan `bool`. |
| `CastingEksplisit.py` | Mengubah teks angka menjadi bilangan bulat dengan `int()`. |
| `CastingImplisit.py` | Contoh Python mengubah bilangan bulat menjadi desimal saat operasi hitung. |
| `CastingInt().py` | Mengubah teks angka menjadi `int`. |
| `CastingPloat().py` | Mengubah teks angka menjadi `float`. |
| `CastingStr().py` | Mengubah bilangan menjadi teks dengan `str()`. |
| `CastingBool().py` | Mengubah nilai menjadi `bool`. |
| `CastingInput.py` | Mengubah input menjadi angka dan menggabungkan angka dengan teks. |
| `KonversiList().py` | Mengubah teks menjadi list berisi karakter. |
| `KonversiTuple().py` | Mengubah list menjadi tuple. |
| `KonversiSet().py` | Mengubah list menjadi set, sehingga nilai duplikat tidak disimpan. |
| `KonversiDict().py` | Mengubah pasangan data menjadi dictionary. |
| `ErrorHandeling.py` | Menangani `ValueError` ketika teks yang bukan angka dicoba diubah menjadi integer. |
| `LatihanCasting.py` | Latihan menghitung luas persegi panjang dari input pengguna. |
| `LatihanCasting2.py` | Latihan membaca data pengguna dan menyimpannya dalam dictionary. |

> Catatan: nama `CastingPloat().py` tampaknya salah ketik dari "CastingFloat", tetapi nama file dipertahankan agar sesuai dengan isi folder.

## Persiapan

Pastikan Python sudah terpasang. Periksa melalui Terminal atau PowerShell:

```powershell
python --version
```

Contoh-contoh dalam folder ini menggunakan fitur bawaan Python, jadi tidak membutuhkan instalasi paket tambahan.

## Cara menjalankan

Buka Terminal atau PowerShell, lalu masuk ke folder project:

```powershell
cd "Modul5_Raihan"
```

Jalankan sebuah program dengan perintah `python` dan nama file. Contohnya:

```powershell
python "CastingBool().py"
```

Nama file yang mengandung tanda kurung sebaiknya ditulis di antara tanda kutip. Jalankan program satu per satu. Untuk program yang meminta input, ketik nilai sesuai petunjuk di layar.

## Hal penting tentang casting

`input()` selalu memberikan hasil berupa teks. Jika hasil input akan dihitung, ubah terlebih dahulu menjadi angka:

```python
umur = int(input("Masukkan umur: "))
```

Gunakan `int()` untuk bilangan bulat, `float()` untuk bilangan desimal, `str()` untuk teks, dan `bool()` untuk nilai benar/salah. Konversi seperti `int("abc")` tidak bisa dilakukan dan akan menghasilkan `ValueError`; lihat contoh penanganannya di `ErrorHandeling.py`.

## Saran belajar

Mulai dari `TipeData.py`, lalu coba contoh casting satu per satu. Setelah itu jalankan `LatihanCasting.py` dan `LatihanCasting2.py`. Ubah nilai atau masukan yang digunakan, lalu amati hasilnya. Jika muncul error, baca pesan error dan periksa apakah nilai yang dimasukkan sesuai dengan tipe yang diharapkan.
