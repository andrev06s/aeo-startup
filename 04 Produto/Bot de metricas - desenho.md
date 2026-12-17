# Bot de métricas: desenho

> Escrito em 15/12/2026. Primeiro teste do robô em 16/12/2026: ChatGPT funciona sem login, Gemini é instável e o Google bloqueia. **O que vale para construir está em [Raio-X - plano](Raio-X%20-%20plano.md).**
> Origem de cada parte: **[livro]** · **[vídeo]** Murmur · **[artigo]** · **[Ahrefs]** · **[pesquisa]** web, 15/12/2026 · **[Claude]** sugestão nossa. Legenda completa no arquivo `00` da pasta 05.

## Os dois usos do mesmo motor
| | **Raio-X** (primeiro a construir) | **Acompanhamento** (depois) |
|---|---|---|
| Para quem | Quem ainda não é cliente | Quem já é cliente |
| Quando roda | Uma vez, na hora | Toda semana |
| Serve para | Mostrar o problema e vender | Provar o resultado |
| Blocos | 1 e 2 | 1 a 4 |

---

## O Raio-X: a caixa onde se joga os sites [ideia do André, 15/12/2026, inspirada na Murmur]

### Como a Murmur faz
- A pessoa põe **só o endereço do site**. A Murmur lê o site, escreve as perguntas do mercado e pergunta às IAs, em menos de 2 minutos. O resultado sai na tela e o relatório completo vai por e-mail [pesquisa, murmur.marketing/diagnostico, 15/12/2026].
- São umas 40 perguntas, e mostra a visibilidade e a fatia contra os concorrentes [vídeo].
- A página não fala em escolher um concorrente para comparar, nem em nota do site [pesquisa].

### Como seria o nosso
**O que se digita:** o site do cliente, o site de 1 a 3 concorrentes e a cidade ou bairro.

1. **Lê os sites** e descobre o nome, os serviços e a região de cada um.
2. **Dá a nota técnica** de cada site (bloco 1).
3. **Escreve umas 40 perguntas** que um cliente faria, **sem citar o nome de ninguém**. Uma pessoa confere a lista antes de rodar.
4. **Pergunta às IAs limpas:** sem login, uma conversa nova para cada pergunta, sem memória. Se a IA já conhece quem pergunta, a resposta vem puxada para essa pessoa [livro].
5. **Lê as respostas** e marca quem apareceu, quem foi recomendado e de quais sites veio a informação.
6. **Monta a tela de comparação.**

**As perguntas são as mesmas para todos.** Uma rodada só já mede o cliente e os concorrentes, então comparar quase não custa mais.

### A tela de resultado (exemplo inventado)
| | Seu site | Concorrente |
|---|---|---|
| **Nota geral** | **31** de 100 | **68** de 100 |
| Aparece nas respostas | 8% | 46% |
| É recomendado | 3% | 30% |
| Site pronto para a IA | 2,3 de 5 | 4,0 de 5 |

Embaixo:
- as perguntas em que só o concorrente apareceu, **com a resposta da IA na íntegra**. É a parte que mais convence;
- quem mais a IA indica, mesmo sem ter sido digitado. O concorrente real na IA quase nunca é quem o dono pensa [livro];
- os sites de onde a IA tirou as respostas;
- os 3 primeiros consertos.

### A nota de 0 a 100 [livro, cap. 5, adaptada por Claude]
É o índice do livro (AVI) com uma troca: a "consistência" só dá para medir com meses de dados, então no Raio-X entra o site, com os mesmos 15%.

| Parte | Peso |
|---|---|
| Em quantas respostas aparece | 25 |
| Como a IA fala: recomenda, só lista, fala mal, com ou sem link | 25 |
| Em quantas das 4 IAs aparece | 20 |
| Fatia contra os concorrentes | 15 |
| Site pronto para a IA | 15 |

A posição na lista fica fora da nota, porque muda quase toda vez [artigo, SparkToro]. **Os pesos precisam ser conferidos com 20 a 30 empresas reais** antes de mostrar para cliente.

### Cuidados
- **Uma rodada só não decide nada.** O livro pede 3 rodadas em dias diferentes para confiar no número. O Raio-X abre a conversa; o diagnóstico pago repete as 3 rodadas [livro].
- **É uma foto, não um filme.** Com 40 perguntas em 4 IAs, o erro é de ±5 a ±8 pontos no total, e de ±9 a ±15 em cada IA [Claude]. Diferença pequena entre os dois é empate.
- **Nunca prometer a nota.** Ela mostra onde a empresa está hoje.
- **Comparação com nome de concorrente é para mostrar ao cliente, em particular.** Não usar em anúncio: saúde e direito têm regras próprias de publicidade.

### Custo e tempo
- **~R$ 4 a 5 por Raio-X** na coleta (40 perguntas × 4 IAs, na fila rápida), mais a leitura pela segunda IA [Claude, com os preços da pesquisa].
- **Tempo:** alguns minutos, porque cada resposta pode levar de 1 a 2 minutos e elas rodam juntas.

### Dois passos
1. **Uso interno:** a gente digita os sites e leva o resultado para a conversa com o cliente.
2. **Aberto no nosso site:** o dono digita sozinho e deixa o WhatsApp para receber o relatório completo. Só depois de o passo 1 estar confiável.

---

## Para que serve o acompanhamento
Medir, sozinho e toda semana, se o trabalho no cliente está dando resultado. Responde 4 perguntas, nesta ordem:

| # | Pergunta | Número principal | Precisa de quê |
|---|---|---|---|
| 1 | O site está **pronto** para a IA ler? | Nota técnica de 1 a 5 | Só o endereço do site |
| 2 | A IA **cita** a empresa? | **% de aparição**, por IA | Lista de perguntas aprovada |
| 3 | A IA **usa** o site? | Visitas dos robôs e cliques vindos da IA do Google | Acesso ao Cloudflare e ao Search Console |
| 4 | Isso **vira cliente**? | Quantos responderam "vim pela IA" | GA4 e o "como nos conheceu?" |

O número do relatório é o 2. O 1 explica por que ele está baixo; o 3 e o 4 provam que ele vale dinheiro.

---

## Bloco 1: o site está pronto? [livro, cap. 3; Diagnóstico 3]
O bot recebe o endereço e confere sozinho:
- o robots.txt bloqueia GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Bingbot ou Googlebot?
- o texto está no código da página, sem precisar de JavaScript?
- o servidor responde em menos de 200 ms? (acima de 500 ms é alerta)
- tem schema com nome, endereço, telefone e `sameAs`?
- tem sitemap, citado no robots.txt e com datas coerentes?
- nome, endereço, telefone e os **atributos** (sábado, convênio, estacionamento) estão escritos em texto?

**Nota:** cada um dos 6 itens do Diagnóstico 3 vale 5, 3 ou 1, e a nota é a média. Abaixo de 3, corrigir antes de investir em conteúdo.

**Conferir na mão:** se os dados batem com o Perfil da Empresa no Google e com a Doctoralia, e se há bloqueio no Cloudflare que só aparece no painel [Claude].

**Não prometer demais:** o técnico é uns 15% do resultado [livro].

---

## Bloco 2: a IA cita a empresa? (o coração do bot)

### O fluxo
1. **Cadastro:** nome da empresa e as formas de escrever, site, concorrentes, perguntas aprovadas (Diagnóstico 1), com as de controle marcadas.
2. **Coleta:** toda semana, no mesmo dia e horário. O autor do livro usa terça e quinta de manhã [livro].
3. **Arquivo:** guarda a **resposta inteira** e os links, nunca só o resultado [livro].
4. **Leitor:** uma segunda IA, barata, lê cada resposta e preenche: apareceu? foi recomendada? como fala dela? tem link? quais concorrentes? quais sites foram fonte?
5. **Contas** e painel.

### Como coletar: a parte que estava "a definir"
O vídeo avisa que a API engana [vídeo]. A pesquisa confirmou com número:
- **Estudo acadêmico (out/2026, ainda sem revisão):** a API da OpenAI acertou só **~22% das páginas** que o ChatGPT de verdade citou [pesquisa].
- **Surfer (ago/2026, mil perguntas):** as marcas citadas pela API e pelo app coincidem só em **21 a 32%**. A Surfer vende medição pelo app, então tem interesse no resultado [pesquisa].

Ou seja: **a decisão de medir pelo app estava certa.** Para fazer isso em escala sem montar celulares:

| IA | Como coletar | Preço por resposta [pesquisa] |
|---|---|---|
| ChatGPT | Serviço que coleta a resposta da tela do ChatGPT (DataForSEO) | US$ 0,0012 a 0,004 |
| Resumo de IA do Google | O mesmo serviço, na busca do Google com o resumo carregado | ~US$ 0,0012 a 0,004 |
| Gemini | O mesmo serviço | US$ 0,0012 a 0,004 |
| Perplexity | API oficial (Sonar) | US$ 0,005 a 0,012 |

**App ou API, o que cada fonte diz:**
- **Livro:** não fala de API para medir. Manda medir na tela: navegador limpo, sem login, memória desligada, VPN para fixar o país, conta só para isso, pelo menos 3 vezes em dias diferentes. E **fazer uma semana na mão antes de pagar qualquer ferramenta** [livro, caps. 2 e 5].
- **Murmur:** app de verdade, celular com IP da cidade, conversa nova; "a API engana" [vídeo].
- **SparkToro:** a diferença parece pequena, mas a questão está em aberto [artigo].
- **Pesquisa de 15/12/2026:** a diferença é grande (os dois estudos acima).

O serviço de coleta usa uma API **dele**, mas o que ele devolve é a resposta da tela, não a da API da IA. **A exceção é a Perplexity**, que nesta tabela está pela API oficial e cai no problema que o vídeo aponta. Na primeira versão, deixar a Perplexity de fora ou medir na mão.

**E se o robô for nosso, no navegador?** É possível. É o que a Murmur diz fazer, e o Mateus sugere ferramenta barata ou gratuita no próprio computador para quem está começando [vídeo].

| Caminho | Como é | A favor | Contra |
|---|---|---|---|
| **A. Assistente no nosso computador** | O programa abre uma janela limpa por pergunta, digita, espera e salva a resposta. Uma pessoa fica por perto | Sem custo de coleta; a internet da cidade já é a certa; sem login | Para quando aparece "não sou um robô"; serve para dezenas de perguntas, não milhares |
| **B. Programa gratuito pronto: OneGlanse** (licença MIT) | Faz as perguntas nos sites de verdade do ChatGPT, Gemini, Perplexity, Claude e Google. Roda no Windows | Já existe; compara concorrentes e mostra as fontes | Usa **contas nossas, com login**, que podem ser bloqueadas; não tem nota do site; projeto pequeno |
| **C. Serviço de coleta** (DataForSEO) | Outra empresa mantém os robôs | Aguenta volume; ninguém cuida de bloqueio | Custa por resposta; só escolhe o país |

Outros dados [pesquisa, 15/12/2026]:
- O **ChatGPT no site** responde com busca sem login desde fev/2025; no **aplicativo** de celular é preciso entrar na conta. Para IA limpa, o navegador é melhor que o app.
- A **Perplexity passou a exigir login**, segundo a documentação do Elmo (outro programa gratuito). Mais um motivo para medir na mão.
- **IP de celular no Brasil:** cerca de US$ 2 a 7,50 por GB, com escolha de cidade em alguns fornecedores. Só faz falta para cliente de outra cidade.
- Os termos da OpenAI proíbem extrair respostas por programa. Risco já avisado e aceito. O robô **não resolve nem dribla** a verificação de "não sou um robô": ele para e chama uma pessoa.

**Ordem sugerida [Claude]:** A para o teste e os primeiros clientes; C quando houver volume, conferido contra o A.

**O que falta confirmar antes de adotar o serviço de coleta:**
- **Cidade:** no ChatGPT, a documentação mostra o Brasil como país, sem cidade. Para "dentista em Moema" serve, porque o bairro está na pergunta. Para "perto de mim", não serve: continua na mão.
- **Português** no ChatGPT e se a coleta é **sem login:** a página não diz.
- **Dependência:** o serviço coleta por conta própria, não é parceiro oficial. Pode parar ou mudar de preço.
- **Entrada:** teste com US$ 1 de crédito grátis (dá umas centenas de respostas). Depois, recarga mínima de US$ 50.

**Trava de segurança [Claude]:** todo mês, repetir de 10 a 20 perguntas na mão, no celular, e comparar. Se não bater, aquele número não vai para o relatório.

### As contas
- **% de aparição:** em quantas respostas a empresa aparece. É o número principal [vídeo; artigo, SparkToro].
- **% de recomendação:** em quantas a IA recomenda, não só lista [vídeo].
- **Fatia contra os concorrentes:** recomendações da empresa ÷ todas as recomendações, só nas perguntas em que a IA recomendou alguém [vídeo].
- **Sites fonte:** quais sites a IA mais usa no nicho. Vira a lista de trabalho fora do site [Claude].
- **Status de cada pergunta, por IA:** com link, só o nome, falada mal, ausente [livro].
- **Posição:** só detalhe. A ordem muda quase toda vez [artigo, SparkToro].

**Sempre separado por IA.** Uma queda no ChatGPT somada a uma alta no Gemini parece "estável" e esconde o problema [livro].

### Sorte ou resultado? [livro]
- **Repetir:** de 41 a 45% das páginas citadas pelo ChatGPT apareceram em só 1 de 20 rodadas da mesma pergunta [pesquisa, mesmo estudo acadêmico]. Uma resposta sozinha não diz nada.
- **Perguntas de controle (5 a 10):** se as normais subiram e as de controle não, o mérito é nosso. Se tudo subiu junto, foi a IA que mudou.
- **Margem:** com 120 respostas por IA no mês, o erro é de ±5 a ±9 pontos. Mudança menor que isso não é notícia [Claude].
- **Prazo:** mudança grande aparece em 4 a 6 semanas; pequena, em 8 a 12.
- **Diário de mudanças das IAs:** anotar quando sai modelo novo.

---

## Bloco 3: a IA usa o site?
- **Google:** desde **09/12/2026** a API do Search Console entrega cliques, impressões e CTR vindos da IA do Google, por página, país, aparelho e data, com dados desde 18/05/2026. Não mostra as perguntas nem a posição, e junta resumo de IA e Modo IA num número só [pesquisa].
- **Robôs no site:** o Cloudflare deixa puxar por programa quais robôs vieram, em quais páginas e se deu erro. Guarda cerca de 31 dias, então o bot salva toda semana. O limite de cada consulta no plano grátis não está claro: conferir [pesquisa].
- **O robô que mais importa é o ChatGPT-User:** ele entra quando alguém está perguntando naquela hora [livro]. Como qualquer um pode fingir ser ele, o número é aproximado [livro + pesquisa].
- **Perfil no ChatGPT (Business Hub):** menções e cliques, se funcionar no Brasil. Anotar na mão por enquanto.

## Bloco 4: vira cliente?
- **GA4** com o canal de IA. O número sai sempre menor que o real: o livro estima que só 40 a 60% das visitas do ChatGPT são registradas.
- **"Como nos conheceu?"** com a opção "ChatGPT ou outra IA", no WhatsApp e na recepção. É a prova mais forte para o dono: na Ahrefs, a IA deu 0,5% das visitas e 12,1% dos cadastros [Ahrefs].
- Mostrar primeiro só o que foi medido. Estimativa vem depois e com o nome de estimativa [livro].

---

## Quanto custa por cliente, por mês [Claude, conta com os preços da pesquisa]
Só a coleta. A leitura pela segunda IA é à parte e depende do modelo escolhido. Dólar a ~R$ 5,50.

| Versão | Conta | Respostas | Custo da coleta |
|---|---|---|---|
| **Enxuta** | 30 perguntas × 4 IAs × 4 semanas | 480 | ~R$ 6 a 16 |
| **Rigorosa** | 50 perguntas × 3 versões × 4 IAs × 4 semanas | 2.400 | ~R$ 28 a 80 |

## O que o cliente vê
Uma tela, no formato do painel do livro:
1. "Você aparece em X% das respostas", por IA, com a linha dos meses.
2. "No seu lugar aparecem estes", com a % de cada concorrente.
3. "A IA tira as respostas destes sites."
4. "Este mês fizemos isto, e o próximo passo é este."

O relatório vai **uma vez por mês**. O número da semana é só para a equipe [livro].

## Ordem para construir [Claude]
1. **Raio-X, parte do site:** a caixa, a nota técnica e a comparação entre os sites. Só precisa dos endereços, sem custo e sem cadastro.
2. **Teste na mão** [livro]: um cliente e um concorrente, 10 perguntas em 3 IAs, repetidas em 3 dias. Cerca de 1 hora por dia. Ensina a ler o resultado e vira a régua para conferir o serviço de coleta.
3. **Raio-X, parte das IAs:** perguntas, coleta, leitor e nota geral. Precisa da conta no serviço de coleta e de uma chave de IA para o leitor. Antes de confiar, comparar com o celular.
4. **Acompanhamento semanal** dos clientes, com o mesmo motor.
5. **Search Console, Cloudflare e GA4** (blocos 3 e 4).
6. **Painel e relatório mensal.**

## Decisões em aberto
- [x] Começar pelo robô próprio no navegador, só com o ChatGPT (16/12/2026).
- [ ] Usar o serviço de coleta para Google e Gemini, ou fazer na mão.
- [ ] Conferir os pesos da nota de 0 a 100 com empresas reais.
- [ ] Versão enxuta ou rigorosa em cada plano do serviço.
- [ ] Onde guardar os dados. Um banco só para todos os clientes, com acesso fechado. **Nunca neste repositório, que é público.**

## Fontes da pesquisa
- Diagnóstico da Murmur: [murmur.marketing/diagnostico](https://murmur.marketing/diagnostico)
- Coleta: [DataForSEO, ChatGPT](https://dataforseo.com/chatgpt-scraper-api) · [preços](https://dataforseo.com/pricing/ai-optimization/llm-scraper) · [busca do Google](https://dataforseo.com/pricing/serp/google-organic-serp-api)
- Programas gratuitos: [OneGlanse](https://github.com/oneglanse/oneglanse) · [Elmo](https://github.com/elmohq/elmo) e [provedores](https://www.elmohq.com/docs/user-guide/providers)
- ChatGPT sem login: [TechCrunch](https://techcrunch.com/2025/02/06/you-can-now-use-chatgpt-web-search-without-logging-in) · IP móvel: [DataImpulse](https://dataimpulse.com/proxies-by-location/mobile-proxy/br/), [Proxyway](https://proxyway.com/proxy-locations/brazil-proxy)
- API x app: [Search Engine Journal](https://www.searchenginejournal.com/openais-api-only-partly-matched-chatgpts-citations-paper-finds/593304/) · [Surfer](https://surfer.ai/blog/llm-scraped-ai-answers-vs-api-results)
- Search Console: [SERoundtable](https://seroundtable.com/google-sc-ai-api-access-42726.html) · [PPC Land](https://ppc.land/google-puts-its-ai-search-clicks-on-tap-back-to-may-18/)
- Robôs: [Cloudflare](https://developers.cloudflare.com/ai-crawl-control/reference/graphql-api)
- Material: `02 Estudo/03`, `05`, `09` e `11`; `05 Entrega do servico/Diagnostico 2` e `3`.
