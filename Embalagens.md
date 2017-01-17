##Paginate
Exibe uma página de registros, pode ser passado como parâmetro via array:

* pageSize: Quantidade de registros a ser exibida por página
* start: Ponto inicial da paginação
* Qualquer outro parâmetro descrito na documentação da api

``` php
$response = $client->packages()->paginate(['pageSize' => 100, 'start' => 0]);
```

##Get
Exibe os dados de 1 registro em específico, deve ser passado como parâmetro em integer:

* Id do registro

``` php
// sendo 45 o id do registro em questão
$response = $client->packages()->get(45);
```

[← Marcas e Modelos](https://github.com/julianobailao/php-db1-api-client/wiki/Marcas-e-Modelos) | [Linhas de produtos →](https://github.com/julianobailao/php-db1-api-client/wiki/Linhas-de-produtos)