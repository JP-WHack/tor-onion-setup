# tor-onion-setup

> ワンコマンドで .onion を立ち上げる、Tor Hidden Service セットアップ。

`Bash`&nbsp;&nbsp;`Tor`&nbsp;&nbsp;`MIT`

───────────────

## Overview

Debian ベースのシステム上で Tor Hidden Service（.onion サイト）を自動展開するスクリプト。Tor と Nginx の設定をまとめて行い、匿名 Web サービスを素早く立ち上げる。プライバシー技術を学ぶための教育・研究用途を想定している。

## Features

- 完全自動のセットアップ
- .onion アドレスの自動生成
- Nginx の事前設定
- Tor v3 対応
- 冪等な実行（安全に再実行できる）

## Requirements

- Debian 11 / 12（Raspberry Pi OS 対応）
- root または sudo 権限
- インターネット接続

## Usage

```bash
sudo bash onion.sh
```

完了すると固有の .onion アドレスが表示される。Tor Browser からアクセスできる。

## Notice

自分が所有するシステムと、明示的に許可された環境でのみ使用すること。匿名化の機能は法的責任を免除するものではない。適用される法律・規制の遵守は利用者の責任となる。

## License

MIT License — 誰でも自由に利用・改変・再配布できる。詳細は [LICENSE](LICENSE) を参照。

───────────────

<sub>MIT License · JP-WHack</sub>
