# JETSON AGX ORIN セットアップ  

## Ubuntuのインストール
1. ubuntuの案内に従い，インストール

---
## SSDマウント
1. フォーマット
```
Applications >> Disks >> 2.0 TB Disk >> ⋮ >> Format Disk >> Format... >> Format  
```
2. パーティション作成  
```
+ >> Next >> Volume Name: OrinSSD2000  
```
3. 再生ボタンクリックでマウント（デフォルトのアドレスは`/media/nvidia/OrinSSD2000`）  

---
## SSD別フォルダへのマウント  
デフォルトでは'/media/nvidia/OrinSSD2000'にマウントされているが、これを自分のホームディレクトリなどに置きたい場合は以下を実行する。
1. テキストエディタで'/etc/fstab'を開く。　　
2. 新しいマウントポイントを以下のように追加。  
```
/dev/nvme0n1p1       /path/to/your/mount/folder ext4    defaults        0       0
```
3. 設定を反映させる。
```
sudo mount -a
```

---
## Jetpackをインストール
Jetpackはgpuを使用する際に必要となるパッケージ（GPU driver, CUDA, cuDnnなど）を一括で入れてくれる便利なパッケージ。docker上でGPUを使うことに限ればjetpackの中のパッケージすべては必要ないが、公式がjetpackの利用を推奨しているため、jetpackの導入をここに記載する。  
1. L4T のバージョンを確認。
```
cat /etc/nv_tegra_release
```
2. 表示されたバージョンが`R35(release), REVISION: 1.0`よりも小さい場合、'/etc/apt/sources.list.d/nvidia-l4t-apt-source.list'を編集。

```
#deb https://repo.download.nvidia.com/jetson/common r34.1 main
#deb https://repo.download.nvidia.com/jetson/t234 r34.1 main
deb https://repo.download.nvidia.com/jetson/common r35.1 main  
deb https://repo.download.nvidia.com/jetson/t234 r35.1 main
```
3. 以下を順次実行。jetpackのインストールには0.5~1hかかる。
```
sudo apt update   
sudo apt dist-upgrade  
sudo poweroff
```
起動しインストール
```
sudo apt install nvidia-jetpack  
```

4. これで各パッケージは使えるが、デフォルトではnvccへのパスが通っていないことが多い。`nvcc -v`を実行して'command not found`と出た場合は以下を~/.bashrcに追記。
```
export PATH="/usr/local/cuda-11/bin:$PATH"  
export LD_LIBRARY_PATH="/usr/local/cuda-11/lib64:$LD_LIBRARY_PATH"
```
追記した後`source ~/.bashrc`を忘れずに。

---
## ROS2 foxy install
* Setup Sources
    ```
    sudo apt install software-properties-common
    sudo add-apt-repository universe
    ```
* Now add the ROS 2 GPG key with apt.
    ```
    sudo apt update && sudo apt install curl -y
    sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
    ```
* Then add the repository to your sources list.
    ```
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
    ```
* ros2 foxy install
    ```
    sudo apt update
    sudo apt install -y ros-foxy-desktop python3-argcomplete
    ```
    ```
    sudo apt install -y ros-dev-tools \
        python3-colcon-common-extensions \
        python3-colcon-mixin \
        python3-rosdep \
        python3-vcstool
    ```
* environment
    ```
    source /opt/ros/foxy/setup.bash
    ```

参考URL:
https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html

---
## ros2_socketcan install

* requirement package

    ```
    sudo apt install ros-foxy-can-msgs
    ```

* ros2 package github
 
    ```
    git clone https://github.com/autowarefoundation/ros2_socketcan
    ```

URL:
https://github.com/autowarefoundation/ros2_socketcan

---
## vectornav install
```
git clone -b ros2 https://github.com/dawonn/vectornav.git
```

foxyの場合，buildの際エラーが出る。issueの通り，/vector/src/vn_sonsor_msg.ccの 24行目をhpp -> hに変更しbuildする
https://github.com/dawonn/vectornav/issues/58

---
## install sensor msg 
```
sudo apt install ros-foxy-sensor-msgs-py
```

---
## install joint-state-publisher
```
sudo apt install ros-foxy-joint-state-publisher*
```
---
## install other required packages
```
sudo apt install ros-foxy-diagnostic-* ros-foxy-nmea-msgs ros-foxy-geographic-msgs ros-foxy-robot-localization ros-foxy-xacro
```
---
## install xacro
```
pip3 install xacro
```

---
## ZED install

* check version jetpack and download zed sdk
URL:
https://www.stereolabs.com/developers/release
https://www.stereolabs.com/docs/get-started-with-zed-x/jetson-agx-devkit-setup

* requirement zed package 

    ```
    sudo apt install zstd

   ./ZED_SDK_Tegra_xxxxxxxxxxxxxxxxxxxx.run

   sudo dpkg -i stereolabs-zedx_X.X.X-YYYYYYYY-L4TZZ.Z_arm64.deb
   
   sudo systemctl restart zed_x_daemon
   ```

---
## pytorch install

### requirement packages
```
    sudo apt-get -y install \
     autoconf bc build-essential g++-8 gcc-8 clang-8 lld-8 gettext-base gfortran-8 iputils-ping libbz2-dev libc++-dev libcgal-dev libffi-dev libfreetype6-dev libhdf5-dev libjpeg-dev liblzma-dev libncurses5-dev libncursesw5-dev libpng-dev libreadline-dev libssl-dev libsqlite3-dev libxml2-dev libxslt-dev locales moreutils openssl python-openssl rsync scons python3-pip libopenblas-dev
```

### pytorch install
* インストールのバージョンを指定

    ```
    export TORCH_INSTALL=https://developer.download.nvidia.com/compute/redist/jp/v502/pytorch/torch-1.13.0a0+d0d6b1f2.nv22.10-cp38-cp38-linux_aarch64.whl
    export "LD_LIBRARY_PATH=/usr/lib/llvm-8/lib:$LD_LIBRARY_PATH"
    ```

* インストール
    ```
    python3 -m pip install --upgrade protobuf
    python3 -m pip install --no-cache $TORCH_INSTALL
    ```

### torchvision
install torchvision v0.13.0
https://github.com/dusty-nv/jetson-containers/blob/L4T-R35.1.0/Dockerfile.pytorch#L62-L84
```
git clone --branch release/0.15 https://github.com/pytorch/vision torchvision
cd torchvision
export BUILD_VERSION=0.13.0
python3 setup.py install --user
```

# 参考
- Jetson Nano (orinと同じarm64, L4T環境)でgpu付きdockerを使っている人  
https://www.glennklockwood.com/embedded/nvidia-jetson-nano.html  
- Getting Started with Jetson AGX Orin Developer Kit（jetpackの導入まで）  
https://developer.nvidia.com/embedded/learn/get-started-jetson-agx-orin-devkit  

- [NVIDIA公式から事前にビルドされたpip wheelファイルが配布](https://developer.download.nvidia.com/compute/redist/jp/)

- orin nvidia version
    - https://forums.developer.nvidia.com/t/pytorch-for-jetson/72048
    - https://catalog.ngc.nvidia.com/orgs/nvidia/containers/l4t-pytorch
