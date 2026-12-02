# 🏁 Simulador de Corrida (Mario Kart.JS)

Jogo de corrida que roda no terminal, feito com **JavaScript e Node.js**.
Dois personagens disputam 5 rodadas, e cada rodada é decidida por dado e atributos.

> Desafio de projeto da formação Node.js da [DIO](https://www.dio.me).

## Como funciona

Cada personagem tem três atributos: **velocidade**, **manobrabilidade** e **poder**.

A cada rodada, o jogo sorteia um tipo de trecho da pista:

| Trecho | Atributo usado | Resultado |
| ------ | -------------- | --------- |
| Reta | Velocidade | Quem tirar mais (dado de 6 lados + atributo) ganha 1 ponto |
| Curva | Manobrabilidade | Quem tirar mais ganha 1 ponto |
| Confronto | Poder | Quem perder perde 1 ponto (a pontuação nunca fica negativa) |

Ao fim das 5 rodadas, vence quem tiver mais pontos.

## O que pratiquei

- Objetos para representar os personagens
- Funções `async` e laço `for` para controlar as rodadas
- Sorteio com `Math.random()` e decisão com `switch` e `if`

## Como rodar

Pré-requisito: Node.js instalado.

```bash
npm start
```

Exemplo de saída:

```
🏁 Rodada 1
Bloco: RETA
Mario 🎲 rolou um dado de velocidade 5 + 4 = 9
Luigi 🎲 rolou um dado de velocidade 2 + 3 = 5
Mario marcou um ponto!
```
