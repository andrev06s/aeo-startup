# Capítulo 7: AEO por setor

## A ideia do capítulo
- Os clientes entendem os frameworks, mas na hora de fazer o plano **tudo vira genérico** (a clínica escreve como folheto de vendas, o escritório de advocacia como site de notícias, o SaaS trata tudo como comparação).
- Os frameworks são universais (o funil de 5 portões vale para ortodontista e para banco grande), mas **a aplicação muda muito por setor**.
- **"Assimetria de risco da citação":** errar a melhor trilha perto de Denver = chato. Errar a dose de metformina = perigoso. Quanto maior o risco, mais a IA desconfia antes de citar.
  - **YMYL** (saúde, jurídico, finanças, parte do e-commerce): barra de confiança alta, precisa de autoridade, fontes e credenciais.
  - **Não-YMYL** (maior parte do B2B, mídia, serviços locais, varejo): página bem estruturada, específica e com dados ganha citação **mais rápido**.
- **4 coisas que mudam por setor:** tipo de pergunta mais comum · **relógio de atualidade** (taxa de juros muda toda semana, diretriz médica a cada 1-2 anos, notícia em horas) · **tipo de entidade** a otimizar (médico, advogado, produto, agência, local) · **quem já domina as citações** (às vezes poucos gigantes, às vezes território livre).
- Formato de cada setor: por que é diferente → perguntas de maior valor → 3-5 ações → erros comuns → checklist.

---

## Saúde e medicina ("o ambiente mais implacável")
- Hospitais e clínicas com **conteúdo clínico excelente e quase zero citação**, enquanto WebMD e Healthline dominam. O problema não era qualidade: era **estrutura, fontes e entidade**.
- Um cardiologista identificado escrevendo sobre fibrilação ganha mais confiança da IA do que o mesmo texto anônimo, **mesmo que o anônimo esteja mais bem estruturado**.
- **Prêmios = "crack para LLM"** (palavras do autor), principalmente para **dentistas e clínicas familiares pequenas**. Página "clínica premiada" com lista atual e datada; quando os prêmios aparecem em fontes de fora (jornal local, diretórios, câmara de comércio), viram a corroboração externa que a IA adora. Existem muito mais prêmios para se inscrever do que as clínicas imaginam.
- **Ponte de vocabulário:** o paciente pergunta "o que fazer quando meu coração está batendo muito rápido"; o médico escreve "taquicardia supraventricular paroxística". Linguagem do paciente **no começo das passagens**, precisão clínica no resto.
- **Perguntas de maior valor:** "melhor ortopedista perto de mim para prótese de joelho" · sintomas e diagnóstico · "o plano cobre [tratamento]?" · diferença entre remédio A e B · "o que esperar depois de [procedimento]" · "quanto tempo leva a recuperação?" (dar uma **faixa honesta e específica**, não "depende").
- **Ações:**
  1. **Página de cada médico/profissional** com formação, títulos de especialista, especialidades, afiliações, anos de experiência + schema `MedicalBusiness` e `Physician`. **Provavelmente a ação de maior retorno.**
  2. Páginas de condição/tratamento/procedimento com subseções (o que é, quem tem, diagnóstico, tratamento, recuperação, quando procurar médico), cada uma abrindo com a resposta.
  3. **Citar estudos pelo nome:** "estudos mostram" é invisível; "meta-análise de 2024 no JAMA Internal Medicine encontrou X em Y% dos pacientes em Z meses" ganha citação (portão 3).
  4. **Biblioteca de FAQ por pergunta do paciente** (tiradas da ficha de entrada, portal, recepção): páginas de **400-700 palavras, uma pergunta só**. São as "mulas de carga" da citação em saúde.
  5. Página de prêmios atualizada, ligada das bios, com fonte externa de cada prêmio.
  6. **"Revisado por Dr. Fulano em [data]"** visível e atual (rever a cada **12-18 meses**).
- **Erros:** escrever para médicos e não para pacientes · conteúdo anônimo · conteúdo velho sem data. **Caso real:** artigo de 2022 sobre diretrizes de hipertensão sumiu das respostas em 2024 porque as diretrizes mudaram; **2 horas de atualização + data nova recuperaram a maioria das citações em 6 semanas.**
- Schema: `MedicalBusiness`, `Physician`, `MedicalCondition`, `FAQPage`. Onde falha mais: **portão 3 (seleção)**, falta autoridade.

## Serviços jurídicos
- **Jurisdição é questão de estar certo:** a mesma resposta pode estar certa num estado e errada no outro. "Como pedir divórcio" sem dizer o estado é quase inútil para a IA.
- Escritórios grandes com conteúdo bonito perdiam para **escritórios pequenos com conteúdo por estado, por tribunal local e por procedimento local**.
- **Duas entidades:** o escritório ("melhores escritórios de defesa criminal em Phoenix") e **cada advogado** ("melhor advogado criminal em Phoenix"). Precisa das duas.
- **Perguntas de maior valor:** "é legal [fazer X] em [estado]?" · diferença entre conceitos (crime x contravenção, LLC x S-Corp) · "quanto tempo leva [processo] em [cidade]?" · **"preciso de advogado para [situação]?"** (te coloca na lista antes de o cliente ligar para alguém) · "no que [advogado] é especialista?" · valor médio de acordo por tipo de caso e estado (arriscado, mas muito valioso com contexto e ressalvas).
- **Ações:**
  1. **Conteúdo por jurisdição em escala:** página por área × estado × cidade (Austin ≠ Texas ≠ Dallas), com leis, tribunais e prazos locais. **Não é conteúdo duplicado**, porque a lei realmente muda.
  2. **Página de cada advogado** como "semente de Knowledge Graph": inscrições na Ordem (estado e ano), áreas, histórico geral de casos, resultados (com ressalvas), formação, publicações, links para o perfil na Ordem e para Avvo, Martindale-Hubbell, Super Lawyers.
  3. Reescrever em **pergunta do cliente**, não em conceito jurídico ("posso adiar o imposto ao vender meu imóvel alugado?" > "o que é 1031 exchange?").
  4. **Ressalva no começo ou no fim da seção**, nunca misturada com a resposta (resposta cheia de ressalva fica impossível de extrair).
  5. Resultados de casos específicos: "acordo de US$ 1,2 mi em acidente de moto com veículo comercial no condado de Maricopa" > "resultados de sucesso em danos pessoais".
- **Erros:** conteúdo sem jurisdição · **nome do advogado diferente em cada diretório** ("James R. Thompson" / "Jim Thompson" / "J. Thompson, Esq.") · tratar conteúdo como exigência de compliance: **"depende dos fatos do seu caso" não é resposta citável**. Dar a regra geral, quando ela vale e quando não, e quando procurar um advogado.
- Schema: `LegalService`, `Person` com `jobTitle`, `LocalBusiness`. Onde falha mais: **portão 1 (descoberta)**, sem jurisdição não bate com as sub-buscas.

## E-commerce e varejo
- A guerra é **ganhar as perguntas de comparação** ("melhor X para Y"). A IA lista **3 a 6 produtos**, e quem está na lista recebe **ordens de grandeza mais tráfego**.
- **Entrar na lista não depende tanto de o produto ser bom**, e sim de a informação estar **estruturada, com fonte e posicionada**. "Produto médio com conteúdo estruturado excelente ganha de produto superior com informação mal organizada. Vi isso acontecer várias vezes."
- **Reviews** permitem que a IA diga coisas específicas ("elogiado por quem tem fascite plantar pela biqueira larga e pelo apoio no meio do pé"). Só funciona se essa informação existir de forma acessível.
- **A maioria das citações nem vem do site da marca:** vem de reviews de terceiros, listas de afiliados, matérias e fóruns. Boa parte do trabalho é **fazer terceiros falarem do produto do jeito certo**: programa de afiliados, PR, programa de criadores, envio de amostras, relacionamento com reviewers.
- **Perguntas de maior valor:** "melhor [categoria] para [uso específico]" (a mais valiosa) · "[marca] vale a pena?" · produto A x B · diferença entre variações (firmeza de colchão, sensor de câmera, moagem de café) · **"funciona com [outra coisa]?"** (compatibilidade, pouco atendida) · "quanto tempo dura?" / "quando trocar?".
- **Ações:**
  1. **Páginas de comparação por caso de uso**, feitas por ti: "Dyson V12 x Shark IZ462H para pelo de pet em piso de madeira" > "Dyson V12 x Shark IZ462H". Recomendação clara por uso. Citar concorrente pelo nome no **teu** conteúdo é bom. **O que evitar:** pagar por listas em massa ("Top 50 aspiradores de 2026") em fazendas de conteúdo: **as IAs estão rebaixando essas listas** e podem até prejudicar a reputação da entidade.
  2. **Schema Product rico**: materiais, dimensões, peso, compatibilidade, certificações, especificações. **Compras feitas por agentes já estão chegando:** "ache todas as estantes de madeira maciça da Target com até 33 polegadas, das mais bem avaliadas para as piores". Sem material, altura e reviews estruturados, tu é invisível mesmo tendo o produto certo.
  3. **Páginas de "dono da categoria"** ("melhores colchões para quem dorme de lado"): o documento de referência que a IA ia querer citar.
  4. **Programa deliberado de terceiros:** afiliados, amostras para quem já ranqueia nas perguntas-chave, relacionamento com reviewers e agregadores, especificações fáceis de copiar.
  5. **Reviews dentro da página do produto**, renderizadas no servidor: nota agregada (com schema) + depoimentos por caso de uso + resumo de pontos fortes e limitações.
  6. **Conteúdo pós-compra** (montar, limpar, quanto dura, solução de problemas): citação durante toda a vida do produto.
- **Erros:** **descrição de produto como texto de marketing** ("feito para o atleta que exige performance" não responde "serve para maratona?"): **troque adjetivo por dado** · reviews escondidos atrás de paginação ou JavaScript · fugir de citar concorrente por medo do jurídico (terceiros vão comparar de qualquer jeito).
- Schema: `Product`, `ItemList`, `Review`, `BreadcrumbList`. Onde falha mais: **portão 2 (recuperação)**, descrição de produto gera passagem semanticamente fraca.

## Serviços financeiros e fintech
- **Pressão dupla:** confiança de YMYL + **atualidade extrema** (taxas, tarifas e regras mudam). Página de poupança certa em janeiro pode estar errada em junho. O autor viu conteúdo perder as citações **quase da noite para o dia** depois de mudança de taxa.
- **Sinal regulatório:** "o banco X tem garantia do FDIC?" (no Brasil seria FGC, Banco Central, CVM) é tratado como **teste passa/não passa de confiança**. Só **adicionar uma seção clara de compliance e status regulatório** nas páginas de produto já melhorou a citação dos clientes dele.
- **Confusão de entidade:** muita "conta de alta rentabilidade" e "carteira de crescimento" com o mesmo nome. Cada página precisa deixar claro instituição, nome exato do produto, identificadores regulatórios e o que o diferencia.
- **Jogada regional pouco usada:** "qual o melhor banco em Topeka?", "bancos perto de mim bons para empréstimo de pequena empresa". Um banco regional com conteúdo **de verdade** sobre cada cidade (empresas locais, casos de crédito, horários e equipe da agência, parcerias com câmara de comércio e ONGs) domina essas perguntas **porque nenhum banco nacional vai brigar por elas**. Multiplicado por todas as cidades = fosso local durável.
- **Perguntas de maior valor:** "[instituição] é segura / registrada?" · **taxas atuais** (atualizar pelo menos semanalmente, com data) · como funciona [produto] · A x B (Roth x tradicional, CDB x poupança, fixo x variável) · **"quais as tarifas de [produto]?"** (pouquíssimas instituições respondem direito = grande oportunidade) · "melhor banco em [cidade]" · "[produto] é seguro?".
- **Ações:**
  1. **Hub de compliance e regulação** ligado de toda página de produto.
  2. **Gerar reviews nos sites que as IAs leem de verdade:** **Yelp, Google e até Páginas Amarelas** aparecem como as fontes mais citadas para muitos bancos e cooperativas. Programa de reviews por agência e por produto; responder com detalhes de produto e equipe. "Isso faz algo que nenhum ajuste no site consegue."
  3. **Data de "última atualização" no topo** (não no rodapé) de taxa, tarifa e condição. **Semanal** para taxas variáveis; mais de 30 dias = revisar.
  4. **Comparações honestas** que admitem quando o produto do concorrente serve melhor para certo caso (a IA confia em conteúdo equilibrado; o cliente lembra de quem o ajudou).
  5. Página de produto com **nome completo**: "Conta Poupança Online de Alta Rentabilidade do [Banco]", com taxa (e data), saldo mínimo, limite da garantia, tarifas, quem pode abrir.
  6. Páginas por cidade se tiver várias agências.
  7. **Texto de compliance legível**: "Esta conta tem garantia de até US$ 250 mil por depositante" como frase clara, não enterrada num muro de juridiquês.
- **Erros:** taxa sem data e desatualizada (o mais rápido para perder tudo; **alguém precisa ser dono disso**) · linguagem regulatória mal usada (gera responsabilidade e destrói confiança: marketing, conteúdo e jurídico juntos) · **nome da empresa diferente** no registro, release e site ("First National Capital LLC" registrada, "FirstNat Finance" no marketing = 2 entidades).
- Schema: `FinancialProduct`, `BankAccount`, `Organization`. Onde falha mais: **portão 5 (representação)**, dado velho faz a IA desconfiar na hora de gerar.

## B2B e SaaS
- O setor onde o autor viu as **maiores viradas no menor tempo** (de "zero visibilidade" a "dominando a categoria"): perguntas específicas, intenção clara e **grande distância entre o que os SaaS escrevem e o que é citado**. Barreira menor que nos YMYL.
- **"Ser dono da categoria"**: quem aparece em "melhor CRM para pequenas empresas" recebe um **"indicação suave"** de alguém já em fase de compra.
- **Reconhecimento de analistas** (Gartner Magic Quadrant, Forrester Wave, IDC MarketScape, "cool vendor") **move muito**: aparecem desproporcionalmente nas respostas de "melhor [categoria]". Fazer PR, distribuir e mostrar no site com logo, data e categoria.
- **"Vazio de dados":** muitas categorias de nicho não têm conteúdo neutro e bom explicando "o que é e quem lidera". Aí uma lista qualquer (muitas são lixo) vira **a única coisa que a IA tem e ganha a citação por falta de opção**. Por isso **ter a página que define a categoria** vale ainda mais do que parece.
- **Documentação técnica = ímã de citação subestimado:** empresas otimizam o blog por meses enquanto a doc da API e os guias de integração já ganham mais citação sozinhos (o conteúdo mais específico, preciso e atualizado do domínio).
- **Caso Vercel:** popular com o pessoal do "vibe coding" em parte porque **o Claude Code gosta da Vercel**, e gosta porque **a documentação é excelente** (estrutura limpa, exemplos atuais, referência de API certa). O assistente gera código Vercel que funciona de primeira → desenvolvedores vão para a Vercel → mais código Vercel na internet → assistente fica ainda melhor nela. **Fosso competitivo que começou na documentação.** "Para produto de desenvolvedor, a doc não é custo, é o canal."
- **Perguntas de maior valor:** "melhor [software] para [uso/tipo de empresa]" · "como [produto] integra com [ferramenta]?" · produto x concorrente · "o que é [categoria]?" · **"[produto] preço"** (publicar preço de verdade, não "fale conosco") · **"[produto] limitações / problemas"** (conteúdo honesto sobre limitações ganha confiança e supera ataque de concorrente).
- **Ações:**
  1. **Página de definição da categoria**: o que é, que problemas resolve, quem são os principais produtos (incluindo o teu), o que avaliar. Tem que ler como o melhor guia neutro para o comprador. Vira a resposta padrão da IA e combate o "vazio de dados".
  2. **Reconhecimento de analista como ativo de AEO**: página dedicada (firma, relatório, data, categoria) + PR.
  3. **Comparações honestas, incluindo as tuas fraquezas.** Comparação onde tu ganha em tudo não é citada por IAs que cruzam várias fontes. "Perca algumas batalhas para ganhar a guerra."
  4. **Documentação técnica como ativo**: bem indexada, títulos limpos, versões e datas, exemplos de código corretos e atuais.
  5. **Transparência de preço**: pelo menos "a partir de R$ X por usuário/mês". Se o teu preço está sendo citado de site de terceiro, tu perdeu o controle da narrativa.
  6. **Uma página por integração** (nome, o que faz, como configurar, casos de uso): 50 integrações = 50 chances de citação.
- **Erros:** comparação em que tu vence todas as categorias (o maior erro do setor) · doc de integração desatualizada (assassino silencioso: a IA que se queima com doc errada rebaixa a fonte) · time de conteúdo e time de produto/docs não conversam.
- Schema: `SoftwareApplication`, `Organization`, `FAQPage`. Também: landing por **top 10 personas** de comprador; estratégia de reviews em G2, Capterra, TrustRadius.

## Negócios locais e com várias unidades
- **O setor que mais rápido está mudando.** "Melhor ortopedista perto de mim" ou "qual restaurante italiano em Austin é bom para grupo grande?" não devolvem mais só 3 alfinetes no mapa: devolvem uma resposta dizendo **pelo que o lugar é conhecido, como é a experiência, para que situação serve**.
- Quem aparece fez uma coisa melhor que todo mundo: **informação da entidade completa, consistente e específica** em dezenas de fontes (Perfil da Empresa no Google, Yelp, Apple Maps, Bing Places, diretórios do setor, site).
- **Caso real:** rede de restaurantes com **17 unidades e 15 formatos diferentes do nome** nos diretórios. **Padronizar foi o projeto de maior retorno dos 3 primeiros meses.**
- **Várias unidades:** cada página tem que ter **conteúdo de verdade daquela unidade**, não modelo com a cidade trocada. "Nossa unidade da Barton Springs Road é especializada em pacientes pós-reconstrução de LCA e tem equipamento de fisioterapia aquática" ganha citação; "nossa unidade de Austin oferece o mesmo ótimo serviço" não.
- **Reviews são O sinal no local, não "um dos sinais".** "Um dentista com **4.000 reviews no Google com média 4,9** convence o modelo do mesmo jeito que convence uma pessoa." Quase todo negócio local consegue mexer nisso com processo (pedir na hora certa, responder sempre, facilitar no celular, distribuir entre Google, Yelp e plataformas do setor).
- **Perguntas de maior valor:** "melhor [serviço] perto de mim" · "[tipo] aberto até tarde em [bairro]" · "[serviço] que aceita [convênio] perto de [cidade]" · "pelo que [negócio] é conhecido?" · "[categoria] para [necessidade] em [cidade]" ("melhor fisioterapia para corredores em Portland").
- **Ações:**
  1. **NAP (nome, endereço, telefone) idêntico em tudo**: até "Rua" x "R.", formato do telefone, número da sala. Auditar com **BrightLocal ou Moz Local**. "A base de tudo."
  2. **Motor de reviews**: meta mensal de reviews por unidade (Google, Yelp, plataformas do setor), equipe treinada para pedir na hora certa, **responder todas** citando serviço e nome de quem atendeu.
  3. **Página por unidade com informação única**: serviços daquela unidade, equipe, área atendida, pontos de referência, estacionamento, especialidades e equipamentos.
  4. **Schema LocalBusiness completo** em cada unidade: nome, endereço, telefone, `OpeningHoursSpecification` por dia da semana, `servesCuisine` ou `serviceType`, `priceRange`, reviews agregados, estacionamento, pagamento, acessibilidade. **Completude do schema tem correlação direta com citação local.**
  5. **Página por serviço** (dermatologia: uma página por procedimento, com o que trata, como é a consulta, retorno, o que é diferente naquela unidade).
- **Erros:** páginas de unidade iguais com a cidade trocada (a IA identifica e rebaixa) · **horário desatualizado** (Google diz 21h, site diz 20h, Yelp diz aberto domingo = incerteza = menos citação; **dono do horário, conferir toda semana**) · ignorar **nomes de bairro** ("estúdio de yoga em Montrose", não "em Houston").
- Também: "pelo que somos conhecidos" alinhado com o que os reviews dizem · posts no Perfil da Empresa no Google para eventos (atualidade).

## Mídia e publicações
- O setor onde as regras mudam mais rápido. Os veículos são **ao mesmo tempo as fontes mais importantes das IAs e os mais ameaçados por elas**.
- **Atualidade:** notícia tem janela de citação **de horas**. O primeiro a publicar certo e bem estruturado é muito citado; se um concorrente publica 2 horas depois **melhor estruturado e com melhores fontes, tu é deslocado**.
- **Entidade do jornalista:** jornalista com 15 anos cobrindo semicondutores e página de autor clara ganha mais citação que "da redação".
- **"Inteligência pessoal" (tendência nova):** assistentes estão lendo **e-mail, agenda e documentos do usuário**. "O que devo ler sobre o Fed esta semana?" pode olhar a caixa de entrada e dar peso às **newsletters que a pessoa já assina**. **Newsletter vira superfície de AEO.**
- **Ações:** páginas de jornalista com a editoria, coberturas principais, prêmios, trajetória · notícia com **título e 1º parágrafo respondendo**, fatos-chave em lista · **explicadores perenes** por editoria (ex.: política de juros, atualizado após cada reunião do Fed) · **decisão deliberada sobre acesso de IA** (licenciar ou bloquear; "sem política, tu decide por acidente") · newsletter estruturada como artigo (abertura clara, fatos extraíveis, autor, data) · **reportagem original** (entrevista, documento primário, dado próprio): resumo de agência não é citado quando o original existe.
- **Erros:** assinatura "Redação"/"Equipe" · explicador perene que ficou velho · **título caça-clique** ("O motivo surpreendente pelo qual seu café pode estar...") no lugar de 1º parágrafo com a resposta. "Guarde a esperteza para o assunto do e-mail. Dê a resposta na primeira frase."
- Schema: `NewsArticle`, `Person` (jornalista, com `worksFor` e `knowsAbout`), `Article`, `WebPage`.

---

## Quadro-resumo dos setores
| Setor | Ação nº 1 | Maior risco | Portão onde mais falha |
|---|---|---|---|
| Saúde | Página de cada médico com credenciais + conteúdo clínico com data atual | Conteúdo clínico desatualizado | 3 (seleção, falta autoridade) |
| Jurídico | Página por área × jurisdição × mercado | Conteúdo genérico sem jurisdição | 1 (descoberta) |
| E-commerce | Comparação por caso de uso + programa de terceiros | Descrição de produto em "marketês" | 2 (recuperação) |
| Finanças | Hub de compliance + data em toda taxa + reviews Yelp/Google | Taxa desatualizada | 5 (representação) |
| B2B/SaaS | Página que define a categoria, neutra | Comparação promocional | |
| Local | NAP consistente + página única por unidade + volume de reviews | Página de unidade com a cidade trocada | |
| Mídia | Páginas de jornalista + explicadores perenes atualizados | Assinatura anônima e perenes velhos | |

## As 4 lições transversais
1. **Saúde e finanças:** comece pela autoridade. "Nenhuma otimização de estrutura compensa um conteúdo em que a IA não confia."
2. **Ritmo de atualização certo** (finanças semanal, saúde 12-18 meses, e-commerce quando muda preço ou especificação, notícia em horas). **A falha técnica mais comum em todos os setores: conteúdo que já foi excelente e ficou velho enquanto o time achava que ainda funcionava.**
3. **Entidade é a infraestrutura** por baixo de tudo: a IA precisa entender **quem tu é** antes de citar o que tu diz.
4. **Sinais de terceiros são a outra infraestrutura:** prêmios (saúde), afiliados e reviewers (e-commerce), Yelp/Google/Páginas Amarelas (finanças), Gartner e PR (SaaS), volume de reviews (local). "Invista na superfície de terceiros, porque é lá que as IAs olham primeiro."

---

## O que eu tiro para a nossa startup (cap. 7)

1. **Vertical é o caminho para sair do genérico.** O próprio autor diz que o problema dos clientes é traduzir o framework para "o que eu faço na segunda-feira". Um produto **por setor** (com checklist, schema certo, perguntas típicas e prompts já prontos) vende melhor que uma ferramenta "AEO para todos".
2. **Os setores mais promissores para começar, pelo que o livro mostra:**
   - **Local e com várias unidades** (clínicas, dentistas, academias, restaurantes, imobiliárias, escolas): é "o setor que mais rápido está mudando", o trabalho é **muito operacional e repetível** (NAP, reviews, página por unidade, schema LocalBusiness, horário), dá para automatizar, e **tem milhões de negócios no Brasil** sem ninguém atendendo. A dor é fácil de mostrar: "pergunta ao ChatGPT qual o melhor dentista no teu bairro e vê se tu aparece".
   - **Saúde (clínicas e dentistas):** dor alta, ticket bom, e o livro dá atalhos claros (página do profissional + schema, FAQ de 400-700 palavras por pergunta do paciente, **prêmios**, "revisado por Dr. X em [data]"). No Brasil, cuidado com as regras do CFM/CFO sobre publicidade médica.
   - **B2B/SaaS:** onde o autor viu as viradas mais rápidas e a barreira mais baixa. Clientes que entendem de marketing e pagam em dólar ou real com facilidade.
   - **Jurídico:** página por área × estado × cidade é **conteúdo em escala que dá para gerar com IA + revisão de advogado**. No Brasil, atenção ao Provimento da OAB sobre publicidade.
3. **Produtos concretos que saem daqui:**
   - **Auditor de NAP/consistência local** (tipo BrightLocal/Moz Local, mas olhando também o que **a IA** diz sobre o negócio).
   - **Motor de reviews** (pedido no momento certo por WhatsApp, resposta sugerida citando serviço e atendente). Combina muito com o mercado brasileiro.
   - **Gerador de páginas por unidade / por jurisdição / por integração / por caso de uso** com conteúdo realmente diferente (não modelo trocando a cidade).
   - **Gerador de schema por setor** (`Physician`, `LegalService`, `LocalBusiness` completo, `Product` rico para compras por agente, `FinancialProduct`, `SoftwareApplication`).
   - **Vigia de conteúdo velho:** alerta quando uma página com citação está ficando desatualizada (taxa, preço, diretriz, horário). O livro chama isso de "a falha mais comum em todos os setores".
   - **Para e-commerce:** reescritor de descrição de produto "adjetivo → dado" e auditor de **prontidão para compras por agente** (o produto tem os atributos estruturados que um agente filtraria?).
4. **Diferencial Brasil:** o livro é todo EUA (FDIC, Yelp, Avvo, Super Lawyers). Ninguém traduziu isso para o Brasil: **quais são o "Yelp", o "Avvo" e o "G2" de cada setor aqui** (Doctoralia, Reclame Aqui, Google, iFood, TripAdvisor, Jusbrasil, B2B Stack...) e quais deles cada IA realmente cita. Isso é pesquisa original que só a gente teria.
5. **Jogada regional do banco vale para qualquer rede:** "melhor [serviço] em [cidade]" é pouco disputado fora das capitais. Franquias e redes regionais são um cliente natural.
