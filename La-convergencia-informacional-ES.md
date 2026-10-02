# La convergencia informacional

🌐 [PT](A-convergencia-informacional) · [EN](Informational-convergence-EN) · **ES** · [中文](信息收敛-ZH)

> **El conocimiento, a diferencia del trabajo, no se divide en partes.**

## El problema, con la cuenta

Un módulo complejo tiene **30 tareas**. Cada una exige **entender la anatomía** antes de poder operar:
dónde están las cosas, qué depende de qué, qué invariante no puede romperse.

Llamemos **C** a ese coste — digamos dos horas y algunas decenas de miles de tokens. La ejecución en
sí, una vez entendida la anatomía, es corta: minutos. Llamémosla **E**.

| estrategia | coste |
|---|---|
| **abanico ingenuo** — 30 agentes, cada uno lee todo | `30·(C + E)` → **sesenta horas solo de comprensión** |
| **convergencia** — uno lee, los demás operan | `C + A + 30·(E + ε)` |

La convergencia paga cuando:

```
(N − 1)·C  >  A  +  N·ε
```

Con C en horas, A en decenas de minutos y ε en minutos, el punto de equilibrio cae en **N ≈ 2**. Por
eso la práctica aparece pronto y no solo a escala: **a partir de dos tareas sobre el mismo terreno,
releer el terreno ya es desperdicio.**

Paralelizar la **ejecución** tiene sentido. Paralelizar la **comprensión** es pagar N veces por un
bien que no es rival.

## El coste de entrada, medido

| | |
|---|---|
| sesiones con contabilidad de uso | **2.333** |
| contexto en el **primer turno**, antes de trabajo útil | mediana **28.671** tokens · p90 **68.565** |
| sumado en todas las sesiones | **84,0 M tokens** — 55,1 M nuevos, 28,9 M de caché |
| fracción leída de caché en ese primer turno | **34 %** |

**84 millones de tokens solo para empezar.** Y eso es el **piso**: la anatomía del módulo viene
después, encima.

La caché resuelve la repetición *dentro* de una sesión; **entre** sesiones, dos tercios se pagan de
nuevo. Ese es exactamente el hueco que la convergencia cubre.

## La doctrina, en tres palabras griegas

El vocabulario ya existía, y es el del cerco — porque el problema es el mismo: **no se asalta terreno
que no ha sido reconocido.**

```
ΚΑΤΑΣΚΟΠΟΣ   ──►   ΑΝΑΤΟΜΗ   ──►   ΕΡΓΑ
 el explorador     la anatomía      las obras
 reconoce          se escribe       proceden
  (paga C)          (cuesta A)     (N × (E+ε))
```

**κατάσκοπος** — el explorador enviado por delante. Uno, no treinta. Lo que produce no es opinión: es
**descripción direccionable**, con la ruta de cada cosa que afirma que existe.

**ἀνατομή** — literalmente *«corte a través»*, la disección. El artefacto convergido: dependencias,
invariantes, dónde cortar. **No es un resumen**: resumen es lo que se pierde; la anatomía es lo que
**permite operar sin releer**.

**ἔργα** — las obras. En el cerco, las levantadas contra la muralla; aquí, las tareas reclamadas y
ejecutadas.

**Poliorketikos ya es la planificación de lo operacional.** Cuando el cerco está bien dibujado, la
tarea llega al operador con el punto de ruptura ya identificado — y por eso la investigación no es una
etapa separada del trabajo: **es lo que hace el trabajo corto.**

## El riesgo, que es lo difícil

> **La convergencia cambia coste por fallo correlacionado.**

Treinta lectores independientes **discrepan**, y esa divergencia es un código corrector de errores que
nadie diseñó. Un lector y treinta ejecutores no lo tienen: **si la anatomía está mal, los treinta se
equivocan igual, en la misma dirección, y con confianza.**

Es la misma clase de fallo que el cuello de botella 4 de esta casa — *todos los revisores de la misma
familia de modelo* — a otro nivel.

## Las cuatro puertas que la doctrina exige

1. **La anatomía pasa por dokimasía.** Declara `sources` con dirección que resuelve y declara
   `refutes`.
2. **Quien escribió la anatomía no la aprueba.** Ley 2, sin excepción para artefactos de proceso.
3. **El operador tiene el deber de divergir.** Si la anatomía dice que el archivo está en X y no está,
   la tarea **para** y la anatomía se impugna. Quien rodea en silencio el error del mapa destruye el
   único sensor que la doctrina tiene.
4. **Una tarea de control, leída de la fuente.** Al menos una de las N se ejecuta **sin** la anatomía.
   Si convergen, la compresión es fiel; si divergen, lo ahorrado era deuda.

La cuarta es lo que impide que la doctrina sea infalsable.

## Lo que esta página no afirma

- **No afirma que la convergencia se haya medido aquí.** El *coste de entrada* sí; la *ganancia*, no.
- **No afirma que la anatomía sustituya a la fuente.** Es compresión con pérdida.
- **No afirma que paralelizar sea malo.** Afirma que paralelizar la *comprensión* es desperdicio.

**La condición de caída**: esta página cae si, en un módulo con ≥10 tareas, la ejecución a partir de la
anatomía produce **más** defectos por tarea que la ejecución con lectura íntegra de la fuente, medido
por revisión ciega con la misma rúbrica en ambos brazos.
