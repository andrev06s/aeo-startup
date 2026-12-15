# Diagnóstico, passo 3: revisão técnica do site

> Origem de cada parte: **[livro]** livro de AEO · **[vídeo]** vídeo da Murmur · **[pesquisa]** pesquisa na web · **[Claude]** conhecimento geral ou sugestão, não veio do material. Legenda completa no arquivo `00`.

## Para que serve [livro]
Conferir se os **robôs das IAs conseguem entrar no site da empresa e ler o que está lá**.

Se o robô do ChatGPT é bloqueado ou encontra uma página vazia, a empresa não é citada, por melhor que seja o conteúdo. O livro chama isso de "encanamento": **primeiro garantir que a água passa, depois cuidar do resto**.

O técnico é só a base: o livro diz que uns 15% do resultado vêm de dentro do site e 85% de fora. Mas sem a base, o resto rende muito menos.

## Quando fazer
- No **mês 1**, junto com a lista de perguntas e a foto do "antes", e **antes de produzir conteúdo** [livro].
- De novo **a cada 3 meses** (o livro faz o relatório de prontidão trimestral [livro]), ou sempre que o site mudar: site novo, troca de plataforma, nova hospedagem [Claude].

## Quanto tempo [Claude, estimativa]
**30 a 60 minutos por site**, só com ferramentas grátis. Conferir quase tudo dá para fazer só com o endereço do site (dá para virar agente). Corrigir precisa dos acessos abaixo.

## O que pedir ao cliente (para corrigir) [Claude]
- Acesso ao painel do site, ou o contato de quem fez o site.
- Acesso ao domínio e ao Cloudflare (ou à hospedagem), se tiver.
- Google Search Console e Bing Webmaster Tools (se não tiver, a gente cria com o login dele).
- Acesso de gerente no Google Meu Negócio e nos perfis do setor (ex.: Doctoralia, iFood).

---

## A lista: 6 itens

### 1. Liberar os robôs das IAs
**Por quê:** se o site proíbe a entrada, a IA não lê nada dele [livro].

**Como conferir:**
- Abrir `site-da-empresa.com.br/robots.txt` no navegador (é o arquivo de regras para robôs) [livro].
- Procurar `Disallow` para estes nomes [livro]:

| Empresa | Robôs |
|---|---|
| OpenAI (ChatGPT) | GPTBot, OAI-SearchBot, ChatGPT-User |
| Anthropic (Claude) | ClaudeBot, Claude-SearchBot, Claude-User |
| Perplexity | PerplexityBot, Perplexity-User |
| Microsoft (Copilot) e base do ChatGPT | Bingbot |
| Google | Googlebot (a linha `Google-Extended` só decide se o conteúdo treina o Gemini, não tira da busca) |

- Se o site usa **Cloudflare**, conferir em *Security → Settings* os controles **Search, Agent e Training** (desde setembro de 2026; antes era "Block AI Bots") [pesquisa, blog do Cloudflare]. Às vezes está bloqueado e o dono nem sabe. Passo a passo em [Etapa 2 - Arrumar a parte tecnica.md](Etapa%202%20-%20Arrumar%20a%20parte%20tecnica.md).
- Ver também se não há **CAPTCHA ou antibot agressivo** na entrada do site: bloqueia as IAs junto [livro].

**Como corrigir:**
- Tirar os bloqueios do robots.txt e liberar os robôs de busca e de usuário no Cloudflare. **Nunca usar "Block" no Training do Cloudflare**: bloqueia também o Google e o Bing [pesquisa].
- **Para negócio pequeno, liberar todos**, inclusive os de treino: a empresa quer ser conhecida [Claude], e o livro alerta que bloquear o treino pode fazer as próximas versões das IAs saberem menos dela [livro].

### 2. O texto aparece sem precisar "carregar" o site
**Por quê:** site feito como aplicativo em React (e alguns criadores de site com IA [Claude]) chega **vazio** para o robô e só mostra o texto depois de rodar o JavaScript no navegador. Os robôs das IAs quase não rodam JavaScript [livro].

**Como conferir:**
- Abrir a página, apertar **Ctrl+U** (ver o código) e procurar uma frase do site, como o endereço ou o nome de um serviço. Achou: ok. Código quase vazio: problema [Claude].
- Ou desligar o JavaScript no navegador e recarregar: o que sobrar é o que a IA vê [livro].
- Para quem usa terminal: `curl -s -A "GPTBot/1.0" https://site-da-empresa.com.br` [livro]
- Conferir se tem **informação importante só dentro de imagem** (preço, serviços, horário num banner). A IA não lê imagem [livro].
- Conferir se tem conteúdo que **só aparece depois de clicar** (abas, botões "ver mais", calculadoras) ou **atrás de login** [livro].

**Como corrigir:**
- Pedir para o site entregar a página já pronta (renderização no servidor ou páginas estáticas) [livro]. Muitas plataformas têm essa opção [Claude].
- Pior caso: **refazer o site** numa plataforma que entregue o texto direto. A maioria dos sites não chega nisso [Claude].
- Passar para texto tudo que está só em imagem [livro].

### 3. O site está no Bing e no Google
**Por quê:** o **ChatGPT e o Copilot buscam pelo Bing**. Site que não está no Bing quase não aparece no ChatGPT [livro]. O Google alimenta o resumo de IA e o Gemini [livro].

**Como conferir:**
- Pesquisar `site:site-da-empresa.com.br` no **bing.com** e no **google.com**. Se aparece pouca coisa ou nada, está mal indexado [Claude].
- Ver se existe um **sitemap** (`site-da-empresa.com.br/sitemap.xml`) e se ele está citado no robots.txt [livro].
- No **Search Console**, em **Configurações → IA generativa da Pesquisa**: tem que estar em **"incluir"**, que é o padrão. Em "excluir", o site some do resumo de IA e do Modo IA do Google [pesquisa, ajuda do Google, 11/12/2026].
- Ver se a empresa **já tem perfil no ChatGPT** (Business Hub) e se alguém da empresa já reivindicou [pesquisa, OpenAI, beta desde 10/11/2026].

**Como corrigir:**
- Cadastrar o site no **Google Search Console** e no **Bing Webmaster Tools** (grátis; o Bing importa direto do Search Console) e enviar o sitemap [Claude].
- Ligar o **IndexNow** (no WordPress é um plugin): avisa o Bing na hora que uma página muda [livro].
- Reivindicar o **perfil da empresa no ChatGPT** e preencher os dados iguais aos do site. Não garante aparecer mais (a OpenAI diz isso), mas dá os números oficiais de menções e cliques. Ainda não sabemos se vale no Brasil: testar [pesquisa + Claude].

### 4. As "etiquetas" no código (schema) [livro, salvo onde marcado]
**Por quê:** é um resumo organizado, escondido no código, dizendo **quem é a empresa, endereço, horário, serviços e perguntas frequentes**. A IA lê como texto e entende mais rápido e sem confusão. Site pequeno quase nunca tem [Claude].

**Como conferir:**
- Testar a página no **Teste de pesquisa aprimorada do Google** (search.google.com/test/rich-results) ou no **validator.schema.org**.

**Como corrigir:**
- Colocar, no mínimo:
  - **Organization ou LocalBusiness** (ou o tipo específico, ex.: `Dentist` [Claude]) com nome, endereço, telefone, horário e o campo **`sameAs`** apontando para Instagram, Google Meu Negócio, Doctoralia etc. Esse campo diz à IA que todos esses perfis são **a mesma empresa**.
  - **FAQPage** nas páginas com perguntas frequentes.
- Escrever o nome da empresa **exatamente igual** em todo lugar (o livro tem caso de IA que entendeu o nome errado por causa de um detalhe na escrita).

**Para não prometer demais** [artigo, Mark Williams-Cook, mai/2026]: o schema **não é alavanca de citação na IA**. No teste dele, a IA leu um schema inventado como texto comum. Um estudo da Ahrefs com 1.885 páginas não viu diferença na citação. Para o que o schema serve: **dizer quem é quem**. O caso mais promissor é justamente o do negócio pequeno, com nome parecido com o de outras empresas e sem painel no Google ("Clínica Sorriso" existe em centenas de cidades). O Google diz o mesmo: não existe schema especial para IA [artigo, Google].

### 5. Nome, endereço e telefone escritos e iguais em todo lugar
**Por quê:** quando cada lugar diz uma coisa, a IA desconfia e prefere citar quem tem informação coerente [livro].

**Como conferir:**
- No site: nome, endereço, telefone, horário, serviços e preço (se a empresa divulga) **escritos em texto** [livro].
- Comparar com **Google Meu Negócio, Doctoralia (ou o perfil do setor), Instagram, Facebook e outros cadastros**. Tem que ser tudo igual: mesma grafia do nome, mesmo número, mesmo endereço [livro; os exemplos brasileiros são Claude].
- **Os atributos também** (horário de sábado, convênios, estacionamento, acessibilidade, público que atende): estão escritos em algum lugar? Quando a pessoa refina a pergunta ("e que atenda sábado?"), só fica na resposta quem escreveu aquele detalhe [Vasco, estudo 12].
- **Instagram:** conta **profissional e pública**, com a opção de aparecer nos buscadores ligada (Configurações → Privacidade). Desde 10/07/2025 os posts dessas contas podem aparecer no Google, e a opção vem ligada por padrão [pesquisa].

**Como corrigir:**
- Escolher a versão oficial e atualizar todos os lugares. Anotar a versão oficial na pasta do cliente [Claude].
- Montar a **ficha de atributos** da empresa (ver a Referência, "A fábrica") e escrever cada atributo no site, no Perfil da Empresa no Google e nos cadastros [Claude].

### 6. Site rápido e bom no celular
**Por quê:** o robô que busca na hora da pergunta tem poucos segundos, porque tem alguém esperando a resposta. Site lento perde a citação para o concorrente mais rápido [livro].

**Como conferir:**
- Testar no **PageSpeed Insights** (pagespeed.web.dev), versão celular [Claude].
- Meta do livro: o servidor começar a responder em **menos de 200 ms**; acima de 500 ms é alerta [livro].

**Como corrigir:**
- Imagens mais leves, hospedagem melhor ou CDN (o Cloudflare grátis já ajuda), tirar o que pesa e não serve [Claude; CDN e compressão também estão no livro].

---

## Extras (sites com blog ou muitas páginas) [livro]
- **Datas coerentes:** a data de "atualizado em" na página, no código e no sitemap tem que bater. Site que marca "atualizado ontem" em tudo ensina a IA a não confiar nas datas.
- **Página inteira numa URL só:** artigo dividido em várias páginas vira pedaços sem contexto.
- **llms.txt (opcional):** um arquivo com o resumo do site para as IAs. Barato de fazer, mas sozinho não muda o resultado. **O Google diz que a busca dele não usa esse arquivo**, que "nem ajuda nem atrapalha" [artigo, Google]. Fazer só se sobrar tempo, sem prometer nada.

---

## Como dar a nota
Cada um dos 6 itens recebe uma nota [Claude]:
- **5** = tudo certo
- **3** = funciona, mas com falhas
- **1** = quebrado ou inexistente

A **nota técnica** é a média dos 6. Pelo livro (relatório de prontidão, de 1 a 5) [livro]:
- **Abaixo de 3:** tem problema que bloqueia. **Corrigir antes de investir em conteúdo.**
- **3 a 3,9:** corrigir os itens mais fracos e já começar o conteúdo.
- **4 ou mais:** base boa, foco total em conteúdo e no trabalho fora do site.

## O que entregar ao cliente [Claude]
Uma página só, dentro do Raio-X do diagnóstico:
1. A nota técnica (ex.: 2,5 de 5).
2. O que está quebrado, em linguagem simples (ex.: "o ChatGPT está proibido de entrar no seu site").
3. O que a gente vai corrigir e em quanto tempo.

## O que dá para automatizar [Claude]
- **Conferir:** quase tudo, só com o endereço do site (robots.txt, código da página, schema, sitemap, velocidade, dados escritos). Dá para montar um agente que faz em minutos e já sugere a nota.
- **Corrigir:** precisa dos acessos do cliente (site, Cloudflare, Search Console, Bing, Google Meu Negócio) e às vezes de quem fez o site. Não é 100% automático.

## Comparação das fontes
✔️ batem · ➕ uma fonte acrescenta algo · ⚠️ divergem · ❓ só uma fonte fala (não confirmado)

| Tema | Livro | Vídeo (e site da Murmur) | Claude e pesquisa | Situação |
|---|---|---|---|---|
| Peso do técnico | É a base; ~15% do resultado, 85% vem de fora do site | Testou llms.txt, schema e sitemap sozinhos e quase nada mudou; mas é "fundação obrigatória" | Concordo | ✔️ Batem: obrigatório, mas sozinho não traz resultado. Não vender só isso |
| llms.txt | Criar agora, esforço baixo; não é padrão oficial | Sozinho não muda a resposta | Google (2026): a busca dele não usa; "nem ajuda nem atrapalha" [artigo] | ⚠️ Desce para **opcional** |
| Página que chega vazia (JavaScript) | O maior culpado; renderizar no servidor | Montar as páginas para IA numa ferramenta moderna (Next.js, Astro), num **subdomínio**, sem brigar com o site velho; a Murmur anuncia "página sem depender de JavaScript" | Eu tinha citado o Wix por engano (ele entrega a página pronta); o problema é site feito como app em React e alguns criadores com IA | ➕ O vídeo dá uma alternativa a "refazer o site": o subdomínio |
| Sitemap | lastmod correto e citado no robots.txt | As páginas para IA podem ficar fora do menu, mas têm que estar no sitemap | Muitas páginas fora do menu feitas em massa podem ser punidas pelo Google como página artificial (o livro também rebaixa página de modelo com só a cidade trocada) | ⚠️ Usar com cuidado: cada página com informação própria de verdade |
| Schema | Ajuda de forma indireta; sem prova de efeito direto | Faz, mas sozinho não muda | Mark Williams-Cook: não é alavanca de citação; serve para dizer quem é quem. Google: não há schema especial para IA [artigo] | ✔️ Batem: base barata, sem promessa |
| Controles novos | Não fala | Não fala | Search Console: controle "IA generativa da Pesquisa" (padrão "incluir"). ChatGPT: perfil da empresa no Business Hub [pesquisa] | ➕ Entram na conferência do item 3 |
| Bing e IndexNow | O Bing alimenta o ChatGPT; IndexNow avisa na hora | Não fala | Concordo | ❓ Só o livro |
| Velocidade | Menos de 200 ms; o robô ao vivo tem poucos segundos | Não fala | Concordo | ❓ Só o livro |
| Nome, endereço e telefone iguais | Sim, principalmente em negócio local (caps. 6 e 7) | Não fala; a Murmur foca em conteúdo | É onde negócio local mais ganha | ➕ Nosso diferencial no local |
| Robôs bloqueados | Primeira coisa a conferir | "Liberar robôs" está na base técnica da Murmur | O Cloudflare mudou as regras em set/2026 [pesquisa] | ✔️ Batem |

**Resumo:** livro e vídeo concordam que o técnico é obrigatório mas não traz resultado sozinho. O vídeo acrescenta um caminho prático (subdomínio com páginas novas) quando o site do cliente é ruim. Bing, velocidade e dados iguais em todo lugar só aparecem no livro: o último é justamente onde negócio local tem mais a ganhar e onde a Murmur não atua.

## De onde vem
- **[livro]** cap. 3 (robôs, robots.txt, JavaScript, imagem, schema, Bing e IndexNow, velocidade, datas, llms.txt, 15% dentro / 85% fora) e cap. 5 (relatório de prontidão de 1 a 5). Anotações em `02 Estudo/03 - Cap 3 - Parte tecnica.md`.
- **[pesquisa]** controles do Cloudflare desde 15/09/2026 (blog do Cloudflare); controle de IA generativa do Search Console e Business Hub do ChatGPT (páginas do Google e da OpenAI, lidas em 11/12/2026).
- **[artigo]** guia do Google para os recursos de IA da busca (llms.txt, schema) e Mark Williams-Cook sobre schema (mai/2026). Detalhes em `02 Estudo/10 - Audios do socio e 7 artigos.md`.
- **[Claude]** tempo, acessos, teste do Ctrl+U, busca `site:`, PageSpeed, notas 5/3/1, formato da entrega e automação.
