# IO_ISOBMFF でできること

IO_ISOBMFF は、HEIF や AVIF のファイル構造を調べたり、メタデータを編集したりするための PHP ライブラリです。これらの形式は、ISO Base Media File Format（ISOBMFF、ISO/IEC 14496-12）をもとにしています。

ISOBMFF のファイルは「ボックス（box）」と呼ばれる単位に分かれています。たとえば、HEIF や AVIF で使われる `ispe` には画像の幅と高さが、`colr` には色に関する情報が入ります。IO_ISOBMFF ではボックスの階層を表示して、目的の画像にどの情報が結び付いているかを確認できます。

## IO_HEIF・IO_AVIF との関係

IO_HEIF と IO_AVIF はどちらも IO_ISOBMFF の派生クラスです。HEIC と AVIF は画像の圧縮方式こそ異なりますが、ファイルの構造は共通しています。どちらも親クラスの `parse()` でボックスを読み込み、`build()` でボックスをバイナリに組み直します。

- **[IO_HEIF](https://github.com/yoya/IO_HEIF)** では、ボックスの読み書きに加えて HEVC ビットストリームを扱えます。`fromHEVC()` は HEVC の符号列から HEIC のボックスを組み立てます。`toHEVC()` は読み込み済みの HEIC から指定した画像の符号列を取り出し、HEVC の開始コードを付けて出力します。[IO_HEIF の Wiki](https://github.com/yoya/IO_HEIF/wiki)
- **[IO_AVIF](https://github.com/yoya/IO_AVIF)** では、画像の寸法を `ispe` から、AV1 のプロファイルを `av1C` から読み取れます。これらのボックスを解析するコードは IO_ISOBMFF にあります。[IO_AVIF の Wiki](https://github.com/yoya/IO_AVIF/wiki)

## インストール

```
% composer require yoya/io_isobmff
```

PHP 5.4 以降が必要です。Composer は、バイナリの読み書きに使う IO_Bit（`~3.0 || ^4.0`）と、ICC プロファイルの表示に使う IO_ICC（`^1.1.3 || ^2.0`）もインストールします。

Composer を使わない場合は、次のように各リポジトリを clone し、PHP の `include_path` に指定します。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_ICC.git
% git clone https://github.com/yoya/IO_ISOBMFF.git
% php -d include_path=.:IO_Bit:IO_ICC:IO_ISOBMFF IO_ISOBMFF/sample/isobmffdump.php -f input.avif
```

## ファイルの調査と編集

- **ボックス構造を調べる** — ボックスの種類をツリー表示できます。バイト列を確認したいときは、16 進ダンプも表示できます。64 ビットでサイズを指定するボックス（`largesize`）や、サイズ欄が 0 のボックスにも対応しています。
- **画像ごとの情報を調べる** — HEIF や AVIF では、個々の画像やメタデータをアイテム（item）として管理します。アイテムごとに、主画像・サムネイルなどの役割、データの位置、先頭のバイト列、関連付けられたプロパティを確認できます。
- **編集して書き出す** — ボックスの削除、フィールド値の変更、ICC プロファイルの追加ができます。編集で画像データを格納した `mdat` の位置が変わると、書き出し時に、そのデータを指す `iloc` のオフセットを更新します。

| 調べたい情報 | 対応するボックス |
|---|---|
| ファイルのブランド、ハンドラ、ムービーとトラックのヘッダ | `ftyp`、`hdlr`、`mvhd`、`tkhd` |
| 主画像、アイテムの種類と位置、アイテム間の参照 | `pitm`、`iinf`、`infe`、`iloc`、`iref`（`thmb`、`cdsc`、`dimg`、`auxl`） |
| アイテムとプロパティの対応、画像の寸法・色・符号化情報など | `ipma`、`ispe`、`pasp`、`colr`、`pixi`、`clap`、`irot`、`auxC`、`hvcC`、`av1C` |
| データの参照先 | `dref`、`url ` |

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_ISOBMFF/wiki/Design) | クラスとプロパティ、box の配列のキー、parse / build の流れ、iloc と mdat の対応、派生クラス、既知の制限 |
| [使い方](https://github.com/yoya/IO_ISOBMFF/wiki/Usage) | ファイルの読み込み、ボックスの検索、アイテムの抽出、編集後の書き出しをコード例で説明 |
| [機能](https://github.com/yoya/IO_ISOBMFF/wiki/API) | 公開メソッドとプロパティの一覧 |
| [サンプル一覧](https://github.com/yoya/IO_ISOBMFF/wiki/Samples) | `sample/` のスクリプトの使い方と出力例 |
| [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) | ISOBMFF の構造の解説 (入門から実務まで。box の type の全一覧、特別な値、実装による違い、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_ICC](https://github.com/yoya/IO_ICC/wiki) | colr の ICC プロファイルを読む (依存) |
| [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki) | HEIC のボックスを読み書きし、HEVC ビットストリームの格納・抽出も行う |
| [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki) | AVIF のボックス構造を読み書きするクラス |
| [IO_F4V](https://github.com/yoya/IO_F4V/wiki) | F4V のボックス構造を調べるための派生クラス |
| [IO_HEVC](https://github.com/yoya/IO_HEVC/wiki) | HEVC の NAL ユニットとパラメータセットの解説 |
| [IO_AV1](https://github.com/yoya/IO_AV1/wiki) | AV1 の OBU とシーケンスヘッダの解説 |
| [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki) | JP2 も同じ形の box (大きさ + 種類) でできている |

ほかの動画の形式: [IO_FLV](https://github.com/yoya/IO_FLV/wiki), [IO_VP6](https://github.com/yoya/IO_VP6/wiki), [IO_Matroska](https://github.com/yoya/IO_Matroska/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php tests/run.php
```

依存ライブラリは、Composer で作成した `vendor/` または PHP の `include_path` から読み込みます（例： `php -d include_path=.:../IO_Bit:../IO_ICC tests/run.php`）。
失敗すると終了コード 1 を返します。異常系のテストでは、テストが成功していても標準エラー出力に `ERROR ...` が表示される場合があります。

ライセンスは MIT です。
