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

* Kemudian ceklah apakah tombol button berfungsi dengan baik ketika mengklik tombol Login. Yaitu dengan memberi code logika **if (isset($_POST[‘login’])) 
  echo”Button Success”; ?>** seperti berikut.

  ![5](https://user-images.githubusercontent.com/62317240/87041235-255dd280-c21c-11ea-96a6-3176c4a564a9.PNG)

* Mulailah mengakses login form, dengan mengisi email dan kata sandinya. Dikarenakan disini belum masuk pada koneksi dengan data yang berada di 
  database. Jadi datanya bisa sembarang seperti berikut.

  ![6](https://user-images.githubusercontent.com/62317240/87041498-85ed0f80-c21c-11ea-9817-578f0c197bcb.PNG)

* Kliklah button Login, dan lihat di bagian bawah adakah tulisan **Button Success** ini artinya tombol button bisa digunakan dan siap kedalam logika 
  untuk menghubungkan data ke dalam database seperti berikut.

  ![6](https://user-images.githubusercontent.com/62317240/87049259-f436cf80-c226-11ea-8c9f-a32901fb7bf2.PNG)

* Buatlah file **koneksi.php** terlebih dahulu, disini perintah **mysqli_connect** itu menghubungkan ke **sql** atau **database**. Kemudian 
  **(“localhost”,”root”,””,”ci4_db”)** itu maksudnya **localhost** karena kita berada di dalam folder htdoc xampp, **root** itu user dari database, yang 
  kosong itu merupakan password dari database dimana jika ada diisi dan jika tidak ada bisa dikosongkan, dan **ci4_db** itu adalah nama database yang 
  telah dibuat. Perhatikan gambar berikut.

  ![7](https://user-images.githubusercontent.com/62317240/87062199-f0ab4480-c236-11ea-8d77-bd2b633a985b.PNG)

* Setelah itu buatlah button login dimana ketika diklik maka akan mengakses koneksi yang telah dibuat dilangkah sebelumnya tadi. Yaitu dengan script code 
  **include"../koneksi.php";} , ../** itu maksudnya letak dari file **koneksi.php** berada diluar folder **Views** seperti gambar berikut.

  ![8](https://user-images.githubusercontent.com/62317240/87066950-92359480-c23d-11ea-8f2f-c1819cf0a85d.PNG)

* Kemudian buatlah variabel inputan data dengan script code **$email = $_POST['email'];$password = $_POST['password'];**, untuk **$email** dan 
  **$password** merupakan variabel. Kemudian **[‘email’]** dan **[‘password’]** adalah merupakan data yang nantinya akan diinput di login form. Jadi pada 
  proses ini juga dilakukan penyimpanan data yang berada di **POST** melalui kolom _email_ dan _password_. Untuk script codenya adalah sebagai berikut.

  ![9](https://user-images.githubusercontent.com/62317240/87067495-52bb7800-c23e-11ea-9e04-c30932549fa2.PNG)

* Selanjutnya masuk ke dalam proses pengecekan data yang diinput dengan yang ada di dalam database. Script codenya **$cek_email = mysqli_query( 
  $conn,"Select * FROM user WHERE email ='$email'");**, pada proses ini terdapat query **select * FROM user Where email =’$email’”** yang mana maksud 
  dari query ini adalah untuk mengecek dalam tabel user dimana email yang ada di database apakah sama dengan email yang diinputkan pada variabel email.

  ![10](https://user-images.githubusercontent.com/62317240/87068012-2c4a0c80-c23f-11ea-9ca1-2b08d7877cbf.PNG)

* Kemudian adalah proses menghitung row, dimana dalam proses ini jika email yang diinputkan sama dengan yang ada dalam database maka akan diberi nilai = 
  1, jika email yang diinputkan tidak ada maka akan diberi nilai = 0. Dimana script codenya **$row = mysqli_num_rows($cek_email);** seperti gambar 
  berikut.
  
  ![11](https://user-images.githubusercontent.com/62317240/87070377-e8590680-c242-11ea-8351-5097aba79d62.PNG)

* Lanjut kedalam proses logika pengecekan data didalam row dimana jika data dalam **row == 1** atau ditemukan maka akan lanjut ke dalam proses seleksi 
  password, dan jika data dalam **row != 1** atau data tidak ditemukan maka akan ada alert/notifikasi bahwa email yang diinputkan salah atau tidak 
  terdaftar. Untuk script codenya yaitu **if ( $row === 1 ) {} else { //alert username salah echo"<script> alert('Wrong Email or Unregistered Email' 
  </script>"; }}** seperti gambar berikut.

  ![12](https://user-images.githubusercontent.com/62317240/87071038-ddeb3c80-c243-11ea-90f1-2e92043755e4.PNG)

* Buatlah script code untuk prosedur seleksi password, dengan fungsi **$fetch_password = mysqli_fetch_assoc($cek_email);**, fungsi fetch ini berfungsi 
  untuk mengambil password dari database. Untuk script codenya adalah seperti berikut.

  ![13](https://user-images.githubusercontent.com/62317240/87071360-505c1c80-c244-11ea-857f-61cf5b128c41.PNG)

* Pada langkah ini lanjut ke perintah untuk mengecek password yang diinput sama atau tidak dengan password yang ada didalam database. Berikut adalah 
  script codenya **$cek_password = $fetch_password['password'];**.

  ![13](https://user-images.githubusercontent.com/62317240/87071360-505c1c80-c244-11ea-857f-61cf5b128c41.PNG)

* Berlanjut ke logika pengecekan password yang diinput dengan yang ada dalam database, yaitu dengan menambahkan script code **if ( $cek_password <> **
  **$password ) {echo"<script>alert('Wrong Password')</script>";} else {echo"<script>document,location.href='maxim.php'</script>";}**. Pada langkah ini 
  jika terdapat **$cek_password <> $password** maka akan secara otomatis menampilkan alert/pemberitahuan bahwa kata sandi yang dimasukkan salah atau 
  **"Wrong Password"**. Sedangakan jika kata sandi benar maka akan secara otomatis berpindah ke laman welcome.php seperti berikut.

  ![14](https://user-images.githubusercontent.com/62317240/87074361-eeea7c80-c248-11ea-9fdc-b07f0736a8fe.PNG)

* Jika sudah menyelesaikan logika koneksi kedalam database. Sekarang lihatlah terlebih dahulu isi dalam tabel user yang ada pada database. Dengan query 
  **SELECT * FROM 'user';**, jika query tersebut dieksekusi maka akan menampilkan seluruh data yang ada didalam tabel user seperti berikut.

  ![16](https://user-images.githubusercontent.com/62317240/87076182-92d52780-c24b-11ea-9e00-0f937ea2cef5.PNG)
  
  ![15](https://user-images.githubusercontent.com/62317240/87075355-67057200-c24a-11ea-88c0-ba22b7e8b92f.PNG)

  * Data yang ada didalam tabel user yaitu
    Email = alikagunawan@gmail.com password = 34567
    Email = delviladisya@gmail.com password = 56789
    Email = putricindy@gmail.com password = 12345
  
* Kemudian akseslah localhost:8080, setelah itu akan muncul tampilan seperti berikut.

  ![17](https://user-images.githubusercontent.com/62317240/87076897-8d2c1180-c24c-11ea-97df-ff62b6229b67.PNG)

* Apablia langsung mengklik tombol login tanpa mengisi data di kolom email dan kata sandi, maka akan muncul peringatan atau red alert untuk wajib 
  melakukan pengisian email dan kata sandi seperti berikut.

  ![18](https://user-images.githubusercontent.com/62317240/87077315-24916480-c24d-11ea-91f0-d8f4e37676ff.PNG)

* Kemudian sekarang cobalah mengisi data dengan kata sandi yang salah. Disini yang akan digunakan adalah **email = putricindy@gmail.com** dan menggunakan 
  **password = 12345** seperti berikut.

  ![19](https://user-images.githubusercontent.com/62317240/87077899-05470700-c24e-11ea-8d1c-58d9e742402d.PNG)

  Maka akan muncul alert yang berisi “localhost:8080 says Wrong Password” seperti contoh berikut.

  ![22](https://user-images.githubusercontent.com/62317240/87128392-bd5dc980-c2b9-11ea-8537-8ac4658158c4.PNG)

* Sekarang cobalah untuk login tapi email yang diinputkan tidak terdaftar dalam database. Disini yang akan diinput yaitu **email = 
  lalakarmela@gmail.com** dan untuk **password = 34567**. Pada langkah ini password yang benar namun email yang diinputkan tidak sesuai yang ada dalam 
  database seperti berikut.

  ![21](https://user-images.githubusercontent.com/62317240/87081679-f7948000-c253-11ea-831f-d22cdf5ed757.PNG)

  Maka akan muncul alert yang berisi “localhost:8080 says Wrong Email or Unregistered Email” seperti contoh berikut.

  ![20](https://user-images.githubusercontent.com/62317240/87077929-12fc8c80-c24e-11ea-8910-b4aa752b6297.PNG)

* Kemudian akan mencoba login dengan data yang benar dan yang ada didalam database. Data yang digunakan yaitu **email = delviladisya@gmail.com** dan 
  **password = 56789** seperti berikut.

* Kliklah pada button login, maka secara otomatis proses koneksi ke db (database) berjalan dan akan muncul hasilnya pada “localhost:8080/welcome.php”. 
  Tampilan akan beralih ke **welcome.php** jika database benar seperti berikut.

  ![35](https://user-images.githubusercontent.com/62317240/87127967-0eb98900-c2b9-11ea-9161-bfaa849c84e4.PNG)

* Pada langkah ini akan membuat data registrasi tersimpan ke dalam database. Pertama bukalah **app/Models**, kemudian bikin new file dengan nama 
  **M_user.php**, dan masukkan script code seperti berikut.

  ![25](https://user-images.githubusercontent.com/62317240/87083903-8e167080-c257-11ea-8f4b-2e1804489329.PNG)

* Lalu tambahkanlah script code pada file **user.php** dengan **use CodeIgniter\Controller; use App\Models\M_user;** seperti gambar berikut.

  ![26](https://user-images.githubusercontent.com/62317240/87084030-c0c06900-c257-11ea-8c15-adc2007e8071.PNG)

* Buatlah method regis yang berfungsi untuk menyimpan data inputan ke dalam database dengan script codenya seperti berikut.

  ![27](https://user-images.githubusercontent.com/62317240/87084388-58be5280-c258-11ea-9fc3-56b303aae0e4.PNG)

* Setelah itu tambahkanlah pada file **register.php** dengan script code **action="= base_url('User/regis')?>"**, tujuannya adalah agar method regis di 
  **Controllers** berfungsi pada menu register.

  ![28](https://user-images.githubusercontent.com/62317240/87085039-688a6680-c259-11ea-99ad-a04838f80c9e.PNG)

* Selanjutnya yaitu membuat flash data. Pertama kali bukalah file **user.php** dari folder **app/Controllers**, setelah itu tambahkanlah script code 
  **session()-> setFlashdata('message','Registrasi');** seperti berikut.

  ![29](https://user-images.githubusercontent.com/62317240/87085431-1138c600-c25a-11ea-8e12-0f02f10839a9.PNG)

* Kemudian panggilah bagian message yang dibuat pada file **user.php** dan buatlah pada file **login.php**, script code tersebut ini akan menampilkan 
  pemberitahuan jika registrasi berhasil, masukkan script code seperti gambar berikut.

  ![30](https://user-images.githubusercontent.com/62317240/87085890-d7b48a80-c25a-11ea-9c87-992cb9cc24a8.PNG)

* Lalu bukalah menu register pada **localhost/ci4/public/user/register.php**, maka akan muncul tampilan seperti berikut. Kemudian isilah dengan data 
  seperti berikut.
  * **Firstname = Taylor**
  * **Lastname = Swift**
  * **Email = taylorswift@gmail.com**
  * **Password = taylor123**
  * **Password Confirmation = taylor123**

  Setelah mengisi data tersebut kemudian kliklah button **Register**. 
  
  ![31](https://user-images.githubusercontent.com/62317240/87121201-774e3900-c2ac-11ea-8f7e-e9641b4ee8ff.PNG)

* Jika pembuatan akun baru berhasil maka akan muncul flashdata/pemberitahuan seperti berikut.

  ![32](https://user-images.githubusercontent.com/62317240/87121272-9e0c6f80-c2ac-11ea-81f1-6c8e5a8d37f6.PNG)

* Data yang sudah diinputkan ketika melaukan registrasi  juga akan masuk ke dalam database yang dipakai untuk menghubungkan data dengan memasukkan 
  perintah pada **SQL** yaitu **SELECT * FROM `user`**seperti berikut.

  ![33](https://user-images.githubusercontent.com/62317240/87121680-7ff33f00-c2ad-11ea-9f85-4f1befa691dd.PNG)

* Kemudian cobalah login menggunakan akun yang sudah diregistrasi tadi. Isikanlah **email = taylorswift@gmail.com** dan **password = taylor123** seperti 
  berikut.

  ![34](https://user-images.githubusercontent.com/62317240/87127836-d3b75580-c2b8-11ea-9d0f-d65cd80112e9.PNG)

* Secara otomatis karena datanya sudah tersimpan kedalam database. Maka akan langsung masuk ke dalam tampilan file **welcome.php** seperti berikut.

  ![35](https://user-images.githubusercontent.com/62317240/87127967-0eb98900-c2b9-11ea-9161-bfaa849c84e4.PNG)


  SEKIAN & TERIMA KASIH 👍 
