#Marcas

##Paginate
Exibe uma página de registros, pode ser passado como parâmetro via array:

* pageSize: Quantidade de registros a ser exibida por página
* start: Ponto inicial da paginação
* Qualquer outro parâmetro descrito na documentação da api

``` php
$response = $client->brands()->paginate(['pageSize' => 100, 'start' => 0]);
```

##Get
Exibe os dados de 1 registro em específico, deve ser passado como parâmetro em integer:

* Id do registro

``` php
// sendo 45 o id do registro em questão
$response = $client->brands()->get(45);
```

#Modelos
Dentro do endpoint de marcas, é possível também buscar pelos modelos de uma marca em específico

##Paginate

É possível passar os mesmos parâmetros do paginate de marcas.

``` php
// sendo 45 o id da marca a ser exibido os modelos
$response = $client->brands()->models(45)->paginate();
```

##Get

``` php
// sendo 45 o id da marca, e 142 o id do modelo
$response = $client->brands()->models(45)->get(142);
```

[← Categorias e Subcategorias](https://github.com/julianobailao/php-db1-api-client/wiki/Categorias-e-Subcategorias) | [Embalagens →](https://github.com/julianobailao/php-db1-api-client/wiki/Embalagens)