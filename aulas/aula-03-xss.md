# Aula 03 — XSS armazenado

## Objetivo e ambiente

Demonstrar, no blog do bWAPP, que conteúdo inserido por um usuário pode ser armazenado e executado quando a página é aberta novamente. Use apenas o laboratório.

## Processo

### 1. Acessar o exercício

Faça login na aplicação e selecione **Cross-Site Scripting — Stored (Blog)**. O documento registra uma conta de laboratório `A.I.M.` com senha `bug`. Observe o conteúdo original da página antes de enviar qualquer texto.

![Aula 03: tela de acesso](./imagens-docx/image15.png)

![Aula 03: seleção do blog vulnerável](./imagens-docx/image16.png)

### 2. Testar a execução de JavaScript

Insira no campo vulnerável um `<script>` com `alert()` e publique a mensagem. Se o alerta aparecer ao visualizar a página, o navegador interpretou a entrada como código, em vez de tratá-la como texto. O relatório registrou a exibição do alerta.

![Aula 03: inserção do alerta](./imagens-docx/image17.png)

![Aula 03: alerta exibido](./imagens-docx/image18.png)

### 3. Restaurar o laboratório

Use o botão de reset do bWAPP antes da próxima demonstração. Isso remove o conteúdo persistido e impede que um teste interfira na interpretação do seguinte.

![Aula 03: primeiro reset, primeira captura](./imagens-docx/image19.png)

![Aula 03: primeiro reset, segunda captura](./imagens-docx/image20.png)

### 4. Observar a alteração do DOM

O relatório usou `document.body.innerHTML = ""` para esvaziar o corpo da página. Quando a entrada é executada, o conteúdo visível desaparece. A demonstração evidencia que o impacto de XSS não se limita a mostrar um alerta: o script pode modificar a interface.

![Aula 03: alteração do conteúdo, primeira captura](./imagens-docx/image21.png)

![Aula 03: página após a alteração](./imagens-docx/image22.png)

### 5. Restaurar e testar a inserção de imagem

Após outro reset, o relatório registrou um script que limpa o conteúdo, cria um elemento `Image`, define seu `src` e o adiciona ao `body`. Isso mostra como uma página vulnerável pode exibir conteúdo diferente do original. A imagem de referência vinha de uma URL pública; para repetir a experiência, prefira um arquivo local do laboratório.

![Aula 03: segundo reset](./imagens-docx/image23.png)

![Aula 03: teste de inserção da imagem](./imagens-docx/image24.png)

![Aula 03: página com a imagem](./imagens-docx/image25.png)

## Análise e correção

A causa é a renderização de conteúdo não confiável como HTML executável. A correção é escapar a saída conforme o contexto; caso HTML seja necessário, usar uma sanitização confiável. Uma Content Security Policy pode limitar o impacto, mas não substitui a correção. Após corrigir, o texto enviado deve aparecer sem executar JavaScript.

## Conclusão

O laboratório demonstrou XSS armazenado por três efeitos observáveis: alerta, remoção do conteúdo e inserção de uma imagem.
