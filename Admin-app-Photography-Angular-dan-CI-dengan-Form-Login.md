Aplikasi yang akan kita buat adalah aplikasi Restoran yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data. Skema Aplikasi resto tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. Dengan menggunakan Angular dan NodeJS.

Langkah-langkahnya sebagai berikut :

1. Membuat project baru pada Angular , hal ini dapat dilakukan melalui cmd(command line). yaitu dengan memasukkan perintah ng new resto, kemudian akan muncul output dialog would you like to add Angular Routing ? (y/N). kemudian ketikkan Y untuk membuat Angular routing yang berfungsi untuk mengatur navigasi halaman. Membuat component tambah-data, login dan admin ng g c tambah-data, ng g c login dan ng g c admin makan akan menghasilkan seperti di bawah ini:

<img width="201" alt="1" src="https://user-images.githubusercontent.com/62317618/88627543-aa7b2f80-d0d6-11ea-98e6-1489460c13e5.PNG">

2. Menginstall material desain dengan perintah ng add @angular/material Kemudian buat folder material di dalam folder app, lalu di folder material tersebut kita buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular, sesuaikan menjadi seperti ini :

<img width="926" alt="2" src="https://user-images.githubusercontent.com/62317618/88627706-ee6e3480-d0d6-11ea-93ec-d80d55d01009.PNG">

3. Pada material login.component.html tulis skrip seperti di bawah ini :

<img width="926" alt="3" src="https://user-images.githubusercontent.com/62317618/88627841-31300c80-d0d7-11ea-8a22-073ac605e313.PNG">

Pada bagian login.component.ts seperti ini :

<img width="926" alt="4" src="https://user-images.githubusercontent.com/62317618/88628070-8b30d200-d0d7-11ea-8670-ad70cbd50c38.PNG">

Dengan navigasi mengarah ke home username : admin dan password : admin, Pada bagian css nya :

<img width="925" alt="5" src="https://user-images.githubusercontent.com/62317618/88628204-c03d2480-d0d7-11ea-8fa0-73fa6a043899.PNG">


4. Pada app-routing.module.ts untuk mengatur path navigasi nya :

<img width="925" alt="6" src="https://user-images.githubusercontent.com/62317618/88628422-22962500-d0d8-11ea-9a4b-ce0b509961bc.PNG">

Pada app.component.html :

<img width="927" alt="7" src="https://user-images.githubusercontent.com/62317618/88628477-3b063f80-d0d8-11ea-96ec-d80edea63ecf.PNG">

5. Membuat database seperti dibawah ini : 

<img width="960" alt="8" src="https://user-images.githubusercontent.com/62317618/88674658-47a88900-d114-11ea-9ecc-42bb731cd560.PNG">

6. Menghubungkan database dengan rest-api menggunakan CI pertama masuk menu database pada config pilih database.php lakukan seperti dibawah ini dengan dan sesuaikan dengan databasenya :

<img width="926" alt="9" src="https://user-images.githubusercontent.com/62317618/88674826-7b83ae80-d114-11ea-92e2-fa54c3090ffa.PNG">

Kemudian cari controllers dan pilih Api.php dan konfigurasi seperti ini:

<img width="926" alt="11" src="https://user-images.githubusercontent.com/62317618/88675012-aff76a80-d114-11ea-9c13-b38ccbe9b977.PNG">
<img width="925" alt="10" src="https://user-images.githubusercontent.com/62317618/88675026-b4238800-d114-11ea-8382-dabbe9f372fb.PNG">

Selanjutnya buat api service pada angular dengan perintah **ng g service api** Maka akan terbentuk dua file yaitu api.service.ts dan api.service.spec.ts. Di dalam file api.service.ts tambahkan dan sesuaikan kodenya sehingga menjadi seperti ini.

<img width="925" alt="12" src="https://user-images.githubusercontent.com/62317618/88675248-f1881580-d114-11ea-8054-ec57d45802b7.PNG">

dalam kode tersebut terdapat fungsi baca, simpan, ubah dan hapus.

7. Pada admin.component.html tambah kan kode seperti ini :

<img width="927" alt="13" src="https://user-images.githubusercontent.com/62317618/88676147-f0a3b380-d115-11ea-8582-44d52eb9a6db.PNG">

Serta untuk admin.component.css :

<img width="925" alt="14" src="https://user-images.githubusercontent.com/62317618/88676469-4d06d300-d116-11ea-8f50-54198889cb44.PNG">

Kemudian admin.component.ts untuk menambahkan fungsi tambah data, edit dan hapus :

<img width="926" alt="15" src="https://user-images.githubusercontent.com/62317618/88676583-70ca1900-d116-11ea-95df-4e5c15401dca.PNG">

8. Untuk bagian tambah-data.component.html masukan kode berikut :

<img width="925" alt="16" src="https://user-images.githubusercontent.com/62317618/88676709-9ce59a00-d116-11ea-9000-27683fada927.PNG">

Pada tambah-data.component.ts masukan fungsi simpan data :

<img width="927" alt="18" src="https://user-images.githubusercontent.com/62317618/88676853-c8688480-d116-11ea-8db3-ea05cdbd2db0.PNG">
<img width="926" alt="17" src="https://user-images.githubusercontent.com/62317618/88676865-cacade80-d116-11ea-9504-4fc3c92aa329.PNG">

9. Jangan lupa untuk app.module.ts tambahkan data yang sudah di buat :

<img width="925" alt="20" src="https://user-images.githubusercontent.com/62317618/88677194-2d23df00-d117-11ea-96ef-3a7f2e315354.PNG">
<img width="926" alt="19" src="https://user-images.githubusercontent.com/62317618/88677202-2eeda280-d117-11ea-9cec-ef2ee28c8250.PNG">

10. Selesai membuat maka lakukan percobaan dengan menggunakan cmd dan masuk ke dalam folder resto dan lakukan perintah ng serve, dan hasilnya sebagai berikut.

Halaman Login.

<img width="960" alt="21" src="https://user-images.githubusercontent.com/62317618/88677356-5f354100-d117-11ea-8547-13ba109d8c3f.PNG">

Halaman Admin.

<img width="960" alt="22" src="https://user-images.githubusercontent.com/62317618/88677523-96a3ed80-d117-11ea-9399-3b57560e3c28.PNG">

Tambah data.

<img width="960" alt="23" src="https://user-images.githubusercontent.com/62317618/88677527-973c8400-d117-11ea-9dd5-679121fb01bc.PNG">

Edit data.

<img width="960" alt="24" src="https://user-images.githubusercontent.com/62317618/88677515-94da2a00-d117-11ea-84d1-6aa243000920.PNG">

Setelah data dihapus.

<img width="960" alt="25" src="https://user-images.githubusercontent.com/62317618/88677807-eedaef80-d117-11ea-8514-726ef916868b.PNG">

