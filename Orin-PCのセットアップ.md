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

### GPU監視コマンドについて 
Orinでは`nvidia-smi`コマンドは実行できない（https://developer.nvidia.com/embedded/learn/jetson-agx-orin-devkit-user-guide/howto.html）
らしい。NVIDIA公式は
```
sudo tegrastats
```
による監視を推奨しているが、いかんせん見づらいので、以下でjtopコマンドを導入する。  
```
sudo -H pip install jetson-stats
```
（`pip`が入っていない場合は`sudo apt install python-pip`でインストール）

## Dockerの設定
### NVIDIA Container Toolkit と NVIDIA Docker2のインストール  
ここまででdockerはインストールされているはず。
```
docker -v
```
でバージョンを確認。しかし、このままではコンテナ上でGPUをうまく使えないので、NVIDIA Container Toolkit と NVIDIA Docker2をインストールする。  
NVIDIA Container Toolkit  
```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
      && curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
      && curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
            sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
            sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```
NVIDIA docker2
```
sudo apt-get update  
sudo apt-get install -y nvidia-docker2  
sudo systemctl restart docker  
```
### sudoをつけずにdockerを実行する設定
```
sudo gpasswd -a $(whoami) docker  
sudo chgrp docker /var/run/docker.sock  
sudo service docker restart  
```
設定の反映にはシステムのrebootが必要な場合がある。

### イメージ、コンテナの保存先をSSDに変更  
イメージやコンテナのファイルサイズは非常に大きいため、ディスク容量を圧迫しないように注意する必要がある。そこで、ここではSSDにイメージとコンテナのデータを保存するように設定を変更する。
1. docker を停止させる。  
```
sudo service docker stop
```
2. SSDの中に .docker フォルダを作成する。  
```
mkdir .docker
```
3. `/etc/docker/daemon.json`にデータの保存先パスを記載して保存する。（data-rootの部分）
```
{
    "data-root": "/path/to/your/SSD/.docker",
    "runtimes": {
        "nvidia": {
            "path": "/usr/bin/nvidia-container-runtime",
            "runtimeArgs": []
        }
    }
}
```

4. Dockerを再起動する。
```
sudo service docker start
```
5. システム再起動後にssdをmountしてからDockerを起動するようにsystemd設定を変更する。   
```
sudo systemctl list-units --type=mount
```
を実行してSSDのunit名を取得する。  
6. ”docker.service”　のAfterに取得したunit名を追記する。（docker.serviceの場所；環境によるが、`/usr/lib/systemd/system/docker.service`にある。）  
```
[Unit]
After=network-online.target firewalld.service containerd.service YOUR_UNIT_NAME.mount
```
### GPUに対応したイメージをpull、コンテナの実行。
JetsonOrinに対応したイメージはngcというnvidia公式サイトから探すのがおすすめ。（https://catalog.ngc.nvidia.com/ ）  
例えばjetpack入りのイメージはこちら。
```
docker pull nvcr.io/nvidia/l4t-jetpack:r35.1.0
```
docker runコマンドでコンテナを実行。この時、
```
--runtime nvidia  
--privileged
```
オプションをつけて実行するのがポイント。  
e.g.)
```
docker run -it --rm --net=host --runtime nvidia --privileged -e DISPLAY=$DISPLAY -v /tmp/.X11-unix/:/tmp/.X11-unix nvcr.io/nvidia/l4t-jetpack:r35.1.0
```

# コンテナ内設定  
適切なイメージをベースにした環境であれば、基本的にコンテナ内でGPU関連の設定は不要である。ただし、一般ユーザーを追加してGPUを追加しようとする場合は、エラーが出る場合があるので、以下のように対処する。  
## 一般ユーザーでCUDAの起動ができない問題
rootではgpuが使えていたのに、一般ユーザーを作成してGPUを使おうとすると。
```
NvRmMemInitNvmap failed with Permission denied
```
のエラーが出ることがある。これは
```
sudo usermod -aG video nvidia  
sudo usermod -aG i2c nvidia
```
によってユーザーをvideoグループとi2cグループに追加することで解決。  
（参照：https://forums.developer.nvidia.com/t/nvrmmeminitnvmap-failed-with-permission-denied/229505）

# 参考
- Jetson Nano (orinと同じarm64, L4T環境)でgpu付きdockerを使っている人  
https://www.glennklockwood.com/embedded/nvidia-jetson-nano.html  
- DockerでGPU対応なコンテナ環境を整備する  
https://qiita.com/ttsubo/items/c97173e1f04db3cbaeda#%EF%B8%8E-nvidia-container-runtime%E7%92%B0%E5%A2%83%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97  
- Getting Started with Jetson AGX Orin Developer Kit（jetpackの導入まで）  
https://developer.nvidia.com/embedded/learn/get-started-jetson-agx-orin-devkit  
