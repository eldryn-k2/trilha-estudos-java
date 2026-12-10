# Módulo 01 - Java Tutorial (Introdução, Sintaxe, Tipos, Controle de Fluxo e Arrays)

> Material de estudo em português. Consulte a seção de créditos e referências no [README](../README.md) antes de redistribuir.

Referência de estudos: Barra lateral W3Schools Java -> Seção Java Tutorial
## 1. Introdução, Instalação e Sintaxe Básica
### O que é Java e o Ciclo de Execução
Java é uma linguagem de programação orientada a objetos de alto nível e multiplataforma. O princípio fundamental do Java é o WORA (Write Once, Run Anywhere / "Escreva uma vez, execute em qualquer lugar"). Esse mecanismo opera no seguinte fluxo:
Código-fonte (.java): Arquivo de texto puro onde você escreve as instruções legíveis por humanos.
Compilador (javac): Lê o código-fonte e o compila para uma representação intermediária independente de hardware chamada bytecode.
Bytecode (.class): Arquivo binário otimizado para ser interpretado pela máquina virtual.
JVM (java / Java Virtual Machine): Executa o bytecode traduzindo-o sob demanda para o código de máquina nativo da plataforma do sistema operacional em uso.
### Anatomia Mínima de um Programa Java
Todo programa em Java exige pelo menos uma classe principal e um método de entrada (main):
Declaração de classe: O nome da classe pública precisa coincidir exatamente com o nome do arquivo no disco (por exemplo, a classe public class Main deve ser salva como Main.java).
Ponto de entrada (main): public static void main(String[] args) é o método que a JVM localiza para iniciar a execução do código.
### Regras Essenciais de Sintaxe
Case-sensitive: Java diferencia maiúsculas de minúsculas. Os identificadores MinhaVariavel e minhavariavel representam coisas distintas.
Ponto e vírgula (;): Todas as instruções (statements) devem ser finalizadas explicitamente com ponto e vírgula.
Chaves ({}): Delimitam o início e o fim de blocos lógicos estruturais (classes, métodos, condicionais e laços).
### Saída de Dados
A biblioteca padrão fornece a classe System com o fluxo de saída padrão out:
System.out.println(): Imprime o conteúdo fornecido no console e pula para a linha seguinte.
System.out.print(): Imprime o conteúdo na linha atual mantendo o cursor imediatamente ao final do texto.
### Comentários
Linha única: Utiliza duas barras inclinadas (//). O compilador ignora tudo após o marcador até o fim da linha física.
Múltiplas linhas: Delimitado por /* no início e */ no término, abrangendo quantas linhas forem necessárias.
### Exemplo Prático: Estrutura Básica
```java
// Definicao da classe com o mesmo nome do arquivo: Main.java
public class Main {
    /*
     * Ponto de entrada obrigatorio
     * para execucao da aplicacao
     */
    public static void main(String[] args) {
        // Exibindo mensagem com quebra de linha
        System.out.println("Ola, Mundo!");
        
        // Exibindo mensagens na mesma linha
        System.out.print("Aprendendo ");
        System.out.print("Java no W3Schools.\n");
    }
}
```
## 2. Variáveis, Tipos de Dados e Conversão
### Declaração de Variáveis e Constantes
Para declarar uma variável em Java, define-se obrigatoriamente o tipo seguido pelo nome e a atribuição de valor opcional: tipo nome = valor;.
Convenção camelCase: Nomes de variáveis devem iniciar com letra minúscula, capitalizando a primeira letra de cada palavra subsequente (ex.: totalDePontos).
Constantes (final): Adicionar a palavra-chave final antes do tipo impede a reatribuição da variável. Por convenção, constantes utilizam UPPER_SNAKE_CASE.
```java
int idade = 25;
final double PI = 3.14159; // Nao pode ser modificado
```
### Os 8 Tipos Primitivos do Java

| Tipo | Tamanho | Faixa de Valores / Descrição | Exemplo de Sintaxe |
| :--- | :--- | :--- | :--- |
| `byte` | 8 bits | -128 a 127 | `byte b = 100;` |
| `short` | 16 bits | -32.768 a 32.767 | `short s = 5000;` |
| `int` | 32 bits | -2.147.483.648 a 2.147.483.647 (Padrão para inteiros) | `int i = 100000;` |
| `long` | 64 bits | Inteiros muito grandes (Requer sufixo `L` ou `l`) | `long l = 15000000000L;` |
| `float` | 32 bits | Decimais simples precisão (Requer sufixo `f` ou `F`) | `float f = 5.75f;` |
| `double` | 64 bits | Decimais dupla precisão (Padrão para números decimais) | `double d = 19.99;` |
| `boolean` | 1 bit lógico | Apenas `true` ou `false` | `boolean ativo = true;` |
| `char` | 16 bits | Caractere Unicode individual delimitado por aspas simples | `char letra = 'A';` |
### Tipos Não-Primitivos (Referência)
Os tipos de referência armazenam o endereço de memória de objetos. Exemplos incluem `String`, arrays (`int[]`), classes e interfaces. Diferem dos primitivos pelos seguintes fatores:
* Sempre iniciam com letra maiúscula por padrão de convenção (como a classe `String`).
* Possuem métodos embutidos utilitários.
* Podem assumir o valor nulo (`null`), indicando ausência de referência a objeto na memória.
### Inferência de Tipos com `var` (Java 10+)
A palavra-chave `var` permite que o compilador deduza o tipo da variável a partir do valor inicial atribuído. Aplica-se exclusivamente a variáveis locais e exige atribuição na mesma declaração:
```java
var total = 100;        // Compilador infere como int
var mensagem = "Java";  // Compilador infere como String
```
### Conversão de Tipos (Type Casting)
Widening Casting (Automático / Implícito): Converte um tipo menor em um tipo maior na hierarquia sem perda de precisão: byte -> short -> char -> int -> long -> float -> double.
Narrowing Casting (Manual / Explícito): Converte um tipo maior para um menor. Exige parênteses com o tipo de destino antes do valor e pode gerar perda de dados:
```java
// Widening casting
int meuInt = 9;
double meuDouble = meuInt; // 9.0
```
// Narrowing casting
double nota = 9.78;
int notaArredondada = (int) nota; // 9 (descarta as casas decimais)
## 3. Operadores, Strings, Math e Booleanos
### Operadores em Java
* **Aritméticos:** `+` (Adição), `-` (Subtração), `*` (Multiplicação), `/` (Divisão), `%` (Módulo/Resto), `++` (Incremento), `--` (Decremento).
* **Atribuição:** `=` (Atribuição simples), `+=`, `-=`, `*=`, `/=`, `%=` (Operadores compostos).
* **Comparação:** `==` (Igual a), `!=` (Diferente de), `>` (Maior que), `<` (Menor que), `>=` (Maior ou igual), `<=` (Menor ou igual). Retornam um booleano.
* **Lógicos:** `&&` (E lógico com curto-circuito), `||` (OU lógico com curto-circuito), `!` (NÃO lógico / inversão).
* **Precedência:** Parênteses `()` possuem precedência máxima, seguidos por operadores de incremento/decremento, multiplicação/divisão/resto, adição/subtração, operadores de comparação e operadores lógicos.
### Manipulação de Strings
Na plataforma Java, `String` é uma classe que representa uma cadeia de caracteres imutável (uma vez criada, seu conteúdo nunca é alterado; operações produzem novos objetos em memória).
* **Concatenação:** Feita via operador `+` ou pelo método `.concat()`. O operador `+` soma números quando ambos são numéricos, mas converte em concatenação caso pelo menos um operando seja uma `String`.
* **Caracteres de escape:** `\n` (Nova linha), `\t` (Tabulação), `\"` (Aspas duplas dentro da string), `\\` (Barra invertida).
* **Métodos fundamentais:**
* `.length()`: Retorna o número de caracteres.
* `.toUpperCase()` / `.toLowerCase()`: Converte para caixa alta ou baixa.
* `.indexOf("texto")`: Retorna a posição inicial da primeira ocorrência (ou `-1` se ausente).
* `.equals("texto")`: Compara o conteúdo exato com outro objeto textual.
* `.trim()`: Remove espaços em branco do início e do final da string.
* `.substring(inicio, fim)`: Extrai um fragmento da string delimitado pelos índices.
### A Classe `StringBuilder`
Quando é necessário concatenar textos em loops intensivos, usar `+` sobrecarrega o Garbage Collector criando múltiplos objetos intermediários na memória heap. Para cenários com modificações em massa, utiliza-se a classe mutável `StringBuilder`:
```java
StringBuilder buffer = new StringBuilder();
```
buffer.append("Curso ");
buffer.append("Java ");
buffer.append("W3Schools");
```java
String resultado = buffer.toString();
```
### A Classe Math
Fornece métodos estáticos para operações matemáticas sem necessidade de instanciar a classe:
Math.max(x, y): Retorna o maior entre dois números.
Math.min(x, y): Retorna o menor entre dois números.
Math.sqrt(x): Retorna a raiz quadrada de um número do tipo double.
Math.abs(x): Retorna o valor absoluto positivo.
Math.random(): Gera um número pseudoaleatório entre 0.0 (inclusivo) e 1.0 (exclusivo).
### Expressões Booleanas
Um booleano armazena estados binários gerados pela avaliação de comparações lógicas:
```java
int estoque = 15;
int limiteMinimo = 10;
boolean temEstoqueSuficiente = estoque >= limiteMinimo; // true
```
## 4. Estruturas Condicionais e Laços de Repetição
### Estruturas Condicionais: if, else if e else
Avaliam expressões booleanas para direcionar o caminho de execução:
```java
int hora = 14;

if (hora < 12) {
    System.out.println("Bom dia.");
```
} else if (hora < 18) {
```java
    System.out.println("Boa tarde.");
```
} else {
```java
    System.out.println("Boa noite.");
}
```
### Operador Ternário
Uma forma concisa de escrever um bloco if...else de retorno simples:
tipo variavel = (condicao) ? valorSeVerdadeiro : valorSeFalso;
```java
int idade = 20;
String status = (idade >= 18) ? "Maior de idade" : "Menor de idade";
```
### Estrutura switch
Seleciona um bloco de código entre várias alternativas com base no valor de uma expressão primitivo ou String.
#### Sintaxe Tradicional (switch-case-break-default):
```java
int diaSemana = 3;
switch (diaSemana) {
    case 1:
        System.out.println("Segunda-feira");
        break;
    case 2:
        System.out.println("Terca-feira");
        break;
    case 3:
        System.out.println("Quarta-feira");
        break;
```
default:
```java
        System.out.println("Fim de semana");
        break;
}
```
#### Sintaxe Moderna (Switch Expressions com Arrow ->):
Elimina a necessidade de instruções break manuais e previne o comportamento de fall-through indesejado:
```java
int dia = 2;
String nomeDia = switch (dia) {
    case 1 -> "Segunda-feira";
    case 2 -> "Terca-feira";
    case 3 -> "Quarta-feira";
```
default -> "Dia invalido";
};
### Laço while vs. do...while
while: Testa a condição lógica no início do bloco. Se a condição for inicialmente falsa, o corpo nunca será executado.
do...while: Executa as instruções do bloco primeiro e testa a condição lógica ao final. Garante a execução do código ao menos uma vez.
```java
// Laco while
int contador = 0;
while (contador < 3) {
    System.out.println("Valor while: " + contador);
```
contador++;
```java
}

// Laco do...while
int i = 5;
do {
    System.out.println("Executa ao menos uma vez: " + i);
```
i++;
} while (i < 5);
### Laço for Tradicional e Laço For-Each
O laço for tradicional organiza controle de iteração em três instruções: for (inicializacao; condicao; incremento).a
for (int i = 0; i < 5; i++) {
System.out.println("Passo: " + i);
}
O laço **For-Each** simplifica a iteração sobre todos os elementos de arrays ou coleções sem necessidade de indexadores manuais:
```java
String[] linguagens = {"Java", "Python", "C#"};
for (String lang : linguagens) {
    System.out.println("Linguagem: " + lang);
}
```
### Interrupções de Fluxo: break e continue
break: Interrompe a execução do laço de repetição imediatamente e move a execução para fora do bloco do loop.
continue: Interrompe a iteração atual, ignora as instruções restantes abaixo dela e avança para a próxima validação ou incremento do laço.
## 5. Arrays Unidimensionais e Multidimensionais
### Arrays Unidimensionais
Arrays são estruturas de dados estáticas que armazenam múltiplos valores do mesmo tipo sob uma única variável.
Declaração e inicialização:
```java
int[] numeros = {10, 20, 30, 40};
String[] carros = new String[3]; // Aloca espaco para 3 itens vazios
```
Acesso e alteração: O índice é baseado em zero (0 a tamanho - 1).
numeros[0] = 15; // Modifica o primeiro elemento
```java
int primeiro = numeros[0]; // Le o primeiro elemento
```
Comprimento: A propriedade .length (sem parênteses) retorna o total de posições alocadas pelo array.
### Percorrendo Arrays Unidimensionais
```java
int[] notas = {8, 7, 9, 10};

// Usando for tradicional
for (int i = 0; i < notas.length; i++) {
    System.out.println("Indice " + i + ": " + notas[i]);
}

// Usando for-each
for (int nota : notas) {
    System.out.println("Nota: " + nota);
}
```
### Arrays Multidimensionais (Matrizes)
Um array multidimensional é um array que armazena outros arrays internamente. A forma mais comum é a matriz bidimensional (linhas e colunas):
```java
int[][] grade = {
```
{1, 2, 3},
{4, 5, 6}
};
```java
// Acessando linha 0, coluna 1 (retorna 2)
int valor = grade[0][1];

// Percorrendo a matriz com lacos aninhados
for (int linha = 0; linha < grade.length; linha++) {
    for (int coluna = 0; coluna < grade[linha].length; coluna++) {
        System.out.print(grade[linha][coluna] + " ");
    }
    System.out.println();
}
```
## 6. Dicas Práticas para Iniciantes neste Módulo
### Dica 1: Comparação de Strings
Nunca utilize o operador == para testar igualdade entre objetos String. O operador == compara as referências dos ponteiros de memória, não o texto contido. Sempre utilize .equals() ou .equalsIgnoreCase():
```java
String str1 = new String("Java");
String str2 = new String("Java");

// Incorreto (retorna false pois sao ponteiros diferentes na heap)
boolean erro = (str1 == str2); 

// Correto (retorna true pois o conteudo eh exatamente o mesmo)
boolean correto = str1.equals(str2);
```
### Dica 2: Divisão de Inteiros
A divisão entre dois números inteiros em Java sempre resulta em um valor inteiro truncado, descartando a fração residual. Para manter as casas decimais, transforme ao menos um dos operandos em tipo decimal:a
int divisaoErrada = 5 / 2;         // Resulta em 2
double divisaoCorreta1 = 5.0 / 2;    // Resulta em 2.5
double divisaoCorreta2 = (double) 5 / 2; // Resulta em 2.5
### Dica 3: Arrays vs. `ArrayList`
Arrays nativos (`tipo[]`) possuem tamanho imutável e rígido assim que são instanciados na memória. Quando o sistema exige uma lista dinâmica com inclusão e remoção contínua de elementos em tempo de execução, adota-se a estrutura `ArrayList` da API de Coleções do Java (estudada em módulos posteriores).
### Dica 4: Padrões de Nomenclatura Oficiais da Comunidade Java
* **`camelCase` (Variáveis e Métodos):** Inicia com minúscula, unindo palavras com inicial maiúscula (ex.: `calcularImpostoTotal()`, `limiteCredito`).
* **`PascalCase` (Classes e Interfaces):** Todas as palavras iniciam com maiúscula (ex.: `ProcessadorPagamento`, `GerenciadorBancoDeDados`).
* **`UPPER_SNAKE_CASE` (Constantes `final`):** Todas as letras em maiúsculas separadas por sublinhado (ex.: `VALOR_MAXIMO_TENTATIVAS`, `TAXA_SELIC`).
