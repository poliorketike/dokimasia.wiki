# O custo, medido

Toda otimização aqui tem antes e depois, medidos com `Performance.getMetrics` → `TaskDuration`,
viewport 1680×1050, mesma máquina, **versões servidas lado a lado**.

| versão | girar (40 passos) | 3 s parado |
|---|---:|---:|
| original — fragmento recriado por `pointermove`, 620 animações | **1.341 ms** | **333 ms** |
| memo + 12 `path` + gradiente único | 224 ms | 92 ms |
| túneis e pulso | 253 ms | 110 ms |
| fluxo por tubo + cachoeiras | 249 ms | 74 ms |
| + campo de partículas (700, com rastro) | 259 ms | 82 ms |
| + campo de traços longos, escala 1,0, 6 oitavas | 474 ms | 362 ms |
| **+ repartição, 4 oitavas, `renderScale` 0,55** | **403 ms** | **273 ms** |
| água parada (nada é redesenhado) | — | **61 ms** |

## De onde veio o ganho

1. **A projeção virou memo** e os atributos ficaram reativos um a um: girar **patcha** o DOM em vez
   de reconstruí-lo. Era isto que custava — o painel recriava **1.652 elementos por quadro**.
2. **420 arestas viraram 12 `path`** — um por tipo de relação e banda de profundidade. O tipo
   continua tendo cor e a profundidade continua tendo opacidade; **saiu a repetição, não a
   informação**.
3. **620 animações viraram 7.** O pontilhado que reinicia por subcaminho é o truque que paga tudo.
4. **Vizinhos pré-calculados.** A versão anterior clonava o vetor de 420 arestas para dentro de cada
   um dos 203 pontos e o varria a cada clique: **85 mil comparações por seleção**, para uma pergunta
   que um conjunto responde em O(1).
5. **O campo usa grade, não varredura.** Depositar as arestas custa por mudança de câmera; ler custa
   O(1) por partícula.

**Parar a água corta 77% do custo em repouso** — `animation-play-state: paused` não repinta. O botão
não é estética: é um **interruptor de carga**.

## O pulso: o medidor que mede a si mesmo

Duas ondas na coluna do grafo, e **elas não medem a mesma coisa**:

- **o quadro** é medida de **custo**: tempo entre quadros consecutivos, com a linha fina do
  orçamento de 60 Hz (16,7 ms). Subir é ruim.
- **o rio** é medida da **arte**: frequência lida do `animation-duration` computado; ligações acesas
  contadas nos `M` do `d` que o traço desenha. Quando o som está ligado, vira o buffer do analisador.

**Nada aqui é constante repetida.** Se o `@keyframes` mudar e o medidor não for atualizado, **o
medidor acompanha em vez de mentir**.

### Três cuidados que eram defeito em potencial

- **Um laço de `requestAnimationFrame` só**, com trava thread-local — senão o medidor passaria a
  medir a si mesmo. E ele **espera** enquanto nunca viu o canvas, encerrando só quando ele some
  depois de ter existido (era o defeito do F5: o canvas ainda não existia no quadro seguinte à
  montagem, e o laço desistia levando junto o campo de fluxo).
- **Texto reescrito 4× por segundo**, não a 60 Hz, pela mesma razão.
- **`Performance` no web-sys**: `Date::now` tem passo de 1 ms e quantizaria um quadro de 16,7 ms em
  16 ou 17 — num medidor de custo isso é a medida inteira.

## O custo de entrada das sessões

Outra medida, de outra natureza — e a que sustenta
[a convergência informacional](A-convergencia-informacional):

| | |
|---|---|
| sessões com contabilidade de uso | **2.333** |
| contexto no **primeiro turno**, antes de qualquer trabalho útil | mediana **28.671** tokens · p90 **68.565** |
| somado | **84,0 M tokens** |
| fração lida de cache nesse primeiro turno | **34%** |

**84 milhões de tokens apenas para começar** — e isso é o piso, não a anatomia do problema.

---

**Ver também** · [O grafo da memória](O-grafo-da-memoria) · [A convergência informacional](A-convergencia-informacional)
