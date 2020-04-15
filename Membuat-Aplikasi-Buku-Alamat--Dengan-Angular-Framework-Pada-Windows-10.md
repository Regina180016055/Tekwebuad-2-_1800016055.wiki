# Membuat Aplikasi Buku Alamat  Dengan Angular Framework
Pada pertemuan kali ini akan membuat aplikasi sederhana, yaitu aplikasi Buku Alamat yang akan memungkinkan dapat menambah data, menghapus data, mengedit data, dan menampilkan detail data. Aplikasi Buku Alamat termasuk aplikasi yang sederhana dan sangat sesuai bagi orang yang baru mengenal penggunaan Angular Framework, sehingga dengan latihan membuat aplikasi Buku Alamat dapat menjadi pembelajaran untuk lebih memahami sistem kerja dari Angular Framework. 
Untuk membuat aplikasi Buku Alamat dengan angular telah disediakan tamplate Desain User Interface, sehingga pengguna dapat dengan mudah menggunakan komponen yang telah disediakan, tanpa harus membuat dari desain dari awal. baiklah untuk lebih memahami cara pembuatan aplikasi buku alamat langsung saja ke tahapan pembuatan.

## Cara Membuat Aplikasi Buku Alamat

### 1. Membuat Project Angular Baru 
Langkah pembuatan project angular dapat dipelajari pada materi sebelumnya ([Membuat Project Baru Pada Angular](https://github.com/Regina180016055/Tekwebuad_1800016055/wiki/Instalasi-Angular-pada-Windows-10)), kemudian membuat project dengan nama BukuAlamat(bebas) dan langsung menggunakan project yang telah dibuat.
_**Permasalahan : **_ Pada saat membuat file project angular baru koneksi internet harus stabil apabila tidak akan terjadi error, error juga dapat terjadi karena ada kesalahan pada nmp.
_**Solusi :**_ Cara mengatasi adalah memasukkan perintah _**"ng cache clean --force"**_ pada cmd lalu intall kembali npm dengan perintah _**"npm install"**_ dan pastikan koneksi internet stabil.
![image](https://user-images.githubusercontent.com/62317330/79082109-deb02780-7d55-11ea-96c3-65ed7962664f.png)

### 2. Menginstall Template Desain User Interface
Mengistall template UI dengan memasukkan perintah _"ng add @angular/materials"_ pada cmd yang telah berada pada lokasi tempat file project yang telah dibuat (BukuAlamat). Kemudian akan muncul tawaran routing dan ketik y (yes) atau menyetujui. Setelah itu muncul daftar beberapa jenis template UI yang siap untuk dipilih sesuai dengan keinginan pengguna. Lalu, proses instalasi berjalan dan berakhir dengan adanya beberapa file yang berhasil terinstall.

![image](https://user-images.githubusercontent.com/62317330/79083173-0f488f00-7d5f-11ea-8832-8eed0df940de.png)

### 3. Menggunakan Template yang Telah di Tambahkan/install
* Memasukkan modul komponen Material Desain kedalam modul app.module.ts seperti pada gambar dibawah ini.
![image](https://user-images.githubusercontent.com/62317330/79083554-8a12a980-7d61-11ea-92ab-01268b399995.png)
![image](https://user-images.githubusercontent.com/62317330/79083559-90088a80-7d61-11ea-80e6-cd7fb5f693b1.png)
* Memasukkan komponen desain pada app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![image](https://user-images.githubusercontent.com/62317330/79083641-1a50ee80-7d62-11ea-963e-39d3e6062d2a.png)

### 4. Membuat Desain User Interface
Tahapan ini dapat berguna dalam langkah selanjutnya, karena pengguna akan lebih terarah dan terkoordinir sesuai desain UI yang telah dibuat untuk membuat aplikasi.

![image](https://user-images.githubusercontent.com/62317330/79083774-cdb9e300-7d62-11ea-9361-5cd973729bdc.png)

### 5. Membuat Toolbar dan Button Tambah Alamat
* Tambahkan CSS pada file app.component.css dengan kode seperti gambar dibawah ini
![image](https://user-images.githubusercontent.com/62317330/79083939-be876500-7d63-11ea-9605-a76c4085234e.png)
* Tambahkan modul komponen Button pada app.module.ts
![image](https://user-images.githubusercontent.com/62317330/79084107-9ea47100-7d64-11ea-813b-60473a14a7ad.png)
![image](https://user-images.githubusercontent.com/62317330/79084131-bbd93f80-7d64-11ea-8177-39830988304f.png)
* Tambahkan button pada app.component.html didalam Toolbar
![image](https://user-images.githubusercontent.com/62317330/79084183-fd69ea80-7d64-11ea-8bee-3c3bec3bf8b4.png)

### 6. Membuat Card Daftar Alamat
Untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.
* Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![image](https://user-images.githubusercontent.com/62317330/79341434-5d77b100-7f5e-11ea-9f3f-078dfe434a52.png)
* Membuat desain card pada app.component.html
![image](https://user-images.githubusercontent.com/62317330/79342398-aaa85280-7f5f-11ea-90ec-f3b2b71e59c4.png)
* Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
![image](https://user-images.githubusercontent.com/62317330/79342492-c9a6e480-7f5f-11ea-87e8-bdb80576dfbf.png)

### 7. Membuat List Menu Terdiri dari Submenu Detail, Edit, dan Delete
* Tambahkan kode pada app.module.ts 
![image](https://user-images.githubusercontent.com/62317330/79342682-04108180-7f60-11ea-9b05-7d7e73413eb8.png)
* Tambahkan kode pada app.component.html
![image](https://user-images.githubusercontent.com/62317330/79342839-37eba700-7f60-11ea-88b8-7a74297d2268.png)

### 8. Menambahkan Sub-Isi pada Penambahan Alamat
Ketika mengklik button tambah alamat maka akan muncul form pengisian data.
* Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
![image](https://user-images.githubusercontent.com/62317330/79343081-89943180-7f60-11ea-820c-2321bcec40e3.png)
* Membuat Component baru untuk membuat desain dialog. Melalui cmd, masukkan perintah _**"ng generate component tambah-alamat"**_. Pastikan telah berada pada lokasi tempat project berada.  Perintah tersebut akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut.
![image](https://user-images.githubusercontent.com/62317330/79343157-a597d300-7f60-11ea-9a71-1393696b4522.png)
* Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
![image](https://user-images.githubusercontent.com/62317330/79343419-f4456d00-7f60-11ea-86b6-9e78d4e70854.png)
* Menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts dengan mmebuat EntryComponent dengan manual.
![image](https://user-images.githubusercontent.com/62317330/79343483-06271000-7f61-11ea-9813-992643834b31.png)
* Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
![image](https://user-images.githubusercontent.com/62317330/79344034-d4627900-7f61-11ea-83e5-3163d3d93d40.png)
![image](https://user-images.githubusercontent.com/62317330/79344045-d88e9680-7f61-11ea-9cc3-3419b6110bab.png)
* Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
![image](https://user-images.githubusercontent.com/62317330/79344230-1f7c8c00-7f62-11ea-948a-7286b69cdec3.png)
* Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html. Untuk menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar.
![image](https://user-images.githubusercontent.com/62317330/79344369-518dee00-7f62-11ea-945c-bab8e2f7c35f.png)

### 9. Menambahkan Sub-Isi pada Submenu Detail Alamat
* Buatlah komponen baru dengan menuliskan perintah _**"ng generate component detail-alamat"**_  pada terminal. Pastikan telah berada pada lokasi project yang telah dibuat (BukuAlamat)
![image](https://user-images.githubusercontent.com/62317330/79344936-0b855a00-7f63-11ea-9172-64c692b28b6b.png)
* Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
![image](https://user-images.githubusercontent.com/62317330/79345219-67e87980-7f63-11ea-90e9-d3724ba9e37f.png)
* Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts dan tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![image](https://user-images.githubusercontent.com/62317330/79345702-0674da80-7f64-11ea-80fa-adde92893b18.png)
* Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
![image](https://user-images.githubusercontent.com/62317330/79345803-273d3000-7f64-11ea-89a8-e40f5672d51b.png)

### 10. Menambahkan Sub-Isi pada Submenu Delete
* Membuat komponen dialog-konfirmasi menggunakan perintah _**"ng g c dialog-konfirmasi"**_. Untuk membuat komponen baru pada Angular.
![image](https://user-images.githubusercontent.com/62317330/79346185-a3377800-7f64-11ea-868d-c9a9fbf912dd.png)
* Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
![image](https://user-images.githubusercontent.com/62317330/79346331-cc580880-7f64-11ea-9818-7e4ee2648b8f.png)
* Tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html
![image](https://user-images.githubusercontent.com/62317330/79346463-ff9a9780-7f64-11ea-9276-634ad2ebd448.png)
* Menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts
![image](https://user-images.githubusercontent.com/62317330/79346642-2fe23600-7f65-11ea-9fa3-ea9fcf27f184.png)

### 11. Menambahkan Sub-Isi pada Submenu Edit Data
Tidak perlu membuat material component baru karena, memanfaatkan desain UI membuat data baru untuk keperluan edit data.
![image](https://user-images.githubusercontent.com/62317330/79346900-7fc0fd00-7f65-11ea-9b01-71041a48e1cf.png)

### 12. Membuat API menggunakan Codeigniter
* Instalasi Codeigniter
* Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
![image](https://user-images.githubusercontent.com/62317330/79347052-be56b780-7f65-11ea-9ac1-83f5ee7594b6.png)

### 13. Mengatur Koneksi HTTP Angular
* Memasang modul HTTP pada app.module.ts. Untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
![image](https://user-images.githubusercontent.com/62317330/79347325-22797b80-7f66-11ea-8569-b021306eba61.png)
* Membuat api.service.ts dengan menjalankan perintah _**"ng g service api"**_ melalui terminal. Akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.
![image](https://user-images.githubusercontent.com/62317330/79347834-ba776500-7f66-11ea-919e-c555de9ff679.png)
* Tuliskan kode berikut ini pada file api.service.ts
![image](https://user-images.githubusercontent.com/62317330/79348007-f7435c00-7f66-11ea-8420-48cbf2e0788c.png)
* Membuat fungsi pada api.service.ts. Perhatikan kode berikut:
* Tambahkan kode berikut ini pada file app.component.ts
![image](https://user-images.githubusercontent.com/62317330/79348112-2063ec80-7f67-11ea-976e-064959e056d2.png)
* Jalankan aplikasi Angular dan periksa halaman console(_*ctrl+shift+i*_) pada browser. Fokus pada bagian Network dan buka 
bagian preview, lalu status -- OK pertanda bahwa berhasil.

### 14. Menyediakan Data pada API
* Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat. Nmun, dapat juga membuat database baru dengan menggunakan aplikasi SqlYog.
![image](https://user-images.githubusercontent.com/62317330/79348782-0971ca00-7f68-11ea-86b2-7406004e09c3.png)

![image](https://user-images.githubusercontent.com/62317330/79349011-5786cd80-7f68-11ea-8528-4ccf7d7827a4.png)
* Menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![image](https://user-images.githubusercontent.com/62317330/79349241-99b00f00-7f68-11ea-9bf8-a489e5f0252f.png)
* Buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![image](https://user-images.githubusercontent.com/62317330/79349428-c95f1700-7f68-11ea-9dc9-f0406355b27c.png)

### 15. Menampilkan Data pada Aplikasi Angular
* Update file api.service.ts sehingga menjadi seperti kode berikut:
![image](https://user-images.githubusercontent.com/62317330/79350002-7b96de80-7f69-11ea-8aee-9b77ef12a142.png)
* Update file app.component.ts
![image](https://user-images.githubusercontent.com/62317330/79350002-7b96de80-7f69-11ea-8aee-9b77ef12a142.png)
* Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser dengan menekan _**ctrl + shift + i**_. Apabila muncul data yang telah dimasukkan kedalam mysql maka proses berjalan dengan lancar.
* Update file app.component.html sehingga seperti pada kode berikut:
![image](https://user-images.githubusercontent.com/62317330/79350979-b3525600-7f6a-11ea-8c33-613f2f563c58.png)

### 16. Menambahkan Data Baru
* Buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62317330/79352948-06c5a380-7f6d-11ea-9959-7a548da6acd9.png)
* Buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
![image](https://user-images.githubusercontent.com/62317330/79353055-265ccc00-7f6d-11ea-9140-0c5485b0950f.png)
* Buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/62317330/79353238-5e640f00-7f6d-11ea-978a-6ec9d8853095.png)
* Tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
![image](https://user-images.githubusercontent.com/62317330/79353534-c286d300-7f6d-11ea-93c0-6e1dedfbc100.png)

### 17. Membuat List Daftar Alamat Otomatis Diperbarui
* Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:
![image](https://user-images.githubusercontent.com/62317330/79353626-e1856500-7f6d-11ea-98cb-15d5fd5ed6a9.png)

### 18. Menampilkan Data
* Sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html
![image](https://user-images.githubusercontent.com/62317330/79354393-ed255b80-7f6e-11ea-896e-f217376b25b4.png)
* Buka file app.component.ts dan sesuaikan kode dengan kode berikut:
![image](https://user-images.githubusercontent.com/62317330/79354501-11813800-7f6f-11ea-97a8-6d8598395c50.png)
* Buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
![image](https://user-images.githubusercontent.com/62317330/79354651-3f667c80-7f6f-11ea-846e-5456a221a715.png)
* Buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/62317330/79354714-5ad18780-7f6f-11ea-813c-ee4927ee7b42.png)

### 19. Memperbarui Data
* Buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![image](https://user-images.githubusercontent.com/62317330/79354889-93716100-7f6f-11ea-9f7f-7e2cd2e58003.png)
* Sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
![image](https://user-images.githubusercontent.com/62317330/79355277-04b11400-7f70-11ea-8199-d99fcebae3fb.png)
* Sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
![image](https://user-images.githubusercontent.com/62317330/79355375-26120000-7f70-11ea-9a93-1a3368585817.png)
* Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/62317330/79355793-b7817200-7f70-11ea-804a-bc6b965bc760.png)

### 20. Menghapus Data
* Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
![image](https://user-images.githubusercontent.com/62317330/79355972-f283a580-7f70-11ea-909c-7a0ebd0d2360.png)
* Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![image](https://user-images.githubusercontent.com/62317330/79356033-07f8cf80-7f71-11ea-855b-4de2a3d7bf2f.png)

### 21.  Mendistribusikan Aplikasi ke Website
* Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah _**"ng build --base-href ./"**_ dengan cmd pada lokasi tempat file project angular berada. Kemudian, akan tercipta folder _*dist*_ pada proyek Angular.
![image](https://user-images.githubusercontent.com/62317330/79356206-3b3b5e80-7f71-11ea-8670-f544648d6bad.png)
* Pindahkan isi folder dist pada folder _*htdocs*_ pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat(nama project). Akses melalui browser dengan alamat _*localhost/buku-alamat(nama project yang telah dibuat)*_. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![image](https://user-images.githubusercontent.com/62317330/79356496-9f5e2280-7f71-11ea-8768-42d8b2534f02.png)
* File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.
![image](https://user-images.githubusercontent.com/62317330/79356553-b3a21f80-7f71-11ea-9e30-05d8ff10cf6f.png)
 
### Referensi : [http://labs.ruang-ekspresi.id/materi/codestory-buku-alamat-angular-codeigniter/#0](http://labs.ruang-ekspresi.id/materi/codestory-buku-alamat-angular-codeigniter/#0)
 


