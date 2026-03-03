# Trabalho Prático: Jogo de Cartas - Paciência (Klondike)

Este projeto foi desenvolvido como o Trabalho 1 da disciplina de Algoritmos e Estruturas de Dados 1 (AEDS 1) na Universidade Federal de Viçosa (UFV) - Campus Florestal. O objetivo principal foi a implementação da variante Klondike do jogo de paciência, aplicando conceitos de Tipos Abstratos de Dados (TADs) e alocação dinâmica de memória.

## 1. Descrição do Projeto
O software recria a lógica do jogo de cartas Klondike, amplamente conhecido por integrar o sistema Microsoft Windows. A implementação foca na organização modular e no uso obrigatório de listas encadeadas para a manipulação das estruturas de dados.

## 2. Estrutura e Organização
O projeto foi dividido em três Tipos Abstratos de Dados (TADs) principais para garantir a modularidade e facilitar a manutenção do código:

* **TAD Carta**: Responsável por definir as propriedades individuais de cada carta, como naipe, valor e posição.
* **TAD Lista de Cartas**: Implementa a estrutura de lista encadeada, requisito obrigatório do projeto, para o gerenciamento das sequências de cartas.
* **TAD Mesa**: Gerencia a lógica global, incluindo o baralho, o descarte e as colunas do tableau.

### Arquivos do Repositório
* `main.c`: Contém o ponto de entrada e o loop principal do jogo.
* `carta.c` / `carta.h`: Implementação e definições do TAD Carta.
* `listaCartas.c` / `listaCartas.h`: Implementação da lógica de lista encadeada.
* `mesa.c` / `mesa.h`: Implementação da lógica de preparação da mesa e movimentação.
* `documents`: pasta com a documentação do projeto.

## 3. Compilação e Execução
O programa foi desenvolvido para ser compatível com sistemas Windows e Linux, utilizando o compilador GCC.

Para compilar e executar o projeto, execute o seguinte comando no terminal:
```bash
gcc -o jogo *.c  
./jogo