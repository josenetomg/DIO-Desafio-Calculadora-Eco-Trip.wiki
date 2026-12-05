# Plano de desenvolvimento

Este plano separa o que já existe no repositório do que são ideias para fases futuras. Não representa um cronograma histórico nem atribui datas a entregas.

## Concluído

- [x] Calculadora estática responsiva em português, com formulário para distância, transporte, ocupantes, ida e volta e preço de referência.
- [x] Módulos separados para fatores (`data.js`), cálculo matemático puro (`calculator.js`) e interface/validação (`app.js`).
- [x] Resultado apresenta emissões totais e por pessoa, equivalência em tCO₂e e estimativa de custo em reais.
- [x] README documenta uso, fatores, limitações, ordem de construção e publicação.
- [x] GitHub Pages publica a aplicação; a URL foi verificada como acessível.
- [x] Captura real do resultado da aplicação publicada versionada em `evidencias/` e vinculada no README.

## Próximas fases propostas (ainda não implementadas)

1. **Testes automatizados:** adicionar testes reproduzíveis para fatores, fórmulas, validação e casos-limite.
2. **Proveniência dos fatores:** documentar fonte, metodologia, escopo geográfico e versão para cada fator; permitir atualização controlada dos dados.
3. **Mais contexto para estimativas:** distinguir características relevantes como tipo/tamanho do veículo, ocupação e trechos aéreos, mantendo premissas explícitas.
4. **Acessibilidade e usabilidade:** validar a interface com leitores de tela, teclado e tamanhos de tela adicionais.
5. **Compartilhamento de resultados:** avaliar exportação de uma estimativa, sem armazenar dados pessoais sem consentimento.

Essas sugestões não são funcionalidades disponíveis hoje nem compromissos de entrega.