Суть проблемы: при отправки формы (из модуля Веб-формы), не понятно с какой страницы отправили форму.

Решение:
1. Заходим в настройки нашей формы, вкладка поля.
2. Создаем 2 поля: `PAGE_URL` и `PAGE_TITLE` и сохраняем.
3. Открываем init.php
```php

use \Bitrix\Main\EventManager;
use \Bitrix\Main\Loader;
Loader::includeModule('form');

EventManager::getInstance()->addEventHandler('form', 'onAfterResultAdd','setPagePropsFromFrom');

function setPagePropsFromFrom($FORM_ID,	$RESULT_ID){
	global $APPLICATION;
	CForm::GetDataByID($FORM_ID, $form, $questions, $answers, $dropdown, $multiselect,'Y');

	if (array_key_exists('PAGE_TITLE', $questions))
		CFormResult::SetField($RESULT_ID, 'PAGE_TITLE', $APPLICATION->getTitle(false, true));

	if (array_key_exists('PAGE_URL', $questions))
		CFormResult::SetField($RESULT_ID, 'PAGE_URL', 	$APPLICATION->getCurPageParam());
}

```
4. И последним шагом добавляем эти поля в почтовый шаблон (Они уже там будут присутствовать)