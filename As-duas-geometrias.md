# As duas geometrias

<img src="https://raw.githubusercontent.com/poliorketike/dokimasia/main/av/poincare.gif" width="100%" alt="o disco hiperbólico em movimento">

*As arestas são geodésicas, e a corrente corre por dentro delas — por isso curva junto.*

## Euclidiana

Projeção em perspectiva fraca (`f = 900/(900+z)`). Distância na tela é distância no espaço.

Girar muda a leitura: o raio de cada ponto carrega **duas** coisas — o grau da página e a
proximidade da câmera. Sem a segunda, girar não mudaria nada e a terceira dimensão seria enfeite.

## Disco de Poincaré

O mesmo grafo em geometria hiperbólica.

| elemento | fórmula | por quê |
|---|---|---|
| posição | **ρ = tanh(κ·d/2)** | o horizonte (ρ=1) está a **distância infinita**: nenhum ponto o alcança |
| aresta | **arco ortogonal ao horizonte** | no modelo, **a reta é esse arco** |
| raio do ponto | × **(1−ρ²)** | o fator conforme: sem ele é um círculo com bolinhas iguais, que é desenho e não modelo |

### Por que serve a este corpus

Numa estrutura hierárquica, o número de páginas cresce **exponencialmente** com a distância ao
centro. É exatamente isso que a geometria hiperbólica acomoda sem amontoar: o centro ganha área
para ser lido, e a periferia comprime contra a borda em vez de sair do quadro.

É o argumento de Lamping, Rao & Pirolli (CHI 1995) para hierarquias — aplicado a um corpus que
cresce por `extends`.

### O botão "retas" existe de propósito

Desenhar segmentos retos no disco mostraria **distâncias que o modelo não afirma**. Quem quiser ver
a diferença tem de poder vê-la — por isso o botão alterna entre `⌒ geodésicas` e `— retas`, e o
título do botão diz qual das duas é a do modelo.

### Medido

| κ | ρ máximo | nós fora do horizonte |
|---|---|---|
| 0,5 | 0,267 | 0 de 203 |
| 2,2 (padrão) | 0,834 | 0 de 203 |
| 3,2 | 0,941 | 0 de 203 |

Um detalhe que cai de graça: **o centro do arco geodésico fica sempre fora do disco**, logo o trecho
interno é sempre menor que meia volta — o `large-arc` do SVG é zero por construção, não por ajuste.

---

**Ver também** · [O grafo da memória](O-grafo-da-memoria) · [Referências](Referencias)
