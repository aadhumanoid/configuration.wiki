# Panduan Lengkap Clonezilla: Cloning, Bootable Flashdisk, dan Restore Disk Image
## 1. Cara Cloning Data dengan Clonezilla

### Langkah-Langkah
1. **Download Clonezilla**
   - Unduh file Clonezilla dari situs resmi.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/58fb4cf0-fd5c-44de-9e6b-892aecbd454d" />

2. **Pilih versi**
   - Pastikan memilih versi stable.
  <img width="450" alt="image" src="https://github.com/user-attachments/assets/bf361eb2-f634-47c5-8c90-340be3ea333e" />

3. **pilih tipe file**
   - pastikan tipe file 'iso'
<img width="450" alt="image" src="https://github.com/user-attachments/assets/7b4f9041-7a49-42a1-bef9-d8db05ab18a6" />

4. **Persiapkan Flashdisk Bootable**
   - Pindahkan file `clonezilla.iso` ke flashdisk kosong.
   - Gunakan software seperti Rufus untuk membuat flashdisk menjadi bootable.

4. **Koneksi ke Target Device**
   - Hubungkan flashdisk ke perangkat yang akan di-backup.
   - Reboot perangkat, masuk ke BIOS, dan atur flashdisk sebagai prioritas boot.
   - Reboot device lalu masuk ke BIOS(search>recovery option>advance startup>restart now).pada menu choose an option>troubleshoot>Advanced option>UEFI Firmware Settings>restart.saat masuk ke BIOS, cari menu boot,lalu tempatkan flashdisk bootlable tadi ke prioritas pertama>exit save.

5. **Masuk ke Menu Clonezilla**
   - Pilih menu paling atas: `Clonezilla live VGA 800x600`.

![image](https://github.com/user-attachments/assets/e4504838-08a0-4816-bcb1-4a948d9fcff9)

6. **Pengaturan Awal**
   - Pilih bahasa.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/e03e7ca5-2468-4dc1-81c4-46bc12fa4d6f" />

   - Atur layout keyboard.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/f6fc2feb-d5c3-49ae-bae3-eb3701c49832" />

   - Mulai Clonezilla.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/919034d7-8b16-45db-96a7-a5664e978cfe" />

7. **Proses Cloning**
   - Pilih `device to image`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/064fcab2-9536-4ccb-8c64-cfa7c264f40d" />

   - Pilih `local device`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/a51af091-6c77-4c69-ac05-8ea6a79cd0c3" />

   - Pastikan source device dan device tujuan terdeteksi
<img width="450" alt="image" src="https://github.com/user-attachments/assets/f0388b61-7149-404c-8df0-a187f02498a2" />

   - Tentukan disk tujuan.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/bd96828c-fed6-4f6d-8c09-ce488e49910d" />

   - Pilih opsi `skip` atau `check and repair`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/e0389e4e-e070-4d04-a285-75680f68d3b2" />

   - Gunakan `directory browser` untuk menentukan direktori repositori Clonezilla.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/3a78a809-d5b8-4b2e-8fed-8fa77b6b9ae3" />

   - Pilih mode `beginner`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/d3e7cd98-0aa7-4e06-bb44-2820b904ff56" />

   - Tentukan jenis penyimpanan: `save all` atau `save partitions`.
   - Rename image.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/bd2f2033-3634-4d71-bfd0-7f22f69e0168" />

   - Pilih sumber disk lokal.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/a2e2cc79-a5b6-4644-8270-cf40be16e38b" />

   - Pilih disk yang akan di-image.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/18f6b815-dc02-4b51-82e1-c99a68895d97" />

   - Tentukan opsi kompresi.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/8ceb575b-0095-4697-9795-5da91f83fc9e" />

   - Pilih `skip` atau `check` (bebas).
<img width="450" alt="image" src="https://github.com/user-attachments/assets/267baf89-873b-48a1-a992-706bc336f2ae" />

   - Pilih `not to encrypt the image`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/c93bffe5-f47f-402d-82a7-5cfa59dcfdc1" />

   - Pilih tahap selanjutnya setelah semua step selesai
<img width="450" alt="image" src="https://github.com/user-attachments/assets/4971fb3d-751c-491a-ac84-7bd81afb6dad" />


8. **Selesaikan Proses**
   - Tunggu hingga proses selesai.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/acffc298-187f-4e05-887c-3225d7db6c6b" />


---

## 2. Bootable Flashdisk Tutorial

### Langkah-Langkah
1. **Unduh Perangkat Lunak**
   - Download Rufus dan Clonezilla.

2. **Sambungkan Perangkat**
   - Hubungkan flashdisk atau HDD yang akan dijadikan bootable ke komputer.
   - Pastikan perangkat terdeteksi.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/c66f4eb0-f4ad-4a66-b2fe-f6412212793f" />

3. **Konfigurasi di Rufus**
   - Buka Rufus, pilih boot dengan Clonezilla ISO.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/a76a553e-244f-48ad-beca-34501d7aa3ce" />

4. **Langkah Pembuatan**
   - Sisanya tinggal ikuti step di bawah ini.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/1e5554c7-2822-4f21-b38f-66c44f83730b" />
<img width="450" alt="image" src="https://github.com/user-attachments/assets/99d5d8a1-8675-4a7d-9214-c3a8d354d0a8" />
<img width="450" alt="image" src="https://github.com/user-attachments/assets/9b2c3c18-5535-42af-8c79-846a17a0c460" />

5. **Eject Flashdisk**
<img width="450" alt="image" src="https://github.com/user-attachments/assets/2286ac71-13af-4746-b821-4cddb31cd00f" />


---

## 3. Restore Disk Image (Install Ulang)

### Langkah-Langkah
1. **Download Clonezilla**
   - Unduh Clonezilla dari situs resmi.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/e6203c8b-6c08-47d1-a2e3-1e5281c6e95a" />

   - pilih versi stable
<img width="450" alt="image" src="https://github.com/user-attachments/assets/bf361eb2-f634-47c5-8c90-340be3ea333e" />

   - Pilih tipe file 'iso'
<img width="450" alt="image" src="https://github.com/user-attachments/assets/7b4f9041-7a49-42a1-bef9-d8db05ab18a6" />

2. **Siapkan Flashdisk Bootable**
   - Extract file ISO ke flashdisk kosong (pastikan extract Zip diluar folder apapun dalam flashdisk).
   - Pastikan flashdisk dapat di-boot.

3. **Hubungkan ke Perangkat**
   - Sambungkan flashdisk ke laptop dan HDD/SSD yang akan di-clone.

4. **Masuk ke BIOS**
   - Gunakan langkah berikut:
     - **Windows**: Search > Recovery Options > Advanced Startup > Restart Now.
     - Pada menu chose an option > Troubleshoot > Advanced Options > UEFI Firmware Settings > Restart.
   - Atur flashdisk bootable sebagai prioritas pertama.

5. **Jalankan Clonezilla**
   - Pilih `Clonezilla live VGA 800x600`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/92391624-d71a-487f-999f-f3d753cf9711" />

6. **Pengaturan Awal**
   - Pilih bahasa.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/e03e7ca5-2468-4dc1-81c4-46bc12fa4d6f" />

   - Atur layout keyboard.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/f6fc2feb-d5c3-49ae-bae3-eb3701c49832" />

   - Mulai Clonezilla.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/919034d7-8b16-45db-96a7-a5664e978cfe" />

7. **Proses Restore**
   - Pilih `device to image`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/1be6fd31-c5c6-47a5-bb99-42fb1112e6f3" />

   - Pilih `local device`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/385bf498-681e-48ed-8a32-45657f67ffd7" />

   - Tentukan device yang berisi image yang akan di restore.
   - Gunakan directory browser untuk memilih file image.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/929a314f-81f6-44d0-a4a9-b11fd954d08f" />

   - Pilih file image
   - Pilih mode `beginner`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/57cff03d-9b99-4ffe-8df5-8f693948a935" />

   - Pilih `restore disk`.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/28f2755d-c2f1-4acd-92a7-77ed6a71c28a" />

   - Pilih source
<img width="450" alt="image" src="https://github.com/user-attachments/assets/ed83edf8-94e2-430d-942c-f44977925a6d" />

   - Tentukan disk target.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/6b959f2f-2504-4f63-91e3-50491ec14e89" />

   - Pilih opsi `check/skip` (bebas).
   

8. **Selesaikan Proses**
   - Tunggu hingga restore selesai.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/a9d64a7d-d683-4fb7-8688-ebf8df4df7e2" />

   - Tekan `Y` untuk konfirmasi.
<img width="355" alt="image" src="https://github.com/user-attachments/assets/577ee760-ea4c-48cc-80c6-eed9382b465a" />

   - Pilih tindakan terakhir sesuai kebutuhan.
<img width="409" alt="image" src="https://github.com/user-attachments/assets/d3623558-ec74-4614-8060-3e52c7378511" />


---

⚠ Dokumen ini dirancang untuk memandu pengguna dari proses awal hingga akhir, mencakup cloning data, membuat flashdisk bootable, hingga restore image disk. Jika ada kendala, silakan menghubungi tim teknik terkait. ⚠



***
