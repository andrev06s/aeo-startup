# Capítulo 4: Otimização de conteúdo ("páginas não são citadas, trechos são")

## O momento "caiu a ficha" do autor
Cliente fintech com um guia de **4.000 palavras** sobre conversão de Roth IRA, **3º no Google**. Na Perplexity: **não aparecia em lugar nenhum**. Quem era citado: um post de **600 palavras** de uma cooperativa de crédito regional, com uma fração da autoridade do domínio.
O que o post pequeno tinha: **respondia a pergunta nas 2 primeiras frases, embaixo de um título quase igual à pergunta.**
A IA não ligou para as outras 3.800 palavras, nem para autoridade, nem para backlinks. Ligou para **o trecho**.

> **"Páginas não são citadas. Trechos são."** Escrever trechos que sobrevivem ao pipeline é uma habilidade diferente de escrever páginas que ranqueiam no Google.

---

## A mudança de cabeça: pensar em trecho
- A IA corta o texto em pedaços de **~200-400 palavras** e pontua **cada um sozinho**. Introdução brilhante não salva o meio fraco.
- Sinais de **documento** (autoridade do domínio, foco do site) + sinais de **trecho** (tem a resposta? densidade de fatos? o tema está claro na 1ª frase?).
- **Títulos, subtítulos e a 1ª frase de cada seção** viram "metadados" do trecho.
- Um site mediano com **uma seção brilhante e cheia de dados** ganha de um site famoso cuja resposta depende de ler 3 parágrafos antes.
- Equipes gastam semanas fazendo guias gigantes que vão bem no Google e são ignorados pelas IAs: **"o conhecimento é ótimo, a estrutura é hostil à busca"**.

**Seção "pronta para trecho":**
1. **Título autoexplicativo** (nada de título criativo).
2. **Frase de tema nas 1-2 primeiras frases**, sem depender do que veio antes.
3. **Detalhes com fatos e exemplos específicos.**
4. **Contexto suficiente** para fazer sentido se for arrancada da página.

---

## Os 3 tipos de pergunta (roteamento)
1. **Factual simples** ("quem é o CEO da OpenAI?"): 1 busca, poucos candidatos. Fácil, mas pouco valor para negócio. É tipo o antigo "featured snippet". **Teste de "prontidão para busca única":** se a IA puxasse só 1 parágrafo, teria a resposta completa?
2. **Várias etapas** ("o que considerar ao escolher CRM para equipe de vendas de 20 pessoas?"): a IA quebra em sub-perguntas (preço, recursos, implantação, integrações, reviews, Salesforce vs HubSpot) e busca cada uma. **A oportunidade é ser a fonte de 2-3 sub-perguntas e dominar a resposta.** Cada seção do teu guia (preço, integrações, comparação) tem que se sustentar sozinha.
3. **Agêntica** (AI Mode, Perplexity Pro): planeja, busca, avalia, volta a buscar. O conteúdo é avaliado **várias vezes**.
   - **"Fidelidade à fonte":** se o agente achou uma fonte boa e fácil de extrair na 1ª rodada, **volta nela** para as perguntas relacionadas.
   - **Sites pequenos e focados podem bater muito acima do peso.** Não precisa ser o maior, precisa ser **o mais confiável no tema**.
   - Estratégia: **autoridade profunda em poucos temas** > cobertura rasa em muitos.

---

## Escrever para a busca
### Formatos que a IA pega com frequência
- **Definição + exemplo concreto** ("O que é X?").
- **Passo a passo numerado.**
- **Prós e contras diretos** ("devo usar X ou Y?" é das perguntas mais comuns).
- **Pares de FAQ** (pergunta + resposta direta = resposta pré-formatada).
- **Tabelas de comparação** (preço, recursos, especificações).
- **Estatística com fonte** ("Segundo a Semrush, 47% das buscas mostram AI Overview").

### Amigo do RAG x Hostil ao RAG
- **Hostil:** "Quando pensamos nos vários fatores que podem influenciar a decisão de alguém, vale considerar que há muitas coisas... já chegamos nos números, mas antes vamos estabelecer o contexto..."
- **Amigo:** "Três fatores decidem isso: custo (geralmente US$ 500-2.000), prazo (2 a 4 semanas) e complexidade (moderada para a maioria). Veja cada um..."

### Formatos que vão mal (e não tem conserto)
- **Narrativa longa / ensaio** que guarda a conclusão para o fim.
- **Informação só em imagem.**
- **Resposta espalhada em várias páginas** (o hub do SEO pode **atrapalhar** no RAG).
- **Opinião sem fato** (a IA quer o que dá para citar com segurança).
- **Conteúdo raso** (200 palavras perdem para 1.500 com profundidade).
- **Sem data** em tema onde atualidade importa.

### A técnica de maior retorno do capítulo: caçar dependências de contexto
- O erro mais comum nas auditorias: seções que começam com **"Como dissemos acima"**, **"Essa abordagem"**, **"Os resultados deles"**, **"Além disso"**, **"Outro fator"**.
- **Conserto:** trocar cada pronome e referência para trás pelo **nome, número ou fato** que faz a frase se sustentar:
  - "Essa abordagem funciona para equipes pequenas" → "O método kanban funciona para equipes com menos de 10 pessoas".
  - "O estudo de 2025 deles mostrou" → "O estudo State of Marketing 2025 da HubSpot mostrou".
- **Teste:** procurar na página "isso", "esse", "esses", "deles", "acima", "abaixo", "anteriormente", "como vimos". Média de **15-20 dependências por página**. Consertar leva **~1 hora por página**. "Uma das edições de maior ROI em AEO."

### Repetição estratégica
- No AEO, o **fato principal pode (e deve) aparecer em várias seções** da mesma página (resumo, detalhe, FAQ), porque perguntas diferentes puxam seções diferentes.
- **Mas tem que ser idêntico.** Se o resumo diz "US$ 25-75 por usuário" e o FAQ diz "US$ 20-80", a IA vê contradição e **tu perde credibilidade com o modelo**.

### Busca por significado + por palavra
- Página com **um tema claro** gera um vetor forte. Página com 5 assuntos gera um vetor borrado que não bate com nada.
- **Busca híbrida:** a Perplexity pega ~**30 resultados por significado + 20 por palavra-chave** (BM25), junta e tira repetidos. Tem que ir bem **nos dois**:
  - Significado: linguagem natural, explicativa.
  - Palavra-chave: **termo exato do setor, nomes próprios, nomes de produto, termos técnicos**.
  - Explicar lindo em linguagem simples sem nunca usar o termo técnico = vai bem num e mal no outro.

### Virar "a fonte padrão" (canonical explainer)
- No SEO cada busca é uma briga nova. No AEO **a IA cria preferências**: volta sempre nas mesmas fontes para o mesmo tema.
- Quem aparece mais nem sempre é o maior: é quem **domina um tema por completo**, com **uma página completa, bem estruturada e coerente** que vira a âncora.
- **Isso acumula** (efeito bola de neve): a IA passa a puxar de ti em perguntas, formas de perguntar e usuários diferentes.
- Caminho: "se a IA precisasse de **uma** fonte para explicar esse tema, escolheria a minha?" Se não, estudar quem é citado e fazer **melhor** (mais claro, específico, buscável, atual), não mais longo.

---

## O funil de 5 portões (o framework de diagnóstico)
De bilhões de páginas a 3-7 fontes citadas:

| Portão | O que acontece | Quantos sobram | Por que tu cai |
|---|---|---|---|
| **1. Descoberta** | A IA reescreve a pergunta (fan-out) | bilhões de páginas | Teu conteúdo não usa o vocabulário nem cobre os ângulos das consultas reescritas. **Causa mais comum de invisibilidade total.** |
| **2. Busca** | Picota e transforma em vetor | centenas de trechos | Seções confusas, misturando assuntos, dependentes de contexto |
| **3. Seleção** | Reranking (relevância, autoridade, densidade, atualidade) | dezenas | Cobre o tema mas não responde **a pergunta específica**. Guia de 5.000 palavras sobre e-mail marketing perde para página de 800 palavras sobre "entregabilidade de e-mail para SaaS B2B" |
| **4. Inclusão** | Cabe na janela de contexto? Sem repetir? | 5-15 trechos | Outra fonte diz o mesmo em 150 palavras e a tua em 400: **a IA fica com a curta** |
| **5. Representação** | O LLM escreve e decide citar | 3-7 fontes | Escrita ambígua, conclusão enterrada, afirmação que falha na checagem |

**A resposta está sempre em um desses portões, e cada um tem um conserto diferente.** Por isso checklist genérico de "otimizar para IA" não funciona.

## A auditoria (3 passos)
**Passo 1: lista de citações-alvo**
- **20-50 perguntas** que mais importam para o negócio (não necessariamente as palavras com mais tráfego).
- Para cada uma: a pergunta **como a pessoa fala**; 2-3 variações que a IA pode gerar (técnica, ângulo específico, comparação); **quais IAs importam** (Perplexity para pesquisa, ChatGPT para geral, AI Overviews para intenção comercial); **quem é citado hoje em cada IA**.
- **Fazer 3 vezes em dias diferentes** (as citações mudam). O resultado é um **mapa competitivo de citações**, e o concorrente real quase nunca é quem tu acha pelo ranking do Google.

**Passo 2: diagnóstico por portão**
- **P1:** a página cobre as sub-perguntas e usa o vocabulário delas?
- **P2:** "tesoura": imprimir, cortar nas seções, embaralhar e ler cada pedaço. Confuso sozinho = vulnerável. Usa o vocabulário do tema? (Seção sobre entregabilidade que fala "fazer a mensagem chegar onde precisa" sem falar "caixa de entrada", "reputação do remetente", "autenticação" = vetor errado.)
- **P3:** comparar lado a lado com quem é citado: mais direto? mais dados? autor, datas, pesquisas citadas? diz o mesmo com menos palavras?
- **P4:** citado em umas variações e não em outras, ou concorrentes mais curtos ganhando = problema de tamanho/repetição. Conserto: **enxugar**.
- **P5:** citado mas resumido errado = a conclusão não está explícita. **LLMs são ruins em deduzir conclusão; são bons em repetir conclusão dita.**

**Passo 3: pontuar e priorizar**
Verde / Amarelo / Vermelho por portão. **Consertar sempre o primeiro vermelho.** Não adianta melhorar o portão 5 se tu cai no 1.

---

## Táticas por portão
**Portão 1 (Descoberta)**
- **Mapear o espaço de reformulação:** "melhor ferramenta de gestão de projetos para equipe remota" vira preço, recursos, integrações, reviews, pequena x grande empresa, Asana x Monday x Notion.
- Usar **"As pessoas também perguntam"** e **buscas relacionadas** do Google como aproximação.
- **4 intenções** (a IA gera sub-perguntas das 4 mesmo que a pessoa só pergunte uma):
  | Intenção | Exemplo | O conteúdo precisa de |
  |---|---|---|
  | Definição | "O que é X?" | Definição clara logo no começo |
  | Instrução | "Como fazer X" | Passo a passo |
  | Comparação | "X vs Y" | Comparação nomeando as alternativas |
  | Avaliação | "X vale a pena?" | Avaliação com resultados concretos |
  Página com só 1 intenção deixa 3/4 do espaço sem cobrir. **Não precisa de 4 páginas: 4 seções na mesma.**
- **Vocabulário popular e técnico juntos** ("como evitar que meus e-mails caiam no spam" + "entregabilidade" + "posicionamento na caixa de entrada"), naturalmente no texto.
- **Variações de entidade:** nome completo e sigla, marca e termo genérico, nomes antigos, grafias alternativas.

**Portão 2 (Busca)**
- **Teste do pedaço:** quebra em cada título. A 1ª frase diz o tema? Dá para entender sozinho? Tem pronome solto? Tem pelo menos 1 fato verificável?
- **Ponto principal na 1ª frase** (a IA pode cortar o pedaço e pontua mais o começo). Ex.: "A maioria das pequenas empresas deve reservar US$ 25-75 por usuário/mês para um CRM intermediário."
- **Um assunto por seção.** Três coisas para dizer = três seções.
- Ir bem na busca híbrida (significado + termo exato).

**Portão 3 (Seleção)**
- **Relevância direta:** para perguntas prioritárias, considerar **página dedicada** em vez de seção dentro de página grande.
- **Densidade de fatos:** "e-mail dá ótimo retorno, especialistas concordam" perde para "e-mail gera US$ 36 para cada US$ 1 (Litmus, 2025), contra US$ 2,80 no social pago (Smartly.io) e US$ 1,50 em display (Nielsen)".
- **Autoridade dentro do texto:** autor com credencial, fonte nomeada, pesquisa recente, datas visíveis.
- **Mesmo nível de especificidade da pergunta.**

**Portão 4 (Inclusão)**
- **Trechos de 100-250 palavras** para o conteúdo prioritário. Seção de 500 palavras → dividir em duas.
- Seções **complementares, não repetidas** (repetição de ideia compete contigo mesmo; repetição de fato-chave é outra coisa).
- **Ter algo que ninguém mais tem:** pesquisa própria, dado proprietário, framework próprio, opinião de especialista contra o consenso, caso real. **O conteúdo mais citado quase sempre tem pelo menos um elemento que a IA não acha em outro lugar.**

**Portão 5 (Representação)**
- **Conclusão explícita e no começo:** "A implantação melhorou a experiência do cliente em todas as métricas: satisfação +34%, chamados -28%, receita +12%, tempo de resolução -45%" em vez de só listar os números.
- **Frases citáveis:** declarativas, curtas. "A entregabilidade depende de três fatores: reputação do remetente, autenticação e qualidade da lista."
- **Desambiguar:** "a receita cresceu muito ano passado" → "a receita da Shopify cresceu 26% no ano fiscal de 2025, chegando a US$ 8,9 bi (relatório do 4º tri)". Entidade + período + tamanho + fonte.
- **"Andaime de atribuição":** "Segundo o [fonte], [dado específico]". Já entrega a citação pronta.
- **Evitar o que falha na checagem:**
  - **Superlativo sem prova** ("o melhor CRM do mercado") → "o CRM mais bem avaliado no G2, 4,8/5 em 12 mil avaliações".
  - **Previsão como fato** → atribuir ("a Forrester prevê...").
  - **Estatística sem fonte** → fonte na mesma frase.

---

## Ciclo mensal
- **Deriva de citações de 40-60% por mês.** Não dá para fazer uma vez e esquecer.
- **Semana 1, monitorar e diagnosticar:** rodar o rastreio de citações (ferramentas citadas: **Promptwatch, Peec AI, ZipTie**), comparar com o mês anterior, diagnosticar as perdas por portão.
- **Semana 2, otimizar o prioritário** (sempre o primeiro portão vermelho).
- **Semana 3, criar** conteúdo novo para as lacunas, desenhado para passar nos 5 portões.
- **Semana 4, comparar com concorrentes e planejar.** Índices levam 1-3 semanas para refletir mudanças.
- **Trimestral:** reauditoria completa.

**Guia rápido de sintoma → portão:**
- **Invisível total** → Portão 1 (geralmente falta conteúdo sobre o tema, ou vocabulário errado). O mais fácil de resolver.
- **Concorrente sempre citado no teu lugar** → Portões 3-4. Comparar lado a lado; a resposta quase sempre salta aos olhos.
- **Citado às vezes sim, às vezes não** → Portões 3-4, tu está "na beirada". Mais dados, mais densidade, mais direto.
- **Citado mas mal representado** → Portão 5. Conserto editorial.

## Quando ser citado dá errado (3 riscos)
1. **Precisão:** a IA tira a frase do contexto e some com as ressalvas. "A tende a ir melhor que B em empresas grandes com fluxos complexos" vira "A é melhor que B".
2. **Associação:** tu aparece ao lado de concorrente ou de opinião que tu discorda, numa comparação que a IA inventou.
3. **Atribuição:** a IA usa tua pesquisa e teu dado e **não te cita** (muito comum no ChatGPT respondendo da memória).
- Defesa: conclusões explícitas, **a marca escrita dentro do texto** (não só na assinatura), afirmações com contexto. E **monitorar**: não só "fui citado?", mas "**o que disseram de mim está certo?**".

## Janela de contexto e viés de posição
- A janela é dividida entre instruções do sistema, pergunta, histórico, trechos e espaço para a resposta. Teu trecho é **uma fatia pequena**.
- Se a busca acha 15 trechos bons e só cabem 10, **os 5 de menor nota são cortados** antes do modelo ver.
- **Maximizar "pontuação por token":** respostas com escopo claro, títulos que espelham a pergunta, sem desvio, fatos-chave juntos. Padrões como "X é..." e "Para fazer Y, você...".
- **Viés de posição:** começo e fim da janela são lembrados melhor que o meio.
- Mesmo conteúdo em 200 tokens (concorrente) x 800 tokens (teu): **o dele entra, o teu é cortado**. "Ser enxuto e denso é vantagem estrutural, não estilo."

---

## O que eu tiro para a nossa startup (cap. 4)

1. **Esse capítulo é praticamente um produto pronto.** Cada técnica dá para automatizar com IA:
   - **Detector de dependência de contexto:** lê a página, marca cada "isso / como vimos / deles" e **reescreve a seção** se sustentando sozinha. O autor diz que leva 1 hora por página à mão. A gente faz em segundos.
   - **Simulador de pedaços (chunk test):** corta a página como o RAG corta e dá nota a cada pedaço (tem tema na 1ª frase? fato verificável? um assunto só? tamanho 100-250/200-400?).
   - **Checador de densidade e citabilidade:** acha superlativos sem prova, estatísticas sem fonte, previsões como fato, conclusões enterradas, contradições internas (preço diferente em 2 seções).
   - **Mapa de fan-out por pergunta:** gera as sub-perguntas e as 4 intenções (definir, instruir, comparar, avaliar) e mostra quais a página do cliente cobre e quais faltam.
2. **O funil de 5 portões é o nosso relatório.** Verde/amarelo/vermelho por pergunta e por portão é visual, fácil de vender para quem não entende de técnica, e já diz o que consertar primeiro.
3. **O mapa competitivo de citações (passo 1 da auditoria) é o "momento uau" da venda:** mostrar ao cliente que o concorrente real na IA não é quem ele pensa. Rodar as 20-50 perguntas 3 vezes, em 3+ IAs, é exatamente o tipo de trabalho chato que a gente automatiza.
4. **A deriva de 40-60% por mês justifica assinatura mensal**, não projeto único. O livro já entrega o ciclo de 4 semanas, que vira o nosso serviço recorrente.
5. **Concorrentes citados pelo livro (ferramentas de monitoramento):** Promptwatch, Peec AI, ZipTie (e no cap. 2: Profound, BrightEdge, AirOps). Precisamos estudar cada um para achar o buraco.
6. **Diferencial possível:** as ferramentas de monitoramento dizem **se** tu é citado. O livro mostra que o valor está em dizer **por que não** (em qual portão) e **consertar** (reescrever o trecho). Monitor + diagnóstico + reescrita automática num lugar só.
7. **Sites pequenos e focados podem ganhar dos grandes** (o caso da cooperativa). Isso abre o mercado para PMEs, não só para empresas grandes.
