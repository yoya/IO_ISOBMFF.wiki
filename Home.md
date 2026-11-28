# 紹介

IO_ISOBMFF は、ISOBMFF (ISO Base Media File Format, ISO/IEC 14496-12) のバイナリを解釈・編集する PHP ライブラリです。
主に HEIF (HEIC) と AVIF の画像を対象にしていて、box の木を読み、表示し、編集して書き出せます。
書き出すときは、mdat が動いた分だけ iloc のオフセットを書き直します。

ビット単位の読み書きに [IO_Bit](https://github.com/yoya/IO_Bit)、colr の ICC プロファイルの表示に [IO_ICC](https://github.com/yoya/IO_ICC) を使っています。
次のライブラリが `IO_ISOBMFF` を継承しています (関係は [設計](https://github.com/yoya/IO_ISOBMFF/wiki/Design) の「派生クラス」)。

- [IO_HEIF](https://github.com/yoya/IO_HEIF) ([Wiki](https://github.com/yoya/IO_HEIF/wiki)): HEVC との変換 (`fromHEVC()`, `toHEVC()`) を足したもの
- [IO_AVIF](https://github.com/yoya/IO_AVIF) ([Wiki](https://github.com/yoya/IO_AVIF/wiki)): 何も足さずに継承したもの

ライセンスは MIT です。

# 概要

## インストール

```
% composer require yoya/io_isobmff
```

PHP 5.4 以降と、IO_Bit (`~3.0 || ^4.0`)、IO_ICC (`^1.1.3 || ^2.0`) が必要です。
composer を使わないときは、それぞれを clone して include_path に並べます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_ICC.git
% git clone https://github.com/yoya/IO_ISOBMFF.git
% php -d include_path=.:IO_Bit:IO_ICC:IO_ISOBMFF IO_ISOBMFF/sample/isobmffdump.php -f input.avif
```

## できること

- box の木を読む。64 ビットの長さ (largesize) と、長さ 0 (親の終わりまで) の box も読める
- 中身を解釈する box: ftyp, hdlr, mvhd, tkhd, pitm, iloc, iinf, infe, iref (thmb, cdsc, dimg, auxl), ipma, ispe, pasp, hvcC, av1C, colr, pixi, clap, irot, auxC, dref, url
- box の木のダンプ (type だけ、16 進ダンプ付きも)
- property と item の一覧 (item ごとの役割、データの位置と先頭のバイト、結びついた property)
- box の削除、ICC プロファイルの追加、値を書き換えての書き出し
- 書き出しのとき、mdat の移動に合わせて iloc のオフセットを書き直す

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_ISOBMFF/wiki/Design) | クラスとプロパティ、box の配列のキー、parse / build の流れ、iloc と mdat の対応、派生クラス、既知の制限 |
| [利用方](https://github.com/yoya/IO_ISOBMFF/wiki/Usage) | 読む・探す・item のデータを取り出す・編集して書き出すコード例 |
| [機能](https://github.com/yoya/IO_ISOBMFF/wiki/API) | 公開メソッドとプロパティの一覧 |
| [サンプル一覧](https://github.com/yoya/IO_ISOBMFF/wiki/Samples) | `sample/` のスクリプトの使い方と出力例 |
| [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) | ISOBMFF の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_ICC](https://github.com/yoya/IO_ICC/wiki) | colr の ICC プロファイルを読む (依存) |
| [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki) | IO_ISOBMFF を継承する |
| [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki) | IO_ISOBMFF を継承する |
| [IO_F4V](https://github.com/yoya/IO_F4V/wiki) | IO_ISOBMFF を継承する |
| [IO_HEVC](https://github.com/yoya/IO_HEVC/wiki) | hvcC などに入る HEVC の形式 |
| [IO_AV1](https://github.com/yoya/IO_AV1/wiki) | av1C などに入る AV1 の形式 |
| [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki) | JP2 も同じ形の box (大きさ + 種類) でできている |

ほかの動画の形式: [IO_FLV](https://github.com/yoya/IO_FLV/wiki), [IO_VP6](https://github.com/yoya/IO_VP6/wiki), [IO_Matroska](https://github.com/yoya/IO_Matroska/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php tests/run.php
```

IO_Bit と IO_ICC は vendor/ (composer install) か include_path から読みます (例: `php -d include_path=.:../IO_Bit:../IO_ICC tests/run.php`)。
失敗すると終了コード 1 を返します。途中の `ERROR ...` の行は、異常な入力を確かめるテストが標準エラーに出すものです。
