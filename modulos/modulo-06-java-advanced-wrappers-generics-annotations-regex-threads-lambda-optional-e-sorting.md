# Modulo 06 - Java Advanced (Wrappers, Generics, Annotations, RegEx, Threads, Lambda, Optional e Sorting)

> Material de estudo em português. Consulte a seção de créditos e referências no [README](../README.md) antes de redistribuir.

Referencia oficial: W3Schools Java - Java Advanced
Este modulo aborda os recursos avancados da linguagem Java essenciais para o desenvolvimento de software robusto, seguro em relacao a tipos, performatico e moderno. Ele aprofunda conceitos de orientacao a objetos avancada, metadados, concorrencia e o paradigma funcional introduzido a partir do Java 8.
## 1. Wrapper Classes e Generics (Java Wrapper Classes, Java Generics)
### Wrapper Classes
Em Java, os tipos de dados sao divididos em tipos primitivos (int, boolean, double, etc.) e tipos de referencia (objetos). As Wrapper Classes (classes empacotadoras) fornecem um mecanismo para tratar tipos de dados primitivos como objetos completos. Elas sao fundamentais quando trabalhamos com a Java Collections Framework (como ArrayList, HashMap), que aceita exclusivamente objetos.
| Tipo Primitivo | Wrapper Class correspondente | Pacote nativo |
| --- | --- | --- |
| byte | Byte |  |
| short | Short |  |
| int | Integer |  |
| long | Long |  |
| float | Float |  |
| double | Double |  |
| boolean | Boolean |  |
| char | Character |  |

### Autoboxing, Unboxing e Metodos Utilitarios
O compilador Java automatiza grande parte da conversao entre primitivos e objetos atraves de dois mecanismos:
Autoboxing: A conversao automatica realizada pelo compilador Java de um tipo primitivo para o seu objeto wrapper correspondente.
Unboxing: A conversao reversa automatica de um objeto wrapper para o seu respectivo valor primitivo.
Alem disso, as classes wrapper fornecem metodos estaticos indispensaveis para parsing e manipulacao de formatos textuais.
```java
import java.util.ArrayList;

public class WrapperExemplo {
    public static void main(String[] args) {
        // Autoboxing: o primitivo 42 e automaticamente transformado em Integer
        Integer numeroObjeto = 42; 
        
        // Unboxing: o objeto Integer e automaticamente convertido para primitivo int
        int numeroPrimitivo = numeroObjeto; 

        // Colecoes exigem objetos, portanto usam wrappers
        ArrayList<Double> notas = new ArrayList<>();
```
notas.add(9.5); // Autoboxing de double para Double
```java
        double primeiraNota = notas.get(0); // Unboxing de Double para double

        // Conversoes e Parsing de Strings para tipos numericos
        String texto = "12345";
        int valorConvertido = Integer.parseInt(texto);
        double valorDecimal = Double.parseDouble("3.1415");
        
        // Conversao de wrapper de volta para String
        String textoDoNumero = numeroObjeto.toString();
        
        System.out.println("Valor convertido: " + (valorConvertido + 5)); // 12350
    }
}
```
### Generics (<T>)
Generics permitem parametrizar tipos em classes, interfaces e metodos. Isso significa que podemos projetar uma estrutura sem vincular seu funcionamento a uma classe especifica, preservando a seguranca de tipos (compile-time type safety) e eliminando a necessidade de casts manuais arriscados que poderiam causar excecoes do tipo ClassCastException em tempo de execucao.
```java
// Definicao de uma classe generica com o parametro de tipo <T>
public class Caixa<T> {
    private T conteudo;

    public void guardar(T item) {
        this.conteudo = item;
    }

    public T retirar() {
        return this.conteudo;
    }
}

import java.util.ArrayList;
import java.util.List;

public class GenericsExemplo {
    // Metodo generico capaz de imprimir elementos de qualquer array
    public static <E> void imprimirArray(E[] elementos) {
        for (E elemento : elementos) {
            System.out.print(elemento + " ");
        }
        System.out.println();
    }

    public static void main(String[] args) {
        // Utilizando a classe generica com String
        Caixa<String> caixaDeTexto = new Caixa<>();
```
caixaDeTexto.guardar("Documento Importante");
```java
        String texto = caixaDeTexto.retirar(); // Nenhum cast manual necessario!

        // Utilizando a mesma classe com Integer
        Caixa<Integer> caixaDeNumero = new Caixa<>();
```
caixaDeNumero.guardar(999);
```java
        Integer numero = caixaDeNumero.retirar();

        // Metodo generico em execucao
        String[] nomes = {"Ana", "Carlos", "Beatriz"};
        Integer[] codigos = {101, 202, 303};
        
        imprimirArray(nomes);
        imprimirArray(codigos);
    }
}
```
## 2. Annotations e Expressoes Regulares (Java Annotations, Java RegEx)
### Annotations (Anotacoes)
Anotacoes sao metadados inseridos no codigo-fonte que fornecem instrucoes e informacoes sem alterar diretamente a logica imperativa do programa. Elas sao consumidas pelo compilador para validar regras ou por frameworks (como Spring e Hibernate) em tempo de execucao via Reflection.
As principais anotacoes nativas do pacote java.lang sao:
@Override: Informa ao compilador que o metodo anotado deve sobrescrever obrigatoriamente um metodo de sua superclasse ou interface. Caso ocorra erro de digitacao no nome ou parametros, o compilador barra o build.
@Deprecated: Marca um elemento (classe, metodo ou campo) como obsoleto ou descontinuado, alertando outros desenvolvedores de que o recurso podera ser removido no futuro e sugerindo alternativas.
@SuppressWarnings: Solicita ao compilador que silencie avisos especificos de advertencia, como tipos genericos sem parametrizacao (unchecked) ou uso de codigo obsoleto (deprecation).
```java
class ServicoAntigo {
    @Deprecated
    public void conectarLegado() {
        System.out.println("Conexao legada em uso. Migre para conectarV2().");
    }

    public void conectarV2() {
        System.out.println("Conexao moderna ativa.");
    }
}

class ServicoModerno extends ServicoAntigo {
    @Override
    public void conectarV2() {
        System.out.println("Servico moderno configurado com sucesso.");
    }

    @SuppressWarnings("deprecation")
    public void executarCompatibilidade() {
        // O compilador nao exibira warning aqui gracas ao @SuppressWarnings
        conectarLegado(); 
    }
}
```
### RegEx (Expressoes Regulares)
Expressoes Regulares definem padroes de busca e validacao textual. No Java, o suporte avancado e centralizado no pacote java.util.regex, composto principalmente por:
Pattern: A representacao compilada de um padrao de expressao regular.
Matcher: O motor de processamento que percorre a sequencia de caracteres comparando-a com o padrao do Pattern.
Alem disso, a classe String oferece metodos de conveniencia como .matches(regex), .replaceAll(regex, substituto) e .split(regex).
```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class RegExExemplo {
    public static void main(String[] args) {
        String texto = "Pedidos confirmados: ID-1042, ID-5589 e ID-9931.";
        
        // Padrao para capturar identificadores no formato ID- seguido de 4 digitos
        String regex = "ID-\\d{4}";
        
        Pattern pattern = Pattern.compile(regex);
        Matcher matcher = pattern.matcher(texto);

        // Varre a String buscando todas as ocorrencias
        System.out.println("Codigos encontrados:");
        while (matcher.find()) {
            System.out.println("Encontrado: " + matcher.group() + 
```
" na posicao [" + matcher.start() + " a " + matcher.end() + "]");
```java
        }

        // Metodos diretos da classe String
        String email = "contato@empresa.com";
        boolean emailValido = email.matches("^[\\w.-]+@[\\w.-]+\\.[a-z]{2,}$");
        System.out.println("E-mail valido: " + emailValido);

        String sanitizada = texto.replaceAll("ID-\\d{4}", "[CONFIDENCIAL]");
        System.out.println("Texto mascarado: " + sanitizada);
    }
}
```
## 3. Concorrencia e Threads (Java Threads)
### O que sao Threads?
Threads representam caminhos de execucao independentes dentro de um mesmo programa. O uso de threads permite a execucao paralela ou concorrente de multiplas tarefas simultaneas (como efetuar download de dados em segundo plano enquanto a interface grafica permanece responsiva ao usuario).
### Formas de criacao: Estendendo Thread vs. Implementando Runnable
Estendendo a classe Thread: Menos flexivel, pois o Java nao suporta heranca multipla. Se a classe estende Thread, ela nao podera estender nenhuma outra.
Implementando a interface Runnable: Abordagem recomendada e padrao na industria, pois desacopla a tarefa a ser executada da infraestrutura de gerenciamento de threads e mantem a classe livre para estender outras classes.
```java
// Abordagem 1: Estendendo Thread
class TarefaThread extends Thread {
    @Override
    public void run() {
        System.out.println("Executando via heranca de Thread: " + Thread.currentThread().getName());
    }
}

// Abordagem 2: Implementando Runnable (Recomendada)
class TarefaRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println("Executando via interface Runnable: " + Thread.currentThread().getName());
    }
}
```
### Ciclo de Vida e Execucao: .start() vs. .run()
.start(): Aloca novos recursos no sistema operacional, cria uma nova pilha de execucao e invoca o metodo run() dentro dessa nova thread.
.run(): Se invocado diretamente, age como uma chamada de metodo normal, executando o codigo de forma sequencial na mesma thread corrente (bloqueando o fluxo principal).
Thread.sleep(milis): Suspende temporariamente a execucao da thread atual por um determinado periodo de tempo.
.isAlive(): Retorna um valor booleano indicando se a thread ja foi iniciada e ainda nao concluiu suas tarefas.
```java
public class ThreadCicloExemplo {
    public static void main(String[] args) {
        Thread thread1 = new Thread(new TarefaRunnable(), "Worker-1");
        
        // Forma correta de inicializar execucao paralela
```
thread1.start();
```java
        System.out.println("A Worker-1 esta viva? " + thread1.isAlive());

        try {
            // Suspende a thread principal (main) por 1 segundo
            Thread.sleep(1000); 
```
} catch (InterruptedException e) {
```java
            System.err.println("Thread interrompida: " + e.getMessage());
        }

        System.out.println("Execucao da Main finalizada.");
    }
}
```
### Problemas de Concorrencia: Condicoes de Corrida (Race Conditions)
Quando duas ou mais threads tentam acessar e modificar um recurso compartilhado (como uma variavel na memoria) de maneira desordenada e simultanea, temos uma Race Condition. Para evitar incoerencias nos dados, o Java oferece blocos sincronizados (synchronized) e tipos atomicos.
```java
class Contador {
    private int valor = 0;

    // A palavra-chave synchronized garante que apenas uma thread por vez execute este metodo
    public synchronized void incrementar() {
```
valor++;
```java
    }

    public int getValor() {
        return valor;
    }
}
```
## 4. Expressoes Lambda, Optional e Ordenacao Avancada
### Expressoes Lambda (Java 8+)
Expressoes Lambda trazem conceitos de programacao funcional ao Java, permitindo escrever instancias de classes anonimas de forma sucinta e expressiva.
Uma expressao Lambda e aplicavel a qualquer Interface Funcional (uma interface que declara exatamente um unico metodo abstrato, frequentemente anotada com @FunctionalInterface), tais como:
Predicate<T>: Recebe um argumento T e retorna um boolean (test(T t)).
Function<T, R>: Recebe um argumento T e retorna um resultado R (apply(T t)).
Consumer<T>: Recebe um argumento T, executa uma acao e nao retorna nada (accept(T t)).
Sintaxe basica: (parametros) -> expressao ou (parametros) -> { instrucoes; }
### Integracao Pratica com Colecoes e Streams
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class LambdaStreamExemplo {
    public static void main(String[] args) {
        List<String> cidades = new ArrayList<>(Arrays.asList("Sao Paulo", "Curitiba", "Salvador", "Manaus"));

        // Uso do Consumer com forEach
```
cidades.forEach(cidade -> System.out.println("Visite: " + cidade));
```java
        // Remocao baseada em Predicate
```
cidades.removeIf(cidade -> cidade.startsWith("S"));
```java
        // Fluxo com a Stream API: filtrar, transformar e coletar
        List<String> resultado = cidades.stream()
```
.filter(nome -> nome.length() > 6)
.map(String::toUpperCase) // Method Reference equivalente a s -> s.toUpperCase()
.toList();
```java
        System.out.println("Filtradas e em caixa alta: " + resultado);
    }
}
```
### Java Optional (Optional<T>)
Introduzido no Java 8, Optional<T> e um container de objeto que pode conter um valor nao-nulo ou estar vazio. O proposito principal do Optional e explicitar na assinatura de metodos a possibilidade de ausencia de valor, prevenindo a temida excecao NullPointerException.
Criacao:
Optional.of(valor): Espera um valor obrigatoriamente nao-nulo (lanca NullPointerException se for nulo).
Optional.ofNullable(valor): Cria um Optional que pode ou nao conter nulo (se for nulo, cria um Optional vazio).
Optional.empty(): Cria deliberadamente um container vazio.
Consumo Seguro:
.isPresent() / .isEmpty(): Checam a existencia de valor.
.orElse(padrao): Retorna o valor contido ou um valor default de fallback.
.orElseGet(Supplier): Retorna o valor contido ou executa uma funcao fornecedora caso esteja vazio.
.orElseThrow(Supplier): Retorna o valor ou lanca uma excecao especifica caso vazio.
.map(Function): Aplica uma transformacao funcional caso o valor exista.
```java
import java.util.Optional;

public class OptionalExemplo {
    public static Optional<String> buscarUsuarioPorId(int id) {
        if (id == 1) {
            return Optional.of("Alice Silva");
        }
        return Optional.empty(); // Nao encontrou, retorna container vazio
    }

    public static void main(String[] args) {
        Optional<String> usuario = buscarUsuarioPorId(2);

        // Consumo seguro com orElse
        String nomeExibicao = usuario.orElse("Usuario Convidado");
        System.out.println("Nome: " + nomeExibicao);

        // Transformacao funcional segura
        buscarUsuarioPorId(1)
```
.map(String::toUpperCase)
.ifPresent(nome -> System.out.println("Encontrado: " + nome));
```java
    }
}
```
### Ordenacao Avancada: Comparable vs. Comparator

| Caracteristica | Comparable<T> | Comparator<T> |
| --- | --- | --- |
| Definicao | Define a ordem natural padrao do objeto. | Define regras de ordenacao customizadas ou alternativas. |
| Localizacao | Implementado dentro da propria classe de dominio. | Implementado em classes externas, lambdas ou referencias a metodos. |
| Metodo principal | int compareTo(T outro) | int compare(T o1, T o2) |
| Impacto no codigo | Modifica a classe original (implements Comparable). | Nao exige alteracao no codigo-fonte da classe do objeto. |

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
```
class Produto implements Comparable {
private String nome;
private double preco;
```java
public Produto(String nome, double preco) {
    this.nome = nome;
    this.preco = preco;
}

public String getNome() { return nome; }
public double getPreco() { return preco; }

// Ordem natural: ordenacao alfabetica por nome
@Override
public int compareTo(Produto outro) {
    return this.nome.compareTo(outro.nome);
}

@Override
public String toString() {
    return nome + " (R$ " + preco + ")";
}
```
}
public class SortingExemplo {
public static void main(String[] args) {
List catalogo = new ArrayList<>();
catalogo.add(new Produto("Teclado Mecanico", 350.0));
catalogo.add(new Produto("Monitor 27pol", 1200.0));
catalogo.add(new Produto("Mouse Gamer", 150.0));
```java
    // 1. Ordenacao Natural (Comparable: por nome)
    Collections.sort(catalogo);
    System.out.println("Ordem Natural: " + catalogo);

    // 2. Ordenacao Customizada (Comparator: por preco crescente)
```
catalogo.sort(Comparator.comparingDouble(Produto::getPreco));
```java
    System.out.println("Por Preco Crescente: " + catalogo);

    // 3. Ordenacao Composta: primeiro por preco, depois por nome reverso
```
catalogo.sort(Comparator.comparingDouble(Produto::getPreco)
.thenComparing(Comparator.comparing(Produto::getNome).reversed()))
;
}
}
## 5. Dicas Praticas para Iniciantes neste Modulo
### Dica 1: Cuidado com NullPointerException no Unboxing
Ao trabalhar com Wrapper Classes, lembre-se de que o Java tenta converter automaticamente o objeto para primitivo quando necessario. Se o objeto wrapper for `null`, a JVM tentara invocar internamente metodos como `.intValue()` na referencia nula, resultando em um lancamento imediato de `NullPointerException`.
```java
Integer codigo = null;
int codigoPrimitivo = codigo; // Lanca NullPointerException em tempo de execucao!
```
Boas praticas: Realize validacao previa contra null ou use tipos primitivos caso o valor nunca deva ser ausente.
### Dica 2: Implemente Runnable, nao estenda Thread
Prefira sempre implementar Runnable (ou utilizar pools de threads como ExecutorService) em vez de estender a classe Thread. Como o Java suporta apenas heranca simples (uma unica classe base), ao estender Thread sua classe perde a possibilidade de estender qualquer outra classe de negocio. Alem disso, separar a logica da tarefa (Runnable) da gerencia de execucao e um principio basico de design de software limpo.
### Dica 3: Regra de ouro do Optional
Evite invocar .get() diretamente em um objeto Optional sem ter certeza absoluta de que ele contem um valor. Chamar optional.get() em um container vazio lanca NoSuchElementException, o que anula todo o beneficio do Optional ao substituir uma excecao de ponteiro nulo por outra de busca inexistente.
Boas praticas: Utilize combinacoes com .orElse(), .orElseGet(), .orElseThrow() ou .ifPresent().
### Dica 4: Reutilize Pattern em Expressoes Regulares
A compilacao de uma expressao regular via Pattern.compile(...) e uma operacao computacionalmente pesada, pois analisa e constroi uma maquina de estados finita. Se voce precisa validar entradas repetitivas (como CPFs, telefones ou e-mails em loops ou endpoints de APIs), compile o padrao apenas uma vez e armazene-o em uma constante static final.
```java
// Recomendado: compila uma unica vez durante a carga da classe
private static final Pattern PADRAO_EMAIL = Pattern.compile("^[\\w.-]+@[\\w.-]+\\.[a-z]{2,}$");

public boolean validarEmail(String email) {
    return PADRAO_EMAIL.matcher(email).matches();
}
```
