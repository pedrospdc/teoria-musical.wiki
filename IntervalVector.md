##  Secao 33.4 Vetor Intervalar

Um vetor intervalar (tambem conhecido como "Conteudo de Classes Intervalicas") e uma lista de todos os intervalos possiveis que ocorrem em um conjunto de classes de altura. Calcular um vetor intervalar e bastante direto. Primeiro, apos determinar a forma normal, meca da primeira nota a todas as outras notas. Segundo, meca da segunda nota a todas as notas superiores (nao de volta ou para baixo ate a primeira nota). Continue medindo de cada nota sucessiva ate as notas seguintes e voce tera completado o vetor intervalar.

Antes de demonstrar isso, e importante discutir o termo "classe intervalar". Uma classe intervalar (abreviada "ci") e a menor distancia entre duas notas medida em semitons. No exemplo abaixo, Do ate La ascendente e uma sexta maior. No entanto, a menor distancia entre Do e La (medindo descendentemente) e uma terca menor. Portanto, a maior classe intervalar e 6 (o tritono), porque qualquer quinta justa (por exemplo, de Do a Sol) tem uma classe intervalar de 5 (uma quarta justa) porque Do _descendente_ ate Sol e uma quarta justa.

![](external/images/unit12/set-theory-interval-class-demo.svg)

Com isso em mente, vamos completar um vetor intervalar de um acorde meio-diminuto sobre Sol. Primeiro, disponha as notas em ordem ascendente, depois meca da primeira nota ate a segunda, terceira e quarta notas.

![](external/images/unit12/set-theory-vector-step1.svg)

Classe Intervalar: | 1 | 2 | 3 | 4 | 5 | 6
---|---|---|---|---|---|---
Ocorrencias | 0 | 1 | 1 | 0 | 0 | 1

Segundo, meca da segunda nota ate a terceira e quarta notas. Adicionamos uma contagem para cada classe intervalar (ci) 3 e 5.

![](external/images/unit12/set-theory-vector-step2.svg)

Classe Intervalar: | 1 | 2 | 3 | 4 | 5 | 6
---|---|---|---|---|---|---
Ocorrencias | 0 | 1 | 2 | 0 | 1 | 1

Finalmente, meca da terceira nota ate a quarta nota, e o vetor intervalar estara completo. Adicionamos uma contagem para ci4; o vetor intervalar completo e 012011, o que nos diz que um acorde meio-diminuto tem zero semitons, uma segunda maior (mostrada nesta disposicao como uma setima menor), duas tercas menores, nenhuma terca maior, uma quarta justa (mostrada nesta disposicao como quinta justa) e um tritono.

![](external/images/unit12/set-theory-vector-step3.svg)

Classe Intervalar: | 1 | 2 | 3 | 4 | 5 | 6
---|---|---|---|---|---|---
Ocorrencias | 0 | 1 | 2 | 1 | 1 | 1

Um vetor intervalar sempre contem 6 digitos. Quando uma classe intervalar nao ocorre (como a segunda menor nao ocorreu no acorde meio-diminuto de Sol), coloque um zero na coluna daquela classe intervalar.
