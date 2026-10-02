# φιλομαθής ↔ φιλοπράκτωρ — o eixo das disposições

> ⚠️ **Nota etimológica, devida antes do argumento.**
> `φιλομαθής` é **atestado e clássico** — Platão o usa na *República*.
> **`φιλοπράκτωρ` não é um composto grego atestado**: é neologismo moderno. `πράκτωρ` existe (*o que
> faz, o executor*; também *o cobrador*), e `φιλοπράγμων` existe mas tende ao pejorativo
> (*intrometido*). O atestado para "amante do trabalho" é `φιλόπονος` — daí João Filopono.
> Mantemos `φιλοπράκτωρ` por precisão semântica — queremos *o que ama executar*, não *o que ama se
> intrometer* — e **marcamos como composição moderna onde ela aparece**. Nome bonito com etimologia
> inventada seria exatamente o defeito que esta casa existe para pegar.

## O que elas não são

**Não são camadas.** As quatro camadas são *atos* que mudam o estado do mundo. Estas duas são
**adjetivos** — em grego, literalmente — e adjetivo qualifica *quem opera*, não o que é operado.

**Não são agentes.** Nenhum membro da casa é só um dos dois. O batedor que não quisesse entregar
nada jamais fecharia a anatomia; o operador que não quisesse entender nada executaria o mapa errado
com confiança.

## A tensão, que é produtiva nos dois sentidos

| sozinha | o que acontece |
|---|---|
| **φιλομαθής** sem φιλοπράκτωρ | pesquisa infinita. O cerco nunca termina; a muralha é estudada até ruir sozinha |
| **φιλοπράκτωρ** sem φιλομαθής | execução sobre mapa não examinado. São os trinta agentes errando na mesma direção |

A tensão **não se resolve escolhendo um lado**. Resolve-se institucionalmente — e o pipeline
inteiro é essa resolução:

```
                    φιλομαθής ──────────────────────► φιλοπράκτωρ

ΠΟΛΙΟΡΚΗΤΙΚΟΣ    ████████████████░░░░░░░░░░░░░░░░     estratégico e tático
  ΚΑΤΑΣΚΟΠΟΣ     ██████████████████████░░░░░░░░░░     o máximo de φιλομαθής
    ΑΝΑΤΟΜΗ      ░░░░░░░ ◄── a dobradiça ──► ░░░░     onde um vira o outro
      ΕΡΓΑ       ░░░░░░░░░░░░██████████████████████   o máximo de φιλοπράκτωρ
    ΒΑΣΙΛΕΙΑ     ████████░░░░░░░░░░░░░░████████████   admitir é julgar e decidir
      ΦΑΝΗΣ      ████████████████████████████████████ revelar serve aos dois
```

**A ἀνατομή é a dobradiça**: o único artefato da casa cuja função é *converter uma disposição na
outra*. Tudo que o batedor aprendeu entra nela como aprendizado e sai como instrução. Por isso ela
passa por dokimasía como qualquer página, e por isso o operador tem **dever de divergir**.

E por isso a **orquestração não é uma fase**: durante o operacional, quem orquestra continua
φιλομαθής — lê o que os operadores devolvem, e é essa leitura que detecta a anatomia errada antes
que as trinta obras subam tortas.

## A razão, medida

Se as disposições são reais, deixam rastro. O rastro é a proporção entre **ler** e **agir** nas
58.337 chamadas de ferramenta registradas.

O classificador está declarado, para quem quiser refazer a conta: `Read`, `Grep`, `Glob`,
`WebFetch`, `WebSearch` contam como ler; `Edit`, `Write`, `NotebookEdit` contam como agir; `Bash` é
classificado pelo verbo inicial.

| | ler | agir | razão |
|---|---:|---:|---|
| ferramentas inequívocas | 8.380 | 6.363 | **1,32 : 1** — lê um pouco mais do que faz |
| com `Bash` (43.595 chamadas) | 13.834 | 44.503 | **0,31 : 1** — três atos para cada leitura |
| por sessão (≥20 chamadas, n=96) | | | mediana **13%** de leitura · p90 **46%** |

### A discordância é o achado

As duas linhas discordam por **4,3×**. Entre ferramentas de arquivo a casa é levemente φιλομαθής;
com `Bash`, fortemente φιλοπράκτωρ. Mas olhar *o que o Bash faz* desfaz a leitura fácil:

| o que o `Bash` executa | fatia |
|---|---:|
| **medir e testar** — `cargo test`, `playwright`, `--check`, `wc -l` | **18%** |
| construir | 3% |
| `git` que escreve | 2% |
| o resto | 77% |

**Quase um quinto de toda a ação desta casa é medição.** E medir não é nem aprender nem fazer: é o
terceiro gesto, o do gnômon.

> As duas disposições são um par; o par precisa de uma dobradiça para não virar oscilação.
> A dobradiça é a **medida** — e é por isso que **ΠΑΛΑΜΗΔΗΣ está na cintura da pirâmide**, ao lado
> do método, e não na base com os atos.

A casa é **φιλοπράκτωρ na superfície e gnomônica por dentro**.

## O que esta medida não diz

- **Não diz que a razão está certa.** 0,31:1 pode ser disciplina ou pode ser pressa, e esta página
  não tem como distinguir.
- **Não diz que ler é melhor que agir.** Uma casa com 3:1 a favor da leitura seria φιλομαθής doente
  — o cerco que nunca termina.
- **O classificador de `Bash` é grosseiro.** Lê o verbo inicial, e um `cargo test` conta como ação
  quando é, na verdade, medição. Os 18% corrigem parte disso; o resto fica como **limitação
  declarada**, não como ruído escondido.

**A condição de queda**: esta página cai se, numa amostra de ≥40 sessões classificadas por revisão
cega em "entregou" / "não entregou", a distribuição da razão for indistinguível entre os grupos.
Nesse caso a tensão seria real como vocabulário e irrelevante como instrumento.

---

**Ver também** · [A convergência informacional](A-convergencia-informacional) · [Κατάσκοπος · Ἀνατομή · Ἔργα](Kataskopos-Anatome-Erga) · [O dueto](O-dueto)
