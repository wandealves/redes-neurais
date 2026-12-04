# Redes Neurais

Exemplos e exercícios de **Redes Neurais Artificiais** em Python, com foco na
**Rede Perceptron Multicamadas (PMC / MLP)** aplicada à **classificação de padrões**.
Todos os modelos usam o `MLPClassifier` do [scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html)
e estão em notebooks Jupyter comentados em português.

## Estrutura

```
RNA-PMC/
├── iris/                 # Classificação multiclasse (3 espécies de flor)
├── bebidas/              # Classificação multiclasse com saídas one-hot (exercício Bloco 4)
├── diabetes/             # Classificação binária com dados faltantes (desafio Bloco 3)
└── credit_card_fraud/    # Classificação binária com desbalanceamento extremo
```

## Exemplos

| Pasta | Notebook | Problema | Destaques |
|---|---|---|---|
| `iris` | `MLPIris (3).ipynb` | Espécie da flor Íris (3 classes) a partir de 4 medidas | Normalização, matriz de confusão, validação cruzada com `Pipeline`, busca de hiperparâmetros com `GridSearchCV` |
| `iris` | `MLPIris_simplificado.ipynb` | Mesmo problema, versão didática | Passo a passo comentado: treino/teste, normalização, curva de aprendizado, uso da rede em uma flor nova |
| `bebidas` | `MLPBebidas.ipynb` | Tipo de bebida (3 classes, saídas `d1..d3`) a partir de 4 variáveis | Treino com divisão fixa, validação cruzada e teste com dataset separado (`bebidasTestes.csv`) |
| `diabetes` | `MLPDiabetes.ipynb` | Diagnóstico de diabetes (binário) a partir de 8 exames | Zeros tratados como faltantes (imputação pela mediana), classes desbalanceadas, análise de correlação, ajuste de limiar, `GridSearchCV` |
| `credit_card_fraud` | `MLPFraude.ipynb` | Detecção de fraude em cartão de crédito (binário) | ~1,7% de fraudes: métricas recall/precisão/PR-AUC, oversampling só no treino, `ColumnTransformer` com One-Hot e log, escolha de limiar |

Os enunciados dos exercícios estão nas próprias pastas (`bebidas/Exercício_MLP_Bloco4 (1) (2).doc`
e `diabetes/Desafio - Bloco 3 - Classificação Diabetes`).

### Fontes dos datasets

- Iris: <https://www.kaggle.com/datasets/uciml/iris>
- Diabetes (Pima Indians): <https://www.kaggle.com/datasets/mathchi/diabetes-data-set>

## Requisitos

- Python 3.9+
- Jupyter Notebook / JupyterLab (ou Google Colab)
- Bibliotecas:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## Como executar

```bash
git clone <url-do-repositorio>
cd redes-neurais/RNA-PMC
jupyter lab
```

Abra o notebook desejado e execute as células em ordem.

> **Atenção aos caminhos dos CSVs:**
> - `MLPIris_simplificado.ipynb`, `MLPDiabetes.ipynb` e `MLPFraude.ipynb` leem o CSV pelo nome
>   (ex.: `pd.read_csv("diabetes.csv")`), então rode o Jupyter a partir da pasta do notebook.
> - `MLPBebidas.ipynb` foi feito no Google Colab e lê de `/content/drive/MyDrive/RNA_Datasets/`;
>   para rodar localmente, troque para `pd.read_csv("bebidas.csv")` e remova a montagem do Drive.
> - `MLPIris (3).ipynb` usa um caminho absoluto local; troque para `pd.read_csv("irisMLP.csv")`.

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
