Bellcore-nodeを用いたinsightエクスプローラの構築方法について。

1.npm/nodeのインストール(node v4とv6での動作を確認済み、多分v4以降であれば動く)

```
git clone https://github.com/creationix/nvm.git ~/.nvm
. ~/.nvm/nvm.sh
nvm install v6
```


2.Bellcore-nodeのインストール

Bellcore-node関連のライブラリは全てnpmパッケージ化済み。`-g`オプションは忘れずに。
```
npm install -g bellcore-node
```


3.ワーキングディレクトリ(`mynode`)の作成

別に`mynode`以外の名前でも良い。
```
bellcore-node create mynode
cd mynode
```


4.insight-api/uiのインストール
```
bellcore-node install insight-api-bellcoin
bellcore-node install insight-ui-bellcoin
```


5.起動/Bellcore-nodeの同期
```
bellcore-node start
```

5は`nohup`等使ってバックグラウンド化してもいいけど、いずれログが半端なくディスク容量を食っていくのでオススメしない。

何かいい方法があればそれを用いた方がいい。

もしくは`docker`を使うか。

`docker`に関してはおそらく[これ](https://github.com/vips-wallet/docker-vipstarcoin-explorer)を参考に改変すれば使えるはず。主は`docker`には疎いのでそこらへんは各個人で。

軽く見た感じ、このdocker使うとapiのprefixが`insight-api-bellcoin`から`api`に変わってるみたいなので、リバースプロキシ使用の際はご注意を。


6.起動の確認

何も指定しない場合、insight-uiは`localhost:3001/insight`に公開され、apiは`localhost:3001/insight-api-bellcoin`に公開されるのでアクセスしてちゃんと使えるか確認。


7.リバースプロキシとSSL対応

これに関しては各自で調べてください。

[ここ](https://yoshuki43.github.io/blog/2018/04/02/k-nomp-nginx-https/)がわかりやすい。

ちなみに主は設定ファイルは以下のようにした。
```
server {
    listen 80;
    server_name your.domain.com;
    location / {
        proxy_pass http://localhost:3001/insight;
        proxy_redirect off;

    location /api {
        proxy_pass http://localhost:3001/insight-api-bellcoin;
        proxy_redirect off;
    }
}
```
