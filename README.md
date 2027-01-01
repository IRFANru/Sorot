<div align="center">

<img src="assets/Sorot-Logo.png" width="104" alt="Logo Sorot Studio">

# Sorot Studio

**Buat subtitle yang mengikuti suara, kata demi kata.**

Transkripsi, koreksi waktu, dan animasi teks dalam satu editor untuk Windows 10 dan 11 x64.

[**Unduh Sorot Studio v1.1.0**](https://github.com/IRFANru/Sorot/releases/download/v1.1.0/Sorot-Studio-v1.1.0.exe) · [Semua rilis](https://github.com/IRFANru/Sorot/releases)

![Pergantian template, posisi teks dan sorotan per kata di Sorot Studio](assets/Sorot-Preview.gif)

</div>

> **Saat pertama dibuka**, Sorot mengunduh sekitar 905 MB komponen dan model Whisper Small. Siapkan internet dan minimal 4 GB ruang kosong. Setelah persiapan selesai, kamu bisa membuat subtitle secara lokal tanpa internet.

## Baru di v1.1.0

- Ganti template tanpa menggeser posisi tiap subtitle. Ukuran teks, kapitalisasi dan pembagian baris tetap mengikuti pengaturanmu.
- Tentukan nama dan folder hasil ekspor. Pantau progres render, lalu klik **Tampilkan di Explorer** untuk memilih file hasilnya. Sorot menambahkan nomor jika nama sudah dipakai.
- Gunakan Ctrl+Z untuk membatalkan edit dan Ctrl+Y untuk mengulanginya. Geser waveform secara horizontal dan atur pintasan di menu Pengaturan.
- Mulai dari proyek kosong atau lanjutkan lewat **File → Proyek terbaru**. Pilih preset saat membuat subtitle, lihat estimasi waktu transkripsi atau batalkan proses.
- Sorot memakai kembali gambar waveform dan tata letak teks saat pemutaran.

[Riwayat perubahan](CHANGELOG.md)

**Sudah memakai versi sebelumnya?** Simpan proyek, lalu buka **Help → Cek pembaruan → Cek versi terbaru**. Unduh ke folder pilihan, tutup versi lama dan jalankan EXE baru. Perbarui pintasan lama jika perlu. Pada akun Windows yang sama, Sorot memakai kembali komponen yang sudah disiapkan. Folder `Models` yang kamu taruh sendiri di samping EXE perlu ikut dipindah jika kamu pindah folder.

<details>
<summary><b>Lokasi file dan pengelolaan model</b></summary>

EXE bisa disimpan di folder pilihan. Buka **Pengaturan → Penyimpanan dan unduhan** untuk melihat lokasi komponen dan membuka folder data.

| File | Lokasi |
| --- | --- |
| Komponen awal dan Whisper Small | `%LOCALAPPDATA%\Sorot Studio\Runtime-1` |
| Medium dan Large v3 Turbo | `%LOCALAPPDATA%\Sorot Studio\models` atau subfolder `Sorot Models` di lokasi pilihan |
| EXE pembaruan | Konfirmasikan folder tujuan setiap kali mengunduh |
| Preset, pengaturan, tata letak dan autosave | `%LOCALAPPDATA%\Sorot Studio` |
| Proyek yang disimpan manual | Folder yang kamu pilih saat menyimpan |

Perubahan lokasi tidak memindahkan unduhan lama. Unduh model tambahan lewat `Ctrl+M`. Untuk menghapus model tambahan di lokasi terpilih, aktifkan Small terlebih dahulu lalu klik **Hapus**. Sorot mencoba Recycle Bin. Jika tidak tersedia, penghapusan permanen memerlukan konfirmasi terpisah. Small dan model eksternal tidak dapat dihapus dari menu ini.

</details>

<details>
<summary><b>Preferensi, cadangan dan reset</b></summary>

- **Simpan preferensi** menghasilkan file `.sorotsettings` berisi pilihan model, bahasa, mode, istilah khusus, Snap dan opsi membuka proyek terakhir. Periksa istilah khusus sebelum membagikannya. Kunci API, jalur folder, pilihan model API spesifik dan preset gaya tidak ikut. Model eksternal diwakili Small.
- **Muat preferensi** memerlukan model lokal terkait sudah tersedia. Untuk preset gaya gunakan **Preset**.
- **Reset preferensi** mengembalikan Small, Indonesia, Akurat, istilah kosong, Snap aktif dan mulai dari proyek kosong. Folder, proyek, preset, tata letak dan kredensial tetap disimpan.
- Saat pertama menemukan data lama, v1.0.1 menyalin pengaturan, preset, tata letak, penunjuk proyek terakhir dan file autosave yang tersedia ke `%LOCALAPPDATA%\Sorot Studio\Backup-v1.1.0`. Simpan salinan video dan proyek manual secara terpisah. Jangan unggah folder cadangan ke GitHub.

</details>

## Dari klip ke subtitle

1. **Impor video** dengan `Ctrl+I`. Tekan `Ctrl+M`, pilih Whisper Small, bahasa Indonesia dan mode Akurat. Masukkan nama atau istilah khusus seperti `Lucia, GOTY` lalu simpan.
2. **Klik Buat subtitle**, pilih preset dan mulai transkripsi. Setelah selesai, buka editor dan pilih baris untuk melihat bagian yang ingin diperiksa. Klik dua kali kolom Teks untuk memperbaiki ejaan. Geser tepi blok pada waveform untuk menyelaraskan waktu dengan suara.
3. **Pilih Template** dan coba animasi Pop. Nonaktifkan **Terapkan ke semua subtitle** jika hanya satu kalimat yang perlu tampil berbeda.
4. **Simpan proyek** dengan `Ctrl+S`. Tekan `Ctrl+E` untuk memilih format, kualitas dan resolusi. Tentukan nama dan folder hasil. Secara bawaan hasil satu klip masuk ke subfolder `Sorot` di sebelah video asli.

![Editor dengan daftar subtitle, video vertikal, template dan waveform](assets/Sorot-Editor.png)

## Atur posisi dan gaya

Aktifkan **Edit di preview** untuk menggeser teks. Gunakan **Snap** agar teks menempel ke tengah video atau garis panduan. Tahan Alt untuk bergerak bebas. Tarik garis dari penggaris dan klik kanan untuk menghapusnya. Garis bantu tidak ikut diekspor.

![Pengaturan font, warna dan posisi dengan panduan sepertiga layar](assets/Sorot-Gaya.png)

- **Gaya berulang** — Simpan preset di panel Template. Gunakan **Preset** untuk memindahkan file `.sorotpreset` ke PC lain.
- **Tata letak** — Seret judul panel ke tepi untuk membagi ruang atau ke tengah untuk menggabungkan tab. Gunakan **Layout** untuk membuka panel yang tertutup dan menyimpan susunan.
- **Pratinjau** — Pilih Fit untuk melihat seluruh video. Tahan Shift sambil menyeret untuk menggeser tampilan yang diperbesar. Full, Half dan Quarter hanya memengaruhi kualitas pratinjau.

## Pilih hasil ekspor

| Tujuan | Pengaturan |
| --- | --- |
| Video siap unggah | Aktifkan Hardsub dan pilih MP4 H.264 atau H.265 |
| Lapisan teks untuk editor video | Pilih MOV transparan ProRes 4444 tanpa audio. Letakkan di track atas dan sejajarkan awal klip. Ukuran file bisa besar. |
| Subtitle terpisah | Matikan Render video dan pilih SRT |
| Subtitle dengan gaya | Pilih ASS. Tampilan bergantung pada pemutar dan font yang terpasang. |
| Banyak klip sekaligus | Tekan `Ctrl+B`, tambahkan klip, pilih preset, bahasa, folder dan format lalu mulai antrean |

## Panduan teknis

Unduh EXE dan SHA256SUMS.txt dari [halaman rilis](https://github.com/IRFANru/Sorot/releases/latest). Setelah verifikasi, buka EXE untuk pertama kali, tinjau lisensi dan pilih **Unduh dan buka**.

<details>
<summary><b>Persiapan pertama dan verifikasi unduhan</b></summary>



Unduh hanya dari [IRFANru/Sorot](https://github.com/IRFANru/Sorot/releases). Satu EXE tanpa installer. File ini belum ditandatangani secara digital. Cek hash di PowerShell dari folder unduhan dan bandingkan hasilnya dengan SHA256SUMS.txt.

    Get-FileHash .\Sorot-Studio-v1.1.0.exe -Algorithm SHA256

- Windows x64 dengan .NET Framework 4.8 dan Microsoft Visual C++ Runtime x64. Jika DLL runtime tidak ditemukan, pasang [runtime dari Microsoft](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- Siapkan internet untuk unduhan awal sekitar 905 MB dan sedikitnya 4 GB ruang kosong. Komponen disimpan per akun di %LOCALAPPDATA%\Sorot Studio\Runtime-1. Memindahkan EXE ke PC baru akan memerlukan persiapan ulang.
- NVIDIA opsional menambah unduhan sekitar 435 MB. Pilih hanya jika GPU dan driver mendukung CUDA 12 serta kamu menyetujui ketentuan NVIDIA. Jika tidak dipilih, transkripsi lokal dapat menggunakan CPU. Tahan Shift saat membuka Sorot untuk menampilkan persiapan lagi. Menonaktifkan centang tidak menghapus pustaka yang sudah diunduh.
- Jika jaringan terputus, buka kembali EXE untuk mencoba lagi. Paket yang sudah selesai diverifikasi tetap tersedia. Jangan hapus folder data yang menyimpan proyek dan preset.
- Sorot tidak mengunggah klip ke GitHub. Pilih model lokal untuk menjaga pemrosesan audio di PC.


</details>

<details>
<summary><b>Simpan dan pindah PC</b></summary>

**File → Simpan sebagai** menyimpan proyek .sorot. Simpan video aslinya juga karena proyek hanya mencatat lokasinya. Gunakan **File → Proyek terbaru** atau riwayat autosave untuk melanjutkan. Jika video dipindah, tunjukkan lokasi baru ketika diminta.

Simpan gaya dari panel Template. Untuk memindahkannya, gunakan **Preset** untuk menyimpan dan memuat .sorotpreset. Sebelum ganti versi, tutup aplikasi dan salin folder data lokal beserta proyek dan video ke cadangan pribadi.


</details>

<details>
<summary><b>Model dan privasi</b></summary>

Whisper Small diunduh saat persiapan pertama. Medium dan Large v3 Turbo dapat diunduh dari pengaturan. Hybrid memakai Small dan Large v3 Turbo sehingga membutuhkan waktu lebih lama. Periksa kembali nama dan istilah sebelum publikasi.

Mode lokal memproses audio di komputer. OpenAI, Gemini dan Groq memerlukan internet dan API key sendiri. Penggunaan layanan bisa berbayar. Audio dan istilah dapat dikirim ke penyedia terpilih setelah konfirmasi. Koreksi Gemini mengirim teks. Timing kata OpenAI diperkirakan dengan Small.

Aplikasi menyimpan pengaturan, riwayat proyek, lokasi media dan preset di `%LOCALAPPDATA%\Sorot Studio`. Penyimpanan API key opsional menggunakan Windows Credential Manager. Jangan bagikan folder data, kredensial atau file proyek pribadi. Unduhan model menghubungi Hugging Face. Pengecekan versi menghubungi GitHub secara manual.


</details>

<details>
<summary><b>Pembaruan</b></summary>

Buka **Help → Cek pembaruan**. Sumber pembaruan dikunci ke [IRFANru/Sorot](https://github.com/IRFANru/Sorot). Klik **Cek versi terbaru**. Baca catatan rilis lalu unduh ke folder baru. Aplikasi mencocokkan SHA-256 dari GitHub. Tutup versi lama, lalu jalankan EXE baru secara manual. Jangan gunakan repo yang tidak dikenal.

Jika belum ada rilis stabil atau checksum belum tersedia, periksa halaman Releases dan identitas penerbit. Cek **Help → Riwayat versi** atau CHANGELOG.md untuk informasi versi.


</details>

<details>
<summary><b>Pintasan</b></summary>

| Tombol | Fungsi |
| --- | --- |
| Ctrl+I | Impor video |
| Ctrl+M | Model, bahasa dan pengaturan |
| Ctrl+O | Buka proyek |
| Ctrl+S / Ctrl+Shift+S | Simpan / Simpan sebagai |
| Ctrl+Shift+O | Proyek terakhir |
| Ctrl+B | Batch render |
| Ctrl+E | Ekspor |
| F1 | Panduan |


</details>

## Komponen

Lihat [NOTICES.md](NOTICES.md), [lisensi Python](PYTHON-LICENSE.txt) dan [ketentuan Sorot](LICENSE.md).
