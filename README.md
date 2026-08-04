# 💰 Análise Salarial na Área de Dados

Aplicação interativa desenvolvida em **Python** para explorar e visualizar dados salariais de profissionais da área de Dados, permitindo identificar tendências por cargo, senioridade, localização e tamanho da empresa.

---

## 📋 Sobre o projeto

Este projeto tem como objetivo analisar salários na área de Dados (Analista, Cientista, Engenheiro de Dados, entre outros), possibilitando ao usuário explorar os dados de forma interativa através de filtros e visualizações dinâmicas, facilitando a identificação de padrões e insights sobre remuneração no setor.

---

## 🎯 Objetivos

- Explorar a distribuição salarial por ano, cargo, senioridade, tamanho da empresa e localização
- Comparar remuneração entre diferentes cargos dentro da área de dados
- Identificar tendências e outliers no mercado de Dados
- Disponibilizar uma interface simples e interativa para exploração dos dados, sem necessidade de conhecimento técnico

---

## 🛠️ Tecnologias utilizadas

| Biblioteca | Finalidade |
|---|---|
| [Streamlit](https://streamlit.io/) | Construção da interface web interativa |
| [Pandas](https://pandas.pydata.org/) | Leitura, limpeza e manipulação dos dados |
| [Plotly Express](https://plotly.com/python/plotly-express/) | Criação de gráficos interativos |

---

## 📁 Estrutura do projeto

```
├── dados/
│   └── base_dados.csv            # Base de dados utilizada
├── app.py                        # Arquivo principal da aplicação Streamlit
├── requirements.txt              # Dependências do projeto
└── README.md                     # Documentação do projeto
```

---

## ⚙️ Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
cd nome-do-repositorio
```

### 2. Crie um ambiente virtual (opcional, mas recomendado)

```bash
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # Linux/Mac
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Execute a aplicação

```bash
streamlit run app.py
```

A aplicação será aberta automaticamente no navegador, geralmente no endereço `http://localhost:8501`.

---

## 📊 Funcionalidades

- 🔍 **Filtros interativos** por senioridade, ano, tipo de contrato e tamanho da empresa
- 📈 **Gráficos dinâmicos** de distribuição salarial anual e cargos com maiores médias salariais
- 🌍 **Comparativo por região/país** do salário médio de Cientista de Dados
- 📉 **Indicadores gerais** (salário médio, salário máximo, total de registros e cargo mais frequente)

---

## 🖼️ Prévia da aplicação

<img width="1852" height="805" alt="streamlit_printscreen" src="https://github.com/user-attachments/assets/fd458a70-3bd9-4860-b31a-dc1478b39ff5" />


---

## 📚 Fonte dos dados

- Dados obtidos a partir da seguinte fonte: https://raw.githubusercontent.com/vqrca/dashboard_salarios_dados/refs/heads/main/dados-imersao-final.csv


---

## 👤 Autor

Desenvolvido por **Eduardo Takara**

- LinkedIn: [Eduardo Takara](https://linkedin.com/in/eduardo-takara-845a56197)
- GitHub: [@takaraeduardo2](https://github.com/takaraeduardo2)

---
