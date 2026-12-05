# Execução local e publicação

## Rodar localmente

A aplicação é estática e não requer instalação de pacotes. Para servir os módulos ES a partir da raiz do repositório:

```powershell
py -m http.server 8000 --directory calculadora-co2
```

Abra `http://localhost:8000` no navegador. Se o comando `py` não estiver disponível, use `python -m http.server 8000 --directory calculadora-co2`; em ambientes com `python3`, substitua o executável conforme necessário. Também é possível abrir `calculadora-co2/index.html` diretamente, embora servir por HTTP seja preferível para módulos ES.

## GitHub Pages

- **URL pública verificada:** [https://josenetomg.github.io/DIO-Desafio-Calculadora-Eco-Trip/](https://josenetomg.github.io/DIO-Desafio-Calculadora-Eco-Trip/).
- O workflow [Deploy calculator to GitHub Pages](https://github.com/josenetomg/DIO-Desafio-Calculadora-Eco-Trip/actions/workflows/deploy-pages.yml) envia o conteúdo de `calculadora-co2/` como artefato do site.
- O deploy automático é acionado por alterações na pasta da calculadora ou no workflow, quando integradas à branch `main`; também há `workflow_dispatch` para execução manual.
- O ambiente do repositório está configurado para publicar com GitHub Actions. A publicação mais recente verificada está registrada em [uma execução bem-sucedida do workflow](https://github.com/josenetomg/DIO-Desafio-Calculadora-Eco-Trip/actions/runs/47572272622).

A URL pública não é a mesma coisa que o endereço local: `localhost` só funciona na máquina que está executando o servidor.

## Captura de evidência

A imagem versionada [calculadora-eco-trip-120km.png](https://github.com/josenetomg/DIO-Desafio-Calculadora-Eco-Trip/blob/main/evidencias/calculadora-eco-trip-120km.png) mostra a página pública com a viagem de 120 km em carro a gasolina, uma pessoa, somente ida: 23,1 kg CO₂e e custo indicativo de R$ 1,73.