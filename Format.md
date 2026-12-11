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
| 3. 詳細 | パーサを書く・直す人 | box ヘッダ、FullBox、ftyp、meta の中の box (hdlr, pitm, iloc, iinf, infe, iref) |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、版の違い、オフセットの落とし穴、安全、道具 |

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

通常の動画 track では stbl 配下の sample table 群が、サンプルの時刻・サイズ・ファイル位置を結び付けます。これらを組み合わせて初めて各フレームのバイト範囲と再生時刻が分かります。

| box 群 | 情報 | 役割・特別な関係 |
|---|---|---|
| stsd | Sample Description | サンプルの codec/configuration とデータ参照を記述。sample description index は stsc / fragment defaults から参照される |
| stts | Decoding Time to Sample | サンプル数と decode-time 増分の run-length 表。合計 decode duration を復元 |
| ctts | Composition Time to Sample | decode 時刻と表示時刻の差分。B-frame 等で decode 順と表示順が違う場合に使う |
| stsc | Sample to Chunk | chunk ごとのサンプル数と sample description index を指定し、stco/co64 の各位置と対応 |
| stsz / stz2 | Sample Size | 各サンプルの byte size、または共通サイズ。サンプル境界を計算 |
| stco / co64 | Chunk Offset | mdat 内 chunk のファイル位置。co64 は 64-bit offset |
| stss | Sync Sample | ランダムアクセスできる sync sample の番号。省略時は全サンプルが sync と扱われる |
| edts / elst | Edit List | movie timeline と media timeline の対応、空白区間や再生開始位置を指定 |
| mvex / trex | Fragment defaults | fragmented movie の track ごとの default sample description / duration / size / flags |
| moof / mfhd / traf | Movie Fragment | fragment sequence と track fragment のまとまり。mdat の音声・映像と組で使う |
| tfhd / tfdt / trun | Fragment sample data | track/default flags、base decode time、サンプル個数・サイズ・duration・flags・data offset を与える |
| sinf / frma / schm / schi / tenc | Protection description | 元 codec format、暗号方式 scheme、track の default encryption parameters |
| senc / saiz / saio | Sample encryption auxiliary data | サンプルごとの IV/subsample encryption 情報と、そのサイズ・位置を記録 |
| sidx / mfra / tfra | Random access index | segment や fragment の参照時間・位置、track fragment のランダムアクセス位置を示す |
| udta / meta / ilst | User metadata | QuickTime/MP4 のユーザー情報やタグ形式のメタデータ。サンプル本体とは別 |

典型的な非 fragmented MP4 では、stts/ctts が時間、stsc と stsz がサンプルのまとまりと寸法、stco/co64 が位置を与えます。表の件数が一致しない場合や offset が mdat の範囲外の場合、見かけの box 木が読めても track は再生できません。fragmented MP4 では stbl の全サンプル表を事前に持たず、moof 内の trun と tfdt/tfhd の情報を fragment ごとに読む構成が使われます。

暗号化 box は暗号方式と鍵識別情報を記述しますが、鍵そのものを格納するものではありません。uuid box や登録済み拡張 box もあるため、登録済みの type は末尾に挙げた MP4RA の登録簿で引けます。

IO_ISOBMFF は box 木を読む一方、stbl・moof 内のサンプル表や暗号化補助情報までは解釈しません。したがって上記の関係は形式の説明であり、IO_ISOBMFF 単体で動画サンプル抽出・時刻再構成・復号を行える意味ではありません。

フレームの位置を表すサンプルテーブルは、[F4V 形式](https://github.com/yoya/IO_F4V/wiki/Format) で詳しく説明しています。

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

- **長さ**: 長さが 8 未満の box や、親をはみ出す長さ、64 ビットの巨大な長さで、無限ループやメモリの使いすぎを起こさせます。親の終わりを超えないことを確かめます。
- **数**: item_count、extent_count、entry_count などは中身より大きい値を入れられます。数を信じて先にメモリを取らず、残りのバイト数と比べます。
- **位置**: iloc の位置と長さは、ファイルの外や meta 自身を指すことがあります。範囲を確かめてから読みます。
- **入れ子と参照**: コンテナを深く入れ子にすると、再帰で読むパーサのスタックがあふれます。iref や派生画像 (grid など) の参照が輪になることもあります。
- IO_ISOBMFF は、長さが 8 未満の box と、データが足りない box で例外を出します。入れ子の深さや数の上限は確かめません。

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

`idat_grid.heic` は同じ `iloc` version 1 に construction_method 0 と 1 を持つ。ローカル参照で method 0 ならファイル先頭、method 1 なら対応する `idat` のデータ部先頭が起点になる。そこへ `base_offset` と `extent_offset` を足し、`extent_length` バイト取り出す。`idat` の box ヘッダを含めると、同じ数値でも別のバイトを拾ってしまう。

たとえば `idat` のデータ部がファイル位置 200、base が 4、extent の相対位置が 0 なら先頭は 204。extent_offset が 0 のときも、基準アドレスまで 0 になるわけではない。

```mermaid
flowchart TD
A{"construction_method"} -->|0・ローカル| B["ファイル先頭"]
A -->|1| C["idat のデータ部先頭"]
B --> D["base_offset と extent_offset を加算"]
C --> D
D --> E["extent_length バイト取り出す"]
```

[テストデータ生成コード](https://github.com/yoya/IO_ISOBMFF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_ISOBMFF/blob/master/tests/run.php)

## 仕様

- ISO/IEC 14496-12 ISO base media file format ([ISO のページ](https://www.iso.org/standard/83102.html)、有償)
- [MP4RA](https://mp4ra.org/) (box の type とブランドの登録簿)
- [QuickTime File Format](https://developer.apple.com/standards/qtff-2001.pdf) (ISOBMFF のもとになった形式)
- [Adobe Flash Video File Format Specification Version 10.1](https://veovera.org/docs/legacy/video-file-format-v10-1-spec.pdf) (F4V の仕様。ISOBMFF の主な box の表を無償で読める)
