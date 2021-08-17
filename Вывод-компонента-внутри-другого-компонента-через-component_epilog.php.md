Иногда необходимо вывести компонент внутри другого компонента. При этом при включенном кеше второго компонента, у вложенных будут отображаться не актуальные данные. Для решения данной проблемы можно использовать файл component_epilog.php

**Внимание!** Данный метод не будет работать, если вложенный компонент работает на AJAX

1. В шаблон основного компонента (файл template.php) добавляем буферизацию вывода

```php
<?if(!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();
$this->setFrameMode(true);
// начинаем буферизацию вывода
ob_start();

// тут разметка и код основного компонента.

//В месте, где должен находиться вложенный компонент, ставим метку
#BLOCK#
?>

<?
// передаем данные буфера вывода в файл component_epilog.php
$this->__component->SetResultCacheKeys(array("CACHED_TPL"));
$this->__component->arResult["CACHED_TPL"] = @ob_get_contents();
ob_get_clean();
?>
```

2. В файле component_epilog.php делаем вызов вложенного компонента и всей необходимой разметки
```php
<? require($_SERVER["DOCUMENT_ROOT"] . "/bitrix/header.php");
/**
 * @var CMain $APPLICATION
 * @var array $arResult
 */
  
// callback function
$replacer = function ($matches) use ($APPLICATION) {
  ob_start();
  // тут вставляем разметку, вызовы компонентов и т.д.
    
  return ob_get_clean();
};

// находим метку и заменяем ее на результат работы нашей функции
echo preg_replace_callback(
  "/#BLOCK#/is" . BX_UTF_PCRE_MODIFIER,
  $replacer,
  $arResult["CACHED_TPL"]
);
```