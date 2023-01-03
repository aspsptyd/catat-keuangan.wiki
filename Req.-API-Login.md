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

```json
{
   "code": 404,
   "status": false,
   "message": "Data user tidak ditemukan di database"
}
```

#### Respon API Error `Request API ini pakai Method POST, sesuaikan lebih dahulu`
Kondisinya jika method req. API tidak sesuai, untuk login harus menggunakan method `POST` dengan parameter

```json
{
   "code": 500,
   "status": false,
   "message": "Request API ini pakai Method POST, sesuaikan lebih dahulu"
}
```

#### Respon API Error `Definisikan parameter Login, sesuaikan dan silahkan coba lagi!`
Kondisi salah satu parameter login atau semuanya tidak di definisikan


```json
{
   "code": 503,
   "status": false,
   "message": "Definisikan parameter Login, sesuaikan dan silahkan coba lagi!"
}
```

#### Respon API Error `Lisensi akun Anda tidak aktif, harap hubungi tim developer`
Kondisinya jika lisensi akun pada database kosong (tidak ada)

```json
{
   "code": 405,
   "status": false,
   "message": "Lisensi akun Anda tidak aktif, harap hubungi tim developer"
}
```