## Langkah-Langkah

* Pada pengerjaan tugas praktikum aplikasi crud ini saya mengunakan **Codeigniter 4.0.3**, **JQuery v3.4.1** dimana kita dapat menggunakannya secara 
  online pada link **(https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.min.css)**, dan juga **Bootstrap v4.4.x.** secara online 
  pada link **(https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css)**.

* Pada tugas praktikum sebelumnya sudah di install CI untuk membuat sebuah menu **Login**, sekarang kita akan menggunakan folder project yang sama, baik 
  databasenya juga, hanya saja sekarang kita hanya perlu menambahkan **table** baru pada databse untuk menu **Data User** dan file baru yaitu 
  **user_data**, **user_model**, dan **user_view**.

* Buatlah table baru pada database tugas sebelumnya yaitu dengan nama **datauser**. Inputlah variabel apa saja yang dibutuhkan dalam proses pembuatan 
  menu **Data User**. Pada project kali ini yang akan digunakan yaitu variabel **id (primary key), name, email** seperti gambar berikut.

  ![1](https://user-images.githubusercontent.com/62317240/87695694-04682500-c7ba-11ea-9d4e-ac04ad6d0ef5.PNG)

* Kemudian isilah table pada database terlebih dahulu pada **SQL** dengan query **INSERT INTO ci4_db.datauser (id, name, email) VALUES ('putri', 'Putri 
  Cindy', 'putricindy@gmail.com');** lalu klik **GO** seperti gambar berikut, dan isini saya memasukkan 2 data sementara.

  ![2](https://user-images.githubusercontent.com/62317240/87700210-2c5a8700-c7c0-11ea-87c9-12043359092b.PNG)

* Selanjutnya buatlah file baru dengan nama **user_data** pada folder **app/Controllers** seperti berikut.

  ![3](https://user-images.githubusercontent.com/62317240/87701161-b22b0200-c7c1-11ea-9bcc-7da6df012538.PNG)

* Lalu buatlah file baru dengan nama **user_model** pada folder **app/Models** seperti berikut.

  ![4](https://user-images.githubusercontent.com/62317240/87702445-a04a5e80-c7c3-11ea-8b5a-5f25cee535b9.PNG)

* Kemudian buatlah file baru dengan nama **user_view** pada folder **app/Views** seperti berikut.

  ![5](https://user-images.githubusercontent.com/62317240/87702787-0f27b780-c7c4-11ea-9592-b440985fc8d7.PNG)

* Kemudian ketikkan script code berikut di dalam file **user_data.php**.

  ![6](https://user-images.githubusercontent.com/62317240/87705394-0933d580-c7c8-11ea-961c-f5dae0183c4a.PNG)

* Kemudian ketikkan script code berikut di dalam file **user_model.php**.

  ![7](https://user-images.githubusercontent.com/62317240/87705552-426c4580-c7c8-11ea-8e3f-e6efb1cf05b8.PNG)

* Kemudian ketikkan script code berikut di dalam file **user_view.php**.

  ![8](https://user-images.githubusercontent.com/62317240/87708462-fbcd1a00-c7cc-11ea-8aa8-4a6a0307036b.PNG)

  ![9](https://user-images.githubusercontent.com/62317240/87708514-11dada80-c7cd-11ea-9893-e4910b649b04.PNG)

* Bukalah lagi file **user_data.php** pada folder **app/Controllers** tambahkan fungsi **save()** dan **update()**, dimana fungsi 
  **save()** adalah sebuah fungsi untuk memanggil data pada menu **Add User** dan fungsi **update()** sendiri adalah fungsi untuk memanggil data pada 
  menu **Edit User** yang akan kita buat pada langkah selanjutnya.

  ![10](https://user-images.githubusercontent.com/62317240/87708892-9f1e2f00-c7cd-11ea-888b-1969671d008a.PNG)

* Tambahkanlah method **saveuser_data($data)** dengan parameter **$data** pada **app/Models/user_model.php** seperti berikut.

  ![11](https://user-images.githubusercontent.com/62317240/87709731-e0fba500-c7ce-11ea-94ad-c785cd816546.PNG)

* Untuk menambahkan data baru, buatlah tampilan menu **Add User** dengan menambahkan script code seperti berikut.

  ![12](https://user-images.githubusercontent.com/62317240/87711631-bced9300-c7d1-11ea-9c8f-9fa92ea28006.PNG)

* Bukalah browser pada PC lalu ketikkanlah **http://localhost/ci4/public/user_data** dan klik pada icon **Add User** maka akan muncul tampilan seperti 
  berikut.

  ![13](https://user-images.githubusercontent.com/62317240/87712063-57e66d00-c7d2-11ea-93cb-44d7a277f99c.PNG)

* Kemudian buatlah menu **Edit User** untuk mengedit data yang ada dengan menambahkan script code berikut ke dalam file **user_view.php**.

  ![14](https://user-images.githubusercontent.com/62317240/87712653-346ff200-c7d3-11ea-94fe-f2e67bd6f80c.PNG)

* Untuk menguji coba bukalah halaman **http://localhost/ci4/public/user_data** pada browser, kemudian klik icon edit.

  
