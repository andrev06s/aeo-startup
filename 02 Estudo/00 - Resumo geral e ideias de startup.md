# Resumo geral do livro + ideias para a nossa startup

**Livro:** *Answer Engine Optimization: A Field Guide for Navigating AI-Driven Search and Discovery*, Rodrigo Stockebrand (chefe de LLM Search na Stripe; antes NASA e Entain), O'Reilly, julho de 2026. Repositório de código do livro: github.com/rodrigostockebrand/oreilly-aeo-book.

Lido inteiro (prefácio + 8 capítulos). Notas detalhadas de cada capítulo nos arquivos 01 a 08 desta pasta. Este arquivo junta o essencial e as ideias de negócio.

---

## AEO em um parágrafo
As pessoas estão trocando "pesquisar no Google e clicar em 10 links" por **perguntar a uma IA** (ChatGPT, Google AI Overviews / AI Mode / Gemini, Perplexity, Claude, Copilot) e receber **uma resposta pronta**. AEO é o trabalho de fazer a tua marca **aparecer, aparecer certa e ser recomendada** nessas respostas. A IA conhece uma marca por **dois canais**: a **memória** (o que aprendeu no treino, muda em meses) e a **busca ao vivo** (RAG: busca trechos na web na hora, muda em dias). A disputa não é mais por página no topo, é por **trecho escolhido** dentro da resposta. E a maior parte do jogo acontece **fora do teu site**.

## Os números que mais importam
| Número | O que significa |
|---|---|
| **~3,2×** | O ChatGPT **menciona** marcas 3,2× mais do que **cita com link**. Medir só link esconde a maior parte. |
| **~85%** (AirOps) / **"~90%"** (autor, cap. 8) | Da presença da marca nas respostas vem **de fora do site** (imprensa, reviews, Reddit, YouTube, diretórios, Wikipedia). |
| **11%** | Só 11% dos domínios são citados **tanto** pelo ChatGPT **quanto** pela Perplexity. Cada IA é um canal diferente. |
| **13,7%** | Sobreposição de citações entre AI Overviews e AI Mode (do mesmo Google!). |
| **40-60% / mês** | Deriva das citações. SparkToro: **menos de 1 em 100** de chance de a IA dar a mesma lista de marcas duas vezes. |
| **2,5×** | A **1ª pergunta** da conversa tem 2,5× mais chance de gerar citação do que a 10ª (4× mais que a 20ª). |
| **50%** | Das citações da Perplexity são de conteúdo **do mesmo ano**. No ChatGPT, 29% são de 2022 ou antes. |
| **12,1% / ~18% / ~0,1%** | Peso da Wikipedia nas citações de ChatGPT / AI Overviews / Claude. **YouTube ~23%** no Google. **Reddit ~6,6%** na Perplexity. **LinkedIn: 0 no Claude, 900 no ChatGPT.** |
| **100-250 palavras** | Tamanho do trecho que mais entra na resposta. A IA lê **trechos**, não páginas. |
| **40-60%** | Só essa parte do tráfego vindo do ChatGPT aparece no GA4. O "funil escuro" multiplica o impacto real por **3 a 6×**. |
| **25-30 perguntas × 3 rodadas** | Mínimo por plataforma para ter medição confiável (a IA não responde igual duas vezes). |
| **+20 ferramentas, +US$ 31 mi** | De investimento em ferramentas de AEO. Preços de referência: Otterly US$ 29-489, Peec US$ 49-299, Profound US$ 500-1.500 por mês. |

## O mapa do livro (os frameworks que viram produto)
1. **Pipeline de 7 etapas do RAG** (cap. 2): pergunta → reformulação e **fan-out** (a IA quebra em várias sub-buscas) → busca híbrida (palavra-chave + significado) → **reranking** → montagem do contexto → geração → checagem. Na 1ª triagem a IA olha só **título, URL, datas e meta description**.
2. **Três pilares** (cap. 2): base técnica · conteúdo · marca e entidade.
3. **Base técnica** (cap. 3): deixar os robôs de IA entrarem (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot...), **HTML que funciona sem JavaScript**, schema (Organization com sameAs, Article/Person, @graph), IndexNow (Bing → ChatGPT), datas coerentes, llms.txt, monitoramento de robôs pelos logs.
4. **Conteúdo** (cap. 4): **trechos que se sustentam sozinhos** (caça às dependências de contexto), resposta no começo (BLUF), fatos consistentes em todo lugar, as 4 intenções (definir, instruir, comparar, avaliar) e o **funil de 5 portões**: Descoberta → Recuperação → Seleção → Inclusão → Representação, com auditoria verde/amarelo/vermelho.
5. **Medição** (cap. 5): rigor estatístico (várias formas de perguntar × rodadas × IAs, perguntas de controle, diário de mudanças dos modelos), **Matriz de divergência por modelo**, **Citation Quality Score** (posição 30%, sentimento 30%, profundidade 20%, link 20%), **AI Visibility Index 0-100**, canal de IA no GA4, **funil escuro**, "receita em risco", painel executivo e **Readiness Report** trimestral.
6. **Plataformas e marca** (cap. 6): playbook por IA, **Brand Knowledge Audit** (5 prompts × 5 IAs × 3 sessões, com e sem busca), mapa de associações, as **4 fases** (fora do placar → no placar por pouco → meio do pelotão → top of mind), **Wikidata primeiro**, PR digital, consistência de entidade, autor, correção de alucinações, auditoria competitiva.
7. **Por setor** (cap. 7): saúde, jurídico, e-commerce, finanças, B2B/SaaS, local, mídia, cada um com ações, erros e checklist.
8. **Futuro** (cap. 8): agentes (lealdade à fonte dentro da sessão), multimodal, RAG corporativo, GraphRAG/Corrective/Contextual Retrieval, regulação, memória do usuário e o **plano de 12 meses**.

## As 10 ideias que atravessam o livro inteiro
1. **Trecho, não página.** Cada seção tem que responder sozinha, com tema na 1ª frase e fato verificável.
2. **Fora do site pesa mais que dentro.** "Primeiro PR e terceiros, depois conteúdo."
3. **A IA não acredita na palavra da marca.** Quer terceiros confirmando (triangulação): reviews, imprensa, comunidade, diretórios do nicho.
4. **Entidade clara é a infraestrutura.** Mesmo nome, mesma categoria, mesmos fatos em todo lugar; Wikidata; schema; autores com credenciais.
5. **Cada IA é um canal diferente.** Plano por plataforma, não uma nota só.
6. **Tudo oscila.** Medir com rigor estatístico e acompanhar todo mês; nunca tirar conclusão de uma resposta.
7. **Atualidade tem relógio por setor.** O erro mais comum de todos: conteúdo que foi ótimo e ficou velho sem ninguém perceber.
8. **Honestidade ganha citação.** Comparação equilibrada, limitações admitidas, preço publicado. Texto promocional é rebaixado.
9. **Pequeno e focado pode ganhar do grande.** Profundidade num tema > amplitude; agentes voltam na fonte que confiam.
10. **Fundamento vence previsão.** As arquiteturas mudam; todas premiam qualidade, entidade, estrutura e autoridade.

---

# Para a startup

## O que o mercado já tem (segundo o livro)
- **Monitoramento de citações:** Profound, Peec AI, Otterly, Ahrefs Brand Radar, Semrush Enterprise AIO, Conductor, BrightEdge, Promptwatch, ZipTie, AirOps. Mais de 20 plataformas, financiadas, em inglês, focadas em **"onde tu aparece"**.
- ⚠️ Esses dados são do livro (escrito em 2025/26). **Precisamos checar o mercado de hoje**, inclusive quem já atua no Brasil e em Portugal.
- **Atualização de 09/12/2026 (depois do livro):**
  - **Murmur (murmur.marketing): agência de GEO brasileira** com motor próprio de medição, **diagnóstico grátis em 2 minutos**, conteúdo publicado num subdomínio do cliente, contrato mensal sem fidelidade, rankings por setor e cases com número (inclusive a Capim, software para clínicas odontológicas). Foco em startups, B2B/SaaS e grandes empresas; PT-BR e EN. Detalhes no arquivo 09.
  - **Profound** mudou a bio para "plataforma de marketing com IA, com agentes e fluxos de trabalho": o líder está indo de medir para executar. Detalhes em `03 Negocio\Referencia - angulo Profound (Instagram).md`.

## Os buracos que o próprio livro aponta
1. **Execução do fora-do-site** (os ~85-90%): quase todo mundo mede ou mexe no site; quase ninguém **faz** Wikidata, consistência de perfis, reviews, presença nos diretórios e listas do nicho, PR digital, autor.
2. **Diagnóstico do porquê + conserto:** as ferramentas dizem **se** tu aparece; poucas dizem **em qual portão tu cai** e **reescrevem o trecho**.
3. **Rigor estatístico** na medição (quase ninguém faz direito).
4. **Ligar a dinheiro:** funil escuro, "receita em risco", GA4 + "como nos conheceu".
5. **Tradução por setor:** os clientes travam em "o que eu faço na segunda-feira".
6. **Fora do inglês:** português (BR e PT), espanhol, italiano, francês praticamente sem atendimento. E ninguém mapeou **quais fontes cada IA cita em cada setor no Brasil** (o "Yelp/G2/Clutch" brasileiro: Google, Reclame Aqui, Doctoralia, Jusbrasil, iFood, TripAdvisor, B2B Stack...).
7. **Fronteiras novas:** prontidão para agentes e compras por agente, multimodal (alt text, transcrição, gráfico em texto), RAG corporativo no B2B.

## Banco de ideias de produto (todas tiradas do livro)
**Isca / porta de entrada (grátis ou barato):**
- **"Raio-X da IA"**: com o nome e o site, mostra em minutos **o que ChatGPT, Gemini, Perplexity e Claude dizem da empresa** (erros, invenções, concorrentes que aparecem no lugar) + **nota técnica 0-100** (robôs bloqueados? HTML vazio sem JS? schema? datas?). É o "momento uau" da venda.
- Configurador de **GA4 para tráfego de IA** + pergunta "Como nos conheceu?" com opção IA.

**Diagnóstico:**
- Brand Knowledge Audit automático (5 prompts × IAs × sessões, com e sem busca) + **Brand Snapshot**.
- Funil de 5 portões por pergunta, verde/amarelo/vermelho.
- Mapa competitivo de citações ("teu concorrente real na IA não é quem tu pensa").
- Placar de consistência de entidade (site × LinkedIn × Google Perfil da Empresa × diretórios).
- Auditor multimodal e de prontidão para agentes.

**Conserto (onde está o valor):**
- Reescritor de trechos (dependência de contexto, BLUF, densidade, 100-250 palavras, "adjetivo → dado").
- Gerador de schema por setor; criador/validador de Wikidata.
- Motor de reviews (pedido na hora certa, resposta citando serviço e atendente).
- Gerador de páginas por unidade / jurisdição / integração / caso de uso, com conteúdo realmente diferente.
- Plano de presença de terceiros por nicho (em quais listas, diretórios e comunidades entrar).
- Vigia de conteúdo velho (taxa, preço, horário, diretriz).

**Recorrência:**
- Monitoramento mensal com rigor estatístico, AVI 0-100, painel executivo, deriva explicada, Readiness Report trimestral.

## Caminhos possíveis
| Caminho | Como seria | A favor | Contra |
|---|---|---|---|
| **A. SaaS de monitoramento em PT/ES/IT/FR** | "Peec/Otterly em português", com rigor estatístico | Escala; buraco de idioma | Briga com gente financiada que pode só adicionar idiomas; custo alto de rodar consultas; "mais um monitor" |
| **B. Serviço com software por trás, num setor** (ex.: negócios locais e clínicas) | Raio-X grátis → pacote de 90 dias → mensalidade. A gente executa o off-site e o on-site usando ferramentas próprias | Caixa rápido; é onde está o resultado (off-site); aprende o que automatizar; pouquíssima concorrência no Brasil | Serviço escala menos; precisa de processo e gente |
| **C. Plataforma de execução para marcas B2B/SaaS** | Brand Audit + consistência de entidade + Wikidata + PR + comparações honestas + docs | Setor onde o autor viu as viradas mais rápidas; ticket maior | Venda B2B mais lenta; cliente mais exigente |
| **D. Infoproduto "AEO para o teu negócio"** | Curso/guia original + ferramenta simples, vendido com tráfego pago | É a especialidade do André; valida demanda rápido e barato | O próprio autor ironiza "quem vende previsão em curso"; vida curta se o tema mudar rápido; não pode copiar o livro |

## Minha recomendação (para discutirmos)
> **Ajuste de 09/12/2026:** a Murmur já faz o "serviço com software + diagnóstico grátis" em **B2B/SaaS no Brasil**. Isso reforça entrar por onde ela não está: **negócio local / pequena empresa** (com a parte local do fora-do-site: Google Meu Negócio, reviews, NAP, Doctoralia, iFood) e/ou **outros países e idiomas** (Portugal, Itália, França, Espanha). O texto abaixo continua valendo com esse recorte.

**Começar pelo caminho B, com a isca do "Raio-X da IA" e um setor só.**
- **Por quê:** o livro inteiro diz que o resultado está no fora-do-site e na execução, e que o mercado de ferramentas está lotado justamente em "medir". Serviço com software próprio gera caixa logo, mostra o que vale automatizar e, depois, as ferramentas internas viram o SaaS (caminho A ou C) com dados que ninguém tem.
- **Setor sugerido para o piloto:** **negócios locais de saúde (clínicas, dentistas, estética, fisioterapia)** e/ou **redes com várias unidades**. Dor fácil de mostrar ("pergunta ao ChatGPT qual o melhor dentista do teu bairro"), trabalho repetível (NAP, reviews, página por unidade, schema, página de cada profissional, prêmios), milhares de clientes possíveis no Brasil e em Portugal. Cuidado com as regras de publicidade do CFM/CFO.
- **Os dados que a gente juntar viram ativo:** "quais fontes cada IA cita em cada setor e cidade" publicado como pesquisa original (que é exatamente o que o livro diz que faz uma marca virar citação: Statista, HubSpot). A nossa própria startup vira prova do método.
- **Promessa honesta:** medir com rigor, executar o que funciona, acompanhar a deriva. Nunca "te coloco em 1º no ChatGPT".

## Próximos passos sugeridos
1. **Pesquisa de mercado atual** (o livro pode estar desatualizado): concorrentes, preços e quem já vende AEO no Brasil e em Portugal → `03 Negocio`.
2. Escolher **setor e país** do piloto.
3. Montar o **Raio-X da IA** (MVP) → `04 Produto`.
4. Rodar o Raio-X em 20-30 negócios do setor escolhido, mostrar o resultado e ver quantos querem o pacote de 90 dias.
