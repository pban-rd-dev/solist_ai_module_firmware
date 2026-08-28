# solist_ai_module_firmware

株式会社ピーバンドットコムが提供する [Solist-AI™ × gene｜ノーコード組み込みAI開発キット](https://www.p-ban.com/services/gene/solist-ai.html) の Solist-AI モジュール（ROHM/LAPIS ML63Q2537）用 firmware。

firmware は **バイナリイメージ**で配布する。ソースコードは非公開。

## 入手

[Releases](https://github.com/pban-rd-dev/solist_ai_module_firmware/releases) から `.bin` をダウンロードする。

## 書き込み

モジュールには IAP（In-Application Programming）firmware が書き込まれており、UART 経由で firmware を差し替えられる。デバッグプローブは不要。

1. モジュールを IAP モードで起動する
2. XMODEM-CRC 対応のシリアルツール（Tera Term、`sx` など）でバイナリを送信する

手順の詳細は IAP firmware 側のガイドを参照:

- [solist_ai_iap_firmware](https://github.com/pban-rd-dev/solist_ai_iap_firmware)
- [開発キットユーザーガイド](https://github.com/pban-rd-dev/solist_ai_iap_firmware/blob/main/docs/iap_reference.md)

## イメージの仕様

| 項目 | 値 |
| --- | --- |
| ファイル形式 | Raw バイナリ（`.bin`） |
| ベースアドレス | `0x10000000` |
| 書き込み先 | ユーザファームウェア領域 `0x10000000`–`0x1003BFFF` |

`0x1003C000` 以降は IAP firmware の領域で、この範囲への書き込みは IAP 側が拒否する。

## ライセンス

本リポジトリの内容は Solist-AI™ × gene｜ノーコード組み込みAI開発キット の購入者による、同キットの Solist-AI モジュール上での使用に限り許可する。詳細は [`LICENSE.ja`](LICENSE.ja)（日本語 / 正本）または [`LICENSE`](LICENSE)（English）を参照。

バイナリイメージに組み込まれている第三者コンポーネントは [`NOTICE`](NOTICE) を参照。

Copyright © 株式会社ピーバンドットコム. All rights reserved.
