# Fliperama em Java (MeuApp v5.0)

## O que e
[duas linhas suas: o que o programa faz e de onde ele veio]

## Como compilar e rodar
javac Fliperama.java
java Fliperama

## Arquivos
- Fliperama.java: [uma linha]
Fliperama.java: contém as classes, o menu, os jogos e as funções do programa.

- jogadores.csv: [uma linha: o que cada coluna guarda]
jogadores.csv: guarda os apelidos dos jogadores e a quantidade de partidas realizadas.

## C++ x Java: o que mudou
| O que | No fliperama.cpp (linha) | No Fliperama.java (linha) |
|---|---|---|
| guardar um jogador | apelidos.push_back(novo) (l. 91) | jogadores.add(novo) (l. 118) |
| comparar apelidos | == (l. 57) | .equals(...) (l. 68) |
| a funcao que cadastra | void cadastrar(... &apelidos, ...) (l. 86) | static void cadastrar(ArrayList<Jogador> jogadores) (l.106) |

## O que o Java decidiu por mim
[duas linhas: uma coisa que em C++ voce escrevia e em Java a linguagem faz]
O Java gerencia automaticamente a memória dos objetos, sem precisar liberar manualmente com delete.
Também permite utilizar classes e listas para organizar os dados dos jogadores.

## Autoavaliacao
| Criterio | Conceito que espero | Onde se prova (arquivo e linha) |
|---|---|---|
| 1. Estrutura, compilacao e Git |B| Fliperama.java, l. 20 e 235 |
| 2. Cadastro: fichas e lista |B| Fliperama.java, l. 15-18 e 106-120 |
| 3. Jogos e partidas |B| Fliperama.java, l. 136-167 e 195-221 |
| 4. Persistencia |B| Fliperama.java, l. 74-104 e 256 |
| 5. Documentacao e comparacao |B| README.md e comparação C++ x Java |