# Aula 05 — Command Injection

## Objetivo e ambiente

Verificar, no exercício **OS Command Injection** do bWAPP, se a entrada usada para uma consulta DNS também pode executar comandos do sistema. Restrinja o teste à máquina virtual autorizada; não altere arquivos nem serviços.

## Processo

### 1. Acessar o exercício

Faça login no bWAPP e selecione **OS Command Injection**. Observe o formulário e identifique o campo que recebe um domínio para consulta. Antes de testar caracteres especiais, registre a resposta normal.

![Aula 05: login no bWAPP](./imagens-docx/image38.png)

![Aula 05: seleção do exercício](./imagens-docx/image39.png)

![Aula 05: formulário de consulta](./imagens-docx/image40.png)

### 2. Estabelecer a linha de base com DNS

Insira `google.com.br`. O relatório descreve que a aplicação executou uma consulta `nslookup` e retornou um endereço IP. Esse passo mostra a função esperada: resolver um domínio, sem executar outro comando.

![Aula 05: envio do domínio](./imagens-docx/image41.png)

![Aula 05: resultado da consulta DNS](./imagens-docx/image42.png)

### 3. Identificar o usuário do processo

No laboratório, foi enviado `google.com.br; id`. Em um shell vulnerável, `;` separa dois comandos: após a consulta DNS, `id` mostra a identidade do processo. O resultado registrado foi `www-data`, com `uid=33` e `gid=33`. Isso confirma que a entrada chegou à interpretação do shell.

![Aula 05: resultado do comando id](./imagens-docx/image43.png)

### 4. Observar o diretório de trabalho

O teste `google.com.br; pwd` mostrou o diretório de execução. O relatório registrou `/owaspbwa/bwapp-git/bWAPP`. Esse caminho descreve a instalação específica do laboratório, não um caminho universal do bWAPP.

![Aula 05: diretório de trabalho](./imagens-docx/image44.png)

### 5. Listar arquivos e informações do sistema

Com `google.com.br; ls`, o relatório obteve nomes de arquivos do diretório atual, como `commandi.php`, `commandi_blind.php` e `login.php`. Com `google.com.br; uname -a`, registrou o host `owaspbwa`, kernel `2.6.32-25-generic-pae` e arquitetura `i686`. Não é necessário inspecionar ou alterar outros diretórios para demonstrar a falha.

![Aula 05: listagem de arquivos](./imagens-docx/image45.png)

![Aula 05: informações do sistema](./imagens-docx/image46.png)

## Análise e correção

A causa provável é construir um comando do sistema concatenando a entrada do formulário. O `;` foi interpretado pelo shell e iniciou outro comando. Prefira uma API de resolução DNS que não invoque shell; se um processo externo for indispensável, passe argumentos sem interpretação de shell, valide o domínio por allowlist e execute com privilégios mínimos.

## Conclusão

O contraste entre a consulta DNS normal e o retorno de `id` confirma a execução de comandos adicionais no ambiente do laboratório.
