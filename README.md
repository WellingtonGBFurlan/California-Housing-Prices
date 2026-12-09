# California Housing Prices

<img src="relatorios/imagens/mapa_median_house_value.png" width="700">

Projeto de Ciência de Dados desenvolvido com o objetivo de analisar 
dados imobiliários da Califórnia e construir um modelo de Machine 
Learning capaz de estimar o valor mediano das casas.

O projeto utiliza dados do censo dos Estados Unidos de 1990 e explora 
características demográficas, geográficas e econômicas dos grupos de 
blocos censitários da Califórnia para identificar padrões relacionados 
ao mercado imobiliário.

A estrutura inicial de organização do projeto foi baseada no 
[Modelo de Projeto de Ciência de Dados](https://github.com/chicolucio),
desenvolvido por Francisco Bustamante e disponibilizado como referência. 
Essa estrutura foi adaptada e ampliada para atender às necessidades deste projeto.

Acesse a aplicação interativa desenvolvida com Streamlit:
[California Housing Prices – Acessar aplicação](https://projeto-california-housing-prices.streamlit.app/)

## Organização do projeto

```
├── .env                  <- Arquivo local de variáveis de ambiente (não versionar)
|
├── .gitignore            <- Arquivos e diretórios a serem ignorados pelo Git
|
├── ambiente              <- Configuração do ambiente de análise
│   └── environment.yml   <- Dependências para reproduzir o ambiente Conda
|
├── LICENSE               <- Licença do projeto
|
├── README.md             <- Documentação principal do projeto
|
├── dados                 <- Arquivos de dados utilizados no projeto
|
├── modelos               <- Modelos de Machine Learning treinados e serializados
|
├── notebooks             <- Cadernos Jupyter utilizados no projeto
│   └── src               <- Código-fonte utilizado nos notebooks
│       ├── __init__.py   <- Identifica o diretório como pacote Python
│       ├── auxiliares.py <- Funções auxiliares
│       ├── config.py     <- Configurações básicas do projeto
│       ├── graficos.py   <- Funções para criação de visualizações
│       └── models.py     <- Funções para treinamento e criação de pipelines
|
├── referencias           <- Dicionários de dados e materiais de referência
|
├── relatorios            <- Relatórios e resultados do projeto
│   └── imagens           <- Gráficos e figuras utilizados nos relatórios
|
├── home.py               <- Arquivo principal da aplicação Streamlit
|
└── requirements.txt      <- Dependências para executar a aplicação no Streamlit Cloud
```

