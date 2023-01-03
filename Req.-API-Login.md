# API Login
Method POST - http://localhost/api/catat-keuangan/auth/login.php

<img width="1252" alt="Screen Shot 2023-01-03 at 21 43 37" src="https://user-images.githubusercontent.com/98740335/210379669-cea7df6a-8e44-4a8b-96e6-5e20dfd72ac4.png">

Parameter login disini `username` dan `userkey`, di isi pada `x-www-form-urlencode` body 

## Respon API Berhasil Login 
Kondisi lolos dari beberapa pengecekan untuk login

```json
{
   "code": 200,
   "status": true,
   "message": "Yay, Anda berhasil melakukan login!",
   "data_user": {
      "id": "1",
      "id_user": "03012023-110359",
      "username": "dev",
      "lisensi_akun": "923482-923492-2983742",
      "akses_auth": "1928294895820",
      "tanggal_register": "03 Januari 2023"
   }
}
```

#### Respon API Error `Data user tidak ditemukan di database`
Kondisinya jika `username` dan `userkey` tidak sesuai dengan data yang terdapat di database

<img width="1252" alt="Screen Shot 2023-01-03 at 21 56 46" src="https://user-images.githubusercontent.com/98740335/210382266-dfbff98e-e3e4-4c6c-88e3-ae725111ce2f.png">

```json
{
   "code": 404,
   "status": false,
   "message": "Data user tidak ditemukan di database"
}
```

#### Respon API Error `Request API ini pakai Method POST, sesuaikan lebih dahulu`
Kondisinya jika method req. API tidak sesuai, untuk login harus menggunakan method `POST` dengan parameter

<img width="1252" alt="Screen Shot 2023-01-03 at 21 57 59" src="https://user-images.githubusercontent.com/98740335/210382526-a3eacd2c-6fc5-42d0-b2b2-30ab66f3aaa1.png">

```json
{
   "code": 500,
   "status": false,
   "message": "Request API ini pakai Method POST, sesuaikan lebih dahulu"
}
```

#### Respon API Error `Definisikan parameter Login, sesuaikan dan silahkan coba lagi!`
Kondisi salah satu parameter login atau semuanya tidak di definisikan

<img width="1252" alt="Screen Shot 2023-01-03 at 21 59 17" src="https://user-images.githubusercontent.com/98740335/210382793-b39a1912-b162-4d8b-9cb4-d83b2f1c4247.png">

```json
{
   "code": 503,
   "status": false,
   "message": "Definisikan parameter Login, sesuaikan dan silahkan coba lagi!"
}
```

#### Respon API Error `Lisensi akun Anda tidak aktif, harap hubungi tim developer`
Kondisinya jika lisensi akun pada database kosong (tidak ada)

<img width="1252" alt="Screen Shot 2023-01-03 at 22 00 51" src="https://user-images.githubusercontent.com/98740335/210383088-b23f18f6-ba9e-41ad-9dd9-c0a4bc7f1bf8.png">

```json
{
   "code": 405,
   "status": false,
   "message": "Lisensi akun Anda tidak aktif, harap hubungi tim developer"
}
```