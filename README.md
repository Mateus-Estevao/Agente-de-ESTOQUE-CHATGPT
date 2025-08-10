# 📦 Estoque GPT

Um assistente de estoque inteligente que utiliza **LangChain**, **Streamlit** e **OpenAI GPT** para responder perguntas sobre produtos, preços, reposição e relatórios diretamente a partir de um banco de dados SQL.

## 🚀 Funcionalidades

- Consulta interativa ao estoque usando **linguagem natural**.
- Respostas detalhadas sobre produtos, marcas, categorias, preços e quantidade disponível.
- Integração com **SQLite** (pode ser adaptado para outros bancos SQL).
- Interface web simples e intuitiva com **Streamlit**.
- Suporte a múltiplos modelos da OpenAI (`gpt-3.5-turbo`, `gpt-4`, `gpt-4o`...).
- Respostas formatadas em **português brasileiro**.

## 🛠 Tecnologias Utilizadas

- [Python](https://www.python.org/)
- [Streamlit](https://streamlit.io/)
- [LangChain](https://www.langchain.com/)
- [SQLite](https://www.sqlite.org/)
- [OpenAI API](https://platform.openai.com/)

## 📂 Estrutura do Projeto
```
estoque_agent/
├── app.py                # Código principal do Streamlit
├── estoque.db            # Banco de dados SQLite
├── requirements.txt      # Dependências do projeto
└── README.md
```

## 📦 Instalação

1. **Clone este repositório**
```bash
git clone https://github.com/seuusuario/estoque-gpt.git
cd estoque-gpt
```

2. **Crie e ative um ambiente virtual**
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

3. **Instale as dependências**
```bash
pip install -r requirements.txt
```

4. **Configure a chave da OpenAI**
Crie um arquivo `.env` na raiz do projeto:
```env
OPENAI_API_KEY=sua_chave_aqui
```

5. **Execute o projeto**
```bash
streamlit run app.py
```

## 🖥 Uso
- Digite perguntas como:
  - "Quais produtos estão em falta?"
  - "Mostre os preços dos notebooks"
  - "Quantas unidades de cadeiras temos em estoque?"

O GPT irá interpretar sua pergunta, consultar o banco de dados e retornar a resposta formatada.

## 📜 Licença
Este projeto está sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para mais detalhes.
