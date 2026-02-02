##  Secao 33.1 Teoria dos Conjuntos

A teoria dos conjuntos e a tecnica analitica que utilizaremos para analisar a musica expressionista. Os principais compositores associados ao expressionismo sao Arnold Schoenberg (1874-1951), Anton Webern (1883-1945) e Alban Berg (1885-1935). Neste texto, associaremos musica atonal -- musica que evita harmonias e escalas tradicionais -- ao expressionismo. Em vez de escalas e acordes, os intervalos sao os blocos construtivos da musica expressionista. Embora os compositores tenham comecado a escrever musica atonal em 1908, nao havia uma abordagem analitica sistematica amplamente aceita que pudesse mostrar relacoes entre diferentes pecas ate Allen Forte publicar seu seminal The Structure of Atonal Music em 1973, no qual Forte aplicou a matematica da teoria dos conjuntos a musica. No entanto, nossa abordagem da forma normal e da forma prima seguira a abordagem ligeiramente modificada estabelecida por John Rahn em seu Basic Atonal Theory (1980), que e a abordagem seguida por Joseph Straus em sua conhecida e amplamente utilizada Introduction to Post-Tonal Theory. 1

Dos 208 conjuntos que existem, apenas 6 sao diferentes entre os metodos de Forte e Rahn para a forma prima. Veja <https://www.mta.ca/pc-set/pc-set_new/pages/pc-table/packed.html>.

###  Subsecao 33.1.1 Musica Atonal

Ouca o seguinte exemplo de Anton Webern.

Figura 33.1.1. Webern, 5 movimentos para quarteto de cordas, No. 3. _Sehr bewegt_

Nao ha mais as estruturas triadicas que estudamos ao longo deste texto. Nesta musica, os intervalos sao primordiais. Vamos examinar os intervalos que encontramos.

![](external/images/unit12/set-theory-webern-op5no3-ex-1.svg)

Observe a estrutura intervalica dos dois primeiros acordes, 2

Alguns autores chamam os acordes atonais de "sonoridades" para diferencia-los dos acordes no sentido triadico tradicional; continuaremos usando "acorde" neste texto.

sem incluir o Do# na parte do violoncelo. Vemos o intervalo de uma quinta aumentada abaixo do intervalo de uma terca menor no primeiro acorde, e o intervalo de uma sexta menor abaixo do intervalo de uma terca menor no segundo acorde. Observe que os nomes que usamos para os intervalos carregam implicacoes tonais. Uma quinta aumentada funcionaria de maneira diferente de uma sexta menor, mas na musica atonal, esses intervalos tem o mesmo som, sao separados pelo mesmo numero de semitons e nao possuem implicacoes tonais (nao precisam resolver de nenhuma maneira particular). Portanto, analistas como Allen Forte usaram numeros inteiros para representar alturas e intervalos, removendo as implicacoes tonais da notacao em pauta.

###  Subsecao 33.1.2 Notacao Inteira para Alturas

Uma caracteristica notavel da teoria dos conjuntos e que representaremos alturas com numeros inteiros, conforme a tabela abaixo.

Nome da nota: | Do | Do#/Reb | Re | Re#/Mib | Mi | Fa | Fa#/Solb | Sol | Sol#/Lab | La | La#/Sib | Si
---|---|---|---|---|---|---|---|---|---|---|---|---
Inteiro: | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11

Pode ser util lembrar que a triade de Do maior (Do, Mi e Sol) consiste nos inteiros 0, 4 e 7.

A notacao inteira de alturas implica que assumimos equivalencia enarmonica das notas. Por exemplo, Re, Do dobrado sustenido e Mi dobrado bemol sao todos representados como o inteiro de altura 2. Tambem assumimos equivalencia de oitava, que por sua vez pressupoe a nocao de classe de altura. Quando dizemos que a primeira sinfonia de Beethoven esta em Do, nao nos referimos a nenhum Do especifico ($\text{C}_{1}$, $\text{C}_{2}$, $\text{C}_{3}$, etc.), mas ao conceito de classe de altura Do, que inclui todos e quaisquer Dos. Portanto, voce rotularia a nota Do como classe de altura 0, independentemente do registro em que ela ocorra.

###  Subsecao 33.1.3 Notacao Inteira para Intervalos

Tambem mediremos intervalos usando numeros inteiros, com cada intervalo representado pelo numero de semitons que contem. A tabela a seguir contem o numero de semitons em cada intervalo.

Tabela 33.1.2. Inteiros Intervalicos

Intervalo | Numero de Semitons | Intervalo | Numero de Semitons
---|---|---|---
2m | 1 | 5J | 7
2M | 2 | 6m | 8
3m | 3 | 6M | 9
3M | 4 | 7m | 10
4J | 5 | 7M | 11
TT | 6 | 8J | 12

###  Subsecao 33.1.4 Conjuntos de Classes de Altura

Na musica atonal, analisaremos conjuntos de classes de altura, dai o termo "analise de conjuntos de classes de altura". Voltemos ao exemplo de Webern, desta vez com inteiros para as alturas e para os intervalos.

![](external/images/unit12/set-theory-webern-op5no3-ex-2.svg)

O primeiro acorde consiste em Mib, Si e Re, ou os inteiros de altura 3, 11 e 2. Se examinarmos a distancia intervalica, encontramos 8 semitons entre os inteiros de altura 3 e 11, e 3 semitons entre 11 e 2. Note que estamos trabalhando em um sistema modulo 12, o que significa que reiniciamos nossa numeracao apos 11 (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 0, 1, 2, 3, etc.). Estamos acostumados ao pensamento modulo 12, ja que todos lidamos com relogios. Se uma reuniao durou das 11h as 14h, ela durou 3 horas. Portanto, um intervalo do inteiro de altura 11 ao inteiro de altura 2 abrange 3 semitons. O segundo acorde tem a mesma construcao intervalica.

Agora, vejamos os dois acordes na segunda metade do terceiro compasso.

![](external/images/unit12/set-theory-webern-op5no3-ex-3.svg)

Vemos imediatamente que o segundo desses acordes tem a mesma construcao que os dois acordes que examinamos nos exemplos anteriores (uma sexta menor abaixo de uma terca menor). No entanto, o primeiro acorde neste exemplo (Sol#, Do, La, ou 8, 0, 9) parece ser diferente, com uma quarta diminuta de Sol# a Do (um intervalo abrangendo 4 semitons, enarmonicamente equivalente a uma terca maior) abaixo do intervalo de uma sexta maior de Do a La (abrangendo 9 semitons). Para ver a relacao deste acorde com os outros, precisamos aprender sobre forma normal e forma prima.
