# Aula 04 — BeEF

## Objetivo e ambiente

Entender como um XSS armazenado pode carregar um script externo no navegador e conectá-lo ao painel do BeEF. O experimento se limita ao bWAPP e a um navegador controlado pelo próprio aluno no laboratório.

## Processo

### 1. Iniciar o BeEF

Inicie o servidor BeEF e abra a interface de gerenciamento no navegador do laboratório. O documento registra a inicialização e o acesso ao painel, mas o comando mostrado com `-h` pode apenas exibir a ajuda, dependendo da instalação; confirme a execução pelo painel e pela porta em escuta, não pelo texto do comando.

![Aula 04: painel do BeEF](./imagens-docx/image26.png)

### 2. Abrir o blog vulnerável

No bWAPP, escolha **Cross-Site Scripting — Stored (Blog)**. Esse exercício permite armazenar conteúdo que será renderizado quando alguém abrir o blog. Use apenas o navegador preparado para a atividade.

![Aula 04: acesso ao bWAPP, primeira captura](./imagens-docx/image27.png)

![Aula 04: seleção do exercício, segunda captura](./imagens-docx/image28.png)

### 3. Inserir o hook e verificar a conexão

No campo vulnerável, o relatório inseriu uma tag `script` que referencia o `hook.js` do BeEF em `127.0.0.1:3000`. Ao abrir a página, o navegador carrega o script. Se o painel mostrar esse navegador como **Online Browser**, há evidência de que a execução ocorreu. `127.0.0.1` aponta para a própria máquina do navegador; em máquinas distintas, esse endereço precisa ser adaptado à rede isolada do laboratório.

![Aula 04: preparação do campo vulnerável](./imagens-docx/image29.png)

![Aula 04: inserção do hook](./imagens-docx/image30.png)

![Aula 04: navegador conectado ao BeEF](./imagens-docx/image31.png)

### 4. Observar a demonstração Pretty Theft

O documento registra o módulo **Pretty Theft** no menu de engenharia social. Ele exibe uma interface falsa de autenticação no navegador conectado. O resultado descrito é a exibição dessa interface e a possibilidade de observar os dados enviados. Para reproduzir a aula, use apenas credenciais fictícias e um navegador de teste; não registre senhas verdadeiras.

![Aula 04: seleção do módulo Pretty Theft](./imagens-docx/image32.png)

![Aula 04: configuração do módulo](./imagens-docx/image33.png)

![Aula 04: resultado da demonstração](./imagens-docx/image34.png)

### 5. Observar a Fake Notification Bar

O relatório também apresenta a **Fake Notification Bar (Firefox)**. Ela imita uma mensagem do navegador e pode direcionar o usuário a uma URL configurada. Na aula, o resultado observado foi a barra visível e um redirecionamento após a interação. Use somente um destino inofensivo no laboratório.

![Aula 04: seleção da Fake Notification Bar](./imagens-docx/image35.png)

![Aula 04: configuração da barra](./imagens-docx/image36.png)

![Aula 04: barra exibida no navegador](./imagens-docx/image37.png)

### 6. Encerrar o teste

Remova o conteúdo armazenado no blog, feche o navegador de teste e encerre o servidor. Registre que o navegador não aparece mais como conectado.

## Análise e correção

O BeEF não é a causa inicial da falha: ele aproveita o XSS armazenado para executar código no navegador. A correção prioritária é impedir esse XSS com escape contextual ou sanitização apropriada; CSP, isolamento e proteção de sessão ajudam a reduzir o impacto.

## Conclusão

O relatório mostra uma cadeia de efeitos: conteúdo armazenado no blog, execução de script externo e interação com o navegador de laboratório a partir do painel.
