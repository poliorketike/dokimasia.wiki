# A sonificação

<img src="https://raw.githubusercontent.com/poliorketike/dokimasia/main/prints/04-sintetizador.webp" width="330" align="right">

**[🎧 ouça (MP3, 24 s)](https://github.com/poliorketike/dokimasia/blob/main/av/grafo.mp3)** ·
**[▶ com imagem (MP4)](https://github.com/poliorketike/dokimasia/blob/main/av/grafo.mp4)**

O arquivo foi renderizado **fora do navegador com o mesmo mapeamento** que o console usa ao vivo,
lido do `/verbum/grafo` de verdade: 203 nós, 420 arestas, 6 níveis, grau máximo 35. O que muda é só
o renderizador — os números são os mesmos. Os quatro motores entram em sequência: cachoeira,
cordas, sino e vidro.

**Sonificação, não trilha sonora.** Cada som vem de uma medida do corpus; **nada toca porque soaria
bem**.

| medida | parâmetro de síntese | por quê |
|---|---|---|
| **grau** da página | altura — o hub é a **tônica** e o grave | a página mais ligada é a **fundação**, não o enfeite. É o inverso do intuitivo e é o certo |
| **nível** no BFS | oitava e passo do compasso | é o mesmo nível que dá a fase da água: o que se ouve está **em fase** com o que corre |
| **posição** na tela | panorâmica estéreo | girar o grafo move o som, porque é a mesma cena |
| **profundidade** | volume e corte do filtro | o que está atrás soa mais longe e mais abafado |
| **vigor do campo** | abertura do filtro | fração de células da grade por onde passa aresta |
| **ponto escolhido** | a corredeira, em contratempo | os vizinhos entram no ritmo do braço aceso |

**O compasso não é digitado**: é o `animation-duration` da água, lido do CSS computado. Mexer na
correnteza muda o andamento, **porque é literalmente o mesmo número**.

Escala **dórica** sobre tônica D2 (73,42 Hz) — a mesma do sequenciador do console, para os dois
instrumentos conviverem.

## O set de um minuto

<img src="https://raw.githubusercontent.com/poliorketike/dokimasia/main/av/set.gif" width="100%" alt="o set">

**[▶ 60 s com áudio](https://github.com/poliorketike/dokimasia/blob/main/av/set.mp4)** · **[🎧 só o áudio](https://github.com/poliorketike/dokimasia/blob/main/av/set.mp3)**

Timbres entrando e saindo, tônica andando pelos graus da dórica (D2 → F2 → A2 → G2 → D2), período
de 2,6 s a 1,4 s e de volta a 4,0 s, registro de uníssono a quintas a oitavas — e o **ruído marrom**
(12–24 s) e o **sequenciador medieval** (30–42 s) entrando pontualmente por cima.

**A tônica não é aleatória**: anda pelos graus da escala, então as trocas caem *dentro* dela em vez
de cortá-la. Randomizar sem escala daria mudança, não modulação.

A partitura é **uma só, lida pelos dois lados** — o navegador a executa enquanto o vídeo grava, e o
renderizador offline lê os mesmos eventos para o áudio. Mesma regra da cena do grafo: uma leitura,
dois consumidores. Está em [](https://github.com/poliorketike/dokimasia/blob/main/av/set-partitura.py).

## Os oito motores

Motores distintos, **não um filtro no mesmo som**:

| | o que é |
|---|---|
| **cachoeira** | ruído por passa-banda Q=7: a gota batendo. É o *yryapu*, o som da água |
| **sopro** | ruído por passa-banda Q=20 **que segue a altura** — o filtro rastreia a nota, e o ruído vira som afinado com ar dentro |
| **cordas** | dente de serra, ataque 50 ms, cauda 1,15 s: o bordão |
| **bordão** | duas serras desafinadas em 0,6% mais uma sub-oitava — o batimento é o corpo |
| **cristal** | triângulo + seno a **2,01×**: o batimento entre os dois *é* o brilho. Afinar em 2,0 apagaria o sino |
| **sino** | **FM de verdade** — um oscilador modula a *frequência* do outro na razão **1 : √2**. Razão irracional dá espectro inarmônico, que é o que distingue bronze de corda |
| **vidro** | aditivo com as parciais de uma barra de vidro (**1 : 2,76 : 5,40**), cada uma com a sua cauda — as agudas morrem antes, que é o que o material faz |
| **pulso** | quadrada de 160 ms: para ouvir a **estrutura** do compasso em vez do acorde |

## O registro

⌘/Ctrl/Shift+clique **soma** timbres. Os escolhidos tocam a **mesma nota no mesmo instante** — é
**registração de órgão**, não acorde: uníssono com espectros diferentes soma um timbre novo. O ganho
é dividido pela raiz do número de registros.

E a pilha escolhe *como* empilham: **uníssono**, **quintas** (2^(7/12), a quinta temperada, para não
brigar com a escala) ou **oitavas** — o 4′ e o 2′ do órgão.

## As manoplas

| manopla | o que toca |
|---|---|
| **período** 0,6–6 s | vira `--agua-dur` no SVG. Dela saem, **pela mesma leitura**: a animação do traço, as cinco fases, a cachoeira, a corrente, a velocidade das partículas, o compasso do som e a frequência do pulso. **Um número, seis efeitos** |
| **tônica** 36–220 Hz | move a escala inteira. A **única** que toca só o som — o desenho não muda |
| **brilho** 0,25–4 × corte | o que mais muda o caráter sem mudar a nota |
| **ressonância** 0,2–14 × Q | alto, o filtro **assobia** e vira um segundo timbre |
| **cauda** 0,2–3,5 × s | curto é percussivo; longo, o grafo vira acorde |
| **dispersão** 0–40 ¢ | desafina os registros entre si, em **cents** (1 ¢ = 2^(1/1200)) |

E uma leitura **derivada** que nenhuma manopla mostra sozinha: o alcance real da escala em Hz, dado
tônica, registro e número de registros abertos.

## Polifonia, e por que há teto

**4 vozes por passo**, com janela que anda a cada volta.

Um nível com sessenta páginas tocaria sessenta notas juntas — e isso é **ruído, não acorde**. A
janela andando garante que em poucos compassos o grafo **inteiro** terá soado, em vez de sempre as
mesmas quatro páginas.

## Analisador próprio

Separado do sintetizador do console. **Não é organização, é medida**: a onda ao lado do grafo tem de
mostrar o que o **grafo** toca, não a soma dele com o ruído marrom que alguém deixou ligado.

E quando o som está ligado, aquela onda **deixa de ser modelo e passa a ser o buffer do analisador**
— a legenda diz qual dos dois está no desenho.

## O que a sonificação não é

**Não é análise.** Ouvir o grafo não substitui lê-lo. É uma segunda via sensorial para a mesma
estrutura, útil para **notar mudança** — não para concluir.

---

**Ver também** · [A água e o campo de fluxo](A-agua-e-o-campo-de-fluxo) · [O custo, medido](O-custo-medido) · [Referências](Referencias)
