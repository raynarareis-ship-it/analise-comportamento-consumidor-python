# Análise do comportamento de compra do consumidor com Python

Mais Robotic — Ciência de Dados | Investigue uma pergunta com Python

**Líder:** Raynara dos Reis de Oliveira. Demais integrantes e contribuições: confirmar com a equipe antes de entregar.

## Base
Histórico fictício de visitas à loja fornecido na aula de probabilidade. 1.000 visitas, 519 clientes distintos. O CSV original está preservado em `dados/`.

## Perguntas e conclusões
1. A conversão difere com desconto? 48,2% com desconto vs. 40,9% sem desconto.
2. Qual dia converte mais? Sábado (50,6%); terça-feira tem a menor taxa (38,1%).
3. Qual categoria converte mais? Alimentos (53,9%); eletrônicos (33,6%) apresenta a menor taxa.

Conversão geral: 44,2%. Teste bilateral da diferença de proporções por regressão linear com erros robustos agrupados por cliente, alfa 5%:

```
Diferença: 7.31 pontos percentuais
Valor-p: 0.022047
IC 95% (pontos percentuais): [1.06, 13.57]
Rejeitar H0
```

Os resultados são associações em dados fictícios, não evidência causal. Recomenda-se testar promoções controladas e acompanhar margem, escala e sortimento.

## Executar
Na raiz do repositório, instale `pip install -r requirements.txt`, abra `jupyter notebook analise.ipynb` e selecione Reiniciar e executar tudo. O notebook contém preparação, código comentado, gráficos, teste, conclusões e reflexão.
