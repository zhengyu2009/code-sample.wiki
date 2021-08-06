<pre><code>
php8.0 update
nullsafe operator
echo $user?->profile()?->name() ?? 'not provided';

match expression
case文の分かりやすいバージョン


/**
 * 文字列
 * Array
 * 日時
 * CSVコード変換
*/

/***** 文字列 *****/
// Spread operator
function f($req, $opt = null, ...$params) {
    // $params は配列で、残りのすべての引数が含まれます
    printf('$req: %d; $opt: %d; パラメータ数: %d'."\n",
           $req, $opt, count($params));
}

// 文字置換
str_replace('もと', '置換', '対象文字列');

// 文字削除：パターンマッチし、replace 100cm->100
preg_replace('/^([1-9]\d*)cm$/', '$1', '100cm');

/***** Array *****/
// 連想配列作成
$ar = array('key1' => 'value1');
$ar = array_merge($ar, array('key2', 'value2');
$ar = $ar + array('key3' => 'value3');
$ar['key4'] = 'value4';

// Array
in_array("value", $array);

// array_sliceで連想配列でも番号で値をとれる
$ar = array('a'=>'apple', 'b'=>'banana', '42'=>'pear', 'd'=>'orange');
print_r(array_slice($ar, 0, 3));
print_r(array_slice($ar, 0, 3, true));
/*
Array
(
    [a] => apple
    [b] => banana
    [0] => pear
)
Array
(
    [a] => apple
    [b] => banana
    [42] => pear
)
*/

// 配列の列と行を置換え、未精査
$trans = $rows ? call_user_func_array('array_map', array_merge(array(null), $rows)) : array();

/***** 日時 *****/
// Carbon format変更
\Carbon\Carbon::parse($holiday->updated_at)->format('Y/m/d H:i:s');

/***** CSVコード変換 *****/
$fp = fopen(...);
while ($row = fgetcsv($fp)) {
    // Excel対策
    if (mb_detect_encoding(implode($row), "SJIS-win, UTF-8", true) == "SJIS-win") {
        mb_convert_variables('UTF-8', 'SJIS-win', $row);
    }
}
</code></pre>