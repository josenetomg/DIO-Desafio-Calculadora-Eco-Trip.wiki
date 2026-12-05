# Arquitetura e construção

## Estrutura da aplicação

```text
calculadora-co2/
├── index.html
├── css/
│   └── style.css
└── js/
    ├── data.js
    ├── calculator.js
    └── app.js
```

### Responsabilidade por arquivo

- **`index.html`** — estrutura semântica da página, formulário, região de resultados e informações sobre créditos. Declara os módulos na ordem `data.js`, `calculator.js`, `app.js`.
- **`css/style.css`** — apresentação, estados de foco, layout responsivo e ajustes para telas menores e preferência por movimento reduzido.
- **`js/data.js`** — tabela imutável de modalidades, fatores, unidades e preço de crédito inicial (R$ 75/tCO₂e).
- **`js/calculator.js`** — função `calculateTrip`, que recebe as entradas, aplica o fator correspondente e retorna os valores calculados. Não acessa DOM, relógio, rede ou armazenamento.
- **`js/app.js`** — lê os campos, valida valores, apresenta mensagens acessíveis, chama a função de cálculo e atualiza os resultados no DOM.

## Fluxo de construção e dados

1. Os fatores e as unidades são definidos em `data.js`.
2. `calculator.js` importa esses dados e transforma distância, modalidade, ocupação, ida/volta e preço em uma estimativa.
3. `index.html` oferece a interface e importa os módulos ES na ordem declarada.
4. `app.js` configura valores iniciais, atualiza rótulos conforme o transporte, valida o envio do formulário e renderiza a resposta.
5. O navegador roda os módulos diretamente; não é necessário bundler ou servidor de aplicação.

A função matemática lança `RangeError` para uma modalidade desconhecida. Os limites de entrada são responsabilidade da interface: distância de 0,1 a 40.000 km; passageiros de 1 a 99 (inteiro); preço de R$ 0 a R$ 100.000 por tCO₂e.

## Dependências externas

Não há bibliotecas JavaScript de runtime. A página referencia fontes do Google Fonts; se não carregarem, o navegador usa fontes substitutas. A aplicação não envia a viagem para um servidor nem persiste entradas.