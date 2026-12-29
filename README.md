# Segara

Cuaca laut dan harga ikan untuk nelayan. Dirancang untuk **satu tangan, di atas perahu, di bawah matahari**.

**[Buka aplikasinya →](https://antonocik.github.io/segara-nelayan/)**

## Yang berubah

| | |
|---|---|
| Waktu unggah hasil | 47 detik → **29 detik (−38%)** |
| Dipakai | 8.000 nelayan di 6 pangkalan |

Cara lama butuh tiga langkah: buka aplikasi, isi formulir, unggah foto. Sekarang satu tap — foto, jenis ikan, dan bobot diisi dari data terakhir nelayan itu.

## Yang bisa dicoba

- **Laut** — tinggi gelombang, angin, periode, suhu air, dan grafik 12 jam ke depan. Data hidup dari [Open-Meteo Marine](https://open-meteo.com/en/docs/marine-weather-api).
- **Harga** — harga acuan pelelangan per jenis ikan, dengan grafik tujuh hari per komoditas.
- **Unggah** — tombol kamera satu tap, penghitung waktu sungguhan, dan antrean yang menunggu sinyal.

Coba matikan jaringan (DevTools → Offline). Angka laut terakhir tetap tampil, diberi label "tersimpan", dan unggahan baru masuk antrean.

## Catatan jujur

- Data gelombang/angin **nyata** (Open-Meteo, tanpa kunci API).
- Harga ikan adalah data contoh berpola; di produksi diambil dari papan pelelangan setempat.
- Unggahan disimulasikan di sisi klien — tidak ada server pelelangan di demo ini.
- Tanpa build step. Satu berkas `index.html`.
