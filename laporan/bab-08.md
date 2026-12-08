## BAB VIII: HARDENING CONTAINER, SECRETS, TRIVY, DAN PRIVATE REGISTRY

**Disusun untuk Memenuhi Tugas Mata Kuliah:** Workshop DevOps
**Oleh:** Ibram Maulana Akhsanul Qasasi
**NRP:** 3126640014
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya

### Menyiapkan direktori Bab 8

![Gambar 1](../assets/bab8/image004.png)

*Gambar 1 Menyiapkan Struktur Direktori Praktikum Bab 8*

Pada Gambar 1, dilakukan pemeriksaan struktur direktori Bab 8 sekaligus pengaturan hak akses pada beberapa direktori penting menggunakan perintah chmod 700. Pengaturan ini memberikan hak akses penuh kepada pemilik direktori, sedangkan pengguna lain tidak diberikan akses. Selanjutnya, dibuat file .gitkeep pada direktori reports untuk mempertahankan keberadaan direktori tersebut. Perintah pemeriksaan permission yang pertama belum berhasil karena tidak mencantumkan nama file atau direktori sebagai objek pemeriksaan. Setelah diperbaiki dengan menambahkan nama direktori, hasilnya menunjukkan bahwa seluruh direktori secrets, registry, registry/certs, dan registry/auth telah memiliki permission 700. Dengan demikian, pengaturan hak akses direktori untuk kebutuhan keamanan Bab 8 telah berhasil diterapkan.

Membuat 12 file konfigurasi dan script

### Membuat file .env.example

![Gambar 2](../assets/bab8/image005.png)

*Gambar 2 Membuat Template Konfigurasi Environment*

Pada Gambar 2, dibuat file .env.example yang berfungsi sebagai template konfigurasi untuk kebutuhan praktikum. Di dalamnya terdapat informasi mengenai image aplikasi, alamat private registry, serta autentikasi yang diperlukan untuk mengakses registry.

![Gambar 3](../assets/bab8/image006.png)

*Gambar 3 Membuat File Environment dan Mengatur Hak Akses*

Pada Gambar 3, template konfigurasi yang telah disiapkan disalin menjadi file .env sebagai konfigurasi lokal yang digunakan selama praktikum. Selanjutnya, dilakukan pembatasan hak akses untuk melindungi informasi konfigurasi agar tidak dapat dibaca atau diubah oleh pengguna lain.

![Gambar 4](../assets/bab8/image007.png)

*Gambar 4 Memeriksa File Environment*

Pemeriksaan pada Gambar 4 dilakukan untuk memastikan bahwa kedua file konfigurasi telah tersedia di direktori kerja. Tahap ini sekaligus memastikan bahwa proses pembuatan file dan pengaturan hak akses telah berjalan sesuai kebutuhan praktikum.

### Membuat file .gitignore

![Gambar 5](../assets/bab8/image008.png)

*Gambar 5 Membuka dan Melakukan Konfigurasi File .gitignore*

Pada Gambar 5, dilakukan konfigurasi file .gitignore untuk menentukan file dan direktori yang tidak perlu disertakan dalam repository Git. Pengaturan ini bertujuan untuk mencegah informasi sensitif, file konfigurasi lokal, serta berkas sementara praktikum ikut terunggah ke repository.

![Gambar 6](../assets/bab8/image009.png)

*Gambar 6 Memeriksa File .gitignore*

Pemeriksaan pada Gambar 6 dilakukan untuk memastikan bahwa konfigurasi pengecualian telah tersimpan dengan benar. Dengan demikian, file .gitignore siap digunakan untuk mengatur berkas yang diabaikan oleh Git selama praktikum.

### Membuat file .dockerignore

![Gambar 7](../assets/bab8/image010.png)

*Gambar 7 Membuka dan Melakukan Konfigurasi File .dockerignore*

Pada Gambar 7, dilakukan konfigurasi file .dockerignore untuk menentukan berkas dan direktori yang dikecualikan dari build context Docker. Pengaturan ini bertujuan untuk mencegah file sensitif dan berkas yang tidak diperlukan ikut disertakan dalam proses pembangunan image.

![Gambar 8](../assets/bab8/image011.png)

*Gambar 8 Memeriksa File .dockerignore*

Pemeriksaan pada Gambar 8 dilakukan untuk memastikan bahwa konfigurasi pengecualian telah tersimpan dengan benar. Dengan adanya pengaturan tersebut, file dan direktori yang telah ditentukan tidak akan disertakan dalam build context Docker.

### Membuat file app/requirements.txt

![Gambar 9](../assets/bab8/image012.png)

*Gambar 9 Membuka dan Melakukan Konfigurasi File requirements.txt*

Pada Gambar 9, dilakukan konfigurasi file requirements.txt yang berisi daftar pustaka Python yang dibutuhkan oleh aplikasi. Setiap pustaka ditentukan versinya agar dependency yang digunakan selama proses pembangunan dan menjalankan aplikasi tetap konsisten.

![Gambar 10](../assets/bab8/image013.png)

*Gambar 10 Memeriksa File requirements.txt*

Pemeriksaan pada Gambar 10 dilakukan untuk memastikan bahwa daftar dependency telah tersimpan dengan benar. File ini nantinya digunakan sebagai acuan untuk memasang pustaka yang dibutuhkan ketika proses pembangunan image Docker berlangsung.

### Membuat file app/app.py

![Gambar 11](../assets/bab8/image014.png)

*Gambar 11 Membuat dan Mengonfigurasi File app.py*

Pada Gambar 11, dibuat aplikasi sederhana menggunakan Flask yang menyediakan halaman utama untuk menampilkan informasi status aplikasi serta endpoint untuk memeriksa kondisi kesehatannya. Aplikasi ini juga dirancang untuk memeriksa keberadaan secret yang nantinya akan dipasang ke dalam container tanpa menampilkan isi informasi rahasia tersebut.

![Gambar 12](../assets/bab8/image015.png)

*Gambar 12 Memeriksa File app.py*

Pemeriksaan pada Gambar 12 dilakukan untuk memastikan bahwa kode aplikasi telah tersimpan dengan benar. File ini nantinya digunakan sebagai aplikasi utama yang dijalankan di dalam container Docker.

### Membuat file app/Dockerfile

![Gambar 13](../assets/bab8/image016.png)

*Gambar 13 Membuat dan Mengonfigurasi File Dockerfile*

Pada Gambar 13, dibuat Dockerfile yang berisi tahapan pembangunan image aplikasi Flask. Konfigurasi menggunakan pendekatan multi-stage build untuk memisahkan proses pemasangan dependency dengan lingkungan aplikasi yang dijalankan. Selain itu, diterapkan penggunaan pengguna non-root, pembatasan akses, serta pemeriksaan kesehatan container untuk meningkatkan keamanan aplikasi.

![Gambar 14](../assets/bab8/image017.png)

*Gambar 14 Pembuatan dan Pemeriksaan File Secret Aplikasi*

Pada Gambar 14, dilakukan pembuatan file app_secret.txt yang berisi nilai acak untuk digunakan sebagai secret aplikasi. Selanjutnya, akses terhadap file tersebut dibatasi agar hanya pemiliknya yang dapat membaca dan mengubah isinya. Hasil pemeriksaan menunjukkan bahwa file app_secret.txt berhasil dibuat berdampingan dengan app_secret.txt.example di dalam direktori secrets/.

### Membuat file secrets/app_secret.txt.example

![Gambar 15](../assets/bab8/image018.png)

*Gambar 15 Membuat File Contoh Secret*

Pada Gambar 15, dibuat file contoh yang berfungsi sebagai acuan penyimpanan informasi rahasia aplikasi. File ini disiapkan untuk memberikan gambaran format secret yang nantinya akan digunakan oleh container tanpa mencampurkannya langsung ke dalam image aplikasi.

### Membuat file compose.yaml

![Gambar 16](../assets/bab8/image019.png)

*Gambar 16 Membuat dan Mengonfigurasi File compose.yaml*

Konfigurasi pada Gambar 16 mengatur layanan aplikasi, private registry, dan Trivy dalam satu lingkungan Docker Compose. Setiap layanan dilengkapi pengaturan yang mendukung keamanan container, seperti pembatasan hak akses, penggunaan filesystem read-only, pembatasan sumber daya, serta pengelolaan secret dan jaringan.

### Membuat script scripts/generate-registry-assets.sh

![Gambar 17](../assets/bab8/image020.png)

*Gambar 17 Membuat Script generate-registry-assets.sh*

Pada Gambar 17, dibuat script untuk membantu proses persiapan kebutuhan private registry. Script tersebut digunakan untuk menghasilkan sertifikat TLS sebagai pengaman komunikasi serta berkas autentikasi yang digunakan untuk membatasi akses ke registry.

### Membuat script scripts/scan-image.sh

![Gambar 18](../assets/bab8/image021.png)

*Gambar 18 Membuat Script scan-image.sh*

Script pada Gambar 18 disiapkan untuk melakukan pemindaian keamanan terhadap image aplikasi menggunakan Trivy. Proses ini mencakup pemeriksaan kerentanan, konfigurasi, dan kemungkinan keberadaan informasi rahasia. Script juga menghasilkan laporan pemindaian serta Software Bill of Materials (SBOM) sebagai dokumentasi komponen yang terdapat dalam image.

### Membuat script scripts/push-registry.sh

![Gambar 19](../assets/bab8/image022.png)

*Gambar 19 Membuat Script push-registry.sh*

Pada Gambar 19, dibuat script untuk mengelola proses pengiriman image aplikasi ke private registry. Sebelum image dikirim, script memeriksa status hasil pemindaian keamanan. Selanjutnya, proses autentikasi, pengiriman, pengambilan kembali image, serta pemeriksaan informasi registry dilakukan untuk memastikan proses distribusi berjalan dengan baik.

### Membuat script scripts/verify-hardening.sh

![Gambar 20](../assets/bab8/image023.png)

*Gambar 20 Membuat Script verify-hardening.sh*

Script pada Gambar 20 digunakan untuk memeriksa penerapan keamanan pada container dan private registry. Pemeriksaan mencakup penggunaan pengguna non-root, pembatasan filesystem, penghapusan Linux capabilities, penerapan No New Privileges, pengelolaan secret, pembatasan sumber daya, serta pengujian akses aplikasi dan autentikasi registry.

Izin Eksekusi dan Validasi Statis

### Memberikan izin eksekusi pada seluruh script

![Gambar 21](../assets/bab8/image024.png)

*Gambar 21 Memberikan Izin Eksekusi pada Script*

Pada Gambar 21, dilakukan pengaturan hak akses terhadap seluruh script Bash yang telah dibuat. Pengaturan ini bertujuan agar setiap script dapat dijalankan secara langsung pada tahapan praktikum berikutnya.

### Memvalidasi sintaks script Bash

![Gambar 22](../assets/bab8/image025.png)

*Gambar 22 Memvalidasi Sintaks Script Bash*

Validasi pada Gambar 22 dilakukan terhadap seluruh script yang terdapat dalam direktori scripts. Pemeriksaan ini bertujuan untuk memastikan struktur penulisan dan sintaks setiap script telah sesuai sehingga dapat mengurangi kemungkinan kesalahan ketika dijalankan.

### Memvalidasi kode Python

![Gambar 23](../assets/bab8/image026.png)

*Gambar 23 Memvalidasi Sintaks Kode Python*

Pada Gambar 23, dilakukan pemeriksaan terhadap kode Python pada aplikasi Flask untuk memastikan tidak terdapat kesalahan sintaks. Pemeriksaan ini diperlukan agar aplikasi dapat diproses dengan baik ketika dijalankan di dalam container.

### Memvalidasi konfigurasi Docker Compose

![Gambar 24](../assets/bab8/image027.png)

*Gambar 24 Memeriksa File .gitignore*

Validasi konfigurasi Docker Compose dilakukan untuk memeriksa struktur dan konsistensi pengaturan layanan, jaringan, volume, serta kebutuhan container lainnya. Melalui pemeriksaan pada Gambar 24, konfigurasi dipastikan siap digunakan sebagai dasar pengoperasian lingkungan praktikum.

### Membuat secret, sertifikat, dan akun registry

![Gambar 25](../assets/bab8/image028.png)

*Gambar 25 Pembuatan Secret, Sertifikat TLS, dan Akun Registry*

Pada Gambar 25, dilakukan pembuatan secret aplikasi, sertifikat TLS, dan akun autentikasi untuk private registry. Proses tersebut menghasilkan sertifikat yang digunakan untuk mengamankan komunikasi dengan registry serta file autentikasi untuk membatasi akses pengguna. Hasil eksekusi menunjukkan bahwa seluruh aset registry berhasil dibuat.

![Gambar 26](../assets/bab8/image029.png)

*Gambar 26 Pemeriksaan Hak Akses dan Sertifikat TLS*

Pada Gambar 26, dilakukan pemeriksaan dan penyesuaian hak akses pada file secret serta direktori dan file pendukung registry. File app_secret.txt yang sebelumnya memiliki permission 440 diubah menjadi 444 agar bersifat hanya-baca, sedangkan direktori secrets, registry, registry/certs, dan registry/auth tetap menggunakan permission 700 untuk membatasi akses hanya kepada pemiliknya. Sertifikat registry dan file autentikasi juga diperiksa, dengan hasil permission masing-masing 644 untuk sertifikat publik serta 640 untuk private key dan file htpasswd. Selanjutnya, dilakukan pemeriksaan sertifikat menggunakan OpenSSL. Hasilnya menunjukkan bahwa sertifikat menggunakan identitas localhost dengan penerbit yang sama, yaitu localhost, serta memiliki masa berlaku dari 15 November 2026 hingga 15 November 2027. Sertifikat juga mencantumkan localhost dan alamat IP 127.0.0.1 sebagai Subject Alternative Name (SAN), sehingga dapat digunakan untuk mengidentifikasi registry melalui kedua alamat tersebut.

### Memercayai CA Registry pada Docker Engine

![Gambar 27](../assets/bab8/image030.png)

*Gambar 27 Konfigurasi Sertifikat CA pada Docker Engine*

Pada Gambar 27, dilakukan konfigurasi sertifikat CA agar Docker Engine mempercayai sertifikat TLS yang digunakan oleh private registry. Sertifikat yang telah dibuat sebelumnya disalin ke direktori sertifikat Docker untuk registry lokal. Selanjutnya, layanan Docker dimulai ulang agar konfigurasi tersebut dapat diterapkan. Setelah itu, dilakukan pemeriksaan konfigurasi Docker Engine menggunakan perintah docker info untuk melihat rentang alamat IP yang dikategorikan sebagai insecure registry. Hasil pemeriksaan menunjukkan ::1/128 untuk alamat loopback IPv6 dan 127.0.0.0/8 untuk alamat loopback IPv4. Hal ini menunjukkan bahwa Docker mengenali kedua rentang alamat lokal tersebut sebagai rentang insecure registry. Seluruh perintah berhasil dijalankan tanpa menampilkan pesan kesalahan.

Membangun dan menjalankan container dengan konfigurasi hardening

### Build image aplikasi

![Gambar 28](../assets/bab8/image031.png)

*Gambar 28 Build Image Aplikasi*

Pada Gambar 28, dilakukan proses build terhadap image aplikasi dengan mengambil pembaruan dari image dasar yang digunakan. Proses tersebut berhasil diselesaikan dan menghasilkan image aplikasi bernama pens-web:1.0 yang selanjutnya digunakan untuk menjalankan container aplikasi.

### Menjalankan aplikasi dan registry

![Gambar 29](../assets/bab8/image032.png)

*Gambar 29 Menjalankan Aplikasi dan Registry*

Pada Gambar 29, aplikasi dan private registry dijalankan menggunakan Docker Compose. Hasil pemeriksaan menunjukkan bahwa container aplikasi berhasil berjalan dengan status healthy, sedangkan container registry mengalami kegagalan berulang dan berada dalam status restarting. Kondisi tersebut menunjukkan bahwa aplikasi telah berjalan, tetapi layanan registry masih memerlukan perbaikan.

### Memverifikasi respons aplikasi

![Gambar 30](../assets/bab8/image033.png)

*Gambar 30 Pengujian Respons Aplikasi*

Pada Gambar 30, dilakukan pengujian akses aplikasi melalui port 8088 pada host. Pengujian belum berhasil karena koneksi ke port tersebut ditolak. Akibatnya, aplikasi belum dapat memberikan respons dalam format JSON sebagaimana yang diharapkan.

![Gambar 31](../assets/bab8/image034.png)

*Gambar 31 Pemeriksaan Log Container Registry*

Pada Gambar 31, dilakukan pemeriksaan log container registry untuk mengetahui penyebab layanan mengalami kegagalan berulang. Hasil pemeriksaan menunjukkan bahwa registry tidak dapat mengakses berkas autentikasi htpasswd karena mengalami masalah izin akses (permission denied).

![Gambar 32](../assets/bab8/image035.png)

*Gambar 32 Pemeriksaan Izin Akses Berkas Registry*

Pada Gambar 32, dilakukan pemeriksaan terhadap direktori autentikasi, berkas htpasswd, serta identitas pengguna pada sistem. Hasilnya menunjukkan bahwa berkas autentikasi hanya dapat diakses oleh pemiliknya, sedangkan proses registry di dalam container berjalan menggunakan pengguna root. Informasi tersebut digunakan untuk menentukan penyesuaian izin akses berkas yang diperlukan.

![Gambar 33](../assets/bab8/image036.png)

*Gambar 33 Penyesuaian Izin Akses Berkas Registry*

Pada Gambar 33, dilakukan penyesuaian grup kepemilikan dan izin akses pada berkas autentikasi serta kunci privat sertifikat registry. Penyesuaian ini bertujuan agar proses registry dapat membaca kedua berkas tersebut tanpa memberikan akses yang terlalu luas.

![Gambar 34](../assets/bab8/image037.png)

*Gambar 34 Menjalankan Kembali Container Registry*

Pada Gambar 34, container registry dijalankan kembali setelah penyesuaian izin akses dilakukan. Hasil pemeriksaan menunjukkan bahwa container registry berhasil berjalan dengan status Up, sehingga kendala akses terhadap berkas autentikasi telah teratasi.

![Gambar 35](../assets/bab8/image038.png)

*Gambar 35 Pengujian Ulang Akses Aplikasi*

Pada Gambar 35, dilakukan pengujian ulang terhadap aplikasi melalui port 8088. Namun, koneksi masih belum berhasil meskipun container aplikasi telah berjalan dengan status healthy dan registry sudah aktif. Kondisi tersebut menunjukkan bahwa kendala akses aplikasi belum sepenuhnya teratasi.

![Gambar 36](../assets/bab8/image039.png)

*Gambar 36 Penyesuaian Konfigurasi Jaringan pada Compose.yaml*

Pada Gambar 36, dilakukan penyesuaian konfigurasi jaringan app-net pada berkas compose.yaml. Pengaturan jaringan internal diubah menjadi jaringan dengan driver bridge agar pemetaan port aplikasi ke host dapat diterapkan oleh Docker.

![Gambar 37](../assets/bab8/image040.png)

*Gambar 37 Menjalankan Ulang Container dan Memverifikasi Respons Aplikasi*

Pada Gambar 37, container aplikasi dan registry dibuat ulang agar menggunakan konfigurasi jaringan yang telah diperbarui. Hasil pemeriksaan menunjukkan bahwa kedua container berhasil berjalan, dengan aplikasi berstatus healthy dan port 8088 berhasil dipetakan ke port 8080 pada container. Pengujian selanjutnya menghasilkan respons JSON dengan status running. Informasi tersebut juga menunjukkan bahwa secret berhasil dipasang dan aplikasi berjalan menggunakan pengguna non-root. Dengan demikian, aplikasi berhasil dijalankan dan dapat diakses melalui port yang telah dikonfigurasi.

Melakukan pengujian keamanan container

### Menjalankan Negative Test Hardening

![Gambar 38](../assets/bab8/image041.png)

*Gambar 38 Hasil awal verifikasi keamanan aplikasi*

*Gambar 38 menunjukkan hasil awal pengujian hardening aplikasi. Sebagian besar pemeriksaan berhasil, termasuk penggunaan UID non-root, pembatasan penulisan pada root filesystem, penggunaan tmpfs, penghapusan Linux capabilities, dan aktivasi NoNewPrivs. Namun, pemeriksaan akses secret masih gagal karena aplikasi belum memiliki izin untuk membaca file secret.*

![Gambar 39](../assets/bab8/image042.png)

*Gambar 39 Pemeriksaan hak akses file secret dan identitas pengguna aplikasi*

Pada Gambar 39, dilakukan pemeriksaan terhadap izin akses file secret serta identitas pengguna yang menjalankan aplikasi. Hasilnya menunjukkan bahwa file secret hanya dapat dibaca oleh pemiliknya, sedangkan aplikasi berjalan menggunakan UID dan GID 10001. Perbedaan hak akses tersebut menyebabkan aplikasi tidak dapat membaca file secret.

![Gambar 40](../assets/bab8/image043.png)

*Gambar 40 Penyesuaian hak akses file secret*

*Gambar 40 memperlihatkan penyesuaian kepemilikan grup dan izin akses pada file secret. Grup file diubah agar sesuai dengan GID aplikasi, kemudian izin baca diberikan kepada pemilik dan grup. Dengan demikian, aplikasi dapat membaca secret tanpa memberikan akses kepada pengguna lain.*

![Gambar 41](../assets/bab8/image044.png)

*Gambar 41 Hasil pengujian ulang hardening aplikasi*

Setelah penyesuaian dilakukan, Gambar 41 menunjukkan bahwa pemeriksaan akses secret berhasil dan seluruh pengujian hardening aplikasi lainnya juga memperoleh status PASS. Akan tetapi, pemeriksaan akses anonim terhadap registry masih gagal dengan status 000. Oleh karena itu, pengujian hardening belum sepenuhnya berhasil dan pemeriksaan konektivitas registry masih perlu dilakukan.

![Gambar 42](../assets/bab8/image045.png)

*Gambar 42 Penambahan Jaringan Akses pada Konfigurasi Registry*

Pada Gambar 42, konfigurasi layanan registry diperbarui dengan menambahkan jaringan registry-access sebagai jaringan kedua selain registry-net. Jaringan registry-net tetap menggunakan pengaturan internal untuk mempertahankan isolasi, sedangkan registry-access menggunakan driver bridge agar registry dapat diakses melalui port 5000 pada host. Pengaturan keamanan lainnya, seperti read-only filesystem, penghapusan seluruh Linux capabilities, dan no-new-privileges, tetap diterapkan pada container registry.

![Gambar 43](../assets/bab8/image046.png)

*Gambar 43 Pengujian Akses Registry dan Verifikasi Hardening*

Pada Gambar 43, layanan registry dibuat ulang agar konfigurasi jaringan yang telah diperbarui diterapkan. Hasil pemeriksaan menunjukkan bahwa port 5000 berhasil dipublikasikan melalui alamat lokal 127.0.0.1:5000. Pengujian akses tanpa autentikasi menghasilkan respons HTTP 401, yang menandakan bahwa registry telah aktif dan menolak permintaan anonim. Selanjutnya, pengujian hardening berhasil memverifikasi seluruh 11 kontrol keamanan dengan status PASS, sehingga seluruh pemeriksaan pada Kotak Perintah F telah terpenuhi.

### Menyimpan Bukti Konfigurasi Runtime

![Gambar 44](../assets/bab8/image047.png)

*Gambar 44 Penyimpanan bukti konfigurasi runtime aplikasi*

*Gambar 42 memperlihatkan proses penyimpanan informasi konfigurasi runtime container aplikasi dan konfigurasi image ke dalam direktori laporan. Kedua berkas JSON tersebut digunakan sebagai bukti konfigurasi keamanan aplikasi, termasuk pengaturan container dan konfigurasi image yang digunakan selama praktikum.*

Memindai image menggunakan Trivy dan menghasilkan SBOM

### Menjalankan Script scan-image.sh

![Gambar 45](../assets/bab8/image048.png)

![Gambar 46](../assets/bab8/image049.png)

*Gambar 45 Kegagalan Pemindaian Image akibat Keterbatasan Ruang Sementara*

Pada Gambar 45, proses pemindaian keamanan image menggunakan Trivy mengalami kegagalan ketika mengunduh vulnerability database. Proses tersebut terhenti karena ruang penyimpanan sementara pada container tidak mencukupi, sehingga muncul pesan no space left on device. Akibatnya, pemindaian belum dapat diselesaikan.

![Gambar 47](../assets/bab8/image050.png)

*Gambar 46 Pemeriksaan Kapasitas Penyimpanan Sistem*

*Gambar 46 memperlihatkan pemeriksaan kapasitas penyimpanan menggunakan informasi filesystem dan penggunaan sumber daya Docker. Hasilnya menunjukkan bahwa filesystem utama masih memiliki ruang kosong sekitar 930 GB, sedangkan penggunaan image Docker mencapai 4,241 GB. Hal ini mengarahkan pemeriksaan pada kapasitas penyimpanan sementara di dalam container Trivy, bukan pada keterbatasan ruang filesystem utama.*

![Gambar 48](../assets/bab8/image051.png)

*Gambar 47 Penyesuaian Kapasitas Temporary Filesystem Trivy*

Pada Gambar 47, konfigurasi layanan Trivy diperbarui dengan meningkatkan kapasitas temporary filesystem pada direktori /tmp menjadi 512 MB. Penyesuaian ini dilakukan agar proses pengunduhan dan ekstraksi vulnerability database memiliki ruang sementara yang lebih memadai. Pengaturan keamanan container lainnya tetap dipertahankan.

![Gambar 49](../assets/bab8/image060.png)

![Gambar 50](../assets/bab8/image052.png)

*Gambar 48 Pemindaian Image dan Hasil Security Gate*

*Gambar 48 menunjukkan bahwa proses pemindaian berhasil dilanjutkan setelah kapasitas penyimpanan sementara diperbesar. Namun, hasil pemeriksaan menemukan kerentanan dengan tingkat HIGH atau CRITICAL yang masih dapat diperbaiki. Oleh karena itu, security gate memberikan status BLOCKED dan meminta agar temuan pada laporan diperiksa sebelum image digunakan.*

![Gambar 51](../assets/bab8/image053.png)

![Gambar 52](../assets/bab8/image054.png)

*Gambar 49 Pemeriksaan Laporan Hasil Pemindaian*

Pada Gambar 49, laporan hasil pemindaian Trivy diperiksa melalui berkas trivy-gate.txt. Laporan tersebut digunakan untuk mengetahui rincian kerentanan yang menyebabkan security gate memberikan status BLOCKED, sehingga dapat menjadi dasar dalam menentukan pembaruan yang diperlukan pada image aplikasi.

![Gambar 53](../assets/bab8/image055.png)

*Gambar 50 Pembangunan Ulang Image Aplikasi*

*Gambar 50 memperlihatkan proses pembangunan ulang image aplikasi dengan mengambil pembaruan dari image dasar. Tahap ini dilakukan setelah peninjauan hasil pemindaian dan penyesuaian yang diperlukan pada konfigurasi pembangunan image. Tujuannya adalah menghasilkan image aplikasi yang telah diperbarui untuk menjalani pemindaian keamanan kembali.*

![Gambar 54](../assets/bab8/image056.png)

*Gambar 51 Keberhasilan Security Gate dan Pembuatan Laporan*

Pada Gambar 51, pemindaian ulang menunjukkan bahwa image aplikasi telah memenuhi persyaratan security gate. Proses berakhir dengan status PASS, disertai keberhasilan pembuatan laporan pemindaian, SBOM (Software Bill of Materials), dan checksum sebagai bukti hasil pemeriksaan keamanan image.

### Periksa Status dan checksum

![Gambar 55](../assets/bab8/image057.png)

*Gambar 52 Verifikasi Status Security Gate dan Integritas Laporan*

*Gambar 52 menunjukkan bahwa berkas gate-status.txt berisi status PASS. Selanjutnya, pemeriksaan checksum menghasilkan status OK pada seluruh berkas laporan, yaitu hasil pemindaian image, SBOM, konfigurasi Trivy, hasil pemindaian secret, dan laporan security gate. Hasil tersebut menunjukkan bahwa seluruh berkas yang diperiksa sesuai dengan checksum yang tercatat.*

### Menguji serta mengisi private registry

![Gambar 56](../assets/bab8/image058.png)

*Gambar 53 Pengujian Push dan Pull Image pada Private Registry*

Pada Gambar 53, pengujian diawali dengan memastikan bahwa registry aktif dan menolak akses tanpa autentikasi melalui respons HTTP 401. Selanjutnya, proses autentikasi berhasil dilakukan dan image aplikasi pens-web:1.0 berhasil dikirim ke private registry. Pengujian dilanjutkan dengan mengambil kembali image tersebut serta memeriksa katalog repository, daftar tag, dan digest untuk memastikan bahwa image telah tersimpan dengan benar. Setelah seluruh pengujian selesai, kredensial login dihapus dari konfigurasi Docker. Hasil akhir menunjukkan bahwa proses push, pull, pemeriksaan katalog, tag, dan digest berhasil diverifikasi dengan status PASS.

### Membuktikan secret tidak dimasukkan ke dalam image

![Gambar 57](../assets/bab8/image059.png)

*Gambar 54 Pemeriksaan Riwayat Pembangunan Image*

Pada Gambar 54, riwayat pembangunan image aplikasi diperiksa menggunakan fitur Docker History dan hasilnya disimpan ke dalam direktori laporan. Pemeriksaan ini bertujuan untuk mengetahui tahapan pembentukan image, termasuk konfigurasi user non-root, health check, serta proses pembaruan paket sistem dan Python. Hasil pemeriksaan menunjukkan bahwa konfigurasi tersebut telah tercantum dalam riwayat pembangunan image.

![Gambar 58](../assets/bab8/image002.png)

*Gambar 55 Verifikasi Secret Tidak Tersimpan dalam Image*

Pada Gambar 55, dilakukan pemeriksaan terhadap image aplikasi untuk memastikan bahwa file secret tidak tersimpan di dalam image. Pengujian memeriksa keberadaan file pada direktori /run/secrets/app_secret dan direktori /secrets. Proses selesai tanpa menampilkan pesan kesalahan karena kedua kondisi pemeriksaan terpenuhi. Hal ini menunjukkan bahwa secret tidak disertakan secara langsung dalam image aplikasi.

### Melakukan cleanup

![Gambar 59](../assets/bab8/image001.png)

*Gambar 56 Penghentian Layanan dan Pembersihan Lingkungan Docker*

Pada Gambar 56, dilakukan penghentian seluruh layanan yang digunakan selama praktikum dengan menghapus container dan jaringan Docker yang terkait. Selanjutnya, proses pembersihan dilanjutkan dengan menghapus volume yang digunakan untuk menyimpan data registry dan cache Trivy. Tahap ini bertujuan untuk membersihkan sumber daya Docker yang telah digunakan selama praktikum sehingga lingkungan pengujian tidak meninggalkan container, jaringan, maupun volume yang sudah tidak diperlukan.
