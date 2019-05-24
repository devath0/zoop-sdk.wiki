# Compradores
Essa abstração é a nível do marketplace não do subvendedor do mesmo.

## Criando o comprador dentro do marketplace configurado.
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
## Listando todos os compradores do Markeplace
``` php
try {
  $compradores = $client->getAllBuyers();
  print_r($compradores);
} catch(\Exception $e){
    echo $e->getMessage() . PHP_EOL;
}
```
## Recuperando detalhes do comprador
``` php
try {
  $comprador = $client->getBuyer('5345634635');
  print_r($comprador);
} catch(\Exception $e){
    echo $e->getMessage() . PHP_EOL;
}
```
## Deletando comprador do Marketplace
``` php
try {
  $response = $client->deleteBuyer('5345634635');
  print_r($response );
} catch(\Exception $e){
    echo $e->getMessage() . PHP_EOL;
}
```