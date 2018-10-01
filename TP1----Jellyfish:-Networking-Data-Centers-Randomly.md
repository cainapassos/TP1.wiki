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
 - Jellyfish fornece expansão incremental quantitativamente mais fácil do que o trabalho anterior em expansão incremental em redes Clos (LEGUP), crescendo incrementalmente a apenas 40% da despesa do (LEGUP).
 - Jellyfish suporta 25% mais servidores que um fat-tree usando o mesmo equipamento de comutação e fornecendo pelo menos a mesma largura de banda. Essa vantagem aumenta com o tamanho da rede e o número de portas do switch.
 - Apesar da falta de estrutura regular, simulações mostram que a largura de banda do Jellyfish pode ser efetivamente utilizados por meio de tecnologias de encaminhamento existentes que fornecem diversidade de alta trajetória.
 - Jellyfish pode suportar 27% mais servidores em capacidade total do que o fat-tree (mesmo equipamento de comutação) em uma escala de < 900 servidores. A tendência é que esta vantagem melhore com a escala.
 - Jellyfish é altamente resistente a falhas.

### O Foco principal do TP1 está na reprodução da Figura 9 e da tabela 1.
***
### Figura 9

Na Figura 9 é apresentada a quantidade de caminhos distintos em relação ao número de links disponíveis. Para a realização dos testes foram utilizados três protocolos de encaminhamento ECMP (**E**qual **C**ost **M**ulti**P**ath) com 8 e 64 vias e o KSP (**K**-**S**hortest **P**aths). O ECMP de 64 vias não possui um desempenho superior ao de 8 vias, já o KSP consegue um maior número de caminhos distintos em comparação ao ECMP, isso se dá pelo fato de que o KSP pode utilizar caminhos mais longos, com um algoritmo sem loops onde o **K** é definido como 8 (**K=8**). A Figura 9 é apresentada abaixo.

![](https://github.com/cainapassos/TP1/blob/master/figura9_artigo.png)
***
### Tabela 1
A Tabela 1 apresenta um comparativo através de simulações entre as topologias Fat-tree e Jellyfish. Os protocolos de transporte utilizados para as simulações foram o TCP e o MPTCP, para o roteamento os protocolos ECMP e o KSP e o número de fluxos enrte os hosts foi definido como 1 ou 8. Os resultados mostram a taxa de transferência média normalizada por servidor como uma porcentagem da taxa de NIC dos servidores em 5 execuções. O Fat-tree não foi simulado com KSP porque o ECMP é estritamente melhor e mais fácil de implementar na prática.
![](https://github.com/cainapassos/TP1/blob/master/tabela1_artigo.png)
***
## Reprodução dos Resultados
***
### Pré Requisitos

|Requisito          |    Versão            | Download                               |
|-------------------| ---------------------|----------------------------------------|
|VirtualBox         | versão 5.2.18        |[Links](https://www.virtualbox.org/)    |
|Ubuntu Server LTS  | versão 16.04.5.      |[Links](https://www.ubuntu.com/)        | 
|MPTCP              | versão 4.14.70MPTCP+ |[Links](https://www.multipath-tcp.org/) |
|Mininet            | versão 2.2.2.        |[Links](http://mininet.org/)            | 
|Python             | versão 2.7.12.       |[Links](https://www.python.org/)        |
|Iperf/Iperf3       | versão 2.0.5/3.0.11  |[Links](https://iperf.fr/)              |

Para a realização das simulações a máquina virtual foi criada com 2 núcleos do processador e 4GB de memória RAM.  

#### Instalação
Com o Python versão 2.7.12 ou superior instalado faça:
* pip2 install matplotlib
* pip2 install networkx
* git clone git://github.com/mininet/mininet
* mininet/util/install.sh -a
* git clone https://github.com/cainapassos/TP1.git
* cd TP1/pox/ext

O script principal.sh plotará a Figura 9(Figura9.svg), a figura da topologia(Topologia.svg) Jellyfish e criará as topologias Jellyfish e Fat-tree com seus respectivos resultados. Após o termino da execução do script a média de todas as execuções será apresentada, formando a tabela1 do artigo.
 
`$ sudo sh principal.sh`

Todas as médias da topologia Jellyfish estarão salvas no arquivo Relatorio_coletadas.csv.

`$ cat Relatorio_coletadas.csv`

Os resultados da topologia Fat-tree estarão disponíveis em:

`$TP1/lib/res`

## Figura 9 

![](https://github.com/cainapassos/TP1/blob/master/Figura9.png)

## Tabela 1

![](https://github.com/cainapassos/TP1/blob/master/tb1.png)