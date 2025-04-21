Build Training Model

Pastikan perangkat training memiliki GPU NVIDIA GTX /RTX

Install Anaconda3

[Install Aplikasi Anaconda3](https://www.anaconda.com/download/success)

Download [WongKinYiu](https://github.com/WongKinYiu/yolov7)


# 12. Train Image Roboflow 
## Roboflow

### Pilih project yang akan ditrain

![image](https://github.com/user-attachments/assets/b1a617d4-c3c5-413b-bd24-09718d645c36)

***

### Pilih version di sidebar kiri 

***

### Create new version yang ada tanda (+)

![WhatsApp Image 2025-01-30 at 10 20 27_07af8523](https://github.com/user-attachments/assets/4e983ace-5d55-46be-a009-4847922c82d4)

***

### Source Image

💡Periksa source images yang akan ditrain pastikan sudah sesuai

![WhatsApp Image 2025-01-30 at 10 20 42_a64b6226](https://github.com/user-attachments/assets/1d95f079-1ee0-4023-9f22-a2be154bb2c7)

***

### Step train/test split 
klik rebalance sesuikan validset 20% test set 10% train set 70%

***

💡Jumlah disesuaikan dengan banyak image. Valid set Maksimal 1000 dan Tes set maksimal 500
![WhatsApp Image 2025-01-30 at 10 20 58_eca02253](https://github.com/user-attachments/assets/0fdc22b6-6a68-4544-858d-a57020fe18ee)

***

### Preprocessing
Sesuaikan size resolusi di menu resize untuk kamera raspi pilih 480x320, apply auto orient

![WhatsApp Image 2025-01-30 at 10 21 19_9d119973](https://github.com/user-attachments/assets/080d0831-9bdc-4f19-a71a-14e0c442213a)

***

### Augmentation
💡Sesuaikan brightness pada image yang akan ditrain, gunkan 10% untuk train kamera saat ini.
![WhatsApp Image 2025-01-30 at 10 21 34_68f09c30](https://github.com/user-attachments/assets/624fc873-24ee-4c9b-a685-71ef7ca5e4d9)

***

### Create 
Sesuaikan kebutuhan **minimal 9rb data train**
![WhatsApp Image 2025-01-30 at 10 21 47_20d19c42](https://github.com/user-attachments/assets/fb21c31c-dc93-43d7-9e21-260a16288a20)

***

### Download sataset
💡Pilih download zip to computer dan unchecklist show download code & also train model for..., pilih format **YOLO v7 PyTorch**

ketika download sudah selesai, ekstrak di folder ....
![WhatsApp Image 2025-01-30 at 10 26 43_cb9ec312](https://github.com/user-attachments/assets/b29d061b-1c83-438b-bb9e-39997074c895)

## Anaconda
1. pilih folder yolov7.main > data 
hapus file test dan cache, train, dan valid yang sebelumnya lalu masukkan file test, train, dan valid yang sudah diekstrak tadi, hapus juga file runs dan cache pada folder yolov7-main.
![WhatsApp Image 2025-01-30 at 10 41 42_eef5157a](https://github.com/user-attachments/assets/ae75bb08-4324-4dfc-a4f0-b7f5510885c7)

2. edit coco jika ingin menambah nama label, edit nc: (sesuai jumlah label) dan names: sesuai nama labelnya.

3. buka anaconda promt dan run as administrator.
4. Sesuaikan folder letak yolov7-main jika berada di local disk D: pilih command:

`cd..`

`cd..`

`d:`

`cd yolov7-main`

`conda activate myenvi`

```
python train.py --epochs 80 --workers 6 --device 0 --batch-size 15 --data data/coco.yaml --img 480 320 --cfg cfg/training/yolov7-tiny-custom.yaml --weights ./yolov7/yolov7-tiny.weights --name yolov7 --hyp data/hyp.scratch.tiny.yaml

```

5. buka folder yolov7-main > runs > train > yolov7 > weights dan rename file best.pt bebas namun menyisakan .pt.
![Best11 pt](https://github.com/user-attachments/assets/85e33625-737e-4fe5-887c-8365a9ede000)

6. copy command ini di anaconda prompt dan ubah best.pt sesuai file yang sudah di rename :

```
python export.py --weights ./best.pt --device 0 --grid --end2end --simplify --topk-all 50 --iou-thres 0.5 --conf-thres 0.35 --img-size 480 320

```
7. file yang sudah jadi bisa dilihat di folder yolov7-main dengan tipe file [.onnx].
