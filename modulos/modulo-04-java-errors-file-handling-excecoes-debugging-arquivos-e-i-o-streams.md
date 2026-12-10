# Módulo 04 - Java Errors & File Handling (Exceções, Debugging, Arquivos e I/O Streams)

> Material de estudo em português. Consulte a seção de créditos e referências no [README](../README.md) antes de redistribuir.

Referência: Barra lateral W3Schools Java Errors e W3Schools Java Files
## 1. Tipos de Erros e Depuração (Java Errors, Java Debugging)
No desenvolvimento de software com Java, falhas e comportamentos inesperados são classificados em três categorias principais, dependendo do estágio em que se manifestam no ciclo de vida do programa.
### Classificação das Falhas
Compile-Time Errors (Erros de Compilação): São detectados pelo compilador (javac) antes que a aplicação seja executada. Ocorrem quando as regras da linguagem Java são violadas, gerando impedimento imediato de geração do bytecode (.class). Exemplos incluem ponto e vírgula ausente, uso de variáveis não declaradas e incompatibilidade de tipos (int x = "texto";).
Run-Time Errors (Erros de Execução): O código compila sem apontamentos, mas aborta abruptamente durante a execução ao se deparar com uma operação ilegal. No ecossistema Java, esses erros manifestam-se na forma de exceções não tratadas, tais como ArithmeticException (ex.: divisão inteira por zero), NullPointerException (tentativa de acessar membros de uma referência nula) e ArrayIndexOutOfBoundsException (acesso a um índice inexistente de um array).
Logical Errors (Erros Lógicos): O programa compila perfeitamente e é executado até o fim sem travar nem emitir alertas, porém o resultado final produzido está incorreto. Decorre de falhas no algoritmo, operadores trocados ou equívocos nas fórmulas de negócio (por exemplo, calcular a média dividindo por um divisor errado).
| Tipo de Erro | Momento de Detecção | Causa Comum | Exemplo |
| --- | --- | --- | --- |
| Compile-Time | Durante compilação (javac) | Violação de sintaxe e tipos | int n = "10"; |
| Run-Time | Durante a execução | Operações ilegais / Recursos indisponíveis | int res = 10 / 0; |
| Logical | Após a execução (inspeção) | Regra de negócio ou algoritmo errado | Média calculada somando sem agrupar com parênteses |

### Debugging (Depuração de Código)
A depuração é o processo sistemático de rastrear e inspecionar o fluxo interno de uma aplicação para identificar a causa-raiz de comportamentos anômalos. Em ambientes modernos (como IntelliJ IDEA, Eclipse ou VS Code), as seguintes ferramentas são indispensáveis:
Breakpoints: Marcadores visuais inseridos em linhas específicas do código-fonte. Quando o programa é executado em modo Debug, a JVM pausa o fluxo exatamente antes de executar a linha marcada, permitindo analisar o estado interno da memória.
Step Over (F8 / tecla da IDE): Executa a linha atual e avança diretamente para a próxima linha do mesmo método, sem entrar em detalhes de eventuais métodos chamados naquela linha.
Step Into (F7 / tecla da IDE): Entra no corpo do método invocado na linha atual, permitindo inspecionar cada instrução interna de classes auxiliares ou métodos personalizados.
Inspeção de Variáveis (Variables / Watch): Painel da IDE que exibe os valores correntes atribuídos a cada variável local, atributos de instância e referências de objetos no exato momento da pausa, viabilizando a validação de condições lógicas em tempo real.
## 2. Tratamento de Exceções (Exceptions, Multiple Exceptions, try-with-resources)
### Hierarquia de Falhas em Java
Todas as anomalias derivam da classe java.lang.Throwable, que se ramifica em duas vertentes:
Error: Representa problemas estruturais e catastróficos da JVM ou do ambiente (ex.: OutOfMemoryError, StackOverflowError). Aplicações normais não devem tentar capturar ou contornar esses erros.
Exception: Representa condições excepcionais das quais o programa pode se recuperar. Subdivide-se em:
Checked Exceptions: Verificadas pelo compilador. O desenvolvedor é obrigado a tratá-las explicitamente (try-catch) ou declará-las na assinatura do método (throws). Exemplos: IOException, FileNotFoundException, SQLException.
Unchecked Exceptions (RuntimeException): Falhas que geralmente decorrem de erros lógicos na programação e não exigem declaração obrigatória. Exemplos: NullPointerException, IndexOutOfBoundsException, IllegalArgumentException.
### Blocos Fundamentais: try, catch e finally
```java
try {
    // Código monitorado que pode emitir uma falha
    int[] numeros = {1, 2, 3};
    System.out.println(numeros[10]);
```
} catch (ArrayIndexOutOfBoundsException e) {
```java
    // Tratamento executado caso a exceção específica ocorra
    System.out.println("Erro: Indice inexistente acessado! Detalhe: " + e.getMessage());
```
} finally {
```java
    // Bloco sempre executado, ocorrendo erro ou nao (ideal para liberacao residual)
    System.out.println("Finalizacao do monitoramento de bloco.");
}
```
### throw vs. throws
throw (no corpo do método): Dispara explicitamente uma instância de exceção.
throws (na assinatura do método): Alerta os chamadores de que aquele método pode propagar determinadas exceções verificadas.
```java
public class Validador {
    // throws avisa quem chamar este metodo sobre a possibilidade de excecao
    public static void validarIdade(int idade) throws Exception {
        if (idade < 18) {
            // throw lanca explicitamente o erro no fluxo
            throw new IllegalArgumentException("Acesso negado: Idade inferior a 18 anos.");
        }
        System.out.println("Acesso liberado.");
    }
}
```
### Multiple Exceptions e Sintaxe Multi-Catch
Ao tratar múltiplas falhas potenciais, os blocos catch devem ser organizados da subclasse mais específica para a superclasse mais genérica. Caso contrário, a classe superior capturará o fluxo antecipadamente, gerando erro de compilação por código inalcançável.
```java
try {
    String texto = null;
    int numero = Integer.parseInt("abc");
    System.out.println(texto.length());
```
} catch (NumberFormatException e) {
```java
    System.out.println("Falha ao converter formato numerico: " + e.getMessage());
```
} catch (NullPointerException e) {
```java
    System.out.println("Tentativa de acesso a ponteiro nulo: " + e.getMessage());
```
} catch (Exception e) {
```java
    System.out.println("Tratamento generico de fallback: " + e.getMessage());
}

// Sintaxe Multi-catch (Java 7+): agrupamento com pipe | quando o tratamento for identico
try {
    int resultado = 100 / 0;
```
} catch (ArithmeticException | ArrayIndexOutOfBoundsException e) {
```java
    System.out.println("Falha operacional capturada: " + e.getClass().getSimpleName());
}
```
### Gerenciamento Moderno com try-with-resources
Introduzido no Java 7, o try-with-resources gerencia automaticamente recursos que implementam a interface java.lang.AutoCloseable (como conexões, arquivos e streams). O recurso é declarado entre os parênteses do try (...), dispensando a escrita manual de blocos finally para fechar os canais.
```java
import java.io.FileReader;
import java.io.BufferedReader;
import java.io.IOException;

public class ExemploTryWithResources {
    public static void main(String[] args) {
        // BufferedReader e FileReader serao fechados automaticamente ao sair do bloco
        try (BufferedReader br = new BufferedReader(new FileReader("dados.txt"))) {
            System.out.println(br.readLine());
```
} catch (IOException e) {
```java
            System.out.println("Erro na leitura automatica: " + e.getMessage());
        }
    }
}
```
## 3. Manipulação de Arquivos (Java Files: Create, Write, Read, Delete)
A manipulação básica de arquivos no pacote java.io utiliza a classe File como ponto central de representação de metadados do sistema de arquivos local.
### Operações Essenciais com a Classe java.io.File
```java
import java.io.File;
import java.io.IOException;

public class OperacoesArquivo {
    public static void main(String[] args) {
        File arquivo = new File("exemplo.txt");

        try {
            // Criacao do arquivo
            if (arquivo.createNewFile()) {
                System.out.println("Arquivo criado com sucesso: " + arquivo.getName());
```
} else {
```java
                System.out.println("O arquivo ja existe no caminho informado.");
            }

            // Metodos informativos
            if (arquivo.exists()) {
                System.out.println("Caminho absoluto: " + arquivo.getAbsolutePath());
                System.out.println("Tamanho (bytes): " + arquivo.length());
                System.out.println("Pode ser lido: " + arquivo.canRead());
                System.out.println("Pode ser escrito: " + arquivo.canWrite());
            }

            // Exclusao do arquivo
            if (arquivo.delete()) {
                System.out.println("Arquivo deletado com sucesso.");
```
} else {
```java
                System.out.println("Nao foi possivel excluir o arquivo.");
            }
```
} catch (IOException e) {
```java
            System.out.println("Falha de Entrada/Saida: " + e.getMessage());
        }
    }
}
```
### Escrita de Texto com FileWriter
A classe FileWriter escreve caracteres em arquivos. Seu construtor aceita um parâmetro booleano opcional (append) para determinar se o conteúdo deve ser sobrescrito ou concatenado ao final do arquivo existente.
```java
import java.io.FileWriter;
import java.io.IOException;

public class EscritaSimples {
    public static void main(String[] args) {
        // Segundo argumento como true ativa o modo append (acrescentar ao final)
        try (FileWriter escritor = new FileWriter("notas.txt", true)) {
```
escritor.write("Primeira linha de texto gravada.\n");
escritor.write("Segunda linha adicionada com sucesso.\n");
```java
            System.out.println("Gravacao de dados concluida.");
```
} catch (IOException e) {
```java
            System.out.println("Erro ao escrever no arquivo: " + e.getMessage());
        }
    }
}
```
### Leitura Simples de Texto com Scanner
A classe Scanner pode ser vinculada diretamente a um objeto File para ler arquivos de texto linha por linha de forma acessível.
```java
import java.io.File;
import java.io.FileNotFoundException;
import java.util.Scanner;

public class LeituraSimples {
    public static void main(String[] args) {
        File arquivo = new File("notas.txt");

        try (Scanner leitor = new Scanner(arquivo)) {
            while (leitor.hasNextLine()) {
                String linha = leitor.nextLine();
                System.out.println("Linha lida: " + linha);
            }
```
} catch (FileNotFoundException e) {
```java
            System.out.println("Arquivo nao encontrado para leitura: " + e.getMessage());
        }
    }
}
```
## 4. Fluxos de Entrada e Saída (I/O Streams)
O modelo de Entrada e Saída (I/O) em Java é baseado no conceito de Streams (fluxos sequenciais de dados contínuos).
Byte Streams (Fluxos de Bytes): Processam dados binários puros de 8 bits (1 byte por ciclo). Suas classes-base abstratas são InputStream e OutputStream. Indicadas para mídias em geral (imagens, áudio, vídeos, PDFs, executáveis).
Character Streams (Fluxos de Caracteres): Processam texto baseado em caracteres Unicode de 16 bits. Suas classes-base abstratas são Reader e Writer. Convertem automaticamente bytes em caracteres de acordo com a codificação (UTF-8, etc.).
### Leitura e Escrita de Dados Binários Brutos
As classes FileInputStream e FileOutputStream realizam a transferência de bytes individuais ou blocos de bytes sem nenhuma transformação de codificação de texto.
```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class CopiaBinaria {
    public static void main(String[] args) {
        // Copiando um arquivo binario bloco a bloco
        try (FileInputStream entrada = new FileInputStream("origem.png");
             FileOutputStream saida = new FileOutputStream("destino_copia.png")) {

            byte[] buffer = new byte[1024]; // Bloco de 1 KB de memoria temporaria
            int bytesLidos;

            // read() retorna a quantidade de bytes lidos ou -1 ao atingir o fim do arquivo
            while ((bytesLidos = entrada.read(buffer)) != -1) {
```
saida.write(buffer, 0, bytesLidos);
```java
            }
            System.out.println("Copia binaria finalizada com integridade.");
```
} catch (IOException e) {
```java
            System.out.println("Falha na transferencia de bytes: " + e.getMessage());
        }
    }
}
```
### Alto Desempenho com BufferedReader e BufferedWriter
Ao operar em arquivos de texto de grande escala, fazer chamadas diretas ao disco a cada caractere é extremamente ineficiente. As classes BufferedReader e BufferedWriter envelopam outros Readers/Writers, mantendo um buffer interno na memória RAM para acelerar leituras e escritas em lote.
```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;

public class ProcessamentoPerformatico {
    public static void main(String[] args) {
        String arquivoOrigem = "log_extenso.txt";
        String arquivoDestino = "log_processado.txt";

        try (BufferedReader reader = new BufferedReader(new FileReader(arquivoOrigem));
             BufferedWriter writer = new BufferedWriter(new FileWriter(arquivoDestino))) {

            String linha;
            // readLine() faz a leitura eficiente de uma linha inteira ate a quebra de linha (\n ou \r)
            while ((linha = reader.readLine()) != null) {
```
writer.write("Processado: " + linha);
writer.newLine(); // Insere a quebra de linha correspondente ao SO
```java
            }
```
writer.flush(); // Garante o despejo de todo o buffer restante no disco
```java
            System.out.println("Processamento em lote concluido com alta performance.");
```
} catch (IOException e) {
```java
            System.out.println("Falha durante o I/O em buffer: " + e.getMessage());
        }
    }
}
```
## 5. Dicas Práticas para Iniciantes neste Módulo
Dica 1: Nunca deixe blocos catch vazios. Escrever catch (Exception e) {} sem registrar logs ou exibir mensagens suprime o erro silenciosamente. Isso transforma falhas triviais em problemas difíceis de rastrear, pois o código continuará executando em um estado inconsistente. No mínimo, use e.printStackTrace() ou uma ferramenta de logging.
Dica 2: Priorize sempre o try-with-resources. Ao manipular recursos que acessam o sistema operacional (arquivos, leitores, conexões de banco de dados), utilize a sintaxe try (Recurso r = new Recurso()) { ... }. Isso assegura que o método .close() seja acionado automaticamente mesmo em caso de erro prematuro ou exceções não mapeadas.
Dica 3: Respeite a ordem dos blocos catch. A estrutura de tratamento de erros deve posicionar as classes de exceção mais específicas (ex.: FileNotFoundException, NumberFormatException) antes das genéricas (IOException, Exception). Inverter essa ordem impede a compilação do código devido ao mascaramento de classes filhas.
Dica 4: Scanner para terminal, BufferedReader para arquivos volumosos. O Scanner possui métodos convenientes para parsing de tipos primitivos (nextInt(), nextDouble()), sendo ideal para capturar entradas de usuário via System.in. Já para a leitura de arquivos com centenas ou milhares de linhas, o BufferedReader é consideravelmente mais rápido por carregar blocos inteiros em memória de uma só vez.
