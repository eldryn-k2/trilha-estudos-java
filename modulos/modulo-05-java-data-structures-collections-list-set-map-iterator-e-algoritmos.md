# Módulo 05 - Java Data Structures (Collections, List, Set, Map, Iterator e Algoritmos)

> Material de estudo em português. Consulte a seção de créditos e referências no [README](../README.md) antes de redistribuir.

Referência: Barra lateral W3Schools Java -> Seção "Java Data Structures" (https://www.w3schools.com/java/java_data_structures.asp)
## 1. Visão Geral de Estruturas de Dados e Java Collections Framework (Data Structures, Collections)
Uma estrutura de dados (Data Structure) é uma forma organizada de armazenar, gerenciar e manipular dados na memória para que possam ser acessados e modificados de maneira eficiente. No Java, o Java Collections Framework (JCF) fornece uma arquitetura unificada de interfaces e classes pré-construídas que simplificam drasticamente o desenvolvimento de software.
### Por que usar Collections em vez de Arrays comuns?
Em Java básico, utilizamos vetores fixos (arrays convencionais, como int[] ou String[]). No entanto, eles apresentam limitações críticas para aplicações do mundo real:
Tamanho Fixo vs. Dinâmico: Um array tem tamanho imutável após ser instanciado. Para adicionar um elemento extra além da capacidade inicial, é necessário criar um novo array maior e copiar todos os dados manualmente. As Collections crescem e diminuem dinamicamente conforme a demanda.
Algoritmos e Métodos Prontos: Collections oferecem métodos nativos para inserção direta (add), busca (contains, indexOf), remoção (remove), limpeza (clear) e ordenação (sort). Com arrays comuns, essas operações exigem a escrita manual de loops e checagem de limites.
Abstração e Flexibilidade: Com Collections, o código pode depender de interfaces (List, Set, Map), permitindo alternar a implementação interna (por exemplo, de ArrayList para LinkedList) sem quebrar a lógica de negócio do sistema.
### Visão Geral da Hierarquia do Pacote java.util
O framework de coleções está contido no pacote java.util. Ele é estruturado em torno de interfaces fundamentais:
Collection: A interface raiz da hierarquia principal de elementos individuais.
List: Coleção ordenada baseada em índice que aceita elementos duplicados.
Set: Coleção que não aceita elementos duplicados, representando conjuntos matemáticos.
Queue: Estrutura do tipo fila (FIFO - First In, First Out), voltada para processamento de elementos antes da execução.
Map: Interface independente que não estende Collection. Mapeia pares de Chave -> Valor (Key-Value), onde cada chave deve ser única.
Collections: Classe utilitária repleta de métodos estáticos para ordenar, baralhar, pesquisar e sincronizar coleções.
### Regra Fundamental: Armazenamento Exclusivo de Objetos
As Collections do Java trabalham exclusivamente com referências a objetos, nunca com tipos primitivos (int, double, boolean, char). Para armazenar primitivos, utilizamos as classes empacotadoras correspondentes (Wrapper Classes):
```java
int -> Integer
double -> Double
boolean -> Boolean
char -> Character
```
O compilador Java aplica o Autoboxing (conversão automática de primitivo para objeto) e o Unboxing (conversão de objeto para primitivo), facilitando a sintaxe:
```java
import java.util.ArrayList;

// Incorreto: ArrayList<int> numeros = new ArrayList<int>(); // Erro de compilação!
// Correto:
ArrayList<Integer> numeros = new ArrayList<Integer>();
```
numeros.add(10); // Autoboxing: 10 primitivo vira Integer.valueOf(10)
```java
int primeiro = numeros.get(0); // Unboxing: Integer vira int primitivo
```
## 2. Listas: ArrayList, LinkedList e Ordenação (List, ArrayList, LinkedList, List Sorting)
A interface List representa uma sequência de elementos acessíveis por um índice numérico iniciado em zero (0, 1, 2...). É a estrutura mais utilizada no dia a dia do desenvolvimento Java.
### Características da Interface List
Ordenada por inserção/índice: O elemento inserido na posição zero permanece lá a menos que seja explicitamente movido ou removido.
Permite duplicatas: O mesmo valor pode se repetir indefinidamente em índices distintos.
### ArrayList vs. LinkedList

| Característica | ArrayList | LinkedList |
| --- | --- | --- |
| Estrutura Interna | Array redimensionável dinamicamente | Lista duplamente encadeada (nós apontando para anterior e próximo) |
| Leitura por índice (.get(i)) | Ultra rápida: O(1) constante | Lenta: O(n) linear (precisa percorrer os nós do início ou fim) |
| Inserção/Remoção no Início/Fim | Requer realocação de elementos no início O(n) | Muito rápida: O(1) sem realocar memória (addFirst, removeFirst) |
| Uso de Memória | Baixo overhead | Maior consumo (cada nó guarda ponteiros para anterior e próximo) |
| Quando Escolher | Padrão para quase todos os casos: consultas frequentes e iterações | Casos específicos de filas, pilhas ou muitas inserções nas pontas |

### Métodos Essenciais de Listas
add(E elemento): Adiciona o elemento ao final da lista.
add(int index, E elemento): Insere o elemento na posição especificada, deslocando os demais.
get(int index): Retorna o elemento localizado no índice especificado.
set(int index, E elemento): Substitui o elemento no índice por outro valor.
remove(int index) / remove(Object o): Remove por posição ou pelo primeiro valor correspondente.
size(): Retorna a quantidade atual de itens na lista.
contains(Object o): Retorna true se o item existir na lista.
clear(): Esvazia completamente a lista.
### Exemplo Prático com ArrayList e LinkedList
```java
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;
```
public class ExemploListas {
public static void main(String[] args) {
// Declaração recomendada: Interface List como tipo de referência
List linguagens = new ArrayList();
linguagens.add("Java");
linguagens.add("Python");
linguagens.add("C++");
```java
    // Acessando e modificando elementos
    System.out.println("Item no índice 1: " + linguagens.get(1)); // Python
```
linguagens.set(1, "TypeScript"); // Substitui Python por TypeScript
```java
    // Verificando existência e tamanho
    if (linguagens.contains("Java")) {
        System.out.println("Total de itens: " + linguagens.size());
    }

    // LinkedList para operações nas extremidades
    LinkedList<String> filaAtendimento = new LinkedList<String>();
```
filaAtendimento.add("Carlos");
filaAtendimento.addFirst("Ana");  // Inserção no início O(1)
filaAtendimento.addLast("Bruna"); // Inserção no final O(1)
```java
    System.out.println("Primeiro a ser atendido: " + filaAtendimento.removeFirst())
```
;
}
}
### Ordenação de Listas (List Sorting)
Para ordenar listas em ordem alfabética ou numérica, utilizamos a classe utilitária `Collections.sort()` ou o método `.sort()` da própria lista:
```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class OrdenacaoListas {
    public static void main(String[] args) {
        List<String> carros = new ArrayList<String>();
```
carros.add("Volvo");
carros.add("BMW");
carros.add("Ford");
carros.add("Mazda");
```java
        // 1. Ordem Crescente (Ordem Natural)
        Collections.sort(carros);
        System.out.println("Crescente: " + carros); // [BMW, Ford, Mazda, Volvo]

        // 2. Ordem Decrescente com Collections.reverseOrder()
        Collections.sort(carros, Collections.reverseOrder());
        System.out.println("Decrescente: " + carros); // [Volvo, Mazda, Ford, BMW]

        // 3. Método nativo lista.sort() (Java 8+)
```
carros.sort(null); // 'null' aplica a ordem natural
```java
        System.out.println("Natural via sort(): " + carros);
    }
}
```
## 3. Conjuntos: HashSet, TreeSet e LinkedHashSet (Set, HashSet, TreeSet, LinkedHashSet)
A interface Set modela o conceito matemático de conjunto: ela não aceita elementos duplicados. Se você tentar adicionar um elemento que já existe no conjunto, a operação é ignorada e o método .add() simplesmente retorna false.
### Comparativo das 3 Principais Implementações de Set

| Implementação | Como Funciona Internamente | Ordem dos Elementos | Desempenho (Complexidade) | Quando Usar |
| --- | --- | --- | --- | --- |
| HashSet | Tabela de espalhamento (Hash Table) | Nenhuma garantia de ordem; pode mudar | O(1) para add, remove e contains | Opção padrão quando a ordem não importa e a prioridade é performance |
| TreeSet | Árvore Rubro-Negra balanceada (Red-Black Tree) | Sempre ordenado (ordem natural ou Comparator) | O(log n) para inserção, busca e remoção | Quando você precisa dos dados automaticamente ordenados a todo instante |
| LinkedHashSet | Tabela Hash combinada com lista duplamente encadeada | Preserva a ordem exata de inserção | Próximo a O(1), com leve overhead de ponteiros | Quando precisa eliminar duplicatas preservando a sequência de entrada |

### Exemplo Prático: Comparando os Comportamentos de Set
```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.Set;
import java.util.TreeSet;
```
public class ExemploSets {
public static void main(String[] args) {
// 1. HashSet: Sem ordem garantida, performance máxima
Set cidadesHash = new HashSet();
cidadesHash.add("Curitiba");
cidadesHash.add("São Paulo");
cidadesHash.add("Belo Horizonte");
cidadesHash.add("Curitiba"); // Duplicata ignorada
System.out.println("HashSet: " + cidadesHash);
```java
    // 2. LinkedHashSet: Preserva a ordem de inserção
    Set<String> cidadesLinked = new LinkedHashSet<String>();
```
cidadesLinked.add("Curitiba");
cidadesLinked.add("São Paulo");
cidadesLinked.add("Belo Horizonte");
```java
    System.out.println("LinkedHashSet (ordem de inserção): " + cidadesLinked);

    // 3. TreeSet: Ordem alfabética / natural automática
    Set<String> cidadesTree = new TreeSet<String>();
```
cidadesTree.add("Curitiba");
cidadesTree.add("São Paulo");
cidadesTree.add("Belo Horizonte");
```java
    System.out.println("TreeSet (ordem alfabética): " + cidadesTree)
```
;
}
}
## 4. Mapas: HashMap, TreeMap e LinkedHashMap (Map, HashMap, TreeMap, LinkedHashMap)
A interface `Map` não estende `Collection`. Ela gerencia pares **Chave -> Valor** (*Key -> Value*):
* **Chaves únicas:** Não é permitido ter chaves duplicadas. Inserir um novo valor com uma chave já existente sobrescreve o valor anterior.
* **Valores duplicáveis:** Múltiplas chaves diferentes podem apontar para valores idênticos.
### Comparativo das 3 Principais Implementações de `Map`

| Implementação | Ordenação das Chaves | Desempenho | Casos de Uso Recomendados |
| :--- | :--- | :--- | :--- |
| **HashMap** | Nenhuma garantia de ordem | **O(1)** para `put`, `get`, `remove` | **Uso padrão:** busca ultrarrápida por chave/identificador |
| **TreeMap** | Ordenado pelas chaves (ordem natural ou `Comparator`) | **O(log n)** | Quando relatórios ou iterações exigem chaves sempre em ordem alfabética/numérica |
| **LinkedHashMap** | Preserva a ordem de inserção das chaves | Ligeiramente inferior ao `HashMap` | Dicionários ordenados, logs de acesso, caches simples |
### Métodos Essenciais de `Map`
* `put(K chave, V valor)`: Insere o par chave-valor ou atualiza o valor caso a chave já exista.
* `get(Object chave)`: Recupera o valor associado à chave, ou retorna `null` caso não exista.
* `getOrDefault(Object chave, V padrao)`: Recupera o valor ou retorna um valor padrão se a chave não for encontrada.
* `remove(Object chave)`: Remove a entrada associada à chave fornecida.
* `containsKey(Object chave)` / `containsValue(Object valor)`: Verifica a existência de chave ou valor.
* `keySet()`: Retorna um conjunto (`Set<K>`) contendo todas as chaves registradas.
* `values()`: Retorna uma coleção (`Collection<V>`) contendo todos os valores.
* `entrySet()`: Retorna um conjunto de pares (`Set<Map.Entry<K, V>>`) para iteração simultânea.
### Exemplo Prático com `HashMap`
```java
import java.util.HashMap;
import java.util.Map;

public class ExemploMap {
    public static void main(String[] args) {
        // Criando um dicionário de Capitais (Chave: Sigla do Estado, Valor: Nome da Cidade)
```
Map<String, String> capitais = new HashMap<String, String>();
capitais.put("PR", "Curitiba");
capitais.put("SP", "São Paulo");
capitais.put("RJ", "Rio de Janeiro");
capitais.put("MG", "Belo Horizonte");
```java
        // Sobrescrita de valor com chave repetida
```
capitais.put("PR", "Curitiba - Atualizada");
```java
        // Recuperando valores de forma segura
        System.out.println("Capital de SP: " + capitais.get("SP"));
        System.out.println("Capital de RS: " + capitais.getOrDefault("RS", "Não cadastrada"));

        // Iterando pelas chaves e valores usando entrySet()
        System.out.println("\n--- Lista Completa de Capitais ---");
        for (Map.Entry<String, String> registro : capitais.entrySet()) {
            System.out.println("Estado: " + registro.getKey() + " -> Capital: " + registro.getValue());
        }
    }
}
```
## 5. Iteração Segura e Algoritmos Utilitários (Iterator, Algorithms)
### O Objeto Iterator e a Remoção Segura
O Iterator é um padrão de projeto implementado como objeto que permite percorrer qualquer coleção e inspecionar seus itens sequencialmente.
Ele possui três métodos centrais:
hasNext(): Retorna true se ainda houver elementos a serem visitados.
next(): Retorna o próximo elemento da iteração.
remove(): Remove o elemento retornado pela última chamada a next().
#### Por que o Iterator existe?
Se você tentar remover um item diretamente de uma lista usando lista.remove() dentro de um laço tradicional for-each, o Java lançará imediatamente a exceção ConcurrentModificationException. Isso ocorre porque a estrutura da coleção foi modificada enquanto o laço ainda estava em execução. O método Iterator.remove() sincroniza o estado interno da iteração, tornando a exclusão segura.
```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class ExemploIterator {
    public static void main(String[] args) {
        List<Integer> numeros = new ArrayList<Integer>();
```
numeros.add(12);
numeros.add(8);
numeros.add(2);
numeros.add(23);
```java
        // Remoção segura de números menores que 10 usando Iterator
        Iterator<Integer> it = numeros.iterator();
        while (it.hasNext()) {
            Integer valor = it.next();
            if (valor < 10) {
```
it.remove(); // Operação segura!
```java
            }
        }
        System.out.println("Após remoção com Iterator: " + numeros); // [12, 23]
    }
}
```
### Algoritmos Utilitários da Classe Collections
A classe utilitária java.util.Collections fornece métodos estáticos de alto nível para manipular estruturas de dados:
Collections.sort(lista): Ordena a lista em ordem crescente.
Collections.binarySearch(lista, elemento): Busca binária rápida em listas previamente ordenadas.
Collections.reverse(lista): Inverte a ordem dos itens na lista.
Collections.shuffle(lista): Embaralha aleatoriamente todos os elementos.
Collections.min(colecao) / Collections.max(colecao): Encontra o menor ou maior elemento baseado na ordem natural.
Collections.frequency(colecao, elemento): Conta quantas vezes um elemento aparece dentro da coleção.
```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class ExemploAlgoritmos {
    public static void main(String[] args) {
        List<Integer> notas = new ArrayList<Integer>();
```
notas.add(85);
notas.add(92);
notas.add(70);
notas.add(92);
```java
        System.out.println("Nota máxima: " + Collections.max(notas)); // 92
        System.out.println("Frequência da nota 92: " + Collections.frequency(notas, 92)); // 2

        Collections.shuffle(notas);
        System.out.println("Lista embaralhada: " + notas);
    }
}
```
## 6. Dicas Práticas para Iniciantes neste Módulo
Dica 1 (Escolha Padrão no Dia a Dia):
Ao iniciar um projeto, não complique a escolha da estrutura de dados. Utilize:
ArrayList para agrupar elementos ordenados onde você precisa acessar posições numéricas;
HashSet quando precisar garantir que não existam duplicatas com máximo desempenho;
HashMap para armazenar pares chave-valor e fazer buscas instantâneas por ID, código ou CPF.
Apenas troque por TreeSet/TreeMap ou LinkedList se houver uma necessidade explícita de ordenação contínua ou manipulação constante de pontas.
Dica 2 (Armadilha do for-each ao Remover Itens):
Nunca chame lista.remove(item) dentro de um bloco for (String item : lista). Isso resultará em erro fatal de execução (ConcurrentModificationException). Caso precise filtrar itens:
No Java 8+, utilize o método moderno lista.removeIf(item -> item.length() < 3);
No Java tradicional, utilize explicitamente o Iterator e seu método it.remove().
Dica 3 (Contrato equals e hashCode em Objetos Customizados):
Se você criar uma classe personalizada (como Cliente, Produto ou Aluno) e colocá-la dentro de um HashSet ou usá-la como chave em um HashMap, obrigatoriamente sobrescreva os métodos equals() e hashCode(). Sem isso, duas instâncias com os mesmos dados (ex.: dois produtos com o mesmo ID) serão consideradas diferentes pela tabela hash, gerando duplicatas indesejadas e buscas com retorno incorreto. Quase todas as IDEs modernas (IntelliJ, Eclipse, VS Code) geram ambos os métodos de forma automatizada com poucos cliques.
Dica 4 (Evite NullPointerException no HashMap):
Se uma chave não existir em um HashMap, o método .get(chave) retorna null. Se você tentar efetuar uma operação direta nesse retorno (como mapa.get("itemInexistente").toLowerCase()), sua aplicação lançará uma NullPointerException. Utilize sempre mapa.getOrDefault(chave, valorPadrao) ou certifique-se da presença da chave usando if (mapa.containsKey(chave)).
