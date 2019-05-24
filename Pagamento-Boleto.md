## Criando boleto de pagamento com a SDK
```php
try {
	$boleto = $client->generateTicket(array(
	    'amount' => 42.99,
	    'description' => 'Pagamento Zoop',
	    'top_instructions' => 'Instruções de pagamento',
	    'body_instructions' => 'Não receber após a data de vencimento.',
	    'expiration_date' => (string)date('Y-m-d'),
	    'payment_limit_date' => (string)date('Y-m-d')
	),  'idDoUsuarioCriadoNaZoop', 'idDoSeuPagamentoLocal');
	print_r($boleto);
} catch(\Exception $e){
    echo $e->getMessage() . PHP_EOL;
}
```