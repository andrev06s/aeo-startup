# Capítulo 8: O futuro da descoberta + o plano de 12 meses

## "Isso tudo vai mudar de novo em 6 meses?"
- **Resposta do autor: sim, parte vai** (e provavelmente antes de 6 meses). Arquiteturas de busca, comportamento de citação e sinais de ranking são alvos móveis.
- "Quem diz que sabe como vai ser o AI Mode em 2028 provavelmente está tentando te vender um curso. Ou um SaaS. Ou os dois." (Recado para nós: **não vender previsão, vender fundamento + medição contínua**.)
- Depois de 20+ anos em busca: quem atravessa as mudanças **não é quem previu tudo, é quem tinha fundamento forte o bastante para a mudança não quebrar**. Os fundamentos (ser encontrável, recuperável, confiável e útil **no nível do trecho**) não vão embora; todas as tendências os reforçam.

## Onde estamos agora
- **O RAG venceu.** Acabou o debate "memória pura x RAG": Google, Perplexity, ChatGPT, Claude e Copilot usam RAG para perguntas que precisam de informação atual, fonte específica ou especialidade.
- Já dá para contar com algumas **tendências por plataforma**: Perplexity premia atualidade e puxa muito do Reddit; Google usa seus sinais orgânicos e exagera no YouTube; Claude cita pouco e favorece autoridade estabelecida.
- **Continua instável:** taxas de citação, como as fontes aparecem na tela, quanto da resposta é creditado, que perguntas disparam busca, os pesos dos rerankers. "Se tu tentar prever a taxa de citação de um tipo de conteúdo daqui a 3 meses, vai errar."
- A **briga entre Google, OpenAI, Perplexity, Anthropic e Microsoft** acelera mudanças: o que era vitória no trimestre passado pode mudar depois de uma atualização.

## 1. IA agêntica e o fim da busca por pergunta única
- **Antes:** pergunta → busca → resposta. Tu otimizava **um** evento de busca.
- **Agora:** o sistema **planeja**: decide o que precisa saber, busca, avalia se o que achou responde, volta para buscar mais. AI Mode, Perplexity Pro Search e o "deep research" do ChatGPT já fazem isso. O agente pode voltar **ao teu site 2 ou 3 vezes** na mesma tarefa, por ângulos diferentes.
- **"Lealdade à fonte" dentro da sessão** (observação do autor): o agente acha um site que deu informação boa e bem estruturada na 1ª vez e **continua voltando nele** para as sub-perguntas da mesma tarefa. **Não persiste entre sessões** (cada sessão começa do zero), mas dentro de uma cadeia de 3, 4, 7 buscas, as mesmas fontes confiáveis são escolhidas.
  - Consequência: **sites pequenos e muito focados podem render muito mais que o tamanho deles**. "Tu não precisa ser a maior fonte da internet. Precisa ser a mais confiável no teu tema específico."
- **Agentes usam ferramentas:** chamam APIs, fazem contas, consultam dados atuais. **API documentada, endpoints de dados estruturados e formatos legíveis por máquina** passam a fazer parte do teu conteúdo.
- **LangExtract do Google** (meados de 2025): processa o **documento inteiro** de uma vez com o Gemini e extrai todas as entidades, cada uma ligada à posição exata no texto. Útil em prontuário médico e contrato. Aponta para IAs lendo documentos como **objetos de conhecimento estruturado**, não só "texto pesquisável".
- **Prática:** cada conteúdo tem que funcionar como **peça de resposta independente**; cada seção faz sua afirmação de forma explícita, com fato verificável, e se liga à hierarquia de temas do site. **Cobertura funda de um tema = mais vezes puxado pelos agentes.**

## 2. RAG multimodal (imagem, vídeo, áudio)
- Até agora: vídeo = o que a transcrição diz; infográfico = o que o texto alternativo diz; gráfico = invisível sem um parágrafo explicando.
- **Está mudando rápido:** respostas já buscam imagens, trechos de vídeo (pela transcrição **e** pela análise visual) e trechos de podcast. "Meus filhos colam link do YouTube no Gemini e pedem resumo porque não querem ver o vídeo."
- **Alt text vira infraestrutura de busca.** "Gráfico de barras" não vale nada; **"gráfico de barras mostrando custo de aquisição de cliente no 3º tri de 2025 em US$ 47, queda de 23% em relação ao 2º tri"** é um fato recuperável.
- **Vídeo:** transcrição obrigatória + **capítulos com tempo** + resumos por seção + texto na tela legível + áudio limpo. O Gemini já "assiste" o vídeo direto, então transcrição e leitura direta são **complementares**, não substitutos.
- **Áudio/podcast:** transcrição, e deixar claro **quem disse o quê** e em que contexto.
- **Dados e gráficos:** os **números também em texto** na mesma página.
- "O multimodal não vai matar o texto. Vai deixar o texto bem anotado **ainda mais valioso**."

## 3. RAG pessoal e corporativo
- Notion, Salesforce, Slack estão colocando RAG sobre os próprios dados. Empresas fazem "ChatGPT interno" da base de conhecimento. Pessoas usam RAG sobre as próprias notas e e-mails.
- **Teu whitepaper pode ser puxado junto com as notas de reunião internas do cliente.** Tua documentação pode aparecer na ferramenta do engenheiro **na hora da decisão de construir ou comprar**.
- **Para B2B, pode ser uma oportunidade maior que a busca pública:** tu vira parte do **raciocínio que o comprador usa para justificar a compra internamente**.
- **Escreva para o contexto privado também:** doc em pedaços do tamanho certo com títulos claros e o tema dito no começo de cada seção; **estudos de caso com resultados nomeados** (não "história de sucesso" vaga); comparações em formato estruturado e fácil de ler.

## 4. Arquiteturas que estão chegando (o que significam na prática)
| Arquitetura | O que é | O que premia |
|---|---|---|
| **GraphRAG** (Microsoft Research, 2024) | Grafo de conhecimento em cima da busca; navega relações entre entidades | **Relações claras** entre marca, produtos, pessoas, temas e afirmações; entidades nomeadas e consistentes |
| **Corrective RAG / Self-RAG** | O sistema avalia se o que achou é bom o bastante e busca de novo se não for | **Profundidade e precisão**: conteúdo raso que passava numa busca só é filtrado na 2ª avaliação ("isso realmente respondeu?") |
| **Contextual Retrieval** (Anthropic) | Um LLM enriquece cada pedaço com o contexto do documento antes de indexar; com busca híbrida, **até 69% menos erros de recuperação** | **Estrutura lógica**: cada seção diz o tema e enquadra a afirmação |
| **HyperRAG** | Hipergrafos: várias entidades ligadas ao mesmo tempo (não só em pares) | **Conhecimento rico e interligado** (horizonte mais longo) |
- **O que dá para ignorar:** qual arquitetura cada plataforma usa em cada momento, detalhes de implementação, os papers. **Otimizar para uma arquitetura específica é jogo perdido.** Todas premiam a mesma coisa: **qualidade, entidade clara, estrutura e autoridade temática**. Nenhuma premia conteúdo raso, vago ou desorganizado.

## 5. Regulação
- As IAs usam conteúdo sob leis que não foram feitas para isso. **Veículos processando, reguladores de olho.**
- **Maior pergunta aberta: atribuição e pagamento.** Hoje: pouca atribuição e pouco tráfego de volta.
- **Direito autoral e uso justo** em disputa nos EUA, UE e outros: cada país deve decidir diferente (fragmentação, como no SEO internacional, "mas com mais em jogo e menos precedente").
- **AI Act da UE:** pode tornar **obrigatório** o que hoje é voluntário (citar fontes, explicar o processo de busca, avisar quando o conteúdo é gerado por IA).
- **Licenciamento:** grandes veículos já fecharam acordos com plataformas de IA. Se virar padrão, as plataformas podem **priorizar conteúdo licenciado** e rebaixar o não licenciado em alguns contextos (incerto para quem é pequeno).
- **O que fazer já:** ser explícito sobre **procedência**: nomear as fontes, **datar os dados**, atribuir as citações. Serve para qualquer regra que vier e é exatamente o conteúdo "rastreável e verificável" que a IA cita com confiança.

## 6. Personalização e memória do usuário
- ChatGPT já guarda memória entre sessões; Google personaliza; Perplexity testa perfis. **A IA vai saber quem está perguntando antes de buscar.**
- Ex.: um engenheiro de SaaS que avaliou 3 fornecedores no último mês recebe outra resposta para "o que considerar ao escolher uma plataforma de dados?" do que alguém anônimo.
- **Oportunidade:** se teu conteúdo funciona para um segmento, tende a ser citado **de novo** para as pessoas desse segmento. Sinal de engajamento vira preferência de busca, **parece mais "construir relacionamento" do que SEO**.
- **Desafio:** cada pessoa vê pedaços diferentes do teu conteúdo. **Qualquer trecho pode virar a principal representação da tua marca para alguém** → todo trecho tem que representar a marca certo sozinho; o ponto de vista de especialista em toda parte (não só na introdução e conclusão); dados espalhados pelo texto.
- **Primeiro contato vale muito mais:** quem ganha a confiança do usuário quando ele está formando a primeira ideia do assunto leva vantagem nas perguntas seguintes. "Uma citação boa no começo da pesquisa vale mais que uma dúzia no fim."

---

## O plano de 12 meses do autor

### Primeiros 30 dias: diagnóstico e base
1. **Auditoria de citação pensando em prompts, não em palavras-chave.** **Prompts se agrupam:** quem ganha "qual o melhor dentista no nordeste de Portland?" quase com certeza ganha "moro no NE de Portland e preciso de dentista que aceite meu convênio" e "quais dentistas do NE de Portland são bons para Invisalign?". Em vez de 50 perguntas, achar **~5 prompts centrais, um por grupo importante**.
   - **E os prompts negativos:** os grupos que tu **não quer ganhar** porque não são teu cliente ideal. Clínica que não quer brigar por preço **não otimiza** para "dentistas mais baratos do NE de Portland".
   - Rodar os 5 em AI Overviews, Perplexity, ChatGPT com busca, Claude e Copilot. Anotar quem é citado, que tipo de conteúdo é puxado, se tu aparece. **Essa é tua linha de base** ("onde tu está, não onde tu acha que está").
2. Pegar os **2-3 conteúdos de maior autoridade** e fazer auditoria por trecho: cada seção diz o tema na 1ª frase? toda afirmação tem fato, fonte nomeada ou número? os títulos dizem do que a seção trata sem precisar de contexto?
3. **Checar a entidade:** Knowledge Graph, Wikipedia, Wikidata, bancos de dados do setor (marca, pessoas-chave, produtos).
4. **Auditoria multimodal rápida:** 10 páginas que vão bem → qualidade do alt text, transcrição dos vídeos, dados dos gráficos também em texto.
5. **Linha de base de monitoramento** recorrente nas plataformas prioritárias.

### Próximo trimestre: melhoria sistemática
- **Não sair escrevendo conteúdo.** "Algo como **90%** do que influencia a visibilidade em IA são **menções fora do site**, não as palavras nas tuas páginas." **O primeiro passo do trimestre é uma campanha de PR** nos lugares de terceiros que as IAs usam para confirmar quem tu é.
  - **Depende do setor:** consultor financeiro → pagar para estar na lista "melhores planejadores financeiros para médicos" do maior blog do nicho · agência de software → **Clutch** com reviews reais · agência de marketing → **DesignRush** · software corporativo → PR sobre Gartner · SaaS → programa de reviews no **G2**. "Invista em corroboração de fora antes de gastar mais um real em conteúdo no site."
- **Só depois:** escolher **um grupo de conteúdo** e passar pelo funil de 5 portões, **portão por portão** (descoberta → recuperação → seleção), sem pular. Mais lento, mas dá resultado que tu consegue atribuir e aprender.
- **Mapear todo o espaço de prompts** dos temas centrais e cobrir as lacunas (cada grupo com conteúdo que responde direto e se sustenta sozinho).
- **B2B:** começar a estratégia de RAG corporativo (quais conteúdos vão parar na base interna do cliente? estão estruturados para isso?).
- **Uma iniciativa de entidade**, bem feita (rumo à Wikipedia, schema, consistência, ou pessoas e produtos certos em fontes de autoridade).

### Os 12 meses seguintes: construir e adaptar
- Acompanhar a regulação **sem reagir demais** ao que ainda é previsão.
- Medir como a **personalização** afeta as citações (quem entender primeiro sai na frente).
- **Otimização agêntica:** ver quais conteúdos são citados nas respostas de várias etapas (AI Mode, Pro Search, deep research) = os de maior autoridade. Estudar o que eles têm de diferente e trazer o resto da biblioteca para esse padrão.
- **Qualidade > quantidade.** Quanto mais os sistemas se autocorrigem, maior a distância entre conteúdo feito para ser útil e conteúdo feito para enganar algoritmo.

## Fechamento
- AEO é **realmente novo**; quem está construindo especialidade agora está numa fronteira sem manual. Desconfortável, mas é uma **oportunidade rara**.
- Os fundamentos que ganham citação são os mesmos que sempre fizeram um conteúdo valer a pena: **especialidade apresentada com clareza, afirmação com fato específico, cobertura funda o bastante para responder de verdade**.
- "Construa algo digno de ser citado, e faça a tua marca digna de ser citada pelos outros também."

---

## O que eu tiro para a nossa startup (cap. 8)

1. **O próprio autor diz "90% está fora do site" e "primeiro PR, depois conteúdo".** Repete a tese do cap. 6: o produto que **executa o off-site** (presença em diretórios/listas/reviews do nicho, Wikidata, consistência de entidade, PR) é onde está o resultado. Monitoramento sozinho já tem 20+ concorrentes.
2. **Nosso método de onboarding já está pronto no livro** e vira o "produto de entrada":
   - **Dia 1-30:** 5 prompts centrais por grupo + **prompts negativos** × 5 IAs = linha de base; auditoria por trecho dos 3 melhores conteúdos; checagem de entidade; auditoria multimodal de 10 páginas.
   - **Trimestre:** campanha de terceiros do setor → 1 grupo de conteúdo pelo funil de 5 portões → 1 iniciativa de entidade.
   - Dá para vender como **pacote de 90 dias** com preço fixo e depois mensalidade de monitoramento + execução.
3. **"Agrupar prompts" é uma feature forte:** o cliente não precisa rastrear 500 perguntas. A ferramenta junta variações em **grupos de intenção** e mostra 5-10 grupos (e os que ele **não** quer ganhar). Mais barato de rodar e mais fácil de entender.
4. **Oportunidades que quase ninguém está atacando:**
   - **Auditor multimodal:** alt text com dado e afirmação, transcrição e capítulos de vídeo, números dos gráficos em texto. Automatizável com IA de visão.
   - **Prontidão para agentes:** API/endpoints de dados, schema rico, conteúdo em peças independentes. Casa com o "compras por agente" do cap. 7.
   - **RAG corporativo para B2B:** preparar docs, estudos de caso e comparações para aparecer **dentro** do Notion/Slack/Salesforce do cliente. Ninguém mede isso ainda.
   - **Selo de procedência:** checar se o conteúdo nomeia fontes, data os dados e atribui citações (bom para AEO e para a regulação que vem).
5. **Posicionamento honesto:** o autor ironiza quem "vende previsão". A nossa promessa não deve ser "vamos te colocar no topo do ChatGPT", e sim **medir direito (com rigor estatístico), executar o que o livro mostra que funciona e acompanhar a deriva**. Isso também nos protege de prometer o que a gente não controla.
6. **Atenção:** "pagar para entrar numa lista do maior blog do nicho" (exemplo do consultor financeiro) é aceito pelo autor, mas no Brasil precisamos ver regras de publicidade (CONAR, e em saúde/jurídico CFM/OAB). E nada de lista em massa em fazenda de conteúdo (cap. 7: as IAs estão rebaixando isso).
