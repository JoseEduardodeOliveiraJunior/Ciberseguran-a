# Aula 08 — Investigação de lentidão

## Objetivo e limites do registro

O relatório não informa o nome da atividade, o comando utilizado, o alvo exato nem uma medição de referência. Ele apresenta três imagens e relata que a página passou a demorar aproximadamente **18 segundos**, **30 segundos** e **mais de um minuto** para carregar. Por isso, esta aula documenta as observações, mas não atribui uma causa técnica confirmada.

## Processo documentado

### 1. Observar a ação realizada

A primeira imagem acompanha o relato de que um comando enviou vários pacotes. O texto não reproduz o comando, sua taxa, duração nem o ambiente. A captura pode ajudar a identificar o contexto, mas não basta para reconstruir o procedimento com segurança.

![Aula 08: ação registrada no relatório](./imagens-docx/image55.png)

### 2. Medir a primeira demora

O documento afirma que uma página levou cerca de **18 segundos** para carregar. Para avaliar esse resultado, seria preciso saber o tempo normal da mesma página, como ele foi medido e se outras variáveis da rede mudaram.

### 3. Acompanhar o aumento do tempo

A segunda captura é acompanhada da anotação **30 s**.

![Aula 08: registro de aproximadamente 30 segundos](./imagens-docx/image56.png)

A terceira é acompanhada da anotação **mais de um minuto para acessar uma página**.

![Aula 08: registro superior a um minuto](./imagens-docx/image57.png)

## O que falta para concluir a análise

É necessário registrar aplicação e ambiente, comando ou ação exata, quantidade de tráfego, tempo de carregamento antes do teste, método de medição, número de repetições e estado do sistema após a interrupção. Sem isso, a lentidão observada não prova por si só qual mecanismo a causou.

## Próxima verificação no laboratório

Em um ambiente isolado e autorizado, meça primeiro o tempo de resposta sem a ação. Depois acompanhe a mesma página durante o teste e após seu encerramento, mantendo as condições comparáveis. Registre os tempos e os recursos do servidor. Não envie tráfego de teste a serviços externos.

## Conclusão

O material mostra uma degradação aparente do tempo de carregamento, mas não traz dados suficientes para nomear a vulnerabilidade nem confirmar sua causa. A atividade permanece pendente de complementação.
