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

* Kemudian hubungkanlah project kali ini dengan project sebelumnya dengan menambah pemanggilan file **user_view.php** ke dalam file **login.php** yang 
  pada project sebelumnya sudah dibuat, yang nantinya jika berhasil login pada menu **Login Form** maka akan terhubung ke dalam menu **Data User**.

  ![19](https://user-images.githubusercontent.com/62317240/87781732-704e9a00-c85b-11ea-902d-c4013c0983e5.PNG)

* Bukalah lagi file **user_data.php** pada folder **app/Controllers** tambahkan fungsi **save()** dan **update()**, dimana fungsi 
  **save()** adalah sebuah fungsi untuk memanggil data pada menu **Add User** dan fungsi **update()** sendiri adalah fungsi untuk memanggil data pada 
  menu **Edit User** yang akan kita buat pada langkah selanjutnya.

  ![10](https://user-images.githubusercontent.com/62317240/87708892-9f1e2f00-c7cd-11ea-888b-1969671d008a.PNG)

* Tambahkanlah method **saveuser_data($data)** dengan parameter **$data** pada **app/Models/user_model.php** seperti berikut.

  ![11](https://user-images.githubusercontent.com/62317240/87709731-e0fba500-c7ce-11ea-94ad-c785cd816546.PNG)

* Tambahkanlah method **updateuser_data($data, $id)** dengan parameter **$data** dan **$id** pada **app/Models/user_model.php** seperti berikut.

  ![29](https://user-images.githubusercontent.com/62317240/87804576-4490db80-c87e-11ea-9c44-68d6115ff9f0.PNG)

* Untuk menambahkan data baru, buatlah tampilan menu **Add User** dengan menambahkan script code seperti berikut.

  ![12](https://user-images.githubusercontent.com/62317240/87711631-bced9300-c7d1-11ea-9c8f-9fa92ea28006.PNG)

* Bukalah browser pada PC lalu ketikkanlah **http://localhost/ci4/public/user_data**, namun sebelum itu jangan lupa untuk menghubungkan server dengan 
  mengetikkan perintah **php spark serve** pada **CMD** kemudian klik pada icon **Add User** maka akan muncul tampilan seperti 
  berikut.

  ![13](https://user-images.githubusercontent.com/62317240/87712063-57e66d00-c7d2-11ea-93cb-44d7a277f99c.PNG)

* Kemudian buatlah menu **Edit User** untuk mengedit data yang ada dengan menambahkan script code berikut ke dalam file **user_view.php**.

  ![14](https://user-images.githubusercontent.com/62317240/87712653-346ff200-c7d3-11ea-94fe-f2e67bd6f80c.PNG)

* Untuk menguji coba bukalah halaman **http://localhost/ci4/public/user_data** atau **http://localhost:8080/user_data** pada browser, kemudian klik icon 
  edit maka akan muncul tampilan menu **Edit User** sebagai berikut.

  ![15](https://user-images.githubusercontent.com/62317240/87769763-4475e900-c848-11ea-8b96-577628558925.PNG)

* Selanjutnya tambahkanlah function **delete()** dalam folder **app/Controllers** pad file **user_data.php** untuk memanggil delete/hapus data 
  seperti berikut.

  ![16](https://user-images.githubusercontent.com/62317240/87774743-2d86c500-c84f-11ea-929b-d0fbaf1b315c.PNG)

* Tambahkanlah method **deleteuser_data($id)** dengan parameter **$id** pada **app/Models/user_model.php** seperti berikut.

  ![30](https://user-images.githubusercontent.com/62317240/87804973-d39df380-c87e-11ea-8dd6-00f81b6ea96f.PNG)

* Tambahkanlah script code berikut pada file **user_view.php** untuk menampilkan **alert** ketika kita akan melakukan penghapusan pada data, apakah yakin 
  atau tidak ingin menghapus data tersebut akan ada pilihan **Yes/No**.

  ![17](https://user-images.githubusercontent.com/62317240/87780707-75aae500-c859-11ea-9b7b-99e90134753f.PNG)

* Kemudian jalankan **http://localhost/ci4/public/user_data** atau **http://localhost:8080/user_data**pada browser, lalu klik icon delete maka akan 
  memiliki tampilan seperti berikut.

  ![18](https://user-images.githubusercontent.com/62317240/87780813-ab4fce00-c859-11ea-9371-722032ad9136.PNG)

* Setelah itu cobalah buka halaman **http://localhost:8080** dan loginlah untuk masuk ke menu **Data User** seperti berikut.

  ![20](https://user-images.githubusercontent.com/62317240/87782569-f9b29c00-c85c-11ea-9f56-0168cbfb06f2.PNG)

* Setelah berhasil login maka akan muncul menu **Data User** seperti berikut.

  ![21](https://user-images.githubusercontent.com/62317240/87782683-2ebeee80-c85d-11ea-9770-ebbb62f72e96.PNG)

* Untuk menambah data baru cobalah klik pada icon **Add User** lalu isikan data steelah itu klik save seperti berikut.

  ![22](https://user-images.githubusercontent.com/62317240/87782921-a4c35580-c85d-11ea-8d00-15482ff48178.PNG)

* Maka secara otomatis data baru yang sudah diinput pada langkah sebelumnya akan tertambah pada menu **Data User** seperti berikut.

  ![23](https://user-images.githubusercontent.com/62317240/87783030-dd632f00-c85d-11ea-81fd-fbcc2e1571c6.PNG)

* Untuk mengedit data cobalah klik icon **Edit** maka akan muncul tampilan seperti berikut dan rubahlah pula datanya seperti gambar berikut.

  * Data sebelum di edit.
    
    ![24](https://user-images.githubusercontent.com/62317240/87783206-36cb5e00-c85e-11ea-812a-2e46eed18177.PNG)

  * Pengeditan atau perubahan pada data lalu klik update untuk merubah data.
  
    ![25](https://user-images.githubusercontent.com/62317240/87783331-71cd9180-c85e-11ea-9a13-44f8b79a3904.PNG)

  * Data sesudah di edit.

    ![26](https://user-images.githubusercontent.com/62317240/87783434-a04b6c80-c85e-11ea-825a-52e6f3317b3d.PNG)

* Untuk menghapus data maka klik pada icon **Delete** pada data yang ingin dihapus, jika data tidak ingin dihapus ketika mumcul alert maka klik pada icon 
  **No**. Tetapi jika data ingin benar-benar dihapus ketika muncul alert maka kliklah pada icon **Yes**.

  * Data dengan nama **Lala Karmela** sebelum dihapus.

    ![27](https://user-images.githubusercontent.com/62317240/87783731-4303eb00-c85f-11ea-8497-0e8b117a949c.PNG)

  * Data dengan nama **Lala Karmela** yang berhasil dihapus.

    ![28](https://user-images.githubusercontent.com/62317240/87783800-63cc4080-c85f-11ea-851e-c67d33edf080.PNG)

* Referensi pada pengerjaan tugas **https://ilmucoding.com/tutorial-crud-codeigniter-4/**

  **SEKIAN & TERIMA KASIH**
  
  
