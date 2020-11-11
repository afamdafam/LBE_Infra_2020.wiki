# Deploy CodeIgniter
***

## Introduction to CodeIgniter
CodeIgniter adalah sebuah framework, atau dapat diartikan sebagai kerangka kerja. Framework  merupakan kumpulan fungsi, prosedur dan class yang memiliki tujuan tertentu. Framework dapat mempermudah serta mempercepat pekerjaan karena pengguna tidak perlu membuat fungsi atau class dari awal. Framework biasa digunakan untuk proyek mulai dari skala kecil hingga besar.
  
### _Apa itu CodeIgniter ?_
![](https://idcloudhost.com/wp-content/uploads/2017/08/CI.png)
  
CodeIgniter adalah web application network yang sifatnya open source, dimana CodeIgniter (CI) digunakan untuk membangun aplikasi PHP yang dinamis. CI menjadi framework PHP dengan model MVC (Model, View, Controller) untuk membangun web dinamis menggunakan PHP. Selain ringan dan cepat, CI memiliki dokumentasi yang lengkap dengan contoh implementasi kodenya.

## Requirements
  * Web Server (Apache, Nginx)
  * PHP

## Installation Guide
Dengan asumsi bahwa requirements di atas telah terpenuhi berikut adalah langkah-langkah untuk instalasi CodeIgniter
  
1. Pastikan bahwa web server (pada contoh ini digunakan apache2) yang digunakan sudah menyala dengan memasukkan command berikut
   
   >```sudo systemctl status apache2```
  
2. Setelah itu download file CodeIgniter dengan command
   >```wget -c https://github.com/codeigniter4/CodeIgniter4/archive/4.0.2.tar.gz -O CodeIgniter-4.0.2.tar.gz ```
   
   lalu ekstrak file
        
   >```tar xzvf CodeIgniter-4.0.2.tar.gz``` 
  
3. Pindahkan hasil ekstraksi file ke direktori /var/www/(nama folder)
   >```sudo mv CodeIgniter4-4.0.2 /var/www/CI```
  
4. Lakukan reload pada apache2
   >```sudo systemctl reload apache2```
   
5. Lakukan navigasi ke folder tempat hasil ekstraksi
   >```cd /var/www/CI```
      
   setelah itu masukkan command berikut
   >```php spark serve```
      
   Selamat CodeIgniter sudah terdeploy dan siap digunakan !
   
   Untuk mengakses halaman buka alamat ```localhost:8080```
   
### Kesimpulan
CodeIgniter adalah framework yang dapat digunakan untuk mempercepat dan mempermudah jalannya suatu pekerjaan. CodeIgniter memiliki model MVC (Model, View, Controller) untuk membangun web dinamis menggunakan PHP. Selain ringan, cepat dan dokumentasi penggunaannya lengkap, CodeIgniter juga mudah untuk dipasang.