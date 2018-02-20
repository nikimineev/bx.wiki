```php
$sectionArr = [];

foreach ($arResult['ITEMS'] as $key => $value) {
	$sectionArr[$value['IBLOCK_SECTION_ID']][] = $value;
}

$q = CIBlockSection::GetList(
	array('SORT'=>'ASC'),
	array('IBLOK_ID'=>$arParams['IBLOCK_ID'], 'ID' => array_keys($sectionArr)),
	false,
	array('ID','NAME','PICTURE','DESCRIPTION'),
	false
);

while ($res = $q->getNext()){
	$items['ITEMS'] = $sectionArr[$res['ID']];
	$arResult['SECTIONS'][] = array_merge($res,$items);
}
```