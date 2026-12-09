# Kalkulator & Materi Tekanan Uap Jenuh

Aplikasi web statis berbasis **HTML, CSS, dan JavaScript** untuk menghitung tekanan uap jenuh air ($P_{\text{sat}}$) pada berbagai suhu sekaligus menyajikan ringkasan materi termodinamika dasar.

## Fitur Utama
- **Kalkulator Interaktif:** Menghitung tekanan uap jenuh berdasarkan input suhu pengguna.
- **Dukungan Multi-Satuan:**
  - Input suhu: Celcius (`°C`), Kelvin (`K`), dan Fahrenheit (`°F`).
  - Output tekanan: Kilopascal (`kPa`), Hektopascal/mbar (`hPa`), Milimeter Raksa (`mmHg`), dan Atmosfer (`atm`).
- **Persamaan Antoine Ganda:** Menggunakan konstanta Antoine yang sesuai untuk rentang suhu rendah ($\le 100\,^\circ\text{C}$) maupun suhu tinggi ($100\,^\circ\text{C} - 374\,^\circ\text{C}$).
- **Materi & Tabel Referensi:** Mencakup definisi kesetimbangan dinamis, faktor yang memengaruhi, hubungan dengan titik didih, rumus, serta tabel nilai acuan.

## Cara Menjalankan
1. Simpan kode kalkulator sebagai `kalkulator-uap-jenuh.html`.
2. Klik dua kali file tersebut atau buka menggunakan browser modern (Chrome, Edge, Firefox, Safari).
3. Masukkan nilai suhu, pilih satuan suhu, lalu klik **Hitung Tekanan Uap Jenuh** (atau ubah nilai langsung).

## Dasar Perhitungan
Kalkulator menggunakan **Persamaan Antoine**:

$$\log_{10}(P) = A - \frac{B}{C + T}$$

- $P$: Tekanan uap jenuh dalam `mmHg`
- $T$: Suhu dalam `°C`
- Konstanta air ($\le 100\,^\circ\text{C}$): $A = 8{,}07131$, $B = 1730{,}63$, $C = 233{,}426$
- Konstanta air ($100\,^\circ\text{C} - 374\,^\circ\text{C}$): $A = 8{,}14019$, $B = 1810{,}94$, $C = 244{,}485$

## Catatan & Batasan
- Perhitungan difokuskan pada **air murni** pada rentang suhu $-50\,^\circ\text{C}$ hingga $374\,^\circ\text{C}$ (batas titik kritis air).
- Tidak memerlukan koneksi internet atau instalasi server/dependensi tambahan.
