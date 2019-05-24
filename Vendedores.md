## Recuperando detalhes do vendedor
```php
try {
  $vendedor = $client->getSeller('5345634635');
  print_r($vendedor);
} catch(\Exception $e){
    echo $e->getMessage() . PHP_EOL;
}
```
## Recuperando detalhes de todo os vendedores do Marketplace
```php
try {
  $vendedores = $client->getAllSellers();
  print_r($vendedores);
} catch(\Exception $e){
    echo $e->getMessage() . PHP_EOL;
}
```