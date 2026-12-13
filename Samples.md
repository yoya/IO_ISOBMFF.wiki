[[Home]] > [[サンプル一覧|Samples]]

# サンプル一覧

`sample/` にあるスクリプトです。composer で入れた場合は `vendor/yoya/io_isobmff/sample/` にあります。
ファイルを書き出すものは、結果を標準出力に書くのでリダイレクトして使います。
[IO_HEIF](https://github.com/yoya/IO_HEIF/wiki/Samples) の `heif*.php` と [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki/Samples) の `avif*.php` は、これのクラス名を替えたものです。

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `isobmffdump.php` | `-f <file> [-t] [-h] [-r] [-d]` | box の木のダンプ。`-t` type だけ、`-h` 16 進ダンプ付き、`-r` 食い違いを例外に、`-d` デバッグ。`-f -` で標準入力 |
| `isobmfftree.php` | `-f <file>` | property と item の一覧 (`tree()`)。`-f -` で標準入力 |
| `isobmffitems.php` | `-f <file> [-i <itemID>] [-t] [-h] [-r] [-d]` | item に関わる box (infe, pitm, iref の子) のダンプ。`-i` で item を指定、`-t` で一覧 |
| `isobmffprops.php` | `-f <file> [-i <index>] [-t] [-h] [-r] [-d]` | ipco の property のダンプ。`-i` で番号 (1 から) を指定、`-t` で番号つきの一覧 |
| `isobmffrebuild.php` | `-f <file>` | parse して、そのまま build する |
| `isobmffdelbox.php` | `-f <file> -t <type>[,<type>...] [-d]` | 指定した type の box を消して build する |
| `isobmffaddiccp.php` | `-f <file> -p <icc> [-d]` | ICC プロファイルを足して build する |

`-v` は受け付けますが効果はありません。parse で例外が起きると、メッセージとスタックトレースを標準出力に出して終了コード 1 で終わります。
以下の出力は、IO_AVIF の `avif-samples/bbb_4k.avif` を `input.avif` として使ったものです。

## isobmffdump.php

```
% php sample/isobmffdump.php -f input.avif
|
type:ftyp(offset:0 len:32):File Type and compatibility
  major:avif minor:0  alt:mif1, avif, miaf, MA1B
|
type:meta(offset:32 len:305):Information about items
  version:0 flags:0
|-  type:hdlr(offset:44 len:33):Handler reference
(omit)
|-  type:iloc(offset:147 len:44):Item Location
      version:0 flags:0  offsetSize:4 lengthSize:4 baseOffsetSize:0
      itemCount:2
        itemID:1 dataReferenceIndex:0 baseOffset:0
        extentCount:1
          extentOffset:409 extentLength:30980
(omit)
|-|-|-      type:av1C(offset:246 len:26):
              marker:1 version:1 seq_profile:0 seq_level_idx_0:13
              seq_tier_0:0 high_bitdepth:0 twelve_bit:0 monochrome:0
              chroma_subsampling_x:1 chroma_subsampling_y:1
              chroma_sample_position:0 initial_presentation_delay_present:0
              configOBUs: 0a 0c 00 00 00 6a ef bf e1 bd ff f9 80 40
(omit)
|
type:mdat(offset:401 len:31204):Media Data
  _mdatId:1279677625
  _offsetRelative:30988
  _itemID:2
```

mdat の `_mdatId` は乱数なので、実行のたびに変わります。

```
% php sample/isobmffdump.php -f input.avif -t
type:ftyp
type:meta version:0 flags:0
    type:hdlr version:0 flags:0
    type:pitm version:0 flags:0
    type:iinf version:0 flags:0
        type:infe version:2 flags:0
        type:infe version:2 flags:1
    type:iloc version:0 flags:0
    type:iprp
        type:ipco
            type:ispe version:0 flags:0
            type:colr
            type:av1C version:1
            type:pixi version:0 flags:0
        type:ipma version:0 flags:0
    type:iref version:0 flags:0
        type:cdsc
type:free
type:mdat
```

## isobmfftree.php

```
% php sample/isobmfftree.php -f input.avif
Props:
[1]: ispe width:3840 height:2160
[2]: colr subtype:nclx
[3]: av1C
[4]: pixi channels:8,8,8
Items:
[1]: pitm type:av01 ref:0 offset:409 length:30980
    (mdat:0x199,0x7904) 0A 0C 00 00 00 6A EF BF E1 BD FF F9 80 40 32 F2 ...
    [1?]ispe:3840,2160 [2?]colr:nclx [3]av1C [4?]pixi:8,8,8 
[2]: cdsc:1 type:Exif ref:0 offset:31389 length:216
    (mdat:0x7a9d,0xd8) 00 00 00 00 49 49 2A 00 08 00 00 00 02 00 98 82 ...
Warning:
```

- `Props:` は ipco の property の番号と中身、`Items:` は item ごとの役割 (`pitm` 主画像、`cdsc:1` は item 1 の説明、など)、種類、データの位置と先頭 16 バイト、結びついた property です。
- `[1?]` の `?` は essential でない property を表します。
- `Warning:` の下には、pitm が無いときに `pitm not found` が出ます。

## isobmffitems.php / isobmffprops.php

```
% php sample/isobmffitems.php -f input.avif -t
pitm  itemID:1
infe  type:av01  itemID:1
infe  type:Exif  itemID:2
cdsc  itemID:2
% php sample/isobmffitems.php -f input.avif -i 2
|
type:infe(offset:126 len:21):Item Information Entry
  version:2 flags:1  itemID:2 itemProtectionIndex:0
  itemType:Exif
  itemName: contentType: contentEncoding:
|
type:cdsc(offset:323 len:14):Content Description
  fromItemID:2
  itemCount:1
    itemID:1
% php sample/isobmffprops.php -f input.avif -t
ispe  index:1
colr  index:2  nclx
av1C  index:3
pixi  index:4
```

isobmffprops.php に `-i <番号>` を付けると、その番号の property だけを出します。無い番号なら `No property at index <番号>` を標準エラーに出し、終了コード 1 で終わります。

## isobmffrebuild.php / isobmffdelbox.php / isobmffaddiccp.php

```
% php sample/isobmffrebuild.php -f input.avif > output.avif
% cmp input.avif output.avif
% php sample/isobmffdelbox.php -f input.avif -t pixi > output.avif
% php sample/isobmfftree.php -f output.avif
Props:
[1]: ispe width:3840 height:2160
[2]: colr subtype:nclx
[3]: av1C
Items:
[1]: pitm type:av01 ref:0 offset:392 length:30980
    (mdat:0x188,0x7904) 0A 0C 00 00 00 6A EF BF E1 BD FF F9 80 40 32 F2 ...
    [1?]ispe:3840,2160 [2?]colr:nclx [3]av1C 
(omit)
```

ICC プロファイルは IO_ICC の `test/sRGB_IEC61966-2-1_black_scaled.icc` を使った例です。

```
% php sample/isobmffaddiccp.php -f input.avif -p sRGB_IEC61966-2-1_black_scaled.icc > output.avif
% php sample/isobmfftree.php -f output.avif
Props:
[1]: ispe width:3840 height:2160
[2]: colr subtype:nclx
[3]: av1C
[4]: pixi channels:8,8,8
[5]: colr subtype:prof prof:sRGB IEC61966-2-1 black scaled
Items:
[1]: pitm type:av01 ref:0 offset:3470 length:30980
    (mdat:0xd8e,0x7904) 0A 0C 00 00 00 6A EF BF E1 BD FF F9 80 40 32 F2 ...
    [1?]ispe:3840,2160 [2?]colr:nclx [3]av1C [4?]pixi:8,8,8 [5]colr:prof 
(omit)
```

`prof:` の後ろはプロファイルの desc です。IO_ICC の `test/` にある v4 のプロファイル (`sRGB_v4_ICC_preference.icc` など) では、desc が読めず空になります。
