[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス・関数 | 役割 |
|---|---|
| `IO_ISOBMFF` | ファイル全体。box の木を持ち、parse / build / dump / tree する |
| `getTypeDescription($type)` など (グローバル関数) | ダンプに出す box の説明、hvcC の chroma と profile の名前 |
| `IO_Bit` (別パッケージ) | ビット単位の読み書き |
| `IO_ICC` (別パッケージ) | `tree()` で colr (prof) の ICC プロファイルの説明 (desc) を読む |

## プロパティ

| プロパティ | 内容 |
|---|---|
| `_isobmffData` | `parse()` に渡したデータ。build で、作り直さない box の中身をここから写す |
| `boxTree` | 最上位の box の配列 |
| `propTree` / `itemTree` | `analyze()` が作る property と item の一覧 (下の「propTree と itemTree」) |
| `ilocOffsetFieldList` / `mdatOffsetList` | build 中に使う、iloc のオフセットの欄と mdat の新しい位置の表 |
| `cacheItemBoxesByItemIDTable` / `cachePropBoxByPropIndexTable` | `getItemBoxesByItemID()` / `getPropBoxesByPropIndex()` が最初に作る表 |

## box の配列

box は連想配列です。どの box にも次のキーがあります。

| キー | 内容 |
|---|---|
| `type` | 4 文字の type |
| `_offset` / `_length` | 元のデータの中の位置と長さ (ヘッダを含む) |
| `_largesize` | 長さが 64 ビット (size が 1) の box なら `true` |
| `_sizeZero` | 長さが 0 (親の終わりまで) の box なら `true` |
| `boxList` | 子の box の配列 (moov, trak, mdia, meta, dinf, iprp, ipco, iinf, iref, dref) |
| `version` / `flags` | FullBox (meta, hdlr, iloc, infe, ipma, ispe など) のとき |

主な box のキーです。

| type | キー |
|---|---|
| ftyp | `major`, `minor`, `alt` (互換ブランドの配列) |
| hdlr | `componentType`, `componentSubType`, `componentManufacturer`, `componentFlags`, `componentFlagsMask`, `componentName` |
| pitm | `itemID` |
| iinf | `count`, `boxList` (infe の列) |
| infe | `itemID`, `itemProtectionIndex`, `itemType` (version 2 以上), `itemName`, `contentType`, `contentEncoding` |
| iloc | `offsetSize`, `lengthSize`, `baseOffsetSize`, `reserved` (version 0) か `indexSize`, `itemCount`, `itemArray` |
| iloc の `itemArray` の要素 | `itemID`, `constructionMethod` (version 1 以上), `dataReferenceIndex`, `baseOffset`, `extentCount`, `extentArray` (`extentOffset`, `extentIndex` (version 1 以上), `extentLength`) |
| thmb / cdsc / dimg / auxl (iref の子) | `fromItemID`, `itemCount`, `itemArray` (`itemID` の列) |
| ipma | `entryCount`, `entryArray` (`itemID`, `associationCount`, `associationArray` (`essential`, `propertyIndex`)) |
| ispe | `width`, `height` |
| pasp | `hspace`, `vspace` |
| colr | `subtype` (`nclx`, `prof` など), `data` (残りのバイト列) |
| pixi | `channelCount`, `channelArray` (`bitsPerChannel` の列) |
| clap | `width_N`, `width_D`, `height_N`, `height_D`, `horizOff_N`, `horizOff_D`, `vertOff_N`, `vertOff_D` |
| irot | `angle` |
| auxC | `auxType`, `auxSubType` |
| hvcC | `profileSpace`, `tierFlag`, `profileIdc`, `profileCompatibilityFlags`, `constraintIndicatorFlags`, `levelIdc`, `chromaFormat`, `bitDepthLumaMinus8`, `bitDepthChromaMinus8`, `lengthSizeMinusOne` など、`nalArrays` (`array_completeness`, `reserved` (0 でないときだけ), `NALUnitType`, `nalus` (`nalUnitLength`, `nalUnit`)) |
| av1C | `marker`, `version`, `seq_profile`, `seq_level_idx_0`, `seq_tier_0`, `high_bitdepth`, `twelve_bit`, `monochrome`, `chroma_subsampling_x`, `chroma_subsampling_y`, `chroma_sample_position`, `initial_presentation_delay_present`, `initial_presentation_delay_minus_one`, `configOBUs` |
| mvhd / tkhd | 時刻、`timeScale` や `trackId`、`duration`、`matrix` など (表示用。build では元のバイト列を写す) |
| dref / url | `entryCount`, `boxList` / `location` |
| mdat | `data` (自分で入れたときだけ。無ければ元のバイト列を写す)。iloc と結びつくと `_mdatId` など (下の「iloc と mdat」) |

box の version による欄の幅の違い (iloc v2、iinf v1、infe v3、iref v1、ipma v1、pitm v1 の 32 ビットの ID や個数、mvhd・tkhd v1 の 64 ビットの時刻) に対応しています。

## parse

1. `parseBoxList()` が、範囲の終わりまで `parseBox()` を繰り返します。
2. `parseBox()` は長さと type を読み、type ごとに中身を解釈します。子を持つ box は `parseBoxList()` を呼びます。知らない type (mdat, idat, free など) は読み飛ばします。
3. 解釈が終わると、box の終わり (`_offset + _length`) に位置を合わせます。
4. 全体を読んだあと、iloc と mdat を結びつけます (下の「iloc と mdat」)。

## build

1. `buildBoxList()` が `buildBox()` を順に呼びます。`buildBox()` は長さの欄を仮に書いてから中身を書き、最後に長さを書き戻します。
2. 作り直すのは、上の表の box (mvhd, tkhd, auxC を除く) と、子を持つ box です。値を書き換えれば、その値で書かれます。
   それ以外 (mvhd, tkhd, auxC, idat, free, 知らない box) は、`data` (ヘッダを除くバイト列) があればそれを書き、無ければ `_offset` と `_length` を使って `_isobmffData` から中身を写します。どちらも無い box は例外になります。
3. 個数の欄 (iinf の count、ipma の entryCount、associationCount、iloc の itemCount など) は、配列の要素数から書きます。
4. 全体を書いたあと、iloc のオフセットの欄を、mdat の新しい位置に合わせて書き直します。

## iloc と mdat

parse の最後に、iloc の各 item と、そのデータがある mdat を結びつけます。

- `construction_method` が 0 で、`data_reference_index` が 0 (同じファイル) の item だけが対象です。
- item は、base_offset が 0 より大きければ base_offset を、そうでなければ最初の extent の extent_offset を見て、それが入っている mdat を探します。
- extent は、ファイル上の位置 (base_offset + extent_offset) が入っている mdat を探します。base_offset を使う item でも、extent ごとに別の mdat に結びつきます。
- 見つかると、mdat に `_mdatId` (乱数) を付け、item や extent に同じ `_mdatId` と、mdat の先頭 (ヘッダを含む) からの相対位置 `_offsetRelative` を入れます。
  mdat には、最後に結びついた item の `_itemID` と `_offsetRelative` も入ります。

build では、iloc を書くときにオフセットの欄の位置を `ilocOffsetFieldList` に、mdat を書くときにその位置を `mdatOffsetList` に覚えます。
最後に、`_mdatId` が同じ組ごとに「mdat の新しい位置 + `_offsetRelative`」を欄の幅 (1, 2, 4, 8 バイト) で書きます。それ以外の幅は例外になります。
base_offset を使う item の extent_offset には、そこから新しい base_offset を引いた値を書きます。負になる (mdat の順番を入れ替えた場合など) か欄に収まらなければ、例外になります。

`_mdatId` は乱数なので、ダンプの mdat の行は実行のたびに変わります。

## 長さ 0 と 64 ビットの長さ

- 長さ 0 の box は、親の終わり (最上位ならファイルの終わり) までとして読みます。build では、それが最上位の最後の box のままなら長さ 0 で書き、そうでなければ長さを書きます。
- 64 ビットの長さの box は、build でも 64 ビットの形 (size 1 と 8 バイトの長さ) で書きます。

## propTree と itemTree

`analyze()` が作ります。`tree()` は、まだ無ければ `analyze()` を呼んでから表示します。

`propTree` は ipco の property を 1 から数えた番号で引く配列で、各要素は `[type => 値]` です。

| type | 値 |
|---|---|
| ispe | `width`, `height` |
| colr | `subtype`。`prof` なら `prof` (ICC プロファイルの desc、読めなければ空、壊れていれば `illegal icc profile`) |
| hvcC | `profile`, `level`, `chroma`, `compatibility`, `constraint`, `bitdepthLuma`, `bitdepthChroma`, `nalArrays` |
| pixi | `channels` (チャンネルごとのビット数) |
| irot | `angle` |
| auxC | `auxType`, `auxSubType` |
| その他 | 空の配列 |

`itemTree` は item ID で引く配列で、各要素は次のキーを持ちます。

| キー | 内容 |
|---|---|
| `infe` | `["type" => itemType]` (version 0, 1 の infe では `null`) |
| `pitm` | 主画像なら空の配列 |
| `thmb` / `cdsc` / `auxl` | `["from" => 参照先の item ID]`。iref の fromItemID の item に付く |
| `dimg` | `["from" => 派生画像の item ID]`。派生画像を作る元の item に付く |
| `iloc` | `reference` (data_reference_index), `offset` (base_offset + 最初の extent_offset), `length` (extent の長さの合計)、version 1 以上なら `method` |
| `ipma` | `["essential" => 0/1, "index" => property 番号]` の列 |

## 派生クラス

```
IO_ISOBMFF          box の parse / build / dump / tree、iloc の書き直し
 ├─ IO_HEIF         HEVC ビットストリームの格納・抽出
 ├─ IO_AVIF         AVIF のボックスを解析・編集
 └─ IO_F4V          F4V のボックスを解析・表示
```

IO_HEIF と IO_AVIF に共通するボックスの解析・書き出しは、IO_ISOBMFF の `parse()` と `build()` が担当します。どちらのメソッドも内部で IO_Bit を使います。

[IO_HEIF](https://github.com/yoya/IO_HEIF/wiki/Design) は、このボックス処理に加えて HEVC の NAL ユニットも扱います。読み書きの経路は方向によって異なります。

- `fromHEVC()` は、`IO_HEIF_HEVC` 経由で `IO_HEVC::parse()` に HEVC の解析を委ねます。IO_Bit を使うのはこの解析側です。IO_HEIF は IDR の NAL ユニットに 4 バイトの長さを付けて `mdat` に収め、パラメータセットなどから `hvcC` を作ります。組み立てたボックスは `boxTree` に格納します。`mdat` と `iloc` には `_mdatId` と `_offsetRelative` を設定するので、親クラスの `build()` で書き出す際にオフセットが更新されます。
- `toHEVC()` は、選択したアイテムの `hvcC` からパラメータセットを取り出し、`iloc` が指すデータ領域を順番につなぎます。ここではメソッド自身が IO_Bit を使い、各 NAL ユニットの長さを `getUI32BE()` で読みます。パラメータセットと画像の NAL ユニットは、それぞれに開始コード `00 00 00 01` を付けて標準出力に書きます。

[IO_HEIF の実装](https://github.com/yoya/IO_HEIF/blob/master/IO/HEIF.php) · [HEVC 入力の処理](https://github.com/yoya/IO_HEIF/blob/master/IO/HEIF/HEVC.php)

- [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki/Design) では、親クラスの IO_ISOBMFF が `av1C` を含む AVIF のボックスを解析します。
- [IO_F4V](https://github.com/yoya/IO_F4V/wiki) も親クラスの解析処理を使います。`sample/f4vdump.php` で F4V のボックス構造を表示できます。
- IO_HEIF と IO_AVIF の `sample/` は、ここの `isobmff*.php` のクラス名を替えたものです。

box の配列のキーやプロパティの名前を変えると、これらが壊れます。

# 実装詳細

## オプション

`parse()` と `build()`、`dump()` は `$opts` を受け取ります。

| キー | 使うメソッド | 内容 |
|---|---|---|
| `restrict` | parse | hvcC の予約ビットの食い違いと、box の長さと中身の食い違いを、警告でなく例外にする。hvcC の NAL の配列の予約ビットが 0 でないときも例外にする (`restrict` が無ければ、警告を出さずに値を `reserved` に残し、build でそのまま書く) |
| `debug` | parse, build | box ごとに `DEBUG: ...` を標準エラーに出す |
| `typeonly` | dump | type (と version, flags) だけを、字下げして出す |
| `hexdump` | dump | box ごとに 16 進ダンプを付ける (子を持つ box は最初の子の手前まで) |

## エラー

- 例外になるもの: box の長さが 8 未満、64 ビットの長さが 16 未満、データが足りない、mvhd・tkhd の version が 0, 1 以外、dref の entryCount と子の数の食い違い、hdlr の名前に NUL が無い。
  `parseBoxList()` は例外を通す前に `ERROR type:<type>` を標準エラーに出すので、どの box の中で起きたかが分かります。
- `restrict` が無いときの食い違い (上の「オプション」) は、メッセージを標準エラーに出して続けます。
- build で、`boxList` を持つ box の type が上の 10 種類以外のとき、ipma の property 番号が欄 (7 または 15 ビット) に収まらないときや関連付けが 255 件を超えるとき、元の位置も `data` も無い box があるときは例外になります。iloc と結びつかない mdat は、何も出さずに中身をそのまま書きます。

## ダンプ

`dump()` は、最上位の box の前に `|` の行、子の box には深さの数だけ `|-` を付け、`type:<type>(offset:<位置> len:<長さ>):<説明>` の行と、type ごとの値を出します。
個別の表示が無い box は、キーと値をそのまま出します (mdat の `_mdatId` などもこれで出ます)。

# 既知の制限

- `removeBoxByType()` が直すのは ipma の property の番号だけ。infe を消しても iloc や iref の item は残る (item ごと消すには `removeItemByID()` を使う)。ipco そのものを消しても ipma は残る。
- `removeItemByID()` は item のデータ (mdat, idat の中身) を残すので、ファイルは小さくならない。扱うのは最上位の meta だけで、grpl があるときや、解釈しない種類の iref の参照があるときは例外になる。
- `appendICCProfile()` は、すでに colr (prof) がある item にも、もう 1 つ足す。足した property が 128 番目以降なら、ipma の flags の bit 0 を立てて property 番号を 15 ビットに広げる。32767 番を超える場合や、1 item の関連付けが 255 件を超える場合は例外になる。
- `getItemBoxesByItemID()`, `getPropBoxesByItemID()`, `getPropBoxesByPropIndex()` の表と、`propTree` / `itemTree` は、`parse()`, `removeBoxByType()`, `removeItemByID()`, `appendICCProfile()` が消し、次に使うときに作り直される。`boxTree` を直接書き換えたときは `invalidateBoxCaches()` を呼ぶ。消した `propTree` / `itemTree` は `analyze()` か `tree()` で作り直す。
- ipco と ipma がそれぞれ 1 つでないと、`getPropBoxesByItemID()` などは例外になる。
- hdlr の名前が NUL で終わっていないファイルは、`restrict` に関係なく読めない。
- build で作り直さない box (mvhd, tkhd, auxC, 知らない box) は、個々の値を書き換えても反映されない。`data` にヘッダを除くバイト列を入れれば、それを書く。元の位置 (`_offset`, `_length`) も `data` も無いと例外になる。
- a1op, a1lx, clli, mdcv などの property や、minf より下の box は解釈しない (build では元のバイト列を写す)。
- `tree()` は av1C の中身を出さない。
- `getTypeDescription()` などをグローバル関数として定義しているので、同じ名前の関数を定義する他のライブラリと一緒には読めない。
