# Classe `n_tree` 

Árvore n-ária de busca.

#### Parâmetros
* `N` Número de nós filhos por nó 

* `T` Tipo de valor armazenado na árvore

## Resumo

 Membros                        | Descrições                              
--------------------------------|---------------------------------------------
[`n_tree`](#classen__tree_1a8976720b944489bf99586869e65ed002)`()` | Construtor.
[`n_tree`](#classen__tree_1aa981ec8be6406345cbcaff6d7b6b3b03)`(const `[`n_tree`](#classen__tree)` & model)` | Construtor de cópia.
[`n_tree`](#classen__tree)` & `[`operator=`](#classen__tree_1ae5b9073c708be234d33bb97af1eb33d7)`(const `[`n_tree`](#classen__tree)` & model)` | Operador de cópia.
[`~n_tree`](#classen__tree_1a6750a357ff7ec2c0a40d8fcf38fa988b)`()` | Destrutor.
`bool `[`is_leaf`](#classen__tree_1acc5ed6a2f28348816c02208791d3630e)`()` | Determina se a árvore é uma folha.
`bool `[`empty`](#classen__tree_1ab7a9910d64a08b840294349d06984e5f)`()` | Determina se a árvore está vazia.
`T `[`min`](#classen__tree_1a4205cec41cb3710b80544811ff3339ca)`()` | Obtém o menor valor da árvore.
`T `[`max`](#classen__tree_1a3758784928e16b6c011e354b0601c79a)`()` | Obtém o maior valor da árvore.
`T `[`pop`](#classen__tree_1add15af93d9ac2c682a0068fcc03a3d98)`()` | Remove o maior valor da árvore e retorna.
`T `[`popleft`](#classen__tree_1a5bb691b544baa55b6b8afadcf1b72da1)`()` | Remove o menor valor da árvore e retorna.
`void `[`insert`](#classen__tree_1ab6f1d0b1e19410a8430b5481b62124d3)`(const T & data)` | Insere uma informação na árvore.
`void `[`remove`](#classen__tree_1a21f0b953de21e6e503f9d888118d6c5c)`(const T & data)` | Exclui uma informação da árvore.
`bool `[`includes`](#classen__tree_includes)`(const T & data)` | Determina se uma informação existe na árvore.

## Membros

#### [`n_tree`](#classen__tree_1a8976720b944489bf99586869e65ed002)`()` 

Construtor.

#### [`n_tree`](#classen__tree_1aa981ec8be6406345cbcaff6d7b6b3b03)`(const `[`n_tree`](#classen__tree)` & model)` 

Construtor de cópia.

#### Parâmetros
* `model` Objeto modelo

#### [`n_tree`](#classen__tree)` & `[`operator=`](#classen__tree_1ae5b9073c708be234d33bb97af1eb33d7)`(const `[`n_tree`](#classen__tree)` & model)` 

Operador de cópia.

#### Parâmetros
* `model` Objeto modelo 

#### Retorna
[n_tree](#classen__tree)& Cópia do objeto modelo

#### [`~n_tree`](#classen__tree_1a6750a357ff7ec2c0a40d8fcf38fa988b)`()` 

Destrutor.

#### `bool `[`is_leaf`](#classen__tree_1acc5ed6a2f28348816c02208791d3630e)`()` 

Determina se a árvore é uma folha.

#### Retorna
true se a árvore for uma folha 

#### Retorna
false caso contrário

#### `bool `[`empty`](#classen__tree_1ab7a9910d64a08b840294349d06984e5f)`()` 

Determina se a árvore está vazia.

#### Retorna
true se a árvore não tiver nenhum elemento ou nó filho 

#### Retorna
false caso contrário

#### `T `[`min`](#classen__tree_1a4205cec41cb3710b80544811ff3339ca)`()` 

Obtém o menor valor da árvore.

#### Retorna
T Menor valor contido na árvore

#### `T `[`max`](#classen__tree_1a3758784928e16b6c011e354b0601c79a)`()` 

Obtém o maior valor da árvore.

#### Retorna
T Maior valor contido na árvore

#### `T `[`pop`](#classen__tree_1add15af93d9ac2c682a0068fcc03a3d98)`()` 

Remove o maior valor da árvore e retorna.

#### Retorna
T Maior valor contido na árvore

#### `T `[`popleft`](#classen__tree_1a5bb691b544baa55b6b8afadcf1b72da1)`()` 

Remove o menor valor da árvore e retorna.

#### Retorna
T Menor valor contido na árvore

#### `void `[`insert`](#classen__tree_1ab6f1d0b1e19410a8430b5481b62124d3)`(const T & data)` 

Insere uma informação na árvore.

#### Parâmetros
* `data` Dados a serem inseridos na árvore

#### `void `[`remove`](#classen__tree_1a21f0b953de21e6e503f9d888118d6c5c)`(const T & data)` 

Exclui uma informação da árvore.

#### Parâmetros
* `data` Dados a serem removidos

#### `bool `[`includes`](#classen__tree_includes)`(const T & data)`

Determina se uma informação existe na árvore

#### Parâmetros
* `data` Dados a serem procurados

Gerado por [Moxygen](https://sourcey.com/moxygen)