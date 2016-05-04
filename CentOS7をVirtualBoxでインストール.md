VirtualBox
----

* ファイル > 環境設定 > ネットワーク > ホストオンリーネットワークでDHCPサーバを無効化
* イメージ作成 > 設定 > ネットワーク > アダプター2を有効化してホストオンリーアダプターを設定

ダウンロード～インストール
----

イメージを検索するか、http://ftp.jaist.ac.jp/pub/Linux/CentOS/7/isos/x86_64/ から選択

### インストール

* インストール処理中にユーザーを作れるので作っておく
 * 管理者にするとwheelグループがつくので、初めからこのアカウントで作業できる。


設定
----

### sudoers

開発環境なのでパスワードなしでsudoできるようにする

* sudo visudo
 * wheelをNOPASSWDにする

### SELinux

* sudo vi /etc/sysconfig/selinux

```
SELINUX=disabled
```

### yum upgrade

```
sudo yum upgrade
```

### ネットワーク

* ip rでこんな感じを目標にする。

```
default via 10.0.2.2 dev enp0s3  proto static  metric 100
10.0.2.0/24 dev enp0s3  proto kernel  scope link  src 10.0.2.15  metric 100
192.168.56.0/24 dev enp0s8  proto kernel  scope link  src 192.168.56.109  metric 100
```

* sudo nmtui
 * このネットワークはデフォルトのルートには使用しない
 * 静的IPを付ける。VirtualBoxの環境設定 > network > ... のゲートウェイと同じネットワークで適当な値を設定する
 * 他のゲストと同じアドレスを付けると不安定になるので避ける(他のゲストの様子を見るために起動すると、落としてもつながらなくなるなど) → 勘違いかもしれない。
 * ex. 192.168.56.109/24 (ここでネットワークマスクも指定する)
 * DNSは8.8.8.8と8.8.4.4
* sudo systemctl restart NetworkManager
* sudo systemctl restart network
* ip a
* curl http://google.com

### インストール

```
sudo yum install -y openssh git zsh
```

### sshd

* sudo vi /etc/ssh/sshd_config
 * たぶん逆引きできず接続が遅い

```
UseDNS=no
```

* sudo vi /etc/hosts
 * hostsに書いてhostname -iで引けるようにする

```
{ip} {host}
```

このあたりで一度再起動して、ホストマシンからのsshとゲストマシンから外部への接続を確認する。

### dotfiles

* 取得

```sh
git clone git@github.com:tshirai/dotfiles.git
# または
https://github.com/tshirai/dotfiles.git
```

* いろいろインストール
 * pythonのバージョンを指定するならbin/install_python.shを修正

```
bin/yum_install.sh
bin/install_config.py -a
bin/install_python.sh
bin/install_cask.sh
```

* 時間がかかる
 * rubyのバージョンを指定するならbin/install_ruby.shを修正

```
bin/install_npm.sh
bin/install_rbenv.sh
```
