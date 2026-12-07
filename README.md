# Desafio 02 — O que faz uma visita à loja virar compra?

Análise exploratória em Python do histórico de visitas de uma loja de varejo com cinco categorias de produto (Alimentos, Beleza, Casa, Eletrônicos e Vestuário). A análise vai do carregamento dos dados até as conclusões e inclui um teste de hipótese.

> A base é **fictícia** e foi criada para fins didáticos.

## Equipe

- Raynara dos Reis de Oliveira (equipe de uma integrante; todas as etapas feitas por ela)

## A base

`dados/historico_clientes_probabilidade.csv`: 1.000 visitas de 519 clientes, com 8 colunas (idade, dia da semana, desconto, categoria, se comprou e valor da compra). O arquivo está **original, sem alterações**. Todo o tratamento é feito dentro do notebook.

## Perguntas

1. Em quais dias da semana as visitas mais viram compra?
2. Quais categorias convertem mais e quais trazem mais receita?
3. Visitas com desconto viram compra com mais frequência do que visitas sem desconto? *(teste de hipótese)*

## Principais conclusões

- **44,2%** das visitas viraram compra. O valor gasto é assimétrico: média de R$ 266 e mediana de R$ 157.
- **Dias:** sábado (50,6%) e domingo (50,0%) convertem mais, e terça (38,1%) converte menos. A diferença **não é estatisticamente significativa** (qui-quadrado, valor-p ≈ 0,31).
- **Categorias:** Alimentos converte mais (53,9%), mas Eletrônicos, que converte menos (33,6%), gera a **maior receita** (≈ R$ 44,8 mil, 38% do total).
- **Desconto:** visitas com desconto convertem **48,2%** contra **40,9%** sem desconto (+7,3 p.p.). O teste qui-quadrado deu **valor-p ≈ 0,024 < 0,05**, então rejeitamos a hipótese de que as taxas são iguais. O efeito aparece em todas as categorias, mas o desconto **não aumenta o valor gasto** por compra (teste t de Welch, valor-p ≈ 0,74).
- **Recomendação:** direcionar o desconto às categorias em que ele mais muda a conversão (Eletrônicos, Vestuário e Beleza) e validar com um experimento controlado, já que associação não prova causa.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `dados/historico_clientes_probabilidade.csv` | base original |
| `analise_visitas_loja.ipynb` | notebook executado e comentado |
| `requirements.txt` | bibliotecas usadas |

## Como rodar

1. Instale as bibliotecas: `pip install -r requirements.txt`
2. Abra `analise_visitas_loja.ipynb` no Jupyter ou no VS Code, **na mesma pasta onde está a pasta `dados/`**.
3. Use **"Reiniciar e executar tudo"**. A base é lida pelo caminho relativo `dados/historico_clientes_probabilidade.csv`.

**No Google Colab:** envie a pasta `dados/` junto com o notebook (ou crie a pasta `dados` no painel de arquivos e coloque o CSV dentro dela) antes de executar.
