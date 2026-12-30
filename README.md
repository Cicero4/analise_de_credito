# Análise de Inadimplência em Cartões de Crédito

Este projeto analisa o histórico de clientes de cartão de crédito e compara modelos de machine learning para prever a inadimplência no mês seguinte.

O estudo utiliza o dataset **Default of Credit Card Clients**, com 30.000 clientes de um banco de Taiwan e registros de abril a setembro de 2005. A variável alvo indica se o cliente deixou de pagar a fatura no mês seguinte.

## Conteúdo

O projeto está dividido em dois notebooks:

- [`TT002_Parte1_Final.ipynb`](TT002_Parte1_Final.ipynb): análise exploratória, limpeza dos dados e pré-processamento.
- [`TT002_Parte2_Final.ipynb`](TT002_Parte2_Final.ipynb): criação das variáveis, treinamento e comparação dos modelos.

## Objetivos

- Identificar características associadas à inadimplência.
- Avaliar o desbalanceamento entre clientes adimplentes e inadimplentes.
- Preparar os dados para classificação.
- Comparar modelos com métricas adequadas para o problema.
- Selecionar uma abordagem considerando recall, precisão e capacidade de separar as classes.

## Dados

Fonte: [Default of Credit Card Clients](https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset), disponibilizado pela UCI/Kaggle.

Os dados incluem:

- limite de crédito;
- sexo, escolaridade e estado civil;
- idade;
- histórico de pagamentos;
- valores e pagamentos anteriores;
- indicador de inadimplência no mês seguinte.

Os notebooks baixam automaticamente o arquivo oficial da UCI caso ele ainda não esteja disponível na pasta de trabalho. Na execução local, o arquivo esperado é `UCI_Credit_Card.csv`.

## Metodologia

Na primeira parte são realizados:

- leitura e conferência dos dados;
- remoção de duplicatas;
- tratamento das categorias incomuns;
- análise da distribuição da variável alvo;
- comparação entre inadimplência e atraso, limite de crédito, idade e perfil demográfico;
- criação de variáveis derivadas;
- codificação de variáveis categóricas;
- divisão estratificada em treino e teste;
- normalização aplicada sem vazamento de dados.

Na segunda parte são avaliados:

- baseline com previsão majoritária;
- Regressão Logística;
- KNN;
- Árvore de Decisão;
- Random Forest;
- Gradient Boosting.

Os modelos são comparados por acurácia, precisão, recall, F1-score, AUC e matriz de confusão. Como a base é desbalanceada e o objetivo de negócio é evitar calotes, o recall e a AUC recebem atenção especial.

## Principais transformações

Exemplos das variáveis derivadas criadas nos notebooks:

- `MESES_ATRASO`: quantidade de meses com atraso;
- `ATRASO_MAX`: maior atraso registrado;
- `UTILIZACAO`: relação entre a fatura atual e o limite;
- `PROP_PAGA`: proporção da fatura mensal paga;
- `FATURA_MEDIA`: média das faturas;
- `PAGTO_MEDIO`: média dos pagamentos.

## Como executar

### Google Colab

1. Abra `TT002_Parte1_Final.ipynb` no Google Colab.
2. Execute todas as células.
3. Faça o mesmo com `TT002_Parte2_Final.ipynb`.

Os notebooks identificam o ambiente do Colab e podem solicitar o upload do arquivo local como alternativa ao download automático.

### Ambiente local

Instale as dependências:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xlrd notebook
```

Em seguida, execute os notebooks com Jupyter:

```bash
jupyter notebook
```

Abra primeiro a Parte 1 e depois a Parte 2. Para usar o conjunto já baixado, coloque `UCI_Credit_Card.csv` na raiz do repositório.

## Estrutura esperada

```text
.
├── TT002_Parte1_Final.ipynb
├── TT002_Parte2_Final.ipynb
└── README.md
```

O notebook pode gerar `UCI_Credit_Card.csv` automaticamente.

## Requisitos

- Python 3
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xlrd
- Jupyter Notebook ou Google Colab
