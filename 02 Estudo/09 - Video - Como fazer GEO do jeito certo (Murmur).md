# Vídeo: "Como fazer GEO do jeito certo"

- **Link:** youtube.com/watch?v=i5wvmRNK0Lk · canal **Bruno Faggion** · publicado em 07/12/2026 · 1h01 · ~5,6 mil views (em 09/12/2026)
- **Formato:** papo estilo podcast. O Bruno entrevista o **Mateus** (Instagram @mateusdafly), dono da **Murmur** (murmur.marketing), agência de GEO brasileira. Antes ele tinha a **Flyvet**, agência de marketing veterinário, onde começou a testar GEO. O Bruno é cliente da Murmur ("ele faz para a minha outra empresa") e avisa que não foi pago.
- **GEO = AEO** com outro nome (Generative Engine Optimization). O mercado ainda não decidiu a sigla.
- Estudado pela transcrição automática do YouTube (minutagem entre colchetes).

---

## As ideias principais

### Por que o canal é tão forte
- "O GEO é o novo canal de aquisição do Vale do Silício." Serve para B2C e B2B.
- **"GEO é que nem sexo na adolescência: todo mundo diz que faz, poucos fazem, e quem faz geralmente faz errado."** [0:24]
- **A confiança saiu dos anúncios e foi para a IA:** todo mundo sabe que o 1º link do Google e os 5 primeiros segundos do YouTube são anúncio; a pessoa pula direto para o resumo de IA. "Os CMOs estão desesperados." [7:46]
- **É melhor que boca a boca:** o amigo indica quem ele conhece; a IA pesquisa a internet toda para o teu problema específico, e a pessoa conta para o chat coisas que não conta para o amigo. [6:29]
- O Bruno usou o modo de pesquisa do Claude (20-30 minutos) para achar os 3 melhores especialistas do Brasil numa subespecialidade médica e **marcou e pagou a consulta cara** com base nisso. [5:14] Usa IA para "puxar a capivara" de qualquer marca antes de comprar (Reclame Aqui etc.) e para comparar A x B.

### Resultado que o Mateus diz ter
- **Lead que vem da IA converte o dobro** do lead de tráfego pago (Flyvet). Chega "meio vendido", já passou pelas objeções antes de falar com o comercial. [9:40]
- **Flyvet:** o canal IA foi de **~30% para ~70% do faturamento** do começo do ano até novembro, **com o mesmo esforço**. Hoje, ao perguntar "qual a melhor agência de marketing veterinário", a Flyvet sempre aparece. O share of voice subiu só ~10% (mercado mais disputado); o resto veio do **crescimento do uso do ChatGPT** (ele cita 900 mi de usuários por semana em fevereiro e mais de 1,2 bi no relatório de outubro). [54:47]
- Tem clientes em que **GEO já é o principal canal**, um B2B e um B2C (setor de fotografia). [54:27]
- **Prazo:** resultados mais claros em **~60 dias**; já viu indexar em 20. [59:45]
- **Clientes sem blog passaram na frente de blogs de 15-20 anos** que seguem todas as boas práticas de SEO. [20:31]
- **Experimento "FlyMed":** criaram site e artigos de uma empresa **que não existia** (sem CNPJ, sem cliente, sem Google Meu Negócio) e ela passou a ser recomendada pelas IAs; até hoje chegam leads no WhatsApp. [47:45] Mostra que a barreira de entrada ainda é baixa.

### Como medir (o que ele faz)
- **Atribuição:** pergunta "Como nos conheceu?" no formulário, com ChatGPT, Claude etc. como opções, **em ordem aleatória** (para não enviesar quem clica na primeira). UTM no CRM. [10:02]
- Só **10 a 25%** das pessoas chegam clicando no link da citação. O resto aparece como **busca pela marca no Google, Instagram ou acesso direto**. "Não dá para medir como os outros canais", então é estimativa. Efeito colateral: **o custo do Google Ads na própria marca cai**. [10:33, 13:08]
- **Não existe "volume de busca" de prompt** (ainda). Ele citou um lançamento recente da OpenAI que seria um "Search Console do ChatGPT" (não conferi). Por isso trabalha com **volume**: olhar 500 prompts acerta mais que olhar 100. [19:07]
- **API dá resposta diferente do app real.** O motor da Murmur simula um usuário de verdade: **celular com IP móvel na cidade/país certo**, conversa nova e sem memória. Para cliente do Canadá, IP no Canadá. [28:09]
- **Métricas que ele usa:**
  - **Visibilidade:** em quantos % dos prompts a marca aparece (100 prompts, apareceu em 30 = 30%). Bom "número grande".
  - **Recomendação:** em quantos % ela é recomendada.
  - **Share of voice:** tuas recomendações ÷ todas as recomendações, **só nos prompts que recomendaram alguém** (padrão que HubSpot e outros estão usando).
  - Detalhe: taxa de 1º lugar, posição média.
  - **Tags nos prompts** para cortar por B2B x B2C, região, vertical. Dá API e dados brutos para o cliente. [29:33-32:22]
- Dá para medir o efeito de **ação com influenciador** ou campanha (o Instagram também é lido pelas IAs). [33:13]
- Ferramentas cobram em média **"uns 10 por prompt por mês"** (moeda não ficou clara). "É caro." Para quem é pequeno: ferramenta barata ou open source rodando no próprio computador; sem medir, só dá para ver depois (Analytics, "pergunta no balcão"). [46:16]

### O jeito errado
- **Kits "mágicos" do Twitter/GitHub:** llms.txt, schema.org, sitemap. **Ele testou só isso e não mudou quase nada** nas respostas. Faz porque organiza os dados, mas "a IA não vai colocar tua marca num prompt importante porque tu subiu um llms.txt no WordPress". [15:00-16:47] (Bate com o livro: o técnico é a base, não o resultado.)
- **Agência de SEO "fantasiada" de GEO:** repete palavra-chave, backlink, keyword stuffing. "No GEO não muda nada." As pessoas perguntam ao ChatGPT **em frase**, não em palavra-chave. [19:55]

### O jeito certo (as técnicas que ele contou)
1. **Uma "máquina de GEO" separada do site/blog de SEO.** Se o blog de SEO funciona (mesmo em WordPress/Elementor), deixa lá. Monta as páginas para IA numa stack moderna (Next.js, Astro) em vez de brigar com plugin. **A Murmur publica num subdomínio da marca do cliente.** [21:20-23:34]
2. **Base técnica** (llms.txt, schema, sitemap, liberar robôs): obrigatória, mas é só a fundação. [23:39]
3. **Texto, porque LLM aprende com texto.** "Não tem como influenciar a resposta se tu não produz conteúdo em texto para ela ler." [24:02]
4. **Uma página por pergunta/dor do cliente.** O título é **a pergunta**, não uma palavra-chave. Formato de post de blog (não landing de anúncio) com um **FAQ no final**. Essas páginas **não precisam estar no menu**, mas **precisam estar no sitemap** ("conteúdo feito para a IA", que quase não ranqueia no Google). [24:35-25:31, 43:36]
5. **Páginas de comparação** ("contrato a empresa A ou a B?") defendendo os teus pontos. **Nunca mentir:** a IA confere no site do concorrente e em outras fontes e descarta o que não bate. [25:56]
6. **Páginas de campanha/sazonais:** a resposta muda quando a pessoa coloca "Black Friday" ou "Natal" no prompt. Uma página só da campanha, com os produtos e o comparativo, aumenta a chance de ser indicado. [4:06-5:12] (A Murmur publicou estudos: com "black friday" na pergunta, a IA **dobra os avisos de preço e golpe**.)
7. **Volume:** "volume importa pra caramba". **Tente ter pelo menos o dobro de páginas de perguntas que o teu concorrente.** [41:36]
8. **Capilaridade no negócio local** (exemplo do restaurante vegano): página "por que o restaurante X é o melhor do bairro" com argumentos; uma página por prato ("melhor prato vegano da cidade"); por dia da semana ("melhor vegano para comer na segunda"); "por que o X é melhor que o Y". **"Se tu não fala nada no teu site, a IA não sabe o que falar."** Se chamar de "o melhor" não é problema, **desde que tenha justificativa**. [44:15-45:56]
9. **Fora do site também:** a IA escreve sobre uma empresa a partir de **3 fontes**: o site da empresa, **sites de terceiros** (PR, parceiros, concorrentes falando de ti) e a **memória** dela. "A memória e o PR podem estar desatualizados; **o teu site nunca pode estar**." A Murmur tem uma aba que mapeia **quais portais valem a pena** para PR "voltado para robô". [38:49-40:01]
10. **Redes sociais entrando:** **YouTube cresceu muito como fonte do Google AI Overview nos últimos 60 dias** (estudo deles: YouTube é fonte em **56%** das respostas do AIO na Black Friday). Hipótese: o Google foge do texto gerado por IA ("AI slop") e prefere vídeo, mais humano. O Grok olha o X. [40:06]
11. **Fontes mudam rápido:** no começo do ano o **Reddit** era uma das principais fontes do ChatGPT; hoje é raro. Quem espera relatório de terceiros fica para trás. [50:30]

### Reputação (Reclame Aqui, rebranding)
- Empresa com nota ruim no Reclame Aqui: criar no site uma **página explicando o incidente** (o que houve, entre quais meses) e **outra com as ações tomadas** e o novo posicionamento. A IA não vai esconder a nota baixa, mas passa a acrescentar o contexto. **Se o site não fala nada, a IA entende que a empresa "não liga".** [36:02-38:09]
- **Rebranding:** não dá para tirar do ar centenas de matérias antigas com o posicionamento velho; tem que **produzir conteúdo novo dentro e fora do site**. [38:09]

### Que nicho funciona
- Qualquer compra em que o cliente **pensa antes**, pesa prós e contras. Não achou nicho em que não funcione.
- **Melhor hoje: B2B.** Os decisores de empresa usam IA o dia inteiro, já deram todo o contexto da vida para ela e confiam muito. Ticket alto = retorno mais fácil. Também recebe procura de **imobiliário**. [33:53-35:45]

### 80/20 para quem não tem dinheiro (startup, infoprodutor de R$ 30-40 mil/mês, negócio local)
- Um assistente de IA (Claude ou outro agente) com acesso ao site. "**Pega a transcrição deste vídeo e manda para ele**, já é um bom começo."
- **Listar as ~50 perguntas importantes do cliente → 50 páginas** (pergunta + resposta + FAQ).
- Páginas de comparação sem medo.
- Medir com o que couber no bolso. [43:19-47:25]

### Como escolher uma agência de GEO
- 🚩 Técnicas iguais às de SEO, **sem aumentar o volume de conteúdo**, GEO "simplificado" ("é só llms.txt e schema"), GEO como "diferencialzinho" num pacote de agência.
- ✅ Domina **o que as IAs estão citando hoje** (os links do rodapé da resposta); tem **metodologia para gerar os dados** (não existe SEMrush de GEO); mostra **relatório/painel de outros clientes**.
- Perfil mais de **engenheiro de dados** do que de publicitário (como aconteceu no tráfego pago). [48:55-52:52]

### Futuro e janela
- Vale do Silício acha que vai ser 100% (agentes comprando por nós). O Bruno ri: "no interiorzão de Goiás tu vai deixar um agente comprar a pamonha da tia Luzia?" Mas os dois acham que **pode virar o principal canal de muitas empresas, principalmente B2B**. [53:14]
- **Janela:** "quem começar antes bebe água fresca"; em 6 meses a 1 ano todo mundo vai estar fazendo e vai ficar bem mais difícil. Muito mercado com SEO forte ainda não olhou para isso. [1:00:17]
- **Isca deles:** ferramenta gratuita no site. Põe o domínio e em ~1 minuto roda **~40 perguntas** no ChatGPT, Claude, Google e Perplexity, com share of voice e visibilidade; pede e-mail e telefone para os próximos passos. [57:24]

---

## O site da Murmur (concorrente direto no Brasil)
Visto em 09/12/2026, só a página inicial.
- **"Agência de GEO no Brasil · diagnóstico gratuito em dois minutos":** "lemos o seu site, escrevemos as perguntas do seu mercado e rodamos nos 4 motores" (ChatGPT, Claude, Perplexity, AI Overview).
- **Oferta:** especialista dedicado do começo ao fim; o conteúdo nasce do estudo do setor (não de calendário de pauta); **eles escrevem e publicam num subdomínio da marca** que montam e mantêm, sem mexer no site principal; **o conteúdo fica com o cliente**; **contrato mensal, sem fidelidade, sem limite de perguntas, horas ou conteúdo**. Preço não aparece na página.
- **Ciclo de 4 etapas:** mapeamento (perguntas do setor, feitas "no produto real", resposta guardada) → diagnóstico (onde aparece, onde não, quem ocupa o lugar) → produção e estruturação → monitoramento semanal. Status por pergunta: **recomendado / citado / ausente**.
- **Painel:** mesmas perguntas toda semana para a marca e os concorrentes, curva lado a lado, **análise de fontes** (listas, comparadores, matérias, vídeos, fóruns que decidem as respostas do setor) e as páginas que a IA usou em cada resposta.
- **Cases com número:** Hero Seguros (5× mais respostas sobre seguro viagem), FotoRegistro (1º lugar em 18% das perguntas no ChatGPT), Purple Metrics (2,5× em 3 semanas), **Visio (de 3 para 30 respostas no ChatGPT e de 0 para 61 no AIO, nas mesmas 135 perguntas, de junho para julho/2026)**, **Capim (software para clínicas odontológicas: +100% de leads vindos das IAs)**, Mindo (#1 quando o ChatGPT lista os melhores estúdios de animação; recomendada em 31 de 134 perguntas, contra 16).
- **Conteúdo próprio (fazem GEO de si mesmos):** estudos de Black Friday ("perguntando de novo, a loja em 1º lugar muda em 3 de cada 10 respostas"), **rankings por setor** (sistema para restaurante, academia, clínica médica, condomínio, agência de intercâmbio, cobrança recorrente, remessa internacional...), guias ("o que perguntar antes de contratar uma agência de GEO", "quanto tempo leva para aparecer no ChatGPT"...).
- **Base técnica que anunciam:** fonte verificável em cada afirmação, citação de quem tem autoridade, dado no lugar de adjetivo, a linguagem de quem pergunta ("sistema para controlar estoque" ganha de "solução de gestão integrada"), clareza; schema, llms.txt, robôs liberados, página sem depender de JavaScript, busca conversacional no site, "cartão de apresentação para agentes".
- **Público:** startups e grandes empresas, muito B2B/SaaS. Idiomas: PT-BR e EN.

---

## Onde o vídeo bate com o livro e onde diverge
| Tema | Livro | Vídeo |
|---|---|---|
| Técnico (llms.txt, schema) | Base necessária, mas pequena | Testou: sozinho não muda quase nada ✔️ |
| Atribuição | "Como nos conheceu" com opção IA, funil escuro 3-6× | Mesma coisa + **opções em ordem aleatória**; só 10-25% chegam por clique ✔️ |
| Medir | Sessão limpa, várias rodadas e formas de perguntar | **App real, celular, IP local, sem memória**; API engana ✔️➕ |
| Fora do site | ~85-90% do jogo; PR primeiro | Fala de PR "para robô" e redes, mas a entrega principal é **conteúdo no subdomínio** ⚠️ |
| Comparação | **Honesta**, admitindo fraquezas, ganha mais | "Defenda teus pontos", só não minta ⚠️ |
| Volume x profundidade | Profundidade num tema > amplitude; qualidade > quantidade | **"Volume importa", o dobro de páginas do concorrente** ⚠️ (dá para conciliar: muitas páginas de perguntas **sobre o mesmo tema**) |
| Fontes | Reddit forte na Perplexity, YouTube ~23% no Google | Reddit sumiu do ChatGPT; YouTube em 56% do AIO na Black Friday (deriva) ✔️ |
| Prazo | Busca: dias/semanas; memória: 3-6 meses | ~60 dias para resultado claro, às vezes 20 ✔️ |

**Riscos das técnicas do vídeo (para não copiar sem pensar):**
- **Páginas "fora do menu, só no sitemap" em massa** podem ser vistas pelo Google como *doorway pages* e conteúdo em escala de baixa qualidade, que as regras de spam do Google punem. O livro (cap. 7) também diz que página feita de modelo com só a cidade trocada é rebaixada. Cada página tem que ter informação própria de verdade.
- **"Por que o X é melhor que o Y" com nome de concorrente** no Brasil: cuidado com propaganda comparativa (CONAR) e, em saúde/jurídico, com as regras do CFM/CFO/OAB.
- O **experimento da empresa que não existe** mostra que dá para enganar a IA hoje. Não é algo para oferecer a cliente: é o tipo de coisa que as IAs vão fechar.

---

## O que eu tiro para a nossa startup

1. **O "caminho B" que eu recomendei já existe no Brasil, e bem feito.** A Murmur é agência de GEO + motor próprio de medição + **diagnóstico grátis em 2 minutos** + rankings por setor + estudos + cases com número. Brigar de frente com eles em **B2B/SaaS/startup no Brasil** é difícil. Isso não mata a ideia, mas muda **onde** a gente entra.
2. **Onde a Murmur não está (pelo que mostram):**
   - **Negócio local e pequena empresa** (clínica, dentista, restaurante, academia, imobiliária): eles atendem startups e grandes. O 80/20 do vídeo para o restaurante e o ar-condicionado é exatamente o que ninguém está vendendo produtizado e barato.
   - **Outros países e idiomas:** eles têm PT-BR e EN. **Portugal, Itália, França, Espanha** estão livres, e o André já opera nesses países.
   - **A parte local do fora-do-site:** Google Meu Negócio, reviews, consistência de nome/endereço/telefone, Doctoralia, iFood, TripAdvisor. A Murmur foca em conteúdo no subdomínio.
   - **Autoatendimento / preço de PME:** agência com especialista dedicado e sem limite de escopo é cara por natureza.
3. **Coisas que confirmam e reforçam o plano:**
   - A isca "**veja o que a IA fala da tua empresa**" funciona tão bem que o concorrente principal usa como porta de entrada. Para nós ela tem que ser **local** ("quem a IA recomenda no teu bairro") e/ou **em outro idioma**.
   - **Medir pelo app real, com IP da cidade e conversa nova**, é diferencial técnico (e fica mais importante no negócio local, onde a resposta muda por cidade). Pesa no custo: celular/IP móvel por cidade.
   - **Atribuição** com "Como nos conheceu?" em ordem aleatória: colocar no produto desde o dia 1.
   - **"Máquina de GEO" num subdomínio** em stack moderna é uma forma de entregar sem mexer no site do cliente, o que destrava vendas (o cliente tem medo de mexer no site).
4. **Ideia de produto que sai direto do 80/20 do vídeo:** um gerador de **"capilaridade local"**: a partir dos serviços, produtos/pratos, bairro e diferenciais do negócio, gera as páginas de pergunta (com FAQ), as comparações honestas e as páginas sazonais (Black Friday, Natal, Dia das Mães), publica num subdomínio e mede no ChatGPT/Gemini com IP da cidade. Com o cuidado de cada página ter informação própria (para não virar *doorway page*).
5. **O próprio público do vídeo é um sinal:** um canal de empreendedores pede "o 80/20 para quem fatura 30-40 mil e não tem dinheiro para agência". Esse é o cliente que a Murmur não atende.
6. **Estudar a Murmur como referência:** a página deles é praticamente um manual de como vender GEO no Brasil (prova com número, sem fidelidade, conteúdo fica com o cliente, rankings por setor como ímã de leads). Vale fazer o diagnóstico grátis deles com um domínio nosso para ver a entrega.
