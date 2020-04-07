Cara Membuat Navigasi Halaman Pada Angular Yaitu:

1. Buka folder yang akan kita buat untuk navigasi angular. buka project tekweb1800016016>klik kanan> pilih git Bash. Tampilannya akan seperti ini.
 ![1](https://user-images.githubusercontent.com/62319228/78100714-a6ccea00-740f-11ea-88d5-b98689af5a77.png)

2. Aktifkan “ng serve –o” agar halaman web tampil ketika kita ketik localhost:4200
 ![2](https://user-images.githubusercontent.com/62319228/78100710-a3d1f980-740f-11ea-9d40-864ca12820dc.png)

3. Untuk membuat 3 folder, ketik “$ ng generate component pages/home” “$ ng generate component pages/student” “$ generate component pages/teacher”
 ![3](https://user-images.githubusercontent.com/62319228/78100708-a2a0cc80-740f-11ea-9835-49cb45e5a011.png)

4. Buat perintah tadi pada git bash, maka tampilan pada folder pages otomatis akan seperti ini
 ![4](https://user-images.githubusercontent.com/62319228/78100697-9f0d4580-740f-11ea-86fe-2418f827ad5e.png)

5. Langsung ketik perintah localhost:4200
 ![5](https://user-images.githubusercontent.com/62319228/78100692-9ae12800-740f-11ea-9c1d-9c4a0bbd2706.png)

6. Ubah isi pada app.component.html seperti ini
 ![6](https://user-images.githubusercontent.com/62319228/78100792-dbd93c80-740f-11ea-8a07-c78f9022866b.png)

7. Buka app.module.ts lalu ketik perintah seperti ini
 ![7](https://user-images.githubusercontent.com/62319228/78100777-d24fd480-740f-11ea-94b5-a7f471859bed.png)

8. Buka app.routing module.ts untuk meroute home,student, dan teacher agar muncul pada halaman utama.
 ![8](https://user-images.githubusercontent.com/62319228/78100770-cd8b2080-740f-11ea-9b3a-434e73816444.png)

9. Jalankan localhost:4200 maka hasilnya seperti ini.
Saat kita klik HOME,STUDENT dan TEACHER maka otomatis akan muncul isinya.
 ![9](https://user-images.githubusercontent.com/62319228/78100746-bea46e00-740f-11ea-8436-b393fbb5e254.png)

10.	Terakhir tinggal share project melalui gitbash ke github
![11](https://user-images.githubusercontent.com/62319228/78100716-a896ad80-740f-11ea-9d1d-8dbdfeffec9d.png)
