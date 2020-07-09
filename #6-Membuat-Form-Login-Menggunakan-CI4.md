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

  ![7](https://user-images.githubusercontent.com/62317240/86893825-6971aa00-c12c-11ea-8d01-84fa5159e76c.PNG)  

  ![20](https://user-images.githubusercontent.com/62317240/86846905-b0808080-c0d5-11ea-9674-d0301303f963.PNG)

  ![21](https://user-images.githubusercontent.com/62317240/86846867-a3639180-c0d5-11ea-805d-41bf94f16a06.PNG)

* Kembali ke teks editor pilihlah folder **app/Config/Views**, pada **Views** buatlah folder dengan nama **templates** yang mana disini akan berisi file 
  **content.php, footer.php, header.php, wrapper.php** seperti gambar berikut.

  ![22](https://user-images.githubusercontent.com/62317240/86893600-10a21180-c12c-11ea-9806-924b01b2f1ba.PNG)

* Masih pada folder **Views**, buatlah 2 file baru yaitu **login.php dan register.php**. Yang mana code dalam file ini nantinya akan dipanggil untuk 
  menjadi tampilan awal login form dan register.

  ![23](https://user-images.githubusercontent.com/62317240/86895401-9a52de80-c12e-11ea-94f6-0a0369c0adc3.PNG)

* Pada langkah ini kita akan membuat tampilan **Login Form**. Pertama bukalah folder **public/template/pages** kemudian pilihlah file **auth- 
  login.html**, script code pada file ini adalah untuk membuat tampilan login form.

  ![24](https://user-images.githubusercontent.com/62317240/86896025-89ef3380-c12f-11ea-8567-bc1590ec2d90.PNG)

* Copylah semua script code yang ada di file **auth-login.html**, kemudian paste di **app/Config/Views** pada file **login.php** seperti berikut.

  ![25](https://user-images.githubusercontent.com/62317240/86899985-ec96fe00-c134-11ea-9c74-0066cbd0dafd.PNG)

* Setelah itu copylah script code pada **line 1-18** dari file **login.php**, kemudian bukalah file **header.php** dan pastekan code tersebut seperti 
  gambar berikut.

  ![26](https://user-images.githubusercontent.com/62317240/86900412-82cb2400-c135-11ea-8db4-8bb6b24b8098.PNG)

* Pada langkah ini copylah dari file **login.php** dari **line 101 -117**, bukalah file **footer.php** dan pastekan codenya ke dalam file **footer.php** 
  seperti berikut.

  ![27](https://user-images.githubusercontent.com/62317240/86900995-38967280-c136-11ea-8f51-22765569d305.PNG)

* Pada beberapa langkah sebelumnya sudah dibagi menjadi 3 bagian dalam login form yaitu **header** untuk bagian atas, **login** untuk body, dan 
  **footer** untuk bagian bawah. Selanjutnya bukalah folder **Controllers** lalu buatlah file **user.php** yang mana fungsi dari file ini adalah sebagai 
  controllers.

  ![28](https://user-images.githubusercontent.com/62317240/86901459-d4c07980-c136-11ea-8797-96f14436f796.PNG)

* Kemudian beralih ke dalam folder **Views/templates/content.php**. Isilah script code seperti berikut ke dalam file **content.php**.

  ![29](https://user-images.githubusercontent.com/62317240/86902348-09810080-c138-11ea-8515-6adf8ba555c9.PNG)

* Beralih menuju pada file **wrapper.php**, tambahkanlah script code seperti berikut.

  ![30](https://user-images.githubusercontent.com/62317240/86902871-bc515e80-c138-11ea-8f14-7ab0acf3ec29.PNG)

* Kembali lagi kedalam folder **Controllers/User.php**, tambahkanlah script code seperti berikut dimana fungsi dari script code tersebut digunakan untuk 
  mengatur data yang akan tampil.

  ![31](https://user-images.githubusercontent.com/62317240/86903982-43eb9d00-c13a-11ea-97be-a6c5be98945d.PNG)

* Kemudian buka folder **Config** dan pilih file **routes.php**. Ubahlah file pada line ke **19** dan **33** dari **Home** menjadi **User** disini 
  penggantian **Controllers** dilakukan karena fungsi tampil sudah dibuat didalam file **user.php**.

  ![32](https://user-images.githubusercontent.com/62317240/86983938-6374db00-c1b7-11ea-9737-106e8f73cbc9.PNG)

* Bukalah file **header.php**, lalu buatlah link_url untuk menyesuaikan file yang berada di folder lain seperti pada **line 14** dan **15**. Kemudian 
  gantilah script code dengan **href="<?= base_url('template') ?>** dimana maksud dari link url untuk menyamakan data yang berada di folder 
  **template** agar sesuai dengan **css** ataupun **js** nya.

  ![33](https://user-images.githubusercontent.com/62317240/86984345-8b187300-c1b8-11ea-9757-77f7e134256c.PNG)

* Bukalah file **footer.php**, lalu buatlah link_url untuk menyesuaikan file yang berada di folder lain seperti pada **line 12** dan **13**. Kemudian 
  gantilah script code dengan **href="<?= base_url('template') ?>**, dimana maksud dari link url adalah untuk  menyamakan data yang berada di folder 
  **template** agar sesuai dengan **css** ataupun **js** nya.

  ![36](https://user-images.githubusercontent.com/62317240/86984749-a2a42b80-c1b9-11ea-8452-76f5dda583ed.PNG)

* Jika sudah sesuai maka cobalah mengakses **localhost:8080** untuk melihat tampilan dari file codingan login form seperti gambar berikut.

  ![39](https://user-images.githubusercontent.com/62317240/86984927-1cd4b000-c1ba-11ea-8f64-fb35c0e18cb0.PNG)

* Selanjutnya buatlah menu register, pertama pilihlah file **auth-register.html** yang berada dalam folder **Public/pages**. Kemudian salinlah seluruh 
  script code dan pastekan ke dalam file **register.php** dalam folder **app/Views** seperti gambar berikut.

  ![40](https://user-images.githubusercontent.com/62317240/86985146-b69c5d00-c1ba-11ea-81ea-5c09b86dca1e.PNG)

* Setelah semua script code di salin, maka hapuslah bagian **header** dan **footernya** dikarenakan bagian **header** dan **footer** tadi sudah dibuat 
  pada file **header.php** dan **footer.php**.

  ![41](https://user-images.githubusercontent.com/62317240/86985311-2d395a80-c1bb-11ea-9bbc-1f7f808349ab.PNG)

  ![42](https://user-images.githubusercontent.com/62317240/86985304-2ad70080-c1bb-11ea-9ed8-f51f6d078a46.PNG)

  ![43](https://user-images.githubusercontent.com/62317240/86985307-2ca0c400-c1bb-11ea-9bce-87b73ec503ba.PNG)

* Bukalah folder **Controllers** kemudian tambahkan script code berikut pada file **user.php**. Penambahan method ini berfungsi agar dapat menampilkan 
  menu register yang sudah dibuat.

  ![47](https://user-images.githubusercontent.com/62317240/86985694-0b8ca300-c1bc-11ea-9adc-164bf2b6dc24.PNG)

* Setelah selesai cobalah mengaksenya dengan **localhost/ci4/public/user/register.php** , nanti akan muncul tampilan seperti berikut ini. Jika b 
  tampilannya tidak sesuai bisa diatur sendiri sesuai dengan keinginan dalam folder **app/config/Views/register.php**.

  ![50](https://user-images.githubusercontent.com/62317240/86986016-cfa60d80-c1bc-11ea-93dc-5b577a5cd6a4.PNG)

* Kemudian buatlah link url untuk pindah dari login form ke menu register jadi ketika di dalam menu login cukup menekan **Create Account** untuk secara 
  otomatis pindah ke laman register.

  ![1](https://user-images.githubusercontent.com/62317240/86988596-ccae1b80-c1c2-11ea-839c-1fdebeb7ac99.PNG)

* Caranya adalah dengan menambahkan sedikit script code **href="<?= base_url('user/register')?>"** pada bagian **Create Account** dalam file 
  **login.php**. Tujuan dari menambahkan script code tersebut agar ketika mengklik **Create Account** maka akan secara otomatis berpindah ke laman 
  menu register.

  ![2](https://user-images.githubusercontent.com/62317240/86988994-a6d54680-c1c3-11ea-8dc1-3686abd18091.PNG)

* Berikut adalah tampilan ketika berada pada menu login form, lalu ketika mengklik **Create Account** maka akan terhubung atau berpindah secara otomatis 
  menuju halaman menu register.

  ![1](https://user-images.githubusercontent.com/62317240/86988596-ccae1b80-c1c2-11ea-839c-1fdebeb7ac99.PNG)

  ![3](https://user-images.githubusercontent.com/62317240/86989162-05022980-c1c4-11ea-8d74-98910eb729ab.PNG)

* Selanjutnya yaitu membuat login form terhubung ke database. Karena pada template tidak ada **name** pada tombol button, maka berilah **name** terlebih 
  dahulu. Untuk script code nya cukup dengan **name=”login” ** seperti berikut.

  ![4](https://user-images.githubusercontent.com/62317240/86989737-4810cc80-c1c5-11ea-9a05-c62694df8cde.PNG)

* Kemudian ceklah apakah tombol button berfungsi dengan baik ketika mengklik tombol Login . Yaitu dengan memberi code logika { if (isset($_POST[‘login’])) { echo”Tombol berhasil”; ?> } seperti berikut ini :





