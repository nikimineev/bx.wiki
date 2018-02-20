В файле template.php пишем:

```js  
BX.message({
   TEMPLATE_PATH: '<? echo $this->GetFolder(); ?>'
});
```
И в файле script.js получаем этот путь:

```js    
BX.message('TEMPLATE_PATH');
```