# Modul 11: Destruktor pada Python

Repositori ini berisi contoh dan latihan untuk memahami **destruktor** dalam
pemrograman berorientasi objek menggunakan Python. Materi utamanya adalah
metode khusus `__del__()`, yang dapat dijalankan ketika sebuah objek dibersihkan.

## Tujuan pembelajaran

Setelah mencoba contoh-contoh di folder ini, kamu diharapkan memahami:

- Perbedaan `__init__()` untuk menyiapkan objek dan `__del__()` untuk proses
  pembersihan objek.
- Pengaruh cakupan variabel (scope) dan referensi terhadap masa hidup objek.
- Contoh penggunaan pembersihan objek untuk menutup file.

## Daftar berkas

| Berkas | Penjelasan |
| --- | --- |
| `KonsepDestruktor.py` | Membuat objek, lalu menghapus referensi bernama `obj` dengan `del`. |
| `LatihanDestruktor.py` | Contoh sederhana objek koneksi database. Koneksi di sini hanya berupa teks, bukan koneksi database sungguhan. |
| `DestruktorSkalaLingkup.py` | Membuat objek di dalam fungsi. Variabel lokalnya tidak lagi tersedia setelah fungsi selesai. |
| `DestruktorSkalaLingkup2.py` | Mengembalikan objek dari fungsi dan menyimpannya agar objek tetap dapat digunakan. |
| `StudiKasus.py` | Membuka file `contoh.txt`, menulis data, lalu menutup file melalui destruktor. |
| `TugasDestruktor.py` | Contoh pengelola file yang menulis data ke `output.txt`. |
| `contoh.txt` | File yang digunakan oleh contoh pada `StudiKasus.py`. |
| `output.txt` | File yang digunakan oleh contoh pada `TugasDestruktor.py`. |

## Persiapan

Pastikan Python sudah terpasang. Contoh-contoh ini tidak memerlukan paket
tambahan; `pathlib` yang digunakan untuk mengatur lokasi file sudah tersedia
di Python.

Buka terminal di folder project ini, lalu jalankan salah satu berkas, misalnya:

```bash
python KonsepDestruktor.py
```

Di Windows, perintah berikut juga dapat digunakan jika Python Launcher tersedia:

```powershell
py KonsepDestruktor.py
```

Ganti nama berkas untuk mencoba contoh lainnya, misalnya
`python DestruktorSkalaLingkup2.py`.

## Memahami contoh

`__init__()` berjalan ketika objek dibuat. Pada contoh `KonsepDestruktor.py`,
`del obj` menghapus nama/referensi `obj`. Jika tidak ada referensi lain ke objek
tersebut, Python dapat membersihkan objek dan menjalankan `__del__()`.

Menghapus nama tidak selalu langsung menghancurkan objek. Pada
`DestruktorSkalaLingkup2.py`, fungsi mengembalikan objek dan hasilnya disimpan
di `objek_baru`, sehingga objek masih dapat digunakan setelah fungsi selesai.

Contoh pengelola file membuka file dengan mode `"w"`. Mode ini membuat file
jika belum ada, tetapi **mengganti isi lama** jika file sudah ada. Karena itu,
menjalankan `StudiKasus.py` atau `TugasDestruktor.py` akan menulis ulang file
teks yang digunakan oleh contoh tersebut.

## Catatan penting

Waktu `__del__()` dijalankan tidak selalu dapat dipastikan, karena bergantung
pada proses pengelolaan memori Python. Karena itu, destruktor bukan pilihan
terbaik untuk memastikan file atau koneksi selalu ditutup tepat waktu.

Untuk penggunaan file sehari-hari, bentuk `with` lebih aman dan lebih mudah
dipahami:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Contoh data\n")
```

File akan ditutup otomatis setelah blok `with` selesai. Contoh destruktor dalam
modul ini terutama digunakan untuk mempelajari siklus hidup objek.
