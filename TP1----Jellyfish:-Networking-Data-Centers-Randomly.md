**Fonte:** [Jellyfish Jellyfish: Networking Data Centers Randomly](https://people.inf.ethz.ch/asingla/papers/jellyfish-nsdi12.pdf)

***
## Jellyfish: Networking Data Centers Randomly

O artigo Jellyfish propõe resolver um problema crucial que é a expansão incremental da rede, ou seja, adicionar servidores com capacidade de rede de forma incremental ao data center. A expansão pode ser necessária devido ao crescimento do número de usuários, que requer mais servidores, ou pela implantação de mais aplicativos com muita largura de banda.

Sendo assim, o artigo define uma rede completamente aleatória com dois objetivos. Primeiro, a **alta largura de banda** ajuda os servidores a evitar gargalos enquanto transmitem grandes volumes de dados pela rede e dá aos operadores em cloud a agilidade de colocar máquinas virtuais em qualquer host físico sem se preocupar com restrições de largura de banda entre hosts.

Segundo, a rede precisa ser **incrementalmente expansível**. Provedores de serviços em cloud expandem e modificam continuamente suas redes para atender à crescente demanda e reduzir custos. No entanto, as interconexões de rede de alta capacidade existentes possuem estrutura relativamente rígida que interfere na modificação incremental. 

No estado da arte atual, propostas como fat-tree, hypercube, butterfly entre outras só podem ser construídas a partir de um menu limitado de tamanhos fixos e são difíceis de expandir, por exemplo, adicionando um rack de cada vez. Existem algumas soluções alternativas: uma delas é substituir alguns switches por outros de maior número de portas ou sobrecarregá-los, mas isso pode tornar a largura de banda da rede restrita ou desigual entre os servidores. Pode-se deixar as portas livres para futuras conexões de rede, mas isso desperdiça investimentos enquanto eles ficam ociosos. 

Jellyfish simplesmente desiste da estrutura e constrói uma rede aleatória entre os roteadores da rede. Consequentemente gera mais flexibilidade do que as propostas anteriores: bastam alguns swaps de links aleatórios para incorporar componentes adicionais, criando uma nova rede aleatória. Jellyfish pode suportar naturalmente várias contagens de portas e dimensionar para tamanhos arbitrários em vez de limitar a rede. Jellyfish reduz substancialmente o custo da expansão incremental sobre uma heurística de expansão anterior para redes do tipo fat-tree (Clos). Intuitivamente, Jellyfish torna a capacidade da rede menos como um sólido estruturado e mais como um fluido.

***
## Métodos e Resultados

Os capítulos 4 e 5 apresentam diversos resultados e vantagens da utilização do Jellyfish, destacando-se:
 - Jellyfish1
 - Jellyfish2
