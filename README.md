# Desafio da DIO: Classificador de nível de Herói

Este projeto faz parte da formação **Lógica de Programação** da DIO. O programa definido em `index.js` utiliza o nome e a quantidade de experiência (XP) de um herói para determinar seu nível.

## Como funciona

O código utiliza:

- Variáveis para armazenar o nome, a quantidade de XP e o nível do herói.
- Operadores de comparação e lógica.
- Estruturas condicionais (`if`, `else if` e `else`) para realizar a classificação.

Os níveis são definidos pelas seguintes faixas de XP:

| XP | Nível |
| --- | --- |
| Até 1.000 | Ferro |
| De 1.001 a 2.000 | Bronze |
| De 2.001 a 5.000 | Prata |
| De 5.001 a 7.000 | Ouro |
| De 7.001 a 8.000 | Platina |
| De 8.001 a 9.000 | Ascendente |
| De 9.001 a 10.000 | Imortal |
| Acima de 10.000 | Radiante |

## Saída

Ao executar o programa, o terminal exibe uma mensagem com o nome e o nível do herói:

```text
O Herói de nome Wolverine está no nível de Imortal.
```

## Execução

Com o Node.js instalado, execute o arquivo no terminal:

```bash
node index.js
```
