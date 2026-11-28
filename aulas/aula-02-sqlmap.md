# Aula 02 — SQLmap

## Objetivo e ambiente

Validar automaticamente uma suspeita de SQL Injection na aplicação **Mutillidae**, usando o **OWASP ZAP** para observar as requisições e o **SQLmap** para testar o parâmetro. Use somente o laboratório autorizado e substitua endereços e sessão pelos valores atuais do seu ambiente.

## Processo

### 1. Abrir o navegador pelo ZAP

Inicie o ZAP e escolha o navegador integrado. Assim, as requisições feitas no navegador passam pelo proxy e aparecem no histórico. Confirme que o navegador está usando a sessão do laboratório.

![Aula 02: ZAP e seleção do navegador](./imagens-docx/image10.png)

### 2. Acessar a página de informações do usuário

Abra a aplicação Mutillidae e navegue até a função que consulta os dados de uma conta. Faça uma consulta normal antes do teste: isso estabelece a resposta esperada e permite identificar a URL, o método HTTP e os parâmetros enviados.

![Aula 02: acesso à aplicação, primeira captura](./imagens-docx/image11.png)

![Aula 02: acesso à aplicação, segunda captura](./imagens-docx/image12.png)

### 3. Inspecionar a requisição

No histórico do ZAP, selecione a requisição de `user-info.php`. O endereço registrado contém `username`, `password` e `user-info-php-submit-button`. Identifique qual campo recebe a entrada do usuário e se a resposta muda conforme o valor enviado. O cookie de sessão é necessário apenas quando a página exige autenticação; não reutilize o valor antigo do relatório.

![Aula 02: requisição observada no histórico](./imagens-docx/image13.png)

![Aula 02: parâmetros da requisição](./imagens-docx/image14.png)

### 4. Validar com SQLmap

O relatório executou o SQLmap contra a URL da página, por meio do proxy local do ZAP, enviando a sessão autenticada. A opção `-u` indica a URL, `--proxy` faz o tráfego passar pelo ZAP e `--cookie` envia a sessão. Para uma validação focada, selecione somente o parâmetro `username` e evite opções de extração de dados.

**Resultado registrado:** `username` foi identificado como vulnerável, o SGBD foi reconhecido como MySQL e apareceram técnicas *boolean-based blind* e *error-based*. Na primeira, diferenças entre respostas verdadeiras e falsas revelam informação; na segunda, mensagens de erro ajudam a identificar a falha.

O passo 4 do documento original repete o comando do passo 3 e não apresenta novo resultado. Portanto, não há evidência de uma segunda descoberta.

## Análise e correção

O teste automatizado confirma a suspeita, mas o relatório deve guardar a requisição original, as opções utilizadas e um trecho mínimo do resultado. Corrija a aplicação com consultas parametrizadas, privilégios mínimos e tratamento seguro de erros. Repita o teste para verificar que `username` deixou de ser interpretado como SQL.

## Conclusão

No ambiente de aula, a ferramenta apontou SQL Injection no parâmetro `username` da página de informações do usuário.
