# Lambda vs ECS: qual a melhor base para a tela de Investimentos?

> **Para que serve este documento:** ajudar a decidir qual "motor" (tecnologia que faz o sistema rodar) deve ficar por trás da **tela inicial de investimentos** do nosso app — aquela que mostra todos os investimentos do cliente reunidos em um só lugar.
>
> A decisão é entre duas opções da AWS (nossa nuvem): **Lambda** e **ECS**. Comparamos as duas sob três olhares: **velocidade para aguentar muitos acessos, custo e estabilidade**.
>
> 💡 Todos os termos técnicos estão explicados no **[Dicionário](#dicionário-de-termos)** no final.

---

## 1. Resumo em 30 segundos

Essa tela tem três características que pesam na decisão:

1. **O cliente está olhando e esperando.** Ele abre o app e quer ver seus investimentos *agora*. Lentidão aqui vira frustração e perda de confiança.
2. **Ela junta informações de vários lugares.** Para montar a tela, o sistema precisa "perguntar" para vários outros sistemas (renda fixa, fundos, previdência, saldo, etc.) e juntar tudo.
3. **Tem horários de pico previsíveis.** Abertura de mercado, manhã, fechamento e dias de notícia importante — todo mundo abre o app ao mesmo tempo.

**Conclusão:** para essa tela específica, o **ECS** tende a ser a escolha mais segura, porque entrega uma experiência **mais rápida e estável** para o cliente. O **Lambda** é ótimo para tarefas que rodam "nos bastidores" e de vez em quando, mas tem um ponto fraco justamente onde mais importa aqui: a velocidade na hora do pico.

### Comparação rápida

| O que importa | Lambda | ECS |
|---|---|---|
| Aguentar picos repentinos de acesso | 🟢 Excelente | 🟡 Bom |
| Velocidade **estável** para o cliente | 🟡 Tem tropeços | 🟢 Excelente |
| Custo quando há **pouco** acesso | 🟢 Mais barato | 🟡 Mais caro |
| Custo quando há **muito** acesso o tempo todo | 🟡 Fica caro | 🟢 Mais barato |
| Trabalho da equipe para manter | 🟢 Baixo | 🟡 Médio |
| Conversar bem com os outros sistemas | 🟡 Limitado | 🟢 Excelente |

---

## 2. Entendendo as duas opções (sem tecniquês)

### 🔹 Lambda — "liga e desliga sob demanda"

Imagine um time de atendentes que só existem quando há um cliente na fila. Chegou um cliente, "nasce" um atendente para ele; terminou, o atendente "desaparece". Você só paga pelos segundos em que cada atendente trabalhou.

**Vantagens:**
- **Aguenta picos muito bem.** Se chegarem 10 mil clientes de uma vez, "nascem" 10 mil atendentes na hora.
- **Barato quando há pouco movimento.** Sem clientes, custo zero — você não paga por ninguém parado.
- **Pouco trabalho para a equipe manter.** A AWS cuida de quase tudo.

**Desvantagens:**
- **O "tempo de aquecimento".** Quando um atendente novo "nasce", ele demora um pouquinho para começar a atender (de frações de segundo a alguns segundos). Bem na hora do pico — quando muitos atendentes novos precisam nascer — isso deixa **uma parte dos clientes esperando mais**.
- **Não mantém "linha aberta" com os outros sistemas.** Como cada atendente vive pouco, ele precisa "fazer uma nova ligação" toda vez que vai falar com outro sistema. Isso é mais lento e ainda pode sobrecarregar esses outros sistemas.
- **Fica caro se o movimento é alto o tempo todo.** Pagar por atendente-por-segundo o dia inteiro sai mais caro que ter uma equipe fixa.

### 🔹 ECS — "equipe fixa, sempre de prontidão"

Imagine uma equipe de atendentes que fica sempre no balcão, pronta. Quando o movimento aumenta, você chama reforços; quando diminui, dispensa alguns. Você paga pela equipe enquanto ela está lá.

**Vantagens:**
- **Resposta sempre rápida e estável.** Os atendentes já estão "aquecidos" — não tem aquele tempo de espera inicial. **Esse é o maior trunfo para a tela do cliente.**
- **Mantém "linha aberta" com os outros sistemas.** Como os atendentes vivem mais, eles deixam ligações já abertas e reaproveitam — mais rápido e mais gentil com os outros sistemas.
- **Mais barato quando o movimento é alto e constante.**

**Desvantagens:**
- **Reforço demora um pouco mais a chegar.** Chamar atendentes novos leva alguns minutos (contra segundos do Lambda). A solução é manter sempre uma "folga" de gente pronta.
- **Custa mesmo quando está parado.** A equipe fica no balcão e é paga, mesmo sem clientes.
- **Dá um pouco mais de trabalho para a equipe configurar e manter.**

> **Observação:** o ECS tem duas "sub-versões" (Fargate e EC2). Para a nossa tela, a recomendada é a **Fargate**, que dá o equilíbrio certo entre praticidade e desempenho. A versão EC2 só compensa em situações muito específicas de grande escala — detalhes no [Dicionário](#dicionário-de-termos).

---

## 3. Comparando ponto a ponto

### 💨 Velocidade para aguentar acessos

- **Lambda** reage **mais rápido** a picos repentinos (atendentes nascem na hora).
- **ECS** escala de forma **mais previsível e mais segura** para os outros sistemas.
- ⚠️ **Cuidado importante:** numa tela que junta informações de vários sistemas, o Lambda escalar "rápido demais" pode **sobrecarregar e derrubar** esses outros sistemas — todo mundo "ligando" ao mesmo tempo. O ECS controla melhor esse risco.

### 💰 Custo

| Quanto de acesso? | Quem é mais barato? |
|---|---|
| Pouco ou muito irregular | **Lambda** (paga só pelo uso) |
| Médio, com picos | **Depende** (empate técnico) |
| Muito e constante (o dia todo) | **ECS** |

> ⚠️ **Importante:** preços da AWS mudam com o tempo. Os valores reais devem ser calculados na **calculadora oficial da AWS**, com os números reais de acesso do nosso app. Esta tabela mostra a **tendência**, não números fechados.

### 🛡️ Estabilidade (continuar funcionando mesmo com problemas)

As duas opções são confiáveis e funcionam em mais de um "data center" ao mesmo tempo (se um cair, o outro segura). 

A diferença está em **como o sistema se comporta quando um dos outros sistemas falha**. O ECS oferece um ambiente mais natural para colocar "redes de proteção" — por exemplo, mostrar "saldo indisponível, tente novamente" sem travar a tela inteira. O Lambda também consegue, mas exige mais cuidado no desenho.

---

## 4. Por que isso importa ainda mais em um banco

- **Velocidade = confiança.** Ver os investimentos rapidinho faz parte da experiência. Lentidão passa insegurança. ➡️ favorece **ECS**.
- **Conversa segura entre sistemas.** A troca de informações entre os sistemas internos é "blindada" (criptografada). Manter "linha aberta" (ECS) torna isso mais rápido e barato. O Lambda precisa "refazer a blindagem" com mais frequência.
- **Proteger os outros sistemas.** A equipe fixa do ECS funciona como um "controle de fluxo" natural, evitando que picos derrubem os sistemas vizinhos.
- **Regras e auditoria (Banco Central, LGPD).** As duas opções atendem às exigências. Vale validar com o time de Segurança.
- **Mostrar o que deu certo.** Se um sistema vizinho falhar, a tela deve mostrar o que conseguiu carregar e avisar sobre o que faltou — em vez de quebrar inteira.

---

## 5. Checklist rápido de decisão

Marque o que vale para o seu caso:

| Pergunta | Se SIM, aponta para |
|---|---|
| A tela precisa ser sempre rápida para o cliente, sem tropeços? | **ECS** |
| Tem muito acesso durante todo o horário comercial? | **ECS** |
| A tela junta informações de muitos sistemas? | **ECS** |
| O acesso é raro, imprevisível ou de baixo volume? | **Lambda** |
| A equipe quer o mínimo de trabalho de manutenção? | **Lambda** |
| É uma tarefa de "bastidor" (não é o cliente esperando na tela)? | **Lambda** |

---

## 6. Recomendação final

### ✅ Escolha principal: **ECS (Fargate)** para a tela de investimentos

Porque ela é voltada ao cliente, precisa de velocidade estável e junta dados de vários sistemas. O ECS:
- elimina o "tempo de aquecimento" que o cliente sentiria;
- mantém "linha aberta" com os outros sistemas (mais rápido e mais seguro);
- aguenta os picos de mercado de forma previsível;
- exige um trabalho de manutenção apenas moderado.

### 🔄 Use **Lambda** para as tarefas de bastidor

Como cálculos preparados com antecedência, notificações, alertas e processos que rodam de tempos em tempos — onde o "tempo de aquecimento" não atrapalha ninguém e o custo por uso compensa.

### 🌟 O melhor dos dois mundos (recomendado na prática)

**Não precisamos escolher só um.** O padrão mais maduro é:
- **ECS** para a tela que o cliente vê e espera (caminho crítico);
- **Lambda** para o que roda nos bastidores (alertas, consolidações, tarefas eventuais).

Assim entregamos **rapidez onde o cliente sente** e **economia onde a carga é irregular**.

---

## 7. Próximos passos

1. **Levantar os números reais:** quantos acessos no pico, quanto tempo a tela leva para juntar os dados, etc.
2. **Calcular o custo dos cenários** na calculadora oficial da AWS, com esses números.
3. **Fazer um teste prático** medindo a velocidade real das duas opções.
4. **Validar com Segurança** os requisitos de proteção e auditoria.
5. **Definir as "redes de proteção"** (o que fazer quando um sistema vizinho falha).
6. **Registrar a decisão** em um documento oficial, com os motivos.

---

## Dicionário de termos

Caso queira se aprofundar ou consultar os termos técnicos do documento original:

| Termo técnico | O que significa, em palavras simples |
|---|---|
| **AWS** | A "nuvem" onde nossos sistemas rodam (provedor de infraestrutura da Amazon). |
| **BFF** (*Backend for Frontend*) | Um sistema "montador de tela": ele junta dados de vários lugares e entrega prontinho para o app. No nosso caso, é o que monta a tela de investimentos. |
| **Compute** | O "motor" que faz o sistema rodar. Lambda e ECS são dois tipos de motor. |
| **Lambda** | Modelo "liga e desliga sob demanda": só existe (e só é cobrado) quando há um acesso. Também chamado de *serverless* puro. |
| **ECS** | Modelo de "equipe fixa": o sistema fica sempre de prontidão. Tem duas versões: **Fargate** (a AWS cuida da base, recomendada para nós) e **EC2** (damos mais trabalho de manutenção, só vale em escala muito grande). |
| **Fan-out / Agregação** | Quando um sistema "pergunta" para vários outros ao mesmo tempo e junta as respostas. É o que a nossa tela faz. |
| **Síncrono** | "Ao vivo": o cliente está esperando a resposta na tela naquele momento (≠ tarefa de bastidor). |
| **Cold start** (*tempo de aquecimento*) | O atraso que o Lambda tem ao "ligar" uma execução nova antes de começar a responder. |
| **Latência** | O tempo que o sistema leva para responder. Quanto menor, melhor. |
| **p90 / p99** | Forma de medir a experiência da maioria. "p90 = 1 segundo" significa que 90% dos clientes foram atendidos em até 1 segundo; "p99" olha os 99% — ou seja, mostra se uma pequena parcela está esperando demais (a "cauda" lenta). |
| **Connection pooling** (*"linha aberta"*) | Reaproveitar conexões já abertas com outros sistemas, em vez de abrir uma nova toda vez. Mais rápido e mais leve. |
| **mTLS** | A "blindagem" (criptografia com identificação dos dois lados) usada na conversa entre sistemas internos do banco. |
| **Escalabilidade / Scale-out** | A capacidade de "chamar reforços" automaticamente quando o número de acessos aumenta. |
| **Escala a zero** | Quando não há acesso, o custo cai a zero (característica do Lambda). |
| **Downstream** | Os "sistemas vizinhos" que a nossa tela consulta para montar as informações. |
| **Provisioned Concurrency** | Recurso do Lambda para deixar alguns "atendentes" já aquecidos e evitar o tempo de espera — mas isso reintroduz custo fixo. |
| **Auto Scaling / Predictive Scaling** | Mecanismos que aumentam ou diminuem a "equipe" automaticamente — reagindo ao movimento ou prevendo os picos. |
| **Multi-AZ** | Rodar em mais de um "data center" ao mesmo tempo, para que, se um cair, o outro segure. |
| **Circuit breaker / Bulkhead / Fallback** | "Redes de proteção": evitam que a falha de um sistema vizinho derrube a tela inteira (ex.: mostrar "indisponível, tente novamente"). |
| **Observabilidade / Tracing** | Conseguir "enxergar por dentro" o que o sistema está fazendo, para achar e corrigir problemas. |
| **Idempotência** | Garantir que repetir uma operação não cause efeito duplicado (importante para não mostrar saldo errado). |
| **BACEN / LGPD / PCI** | Regras a cumprir: Banco Central, Lei de proteção de dados e padrão de segurança de cartões. |
| **ADR** (*Architecture Decision Record*) | Documento que registra uma decisão técnica e seus motivos, para consulta futura. |
| **PoC** (*Proof of Concept*) | Um teste prático rápido para validar uma ideia antes de decidir de vez. |
| **SLO** | A meta de qualidade acordada (ex.: "90% dos acessos respondidos em até 1 segundo"). |

---

> **Aviso:** este documento é um guia de apoio à decisão. Os recursos e preços da AWS mudam com o tempo — os números devem ser validados na documentação e na calculadora oficiais antes da decisão final.
