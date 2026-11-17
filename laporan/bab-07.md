<p align="center"><img src="../assets/logo-pens.png" alt="Logo PENS" width="120"></p>

# MONITORING RESOURCE DENGAN PROMETHEUS, CADVISOR, NODE EXPORTER, DAN GRAFANA — DEVSECOPS BAB VII

**Mata kuliah:** Workshop DevOps  
**Praktikan:** Ibram Maulana Akhsanul Qasasi (3126640014)  
**Institusi:** Politeknik Elektronika Negeri Surabaya — 2026

## A. Menyiapkan Direktori Bab 7

![Gambar 1 Pembuatan Struktur Direktori Praktikum Bab 7](../assets/bab7-monitoring/image001.png)

*Gambar 1 Pembuatan Struktur Direktori Praktikum Bab 7*

Tahap persiapan diawali dengan membuat struktur direktori untuk menyimpan seluruh file konfigurasi dan kebutuhan praktikum Bab 7. Perintah mkdir -p digunakan untuk membuat direktori Prometheus, Grafana, scripts, dan reports beserta subdirektorinya. Selanjutnya, lokasi kerja diperiksa menggunakan pwd, sedangkan find . -type d digunakan untuk menampilkan struktur direktori yang telah dibuat. Hasil pelaksanaan perintah tersebut dapat dilihat pada Gambar 1.

## B. Membuat seluruh file konfigurasi

### 1) Mengunduh cheatsheet

![Gambar 2 Pengunduhan dan Pemeriksaan Cheatsheet Bab 7](../assets/bab7-monitoring/image002.png)

*Gambar 2 Pengunduhan dan Pemeriksaan Cheatsheet Bab 7*

Cheatsheet Bab 7 diunduh dari repository GitHub dosen menggunakan perintah curl dan disimpan dengan nama bab-07-cs.md pada direktori /tmp. Setelah proses pengunduhan selesai, dilakukan pemeriksaan ukuran file melalui ls -lh serta pencarian bagian script menggunakan grep "Kotak Script". Rangkaian perintah untuk memperoleh dan memeriksa cheatsheet tersebut dapat diamati pada Gambar 2.

### 2) Memisahkan isi cheatsheet menjadi file

![Gambar 3 Ekstraksi Kode Cheatsheet Menjadi File Konfigurasi dan Script](../assets/bab7-monitoring/image003.png)

*Gambar 3 Ekstraksi Kode Cheatsheet Menjadi File Konfigurasi dan Script*

Setelah cheatsheet tersedia, proses dilanjutkan dengan memisahkan kode dari setiap bagian Kotak Script menggunakan script Python. Sebagaimana terlihat pada Gambar 3, script dijalankan untuk membaca isi bab-07-cs.md, mengambil kode dari masing-masing bagian, kemudian menyimpannya sebagai file konfigurasi dan script sesuai lokasi direktori yang telah ditentukan. Proses otomatisasi tersebut menghasilkan 12 file yang diperlukan untuk praktikum Bab 7.

### 3) Menyiapkan environment Grafana

![Gambar 4 Penyalinan dan Pengaturan File Environment](../assets/bab7-monitoring/image004.png)

*Gambar 4 Penyalinan dan Pengaturan File Environment*

Tahap berikutnya adalah menyiapkan file environment untuk konfigurasi layanan Grafana. File .env.example disalin menjadi .env menggunakan perintah cp, kemudian hak aksesnya dibatasi melalui chmod 600 .env. File hasil salinan tersebut selanjutnya dibuka menggunakan editor nano untuk mengatur nilai variabel lingkungan. Proses penyalinan dan pengaturan awal file ini tercatat pada Gambar 4.

![Gambar 5 Konfigurasi Variabel Lingkungan Grafana dan Database](../assets/bab7-monitoring/image005.png)

*Gambar 5 Konfigurasi Variabel Lingkungan Grafana dan Database*

Pada Gambar 5, terlihat isi file .env yang memuat beberapa variabel lingkungan, yaitu username dan password administrator Grafana, kredensial pengguna database Grafana, serta nama database yang digunakan. Variabel-variabel tersebut menjadi parameter konfigurasi yang dibutuhkan oleh layanan selama proses deployment.

### 4) Memeriksa struktur direktori

![Gambar 6 Pemeriksaan Struktur dan Kelengkapan File Praktikum](../assets/bab7-monitoring/image006.png)

*Gambar 6 Pemeriksaan Struktur dan Kelengkapan File Praktikum*

Kelengkapan file diperiksa dengan menjalankan perintah find . -type f | sort. Perintah tersebut menelusuri seluruh file di dalam direktori praktikum dan mengurutkan hasilnya berdasarkan nama. Daftar hasil pemeriksaan pada Gambar 6 memperlihatkan lokasi penyimpanan file konfigurasi, dashboard, dan script sehingga kesesuaian struktur file dapat diketahui sebelum memasuki tahap validasi.

## C. Melakukan Validasi Sebelum Menjalankan Container

### 1) Memberikan izin eksekusi

![Gambar 7 Pemberian Izin Eksekusi pada File Script](../assets/bab7-monitoring/image007.png)

*Gambar 7 Pemberian Izin Eksekusi pada File Script*

Sebelum dijalankan, kedua file script, yaitu verify-stack.sh dan connect-bab6.sh, perlu diberikan izin eksekusi. Pengaturan tersebut dilakukan menggunakan perintah chmod +x agar kedua script dapat dijalankan secara langsung melalui terminal. Penerapan perintah tersebut merupakan bagian dari persiapan yang dilakukan pada Gambar 7.

### 2) Memeriksa sintaks skrip dan Compose

![Gambar 8 Validasi Sintaks Script dan Konfigurasi Docker Compose](../assets/bab7-monitoring/image008.png)

*Gambar 8 Validasi Sintaks Script dan Konfigurasi Docker Compose*

Gambar 8 memuat proses pemeriksaan sintaks terhadap kedua file script dan konfigurasi Docker Compose. Pemeriksaan pertama dilakukan menggunakan bash -n scripts/verify-stack.sh dan bash -n scripts/connect-bab6.sh untuk mendeteksi kesalahan sintaks pada script. Selanjutnya, docker compose config --quiet dijalankan guna memastikan konfigurasi Docker Compose dapat dibaca dengan benar. Validasi ini dilakukan agar kesalahan konfigurasi dapat diketahui sebelum container dijalankan.

### 3) Memvalidasi JSON dashboard

![Gambar 9 Validasi Format JSON Dashboard Grafana](../assets/bab7-monitoring/image009.png)

*Gambar 9 Validasi Format JSON Dashboard Grafana*

Validasi berikutnya dilakukan terhadap file dashboard Grafana bernama bab-7-overview.json menggunakan modul json.tool dari Python. Perintah tersebut memeriksa apakah struktur JSON telah memenuhi format yang benar. Pada Gambar 9, hasil pemeriksaan dialihkan ke /dev/null, sehingga terminal tidak menampilkan keluaran apabila file dinyatakan valid. Jika ditemukan kesalahan format, Python akan menampilkan pesan kesalahan pada terminal.

### 4) Menguji konfigurasi Prometheus

![Gambar 10 Pemeriksaan Konfigurasi Prometheus Menggunakan Promtool](../assets/bab7-monitoring/image010.png)

*Gambar 10 Pemeriksaan Konfigurasi Prometheus Menggunakan Promtool*

Pemeriksaan konfigurasi Prometheus dilakukan menggunakan perintah promtool check config dengan file prometheus.yml sebagai objek pemeriksaan. Langkah ini bertujuan memastikan sintaks dan konfigurasi Prometheus telah sesuai sebelum digunakan oleh layanan monitoring. Pelaksanaan validasi konfigurasi tersebut dapat dilihat pada Gambar 10.

![Gambar 11 Pengujian Aturan Recording dan Alert Prometheus](../assets/bab7-monitoring/image011.png)

*Gambar 11 Pengujian Aturan Recording dan Alert Prometheus*

Setelah konfigurasi utama diperiksa, pengujian dilanjutkan terhadap aturan recording dan alert menggunakan perintah promtool test rules dengan file rules.test.yml sebagai acuan. Pengujian ini bertujuan memastikan aturan monitoring menghasilkan keluaran sesuai dengan skenario yang telah ditentukan. Hasilnya, terminal menampilkan status SUCCESS sebagaimana tercantum pada Gambar 11, yang menandakan bahwa pengujian aturan berhasil dilewati.

## D. Menjalankan Stack Monitoring

![Gambar 12 Pengunduhan Image dan Percobaan Menjalankan Stack Monitoring](../assets/bab7-monitoring/image012.png)

*Gambar 12 Pengunduhan Image dan Percobaan Menjalankan Stack Monitoring*

Pada percobaan awal deployment, image yang dibutuhkan diunduh menggunakan docker compose pull, kemudian layanan dijalankan melalui docker compose up -d. Pengunduhan seluruh image berhasil dilakukan, tetapi proses menjalankan container mengalami kendala pada konfigurasi volume Node Exporter. Gambar 12 memperlihatkan pesan kesalahan yang muncul akibat penggunaan opsi mount propagation rslave yang tidak didukung oleh konfigurasi mount pada lingkungan WSL.

![Gambar 13 Penyesuaian Konfigurasi Volume pada Node Exporter](../assets/bab7-monitoring/image013.png)

*Gambar 13 Penyesuaian Konfigurasi Volume pada Node Exporter*

Untuk mengatasi kendala tersebut, konfigurasi volume pada service Node Exporter di file compose.yaml disesuaikan. Baris sebelumnya, yaitu /:/host:ro,rslave, diubah menjadi /:/host:ro dengan menghilangkan opsi rslave, sementara opsi ro tetap dipertahankan agar direktori host hanya dapat diakses dalam mode baca. Perubahan baris konfigurasi dari pengaturan sebelumnya ke pengaturan yang baru dapat diperhatikan pada Gambar 13.

![Gambar 14 Menjalankan Ulang Stack Monitoring dan Memeriksa Status Container](../assets/bab7-monitoring/image014.png)

*Gambar 14 Menjalankan Ulang Stack Monitoring dan Memeriksa Status Container*

Setelah penyesuaian disimpan, proses deployment diulangi menggunakan perintah docker compose up -d. Pemeriksaan status layanan kemudian dilakukan melalui docker compose ps untuk mengetahui kondisi masing-masing container. Pada Gambar 14, hasil pemeriksaan tersebut memperlihatkan status container setelah deployment ulang, sehingga dapat diketahui layanan yang berhasil berjalan maupun yang masih mengalami kendala.

![Gambar 15 Menjalankan Script Verifikasi Stack Monitoring](../assets/bab7-monitoring/image015.png)

*Gambar 15 Menjalankan Script Verifikasi Stack Monitoring*

Selain memeriksa status container secara langsung, dilakukan pula verifikasi menggunakan script verify-stack.sh. Script tersebut dijalankan melalui perintah ./scripts/verify-stack.sh untuk melakukan pemeriksaan otomatis terhadap stack monitoring berdasarkan prosedur yang telah didefinisikan di dalamnya. Tahap ini menjadi pemeriksaan lanjutan setelah layanan monitoring dijalankan.

## E. Mengakses Prometheus dan Grafana

![Gambar 16 Tampilan Awal Prometheus](../assets/bab7-monitoring/image016.png)

*Gambar 16 Tampilan Awal Prometheus*

Ketika alamat localhost:9090 diakses melalui browser, halaman utama Prometheus akan terbuka. Halaman ini merupakan antarmuka Prometheus yang digunakan untuk menjalankan query PromQL serta memantau metrik dari layanan yang telah dikonfigurasi. Tampilan awal aplikasi setelah berhasil diakses dapat dilihat pada Gambar 16.

![Gambar 17 Tampilan Awal Grafana Setelah Login](../assets/bab7-monitoring/image017.png)

*Gambar 17 Tampilan Awal Grafana Setelah Login*

Gambar 17 memperlihatkan halaman awal Grafana setelah proses login berhasil dilakukan. Login menggunakan username dan password administrator yang sebelumnya telah dikonfigurasi di dalam file .env. Setelah berhasil masuk, pengguna dapat mengakses fitur Grafana untuk melihat dan mengelola dashboard monitoring.

![Gambar 18 Halaman Target Health pada Prometheus](../assets/bab7-monitoring/image018.png)

*Gambar 18 Halaman Target Health pada Prometheus*

Untuk memeriksa kondisi target monitoring, halaman Target Health diakses melalui menu Status, kemudian memilih Target Health. Halaman tersebut menampilkan daftar target yang telah dikonfigurasi pada Prometheus beserta informasi statusnya. Melalui halaman ini, dapat diperiksa apakah target monitoring berhasil diakses oleh Prometheus.

![Gambar 19 Dashboard Bab 7 – Resource Monitoring pada Grafana](../assets/bab7-monitoring/image019.png)

*Gambar 19 Dashboard Bab 7 – Resource Monitoring pada Grafana*

Pada Grafana, halaman Resource Manager dapat diakses dengan menggunakan fitur pencarian dan memasukkan kata kunci Resource Manager. Setelah hasil pencarian muncul, pilihan Bab 7 - Resource Monitoring dipilih untuk membuka dashboard monitoring. Dashboard tersebut digunakan untuk melihat informasi penggunaan sumber daya sistem dan container melalui visualisasi yang telah disediakan.

## F. Menguji query PromQL

![Gambar 20 Pengujian Query PromQL pada Prometheus](../assets/bab7-monitoring/image020.png)

*Gambar 20 Pengujian Query PromQL pada Prometheus*

Pengujian dilakukan melalui Prometheus untuk memperoleh informasi mengenai kondisi target monitoring dan penggunaan sumber daya container. Hasil pemeriksaan menunjukkan bahwa tiga layanan, yaitu Prometheus, Node Exporter, dan cAdvisor, berhasil terdeteksi dengan status aktif. Pengukuran penggunaan sumber daya juga memperlihatkan bahwa CPU menggunakan sekitar 4,5%, sedangkan memori mencapai 47,09%.

Pengujian selanjutnya digunakan untuk mengidentifikasi lima container dengan penggunaan CPU tertinggi. Hasilnya menunjukkan bahwa container cAdvisor menempati posisi pertama dengan penggunaan sekitar 0,162 core, diikuti registration API sebesar 0,135 core dan auth service sebesar 0,132 core. Sementara itu, penggunaan CPU pada database aplikasi dan Grafana masing-masing sekitar 0,055 core dan 0,045 core.

Selain CPU, dilakukan pula pemantauan terhadap penggunaan memori pada container. Lima penggunaan tertinggi berasal dari Grafana sebesar 462,2 MiB, Prometheus sebesar 211,9 MiB, cAdvisor sebesar 140,2 MiB, registration API sebesar 95,5 MiB, dan auth service sebesar 76 MiB. Hasil pengujian ini memberikan gambaran mengenai distribusi penggunaan sumber daya pada container yang sedang berjalan.

## G. Melakukan Pengujian Beban CPU

### 1) Menjalankan Load Generator

![Gambar 21 Menjalankan Load Generator dan Memeriksa Penggunaan Resource Container](../assets/bab7-monitoring/image021.png)

*Gambar 21 Menjalankan Load Generator dan Memeriksa Penggunaan Resource Container*

Pengujian beban CPU dimulai dengan menjalankan container load generator menggunakan fitur profile pada Docker Compose. Setelah container dijalankan, pemeriksaan dilakukan untuk memastikan status layanan serta mengamati penggunaan sumber daya setiap container. Hasil pemeriksaan memperlihatkan bahwa load generator berhasil berjalan dengan status Up dan kondisi Healthy.

Berdasarkan pemantauan penggunaan sumber daya, load generator menggunakan CPU sebesar 51,72% dengan konsumsi memori sekitar 376 KiB dari batas yang tersedia sebesar 64 MiB. Hasil tersebut menunjukkan bahwa load generator telah menghasilkan aktivitas komputasi yang dapat digunakan untuk menguji kemampuan sistem monitoring dalam mendeteksi peningkatan penggunaan CPU.

### 2) Memantau peningkatan CPU

![Gambar 22 Memantau Penggunaan CPU dan Status Alert Container](../assets/bab7-monitoring/image022.png)

*Gambar 22 Memantau Penggunaan CPU dan Status Alert Container*

Setelah load generator aktif, pemantauan dilanjutkan melalui Prometheus untuk mengamati penggunaan CPU pada container tersebut. Hasil pengukuran menunjukkan penggunaan sekitar 0,5 core. Nilai ini memperlihatkan adanya peningkatan aktivitas CPU selama proses pengujian beban berlangsung.

Selain memantau penggunaan CPU, dilakukan pemeriksaan terhadap alert yang berkaitan dengan penggunaan CPU container. Hasilnya menunjukkan bahwa alert ContainerHighCPU berada dalam status firing dengan tingkat keparahan info. Nilai status alert sebesar 1 menandakan bahwa kondisi yang memenuhi aturan pemantauan telah terdeteksi oleh Prometheus. Dengan demikian, pengujian ini memperlihatkan bahwa sistem monitoring mampu mendeteksi peningkatan beban CPU dan mengaktifkan alert sesuai aturan yang telah dikonfigurasi.

### 3) Menghentikan load generator

![Gambar 23 Menghentikan Container dan Memeriksa Status Layanan](../assets/bab7-monitoring/image023.png)

*Gambar 23 Menghentikan Container dan Memeriksa Status Layanan*

Setelah pengujian beban CPU selesai, container load generator dihentikan untuk mengakhiri proses pembangkitan beban pada sistem. Selanjutnya, container yang telah dihentikan dihapus agar tidak lagi tercatat sebagai container yang digunakan dalam pengujian. Tahap pembersihan ini dilakukan untuk mengembalikan kondisi lingkungan monitoring setelah pengujian selesai, tanpa menghapus image Docker yang masih dapat digunakan kembali.

## H. Menguji Kondisi Target Down

### 1) Menghentikan Node Exporter

![Gambar 24 Menghentikan Layanan Node Exporter](../assets/bab7-monitoring/image024.png)

*Gambar 24 Menghentikan Layanan Node Exporter*

Pengujian kondisi target down diawali dengan menghentikan layanan Node Exporter untuk menyimulasikan kondisi ketika salah satu target monitoring tidak dapat diakses oleh Prometheus. Setelah layanan dihentikan, dilakukan pemeriksaan status container untuk memastikan proses penghentian telah berhasil dilakukan.

### 2) Memeriksa perubahan status

![Gambar 25 Memeriksa Status Target dan Alert Target Down](../assets/bab7-monitoring/image025.png)

*Gambar 25 Memeriksa Status Target dan Alert Target Down*

Setelah Node Exporter dihentikan, pemantauan dilakukan melalui Prometheus untuk mengetahui perubahan kondisi target tersebut. Hasil pemeriksaan memperlihatkan bahwa Node Exporter memperoleh nilai status 0, yang menandakan target tidak dapat dijangkau. Selain itu, Prometheus mendeteksi kondisi tersebut dan mengaktifkan alert TargetDown dengan tingkat keparahan warning. Hal ini menunjukkan bahwa sistem monitoring mampu mengenali ketika salah satu layanan yang dipantau mengalami gangguan.

### 3) Memulihkan Node Exporter

![Gambar 26 Memulihkan Layanan Node Exporter](../assets/bab7-monitoring/image026.png)

*Gambar 26 Memulihkan Layanan Node Exporter*

Setelah pengujian kondisi target down selesai, layanan Node Exporter dijalankan kembali untuk memulihkan konektivitas dengan Prometheus. Hasil pemantauan menunjukkan bahwa status target kembali memperoleh nilai 1, yang menandakan layanan telah berhasil diakses dan kembali aktif dalam sistem monitoring.

---

[Kembali ke daftar laporan](../README.md)
