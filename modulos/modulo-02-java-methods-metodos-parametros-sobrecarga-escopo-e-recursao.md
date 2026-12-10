# Módulo 02 - Java Methods (Métodos, Parâmetros, Sobrecarga, Escopo e Recursão)

> Material de estudo em português. Consulte a seção de créditos e referências no [README](../README.md) antes de redistribuir.

Referência: Barra lateral W3Schools Java -> Seção "Java Methods" (https://www.w3schools.com/java/java_methods.asp)
## 1. Fundamentos de Métodos (Java Methods)
Um método em Java é um bloco de instruções lógicas agrupadas sob um identificador, projetado para executar uma tarefa específica apenas quando é invocado. Métodos são os blocos fundamentais de construção na programação orientada a objetos para estruturar e reaproveitar lógica.
### Princípio DRY (Don't Repeat Yourself)
O objetivo principal da criação de métodos é a reutilização de código. Em vez de reescrever a mesma rotina em múltiplos locais do programa, você define a lógica uma única vez dentro de um método e a chama sempre que necessário. Isso simplifica a manutenção: caso a lógica precise mudar, a alteração é feita em apenas um ponto do sistema.
### Anatomia da Declaração de um Método
A assinatura e o corpo de um método seguem uma estrutura padronizada:
```java
public static void exibirMensagem(String texto) {
    System.out.println(texto);
}
```
Modificador de Acesso (public, private, protected): Determina a visibilidade do método em relação a outras classes do projeto.
Modificador Opcional (static): Indica se o método pertence à classe como um todo (static) ou às instâncias individuais geradas a partir dela.
Tipo de Retorno (void ou tipo de dado): Define a informação que o método devolve a quem o chamou. Quando nenhuma resposta precisa ser devolvida, utiliza-se a palavra-chave void. Caso contrário, declara-se o tipo exato (int, double, String, etc.).
Nome do Método (camelCase): Por convenção em Java, nomes de métodos iniciam com letra minúscula e utilizam maiúsculas para separar palavras internas (ex.: calcularMediaFinal).
Lista de Parâmetros (parâmetros): Valores recebidos pelo método colocados entre parênteses. Podem ser vazios se o método não demandar dados externos.
Corpo do Método { ... }: O bloco delimitado por chaves onde as instruções são efetivamente executadas.
### Métodos static vs. Métodos de Instância
A presença da palavra-chave static dita como o método é executado na memória:
| Característica | Método static | Método de Instância (sem static) |
| --- | --- | --- |
| Vínculo | Pertence diretamente à classe | Pertence ao objeto criado em memória |
| Invocação | Chamado diretamente pelo nome da classe ou método | Exige a criação de um objeto com a palavra new |
| Exemplo de Chamada | MinhaClasse.executar() ou simplesmente executar() | MinhaClasse obj = new MinhaClasse(); obj.executar(); |

### Exemplo Prático: Declaração e Múltiplas Chamadas
```java
public class ExemploMetodos {

    // Declaração de um método estático que não retorna valor (void)
    static void emitirAlerta() {
        System.out.println("Aviso do Sistema: Verificação de rotina concluída.");
    }

    public static void main(String[] args) {
        // Invocando o mesmo bloco de código repetidas vezes sem duplicar lógica
        emitirAlerta();
        emitirAlerta();
        emitirAlerta();
    }
}
```
## 2. Parâmetros, Argumentos e Retorno de Valores (Java Method Parameters)
Os métodos tornam-se dinâmicos ao interagir com o fluxo externo por meio de entrada de dados (parâmetros) e saída de resultados (retorno).
### Parâmetros vs. Argumentos
Embora muitas vezes usados como sinônimos no dia a dia, possuem distinções técnicas claras:
Parâmetro: É a variável declarada na definição da assinatura do método (funciona como um espaço reservado tipado).
Argumento: É o dado real e concreto enviado para o método no momento em que a chamada é realizada.
```java
// 'nome' e 'idade' são PARÂMETROS
static void apresentarPessoa(String nome, int idade) {
    System.out.println(nome + " tem " + idade + " anos.");
}

public static void main(String[] args) {
    // "Carlos" e 28 são ARGUMENTOS passados na chamada
    apresentarPessoa("Carlos", 28);
}
```
### Múltiplos Parâmetros
Ao declarar métodos com múltiplos parâmetros, estes devem ser separados por vírgula. O chamador é obrigado a fornecer os argumentos rigorosamente na mesma ordem e com tipos compatíveis com os definidos.
### Retorno de Valores com return
Quando um método calcula ou produz um dado necessário para as etapas seguintes do programa, ele deve declarar o tipo desse dado no cabeçalho e utilizar a palavra-chave return para enviá-lo de volta ao chamador.
```java
public class Calculadora {

    // Método que devolve um número inteiro
    static int somar(int numeroA, int numeroB) {
        return numeroA + numeroB; // Encerra a execução do método e entrega o resultado
    }

    public static void main(String[] args) {
        // O valor retornado pode ser atribuído a uma variável ou exibido diretamente
        int total = somar(15, 30);
        System.out.println("Total: " + total);
    }
}
```
### Passagem por Valor (Pass-by-Value)
Em Java, todos os argumentos são passados estritamente por valor (pass-by-value). Isso significa que o Java sempre cria uma cópia do dado passado para o parâmetro do método:
Tipos Primitivos (int, double, boolean, etc.): O método recebe uma cópia exata do valor literal. Alterações feitas na variável receptora dentro do método não afetam em hipótese alguma a variável original de quem chamou.
Tipos Referência (Objetos, Arrays): O método recebe uma cópia do endereço de memória (a referência). Assim, ambos apontam para o mesmo objeto no heap. Alterar os atributos internos desse objeto refletirá fora do método, mas reatribuir a variável receptora (obj = new OutroObjeto()) afeta apenas a cópia local da referência.
## 3. Sobrecarga de Métodos (Java Method Overloading)
A sobrecarga de métodos (Method Overloading) ocorre quando múltiplos métodos dentro da mesma classe compartilham o mesmo nome, desde que possuam assinaturas de parâmetros diferentes.
### Requisitos para Sobrecarga Válida
Para que o compilador distinga qual versão do método deve ser invocada, a lista de parâmetros precisa variar em pelo menos um destes aspectos:
Quantidade de parâmetros.
Tipos de dados dos parâmetros.
Ordem dos tipos dos parâmetros.
Regra Crítica: Mudar apenas o tipo de retorno não é suficiente para sobrecarregar um método. A instrução gerará erro de compilação caso a lista de parâmetros permaneça idêntica, pois o compilador não teria como inferir a intenção da chamada em contextos isolados.
### Exemplo Prático de Sobrecarga
```java
public class OperacoesMatematicas {

// Versão 1: Soma dois inteiros
static int somar(int a, int b) {
    return a + b;
}

// Versão 2: Soma três inteiros (variação em quantidade)
static int somar(int a, int b, int c) {
    return a + b + c;
}

// Versão 3: Soma dois números de ponto flutuante (variação em tipos)
static double somar(double a, double b) {
    return a + b;
}

public static void main(String[] args) {
    System.out.println(somar(5, 10));          // Invoca a Versão 1
    System.out.println(somar(5, 10, 20));      // Invoca a Versão 2
    System.out.println(somar(4.5, 3.2));       // Invoca a Versão 3
}
```
}
---
## 4. Escopo de Variáveis (Java Scope)
O escopo refere-se à região do código-fonte onde uma variável declarada é acessível e permanece alocada na memória.
### Escopo de Método (Method Scope)
Variáveis declaradas diretamente dentro do corpo de um método só existem e são acessíveis a partir da linha de sua declaração até o fechamento da chave final do método. Assim que o método conclui a execução, essas variáveis locais deixam de existir na pilha de execução.
```java
static void executarRotina() {
    int contador = 0; // Início do escopo de 'contador'
    System.out.println(contador);
```
} // Fim do escopo de 'contador' (a variável é destruída)
### Escopo de Bloco (Block Scope)
Um bloco é qualquer seção de código contida entre chaves {}. Variáveis declaradas dentro de estruturas como if, for, while ou try têm visibilidade limitada exclusivamente ao interior daquele par de chaves.
```java
public static void main(String[] args) {
    int x = 10;

    if (x > 5) {
        int y = 20; // Escopo de bloco: visível apenas dentro deste if
        System.out.println(x + y); // Funciona perfeitamente
    }

    // System.out.println(y); // ERRO: 'y' não existe fora do bloco 'if'
}
```
### Shadowing (Sombreamento de Variáveis)
Ocorre sombreamento quando uma variável local ou parâmetro de método é declarado com o mesmo identificador de um atributo da classe (variável de instância ou de classe).
A variável de escopo mais interno (local) tem precedência e "esconde" a de escopo mais externo dentro daquele contexto.
Para acessar a variável de instância sombreada em métodos não estáticos, utiliza-se o prefixo explícito this.nomeDaVariavel.
## 5. Recursão em Java (Java Recursion)
Recursão é uma técnica algorítmica onde um método resolve um problema complexo invocando instâncias de si mesmo com entradas sucessivamente menores.
### A Regra de Ouro da Recursão
Todo algoritmo recursivo precisa obrigatoriamente de duas partes fundamentais:
Caso Base (Condição de Parada): Uma instrução condicional simples que não executa uma nova chamada recursiva, interrompendo o ciclo e iniciando a devolução dos resultados.
Passo Recursivo: O momento em que o método chama a si mesmo, passando um subproblema simplificado que converge em direção ao caso base.
Alerta Crítico: Caso o caso base não seja atingido ou seja omitido, as chamadas acumulam-se indefinidamente na memória da pilha de chamadas (Call Stack), resultando no erro fatal java.lang.StackOverflowError.
### Exemplo Prático: Soma Regressiva (Contagem e Acúmulo)
```java
public class RecursaoExemplo {

    // Calcula a soma de todos os números de 1 até k
    public static int somarRegressivo(int k) {
        // Caso Base: interrompe a recursão quando k chega a 0
        if (k <= 0) {
            return 0;
        }

        // Passo Recursivo: k somado ao resultado do próximo subproblema (k - 1)
        return k + somarRegressivo(k - 1);
    }

    public static void main(String[] args) {
        int resultado = somarRegressivo(4);
        System.out.println("Resultado da soma: " + resultado); // 10
    }
}
```
### Fluxo da Pilha de Execução (Call Stack) para somarRegressivo(4)
Fase 1: Empilhamento (Descida até o Caso Base)
```java
  somarRegressivo(4) aguarda: 4 + somarRegressivo(3)
    somarRegressivo(3) aguarda: 3 + somarRegressivo(2)
      somarRegressivo(2) aguarda: 2 + somarRegressivo(1)
        somarRegressivo(1) aguarda: 1 + somarRegressivo(0)
```
somarRegressivo(0) atinge o Caso Base e retorna 0
Fase 2: Desempilhamento e Resolução
somarRegressivo(1) recebe 0 -> calcula 1 + 0 = 1
somarRegressivo(2) recebe 1 -> calcula 2 + 1 = 3
somarRegressivo(3) recebe 3 -> calcula 3 + 3 = 6
```java
  somarRegressivo(4) recebe 6 -> calcula 4 + 6 = 10 (Retorno Final)
```
## 6. Dicas Práticas para Iniciantes
Dica 1 (Responsabilidade Única): Um método de qualidade deve realizar apenas uma tarefa e fazê-la de forma consistente. Se o bloco ultrapassar 20 a 30 linhas ou misturar entrada/saída com lógica de negócios, decomponha o fluxo em métodos menores e nomeados com clareza (ex.: validarCpf(), calcularDesconto()).
Dica 2 (Nomes com Verbos Claros): Batize métodos usando verbos no infinitivo ou termos que indiquem ações explícitas (ex.: obterSaldo, enviarNotificacao, possuiAcessoPermitido). Reserve nomes substantivos e descritivos para variáveis e atributos.
Dica 3 (Quando Evitar Recursão): Apesar de conceitualmente concisa, a recursão demanda espaço contínuo na memória da pilha de chamadas (Call Stack). Para iterações lineares extensas (como percorrer arrays ou coleções com milhares de entradas), estruturas de repetição tradicionais como for ou while são mais eficientes e imunes a estouros de pilha.
Dica 4 (Early Return / Retorno Antecipado): Elimine encadeamentos excessivos de if/else aninhados verificando condições de erro ou entradas inválidas logo nas primeiras linhas do método. Ao disparar um return preventivo, o caminho principal do algoritmo mantém-se limpo e com baixa indentação.
