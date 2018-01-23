O ProjectX implementa dois tipos de árvores no banco de dados: Tabela de adjacência e Aninhamento de nós. Embora, os dois utilizam algoritmos diferentes, ambos utilizam a mesma interface de interação cuja informação serão detalhadas nesta seção.

***

## Acesso
  * Para acessar a web api, a partir do endereço base (url para execução do WAR), utilize o seguinte:
    * /node: para utilizar a árvore implementada por Aninhamento de Nós;
    * /node0: para utilizar a árvore implementada por Tabela de Adjacência;
  * Para fins de exemplo, será utilizado a notação "/node" tanto para se referir ao um ou outro.
  * Importante lembrar que cada implementação possui sua própria tabela no banco de dados.

***
## Operações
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
    * Insere um nó na árvore;
    * **URL**: ../node;
    * Modelo de Requisição(Request):
        * **String** code
        * **String** description
        * **int** parentID
        * **String** detail
    * Modelo de Resposta (Response):
      * **boolean** hasError
      * **String** error
      * **boolean** hasWarning
      * **String** warning
      * **int** id
  * PUT:
    * Edita um nó na árvore;
    * **URL**: ../node;
    * Modelo de Requisição(Request):
        * **String** code
        * **String** description
        * **int** parentID
        * **String** detail
        * **int** id
    * Modelo de Resposta (Response):
      * **boolean** hasError
      * **String** error
      * **boolean** hasWarning
      * **String** warning
      * **int** id
  * DELETE:
    * Deleta um nó específico e seus nós filhos;
    * **URL**: ../node/{param};
      * **{param}**: id do nó base que deseja deletar;
    * Modelo de Resposta (Response):
      * **boolean** hasError
      * **String** error
      * **boolean** hasWarning
      * **String** warning
      * **String** result