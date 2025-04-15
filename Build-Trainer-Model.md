1. Install Anaconda 3 download dari platform https://www.anaconda.com/download/success
![image](https://github.com/user-attachments/assets/42c2bd21-841d-4cb8-a20d-397b23116c14)
2. Buka Github https://github.com/WongKinYiu/yolov7 pada menu code unduh semua file dalam bentuk ZIP 
![image](https://github.com/user-attachments/assets/24120c87-69ee-46e5-aeb0-b7911d378dd6)
3. Buka folder yang sudah di download extract files, dan buka file requirements.txt menggunakan code vscode
![image](https://github.com/user-attachments/assets/835956c9-176c-4c55-a3c8-bc928fa686fe)
4. Hapus bagian yang di block lalu save
![image](https://github.com/user-attachments/assets/bf98f838-f763-4a56-b91d-52da88552a6f)
5. Buka web Installasi pytorch https://pytorch.org/ scroll ke bawah dan pilih menu Previous versions of PyTorch

![image](https://github.com/user-attachments/assets/d9e47152-510b-44d9-b197-d0af642c6e45)

6. Setelah itu scroll ke bawah pilih Cuda 11.3 pada PyTorch v1.11.0 pilih file yang di blok
![image](https://github.com/user-attachments/assets/cbbc73f2-652e-4a9e-bcaf-c9ba9947e940)
7. Pada Vscode pilih new file text lalu rename requirements_gpu.txt lalu sv di file yolov7-main 
![image](https://github.com/user-attachments/assets/e4160310-3a89-4544-99aa-3637bb7c3eb1)
8. Pada file requirements_gpu.txt isi dengan code berikut :
![image](https://github.com/user-attachments/assets/8a834608-dafc-42b2-a267-9d5158b48754)
9. Buka Anaconda3(Anaconda Navigator) yang sudah di install, cari di dalamnya Anaconda Prompt kemudian install

![image](https://github.com/user-attachments/assets/625b18a6-f50d-4ce2-88c7-09ea33527805)

10. Buka anaconda prompt, masuk ke folder yolov7 yang sudah di ekstrak 

![image](https://github.com/user-attachments/assets/c94031c9-58cc-4083-aad9-29e536cfe235)

dan masukkan perintah di bawah ini :
* conda create -n myenvi python=3.9
* conda activate myenvi
* pip install -r requirements.txt
* pip install -r requirements_gpu.txt
* pip install onnx
* pip install onnx-graphsurgeon






