#Categorias

##Paginate
Exibe uma página de registros, pode ser passado como parâmetro via array:

* pageSize: Quantidade de registros a ser exibida por página
* start: Ponto inicial da paginação
* Qualquer outro parâmetro descrito na documentação da api

``` php
$response = $client->categories()->paginate(['pageSize' => 100, 'start' => 0]);
```

##Get
Exibe os dados de 1 registro em específico, deve ser passado como parâmetro em integer:

* Id do registro

``` php
// sendo 45 o id do registro em questão
$response = $client->categories()->get(45);
```

#Subcategorias
Dentro do endpoint de categorias, é possível também buscar pelas subcategorias de uma categoria em específico.

##Paginate

É possível passar os mesmos parâmetros do paginate de categoria.

``` php
// sendo 45 o id da categoria a ser exibido as subcategorias
$response = $client->categories()->subcategories(45)->paginate();
```

##Get

``` php
// sendo 45 o id da categoria, e 142 o id da subcatgoria
$response = $client->categories()->subcategories(45)->get(142);
```