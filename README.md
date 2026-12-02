# IC-MLP

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/WaldeneyForte/IC-MLP/blob/main/IC_MLP.ipynb)

Notebook desenvolvido no Google Colab para a construção e experimentação de uma rede neural **Multi-Layer Perceptron (MLP)** com o **Dry Bean Dataset** do repositório UCI.

## Sobre o projeto

O notebook `IC_MLP.ipynb` apresenta um fluxo completo de classificação multiclasse:

- carregamento do dataset pela biblioteca `ucimlrepo`;
- organização das 16 variáveis de entrada e da variável de classe;
- divisão estratificada dos dados em treino, validação e teste;
- normalização das características com `MinMaxScaler`;
- codificação da variável alvo com `OneHotEncoder`;
- construção de uma MLP com Keras/TensorFlow;
- avaliação da estabilidade do modelo com cinco sementes aleatórias.

## Dataset

Este projeto utiliza o **Dry Bean Dataset**, disponível no UCI Machine Learning Repository com o identificador **602**.

O conjunto possui:

- 16 atributos numéricos relacionados à área, geometria e formato dos grãos;
- uma variável categórica com 7 classes: `SEKER`, `BARBUNYA`, `BOMBAY`, `CALI`, `DERMASON`, `HOROZ` e `SIRA`;
- 13.611 amostras no total.

Os dados são obtidos diretamente pela biblioteca `ucimlrepo`, sem necessidade de armazenar arquivos CSV no repositório.

## Pré-processamento

Os dados são separados da seguinte forma:

- 70% para treinamento: 9.527 amostras;
- 15% para validação: 2.042 amostras;
- 15% para teste: 2.042 amostras.

A divisão foi realizada com estratificação para preservar a proporção das classes em cada conjunto. Em seguida:

- as características foram normalizadas no intervalo `[0, 1]`;
- os rótulos foram transformados em representações vetoriais multiclasse;
- o conjunto de validação e teste foram ajustados usando apenas a escala aprendida no conjunto de treinamento.

## Arquitetura da MLP

A rede implementada no notebook possui:

```text
Entrada: 16 características
   ↓
Dense: 64 neurônios — ReLU
   ↓
Dense: 32 neurônios — ReLU
   ↓
Dense: 7 neurônios — Softmax
```

Configuração do treinamento:

- otimizador: SGD;
- taxa de aprendizado: `0.01`;
- momentum: `0.0`;
- função de perda: `categorical_crossentropy`;
- métrica: `accuracy`;
- épocas: `50`;
- tamanho do lote: `32`;
- sementes avaliadas: `11`, `22`, `33`, `44` e `55`.

## Resultados experimentais

Os resultados obtidos em cinco execuções do modelo foram:

| Seed | Loss final | Acurácia final |
|---:|---:|---:|
| 11 | 0.2440 | 0.9176 |
| 22 | 0.2539 | 0.9114 |
| 33 | 0.2507 | 0.9127 |
| 44 | 0.2455 | 0.9148 |
| 55 | 0.2525 | 0.9131 |

Resumo das cinco execuções:

| Métrica | Média | Desvio padrão |
|---|---:|---:|
| Loss final | 0.2493 | 0.0044 |
| Acurácia final | 0.9139 | 0.0024 |

Os valores indicam boa estabilidade entre as sementes, com acurácia média de aproximadamente **91,39%** no conjunto de treinamento.

> Os resultados registrados referem-se às execuções presentes no notebook. Para uma avaliação completa, recomenda-se calcular também métricas no conjunto de teste, como matriz de confusão, precisão, recall e F1-score por classe.

## Tecnologias

- Python
- Jupyter Notebook
- Google Colab
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- UCI ML Repository API

## Como executar

### Google Colab

Clique no botão abaixo para abrir o notebook:

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/WaldeneyForte/IC-MLP/blob/main/IC_MLP.ipynb)

No Colab, selecione **Runtime > Run all** para executar todas as células.

### Ambiente local

Clone o repositório:

```bash
git clone https://github.com/WaldeneyForte/IC-MLP.git
cd IC-MLP
```

Crie um ambiente virtual opcional:

```bash
python -m venv .venv
source .venv/bin/activate
```

No Windows:

```bash
.venv\Scripts\activate
```

Instale as dependências:

```bash
pip install ucimlrepo numpy pandas matplotlib scikit-learn tensorflow jupyter
```

Abra o notebook:

```bash
jupyter notebook IC_MLP.ipynb
```

## Estrutura do repositório

```text
IC-MLP/
├── IC_MLP.ipynb  # Notebook com análise e treinamento da MLP
└── README.md      # Documentação do projeto
```

## Melhorias possíveis

- avaliar o modelo no conjunto de teste;
- adicionar matriz de confusão e relatório de classificação;
- criar curvas de loss e acurácia por época;
- comparar diferentes arquiteturas e taxas de aprendizado;
- incluir validação cruzada;
- salvar o modelo treinado;
- adicionar regularização para evitar overfitting;
- comparar a MLP com outros classificadores.

## Referência

UCI Machine Learning Repository — **Dry Bean Dataset**: https://archive.ics.uci.edu/dataset/602/dry+bean+dataset

## Autor

**José Waldeney Forte**

- GitHub: [@WaldeneyForte](https://github.com/WaldeneyForte)
