# E-Kad Walimatul Urus Iyman & Alya

E-kad jemputan digital untuk majlis perkahwinan **Mohd Iyman bin Sazali** & **Nur Alya Khairina binti Zulkepeli**.

## Butiran majlis

| | |
|---|---|
| **Tuan rumah** | Hj. Sazali bin Hassan (Kie) & Hjh. Sulia binti Abdullah |
| **Tarikh** | Ahad, 27 Disember 2026 (18 Rejab 1448H) |
| **Masa** | 11.30 pagi – 5.30 petang |
| **Tempat** | No 77, Taman Angsana, 06010 Changlun, Kedah Darul Aman |
| **Lokasi** | [Google Maps](https://maps.app.goo.gl/DK6oqK9seEy1Ymhj7) · [Waze](https://waze.com/ul?ll=6.4130193,100.4293089&navigate=yes) |

## Ciri-ciri e-kad

- Muka depan bertema kertas kraft dengan butang **Buka Kad**
- Butiran penuh majlis dan kiraan detik ke hari majlis
- Butang **Simpan ke Kalendar** (Google Calendar)
- Butang navigasi **Waze** dan **Google Maps**, serta kod QR lokasi
- Senarai untuk dihubungi dengan butang Telefon dan WhatsApp
- Bar menu di bawah: Tarikh, Lokasi, Hubungi
- Ilustrasi capybara comel: sepasang pengantin (bersongkok & berbunga) di muka depan, seekor dengan pin lokasi, dan seekor dengan buah oren di penutup kad
- Font: Poppins, dan Mrs Saint Delafield untuk nama di muka depan

Semua gambar (latar kraft, bunga, kod QR, capybara) sudah dimasukkan dalam `index.html`, jadi tiada fail lain diperlukan.

## Cara pasang di GitHub Pages

1. Muat naik `index.html` dan `README.md` ke repo ini.
2. Pergi ke **Settings → Pages**.
3. Di bahagian *Build and deployment*, pilih **Deploy from a branch**, kemudian pilih branch `main` dan folder `/ (root)`. Tekan **Save**.
4. Tunggu 1–2 minit. E-kad boleh dibuka di:
   `https://<nama-pengguna>.github.io/<nama-repo>/`

## Nama tetamu pada muka depan

Tambah `#kepada-` dan nama tetamu di hujung link. Gunakan `-` sebagai ganti ruang:

```
https://<nama-pengguna>.github.io/<nama-repo>/#kepada-Pak-Ali-sekeluarga
```

Muka depan akan tertulis **"Kepada Pak Ali sekeluarga"**. Tanpa nama, ia tertulis "Kepada tetamu yang dihormati".

## Untuk dihubungi

| Nama | Telefon |
|---|---|
| Hj. Sazali (Kie) | 019 447 3536 |
| Hjh. Sulia | 012 470 3536 |
| Durra | 011 2840 4896 |
| Ilmie | 018 461 1408 |

## Mengubah kandungan

Buka `index.html` dan cari teks yang hendak diubah, contohnya tarikh atau nombor telefon. Senarai nombor telefon untuk dihubungi berada dalam bahagian `<script>` di bawah fail, pada senarai `contacts`. Kiraan detik pula berdasarkan tarikh `2026-12-27T11:30:00+08:00`.
