# Raio-X: plano de construção

> Escrito em 16/12/2026. O porquê de cada escolha está no [desenho do bot](Bot%20de%20metricas%20-%20desenho.md).
> **[teste]** é o que medimos em 16/12/2026. As outras marcas seguem a legenda do arquivo `00` da pasta 05.

## O que já está decidido
- **Robô próprio, no navegador do nosso computador, sem login** [sócio, 16/12/2026; André entende que é este o caminho aprovado].
- **40 perguntas** por Raio-X [sócio].
- **Tela caprichada**, com as skills de design que o sócio passou e o Awwwards como referência [sócio].

## O que o teste mostrou [teste]
Um Chrome vazio, sem login, uma janela nova por pergunta. Perguntas sobre dentista em Moema.

| IA | Resultado |
|---|---|
| **ChatGPT** | **Funciona.** 9 perguntas respondidas com nomes, endereços e notas. Duas travaram na primeira vez e responderam ao repetir. Cada uma leva uns 33 segundos, contando abrir e fechar |
| **Gemini** | **Instável sem login.** De 5 tentativas, 3 passaram de 2 minutos sem resposta. Das 2 que responderam, uma disse que estava sem busca na internet e não indicou ninguém |
| **Google** (resumo de IA) | **Bloqueou na primeira pergunta**, com "Não sou um robô". Paramos ali |

**Limites do teste:** foram poucas perguntas, num dia só. Ainda não rodamos 40 seguidas. Não sabemos se as travadas do ChatGPT foram freio por repetição ou lentidão.

**A medição faz sentido:** uma mesma clínica apareceu em 6 das 9 respostas do ChatGPT, e outras cinco em 3. Para a mesma pergunta, ChatGPT e Gemini indicaram listas **sem nenhum nome em comum**. Isso reforça medir cada IA separada.

## O que muda no plano
1. **O Raio-X tem duas opções, escolhidas na primeira tela** [André, 16/12/2026]:

| | Grátis, neste computador | DataForSEO |
|---|---|---|
| IAs | Só o ChatGPT, pelo robô | ChatGPT, Gemini e Google |
| Tempo (40 perguntas) | 25 a 30 minutos | Poucos minutos, a confirmar. Na fila lenta, até 45 |
| Custo | R$ 0 | Uns R$ 2,60. Na fila lenta, uns R$ 0,80 |
| Precisa de | Computador ligado e alguém por perto | Conta com saldo (US$ 1 grátis, depois recarga mínima de US$ 50) |

2. **A DataForSEO ainda não foi testada.** Falta ver a qualidade em português, se responde como visitante sem login e o tempo real. Ela só aceita o país, não a cidade.
3. **A nota muda.** "Em quantas IAs aparece" (20 pontos) só entra quando houver mais de uma IA. Até lá, a tela mostra os números separados e **não** mostra a nota de 0 a 100.

---

## As 4 peças
| Peça | O que faz | Onde roda |
|---|---|---|
| **1. Leitor de sites** | Abre o site do cliente e os dos concorrentes e dá a nota de 1 a 5 (Diagnóstico 3) | Nosso computador |
| **2. Robô** | Faz as 40 perguntas no ChatGPT e guarda a resposta inteira, as fontes e o print | Nosso computador |
| **3. Leitor de respostas** | Uma IA lê cada resposta e marca quem apareceu, quem foi recomendado e como falam dele | Na conta que já temos (Claude Code ou Codex/ChatGPT), sem API. Gasta do limite do plano. Testado pelo Codex em 16/12/2026: 8 respostas em 25 s, 41 de 41 nomes copiados certo; falta conferir a classificação com uma pessoa. Chave de API só quando virar produto para outras pessoas |
| **4. Tela** | A caixa para colar os sites, o andamento e a comparação | Nosso computador. Depois, o resultado pode ir para a Vercel, **com senha** |

**Regras do robô:**
- uma janela limpa por pergunta, sem login;
- travou, repete até 2 vezes. Se não responder, marca "sem resposta" e **não conta como ausência**;
- respondeu sem pesquisar na internet: marca à parte;
- apareceu "não sou um robô": para e chama uma pessoa. Não tenta passar;
- os dados do cliente ficam fora deste repositório, que é público. O código do robô vai num repositório **privado**.

## O visual
### O que o vídeo ensina ([AI LABS](https://www.youtube.com/watch?v=Ysr7oNDajJI), 24/08/2026)
Ele testa 7 pacotes de skills. A ideia central: toda IA desenha sempre do mesmo jeito, e a skill tira ela desse padrão. O fluxo que se repete é **construir com uma skill de direção, animar com outra e revisar com uma terceira**, corrigindo até passar. É um vídeo com patrocínio, que vende a comunidade do canal, mas as 7 skills são gratuitas.

### O pacote do sócio ([MengTo/Skills](https://github.com/MengTo/Skills))
São 301 skills, licença MIT. A maioria é de 3D, jogos e vídeo. Usamos só o que serve, porque instalar tudo atrapalha a IA na hora de escolher.

| Etapa | Skill | De quem | Para quê |
|---|---|---|---|
| Direção | `light-mode-paper-technical` | Meng To | Papel claro, linhas técnicas e uma cor de destaque. Cara de laudo, que combina com Raio-X e é fácil de ler |
| Guarda | `no-ai-design-slop` | Meng To | Tira o "jeito de IA": enfeite sem função, número inventado |
| Animação | `animate` e `emil-design-eng` | Emil Kowalski | Botão, andamento e entrada dos números. O vídeo diz que brilham em tela de uso |
| Revisão | `better-interface`, `better-layout` e as outras `better-*` | Jakub Krehel | Alinhamento, leitura, cores, celular |

**`build-awwwards-quality-sites` fica para o site da empresa**, não para esta ferramenta: ela é feita para página de venda com rolagem e animação grande. Ponto a favor: a própria skill exige que o texto continue visível sem JavaScript, que é o que a IA precisa para ler [livro, cap. 3].

Antes de instalar, ler cada skill inteira. Só entram as da tabela.

### As telas
O Raio-X fica no repositório privado [andrev06s/raio-x](https://github.com/andrev06s/raio-x), com o passo a passo para instalar. Desde 17/12/2026, abertas pelo servidor local, o **modo grátis roda de verdade**: lê os sites, pergunta ao ChatGPT sem login num Chrome limpo e lê as respostas pela conta do ChatGPT (Codex), sem API. A DataForSEO continua desligada até existir a senha da API. Com `?modelo` no fim do endereço, as telas voltam a mostrar os dados inventados, para apresentar sem rodar nada.

- **Como abrir:** dois cliques em `Abrir Raio-X.cmd` (no Mac, `Abrir Raio-X.command`). O atalho baixa a versão mais nova e abre o navegador.
- **Visual (17/12/2026):** tela inicial com um boneco de partículas que acompanha o exame: lê os sites, pergunta, espera quando o ChatGPT pede a verificação e ganha uma auréola no fim. O resto segue o mesmo visual escuro, com animações.
- **Os exames ficam só no computador de quem rodou**, fora do GitHub, porque têm dados das empresas.
- **Teste de 17/12/2026** (3 clínicas de Curitiba, 3 perguntas): as 3 responderam de primeira, de 20 a 25 s cada, e a leitura levou uns 15 s. Nenhuma das 3 clínicas apareceu. Antes, uma pergunta travou duas vezes sem resposta: o robô agora desiste em 35 s e repete.
- **A página do ChatGPT sem login mudou** e não marca mais onde está a resposta. O robô agora acha a resposta pelo texto que vem depois da pergunta.
- **Ainda não medido:** se está no Bing e no Google. A linha de endereço e telefone só confere se estão escritos no site, não se são iguais em todo lugar.

1. **Entrada:** site do cliente, de 1 a 3 concorrentes, bairro e cidade. Depois, a lista das 40 perguntas para conferir e editar.
2. **Andamento:** pergunta atual, quantas faltam e quem já apareceu. Como leva meia hora, dá para sair e voltar.
3. **Resultado:** quem aparece mais; as perguntas em que só o concorrente apareceu, com a resposta da IA na íntegra; as fontes; a nota do site; os 3 primeiros consertos.

---

## Ordem de construção
| # | Entrega | Pronto quando |
|---|---|---|
| 1 | **Robô com 40 perguntas no ChatGPT** | Roda as 40 seguidas e diz quantas responderam. É o maior risco, por isso vem primeiro |
| 2 | **Leitor de respostas** | Bate com a leitura de uma pessoa em 20 respostas |
| 3 | **Leitor de sites** | A nota bate com a conferência na mão em 3 sites |
| 4 | **As 3 telas** | Um sócio usa sem ajuda |
| 5 | **Raio-X de uma empresa real** | Repetido em 3 dias diferentes, como pede o livro |

## Falta decidir
- [ ] Empresa e concorrente do primeiro Raio-X, com os sites e o bairro.
- [ ] Nome e cores da marca. Sem isso, a tela sai com visual provisório.
- [ ] Teste pequeno da DataForSEO (umas 5 perguntas em cada IA) antes de rodar as 40.
