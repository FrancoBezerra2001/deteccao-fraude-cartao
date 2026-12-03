# Detecção de Fraudes em Cartões de Crédito

Projeto de classificação para identificar transações fraudulentas usando Python e Machine Learning. O notebook foi preparado para execução no **Google Colab**, sem instalação de drivers e sem necessidade de configurar ambiente local.

## Problema

A base possui transações normais (`Class = 0`) e fraudulentas (`Class = 1`). As fraudes representam aproximadamente 0,17% das observações. Nesse cenário, a acurácia sozinha é inadequada: um modelo que classifica tudo como normal pode alcançar uma acurácia muito alta e não detectar nenhuma fraude.

Por isso, o projeto prioriza as métricas da classe fraude:
- **Recall:** proporção das fraudes reais identificadas.
- **Precisão:** proporção dos alertas de fraude que realmente eram fraude.
- **F1-score:** equilíbrio entre precisão e recall.
- **PR-AUC:** área sob a curva precisão-recall, útil em bases muito desbalanceadas.

## Base de dados

Dataset **Credit Card Fraud Detection**, associado à Université Libre de Bruxelles (ULB), com transações de cartões europeus. As colunas `V1` a `V28` são componentes PCA anonimizados; `Time` representa o tempo decorrido e `Amount`, o valor da transação.

O notebook lê o CSV diretamente desta URL:
`https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv`

Se o endereço estiver indisponível, baixe a base na página [Credit Card Fraud Detection no Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) e carregue o arquivo `creditcard.csv` no Colab. O CSV não deve ser enviado ao GitHub por ser grande.

## O que foi feito

1. Carregamento da base com pandas e exploração da distribuição de `Class`.
2. Transformação `log1p` na coluna `Amount`.
3. Divisão treino/teste estratificada, preservando a proporção de fraudes.
4. Padronização com `StandardScaler` dentro de Pipelines, evitando ajustar o scaler com dados de teste.
5. Treinamento e comparação de Regressão Logística, Random Forest e XGBoost.
6. Avaliação por precisão, recall, F1, ROC-AUC, PR-AUC, relatório de classificação e curvas ROC e precisão-recall.
7. Comparação dos limiares 0,5 e 0,3.
8. Ajuste de hiperparâmetros com `GridSearchCV`, selecionando pelo recall.
9. Importância das variáveis e explicações globais/locais com SHAP.

## Resultados

Execute o notebook e preencha esta seção com os valores reais gerados na sua execução. Não copie números de exemplos de terceiros.

| Modelo | Precisão (fraude) | Recall (fraude) | F1 (fraude) |
|---|---:|---:|---:|
| Regressão Logística | preencher | preencher | preencher |
| Random Forest | preencher | preencher | preencher |
| XGBoost | preencher | preencher | preencher |

**Modelo selecionado:** preencher após comparar os resultados.

**Limiar escolhido:** preencher. Explique o impacto sobre recall, precisão e quantidade de alertas.

**O que o SHAP mostrou:** preencher com os componentes/variáveis que mais influenciaram a previsão global e a transação individual analisada.

## Diferenças e decisões do projeto

- O pré-processamento e a padronização ficam dentro de Pipelines para reduzir risco de vazamento de dados.
- A busca de hiperparâmetros usa validação cruzada estratificada e `scoring="recall"`.
- O notebook compara explicitamente os limiares 0,5 e 0,3.
- O SHAP é aplicado ao XGBoost em uma amostra para reduzir o tempo de execução no Colab.
- As colunas PCA são anonimizadas; portanto, a explicação identifica componentes relevantes, mas não recupera o significado original das variáveis.

## Como executar

1. Abra [Google Colab](https://colab.research.google.com/).
2. Selecione **Arquivo > Fazer upload de notebook**.
3. Envie `deteccao_fraude_cartao.ipynb`.
4. Selecione **Ambiente de execução > Executar tudo**.
5. Aguarde o download e o treinamento. O primeiro uso instala `xgboost` e `shap`.
6. Confira as tabelas, os relatórios e os gráficos.
7. Preencha a seção de resultados deste README com os números produzidos.
8. No Colab, use **Arquivo > Fazer download > Fazer download do .ipynb** para salvar o notebook com as saídas.
9. Envie o notebook e este README para um repositório público no GitHub. Não envie o CSV.

## Estrutura do repositório

```text
deteccao-fraude-cartao/
├── deteccao_fraude_cartao.ipynb
└── README.md
```

## Limitações

- A base cobre um período curto e não representa necessariamente padrões atuais de fraude.
- `V1` a `V28` são componentes PCA sem interpretação direta para o negócio.
- O limiar ideal depende do custo de fraudes não detectadas e da capacidade de análise dos alertas.
- O projeto é educacional e não deve ser usado diretamente para decisões bancárias reais.

## Fonte

- [Dataset Credit Card Fraud Detection — Kaggle/ULB](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- Espelho de download usado no notebook: [creditcard.csv](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)
