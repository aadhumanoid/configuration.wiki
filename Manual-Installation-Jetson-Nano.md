# 1. INSTALL JETPACK (ubuntu18.04 untuk jetson)

Download MiniTool (Membersihkan Sd Card pada saat Install Ulang) : [minitool](https://partition-magic.id.uptodown.com/windows)

⚠ **Jika SD card corrupt :** ⚠

Buka minitool -> Pilih disk SD Card -> Delete All Partition -> Yes , Apply , OK -> Create Partition (File System = exFAT)


***

Ubah Partition size sesuai gambar -> Apply, OK

![WhatsApp Image 2024-12-05 at 23 50 27_a1209769](https://github.com/user-attachments/assets/6258da6a-1361-4b51-acf7-e717044d883b)

Pakai Card Reader untuk membaca sd card di laptop -> Buka Minitool -> Klik Disk yang akan dibersihkan -> Dibagian Kiri Pilih "Delete All Partition" -> Lalu Klik Apply -> Pilih "Create Partition" 


💡  **Download jetpack 4.6.1:**
[jetpack](https://developer.nvidia.com/embedded/l4t/r32_release_v7.1/jp_4.6.1_b110_sd_card/jeston_nano/jetson-nano-jp461-sd-card-image.zip)


💡  **flash jetpack menggunakan balena etcher:**
[balena etcher](https://www.balena.io/etcher#download-etcher)


Tancapkan sdcard jetson. pilih image jetpack. Pilih sdcard jetson di balena etcher dan pencet flash.

Tancapkan sdcard yang sudah diflash ke jetson.
Tancapkan monitor dan hidupkan jetson.

Setup keyboard, timezone, user, dan juga expand filesystem.
gunakan ukuran filesystem maksimal.


⚠ **Tolong pakai nama user `name` yaa** ⚠

**ada 4 kolom, semua diisi `name`**
name-desktop diganti `name@name` **WAJIB**


***



### POWER
**Gunakan power mode overclock / MAXN / 10W**

Cek sumber terlebih dahulu, pastikan kabel sumber tidak terbalik. **Reverse polarity / over voltage bisa rusak permanen.**

Jangan Pakai sumber USB, ganti pakai DC 5V jack. (Janlup short jumper J48).

Gunanakan GPIO, in-case power via DC jack rusak.

***

### FAN
Perlu gunakan fan, power fan bisa ambil lewat gpio atau pin cpu fan (**liat dokumentasi cpu fan dulu** kalau mau pakai pin cpu fan).

***

### Camera

Gunakan CSI/MIPI Camera seperti raspi camera v2.
Exposure time / shutter speed harus diset rendah agar gambar tidak blur. 
Pastikan kabel camera tidak terbalik. Gunakan pin cam0 atau cam1.

***

### CUDA
Gunakan versi dari jetpack. Jetson nano max di versi 10.2. Sudah tidak support versi >= 11. 

Jetpack terbaru untuk jetson nano adalah 4.6.
ada cuda 10.2 dan TensorRT 8.2.
Di python juga sudah terinstall tapi di versi python3.6. Pycuda hrus diinstall sendiri.


⚠ **Jangan coba install cuda versi >= 11 untuk jetson nano.** ⚠

***

### Upgrade
Jika sudah pakai jetson ORIN atau XAVIER bisa pakai jetpack versi >= 5.
bisa install cuda versi >= 11.

Model DL terbaru hanya support untuk cuda >= 11.

> #### Versi ubuntu
Untuk ubuntu versi >= 20 untested (kemungkinan ada package yang tidak support, perlu build from source) ros juga harus pakai noetic untuk ubuntu 20.04.


> #### Versi ROS
**Currently support ROS Melodic** upgrade dari ROS Kinetic.

ROS Noetic untested.

ROS 2 untested/unexplored (perlu rebuild code).

Butuh GCC/G++11 untuk current ROS.

> #### Versi Python
Gunakan python >= 3.7 karena AIORTC hanya support di versi >= 3.7
AIORTC untuk streaming video dari jetson.

Untuk jetson nano bisa pakai versi lebih tinggi tetapi harus build package torch, tensorrt, aiortc sendiri pakai wheel.

Next gen jetson aman untuk upgrade > 3.7. 

***

### Downlaod wheels:

[torch 1.10.0 py37 cuda10.2](https://drive.google.com/file/d/1nmLyLR_EMVfGUZqq6ma-RDbW0EjEPF5F/view?usp=sharing)
[tensorrt 8.2.1.8 py37 cuda 10.2](https://drive.google.com/file/d/1Cc68L5vhlNStPMMSiDrk3JUuIKCzGFKH/view?usp=sharing)

# 2. INSTALL PYTHON 3.7
```
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
```

```
sudo apt-get update
sudo apt install python3.7
```

```
cd /usr/bin
python3 --ver
```
💡 pastikan ada python3.7

***

### Replace link python
```
sudo rm python
sudo rm python3
sudo rm python3m

sudo ln -s python3.7 python
sudo ln -s python3.7 python3
sudo ln -s python3.7m python3m
```
💡 Pastikan link sudah benar

```
cd
sudo apt install python3-pip
sudo apt remove python3-dev
sudo apt install python3.7-dev
```

***

### Install packages
```
sudo apt-get install nano
sudo apt-get install libboost-all-dev -y
sudo apt-get install python-numpy -y
```

```
sudo apt-get install build-essential python-dev python-setuptools libboost-python-dev libboost-thread-dev -y
sudo apt-get install libjpeg-dev zlib1g-dev libpython3.7-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev
```

```
pip3 install simple-pid
pip3 install simple-websocket-server
pip3 install --upgrade pip
```

`sudo apt upgrade` -> update chrome jika bermasalah pada chrome

`python3 -m pip install --upgrade setuptools` ⚠ Akan terjadi error seperti ini ⚠

![IMG-20241129-WA0021](https://github.com/user-attachments/assets/f5c52219-90f8-4934-a4ab-462b875f01a9)
![IMG-20241129-WA0022](https://github.com/user-attachments/assets/d15506d9-b005-44a8-b87b-c0544cf87483)


> Penyelesaian
```
sudo apt-get update
sudo apt-get upgrade distro-info
python3 -m pip install --upgrade pip

```

💡 Kalau muncul docker pilih cancel

```
sudo apt-get install libsrtp2-dev
pip3 install aiortc
```


💡 Kalau ada pacakage yang belum resolve bisa coba uninstall terus install lagi:
(Kemungkinan bisa karena sudah terinstall di python 3.6 dari default jetpack4.6)

`sudo pip3 remove [package]`

`sudo pip3 install [package]`


💡 Kalau masih belum bisa jalan terakhir build package from source terus install via wheel.

***

### Install pycuda

edit file `nano ~/.bashrc`
copy code dibawah ini kedalam file, jangan lupa save
```
export PATH=/usr/local/cuda-10.2/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-10.2/lib${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
export PYTHONPATH=/home/nameo/.local/lib/python3.7/site-packages/:$PYTHONPATH
```

```
source ~/.bashrc
pip3 install pycuda --user
```
⚠ ERROR akan terjadi ⚠

> Penyelesaian

`sudo apt update`

`sudo apt install python3-pip`

(warning dependency error) install dependency-nya juga kalau ada

***

### Numpy

💡 Gunakan numpy versi 1.21.6 atau build torch sendiri.

```
pip3 install numpy==1.21.6
```

***

### Install JTOP
JTOP untuk monitoring resource.

`sudo -H pip3 install -U jetson-stats`

robot 1 -> `sudo reboot`

`sudo init 0` -> jika lampu kuning mati -> matikan power jetson -> hidupkan kembali 

Jalankan jtop: `jtop`

***

### Fix apt python header

💡 Karena upgrade ke versi 3.7. Apt tetap pakai 3.6. Versi 3.6 Jangan dihapus.

Edit `add-apt-repositories`:

`sudo nano /usr/bin/add-apt-repository`

💡 ganti baris pertama **python3** ke **python3.6**

```
#!/usr/bin/python3.6

from __future__ import print_function

import io
import os
import re
import sys
```

# 3. INSTALL TENSORRT
TensorRT sudah terinstall (8.2 GA), Gunakan TensorRT yang paling tinggi tapi support cuda 10.2

Karena upgrade ke python versi 3.7 maka harus install TensorRT untuk Python3.7. 

💡 Gunakan Wheel ini:
[tensorrt 8.2.1.8 py37 cuda 10.2](https://drive.google.com/file/d/1Cc68L5vhlNStPMMSiDrk3JUuIKCzGFKH/view?usp=sharing)

Install Wheel:
`pip3 install [file wheel]`

***

### Build from source
[Docs official](https://github.com/NVIDIA/TensorRT/tree/release/8.2/python#readme)


💡  Bila butuh versi custom bisa clone repository pada branch release8.2 secara recursive (clone berserta subrepo).

(sesuaikan nama branch)

`git clone --depth 1 --branch 8.2.1 https://github.com/NVIDIA/TensorRT.git TensorRT`

```
cd TensorRT
git submodule update --init --recursive`]

```


💡 Ikuti langkah [Docs official](https://github.com/NVIDIA/TensorRT/tree/release/8.2/python#readme)

Build nya disamain kayak tempat github.com
Terus di lihat adalah file yang gak ke clone, terus di clone manual
Ada beberapa path di dalam build.sh juga yang di ubah 
Onnx protobuf
pyconfig dari yang mana aja boleh

# 4. INSTALL TORCH
Harus pakai versi < 2.0, lebih butuh cuda versi > 11. (currently impossible).


💡 Pakai setuptools versi `setuptools==58.3.0` lebih tinggi ada error version.

***

### Install Dependecy :

```
sudo apt-get install python3-pip libjpeg-dev libopenblas-dev libopenmpi-dev libomp-dev
sudo -H pip3 install future
sudo pip3 install -U --user wheel mock pillow
sudo -H pip3 install testresources
sudo -H pip3 install setuptools==58.3.0
sudo -H pip3 install Cython
```

***

### Download wheel torch sesuai dengan versi python :

[torch 1.10.0 py37 cuda10.2](https://drive.google.com/file/d/1nmLyLR_EMVfGUZqq6ma-RDbW0EjEPF5F/view?usp=sharing)


💡  pakai wget atau gdown atau copas lewat ftpclient:

`wget [link ke download wheel]`

***

### Install PyTorch wheel :
Contoh command install pytorch: (sesuaikan nama file wheel)

`sudo -H pip3 install torch-1.10.0a0+git36449ea-cp37-cp37m-linux_aarch64.whl`


# 5. INSTALL OPENCV
[referensi docs](https://qengineering.eu/install-opencv-4.5-on-jetson-nano.html)


**Harus install from source agar gpu accelerated.**
Bisa install versi latest.

### Enlarge File Swap:

`sudo apt-get install dphys-swapfile`

`sudo nano /sbin/dphys-swapfile` 

![image](https://github.com/user-attachments/assets/6c759af5-7f16-478c-8a7c-5f4c3cca9123)


`sudo nano /etc/dphys-swapfile`

![image](https://qengineering.eu/my_gallery/SwapMaxJetsonPy2.webp)


`sudo reboot`

💡check dengan `free -m` pastikan swap sudah lebih dari 4gb.

***

### Download install.sh dari QEngineer
(sesuaikan versi)

```
wget https://github.com/Qengineering/Install-OpenCV-Jetson-Nano/raw/main/OpenCV-4-6-0.sh
chmod +x ./OpenCV-4-6-0.sh
nano ./OpenCV-4-6.0.sh

```
apabila tidak muncul bisa copy paste [OpenCV](https://docs.google.com/document/d/1AkUj7N3M2_IJsRo5OVAp5DeVZfKbHcwJwVmgBrO42Wo/edit?usp=sharing)
```
#!/bin/bash
set -e
install_opencv () {
  # Check if the file /proc/device-tree/model exists
  if [ -e "/proc/device-tree/model" ]; then
      # Read the model information from /proc/device-tree/model and remove null bytes
      model=$(tr -d '\0' < /proc/device-tree/model)
      # Check if the model information contains "Jetson Nano Orion"
      echo ""
      if [[ $model == *"Orin Nano"* ]]; then
          echo "Detecting a Jetson Nano Orin."
	  # Use always "-j 4"
          NO_JOB=4
          ARCH=8.7
          PTX="sm_87"
      elif [[ $model == *"Jetson Nano"* ]]; then
          echo "Detecting a regular Jetson Nano."
          ARCH=5.3
          PTX="sm_53"
	  # Use "-j 4" only swap space is larger than 5.5GB
	  FREE_MEM="$(free -m | awk '/^Swap/ {print $2}')"
	  if [[ "FREE_MEM" -gt "5500" ]]; then
	    NO_JOB=4
	  else
	    echo "Due to limited swap, make only uses 1 core"
	    NO_JOB=1
	  fi
      else
          echo "Unable to determine the Jetson Nano model."
          exit 1
      fi
      echo ""
  else
      echo "Error: /proc/device-tree/model not found. Are you sure this is a Jetson Nano?"
      exit 1
  fi
  
  echo "Installing OpenCV 4.6.0 on your Nano"
  echo "It will take 3 hours !"

  # reveal the CUDA location
  cd ~
  sudo sh -c "echo '/usr/local/cuda/lib64' >> /etc/ld.so.conf.d/nvidia-tegra.conf"
  sudo ldconfig
  
  # install the Jetson Nano dependencies first
  if [[ $model == *"Jetson Nano"* ]]; then
    sudo apt-get install -y build-essential git unzip pkg-config zlib1g-dev
    sudo apt-get install -y python3-dev python3-numpy
    sudo apt-get install -y python-dev python-numpy python-pip
    sudo apt-get install -y gstreamer1.0-tools libgstreamer-plugins-base1.0-dev
    sudo apt-get install -y libgstreamer-plugins-good1.0-dev
    sudo apt-get install -y libtbb2 libgtk-3-dev v4l2ucp libxine2-dev
  fi
  # install the common dependencies
  sudo apt-get install -y cmake
  sudo apt-get install -y libjpeg-dev libjpeg8-dev libjpeg-turbo8-dev
  sudo apt-get install -y libpng-dev libtiff-dev libglew-dev
  sudo apt-get install -y libavcodec-dev libavformat-dev libswscale-dev
  sudo apt-get install -y libgtk2.0-dev libgtk-3-dev libcanberra-gtk*
  sudo apt-get install -y python3-pip
  sudo apt-get install -y libxvidcore-dev libx264-dev
  sudo apt-get install -y libtbb-dev libdc1394-22-dev libxine2-dev
  sudo apt-get install -y libv4l-dev v4l-utils qv4l2
  sudo apt-get install -y libtesseract-dev libpostproc-dev
  sudo apt-get install -y libavresample-dev libvorbis-dev
  sudo apt-get install -y libfaac-dev libmp3lame-dev libtheora-dev
  sudo apt-get install -y libopencore-amrnb-dev libopencore-amrwb-dev
  sudo apt-get install -y libopenblas-dev libatlas-base-dev libblas-dev
  sudo apt-get install -y liblapack-dev liblapacke-dev libeigen3-dev gfortran
  sudo apt-get install -y libhdf5-dev libprotobuf-dev protobuf-compiler
  sudo apt-get install -y libgoogle-glog-dev libgflags-dev
 
  # remove old versions or previous builds
  cd ~ 
  sudo rm -rf opencv*
  # download the latest version
  wget -O opencv.zip https://github.com/opencv/opencv/archive/4.6.0.zip 
  wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/4.6.0.zip 
  # unpack
  unzip opencv.zip 
  unzip opencv_contrib.zip 
  # some administration to make live easier later on
  mv opencv-4.6.0 opencv
  mv opencv_contrib-4.6.0 opencv_contrib
  # clean up the zip files
  rm opencv.zip
  rm opencv_contrib.zip

  
  # set install dir
  cd ~/opencv
  mkdir build
  cd build
  
  # run cmake
  cmake -D CMAKE_BUILD_TYPE=RELEASE \
  -D CMAKE_INSTALL_PREFIX=/usr \
  -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules \
  -D EIGEN_INCLUDE_PATH=/usr/include/eigen3 \
  -D WITH_OPENCL=OFF \
  -D CUDA_ARCH_BIN=${ARCH} \
  -D CUDA_ARCH_PTX=${PTX} \
  -D WITH_CUDA=ON \
  -D WITH_CUDNN=ON \
  -D WITH_CUBLAS=ON \
  -D ENABLE_FAST_MATH=ON \
  -D CUDA_FAST_MATH=ON \
  -D OPENCV_DNN_CUDA=ON \
  -D ENABLE_NEON=ON \
  -D WITH_QT=OFF \
  -D WITH_OPENMP=ON \
  -D BUILD_TIFF=ON \
  -D WITH_FFMPEG=ON \
  -D WITH_GSTREAMER=ON \
  -D WITH_TBB=ON \
  -D BUILD_TBB=ON \
  -D BUILD_TESTS=OFF \
  -D WITH_EIGEN=ON \
  -D WITH_V4L=ON \
  -D WITH_LIBV4L=ON \
  -D WITH_PROTOBUF=ON \
  -D OPENCV_ENABLE_NONFREE=ON \
  -D INSTALL_C_EXAMPLES=OFF \
  -D INSTALL_PYTHON_EXAMPLES=OFF \
  -D PYTHON3_PACKAGES_PATH=/usr/lib/python3/dist-packages \
  -D OPENCV_GENERATE_PKGCONFIG=ON \
  -D BUILD_EXAMPLES=OFF ..
 
  make -j ${NO_JOB} 

  directory="/usr/include/opencv4/opencv2"
  if [ -d "$directory" ]; then
    # Directory exists, so delete it
    sudo rm -rf "$directory"
  fi
  
  sudo make install
  sudo ldconfig
  
  # cleaning (frees 320 MB)
  make clean
  sudo apt-get update
  
  echo "Congratulations!"
  echo "You've successfully installed OpenCV 4.6.0 on Nano"
}

cd ~

if [ -d ~/opencv/build ]; then
  echo " "
  echo "You have a directory ~/opencv/build on your disk."
  echo "Continuing the installation will replace this folder."
  echo " "
  
  printf "Do you wish to continue (Y/n)?"
  read answer

  if [ "$answer" != "${answer#[Nn]}" ] ;then 
      echo "Leaving without installing OpenCV"
  else
      install_opencv
  fi
else
    install_opencv
fi


```

![WhatsApp Image 2025-04-23 at 16 14 36_4e678198](https://github.com/user-attachments/assets/faf2d71d-b972-4a84-9f4f-1a369cf30c85)



  
***

### Install Screen

```
sudo apt install screen
screen -aS **masukkan nama screen**
```

jalankan file `./OpenCV-4-6-0.sh`

![IMG-20241129-WA0026](https://github.com/user-attachments/assets/88d4901c-60da-4de7-bb8d-9264a2bfc4a9)

***

### Fix CV2 no found
💡 Cek import cv2 di python:

Jalankan 

```
import cv2
/usr/lib/python3/dist-packages
```

# 6. INSTALLROS

[Official docs](http://wiki.ros.org/melodic/Installation/Ubuntu)

***

### Setup your sources.list
`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

***

### Set up your keys

```
sudo apt install curl # if you haven't already installed curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
```

***

### Installation
```
sudo apt update
apt search ros-melodic
```

***

### Environment setup
```
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

```
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
sudo apt install python-rosdep
sudo rosdep init
rosdep update
```
```
pip3 install rospkg
sudo apt install libncurses5-dev v4l-utils
```

# 7. SWITCH GCC/G++11
ROS melodic butuh gccg++11

***

### Install gccg++11:

```
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
sudo apt install -y gcc-11
sudo apt install -y g++-11
```

***

### Link ke gccg++11:

```
sudo rm /usr/bin/gcc
sudo rm /usr/bin/g++

sudo ln -s /usr/bin/gcc-11 /usr/bin/gcc
sudo ln -s /usr/bin/g++-11 /usr/bin/g++
```

# 8. SETUP WORKSPACE

Sesuaikan nama user:

```
sudo bash -c 'echo "@name - rtprio 99" > /etc/security/limits.d/robotis-rtprio.conf'
sudo gpasswd -a name dialout
sudo usermod -aG dialout name
```

`git clone ...`

```
cd agen3`(masuk ke folder yang di clone)
www kalau dari github ambil di agen3_master
rm -rf build devel
catkin_make
```

(keluar folder) cd../

💡 install semua yang dibutuhkan dengan 👍 

```
sudo apt install python3-rospkg
sudo apt install ros-melodic-rospy
sudo apt install ros-melodic-tf
```

```
pip3 install defusedxml
pip3 install netifaces
```

![WhatsApp Image 2024-12-19 at 23 37 43_2ce117af](https://github.com/user-attachments/assets/700309b6-e101-4a20-b6e4-2c0bc0dacf92)

```
pip3 install websockets 
nano ~/.bashrc
source /home/name/agen3/devel/setup.sh
source ~/.bashrc
```
💡Pastikan depan nya hanya name@name (tidak masuk folder)

`mkdir models`

Lalu taruh file model (.trt) di dalam folder models

```
cd agen3/src/pycontroller/scripts 

chmod +x walk.py 
```

```
cd agen3/src/gamecontrol/scripts

chmod +x main.py 
```

***

### Setup Webserver

```
sudo apt install apache2
sudo nano /etc/apache2/apache2.conf
```
![image](https://github.com/user-attachments/assets/ac3ee6ef-0df3-40ec-8339-94e9acf1c434)


💡 Download www dan tarus di workspace:

```
cd agen3
chmod -R 777 www/
```

```
<Directory /home/name/agen3/www>     # EDIT BARIS INI (SESUAIKAN NAMA USER)
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>
```

💡 Edit 000-default.conf:

`sudo nano /etc/apache2/sites-available/000-default.conf`

![image](https://github.com/user-attachments/assets/7912d81d-f9a9-4a77-8028-55f860c386e2)



```
        ServerAdmin webmaster@localhost
        DocumentRoot /home/name/agen3/www  # EDIT BARIS INI

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
```

💡Restart service:

`sudo service apache2 restart`

# 9. PERSISTENCE USB-port

[referensi docs](https://inegm.medium.com/persistent-names-for-usb-serial-devices-in-linux-dev-ttyusbx-dev-custom-name-fd49b5db9af1)

Tancapkan dulu u2d2 nya ke port USB -> Temukan opencr atau u2d2 ada di port apa

```
sudo lsusb
sudo udevadm info --name=/dev/ttyUSB0 --attribute-walk
```

💡 Temukan idVendor dan idProduct yang paling atas dan catat.

![image](https://github.com/user-attachments/assets/0306c18a-269e-44fb-ac7f-dfcefe4bd540)

```
sudo touch /etc/udev/rules.d/10-anu.rules
sudo nano /etc/udev/rules.d/10-anu.rules
```

Isi dengan baris berikut (sesuaikan idVendor dan idProduct):

![image](https://github.com/user-attachments/assets/ebf7d1ca-e13d-4fec-a0b9-d9b4ce8ee7e4)


`ACTION=="add", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6014", SYMLINK+="ttyOPENCR", MODE="666", GROUP="dialout"`

```
sudo udevadm control --reload-rules && udevadm trigger
sudo reboot

```


# 10. Build Model

Gunakan [labelimg](https://github.com/heartexlabs/labelImg) untuk labeling. Min 2K dataset.

Gunakan repo [wongkinyui](https://github.com/WongKinYiu/yolov7)

Gunakan [notebook ini](https://colab.research.google.com/drive/1m-zB5pSirxxi1x-6ghxJvQv3OoXRFfbD?usp=sharing) untuk training model. Min 50 epoch batch 128. Pick best.

Gunakan [notebook ini](https://colab.research.google.com/drive/14ZEBUVtNkUkM7LCWE6riJ_gpPiJPbwx3?usp=sharing) untuk generate file onnx. Kemudian download file onnx ke jetson.

💡sesuaikan akurasi target model `int8` atau `fp16`. sesuaikan juga nama file

Gunakan trtexec untuk generate 

💡 file TRT:
`/usr/src/tensorrt/bin/trtexec --onnx=yolov7-tiny.onnx --saveEngine=yolov7-tiny-nms.trt --fp16`

> Jika pakai cuda >=11 bisa gunakan [repo Linaom1214](https://github.com/Linaom1214/tensorrt-python.git) untuk generate file TRT.

# 11. Cara menjalankan Program
### Menghidupkan Robot

```
source devel/setup.bash`
roslaunch pycontroller walk.launch`
```

***

### Action Editor atau motion

`roslaunch op3_action_editor op3_action_editor.launch`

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
Sesuaikan size resolusi di menu resize untuk kamera raspi pilih 480x320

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
hapus file test, train, dan valid yang sebelumnya lalu masukkan file test, train, dan valid yang sudah diekstrak tadi.
![WhatsApp Image 2025-01-30 at 10 41 42_eef5157a](https://github.com/user-attachments/assets/ae75bb08-4324-4dfc-a4f0-b7f5510885c7)

2. edit coco jika ingin menambah nama label, edit nc: (sesuai jumlah label) dan names: sesuai nama labelnya.

3. buka anaconda promt dan run as administrator
4. Sesuaikan folder letak yolov7-main jika berada di local disk D: pilih command:

`cd..`

`cd..`

`d:`

`cd yolov7-main`

`conda activate myenvi`

```
python train.py --epochs 80 --workers 6 --device 0 --batch-size 15 --data data/coco.yaml --img 480 320 --cfg cfg/training/yolov7-tiny-custom.yaml --weights ./yolov7/yolov7-tiny.weights --name yolov7 --hyp data/hyp.scratch.tiny.yaml

```

⚠️Sesuikan workers sesuai cores yang ada di computer yang digunakan untuk train
