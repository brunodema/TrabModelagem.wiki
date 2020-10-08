# Introdução
O código atual funciona atualmente em formato de uma API CLI ('command-line interface'). Após a compilação do código, o mesmo pode ser rodado setando argumentos de comando de linha dentro da IDE de uso (ex: Visual Studio), ou abrindo um prompt de comando e solicitando a execução do programa 'PMedians.exe'.

Embora isso possa parecer ultrapassado, ou não intuitivo, em um primeiro momento, isso permite a integração do programa com outros softwares muito mais facilmente, e permite execução de testes em batelada muito mais facilmente.
***
# Uso
Caso não se tenha conhecimento do funcionamento do aplicativo CLI, abra o command prompt, va até a pasta em que arquivo 'PMedians.exe' está, e solicite a execução do mesmo (ex: digitar 'Pmedians.exe' e apertar enter). Um guia de uso do mesmo será disponibilizado na tela.

```
Example usage: ./PMedians [-f <arg> | -val <...args> | -dflt | -?] [-rng <arg>] [-draw <arg>] [-output <arg>]
-file (-f)       Path to the .txt instance file. File must have exactly 10 parameters disposed in individual lines.
-values (-val)   10 values corresponding to the instance generation parameters:

* time periods (int)
* max operating depots per periods (int)
* max customer nodes per depot node (int)
* depot usage cost (double)
* number of depots (int)
* number of customers (int)
* depot creation radius (int)
* number of priority groups, from 0 to 3 (int)
* x dimension of the board (used for visual representation) (int)
* y dimension of the board (used for visual representation) (int)

-default (-dflt)         Uses default instance parameter values to create a sample instance
-randomseed (-rng)       Random Number Generator (RNG) seed (int). Default value = 1000
-draw    Name of the folder where instance/solution drawings will be put in
-output (-o)     Sets a destination file for the output of the model's solution. Prints UB, LB, gap, runtime, number of variables, and number of constraints
-help (-h) (-?)   Show program's usage message
```
Essencialmente, é possível utilizar (1) um arquivo contendo os dados para o problema (desde que esteja de acordo com os padrões estruturais mencionados), (2) inserir manualmente os dados, ou (3) utilizar valores padrões para a geração de uma instância. Opções adicionais, como visualização da solução obtida, e direcionamento dos dados obtidos na mesma, também estão disponíveis.
***
# Testes em batelada
Dentro da pasta 'TESTS', existe um script '.bat' para a execução de testes em batelada. Embora, atualmente, o script tenha que ser editado manualmente para funcionar adequadamente, o mesmo fornece um template básico para a execução de testes, e permite o uso de argumentos para facilitar o redirecionamento dos resultados.
Dentre os argumentos utilizados pelo script, estão:

* Caminho do executável 'PMedians.exe'
* Diretório para publicação dos resultados
* Arquivo para publicação de dados relacionados a solução das instâncias
 
Os dados publicados no arquivo referente ao terceiro argumento do script são: upper bound, lower bound, gap, runtime, numero de variáveis e número de restrições. Apenas reitero que, o funcionamento funcionado aqui ocorre caso o script continue estruturado como publicado no repositório. Porém, como mencionado, ele pode servir de template para a criação de outros scripts, podendo ser alterado, por exemplo, o próprio número de argumentos do mesmo.
