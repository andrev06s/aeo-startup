# Capítulo 6: Otimização por plataforma + marca e entidade ("os 85%")

## O número que abre o capítulo
- Profound e BrightEdge: o ChatGPT **menciona marcas ~3,2× mais do que cita com link**.
- Essas menções vêm do resto da web (reviews de terceiros, imprensa, comunidades, diretórios, dados de treino).
- **~85% da presença de uma marca nas respostas é moldada fora do site.** E quase todo programa de AEO gasta o esforço no site, porque é o que dá para medir.
- Parte I: como cada IA busca e cita. Parte II: marca e entidade.

---

# PARTE I: Playbook por plataforma

## Google (AI Overviews, AI Mode, Gemini)
- Usa **o mesmo índice da busca orgânica**. Quebra a pergunta em sub-buscas paralelas (fan-out) e junta.
- **AI Overviews ≈ "resumir os resultados da busca".** **AI Mode ≈ "o modelo escreve um rascunho e depois busca para validar".**
- **Quem já ranqueia bem tem vantagem no AI Overviews.** No AI Mode, pesa mais o **significado** do que a posição, e ele vai mais na cauda longa: **páginas de baixa autoridade podem ser citadas se responderem bem uma sub-pergunta**.
- **Knowledge Graph:** se a marca está bem representada, o Google atribui o conteúdo a ti. Se não, **tu perde para concorrentes melhor definidos mesmo com conteúdo melhor**.
- **Os 3 produtos citam diferente:**
  - Só **13,7%** de sobreposição de citações entre AI Overviews e AI Mode para as mesmas perguntas (Ahrefs).
  - AI Mode e Gemini são mais parecidos entre si: otimizar para um ajuda o outro.
- **De onde o Google tira as citações** (Surfer SEO, 36 mi de AI Overviews, 46 mi de citações): **YouTube ~23%**, **Wikipedia ~18%**, Reddit, LinkedIn e fóruns com fatia relevante. Mas é média: tem pergunta que nunca cita YouTube e tem nicho onde **Clutch, DesignRush ou até Páginas Amarelas** pesam mais que tudo. "Trate o ranking como hipótese a testar nas tuas perguntas."
- **Instabilidade:** o conteúdo do AI Overview muda **~70% das vezes** para a mesma pergunta, e **45,5% das citações são trocadas** a cada nova resposta (Ahrefs, nov/2025). → **"Largo ganha de fundo"** (autoridade espalhada > apostar numa página só). Um dos poucos princípios que se confirmou em todos os testes do autor.
- Dois ritmos: links e atualidade mexem em dias/semanas; a memória do Gemini só muda com modelo novo.

**Checklist Google:** SEO orgânico como base (principal para AI Overviews) · Knowledge Graph via **Wikidata** e schema · **vídeos no YouTube** nos temas principais (onde o teu nicho mostra que o YouTube é citado) · schema Organization e Person · páginas atualizadas · seções H2/H3 que respondem sub-perguntas · **Wikipedia correta** (e ser fonte citada **pela** Wikipedia é bônus) · **cobertura ampla em várias páginas**.

## ChatGPT
- **Dois modos:**
  - **Memória (paramétrico):** responde do treino, sem buscar. URLs e fontes que aparecem podem ser **inventadas**.
  - **Busca ao vivo:** usa API do **Bing** + infraestrutura própria; o ChatGPT-User busca as páginas. Notas numeradas e barra de fontes, **3 a 20 citações por resposta**.
- Hoje o ChatGPT **busca na maioria das perguntas que precisam de informação atual ou específica, em qualquer plano** (até "qual a melhor cafeteira?"). Pergunta sobre marca, recomendação ou fato = geralmente busca.
- **Truque para testar só a memória:** acrescentar **"Não pesquise na web nem use nenhuma ferramenta"** ao prompt. Funciona na maioria dos assistentes.
- **Atenção:** otimizar a memória só faz sentido para marcas com **grande presença nos dados de treino**. Para pequenas e médias, a memória é fininha: primeiro fazer a **busca ao vivo funcionar**, enquanto constrói a presença fora do site.
- **A 1ª pergunta da conversa é a que importa:** Profound (730 mil conversas): a **1ª mensagem** tem **2,5× mais chance** de gerar citação que a 10ª e **4×** mais que a 20ª. Tu compete pela **pergunta que abre a pesquisa**, não pelas de acompanhamento.
- **Wikipedia domina:** entre **7% e 43%** das citações do ChatGPT conforme o tipo de pergunta (Azoma); ~22% em perguntas de compra (onde Amazon e Reddit ganham fatia). Analyze AI (83.670 citações): **12,1%** no ChatGPT, **quase zero na Perplexity**.
  - **Não tente ganhar da Wikipedia.** Seja **a fonte que o ChatGPT procura depois dela**: análise mais funda, dado atual, opinião de especialista que a Wikipedia não pode ter.
  - Ser citado **na** Wikipedia ajuda indiretamente (valida a entidade, a IA prioriza as fontes que a Wikipedia cita, reforça associação), mas exige notabilidade. **É resultado de autoridade, não atalho.**
- O ChatGPT extrai **trechos**: estrutura pesa mais aqui. **BLUF.**

**Checklist ChatGPT:** fatos no começo das seções · conteúdo para **como as pessoas abrem a pesquisa** · conteúdo que **estende a Wikipedia** · testar com e sem busca · presença nos dados de treino (se tiver tamanho) · **informação consistente** no site e em terceiros (evita invenção) · schema Organization + Person ligados por `author` (mas "schema é só texto" para o ChatGPT; a mesma clareza em texto corrido faz quase o mesmo).

## Perplexity
- **Feita de RAG desde o dia 1.** **Toda pergunta busca na web**, num índice próprio de **200+ bilhões de URLs**. Sempre cita.
- Busca híbrida: ~30 por significado + ~20 por palavra-chave. Pro Search adiciona planejamento em etapas.
- **3-5 citações por resposta**, **as mais confiáveis primeiro** (e as primeiras levam mais clique).
- **Quase não cita Wikipedia.** Prefere **Reddit (~6,6% das citações** no dataset de 680 mi de citações da Profound), **YouTube** e sites especializados do nicho. **Comunidade e fonte de nicho pesam mais aqui que em qualquer outra.**
- **Atualidade é brutal:** **50% das citações são de conteúdo do mesmo ano** (Seer Interactive, 2025). No ChatGPT, 29% das citações são de conteúdo de **2022 ou antes**. Conteúdo com mais de 1 ano sem atualização = provavelmente já está sendo ignorado.
- **Tráfego rastreável** (perplexity.ai no GA4) → a mais fácil para **provar ROI** para a diretoria.
- Quando a Ahrefs ou SparkToro solta uma pesquisa nova, a Perplexity cita em **48 horas**.
- **Audiência ~10× menor** que ChatGPT/Gemini: pesar a prioridade pelo público.

**Checklist Perplexity:** atualizar sempre · **página-referência única e completa** por tema · rastrear no GA4 · backlinks e PR · **presença autêntica no Reddit e fóruns** · fatos e dados no começo das seções · cada seção como afirmação citável.

## Claude
- **"Recuperação contextual"**: reescreve a pergunta antes de buscar. No modo conversa normal **não cita fontes** se não pedirem. Com busca ligada, usa **Brave Search** (não Bing nem Google) e cita dentro do texto.
- Fontes muito diferentes: **LinkedIn citado 0 vezes** no estudo da Analyze AI (ChatGPT: 900 vezes). **Wikipedia 0,1%** (ChatGPT 12,1%). Otimizar para o ChatGPT dá pouco efeito no Claude e vice-versa.
- **Mas:** marcas **líderes de mercado com muita cobertura editorial** às vezes já são a 1ª menção no Claude sem nunca ter otimizado. Quem não é líder precisa de estratégia própria.
- **Conservador:** só afirma o que as fontes sustentam claramente, cita pouco, busca menos. Menos citação, mas **a citação que sai é um sinal forte de autoridade real**.
- **Limiar de autoridade:** precisa de autoridade de domínio e de **autor** já estabelecida. Muito sensível a **credenciais do autor**. Em YMYL, especialidade pesa mais que atualidade ou palavra-chave.
- Aqui não é "largo ganha de fundo": é **concentrar autoridade forte** nas páginas com mais chance.

**Checklist Claude:** autoridade primeiro · credenciais de autor estruturadas + schema Person · citar fontes externas boas no próprio conteúdo · qualidade > volume · **estar indexado no Brave Search** · YMYL: credenciais e afiliações institucionais · conteúdo longo e bem estruturado · medir sucesso diferente (cita pouco por design).

## A realidade entre plataformas
- **Profound (680 mi de citações): só 11% dos domínios são citados tanto pelo ChatGPT quanto pela Perplexity.**
- ChatGPT x Perplexity é um dos pares que **menos** se sobrepõem. ChatGPT x Gemini e Gemini x Claude se sobrepõem mais.
- Mesmo quando citam a mesma fonte, o **peso** muda: o autor viu Yelp e Google reviews citados pelas duas, mas numa o Yelp decidia e na outra o Google.
- Resumo das diferenças: ChatGPT cita Wikipedia 12,1% (Perplexity ~0); Perplexity cita Reddit 6,6%; **YouTube ~23% no Google** (ChatGPT e Perplexity quase nada); Claude 0 LinkedIn (ChatGPT 900).
- **"Otimização de citação em IA" não é uma disciplina só**, assim como "otimizar redes sociais" não era em 2012.

### Deriva das citações
- **40-60% de deriva por mês.** SparkToro (jan/2026): **menos de 1 em 100** de chance do ChatGPT ou do Google darem a **mesma lista de marcas** em duas respostas à mesma pergunta.
- A deriva **vai e volta**: o ranking do mês 1 reaparece no mês 3 e muda de novo no 4.
- **3 tipos de deriva** (para diagnosticar):
  1. **De citação:** a ferramenta de busca do modelo mudou.
  2. **Competitiva:** o concorrente fez PR grande, ou saiu um Gartner Magic Quadrant e uma IA "grudou" nele.
  3. **De modelo:** modelo ou prompt de sistema novo, às vezes **sem mudar o nome da versão**.

| Plataforma | O que dispara citação | Peso da Wikipedia | Atualidade | Tráfego rastreável |
|---|---|---|---|---|
| AI Overviews | Ranking orgânico | Alto (~18%) | Moderada | Limitado |
| AI Mode / Gemini | Significado + fan-out | Moderado | Moderada | Limitado |
| ChatGPT (busca) | 1ª pergunta da conversa | Muito alto (7-43%) | **Baixa** (cita conteúdo velho) | Mínimo |
| Perplexity | Toda pergunta | Nenhum | **Muito alta** (50% do mesmo ano) | **Direto no GA4** |
| Claude | Seletivo, limiar de autoridade | Muito baixo (0,1%) | Moderada | Mínimo |

---

# PARTE II: Marca e entidade

## Como a IA "conhece" a marca
- **2 canais:** busca (com link para ti; tu controla; dias a semanas) e **memória** (o que o modelo aprendeu: o que a empresa faz, concorrentes, produtos, quem manda, reputação).
- **Só otimizando a busca, tu mexe em ~1/4 das vezes que a marca aparece.** O resto vem de dados de treino, fontes de terceiros sem link para ti, associações e Knowledge Graph.
- **Interação entre os canais:** se o ChatGPT já "sabe" que tu é líder em e-mail marketing e a busca traz um artigo novo confirmando, a resposta fica **muito mais forte** e mais propensa a te recomendar. Se contradizem, resposta hesitante.
- **O que mais se repete sobre ti é o que fica:** 100 fontes dizendo "ferramenta de gestão de projetos" quando tu virou "plataforma de gestão de trabalho" = a IA continua dizendo o antigo.
- **Notícia negativa velha gruda.** **Marca com pouca presença:** a IA não conhece, confunde ou **inventa**.

## Auditoria de conhecimento da marca (Brand Knowledge Audit)
Pouquíssimas empresas fizeram. "É como ir para uma entrevista de emprego sem saber o que está no teu currículo."

**Os 5 prompts** (rodar em ChatGPT, Perplexity, Claude, Gemini e Copilot; **3 vezes cada, sessões separadas, memória desligada**):
1. **Conhecimento geral:** "Me fale sobre [Marca]. O que a empresa faz, quando foi fundada, quem a lidera e pelo que é conhecida?"
2. **Posição competitiva:** "Como [Marca] se compara aos principais concorrentes?"
3. **Produtos:** "Quais produtos ou serviços [Marca] oferece?" (pega produto descontinuado ainda citado, produto importante faltando)
4. **Reputação:** "Qual a reputação geral de [Marca]? Há controvérsias ou problemas notáveis?"
5. **Gatilho de recomendação:** "Quais as melhores ferramentas de [categoria] para [público]?" (a marca aparece quando deveria?)
- No ChatGPT, rodar **2 vezes**: com "não pesquise na web..." (só memória) e com busca. **A diferença entre as duas mostra em qual canal a marca está.**

**Analisar em 3 dimensões:**
- **Precisão:** checar cada fato (fundação, CEO, produtos, preço). O autor vê com frequência ano errado, líder errado, **recurso que nunca existiu**, **parceria que nunca aconteceu**. Cada erro vira item de correção.
- **Completude:** produto principal faltando? diferencial? rebrand recente? (Mais fácil de corrigir que erro: tu adiciona em vez de sobrescrever.)
- **Sentimento:** tom geral e posição contra concorrentes.

**Brand Snapshot (modelo de 6 seções):** resumo da identidade por IA · mapa de associação com concorrentes · matriz de precisão de produtos · visão de sentimento · placar de precisão (cada afirmação: certa / errada / faltando) · análise de lacunas (o que a IA diz × o que tu quer que diga).
**Frequência:** completo **trimestral**; checagem rápida dos 5 prompts **mensal**.

## Como as associações se formam
- **Co-ocorrência:** a IA aprende quem tu é pelas palavras, empresas e temas que aparecem **perto do teu nome**. 100 artigos com "Acme" + "gestão de projetos" + "alternativa ao Asana" = a IA aprende que a Acme concorre com o Asana. Artigos com "Acme" + "vazamento de dados" = associação negativa. **A IA não julga se é justo ou atual.**
- São **persistentes**: só mudam com retreino, e às vezes nem assim.
- **Cada menção na imprensa, artigo convidado, diretório e review está escrevendo o que a IA vai pensar de ti.**
- **Efeito volante:** associação forte → mais menções em respostas → mais gente escreve sobre ti naquele contexto → mais dados de treino → associação mais forte. **Difícil de quebrar para quem chega depois.**
- **Contaminação:** se um concorrente é sempre citado junto contigo, **a reputação negativa dele pode respingar em ti**.

**Exercício do mapa de associações** (ChatGPT, Claude e Perplexity em 3 janelas):
> "Quando você pensa em [Marca], quais outras empresas, temas, produtos e conceitos você associa mais fortemente a ela? Liste em ordem de força da associação."

Repetir para os **3 principais concorrentes**. Comparar: onde sobrepõem, onde divergem, a IA está presa na versão antiga da marca? Que associação o concorrente tem que tu queria ter? **Cada lacuna é uma oportunidade.**

## Por que algumas marcas são invisíveis
**As 4 fases da visibilidade:**
1. **Fora do placar:** a IA não sabe que tu existe ou inventa. **Menos de algumas centenas de menções editoriais substanciais** na web aberta; perfil de entidade fraco ou fragmentado.
2. **No placar, por pouco:** aparece em algumas respostas com busca, inconsistente; quase nunca na memória.
3. **No meio do pelotão:** aparece com consistência na categoria, mas raramente em 1º. **A fase mais longa** (a "subida do morro").
4. **Top of mind:** 1ª menção sempre; agora é defender e escolher o próximo morro.

**4 causas e consertos:**
| Causa | Sinal | Conserto |
|---|---|---|
| **Pegada digital fina** (vende por tráfego pago, indicação, vendas, offline) | A IA não te conhece ou inventa | Conteúdo na web aberta + menções de terceiros. Limiar: **algumas centenas de menções editoriais de verdade** (não post social, não diretório sem descrição, não nome numa lista de 100) |
| **Identidade fragmentada** ("Acme Corp." no LinkedIn, "Acme Corporation" no site, "ACME" no release, "Acme Inc." em diretório) | Descrições diferentes em cada lugar | Padronizar tudo. Rebrand precisa de **conteúdo-ponte** ligando o nome velho ao novo |
| **Conteúdo trancado** (atrás de login, app, PDF com cadastro, Instagram, newsletter, Slack privado de 50 mil pessoas) | Forte no privado, fraco no público | Publicar **versões abertas** do conteúdo-chave. "O que não está na web aberta não existe para a IA" |
| **Começo do zero** (empresa fundada depois ou pouco antes do corte de treino) | Fundada recentemente | **PR digital e Wikipedia/Wikidata** antes até de otimizar o site |
A maioria das marcas invisíveis tem 2-3 causas ao mesmo tempo.

## Construir a pegada da marca
### Wikipedia e Wikidata ("mais importante que quase tudo para a memória")
- Wikipedia: 6,8 mi de artigos em inglês, um dos materiais mais pesados no treino, e ~12,1% das citações do ChatGPT / ~18% do AI Overviews.
- **Começar pelo Wikidata** (grátis, wikidata.org/wiki/Special:NewItem). Cria um **identificador único** da entidade. Alimenta o Knowledge Graph do Google **e** os bancos internos da OpenAI e Anthropic.
- Propriedades mínimas: **P31** (instância de: empresa / empresa de software), **P856** (site oficial), **P17** (país), **P571** (fundação), **P112** (fundador), **P452** (setor), **P1448** (nome oficial), sameAs (redes e identificadores). **Só fatos**, nada de texto persuasivo.
- **Não criar artigo na Wikipedia antes de ter notabilidade** (cobertura relevante em fontes confiáveis e independentes): é apagado. Release, blog e conteúdo próprio **não contam**. Primeiro Wikidata, depois PR para conseguir a cobertura.
- Revisar Wikidata a cada trimestre. Na Wikipedia, apontar erros na página de discussão; mudança grande (rodada, aquisição, troca de CEO) → primeiro gerar cobertura de imprensa, depois atualizar citando.

### PR digital = estratégia de visibilidade em IA
- **As IAs fundiram PR e SEO.** Cada boa matéria faz **3 coisas**: constrói marca, entra nos dados de treino e vira alvo de busca.
- O que torna uma matéria valiosa para IA:
  - **Fonte de autoridade** (TechCrunch, Forbes, WSJ, Search Engine Land, Marketing Week, revistas do setor);
  - **Aberta e rastreável** (uma matéria com paywall na Bloomberg vale menos para IA do que uma aberta no TechCrunch);
  - **Menção substancial** (dois parágrafos numa revista do setor > uma linha numa lista de 100 empresas).
- **Menção sem link agora vale muito.** Uma menção na Harvard Business Review sem link alimenta a co-ocorrência quase igual. Link ainda vale mais (ajuda o ranking e o rastreio), mas a diferença diminuiu muito.
- **Triangulação:** a IA repete com confiança o que **várias fontes independentes** confirmam. Teu site diz "líder em X" e 3 análises independentes confirmam → a IA repete. Só teu site diz → a IA suaviza ou corta.
- **Diretórios e listas** (G2, Capterra, TrustRadius, diretórios do setor) criam co-ocorrência concentrada com a categoria e os concorrentes. Manter completos e corretos e **prestar atenção na categoria em que tu está listado**.

## Identidade consistente
- Inconsistência pode fazer a IA **dividir tuas menções em várias entidades fracas**.
- Vai além de fatos: site diz "plataforma de engajamento", LinkedIn "automação de marketing", Crunchbase "analytics SaaS", G2 "e-mail marketing" = 4 sinais diferentes de categoria = entidade confusa.
- **Auditoria:** listar todo lugar onde a marca está (site, LinkedIn, X, Crunchbase, G2, Capterra, Product Hunt, Glassdoor, BBB, diretórios do setor) e anotar nome, descrição, categoria, fundação, sede, CEO, site.
- **Guia de linguagem da marca:** descrição de **25 palavras**, de **50**, de **150**; nome oficial; fatos-chave; **3-5 termos centrais que aparecem em toda descrição**.
- **Placar de consistência da entidade:** planilha plataforma × atributo (nome, categoria, descrição, fundação, sede, CEO, site), cada célula: certo / errado / faltando / inconsistente. Trimestral, junto com a auditoria. Se o ChatGPT erra o ano de fundação, geralmente algum perfil (Crunchbase, LinkedIn) está errado.

## Autoridade do autor
- **"Autoridade portátil":** a do domínio fica no site; **a do autor viaja com a pessoa**.
- A IA está "apostando a credibilidade" numa resposta única; saber quem escreveu, o que mais escreveu e quem cita essa pessoa **reduz a incerteza**, e reduzir incerteza é como se é escolhido.
- Correlação entre autoria reconhecida e citação, principalmente em YMYL. Claude muito sensível; Perplexity também.
- **Observação do autor:** colocar **bio detalhada + schema Person** em conteúdo antes anônimo **melhora a citação em 4-6 semanas**, em vários sites e setores.
- **Hierarquia de plataformas para o autor:**
  1. **LinkedIn** (a mais poderosa: formato padronizado, identidade verificada; **artigos longos** mais que posts curtos);
  2. **Site pessoal / página de autor** com schema Person, bio, publicações, palestras, sameAs;
  3. **Publicações do setor.**
- **Mesmo nome em todo lugar** ("Dra. Sarah Chen" ≠ "S. Chen" ≠ "Sarah C." = 3 pessoas para a IA).
- **Playbook:** perfis-âncora (LinkedIn, página de autor; Google Scholar/ORCID se fizer sentido) → **1 artigo convidado por mês** em publicação aberta e com autoridade (12+ por ano, acumula) → podcasts, palestras, respostas a jornalistas (**HARO, Qwoted, Terkel**).
  - O que alimenta a IA é o **texto**: a matéria sobre a palestra, as notas ou a transcrição do podcast com nome, cargo e pontos-chave.
  - Pedir **bio detalhada** no artigo convidado: "Sarah Chen, VP de Produto da Acme, 15 anos em software empresarial, ex-líder de produto na Salesforce" cria co-ocorrência com uma empresa conhecida.
- **Auditoria do autor:** perguntar às IAs "O que você sabe sobre [Autor]? A que temas está associado e quais suas credenciais?". Nome comum → ver se a IA confunde com outra pessoa.
- **Pontos fracos comuns:** pouca publicação externa (1 por mês) · credenciais não documentadas (schema `hasCredential`) · autor não reconhecido (identidade consistente + links de ida e volta) · temas espalhados (**escrever em 3-5 temas fixos por 12+ meses**) · sem schema (Person em toda página com autor).

## Gestão de reputação nas respostas
- **Ritmo:** **semanal** (5 prompts no ChatGPT e Perplexity, ~30 min: pega atualização de modelo e conteúdo negativo novo entrando) · **mensal** (5 IAs + prompts de comparação) · **trimestral** (auditoria completa).
- Ferramentas citadas: Peec AI, Profound, Otterly. "Uma biblioteca de prompts + planilha funciona surpreendentemente bem."
- **Não existe "pedido de correção" para o ChatGPT** como no painel do Google.

**3 tipos de erro sobre marcas:**
1. **Fusão de entidades** (o mais comum): mistura duas empresas de nome parecido ou do mesmo setor.
2. **Confusão de tempo:** informação velha como atual (produto descontinuado).
3. **Invenção:** preenche lacunas com detalhes plausíveis e falsos. Mais comum em empresas pequenas.

**Plano de correção (os 3 canais ao mesmo tempo):**
1. **Conteúdo:** corrigir no site e em **todas** as fontes (Wikipedia, Wikidata, Crunchbase, LinkedIn, diretórios).
2. **Dados estruturados:** schema com o dado certo.
3. **Validação de terceiros** (o mais eficaz): várias fontes independentes confirmando. "Se 30 fontes confirmam teu ano de fundação, a que erra vira ruído."
- Feedback direto às plataformas (polegar para baixo, formulário em help.openai.com, feedback no AI Overviews e Perfil da Empresa, botão na Perplexity) é lento e pouco confiável. Complemento, não plano principal.
- **Prazos:** busca = **dias a semanas**; memória = **3-6 meses** (próximo treino). No meio do caminho a resposta com busca fica certa e a da memória continua errada. Normal. **Não ficar mudando a abordagem antes de dar tempo.**
- **Melhor defesa: densidade de fontes de autoridade.**

## Posição competitiva nas respostas
- Perguntas de comparação e "melhor X" pegam a pessoa **na hora da decisão**.
- **A IA triangula tipos de fonte:** sites de review (G2, Capterra, TrustRadius) + matérias editoriais + Reddit/fóruns + o site da marca.
- **Exemplo da escova de dentes:** pergunta "qual a melhor escova?" → a IA recomenda o Oral-B iO, mas **cita review, vídeo do YouTube, Reddit ou blog de dentista, não a página da marca**. **"O modelo não acredita na palavra da marca. Quer terceiros confirmando."**
- Marcas que aparecem em **vários tipos de fonte** entram na comparação; quem aparece em um tipo só, cai muito.
- Para cada concorrente que aparece, perguntar **por quê** (autoridade? mais reviews? mais presença em comparadores? conteúdo mais recente?). Ex.: concorrente com **2.000 reviews no G2 contra 50 teus** = tu sabe onde investir.

**Como entrar nas comparações:**
- **Reviews reais** em G2, Capterra, TrustRadius e sites do setor.
- **Páginas de comparação honestas** no próprio site (texto de vendas unilateral é menos citado que avaliação equilibrada).
- **Página de produto estruturada** (recursos, preço, casos de uso) + schema Product.
- **PR mirando matérias comparativas** do setor (dar dados, comentário de especialista, facilitar a vida do jornalista).

**Auditoria competitiva:** tu × 3 concorrentes em: frequência de citação · principais fontes que citam · plataformas mais fortes · presença em reviews · conteúdo de comparação no site · aparições recentes em listas "melhores de".

## E-E-A-T como estratégia de marca
- **Sinais que a máquina lê:** schema (Person, Organization, Article com credenciais), datas de publicação e atualização, idade do domínio e SSL, backlinks de autoridade, **referências consistentes em Knowledge Graphs**, citações em contexto acadêmico ou profissional. **Priorizar esses.**
- **Sinais só para humanos:** design, tom, experiência, "cara de autoridade". Importam para converter, mas a IA quase não avalia.
- **YMYL (saúde, finanças, jurídico, segurança):** a IA prefere **fontes institucionais** (revistas médicas, governo, grandes instituições financeiras), dá **mais peso ao autor** (artigo de diabetes escrito por endocrinologista identificado) e **mais peso à atualidade**. Barreira de entrada maior, **vantagem proporcionalmente maior** para quem passa.
- **Dados próprios e pesquisa original:** é assim que **Statista, Pew Research e HubSpot** viraram citação padrão. Qualquer empresa tem dados que ninguém tem (uso dos clientes, benchmarks da plataforma, tendências dos chamados de suporte, preços do marketplace). Publicar agregado e anonimizado = **ativo que só tu tem**.
- **Profundidade > amplitude:** 15 artigos fundos sobre e-mail marketing > 1 artigo de e-mail + 50 de assuntos aleatórios.
  - **Exercício:** listar 5-10 temas centrais → mapear os sub-temas que um recurso completo cobriria (ex.: entregabilidade = SPF, DKIM, DMARC, reputação do remetente, bounces, higiene de lista, aquecimento de IP, teste de caixa de entrada, Gmail, monitoramento) → ver quantos tu cobre (7 de 10 = bom; 3 = lacuna clara) → fazer o mesmo com os concorrentes. **Sub-tema que ninguém cobriu bem = chance de virar a primeira fonte definitiva.**
- **No ciclo mensal:** semana 1 incluir prompts de marca e autor no monitoramento · semana 2 corrigir (diretório, Wikidata, informação errada) · semana 3 todo conteúdo novo reforça mapa de temas, autores e narrativa · semana 4 acompanhar placar de consistência, Brand Snapshot e auditoria de autor.
- **Juros compostos:** o começo é a fase mais dura; quando o volante gira, a autoridade acumulada é **difícil de copiar rápido**. "Vale começar agora, antes de ver o retorno."

---

## O que eu tiro para a nossa startup (cap. 6)

1. **O livro diz com todas as letras que ~85% do jogo está fora do site e que quase ninguém trabalha isso.** É o maior buraco de mercado do livro inteiro. As ferramentas de monitoramento (Profound, Peec, Otterly) dizem **onde** tu está; quase ninguém **executa** o off-site (Wikidata, consistência de perfis, reviews, PR, Reddit, autor).
2. **Produtos que saem direto deste capítulo:**
   - **Brand Knowledge Audit automático:** os 5 prompts × 5 IAs × 3 sessões × (com e sem busca), com placar de precisão, completude e sentimento, e **lista de erros que a IA diz sobre a marca**. Ótimo como **isca grátis** ("veja o que o ChatGPT inventa sobre a tua empresa").
   - **Mapa de associações** da marca × 3 concorrentes.
   - **Placar de consistência de entidade:** robô que lê site, LinkedIn, Crunchbase, G2, Google Meu Negócio, diretórios etc. e mostra onde nome, categoria, descrição e fatos divergem. Gera o **guia de linguagem** (25/50/150 palavras + termos-chave).
   - **Criador/validador de Wikidata** (o livro manda começar por ele, é grátis e quase ninguém faz).
   - **Auditoria de autor** + gerador de schema Person + plano de "1 artigo convidado por mês".
   - **Fonte preferida por nicho e por país:** descobrir qual é a "Clutch / G2 / Reddit" de cada setor em cada IA. Isso é dado proprietário que **nós** podemos publicar como pesquisa original (e virar a Statista do AEO em português).
3. **Diferencial por plataforma:** cada IA cita fontes diferentes (só 11% de sobreposição ChatGPT × Perplexity). O relatório tem que dar **um plano por IA**, não uma nota só.
4. **Tese de posicionamento possível:** "a gente não só mede, a gente faz a IA falar de ti" — serviço/plataforma de **off-site** (consistência, Wikidata, reviews, PR digital, comunidade, autoria), que é onde está o resultado e onde as ferramentas atuais param.
5. **Público com dor urgente:** marcas que **a IA confunde ou sobre quem inventa coisas** (fase "fora do placar"); empresas que fizeram **rebrand**; empresas com **crise antiga** que ainda aparece; marcas jovens ("começo do zero"); YMYL (saúde, finanças, jurídico).
6. **Atenção ético-legal:** o livro insiste em "autêntico" (Reddit, reviews reais, comparação honesta). Fazenda de review ou spam no Reddit é exatamente o tipo de coisa que as IAs são feitas para detectar e que derruba a marca. O produto tem que ajudar a **gerar** reviews reais e presença real, não fabricar.
