**Задача:** Все файлы на сайте будут храниться в инфоблоке, надо сделать так, что бы по шорткоду (`#FILE_LINK_<ID>#)` можно было подменить ссылку на "настоящий урл файла". Такое может пригодиться, если один и тот же файл используется на многих страницах сайта, и при перезаливаве файла не падали ссылки на этот файла.

Поможет событие OnEndBufferContent - Вызывается при выводе буферизированного контента.

В init.php

```php
use \Bitrix\Main\EventManager;
use \Bitrix\Main\Loader;
Loader::includeModule('iblock');

EventManager::getInstance()->addEventHandler('main', 'OnEndBufferContent','substitutionFileLinks');

function substitutionFileLinks(&$buffer)
{	
	global $APPLICATION;
	
	if (strpos( $APPLICATION->GetCurDir() , '/bitrix/admin/' ) === false)
	{
		$IBLOCK_ID = 144;
		$pattern = '/\#FILE\_LINK\_([0-9]+)\#/';
		preg_match_all($pattern, $buffer, $matches);

		$fileArr = (isset($matches[1]) && !empty($matches[1])) ? $matches[1] : false;

		if (is_array($fileArr))
		{
			$replaceArr = array();

			$q = CIBlockElement::GetList(
				array(),
				array('IBLOCK_ID' => $IBLOCK_ID, 'ID'=> $fileArr, 'ACTIVE'=>'Y'),
				false,
				false,
				array('ID', 'PROPERTY_FILE')
			);

			while ($f = $q->getNext())
			{
				if ($f['PROPERTY_FILE_VALUE'])
					$replaceArr['#FILE_LINK_'. $f['ID'] .'#'] = CFile::GetPath($f['PROPERTY_FILE_VALUE']);
			}

			if (count($replaceArr))
				$buffer = str_replace(array_keys($replaceArr), array_values($replaceArr), $buffer);
		}
	}		
}
```

**Использование**
В любой ссылке можно теперь прописать:
```html 
<a href="#FILE_LINK_1234#">Само обновляющаяся ссылка на файл</a>
```
