## BAB IX: IAM, OIDC, PKCE, DAN RBAC DENGAN KEYCLOAK

**Disusun untuk Memenuhi Tugas Mata Kuliah:** Workshop DevOps
**Oleh:** Ibram Maulana Akhsanul Qasasi
**NRP:** 3126640014
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya

### Menyiapkan direktori Bab 9

![Gambar 1](../assets/bab9/image004.png)

*Gambar 1 Menyiapkan Struktur Direktori Praktikum Bab 9*

Pada Gambar 1, dilakukan persiapan direktori kerja untuk praktikum Bab 9 dengan membuat folder utama bab-09 beserta empat subdirektori, yaitu app, realm, scripts, dan reports. Selanjutnya, dilakukan pemeriksaan untuk memastikan direktori tersebut telah terbentuk di dalam folder docker-lab. Setelah itu, direktori kerja dipindahkan ke bab-09 dan lokasi direktori diperiksa untuk memastikan seluruh proses praktikum berikutnya dilakukan pada direktori yang sesuai.

Membuat 12 file konfigurasi dan script

### Membuat file .env.example

![Gambar 2](../assets/bab9/image005.png)

*Gambar 2 Membuat Template Konfigurasi Environment*

Pada Gambar 2, dibuat file .env.example yang berisi contoh konfigurasi variabel lingkungan untuk kebutuhan praktikum Bab 9. Konfigurasi tersebut mencakup identitas dan kredensial database PostgreSQL, akun administrator Keycloak, identitas serta secret client Flask, secret sesi aplikasi, dan kata sandi untuk akun pengguna. Nilai yang masih berupa GANTI_DENGAN_NILAI_ACAK berfungsi sebagai penanda bahwa setiap kredensial perlu diganti dengan nilai acak sebelum digunakan. File ini menjadi acuan dalam menyiapkan konfigurasi environment tanpa menyimpan kredensial asli secara langsung.

### Membuat file .gitignore

![Gambar 3](../assets/bab9/image006.png)

*Gambar 3 Membuat dan Melakukan Konfigurasi File .gitignore*

Pengaturan pengecualian berkas dalam repositori Git dilakukan melalui file .gitignore, sebagaimana ditunjukkan pada Gambar 3. Pengaturan ini mencakup file konfigurasi yang berpotensi menyimpan informasi sensitif, hasil laporan sementara, serta berkas cache dan sementara yang dihasilkan Python. Pengecualian tersebut membantu menjaga keamanan informasi sekaligus membuat repositori tetap bersih dari berkas yang tidak diperlukan.

### Membuat file .dockerignore

![Gambar 4](../assets/bab9/image007.png)

*Gambar 4 Membuat dan Melakukan Konfigurasi File .dockerignore*

Untuk menghindari penyertaan berkas yang tidak diperlukan ke dalam konteks pembangunan image Docker, dibuat file .dockerignore seperti terlihat pada Gambar 4. Pengaturan ini mengecualikan file konfigurasi sensitif, direktori Git, laporan, skrip pendukung, konfigurasi realm, serta berkas sementara Python. Dengan demikian, hanya berkas yang diperlukan aplikasi yang disertakan dalam proses pembangunan image.

### Membuat file realm/devsecops-lab-realm.json

![Gambar 5](../assets/bab9/image008.png)

*Gambar 5 Membuat dan Melakukan Konfigurasi File devsecops-lab-realm.json*

Berkas konfigurasi realm disiapkan untuk mengatur identitas dan hak akses pengguna dalam lingkungan praktikum. Pengaturan di dalamnya mencakup pembentukan realm khusus, pengelolaan sesi autentikasi, perlindungan terhadap percobaan login berulang, serta pembagian hak akses berdasarkan peran viewer dan admin. Selain itu, konfigurasi ini menghubungkan aplikasi Flask dengan Keycloak melalui mekanisme autentikasi OpenID Connect serta menyediakan dua akun pengguna dengan tingkat akses yang berbeda. Seluruh pengaturan tersebut disusun dalam konfigurasi realm Keycloak sebagaimana ditampilkan pada Gambar 5.

### Membuat file app/requirements.txt

![Gambar 6](../assets/bab9/image009.png)

*Gambar 6 Membuat dan Mengonfigurasi File requirements.txt*

File requirements.txt digunakan untuk mencatat daftar pustaka tambahan yang dibutuhkan oleh aplikasi Flask. Seperti ditunjukkan pada Gambar 6, daftar tersebut mencakup Flask sebagai kerangka kerja aplikasi web, Authlib untuk mendukung proses autentikasi, serta Gunicorn sebagai server aplikasi Python. Pencatatan dependensi ini memudahkan proses instalasi seluruh pustaka yang diperlukan agar aplikasi dapat dijalankan dengan lingkungan yang sesuai.

### Membuat file app/app.py

![Gambar 7](../assets/bab9/image010.png)

*Gambar 7 Membuat dan Mengonfigurasi File app.py*

File app.py berisi implementasi utama aplikasi Flask yang mengintegrasikan autentikasi dan pengaturan hak akses menggunakan Keycloak. Sebagaimana ditunjukkan pada Gambar 7, aplikasi ini menyediakan fitur login, logout lokal, dan logout melalui Single Sign-On (SSO), serta menyimpan informasi identitas dan peran pengguna setelah proses autentikasi berhasil. Selain itu, diterapkan mekanisme Role-Based Access Control (RBAC) untuk membatasi akses ke halaman berdasarkan peran viewer atau admin. Aplikasi juga menyediakan halaman utama untuk menampilkan informasi pengguna, endpoint pemeriksaan kesehatan aplikasi, serta penanganan kesalahan pada proses autentikasi.

### Membuat file app/Dockerfile

![Gambar 8](../assets/bab9/image011.png)

*Gambar 8 Membuat File Dokckerfile*

Dockerfile disusun untuk membangun image aplikasi Flask dengan menerapkan beberapa praktik keamanan dan efisiensi. Proses pembangunannya menggunakan multi-stage build agar lingkungan akhir hanya memuat kebutuhan aplikasi, sementara dependensi dipasang pada tahap terpisah. Selain itu, aplikasi dijalankan menggunakan pengguna non-root untuk membatasi hak akses di dalam container. Konfigurasi ini juga mencakup pemeriksaan kesehatan aplikasi dan pengaturan Gunicorn sebagai server untuk menjalankan aplikasi pada port 5000, sebagaimana ditampilkan pada Gambar 8.

### Membuat file compose.yaml

![Gambar 9](../assets/bab9/image012.png)

*Gambar 9 Membuat dan Mengonfigurasi File compose.yaml*

File compose.yaml digunakan untuk mengatur pembangunan dan pengoperasian tiga layanan utama, yaitu PostgreSQL sebagai basis data, Keycloak sebagai penyedia autentikasi, dan Flask sebagai aplikasi yang menerapkan pengelolaan hak akses. Ketiga layanan tersebut dihubungkan melalui jaringan internal agar komunikasi antarlayanan dapat berlangsung secara terkontrol. Konfigurasi yang ditampilkan pada Gambar 9 juga mencakup penyimpanan data secara persisten, pemeriksaan kesehatan layanan, pembatasan penggunaan sumber daya, serta penerapan beberapa pengaturan keamanan pada setiap container. Selain itu, akses layanan dari host dibatasi melalui pengikatan port ke alamat lokal sehingga layanan tidak terbuka secara langsung ke jaringan luar.

### Membuat file scripts/generate-env.sh

![Gambar 10](../assets/bab9/image013.png)

*Gambar 10 Membuat Script generate-env.sh*

Script generate-env.sh dibuat untuk menghasilkan file konfigurasi lingkungan yang berisi kredensial dan informasi autentikasi bagi layanan PostgreSQL, Keycloak, dan Flask. Proses pembuatannya memanfaatkan generator nilai acak untuk menghasilkan kata sandi dan kunci rahasia sehingga setiap kredensial tidak perlu ditentukan secara manual. Script ini juga dilengkapi pemeriksaan untuk mencegah penimpaan file konfigurasi yang sudah tersedia serta pengaturan izin akses agar file hanya dapat dibaca oleh pemiliknya. Dengan demikian, pengelolaan kredensial dapat dilakukan secara lebih aman, sebagaimana ditunjukkan pada Gambar 10.

### Membuat script scripts/validate-lab.sh

![Gambar 11](../assets/bab9/image014.png)

*Gambar 11 Membuat Script validate-lab.sh*

Script validate-lab.sh disiapkan untuk memeriksa kesesuaian konfigurasi dan struktur aplikasi sebelum lingkungan praktikum dijalankan. Pemeriksaan mencakup validitas konfigurasi realm Keycloak, pengaturan autentikasi OpenID Connect, pembagian peran pengguna, serta sintaks program Flask. Selain itu, script memeriksa penerapan beberapa pengaturan keamanan pada Dockerfile dan konfigurasi Docker Compose. Apabila file konfigurasi lingkungan sudah tersedia, script juga melakukan validasi terhadap konfigurasi layanan Docker Compose. Seluruh pemeriksaan tersebut membantu memastikan komponen laboratorium telah memenuhi ketentuan awal, sebagaimana diperlihatkan pada Gambar 11.

### Membuat file scripts/negative-tests.sh

![Gambar 12](../assets/bab9/image015.png)

*Gambar 12 Membuat Script negative-test.sh*

Script negative-tests.sh digunakan untuk menguji penerapan kebijakan keamanan dengan mengirimkan sejumlah permintaan yang seharusnya ditolak oleh sistem. Pengujian meliputi akses ke halaman viewer dan admin tanpa login, penggunaan alamat pengalihan yang tidak terdaftar, permintaan autentikasi tanpa PKCE, serta percobaan menggunakan metode Direct Access Grant yang telah dinonaktifkan. Setiap respons sistem dibandingkan dengan status yang diharapkan untuk memastikan bahwa mekanisme pembatasan akses dan autentikasi berjalan sesuai konfigurasi. Rangkaian pengujian tersebut disusun dalam script sebagaimana ditampilkan pada Gambar 12.

### Membuat file scripts/collect-evidence.sh

![Gambar 13](../assets/bab9/image016.png)

*Gambar 13 Membuat Script collect-evidence.sh*

Script collect-evidence.sh dibuat untuk mengumpulkan bukti konfigurasi dan kondisi layanan selama pelaksanaan praktikum. Informasi yang dikumpulkan meliputi status container, daftar image, konfigurasi layanan, log aktivitas, serta hasil pemeriksaan kesehatan Keycloak dan aplikasi Flask. Script ini juga menghasilkan checksum untuk beberapa berkas sumber guna membantu memverifikasi integritasnya. Sebagai langkah pengamanan, dilakukan pemeriksaan untuk memastikan kredensial sensitif tidak tersimpan dalam direktori laporan. Seluruh bukti tersebut dikumpulkan secara otomatis ke dalam direktori reports/, sebagaimana ditunjukkan pada Gambar 13.

Izin Eksekusi dan Validasi Statis

### Memberikan Izin Eksekusi dan Memeriksa Keamanan File .env

![Gambar 14](../assets/bab9/image017.png)

*Gambar 14 Memberikan Izin Eksekusi Script dan Periksa .env*

*Gambar 14 memperlihatkan proses pemberian izin eksekusi pada seluruh script serta pemeriksaan terhadap file .env yang telah dibuat sebelumnya. Pemeriksaan dilakukan untuk memastikan bahwa izin akses file hanya diberikan kepada pemiliknya. Selain itu, seluruh nilai kredensial disamarkan ketika ditampilkan pada terminal agar informasi sensitif tidak terekspos.*

### Melakukan Validasi Konfigurasi dan Komponen Layanan

![Gambar 15](../assets/bab9/image018.png)

*Gambar 15 Hasil Validasi Statis dan Pemeriksaan Komponen Layanan*

Validasi statis berhasil dilakukan tanpa menemukan kesalahan pada konfigurasi realm Keycloak maupun kebijakan OIDC dan RBAC. Pemeriksaan kemudian dilanjutkan dengan memastikan bahwa layanan PostgreSQL, Keycloak, dan Flask telah terdaftar dalam Docker Compose beserta image yang digunakan. Hasil pemeriksaan tersebut, sebagaimana ditunjukkan pada Gambar 15, memastikan bahwa seluruh komponen utama lingkungan praktikum telah terdefinisi sesuai kebutuhan.

### Build dan Menjalankan Laboratorium

![Gambar 16](../assets/bab9/image019.png)

*Gambar 16 Proses Mengunduh Image Layanan*

Proses pengunduhan image dilakukan untuk menyiapkan kebutuhan layanan PostgreSQL dan Keycloak sebelum laboratorium dijalankan. Seperti terlihat pada Gambar 16, kedua image berhasil diunduh, sedangkan image aplikasi Flask tidak ditemukan pada registry karena image tersebut perlu dibangun secara lokal berdasarkan konfigurasi Dockerfile. Oleh karena itu, proses pengunduhan untuk image Flask tidak berhasil dan dilanjutkan dengan tahap pembangunan image secara mandiri.

![Gambar 17](../assets/bab9/image020.png)

*Gambar 17 Proses Membangun Image Aplikasi Flask*

Setelah image aplikasi Flask tidak tersedia pada registry, pembangunan image dilakukan secara lokal menggunakan Dockerfile yang telah disiapkan. Proses ini mencakup penyiapan lingkungan Python, instalasi pustaka yang dibutuhkan, serta penyalinan berkas aplikasi ke dalam image. Hasil pada Gambar 17 menunjukkan bahwa seluruh tahapan pembangunan berhasil diselesaikan dan image devsecops-bab09-flask:1.0 berhasil dibuat.

![Gambar 18](../assets/bab9/image021.png)

*Gambar 18 Menjalankan Seluruh Layanan Laboratorium*

Image yang dibutuhkan telah tersedia sehingga seluruh layanan laboratorium dapat dijalankan secara bersamaan. Pada Gambar 18, jaringan internal dan volume penyimpanan berhasil dibuat, kemudian container PostgreSQL, Keycloak, dan Flask berhasil dijalankan. Layanan PostgreSQL juga telah menunjukkan status healthy, yang menandakan bahwa pemeriksaan kesehatannya berhasil dilewati.

![Gambar 19](../assets/bab9/image022.png)

*Gambar 19 Memeriksa Status Container Laboratorium*

Pemeriksaan status container dilakukan untuk mengetahui kondisi setiap layanan setelah proses startup. Berdasarkan Gambar 19, ketiga container telah berjalan, dengan PostgreSQL berstatus healthy, sedangkan aplikasi Flask masih berada pada tahap health: starting. Kondisi tersebut menunjukkan bahwa aplikasi masih dalam proses pemeriksaan kesehatan ketika status container ditampilkan. Sementara itu, kolom port hanya menampilkan port internal container tanpa informasi pemetaan ke host, sehingga pemetaan port perlu diperiksa lebih lanjut.

![Gambar 20](../assets/bab9/image023.png)

*Gambar 20 Pemeriksaan Pemetaan Port Layanan*

Pemeriksaan pemetaan port dilakukan untuk mengetahui apakah layanan Keycloak dan Flask telah terhubung dengan port pada host. Namun, hasil pada Gambar 20 menunjukkan bahwa pemetaan port belum dapat dikenali oleh Docker Compose. Kondisi tersebut ditandai dengan munculnya pesan kesalahan ketika memeriksa port Keycloak dan tidak ditemukannya port yang terdaftar untuk aplikasi Flask. Oleh karena itu, diperlukan pemeriksaan lebih lanjut terhadap penggunaan port dan konfigurasi container.

![Gambar 21](../assets/bab9/image024.png)

*Gambar 21 Pemeriksaan Konflik Penggunaan Port*

Pemeriksaan lebih lanjut dilakukan untuk mengetahui apakah terdapat layanan lain yang menggunakan port yang dibutuhkan oleh laboratorium. Hasil pada Gambar 21 menunjukkan bahwa port 8080 telah digunakan oleh container aplikasi PMB yang masih berjalan. Selain itu, pemeriksaan koneksi jaringan memperlihatkan adanya proses Docker Proxy yang sedang mendengarkan pada port tersebut. Temuan ini menunjukkan adanya konflik penggunaan port sehingga diperlukan penyesuaian pada konfigurasi pemetaan port Keycloak.

![Gambar 22](../assets/bab9/image025.png)

![Gambar 23](../assets/bab9/image026.png)

*Gambar 22 Penyesuaian Konfigurasi Docker Compose*

Konfigurasi compose.yaml disesuaikan untuk mengatasi konflik port sekaligus mengatur konektivitas antarlayanan. Seperti ditampilkan pada Gambar 22, port akses Keycloak pada host diubah menjadi 8180, sedangkan port internal layanan tetap menggunakan 8080. Konfigurasi jaringan juga disesuaikan dengan menambahkan jaringan eksternal untuk akses layanan, sementara jaringan internal tetap digunakan untuk komunikasi antarkomponen yang memerlukannya. Penyesuaian tersebut memungkinkan layanan laboratorium berjalan tanpa menggunakan port yang telah ditempati aplikasi PMB.

![Gambar 24](../assets/bab9/image027.png)

*Gambar 23 Membuat Ulang Container dan Jaringan Laboratorium*

Setelah konfigurasi diperbarui, seluruh container dan jaringan laboratorium yang sebelumnya berjalan dihentikan dan dihapus. Selanjutnya, lingkungan dijalankan kembali berdasarkan konfigurasi terbaru. Proses pada Gambar 23 menunjukkan bahwa jaringan internal dan eksternal berhasil dibuat, container PostgreSQL mencapai status healthy, serta container Keycloak dan Flask berhasil dijalankan. Dengan demikian, perubahan konfigurasi telah diterapkan pada lingkungan laboratorium.

![Gambar 25](../assets/bab9/image028.png)

*Gambar 24 Verifikasi Pemetaan Port Setelah Penyesuaian*

Hasil pemeriksaan pada Gambar 24 menunjukkan bahwa pemetaan port seluruh layanan telah berhasil diterapkan. Keycloak kini dapat diakses melalui port 8180 pada host, sedangkan antarmuka manajemennya menggunakan port 9000. Aplikasi Flask juga telah memperoleh pemetaan port 5000. Sementara itu, PostgreSQL berada pada jaringan internal dengan port 5432. Meskipun seluruh container telah berjalan, aplikasi Flask masih berada dalam tahap pemeriksaan kesehatan (health: starting), sehingga diperlukan pemeriksaan lanjutan terhadap kesiapan layanan.

![Gambar 26](../assets/bab9/image029.png)

*Gambar 25 Memeriksa Log Layanan Keycloak*

Pemeriksaan log dilakukan untuk memastikan proses inisialisasi Keycloak berjalan dengan baik. Berdasarkan Gambar 25, Keycloak berhasil menyelesaikan proses inisialisasi dan memuat konfigurasi realm devsecops-lab. Pesan bahwa realm telah tersedia menunjukkan bahwa proses impor dilewati karena realm tersebut sudah ada, bukan karena terjadi kegagalan. Pada bagian akhir log, Keycloak 26.7.2 dinyatakan berhasil dijalankan dan mendengarkan koneksi melalui port internal 8080, sedangkan antarmuka manajemennya menggunakan port 9000. Dengan demikian, layanan Keycloak telah berhasil diaktifkan.

![Gambar 27](../assets/bab9/image030.png)

*Gambar 26 Pemeriksaan Kesiapan Layanan dan Identifikasi Gangguan Aplikasi*

Pemeriksaan awal menunjukkan bahwa layanan Keycloak telah siap, tetapi aplikasi Flask belum dapat diakses melalui port 5000. Kondisi tersebut diperkuat oleh status container aplikasi yang terus mengalami restart, sedangkan PostgreSQL berada dalam kondisi sehat dan Keycloak tetap berjalan. Selain itu, pemeriksaan metadata melalui alamat Keycloak yang menggunakan port 8080 dari host menghasilkan respons 404 karena port tersebut bukan port akses eksternal yang digunakan dalam konfigurasi laboratorium. Kondisi awal dan kendala tersebut ditunjukkan pada Gambar 26 sebagai dasar untuk melakukan pemeriksaan lebih lanjut terhadap aplikasi Flask.

![Gambar 28](../assets/bab9/image031.png)

*Gambar 27 Penambahan Dependensi Requests pada Aplikasi Flask*

File requirements.txt diperbarui dengan menambahkan pustaka requests yang dibutuhkan oleh Authlib dalam proses komunikasi HTTP. Penambahan dependensi tersebut dilakukan setelah ditemukan bahwa aplikasi Flask tidak dapat dijalankan karena modul tersebut belum tersedia, sebagaimana ditunjukkan pada Gambar 27.

![Gambar 29](../assets/bab9/image032.png)

*Gambar 28 Membangun Ulang Image dan Memeriksa Status Aplikasi Flask*

Setelah dependensi dilengkapi, image aplikasi dibangun kembali dan container Flask dijalankan ulang. Hasil pemeriksaan menunjukkan bahwa aplikasi telah berstatus berjalan dan sehat, tetapi log masih mencatat kendala ketika Gunicorn mencoba membuat berkas kontrol pada direktori home yang hanya dapat dibaca. Kondisi tersebut menjadi alasan dilakukannya penyesuaian konfigurasi direktori pada tahap berikutnya, seperti terlihat pada Gambar 28.

![Gambar 30](../assets/bab9/image033.png)

*Gambar 29 Penyesuaian Direktori Home pada Dockerfile*

Untuk mengatasi kendala akses tulis pada direktori home, konfigurasi lingkungan pada Dockerfile diubah dengan menetapkan direktori /tmp sebagai lokasi home pengguna aplikasi. Penyesuaian ini memungkinkan Gunicorn menyimpan berkas kontrol pada direktori sementara yang dapat ditulisi meskipun container menggunakan sistem berkas hanya-baca. Perubahan konfigurasi tersebut ditampilkan pada Gambar 29.

![Gambar 31](../assets/bab9/image034.png)

*Gambar 30 Verifikasi Kesehatan Aplikasi Setelah Perbaikan*

Setelah image dibangun kembali dan container dijalankan ulang, aplikasi Flask berhasil beroperasi tanpa mengalami restart. Log juga menunjukkan bahwa Gunicorn telah berhasil membuat soket kontrol pada direktori sementara, sedangkan pemeriksaan kesehatan aplikasi menghasilkan status UP. Dengan demikian, Gambar 30 memperlihatkan bahwa kendala dependensi dan akses direktori telah berhasil diatasi.

![Gambar 32](../assets/bab9/image035.png)

*Gambar 31 Pemeriksaan Koneksi Internal Aplikasi Flask ke Keycloak*

Meskipun aplikasi Flask telah berjalan dengan sehat, komunikasi internal menuju Keycloak masih mengalami kegagalan ketika menggunakan alamat keycloak.localhost pada port 8180. Hal ini terjadi karena nama tersebut mengarah langsung ke alamat IP container Keycloak, sedangkan layanan Keycloak di dalam container menggunakan port 8080. Hasil pemeriksaan pada Gambar 31 menunjukkan perlunya penyesuaian alamat komunikasi agar Flask dapat mengakses Keycloak melalui jaringan internal Docker.

![Gambar 33](../assets/bab9/image036.png)

*Gambar 32 Penyesuaian Konfigurasi Backchannel dan OIDC Issuer*

Untuk mengatasi perbedaan jalur komunikasi tersebut, konfigurasi Keycloak diperbarui dengan mengaktifkan mekanisme dynamic backchannel. Selain itu, alamat OIDC_ISSUER pada layanan Flask diarahkan ke alamat internal Keycloak melalui jaringan Docker. Penyesuaian ini bertujuan agar Flask dapat mengambil metadata OIDC dan menggunakan endpoint komunikasi internal tanpa mengubah alamat eksternal yang digunakan browser untuk proses autentikasi. Perubahan konfigurasi tersebut ditunjukkan pada Gambar 32.

![Gambar 34](../assets/bab9/image037.png)

![Gambar 35](../assets/bab9/image038.png)

*Gambar 33 Verifikasi Metadata OIDC dan Kesehatan Aplikasi*

Hasil pengujian menunjukkan bahwa Flask berhasil mengambil metadata OIDC melalui alamat internal Keycloak dan memperoleh respons HTTP 200. Metadata tersebut memperlihatkan bahwa alamat issuer dan endpoint autentikasi tetap menggunakan alamat eksternal, sedangkan token endpoint yang diterima oleh aplikasi menggunakan alamat internal. Di sisi lain, pemeriksaan melalui host juga berhasil menampilkan metadata Keycloak pada port 8180, sementara aplikasi Flask tetap menghasilkan status kesehatan UP. Hasil pada Gambar 33 menunjukkan bahwa pemisahan jalur komunikasi internal dan eksternal telah diterapkan sesuai kebutuhan laboratorium.

### Menguji Login dan RBAC

![Gambar 36](../assets/bab9/image039.png)

*Gambar 34 Halaman Utama Aplikasi Flask*

*Gambar 34 menampilkan halaman utama aplikasi Flask yang diakses melalui browser. Halaman ini menjadi titik awal pengujian autentikasi dengan Keycloak, sekaligus menyediakan akses untuk memulai proses login sebelum pengguna dapat mengakses endpoint yang dilindungi.*

![Gambar 37](../assets/bab9/image040.png)

*Gambar 35 Proses Login Menggunakan Akun Mahasiswa*

Pada Gambar 35, pengguna diarahkan ke halaman login Keycloak untuk memasukkan username mahasiswa1 dan password yang telah dikonfigurasi pada file .env. Proses ini digunakan untuk menguji autentikasi pengguna melalui mekanisme OpenID Connect sebelum kembali ke aplikasi Flask.

![Gambar 38](../assets/bab9/image041.png)

*Gambar 36 Pemeriksaan Informasi Pengguna Setelah Login*

Setelah proses login berhasil, halaman utama menampilkan informasi pengguna mahasiswa1, seperti email, username, dan identitas pengguna. Namun, bagian role masih berupa daftar kosong. Kondisi tersebut menunjukkan bahwa informasi autentikasi berhasil diterima, tetapi klaim role belum terbaca oleh aplikasi Flask.

![Gambar 39](../assets/bab9/image042.png)

*Gambar 37 Penyesuaian Mapper Realm Roles pada Keycloak*

*Gambar 37 memperlihatkan konfigurasi mapper realm roles pada Keycloak yang diakses menggunakan akun administrator kcadmin. Pada konfigurasi awal, opsi penambahan role ke ID token dan UserInfo masih dinonaktifkan. Kedua opsi tersebut kemudian diaktifkan agar informasi role dari pengguna dapat disertakan dalam token dan respons UserInfo yang diterima aplikasi Flask. Penyesuaian dilakukan melalui menu Manage Realms, realm devsecops-lab, Client Scopes, roles, Mappers, dan realm roles.*

![Gambar 40](../assets/bab9/image043.png)

*Gambar 38 Verifikasi Informasi Role Pengguna Mahasiswa*

Setelah konfigurasi mapper diperbaiki, halaman utama pada Gambar 38 menampilkan informasi pengguna mahasiswa1 dengan role viewer. Hasil tersebut menunjukkan bahwa aplikasi Flask telah berhasil menerima dan membaca klaim role dari Keycloak, sehingga informasi pengguna dapat digunakan dalam proses otorisasi.

![Gambar 41](../assets/bab9/image044.png)

*Gambar 39 Pengujian Akses Endpoint Viewer oleh Mahasiswa*

Pada Gambar 39, akun mahasiswa1 berhasil mengakses endpoint Viewer dan memperoleh respons Role viewer diterima. dengan status PASS. Hasil ini membuktikan bahwa pengguna yang memiliki role viewer diberikan izin untuk mengakses endpoint tersebut.

![Gambar 42](../assets/bab9/image045.png)

*Gambar 40 Pengujian Pembatasan Akses Endpoint Admin oleh Mahasiswa*

Berbeda dengan pengujian sebelumnya, Gambar 40 menunjukkan bahwa akun mahasiswa1 tidak dapat mengakses endpoint Admin. Aplikasi memberikan respons forbidden dengan informasi bahwa role admin diperlukan. Penolakan ini menunjukkan bahwa mekanisme RBAC telah membatasi akses sesuai dengan hak pengguna.

![Gambar 43](../assets/bab9/image046.png)

*Gambar 41 Proses Login Menggunakan Akun Admin*

Pengujian berikutnya dilakukan menggunakan akun adminlab sebagaimana ditampilkan pada Gambar 41. Pengguna memasukkan username dan password yang telah dikonfigurasi pada file .env melalui halaman login Keycloak untuk menguji hak akses akun administrator aplikasi.

![Gambar 44](../assets/bab9/image047.png)

*Gambar 42 Verifikasi Informasi Role Pengguna Admin*

Setelah berhasil melakukan autentikasi, halaman utama menampilkan informasi akun adminlab beserta dua role yang dimilikinya, yaitu admin dan viewer. Informasi pada Gambar 42 menunjukkan bahwa aplikasi Flask berhasil menerima kedua role tersebut dari Keycloak.

![Gambar 45](../assets/bab9/image048.png)

*Gambar 43 Pengujian Akses Endpoint Viewer oleh Admin*

*Gambar 43 memperlihatkan hasil pengujian endpoint Viewer menggunakan akun adminlab. Aplikasi memberikan respons Role viewer diterima. dengan status PASS. Hasil ini menunjukkan bahwa akun administrator juga memiliki izin untuk mengakses endpoint Viewer karena mempunyai role viewer.*

![Gambar 46](../assets/bab9/image049.png)

*Gambar 44 Pengujian Akses Endpoint Admin oleh Admin*

Pada Gambar 44, akun adminlab berhasil mengakses endpoint Admin dan memperoleh respons Role admin diterima. dengan status PASS. Keberhasilan tersebut membuktikan bahwa pengguna dengan role admin dapat mengakses endpoint yang memiliki pembatasan khusus administrator.

### Menjalankan Negative Test Otomatis

![Gambar 47](../assets/bab9/image050.png)

*Gambar 45 Pengujian Awal Negative Testing*

*Gambar 45 menunjukkan hasil pengujian keamanan awal menggunakan skrip negative testing. Dari lima skenario yang dijalankan, dua pengujian berhasil, yaitu akses Viewer dan Admin tanpa sesi yang menghasilkan HTTP 302. Sementara itu, tiga pengujian lainnya gagal karena menghasilkan HTTP 404. Setelah dilakukan pemeriksaan, diketahui bahwa ketiga pengujian tersebut masih menggunakan alamat Keycloak dengan port 8080, padahal akses dari host menggunakan port 8180.*

![Gambar 48](../assets/bab9/image059.png)

*Gambar 46 Pengujian Ulang Setelah Perbaikan Alamat Keycloak*

Setelah alamat Keycloak pada skrip diperbaiki, pengujian kembali dilakukan sebagaimana ditampilkan pada Gambar 46. Hasilnya, pengujian redirect URI tidak terdaftar berhasil ditolak dengan HTTP 400 dan Direct Access Grant juga berhasil ditolak. Namun, pengujian tanpa PKCE masih dianggap gagal karena menghasilkan HTTP 302, meskipun respons tersebut sebenarnya mengandung informasi penolakan dari Keycloak. Kondisi ini menunjukkan bahwa pemeriksaan pada skrip perlu disesuaikan dengan mekanisme respons yang diberikan oleh Keycloak.

![Gambar 49](../assets/bab9/image051.png)

*Gambar 47 Pemeriksaan Respons Keycloak pada Pengujian Tanpa PKCE*

Pada Gambar 47 dilakukan pemeriksaan langsung terhadap respons endpoint autentikasi Keycloak menggunakan permintaan tanpa parameter PKCE. Pemeriksaan menunjukkan bahwa Keycloak dapat mengembalikan HTTP 302 dengan informasi invalid_request dan keterangan bahwa parameter code_challenge_method tidak disertakan. Sebelumnya, pemeriksaan lanjutan juga menemukan pesan Client not found karena variabel identitas client belum dimuat dari file konfigurasi lingkungan. Oleh karena itu, konfigurasi lingkungan perlu dimuat terlebih dahulu agar pengujian menggunakan identitas client yang benar.

![Gambar 50](../assets/bab9/image052.png)

*Gambar 48 Verifikasi Identitas Client dan Respons Pengujian PKCE*

*Gambar 48 memperlihatkan proses pemuatan konfigurasi lingkungan sebelum pengujian tanpa PKCE dilakukan kembali. Hasil pemeriksaan memastikan bahwa identitas client yang digunakan adalah flask-app. Ketika permintaan dikirim tanpa parameter PKCE, respons akhirnya menunjukkan bahwa aplikasi menolak permintaan autentikasi dengan pesan oidc_request_rejected. Hasil ini menjadi dasar untuk memperbaiki mekanisme pemeriksaan pada skrip agar dapat mengenali respons penolakan Keycloak dengan tepat.*

![Gambar 51](../assets/bab9/image053.png)

*Gambar 49 Penyesuaian Pemeriksaan Hasil Pengujian Tanpa PKCE*

Pada Gambar 49 dilakukan penyesuaian terhadap bagian pengujian tanpa PKCE dalam skrip negative testing. Pemeriksaan tidak lagi hanya bergantung pada kode HTTP, tetapi juga membaca header respons untuk memastikan terdapat informasi invalid_request dan code_challenge_method. Dengan penyesuaian tersebut, skrip dapat mengenali penolakan permintaan tanpa PKCE yang disampaikan Keycloak melalui HTTP 302, sehingga hasil pengujian dapat dinilai berdasarkan isi respons yang diterima.

![Gambar 52](../assets/bab9/image054.png)

*Gambar 50 Hasil Akhir Pengujian Negative Testing*

Setelah seluruh perbaikan diterapkan, pengujian keamanan kembali dijalankan dan menghasilkan lima skenario dengan status PASS sebagaimana ditampilkan pada Gambar 50. Pengujian akses Viewer dan Admin tanpa sesi berhasil menghasilkan HTTP 302, redirect URI yang tidak terdaftar ditolak dengan HTTP 400, permintaan tanpa PKCE berhasil dikenali sebagai permintaan yang ditolak oleh Keycloak, serta Direct Access Grant berhasil ditolak. Jumlah kegagalan sebanyak nol menunjukkan bahwa seluruh skenario negative testing telah berjalan sesuai dengan hasil yang diharapkan.

### Melakukan pengujian keamanan container

![Gambar 53](../assets/bab9/image055.png)

*Gambar 51 Verifikasi Container Hardening dan Penyimpanan Data Realm*

Pada Gambar 51 dilakukan pemeriksaan konfigurasi keamanan container aplikasi dan penyimpanan data Keycloak. Hasil pemeriksaan menunjukkan aplikasi berjalan menggunakan pengguna non-root dengan UID dan GID 10001, root filesystem bersifat read-only, seluruh Linux capabilities dihapus, batas proses ditetapkan sebanyak 100, serta penggunaan memori dibatasi sebesar 256 MiB. Pengujian penulisan juga menunjukkan bahwa container tidak dapat membuat berkas pada direktori root, tetapi tetap dapat menulis pada direktori sementara /tmp. Selain itu, pemeriksaan basis data menunjukkan terdapat dua realm yang tersimpan sebelum Keycloak direstart.

![Gambar 54](../assets/bab9/image056.png)

*Gambar 52 Verifikasi Ketersediaan Keycloak dan Persistensi Data Setelah Restart*

Setelah Keycloak direstart, pemeriksaan awal menunjukkan koneksi belum tersedia karena layanan masih dalam proses pemulihan. Selanjutnya, status container menunjukkan Keycloak telah berjalan kembali dan pengujian ulang berhasil memperoleh metadata OpenID Connect untuk realm devsecops-lab dengan respons HTTP 200. Hasil pemeriksaan basis data juga tetap menunjukkan dua realm setelah restart. Dengan demikian, Gambar 52 membuktikan bahwa layanan Keycloak dapat kembali diakses dan data realm tetap tersimpan setelah container direstart.

### Memindai image menggunakan Trivy dan menghasilkan SBOM

![Gambar 55](../assets/bab9/image057.png)

*Gambar 53 Pengujian Awal Pengumpulan Evidence*

Pada Gambar 53 dilakukan pengujian awal untuk mengumpulkan bukti konfigurasi dan hasil implementasi DevSecOps. Namun, proses belum berhasil diselesaikan karena permintaan menuju endpoint metadata OpenID Connect Keycloak menghasilkan respons HTTP 404. Hal ini menunjukkan bahwa alamat endpoint yang digunakan dalam script perlu disesuaikan dengan konfigurasi port layanan Keycloak.

![Gambar 56](../assets/bab9/image058.png)

*Gambar 54 Perbaikan Alamat Endpoint Keycloak*

Perbaikan pada Gambar 54 dilakukan dengan menyesuaikan port alamat Keycloak dari 8080 menjadi 8180 agar sesuai dengan port yang dipublikasikan ke host. Pemeriksaan isi script kemudian memastikan bahwa alamat endpoint metadata OpenID Connect telah menggunakan port yang benar.

![Gambar 57](../assets/bab9/image002.png)

*Gambar 55 Keberhasilan Pengumpulan dan Pemeriksaan Evidence*

Setelah alamat endpoint diperbaiki, proses pengumpulan evidence berhasil diselesaikan tanpa kesalahan. Seperti ditunjukkan pada Gambar 55, berbagai berkas bukti berhasil disimpan dalam direktori reports/, meliputi informasi container, konfigurasi Compose, log layanan, status kesehatan aplikasi dan Keycloak, metadata OpenID Connect, serta checksum berkas sumber. Selanjutnya, checksum seluruh berkas evidence dibuat dalam sebuah manifest untuk membantu memeriksa integritas berkas yang dikumpulkan.

### Menguji serta mengisi private registry

![Gambar 58](../assets/bab9/image001.png)

*Gambar 56 Pembersihan Lingkungan Praktikum DevSecOps*

Pada Gambar 56 dilakukan pembersihan lingkungan praktikum setelah seluruh konfigurasi dan pengujian selesai. Proses ini mencakup penghentian dan penghapusan container aplikasi Flask, Keycloak, dan PostgreSQL beserta jaringan Docker yang digunakan. Selanjutnya, volume penyimpanan basis data Keycloak dan image aplikasi Flask juga dihapus. Dengan demikian, resource Docker yang dibuat khusus untuk praktikum Bab 9 telah dibersihkan dari lingkungan pengujian.
