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


### ネットワーク

* sudo nmtui
 * 静的IPを付ける。VirtualBoxの環境設定 > network > ... のゲートウェイと同じネットワークで適当な値を設定する
* sudo systemctl restart NetworkManager
* ip a

### SELinux

* sudo vi /etc/sysconfig/selinux

```
SELINUX=disabled
```

### インストール

* sudo yum install -y openssh git zsh

