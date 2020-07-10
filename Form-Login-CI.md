## Membuat Database

![gambar](https://user-images.githubusercontent.com/62318660/87172218-16e7e780-c2fe-11ea-8e56-29c5f0c2378f.png)

## Koneksi CI ke Database

Ubah konfigurasi database di “app/Config/Database.php” sesuaikan host, nama database, user nama, password, dst.

![gambar](https://user-images.githubusercontent.com/62318660/87172262-27985d80-c2fe-11ea-984b-6080e9da784c.png)

## Memebuat Model

Membuat file model dengan nama M_user.php di folder ‘app/Models’

![gambar](https://user-images.githubusercontent.com/62318660/87172275-2cf5a800-c2fe-11ea-9c2b-6b6069884bed.png)

## Membuat View

Membuat file view dengan nama user_form.php di folder ‘app/Views’, halaman ini adalah halaman login untuk user

![gambar](https://user-images.githubusercontent.com/62318660/87172326-439bff00-c2fe-11ea-9c4f-32c05acff861.png)

![gambar](https://user-images.githubusercontent.com/62318660/87172332-472f8600-c2fe-11ea-94bf-079ad284035f.png)

Membuat file view dengan nama user_view.php di older ‘app/Views’, halaman ini adalah halaman Ketika user berhasil login.

![gambar](https://user-images.githubusercontent.com/62318660/87172373-59a9bf80-c2fe-11ea-8b1c-de506b710755.png)

## Membuat Controller

Membuat file controller dengan nama Login.php di folder ‘app/Controllers’, controller ini berfungsi untuk menampilkan view user_form.php sekaligus mengontrol proses login dari user seperti mencocokan email dan password yang ada di database user, logout dan pesan error untuk kesalahan login.

![gambar](https://user-images.githubusercontent.com/62318660/87172424-6af2cc00-c2fe-11ea-89e7-e2e5ce55a3af.png)

![gambar](https://user-images.githubusercontent.com/62318660/87172433-6e865300-c2fe-11ea-9ebb-0dfa40dda4a4.png)

Membuat file controller dengan nama User.php di folder ‘app/Controllers’, controller ini berfungsi untuk menampilkan view user_view.php

![gambar](https://user-images.githubusercontent.com/62318660/87172484-82ca5000-c2fe-11ea-9fb7-8398f1451314.png)

## Menjalankan Program

![gambar](https://user-images.githubusercontent.com/62318660/87172497-878f0400-c2fe-11ea-85fe-94f320f6cbe6.png)

   
   ![gambar](https://user-images.githubusercontent.com/62318660/87172561-a1c8e200-c2fe-11ea-8add-7cd88fb9d06c.png)

![gambar](https://user-images.githubusercontent.com/62318660/87172586-a8575980-c2fe-11ea-9980-3f9d59e4edb1.png)
