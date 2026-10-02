# O formato OKF v0.2

**OKF** (*Open Knowledge Format*) é o formato em que cada unidade de conhecimento é escrita.

A regra que o define cabe numa linha:

> **Uma página que não declara o que a derrubaria não entra.**

## O frontmatter é fonte, não metadado

Dele saem os portões de CI, o grafo que o console desenha e as contagens de reputação. Não é
descrição do arquivo: **é o arquivo**.

| campo | para quê |
|---|---|
| `type` | a classe — `Claim`, `Pattern`, `Decision`, `Project`, `Identity`, `Reputation` |
| `status` | `proposto` até alguém **que não a escreveu** admiti-la |
| `sources[]` | de onde vem, com **endereço alcançável** e autor |
| `relations` | ligações **tipadas** |
| `refutes` | **o que derrubaria esta página.** Sem isto, o portão reprova |
| `generated` | qual modelo escreveu, e quando |

## As relações, e por que são tipadas

| tipo | o que afirma |
|---|---|
| `extends` | esta página se apoia naquela |
| `converges` | duas rotas independentes chegaram ao mesmo lugar |
| `corrects` | esta página conserta aquela |
| `contradicts` | **as duas não podem estar certas** |

São elas que o grafo desenha — 420 arestas, com **cor por tipo**, porque *estender* e *contradizer*
não são a mesma ligação. A última é a mais valiosa e a que a maioria dos sistemas de conhecimento
não tem, porque ela **obriga alguém a decidir**.

## Como é uma condição de queda de verdade

Ruim (é um desejo):

> *"Esta página pode estar incompleta e deve ser revisada periodicamente."*

Boa (tem número, prazo e procedimento):

> *"Esta página cai se um portão desta casa for mostrado reprovando apenas trabalho correto ao longo
> de ≥20 execuções — isto é, se a taxa de verdadeiros-positivos for zero."*

> *"Esta página cai se, numa amostra de ≥50 afirmações classificadas por dois revisores cegos
> independentes, a concordância entre eles ficar abaixo do acaso."*

## As amostras

Seis páginas reais, no repositório — spoiler, não o corpus:

| | página |
|---|---|
| 01 | [a tese: conhecimento que não pode cair](https://github.com/poliorketike/dokimasia/blob/main/okf/01-tese-conhecimento-refutavel.md) |
| 02 | [a lei do portão, e a etimologia que a sustenta](https://github.com/poliorketike/dokimasia/blob/main/okf/02-lei-do-portao.md) |
| 03 | [as cinco classes epistêmicas](https://github.com/poliorketike/dokimasia/blob/main/okf/03-classes-epistemicas.md) |
| 04 | [o experimento, e o que ele não verificou](https://github.com/poliorketike/dokimasia/blob/main/okf/04-o-experimento.md) |
| 05 | [a convergência informacional](https://github.com/poliorketike/dokimasia/blob/main/okf/05-convergencia-informacional.md) |
| 06 | [φιλομαθής ↔ φιλοπράκτωρ](https://github.com/poliorketike/dokimasia/blob/main/okf/06-filomathes-filopraktor.md) |

---

**Ver também** · [A tese](A-tese) · [As cinco classes](As-cinco-classes-epistemicas) · [Os portões](Os-portoes)
