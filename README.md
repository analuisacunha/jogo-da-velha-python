# Jogo da Velha (Tic-Tac-Toe) em Python

Projeto de um Jogo da Velha (Tic-Tac-Toe) desenvolvido em Python puro, executado no terminal. Um jogador humano enfrenta o computador, que joga de forma aleatória entre os campos livres e sempre começa a partida ocupando o centro do tabuleiro.

Este projeto foi criado como aplicação prática dos conceitos aprendidos na certificação **Python Essentials da Cisco Networking Academy**, com foco em lógica de programação, manipulação de estruturas de dados (listas e matrizes) e modularização de código.

## Funcionalidades

* **Tabuleiro numerado:** os campos livres são exibidos de 1 a 9 para facilitar a jogada.
* **Validação de entrada:** trata números fora do intervalo, campos ocupados e entradas não numéricas.
* **Computador com jogada aleatória:** escolhe entre os campos livres a cada rodada.
* **Verificação de vitória:** checa as 8 combinações possíveis (linhas, colunas e diagonais).
* **Detecção de empate:** encerra o jogo automaticamente quando não há mais campos livres.

## Como executar

Requer apenas Python 3 instalado (sem dependências externas).

```bash
git clone https://github.com/Ana-3105-Pessoal/jogo-da-velha-python.git
cd jogo-da-velha-python
python Jogo_Da_Velha.py
```

## Tecnologias

* Python 3 (módulo `random` da biblioteca padrão)

## Licença

Este projeto está sob a licença MIT — veja o arquivo [LICENSE](LICENSE) para mais detalhes.
