# Entrega do serviço de GEO: para que serve esta pasta

Aqui ficam os **roteiros de trabalho do serviço**: o passo a passo do que a gente faz para cada empresa cliente, na ordem, para qualquer pessoa da equipe (ou um agente) conseguir executar sempre do mesmo jeito.

Cada arquivo é um passo e diz: **para que serve, quando fazer, o que precisa do cliente, como conferir, como corrigir e o que entregar.**

## A ordem do serviço

### Mês 1: diagnóstico
| Passo | O que é | Arquivo |
|---|---|---|
| 1 | **Lista de perguntas:** 25 a 50 perguntas que os clientes da empresa fazem às IAs, cada uma de 3 jeitos | [Diagnostico 1 - Lista de perguntas.md](Diagnostico%201%20-%20Lista%20de%20perguntas.md) |
| 2 | **Foto do "antes":** fazer as perguntas nas IAs e anotar se a empresa aparece, quem aparece no lugar e de quais sites a IA tira a resposta. Primeiro caminho: no app de verdade, porque a API pode enganar. Também explica o caminho pela API, com custos | [Diagnostico 2 - Foto do antes.md](Diagnostico%202%20-%20Foto%20do%20antes.md) |
| 3 | **Revisão técnica do site:** conferir se os robôs das IAs conseguem entrar e ler o site | [Diagnostico 3 - Revisao tecnica do site.md](Diagnostico%203%20-%20Revisao%20tecnica%20do%20site.md) |

### Etapa 2: arrumar a parte técnica
Corrigir o que a revisão técnica (passo 3) apontou, item por item: [Etapa 2 - Arrumar a parte tecnica.md](Etapa%202%20-%20Arrumar%20a%20parte%20tecnica.md).

| Item | O que é | Situação |
|---|---|---|
| 1 | Liberar a entrada dos robôs das IAs (robots.txt e Cloudflare) | Escrito |
| 2 | Fazer o texto aparecer sem precisar "carregar" o site | Escrito |
| 3 a 6 | Bing e Google, schema, dados iguais em todo lugar, velocidade | A escrever |

### Depois (todo mês)
- Conteúdo no site: uma página por pergunta importante, resposta logo no começo.
- Fora do site (a maior parte do resultado): avaliações, listas de "melhores", imprensa, comunidades, cadastros iguais em todo lugar.
- Medir de novo com as mesmas perguntas e mandar o relatório mensal.

### Referências (como os concorrentes entregam)
| Arquivo | O que tem |
|---|---|
| [Referencia - Profound x Murmur e as paginas em massa.md](Referencia%20-%20Profound%20x%20Murmur%20e%20as%20paginas%20em%20massa.md) | Passo a passo de como a Profound (software com agente que escreve no site do cliente e pede aprovação) e a Murmur (agência que publica páginas em massa num subdomínio) entregam; os tipos de página para cobrir todos os ângulos de pergunta; como o subdomínio funciona por dentro; riscos; o que isso quer dizer para nós |

## De onde vem cada informação (legenda)
Todos os arquivos desta pasta marcam a origem de cada parte, para a gente saber o que é material estudado e o que é sugestão:

| Marca | Origem |
|---|---|
| **[livro]** | Livro *Answer Engine Optimization* (Rodrigo Stockebrand, O'Reilly, 2026). Anotações em `02 Estudo/01` a `08` |
| **[vídeo]** | Vídeo "Como fazer GEO do jeito certo", com o Mateus da Murmur. Anotações em `02 Estudo/09` |
| **[pesquisa]** | Pesquisa na web feita por nós (sites oficiais, blogs, preços), com a data. Inclui o site da Murmur e o da Profound |
| **[artigo]** | Um dos 7 artigos que o sócio mandou (Pew, SparkToro, guia do Google, OpenAI, AirOps, Mark Williams-Cook, Stackmatix). Anotações em `02 Estudo/10` |
| **[sócio]** | O que o sócio disse nos áudios de 10/12/2026. Anotações em `02 Estudo/10` |
| **[Ahrefs]** | Vídeo "Learn 80% of AEO in 19 Minutes", da Ahrefs (jul/2026). Anotações em `02 Estudo/11` |
| **[Vasco]** | Vídeo "How to do GEO", do Vasco, dono do Arvow (jul/2025). Anotações em `02 Estudo/12` |
| **[especialistas]** | Vídeo da Ahrefs com 5 especialistas de SEO (jan/2026). Anotações em `02 Estudo/13` |
| **[Claude]** | Conhecimento geral do Claude ou sugestão nossa. **Não veio do material estudado**: vale testar na prática |

Quando uma parte junta duas origens, aparecem as duas (ex.: [livro] + [Claude]).
Uma marca no título vale para a seção inteira, a não ser que algum item tenha marca própria.

## Comparação das fontes
No fim de cada arquivo há uma tabela **"Comparação das fontes"**: tema por tema, o que o livro diz, o que o vídeo (e o site da Murmur) diz, o que o Claude acha e o que a pesquisa mostrou, e se batem:

| Símbolo | Quer dizer |
|---|---|
| ✔️ | As fontes batem |
| ➕ | Uma fonte acrescenta algo que a outra não fala |
| ⚠️ | As fontes divergem (a tabela diz qual decisão tomamos e por quê) |
| ❓ | Só uma fonte fala; não está confirmado |

As divergências mais importantes até agora:
- **Onde medir:** o vídeo diz que só o app real (no celular, com IP da cidade) mostra a verdade e que a API engana. **Decisão do André: o primeiro caminho é o app.** A API fica como alternativa, só valendo se bater com o app.
- **Quantas perguntas:** o vídeo defende muito mais volume que o livro; começamos com 25 a 50.
- **Bloquear o treino das IAs:** o livro sugere para a maioria das marcas; para negócio pequeno, liberamos tudo.
- **Meu conhecimento desatualizado:** sobre o Cloudflare e o Wix, a pesquisa corrigiu o que eu tinha dito.
- **Posição no ranking da IA** (acrescentado em 11/12/2026): o livro e o vídeo medem a posição; o SparkToro mostrou que a lista muda quase toda vez. **O número principal passa a ser a % de aparição**; a posição vira detalhe.
- **Páginas em massa:** o vídeo e o sócio defendem volume ("sem limite"); o guia do Google de 2026 chama de spam criar páginas para cada variação de pergunta só para manipular. **O limite é ter informação própria em cada página.**
- **llms.txt:** o livro manda criar; o Google diz que a busca dele não usa. Virou **opcional**.
- **Precisa ranquear no Google?** Para o **resumo de IA do Google**, sim: 76% das citações vêm do top 10 (Ahrefs). Para o **ChatGPT**, bem menos: só 12% das páginas citadas estão no top 10 (livro). As páginas "feitas para a IA" da Murmur servem mais ao ChatGPT e à Perplexity.
- **Reddit:** a Ahrefs (jul/2026) diz que é das fontes mais citadas pelo ChatGPT; a Murmur (dez/2026) diz que sumiu. As fontes mudam rápido, e para negócio local no Brasil o Reddit pesa pouco.
- **Pendência fechada:** o "Search Console do ChatGPT" que o vídeo citava existe. É o **Business Hub** (beta desde 10/11/2026), e entra na medição e na revisão técnica.
