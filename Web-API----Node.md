O ProjectX implementa dois tipos de árvores no banco de dados: Tabela de adjacência e Aninhamento de nós. Aqui mostrarei a interface disponível para cada um dos tipos:

* /node
Usa a árvore por aninhamento de nós. Possui as seguintes funções
  * GET:
    * Obtém todos os nós das árvores;
    * URL: ../node;
    * Modelo de Resposta (Response):
      * **boolean** hasError
      * **String** error
      * **boolean** hasWarning
      * **String** warning
      * **Array<ModelArrayNode>** root
        * **int** id
        * **String** code
        * **String** description
        * **int** parentID
        * **String** detail
        * **Array<ModelArrayNode>** children

  * GET:
    * Obtém um nó específico e seus nós filhos;
    * **URL**: ../node/{param};
      * **{param}**: id do nó que deseja obter;
    * Modelo de Resposta (Response):
      * **boolean** hasError
      * **String** error
      * **boolean** hasWarning
      * **String** warning
      * **String** warning
      * **Array<ModelSimpleNode>** nodes
        * **int** id
        * **String** code
        * **String** description
        * **int** parentID
        * **String** detail
        * **boolean** hasChildren

  * POST:
  * PUT:
  * DELETE:

* /node0