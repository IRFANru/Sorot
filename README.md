# Sorot Studio

Editor subtitle closed source untuk Windows 10/11 x64. Transkripsikan klip, rapikan timing lewat waveform, dan ekspor subtitle dengan highlight serta animasi per kata.

## Sebelum mulai

Unduh hanya dari [IRFANru/Sorot](https://github.com/IRFANru/Sorot/releases). Satu EXE tanpa installer. File ini belum ditandatangani secara digital. Cek hash di PowerShell dari folder unduhan dan bandingkan hasilnya dengan SHA256SUMS.txt.

    Get-FileHash .\Sorot-Studio-v1.0.0.exe -Algorithm SHA256

- Windows x64 dengan .NET Framework 4.8 dan Microsoft Visual C++ Runtime x64. Jika DLL runtime tidak ditemukan, pasang [runtime dari Microsoft](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- Siapkan internet untuk unduhan awal sekitar 905 MB dan sedikitnya 4 GB ruang kosong. Komponen disimpan per akun di %LOCALAPPDATA%\Sorot Studio\Runtime-1. Memindahkan EXE ke PC baru akan memerlukan persiapan ulang.
- NVIDIA opsional menambah unduhan sekitar 435 MB. Pilih hanya jika GPU dan driver mendukung CUDA 12 serta kamu menyetujui ketentuan NVIDIA. Jika tidak dipilih, transkripsi lokal dapat menggunakan CPU. Tahan Shift saat membuka Sorot untuk menampilkan persiapan lagi. Menonaktifkan centang tidak menghapus pustaka yang sudah diunduh.
- Jika jaringan terputus, buka kembali EXE untuk mencoba lagi. Paket yang sudah selesai diverifikasi tetap tersedia. Jangan hapus folder data yang menyimpan proyek dan preset.
- Sorot tidak mengunggah klip ke GitHub. Pilih model lokal untuk menjaga pemrosesan audio di PC.

## Mulai dalam lima langkah

1. Buka [GitHub Releases](https://github.com/IRFANru/Sorot/releases/latest). Unduh Sorot-Studio-v1.0.0.exe dan SHA256SUMS.txt. Cocokkan SHA-256 menggunakan perintah di bawah, lalu buka EXE. Pada penggunaan pertama, tinjau lisensi dan pilih **Unduh dan buka**. Tunggu hingga editor terbuka.
2. Klik **Impor** untuk memilih klip. Buka **Ctrl+M**, pilih Small untuk pemrosesan lokal, bahasa Indonesia dan mode Akurat. Tambahkan nama tokoh atau istilah penting, pisahkan dengan koma. Simpan pengaturan.
3. Klik **Transkripsi**. Klik satu baris untuk melihat cuplikannya. Klik dua kali pada kolom Teks untuk mengoreksi kata. Tarik tepi blok waveform untuk mengubah waktu mulai atau akhir.
4. Buka **Template**. Matikan **Terapkan ke semua subtitle** untuk mengatur satu baris. Di **Gaya dan posisi**, pilih font, warna dan animasi. Aktifkan Edit di preview untuk menyeret teks.
5. Simpan proyek dengan **Ctrl+S** sebelum ekspor. Klik **Ekspor** dan pilih format. Hasil ekspor satu klip ada di subfolder Sorot di sebelah video asli.

## Memilih hasil

| Kebutuhan | Pilihan |
| --- | --- |
| Video dengan teks permanen | MP4 H.264 atau H.265, aktifkan Hardsub |
| Teks animasi di atas video lain | MOV transparan ProRes 4444 tanpa audio. Letakkan di track atas, sejajarkan awal klip. File bisa besar. |
| Subtitle biasa | Matikan Render video dan centang SRT |
| Teks dengan gaya | Centang ASS. Hasil tergantung dukungan pemutar dan font yang terpasang. |
| Banyak video | Batch render, tambahkan klip, pilih preset, bahasa, folder hasil dan format, lalu mulai antrean |

## Workspace dan preview

- Seret judul panel ke tepi panel lain untuk membagi area, atau ke tengah untuk menggabungkan tab. Klik ganda untuk melepas panel. Buka Layout untuk menampilkan panel yang tertutup atau menyimpan susunan.
- Fit menyesuaikan ukuran video. Gunakan Shift sambil menyeret untuk menggeser gambar saat diperbesar. Full, Half dan Quarter hanya mengubah tampilan preview.
- Pilih Safe margin, Rule of thirds, grid atau garis tengah. Aktifkan Ruler dan tarik garis dari penggaris atas atau kiri. Klik kanan garis untuk menghapus.
- Snap menempelkan teks ke tengah video dan panduan aktif. Tahan Alt saat menyeret untuk bergerak bebas. Garis bantu tidak ikut diekspor.

## Simpan dan pindah PC

**File → Simpan sebagai** menyimpan proyek .sorot. Simpan video aslinya juga karena proyek hanya mencatat lokasinya. Gunakan **File → Proyek terakhir** atau riwayat autosave untuk melanjutkan. Jika video dipindah, tunjukkan lokasi baru ketika diminta.

Simpan gaya dari panel Template. Untuk memindahkannya, gunakan **File → Preset** untuk menyimpan dan memuat .sorotpreset. Sebelum ganti versi, tutup aplikasi dan salin folder data lokal beserta proyek dan video ke cadangan pribadi.

## Model dan privasi

Whisper Small diunduh saat persiapan pertama. Medium dan Large v3 Turbo dapat diunduh dari pengaturan. Hybrid memakai Small dan Large v3 Turbo sehingga membutuhkan waktu lebih lama. Periksa kembali nama dan istilah sebelum publikasi.

Mode lokal memproses audio di komputer. OpenAI, Gemini dan Groq memerlukan internet dan API key sendiri. Penggunaan layanan bisa berbayar. Audio dan istilah dapat dikirim ke penyedia terpilih setelah konfirmasi. Koreksi Gemini mengirim teks. Timing kata OpenAI diperkirakan dengan Small.

Aplikasi menyimpan pengaturan, riwayat proyek, lokasi media dan preset di `%LOCALAPPDATA%\Sorot Studio`. Penyimpanan API key opsional menggunakan Windows Credential Manager. Jangan bagikan folder data, kredensial atau file proyek pribadi. Unduhan model menghubungi Hugging Face. Pengecekan versi menghubungi GitHub secara manual.

## Pembaruan

Buka **Help → Cek pembaruan**. Sumber pembaruan dikunci ke [IRFANru/Sorot](https://github.com/IRFANru/Sorot). Klik **Cek versi terbaru**. Baca catatan rilis lalu unduh ke folder baru. Aplikasi mencocokkan SHA-256 dari GitHub. Tutup versi lama, lalu jalankan EXE baru secara manual. Jangan gunakan repo yang tidak dikenal.

Jika belum ada rilis stabil atau checksum belum tersedia, periksa halaman Releases dan identitas penerbit. Cek **Help → Riwayat versi** atau CHANGELOG.md untuk informasi versi.

## Pintasan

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

## Komponen

Lihat [NOTICES.md](NOTICES.md), [lisensi Python](PYTHON-LICENSE.txt) dan [ketentuan Sorot](LICENSE.md).
