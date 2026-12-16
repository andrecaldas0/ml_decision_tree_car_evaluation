# Classificação com Árvore de Decisão - Car Evaluation

Projeto desenvolvido para a **Atividade 04** da disciplina **ENGG67 - Introdução ao Aprendizado de Máquina** (Universidade Federal da Bahia - UFBA), ministrada pelo Prof. Antônio C. L. Fernandes Jr.

## Objetivo

Abordar o problema de classificação multiclasse do conjunto de dados **Car Evaluation** utilizando uma **Árvore de Decisão** (`DecisionTreeClassifier`), contemplando:

- Carregamento dos dados diretamente do repositório oficial da UCI;
- Ánalise exploratória inicial (distribuição das classes, integridade e relação entre atributos);
- Pre-processamento ordinal sem vazamento de dados (`Pipeline` + `OrdinalEncoder`);
- Divisão estratificada em treino (80%) e teste (20%) com validação cruzada estratificada **10-fold** (`StratifiedKFold` + `GridSearchCV`);
- Avaliaçãoo completa com acuracia, precisão, recall, F1-score (macro e ponderado), matriz de confusão, curva de validação, importância de atributos e visualização da árvore.

## Dataset

- **Nome:** Car Evaluation
- **Fonte:** [UCI Machine Learning Repository (ID 19)](https://archive.ics.uci.edu/dataset/19/car+evaluation)
- **Instâncias:** 1.728 registros (sem valores ausentes)
- **Atributos preditivos (6):** `buying`, `maint`, `doors`, `persons`, `lug_boot`, `safety`
- **Variável alvo (`class`):** `unacc` (70,02%), `acc` (22,22%), `good` (3,99%) e `vgood` (3,76%)

## Tecnologias Utilizadas

- Python 3
- Jupyter Notebook
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- ucimlrepo

## Estrutura do Repositorio

```text
ml_decision_tree_car_evaluation/
|-- IAM_AVA04_AndreSilva.ipynb
|-- .gitignore
```

## Como Executar Localmente

1. Clone o repositório:

```bash
git clone https://github.com/andrecaldas0/ml_decision_tree_car_evaluation.git
cd ml_decision_tree_car_evaluation
```

2. Crie e ative um ambiente virtual:

```bash
python -m venv .venv
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# Linux / macOS
source .venv/bin/activate
```

3. Instale as dependencias:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn ucimlrepo jupyter ipykernel
```

4. Abra o notebook no Jupyter ou VS Code:

```bash
jupyter notebook IAM_AVA04_AndreSilva_BrianPaixao_LeandroSantos.ipynb
```

## Autor

**André da Silva Caldas Chagas**  
Bacharelado em Ciência e Tecnologia - UFBA  
[GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fandrecaldas0) | [LinkedIn](https://www.google.com/search?q=https%3A%2F%2Fwww.linkedin.com%2Fin%2Fandrecaldas0%2F)
