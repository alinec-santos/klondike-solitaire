# Trabalho Prático: Jogo de Cartas - Paciência (Klondike)

[cite_start]Este projeto foi desenvolvido como o Trabalho 1 da disciplina de Algoritmos e Estruturas de Dados 1 (AEDS 1) na Universidade Federal de Viçosa (UFV) - Campus Florestal[cite: 2, 7, 8]. [cite_start]O objetivo principal foi a implementação da variante Klondike do jogo de paciência, aplicando conceitos de Tipos Abstratos de Dados (TADs) e alocação dinâmica de memória[cite: 3, 20].

## 1. Descrição do Projeto
[cite_start]O software recria a lógica do jogo de cartas Klondike, amplamente conhecido por integrar o sistema Microsoft Windows[cite: 17, 18]. [cite_start]A implementação foca na organização modular e no uso obrigatório de listas encadeadas para a manipulação das estruturas de dados[cite: 19, 20].

## 2. Estrutura e Organização
[cite_start]O projeto foi dividido em três Tipos Abstratos de Dados (TADs) principais para garantir a modularidade e facilitar a manutenção do código[cite: 20, 22]:

* [cite_start]**TAD Carta**: Responsável por definir as propriedades individuais de cada carta, como naipe, valor e posição[cite: 20, 49].
* [cite_start]**TAD Lista de Cartas**: Implementa a estrutura de lista encadeada, requisito obrigatório do projeto, para o gerenciamento das sequências de cartas[cite: 19, 20].
* [cite_start]**TAD Mesa**: Gerencia a lógica global, incluindo o baralho, o descarte e as colunas do tableau[cite: 20, 46].

### Arquivos do Repositório
* [cite_start]`main.c`: Contém o ponto de entrada e o loop principal do jogo[cite: 29].
* [cite_start]`carta.c` / `carta.h`: Implementação e definições do TAD Carta[cite: 24, 25].
* [cite_start]`listaCartas.c` / `listaCartas.h`: Implementação da lógica de lista encadeada[cite: 27, 28].
* [cite_start]`mesa.c` / `mesa.h`: Implementação da lógica de preparação da mesa e movimentação[cite: 30, 31].
* ´documents´: pasta com documentação do projeto.

## 3. Compilação e Execução
[cite_start]O programa foi desenvolvido para ser compatível com sistemas Windows e Linux, utilizando o compilador GCC[cite: 56].

Para compilar o projeto, execute o seguinte comando no terminal:
```bash
gcc -o jogo *.c