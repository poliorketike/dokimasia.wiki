# A água e o campo de fluxo

## A água: o que corre nos túneis

Cada ligação é um **túnel** com água correndo dentro, **do nó mais central para o mais periférico**
— a direção vem de uma busca em largura a partir do nó de maior grau de cada componente.

Não é enfeite: **se a corrente corresse em qualquer direção, estaria afirmando algo falso sobre a
estrutura.**

| camada | o que é | custo |
|---|---|---|
| `.rio-tubo` | um `path`, todas as arestas, traço largo e parado — a parede | 0 animações |
| `.agua.g0..g4` | cinco `path`, agrupados por **nível no BFS**, com fases defasadas | 5 animações |
| `.cachoeira` | um `path`, um filete por nó, altura = raio desenhado do ponto | 1 animação |
| `.corrente` | o braço do ponto escolhido, mais denso e rápido | 1 animação |

### O erro que ensinou a forma

A primeira versão usava **um gradiente animado em espaço de usuário**. Era baratíssimo e estava
**errado**: o que passava era uma **onda plana atravessando a tela**, não corrente dentro das
arestas. O operador viu antes de mim.

A saída não foi voltar às 420 animações. **O pontilhado do SVG reinicia a cada `M`** — um `path`
com centenas de subcaminhos, com `stroke-dashoffset` animado, dá um fluxo independente por aresta
com **uma animação só**.

A velocidade do pontilhado é **constante**, então aresta curta é percorrida mais depressa que aresta
longa. Isso é o certo: velocidade constante é o que uma corrente tem. Normalizar por comprimento
faria todo pulso chegar junto, que é a física errada.

## O campo de fluxo

**Referência**: [`23x2/generative-flow-field`](https://github.com/23x2/generative-flow-field) (MIT,
Perlin + WebGL 2). Também avaliado e **não** adotado:
[`emooney/fluid-sim`](https://github.com/emooney/fluid-sim) — Navier–Stokes estável de Jos Stam.

**Por que o flow field e não o solver**: o solver é mais bonito e simula um fluido **que não é o
nosso dado** — ele responderia a brush e gravidade, não ao grafo. O flow field encaixa porque o
campo vetorial é um *parâmetro*, e aqui esse parâmetro pode ser a própria estrutura.

### As três diferenças deliberadas

1. **O campo não é só ruído.** Cada aresta deposita a própria direção numa grade de **48×48** (oito
   amostras por aresta); o ruído entra a 26% como perturbação. A partícula corre **pelos túneis**.
   Um flow field puramente de ruído seria lindo e **diria algo falso**: que há movimento onde não há
   ligação.
2. **Canvas 2D com grade, não WebGL por vértice.** Com a direção pré-somada, cada passo custa uma
   leitura O(1) — sem shader, sem worker, sem dependência.
3. **A curva avança, não é refeita.** A referência re-traça a curva inteira a cada quadro (no
   shader). Aqui a curva é uma **fila**: ganha um ponto na cabeça e perde um na cauda. O corpo fica
   onde estava — **zero salto** — e o custo cai de ~50 avaliações do campo por traço para uma.

### Por que φ

Duas sequências precisam ficar espalhadas sem nunca se alinharem: **onde cada traço nasce** e
**quando ele renasce**.

- **aleatório agrupa** — há aglomerados por acaso;
- **uniforme bate** — todos renascem juntos de tempos em tempos, e isso é **piscar com período**.

A parte fracionária dos múltiplos de **φ** é a sequência de **menor discrepância** possível em uma
dimensão, e o **ângulo áureo** faz o mesmo no disco — é a filotaxia do girassol. Mais 12% da vida em
cada ponta com `smoothstep`, para renascer não ser pisca-pisca com outro nome.

> **Sobre 142857**: é o período de 1/7, e a propriedade bonita dele (os múltiplos são rotações dos
> mesmos dígitos) é sobre **representação decimal**, não sobre distribuição. Para espalhar fases não
> acrescenta nada que "dividir por 7" já não faça — e dividir igual é justamente o que causa o
> batimento. **φ sim, 142857 não**, e fica dito por quê.

### A falha que mais custou

O campo ficou **invisível por três rodadas de medição**. O laço guarda o instante do quadro anterior
num `Cell` que começa em `f64::NAN`; o primeiro `dt` é NaN, `mul_add` propaga, e o relógio fica
**NaN para sempre**. Todo ângulo vira NaN, todo `line_to` vira NaN, e o canvas desenha **330 traços
invisíveis sem erro nenhum**.

A versão anterior sobrevivia **por acidente** (`f64::min` devolve o operando que não é NaN).
Acidente não é portão. A guarda hoje é explícita — e entrou o teste que faltava: comparar
`toDataURL` do canvas em dois instantes. *"Isto está se mexendo?"* perguntado à máquina em vez de ao
olho.

## O rastro, e o alfa

O **alfa** é o quarto canal de cada pixel: 0 é vidro, 1 é tinta.

| modo | o que faz | fração opaca medida |
|---|---|---|
| `○ sobre o campo` | nada por baixo: a janela continua translúcida | **0,002** |
| `◉ véu` | azul-noite a 55%: o canvas vira câmara e o grafo flutua | **1,000** |

Na versão de partículas o rastro era um retângulo translúcido pintado por cima a cada quadro — e
isso **empilha** opacidade: em meio segundo o vidro virava parede.

---

**Ver também** · [O custo, medido](O-custo-medido) · [A sonificação](A-sonificacao)
