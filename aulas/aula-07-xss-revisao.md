# Aula 07 — XSS: revisão

## Objetivo e ambiente

Repetir a demonstração básica de XSS armazenado no blog do bWAPP. Esta seção do relatório retoma parte da aula 03; não apresenta uma técnica nova.

## Processo

### 1. Acessar o bWAPP

Entre com a conta de laboratório. O documento menciona `A.I.M.` e a senha `bug`. A imagem abaixo é a mesma usada na aula 03, porque o relatório reutiliza essa captura.

![Aula 07: acesso ao bWAPP; imagem reutilizada da aula 03](./imagens-docx/image15.png)

### 2. Abrir o blog vulnerável

Selecione **Cross-Site Scripting — Stored (Blog)**. Antes de enviar o teste, observe o conteúdo da página para poder comparar o estado original com a resposta após a publicação.

![Aula 07: seleção do blog; imagem reutilizada da aula 03](./imagens-docx/image16.png)

### 3. Inserir e observar o alerta

O relatório informa que foi publicado um elemento `script` com uma chamada a `alert()`. Quando a página renderizou a mensagem, o alerta apareceu. Isso indica que o conteúdo publicado foi interpretado como JavaScript. A seção da aula 07 **não contém uma captura própria do alerta**; o resultado é textual. Para as capturas da mesma demonstração, veja a [aula 03](./aula-03-xss.md).

### 4. Restaurar a aplicação

Remova a mensagem de teste ou use o reset do laboratório. Ao documentar a atividade, registre a entrada enviada, o local de publicação e o que ocorreu ao abrir a página novamente.

## Análise e correção

O problema está na apresentação de conteúdo não confiável como HTML executável. A saída deve receber escape adequado ao contexto; HTML permitido exige sanitização confiável. O teste de regressão deve mostrar o texto publicado sem executar o alerta.

## Conclusão

A aula revisa o efeito básico de XSS armazenado e confirma, pelo relato do documento, a exibição do alerta.
