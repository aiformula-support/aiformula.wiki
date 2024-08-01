# JETSON AGX ORIN セットアップ  

## Ubuntuのインストール
1. ubuntuの案内に従い，インストール


# ホスト側設定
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

# 参考
- Jetson Nano (orinと同じarm64, L4T環境)でgpu付きdockerを使っている人  
https://www.glennklockwood.com/embedded/nvidia-jetson-nano.html  
- DockerでGPU対応なコンテナ環境を整備する  
https://qiita.com/ttsubo/items/c97173e1f04db3cbaeda#%EF%B8%8E-nvidia-container-runtime%E7%92%B0%E5%A2%83%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97  
- Getting Started with Jetson AGX Orin Developer Kit（jetpackの導入まで）  
https://developer.nvidia.com/embedded/learn/get-started-jetson-agx-orin-devkit  
