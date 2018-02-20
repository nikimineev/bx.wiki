Перегруппировка массива элементов в структуру **Раздел -> элементы**
Элементы без раздела останутся в `$arResult['ITEMS']`

```php
$secArr = [];

/* получаем список ID разделов  */
foreach ($arResult['ITEMS'] as $key => $value) 
{
	if ( $value['IBLOCK_SECTION_ID'] && !in_array($value['IBLOCK_SECTION_ID'], $secArr) )
	{
		array_push($secArr, $value['IBLOCK_SECTION_ID']);
	}
}

/* достаем все поля */
$q = CIBlockSection::GetList(
	array('SORT'=>'ASC'),
	array('IBLOK_ID'=>$arParams['IBLOCK_ID'], 'ID' => $secArr),
	false,
	array('ID','NAME','PICTURE','DESCRIPTION'),
	false
);

while ($s = $q->getNext()){
	$arResult['SECTIONS'][$s['ID']] = $s;
}

/* собираем все структуру: раздел -> eлементы */
foreach ($arResult['ITEMS'] as $key => $value) 
{
	if ($value['IBLOCK_SECTION_ID'])
	{
		$arResult['SECTIONS'][$value['IBLOCK_SECTION_ID']]['ITEMS'][] = $value;
		unset($arResult['ITEMS'][$key]);
	}
}

unset($secArr);
```