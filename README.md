# 🌊 Sistema de Monitoramento de Reservatório

Projeto desenvolvido como atividade prática da disciplina Desenvolvimento de Sistemas I, do Curso Técnico em Desenvolvimento de Sistemas.

## Descrição

Sistema simples de monitoramento de níveis de água de um reservatório. O programa exibe mensagens de alerta no terminal com cores diferentes, conforme o nível atual da água.

## Níveis e Cores

| Nível   | Situação              | Cor        |
|---------|-----------------------|------------|
| Nível 1 | Muito baixo (crítico) | Vermelho   |
| Nível 2 | Baixo                 | Amarelo    |
| Nível 3 | Médio                 | Verde      |
| Nível 4 | Alto                  | Ciano      |
| Nível 5 | Muito alto (alerta)   | Azul       |

## Como executar

Instale a biblioteca colorama:

    pip install colorama

Execute o arquivo:

    python monitoramento.py

## Conceitos aplicados

- Listas
- Funções
- Estrutura de repetição for
- Biblioteca externa colorama
