[[Home]] > [[利用方|Usage]]

# 利用方

メソッドの一覧は [[機能|API]]、box の配列のキーは [[設計|Design]]、コマンドラインのスクリプトは [[サンプル一覧|Samples]] にあります。
例の `input.avif` は、IO_AVIF に入っている `avif-samples/bbb_4k.avif` (3840x2160、AV1 の画像と Exif の item) です。

## 読む

```php
require_once 'IO/ISOBMFF.php';

$data = file_get_contents('input.avif');
$isobmff = new IO_ISOBMFF();
$isobmff->parse($data);

foreach ($isobmff->boxTree as $box) {
    echo $box["type"], " offset:", $box["_offset"], " len:", $box["_length"], PHP_EOL;
}
// ftyp offset:0 len:32
// meta offset:32 len:305
// free offset:337 len:64
// mdat offset:401 len:31204
```

構造をそのまま見るには `$isobmff->dump()`、property と item の一覧は `$isobmff->tree()` で表示します (出力は [[サンプル一覧|Samples]])。

## box を探す

```php
// 指定した種類の box を、木全体から集める
foreach ($isobmff->getBoxesByTypes(["ispe"]) as $box) {
    echo $box["width"], "x", $box["height"], PHP_EOL;      // 3840x2160
}
// item 1 に結びついた property (ipma の順)
foreach ($isobmff->getPropBoxesByItemID(1) as $box) {
    echo $box["type"], " ";                                // ispe colr av1C pixi
}
// item 2 に関わる box (infe, pitm, iref の子)
foreach ($isobmff->getItemBoxesByItemID(2) as $box) {
    echo $box["type"], " ";                                // infe cdsc
}
```

## item のデータを取り出す

`analyze()` で作る `itemTree` に、item のデータの位置が入っています。

```php
$isobmff->analyze();
var_export($isobmff->itemTree[2]);
// array (
//   'infe' => array ('type' => 'Exif'),
//   'cdsc' => array ('from' => 1),
//   'iloc' => array ('reference' => 0, 'offset' => 31389, 'length' => 216),
// )

$iloc = $isobmff->itemTree[2]["iloc"];
$exif = substr($data, $iloc["offset"], $iloc["length"]);   // 216 バイト。先頭 4 バイトの後に "II*\0"
```

`offset` は base_offset と最初の extent_offset の和、`length` は extent の長さの合計です。
extent が 1 つで、データが mdat にある (`method` が無いか 0) item なら、この `substr()` で取り出せます。

## 編集して書き出す

```php
$isobmff = new IO_ISOBMFF();
$isobmff->parse(file_get_contents('input.avif'));

// 値を書き換える (ここでは ftyp の互換ブランドから MA1B を外す)
$dummy = null;
$isobmff->applyFunctionToBoxTree($isobmff->boxTree, function(&$box, &$dummy) {
    if ($box["type"] === "ftyp") {
        $box["alt"] = array_values(array_diff($box["alt"], ["MA1B"]));
    }
}, $dummy);
// box を消す
$isobmff->removeBoxByType(["iref"]);
// ICC プロファイルを足す (ipco に colr を足し、ipma の全 item に結びつける)
$isobmff->appendICCProfile(file_get_contents('sRGB.icc'));

file_put_contents('output.avif', $isobmff->build());
```

書き出したものを読み直すと、次のようになります。

```php
$out = new IO_ISOBMFF();
$out->parse(file_get_contents('output.avif'));
echo implode(",", $out->getBoxesByTypes(["ftyp"])[0]["alt"]);   // mif1,avif,miaf
echo count($out->getBoxesByTypes(["iref"]));                   // 0
foreach ($out->getPropBoxesByItemID(1) as $box) {
    echo $box["type"], " ";                                    // ispe colr av1C pixi colr
}
```

meta が伸びて mdat が後ろに動きますが、build が iloc のオフセットを書き直すので、画像はそのまま読めます。

- `applyFunctionToBoxTree()` のコールバックは、box を参照 (`&$box`) で受け取ると書き換えられます。3 番目の引数も参照で渡すので、変数にしてから渡します。
- `removeBoxByType()`, `removeItemByID()`, `appendICCProfile()` は、`getPropBoxesByItemID()` などの表を消すので、編集したあとも同じインスタンスで調べ直せます。`applyFunctionToBoxTree()` などで `boxTree` を直接書き換えたときは、`invalidateBoxCaches()` を呼んでから調べます。

## 書き戻しの確認

何も変えずに `build()` すると、bbb_4k.avif では元と同じバイト列になります。

```php
$data = file_get_contents('input.avif');
$isobmff = new IO_ISOBMFF();
$isobmff->parse($data);
var_dump($isobmff->build() === $data);   // bool(true)
```
