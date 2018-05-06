VPNサービスの移行と通常のmacOSでVPNサービスを提供する話。

# はじめに
macOS serverのVPNサービスをServer.appに依存しないように設定を移行したり、Server.appでVPNサービスを使っていなかった、あるいは通常のmacOSで、OSに含まれている vpnd でVPNサービスを提供するための手順を説明します。
固定的なGlobal IP addressの入手やホスト名とそのアドレスからプライベートアドレスをもつVPNサーバへの接続方法についてはここでは説明していません。 `UDP/500` と `UDP/4500` を引き込んでください。
`launchctl` や `plist` ファイルを直接編集しても同様なことは実現できますが、 `vpndc` コマンドで簡易に色々できるようにしています。

# インストール
まずは [Services_on_macOS](https://github.com/taniguti/Services_on_macOS)リポジトリをクローンし、コマンドサーチパスのあるディレクトリ、ここでは `/usr/local/sbin` に `vpndc` へのシンボリックリンクを張ります。

`vpndc` コマンドで設定の変更、サービスの開始や停止を行います。
```
cd /usr/local/share
git clone https://github.com/taniguti/Services_on_macOS.git
sudo ln -s /usr/local/share/Services_on_macOS/vpn/vpndc /usr/local/sbin
```

# vpndc の機能
引数に `help` を渡すと以下のようなオンラインヘルプを表示します。
```
$ vpndc help
Configuration:
    vpndc [show-config|show] : Show current vpn configuration.
    vpndc [presharedkey|psk] : Configure preshared key.
    vpndc [client-address-range|car] : Configure IP address range for VPN clients
    vpndc [hostname] : Configure access hostname

Control:
    vpndc start : Start VPN service
    vpndc stop : Stop VPN service
    vpndc [status|fullstatus] : Show status of VPN service.
    vpndc restart : Restart VPN service
    vpndc reload : Reload configuration

Setup/Migrate/Deploy:
    vpndc migrate : Migrate VPN service from macOS Server to macOS. vpndc helps your VPN Service instaed of serveradmin.
    vpndc init : Setup VPN service for macOS initially.
    vpndc profile : Export configuration profile for VPN Service
```
`vpndc` は様々なサブコマンドを持っています。それらのサブコマンドの使い方は、サブコマンドに `help` を渡すとオンラインヘルプを表示します。
```
$ vpndc migrate help

Usage::
    migrate -i [-f] : Initial setup. for Standard macOS. '-f' will make reset and then initial setup.
    migrate -m [-f] : Migrate from macOS Server's VPN service. '-f' will as same as '-i -f'.
    migrate -h : Show this message.
```

# macOS ServerのVPNサービスを移行する

[macOS server Service Migration Guide](https://developer.apple.com/support/macos-server/macOS-Server-Service-Migration-Guide.pdf) のVPNのセクションの内容を実行します。このドキュメントに書かれている内容を実行します。すでに手動で移行されている場合は実行できません。

```
$ sudo vpndc migrate
Found /Library/Preferences/SystemConfiguration/com.apple.RemoteAccessServers.plist.
Execute migration.
Starting VPN Service. Wait 10 seconds. . . . . . . . . .
Good! Your VPN service is now running.
$
```

# macOS でVPNサービスを設定する。
一度もVPNサービスを構成していない macOS Serverや、通常のmacOSを使って VPNサービスを構築する場合は、以下のコマンドで設定できます。

```
$ sudo vpndc init
Not found /Library/Preferences/SystemConfiguration/com.apple.RemoteAccessServers.plist.
Execute initial setup.

New configuration parameters are required.
- VPN hostname.
- Starting IP address for VPN client
-  and number of addresses for it.

Enter VPN Hostname: vpn.mydomain.net
Enter start at IP address: 192.168.1.10
Enter number of address: 32
Starting VPN Service. Wait 10 seconds. . . . . . . . . .
Good! Your VPN service is now running.
$
```

# VPNサービスを利用できるユーザ
- Open Directory のユーザアカウント
- VPNサーバローカルのユーザアカウント

## ローカルユーザアカウントのパスワード保存形式についての注意事項
サーバユーザのパスワードは Windowsファイル共有と互換性のある方式で保存されている必要があります。下図の例では `Local Administrator` はVPNサービスを利用できません（認証エラーになります）。
![パスワードの保存方法の変更](images/password_store_type_ja.png)

# VPNサーバの設定値を確認する
事前共有化鍵以外は `show-config` サブコマンドを使って確認できます。
```
$ sudo vpndc show-config

VPN service hostname: vpn.mydomain.net
IP addresses for VPN Clients:
 From: 192.168.1.10
 to:   192.168.1.41
DNS for VPN client:
 nameserver 172.31.254.253
 search vmnet.local
 search vmnet3.local
Preshared Key: << Type 'sudo vpndc presharedkey -s' >>
```
事前共有鍵は `presharedkey` サブコマンドで得られます。
```
$ sudo vpndc presharedkey -s
```

# VPN サービスをスタートさせる
コンピュータが再起動した場合自動的にサービスはスタートします。
```
$ sudo vpndc Start
```

# VPN サービスを停止する
サービスを停止させた場合、コンピュータを再起動させた後も停止したままです。
```
$ sudo vpndc Stop
```

# VPNサービスを再起動する
VPNサービスを停止させて、再スタートさせます。プロセスが変わります。
```
$ sudo vpndc restart
```

# VPNサービスの設定を再読み込み
VPNプロセスは変わりません。
```
$ sudo vpndc reload
```

# VPNサービスの状態を確認
`status`で簡易に実行中であるか否かを返します。 `fullstatus` はプロセスの状態情報を全て表示させます。
```
$ sudo vpndc status
running
$
```

# macやiOSデバイスのためのVPN設定 mobileconfig
`Server.app` ではmacやiOSデバイスにVPNサービスを利用するための構成プロファイルを出力する機能がありました。`vpndc` も同様に構成プロファイルを出力できます。出力した構成プロファイルをVPNクライアントとなるmacやiOSデバイスにインストールします。
```
$ sudo vpndc profile -d ~/Desktop
Success!: /Users/ladmin/Desktop/VPN-vpn.mydomain.net.mobileconfig
$
```

# 事前共有鍵を変更する
事前共有鍵を任意の文字列で設定し直したり `-c` 、自動で生成させる `-C` ことができます。
```
$ sudo vpndc presharedkey -c my-strong-passcode
$ sudo vpndc presharedkey -s
my-strong-passcode
$ sudo vpndc presharedkey -C
$ sudo vpndc presharedkey -s
qmG4a41ZXvrxIHMMOVnqKGcHPd9saNqR
$
```
