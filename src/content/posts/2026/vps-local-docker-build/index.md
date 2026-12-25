---
title: "VPSのメモリが足りなくなったので、Dockerイメージは手元のMacでビルドすることにした"
slug: vps-local-docker-build
publishedAt: 2026-12-25T15:27:00+09:00
description: "メモリ2GBのVPSでbundle installを実行したら、利用可能なメモリが23MiBまで減った。手元のMacで本番用のDockerイメージをビルドし、SSHでVPSに転送したときのメモ。"
categories: [プログラミング]
tags: [Docker, VPS, Rails]
image: "/images/2026/vps-local-docker-build/ogp.webp"
imageAlt: "夜の部屋のノートパソコンから窓の外のサーバーへ青いキューブが飛んでいくドット絵"
draft: false
---

RailsアプリのGemを更新して、いつも通りVPSで `docker compose build` を実行した。25分近くたっても `bundle install` が終わらない。最後に表示されていたのはこの行だった。

```text
Installing prism 1.9.0 with native extensions
```

別のターミナルからSSHで接続するのも難しくなってきたので、Ctrl+Cでビルドを中断した。

## 利用可能なメモリが23MiBしかない

中断してすぐに `free -h` を実行した。出力から一部の列を抜き出すとこうなっていた。

```text
               total   used   free   available
Mem:           1.9Gi  1.8Gi   52Mi        23Mi
Swap:          2.0Gi  2.0Gi    0Ki
```

メモリ2GBのVPSでいくつかのアプリを動かしている。スワップも2GB用意していたが、こちらも使い切っていた。

`ps aux --sort=-%mem | head -15` で見ると、まだ `bundle install` と、C言語のコンパイラの `cc1` が4つ残っていた。最後の行に出ていたprismのほかに、jsonも同時にコンパイルしていた。

しばらくしてこの5つのプロセスが消えると、利用可能なメモリは643MiBまで戻った。アプリを動かす分には足りていても、同じマシンでGemをまとめてコンパイルするには余裕がなかったようだ。

## 手元のMacでビルドする

ビルドのときだけメモリが足りないのであれば、手元のMacでビルドして、できたイメージをVPSに送ればいい。試しに本番用のDockerfileをそのまま使ってみた。

MacはApple Siliconで、VPSで `uname -m` を実行すると `x86_64` と表示される。そこで、ビルド時に `--platform linux/amd64` を指定した。以下のイメージ名とSSHの接続先は例。

```bash
docker build --platform linux/amd64 \
  -f Dockerfile.production \
  -t app-web:local .
```

VPSで25分待っても終わらなかった `bundle install` の工程は、Macでは約63秒で終わった。

## SSHでVPSに送る

できたイメージは約1.35GB。Macで次のコマンドを実行して、圧縮しながらVPSに送った。

```bash
docker image save app-web:local | gzip -1 | \
  ssh user@vps 'docker image load'
```

`docker image load` はgzipで圧縮したデータをそのまま読めるので、VPS側で解凍するコマンドは要らなかった。

MacとVPSの両方で次のコマンドを実行して、イメージIDが一致することも確認した。

```bash
docker image inspect --format '{{.Id}}' app-web:local
```

今回の構成では、RailsのソースコードはVPSのディレクトリをコンテナにマウントしている。イメージを送ってもソースコードは更新されないので、MacとVPSで `Gemfile` と `Gemfile.lock` の内容が一致していることも確認した。

今回は稼働中のコンテナをそのままにして、別のタグでイメージを読み込むところまで試した。今後はGemを更新したらMacでビルドして、この方法でVPSに送ることにした。
