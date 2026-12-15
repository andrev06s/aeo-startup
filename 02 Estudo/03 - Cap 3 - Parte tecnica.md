# Capítulo 3: Parte técnica ("o encanamento")

## O caso que abre o capítulo
Uma empresa SaaS fazia tudo certo: SEO no auge, pesquisa original, centenas de menções por semana em sites do setor. E **nada** no ChatGPT e na Perplexity.
O motivo: o site era um app **React que só monta o conteúdo no navegador** (renderização no cliente). Para humanos e para o Google (que roda JavaScript), lindo. Para os robôs das IAs, que quase não rodam JavaScript, o HTML era uma **caixa vazia** (`<div id="root"></div>` + script).
Outros casos comuns: escritório de advocacia bloqueando todo robô menos o Googlebot (robots.txt copiado de modelo velho); e-commerce com schema desconectado do conteúdo; site de saúde com sitemap 8 meses desatualizado.
**"Não eram problemas de conteúdo, eram problemas de encanamento."**

**Ordem das coisas:** primeiro, garantir que os robôs **conseguem entrar**. Sem isso, o resto é teoria.

---

## Os robôs das IAs
**3 tipos:**
- **Treino:** rastreiam o tempo todo para treinar o modelo.
- **Índice:** montam o índice de busca da IA.
- **Usuário:** disparados **na hora** em que alguém pergunta. **São os que geram citação ao vivo** (e tráfego).

Cloudflare: robôs de LLM (sem Google) = ~4,2% das requisições HTML; Googlebot sozinho = ~4,5%. E os de LLM crescem rápido.

| Empresa | Treino | Índice | Usuário (ao vivo) |
|---|---|---|---|
| OpenAI | GPTBot | OAI-SearchBot | ChatGPT-User |
| Anthropic | ClaudeBot, anthropic-ai | Claude-SearchBot | Claude-User |
| Google | Googlebot, GoogleOther | Googlebot | busca do Google |
| Perplexity | (não treina) | PerplexityBot | Perplexity-User |
| Microsoft Copilot | Bingbot | Bingbot | Bing |
| Grok | não identificado | não identificado | busca web |

- **Google-Extended** não é robô: é uma linha no robots.txt para dizer se o conteúdo pode treinar o Gemini sem afetar a busca normal.
- A OpenAI usa muito o **índice do Bing** para achar URLs antes de buscar.
- **Perplexity-User ignora o robots.txt de propósito** (é pedido do usuário, como um navegador). Outros estão indo pelo mesmo caminho. **robots.txt não é registro que fecha tudo.**
- Outros: CCBot (Common Crawl, usado em muitos treinos), Meta-ExternalAgent, **Bytespider (ByteDance, costuma ignorar robots.txt)**, Amazonbot, Applebot-Extended.

### Diferenças para o Googlebot
- O Google tem Search Console, relatórios, 20 anos de padrão. As IAs **não dão quase nenhum retorno**: identidades menos padronizadas, rastreio em **rajadas**, respeito ao robots.txt varia, e tu nem sabe se o conteúdo foi lido ou usado.
- **Tendência:** cada IA está montando o **próprio índice** (OAI-SearchBot, PerplexityBot, Anthropic). Ser rastreável por **várias famílias de robôs** virou obrigatório.

### O que os robôs das IAs NÃO conseguem ler
1. **Conteúdo que depende de JavaScript** (o maior culpado). Solução: renderizar no servidor (SSR) ou gerar estático.
2. **Texto dentro de imagem.** Gráfico ou infográfico importante tem que ter a informação também em texto.
3. **Apps interativos** (calculadoras, configuradores, formulários): o que só aparece depois de clicar não existe.
4. **CAPTCHA e antibot agressivo** bloqueiam as IAs junto com os robôs maus.
5. **Conteúdo personalizado** por sessão ou local: o robô só vê a versão padrão.
6. **Atrás de login ou paywall.**
- **Teste caseiro:** desligar o JavaScript e sair da conta. O que sobrar é o que a IA vê. Também dá para usar o navegador **Atlas** do ChatGPT para navegar no site.

### Conferir se o robô é de verdade
Qualquer um finge ser o GPTBot. Faz **DNS reverso** do IP do log e confirma com DNS direto:
- OpenAI resolve para **oai.azure.com**; Anthropic para **anthropic.com**; Perplexity para **perplexity.ai**. Outra coisa = impostor.

### Monitorar os robôs (pelos logs do servidor)
**O Google Analytics não mostra robô** (filtra). Tem que ser log do servidor. 4 métricas:
1. **Volume e frequência:** pico de GPTBot = rodada de treino; fluxo constante de **ChatGPT-User = teu conteúdo está sendo usado em respostas ao vivo**.
2. **Páginas rastreadas:** onde eles gastam tempo (guias bons ou lixo/arquivo velho/admin).
3. **Códigos de resposta:** saudável = quase tudo 200.
4. **Horário:** quando batem, para planejar capacidade.
- Rodar 1×/semana; olhar quantas URLs únicas cada robô visita.
- O livro tem um script Python que faz esse relatório (repositório do livro). O autor diz que metade dos profissionais que ele conhece **montou o próprio painel em 1 hora com o Claude**. "A ferramenta importa menos que o hábito."

---

## Quem deixar entrar
| Estratégia | Libera | Bloqueia | Para quem | Custo |
|---|---|---|---|---|
| Aberto total | Todos | Nada | Quem quer alcance máximo | Treinam com teu conteúdo de graça |
| **Citação primeiro** | Robôs **ao vivo** (usuário) | Robôs **só de treino** | **Marcas focadas em AEO** | Pode diminuir a influência na memória de modelos futuros |
| Seletivo | Escolhidos a dedo | Resto | Conteúdo premium, licença | Manutenção constante |
| Fechado total | Nada | Todos | Paywall | **Visibilidade zero** nas IAs |

- **Citação primeiro** é o ponto de partida recomendado para a maioria. Mas o autor alerta: bloquear treino pode fazer a próxima versão do ChatGPT **saber menos de ti**. É decisão estratégica, não ajuste técnico.
- **Paradoxo do fechado total:** protege o conteúdo, mas tu **some** das IAs. Só faz sentido claro para paywall/notícia com acordo de licença.

## Orçamento de rastreio na era da IA
- Robôs de treino são **muito mais agressivos**: o autor viu sites médios com **15-20 mil requisições/dia do GPTBot** contra ~800 do Googlebot.
- **O problema escondido:** os robôs **ao vivo** (ChatGPT-User, Perplexity-User) têm poucos segundos porque tem alguém esperando. Se o servidor está lento porque o GPTBot está martelando, **o robô ao vivo desiste e cita o concorrente mais rápido**. Tu perde a citação por **velocidade**, não por qualidade.
- **Soluções:**
  - **Limite de taxa** (rate limiting, ex. no Nginx): pista rápida para robôs ao vivo, fila para os de treino.
  - `Crawl-delay: 10` no robots.txt para quem respeita (Bytespider não respeita: precisa limitar no servidor).
  - **Bloquear caminho inútil:** filtros, IDs de sessão, busca interna, versão de impressão, tags.
  - **Alerta de velocidade:** tempo até o primeiro byte acima de **500 ms** = alerta. Meta: **abaixo de 200 ms**.

---

## Dados estruturados (schema)
- É como **etiquetar as caixas da mudança**: a IA entende mais rápido quem tu é e o que a página é.
- **Polêmica importante:** o experimento de **Mark Williams-Cook** criou um schema inventado ("DUCKYEA") com uma informação que não existia em mais lugar nenhum, e as IAs **leram e responderam com base nele**. Teoria atual: o schema vira **texto comum** dentro do contexto da IA, sem tratamento especial. Ou seja, serve como **resumo limpo e legível por máquina**. **Clareza e precisão importam mais que validade perfeita.**
- Ainda ajuda: desambiguar entidades, sinalizar atualização e alimentar o Knowledge Graph (principalmente o do Google).

**Os schemas que mais importam:**
| Schema | Por quê | Prioridade |
|---|---|---|
| **Organization** | Identidade da empresa no Knowledge Graph. Está em **25% das páginas citadas pelo ChatGPT e 34% das citadas pelo AI Mode** | Todo site |
| **Article / NewsArticle** | Autor + datas. 20% ChatGPT / 26% AI Mode | Quem publica conteúdo |
| **Person** | Autor e credenciais | Conteúdo de especialista |
| BreadcrumbList | Hierarquia do site | Sites grandes |
| FAQPage, HowTo, Product | Onde fizer sentido | Depois da base |
(A tabela completa com 11 tipos está no repositório do livro.)

**Detalhes que fazem diferença:**
- **`sameAs`** no Organization é o campo mais importante: liga a marca ao LinkedIn, Wikipedia, Wikidata, Crunchbase, redes. Faz a IA saber que tu é **aquela** entidade.
- **Links de ida e volta:** se o schema aponta para a Wikipedia, a Wikipedia tem que apontar para o site. Se o autor aponta para o LinkedIn, o LinkedIn aponta de volta.
- **Caso real:** uma marca tinha "(como se escreve o nome)" na bio dos autores. O ChatGPT, em metade das menções, achou que **o nome da marca era a frase inteira**. Aparecia em destaque, mas com um nome que ninguém conseguia clicar. **Cuidado com como o nome aparece no texto e no schema.**
- Article: os campos-chave são **author, datePublished, dateModified**.
- **Vazamento do Claude Code:** a API de busca devolvia por fonte só **URL, título, conteúdo e idade do conteúdo**. Prova de que **"quão recente é"** é campo de primeira classe.
- **3 padrões de JSON-LD:**
  1. **@graph conectado** (artigo escrito por pessoa que trabalha na organização, tudo ligado num bloco só). "Se for fazer só um, faça esse." Quase toda auditoria do autor acha blocos soltos.
  2. **FAQ dentro dos artigos**, não só numa página de FAQ.
  3. **HowTo** em conteúdo de passo a passo: cada passo vira um pedaço buscável.
- **Validar sempre:** Rich Results Test do Google, validator.schema.org, extensões (Detailed SEO Extension, Schema Builder). Bom também para espiar o concorrente.

**O que o schema NÃO faz:**
- Não garante citação.
- Mais tipos não é melhor (manda sinal confuso).
- **Não há prova de que mexe direto na pontuação de busca do RAG.** O valor é indireto.
- Não precisa de versão por IA (schema.org é universal).
- **Não salva conteúdo ruim.** Conteúdo ótimo sem schema geralmente vai bem.

---

## Arquitetura do site
- **URLs com hierarquia** (`/seo/tecnico/rastreio`) em vez de `/post-12847`. 2-3 níveis. URLs estáveis (mudou, 301).
- **Links internos = autoridade no tema.** A IA pergunta algo como "esse site cobre espresso, moedores, química da água, extração e as relações entre eles, escrito por quem entende?". Não é repetir palavra-chave.
  - **Hub e raios:** página pilar ("Guia completo de espresso em casa") ligada a páginas específicas (moedores, temperatura, grãos, manutenção), e de volta.
  - Texto do link descritivo, não "clique aqui".
  - Páginas fortes linkando as novas ajudam a indexar mais rápido.
- **Canibalização quase não existe na IA:** ela busca o trecho **mais específico**. Página de "tipos de mó do moedor" ganha perguntas sobre mó; a página geral ganha as gerais. **Pode cobrir vários níveis de especificidade sem medo.**
- **Paginação ruim:** artigo dividido em 3 páginas vira 3 documentos e pedaços sem contexto ("como explicado acima"). Melhor: **uma URL só**. Se precisar paginar, página "Ver tudo" com canonical apontando para ela.
- **Rolagem infinita:** o robô só vê o que carrega primeiro. Precisa de versão paginada alternativa.
- **Canonical:** junta duplicados (http/https, www, barra no fim, parâmetros, conteúdo republicado em outro site). **Tem que estar no `<head>` do HTML cru**, não injetado por JavaScript depois.

## Velocidade e renderização
**4 soluções para o problema do JavaScript (da melhor para a pior):**
1. **SSR** (renderizar no servidor: Next.js, Nuxt, Angular Universal). Padrão-ouro. Tudo que tu quer citado (FAQ, passo a passo, tabelas de comparação, schema) tem que estar no HTML do servidor.
2. **SSG** (gerar HTML estático no build). Ótimo para blog, docs, páginas de marketing.
3. **Pré-renderização** (Prerender.io, Rendertron): fotos do HTML para robôs.
4. **Renderização dinâmica:** HTML do servidor para robôs, app para humanos (incluir os robôs de IA na lista; conteúdo igual para não virar "cloaking").
- **Markdown para agentes:** proposta da Cloudflare de servir uma versão em markdown para IAs. Testes A/B até agora **mistos**. Experimento barato, não obrigação.

**Teste em 10 segundos:**
```
curl -s -A "GPTBot/1.0" https://site.com/pagina
```
Se aparece o texto, títulos, FAQ e JSON-LD: ok. Se aparece div vazia: problema de renderização.
- Meta de velocidade: **TTFB abaixo de 200 ms**, CDN, compressão. Robô ao vivo espera poucos segundos.

---

## Indexação e descoberta
- **Sitemap XML:** o campo mais importante é o **lastmod**. Só atualizar quando a mudança for real (ex.: mais de 100 palavras). Separar sitemaps por tipo. **Citar o sitemap no robots.txt** (falta muito). Limite: 50 mil URLs / 50 MB.
- **IndexNow:** avisa os buscadores na hora que algo mudou. **O Bing usa, e o índice do Bing alimenta o ChatGPT Search.** É um **canal direto do CMS para o ChatGPT**. WordPress tem plugin. (O Google não usa IndexNow.)
- **Atualidade:** quando duas fontes dizem a mesma coisa, a IA prefere a **mais recente**. Um guia de 2026 do concorrente derruba o teu de 2019, mesmo o teu estando certo. **Atualizar com dados e exemplos novos devolve a citação.**
- **Fan-out e tamanho:** conteúdo raso só cobre a pergunta principal e perde as sub-buscas. Conteúdo mais completo (sem enrolação), cobrindo ângulos, entidades e perguntas seguintes, aparece em **muito mais** consultas sintéticas.
- **Sinais explícitos:** `dateModified` no schema (o mais importante), cabeçalhos HTTP `Last-Modified` e `ETag`, e frases como "em janeiro de 2026". **Erro grave:** CMS que coloca "atualizado ontem" em todas as páginas quando muda o template. Ensina o robô a **não confiar nas tuas datas**.
- **Sinais implícitos:** o robô aprende se a página muda com frequência e volta mais vezes.
- **Rotina de atualização:** publicar → IndexNow + lastmod → data "Atualizado em" visível igual ao schema → cabeçalhos HTTP → revisar mensal ou trimestral. **Tudo coerente**: schema dizendo ontem e cabeçalho dizendo 6 meses = perde.
- **Ciclo mensal de 4 semanas:** semana 1 monitorar (robôs e citações) → 2 otimizar o que já existe → 3 criar conteúdo novo (pilar e raios) → 4 comparar a fatia de citações com os concorrentes.
- **RSS/Atom** voltou a ter valor: algumas IAs descobrem conteúdo novo por feed, mais rápido que sitemap. Conteúdo completo no feed, 20-30 itens, link do feed no `<head>`, feeds por tema.

## Protocolos novos para IA
- **robots.txt** decide quem entra → **llms.txt** é a "carta de apresentação" do site para a IA (markdown, 1-5 KB, resumo e links para as páginas principais) → **llms-full.txt** é a versão completa (10 KB a vários MB, conteúdo inteiro, FAQ, catálogo).
- llms.txt não é padrão oficial ainda, mas está crescendo. **Recomendação: criar agora**, esforço baixo.
- **TDM Reservation** (`<meta name="tdm-reservation" content="1">`): sinal **jurídico** (Europa) de que tu não autoriza mineração para treino. Não bloqueia nada de verdade, cria registro.
- Termos de licença para IA no schema (`conditionsOfAccess`, `license`): ex. "leitura livre, treino de IA exige licença, busca ao vivo com atribuição permitida".
- Todas as IAs hoje são **opt-out** (tu tem que pedir para sair). A Europa (AI Act) está puxando para mais controle e talvez opt-in.

---

## O lembrete do autor
**Tudo neste capítulo é dentro do site, e isso é só ~15%.** A AirOps diz que ~85% da presença nas respostas vem de fora (reviews, imprensa, comunidades, Medium, Substack, dados de treino). O técnico **te dá o direito de ser buscado**. O que te faz ser citado em escala é **o que falam de ti fora**.

## Checklist técnico (o mais importante)
| Área | Ação nº 1 |
|---|---|
| Rastreio | Decidir e documentar a estratégia de acesso (citação primeiro, aberto, seletivo, fechado) |
| Schema | @graph com Organization + Article + Person |
| Arquitetura | Auditar e corrigir a renderização em JavaScript |
| Indexação | Sitemaps com lastmod correto |
| Protocolos | Criar o llms.txt |

---

## O que eu tiro para a nossa startup (cap. 3)

1. **Auditoria técnica automática = porta de entrada perfeita (isca grátis).** Quase tudo do capítulo dá para checar por robô, só com a URL do cliente:
   - o robots.txt bloqueia GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot?
   - o HTML cru (como o GPTBot vê) tem o conteúdo ou é div vazia?
   - TTFB abaixo de 200 ms?
   - tem Organization com sameAs? Article com author e dateModified? @graph conectado?
   - sitemap citado no robots.txt, lastmod coerente?
   - tem llms.txt? feed RSS?
   - canonical no head do HTML cru?
   - datas: schema, cabeçalho HTTP e "atualizado em" batem?
   Isso vira uma **nota de 0 a 100 em 30 segundos**, que é ótima para captar cliente ("veja como as IAs enxergam teu site").
2. **Monitor de robôs de IA pelos logs do servidor:** o Google Analytics não mostra nada disso, e as IAs não têm "Search Console". Um painel que lê o log (ou se integra à Cloudflare/Vercel) e mostra GPTBot, ChatGPT-User, ClaudeBot etc., com verificação de DNS, é um buraco real de mercado. **O número de visitas do ChatGPT-User é o mais próximo de "a IA está usando teu conteúdo agora"** que existe.
3. **Plugin/integração de IndexNow + llms.txt + schema:** produto simples para WordPress, Shopify, Webflow. Barato de fazer.
4. **Cuidado com a promessa:** o próprio livro diz que o técnico é só a base (~15%). Vender só auditoria técnica é vender a parte pequena. O produto precisa chegar no off-site (cap. 6).
5. **Público com dor técnica clara:** sites em React/SPA, lojas com renderização no cliente, empresas com Cloudflare bloqueando bots de IA sem saber.
