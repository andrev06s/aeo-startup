# Capítulo 2: O framework de AEO (como as IAs montam a resposta)

## O experimento que abre o capítulo
O autor jogou a mesma pergunta ("qual o melhor CRM para pequenas empresas?") em 5 IAs, sem contexto, no mesmo minuto:
- **ChatGPT** citou blog da Zapier e comparativo do G2.
- **Perplexity** citou TechRadar e PCMag.
- **Google AI Mode** usou o Knowledge Graph dele e artigos da Forbes Advisor.
- **Claude** citou Gartner, Forrester e fontes mais acadêmicas.
- **Copilot** foi direto nos primeiros resultados do Bing.

**Quase zero sobreposição.** O jogo virou "aparecer em 5 sistemas que pensam, buscam e citam diferente".

**Vocabulário que o livro usa:**
- **Prompt** = o que o usuário digita.
- **Query (consulta)** = o que a IA gera a partir do prompt e manda para a busca (geralmente várias).

---

## Os jogadores

| Plataforma | De onde tira a informação | Como cita | Como trata a pergunta | Usuários |
|---|---|---|---|---|
| **ChatGPT** | Índice do **Bing** + robô próprio **OAI-SearchBot** + parceiros licenciados (AP, News Corp, Axel Springer) | Notas numeradas, barra lateral | Reescreve a pergunta, roteia por caminhos diferentes, usa cada vez mais o operador **site:** (restringe a domínios de autoridade) | ~900 mi/semana, 75 bi perguntas/mês |
| **Google AI Overviews** | Índice do Google + **Knowledge Graph** | Cartões de link, muitas vezes fechados | Aparece sozinho em perguntas informativas; fan-out | Bilhões de impressões |
| **Google AI Mode** | Índice completo + Maps + web em tempo real | Links no texto, mais visíveis | Gemini com fan-out agressivo e raciocínio em etapas | Dentro da busca, 180+ países |
| **Gemini (app)** | Busca + Knowledge Graph + YouTube + Workspace | Varia | Multimodal, busca quando precisa | ~350 mi |
| **Perplexity** | PerplexityBot + APIs externas + web em tempo real | **A mais transparente**: fontes antes da resposta, numeradas | Busca híbrida (significado + palavra-chave), plano de pesquisa em etapas no Pro. Só responde com o que buscou | 45+ mi |
| **Claude** | Índice do ClaudeBot + busca na web quando ligada | Pouca citação visível, no meio do texto | **Seletivo, prefere profundidade**, admite "não sei". Conteúdo raso e genérico vai mal | ~100 mi |
| **Copilot** | Bing + Microsoft Graph + Office 365 | Parecido com ChatGPT | Busca Bing, dentro do Office/Windows | ~500 mi |
| **Grok** | X/Twitter em tempo real | Cita posts do X e web | Tendências e notícias quentes | ~50 mi |

- O Google tem vantagem estrutural: 20+ anos de índice, Knowledge Graph, Maps, YouTube, Android. Para perguntas sobre **entidades** (empresas, pessoas, lugares), às vezes ele responde **só** com o Knowledge Graph.
- **AI Overviews merece mais atenção** entre os produtos do Google, porque aparece muito e é o que mais derruba cliques.
- Llama (Meta) é infraestrutura, não produto (a Perplexity usa Llama por baixo).

**3 consequências práticas:**
1. Testar **uma** plataforma só dá uma visão incompleta. Tu pode ser citado sempre na Perplexity e não existir no ChatGPT.
2. O **tipo de pergunta** importa tanto quanto o conteúdo: informativa, comparativa, de navegação ativam caminhos diferentes.
3. **Ir bem no SEO não garante ir bem no AEO.** Uma página que ranqueia por backlinks pode falhar por não estar escrita em trechos que respondem, ou por não bater com as consultas que a IA reescreve.

---

## Os dois canais de onde a resposta vem

**1. Conhecimento paramétrico (a "memória" do modelo)**
- Tudo que o modelo aprendeu no treino. Fica congelado até o próximo treino (meses).
- Ex: "qual a capital da França?" responde sem citar ninguém.
- Problema: data de corte. Não sabe o que aconteceu depois.

**2. Busca (retrieval / RAG)**
- Quando precisa de informação atual, a IA vai na web, pega conteúdo e usa para escrever.
- **É aqui que dá para influenciar rápido.** Um conteúdo publicado terça à noite pode ser citado quarta de manhã.
- RAG = "geração aumentada por busca". Resolve a data de corte, reduz alucinação e **cria a janela que torna o AEO possível**.

Na prática os dois funcionam juntos.

### Os dois caminhos
- **Caminho simples:** pergunta óbvia ("quantos pés tem uma milha") responde da memória, sem buscar. **Não dá para otimizar e nem vale tentar.**
- **Caminho profundo:** pergunta complexa, que depende de contexto ou é recente ("melhor estratégia de conteúdo B2B SaaS em 2026"). Aqui a IA busca. **É a arena do AEO.** Quase toda pergunta comercial e informativa em que marcas competem cai aqui.
- No **modo "pensar"** (AI Mode, ChatGPT Pro, Perplexity Pro) a IA busca em lotes, avalia, e busca de novo.

### Além da busca ao vivo
- **Índices em cache:** cada IA guarda a web pré-indexada em banco de vetores (Google com 20 anos; OpenAI montando com OAI-SearchBot; Perplexity e Claude com os deles). **Estar indexado no cache de cada IA conta.** Não é mais só o Googlebot: são **6 robôs**, com 6 calendários e 6 prioridades.
- **Feeds de parceiros:** acordos de licença com mídia (OpenAI com AP, News Corp, Axel Springer; os outros não divulgam). **Sair na imprensa grande tem caminho direto para dentro da IA.**
- **Busca ao vivo:** o robô **ChatGPT-User** vai buscar a página na hora. A página tem que estar acessível naquele momento.

### O número que muda a estratégia
- Profound e BrightEdge: marcas são **mencionadas ~3× mais** do que **citadas com link**. Para cada citação, tem outras menções saindo da memória do modelo, sem link e sem busca.
- **A maioria das estratégias de AEO só olha a busca.** É necessário, mas não basta.

---

## O pipeline de RAG em 7 etapas ("corrida de revezamento")
O conteúdo tem que passar **todas** as passagens de bastão. Caiu em uma, acabou, não importa o quão bom tu é nas outras. E a gente **não vê** nada disso: só o resultado final (citado ou não).

**Etapas 1-5 = busca. Etapas 6-7 = geração.**

1. **Pergunta do usuário.** Texto cru, às vezes errado ou ambíguo.

2. **Entender e reescrever a pergunta (query fan-out).** A IA classifica a intenção, extrai as entidades, puxa o contexto do usuário (local, conversas, memória) e **reescreve em uma ou várias consultas**.
   - O teu conteúdo pode responder perfeitamente a frase original e **mesmo assim não ser buscado**, porque não bate com as consultas reescritas.
   - **A pesquisa de palavras-chave do AEO mira no que a IA transforma a pergunta, não no que a pessoa digita.**
   - Muitas consultas sintéticas são **cauda longuíssima, concorrência quase zero**: frases que nenhum humano digitaria.
   - O GPT-5.4 usa **site:** para limitar a busca a domínios de autoridade. Parte do fan-out é "assunto + domínio específico".
   - O Google mudou o mecanismo (MUVERA): em vez de 10 buscas paralelas, soma os vetores das consultas num vetor só e compara com os vetores dos trechos. A lição é igual: alinhar com como a pergunta é reescrita.

   **Como espiar o fan-out:**
   - **Bing Webmaster Tools** mostra consultas geradas que bateram no Bing (inclui ChatGPT e Copilot).
   - **Google Search Console:** não mostra AI Mode direto, mas dá para filtrar com regex as consultas longas em linguagem natural.
   - **ChatGPT web:** antes dava para ver as consultas no stream (SSE) pelo inspetor; a OpenAI está dificultando.
   - Plugins de navegador e DevTools do Chrome às vezes pegam.
   - **Engenharia reversa:** rodar o tema em várias IAs, juntar as fontes citadas e extrair os termos comuns (BERT keyphrase, YAKE!).
   - Nenhum método mostra tudo; empilhar 2-3 dá uma imagem útil.

3. **Busca (retrieval).** As consultas vão para:
   - banco de vetores (busca por **significado**: "automóvel" acha "carro");
   - índice tradicional por **palavra-chave** (BM25), que pega nome próprio e termo técnico;
   - APIs de tempo real (bolsa, notícia).
   - A maioria usa os dois juntos. Sai um conjunto de dezenas a centenas de trechos candidatos.
   - **É o maior portão de todos: elimina 99,9999% da internet.** Se tu não entra no grupo de candidatos, nada depois importa. **É a coisa de maior alavanca no AEO.**
   - **Detalhe muito importante:** nessa fase a IA **não lê a página**. As APIs de busca (SerpApi, Bing, Exa, Google) devolvem só **título, URL, data de publicação, data de modificação e meta description**. A IA decide o que abrir por isso. Por isso um título como *"Clutch | Melhores agências de design em Seattle, atualizado março 2026"* pesa muito mais que *"Nossos serviços"*.
   - **A página ainda importa:** o ranking tradicional ainda alimenta quem entra como candidato.

4. **Ranking e reranking.** Pontuação rápida em todos, depois modelos mais finos (cross-encoder) comparam pergunta × trecho nos melhores. **Aqui pesam autoridade, atualidade e alinhamento de significado.**

5. **Montagem do contexto.** Escolhe os melhores trechos, tira repetidos, ordena e monta o prompt para o LLM.
   - **Contraintuitivo:** às vezes usa **um trecho só**, muitas vezes o **mais curto e direto**. Uma resposta limpa em 2 frases ganha de uma página longa que esconde a resposta.
   - **BLUF (Bottom Line Up Front):** resposta na primeira linha.
   - Estudo de Stanford "Lost in the Middle": o LLM usa bem o **começo e o fim** de textos longos e mal o **meio**. Página de 2.000 palavras com a resposta no 9º parágrafo está em desvantagem contra 200 palavras que começam pela resposta.
   - **Picotagem (chunking):** o conteúdo é cortado em pedaços com sobreposição. Vertex AI do Google: 1.024 tokens por pedaço com 256 de sobreposição (~25%). Cada pedaço é pontuado **sozinho**. **Parágrafos que se sustentam sozinhos** ganham de seções compridas que só fazem sentido inteiras.
   - A janela de contexto é limitada: conteúdo enxuto ocupa menos espaço e entrega igual ou mais.

6. **Geração.** O LLM junta as fontes, resolve contradições, escreve, **decide quem merece citação** e completa buracos com a memória dele. Conteúdo **claro, estruturado e sem ambiguidade** é representado melhor.

7. **Pós-processamento.** Filtros de segurança; **checagem de base (grounding)**: confere se o que escreveu está nas fontes. Alguns sistemas, se uma afirmação não tem fonte, **vão procurar uma fonte que sustente**, e só reescrevem se não acharem. Depois formata as citações.

Na prática as etapas 2-5 podem acontecer numa chamada só. Mas cada uma é um portão onde tu ganha ou perde.

---

## A curva de maturidade do RAG
1. **Naive RAG:** busca por semelhança e gera. Sem reescrita, sem reranking. Muita alucinação.
2. **Advanced RAG (o padrão hoje):** reescreve a pergunta, picota melhor, reranqueia por relevância e autoridade, prioriza conteúdo recente. **AI Overviews, Perplexity e ChatGPT search estão aqui.** A maioria das táticas do livro é para esse nível.
3. **Modular RAG:** peças trocáveis (busca, reranker, gerador). Usado em buscas corporativas e IAs de nicho.
4. **Agentic RAG:** a IA raciocina no meio, decide que precisa de mais e vai buscar sozinha, várias rodadas. **AI Mode e Perplexity Pro já fazem.** Sobe a régua: ganha quem tem relações claras entre entidades, cobertura profunda do tema e autoridade consistente.
   - Desmentido do autor: **não existe "nota de reputação" do domínio que passa de uma conversa para outra.** Dentro de uma mesma sessão a IA pode criar confiança ou desconfiança de uma fonte. Entre sessões, começa do zero. O que carrega é a memória do treino.
5. **HyperRAG:** fronteira (cap. 8).

**Tendência:** de Advanced para Agentic. A régua do "bom o suficiente" sobe. Conteúdo que era citado porque o índice tinha pouca coisa vai perder para uma IA que **caça a melhor resposta**. Precisa ser excelente, não só "melhor que o vizinho".
**Multimodal chegando:** imagem, vídeo e áudio viram coisas que a IA busca de verdade.

---

## O framework: 3 pilares
Funcionam juntos. Pular um derruba os outros.

**Pilar 1: Base técnica (cap. 3)**
Robôs das IAs conseguem achar, rastrear e entender? robots.txt para os robôs de IA, dados estruturados (schema), arquitetura e links internos, velocidade. "Se não rastreia, não busca. Se não busca, não cita."

**Pilar 2: Conteúdo (cap. 4)**
Escrever no nível do **trecho**, estruturado para a IA extrair, alinhado com as consultas **reescritas**, profundo e específico. **Atualidade:** datas de publicação e modificação contam. **Às vezes só atualizar o conteúdo (dados, exemplos, data explícita) já devolve a citação.**

**Pilar 3: Marca e entidade (cap. 6), "os outros 85%"**
- Pesquisa da **AirOps:** sinais **fora do site** respondem por ~**85%** da visibilidade em IA. Quem só mexe no técnico e na página está otimizando a fatia pequena.
- A memória do modelo sobre a tua marca é a soma do que foi escrito sobre ti na web. Pode estar velha, incompleta ou errada.
- O que fazer: **Wikipedia e Wikidata**, informações iguais em todos os diretórios, **PR digital** em sites que entram no treino, descrição consistente em toda a web.
- **Associações:** a IA aprende quem tu é pelos conceitos, concorrentes e assuntos que aparecem junto do teu nome, **quase tudo vindo de terceiros**.
- **Fontes preferidas por nicho:** os modelos criam preferências sem ninguém mandar. Em marketing/agências, **Clutch** pesa demais. **Cada nicho tem a sua "Clutch"**; parte do trabalho é descobrir qual é e aparecer bem lá.
- Quando a busca e a memória contam a mesma história, a IA fala da marca com confiança. Quando se contradizem, a resposta fica vaga ou errada.

---

## AEO x SEO (tabela do livro)
| | SEO | AEO |
|---|---|---|
| Objetivo | Página no top 10 | Ser **citado ou mencionado** na resposta |
| Métrica | CTR, posição | Citações, menções, **precisão** do que dizem da marca |
| Unidade | Página | **Trecho** dentro da página |
| Jornada | Clica e entra no site | Pode ter a resposta sem clicar |
| Alvo | Googlebot | Vários robôs de IA + dados de treino + memória |
| Sinal-chave | Backlinks + relevância | Autoridade da entidade + qualidade do trecho + atualidade + presença nos dados de treino |
| Fonte | 1 índice | Memória + busca (2 canais) |
| Tempo de efeito | Dias a semanas | Busca: dias a semanas. **Memória: meses (próximo treino)** |
| Concorrência | 1 posição por busca | Várias citações por resposta |

A métrica não é mais CTR: é **visibilidade da marca, representação correta e frequência de citação** nas plataformas que o público usa.

---

## Confiança e memória
### E-E-A-T (Experiência, Especialidade, Autoridade, Confiabilidade)
- Nas IAs, não é só fator de ranking: é **porteiro** para entrar no grupo de candidatos.
- Básico obrigatório: fatos certos, **autor claro**, dados com fonte, informações transparentes do site, HTTPS.
- **YMYL (saúde e dinheiro):** régua muito mais alta, tem que parecer revista médica ou publicação financeira séria.
- Reputação fora do site: reviews independentes, notícias, links de publicações conhecidas. Site rápido, mobile, sem anúncio invasivo.

**Depois de entrar no grupo, 3 fatores decidem quem é citado:**
1. **Autoridade da entidade:** organizações reconhecidas, especialistas conhecidos. "Não é só o que tu diz, é quem tu é."
2. **Alinhamento:** quem responde direto a pergunta ganha de quem é só relacionado. (Problema de **escrita**: comece pelo que a pessoa precisa.)
3. **Consistência entre fontes (filtro de consenso):** quando várias fontes independentes concordam, a IA cita com segurança. Quando discordam, **rebaixa todas**. (Problema de **gestão de marca**: se a descrição do produto muda entre o site, release, Wikipedia e reviews, a IA hesita. **Alinhar tudo é uma das coisas de maior impacto.**)

- Desmentido: a ideia de que as IAs "apagam afirmações" de propósito é exagero. O que se viu de concreto: o Google AI Overviews **rebaixou listas ("top 10 melhores...")**.

### Por que a resposta muda toda hora
- **Temperatura:** sorteio de palavras. Mesma pergunta, no mesmo dia, respostas diferentes.
- **Contexto:** índice, reescrita e ranking variam.
- **Modelos atualizados** sem aviso.
- **Contexto do usuário:** local, conversas, memória salva.

**Como testar direito (regra para o nosso produto):**
- Sessão nova, **memória desligada**, local neutro.
- Mesmas perguntas em **várias sessões** e em **pelo menos 2 plataformas**, comparando quem é citado com **consistência**.
- Um teste numa sessão não diz quase nada. **Padrão entre sessões** diz.
- Memória por plataforma: ChatGPT liga/desliga; Claude por projeto; Perplexity usa Collections; Google mantém histórico (dá para usar sessão anônima).

### Os dois canais da presença da marca
- **Canal de busca:** controlável (estrutura, trecho, autoridade, atualidade, acesso técnico). Efeito em dias ou semanas.
- **Canal da memória:** o que o modelo já sabe. Para **perguntas sobre marcas, a IA geralmente nem busca: responde da memória**, formada meses atrás.
  - O que mais se repete na web sobre ti é o que fica.
  - Mudou o posicionamento mas a web ainda descreve o antigo? **A IA continua falando o antigo.**
  - **Crise de PR antiga gruda**: notícias de 2-3 anos atrás continuam aparecendo.
  - Marca com pouca presença **quase não existe** na memória: a IA não conhece, confunde com outra de nome parecido ou **inventa**.
  - Resolver isso leva meses (só muda no próximo treino).

---

## O que eu tiro para a nossa startup (cap. 2)

1. **Monitoramento multi-plataforma é obrigatório.** Cada IA cita fontes diferentes. Um painel que roda as perguntas do cliente em ChatGPT, Perplexity, AI Mode/Overviews, Gemini, Claude e Copilot, **várias vezes, em sessão limpa**, e mostra quem é citado com consistência, já é produto (e é o que o próprio livro manda fazer).
2. **Separar menção de citação** no relatório: a marca aparece 3× mais como menção (memória) do que como link. Medir só link esconde a maior parte.
3. **Diagnóstico por etapa do pipeline:** dá para dizer ao cliente *onde* ele cai: não é rastreado? não entra nos candidatos (título/meta ruins)? perde no reranking (autoridade)? o trecho não responde direto? Isso vira um "raio-X" vendável.
4. **Engenharia reversa do fan-out:** rodar o tema nas IAs, juntar as fontes citadas e extrair os termos em comum. Mostra ao cliente para quais consultas sintéticas ele precisa ter conteúdo. É a "pesquisa de palavra-chave" do AEO.
5. **Auditoria de consistência da marca:** comparar a descrição da marca no site, imprensa, Wikipedia, reviews e diretórios. Inconsistência derruba a citação. É um entregável simples e de alto impacto.
6. **Descobrir "a Clutch de cada nicho":** quais fontes a IA mais cita em cada setor. Um banco de dados disso, por nicho e por país, é um ativo valioso.
7. **Detector de alucinação sobre a marca:** marcas pequenas são confundidas ou têm coisas inventadas. Mostrar "a IA está dizendo X de errado sobre ti" é um gatilho de venda forte.
8. **Prazos honestos:** busca muda em dias ou semanas; memória em meses. Bom para montar planos de serviço (resultado rápido + trabalho de fundo).
