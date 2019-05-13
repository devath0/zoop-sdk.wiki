# Compradores
Essa abstração é a nivel do marketplace não do subvendedor do mesmo.

## Instanciando o Cliente
```php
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
Criando o comprador dentro do marketplace configurado.
``` php
try {
    $comprador = $client->createBuyer([
        'first_name' => 'Ricardo Pedrosa',
        'taxpayer_id' => '11836128770',
        'email' => 'ricardo.pedrosa@zoop.co',
        'address' => [
            'line1' => 'Av Americas, 500',
            'line2' => 'Citta América',
            'neighborhood' => 'Barra da Tijuca',
            'city' => 'Rio de Janeiro',
            'state' => 'RJ',
            'postal_code' => '22845046',
            'country_code' => 'BR'
        ],
    ]);
    print_r($comprador);
} catch(\Exception $e){
    echo $e->getMessage() . PHP_EOL;
}
```