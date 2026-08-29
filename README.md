# Jogo da Velha (Tic-Tac-Toe) em Python

![Python](https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-brightgreen)

Jogo da velha desenvolvido em Python puro, executado no terminal. Um jogador humano enfrenta o computador, que joga de forma aleatória entre os campos livres e sempre começa a partida ocupando o centro do tabuleiro.

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como executar](#como-executar)
- [Tecnologias](#tecnologias)
- [Contexto acadêmico](#contexto-acadêmico)
- [Licença](#licença)

## Sobre o projeto

Este projeto foi criado como aplicação prática dos conceitos aprendidos na certificação **Python Essentials da Cisco Networking Academy**, com foco em lógica de programação, manipulação de estruturas de dados (listas e matrizes) e modularização de código.

## Funcionalidades

- **Tabuleiro numerado:** os campos livres são exibidos de 1 a 9 para facilitar a jogada.
- **Validação de entrada:** trata números fora do intervalo, campos ocupados e entradas não numéricas.
- **Computador com jogada aleatória:** escolhe entre os campos livres a cada rodada.
- **Verificação de vitória:** checa as 8 combinações possíveis (linhas, colunas e diagonais).
- **Detecção de empate:** encerra o jogo automaticamente quando não há mais campos livres.

## Estrutura do repositório

```
jogo-da-velha-python/
├── Jogo_Da_Velha.py    # Script principal do jogo
├── LICENSE
└── README.md
```

## Como executar

Requer apenas Python 3 instalado (sem dependências externas).

```bash
git clone https://github.com/Ana-3105-Pessoal/jogo-da-velha-python.git
cd jogo-da-velha-python
python Jogo_Da_Velha.py
```

## Tecnologias

- Python 3 (módulo `random` da biblioteca padrão)

## Contexto acadêmico

Projeto prático desenvolvido para a certificação **Python Essentials** (Cisco Networking Academy).

## Licença

Este projeto está sob a licença MIT — veja o arquivo [LICENSE](LICENSE) para mais detalhes.
