# Diagnóstico, passo 1: lista de perguntas

> Origem de cada parte: **[livro]** livro de AEO · **[vídeo]** vídeo da Murmur · **[pesquisa]** pesquisa na web · **[Claude]** conhecimento geral ou sugestão, não veio do material. Legenda completa no arquivo `00`.

## Para que serve
A lista é o **conjunto fixo de perguntas que o público da empresa faria para uma IA**. Ela é a **régua de todo o serviço** [Claude, a partir do método do livro]:
- no **passo 2 (foto do "antes")**, é com ela que medimos onde a empresa aparece hoje;
- em **todo relatório mensal**, repetimos as mesmas perguntas para mostrar o quanto melhorou [livro];
- ela também diz **onde trabalhar**: as perguntas em que a empresa não aparece viram páginas, avaliações e presença fora do site.

Se a lista for ruim (perguntas que ninguém faz, ou que mudam todo mês), o diagnóstico e os relatórios perdem o valor.

## Por que a gente monta (e não baixa pronta)
- As IAs **não divulgam o que as pessoas perguntam**. Não existe um "SEMrush de GEO" com o volume de cada pergunta [vídeo].
- A Profound vende uma estimativa ("Prompt Volumes"), mas só no plano enterprise, de dezenas de milhares de dólares por ano [pesquisa, site e preços da Profound, dez/2026].
- Então a lista é montada juntando fontes reais.

## Quando fazer [Claude]
- No **mês 1**, antes da foto do "antes".
- Depois disso ela **fica congelada**. Só se acrescentam perguntas (ex.: a empresa lançou um serviço novo), nunca se apagam ou se reescrevem as antigas. Mudar a lista quebra a comparação com o "antes" (o livro manda repetir sempre as mesmas perguntas [livro]).

## Quanto tempo [Claude, estimativa]
- **Com o molde do nicho pronto:** 30 a 60 minutos por cliente (ou minutos, com o agente).
- **Sem molde (nicho novo):** 2 a 3 horas, e o resultado vira o molde daquele nicho.

---

## O que pedir ao cliente [Claude]
Uma "ficha do cliente", na conversa de começo:
1. **Serviços que oferece**, marcando os que dão mais dinheiro (é onde a lista vai pesar mais).
2. **Bairros e cidades** que atende.
3. **Diferenciais:** convênios, horário estendido, estacionamento, atendimento infantil, parcelamento, etc.
4. **Os 3 a 5 concorrentes** que ele considera mais fortes.
5. **As dúvidas que a recepção ou o vendedor mais ouvem** antes de alguém fechar. Vale conversar 10 minutos com quem atende.
6. **Conversas de WhatsApp exportadas** (as últimas semanas), **com autorização por escrito**. Por causa da LGPD, tirar nomes, telefones e dados de saúde antes de usar.
7. **Acesso ao Google Search Console**, se tiver.

---

## De onde tirar as perguntas (da mais forte para a mais fraca) [Claude]
1. **O próprio cliente** (recepção, vendedor, WhatsApp). São as dúvidas reais do público, e costumam ser as mesmas que as pessoas fazem para as IAs.
   - **Método com IA** [especialistas, estudo 13 (Kevin), adaptado por Claude]:
     1. Exportar as conversas do **WhatsApp da empresa** dos últimos meses.
     2. Tirar nome, telefone e qualquer dado pessoal.
     3. Subir numa IA e perguntar: o que mais perguntam antes de marcar? Quais os medos e as dúvidas? O que faz desistir? Que palavras usam?

     Saem perguntas que nenhuma ferramenta de palavra-chave mostra. As perguntas feitas à IA são, em média, **5 vezes mais longas** que as palavras-chave, porque a pessoa conta a situação dela.
   - ⚠️ **LGPD:** conversa de clínica tem **dado de saúde** (sensível). Só com autorização do cliente, sem dados pessoais e numa IA que não treina com os dados. Não guardar a conversa bruta [Claude].
2. **Google Search Console do cliente:** as buscas longas que já trazem gente ao site ("qual o melhor…", "quanto custa…", "vale a pena…").
3. **Google:** o quadro "As pessoas também perguntam" e as sugestões que aparecem enquanto se digita.
4. **A própria IA:** perguntar "que perguntas alguém faria ao procurar [serviço] em [bairro]?". As sugestões de próxima pergunta que ela mostra também servem.
5. **Onde o público conversa:** avaliações no Google (inclusive dos concorrentes), Reclame Aqui, grupos de Facebook do bairro, Reddit, comentários no YouTube e no Instagram.
6. **Os concorrentes:** as perguntas frequentes dos sites deles e as páginas de comparação.

---

## Como escrever as perguntas

### Do jeito que a pessoa fala com a IA [livro]
Frase longa, com contexto, em linguagem do dia a dia. Não é palavra-chave de Google.
- Ruim: "dentista Moema implante"
- Bom: "qual o melhor dentista em Moema para fazer implante, que aceite convênio?"

### Sem o nome da empresa [Claude]
A pergunta **não cita a marca do cliente**. Queremos saber se a IA **lembra dela sozinha**.
(As perguntas sobre a marca ficam num bloco separado, veja abaixo.)

### Os 3 tipos de pergunta [livro; os pesos são Claude]
| Tipo | Exemplo | Para que serve | Peso sugerido |
|---|---|---|---|
| **De indicação** | "qual a melhor clínica de clareamento em Moema?" | É a que traz cliente: a IA escolhe quem indicar | **~50%** da lista |
| **Comparativa** | "clareamento a laser ou de moldeira, qual é melhor?" | Mostra quem a IA usa como referência no assunto | ~20% |
| **Que tira dúvida** | "clareamento estraga o dente?" | Constrói autoridade; quem é citado aqui tende a ser lembrado na indicação | ~30% |

O livro manda cobrir os três tipos (informativa, comparativa e de compra) [livro]; os pesos são sugestão nossa [Claude].

### Cada pergunta escrita de 3 jeitos [livro]
Jeitos diferentes de perguntar trazem empresas diferentes, então cada pergunta tem pelo menos 3 versões:
- A: "qual o melhor dentista em Moema para implante?"
- B: "me indica um dentista bom em Moema que faça implante"
- C: "preciso fazer um implante e moro em Moema, qual clínica você recomenda?"

### Versões "com quem pergunta" [especialistas, estudo 13 (Steve), adaptado por Claude]
O ChatGPT e o Gemini **sabem quem é o usuário** (memória e histórico) e procuram respostas que combinem com essa pessoa. Por isso, nos serviços principais, incluir versões com o **perfil de quem pergunta**:
- "dentista em Moema para quem **tem muito medo**"
- "dentista que atende **idoso** com dificuldade de locomoção em Moema"
- "dentista em Moema bom com **criança**"

Usar só perfis que a empresa atende bem de verdade. Eles viram páginas próprias na Etapa 3.

### Perguntas de refinamento (a conversa afunila) [Vasco, estudo 12, adaptado por Claude]
Na vida real, a pessoa não faz uma pergunta só. Ela pergunta, lê e **refina**: "e que atenda sábado?", "e que aceite Amil?", "e que tenha estacionamento?". A cada refinamento, **só fica quem escreveu aquele detalhe** em algum lugar.

**Na medição:** para as 5 a 10 perguntas de indicação mais importantes, fazer na mesma conversa 2 ou 3 refinamentos com os atributos que a empresa tem, e anotar se ela continua na resposta.

**Na entrega:** cada atributo que derruba a empresa vira tarefa: escrever o atributo no site, no Perfil da Empresa no Google e nos cadastros (ver a "ficha de atributos" na Referência).

### Perguntas "perto de mim" [Claude]
Muita gente pergunta "dentista perto de mim". A resposta depende de onde a pessoa está, então essas perguntas são medidas com a localização certa (veja o passo 2; a Murmur mede com IP de celular da cidade [vídeo]). Incluir algumas, marcadas na coluna "local".

---

## Tamanho e organização
- **25 a 50 perguntas por cliente** (cada uma com 3 versões) [livro]. Referências: a Murmur usa umas 40 no diagnóstico grátis; o case da Visio tinha 135 [pesquisa, site da Murmur].
- **Agrupar por tema** [livro], normalmente um grupo por serviço (implante, clareamento, ortodontia, emergência…) [Claude]. Mais perguntas nos serviços que dão mais dinheiro [Claude].
- **Prioridade** em cada pergunta (alta, média, baixa), pelo valor do serviço para o cliente [Claude].

### Perguntas de controle (5 a 10) [livro]
- Servem para separar o que **nós** mudamos do que **a IA** mudou: se as perguntas normais mexeram e as de controle não, a mudança foi nossa; se todas mexeram juntas, foi a IA que se atualizou.
- O livro usa perguntas em que a marca já aparece há pelo menos 3 rodadas. No começo o cliente quase nunca aparece, então **escolhemos as de controle depois da foto do "antes"**: as perguntas cuja resposta veio igual nas 3 rodadas [Claude].

### Bloco separado: perguntas sobre a marca (3 a 5) [Claude, inspirado no livro]
Não entram na conta de "% que aparece". Servem para ver **o que a IA fala da empresa** e se fala certo (o livro manda acompanhar as frases que a IA usa sobre a marca [livro]):
- "o que você sabe sobre a [nome da clínica] de Moema?"
- "a [nome da clínica] é confiável?"
- "[nome da clínica] ou [concorrente]: qual é melhor?"

Se a IA erra endereço, preço ou serviço, ou fala mal, isso vira tarefa no plano.

---

## Formato da entrega (planilha) [Claude]
Uma linha por pergunta:

| Coluna | Exemplo |
|---|---|
| ID (fixo, nunca muda) | IMP-03 |
| Grupo (serviço) | Implante |
| Tipo | Indicação |
| Prioridade | Alta |
| Versão A | qual o melhor dentista em Moema para implante? |
| Versão B | me indica um dentista bom em Moema que faça implante |
| Versão C | preciso fazer um implante e moro em Moema, qual clínica você recomenda? |
| Local ("perto de mim") | Não |
| Controle | (preenche depois do passo 2) |
| Fonte | Recepção |

O **ID fixo** é o que permite comparar mês a mês.

## Aprovação [Claude]
- O cliente **lê e aprova a lista** antes da foto do "antes". Isso combina expectativa: "é nessas perguntas que vamos trabalhar e medir".
- Depois de aprovada, **congela**. Mudar a lista quebra a comparação com o "antes".

---

## O molde por nicho (o pulo do gato) [Claude]
Em negócio local, as perguntas seguem quase sempre o mesmo formato. Então, para cada nicho, a gente faz **um molde uma vez** e reaproveita em todo cliente daquele nicho, trocando o serviço e o bairro e completando com as dúvidas reais da recepção.

**Isso deixa a entrega barata, rápida e igual para todo cliente.**

### Formatos que se repetem
- "melhor [serviço] em [bairro/cidade]"
- "me indica um [profissional] bom em [bairro] para [situação]"
- "quanto custa [serviço] em [cidade]?"
- "[serviço] que aceita [convênio] em [bairro]"
- "[opção A] ou [opção B], qual é melhor para [situação]?"
- "vale a pena fazer [serviço]?"
- "[serviço] dói? quanto tempo dura?"
- "[profissional] que atende [sábado / à noite / emergência] em [bairro]"
- "[profissional] perto de mim"
- "[serviço ou produto] para [Natal / Dia das Mães / Black Friday] em [cidade]", nos nichos com data forte. A resposta da IA muda quando a pessoa cita a data [vídeo]
- "[clínica X] **avaliações**" / "[serviço] em [bairro] **vale a pena**?" e "**alternativa** a [concorrente grande]". Junto com "melhor", "top" e "x ou y", são os modificadores que a Ahrefs usa para achar as perguntas em que o concorrente aparece e a empresa não [Ahrefs, estudo 11]

**O "filtro da IA"** [Ahrefs, estudo 11]: para cada pergunta de **tirar dúvida**, buscar no Google. Se o resumo de IA já responde tudo, ninguém vai clicar. **O objetivo nessa pergunta muda: ter o nome da empresa dentro da resposta**, não o clique. 99,9% das buscas que geram resumo de IA são informativas.

### Exemplo: molde "dentista" (preenchido para uma clínica em Moema)
| Grupo | Tipo | Pergunta (versão A) |
|---|---|---|
| Implante | Indicação | qual o melhor dentista em Moema para implante? |
| Implante | Tira dúvida | quanto custa um implante dentário em São Paulo? |
| Implante | Comparativa | implante ou prótese móvel, qual vale mais a pena? |
| Clareamento | Indicação | onde fazer clareamento dental bom em Moema? |
| Clareamento | Comparativa | clareamento a laser ou de moldeira, qual é melhor? |
| Clareamento | Tira dúvida | clareamento estraga o dente? |
| Ortodontia | Indicação | qual ortodontista em Moema você recomenda para aparelho invisível? |
| Ortodontia | Comparativa | aparelho invisível ou aparelho fixo, qual escolher? |
| Emergência | Indicação | dentista de emergência aberto no sábado em Moema |
| Convênio | Indicação | dentista em Moema que aceita [convênio] |
| Geral | Indicação | qual a melhor clínica odontológica de Moema? |
| Geral | Local | dentista perto de mim |

Cada nicho novo (estética, advocacia, pet, restaurante…) ganha o seu molde. Os moldes podem ficar numa subpasta "Moldes por nicho" quando tivermos o segundo.

---

## O agente que monta a lista [Claude]
Dá para automatizar quase tudo; a revisão final é humana.

**Entra:**
- o molde do nicho;
- a ficha do cliente (serviços, bairros, diferenciais, concorrentes);
- as conversas de WhatsApp já anonimizadas;
- a exportação do Search Console (se tiver).

**O agente faz:**
1. tira as dúvidas reais das conversas e do Search Console;
2. agrupa por serviço e tira repetidas;
3. preenche o molde com os serviços e bairros do cliente;
4. junta as dúvidas reais que o molde não cobre;
5. escreve as 3 versões de cada pergunta;
6. classifica tipo e prioridade e confere o peso (~50% indicação);
7. gera a planilha no formato acima.

**Depois:** a gente revisa (corta pergunta que ninguém faria, ajusta o português) e o cliente aprova.

---

## Erros comuns
- Perguntas curtas, do jeito do Google ("dentista Moema") [livro].
- Escrever cada pergunta de um jeito só [livro].
- Colocar o nome da empresa nas perguntas normais [Claude].
- Só perguntas que tiram dúvida, sem as de indicação (que são as que trazem cliente) [Claude].
- Inventar perguntas que o público não faz, só porque a empresa quer aparecer nelas [Claude].
- Mudar ou reescrever a lista depois de aprovada [Claude].
- Usar conversas de WhatsApp sem autorização ou sem tirar os dados pessoais [Claude].
- Para outro país: traduzir ao pé da letra. A pergunta tem que estar do jeito que **as pessoas de lá** falam [Claude].

## Comparação das fontes
✔️ batem · ➕ uma fonte acrescenta algo · ⚠️ divergem · ❓ só uma fonte fala (não confirmado)

| Tema | Livro | Vídeo (e site da Murmur) | Claude e pesquisa | Situação |
|---|---|---|---|---|
| De onde tirar as perguntas | Perguntas conversacionais | "A linguagem de quem pergunta" | Especialistas da Ahrefs (estudo 13): das conversas reais de venda e suporte, analisadas por IA | ➕ **Método novo:** o WhatsApp da empresa, com cuidado de LGPD |
| Perfil de quem pergunta | Não fala | Não fala | Steve (estudo 13): a IA sabe quem é o usuário; conteúdo por perfil | ➕ Versões "com quem pergunta" |
| Refinamento | Não fala | Capilaridade (detalhes por prato, por dia) | Vasco (estudo 12): a conversa afunila e só fica quem escreveu o detalhe | ➕ Medir 2 ou 3 refinamentos nas perguntas principais |
| Escrever como se fala | Perguntas conversacionais e longas | "As pessoas perguntam em frase, não em palavra-chave"; a Murmur usa "a linguagem de quem pergunta" | Concordo. Pew (EUA, mar/2025): busca de 10 palavras ou mais gera resumo de IA no Google em 53% das vezes, contra 8% nas de 1 ou 2 palavras; busca que começa com pergunta, em 60% [artigo] | ✔️ Batem, e o dado da Pew confirma |
| Quantas perguntas | 25 a 50 no monitoramento padrão; mínimo de 25 a 30 por grupo de tema | "Olhar 500 perguntas acerta mais que olhar 100"; diagnóstico grátis com ~40; cases com 134 e 135 | Para negócio local, 25 a 50 dá conta no começo | ⚠️ O vídeo pede mais volume. **Decisão:** começar com 25 a 50 e aumentar quando o cliente crescer |
| Dá para saber o volume de cada pergunta? | Não trata | Não existe "SEMrush de GEO"; cita um "Search Console do ChatGPT" recém-lançado, que não conferimos | A Profound vende uma estimativa, só no plano caro [pesquisa] | ✔️ Na prática, não dá. ❓ Conferir esse "Search Console do ChatGPT" |
| De onde vêm as perguntas | Não detalha | A Murmur lê o site e estuda o setor; o 80/20 do vídeo é listar as ~50 perguntas importantes do cliente | Começar pelas dúvidas reais da recepção e do WhatsApp | ➕ Juntamos as duas coisas: estudo do setor + dúvidas reais do cliente |
| Variar e repetir | Pelo menos 3 formas de perguntar; a mesma pergunta traz fontes diferentes a cada vez | Perguntando de novo, o 1º lugar muda em 3 de cada 10 respostas (estudo da Murmur) [pesquisa] | Concordo | ✔️ Batem |
| Organização | Grupos de tema | Etiquetas por B2B/B2C, região e setor | Grupo por serviço + prioridade | ✔️ Mesma ideia |
| Perguntas de controle | 5 a 10 | Não fala | Faz sentido; no começo, escolher depois da foto do "antes" | ❓ Só o livro |
| Perguntas de época | Não fala | A resposta muda quando a pessoa põe "Black Friday" ou "Natal" na pergunta | Vale para nichos com data forte (loja, restaurante, estética) | ➕ Ideia do vídeo, já colocada no molde |

**Resumo:** o método de montar a lista é o do livro, e o vídeo confirma quase tudo. A diferença é o volume: o vídeo defende muito mais perguntas. O que é nosso: usar as dúvidas reais do cliente e o molde por nicho.

## De onde vem
- **[livro]** cap. 5: perguntas conversacionais, 3 tipos, 3 formas de perguntar, grupos de tema, 25-50 perguntas, perguntas de controle, arquivo de frases sobre a marca. Anotações em `02 Estudo/05 - Cap 5 - Medicao.md`.
- **[vídeo]** não existe ferramenta de volume de perguntas; medir com IP local. Anotações em `02 Estudo/09 - Video - Como fazer GEO do jeito certo (Murmur).md`.
- **[pesquisa]** site da Murmur (diagnóstico com ~40 perguntas, case da Visio com 135) e site/preços da Profound (dez/2026).
- **[Claude]** ficha do cliente, fontes das perguntas, pesos dos tipos, molde por nicho, planilha, agente, LGPD.
- **[Ahrefs]** modificadores e "filtro da IA" (estudo 11). **[especialistas]** perguntas tiradas das conversas e versões por perfil (estudo 13). **[Vasco]** perguntas de refinamento (estudo 12). Anotações em `02 Estudo/11`, `12` e `13`.
