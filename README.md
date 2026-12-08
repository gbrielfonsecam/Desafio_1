<div align="center">

# 🏥 Desafio 1 — Pacientes Fictícios no Google Sheets

**Geração de dados fictícios de pacientes de um posto de saúde com Python e envio para uma planilha na nuvem**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

</div>

---

## 📌 Contexto

Desafio desenvolvido durante o **bootcamp de Análise de Dados da Generation Brasil**, com o tema **posto de saúde**: automatizar a integração entre o **Python** (executado no Google Colab) e o **Google Sheets**, gerando uma base de dados fictícia de pacientes para fins de teste e análise e enviando-a diretamente para uma planilha na nuvem.

## 🎯 Objetivo

- Autenticar no Google com uma conta de serviço, usando credencial guardada nos Secrets do Colab
- Preparar a planilha: renomear a primeira aba para `pacientes` e criar o cabeçalho da tabela
- Gerar registros fictícios realistas em português brasileiro, de forma reproduzível
- Enviar os dados em lote e validar a gravação relendo a planilha

## 📁 O que tem no repositório

- [`Desafio1_API_Python.ipynb`](Desafio1_API_Python.ipynb) — notebook com o passo a passo completo: instalação das bibliotecas, autenticação, preparação da planilha, geração e envio dos dados e validação
- [`Desafio_01_Posto_Saude - pacientes.csv`](Desafio_01_Posto_Saude%20-%20pacientes.csv) — exportação da aba `pacientes` com os 10 registros gerados
- [`README.md`](README.md) — este arquivo

## 🔎 Conteúdos e achados

A tabela `pacientes` tem as colunas `paciente_id`, `nome_ficticio`, `data_nascimento`, `sexo`, `bairro` e `tipo_convenio`. O notebook gera **10 registros** com a biblioteca Faker em `pt_BR` (semente 42, para reproduzir os mesmos dados) e sorteia `sexo` entre M, F e Outro e `tipo_convenio` entre SUS, particular e convênio.

Na base gerada (arquivo CSV do repositório):

- **Tipo de convênio:** 7 pacientes do SUS, 2 de convênio e 1 particular
- **Sexo:** 5 registros “Outro”, 4 “M” e 1 “F”
- **Bairros:** 10 bairros distintos, um por paciente

A validação registrada nas saídas do notebook confirma o envio: cabeçalho conferido (`True`), **10 linhas enviadas** e leitura final com **11 linhas** (cabeçalho + dados).

> ⚠️ Todos os dados são **fictícios**, gerados apenas para estudo — não correspondem a pacientes reais.

## ▶️ Como abrir/executar

1. Abra [`Desafio1_API_Python.ipynb`](Desafio1_API_Python.ipynb) no **Google Colab** (botão “Open in Colab” na primeira célula) ou em um ambiente **Jupyter** com Python 3
2. Execute as células de cima para baixo (`Shift + Enter`) — a primeira instala `gspread` e `faker`
3. Para reproduzir o envio, é preciso ter uma conta de serviço do Google com a credencial salva nos Secrets do Colab (`GCP_SA_JSON`) e uma planilha própria compartilhada com essa conta; depois, informe o ID da sua planilha na célula de configuração

## 🛠️ Ferramentas

- **Python** — linguagem do notebook
- **Faker** (`pt_BR`) — geração dos dados fictícios
- **gspread** — integração com o Google Sheets
- **Google Colab** — ambiente de execução, incluindo os Secrets para a credencial
- **Google Sheets** — planilha de destino dos dados

---

<div align="center">

⭐ Projeto de **Gabriel Fonseca Mangueira** — analista de dados júnior em formação

Conecte-se comigo no [LinkedIn](https://www.linkedin.com/in/gabrielfonsecam/) 🤝

</div>
