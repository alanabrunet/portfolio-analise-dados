# Análise de Dados Educacionais com Machine Learning

## Sobre o projeto

Este projeto tem como objetivo analisar dados educacionais e desenvolver modelos de Machine Learning para identificar estudantes com baixo desempenho acadêmico.

A análise foi realizada utilizando uma base de dados de 395 estudantes, considerando características pessoais, familiares, escolares e acadêmicas.

Foi definido como baixo desempenho o resultado de nota final (G3) inferior a 10.

O projeto foi desenvolvido em Python, aplicando técnicas de análise exploratória, visualização de dados, pré-processamento e classificação.

## Objetivos

- Explorar e compreender os dados educacionais.
- Identificar padrões e características associados ao desempenho acadêmico.
- Analisar a distribuição das notas dos estudantes.
- Preparar os dados para aplicação de Machine Learning.
- Desenvolver um modelo de classificação utilizando Regressão Logística.
- Comparar o desempenho dos modelos original e balanceado.

## Tecnologias e ferramentas

- **Python:** linguagem utilizada no desenvolvimento.
- **Pandas:** manipulação e análise de dados.
- **Matplotlib e Seaborn:** visualização de dados.
- **Scikit-learn:** pré-processamento e construção dos modelos de Machine Learning.
- **Jupyter Notebook:** desenvolvimento e documentação das análises.
- **Git e GitHub:** versionamento e publicação do projeto.

## Estrutura do projeto

```text
projeto_02_analise_educacional/
│
├── dados/
│   └── student-mat.csv
│
├── notebooks/
│   └── analise_educacional.ipynb
│
└── README.md
```

## Etapas desenvolvidas

### 1. Análise exploratória dos dados

- Carregamento e exploração da base de dados.
- Verificação de valores ausentes e registros duplicados.
- Análise estatística das variáveis.
- Distribuição das notas finais.
- Comparação de características entre estudantes com e sem baixo desempenho.
- Criação de gráficos para identificação de padrões.

### 2. Preparação dos dados

- Definição da variável-alvo `baixo_desempenho`.
- Separação das variáveis preditoras e da variável-alvo.
- Divisão dos dados em treinamento e teste, utilizando a proporção de 80% e 20%.
- Padronização das variáveis numéricas.
- Codificação das variáveis categóricas utilizando One-Hot Encoding.

### 3. Desenvolvimento do modelo

Foi utilizada a Regressão Logística para realizar a classificação dos estudantes.

Foram desenvolvidas duas versões:

- Modelo original, sem balanceamento de classes.
- Modelo balanceado, utilizando `class_weight="balanced"`.

### 4. Avaliação dos modelos

Os modelos foram avaliados utilizando:

- Acurácia (Accuracy).
- Precisão (Precision).
- Sensibilidade (Recall).
- F1-score.
- Matriz de confusão.

## Resultados obtidos

A comparação demonstrou que o balanceamento de classes melhorou a identificação dos estudantes com baixo desempenho.

| Métrica | Modelo original | Modelo balanceado |
|---|---:|---:|
| Acurácia | 69,6% | 69,6% |
| Precisão | 57,1% | 52,9% |
| Recall | 30,8% | 69,2% |
| F1-score | 0,40 | 0,60 |

### Principais resultados

- O modelo original identificou apenas 30,8% dos estudantes com baixo desempenho.
- Após o balanceamento, o Recall dessa classe aumentou para 69,2%.
- O F1-score passou de 0,40 para 0,60.
- A acurácia geral permaneceu em aproximadamente 69,6%.
- O modelo balanceado identificou mais estudantes com baixo desempenho, mas também apresentou aumento de falsos positivos.

## Análise dos coeficientes

A análise dos coeficientes da Regressão Logística destacou as reprovações anteriores (`failures`) como uma das variáveis com maior associação positiva à previsão de baixo desempenho.

Também foram observados coeficientes relevantes em características relacionadas à ocupação dos pais, ao motivo da escolha da escola e às atividades sociais.

Esses resultados representam associações estatísticas aprendidas pelo modelo e não permitem estabelecer relações de causa e efeito.

## Conclusão

O projeto permitiu aplicar na prática conceitos de análise exploratória de dados, visualização, pré-processamento e Machine Learning.

Os resultados demonstraram que o balanceamento de classes contribuiu para melhorar a identificação dos estudantes com baixo desempenho acadêmico, aumentando o Recall e o F1-score dessa classe.

Apesar dos resultados, o modelo possui limitações e não deve ser utilizado isoladamente para tomar decisões sobre estudantes.

### Próximas melhorias

- Testar outros algoritmos de classificação.
- Realizar ajustes de hiperparâmetros.
- Avaliar diferentes estratégias de validação.
- Comparar os resultados de outros modelos de Machine Learning.

## Fonte dos dados

Base de dados **Student Performance**, disponibilizada pela UCI Machine Learning Repository.

https://archive.ics.uci.edu/dataset/320/student+performance

## Contato

**Alana Brunet**

- GitHub: https://github.com/alanabrunet
- E-mail: alanabrunet@gmail.com