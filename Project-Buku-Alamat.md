Saya akan membuat project baru dengan menggunakan template angular dengan nama Buku-alamat. Sebelum membuat project ini pastikan sudah menginstal NodeJS dan NPM pada komputer, dan pastinya angular sudah ada dikomputer kita. Berikut adalah langkah-langkah membuat project buku alamat dengan Angular

1.Pertama kita masuk kedalam cmd,setelah itu kita buat project baru dengan memasukan perintah ng new buku-alamat. Pastikan perangkat terhubung dengan internet. ada beberapa perangkat yang mengharuskan terhubung pada internet. 1
![1](https://user-images.githubusercontent.com/62334243/81411566-c07af300-916c-11ea-9cfb-7f10893db43e.png)

2.Setelah pembuatan project selesai, kita masuk kedalam project tersebut dengan menggunakan perintah cd buku-alamat. Lalu kita hubungkan project tersebut dengan server masukkan perintah ng serve, tunggu sampai selesai dan buka browser, ketikkan localhost:4200 2 3
![2](https://user-images.githubusercontent.com/62334243/81411714-f91acc80-916c-11ea-8fc9-e0d3f180004f.png)
![3](https://user-images.githubusercontent.com/62334243/81411722-fb7d2680-916c-11ea-859f-40bc4953cfae.png)

3.kemudian buka project buku-alamat dengan menggunakan reading code, disini saya menggunakan Sublime Text gambar dibawah adalah project yang akan kita buat dengan template bawaan Angular. angular

4.lalu pasang template, material template bisa dapatkan pada link berikut http://material.angular.io. kemudian masuk kedalam cmd/buku-alamat, pastikan sudah sudah mengarah pada folder project Angular yang sebelumnya yang sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl + C untuk menghentikan server Angular yang berjalan, tunggu prosesnya sampai selesai.
![5](https://user-images.githubusercontent.com/62334243/81411815-18195e80-916d-11ea-9e72-18f5e6f2f24e.png)

5.Kemudian terapkan template tersebut kedalam project yang yang dibuat, dengan mengimport komponen material kedalam module app.module.ts.
![6](https://user-images.githubusercontent.com/62334243/81411906-397a4a80-916d-11ea-9cb7-2c9c39cf8950.png)

6.jalankan pada web browser
![7](https://user-images.githubusercontent.com/62334243/81412108-8eb65c00-916d-11ea-83c0-58d58dae8010.png)

7.Setelah itu membuat tampilan UI. Komponen yang digunakan adalah material desain. Pertama kita akan membuat toolbar, tambahkan css .spacer pada app.component.css.
![8](https://user-images.githubusercontent.com/62334243/81412152-a1c92c00-916d-11ea-9b3b-0a338641c2db.png)

8.Tambahkan button "Tambah Alamat" pada app.component.html didalam toolbar yang dibuat.
![9](https://user-images.githubusercontent.com/62334243/81412159-a5f54980-916d-11ea-8750-018f3378908b.png)

9.Selanjutnya tambahkan komponen card,list, dan icon pada app.module.ts.
![10](https://user-images.githubusercontent.com/62334243/81412293-d9d06f00-916d-11ea-9e1a-853aaf8a9764.png)

10.Kemudian Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets, jika gambar tidak muncul tambahkan gambar terlebih dahulu pada folder assets atau menambahkan “/” dibagian depan “…assets/avatar.png" alt="...">
![11](https://user-images.githubusercontent.com/62334243/81412301-db9a3280-916d-11ea-8a9b-e00b541bac4d.png)

11.Setelah itu tambahkan css baru pada app.component.css, css yang ditambahkan yaitu container yang nantinya akan digunakan untuk mengatur ukuran card.
![12](https://user-images.githubusercontent.com/62334243/81412303-dd63f600-916d-11ea-958f-3b704ef20be2.png)

12.Selanjutnya membuat list menu, list menu merupakan komponen material desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. List menu yang akan kita buat adalah DETAIL, EDIT, dan DELETE. Pertama kita import komponen yang diperlukan pada app.module.ts.
![13](https://user-images.githubusercontent.com/62334243/81412600-4cd9e580-916e-11ea-8160-a6c24d232d62.png)

13.Kemudian membuat button yang akan menampilkan list menu tersebut di dalam app.component.html
![14](https://user-images.githubusercontent.com/62334243/81412615-52cfc680-916e-11ea-84f6-de02a36e20d1.png)

14.Kemudian membuat dialog penambahan alamat, Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Hal pertama yang harus kita lakukan adalah menambahkan komponen MatDialog, MatFormField, dan MatInput pada app.module.ts.
![15](https://user-images.githubusercontent.com/62334243/81412624-55322080-916e-11ea-84de-194a2d8687d3.png)

15.Kemudian kita akan menambahkan komponen baru untuk membuat desain dialog, caranya adalah masuk ke dalam cmd dan masukkan perintah ng generate component tambah-alamat,Selanjutnya menambahkan komponen baru pada atribut EntryComponents. 
![16](https://user-images.githubusercontent.com/62334243/81412630-57947a80-916e-11ea-928e-316901e651b7.png)

16.Setelah itu kita masuk ke dalam tambah-alamat/tambah-alamat.component.html dan masukkan kode HTML yang ada, nantinya kode HTML itu akan keluar Ketika kita hendak menambahkan alamat baru. 
![17](https://user-images.githubusercontent.com/62334243/81412647-5c592e80-916e-11ea-8878-42bee0c8cd0e.png)

17.Kemudian menambahkan perintah untuk kenampilkan dialog tersebut dengan menambahkan beberapa kode ke dalam app.component.ts, perintah tersebut akan memanggil halaman TambahAlamatComponent.

18.Selanjutnya membuat komponen baru dengan nama detail-alamat, dengan memasukkan perintah ‘ng generate component detail-alamat’ pada cmd. Nantinya detail-alamat akan menampilkan detail dari data orang pada projek tersebut, lalu kemudian menambahkan kode HTML pada detail-alamat.component.ts, kode HTML inilah yang akan keluar nantinya Ketika kita klik detail. 

19.lanjutkan dengan menambahkan komponen DetaiAlamatComponent pada EntryComponents dalam file app.module.ts dan jangan lupa tamabahkan komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

20.Kemudian masuk ke dalam file app.compnent.html dan tambahkan “detailAlamat()” pada menu Detail,bertujuan Ketika mengklik Detail maka system akan memanggil data yang terdapat pada detail-alamat.component.html. Lalu kita lanjutkan dengan membuat dialog konfirmasi hapus data.

21.Membuat komponen dialog-konfirmasi menggunakan perintah “ng g c dialog-konfirmasi”. Perintah ini adalah shortcut untuk membuat komponen baru pada angular. Kemudian tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html. Nantinya kode tersebut akan muncul sebagai pop up Ketika kita hendak menghapus sebuah data.

22.Selanjutnya adalah membuat API menggunakan Codeigniter. Menginstal Codeigniter dan gunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Sebelum itu kita download file dari repositori github https://github.com/faridsurya/restapi_codeigniter3, lalu pindahkan ke dalam folder htdocs pada XAMPP dan ubah Namanya menjadi rest-api.

23.Kemudian membuat api.service.ts dengan perintah “ng g service api” pada cmd/terminal, perintah tersebut akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts

24.Masukkan kode “import { HttpClient } from '@angular/common/http';” pada api.sercvice.ts

25.Kemudian kita coba jalankan aplikasi angular pada browser, lalu kita buka element aplikasi tersebut dengan cara Ctrl + R. Lalu kita lihat pada bagian Network. Untuk hasil dibawah masih salah yang mana harusnya hasil previewnya adalah ”OK". 

26.Selanjutnya kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Pertama membuat Mysql database yang akan dibuat di aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin atau bisa juga dengan sqlyog,kemudian dalam phpMyAdmin/sqlyog buatlah database dengan nama buku_alamat, setelah itu buat tabel dengan nama alamat dan buat kolom sebanyak 8 buah. Lalu masukkan nama kolom yang terdiri dari (id, nama, hp, email, alamat, kota, propinsi,kodepos) lalu simpan.
![26](https://user-images.githubusercontent.com/62334243/81413597-e5249a00-916f-11ea-9619-b2c80bdd89ca.jpg)

27.Tahap selanjutnya adalah kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Pertama, update file api.service.ts.
![27](https://user-images.githubusercontent.com/62334243/81413555-d4742400-916f-11ea-973a-d4c08d57df8e.png)

28.update file app.component.ts
![28](https://user-images.githubusercontent.com/62334243/81413563-d6d67e00-916f-11ea-8a3b-d42c6fbb8df2.png)

29.kemudian kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Pertama, buka kembali file api.service.ts dan tambahkan kode yang ada.
![29](https://user-images.githubusercontent.com/62334243/81413565-d807ab00-916f-11ea-9f8d-efd7837f997c.png)

30.Kedua, buka file tambah-alamat.component.ts dam tambahkan kodenya
![30](https://user-images.githubusercontent.com/62334243/81413566-d8a04180-916f-11ea-9da9-63eeaea3842c.png)

31.Ketiga, buka file tambah-alamat.component.html dan menyesuaikan kodenya.
![31](https://user-images.githubusercontent.com/62334243/81413567-d9d16e80-916f-11ea-8986-c6e627063175.png)

32.Keempat, tambahkan modul Form pada app.module.ts.
![32](https://user-images.githubusercontent.com/62334243/81413568-db029b80-916f-11ea-96f2-2e128d7bfdbb.png)

33.Selanjutnya list daftar alamat diperbarui, buka file app.component.ts dan masukkan kodenya.


34.Selanjutnya kita akan menampilkan detail data yang tersimpan, dengan memodifikasi alamat mat-menu pada app.component.html
![34](https://user-images.githubusercontent.com/62334243/81413572-dc33c880-916f-11ea-86a6-17f4c8daf0b5.png)

35.Buka file app.component.ts dan sesuaikan kodenya
![35](https://user-images.githubusercontent.com/62334243/81413575-dd64f580-916f-11ea-845f-8493b419e266.png)

36.Lalu buka file detail-alamat.component.ts dan sesuaikan kodenya.
![36](https://user-images.githubusercontent.com/62334243/81413579-dfc74f80-916f-11ea-8581-dc1229516f59.png)

37.buka file detail-alamat.component.html dan sesuaikan kodenya, nantinya detail alamat akan menampilkan data user.
![37](https://user-images.githubusercontent.com/62334243/81413582-e05fe600-916f-11ea-8b48-78ce300061cb.png)

38.selanjutnya kita akan membuat sebuah system dimana data Ketika diedit maka akan berubah,buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan item (editAlamat(item)).
sesuaikan kode pada app.component.ts untuk fungsi menampilkan dialog formulir
![38](https://user-images.githubusercontent.com/62334243/81413584-e0f87c80-916f-11ea-93d8-ddfd6786d229.png)

40.Langkah selanjutnya adalah menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts dan sesuaikan kodenya
![40](https://user-images.githubusercontent.com/62334243/81413589-e2c24000-916f-11ea-9a4f-f8d08107178b.png)

41.Dan inilah tampilan aplikasi Angular yang kita buat finish
![41](https://user-images.githubusercontent.com/62334243/81413592-e35ad680-916f-11ea-868e-2e2c60f3fd80.png)
