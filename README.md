# Unit Testing com Jest

Calculadora de consumo de combustível coberta por testes unitários com Jest.

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)

## O que faz

A função `calculateFuelConsumption(distanceInMeters, typeOfFuel)` devolve quantos litros são necessários para percorrer uma distância, arredondados para cima.

| Combustível | Rendimento |
| --- | --- |
| `gasolina` | 16 km/l |
| `etanol` | 11 km/l |

## O que é testado

- Distância não inteira, em texto ou negativa gera erro
- Combustível inválido gera erro
- Entradas válidas não geram erro
- Cálculo correto para gasolina e etanol

São 6 testes, com 100% das linhas cobertas.

## Como executar

```bash
git clone https://github.com/kauacarrijo/jest-unit-testing.git
cd jest-unit-testing
npm install
npm test
```

O comando também gera o relatório de cobertura na pasta `coverage/`.

## Sobre

Projeto de estudo.
