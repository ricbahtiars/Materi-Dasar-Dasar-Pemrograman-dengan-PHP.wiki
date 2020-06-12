**Latihan 1**

Pada Latihan 1 hal pertama yang kita buat adalah membuat form input HTML yang mana kode HTML seperti berikut ini : NIM, NAMA, Jenis Kelamin (Laki-laki/Perempuan), Program Studi(Sistem Informasi, Fisika, Biologi, Matematika).
**Tampilan koding sbb:**
<img width="400" alt="1" src="https://user-images.githubusercontent.com/62317618/84505456-ef463500-ace7-11ea-9954-ad7b3e373a12.PNG">

**Output :**

<img width="338" alt="2" src="https://user-images.githubusercontent.com/62317618/84505513-0a18a980-ace8-11ea-8ed7-e3a08ab09d4a.PNG">

**Penjelasan :**

from action : merujuk pada file tabel output

method : merujuk pada penamaan alias pada file output

> membuat penanganan input di PHP, PHP dapat menangani variabel input melalui dua macam environment variabel yaitu $_GET dan $_POST. Kali ini kita akan menggunakan variabel $_POST, kode PHP-nya sebagai berikut :
<img width="402" alt="3" src="https://user-images.githubusercontent.com/62317618/84505515-0b49d680-ace8-11ea-97fc-5bfb9d022945.PNG">

**Output : **

<img width="339" alt="4" src="https://user-images.githubusercontent.com/62317618/84505518-0c7b0380-ace8-11ea-9df6-21d2b564970a.PNG"> 

Output tampilan jika data dari form tidak ter input :
<img width="480" alt="5" src="https://user-images.githubusercontent.com/62317618/84505525-0e44c700-ace8-11ea-8d45-3eb045b127a3.PNG">

**Penjelasan : **
echo $_POST["nim"] : $_POST berfungsi untuk memanggil data yang telah diinputkan agar bisa ditampilkan di file action. Pemanggilan Method GET Menggunakan $_GET. Fungsinya sama dengan $_POST, yaitu membuat data agar bisa ditampilkan dalam file action (file tujuan).

>Kemudian jika kedua file tersebut selesai kita simpan dengan ekstensi file HTML dan PHP. Pertama menuju ke htdocs (C:\xampp\htdocs) lokasinya disesuaikan tempat instalisasi XAMPP. Setelah itu buat folder dengan nama Latihan, dan  simpan form.php dan output1br pada folder tersebut.

<img width="617" alt="folder" src="https://user-images.githubusercontent.com/62317618/84505510-08e77c80-ace8-11ea-8399-b2696f421a5f.PNG">

**Latihan 2**

Pada Latihan 1 hal pertama yang kita buat adalah membuat form input HTML yang mana kode HTML seperti berikut ini :
NIM, Nama, Jenis Kelamin (Laki-laki/Perempuan)
Alamat
<TEXTAREA NAME="ALAMAT" ROWS=2 COLS=50> </TEXTAREA>
Program Studi : FISIKA BIOLOGI MATEMATIKA SISTEM INFORMASI
Bahasa Pemrograman yang dikuasai (PASCAL/DELPHI, C/C++, Visual Basic)
**Tampilan koding :**

<img width="515" alt="6" src="https://user-images.githubusercontent.com/62317618/84505492-02590500-ace8-11ea-9c6b-f2cbdaf4cbf4.PNG">

**Output :**

<img width="350" alt="8" src="https://user-images.githubusercontent.com/62317618/84505503-071db900-ace8-11ea-877f-c60cc165dadf.PNG">

**Penjelasan :**

from action : merujuk pada file tabel output

method : merujuk pada penamaan alias pada file output

>membuat penanganan input di PHP, PHP dapat menangani variabel input melalui dua macam environment variabel yaitu $_GET dan $_POST. Kali ini kita akan menggunakan variabel $_POST, kode PHP-nya sebagai berikut :
<img width="449" alt="7" src="https://user-images.githubusercontent.com/62317618/84505500-0553f580-ace8-11ea-9c73-8746d293e4ae.PNG">


** Output : **

<img width="363" alt="9" src="https://user-images.githubusercontent.com/62317618/84505506-07b64f80-ace8-11ea-988a-ce940ebbe156.PNG">

Penjelasan echo $_POST["nim"]; : $_POST berfungsi untuk memanggil data yang telah diinputkan agar bisa ditampilkan di file action. Pemanggilan Method GET Menggunakan $_GET. Fungsinya sama dengan $_POST, yaitu membuat data agar bisa ditampilkan dalam file action (file tujuan).

Terima Kasih :)