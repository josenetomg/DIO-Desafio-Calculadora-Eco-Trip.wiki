# Metodologia de cálculo

A estimativa combina distância e um fator fixo, aproximado, por unidade de transporte. As definições abaixo refletem os valores atuais em `calculadora-co2/js/data.js` da branch `main`.

## Fatores configurados

| Modalidade | Unidade do fator | Fator (kg CO₂e / unidade) |
| --- | --- | ---: |
| Carro a gasolina | veículo-km | 0,1925 |
| Carro a diesel | veículo-km | 0,175 |
| Ônibus | passageiro-km | 0,105 |
| Trem ou metrô | passageiro-km | 0,041 |
| Avião | passageiro-km | 0,255 |
| Bicicleta ou caminhada | passageiro-km | 0 |

## Fórmulas

A distância total é `distância informada × 2` quando a opção **Ida e volta** está marcada; caso contrário, é a distância informada.

- **Carro (fator por veículo-km):** emissões do veículo = distância total × fator. Emissões por pessoa = emissões do veículo ÷ número de ocupantes. O total do grupo é a emissão do veículo, não a soma de viagens de carro individuais.
- **Demais modalidades (fator por passageiro-km):** emissões por pessoa = distância total × fator. Emissões totais do grupo = emissões por pessoa × número de viajantes.
- **Toneladas de CO₂e:** emissões totais em kg ÷ 1.000.
- **Crédito equivalente:** toneladas estimadas de CO₂e. É uma equivalência fracionária para estimativa, não uma transação ou garantia de que existe um crédito disponível nessa fração.
- **Custo indicativo:** toneladas estimadas × preço configurado em R$/tCO₂e. O preço inicial na interface é R$ 75, mas pode ser alterado.

Exemplo reproduzível: 120 km de carro a gasolina, uma pessoa, somente ida produzem `120 × 0,1925 = 23,1 kg CO₂e`; isso equivale a `0,0231 tCO₂e`. Com R$ 75/tCO₂e, o custo estimado é `0,0231 × 75 = R$ 1,7325`, exibido como R$ 1,73.

## Limitações e interpretação

- Os fatores são constantes educativas configuradas no código; a aplicação não os consulta nem atualiza dinamicamente. O repositório não registra junto a cada fator uma referência metodológica/versionada que permita tratá-lo como medição oficial.
- Emissões reais variam com veículo, combustível, ocupação, rota, classe e distância real, eficiência, matriz elétrica e escopo das emissões consideradas.
- O fator de avião é genérico: não ajusta por rota, classe ou efeitos climáticos não-CO₂. O valor zero para bicicleta/caminhada representa apenas emissões diretas de deslocamento no modelo, não o ciclo de vida de equipamentos ou infraestrutura.
- Créditos costumam representar uma tonelada de CO₂e reduzida ou removida por um projeto, mas qualidade, adicionalidade, permanência, verificação e dupla contagem dependem do projeto e de sua metodologia.
- A calculadora não compra créditos nem neutraliza, remove ou apaga as emissões da viagem. Verifique a documentação e o registro de qualquer projeto antes de apoiá-lo.

A página da aplicação oferece referências de consulta: [fatores de conversão do governo do Reino Unido](https://www.gov.uk/government/collections/government-conversion-factors-for-company-reporting) e [registro público da Verra](https://registry.verra.org/app/search/VCS). Essas referências não são apresentadas aqui como comprovação da origem de cada constante configurada.