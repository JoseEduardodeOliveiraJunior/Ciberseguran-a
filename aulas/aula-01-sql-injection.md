# Aula 01 — SQL Injection

## Objetivo e ambiente

Entender como a entrada de uma busca pode alterar uma consulta SQL e expor informações do banco no bWAPP. Execute apenas no laboratório autorizado. Para uma segunda versão do exercício, com outras capturas, consulte [Tarefa-sql-injection.md](../Tarefa-sql-injection.md).

## Processo

### 1. Acessar a aplicação e observar a busca

Faça login com a conta fornecida pelo laboratório e abra **SQL Injection (Search/GET)**. Pesquise um filme conhecido para observar o comportamento normal. O relatório original começa pelo acesso como administrador e pela exploração das informações disponíveis; as capturas abaixo documentam essas telas.

![Aula 01: acesso à aplicação](./imagens-docx/image1.png)

![Aula 01: exploração das informações disponíveis](./imagens-docx/image2.png)

### 2. Verificar indícios de injeção e identificar o SGBD

Envie uma aspa simples (`'`) no campo de busca. Se o programa concatenar esse texto diretamente à consulta, a aspa poderá quebrar a sintaxe SQL. Compare com a busca normal: uma mensagem de erro é um indício, mas deve ser interpretada junto da resposta e do contexto. No relatório, o erro apontou para **MySQL**.

![Aula 01: teste da aspa simples e identificação do SGBD](./imagens-docx/image3.png)

### 3. Descobrir a quantidade de colunas

Teste valores crescentes com `ORDER BY`, um de cada vez. O número indica a posição de uma coluna no resultado; ao pedir uma posição inexistente, a consulta falha. O documento registra sucesso até 7 e erro em 8. Logo, **a consulta retorna 7 colunas**. A sequência correta é testar `ORDER BY 1`, depois `ORDER BY 2` e assim por diante — não `ORDER BY 1,2,3...` como se isso testasse uma coluna por tentativa.

![Aula 01: primeiro teste de quantidade de colunas](./imagens-docx/image4.png)

![Aula 01: teste adicional de quantidade de colunas](./imagens-docx/image5.png)

### 4. Identificar a base e as tabelas

Com sete colunas confirmadas, `UNION SELECT` pode juntar uma segunda consulta com a mesma quantidade de campos. A função `database()` retorna o nome da base atual; o relatório registrou **bwapp**. Uma coluna refletida na página precisa conter esse valor para que ele apareça na resposta.

![Aula 01: identificação da base bwapp](./imagens-docx/image6.png)

Em seguida, a visão `information_schema.tables` permitiu consultar nomes de tabelas da base `bwapp`. Foram observadas **blog**, **heroes**, **movies** e **users**. Essa etapa consulta metadados, não os registros das tabelas.

![Aula 01: enumeração das tabelas](./imagens-docx/image7.png)

### 5. Identificar colunas e demonstrar o impacto

Ao filtrar `information_schema.columns` pela tabela `users`, o relatório encontrou `id`, `login`, `password`, `email`, `secret`, `activation_code`, `activated`, `reset_code` e `admin`.

![Aula 01: colunas da tabela users](./imagens-docx/image8.png)

Por fim, a consulta à tabela `users` demonstrou exposição de login, valor do campo `password` e atributo `admin`. O campo `password` apareceu como **hash**, não como senha em texto claro. Não é possível afirmar qual algoritmo foi usado apenas por essa captura. Mascare valores de credenciais ao compartilhar o relatório.

![Aula 01: evidência da exposição de dados](./imagens-docx/image9.png)

## Análise e correção

A causa provável é a concatenação da entrada do usuário no SQL. A correção principal é usar consultas parametrizadas; também devem ser aplicados privilégios mínimos no banco, mensagens de erro seguras e testes de regressão. A validação após a correção deve mostrar que a busca normal funciona e que a aspa é tratada como dado.

## Conclusão

A sequência de testes confirmou, no laboratório, que a entrada alterou a consulta e permitiu consultar estrutura e registros fora da busca de filmes.
