                                                   *** PEMBUATAN APLIKASI CRUD TOKO BUKU ***


Aplikasi yang akan saya buat kali ini adalah adalah aplikasi CRUD sederhana dengan nama Toko-Buku.
Aplikasi ini akan memuat Create, Redad, Update dan Delete.
sebelum membuat aplikasi, pertama pastikan dulu node js dan angular terinstall pada laptop atau komputer yang akan digunakan.
Pertama cek instalasi node js seperti gambar dibawah ini

![1 ](https://user-images.githubusercontent.com/62317429/88661871-15544880-d08e-11ea-830f-9a304a8e0b2b.jpg)


Kemudian install Angular

Jika angular sudah terdownload, maka coba masukan perintah ng –version untuk melihat versi angularnya yang sudah terinstall dan siap digunakan.

![2](https://user-images.githubusercontent.com/62317429/88648034-6e66b100-d07b-11ea-9f24-c1719f9c9122.jpg)


Setelah itu buat folder untuk project dengan perintah  ng new toko-buku(nama project)

![3](https://user-images.githubusercontent.com/62317429/88648090-7e7e9080-d07b-11ea-832d-cbfcf27fb83e.jpg)


Masuk kedalam project dengan perintah cd toko-buku, kemudian masukan perintah ng server Hingga compiled successfully

![4](https://user-images.githubusercontent.com/62317429/88648302-b8e82d80-d07b-11ea-99d9-a59fd5828215.jpg)


Cek pada localhost:4200

![5](https://user-images.githubusercontent.com/62317429/88648314-bbe31e00-d07b-11ea-91cb-250c48afde96.jpg)


1. MEMASANG TEMPLATE

Pasang template yang akan digunakan dengan cara memasukkan Ng add  @angular/material pada CMD.

![6](https://user-images.githubusercontent.com/62317429/88648353-c30a2c00-d07b-11ea-9fa6-2a804730ca21.jpg)


selanjutnya ubah kode pada file  app module.ts seperti gambar dibawah ini

![7](https://user-images.githubusercontent.com/62317429/88648398-cef5ee00-d07b-11ea-94b2-bd70905e285a.jpg)


Lalu, tambahkan kode pada file App.component.html seperti gambar dibawah ini

S![8](https://user-images.githubusercontent.com/62317429/88661904-1eddb080-d08e-11ea-9f92-18ba0df28df4.jpg)


2.	MEMBUAT DESIGN UI

•	Tambahkan css pada file pada app.component.css

![9](https://user-images.githubusercontent.com/62317429/88661905-1f764700-d08e-11ea-8921-79c30bef576a.jpg)


•	App.module.ts

![10](https://user-images.githubusercontent.com/62317429/88661908-200edd80-d08e-11ea-98bb-7b3ad9ddd486.jpg)


•	App.component.html

![11](https://user-images.githubusercontent.com/62317429/88661909-200edd80-d08e-11ea-847b-921d4e8b7e11.jpg)


Cek pada localhost

![12](https://user-images.githubusercontent.com/62317429/88661911-20a77400-d08e-11ea-877d-9affa78e8ae3.jpg)


Jika design sudah muncul seperti  pada gambar diatas, maka kita bisa melanjutkan pembuatan aplikasi ke langkah selanjutnya
 
3.	MEMBUAT CARD DAFTAR ALAMAT

•	App.modue.ts

![13](https://user-images.githubusercontent.com/62317429/88661913-21400a80-d08e-11ea-9a41-47917c5b3476.jpg)


•	App.component.html

![14](https://user-images.githubusercontent.com/62317429/88661916-21d8a100-d08e-11ea-9723-6565b8f84da6.jpg)


•	App.component.css

![15](https://user-images.githubusercontent.com/62317429/88661917-22713780-d08e-11ea-9c88-4fb0eb9e0d13.jpg)


Cek pada localhost:4200

![16](https://user-images.githubusercontent.com/62317429/88661919-2309ce00-d08e-11ea-9ab3-0aabe0546e35.jpg)


4.	MEMBUAT LIST

List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.

•	Tambahkan kode pada file App.module.ts seperti pada gambar dibawah ini

![17](https://user-images.githubusercontent.com/62317429/88661920-23a26480-d08e-11ea-9b26-54951239da07.jpg)


•	Kemudian pada file App.component.html

![18](https://user-images.githubusercontent.com/62317429/88661925-256c2800-d08e-11ea-877e-371ad53384f0.jpg)


Cek pada localhost:4200 untuk melihat berhasil atau tidaknya langkah.

![19](https://user-images.githubusercontent.com/62317429/88661930-2604be80-d08e-11ea-902c-b24ac263c47d.jpg)


5.	DIALOG PENAMBAHAN ALAMAT

Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

![20](https://user-images.githubusercontent.com/62317429/88661932-2604be80-d08e-11ea-80bf-888775ddc2be.jpg)


Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

![21](https://user-images.githubusercontent.com/62317429/88661936-27ce8200-d08e-11ea-932e-60b354942e6b.jpg)


Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:

![22](https://user-images.githubusercontent.com/62317429/88661941-28ffaf00-d08e-11ea-81a7-75d5581fcfb4.jpg)


Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.

![23](https://user-images.githubusercontent.com/62317429/88661949-2a30dc00-d08e-11ea-9549-3338bd631ea2.jpg)


Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-buku/tambah-buku.component.html buatlah kode HTML berikut:

![24](https://user-images.githubusercontent.com/62317429/88661951-2ac97280-d08e-11ea-88cb-6b5eda52a5c0.jpg)


Tambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.


![25](https://user-images.githubusercontent.com/62317429/88661952-2b620900-d08e-11ea-99e7-ecd4fa616df7.jpg)


Menambahkan trigger pada tombol TAMBAH Buku yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi tambahBuku() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahBuku()" pada file app.component.html.

![26](https://user-images.githubusercontent.com/62317429/88661953-2c933600-d08e-11ea-94a3-166fb35aef75.jpg)


Sehingga dilakukan pengecekan pada localhost:4200, maka akan tampil seperti gambar dibawah ini

![27](https://user-images.githubusercontent.com/62317429/88661956-2d2bcc80-d08e-11ea-9b44-7c00ab416cec.jpg)


6.	DIALOG DETAIL PENGARANG

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.

![28](https://user-images.githubusercontent.com/62317429/88661959-2d2bcc80-d08e-11ea-9a90-46f38dec123f.jpg)


Perintah diatas akan menghasilkan 4 file baru dari component detail pengarang. 
Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

![29,jpg](https://user-images.githubusercontent.com/62317429/88661960-2dc46300-d08e-11ea-8311-ef2c935009c6.jpg)


Kemudian tambahkan  komponen DetailBukuComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailBukuComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

![30](https://user-images.githubusercontent.com/62317429/88661961-2e5cf980-d08e-11ea-85c6-c66e87eeb727.jpg)


Kemudian panggil fungsi detailBuku() melalui tombol DETAIL pada list menu.untuk menampilkan bagian detailBuku

![31](https://user-images.githubusercontent.com/62317429/88661965-2ef59000-d08e-11ea-9e9a-6bed91137b36.jpg)


Cek pada localhost:4200

![32](https://user-images.githubusercontent.com/62317429/88661968-2f8e2680-d08e-11ea-8b38-3487980ecb78.jpg)


7.	MEMBUAT DIALOG KONFIRMASI HAPUS DATA

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

![33](https://user-images.githubusercontent.com/62317429/88661969-3026bd00-d08e-11ea-8ff6-4b2f83452b82.jpg)


Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.


Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html

![34](https://user-images.githubusercontent.com/62317429/88661971-30bf5380-d08e-11ea-9ae4-307a51f5c8c7.jpg)


Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

8.	INSTALASI API CODEIGNITER

Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.
pindahkan rest-api pada folder htdocs pada XAMPP.

![35](https://user-images.githubusercontent.com/62317429/88661972-3157ea00-d08e-11ea-8927-86583c61513d.jpg)

Pastikan folder rest-api seperti gambar dibawah ini

![36](https://user-images.githubusercontent.com/62317429/88661975-31f08080-d08e-11ea-972c-ba2b355a87da.jpg)


9.	Mengatur Koneksi HTTP Angular

Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts 

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.

![37](https://user-images.githubusercontent.com/62317429/88661979-32891700-d08e-11ea-9b10-bc1af8bebd5c.jpg)


Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.
 
![38](https://user-images.githubusercontent.com/62317429/88661981-3321ad80-d08e-11ea-9427-6decff49f775.jpg)


Tuliskan kode berikut ini pada file api.service.ts.

![39](https://user-images.githubusercontent.com/62317429/88661983-33ba4400-d08e-11ea-87df-9212e5bbb515.jpg)


Tambahkan code pada file api.service.ts seperti gambar dibawah ini

![40](https://user-images.githubusercontent.com/62317429/88661987-3452da80-d08e-11ea-8b74-f23eda9b68e8.jpg)


Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.

![41](https://user-images.githubusercontent.com/62317429/88661991-34eb7100-d08e-11ea-8f6f-d46063cc01d2.jpg)


Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.
Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:

10.	MENAMPILKAN DATA SERVER

Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.
Menyediakan Data pada API
Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:
Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama toko-buku

![42](https://user-images.githubusercontent.com/62317429/88661993-35840780-d08e-11ea-94a8-203b5d3b8521.jpg)


Buatlah tabel dengan nama buku
Setelah tabel dibuat, maka Masukkan query INSERT INTO `buku` (`id`, `judul_buku`, `jenis_buku`, `pengarang`, `hp`, `email`, `penerbit`,`harga`) VALUES (NULL, 'Mariposa', 'Novel', 'Edi Efendi', '088165443215', 'edif@gmail.com', 'central terbitan','75000'); 
kemudian klik Go sehingga menghasilkan gambar seperti dibawah ini

![43](https://user-images.githubusercontent.com/62317429/88661994-361c9e00-d08e-11ea-8555-880d254b27a6.jpg)


Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![44](https://user-images.githubusercontent.com/62317429/88661996-36b53480-d08e-11ea-9afd-ab2ba40e6958.jpg)


Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
Untuk melihat codingan api yang siap digunakan

11.	Menampilkan Data pada Aplikasi Angular

Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:

Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:

![45](https://user-images.githubusercontent.com/62317429/88661998-36b53480-d08e-11ea-9b4d-6c4475f7320b.jpg)


kedua, Update file app.component.ts.

![46](https://user-images.githubusercontent.com/62317429/88661999-374dcb00-d08e-11ea-9570-60de2350b129.jpg)


Ketiga, update file app.component.html sehingga seperti pada kode berikut:

![47](https://user-images.githubusercontent.com/62317429/88662003-37e66180-d08e-11ea-824c-245841214c0b.jpg)

![48](https://user-images.githubusercontent.com/62317429/88662005-39178e80-d08e-11ea-977e-48320e48ddd0.jpg)


12.	MENAMBAHKAN DATA BARU

Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:
Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

 ![49](https://user-images.githubusercontent.com/62317429/88662006-39b02500-d08e-11ea-831e-be88b221d12d.jpg)


Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:

![50](https://user-images.githubusercontent.com/62317429/88662008-3a48bb80-d08e-11ea-8f68-4f9387526c75.jpg)


Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:

![51](https://user-images.githubusercontent.com/62317429/88662009-3ae15200-d08e-11ea-9703-9c65109488c9.jpg)


Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:

![52](https://user-images.githubusercontent.com/62317429/88662012-3b79e880-d08e-11ea-8a9a-96de77c6b962.jpg)


13.	Membuat List Daftar Alamat Otomatis Diperbarui

Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:

![53](https://user-images.githubusercontent.com/62317429/88662016-3d43ac00-d08e-11ea-948b-43a1effd9372.jpg)


Setelah itu jika ditambahkan data baru, maka akan seperti gambar dibawah ini

![54](https://user-images.githubusercontent.com/62317429/88662021-3e74d900-d08e-11ea-844d-127d9d832f96.jpg)


![55](https://user-images.githubusercontent.com/62317429/88662025-3f0d6f80-d08e-11ea-8993-7f9fc22a557e.jpg)

14.	Menampilkan Data

Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:
Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

![tinggal](https://user-images.githubusercontent.com/62317429/88664452-f22b9800-d091-11ea-819f-0d9d835bfcdb.JPG)


Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:

![57](https://user-images.githubusercontent.com/62317429/88662028-3fa60600-d08e-11ea-843c-9e3be3a683a7.jpg)



Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:

![58](https://user-images.githubusercontent.com/62317429/88662030-403e9c80-d08e-11ea-8303-1b6ec6f9d193.jpg)


Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

![59](https://user-images.githubusercontent.com/62317429/88662032-40d73300-d08e-11ea-9bce-90b3a9f9db8c.jpg)


Ss hasil detail

![60](https://user-images.githubusercontent.com/62317429/88662033-416fc980-d08e-11ea-8041-0d8da4faaee2.jpg)


15.	Memperbarui Data

Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

![61](https://user-images.githubusercontent.com/62317429/88662036-42086000-d08e-11ea-8615-61a6bb590918.jpg)


Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:

![62](https://user-images.githubusercontent.com/62317429/88662039-42a0f680-d08e-11ea-825f-afb355a2c9de.jpg)


Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

![63](https://user-images.githubusercontent.com/62317429/88662041-43398d00-d08e-11ea-9fac-0abe19a3a423.jpg)


Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

![64](https://user-images.githubusercontent.com/62317429/88662042-43d22380-d08e-11ea-916e-0849e579624a.jpg)


![65](https://user-images.githubusercontent.com/62317429/88662044-446aba00-d08e-11ea-8082-7b90266dac9f.jpg)

16.	Menghapus Data

Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:

![66](https://user-images.githubusercontent.com/62317429/88662047-446aba00-d08e-11ea-92db-47fe09df6e49.jpg)


Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![67](https://user-images.githubusercontent.com/62317429/88662050-45035080-d08e-11ea-8f09-70a72ea35b3c.jpg)


sehingga nanti ketika data dihapus, maka otomatis data akan hilang dari halaman aplikasi






                                                    *** Pembuatan form login dalam angular ***


![login1](https://user-images.githubusercontent.com/62317429/88665009-cbba2c80-d092-11ea-8e56-d09843acc4bd.jpg)


Setelah itu maka file-file login akan secara otomatis ada

![login2](https://user-images.githubusercontent.com/62317429/88665014-cd83f000-d092-11ea-9675-a264414cbe41.jpg)


Jalankan perintah berikut untuk memasang Material Design

![login3](https://user-images.githubusercontent.com/62317429/88665015-ce1c8680-d092-11ea-8226-a1f98212ae7d.jpg)


Karena kita menggunakan beberapa modul dalam aplikasi ini, maka kita perlu membuat file khusus untuk memasang material desain yang nantinya dapat di masukkan kedalam modul-modul yang kita buat. Tujuannya adalah agar kita tidak menyusipkan perintah import yang terlalu banyak dan berulang-ulang.
Buatlah file pada material/material.ts dan isi dengan kode berikut:

![LOGIN LAGI](https://user-images.githubusercontent.com/62317429/88665790-0a041b80-d094-11ea-85d6-ac18bb955488.JPG)


Berikutnya buka file app.module.ts dan import modul-modul material design.

![login4](https://user-images.githubusercontent.com/62317429/88665016-ceb51d00-d092-11ea-988d-74e12e6c117a.jpg)


1.	Mengatur Router

Tahap berikutnya adalah mengatur routing untuk semua halaman. Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman app.component.ts. Oleh sebab itu, file HTML terkait yakni app.component.html akan menjadi kontainer utama aplikasi. Sehingga dalam file tersebut harus dimasukkan <router-outlet> yang digunakan sebagai sarana untuk menampilkan halaman-halaman lain.

Buka file app.component.html dan sesuaikan kode seperti berikut:

![login5](https://user-images.githubusercontent.com/62317429/88665019-cf4db380-d092-11ea-9eb9-20c15605d999.jpg)


Kemudian buka file app.routing-module.ts dan sesuaikan kode menjadi seperti berikut:

![login6](https://user-images.githubusercontent.com/62317429/88665020-cfe64a00-d092-11ea-8935-eb076d8e0034.jpg)


2.	Mengatur Router Aplikasi Manager

Buka file app-routing.module.ts dan sesuaikan kode menjadi seperti berikut:

![login7](https://user-images.githubusercontent.com/62317429/88665021-cfe64a00-d092-11ea-82a8-128ef40c0494.jpg)


3.	Membuat Desain UI

Bagian ini membahas tentang teknik impelentasi desain UI menggunakan material design.

Desain UI Login

Buka file login.component.tsdan sesuaikan kode menjadi seperti berikut:

![login8](https://user-images.githubusercontent.com/62317429/88665022-d07ee080-d092-11ea-9428-4b38004977b2.jpg)


berikutnya buka file login.component.html:

![login9](https://user-images.githubusercontent.com/62317429/88665024-d1177700-d092-11ea-9242-f52b04df6128.jpg)


Kemudian cek pada localhots:4200/login


![login10](https://user-images.githubusercontent.com/62317429/88665026-d1b00d80-d092-11ea-8c53-63a081667969.jpg)





                                                       *** Sekian Dan Terimakasih ***
                                               *** ASSALAMU'ALAIKUM WARAHMATULLAHI WABARAKATU ***






