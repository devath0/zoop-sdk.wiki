## Criando pagamento com cartão de credito.
O segundo parâmetro passado para SDK é opcional e pode ser utilizado para guardar na zoop (e recuperar posteriormente via webhook) o id do pagamento local na sua aplicação.
``` php
try {
  $pagamento = $client->payCreditCard(array(
      'description' => 'Plano Nitro',
      'amount' => 49.99,
      'card' => array(
          'card_number' => '5201561050024014',
          'holder_name' => 'João Silva',
          'expiration_month' => '03',
          'expiration_year' => '2018',
          'security_code' => '123',
      )
  ), 'seuIdPagamentoLocal');
  print_r($pagamento);
} catch(\Exception $e){
    echo $e->getMessage() . PHP_EOL;
}
```