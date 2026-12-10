UNDANGAN DIGITAL WAHYUNINGSIH & RIYANTO
Versi revisi berdasarkan desain Canva, foto prewedding terbaru, font Moontime, dan kode Kirim Ucapan yang dilampirkan.

PERUBAHAN VISUAL
- Foto prewedding terbaru (unggahan revisi terakhir) menggantikan foto sebelumnya.
- Ornamen nama transparan "The Wedding of Ayu & Riyan" dipakai pada bagian hero.
- Video memakai rasio asli 720:1306 dan object-fit: contain agar tidak terpotong.
- Bagian bawah video diberi gradasi gelap dan ditumpangtindihkan sedikit dengan foto berikutnya untuk mempertahankan transisi shadow.
- Motif background dibuat lebih lembut dengan lapisan warna krem 50%.
- Font: Great Vibes, Lora, dan Poppins dimuat dari Google Fonts.
- Font Moontime Regular dimuat secara lokal dari assets/moontime-regular.ttf melalui @font-face, sehingga tidak bergantung pada koneksi Google Fonts.
- Great Vibes, Lora, dan Poppins tetap dimuat dari Google Fonts.
- Susunan konten dan ornamen mengikuti empat screenshot desain Canva yang diberikan.

ISI FOLDER
- index.html: halaman undangan.
- assets/: foto, ornamen, video pembuka, musik, dan nama pengantin.

CARA TES
1. Ekstrak ZIP.
2. Buka index.html melalui browser untuk melihat desain.
3. Untuk tes audio/video yang lebih akurat, jalankan melalui hosting HTTPS.
4. Klik Buka Undangan. Musik dimulai setelah interaksi tersebut, sedangkan video berjalan muted agar tidak mematikan musik.

CARA UPDATE DI VERCEL MELALUI GITHUB
1. Ekstrak ZIP di komputer.
2. Buka repository GitHub yang terhubung ke Vercel.
3. Upload/replace index.html dan seluruh folder assets ke root repository.
4. Commit changes ke branch yang dipakai Vercel.
5. Tunggu deployment berstatus Ready, lalu buka domain undangan.

NAMA TAMU PERSONAL
Tambahkan parameter ?to=Nama%20Tamu pada akhir URL.
Contoh:
https://undangan-wahyuningsih-riyanto.vercel.app/?to=Bapak%20Andi

PENTING: KIRIM UCAPAN
Kode yang dilampirkan memakai window.dataSdk dan file SDK khusus dari lingkungan asalnya (path /_sdk/...). SDK tersebut tidak ikut tersedia ketika website dipindahkan ke Vercel.
Untuk menjaga tampilan dan interaksi form pada versi ini, fungsi dataSdk diganti dengan localStorage. Artinya:
- Ucapan dapat ditambahkan, ditampilkan, dan dihapus saat diuji pada browser yang sama.
- Ucapan belum dibagikan/sinkron antarperangkat atau antar-browser.
- Kata sandi admin "890" berada di JavaScript sisi browser dan bukan perlindungan keamanan.
Agar semua tamu dapat melihat ucapan yang sama, bagian ini perlu dihubungkan ke database online seperti Supabase. Jangan anggap guestbook localStorage ini sebagai penyimpanan publik final.

CATATAN
- Video pembuka diputar muted karena file MP4 tidak memiliki trek audio.
- Musik diputar terpisah dari video.
- Tautan Google Maps memakai pencarian alamat pada desain; periksa pin lokasi sebelum membagikan undangan.
