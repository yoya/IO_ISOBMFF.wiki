[[Home]] > [[ISOBMFF 形式|Format]]

# ISOBMFF 形式

ISOBMFF (ISO Base Media File Format) のファイルがどう並んでいるかを、段階を追って説明します。
MP4、HEIF (HEIC)、AVIF、F4V はどれもこの形式の上に作られていて、このページはその共通の土台 (box の作りと、item・track の仕組み) を扱います。
画像に固有の部分は [HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format) と [AVIF 形式](https://github.com/yoya/IO_AVIF/wiki/Format)、動画のサンプルテーブルは [F4V 形式](https://github.com/yoya/IO_F4V/wiki/Format) にあります。
IO_ISOBMFF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | MP4 や HEIC を使ったことがある人 | ISOBMFF とは何か、box の入れ子、画像と動画の 2 つの形 |
| 2. 基礎 | バイナリを読んでみたい人 | box の見分け方、ビッグエンディアン、実際のバイト列、ダンプ |
| 3. 詳細 | パーサを書く・直す人 | box ヘッダ、FullBox、ftyp、meta の中の box (hdlr, pitm, iloc, iinf, infe, iref)、moov の中の box、box の type の全一覧、4 文字の名前の空間、特別な値とビットの配置 |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、版の違い、オフセットの落とし穴、安全、実装による違い、有名な脆弱性、道具、うんちく |

例に使う `tiny.avif` は、16x16 の PNG を avifenc (libavif 1.4.2) で AVIF にした 519 バイトのファイルです。
`tiny.mp4` は、ffmpeg で 16x16・1 フレームの H.264 を MP4 にした 1743 バイトのファイルです。

# レベル 1: 入門

## ISOBMFF とは

ISOBMFF は、ISO/IEC 14496-12 (MPEG-4 Part 12) で決められたファイル形式です。Apple の QuickTime (.mov) の形式をもとにしています。
それ自体は「入れ物」の決まりで、中に入れる映像や画像の符号化方式 (H.264、HEVC、AV1 など) は別の規格が決めます。

| ファイル | 中身 |
|---|---|
| `.mp4` `.m4a` (MPEG-4 Part 14) | 動画・音声。track で時間に沿ったデータを持つ |
| `.heic` `.heif` (HEIF) | 静止画。item で 1 枚ずつの画像を持つ。iPhone の写真 |
| `.avif` (AVIF) | 静止画。HEIF の仕組みで AV1 の画像を持つ |
| `.f4v` (Flash Video) | Adobe の Flash Player 向けの動画 |
| `.3gp` `.mj2` など | 携帯電話向けの動画、Motion JPEG 2000 |

## box の入れ子

ISOBMFF のファイルは、box (QuickTime では atom) という単位の並びです。
どの box も先頭に「長さ」と「種類 (4 文字の type)」を持ち、その後に中身が続きます。中身にさらに box を並べる box (コンテナ) もあるので、全体は木の形になります。

![ISOBMFF の box の入れ子 (画像と動画)](https://raw.githubusercontent.com/wiki/yoya/IO_ISOBMFF/images/isobmff-overview.svg)

ファイルの最上位には、ふつう次の box が並びます。

| box | 役割 |
|---|---|
| `ftyp` | ファイルの種類 (ブランド)。いちばん先頭に置く |
| `meta` | item (画像など、時間を持たないデータ) の目録。HEIF と AVIF はこれが中心 |
| `moov` | track (時間に沿ったデータ) の目録。MP4 と F4V はこれが中心 |
| `mdat` | 画像や映像の符号化されたデータそのもの |
| `free` `skip` | 空き領域。読む側は中身を無視する |

目録 (`meta` や `moov`) と中身 (`mdat`) が分かれていて、目録の中の数値が `mdat` の中の位置を指します。

# レベル 2: 基礎

## box は長さと type で見分ける

box の先頭 8 バイトは、4 バイトの長さと 4 バイトの type です。長さは box 全体 (この 8 バイトを含む) のバイト数なので、それを足していけば次の box に進めます。
type は `ftyp` `meta` `mdat` のような英数字 4 文字で、どの box かはこれで決まります。

## 数はビッグエンディアン

2 バイト以上の数は、上の桁のバイトが先に来ます (ビッグエンディアン)。たとえば `00 00 00 20` は 0x20 = 32 です。

## 実際のバイト列

`tiny.avif` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 0000 0020 6674 7970 6176 6966 0000 0000  ... ftypavif....
00000010: 6176 6966 6d69 6631 6d69 6166 4d41 3141  avifmif1miafMA1A
00000020: 0000 00eb 6d65 7461 0000 0000 0000 0021  ....meta.......!
00000030: 6864 6c72 0000 0000 0000 0000 7069 6374  hdlr........pict
```

- 0 バイト目の `00 00 00 20` (32) と `ftyp` が最初の box です。中身はブランド `avif`、版 0、互換ブランド `avif` `mif1` `miaf` `MA1A` です。
- 32 (0x20) バイト目から、長さ `00 00 00 eb` (235) の `meta` が始まります。meta は FullBox (レベル 3) なので、4 バイトの版とフラグ (`00 00 00 00`) の後に子の box が並びます。
- 44 (0x2c) バイト目からが、meta の最初の子 `hdlr` (33 バイト) です。

ファイルの最後は、267 バイト目からの 252 バイトの `mdat` です。

```
0000010b: 0000 00fc 6d64 6174 1200 0a08 380c ffda  ....mdat....8...
```

mdat のヘッダの後ろ (275 バイト目から) は AV1 のデータで、meta の中の iloc がこの位置 (275) と長さ (244) を持っています。

## IO_ISOBMFF で見る

`sample/isobmffdump.php` は、box の木をそのまま表示します ([[サンプル一覧|Samples]])。`-t` を付けると type だけを字下げして出します。

```
% php sample/isobmffdump.php -f tiny.avif -t
type:ftyp
type:meta version:0 flags:0
    type:hdlr version:0 flags:0
    type:pitm version:0 flags:0
    type:iloc version:0 flags:0
    type:iinf version:0 flags:0
        type:infe version:2 flags:0
    type:iprp
        type:ipco
            type:ispe version:0 flags:0
            type:pixi version:0 flags:0
            type:av1C version:1
            type:colr
        type:ipma version:0 flags:0
type:mdat
```

動画の `tiny.mp4` では、meta の代わりに moov があり、その下に track (`trak`) が並びます。

```
% php sample/isobmffdump.php -f tiny.mp4 -t
type:ftyp
type:free
type:mdat
type:moov
    type:mvhd version:0 flags:0
    type:trak
        type:tkhd version:0 flags:3
        type:edts
        type:mdia
            type:mdhd
            type:hdlr version:0 flags:0
            type:minf
    type:udta
```

`-t` を付けないと、位置と長さ、解釈した値も出します。

```
% php sample/isobmffdump.php -f tiny.avif
|
type:ftyp(offset:0 len:32):File Type and compatibility
  major:avif minor:0  alt:avif, mif1, miaf, MA1A
|
type:meta(offset:32 len:235):Information about items
  version:0 flags:0
|-  type:hdlr(offset:44 len:33):Handler reference
(略)
|-  type:iloc(offset:91 len:30):Item Location
      version:0 flags:0  offsetSize:4 lengthSize:4 baseOffsetSize:0
      itemCount:1
        itemID:1 dataReferenceIndex:0 baseOffset:0
        extentCount:1
          extentOffset:275 extentLength:244
(略)
|
type:mdat(offset:267 len:252):Media Data
  _mdatId:1813220681
  _offsetRelative:8
  _itemID:1
```

mdat の `_mdatId` などは IO_ISOBMFF が付けた印で、ファイルの中身ではありません ([[設計|Design]] の「iloc と mdat」)。

# レベル 3: 詳細

## box のヘッダ

![box のヘッダと FullBox のバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_ISOBMFF/images/isobmff-box-header.svg)

| 位置 | 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|---|
| 0 | 4 | size: box 全体の長さ。1 なら下の largesize を使う。0 なら最後まで | `_length` (実際の長さ) |
| 4 | 4 | type: 4 文字の種類 | `type` |
| 8 | 8 | largesize: size が 1 のときだけある 64 ビットの長さ | `_largesize` (`true`) |
| 8 か 16 | 16 | usertype: type が `uuid` のときだけある 16 バイトの UUID | (読まない) |

- size が 0 の box は、ファイルの終わりまで続きます (仕様では最後の box、主に mdat で使う)。IO_ISOBMFF は親の box の終わりまでとして読み、`_sizeZero` を `true` にします。
- 中身はヘッダの直後から、box の終わりまでです。
- IO_ISOBMFF は、box の先頭の位置を `_offset` に入れます。

## FullBox

多くの box は、ヘッダの直後に 1 バイトの version と 3 バイトの flags を持ちます (FullBox)。version で中の欄の幅や有無が変わり、flags は box ごとにビットの意味が決まっています。
IO_ISOBMFF は `version` と `flags` のキーに入れます。FullBox かどうかは type ごとに決まっていて、ヘッダからは分かりません。

| FullBox の例 | そうでない例 |
|---|---|
| meta, hdlr, pitm, iloc, iinf, infe, iref, mvhd, tkhd, mdhd, stsd, stco | ftyp, moov, trak, mdia, minf, stbl, mdat, free, iprp, ipco |

## ftyp (File Type)

| 位置 | 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|---|
| 8 | 4 | major_brand: 主なブランド | `major` |
| 12 | 4 | minor_version: ブランドの版 (参考情報) | `minor` |
| 16 | 4×n | compatible_brands: 互換ブランドの列 (box の終わりまで) | `alt` (配列) |

ブランドは「このファイルはこの決まりに従っている」という印です。読む側は、互換ブランドに自分の分かるものがあれば読み進めます。

| ブランド | 意味 |
|---|---|
| `isom` `iso2` など | ISOBMFF の基本 (数字は版の違い) |
| `mp41` `mp42` | MP4 |
| `mif1` `msf1` | HEIF の画像 / 画像シーケンス |
| `heic` `heix` | HEVC の HEIF 画像 ([HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format)) |
| `avif` `avis` | AV1 の AVIF 画像 / 画像シーケンス ([AVIF 形式](https://github.com/yoya/IO_AVIF/wiki/Format)) |
| `miaf` | MIAF (HEIF の使い方を絞った規格) |
| `f4v ` | F4V (末尾は空白) ([F4V 形式](https://github.com/yoya/IO_F4V/wiki/Format)) |

## meta の中の box (item の仕組み)

meta は FullBox で、中に box を並べるコンテナです。画像のファイルでは、次の box で「item」(ファイルの中の 1 つのデータ) を表します。

| box | 内容 |
|---|---|
| `hdlr` | meta の中身の種類。画像なら `pict` |
| `pitm` | 主の item (いちばん大事な画像) の ID |
| `iinf` / `infe` | item の一覧と、item ごとの種類 (`av01`, `hvc1`, `Exif` など) と名前 |
| `iloc` | item のデータがファイルのどこにあるか |
| `iref` | item どうしの関係 (サムネイル、補助画像、説明など) |
| `iprp` / `ipco` / `ipma` | item の性質 (大きさ、色など) と、どの item に付くか ([HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format)) |
| `idat` | 小さい item のデータを meta の中に直接持つ |

### hdlr (Handler Reference)

IO_ISOBMFF のキー名は QuickTime の呼び方です。

| 位置 | 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|---|
| 12 | 4 | pre_defined (0) | `componentType` |
| 16 | 4 | handler_type: `pict` (画像)、`vide` (映像)、`soun` (音声) など | `componentSubType` |
| 20 | 4×3 | reserved (0) | `componentManufacturer`, `componentFlags`, `componentFlagsMask` |
| 32 | n | name: NUL で終わる UTF-8 の名前 | `componentName` |

位置は box の先頭からで、8〜11 は version と flags です (以下の表も同じ)。

### pitm (Primary Item)

| 位置 | 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|---|
| 12 | 2 (version 0) / 4 (version 1) | item_ID | `itemID` |

### iinf / infe (Item Information)

iinf は FullBox で、entry_count (version 0 は 2 バイト、それ以外は 4 バイト。キー `count`) の後に infe が並びます。
infe は item 1 つ分の情報です。今の画像では version 2 か 3 を使います。

| 位置 | 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|---|
| 12 | 2 (version 2) / 4 (version 3) | item_ID | `itemID` |
| +0 | 2 | item_protection_index (0 なら保護なし) | `itemProtectionIndex` |
| +2 | 4 | item_type: `av01` `hvc1` `grid` `Exif` `mime` など | `itemType` |
| +6 | n | item_name: NUL で終わる名前 | `itemName` |
| | n | item_type が `mime` なら content_type と content_encoding (NUL 終わり) | `contentType`, `contentEncoding` |

- version 2 以上では、flags のビット 0 が 1 の item は「隠し item」(表示しない) です。`tiny.avif` の item 1 は `av01` で、名前は `Color` です。
- version 0 と 1 には item_type がなく、名前の後に content_type などが続きます。

### iloc (Item Location)

iloc は、item ごとに「データがどこに、何バイトあるか」を持ちます。データは 1 つ以上の extent (連続した範囲) に分かれていてもかまいません。

![iloc のバイト配置と mdat への対応](https://raw.githubusercontent.com/wiki/yoya/IO_ISOBMFF/images/isobmff-iloc.svg)

| 位置 | 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|---|
| 12 | 4 ビット | offset_size: extent_offset のバイト数 (0, 4, 8) | `offsetSize` |
| | 4 ビット | length_size: extent_length のバイト数 (0, 4, 8) | `lengthSize` |
| 13 | 4 ビット | base_offset_size: base_offset のバイト数 (0, 4, 8) | `baseOffsetSize` |
| | 4 ビット | version 0 は reserved、1 と 2 は index_size | `reserved` / `indexSize` |
| 14 | 2 (version 0, 1) / 4 (version 2) | item_count | `itemCount` |

続いて item ごとに次の欄が item_count 個並びます (キーは `itemArray` の要素)。

| 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|
| 2 / 4 (version 2) | item_ID | `itemID` |
| 2 (version 1, 2 のとき) | 上位 12 ビットは reserved、下位 4 ビットが construction_method | `constructionMethod` (16 ビットのまま) |
| 2 | data_reference_index (0 はこのファイル) | `dataReferenceIndex` |
| base_offset_size | base_offset | `baseOffset` |
| 2 | extent_count | `extentCount` |
| extent ごとに | extent_index (version 1, 2 で index_size が 0 でないとき)、extent_offset、extent_length | `extentArray` (`extentIndex`, `extentOffset`, `extentLength`) |

construction_method は、オフセットの基準を決めます。

| 値 | 基準 |
|---|---|
| 0 | ファイルの先頭 (データは mdat などにある) |
| 1 | 同じ meta の idat の中身の先頭 |
| 2 | 別の item のデータの先頭 (extent_index でどの item かを指す) |

データの位置は base_offset + extent_offset です。`tiny.avif` の iloc は次のバイト列です。

```
0000005b: 0000 001e 696c 6f63 0000 0000 4400 0001  ....iloc....D...
0000006b: 0001 0000 0001 0000 0113 0000 00f4       ..............
```

`44 00` で offset_size と length_size が 4、base_offset_size が 0 です。item_count 1、item_ID 1、data_reference_index 0、extent_count 1 の後に、extent_offset `00 00 01 13` (275) と extent_length `00 00 00 f4` (244) が続きます。

### iref (Item Reference)

iref は FullBox で、中に参照の種類ごとの box が並びます。子の box は FullBox ではありません。

| 大きさ | 内容 | IO_ISOBMFF のキー |
|---|---|---|
| 4 | 参照の種類 (子の box の type): `thmb` (サムネイル)、`auxl` (補助画像)、`cdsc` (説明)、`dimg` (派生画像の材料) など | `type` |
| 2 (iref が version 0) / 4 (version 1) | from_item_ID: 参照する側の item | `fromItemID` |
| 2 | reference_count | `itemCount` |
| 2 / 4 × count | to_item_ID: 参照される側の item | `itemArray` (`itemID` の列) |

`thmb` なら「from の item は to の item のサムネイル」です。向きは種類ごとに決まっています (例は [HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format))。

## moov の中の box (track の仕組み)

動画では、moov の下に track (`trak`) が映像・音声ごとに 1 つずつ並びます。

```
moov
  mvhd            全体の時間の単位 (timescale) と長さ
  trak            track 1 つ分
    tkhd          track の ID、表示の大きさ
    mdia
      mdhd        この track の timescale と長さ
      hdlr        vide (映像)、soun (音声) など
      minf
        stbl      サンプル (フレーム) の表: stsd, stts, stsc, stsz, stco など
```

mvhd・tkhd・mdhd の時刻は、1904 年 1 月 1 日 0 時 (UTC) からの秒数です。長さは timescale を単位とした数で、`tiny.mp4` の mvhd は timescale 1000、duration 1000 (1 秒) です。
IO_ISOBMFF は mvhd と tkhd を QuickTime の名前のキー (`timeScale`, `duration`, `preferredRate`, `matrix` など) で読み、mdhd と minf より下は読みません。

### track・fragment・暗号化の情報要素

動画の track では、stbl の中のサンプルテーブル (sample table) が、サンプルの時刻・大きさ・ファイル上の位置を結びます。フレームのバイト範囲と再生の時刻は、これらの表を組み合わせて求めます。

| box | 名前 | 中身 |
|---|---|---|
| stsd | Sample Description | 符号化方式ごとのサンプルエントリ (sample entry) と、その復号の設定。番号 (1 から) は stsc や trex、tfhd から指される |
| stts | Decoding Time to Sample | 「サンプルの数、1 サンプルの長さ」の組の列 (ランレングス)。足すと復号の時刻になる |
| ctts | Composition Time to Sample | 復号の時刻と表示の時刻の差。B フレームのように復号の順と表示の順が違うときに使う |
| stsc | Sample to Chunk | チャンクごとのサンプルの数と、使うサンプルエントリの番号 |
| stsz / stz2 | Sample Size | サンプルごとの大きさ、または全サンプル共通の大きさ |
| stco / co64 | Chunk Offset | チャンクのファイル上の位置。co64 は 64 ビット |
| stss | Sync Sample | ランダムアクセスできるサンプル (キーフレーム) の番号。無ければ全サンプルがキーフレーム |
| edts / elst | Edit List | ムービーの時間軸と、メディアの時間軸の対応。空白の区間や再生の開始位置 |
| mvex / trex | Movie Extends | fragment を使うときの、track ごとのサンプルの既定値 |
| moof / mfhd / traf | Movie Fragment | fragment の通し番号と、track ごとのまとまり |
| tfhd / tfdt / trun | Track Fragment | 既定値、fragment の先頭の復号時刻、サンプルの数・大きさ・長さ・フラグ・データの位置 |
| sinf / frma / schm / schi / tenc | Protection Scheme | 元のサンプルエントリの type、暗号の方式、track の暗号の既定値 |
| senc / saiz / saio | Sample Auxiliary Information | サンプルごとの IV とサブサンプルの暗号範囲、その大きさと位置 |
| sidx / mfra / tfra | Index | セグメントや fragment の時刻と位置、ランダムアクセスの位置 |
| udta / meta / ilst | User Data | QuickTime や iTunes 形式のタグ。サンプルとは別のメタデータ |

fragment を使わない MP4 では、stts と ctts が時刻、stsc と stsz がまとまりと大きさ、stco か co64 が位置を与えます。表どうしでサンプルの数が合わないファイルや、位置が mdat の外を指すファイルは、box の木としては読めても再生できません。
fragment を使う MP4 (fragmented MP4) は、stbl のサンプルテーブルを空にしておき、moof の中の tfhd、tfdt、trun を fragment ごとに読みます。

暗号の box が持つのは方式と鍵の ID で、鍵そのものは入りません。

IO_ISOBMFF は、stbl と moof の中のサンプルテーブルや暗号の補助情報を解釈しません。IO_ISOBMFF だけでは、サンプルの取り出し、時刻の計算、復号はできません。

フレームの位置を表すサンプルテーブルは、[F4V 形式](https://github.com/yoya/IO_F4V/wiki/Format) で詳しく説明しています。

## box の type の全一覧

box の type (4 文字) は、MP4RA (MP4 Registration Authority) が登録簿を持っています。下の表は、MP4RA の登録簿 ([mp4ra.github.io](https://github.com/mp4ra/mp4ra.github.io) の `data/boxes.csv`、2026 年 11 月 20 日の版) のうち、MPEG の規格が決めた box をすべて並べたものです。名前は登録簿の英語の説明を訳したものです。
「IO_ISOBMFF」の列は次の意味です。

- 解釈: 中身の欄を読んでキーにする (レベル 3 の各節)
- コンテナ: 中の box を読む
- 生のまま: 中身を読まずに飛ばし、書き出すときは元のバイト列を写す。コンテナの box でも、中の box は木に出ない

property の box (hvcC、ispe、colr など) は box の登録簿ではなく item property の登録簿にあり、[HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format) の表にまとめています。DataEntry の `url ` と `urn ` も別の登録簿 (data reference) です。IO_ISOBMFF は `url ` を解釈します。

![ISO/IEC 14496-12 の box の分類](https://raw.githubusercontent.com/wiki/yoya/IO_ISOBMFF/images/isobmff-box-map.svg)

### ISO/IEC 14496-12 (ISOBMFF 本体) の box

登録簿で「ISO」とされている 135 種です。登録簿は、この規格を ISO/IEC 14496-12 と、JPEG 2000 の ISO/IEC 15444-12 の 2 つの番号で示しています。`予約 (QuickTime 由来)` の 8 種は、登録簿では Reserved とだけ書かれ、どれも QuickTime の仕様書に同じ名前の atom があります。`xml ` と `sdp ` の 4 文字目は空白です。

| type | 名前 | IO_ISOBMFF |
|---|---|---|
| `!mof` | 圧縮したムービーフラグメント | 生のまま |
| `!mov` | 圧縮したムービー | 生のまま |
| `!six` | 圧縮したセグメントの索引 | 生のまま |
| `!ssx` | 圧縮したサブセグメントの索引 | 生のまま |
| `aedb` | オーディオ要素の記述 | 生のまま |
| `aelm` | オーディオ要素 | 生のまま |
| `aepp` | オーディオ要素の極座標での位置の操作 | 生のまま |
| `aepr` | オーディオ要素の目立たせ方の操作 | 生のまま |
| `aesb` | オーディオ要素の選択 | 生のまま |
| `aesd` | オーディオ要素の選択の記述 | 生のまま |
| `ardi` | オーディオのレンダリングの指示 | 生のまま |
| `assp` | 代替の開始シーケンスの性質 | 生のまま |
| `bxml` | バイナリ XML のコンテナ | 生のまま |
| `cinf` | 完全な track の情報 | 生のまま |
| `clip` | 予約 (QuickTime 由来) | 生のまま |
| `co64` | 64 ビットのチャンクの位置 | 生のまま |
| `crgn` | 予約 (QuickTime 由来) | 生のまま |
| `csgp` | 簡潔なサンプルとグループの対応 | 生のまま |
| `cslg` | 表示時刻と復号時刻の対応の範囲 | 生のまま |
| `ctab` | 予約 (QuickTime 由来) | 生のまま |
| `ctts` | 表示の時刻とサンプルの対応 | 生のまま |
| `dinf` | データの情報 (コンテナ) | コンテナ |
| `dref` | データの参照。track のメディアデータの在りか | 解釈 |
| `edts` | 編集リストのコンテナ | 生のまま |
| `elng` | 拡張した言語のタグ | 生のまま |
| `elst` | 編集リスト | 生のまま |
| `etyp` | 拡張したファイルの種類と、種類の組み合わせ | 生のまま |
| `fdel` | ファイル配信の情報 (item 情報の拡張) | 生のまま |
| `feci` | FEC の情報 | 生のまま |
| `fecr` | FEC の予備 | 生のまま |
| `fiin` | ファイル配信の item 情報 | 生のまま |
| `fire` | ファイルの予備 | 生のまま |
| `fpar` | ファイルの分割 | 生のまま |
| `free` | 空き領域 | 生のまま |
| `frma` | 元のサンプルエントリの形式 | 生のまま |
| `ftyp` | ファイルの種類と互換性 | 解釈 |
| `gitn` | グループ ID と名前の対応 | 生のまま |
| `grpl` | グループの一覧 | 生のまま |
| `hdlr` | ハンドラ。メディア (ハンドラ) の種類 | 解釈 |
| `hmhd` | ヒントのメディアヘッダ (ヒントの track だけ) | 生のまま |
| `idat` | item のデータ | 生のまま |
| `iinf` | item の情報 | 解釈 |
| `iloc` | item の位置 | 解釈 |
| `imap` | 予約 (QuickTime 由来) | 生のまま |
| `imda` | ID 付きのメディアデータ | 生のまま |
| `imif` | IPMP の情報 | 生のまま |
| `infe` | item の情報の項目 | 解釈 |
| `ipco` | item の property のコンテナ | コンテナ |
| `ipma` | item と property の対応 | 解釈 |
| `ipmc` | IPMP の制御 | 生のまま |
| `ipro` | item の保護 | 生のまま |
| `iprp` | item の property | コンテナ |
| `iref` | item の参照 | 解釈 |
| `kmat` | 予約 (QuickTime 由来) | 生のまま |
| `labl` | ラベル | 生のまま |
| `leva` | レベルの割り当て | 生のまま |
| `load` | 予約 (QuickTime 由来) | 生のまま |
| `matt` | 予約 (QuickTime 由来) | 生のまま |
| `mdat` | メディアデータのコンテナ | 生のまま |
| `mdhd` | メディアヘッダ。メディア全体の情報 | 生のまま |
| `mdia` | track のメディア情報のコンテナ | コンテナ |
| `meco` | 追加のメタデータのコンテナ | 生のまま |
| `mehd` | ムービー拡張のヘッダ | 生のまま |
| `mere` | meta どうしの関係 | 生のまま |
| `meta` | メタデータのコンテナ | コンテナ |
| `mfhd` | ムービーフラグメントのヘッダ | 生のまま |
| `mfra` | ムービーフラグメントのランダムアクセス | 生のまま |
| `mfro` | ムービーフラグメントのランダムアクセスの位置 | 生のまま |
| `minf` | メディア情報のコンテナ | 生のまま |
| `moof` | ムービーフラグメント | 生のまま |
| `moov` | 全メタデータのコンテナ | コンテナ |
| `mvex` | ムービー拡張 | 生のまま |
| `mvhd` | ムービーヘッダ。全体の宣言 | 解釈 |
| `nmhd` | ヌルのメディアヘッダ (一部の track だけ) | 生のまま |
| `otyp` | 元のファイルの種類 | 生のまま |
| `padb` | サンプルの埋めビット | 生のまま |
| `paen` | 分割の項目 | 生のまま |
| `pdin` | 漸次ダウンロードの情報 | 生のまま |
| `pitm` | 主の item の参照 | 解釈 |
| `pnot` | 予約 (QuickTime 由来) | 生のまま |
| `prft` | 作成側の基準時刻 | 生のまま |
| `rinf` | 制限方式の情報 | 生のまま |
| `rsot` | 冗長サンプルの元の時刻 | 生のまま |
| `saio` | サンプル補助情報の位置 | 生のまま |
| `saiz` | サンプル補助情報の大きさ | 生のまま |
| `sbgp` | サンプルとグループの対応 | 生のまま |
| `schi` | 方式の情報 | 生のまま |
| `schm` | 方式の種類 | 生のまま |
| `sdp ` | SDP の情報 | 生のまま |
| `sdtp` | 独立・破棄可能なサンプル | 生のまま |
| `segr` | ファイル配信のセッショングループ | 生のまま |
| `sgpd` | サンプルグループの定義 | 生のまま |
| `sidx` | セグメントの索引 | 生のまま |
| `sinf` | 保護方式の情報 | 生のまま |
| `skip` | 空き領域 | 生のまま |
| `smhd` | 音声のメディアヘッダ (音声の track だけ) | 生のまま |
| `spki` | サンプルの詰め込みの情報 | 生のまま |
| `srpp` | SRTP の処理 | 生のまま |
| `ssix` | サブセグメントの索引 | 生のまま |
| `ssrt` | サブサンプルの参照の表 | 生のまま |
| `stbl` | サンプルテーブル。時間と位置の対応のコンテナ | 生のまま |
| `stco` | チャンクの位置 | 生のまま |
| `stdp` | サンプルの劣化の優先度 | 生のまま |
| `sthd` | 字幕のメディアヘッダ | 生のまま |
| `strd` | サブ track の定義 | 生のまま |
| `stri` | サブ track の情報 | 生のまま |
| `stsc` | サンプルとチャンクの対応 | 生のまま |
| `stsd` | サンプルの記述 (符号化の種類、初期化など) | 生のまま |
| `stsg` | サブ track のサンプルのグループ化 | 生のまま |
| `stsh` | 影の同期サンプルの表 | 生のまま |
| `stss` | 同期サンプルの表 (ランダムアクセスの位置) | 生のまま |
| `stsz` | サンプルの大きさ | 生のまま |
| `stts` | 復号の時刻とサンプルの対応 | 生のまま |
| `stvi` | ステレオ映像 | 生のまま |
| `styp` | セグメントの種類 | 生のまま |
| `stz2` | 簡潔なサンプルの大きさ | 生のまま |
| `subs` | サブサンプルの情報 | 生のまま |
| `tfdt` | track フラグメントの復号時刻 | 生のまま |
| `tfhd` | track フラグメントのヘッダ | 生のまま |
| `tfra` | track フラグメントのランダムアクセス | 生のまま |
| `tkhd` | track ヘッダ。track 全体の情報 | 解釈 |
| `traf` | track フラグメント | 生のまま |
| `trak` | 1 つの track やストリームのコンテナ | コンテナ |
| `tref` | track の参照のコンテナ | 生のまま |
| `trep` | track 拡張の性質 | 生のまま |
| `trex` | track 拡張の既定値 | 生のまま |
| `trgr` | track のグループ化の情報 | 生のまま |
| `trun` | track フラグメントのラン (サンプルの列) | 生のまま |
| `ttyp` | track の種類と互換性 | 生のまま |
| `tyco` | 種類の組み合わせ | 生のまま |
| `udta` | ユーザーデータ | 生のまま |
| `uuid` | ユーザー拡張の box | 生のまま |
| `vmhd` | 映像のメディアヘッダ (映像の track だけ) | 生のまま |
| `vvhd` | 立体 (volumetric) 映像のメディアヘッダ | 生のまま |
| `xml ` | XML のコンテナ | 生のまま |

### ISOBMFF の上の MPEG の規格の box

| 規格 | 種類 | 中身 |
|---|---|---|
| ISO/IEC 23001-14 (Partial File Format) | 13 | 途中までしか受け取れなかったファイルを表す |
| ISO/IEC 14496-14 (MP4) | 8 | MPEG-4 Systems のストリームのための box。`iods` 以外は予約 |
| ISO/IEC 23001-7 (Common Encryption) | 3 | 共通暗号 (CENC) |
| ISO/IEC 23009-1 (DASH) | 1 | ストリームの中のイベント |
| ISO/IEC 23008-12 (HEIF) | 3 | HEIF が box として足したもの |
| ISO/IEC 14496-15 (NAL 構造の映像) | 24 | SVC、MVC などの層や視点の情報 |

| type | 名前 | 規格 | IO_ISOBMFF |
|---|---|---|---|
| `bidx` | box の索引 | 23001-14 | 生のまま |
| `dihd` | データ完全性のハッシュ | 23001-14 | 生のまま |
| `dint` | データ完全性 | 23001-14 | 生のまま |
| `fidx` | box のファイル索引 | 23001-14 | 生のまま |
| `frpa` | 先頭部分 | 23001-14 | 生のまま |
| `pdat` | 部分データ | 23001-14 | 生のまま |
| `pfhd` | 部分ファイルのヘッダ | 23001-14 | 生のまま |
| `pfil` | 部分ファイル | 23001-14 | 生のまま |
| `ploc` | 部分セグメントの位置 | 23001-14 | 生のまま |
| `pseg` | 部分セグメント | 23001-14 | 生のまま |
| `pshd` | 部分セグメントのヘッダ | 23001-14 | 生のまま |
| `ptle` | 部分ファイルの最上位の項目 | 23001-14 | 生のまま |
| `surl` | 元の URL | 23001-14 | 生のまま |
| `crhd` | 予約 (ClockReferenceStream のヘッダ) | 14496-14 | 生のまま |
| `iods` | オブジェクト記述子のコンテナ | 14496-14 | 生のまま |
| `iphd` | 予約 (IPMP ストリームのヘッダ) | 14496-14 | 生のまま |
| `m7hd` | 予約 (MPEG-7 ストリームのヘッダ) | 14496-14 | 生のまま |
| `mjhd` | 予約 (MPEG-J ストリームのヘッダ) | 14496-14 | 生のまま |
| `ochd` | 予約 (ObjectContentInfoStream のヘッダ) | 14496-14 | 生のまま |
| `odhd` | 予約 (ObjectDescriptorStream のヘッダ) | 14496-14 | 生のまま |
| `sdhd` | 予約 (SceneDescriptionStream のヘッダ) | 14496-14 | 生のまま |
| `pssh` | 保護システム固有のヘッダ | 23001-7 | 生のまま |
| `senc` | サンプルごとの暗号のデータ | 23001-7 | 生のまま |
| `tenc` | track の暗号 | 23001-7 | 生のまま |
| `emsg` | イベントメッセージ | 23009-1 | 生のまま |
| `ccst` | 符号化の制約 | 23008-12 | 生のまま |
| `md5i` | MD5 による完全性 | 23008-12 | 生のまま |
| `mini` | meta を小さく表す MinimizedImageBox | 23008-12 | 生のまま |
| `3dpr` | MVD の深度の解像度 | 14496-15 | 生のまま |
| `buff` | バッファの情報 | 14496-15 | 生のまま |
| `iroi` | SVC の注目領域 | 14496-15 | 生のまま |
| `ldep` | 階層の依存 | 14496-15 | 生のまま |
| `mstv` | MVC のサブ track の視点 | 14496-15 | 生のまま |
| `mvcg` | 多視点のグループ | 14496-15 | 生のまま |
| `mvci` | 多視点の情報 | 14496-15 | 生のまま |
| `mvra` | 多視点の関係の属性 | 14496-15 | 生のまま |
| `rrgn` | SVC の矩形領域 | 14496-15 | 生のまま |
| `sdep` | サンプルの依存 | 14496-15 | 生のまま |
| `seii` | SEI の情報 | 14496-15 | 生のまま |
| `sstl` | SVC のサブ track の層 | 14496-15 | 生のまま |
| `stmg` | MVC のサブ track の多視点グループ | 14496-15 | 生のまま |
| `stti` | サブ track の階層 (tier) | 14496-15 | 生のまま |
| `svdr` | SVC の依存の範囲 | 14496-15 | 生のまま |
| `svip` | 階層の初期パラメータセット | 14496-15 | 生のまま |
| `svpr` | 優先度の範囲 | 14496-15 | 生のまま |
| `swtc` | 多視点グループの関係 | 14496-15 | 生のまま |
| `tibr` | 階層のビットレート | 14496-15 | 生のまま |
| `tiri` | 階層の情報 | 14496-15 | 生のまま |
| `tran` | SVC の軽いトランスコード | 14496-15 | 生のまま |
| `tstb` | タイルのサブ track のグループ | 14496-15 | 生のまま |
| `vipr` | 視点の優先度 | 14496-15 | 生のまま |
| `vwdi` | 多視点のシーンの情報 | 14496-15 | 生のまま |

### そのほかの登録

| 範囲 | 数 | 例 |
|---|---|---|
| ほかの団体・会社の box | 95 | OMAF (21)、JPEG 2000 (17)、OMA DRM 2.0 (11)、JPEG XS (8)、JPEG XL (7)、DECE (5)、DVB (4)、V3C (4) など。`jP  ` `jp2h` (JPEG 2000)、`jxlc` (JPEG XL)、`odrm` (OMA DRM) など |
| QuickTime と 3GPP の box | 15 | 登録簿の `boxes-qt.csv` |
| udta の中のタグ | 42 | 登録簿の `boxes-udta.csv`。`cprt` (14496-12)、`auth` `titl` `dscp` (3GPP) など |
| `uuid` | 無制限 | type を `uuid` にして、16 バイトの UUID (usertype) で種類を表す。登録は要らない |

登録簿に無い 4 文字も、実際のファイルには現れます。読む側は、知らない type を長さの分だけ飛ばします。

## 4 文字の名前の空間

box の type のほかにも、4 文字の値で種類を表す欄があります。MP4RA はこれらも登録簿にしています。

| 欄 | 置き場所 | ISO/IEC 14496-12 などの値 |
|---|---|---|
| ブランド | ftyp、styp、ttyp | `isom` `iso2`〜`iso9` `isoa`〜`isod` `avc1` `comp` `mp71` `relo` `unif` `saie` (14496-12)、`mp41` `mp42` (14496-14) |
| ハンドラ | hdlr の handler_type | `vide` `soun` `hint` `meta` `null` `auxv` `subt` `fdsm` `mp7t` `mp7b` `volv` `hapt` (14496-12)、`pict` (HEIF)、`odsm` `sdsm` `crsm` `ipsm` `m7sm` `mjsm` `ocsm` (14496-14)、`text` `3gsd` `mpd ` `mpdl` (3GPP) |
| track の参照 | tref の子の box の type | `hint` `cdsc` `font` `hind` `vdep` `vplx` `subt` `thmb` `auxl` `adda` `adrc` `aest` |
| item の参照 | iref の子の box の type | `fdel` `font` `iloc` (14496-12)。残りは [HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format) |
| サンプルグループ | sbgp、sgpd の grouping_type | `roll` `prol` `rap ` `sap ` `alst` `rash` `tele` `drap` `stmi` `pasr` `casg` `edrp` `esgh` `it35` |
| エンティティグループ | grpl の子の box の type | `altr` `prsl` (14496-12)。残りは HEIF などの規格 |
| track グループ | trgr の子の box の type | `msrc` `ster` |
| データの参照 | dref の子の box の type | `url ` `urn ` `imdt` `snim` |
| 色の種類 | colr の colour_type | `nclx` `prof` `rICC` |

ブランドの `iso2` は「2004 年版の ISOBMFF に従うファイル」と登録されています。`iso3` 以降は登録簿では「ISOBMFF の版」とだけあります。ffmpeg は、fragment の trun で負の表示時刻のずれを使うとき `iso6` を、tfhd の default-base-is-moof を使うとき `iso5` を、負のずれを使うとき `iso4` を、主なブランドにするか互換ブランドに足します。

## 特別な値と決まり

| 場所 | 値 | 意味 |
|---|---|---|
| box の size | 0 | ファイル (IO_ISOBMFF と ffmpeg は親の box) の終わりまで。QuickTime の仕様では最上位の最後の atom だけに許す |
| box の size | 1 | type の後ろに 64 ビットの largesize が続く |
| box の size | 2〜7 | ヘッダより短いので壊れている。IO_ISOBMFF は例外にする |
| box の type | `uuid` | type の後ろ (largesize の後ろ) に 16 バイトの UUID が続き、それが本当の種類 |
| box の type | `wide` | QuickTime の 8 バイトの空き。後ろの atom が 4 GiB を超えたら、ここを largesize のヘッダで上書きする。中身は無い |
| box の type | `free` `skip` | 空き。読む側は中身を無視する |
| FullBox の version | 0 / 1 | mvhd、tkhd、mdhd、elst、mehd、tfra などは 1 で時刻と長さが 64 ビット |
| mvhd などの時刻 | 0 | 1904 年 1 月 1 日 0 時 (UTC)。Unix 時刻とは 2082844800 秒ずれる |
| mvhd の rate | 0x00010000 | 16.16 の固定小数で 1.0 |
| mvhd と tkhd の volume | 0x0100 | 8.8 の固定小数で 1.0 (tkhd は音声の track だけ。映像は 0) |
| mvhd と tkhd の matrix | {0x00010000, 0, 0, 0, 0x00010000, 0, 0, 0, 0x40000000} | 単位行列。u、v、w の列 (3、6、9 番目) だけが 2.30 の固定小数で、残りは 16.16 |
| mvhd の next_track_ID | 0 は不可 | 全ビット 1 は「未定」 |
| tkhd の flags | 0x000001 / 0x000002 / 0x000004 / 0x000008 | track が有効 / プレゼンテーションに使う / プレビューに使う / ffmpeg の名前では in_poster |
| tkhd の width、height | 16.16 | 固定小数。320 は 0x01400000 |
| mdhd の language | 16 ビット | 1 ビットの pad と、5 ビットずつの 3 文字 (下の図) |
| elst の media_time | −1 | 空の編集 (何も表示しない区間)。最後の編集にはしない |
| elst の media_rate | 0 | その時刻の画像を止めて見せる (dwell) |
| stsz の sample_size | 0 以外 | 全サンプルがこの大きさで、表は続かない |
| stss | 無し | 全サンプルが同期サンプル (キーフレーム) |
| stsc、stss、trex などの番号 | 1 から | サンプル、チャンク、サンプルエントリの番号は 1 から数える |
| hdlr の name | NUL で終わる UTF-8 | IO_ISOBMFF は NUL が無いと読めない |
| mfra | ファイルの最後 | 最後の子の mfro に mfra の長さを入れ、ファイルの末尾から mfra を探せるようにする |
| tfhd の flags | 0x000001 / 0x000002 / 0x000008 / 0x000010 / 0x000020 / 0x010000 / 0x020000 | base_data_offset / sample_description_index / 既定の長さ / 既定の大きさ / 既定のフラグ / duration-is-empty / default-base-is-moof の欄がある、または意味を持つ |
| trun の flags | 0x000001 / 0x000004 / 0x000100 / 0x000200 / 0x000400 / 0x000800 | data_offset / first_sample_flags / サンプルごとの長さ / 大きさ / フラグ / 表示時刻のずれ。0x000004 と 0x000400 は同時に使わない |

`tests/data/movie.mp4` の mvhd (version 1) と tkhd (version 1、flags 7) です。時刻と長さが 8 バイトになり、tkhd の layer は −1 (`ff ff`)、alternate_group は 2 です。

```
00000020: 0000 0078 6d76 6864 0100 0000 0000 0001  ...xmvhd........
00000030: 0000 0000 0000 0001 0000 0001 0000 0258  ...............X
00000040: 0000 0001 2345 6789 0001 0000 0100 0000  ....#Eg.........
000000a0: 0000 0068 746b 6864 0100 0007 0000 0001  ...htkhd........
000000d0: 0000 0000 ffff 0002 0000 0000 0001 0000  ................
```

mvhd は version 1 の後に、creation_time `00000001 00000000`、modification_time `00000001 00000001`、timescale `00000258` (600)、duration `00000001 23456789` が続き、その後ろが rate `00010000` と volume `0100` です。

![mdhd の language](https://raw.githubusercontent.com/wiki/yoya/IO_ISOBMFF/images/isobmff-language.svg)

![fragmented MP4 の並びとデータの位置](https://raw.githubusercontent.com/wiki/yoya/IO_ISOBMFF/images/isobmff-fragment.svg)

![サンプルのフラグ](https://raw.githubusercontent.com/wiki/yoya/IO_ISOBMFF/images/isobmff-sample-flags.svg)

# レベル 4: 実務

## 仕様どおりの読み方

1. ファイルの先頭から box を読み、size の分だけ進むことを、ファイル (または親の box) の終わりまで繰り返します。
2. size が 1 なら largesize を、0 なら終わりまでを長さにします。長さが 8 (largesize なら 16) 未満の box や、親をはみ出す box は壊れています。
3. 知らない type の box は、長さの分だけ読み飛ばします (F4V の仕様は、知らない box を無視して再生を続けることを求めています)。
4. コンテナかどうか、FullBox かどうかは type で決まるので、読む側が知っている type の表を持つ必要があります。
5. ftyp のブランドを見て、自分が扱える決まりのファイルかを確かめます。
6. item のデータは、iloc の construction_method と data_reference_index を見てから取り出します。

IO_ISOBMFF は 1、3、4 を行います。2 は、長さが 8 (largesize なら 16) 未満の box とデータの不足を例外にしますが、親をはみ出す box は確かめません。5 と 6 は使う側に任せます。meta や moov の中で読む box と読まない box は [[設計|Design]] の「box の配列」と「既知の制限」にあります。

## 版の違い

box の version で欄の幅が変わるものがあります。大きな ID や 4 GiB を超えるファイルで使われます。

| box | version による違い | IO_ISOBMFF |
|---|---|---|
| iloc | 2 で item_ID と item_count が 32 ビット、1 以上で construction_method と extent_index | 対応 |
| iinf | 1 以上で entry_count が 32 ビット | 対応 |
| infe | 3 で item_ID が 32 ビット | 対応 |
| iref | 1 で item ID が 32 ビット | 対応 |
| pitm | 1 で item_ID が 32 ビット | 対応 |
| mvhd, tkhd, mdhd | 1 で時刻と長さが 64 ビット | mvhd と tkhd は対応、mdhd は読まない |

## オフセットの落とし穴

- 動画の stco はローカル参照ならファイル先頭基準です。iloc の extent_offset の起点は construction_method と base_offset で決まります。mdat より前にある box の大きさを変えたり、box の順番を変えたりすると、ずれて読めなくなります。
  IO_ISOBMFF の `build()` は、iloc のオフセットだけを書き直します (stco は書き直さない)。
- meta や moov は mdat の前にも後ろにも置けます。前にあると、ダウンロードしながら表示を始められます (動画の「fast start」)。
- 1 つの item のデータが、複数の extent や複数の mdat に分かれることがあります。extent を順につなげたものが item のデータです。
- size 0 の box は、後ろに box を足すと意味が変わります。書き出すときは長さを入れ直します。

## 安全 (攻撃に使われる点)

- 長さ: 長さが 8 未満の box や、親をはみ出す長さ、64 ビットの巨大な長さで、無限ループやメモリの使いすぎを起こさせます。親の終わりを超えないことを確かめます。
- 数: item_count、extent_count、entry_count などは中身より大きい値を入れられます。数を信じて先にメモリを取らず、残りのバイト数と比べます。
- 位置: iloc の位置と長さは、ファイルの外や meta 自身を指すことがあります。範囲を確かめてから読みます。
- 入れ子と参照: コンテナを深く入れ子にすると、再帰で読むパーサのスタックがあふれます。iref や派生画像 (grid など) の参照が輪になることもあります。
- IO_ISOBMFF は、長さが 8 未満の box と、データが足りない box で例外を出します。入れ子の深さや数の上限は確かめません。

## 実装による違い

| 実装 | ふるまい |
|---|---|
| ffmpeg (libavformat/mov.c) | 入れ子が 10 段を超えると `Atoms too deeply nested` で止める |
| ffmpeg | 子の長さが親の残りより長いと、親の終わりで切る。size 0 は親の終わりまで |
| ffmpeg | moov 以外のコンテナの中に trak か mdat があると `Broken file, trak/mdat not at top-level` を出し、そのコンテナを読むのをやめる |
| ffmpeg | `hoov` と、moov が見つからずに読み直すときの `free` は、中身が mvhd か cmov で始まれば moov として読む (`Detected moov in a free or hoov atom`) |
| ffmpeg | version 0 の creation_time が 0 より大きく 2082844800 未満なら、1904 年ではなく 1970 年からの Unix 時刻と見なす |
| ffmpeg | mdhd の language が 0x400 未満なら QuickTime の言語番号 (Macintosh の Script Manager の番号、英語は 0) として読む。0x7fff は ISO 639 の文字として読まない |
| ffmpeg (movenc.c) | mdat の直前に 8 バイトの `free` (MOV では `wide`) を書く。mdat が 4 GiB を超えたら、ここを 64 ビットの size のヘッダに使う |
| ffmpeg | ファイルの判定では、先頭の type が `ediw` のものも MOV の候補にする (ソースのコメントでは XDCAM のファイル) |
| libheif 1.23.7 | 入れ子は 20 段まで。item は 1000 個まで、1 つの item の extent は 32 個まで、子の box は 100 個までが既定の上限 |
| IO_ISOBMFF | 入れ子の深さや数の上限は確かめない。iref の中の `iloc` の参照は、iref の version によらず 16 ビットの ID で読む |

レベル 2 の `tiny.mp4` で ftyp と mdat の間にある 8 バイトの `free` は、ffmpeg の書いたこの空きです。

## 有名な脆弱性

2015 年の Android の Stagefright と呼ばれた一連の脆弱性は、libstagefright の MP4 のパーサにありました。どれも Android 5.1.1 LMY48I より前が対象です。

| CVE | 場所 | 中身 |
|---|---|---|
| CVE-2015-1538 | SampleTable::setSampleToChunkParams | stsc などの値の掛け算が整数オーバーフローし、任意のコードを実行できる |
| CVE-2015-3824 | MPEG4Extractor::parseChunk | `tx3g` の大きさの足し算が整数オーバーフローし、メモリを壊す |
| CVE-2015-3827 | MPEG4Extractor::parseChunk | `covr` の長さと飛ばす長さの関係を確かめず、整数アンダーフローでメモリを壊す |
| CVE-2015-3828 | MPEG4Extractor::parse3GPPMetaData | BOM 付きの UTF-16 の文字列の最小の長さを確かめず、整数アンダーフローでメモリを壊す |

どれも「box の中の数をそのまま信じて計算した」ものです。レベル 4 の「安全」の項目に当たります。

## 道具

| 道具 | 使い方 |
|---|---|
| `php sample/isobmffdump.php -f file -t` | IO_ISOBMFF で box の木を出す (`-h` で 16 進ダンプ付き) |
| `php sample/isobmfftree.php -f file` | item と property の一覧 |
| `ffprobe -v trace file` | ffmpeg が読んだ box (`type:'moov' parent:'root' ...`) を出す |
| `heif-info file` | libheif で HEIF と AVIF の item、サムネイル、補助画像を出す |
| `avifdec --info file` | libavif で AVIF の大きさ、色の情報を出す |
| `exiftool -v2 file` | box を順にたどった様子と、メタデータを出す |
| `xxd file` | バイト列をそのまま見る |

## IO_ISOBMFF でどこまで読めるか

box の木はすべて読めます。中身を解釈するのは、ftyp、meta の中の item と property の box、moov・trak・mdia と mvhd・tkhd・hdlr です。
mdhd、minf より下 (stbl など)、udta、uuid の中身は解釈せず、書き出すときは元のバイト列を写します。
細かい制限は [[設計|Design]] の「既知の制限」にあります。

## iloc のオフセット 0 はファイル先頭とは限らない

`idat_grid.heic` は、1 つの `iloc` (version 1) に construction_method 0 と 1 の item を持ちます。data_reference_index が 0 (このファイル) のとき、method 0 はファイルの先頭、method 1 は同じ meta の `idat` の中身 (ヘッダの直後) の先頭が起点です。そこに `base_offset` と `extent_offset` を足した位置から、`extent_length` バイトを取り出します。`idat` の box ヘッダから数えると、同じ数値で別のバイトを拾います。

たとえば `idat` の中身がファイルの 200 バイト目から始まり、base_offset が 4、extent_offset が 0 なら、データは 204 バイト目からです。extent_offset が 0 でも、起点が 0 になるわけではありません。

```mermaid
flowchart TD
A{"construction_method"} -->|0・ローカル| B["ファイル先頭"]
A -->|1| C["idat のデータ部先頭"]
B --> D["base_offset と extent_offset を加算"]
C --> D
D --> E["extent_length バイト取り出す"]
```

[テストデータ生成コード](https://github.com/yoya/IO_ISOBMFF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_ISOBMFF/blob/master/tests/run.php)

## うんちく

- atom と box: QuickTime の仕様書 (2001 年版) は、QuickTime のファイル形式が MPEG-4 の規格のもとになったと書いています。QuickTime では atom、ISOBMFF では box と呼びますが、size と type の 8 バイトの作りは同じです。
- Mac の名残: QuickTime の仕様書では、Macintosh のファイルタイプは `MooV` で、moov の atom を Macintosh のリソース (type `moov`) としてリソースフォークに置くこともできました。そのときメディアデータはデータフォークにあります。
- `wide` の誤解: QuickTime の仕様書には「`wide` の atom が拡張した長さを持っていると考えるのはよくある誤り」という注意があります。`wide` は 8 バイトの空きで、後ろの mdat が大きくなったときに上書きされるだけです。
- 圧縮した moov: QuickTime には moov を可逆圧縮する `cmov` (中に圧縮方式の `dcom` と、展開後の長さ付きのデータ `cmvd`) があります。ISOBMFF は別に、`!mov` `!mof` `!six` `!ssx` の圧縮した box と、それを示すブランド `comp` を登録しています。登録簿の名前は、それぞれ圧縮したムービー、ムービーフラグメント、セグメントの索引、サブセグメントの索引です。
- 空白入りの 4 文字: `xml ` `sdp ` `url ` `urn ` `rap ` `sap ` のように、3 文字の名前は空白で 4 文字にします。MP4RA の登録簿の CSV では空白を `$20` と書いています。
- 登録の無いブランド: F4V の `f4v ` は、Adobe の仕様書と ffmpeg が使うブランドですが、MP4RA のブランドの登録簿 (2026 年 11 月 20 日の版) にはありません。

## 仕様

- ISO/IEC 14496-12 ISO base media file format ([ISO のページ](https://www.iso.org/standard/83102.html)、有償)
- [MP4RA](https://mp4ra.org/) (box の type とブランドの登録簿)
- [MP4RA の登録簿のデータ](https://github.com/mp4ra/mp4ra.github.io/tree/main/data) (`boxes.csv`、`brands.csv`、`handlers.csv` など。2026 年 11 月 20 日のコミット d35e02a を参照)
- [QuickTime File Format](https://developer.apple.com/standards/qtff-2001.pdf) (ISOBMFF のもとになった形式)
- [Adobe Flash Video File Format Specification Version 10.1](https://veovera.org/docs/legacy/video-file-format-v10-1-spec.pdf) (F4V の仕様。ISOBMFF の主な box の表を無償で読める)
- [FFmpeg の libavformat](https://github.com/FFmpeg/FFmpeg/tree/master/libavformat) (`mov.c`、`movenc.c`、`isom.h`、`isom.c`。読み書きのふるまいとフラグの定数)
- [libheif の security_limits.cc](https://github.com/strukturag/libheif/blob/master/libheif/security_limits.cc) と [security_limits.h](https://github.com/strukturag/libheif/blob/master/libheif/security_limits.h) (既定の上限、1.23.7)
- [CVE-2015-1538](https://www.cve.org/CVERecord?id=CVE-2015-1538)、[CVE-2015-3824](https://www.cve.org/CVERecord?id=CVE-2015-3824)、[CVE-2015-3827](https://www.cve.org/CVERecord?id=CVE-2015-3827)、[CVE-2015-3828](https://www.cve.org/CVERecord?id=CVE-2015-3828) (Stagefright)
- [ISO 639-2 の符号の一覧](https://www.loc.gov/standards/iso639-2/php/code_list.php) (`und`)
