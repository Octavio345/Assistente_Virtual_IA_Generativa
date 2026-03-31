# 📊 Edu — Educador Financeiro Virtual com IA

O **Edu** é um assistente virtual educador financeiro desenvolvido em **Python**, utilizando **Inteligência Artificial (OpenAI GPT)** para ensinar conceitos de finanças pessoais de forma **simples, didática e personalizada**.

O projeto tem foco **educacional**, evitando recomendações diretas de investimentos, e utiliza dados fictícios do cliente para contextualizar as explicações.

A interface é construída com **Streamlit**, oferecendo uma experiência de chat intuitiva e moderna.

---

## 🎯 Objetivo do Projeto

- Ensinar **finanças pessoais** de forma acessível
- Simular um atendimento financeiro educativo
- Aplicar **IA generativa** em um projeto real
- Servir como **projeto de portfólio ou TCC**

---

## 🧠 Funcionalidades

- 💬 Chat interativo com educador financeiro virtual
- 📊 Uso de dados do cliente como contexto (JSON e CSV)
- 🤖 Integração com a API da OpenAI (GPT)
- 📚 Explicações personalizadas e didáticas
- 🚫 Sem recomendações de investimentos específicos

---

## 🛠️ Tecnologias Utilizadas

- Python 3.10+
- Streamlit
- OpenAI API (GPT-4.1-mini)
- Pandas
- python-dotenv

---

## 📁 Estrutura do Projeto

edu/
│
├── .env
├── .gitignore
├── README.md
├── requirements.txt
│
├── data/
│ ├── perfil_investidor.json
│ ├── transacoes.csv
│ ├── historico_atendimento.csv
│ └── produtos_financeiros.json
│
└── src/
└── app.py


## 🔐 Configuração da API da OpenAI

Crie um arquivo **.env** na raiz do projeto com o seguinte conteúdo:

OPENAI_API_KEY="sua_chave"  (Sem a chave o código não funciona)

## Instalação

pip install -r requirements.txt

# Para Executar

streamlit run src/app.py