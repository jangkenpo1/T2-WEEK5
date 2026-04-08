# Tugas 2 - Membuat Halaman Frontend Web dengan CSS

# pembuatan portofolio pribadi.

# Deskripsi Proyek

Proyek ini merupakan rancangan website portofolio statis dengan konsep one-page (satu halaman penuh) yang dirancang untuk menampilkan profil, deskripsi diri, keahlian (skill), serta daftar tugas atau proyek yang telah dikerjakan.

Dalam proses perancangan tampilan, saya menggunakan kerangka kerja Bootstrap 5. Penggunaan Bootstrap bertujuan untuk mempercepat proses penyusunan tata letak serta memastikan tampilan website responsif pada berbagai ukuran device.

# Mekanisme Kerja Website

Website ini bekerja dengan prinsip pemanfaatan class pada HTML. pada line ke-7 html saya mengimport bootstrap.css sehingga saya bisa menggunakan semua style class yang telah dibuat, dengan cara memanggil class yang diinginkan pada bootstrap saya bisa mengambil tampilannya tanpa menulis code dari awal.

# Beberapa kategori class Bootstrap yang digunakan dalam pengembangan website ini antara lain:

- Grid & Tata Letak
    container (wadah utama), row (baris), col-md-6 (pembagian kolom 50% pada layar ukuran menengah).
- Komponen Visual
    navbar, card, btn btn-primary (tombol utama), badge (label), progress.
- Tipografi & Spasi
    text-center (teks rata tengah), fw-bold (teks tebal), lead (paragraf utama), mb-4 (margin-bottom), py-5 (padding vertikal).
Modularitas: Penggunaan Multi-Class dalam Satu Elemen

Kelebihan bootstrap yaitu dia menyediakan utility classes, jadi saya bisa menggabunngkan bebrapa class langsung pada satu line yang cuma diberikan tanda spasi sebagai pemisah, sehingga bisa memberikan kombinasi tampilan yang saya inginkan.

Contoh implementasi pada bagian foto profil:

<div class="bg-light rounded-circle mx-auto border border-5 border-white shadow-lg overflow-hidden">
    <img src="assets/Image/Profile.png" alt="Foto Profil">
</div>

Penjelasan fungsi setiap class:

- bg-light
    Memberikan warna latar belakang abu-abu terang.
- rounded-circle
    Mengubah bentuk elemen menjadi lingkaran dengan border-radius: 50%.
- mx-auto
    Mengatur margin kiri dan kanan secara otomatis sehingga elemen berada di tengah secara horizontal.
- border
    Menambahkan garis tepi pada elemen.
- border-5  
    Mengatur ketebalan garis tepi.
- border-white
    Memberikan warna putih pada garis tepi.
- shadow-lg
    Menambahkan efek bayangan untuk memberikan kesan visual tiga dimensi.
- overflow-hidden
    Memastikan konten di dalam elemen tidak keluar dari batas bentuk lingkaran.

Dengan mengombinasikan beberapa class tersebut, tampilan foto profil dapat saya buat secara rapi dan menarik tanpa perlu menuliskan CSS secara kompleks.