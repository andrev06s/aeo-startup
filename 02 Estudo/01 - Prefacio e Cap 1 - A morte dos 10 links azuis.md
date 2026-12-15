# Prefácio + Capítulo 1: A morte dos 10 links azuis

**Livro:** *Answer Engine Optimization: A Field Guide for Navigating AI-Driven Search and Discovery*, Rodrigo Stockebrand (O'Reilly, 1ª edição, julho de 2026).
**Autor:** chefe de LLM Search na Stripe. Antes: chefe global de AEO/SEO na Entain, chefe global de SEO na NASA, Amazon Music, Univision, Pfizer, Sapient.
**Material extra do livro (código, exercícios):** github.com/rodrigostockebrand/oreilly-aeo-book
**Revisores técnicos:** Shaun Davidson e Ryan Jones (praticantes de AEO/GEO).

---

## Prefácio: o que importa

- **Definição de AEO do autor:** garantir que o teu conteúdo, especialidade, marca e ofertas apareçam de forma **correta e com destaque** quando uma IA gera a resposta para a pergunta de alguém. É fazer parte da resposta, não ser um link que talvez leve até ela.
- **Diferença para o SEO:** o objetivo é o mesmo (ser visto quando procuram o que tu vende), mas a mecânica muda. O SEO otimizava para um algoritmo que **ordena páginas**. O AEO lida com um sistema que **junta informação, pesa a credibilidade das fontes e escreve uma resposta nova**, que pode nem ter link para ti.
- **Perguntas novas que o SEO não responde:**
  - Como mudar o que a IA "acredita" sobre a tua marca?
  - O que faz uma fonte ser citada (ou usada sem citação)?
  - Como medir sucesso quando não há posição de ranking?
  - O que é "aparecer" numa resposta gerada na hora, que nunca sai igual duas vezes?
- **O livro não é lista de truques.** As IAs são feitas para resistir a manipulação. Black hat não funciona bem.
- **Não há garantia.** As respostas são probabilísticas: a mesma pergunta dá respostas diferentes conforme o contexto, o histórico da conversa, atualizações e acaso. Não existe "posição 1" para defender. Dá para **aumentar as chances**, medir e iterar.
- **"Ninguém é especialista nisso ainda."** Quem diz que já descobriu tudo está mentindo ou vendendo. Os laboratórios atualizam os modelos toda semana sem avisar.
- **Mapa de leitura que o autor sugere:** Cap. 2 = como as IAs funcionam por dentro; Cap. 4 = estratégia prática; Cap. 5 = métricas, atribuição e como justificar o investimento.

> **Para a startup:** o próprio autor diz que o mercado é novo, ninguém domina, e que o cliente vai querer **medição** e **prova de valor**. Isso é espaço para produto.

---

## Capítulo 1: o que aconteceu com a busca

### A história em 4 tempos
1. **1993:** START, do MIT, já tentava dar respostas diretas em vez de links.
2. **1996-97: Ask Jeeves**, um "motor de respostas" com editores humanos. 1,5 milhão de perguntas/dia no 1º ano, 7 milhões em 1999. As pessoas **sempre quiseram a resposta**, não a lista. Mas era caro (humanos) e errava muito.
3. **1998: Google** com PageRank. Por 20+ anos a tela ficou igual: 10 links azuis. O mundo disse: "já que não dá para ter boa resposta, quero links melhores".
4. **30/11/2022: ChatGPT.** 1 milhão de usuários em 5 dias, 100 milhões em menos de 60 dias. O motivo, segundo o autor: **tirou o atrito**. Finalmente entregou o que o Ask Jeeves prometeu.

### A resposta do Google
- Maio/2024: **AI Overviews** (resumo de IA no topo da busca) + Gemini.
- Maio/2025: **AI Mode** liberado para o público (modo conversa, tipo ChatGPT, dentro do Google).
- Google I/O 2025, Liz Reid: "o Google quer fazer a pesquisa por ti". O AI Mode usa Gmail, histórico e agenda, e dispara centenas de buscas que tu nem digitou.
- **Previsão do autor:** em algum momento o Google vai trocar o padrão. Os 10 links viram "modo clássico" e o AI Mode vira o normal. A partir daí ignorar AEO deixa de ser opção. **A janela para chegar antes é agora.**

### A busca não está morrendo, está crescendo
- As pessoas pesquisam **mais**, com perguntas **mais longas e específicas** ("melhor tênis de corrida para pé chato, asfalto, até 150 dólares").
- A jornada encolheu: o que era 10 buscas e 30 minutos vira 1 pergunta e 30 segundos.

### Nome: AEO, GEO, LLM search, AI SEO...
- O autor escolhe **AEO** porque fala do que o usuário recebe (uma **resposta**), não da tecnologia. Funciona para Google, ChatGPT, Perplexity, todos.
- "GEO" (generative engine optimization) é estreito demais: foca no mecanismo.

### Por que AEO não é só SEO (parágrafo central do capítulo)
| SEO | AEO |
|---|---|
| A página sai igual entrou: indexa, ranqueia, aparece | O conteúdo é **picado (chunked), vira vetor (embedded), é reordenado (reranked) e resumido** por modelos invisíveis |
| Determinístico, previsível, mensurável | **Probabilístico**, muda a cada resposta |
| A página inteira compete | Compete o **trecho (passagem)**; o teu melhor parágrafo pode perder para o do concorrente numa comparação par a par feita por outro LLM |
| Uma busca = uma consulta | A pergunta vira várias **sub-buscas sintéticas** ("query fan-out"): 2-3 no ChatGPT, dezenas no AI Mode do Google |
| Todos veem o mesmo resultado | Duas pessoas com a mesma pergunta veem respostas diferentes (memória e perfil do usuário) |

- O conteúdo pode **influenciar a resposta sem ser citado**: entrou nos dados de treino e virou "conhecimento de memória" do modelo (conhecimento paramétrico). Já na busca em tempo real (grounding), só influencia se for citado.
- Coisas que o SEO não ensina e o AEO exige: escrever no nível do **trecho**, otimizar para o **fan-out**, medir **similaridade semântica** com trechos de concorrentes, **simular o ranking par a par** do LLM.

### O "grande redirecionamento de tráfego" (2 frentes)
**1. Interno (dentro do Google): AI Overviews**
- CTR do 1º orgânico cai **~65%** quando aparece AI Overview.
- Só **8%** clicam nos links normais com resumo de IA, contra 15% sem.
- Notícias: buscas sem clique foram de 56% para ~69% desde maio/2024.
- Casos: um site de estilo de vida caiu de 5,1% para 0,6% de CTR **mantendo a 1ª página**. Ranking e tráfego estão **descolando**.
- Digital Content Next: queda média de -10% no tráfego vindo do Google (sites não-notícia até -14%).

**Grandes que mais sofreram:**
- **HubSpot:** perdeu 70-80% do tráfego orgânico.
- **Wikipedia:** -1,5 bilhão de visitas/mês (5,8 bi em jan/2022 para 4,3 bi em mar/2025).
- **CNN** -27 a -38%, **Forbes** -50%, **Business Insider** -40 a -48%.
- **Daily Mail:** CTR no desktop de 25,23% para 2,79% (-89%).
- **Chegg:** -49% e processou o Google.

**Setores com mais AI Overviews (crescimento):** entretenimento +528%, restaurantes +387%, viagem +381%, saúde e educação com 3 dígitos. Ponto comum: **intenção informativa** ("como limpar frigideira de ferro", "melhor mês para ir a Portugal").
Semrush, % de buscas com AI Overview por setor: ciência 25,96%, computadores/eletrônicos e pessoas/sociedade ~17,9%.

**2. Externo (fora do Google): ChatGPT, Perplexity, Claude...**
- Menor em volume, mas **mais perigoso**: é mudança de hábito. A pessoa sai do ecossistema onde o SEO funciona.
- Semrush projeta: tráfego de LLMs **passa o da busca tradicional por volta de 2028**. O total fica estável: a demanda não some, **muda de porta**.

### O outro lado: oportunidade
- 37% dos usuários começam pela IA em vez do Google (Eight Oh Two, só 500 pessoas, direcional).
- Exemplo do autor: o advogado que perdeu 80% do tráfego, mesmo em 4º no Google para "melhor advogado de acidentes Dallas", pode virar **a resposta recomendada** pela IA. Dá para subir **mais rápido** do que no SEO.

### Os números do mercado (jan/2026)
- **ChatGPT:** 900+ milhões de usuários/semana. Era 300 mi em dez/2024, 400 mi em fev/2025, 800 mi em set/2025. 5,8 bi visitas/mês, 2+ bi perguntas/dia. 5º site mais visitado do mundo (passou Amazon, Reddit, X).
- Só **21,3%** das perguntas no ChatGPT são "tipo busca" (Harvard/OpenAI) = ~530 mi/dia.
- OpenAI: US$ 10 bi de receita recorrente anual em meados de 2025; 10+ mi assinantes Plus.
- **Perplexity:** 780 mi buscas/mês (era 230 mi um ano antes), 45+ mi usuários/mês, avaliada em US$ 18 bi. Sessão de 6-7 min contra menos de 1 min no Google. Cresceu 370% em 2025.
- **Gemini:** +30% de usuários entre ago e nov/2025 (ChatGPT +6% no mesmo período). Vantagem: vem dentro do Android. Cresceu 170% no ano.
- **Claude** e **Copilot** completam os grandes.

### ChatGPT x Google: calma
- First Page Sage: ChatGPT ~17% das buscas digitais, Google 77%+.
- Mas o Google faz ~14 bi buscas/dia, **~210× o ChatGPT** em buscas equivalentes. SparkToro estima o ChatGPT em ~0,5% do mercado de busca.
- Google cresceu 21,64% em buscas em 2024. Mas a fatia global caiu abaixo de 90% pela 1ª vez desde 2015; nos EUA foi de 93,37% (fev/2023) para ~85,67% (out/2025).
- **"Paradoxo do ChatGPT":** 93,7% das buscas no ChatGPT são **informativas**, só 0,1% **transacionais**. A pessoa **pesquisa no ChatGPT e compra no Google**.
- 70% dos prompts no ChatGPT nem são "busca" (criar, programar, escrever). O ChatGPT está **criando** comportamento novo, não só roubando.
- OpenAI/Harvard: 49% das mensagens são "perguntar" (usar como conselheiro), 40% "fazer" (escrever, planejar, programar), resto "expressar".

### Onde o Google está perdendo de verdade: os jovens
- 18-24 anos: **66% usam ChatGPT** para se informar contra 69% Google.
- 53% da Gen Z vai a TikTok, Reddit ou YouTube antes do Google.
- 28% da Gen Z começa no ChatGPT.
- **76,3%** dos menores de 29 confiam **mais** na resposta da IA do que no Google.
- Sam Altman: "os mais velhos usam como substituto do Google; os de 20-30 como conselheiro de vida; os universitários como sistema operacional".
- 70% da Gen Z usa IA toda semana (boomers 20%). 45%+ dos usuários do ChatGPT têm menos de 25 anos.

### O que vai para a IA e o que fica no Google
- **IA:** explicações, programação, escrita, **pesquisa e comparação de produtos**, como fazer, problemas de várias etapas.
- **Google:** tempo real, busca local, buscas visuais, compra, conferir várias fontes.
- Setores com mais tráfego vindo do ChatGPT: software, tecnologia, educação. Em nov/2024 o ChatGPT mandava tráfego para ~30 mil domínios.

### Atribuição: o problema que ninguém resolveu
- Tráfego do ChatGPT normalmente é **menos de 5%** do orgânico (Grow & Convert). Mas **subestima** a influência: a pessoa descobre a marca na IA e depois entra direto ou busca o nome no Google. O crédito vai para "direto" ou "busca de marca".
- Pior ainda no offline: pergunta "qual a melhor escova de dentes?", recebe a recomendação e compra na farmácia. **Zero rastro.**
- O tráfego do ChatGPT **converte melhor**: chega com a pergunta meio respondida (Siege Media: engajamento 1,73% maior).
- **Programadores:** o Claude Code já decide qual plataforma entra num projeto novo. A plataforma que a IA recomenda ganha o cliente.
- **Comércio por agentes:** a IA que vai lá e **compra** por ti. Ninguém sabe ainda como rastrear isso.

### Conclusão prática do capítulo
- **Não é SEO ou AEO, são os dois.** O Google ainda manda a maior parte do tráfego com intenção de compra.
- Quem tem público **abaixo de 35 anos**, conteúdo **informativo** ou atua em **tecnologia/educação** já está competindo dentro da IA.
- **A IA prefere "largo" a "fundo" (off-site):** para aparecer no topo de uma pergunta, tu precisa estar em **muitas fontes citadas**, não só no teu site. Exemplo da **Vercel**: aparece nas respostas por causa de Reddit, Medium, YouTube e tutoriais de terceiros que repetem a mesma mensagem ("é fácil de usar"), não pela documentação dela. Vale igual para cadeado de bicicleta e tênis de corrida. **"Tu precisa fazer PR (assessoria de imprensa)."**
- O conteúdo que funciona no SEO (autoridade, bem estruturado, completo, confiável) também é o que a IA mais cita.

---

## O que eu tiro para a nossa startup (cap. 1)

1. **A dor é real e tem número:** empresas que viviam de tráfego do Google estão vendo o tráfego cair **mesmo mantendo o ranking**. Isso dói no bolso do dono e da liderança ("a liderança questiona tudo", diz o prefácio).
2. **Três problemas do cliente que dá para vender solução:**
   - **"O que a IA fala de mim?"** (representação: aparece? está certo? recomenda o concorrente?)
   - **"Como apareço mais?"** (otimizar o site no nível do trecho + presença fora do site)
   - **"Como provo que vale o dinheiro?"** (medir, sem ranking e com atribuição quebrada)
3. **Off-site pesa muito:** Reddit, YouTube, Medium, reviews, imprensa. Um serviço que só mexe no site do cliente deixa metade do jogo de fora.
4. **Público mais exposto:** marcas com público jovem, conteúdo informativo, tecnologia, educação, SaaS, ferramentas para programadores, e-commerce que depende de "melhor X para Y".
5. **Urgência para vender:** quando o Google virar o AI Mode para padrão, todo mundo corre atrás. Chegar antes é o argumento.
