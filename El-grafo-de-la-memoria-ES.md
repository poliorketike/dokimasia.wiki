# El grafo de la memoria

🌐 [PT](O-grafo-da-memoria) · [EN](The-memory-graph-EN) · **ES** · [中文](记忆图谱-ZH)

<img src="https://raw.githubusercontent.com/poliorketike/dokimasia/main/av/grafo.gif" width="100%" alt="el grafo en movimiento">

*Modo operativo — sin el campo y sin la baraja, solo la rejilla detrás.*

| | |
|---|---|
| páginas | **203** |
| enlaces **tipados** | **420** |
| aisladas | 27 |
| **fantasmas** | **24** |

## La regla de todo el módulo

> **Ningún movimiento sin significado.** Si algo se mueve en esta pantalla hay una medida detrás; si
> no la hay, la figura se queda quieta.

Aquí cuesta caro y vale más: **un grafo animado es extremadamente convincente**, y un grafo animado
sin referente es la forma más barata de mentir con cara de medición.

## Los fantasmas

24 **objetivos citados que no existen** en este repositorio. Aparecen en un medidor propio, contados a
la cara.

La alternativa sería dibujarlos como puntas sueltas — y una punta suelta sugiere un nodo que no está.
La otra sería esconderlos, y entonces el grafo diría que el corpus está más íntegro de lo que está.

**Contar lo que falta informa más que dibujar bonito lo que sobra.**

## La escena: una lectura, tres consumidores

```
reino/ (203 páginas OKF)
   │  verbum reino grafo --json
   ▼
Grafo { nodos, aristas tipadas, aisladas, fantasmas }
   │  dispor3d — disposición por fuerzas en 3D, semilla fija
   ▼
escena : Memo  ──┬──► el dibujo        (12 paths, 3 geometrías)
                 ├──► el campo de flujo (rejilla 48×48 de las aristas)
                 └──► la partitura      (grado · nivel · posición · profundidad)
```

**La escena es un solo memo, y los tres consumidores leen de ella.** No es organización: es puerta.
Antes había dos cuentas del mismo encuadre que debían concordar sin nada que las obligara.

> Dos fuentes para el mismo número es la próxima divergencia esperando a ocurrir.

Que el sonido esté en fase con el dibujo es **consecuencia de leer el mismo memo**, no de que alguien
copiara un valor al otro lado.

## El encuadre

Centro en la **mediana**, radio en el **percentil 94**. La media la arrastra una docena de páginas
periféricas; el máximo hace que el meollo ocupe la mitad del cuadro.

La prueba mide: **0 de 203 nodos quedan fuera** del cuadro con el zoom al 100 %.

## Lo que el dibujo no afirma

**La disposición de los puntos no es semántica.** Es equilibrio de muelles: dos páginas cercanas en
pantalla **no son «parecidas»**. Lo que afirma relación es la **arista**, y es tipada. La semilla es
fija justamente para que la figura sea la misma en cada carga y se pueda comparar.
