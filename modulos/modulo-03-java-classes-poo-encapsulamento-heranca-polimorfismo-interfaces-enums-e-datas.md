# Modulo 03 - Java Classes (POO, Encapsulamento, Heranca, Polimorfismo, Interfaces, Enums e Datas)

> Material de estudo em português. Consulte a seção de créditos e referências no [README](../README.md) antes de redistribuir.

Referencia de Estudo: Conteudo baseado na secao "Java Classes" da documentacao da barra lateral do W3Schools Java.
## 1. Classes, Objetos, Atributos, Metodos e Construtores
A Programacao Orientada a Objetos (POO) e o paradigma central da linguagem Java. Ela organiza o desenvolvimento em torno de estruturas do mundo real, aproximando a logica de programacao dos conceitos do dominio do problema.
### Conceito de POO: Classe vs. Objeto
Classe: Funciona como um molde, modelo estrutural ou planta arquitetonica. Ela define o conjunto de caracteristicas (atributos) e acoes possiveis (metodos) que os itens baseados nela terao.
Objeto: E a instancia real da classe construida na memoria Heap por meio da palavra-chave new. Um unico molde pode originar multiplos objetos com estados proprios.
```java
// Definicao da classe (molde)
public class Carro {
    String marca;
    int ano;
}

// Instanciacao dos objetos
public class Main {
    public static void main(String[] args) {
        Carro carroA = new Carro(); // Instancia 1
```
carroA.marca = "Toyota";
carroA.ano = 2022;
```java
        Carro carroB = new Carro(); // Instancia 2
```
carroB.marca = "Honda";
carroB.ano = 2024;
```java
    }
}
```
### Atributos e Metodos da Classe
Acesso via operador ponto (.): Utilizado para atribuir ou ler o valor de campos, bem como disparar metodos do objeto instanciado.
Modificador final: Quando aplicado a atributos, transforma-os em constantes de atribuicao unica. Uma vez definido, o valor nao podera mais ser alterado.
Metodos static vs. Metodos de Instancia:
Metodos static pertencem diretamente a definicao da classe, nao demandando criacao de instancia (new) para execucao (ex.: Math.sqrt() ou funcoes utilitarias).
Metodos de instancia operam nos dados individuais de um objeto especifico e dependem de sua criacao previa.
```java
public class Calculadora {
final double PI = 3.14159; // Atributo imutavel (constante)

// Metodo estatico: acessado diretamente via Calculadora.somar(...)
public static int somar(int a, int b) {
    return a + b;
}

// Metodo de instancia: requer Calculadora calc = new Calculadora();
public void exibirMensagem() {
    System.out.println("Operacao concluida com sucesso.");
}
```
}
### Construtores
O construtor e um bloco funcional especial responsavel por inicializar os dados de um objeto no momento da sua criacao com `new`. Possui o mesmo nome da classe e nao possui declaracao de tipo de retorno (nem mesmo `void`).
* **Construtor Padrao:** Se nenhum construtor for explicitamente declarado, o compilador Java insere automaticamente um construtor sem parametros. Caso um construtor customizado seja escrito, o construtor padrao deixa de existir a menos que seja reescrito explicitamente.
* **Sobrecarga de Construtores (Overloading):** Declaracao de multiplos construtores que compartilham o mesmo nome, porem com listas de parametros diferentes (tipos, quantidades ou ordens).
```java
public class Usuario {
    String nome;
    int idade;

    // Construtor padrao explicito
    public Usuario() {
        this.nome = "Anonimo";
        this.idade = 0;
    }

    // Construtor parametrizado
    public Usuario(String nome, int idade) {
        this.nome = nome;
        this.idade = idade;
    }
}
```
### A Palavra-Chave this
A referencia this aponta para a instancia corrente que esta executando o codigo:
Resolucao de sombreamento de variaveis (Shadowing): Diferencia o atributo da classe do parametro de entrada quando ambos possuem o mesmo identificador (this.nome = nome;).
Encadeamento de construtores (this(...)): Permite que um construtor delegue a construcao para outro construtor da mesma classe, reduzindo duplicacao. Deve obrigatoriamente ser a primeira linha do corpo do construtor.
```java
public class Produto {
    String codigo;
    double preco;

    public Produto(String codigo) {
```
this(codigo, 0.0); // Delega para o construtor abaixo
```java
    }

    public Produto(String codigo, double preco) {
        this.codigo = codigo; // 'this.codigo' e o atributo; 'codigo' e o parametro
        this.preco = preco;
    }
}
```
## 2. Modificadores e Encapsulamento
Os modificadores ajustam a visibilidade de membros e definem comportamentos estruturais especificos de classes e variaveis.
### Modificadores de Acesso
public: O elemento fica visivel e acessivel a partir de qualquer classe em qualquer pacote.
private: Visivel exclusivamente dentro do corpo da propria classe onde foi declarado.
protected: Acessivel por todas as classes situadas no mesmo pacote e tambem por subclasses em pacotes externos.
Padrao (package-private / sem modificador explicito): Acessivel exclusivamente por classes que pertencem ao mesmo pacote.
### Modificadores de Nao-Acesso
final: Impede modificacoes (variaveis tornam-se constantes, metodos nao podem ser sobrescritos e classes nao podem ser herdadas).
static: Vincula o membro a definicao da classe ao inves de ligar a instancias concretas.
abstract: Declara metodos sem implementacao de corpo ou classes que nao admitem instanciacao direta.
transient: Sinaliza ao mecanismo de serializacao nativo do Java que o campo deve ser ignorado na persistencia de estado.
synchronized: Garante que apenas uma thread por vez execute determinado bloco ou metodo critico.
volatile: Informa a JVM e ao hardware que leituras e escritas da variavel devem ser sincronizadas diretamente com a memoria principal.
### Encapsulamento
O encapsulamento visa blindar o estado interno de um objeto contra modificacoes externas desordenadas. Para alcanca-lo:
Os campos/atributos sao declarados como private.
Metodos publicos de leitura (get) e gravacao (set) sao fornecidos para intermediar alteracoes, aplicando validacoes e mantendo a integridade dos dados.
```java
public class ContaBancaria {
    private double saldo; // Atributo privado e protegido

    public double getSaldo() {
        return this.saldo;
    }

    public void depositar(double valor) {
        if (valor > 0) {
            this.saldo += valor;
```
} else {
```java
            System.out.println("Valor de deposito invalido.");
        }
    }
}
```
### Pacotes e API (package / import)
package: Define o namespace logico e a organizacao fisica em pastas no disco, evitando colisoes de nomes entre classes.
import: Torna classes nativas da biblioteca padrao do Java (ex.: java.util.List) ou de bibliotecas externas acessiveis sem a necessidade de referenciar seu nome completo (Fully Qualified Name).
```java
package br.com.empresa.financeiro; // Declaracao de pacote

import java.util.ArrayList;        // Importacao especifica
import java.time.LocalDate;

public class RelatorioContabil {
    // Uso simplificado das classes importadas
}
```
## 3. Heranca, Polimorfismo e super
Estes mecanismos promovem o reaproveitamento estrutural de codigo e a extensibilidade de sistemas orientados a objetos.
### Heranca (extends)
Permite derivar uma nova classe (subclasse ou filha) a partir de uma classe preexistente (superclasse ou pai). A subclasse herda automaticamente todos os atributos e metodos nao privados.
Heranca Simples: No Java, uma classe so pode estender diretamente uma unica superclasse (single inheritance).
```java
public class Funcionario {
    String nome;
    double salario;

    public void trabalhar() {
        System.out.println(nome + " esta realizando suas tarefas.");
    }
}

public class Gerente extends Funcionario {
    int tamanhoEquipe;

    public void realizarReuniao() {
        System.out.println(nome + " convocou a equipe.");
    }
}
```
### Polimorfismo
O polimorfismo e o principio pelo qual multiplas classes filhas podem responder de maneiras distintas a uma mesma mensagem de metodo herdada da superclasse.
A anotacao @Override documenta e valida junto ao compilador que o metodo abaixo esta de fato reescrevendo um comportamento da superclasse.
```java
public class Animal {
    public void emitirSom() {
        System.out.println("Som generico de animal");
    }
}

public class Cachorro extends Animal {
    @Override
    public void emitirSom() {
        System.out.println("Au Au!");
    }
}

public class Gato extends Animal {
    @Override
    public void emitirSom() {
        System.out.println("Miau!");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal meuAnimal1 = new Cachorro();
        Animal meuAnimal2 = new Gato();

        // O tipo da referencia e Animal, mas o comportamento e polimorfico
```
meuAnimal1.emitirSom(); // Imprime: Au Au!
meuAnimal2.emitirSom(); // Imprime: Miau!
```java
    }
}
```
### A Palavra-Chave super
Usada para acessar recursos diretos da superclasse:
Invocacao de Construtores (super(...)): Inicializa o construtor da classe pai. Obrigatoriamente deve ser a primeira instrucao do construtor da subclasse.
Acesso a Membros: Executa uma versao original do metodo da superclasse que tenha sido sobrescrita (super.emitirSom()).
```java
public class Engenheiro extends Funcionario {
    String crea;

    public Engenheiro(String nome, double salario, String crea) {
```
super(); // Invoca o construtor da classe Funcionario
```java
        this.nome = nome;
        this.salario = salario;
        this.crea = crea;
    }

    @Override
    public void trabalhar() {
        super.trabalhar(); // Executa o metodo original da superclasse
        System.out.println("Elaborando projetos de engenharia.");
    }
}
```
## 4. Abstracao, Interfaces, Classes Internas e Anonimas
Mecanismos de abstracao separam a definicao de contratos operacionais de suas implementacoes concretas.
### Abstracao (abstract)
Classes Abstratas: Sao classes declaradas com o modificador abstract. Nao podem ser instanciadas via new. Servem como modelo base para subclasses e podem conter atributos, construtores e metodos concretos com corpo, alem de metodos abstratos.
Metodos Abstratos: Assinaturas de metodos que nao possuem corpo ({}) e terminam em ponto e virgula. Toda subclasse concreta que herdar a classe abstrata e forcada a implementa-los.
```java
public abstract class FormaGeometrica {
    // Metodo abstrato: sem corpo
    public abstract double calcularArea();

    // Metodo concreto: com corpo
    public void exibirTipo() {
        System.out.println("Forma geometrica bidimensional");
    }
}

public class Retangulo extends FormaGeometrica {
    private double largura;
    private double altura;

    public Retangulo(double largura, double altura) {
        this.largura = largura;
        this.altura = altura;
    }

    @Override
    public double calcularArea() {
        return largura * altura;
    }
}
```
### Interfaces (interface e implements)
Interfaces representam contratos de servico puros.
Por padrao, todos os atributos de uma interface sao implicitamente public static final.
Uma classe Java pode implementar multiplas interfaces (class Carro implements Veiculo, Rastreavel).
Novidades do Java 8+: Introducao de metodos default (permitem metodos com implementacao padrao nas interfaces, facilitando evolucao de APIs) e metodos static (metodos utilitarios proprios da interface).
```java
public interface Autenticavel {
    boolean login(String usuario, String senha);

    // Metodo default com corpo
```
default void emitirLogAcesso(String usuario) {
```java
        System.out.println("Tentativa de acesso pelo usuario: " + usuario);
    }
}
```
### Tabela Comparativa: Classe Abstrata vs. Interface

| Criterio | Classe Abstrata | Interface |
| --- | --- | --- |
| Heranca / Implementacao | Heranca simples (extends). Permite apenas uma por classe. | Implementacao multipla (implements). Uma classe suporta varias interfaces. |
| Atributos | Pode conter atributos de instancia convencionais, estaticos, mutaveis ou imutaveis. | Aceita apenas constantes publicas (public static final). Nao possui estado de instancia. |
| Construtores | Possui construtores proprios (acionados via super(...)). | Nao admite construtores nem instanciacao direta. |
| Metodos Concretos | Suporta qualquer metodo concreto com qualquer modificador de acesso. | Permite metodos concretos apenas via palavras-chave default e static (Java 8+). |
| Cenario de Escolha | Compartilhar estado, codigo comum e estabelecer relacoes fortes de identidade ("E um"). | Estabelecer protocolos operacionais padronizados entre classes independentes ("Faz um"). |

### Classes Internas (Inner Classes) e Classes Anonimas
Inner Classes: Classes aninhadas dentro de outra classe. Uteis para agrupar logicamente classes usadas apenas em um unico contexto e aumentar o encapsulamento.
Static Nested Classes: Classes aninhadas que usam static; nao possuem vinculo ou acesso direto aos membros de instancia da classe exterior.
Classes Anonimas: Permitem declarar e instanciar uma classe ao mesmo tempo sem dar um nome a ela. Sao uteis para criar implementacoes pontuais e unicas de interfaces ou classes abstratas.
```java
// Exemplo de classe anonima implementando uma interface
Runnable tarefa = new Runnable() {
    @Override
    public void run() {
        System.out.println("Executando tarefa pontual em classe anonima.");
    }
```
};
tarefa.run();
## 5. Enums, Entrada de Dados e Datas Modernas
### Enums (enum)
Representam um tipo especial de dado que define um conjunto fixo e fechado de constantes tipadas. Diferente de outras linguagens onde enums sao meros numeros inteiros, no Java enums sao tipos completos que podem declarar atributos, construtores privados e metodos.
```java
public enum StatusPedido {
```
PENDENTE("Aguardando Confirmacao"),
PAGO("Pagamento Recebido"),
```java
    CANCELADO("Pedido Anulado");

    private final String descricao;

    // Construtor obrigatoriamente privado
```
StatusPedido(String descricao) {
```java
        this.descricao = descricao;
    }

    public String getDescricao() {
        return descricao;
    }
}
```
### Entrada do Usuario (Scanner)
Para interacao via terminal de comando, a biblioteca padrao do Java fornece a classe java.util.Scanner.
Leitura de valores: Metodos comuns incluem nextLine() para cadeias de caracteres, nextInt() para inteiros e nextDouble() para valores de ponto flutuante.
Cuidado com o Buffer: Metodos como nextInt() consom apenas os digitos numericos, deixando o caractere de quebra de linha (\n) gerado pela tecla Enter pendente no buffer de entrada.
```java
import java.util.Scanner;

public class LeituraConsole {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Informe sua idade: ");
        int idade = scanner.nextInt();
```
scanner.nextLine(); // Limpeza necessaria do buffer de quebra de linha
```java
        System.out.print("Informe seu nome completo: ");
        String nome = scanner.nextLine();

        System.out.println("Nome: " + nome + ", Idade: " + idade);
```
scanner.close();
```java
    }
}
```
### Datas e Horas Modernas (java.time)
A partir do Java 8, a manipulacao temporal e padronizada pelo pacote java.time. Seus componentes sao imutaveis e thread-safe:
LocalDate: Modela apenas a data civil (ano, mes, dia).
LocalTime: Modela apenas o horario sem fuso horario (hora, minuto, segundo, nanossegundos).
LocalDateTime: Modela uma data combinada com horario civil.
DateTimeFormatter: Realiza a formatacao de objetos temporais em texto legivel e o parse inverso a partir de strings.
```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class ExemploDatas {
    public static void main(String[] args) {
        LocalDate hoje = LocalDate.now();
        System.out.println("Data atual: " + hoje);

        LocalDateTime momentoAtual = LocalDateTime.now();
        DateTimeFormatter formatador = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss");
        
        String formatado = momentoAtual.format(formatador);
        System.out.println("Data e hora formatadas: " + formatado);

        LocalDate parsedDate = LocalDate.parse("25/12/2025", DateTimeFormatter.ofPattern("dd/MM/yyyy"));
        System.out.println("Data convertida: " + parsedDate);
    }
}
```
## 6. Dicas Praticas para Iniciantes neste Modulo
### Dica 1: Encapsulamento de Verdade
Evite a armadilha de criar metodos get e set indiscriminadamente para cada campo da classe por mera forca de habito. Se uma propriedade puder ser alterada livremente por qualquer agente externo sem nenhuma regra ou checagem, o encapsulamento foi quebrado. Prefira sempre que possivel utilizar metodos de negocio que expressem intencoes reais do sistema (ex.: conta.sacar(valor) ao inves de conta.setSaldo(novoSaldo)).
### Dica 2: Programe Voltado para Interfaces
Adote a boa pratica de declarar as variaveis de referencia e parametros de metodos utilizando o tipo da interface mais generica possivel, e nao a classe concreta da implementacao (ex.: List<String> nomes = new ArrayList<>(); ao inves de ArrayList<String> nomes = new ArrayList<>();). Essa abordagem reduz acoplamento e permite trocar a implementacao interna no futuro sem impactar o restante do software.
### Dica 3: Armadilha do Buffer no Scanner
Ao misturar a leitura de dados numericos como nextInt() ou nextDouble() com leituras de texto via nextLine(), a tecla Enter pressionada pelo usuario fica parada no buffer do teclado. A invocacao subsequente do nextLine() le essa quebra de linha imediatamente e retorna uma string vazia antes que o usuario digite. Lembre-se sempre de inserir uma chamada vazia a scanner.nextLine(); para esvaziar o buffer antes de capturar novo texto.
### Dica 4: Datas Modernas em Java
Evite tutoriais e respostas antigas da internet que ainda utilizam as classes legadas java.util.Date e java.util.Calendar. Essas classes sao notoriamente problematicas por serem mutaveis, nao seguras para execucao com multiplas threads e apresentarem APIs confusas (como meses indexados com base zero). Em qualquer aplicacao moderna e desafios tecnicos, utilize unicamente as classes do pacote java.time (LocalDate, LocalDateTime, Instant e DateTimeFormatter).
