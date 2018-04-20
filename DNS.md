macOS ServerのDNSサービス(bind)をknot DNSで置き換える話。

Homebrew

コマンド一撃でセットアップしてくれる。

knotのインストール
コンテンツサーバであるknotとキャッシュサーバの knot-resolverをインストールする。

`$ brew install knot knot-resolver`

Knot DNS
コンテンツサーバの設定。

master側のconf:
```
server:
  rundir: "/usr/local/var/knot"
  listen: [ "0.0.0.0@15353", "::@15353" ]

log:
  - target: "stderr"
    any: "info"

control:
  listen: "knot.sock"

template:
  - id: "default"
    storage: "/usr/local/var/knot"

remote:
  - id: slave
    address: 10.0.128.252@15353

acl:
  - id: slave_acl
    address: 10.0.128.252
    action: transfer

zone:
  - domain: pretendco.net
    file: pretendco.net
    notify: slave
    acl: slave_acl
  - domain: 128.0.10.in-addr.arpa
    file: 10.0.128.zone
    notify: slave
    acl: slave_acl
```

Slave側：
```
server:
  rundir: "/usr/local/var/knot"
  listen: [ "0.0.0.0@15353", "::@15353" ]

log:
  - target: "stderr"
    any: "info"

control:
  listen: "knot.sock"

template:
  - id: "default"
    storage: "/usr/local/var/knot"

remote:
  - id: master
    address: 10.0.128.251@15353

acl:
  - id: notify_from_master
    address: 10.0.128.251
    action: notify

zone:
  - domain: pretendco.net
    master: master
    acl: notify_from_master
  - domain: 128.0.10.in-addr.arpa
    master: master
    acl: notify_from_master
```

それぞれのサーバでknot DNSをスタートさせる。
```
sudo brew services start knot
```
plistファイルが `/Library/LaunchDaemons`の下にコピーされ、ロードされる。

masterサーバ側でzoneデータを書き込む。数が多いので以下のようなスクリプトファイルを用意して、`sudo`付きで実行する。
```
knotc zone-begin pretendco.net
knotc zone-set   pretendco.net @  7200 SOA xmini.pretendco.net. hostmaster.pretendco.net. 2018042001 86400 3600 604800 345600
knotc zone-set   pretendco.net @  10800  NS     xmini.pretendco.net.
knotc zone-set   pretendco.net @  10800  NS     brahma.pretendco.net.
knotc zone-set   pretendco.net @  10800  MX     10 xmini.pretendco.net.
knotc zone-set   pretendco.net gw.pretendco.net.                      10800  A  10.0.128.1
knotc zone-set   pretendco.net vrouter01.pretendco.net.       10800 A   10.0.128.221
knotc zone-set   pretendco.net vrouter02.pretendco.net.       10800 A   10.0.128.223
knotc zone-set   pretendco.net vrouter03.pretendco.net.       10800 A   10.0.128.248
(中略)
knotc zone-set   pretendco.net ntp.pretendco.net.    10800 CNAME       ntp.jst.mfeed.ad.jp.
knotc zone-commit pretendco.net
```
```
knotc zone-begin 128.0.10.in-addr.arpa
knotc zone-set 128.0.10.in-addr.arpa @ 7200 SOA xmini.pretendco.net. hostmaster.pretendco.net. 2018042001 86400 3600 604800 345600
knotc zone-set 128.0.10.in-addr.arpa @ 10800 IN NS      xmini.pretendco.net.
knotc zone-set 128.0.10.in-addr.arpa @ 10800 IN NS      brahma.pretendco.net.
knotc zone-set  128.0.10.in-addr.arpa 220.128.0.10.in-addr.arpa.              10800 PTR vmnet3-winvpn01.pretendco.net.
knotc zone-set  128.0.10.in-addr.arpa 221.128.0.10.in-addr.arpa.              10800 PTR vrouter01.pretendco.net.
(中略）
knotc zone-commit 128.0.10.in-addr.arpa
```

期待通りzoneデータが入っていることを確認する。
```
sudo knotc zone-read --
```
masterとslaveの双方で応答が得られることを確認する。
```
kdig @10.0.128.251:15353 vrouter03.pretendco.net
kdig @10.0.128.251:15353 -x 10.0.128.221
kdig @10.0.128.252:15353 vrouter03.pretendco.net
kdig @10.0.128.252:15353 -x 10.0.128.221
```
