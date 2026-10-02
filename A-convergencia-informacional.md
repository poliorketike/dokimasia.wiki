# A convergência informacional

> **Conhecimento, ao contrário de trabalho, não se divide em partes.**

## O problema, com a conta

Um módulo complexo tem **30 tarefas**. Cada uma exige **entender a anatomia** antes de poder operar:
onde as coisas estão, o que depende do quê, qual invariante não pode ser quebrada.

Chame esse custo de **C** — digamos duas horas e dezenas de milhares de tokens. A execução em si,
depois de entendida a anatomia, é curta: minutos. Chame-a de **E**.

| estratégia | custo |
|---|---|
| **leque ingênuo** — 30 agentes, cada um lê tudo | `30·(C + E)` → **60 horas só de compreensão** |
| **convergência** — um lê, os outros operam | `C + A + 30·(E + ε)` |

Onde **A** é o custo de escrever a anatomia e **ε** é o que cada operador ainda paga para ler o
artefato em vez da fonte inteira.

A convergência paga quando:

```
(N − 1)·C  >  A  +  N·ε
```

Com C em horas, A em dezenas de minutos e ε em minutos, o ponto de equilíbrio cai em **N ≈ 2**.
É por isso que a prática aparece cedo e não só em escala: **a partir de duas tarefas sobre o mesmo
terreno, reler o terreno já é desperdício.**

Paralelizar a **execução** faz sentido. Paralelizar a **compreensão** é pagar N vezes por um bem que
não é rival.

## O custo de entrada, medido

O número que torna isso concreto nem é o da anatomia — é o do **simples ato de entrar**. Medido em
`~/.claude/projects/*/*.jsonl`, primeiro turno com contabilidade de uso de cada sessão:

| | |
|---|---|
| sessões | **2.333** |
| contexto no **primeiro turno**, antes de qualquer trabalho útil | mediana **28.671** tokens · p90 **68.565** |
| somado em todas as sessões | **84,0 M tokens** — 55,1 M novos, 28,9 M de cache |
| fração lida de cache no primeiro turno | **34%** |

**84 milhões de tokens gastos apenas para começar.** E isso é o **piso**: a anatomia do módulo vem
depois, por cima.

A direção do último número é o que importa: o cache resolve a repetição **dentro** de uma sessão;
**entre** sessões, dois terços são pagos de novo. É exatamente o vão que a convergência cobre.

## O risco, que é o lado difícil

> **A convergência troca custo por falha correlacionada.**

O leque ingênuo tem uma virtude acidental: **trinta leitores independentes discordam**. A divergência
entre eles é um código de correção de erro que ninguém projetou.

Um leitor e trinta executores não têm isso. **Se a anatomia estiver errada, os trinta erram igual,
na mesma direção, e com confiança.**

Esta é a mesma classe de falha do [gargalo 4](Os-seis-gargalos) — *revisores todos da mesma família
de modelo* — num nível diferente. **Não é analogia: é a mesma estrutura.** Reduzir a diversidade de
leitura reduz o custo e reduz a detecção, e os dois caem juntos.

## Os quatro portões que a doutrina exige

Sem estes, a convergência é só economia com risco escondido.

1. **A anatomia passa por dokimasía.** É uma página como qualquer outra: declara `sources` com
   endereço alcançável e declara `refutes` — *o que mostraria que ela está errada*.
2. **Quem escreveu a anatomia não a aprova.** Lei 2, sem exceção para artefato de processo.
3. **O operador tem o dever de divergir.** Se a anatomia disser que o arquivo está em X e ele não
   estiver, **a tarefa para** e a anatomia é contestada. Operador que contorna silenciosamente o
   erro do mapa destrói o único sensor que a doutrina tem.
4. **Uma tarefa de controle, lida da fonte.** Pelo menos uma das N é executada **sem** a anatomia,
   por quem leu o original. Se as duas convergirem, a compressão é fiel; se divergirem, o custo
   economizado era dívida.

O quarto é o que impede a doutrina de ser inverificável. Custa um C extra — e é exatamente o preço
de saber se os outros N−1 estavam certos.

## O que esta página não afirma

- **Não afirma que a convergência foi medida aqui.** O *custo de entrada* foi (84,0 M tokens, 2.333
  sessões). O *ganho* da convergência, não.
- **Não afirma que a anatomia substitui a fonte.** É compressão com perda, e o portão 4 existe
  porque toda compressão com perda perde alguma coisa — a pergunta aberta é *o quê*.
- **Não afirma que paralelizar é ruim.** Afirma que paralelizar a *compreensão* é desperdício.

**A condição de queda**: esta página cai se, num módulo com ≥10 tarefas, a execução a partir da
anatomia produzir **mais** defeitos por tarefa do que a execução com leitura integral da fonte —
medido por revisão cega, com o mesmo gabarito nos dois braços.

---

**Ver também** · [Κατάσκοπος · Ἀνατομή · Ἔργα](Kataskopos-Anatome-Erga) · [O eixo das disposições](O-eixo-das-disposicoes) · [Os seis gargalos](Os-seis-gargalos)
