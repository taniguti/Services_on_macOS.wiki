macOS ServerのDNSサービス(bind)をKnot DNSで置き換える話。

# Homebrew
コマンド一撃でセットアップしてくれるので[説明](https://brew.sh/index_ja)省略。

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

# Knot DNSのインストール
コンテンツサーバである[knot](https://www.knot-dns.cz)とキャッシュサーバの [knot-resolver](https://www.knot-resolver.cz)をインストールする。

`brew install knot knot-resolver`

# Knot DNS
コンテンツサーバの設定。`/usr/local/etc/knot.conf`

**Master側：**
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

**Slave側：**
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
初回スタート時には、plistファイルが `/Library/LaunchDaemons`の下にコピーされロードされる。

## zoneデータの追加

masterサーバ側でzoneデータを書き込む。数が多いので以下のようなスクリプトファイルを用意して、`sudo`付きで実行する。

**正引き**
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
**逆引き**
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

# Knot resolver
キャッシュサーバを設定する。listen アドレスにはサーバのアドレスを追記する。上記で設定をおこなったコンテンツサーバにローカルドメインの問い合わせをフォワード設定する(policy行とdef行)。これをmasterとslaveそれぞれに設定する。

`/usr/local/etc/kresd/config`
```
net = { '127.0.0.1', '::1', '10.0.128.251' }
modules = {
        'policy',   -- Block queries to local zones/bad sites
        'hints',    -- Load /etc/hosts and allow custom root hints
        'stats',    -- Track internal statistics
        predict = { -- Prefetch expiring/frequent records
                window = 15, -- 15 minutes sampling window
                period = 6*(60/15) -- track last 6 hours
        },
        'daf',
}
modules.list()
reorder_RR (true)
policy.del(0)
policy.add(policy.suffix(policy.FORWARD('127.0.0.1@15353'), {todname('pretendco.net')}))
policy.add(policy.suffix(policy.FORWARD('127.0.0.1@15353'), {todname('128.0.10.in-addr.arpa')}))
daf.add 'qname ~ %w*.pretendco.net forward 127.0.0.1@15353'
daf.add 'qname ~ %w*.128.0.10.in-addr.arpa.zone forward 127.0.0.1@15353'
cache.size = 512 * MB
```
macOS ServerのDNSサービスを停止する。

`sudo serveradmin stop dns`

Knot resolverをスタートさせる。

`sudo brew services start knot-resolver`

## 動作確認
期待通りの結果が得られたらOK。
```
dig @<server_ip_address> www.apple.com
dig @<server_ip_address> www.pretendco.net
dig @<server_ip_address> -x 10.0.128.254
```
