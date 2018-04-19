DNS
===
macOS ServerのDNSサービス(bind)をknot DNSで置き換える話。

Homebrew

コマンド一撃でセットアップしてくれる。

knotのインストール
コンテンツサーバであるknotとキャッシュサーバの knot-resolverをインストールする。

`$ brew install knot knot-resolver`

Knot DNS
コンテンツサーバの設定。

ログファイルの場所を `/var/log/knot` の下に。

｀sudo mkdir -m 755 /var/log/knot`

master側のconf:
```
server:
  rundir: "/usr/local/var/knot"
  listen: [ "0.0.0.0@15353", "::@15353" ]

log:
  - target: "/var/log/knot/content.log"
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

master側のknot DNSをスタートさせる。
`sudo brew services start knot`



Slave側：
```
server:
  rundir: "/usr/local/var/knot"
  listen: [ "0.0.0.0@15353", "::@15353" ]

log:
  - target: "/var/log/knot/content.log"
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
