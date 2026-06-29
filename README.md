# Mini-Projeto 2 — SBC Fuzzy para Recomendação de Estratégia de Estudo

Este repositório contém o Mini-Projeto 2 da disciplina de **Sistemas Baseados em Conhecimento (SBC)**. O projeto implementa um **controlador fuzzy Mamdani** usando `scikit-fuzzy`, com o objetivo de recomendar uma estratégia de estudo para um aluno antes de uma prova.

## Descrição do domínio

O domínio escolhido foi a **recomendação de estratégia de estudo**. A ideia é receber informações sobre a situação atual do aluno e sugerir uma estratégia adequada de preparação.

O sistema considera as seguintes entradas:

- **Dias até a prova**
- **Percentual do conteúdo estudado**
- **Quantidade de exercícios feitos**
- **Segurança do preparo**, calculada a partir da nota anterior e da confiança declarada pelo aluno

A saída do sistema é uma pontuação fuzzy de **estratégia de estudo**, interpretada como uma das seguintes recomendações:

- Revisão rápida
- Estudo teórico guiado
- Exercícios resolvidos com revisão
- Lista de exercícios
- Simulado com correção

Este projeto é uma continuação do Mini-Projeto 1, no qual o mesmo domínio foi modelado com regras nítidas. Neste Mini-Projeto 2, a lógica fuzzy foi usada para lidar melhor com situações intermediárias, em que o aluno não está simplesmente preparado ou despreparado.

## Tecnologias utilizadas

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- scikit-fuzzy

## Instalação

Clone o repositório:

```bash
git clone <URL_DO_REPOSITORIO>
cd <NOME_DO_REPOSITORIO>
```

Crie um ambiente virtual, se desejar:

```bash
python -m venv venv
```

Ative o ambiente virtual:

No Windows:

```bash
venv\Scripts\activate
```

No Linux/macOS:

```bash
source venv/bin/activate
```

Instale as dependências:

```bash
pip install numpy pandas matplotlib scikit-fuzzy jupyter
```

## Execução

Abra o Jupyter Notebook:

```bash
jupyter notebook
```

Depois, execute o arquivo:

```text
SBC_mini_projeto2_fuzzy_prototipo.ipynb
```

Execute as células em ordem, do início ao fim. O notebook cria as variáveis fuzzy, define as funções de pertinência, constrói a base de regras, executa o controlador Mamdani e testa o sistema com diferentes perfis de alunos.

## Estrutura do projeto

```text
.
├── SBC_mini_projeto2_fuzzy_prototipo.ipynb
└── README.md
```

## Comparação com o Mini-Projeto 1

No Mini-Projeto 1, o sistema usava regras crisp, ou seja, regras com limites rígidos. Essa abordagem é mais simples, mas pode gerar mudanças bruscas na recomendação quando os valores de entrada estão próximos dos limites definidos.

No Mini-Projeto 2, o sistema usa lógica fuzzy. Com isso, um mesmo valor pode pertencer parcialmente a mais de um termo linguístico, como "tempo curto" e "tempo moderado". Isso torna a recomendação mais gradual e mais adequada para um domínio em que preparação, confiança e prática não são conceitos totalmente binários.

## Autor

Luís Henrique Aranha Magalhães
