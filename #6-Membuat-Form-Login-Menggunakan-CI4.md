# Langkah-Langkah

* Untuk memulai suatu project dengan **Framework CI4** pertama downloadlah terlebih dahulu **Framework CI4**. Setelah selesai mendownload **Framework 
  CI4**, ceklah versi **PHP** yang ada pada PC. Dikarenakan untuk **Framework CI4** itu membutuhkan versi **PHP 7.2** keatas.

  Berikut adalah langkah pengecekan versi **PHP** pada PC : 
  * Bukalah **CMD** pada PC, lalu ketiklah pada **CMD** dengan perintah **php --version** atau bisa juga **php -v**. Kedua perintah tersebut dapat 
    digunakan untuk mengecek versi PHP pada PC. Lakukanlah seperti gambar berikut.

    ![51](https://user-images.githubusercontent.com/62317240/86836826-48776d80-c0c8-11ea-9123-c889a0534129.PNG)

    Karena sudah diketahui versi **PHP** pada PC yaitu  **versi 7.4.7** maka sudah memenuhi syarat untuk penggunaan **Framework CI4**.

* Langkah kedua yaitu ekstraklah hasil download **Framework CI4** lalu pindahkan foldernya ke **C:\xampp\htdocs**, setelah itu rename folder tersebut 
  dengan nama **ci4** seperti gambar berikut.

    ![3](https://user-images.githubusercontent.com/62317240/86836137-4660df00-c0c7-11ea-9ac3-244f1a85f012.PNG)

* Bukalah **CMD** pada PC, lalu ketiklah pada **CMD** dengan perintah **cd\xampp\htdocs\ci4**. Setelah itu ketikan perintah **php spark serve** untuk 
  menjalankan **Framework CI4** seperti gambar berikut.

  ![6](https://user-images.githubusercontent.com/62317240/86838438-5c23d380-c0ca-11ea-806a-7420dd4ca58e.PNG)

* Kemudian bukalah browser pada PC. Lalu ketikkan **localhost:8080** sesuai dengan localhost yang muncul pada langkah sebelumnya. Jika sudah maka web 
  browser akan muncul tampilan otomatis  **Framework CI4** yang berhasil dijalankan seperti gambar berikut.

  ![2](https://user-images.githubusercontent.com/62317240/86839130-3b0fb280-c0cb-11ea-913b-361ce0b8c453.PNG)

* Selain itu bisa juga dengan cara mengetikkan **localhost/namafolder** yaitu **localhost/ci4**. Setelah itu klik pada **public/** maka akan muncul 
  secara otomatis tampilan **Framework CI4** yang berhasil dijalankan seperti gambar berikut.

  ![8](https://user-images.githubusercontent.com/62317240/86839726-fd5f5980-c0cb-11ea-89ad-c78b965b32b5.PNG)

  ![13](https://user-images.githubusercontent.com/62317240/86839839-208a0900-c0cc-11ea-9aab-fb08b493b38a.PNG)

* Setelah memunculkan tampilan pada **Framework CI4**. Selanjutnya persiapkanlah database menggunakan **phpmyadmin** dengan mengakses 
  **http://localhost/phpmyadmin**, lalu buatlah database dengan nama **ci4_db** dan buatlah juga tabelnya dengan nama **user** seperti gambar berikut.

  ![9](https://user-images.githubusercontent.com/62317240/86840689-3a781b80-c0cd-11ea-8175-9821c6189dbb.PNG)

  ![10](https://user-images.githubusercontent.com/62317240/86840809-5b407100-c0cd-11ea-86bd-59b1e6ee6d59.PNG)

* Inputlah variabel apa saja yang dibutuhkan dalam proses pembuatan login form. Pada project kali ini yang akan digunakan yaitu variabel **{firstname, 
  lastname, email (primary key), password, date_create, date_update}** seperti gambar berikut.

  ![11](https://user-images.githubusercontent.com/62317240/86841607-5c25d280-c0ce-11ea-81da-0287c69341d4.PNG)

* Kemudian isilah database terlebih dahulu pada **SQL** dengan query **INSERT INTO ci4_db.user (firstname, lastname, email, password, date_create, 
  date_update) VALUES ('putri', 'cindy', 'putricindy@gmail.com', '12345', '2020-07-16 08:55:43', '2020-07-10 08:55:47');** lalu klik **GO**. Seperti 
  gambar berikut.

  ![4](https://user-images.githubusercontent.com/62317240/86842471-72805e00-c0cf-11ea-8e47-87b8886bd7e7.PNG)

* Langkah selanjutnya yaitu bukalah  teks editor dimana yang digunakan adalah **Visual Studio Code**, Kemudian buka folder **ci4** yang tadi sudah 
  dipindahkan pada folder htdocs hingga muncul di bagian kiri folder **ci4** seperti gambar berikut.

  ![12](https://user-images.githubusercontent.com/62317240/86842879-02260c80-c0d0-11ea-92dd-2adbaf95a84e.PNG)

* Kliklah pada folder **ci4** kemudian pilih folder **app** dan pilih lagi folder **Config**. Setelah itu bukalah file **App.php** hingga muncul seperti 
  berikut. Jika sudah silahkan carilah **line 24** dan **line 36**, kemudian ubahlah pada **line 24 dan 36** menjadi seperti gambar berikut.

  ![16](https://user-images.githubusercontent.com/62317240/86844172-d99f1200-c0d1-11ea-9279-4c7d99880fa7.PNG)

* Masih pada folder **Config**, pilihlah file **database.php**. Lalu ubahlah script pada **line 35** dan **37**, yang mana akan diisi beberapa data yaitu 
  **{username = ‘root’ , database=’ci4_db’}**. Data yang diisi yaitu username yang kita pakai **{root}** dan nama database yang telah dibuat yaitu 
  **{ci4_db}** seperti berikut.

  ![17](https://user-images.githubusercontent.com/62317240/86844897-ec661680-c0d2-11ea-8b77-e5028b2272bd.PNG)

* Setelah itu pilihlah file **env**. Lalu rename atau ubah nama file tersebut menjadi **{.env}**. Lalu ubahlah script pada **line 17** menjadi 
  **{CI_ENVIRONMENT = development}** seperti gambar berikut.

  ![19](https://user-images.githubusercontent.com/62317240/86845802-37345e00-c0d4-11ea-9cd8-3884557a5db1.PNG)

* Buatlah folder baru di dalam folder **public**. Berilah folder baru tersebut dengan nama **template** dimana di folder tersebut nantinya akan berisi 
  template login form. Kemudian setelah membuat folder **template**, downloadlah template login form sembarang, untuk project ini yang digunakan yaitu 
  dari stisla **(https://getstisla.com/)**. Jika sudah pindahkan lima folder teratas ke dalam folder **template** seperti berikut.

  ![20](https://user-images.githubusercontent.com/62317240/86846905-b0808080-c0d5-11ea-9674-d0301303f963.PNG)

  ![21](https://user-images.githubusercontent.com/62317240/86846867-a3639180-c0d5-11ea-805d-41bf94f16a06.PNG)

* Kembali ke teks editor pilihlah folder **app/Config/Views**, pada **Views** buatlah folder dengan nama **templates** yang mana disini akan berisi beberapa file. Setelah itu kita buat file didalam folder tersebut { content.php, footer.php, header.php, wrapper.php }. Jadi didalam folder { templates } terdapat 4 file php yaitu { header, content, footer, dan wrapper }. Seperti contoh berikut ini :





