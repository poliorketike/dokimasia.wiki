# O grafo da memória

<img src="https://raw.githubusercontent.com/poliorketike/dokimasia/main/av/grafo.gif" width="100%" alt="o grafo girando, com a água correndo">

*Modo operacional — sem o campo e sem o baralho, só a grade atrás. O desenho ganha 128 px de lado.*

É o que o vídeo mostra, e o maior módulo visual do console.

| | |
|---|---|
| páginas | **203** |
| ligações **tipadas** | **420** |
| ilhadas | 27 |
| **fantasmas** | **24** |

## A regra que vale para o módulo inteiro

> **Nenhum movimento sem significado.** Se algo se mexe nesta tela, há uma medida por trás; se não
> há medida, a figura fica parada.

É a mesma regra do sintetizador do console — a onda só ondula com áudio real. Aqui ela custa caro e
vale mais: **um grafo animado é extremamente convincente**, e um grafo animado sem referente é a
forma mais barata de mentir com cara de medição.

## Os fantasmas

24 **alvos citados que não existem** neste repositório. Eles aparecem num medidor próprio, contados
na cara.

A alternativa seria desenhá-los como pontas soltas — e ponta solta sugere um nó que não existe. A
outra alternativa seria escondê-los, e aí o grafo diria que o corpus está mais íntegro do que está.

**Contar o que falta é mais informativo que desenhar bonito o que sobra.**

## A cena: uma leitura, três consumidores

```
reino/ (203 páginas OKF)
   │  verbum reino grafo --json
   ▼
Grafo { nós, arestas tipadas, ilhadas, fantasmas }
   │  dispor3d — layout por forças em 3D, semente fixa
   ▼
cena : Memo  ──┬──► o desenho       (12 paths, 2 geometrias)
               ├──► o campo de fluxo (grade 48×48 das arestas)
               └──► a partitura      (grau · nível · posição · profundidade)
```

**A cena é um memo só, e os três consumidores leem dela.** Isso não é organização: é portão. Antes
havia duas contas do mesmo enquadramento — uma dentro do `viewBox`, outra fora — que precisavam
concordar sem nada que as obrigasse.

> Duas fontes para o mesmo número é a próxima divergência esperando acontecer.

O som estar em fase com o desenho é **consequência de lerem o mesmo memo**, não de alguém ter
copiado um valor para o outro lado.

## O enquadramento

Centro na **mediana**, raio no **percentil 94**:

- a **média** é puxada por uma dúzia de páginas periféricas e desloca o quadro de onde está a massa;
- o **máximo** faz o miolo ocupar metade do quadro — foi o defeito original, com o grafo do tamanho
  de um selo numa janela vazia.

Teste mede: **0 de 203 nós ficam fora** do quadro com o zoom em 100%.

## O que o desenho não afirma

**A disposição dos pontos não é semântica.** O layout é por forças com semente fixa: duas páginas
próximas na tela **não são "parecidas"** — é equilíbrio de molas.

O que afirma relação é a **aresta**, e ela é tipada. A semente é fixa justamente para a figura ser
a mesma a cada carga e dar para comparar.

---

**Ver também** · [As duas geometrias](As-duas-geometrias) · [A água e o campo de fluxo](A-agua-e-o-campo-de-fluxo) · [A sonificação](A-sonificacao)
