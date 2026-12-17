# Diagnóstico, passo 2: foto do "antes" (o teste das perguntas)

> Origem de cada parte: **[livro]** livro de AEO · **[vídeo]** vídeo da Murmur · **[pesquisa]** pesquisa na web · **[Claude]** conhecimento geral ou sugestão, não veio do material. Legenda completa no arquivo `00`.

## Para que serve
Fazer as perguntas da lista (passo 1) nas IAs **antes de mexer em qualquer coisa** e anotar o que cada resposta trouxe [livro]. Responde três coisas:
1. **Quanto a empresa aparece** nas respostas.
2. **Quem aparece no lugar dela** (os concorrentes que a IA indica).
3. **De quais sites a IA tira a resposta**, que vira o plano de trabalho [Claude].

É o ponto de partida: todo relatório mensal repete o mesmo teste e compara com essa foto.

## Quando fazer
- No **mês 1**, logo depois da lista aprovada [Claude].
- Depois, **o mesmo teste toda semana ou todo mês**, sempre no mesmo dia e horário. O autor do livro roda terça e quinta de manhã: segunda tem efeito de fim de semana e sexta é quando as IAs costumam soltar atualização [livro].

---

## Decisão: medir primeiro pelo app [decisão do André, 10/12/2026]
> **O primeiro caminho é o app de verdade** (ChatGPT, Gemini, Perplexity, resumo de IA do Google), do jeito que o cliente usa.
>
> **Motivo: a API pode enganar.** Ela responde diferente do app [vídeo], então o número que sai dela pode não ser o que as pessoas realmente veem. É por isso que a Murmur mede pelo app [vídeo].
>
> **O caminho da API existe** e está descrito mais abaixo, como **segundo caminho**: é mais barato e fácil de automatizar, mas só vale se, comparando com o app, as respostas baterem.

---

## Caminho 1 (principal): pelo app

### Na mão
**Como** [livro]:
- ChatGPT, Perplexity e resumo de IA do Google, no mínimo (e Gemini, se der).
- **Testar também a Meta AI (Muse) no WhatsApp:** se ela indicar empresas locais, entra na lista. É a IA que está dentro do app que todo brasileiro usa [Claude, a partir dos áudios do sócio, 10/12/2026].
- **Navegador limpo, sem login, uma conversa nova para cada pergunta.** Sem login é o mais neutro: sem histórico, sem memória, sem personalização.
- Se a IA exigir conta: uma conta só para medir, nunca usada para outra coisa [livro], com memória desligada, sem instruções personalizadas e em conversa temporária [Claude].

**Tamanho viável:** 30 perguntas, só a versão A, 3 IAs = 90 perguntas, umas **2 a 3 horas** [Claude].

**Cuidados:**
- O livro recomenda **VPN** para fixar o país [livro].
- O IP de VPN comum é de servidor: às vezes a IA pede verificação ou bloqueia, e ele cai na cidade do servidor, não no bairro [Claude]. **A Murmur usa IP de celular de cada cidade** [vídeo].
- O idioma do navegador e o fuso horário também precisam bater com o país [Claude].

### Quanto trabalho dá [Claude, estimativa]
Cada pergunta leva uns 1,5 a 2 minutos (abrir conversa nova, perguntar, anotar).

| Versão | Perguntas por semana | Horas por semana, por cliente |
|---|---|---|
| **Enxuta:** 30 perguntas, só versão A, 3 IAs | 90 | ~2 a 3 h |
| **Rigorosa** (como o livro manda): 50 perguntas, versões A, B e C, 4 IAs | 600 | ~15 a 20 h |

A enxuta dá para fazer na mão no começo. A rigorosa só com equipe ou com automação.

### Automatizar o app (a definir)
- **A Murmur automatiza pelo app:** celular, IP móvel da cidade certa, conversa nova e sem memória [vídeo]. Não sabemos como eles fazem por dentro.
- **Risco:** automatizar perguntas em massa no app vai contra os termos de uso da OpenAI e do Google. Pode aparecer verificação ("não sou um robô") e dar bloqueio da conta e do IP [Claude]. Risco já avisado; a decisão foi tentar pelo app.
- **Custos a levantar:** aparelhos ou IP móvel por cidade, contas, manutenção quando o app muda de layout [Claude].
- **Proposta de 15/12/2026, a testar:** usar um serviço que coleta a resposta da tela do ChatGPT e do Google, em vez de montar celulares. O desenho completo, com preços e dúvidas, está em [Bot de metricas - desenho.md](../04%20Produto/Bot%20de%20metricas%20-%20desenho.md) [pesquisa + Claude].

---

## Caminho 2 (alternativa): pela API [Claude, salvo onde marcado]

> ⚠️ **A API pode enganar.** A resposta da API não é a mesma do app [vídeo]: o app tem configurações próprias, busca de outro jeito e às vezes usa outro modelo [Claude]. Usar a API sabendo disso e **sempre comparando com o app** (passo 7 abaixo). Se a diferença for grande, os números da API não valem.

**Quando usar:** volume grande que não cabe no app, o Raio-X grátis automático (que precisa sair em minutos), ou quando a comparação mostrar que a API bate com o app.

### A ideia
O robô **não abre navegador**. Um programa manda cada pergunta **direto para o servidor de cada IA, pela API** (a porta oficial que as empresas vendem para programadores). A resposta volta em texto, **junto com os links das fontes**. Depois, **uma segunda IA lê cada resposta e preenche a planilha sozinha**.

**Vantagens:**
- **Cada pergunta já nasce neutra:** pela API não tem conta, histórico nem memória. Toda pergunta começa do zero.
- **Dentro das regras** das empresas e barato.
- **Roda sozinho, agendado**, no mesmo dia e horário.

### O fluxo, passo a passo
1. **Entrada:** a planilha da lista (IDs e versões A, B, C), o nome da empresa e as formas de escrever o nome, o site, os concorrentes.
2. **Envio:** para cada pergunta × versão × IA, o programa manda a pergunta com a **busca na web ligada**, em português, com a **localização** do cliente quando a API aceita (a da OpenAI aceita país e cidade aproximados).
   - ChatGPT → API da OpenAI (ferramenta de busca na web)
   - Gemini → API do Gemini (busca com Google)
   - Perplexity → API Sonar
   - Claude (opcional) → API da Anthropic (busca na web)
3. **Guarda tudo:** data, hora, IA, modelo usado, ID e versão da pergunta, **o texto inteiro da resposta** e os **links das fontes**. O texto inteiro serve para ver como a IA fala da marca ao longo dos meses (o "arquivo de frases" do livro [livro]).
4. **Leitura (a segunda IA, "o leitor"):** um modelo barato lê cada resposta e devolve, num formato fixo (os campos vêm do livro [livro]):
   - a empresa apareceu? (sim/não)
   - em que posição (1ª citada, entre as 3 primeiras, só listada, só no fim)
   - como fala dela (recomenda, positiva, neutra, ou usa para elogiar o concorrente)
   - tem link para o site ou só o nome?
   - quais concorrentes apareceram
   - quais sites foram fonte (o domínio de cada link)
5. **Contas automáticas:**
   - **% de aparição**, separado por IA, nunca só um número misturado [livro]. **É o número principal** (ver "O número principal", abaixo) [artigo, SparkToro];
   - **% de recomendação:** em quantas respostas a IA não só cita, mas **recomenda** a empresa [vídeo];
   - **fatia contra os concorrentes** (share of voice) [livro];
   - **posição média** [livro]: **só como detalhe**, nunca como número principal [artigo, SparkToro];
   - **ranking dos sites que mais servem de fonte** [Claude];
   - **matriz pergunta × IA:** citada com link / só mencionada / falada mal / ausente [livro].
6. **Relatório:** no mês 1, o Raio-X do "antes"; depois, o relatório mensal comparando com ele.
7. **Comparar com o app (todo mês, obrigatório):** rodar 10 a 20 das mesmas perguntas no app de verdade, sem login, e comparar com a API: a empresa apareceu nas duas? Os concorrentes são os mesmos? As fontes são as mesmas? Se não batem, os números da API não valem para aquela IA e ela volta a ser medida pelo app.

### Conferir o leitor no começo
Nas primeiras rodadas, comparar umas **20 respostas lidas pelo robô com a leitura de uma pessoa**. Se o leitor erra (ex.: não reconhece o nome da empresa escrito de outro jeito), ajusta as instruções dele antes de confiar nos números.

### As limitações (falar com o cliente)
- **A API pode enganar:** a resposta não é idêntica à do app [vídeo]. Por isso a comparação mensal com o app é obrigatória.
- **O resumo de IA do Google não tem API oficial.** Existem serviços pagos de dados de busca que entregam isso, mas coletam do Google por conta própria (ver os termos antes de usar). No começo, conferir o resumo do Google na mão [Claude].
- **Perguntas "perto de mim"** dependem da localização: usar a localização na API quando der; senão, conferir na mão [Claude].
- **Mesmo limpa, a resposta varia:** a mesma pergunta no mesmo dia traz respostas e fontes diferentes (o autor perguntou 5 vezes e recebeu 5 conjuntos de fontes). Por isso não se olha uma resposta só: usa as 3 versões, repete e trabalha com **porcentagem** [livro].
- **A medição limpa é uma média.** O cliente real usa a IA logado e com memória, então cada pessoa pode ver algo um pouco diferente [livro].

### Quanto custa (pela API)
Cada pergunta com busca na web sai por **uns 1 a 3 centavos de dólar** [pesquisa, preços oficiais das APIs em dez/2026; conferir de novo antes de fechar orçamento]:
- OpenAI: US$ 10 a cada 1.000 buscas, mais o texto lido;
- Gemini: US$ 14 a cada 1.000, com 5.000 grátis por mês;
- Perplexity: US$ 5 a 12 a cada 1.000.

A leitura pela segunda IA custa bem menos que a pergunta [Claude].

| Versão | Conta | Envios por mês | Custo por cliente (dólar a ~R$ 5,50) |
|---|---|---|---|
| **Enxuta** | 30 perguntas, só versão A, 3 IAs, toda semana | ~360 | **~R$ 20 a 60** |
| **Rigorosa** (como o livro manda) | 50 perguntas, versões A, B e C, 4 IAs, toda semana | ~2.400 | **~R$ 130 a 400** |
| **Raio-X grátis** (para captar cliente) | 40 perguntas, uma vez, 4 IAs | ~160 | **~R$ 10 a 25 por pessoa** |

As contas são nossas [Claude], com os preços da pesquisa [pesquisa]. Como o Raio-X grátis custa dinheiro, pedir **e-mail e WhatsApp antes de mostrar o resultado** [Claude].

---

## O número principal: % de aparição, não posição [artigo, SparkToro; acrescentado em 11/12/2026]
- **A posição muda quase toda vez.** No estudo do SparkToro (cerca de 600 voluntários, 12 perguntas, de 60 a 100 rodadas cada, em ChatGPT, Claude e Google), a chance de a IA dar a mesma lista de empresas duas vezes foi **menor que 1 em 100**. Na mesma ordem, **menor que 1 em 1.000**.
- **A presença é bem mais estável.** Um hospital apareceu em 69 de 71 respostas (97%), mas foi o primeiro citado só em 25.
- **Por isso:**
  - o número principal do relatório é a **% de aparição** (e a % de recomendação), por IA;
  - a posição fica como detalhe;
  - **nunca dizer ao cliente "você está em 2º lugar no ChatGPT".**
- **Negócio local tende a ser mais estável:** categorias com poucas opções (no estudo, concessionárias de uma marca numa cidade) deram respostas mais parecidas entre si que as categorias com milhares de opções [artigo, SparkToro].

**Margem do número** [Claude, conta aproximada]: a % vem de uma amostra, então mostrar com margem.

| Respostas por IA no período | Se aparece em 10% | Se aparece em 50% |
|---|---|---|
| 30 (uma semana da versão enxuta) | ±11 pontos | ±18 pontos |
| 120 (um mês da versão enxuta) | ±5 pontos | ±9 pontos |
| 600 | ±2 pontos | ±4 pontos |

**Na prática:** comparar mês com mês, não semana com semana. Uma mudança menor que a margem pode ser só variação da IA.

---

## Números oficiais das próprias IAs (complemento) [pesquisa, 11/12/2026]
São números que as empresas donas das IAs entregam de graça. **Não substituem o nosso teste de perguntas**: não mostram concorrentes nem as perguntas feitas. Mas são o único dado oficial, então entram no relatório mensal.

**Google: relatório de IA generativa no Search Console**
- **O que mostra:** cliques, impressões e CTR do site **no resumo de IA e no Modo IA**, por página, país, data e aparelho.
- **Limite:** pode não aparecer se o site tiver poucas impressões.
- **Precisa:** o site verificado no Search Console. **Conferir em Configurações → IA generativa da Pesquisa** se está em "incluir", que é o padrão. Se alguém marcar "excluir", o site some do resumo de IA.

**ChatGPT: Business Hub ("Businesses in ChatGPT", beta desde 10/11/2026)**
- **Como entrar:** a empresa reivindica o perfil dela no ChatGPT. Precisa ter site e passar por verificação (telefone, e-mail, DNS ou Shopify, segundo análises de fora).
- **O que mostra:**
  - menções (quando o ChatGPT cita o site ou mostra o resultado do local);
  - cliques para o site;
  - visualizações do perfil;
  - "temas de descoberta".
- **Limites:**
  - os números só aparecem acima de um volume mínimo, então negócio pequeno pode ver tudo em branco;
  - não mostra concorrentes, sentimento nem as perguntas;
  - clique não é visita, então não bate com o GA4.
- **Brasil:** a OpenAI não diz se vale aqui. **Testar reivindicando** o perfil de uma empresa.
- **Não garante aparecer mais:** a própria OpenAI diz isso.
- **Cuidado:** uma análise diz que o perfil é publicado assim que é aprovado e que nem o suporte consegue apagar (fonte única). Reivindicar o perfil que já existe, e não criar um novo às pressas.
- Isso confirma o "Search Console do ChatGPT" que o vídeo citava [vídeo] e o "Business in GPT" que o sócio comentou [sócio].

---

## Três medidas no site e no balcão do cliente [Ahrefs, estudo 11; o livro diz o mesmo, cap. 5]
O teste de perguntas mostra se a IA **cita**. Estas três mostram se isso **vira cliente**:
1. **Visitas vindas das IAs** no Google Analytics, com o canal de IA configurado (ChatGPT, Perplexity, Gemini, Claude, Copilot).
   - **O número sempre sai menor que o real:** nem toda IA passa a origem. No ChatGPT, por exemplo, links no meio do texto em contas pagas não são registrados [Ahrefs].
   - Serve como direção, não como número exato.
2. **Visitas dos robôs de IA ao site:** o painel **AI Crawl Control** do Cloudflare (plano grátis) mostra quais robôs vieram e quais páginas leram. Se o robô de busca do ChatGPT volta sempre na mesma página, ela provavelmente está sendo usada como fonte [Ahrefs + pesquisa].
3. **"Como nos conheceu?" com a opção "ChatGPT / outra IA"**, a mais importante para negócio local [Claude]:
   - **onde perguntar:** no WhatsApp (na primeira mensagem ou na confirmação do horário), na recepção ou no formulário do site;
   - **por que importa:** quem vê a empresa no ChatGPT e depois procura no Google aparece no Analytics como "orgânico". Só perguntando dá para saber;
   - **o caso da Ahrefs:** a IA trouxe **0,5% das visitas** e **12,1% dos cadastros**, uma conversão **23 vezes maior** que a da busca orgânica [Ahrefs];
   - **o livro:** algumas marcas já veem **10 a 15% dos leads** dizendo "IA" [livro].

**Combinar com o cliente desde o primeiro dia** quem anota a resposta (recepção ou atendente do WhatsApp) e onde (uma coluna na agenda ou uma planilha simples). Esse número vai no relatório mensal [Claude].

---

## O que anotar em cada resposta (app ou API) [livro]
| Campo | Exemplo |
|---|---|
| Data e hora | 10/12/2026 09:00 |
| IA e por onde | ChatGPT (app, sem login) |
| ID e versão da pergunta | IMP-03 / B |
| Empresa apareceu? | Sim |
| Posição | Entre as 3 primeiras |
| Como fala dela | Recomenda |
| Link para o site? | Não, só o nome |
| Concorrentes citados | Clínica A, Clínica B |
| Sites fonte | doctoralia.com.br, blogx.com.br/melhores-dentistas-sp |

O livro manda registrar a resposta inteira, todas as marcas, a posição de cada uma, as URLs das fontes e o tom [livro]; o formato da tabela é nosso [Claude].

---

## Como ler o resultado
- **A lista de sites fonte é a parte mais importante:** vira o plano de trabalho. Se a IA tira as respostas da Doctoralia e de um blog de "10 melhores", o serviço é fortalecer o perfil na Doctoralia (mais avaliações) e tentar entrar naquela lista. O que a IA não lê não adianta otimizar [Claude, com base no livro: ~85% do que a IA usa vem de fora do site].
- **Resposta sem nenhum link:** a IA respondeu "de memória", sem pesquisar. Isso não se resolve no site: é presença em vários lugares (avaliações, imprensa, listas) ao longo dos meses [livro].
- **Comparar as IAs entre si** [livro]:
  - a empresa não aparece em 2 ou mais IAs → falta conteúdo de verdade;
  - só uma IA deixa ela de fora → o problema é daquela IA, não do conteúdo.
- **IA que cita a empresa só para elogiar o concorrente** ("enquanto a X faz o básico, a Y…") pode ser **pior do que não aparecer**. Vira prioridade [livro].
- **Perguntas de controle:** depois desta primeira foto, escolher 5 a 10 perguntas cuja resposta veio igual em todas as rodadas. Elas mostram, nos meses seguintes, se uma mudança foi nossa ou da IA [livro + Claude].

## O que entregar ao cliente (Raio-X) [Claude]
Uma página:
1. "Você aparece em **10%** das respostas (ChatGPT 7%, Perplexity 13%, Google 10%)." Sempre em %, nunca em "lugar no ranking" [artigo, SparkToro].
2. "No seu lugar aparecem: Clínica A em 60%, Clínica B em 37%."
3. "As IAs tiram as respostas destes 5 sites: …"
4. **As 3 lacunas** [Ahrefs, estudo 11]:
   - **citação perdida:** "a IA fala seu nome, mas não põe o link do seu site";
   - **concorrente:** "nestas perguntas só o concorrente aparece";
   - **tema:** "nestes assuntos a IA lembra de outra clínica".

   Sai dos campos que já anotamos (link, concorrentes, grupo da pergunta).
5. **Quando a pessoa refina, você some:** "você aparece na pergunta geral, mas some quando a pessoa pede 'que atenda sábado'" [Vasco, estudo 12].
6. "Nosso plano é entrar neles", com os primeiros passos. A lacuna escolhe o plano [Ahrefs]:
   - **lacuna de tema** → conteúdo;
   - **lacuna de concorrente** → listas, avaliações e cadastros;
   - **lacuna de formato** (a IA cita vídeos que a empresa não tem) → YouTube.

Isso vende o serviço sozinho e é a base para mostrar o resultado nos meses seguintes. A Murmur usa um diagnóstico grátis parecido para captar cliente [pesquisa, site da Murmur].

## Comparação das fontes
✔️ batem · ➕ uma fonte acrescenta algo · ⚠️ divergem · ❓ só uma fonte fala (não confirmado)

| Tema | Livro | Vídeo (e site da Murmur) | Claude e pesquisa | Situação |
|---|---|---|---|---|
| Onde medir | Navegador limpo, sem login, VPN do país, contas só para medir | No app de verdade, no celular, com IP móvel da cidade; "a API engana" | A API é barata e dentro das regras, mas responde diferente do app; automatizar o app vai contra os termos de uso. O SparkToro achou pouca diferença entre API e app, mas diz que a questão está em aberto [artigo] | ⚠️ Divergem. **Decisão do André (10/12/2026): primeiro pelo app**, porque a API pode enganar. A API fica como segundo caminho, só se bater com o app. Pendente: como automatizar o app |
| A resposta varia | A mesma pergunta, 5 vezes no mesmo dia, trouxe 5 conjuntos de fontes | Perguntando de novo, o 1º lugar muda em 3 de cada 10 respostas | Concordo | ✔️ Batem |
| Frequência | Quinzenal na maioria; semanal em setor disputado; sempre no mesmo dia e hora | Monitoramento semanal | Pelo app, a versão enxuta dá 2 a 3 h por semana por cliente; pela API sai barato | ✔️ Semanal |
| Métricas | % de aparição por IA, share of voice por menção e por link, nota de qualidade (posição, tom, profundidade, link), matriz por IA | Visibilidade, **% de recomendação**, share of voice só nas perguntas em que a IA recomendou alguém, taxa de 1º lugar, posição média; status recomendado / citado / ausente | Separar "citou" de "recomendou" ajuda o cliente a entender. **SparkToro: a posição "não quer dizer nada"; a % de aparição em muitas rodadas, sim** | ✔️ Compatíveis na %. ⚠️ **A posição (livro e vídeo) vira detalhe** |
| Provar que vira cliente | GA4 com canal de IA + "como nos conheceu?" (10 a 15% dos leads dizem IA) | Lead da IA converte o dobro | Ahrefs (estudo 11): visitas de IA (sempre a menos), visitas dos robôs, "como nos conheceu?"; 0,5% das visitas → 12,1% dos cadastros | ✔️ **Batem forte.** Combinar com o cliente desde o primeiro dia |
| Números oficiais | Não fala | "Search Console do ChatGPT" | Confirmado: Business Hub do ChatGPT (beta, nov/2026) e relatório de IA no Search Console do Google | ✔️ Entram no relatório como complemento |
| Fontes da resposta | Registrar as URLs; ~85% do que a IA usa vem de fora do site | Painel com análise de fontes: listas, comparadores, matérias, vídeos, fóruns | É a parte que vira o plano de trabalho | ✔️ Batem forte |
| As fontes mudam | 40 a 60% das fontes citadas mudam por mês | O Reddit sumiu do ChatGPT; o YouTube aparece em 56% dos resumos do Google na Black Friday | Por isso o serviço é mensal | ✔️ Batem |
| Tempo para ver resultado | 4 a 6 semanas (mudança grande), 8 a 12 (ajuste fino); 6 a 8 no mínimo quando há poucas citações | ~60 dias; às vezes 20 | Prometer "cerca de 2 meses" | ✔️ Batem |
| Custo de medir | Ferramentas de US$ 29 a 1.500 por mês | "Uns 10 por pergunta por mês, é caro" | Pela API, 1 a 3 centavos de dólar por pergunta [pesquisa]; pelo app, o custo é de horas ou da automação (a levantar) | ❓ O custo do caminho pelo app ainda não está definido |
| VPN | Recomenda VPN para fixar o país | Usa IP de celular de cada cidade | IP de VPN comum é de servidor e às vezes é barrado | ⚠️ O vídeo é mais rigoroso. Para negócio local, a cidade importa |
| Diagnóstico grátis | Não fala | ~40 perguntas em 4 IAs, em 1 a 2 minutos, pede e-mail e telefone | Mesma ideia, versão local | ✔️ Confirmado pelo concorrente |

**Resumo:** livro e vídeo concordam em quase tudo: variar, repetir, medir por IA, olhar as fontes, esperar uns 2 meses. A divergência que importa é **onde medir**: o vídeo diz que só o app real mostra a verdade e que a API engana. **Decisão: o primeiro caminho é o app.** A API fica como alternativa, sempre comparada com o app.

## De onde vem
- **[livro]** cap. 5: o que registrar, sessão limpa e VPN, dia e horário fixos, variação das respostas, % por IA, share of voice, matriz por IA, "escada", arquivo de frases. Anotações em `02 Estudo/05 - Cap 5 - Medicao.md`.
- **[vídeo]** API dá resposta diferente do app real; a Murmur mede com celular e IP móvel da cidade. Anotações em `02 Estudo/09`.
- **[pesquisa]** preços das APIs da OpenAI, do Gemini e da Perplexity (dez/2026); diagnóstico grátis da Murmur; Business Hub do ChatGPT e relatório de IA do Search Console (páginas da OpenAI e do Google, lidas em 11/12/2026).
- **[artigo]** SparkToro (jan/2026): as listas mudam quase toda vez; % de aparição sim, posição não. Detalhes em `02 Estudo/10 - Audios do socio e 7 artigos.md`.
- **[sócio]** áudios de 10/12/2026: o "Business in GPT" e o uso do Muse da Meta.
- **[Ahrefs]** as 3 medidas (visitas de IA, robôs, "como nos conheceu?"), as 3 lacunas e o caso dos 23 vezes (estudo 11). **[Vasco]** a conversa que afunila (estudo 12). Anotações em `02 Estudo/11` e `12`.
- **[Claude]** o robô por API e o leitor, termos de uso, horas do caminho pelo app, limitações do resumo do Google e do "perto de mim", contas de custo, formato do Raio-X.
- **Decisão do André (10/12/2026):** medir primeiro pelo app, porque a API pode enganar.
