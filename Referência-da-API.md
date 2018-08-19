# Classe `n_tree` 

Árvore n-ária de busca.

#### Parâmetros
* `N` Número de nós filhos por nó 

* `T` Tipo de valor armazenado na árvore

## Resumo

 Membros                        | Descrições                              
--------------------------------|---------------------------------------------
`public inline  `[`n_tree`](#classn__tree_1a8976720b944489bf99586869e65ed002)`()` | Construtor.
`public inline  `[`n_tree`](#classn__tree_1aa981ec8be6406345cbcaff6d7b6b3b03)`(const `[`n_tree`](#classn__tree)` & model)` | Construtor de cópia.
`public inline `[`n_tree`](#classn__tree)` & `[`operator=`](#classn__tree_1ae5b9073c708be234d33bb97af1eb33d7)`(const `[`n_tree`](#classn__tree)` & model)` | Operador de cópia.
`public inline  `[`~n_tree`](#classn__tree_1a6750a357ff7ec2c0a40d8fcf38fa988b)`()` | Destrutor.
`public inline bool `[`is_leaf`](#classn__tree_1acc5ed6a2f28348816c02208791d3630e)`()` | Determina se a árvore é uma folha.
`public inline bool `[`empty`](#classn__tree_1ab7a9910d64a08b840294349d06984e5f)`()` | Determina se a árvore está vazia.
`public inline T `[`min`](#classn__tree_1a4205cec41cb3710b80544811ff3339ca)`()` | Obtém o menor valor da árvore.
`public inline T `[`max`](#classn__tree_1a3758784928e16b6c011e354b0601c79a)`()` | Obtém o maior valor da árvore.
`public inline T `[`pop`](#classn__tree_1add15af93d9ac2c682a0068fcc03a3d98)`()` | Remove o maior valor da árvore e retorna.
`public inline T `[`popleft`](#classn__tree_1a5bb691b544baa55b6b8afadcf1b72da1)`()` | Remove o menor valor da árvore e retorna.
`public inline void `[`insert`](#classn__tree_1ab6f1d0b1e19410a8430b5481b62124d3)`(const T & data)` | Insere uma informação na árvore.
`public inline void `[`remove`](#classn__tree_1a21f0b953de21e6e503f9d888118d6c5c)`(const T & data)` | Exclui uma informação da árvore.

## Membros

#### `public inline  `[`n_tree`](#classn__tree_1a8976720b944489bf99586869e65ed002)`()` 

Construtor.

#### `public inline  `[`n_tree`](#classn__tree_1aa981ec8be6406345cbcaff6d7b6b3b03)`(const `[`n_tree`](#classn__tree)` & model)` 

Construtor de cópia.

#### Parâmetros
* `model` Objeto modelo

#### `public inline `[`n_tree`](#classn__tree)` & `[`operator=`](#classn__tree_1ae5b9073c708be234d33bb97af1eb33d7)`(const `[`n_tree`](#classn__tree)` & model)` 

Operador de cópia.

#### Parâmetros
* `model` Objeto modelo 

#### Retorna
[n_tree](#classn__tree)& Cópia do objeto modelo

#### `public inline  `[`~n_tree`](#classn__tree_1a6750a357ff7ec2c0a40d8fcf38fa988b)`()` 

Destrutor.

#### `public inline bool `[`is_leaf`](#classn__tree_1acc5ed6a2f28348816c02208791d3630e)`()` 

Determina se a árvore é uma folha.

#### Retorna
true se a árvore for uma folha 

#### Retorna
false caso contrário

#### `public inline bool `[`empty`](#classn__tree_1ab7a9910d64a08b840294349d06984e5f)`()` 

Determina se a árvore está vazia.

#### Retorna
true se a árvore não tiver nenhum elemento ou nó filho 

#### Retorna
false caso contrário

#### `public inline T `[`min`](#classn__tree_1a4205cec41cb3710b80544811ff3339ca)`()` 

Obtém o menor valor da árvore.

#### Retorna
T Menor valor contido na árvore

#### `public inline T `[`max`](#classn__tree_1a3758784928e16b6c011e354b0601c79a)`()` 

Obtém o maior valor da árvore.

#### Retorna
T Maior valor contido na árvore

#### `public inline T `[`pop`](#classn__tree_1add15af93d9ac2c682a0068fcc03a3d98)`()` 

Remove o maior valor da árvore e retorna.

#### Retorna
T Maior valor contido na árvore

#### `public inline T `[`popleft`](#classn__tree_1a5bb691b544baa55b6b8afadcf1b72da1)`()` 

Remove o menor valor da árvore e retorna.

#### Retorna
T Menor valor contido na árvore

#### `public inline void `[`insert`](#classn__tree_1ab6f1d0b1e19410a8430b5481b62124d3)`(const T & data)` 

Insere uma informação na árvore.

#### Parâmetros
* `data` Dados a serem inseridos na árvore

#### `public inline void `[`remove`](#classn__tree_1a21f0b953de21e6e503f9d888118d6c5c)`(const T & data)` 

Exclui uma informação da árvore.

#### Parâmetros
* `data` Dados a serem removidos

Gerado por [Moxygen](https://sourcey.com/moxygen)