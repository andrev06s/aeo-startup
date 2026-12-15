# Etapa 2: arrumar a parte técnica

> Origem de cada parte: **[livro]** livro de AEO · **[vídeo]** vídeo da Murmur · **[pesquisa]** pesquisa na web · **[Claude]** conhecimento geral ou sugestão, não veio do material. Legenda completa no arquivo `00`.

## Para que serve esta etapa
Consertar o que a **revisão técnica** ([Diagnostico 3 - Revisao tecnica do site.md](Diagnostico%203%20-%20Revisao%20tecnica%20do%20site.md)) apontou. O diagnóstico **confere**; esta etapa **corrige**, com o passo a passo de cada item.

Vem antes do conteúdo: se o robô da IA não entra ou não consegue ler o site, o resto rende muito menos [livro].

## Os itens, na ordem
| Item | O que é | Situação |
|---|---|---|
| 1 | **Liberar a entrada dos robôs das IAs** (robots.txt e Cloudflare) | Detalhado abaixo |
| 2 | **Fazer o texto aparecer sem precisar "carregar" o site** | Detalhado abaixo |
| 3 | Colocar o site no Bing e no Google | A escrever (versão curta no Diagnóstico 3) |
| 4 | "Etiquetas" no código (schema) | A escrever (versão curta no Diagnóstico 3) |
| 5 | Nome, endereço e telefone escritos e iguais em todo lugar | A escrever (versão curta no Diagnóstico 3) |
| 6 | Site rápido e bom no celular | A escrever (versão curta no Diagnóstico 3) |

---

## Item 1: liberar a entrada dos robôs das IAs

### O que é
As IAs mandam robôs para ler os sites [livro]. Existem **duas travas** que podem barrar esses robôs, e é preciso conferir as duas [Claude]:
1. **O robots.txt:** um arquivo de texto dentro do próprio site (`site.com.br/robots.txt`) dizendo quais robôs podem ler quais páginas. É um **aviso**: os robôs sérios obedecem, mas alguns ignoram (o livro cita o Perplexity-User e o Bytespider) [livro].
2. **O Cloudflare (ou outro firewall):** um serviço que fica **na frente** do site e barra o robô **antes de ele chegar** [Claude]. Plugins de segurança e algumas hospedagens fazem o mesmo papel [Claude]. O livro também cita CAPTCHA e antibot agressivo como bloqueio [livro].

### Por que importa [livro]
Se o robô do ChatGPT ou da Perplexity é barrado, a IA **não lê o site e não tem como citar a empresa**, por melhor que seja o conteúdo. Conferir leva 2 minutos, e se estiver bloqueado nada do resto funciona.

### Por que tem site bloqueado sem o dono saber
- **A briga dos grandes sites com as IAs:** as empresas de IA leem tudo para treinar os modelos e quase não mandam visita de volta. Jornais e sites de conteúdo reclamaram que estavam sendo copiados de graça [Claude].
- **O Cloudflare reagiu:** em julho de 2025 passou a bloquear robôs de IA por padrão em sites novos. Em **setembro de 2026** trocou isso por controles por tipo de robô (veja abaixo); para sites novos sem anúncio, o padrão passou a ser liberar. Sites configurados antes podem ter ficado com bloqueio herdado [pesquisa, blog do Cloudflare e imprensa].
- **Outras causas comuns:**
  - robots.txt **copiado de modelo velho** (o livro cita um escritório de advocacia que bloqueava todo robô menos o do Google) [livro];
  - no WordPress, a caixa **"Evitar que mecanismos de busca indexem este site"** marcada (bloqueia tudo, inclusive o Google) [Claude];
  - **plugin de segurança** com lista de "robôs ruins" que inclui os de IA [Claude];
  - **firewall da hospedagem** ou regras feitas por quem montou o site [Claude].

Para negócio local é o contrário dos jornais: **a empresa quer ser lida e citada**. Então libera [Claude].

### Os três tipos de robô [livro]
| Tipo | O que faz | Robôs |
|---|---|---|
| **Treino** | Lê o site para treinar o modelo (a "memória" da IA) | GPTBot (OpenAI), ClaudeBot (Anthropic), CCBot (Common Crawl). A linha `Google-Extended` no robots.txt decide se o conteúdo treina o Gemini, sem tirar da busca do Google |
| **Busca (índice)** | Monta o índice de busca da IA | OAI-SearchBot (ChatGPT), Claude-SearchBot, PerplexityBot, Bingbot (alimenta ChatGPT e Copilot), Googlebot |
| **Usuário (agente)** | Entra no site **na hora** em que alguém faz a pergunta. **É o que gera a citação ao vivo** | ChatGPT-User, Claude-User, Perplexity-User |

### A decisão: o que liberar
- **Padrão nosso para negócio pequeno: liberar todos** [Claude]. A empresa quer ser conhecida, e o livro alerta que bloquear o treino pode fazer as próximas versões das IAs **saberem menos dela** [livro].
- **Se o cliente fizer questão de não "dar o conteúdo de graça" para treino:** bloquear **só os de treino** e liberar os de busca e de usuário. O livro chama isso de "citação primeiro" e diz que é o ponto de partida para a maioria das marcas focadas em AEO [livro]. Registrar que foi decisão do cliente [Claude].
- **Nunca bloquear os de busca e de usuário.** Sem eles, não existe citação [livro].

---

### Passo a passo

**A. Conseguir o acesso** (costuma ser a parte mais demorada) [Claude]
- Descobrir quem tem o login do site, do domínio e do Cloudflare. Muitas vezes está com a agência antiga ou com o sobrinho que fez o site.
- Pedir para **nos adicionarem como usuário**, em vez de mandar a senha:
  - Cloudflare: adicionar como membro da conta;
  - WordPress: criar um usuário administrador para nós;
  - Wix: adicionar como colaborador do site.

**B. Ler o robots.txt** [Claude]
- Abrir `site-da-empresa.com.br/robots.txt` no navegador.
- Como ler:
  - `User-agent: GPTBot` = a regra abaixo vale para o robô GPTBot (`*` = todos os robôs);
  - `Disallow: /` = **proibido o site inteiro**;
  - `Disallow:` vazio, ou `Allow: /` = liberado.
- Procurar `Disallow: /` para os robôs da tabela acima, ou para `*`.
- Se a página não existe (erro 404), está tudo liberado, mas vale criar o arquivo com a linha do sitemap (modelo abaixo). Citar o sitemap no robots.txt é recomendação do livro [livro].

**C. Corrigir o robots.txt, conforme a plataforma** [Claude]
- **WordPress:**
  - em *Configurações → Leitura*, **desmarcar** "Evitar que mecanismos de busca indexem este site";
  - editar o robots.txt pelo plugin de SEO (Yoast: *Ferramentas → Editor de arquivos*; Rank Math: *Configurações gerais → Editar robots.txt*) ou pelo arquivo na hospedagem.
- **Wix:** painel → *Marketing e SEO → Ferramentas de SEO → Editor de robots.txt*.
- **Site próprio** (feito à mão, Vercel, criadores de site com IA): editar o arquivo `robots.txt` na raiz do projeto (normalmente na pasta `public`).
- Os nomes dos menus mudam com o tempo; se não achar, procurar "robots.txt" na ajuda da plataforma.

**Modelo 1: liberar todos (padrão)** [Claude]
```
User-agent: *
Allow: /

Sitemap: https://www.site-da-empresa.com.br/sitemap.xml
```

**Modelo 2: bloquear só o treino (se o cliente pedir)** [Claude, com os nomes de robô do livro]
```
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: *
Allow: /

Sitemap: https://www.site-da-empresa.com.br/sitemap.xml
```

**D. Conferir o Cloudflare** (se o site usa) [pesquisa, blog do Cloudflare, mudança de 15/09/2026]
- Como saber se usa: perguntar ao cliente, ou ver se o domínio aponta para servidores do Cloudflare (aparece no painel de onde o domínio foi comprado) [Claude].
- No painel do Cloudflare: escolher o domínio → **Security → Settings**. Desde setembro de 2026 há três controles, um por tipo de robô:
  - **Search (busca):** deixar em **Allow**.
  - **Agent (usuário):** deixar em **Allow**.
  - **Training (treino):** **Allow** no padrão; **Disallow AI Training** se o cliente pediu para bloquear treino.
- **Atenção:** a opção **"Block" no Training bloqueia também o Googlebot e o Bingbot**, porque eles fazem busca e treino com o mesmo robô. O site **some do Google e do Bing**. Nunca usar.
- **Bot Preference Sync:** quando ligado, o Cloudflare escreve essas escolhas dentro do robots.txt (num bloco marcado "Cloudflare Bot Preference Sync"). Conferir se o que ele escreveu bate com a decisão.
- Em painel antigo aparecem os nomes **"Block AI Bots"** e **"Managed robots.txt"**: foram substituídos em setembro de 2026 pelos controles acima.
- Conferir também se não há **regra de firewall (WAF)** feita à mão bloqueando robôs.

**E. Plugins de segurança e hospedagem** [Claude]
- Abrir o plugin de segurança (no WordPress) e procurar listas de "bad bots" ou bloqueio de robôs; tirar os robôs de IA da lista.
- Se mesmo assim algo bloquear, perguntar ao suporte da hospedagem se eles barram robôs de IA.

**F. Conferir depois de mudar**
- Abrir o robots.txt de novo e ver se ficou como o modelo escolhido [Claude].
- No Cloudflare, a área de **AI Crawl Control** mostra quais robôs estão liberados e quantas visitas cada um fez [pesquisa].
- Em 1 a 2 semanas devem aparecer visitas dos robôs de IA [Claude]. Visita constante do **ChatGPT-User** é o melhor sinal que existe de que **a IA está usando o site em respostas ao vivo** [livro].

### Registrar [Claude]
Anotar na pasta do cliente, com data: como estava, o que mudou, e se o cliente pediu para bloquear treino. Se os números mexerem depois, dá para saber o porquê.

### Quanto tempo [Claude]
Minutos para mudar. O que demora é conseguir o acesso.

### Erros comuns
- Usar "Block" no Cloudflare e tirar o site do Google sem perceber [pesquisa].
- Copiar um robots.txt com `Disallow: /` de um site de teste para o site no ar [Claude].
- Liberar no robots.txt e esquecer o Cloudflare (ou o contrário) [Claude].
- Esquecer a linha do `Sitemap` no robots.txt [livro].

### Comparação das fontes (item 1)
✔️ batem · ➕ uma fonte acrescenta algo · ⚠️ divergem · ❓ só uma fonte fala (não confirmado)

| Tema | Livro | Vídeo (e site da Murmur) | Claude e pesquisa | Situação |
|---|---|---|---|---|
| Liberar os robôs | O primeiro passo de tudo ("encanamento") | "Liberar robôs" está na base técnica que a Murmur anuncia | Concordo | ✔️ Batem |
| Bloquear o treino? | "Citação primeiro" (bloquear só o treino) é o ponto de partida para a maioria das marcas, mas pode fazer a IA saber menos da marca | Não fala | Para negócio pequeno, liberar tudo: ele precisa ser conhecido, e o conteúdo não é o produto dele, como é para um jornal | ⚠️ Divergimos do padrão do livro, usando o próprio alerta do livro como motivo |
| Cloudflare bloqueando | Não fala do bloqueio | Não fala | Eu tinha dito que bloqueia por padrão desde 2025; a pesquisa mostrou que mudou em set/2026 e que sites novos sem anúncio vêm liberados | ⚠️ Meu conhecimento estava desatualizado; a pesquisa corrigiu |
| O robots.txt é garantia? | Não: o Perplexity-User e o Bytespider ignoram | Não fala | Concordo | ❓ Só o livro |
| Quantos sites bloqueiam sem saber | Casos de robots.txt copiado de modelo velho | Não fala | Ahrefs (vídeo de jul/2026, estudo 11): **5,9%** de 140 milhões de sites bloqueiam o GPTBot, quase sempre sem querer. Diz que o Cloudflare bloqueia por padrão, mas isso **mudou em set/2026** | ✔️ Confirma o item. ⚠️ A parte do Cloudflare no vídeo está velha |
| Google-Extended na lista | Token de treino, não é robô | Não fala | A Ahrefs manda procurar bloqueio do Google-Extended junto com os outros. Mas bloquear o Google-Extended **não tira o site do resumo de IA do Google**: só mexe no treino (página de controles do Google) | ➕ Não confundir: para o resumo de IA, o que vale é o Googlebot e a chave "IA generativa" do Search Console |

**Lição:** o que vem do meu conhecimento sobre ferramentas e painéis (Cloudflare, Wix, menus de plataforma) envelhece rápido. Nesses pontos, pesquisar antes de afirmar e conferir na hora de executar.

### De onde vem
- **[livro]** cap. 3: tipos de robô e nomes, robots.txt como aviso, estratégias de acesso ("citação primeiro"), alerta sobre bloquear treino, casos de bloqueio, sitemap no robots.txt, ChatGPT-User como sinal. Anotações em `02 Estudo/03 - Cap 3 - Parte tecnica.md`.
- **[pesquisa]** Cloudflare: bloqueio padrão de 2025 e controles Search/Agent/Training de 15/09/2026, "Block" derrubando Google e Bing, Bot Preference Sync, AI Crawl Control (blog do Cloudflare, Help Net Security, MIT Technology Review). Os menus podem mudar; conferir na hora.
- **[Claude]** as duas travas, a briga dos jornais, WordPress e plugins, passo a passo de acesso e de cada plataforma, modelos de robots.txt, registro e tempo.

---

## Item 2: o texto aparece sem precisar "carregar" o site

### O que é [livro]
Quando o robô de uma IA entra numa página, ele pega o código **do jeito que chega do servidor** (o "código cru") e, na maioria dos casos, **não roda o JavaScript**.

O navegador de uma pessoa roda o JavaScript e monta a página. O robô fica só com o que veio. Se o texto só aparece depois que o JavaScript roda, **para o robô a página está vazia**: só uma "caixa" (`<div id="root"></div>`) e um script.

O Google roda JavaScript. Por isso um site pode ir bem no Google e **não existir para o ChatGPT e a Perplexity**.

### Por que importa [livro]
- O livro abre o capítulo técnico com o caso de uma empresa com SEO forte, pesquisa própria e centenas de menções por semana, que **não aparecia nada** no ChatGPT e na Perplexity. O site era um app em React que só montava o conteúdo no navegador.
- O autor diz que é **um dos problemas mais comuns e mais fáceis de corrigir**, e que, enquanto o código cru não tiver o conteúdo, **a maior parte do trabalho de AEO não pega**.

### Onde costuma dar problema [Claude, salvo onde marcado]
| Tipo de site | Chega pronto para o robô? | O que conferir |
|---|---|---|
| WordPress (Elementor, Divi etc.) | Em geral, sim | Widgets, abas e "ver mais" que carregam o texto depois |
| Wix, Squarespace, Shopify, Webflow | Em geral, sim | As mesmas coisas |
| Site feito como app (React, Vue ou Angular) sem renderizar no servidor | **Não** [livro] | Quase sempre precisa corrigir |
| Criadores de site com IA que geram app em React | Muitas vezes, não | **Testar sempre** |
| Next.js, Nuxt, Astro | Em geral, sim, se bem configurado | Páginas que buscam os dados só no navegador |

Essa lista é do meu conhecimento e as plataformas mudam (eu já errei sobre o Wix). **O teste do passo A é o que vale.**

### O que o robô não lê
Os 6 do livro [livro]:
1. **Texto que depende de JavaScript** (o maior culpado).
2. **Texto dentro de imagem.** Ex.: preço, horário ou serviços num banner; cardápio em foto [exemplos: Claude].
3. **O que só aparece depois de clicar:** calculadoras, simuladores, formulários.
4. **CAPTCHA e antibot agressivo** na entrada do site (ver item 1).
5. **Conteúdo personalizado** por sessão ou local: o robô vê só a versão padrão. Ex.: site que pede "escolha sua cidade" antes de mostrar endereço e preço [exemplo: Claude].
6. **Conteúdo atrás de login** ou de área do cliente. O livro diz que **tirar a informação principal de trás do login** é um dos primeiros passos de AEO.

Mais dois, comuns em negócio pequeno [Claude]:
- **Informação só dentro de quadro de outro site (widget):** avaliações do Google, feed do Instagram, agenda da Doctoralia, cardápio do iFood embutido. Em geral, o robô não vê o que vem desses quadros.
- **Cardápio, tabela de preços ou catálogo só em PDF.** Nem todo robô abre PDF; ter o mesmo conteúdo em texto na página.

---

### Passo a passo

**A. Testar** (uns 5 minutos por página)
- Testar pelo menos: página inicial, serviços (ou produtos), contato e uma página de serviço específico. Não só a inicial [Claude].
- **Teste 1, ver o código** [Claude; o livro cita o `view-source:`]: abrir a página, apertar **Ctrl+U** e depois **Ctrl+F**, e procurar uma frase da página (o endereço, o nome de um serviço, um preço).
  - Achou: ok.
  - Código quase vazio, só scripts e uma `<div>` vazia: problema.
- **Teste 2, desligar o JavaScript** [livro; o caminho no Chrome é Claude]: no Chrome, apertar **F12**, depois **Ctrl+Shift+P**, digitar "Disable JavaScript", apertar Enter e recarregar a página (com o painel aberto). O que sobrar na tela é o que a IA vê. Se o site tem login, fazer o teste **deslogado**. Para voltar ao normal, é só fechar o painel.
- **Teste 3, para quem usa terminal** [livro]: `curl -s -A "GPTBot/1.0" https://site-da-empresa.com.br`. Se aparecem os textos, os títulos, as perguntas frequentes e o schema, está ok.
- **Teste 4, navegador Atlas do ChatGPT** [livro]: pedir para ele navegar pelo site e dizer o que não conseguiu acessar.
- **Anotar o resultado:** a página inteira chega vazia (problema da plataforma, ver C) ou só faltam pedaços, como imagem, widget, PDF ou aba (ver B)?

**B. Se só faltam pedaços** [Claude, salvo onde marcado]
- **Texto em imagem:** escrever a mesma informação em texto na página. A imagem pode continuar lá [livro].
- **Widget:** escrever o essencial na própria página: nota e número de avaliações, alguns depoimentos em texto, horários, serviços.
- **PDF:** criar uma página com o mesmo conteúdo em texto (cardápio, tabela de preços).
- **Abas e "ver mais":** conferir com o Ctrl+U se o texto está no código. Se está, tudo bem, mesmo escondido. Se não está, colocar o texto direto na página.
- **"Escolha sua cidade" ou confirmação de idade:** deixar visível, sem escolher nada, uma versão padrão com as informações principais.
- **Área logada:** tirar para fora do login o que a IA precisa saber: serviços, preços (se a empresa divulga) e perguntas frequentes [livro].

**C. Se a página inteira chega vazia (site feito como app)** [livro]
As 4 soluções do livro, da melhor para a pior:
1. **Renderizar no servidor (SSR):** o servidor já entrega a página pronta. Ferramentas: Next.js (React), Nuxt (Vue), Angular Universal. É o padrão-ouro. **Tudo que se quer citado** (perguntas frequentes, passo a passo, tabelas, schema) tem que estar no que o servidor entrega.
2. **Gerar páginas estáticas (SSG):** a página é montada uma vez, na hora de publicar. Ótimo para site institucional, blog e páginas de serviço. Costuma ser o melhor caminho para negócio pequeno, cujo site muda pouco [Claude].
3. **Pré-renderização** (Prerender.io, Rendertron): um serviço fica na frente do site, reconhece o robô e entrega uma "foto" pronta da página. Incluir todas as páginas importantes, conferir se o schema está na foto e **atualizar a foto** quando o conteúdo mudar.
4. **Renderização dinâmica:** o servidor entrega a versão pronta para os robôs e o app para as pessoas. Incluir os robôs de IA na lista, não só Google e Bing. **O conteúdo tem que ser igual nas duas versões.** Mostrar uma coisa ao robô e outra à pessoa é "cloaking" e é punido.

Quem faz isso é quem montou o site (programador ou agência) [Claude]. Se o cliente não tem ninguém, ver D e E.

**D. Alternativa do vídeo: páginas novas num subdomínio** [vídeo]
- Em vez de brigar com o site atual, montar as páginas feitas para as IAs numa ferramenta moderna (Next.js, Astro), num **subdomínio** da empresa (ex.: `guia.site-da-empresa.com.br`). A Murmur entrega assim, com muitas páginas, uma para cada pergunta e ângulo. Como funciona por dentro, em [Referencia - Profound x Murmur e as paginas em massa.md](Referencia%20-%20Profound%20x%20Murmur%20e%20as%20paginas%20em%20massa.md).
- **Atenção** [Claude]: o site principal continua vazio para o robô. O subdomínio resolve as páginas de perguntas (etapa 3), mas as informações básicas (quem é, endereço, serviços, contato) também precisam estar legíveis: colocar no subdomínio e corrigir pelo menos a página inicial.

**E. Último caso: refazer o site** [Claude]
- Numa plataforma que entrega a página pronta (WordPress, Wix, Webflow e similares).
- Para negócio pequeno com site de poucas páginas, às vezes **refazer sai mais barato do que consertar**.

**F. Conferir depois de mudar**
- Repetir os testes do passo A nas mesmas páginas [Claude].
- Conferir se o título da página e o `canonical` estão no topo do código cru (no `<head>`), e não colocados depois pelo JavaScript. Fora do lugar, o Google e as IAs ignoram [livro].
- Avisar o Bing e o Google que as páginas mudaram (item 3).

### Registrar [Claude]
Na pasta do cliente, com data: páginas testadas, o que faltava em cada uma, o que foi corrigido e por quem.

### Quanto tempo [Claude, estimativa]
- **Testar:** uns 30 minutos para o site todo.
- **Pedaços** (imagem, widget, PDF): de 1 hora a 1 dia, dependendo do acesso.
- **Página inteira vazia:** depende de quem fez o site. Dias (pré-renderização) a semanas (refazer).

### Erros comuns
- Achar que está tudo bem porque o site aparece no Google. O Google roda JavaScript; as IAs, quase nunca [livro].
- Testar só a página inicial [Claude].
- Mostrar ao robô um conteúdo diferente do que a pessoa vê (cloaking) [livro].
- Colocar o schema pelo JavaScript depois que a página carrega: o robô não vê [livro].
- Deixar a "foto" da pré-renderização desatualizada: a IA lê a informação velha [livro].
- Achar que a "versão em markdown para IAs" (proposta do Cloudflare) resolve: os testes até agora são mistos. É experimento barato, não obrigação [livro].

### O que um agente consegue fazer neste item [Claude]

**Testar: fácil de automatizar.** Um agente faz em minutos, só com o endereço do site:
1. Pega a lista de páginas do site pelo sitemap.
2. Baixa cada página **como o robô recebe** (o código cru, com o nome do GPTBot) e, ao mesmo tempo, abre a página num navegador automático que roda o JavaScript, **como a pessoa vê**.
3. Compara os dois: quanto do texto que a pessoa vê está no código cru. Ex.: "a página de serviços mostra 800 palavras para a pessoa e 0 para o robô".
4. Procura as informações-chave no código cru: nome, endereço, telefone, horário, serviços, preços.
5. Marca o que o robô não lê: imagens com texto (uma IA consegue ler o que está escrito na imagem), quadros de outros sites (widgets), links para PDF, páginas que pedem login.
6. Entrega a lista, página por página: o que falta e a correção sugerida.

**Corrigir: depende do problema.**
| Problema | O agente consegue? | Do que precisa |
|---|---|---|
| Texto dentro de imagem | Sim: lê a imagem e escreve o texto na página | Acesso ao painel do site e aprovação do cliente |
| Widget (avaliações, Instagram, agenda) | Sim: escreve o resumo (nota, depoimentos, horários) | Idem |
| Cardápio ou tabela em PDF | Sim: transforma em página de texto | Idem |
| Informação atrás de login | Em parte: sugere o que tirar do login | Decisão do cliente |
| Página inteira vazia (site feito como app) | **Não sozinho:** precisa mudar como o site é construído | Quem fez o site e acesso ao código |
| Página inteira vazia, pelo caminho do subdomínio (D) | **Sim:** monta páginas novas do zero, já legíveis | Um registro no DNS do cliente |

- **Acesso ao painel:** o WordPress tem uma porta para programas (API) que um agente consegue usar com uma senha própria para isso. Wix, Squarespace e outros são mais fechados; às vezes a correção tem que ser feita na mão.
- **Por isso o subdomínio é o caminho mais fácil de automatizar**, e é o que a Murmur usa. Detalhes em [Referencia - Profound x Murmur e as paginas em massa.md](Referencia%20-%20Profound%20x%20Murmur%20e%20as%20paginas%20em%20massa.md).

### Comparação das fontes (item 2)
✔️ batem · ➕ uma fonte acrescenta algo · ⚠️ divergem · ❓ só uma fonte fala (não confirmado)

| Tema | Livro | Vídeo (e site da Murmur) | Claude e pesquisa | Situação |
|---|---|---|---|---|
| O robô não roda JavaScript | O maior culpado; a página vira uma caixa vazia | A Murmur anuncia "página sem depender de JavaScript" na base técnica [pesquisa, site da Murmur] | Concordo | ✔️ Batem |
| Peso desse item | Sem o conteúdo no código cru, a maior parte do trabalho de AEO não pega | A base técnica sozinha não muda quase nada | Os dois estão certos: sem isso nada funciona, mas só isso não traz resultado | ✔️ Batem: obrigatório, mas não suficiente |
| Como corrigir | SSR > SSG > pré-renderização > renderização dinâmica | Não brigar com o site velho: páginas novas num subdomínio em Next.js ou Astro | Para negócio pequeno, muitas vezes o mais barato é páginas estáticas, subdomínio ou refazer | ➕ O vídeo traz um atalho. ⚠️ Mas o site principal continua vazio se ninguém corrigir |
| Quais plataformas dão problema | React, Vue ou Angular sem renderizar no servidor | Não fala | WordPress, Wix, Shopify em geral ok; criadores com IA que geram app em React, muitas vezes não | ❓ A lista de plataformas é minha; já errei sobre o Wix. Testar sempre |
| Widget, PDF, cardápio em foto | Texto em imagem e o que depende de clique não são lidos | Não fala | Muito comum em negócio local | ➕ Os exemplos locais são nossos |
| Como testar | Desligar o JavaScript e sair da conta, `curl`, navegador Atlas | Não fala | O Ctrl+U é o mais fácil para quem não é técnico | ✔️ Batem |

### De onde vem
- **[livro]** cap. 3: o caso do app em React invisível, os 6 tipos de conteúdo que o robô não lê, as 4 soluções (SSR, SSG, pré-renderização, renderização dinâmica), cloaking, testes (desligar JavaScript, `curl`, Atlas), canonical no `<head>`, schema no código do servidor, markdown para IAs. Anotações em `02 Estudo/03 - Cap 3 - Parte tecnica.md`.
- **[vídeo]** páginas para IA num subdomínio, em Next.js ou Astro. Anotações em `02 Estudo/09`.
- **[pesquisa]** a Murmur anuncia "página sem depender de JavaScript" (site da Murmur, 09/12/2026).
- **[Claude]** a tabela de plataformas, widgets e PDF, o Ctrl+U e o caminho no Chrome, o passo a passo de correção dos pedaços, o alerta sobre o subdomínio, refazer o site, registro, tempo e o que um agente consegue automatizar.
