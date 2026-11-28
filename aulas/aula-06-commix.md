# Aula 06 — Commix

## Objetivo e ambiente

Validar de forma automatizada a suspeita de Command Injection no bWAPP. O ZAP ajuda a localizar a requisição; o Commix testa o parâmetro `target` no ambiente autorizado.

## Processo

### 1. Abrir o navegador com o ZAP

Inicie o OWASP ZAP e abra seu navegador. Assim, o histórico registra as requisições enviadas pela aplicação. Confira se o navegador aponta para o bWAPP do laboratório.

![Aula 06: abertura do ZAP](./imagens-docx/image47.png)

![Aula 06: navegador iniciado pelo ZAP](./imagens-docx/image48.png)

### 2. Acessar o exercício

Faça login no bWAPP e abra **OS Command Injection**. O formulário executa uma consulta DNS a partir de um domínio informado pelo usuário.

![Aula 06: acesso ao bWAPP](./imagens-docx/image49.png)

![Aula 06: seleção de OS Command Injection](./imagens-docx/image50.png)

![Aula 06: formulário do exercício](./imagens-docx/image51.png)

### 3. Localizar a requisição no ZAP

Envie uma consulta normal com `google.com.br`. No histórico, selecione a requisição `POST` e examine o corpo `target=google.com.br&form=submit`. O campo `target` contém o domínio enviado e é o ponto testado. Registre o método, a URL e a resposta sem divulgar cookies de sessão.

![Aula 06: consulta DNS registrada](./imagens-docx/image52.png)

![Aula 06: parâmetro target no histórico](./imagens-docx/image53.png)

### 4. Executar o teste automatizado

No comando do relatório, `-u` indica a página `commandi.php`, `--data` fornece o corpo da requisição `POST`, e `INJECT_HERE` marca onde o Commix colocará as entradas de teste. `--cookie` mantém a sessão autenticada e `security_level=0` seleciona o nível de laboratório. `--flush-session` descarta resultados em cache de execuções anteriores. O identificador `PHPSESSID` apresentado no documento é antigo; use apenas uma sessão nova do seu laboratório.

**Resultado registrado:** o Commix indicou `target` como injetável e abriu um pseudo-terminal. O documento não apresenta um comando posterior executado nele; portanto, a conclusão sustentada é a identificação do ponto de injeção.

![Aula 06: resultado do Commix](./imagens-docx/image54.png)

## Análise e correção

O teste automatizado complementa a demonstração manual da aula 05. Corrija a aplicação eliminando a passagem da entrada do usuário ao shell, usando API segura para DNS, validação do domínio e privilégios mínimos. Repita o teste após a correção.

## Conclusão

No laboratório, a requisição capturada pelo ZAP forneceu ao Commix o parâmetro `target`, que foi identificado como vulnerável.
