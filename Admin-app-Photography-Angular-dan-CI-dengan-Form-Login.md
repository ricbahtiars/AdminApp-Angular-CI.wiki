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
