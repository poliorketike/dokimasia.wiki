# φιλομαθής ↔ φιλοπράκτωρ — el eje de las disposiciones

🌐 [PT](O-eixo-das-disposicoes) · [EN](The-axis-of-dispositions-EN) · **ES** · [中文](禀性之轴-ZH)

> ⚠️ **Nota etimológica, debida antes del argumento.**
> `φιλομαθής` está atestiguado y es clásico — Platón lo usa en la *República*.
> **`φιλοπράκτωρ` no es un compuesto griego atestiguado**: es un neologismo moderno. `πράκτωρ` existe
> (*el que hace, el ejecutor*), y `φιλοπράγμων` existe pero tiende al peyorativo (*entrometido*). Lo
> atestiguado para «amante del trabajo» es `φιλόπονος`. Mantenemos `φιλοπράκτωρ` por precisión
> semántica — queremos *el que ama ejecutar*, no *el que ama entrometerse* — y lo **marcamos como
> composición moderna donde aparece**. Un nombre bonito con etimología inventada sería exactamente el
> defecto que esta casa existe para atrapar.

## Qué no son

**No son capas.** Las cuatro capas son *actos* que cambian el estado del mundo. Estas dos son
**adjetivos** — literalmente, en griego — y un adjetivo califica a *quien opera*, no a lo operado.

**No son agentes.** Ningún miembro de esta casa es solo uno de los dos.

## La tensión, productiva en ambos sentidos

| sola | qué pasa |
|---|---|
| **φιλομαθής** sin φιλοπράκτωρ | investigación infinita. El cerco nunca termina; la muralla se estudia hasta caerse sola |
| **φιλοπράκτωρ** sin φιλομαθής | ejecución sobre un mapa no examinado. Son los treinta agentes errando en la misma dirección |

La tensión **no se resuelve eligiendo un lado**. Se resuelve institucionalmente, y todo el pipeline es
esa resolución:

```
                    φιλομαθής ──────────────────────► φιλοπράκτωρ

ΠΟΛΙΟΡΚΗΤΙΚΟΣ    ████████████████░░░░░░░░░░░░░░░░     estratégico y táctico
  ΚΑΤΑΣΚΟΠΟΣ     ██████████████████████░░░░░░░░░░     el máximo de φιλομαθής
    ΑΝΑΤΟΜΗ      ░░░░░░ ◄── la bisagra ──► ░░░░░░     donde uno se vuelve el otro
      ΕΡΓΑ       ░░░░░░░░░░░░██████████████████████   el máximo de φιλοπράκτωρ
    ΒΑΣΙΛΕΙΑ     ████████░░░░░░░░░░░░░░████████████   admitir es juzgar y decidir
      ΦΑΝΗΣ      ████████████████████████████████████ revelar sirve a los dos
```

**La ἀνατομή es la bisagra**: el único artefacto cuya función es *convertir una disposición en la
otra*. Por eso pasa por dokimasía como cualquier página, y por eso el operador tiene **deber de
divergir**.

Y por eso **la orquestación no es una fase**: durante lo operacional, quien orquesta sigue siendo
φιλομαθής — lee lo que los operadores devuelven, y es esa lectura la que detecta la anatomía
equivocada antes de que treinta obras suban torcidas.

## La razón, medida

Sobre 58.337 llamadas a herramientas. El clasificador está declarado, para quien quiera rehacer la
cuenta: `Read`, `Grep`, `Glob`, `WebFetch`, `WebSearch` cuentan como leer; `Edit`, `Write`,
`NotebookEdit` como actuar; `Bash` se clasifica por el verbo inicial.

| | leer | actuar | razón |
|---|---:|---:|---|
| herramientas inequívocas | 8.380 | 6.363 | **1,32 : 1** — lee un poco más de lo que hace |
| con `Bash` (43.595 llamadas) | 13.834 | 44.503 | **0,31 : 1** — tres actos por cada lectura |
| por sesión (≥20 llamadas, n=96) | | | mediana **13 %** de lectura · p90 **46 %** |

### La discrepancia es el hallazgo

Las dos líneas discrepan por **4,3×**. Mirar *qué hace Bash* deshace la lectura fácil: el **18 %** de
todo lo que ejecuta es **medir y probar** (`cargo test`, `playwright`, `--check`, `wc -l`).

**Casi un quinto de toda la acción de esta casa es medición.** Y medir no es ni aprender ni hacer: es
el tercer gesto, el del gnomon.

> Las dos disposiciones son un par; el par necesita una bisagra para no volverse oscilación.
> La bisagra es la **medida** — y por eso **ΠΑΛΑΜΗΔΗΣ está en la cintura de la pirámide**, junto al
> método, y no en la base con los actos.

La casa es **φιλοπράκτωρ en la superficie y gnomónica por dentro.**

## Lo que esta medida no dice

- **No dice que la razón sea la correcta.** 0,31:1 puede ser disciplina o puede ser prisa.
- **No dice que leer sea mejor que actuar.** Una casa con 3:1 a favor de la lectura sería φιλομαθής
  enferma — el cerco que nunca termina.
- **El clasificador de `Bash` es tosco.** Queda como **limitación declarada**, no como ruido escondido.

**La condición de caída**: esta página cae si, en una muestra de ≥40 sesiones clasificadas por revisión
ciega en «entregó» / «no entregó», la distribución de la razón es indistinguible entre los grupos.

---

**Ver también** · [La convergencia informacional](La-convergencia-informacional-ES)
