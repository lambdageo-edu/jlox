# jlox

Interpretador da linguagem Lox em Java, do tipo que percorre a árvore sintática (tree-walking). Segue a parte II do livro [*Crafting Interpreters*](https://craftinginterpreters.com/), de Robert Nystrom, e foi feito como material da disciplina de Compiladores/Interpretadores da UFMA.

## O que cobre

A linguagem Lox completa da parte II do livro:

- expressões, variáveis, blocos e escopo léxico;
- `if`, `while` e `for`;
- funções, `return` e closures;
- resolução de variáveis (`Resolver`);
- classes, `this`, inicializadores (`init`), herança e `super`.

O arquivo `teste.lox` exercita todas essas partes.

## Como compilar e rodar

Requer Java 11 e Maven.

```bash
mvn package
java -cp target/lox-1.0-SNAPSHOT.jar br.ufma.ecp.jlox.lox.Lox teste.lox
```

Sem argumento, abre um prompt interativo (REPL):

```bash
java -cp target/lox-1.0-SNAPSHOT.jar br.ufma.ecp.jlox.lox.Lox
```

## Estrutura

| Classe | Papel |
|---|---|
| `Scanner`, `Token`, `TokenType` | análise léxica |
| `Parser` | análise sintática descendente recursiva |
| `Expr`, `Stmt` | árvore sintática (geradas por `tool/GenerateAst`) |
| `Resolver` | resolução estática de variáveis |
| `Interpreter`, `Environment` | execução |
| `LoxFunction`, `LoxClass`, `LoxInstance`, `LoxCallable` | funções, classes e instâncias em tempo de execução |
| `AstPrinter` | impressão da árvore, para depuração |

Veja também o [clox](https://github.com/lambdageo-edu/clox), a versão em C com máquina virtual de bytecode (parte III do livro).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE). O código segue o do livro *Crafting Interpreters*, de Robert Nystrom, também MIT; o aviso dele está no `LICENSE`.
