# Zoop SDK
### Definindo seu cliente de Requisição (Guzzle ou Zend Http)
Para utilizar o Zend Http em projetos de nível comercial passe a flag Zend logo após as configurações
do vendedor.

para entender como a abstração do Guzzle ou Zend Http funcionam nessa aplicação, acesse meu segundo projeto:
[https://packagist.org/packages/italodeveloper/guzzle-zend](https://packagist.org/packages/italodeveloper/guzzle-zend)

```php
$client = new ZoopClient(
    Config::configure($token, $marketplace, $vendedor, 'ZEND')
);
```
### Instanciando o cliente para utilização.
``` php
<?php
use Zoop\Core\Config;
use Zoop\ZoopClient;

require __DIR__ . '/../vendor/autoload.php';

$token = 'zpk_test_Xxxxxx'; /** Token gerado ADM Mkt Zoop */
$marketplace = 'd0024d3f01ea4xxxxxxxxxx'; /* ID do Marketplace **/
$vendedor = '38e0c71e9c7c465080bxxxxxxxxx'; /** ID do vendedor do marketplace */

$client = new ZoopClient(
    Config::configure($token, $marketplace, $vendedor)
);
```