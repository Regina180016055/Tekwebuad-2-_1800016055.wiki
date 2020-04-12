# Membuat Aplikasi Buku Alamat  Dengan Angular Framework
Pada pertemuan kali ini akan membuat aplikasi sederhana, yaitu aplikasi Buku Alamat yang akan memungkinkan dapat menambah data, menghapus data, mengedit data, dan menampilkan detail data. Aplikasi Buku Alamat termasuk aplikasi yang sederhana dan sangat sesuai bagi orang yang baru mengenal penggunaan Angular Framework, sehingga dengan latihan membuat aplikasi Buku Alamat dapat menjadi pembelajaran untuk lebih memahami sistem kerja dari Angular Framework. 
Untuk membuat aplikasi Buku Alamat dengan angular telah disediakan tamplate Desain User Interface, sehingga pengguna dapat dengan mudah menggunakan komponen yang telah disediakan, tanpa harus membuat dari desain dari awal. baiklah untuk lebih memahami cara pembuatan aplikasi buku alamat langsung saja ke tahapan pembuatan.

## Cara Membuat Aplikasi Buku Alamat

### 1. Membuat Project Angular Baru 
Langkah pembuatan project angular dapat dipelajari pada materi sebelumnya ([Membuat Project Baru Pada Angular](https://github.com/Regina180016055/Tekwebuad_1800016055/wiki/Instalasi-Angular-pada-Windows-10)), kemudian membuat project dengan nama BukuAlamat(bebas) dan langsung menggunakan project yang telah dibuat.

### 2. Menginstall Template Desain User Interface
Mengistall template UI dengan memasukkan perintah _"ng add @angular/materials"_ pada cmd yang telah berada pada lokasi tempat file project yang telah dibuat (BukuAlamat). Kemudian akan muncul tawaran routing dan ketik y (yes) atau menyetujui. Setelah itu muncul daftar beberapa jenis template UI yang siap untuk dipilih sesuai dengan keinginan pengguna. Lalu, proses instalasi berjalan dan berakhir dengan statemant _successfully_ yang menandakan bahwa install berhasil.

### 3. Menggunakan Template yang Telah di Tambahkan
* Memasukkan modul komponen Material Desain kedalam modul app.module.ts
* Memasukkan komponen desain pada app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

### 4. Membuat Desain User Interface
Tahapan ini dapat berguna dalam langkah selanjutnya, karena pengguna akan lebih terarah dan terkoordinir sesuai desain UI yang telah dibuat untuk membuat aplikasi.

### 5. Membuat Toolbar dan Button Tambah Alamat
* Tambahkan CSS pada file app.component.css dengan kode berikut ini:
* Tambahkan modul komponen Button pada app.module.ts
* Tambahkan button pada app.component.html didalam Toolbar

### 6. Membuat Card Daftar Alamat
Untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.
* Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
* Membuat desain card pada app.component.html
* Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah:

### 7. Membuat List Menu Terdiri dari Submenu Detail, Edit, dan Delete
* Tambahkan kode pada app.module.ts berikut ini:
* Tambahkan kode pada app.component.html berikut ini:

### 8. Menambahkan Sub-Isi pada Penambahan Alamat
Ketika mengklik button tambah alamat maka akan muncul form pengisian data.
* Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
* Membuat Component baru untuk membuat desain dialog. Melalui cmd, masukkan perintah _**"ng generate component tambah-alamat"**_. Pastikan telah berada pada lokasi tempat project berada.  Perintah tersebut akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:
* Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
* Menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts. 
* Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
* Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
* Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html. Untuk menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar.

### 9. Menambahkan Sub-Isi pada Submenu Detail Alamat
* Buatlah komponen baru dengan menuliskan perintah _**"ng generate component detail-alamat"**_  pada terminal. Pastikan telah berada pada lokasi project yang telah dibuat (BukuAlamat)
* Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
* Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts dan tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
* Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

### 10. Menambahkan Sub-Isi pada Submenu Delete
* Membuat komponen dialog-konfirmasi menggunakan perintah _**"ng g c dialog-konfirmasi"**_. Untuk membuat komponen baru pada Angular.
* Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
* Tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html
* Menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts
* Menambahkan kondisi

### 11. Menambahkan Sub-Isi pada Submenu Edit Data
Tidak perlu membuat material component baru karena, memanfaatkan desain UI membuat data baru untuk keperluan edit data.

### 12. Membuat API menggunakan Codeigniter
* Instalasi Codeigniter
* Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

### 13. Mengatur Koneksi HTTP Angular
* Memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut: 
* Membuat api.service.ts dengan menjalankan perintah _**"ng g service api"**_ melalui terminal. Akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.
* Tuliskan kode berikut ini pada file api.service.ts
* Membuat fungsi pada api.service.ts. Perhatikan kode berikut:
* Tambahkan kode berikut ini pada file app.component.ts
* Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:

### 14. Menyediakan Data pada API
* Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat. Nmun, dapat juga membuat database baru dengan menggunakan aplikasi SqlYog.
* Menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
* Buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

### 15. Menampilkan Data pada Aplikasi Angular
* Update file api.service.ts sehingga menjadi seperti kode berikut:
* Update file app.component.ts
* Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser dengan menekan _**ctrl + shift + i**_
* Update file app.component.html sehingga seperti pada kode berikut:

### 16. Menambahkan Data Baru
* Buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
* Buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
* Buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:

### 17. Membuat List Daftar Alamat Otomatis Diperbarui
* Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:

### 18. Menampilkan Data
* Sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html
* Buka file app.component.ts dan sesuaikan kode dengan kode berikut:
* Buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
* Buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

### 19. Memperbarui Data
* Buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
* Sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
* Sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
* Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

### 20. Menghapus Data
* Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
* Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

### 21.  Mendistribusikan Aplikasi ke Website
* Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah _**"ng build --base-href ./"**_ dengan cmd pada lokasi tempat file project angular berada. Kemudian, akan tercipta folder _*dist*_ pada proyek Angular.
* Pindahkan isi folder dist pada folder _*htdocs*_ pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat _*localhost/buku-alamat(nama project yang telah dibuat)*_. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
* File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.

 

 


